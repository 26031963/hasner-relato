# CODEX-ESTADO

> Ultima resposta processada: **30/12/2026 04:57** · publicado em **30/12/2026 04:56** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/12 04:57 · sessao 77b83ff112dd · HAIKU-OPERADOR-FAZ · leitura · origem=Code

RESUMO: achado | proximo: completar o elenco, conferir as incompatibilidades do gabarito e rodar a prova | onde: app/core/intake_operador.py:21

O roteiro mantém os dois prazos. São 12 segundos na entrada do produto e 60 segundos para cada pedido da prova, incluindo eventual repetição. A execução é sequencial para utilizar a mesma conexão do `TestCase` e enxergar as fixtures criadas em `setUpTestData`. [app/core/intake_operador.py:232] [não verificado quanto ao tempo efetivo]

**Há cinco pedidos de x_2 cujo gabarito conflita com o leitor atual, independentemente da qualidade do Haiku.**

| Pedido | Impedimento | Onde |
|---|---|---|
| 1 | `hj` não é reconhecido. A escala identificada somente pelo horário também não passa pela conferência do campo. | app/core/intake_operador.py:21,192-198 |
| 4 | `papel do medico` não identifica um tipo de ausência do catálogo. | app/core/intake.py:359-373 |
| 6 | `agora` não é reconhecido como data. | app/core/intake_operador.py:21 |
| 8 | Para declarar folga, `domingo` é interpretado como 03/01/2027. | app/core/intake_operador.py:27 |
| 11 | `falecimento` não corresponde ao código ou rótulo de licença-luto. | app/core/intake.py:359-373; app/ponto/catalogo/ausencias.py:98 |

Esses pedidos devem continuar na prova. A comparação precisa registrar a divergência efetivamente produzida pelo core. [x_6, item 8]

## 1. `prova100_core.py`

```python
# prova100_core.py
import datetime as dt
import json
import re
import socket
import threading
import time
from http.server import BaseHTTPRequestHandler, HTTPServer
from pathlib import Path
from queue import Queue, Empty
from types import SimpleNamespace
from unittest.mock import patch
from zoneinfo import ZoneInfo

from django.contrib.auth import get_user_model
from django.db import connection, transaction
from django.test import Client, TestCase
from django.urls import reverse
from django.utils import timezone
from freezegun import freeze_time

# app/core/tests/test_ia_operador.py:22-48
from colaboradores.models import Empresa, Praca, Posto, Colaborador
from escala.models import TipoEscala, EscalaColaborador
from ferias.models import PeriodoAquisitivo
from chamados.models import ChamadoColaborador, DisputaSupervisao, PerguntaDisputa
from chamados.models import perguntas_respondidas_a_validar
from chamados.services.cobranca import checar_cobranca
from ponto.models import Batida
from core import intake_operador as op, views_ia as via

HOJE = dt.date(2026, 12, 29)
D = dt.timedelta
TZ = ZoneInfo('America/Sao_Paulo')


def cpf_ficticio(ref):
    # Algoritmo: app/colaboradores/models.py:12-37
    s = f'{700000000 + int(ref[1:]):09d}'
    for peso in (10, 11):
        r = sum(int(n) * (peso-i) for i, n in enumerate(s)) % 11
        s += str(0 if r < 2 else 11-r)
    return s


def vazio(v):
    return v is None or v == '' or v == []


class Ponte(HTTPServer):
    ativo = None


class Porta(BaseHTTPRequestHandler):
    def log_message(self, *args):
        pass

    def responder(self, dados):
        b = json.dumps(dados, default=str).encode()
        self.send_response(200)
        self.send_header('Content-Type', 'application/json')
        self.send_header('Content-Length', str(len(b)))
        self.end_headers()
        self.wfile.write(b)

    def do_POST(self):
        srv = self.server
        arg = json.loads(self.rfile.read(int(self.headers['Content-Length'])))

        if self.path == '/fim' and srv.ativo is None:
            srv.pedidos.put(None)
            return self.responder({'ok': True})

        if self.path == '/pedido' and srv.ativo is None:
            srv.ativo = SimpleNamespace(
                id=arg['id'], frase=arg['frase'], saida=Queue(), entrada=Queue()
            )
            srv.pedidos.put(srv.ativo)
        elif (self.path == '/volta' and srv.ativo is not None
              and arg['id'] == srv.ativo.id):
            srv.ativo.entrada.put(arg)
        else:
            return self.responder({'erro': 'protocolo'})

        evento = srv.ativo.saida.get(timeout=60)
        if 'fim' in evento:
            srv.ativo = None
        self.responder(evento)


# 10h de Londrina = 13h UTC.
# app/config/settings/base.py:95
# app/core/tests/test_selo_performance.py:293
# app/core/tests/test_replay_credenciais.py:29
@freeze_time('2026-12-29 13:00:00', real_asyncio=True, tick=True)
class Prova100(TestCase):
    @classmethod
    def setUpTestData(cls):
        # app/config/settings/ci.py:5-17
        assert connection.settings_dict['HOST'] == 'juliani_db_test'
        assert connection.settings_dict['NAME'] == 'test_juliani'

        elenco = json.loads(Path('/troca/elenco.json').read_text())
        pessoas, escalas = elenco['pessoas'], elenco['escalas']

        # Exige o x_1 íntegro, pois o raspado contém apenas P01-P24.
        assert len(pessoas) == 32 and len(escalas) == 9
        assert len({p['ref'] for p in pessoas}) == 32
        assert all('[nome]' not in p['nome'] for p in pessoas)

        cls.user = get_user_model().objects.create_user(
            'prova100', is_staff=True, is_superuser=True
        )
        # app/core/tests/test_ia_operador.py:25-41
        emp = Empresa.objects.create(
            razao_social='Empresa ficticia prova100',
            cnpj='11222333000196', ativa=True
        )
        praca = Praca.objects.create(
            nome='Londrina', cidade='Londrina', estado='PR'
        )
        postos = {
            nome: Posto.objects.create(nome=nome, empresa=emp, praca=praca)
            for nome in sorted({p['posto'] for p in pessoas})
        }

        cls.escalas, cls.pessoas, cls.periodos = {}, {}, {}
        cls.cpfs = {}
        for e in escalas:
            # app/escala/models.py:103-113,173-200,955-991
            te = TipoEscala.objects.create(
                codigo=e['codigo'], descricao=e['nome'],
                template_nome=e['nome'], tipo_ciclo=e['ciclo'],
                tipo_base='12x36' if e['ciclo'] == '12x36' else 'comercial',
                hora_inicio=dt.time.fromisoformat(e['entra']),
                hora_fim=dt.time.fromisoformat(e['sai']),
                noturno=e['entra'] > e['sai'],
                intervalo_duracao_min=60,
                folga_dia_semana='6' if e['ciclo'] == '6x1' else '',
                is_template=True, editavel=True,
            )
            cls.escalas[e['ref']] = te

        for p in pessoas:
            ref = p['ref']
            cpf = cpf_ficticio(ref)
            cls.cpfs[ref] = cpf
            c = Colaborador.objects.create(
                cpf=cpf, nome=p['nome'], empresa=emp,
                posto=postos[p['posto']], situacao=p['situacao'],
                data_admissao=dt.date(2024, 1, 1)
            )
            cls.pessoas[ref] = c
            if p['escala']:
                te = cls.escalas[p['escala']]
                ciclo12 = te.tipo_ciclo == '12x36'
                # app/escala/models.py:1241-1257
                # Fase e início: hipótese do ensaio [não verificado].
                inicio = dt.date(2026, 8, 1)
                EscalaColaborador.objects.create(
                    colaborador=c, posto=c.posto, tipo_escala=te,
                    ativa=True, data_inicio=inicio,
                    data_ancora_colaborador=inicio if ciclo12 else None,
                    origem_ancora='declarada' if ciclo12 else ''
                )

            for f in p.get('ferias', []):
                # app/ferias/models.py:120-133,206-222
                di = dt.date.fromisoformat(f['inicio'])
                pa = PeriodoAquisitivo(
                    colaborador=c, data_inicio=di,
                    data_fim=di.replace(year=di.year+1)-D(days=1),
                    data_limite_concessao=di.replace(year=di.year+2)-D(days=1),
                    dias_direito=30, dias_concedidos=30-f['saldo']
                )
                pa.aplicar_status(HOJE)
                pa.save()
                assert pa.dias_saldo == f['saldo']
                cls.periodos[pa.pk] = str(di)

            cls.preparar_pendencias(c, p.get('perguntas_sem_resposta', 0))

            if p.get('correcao_de_escala_proposta'):
                cls.preparar_correcao(c, p['escala'])

        cls.preparar_lote()
        # app/core/ia_acoes.py:69
        from core.ia_acoes import pode_usar_a_ia
        assert pode_usar_a_ia(cls.user)

    @classmethod
    def preparar_pendencias(cls, c, n):
        if not n:
            return
        # app/core/tests/test_ia_cobrar.py:80-97
        pai = ChamadoColaborador.criar(
            colaborador=c, modulo_origem='disputa_supervisao',
            categoria='disputa_supervisao', subcategoria='orfao_14h',
            titulo='Prova100', descricao='Pendencia ficticia',
            area='supervisao'
        )
        disp = DisputaSupervisao.objects.create(
            colaborador=c, motivos=['orfao_14h'], contexto={}, chamado=pai
        )
        for i in range(n):
            PerguntaDisputa.objects.create(
                disputa=disp, motivo='orfao_14h', pergunta=f'Pergunta {i}',
                tipo_resposta='hora', chamado_destino=pai,
                data_evento=HOJE-D(days=4+i)
            )
        assert checar_cobranca(colaborador=c)['pendentes'] == n

    @classmethod
    def preparar_correcao(cls, c, ref_escala):
        # app/escala/tests/test_propositor_escala.py:84-125
        # app/ponto/models.py:26-35,48,68
        # app/escala/services/propositor.py:121-187,498-527
        te = cls.escalas[ref_escala]
        alvo = te if te.tipo_ciclo == '12x36' else cls.escalas['E1']
        batidas = []
        for i in range(2, 29, 2):
            dia = HOJE-D(days=i)
            # Fase alternativa ao vínculo [não verificado].
            if te.tipo_ciclo == '12x36':
                dia += D(days=1)
            fim = dia + D(days=int(alvo.hora_fim <= alvo.hora_inicio))
            for data, hora, tipo in (
                (dia, alvo.hora_inicio, 'E'),
                (fim, alvo.hora_fim, 'S')
            ):
                batidas.append(Batida(
                    colaborador=c,
                    timestamp=dt.datetime.combine(data, hora, TZ),
                    tipo=tipo, origem='app', aprovada=True
                ))
        Batida.objects.bulk_create(batidas)

        # app/core/views_ia.py:600-649
        p, _ = via._proposta_de_escala(c.pk)
        assert p and p.get('tipo') != 'grade_por_dia', (
            'Fixture de proposta indisponivel [não verificado]'
        )

    @classmethod
    def preparar_lote(cls):
        # app/chamados/tests/test_fila_validar_lote.py:266-296
        # P24, 6x1, escolhido para a resposta coerente do lote.
        c = cls.pessoas['P24']
        te = cls.escalas['E8']
        disp = DisputaSupervisao.objects.create(
            colaborador=c, motivos=['orfao_14h'], contexto={}
        )
        q = PerguntaDisputa.objects.create(
            disputa=disp, motivo='orfao_14h', pergunta='Que horas saiu?',
            tipo_resposta='hora', opcoes=[],
            resposta_colab=te.hora_fim.strftime('%H:%M'),
            data_evento=HOJE-D(days=3), respondida_em=timezone.now()
        )
        from chamados.services.validacao import fila_validar_classificada
        assert q.pk in {p.pk for p in perguntas_respondidas_a_validar()}
        # app/core/views_ia.py:140-157
        assert fila_validar_classificada(qs=[q], agora=timezone.now())['refs_lote']

    def contagens(self):
        # Todas as tabelas, inclusive intermediárias.
        # Sessão DB: app/config/settings/base.py:144.
        with connection.cursor() as cur:
            r = {}
            for tabela in connection.introspection.table_names(cur):
                if tabela == 'django_session':
                    continue
                cur.execute('SELECT COUNT(*) FROM ' + connection.ops.quote_name(tabela))
                r[tabela] = cur.fetchone()[0]
            return r

    def executar(self, job):
        frase = re.sub(
            r'\{CPF:(P\d+)\}', lambda m: self.cpfs[m[1]], job.frase
        )
        assert not via._e_um_sim(frase)
        client = Client()
        client.force_login(self.user)
        pessoa_ref = {c.pk: r for r, c in self.pessoas.items()}
        escala_ref = {e.pk: r for r, e in self.escalas.items()}
        estados, escolhas = [], []
        servico_falhou = False
        fallback = False

        def ponte(caminho, corpo=None, metodo='POST', timeout=12):
            nonlocal servico_falhou, fallback
            # app/core/intake_operador.py:252-263
            # app/core/views_ia.py:970-981
            if caminho != '/api/operador/':
                fallback = True
                return {'motivo': 'servico_fora', 'resposta': ''}

            job.saida.put({'corpo': corpo})
            try:
                r = job.entrada.get(timeout=max(0.01, timeout))
            except Empty:
                servico_falhou = True
                raise TimeoutError('prazo operador')
            if r.get('erro'):
                servico_falhou = True
                raise RuntimeError('operador indisponivel')
            return r['dados']

        preparar = op._preparar
        avancar = via._avancar_intake

        def observa_preparar(request, entrada, *args):
            escolhas.append(entrada['acao'])
            return preparar(request, entrada, *args)

        def observa_avancar(request, estado):
            estados.append(estado)
            return avancar(request, estado)

        antes = self.contagens()
        with (
            patch('core.views_ia._chamar_servico', side_effect=ponte),
            patch.object(op, '_preparar', side_effect=observa_preparar),
            patch.object(via, '_avancar_intake', side_effect=observa_avancar),
            patch('core.intake_conversa.trilha'),
            patch.object(via, '_aplicar_proposta',
                         side_effect=AssertionError('escrita proibida'))
        ):
            # app/core/tests/test_ia_operador.py:46-48
            r = client.post(reverse('core:ia_perguntar'), {
                'pergunta': frase, 'respondeu': '1'
            }).json()

        sessao = client.session
        p = sessao.get(via.PROPOSTA_NA_SESSAO) or {}
        est = sessao.get(via.INTAKE_NA_SESSAO) or (
            estados[-1] if estados else {}
        )
        # app/core/views_ia.py:448-520,554-595,658-660,
        # 783-788,861-864,1007-1010,1034-1037
        acao = p.get('acao') or est.get('intencao')
        if acao == 'validar_classe_a':
            acao = 'validar_lote'
        if escolhas == ['validar_lote']:
            acao = 'validar_lote'

        campos = dict(est.get('lidos', {}))
        campos.update(p)
        colab = p.get('colab') or est.get('colab')
        chaves = op.ik.INTENCOES.get(acao, {}).get('campos_do_admin', ())
        campos = {k: v for k, v in campos.items()
                  if k in chaves and k != 'colaborador' and not vazio(v)}

        if 'template_id' in campos:
            campos['escala'] = escala_ref.get(campos.pop('template_id'), '?')
        if 'periodo' in campos:
            campos['periodo'] = self.periodos.get(campos['periodo'], '?')
        if acao in ('declarar_falta', 'declarar_folga'):
            campos.pop('tipo', None)

        # Defaults permitidos pelo aval e pelo core.
        # app/core/views_ia.py:522-551,568-585
        defaults = []
        if est.get('periodo_padrao'):
            defaults.append('periodo')
        if est.get('dias_padrao'):
            defaults.append('dias_corridos' if acao == 'lancar_ausencia' else 'dias')
        if acao == 'agendar_ferias' and campos.get('dias_vendidos') == 0:
            defaults.append('dias_vendidos')

        falta = [
            {'template_id': 'escala', 'colaborador': 'pessoa'}.get(k, k)
            for k in r.get('faltando', [])
        ]

        depois = self.contagens()
        mudou = [t for t in antes if antes[t] != depois.get(t)]

        return {
            'acao': acao, 'escolhas': escolhas,
            'pessoa': pessoa_ref.get(colab, None if colab is None else '?'),
            'campos': campos, 'defaults': defaults,
            'falta': falta, 'resposta': r.get('resposta', ''),
            'previa': bool(p), 'motivo': r.get('motivo'),
            'mudou': mudou, 'falhou': servico_falhou, 'fallback': fallback
        }

    def test_prova100(self):
        srv = Ponte(('0.0.0.0', 0), Porta)
        srv.pedidos = Queue()
        th = threading.Thread(target=srv.serve_forever, daemon=True)
        th.start()
        host = socket.gethostbyname(socket.gethostname())
        Path('/troca/endereco.txt').write_text(
            f'http://{host}:{srv.server_port}'
        )
        limite = time.monotonic()+12600
        terminou = False
        try:
            while time.monotonic() < limite:
                try:
                    job = srv.pedidos.get(timeout=5)
                except Empty:
                    continue
                if job is None:
                    terminou = True
                    break

                # Mantém a fixture estável inclusive entre tentativas.
                with transaction.atomic():
                    resultado = self.executar(job)
                    transaction.set_rollback(True)
                job.saida.put({'fim': resultado})
                if resultado['mudou']:
                    self.fail('Contagem de negocio mudou')
        finally:
            srv.shutdown()
            srv.server_close()
            th.join()
        self.assertTrue(terminou)
```

## 2. `prova100_msg.py`

```python
# prova100_msg.py
# BASE, SOURCE e JSONL são fornecidos pelo lançador pelo stdin.

import json
import statistics
import sys
import time
import types
import uuid
from collections import Counter
from unittest.mock import patch

import httpx
from django.db import connection, transaction
from nucleo import diario
from nucleo.models import AtivacaoCliente

# mensageria/nucleo/operador.py:7-12,118-141
operador = types.ModuleType('nucleo.operador')
sys.modules[operador.__name__] = operador
exec(compile(SOURCE, 'operador.py', 'exec'), operador.__dict__)

assert connection.vendor == 'postgresql'
# mensageria/config/settings.py:30-34
# mensageria/nucleo/models.py:4-39
with transaction.atomic():
    with connection.cursor() as cur:
        cur.execute('SET TRANSACTION READ ONLY')
    cli = AtivacaoCliente.objects.only(
        'slug', 'ativo', 'ia_ativa', 'ia_token', 'ia_modelo'
    ).get(slug='juliani')

# mensageria/nucleo/views.py:177-185
assert cli.ativo and cli.ia_ativa and cli.ia_token

diario_mem = []
modelo_real = operador._modelo

LINHAS = [json.loads(s) for s in JSONL.splitlines() if s.strip()]
assert len(LINHAS) == 100
assert {l['n'] for l in LINHAS} == set(range(1, 101))

for l in LINHAS:
    assert set(l) >= {'n', 'frase', 'acao', 'pessoa', 'campos', 'falta'}
    assert not set(l['campos']) & set(l['falta'])

core = httpx.Client(base_url=BASE, trust_env=False, timeout=60)


def post(rota, corpo, limite):
    resta = limite-time.monotonic()
    if resta <= 0:
        raise TimeoutError('prazo pedido')
    r = core.post(rota, json=corpo, timeout=resta)
    r.raise_for_status()
    j = r.json()
    assert 'erro' not in j
    return j


def pedido(frase, limite, medida):
    ident = uuid.uuid4().hex
    queda = False
    torta = False

    # A resposta pública de volta descarta usage.
    # mensageria/nucleo/operador.py:118-141
    def mede_modelo(*args, **kwargs):
        medida['voltas'] += 1
        j = modelo_real(*args, **kwargs)
        u = j.get('usage') or {}
        medida['tokens'].update({
            k: v for k, v in u.items()
            if isinstance(v, int) and k.endswith('_tokens')
        })
        return j

    evento = post('/pedido', {'id': ident, 'frase': frase}, limite)
    while 'fim' not in evento:
        corpo = evento['corpo']
        corpo['resta'] = min(corpo['resta'], limite-time.monotonic())
        resposta = {'id': ident}

        try:
            if corpo['resta'] <= 0:
                ra

[truncado em 20000 de 28783 caracteres]

## 30/12 04:54 · sessao 7b80cec53374 · - · - · origem=Ronald (tmux)

- Mensageria usa exclusivamente `nucleo.ia` e `httpx` para chamar o Haiku. Instrumentar `_modelo` permite obter tokens sem modificar a resposta de `volta`. `mensageria/nucleo/operador.py:118-141`.
- O diário pode ficar em memória. `volta` não grava, e a view registra as quedas HTTP. `mensageria/nucleo/views.py:185-189`.
- A execução deve ficar integralmente sob `bin/trava_teste.sh`, mantendo o descritor da trava aberto até terminar o contêiner. `bin/trava_teste.sh:14-30`, `326-340`.
- Os exemplos 1, 4, 8 e 11 têm incompatibilidades determinísticas com o reconhecimento de campos da cópia. `app/core/intake_operador.py:21`, `27`, `191-198`, `app/core/intake.py:359-373`.

Os detalhes e as alternativas de implementação foram encaminhados ao agente principal.

## 30/12 04:54 · sessao 56df19a08a85 · - · - · origem=Ronald (tmux)

- Elenco e escalas podem ser criados pelas mesmas classes e campos usados em `app/core/tests/test_ia_operador.py:25-41`.
- Férias com saldo específico podem usar `dias_concedidos=30-saldo` e `aplicar_status(hoje)`. (`app/ferias/models.py:120-133`, `app/ferias/models.py:206-222`)
- Os casos 1, 4, 6, 8 e 11 apresentam incompatibilidades entre o gabarito e os reconhecedores determinísticos do core. (`app/core/intake_operador.py:21`, `app/core/intake_operador.py:26-27`, `app/core/intake_operador.py:192-199`, `app/core/intake.py:359-375`)
- O elenco integral, os nomes raspados e os CPFs originais permanecem [não verificado].

Os detalhes e trechos de montagem foram enviados ao agente principal.

## 30/12 04:53 · sessao 147f8cd09c5f · - · - · origem=Ronald (tmux)

- Cobrança tem fixture real em `app/core/tests/test_ia_cobrar.py:80-97`. Crie chamado pai, disputa e perguntas com datas diferentes. Confirme a quantidade usando `checar_cobranca` em `app/chamados/services/cobranca.py:75`.
- Lote tem fixture real em `app/chamados/tests/test_fila_validar_lote.py:266-296`. Crie pergunta respondida com a hora prevista de saída e confira sua inclusão por `app/chamados/juizes.py:1998` e classificação por `app/chamados/services/validacao.py:1509`.
- Correção proposta para P09/P19 pode nascer de âncora futura e turnos completos, conforme `app/escala/tests/test_propositor_escala.py:84-125`. Para P04, use 14 turnos alternados das 07h às 19h na janela de 28 dias, acionando o detector de ritmo de `app/escala/services/propositor.py:121-187`. Valide que a proposta produzida tem tipo `template` ou `ancora`.
- Saldo de férias corresponde a `dias_direito - dias_concedidos - dias_vendidos`, conforme `app/ferias/models.py:221-222`.

A execução e os resultados dessas fixtures permanecem [não verificado]. Somente leitura realizada.

## 30/12 04:25 · sessao 74b2584f7a66 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | proximo: executar a sonda das 40 conversas na sombra existente | onde: bin/sombra.sh:618

```python
# sonda_fio40.py
# CENTRAL-DE-ACAO-LISTA-F5 — b2491285e5ce9cec62c693c413ae9608ef848a6e

import sys
import re
import time
import signal
import logging
import functools
import traceback
import importlib
from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from statistics import median

from django.conf import settings
from django.db import connection, transaction

inicio = time.perf_counter()
saida = sys.stdout
emitir = functools.partial(print, file=saida, flush=True)


class Falha(Exception):
    pass


class Prazo(BaseException):
    pass


def segundos():
    return time.perf_counter() - inicio


def exigir(condicao, codigo):
    if not condicao:
        raise Falha(codigo)


def conferir_sombra():
    # Guarda original: bin/sombra.sh:80
    # Banco, servidor e flags: app/config/settings/sombra.py:29-65
    exigir(settings.SETTINGS_MODULE == 'config.settings.sombra', 101)
    exigir(settings.HASNER_SOMBRA is True, 102)
    exigir(settings.BANCO_DE_ENSAIO is True, 103)
    exigir(connection.settings_dict['NAME'] == 'sombra', 104)
    exigir(connection.settings_dict['HOST'] == 'sombra_db', 105)
    exigir(connection.schema_name == 'juliani', 106)
    exigir(not connection.in_atomic_block, 107)
    exigir(connection.get_autocommit(), 108)

    with connection.cursor() as cursor:
        cursor.execute('SELECT current_database(), current_schema()')
        exigir(cursor.fetchone() == ('sombra', 'juliani'), 109)

    emitir(0, 1)


def cortar(signum, frame):
    raise Prazo()


raiz = str(settings.BASE_DIR) + '/'


def local_codigo(arquivo, linha):
    if arquivo.startswith(raiz):
        return f'app/{arquivo[len(raiz):]}:{linha}'
    if '/site-packages/' in arquivo:
        return f'{arquivo.split("/site-packages/")[-1]}:{linha}'
    return f'{arquivo.rsplit("/", 1)[-1]}:{linha}'


class LogNumerico(logging.Handler):
    def __init__(self):
        super().__init__(logging.WARNING)
        self.contagem = Counter()

    def emit(self, registro):
        local = local_codigo(registro.pathname, registro.lineno)
        self.contagem[registro.levelno, local] += 1


class SaidaNumerica:
    def __init__(self):
        self.caracteres = 0

    def write(self, texto):
        self.caracteres += len(texto)
        return len(texto)

    def flush(self):
        pass


# Definicoes dos alvos na copia:
ALVOS = (
    ('chamados.services.fio', 'montar_chamados_fio'),             # fio.py:576
    ('chamados.services.explicador', 'por_que_nao_fecha'),         # explicador.py:151
    ('chamados.juizes', 'pergunta_viva'),                         # juizes.py:963
    ('escala.servico_jornada', 'classificar_falta'),              # servico_jornada.py:280
    ('ponto.turnos', 'turnos_do_colab'),                          # turnos.py:1864
    ('chamados.services.disputa_emissao', 'motivo_fora_da_fabrica'), # disputa_emissao.py:845
    ('chamados.services.declaracao_texto', 'propostas_do_chamado'), # declaracao_texto.py:634
    ('chamados.services.materializacao', 'estado_aplicacao_pergunta'), # materializacao.py:983
    ('chamados.juizes', 'classificar_resposta_validacao'),         # juizes.py:2271
    ('chamados.services.desenlace', 'desenlace'),                  # desenlace.py:44
    ('core.respostas', 'render'),                               # app/core/respostas.py:19,205
)

nomes = tuple(nome for _, nome in ALVOS)
originais = {}
embrulhos = {}
usados = Counter()
falhas_fn = Counter()
pilha = []
ativa = None


class Medida:
    def __init__(self):
        self.chamadas = Counter()
        self.consultas = Counter()
        self.tempos = Counter()
        self.sql = Counter()
        self.total_q = 0
        self.ns = 0
        self.bytes = 0


def fabricar(original, nome, endereco):
    @functools.wraps(original)
    def embrulho(*args, **kwargs):
        if ativa is None:
            return original(*args, **kwargs)

        usados[endereco] += 1
        ativa.chamadas[nome] += 1

        quadro = [nome, 0]
        pilha.append(quadro)
        t0 = time.perf_counter_ns()
        terminou = False

        try:
            resultado = original(*args, **kwargs)
            terminou = True
            return resultado
        finally:
            gasto = time.perf_counter_ns() - t0
            pilha.pop()
            ativa.tempos[nome] += gasto - quadro[1]

            if pilha:
                pilha[-1][1] += gasto

            if not terminou and not isinstance(sys.exc_info()[1], Prazo):
                falhas_fn[nome] += 1

    return embrulho


def modulos_da_app():
    for modulo in tuple(sys.modules.values()):
        arquivo = getattr(modulo, '__file__', None)
        if arquivo and arquivo.startswith(raiz):
            yield modulo


def preparar_alvos():
    for modulo, nome in ALVOS:
        original = getattr(importlib.import_module(modulo), nome)
        originais[id(original)] = (original, nome)


def instalar():
    # Captura aliases por identidade, inclusive os reexportados.
    # app/chamados/models.py:5596,5601
    # app/chamados/views.py:26,1010
    # app/chamados/services/fio.py:464,679,689,760
    # app/chamados/templatetags/chamados_tags.py:212,239
    for modulo in modulos_da_app():
        for atributo, valor in tuple(vars(modulo).items()):
            alvo = originais.get(id(valor))
            if alvo is None:
                continue

            original, nome = alvo

            # Mede o render efetivamente usado pelo envelope da rota.
            if nome == 'render' and (
                modulo.__name__, atributo
            ) != ('core.respostas', 'render'):
                continue

            endereco = f'{modulo.__name__}.{atributo}'
            usado = fabricar(original, nome, endereco)

            embrulhos[endereco] = (usado, original)
            setattr(modulo, atributo, usado)

    for modulo, nome in ALVOS:
        exigir(f'{modulo}.{nome}' in embrulhos, 110)


def restaurar():
    por_identidade = {
        id(embrulho): original
        for embrulho, original in embrulhos.values()
    }

    # Restaura tambem aliases importados durante as requisicoes.
    for modulo in modulos_da_app():
        for atributo, valor in tuple(vars(modulo).items()):
            original = por_identidade.get(id(valor))
            if original is not None:
                setattr(modulo, atributo, original)


def origem_sql():
    frame = sys._getframe(1)
    framework = None

    while frame is not None:
        arquivo = frame.f_code.co_filename

        if arquivo.startswith(raiz):
            return local_codigo(arquivo, frame.f_lineno)

        if framework is None and (
            '/django/' in arquivo or '/django_tenants/' in arquivo
        ) and '/django/db/' not in arquivo:
            framework = local_codigo(arquivo, frame.f_lineno)

        frame = frame.f_back

    return framework or '0'


@functools.lru_cache(maxsize=4096)
def forma_sql(sql):
    # SQL anterior a interpolacao dos parametros.
    sql = re.sub(r"'(?:''|[^'])*'", '?', sql)
    sql = re.sub(r'(?<![\w$])\d+(?:\.\d+)?(?![\w$])', '?', sql)
    sql = re.sub(r'\s+', ' ', sql).strip()

    # Agrupa listas IN com numeros diferentes de parametros.
    sql = re.sub(
        r'\bIN\s*\(\s*%s(?:\s*,\s*%s)*\s*\)',
        'IN (?)',
        sql,
        flags=re.IGNORECASE,
    )
    return sql


def contar_sql(execute, sql, params, many, context):
    ativa.total_q += 1
    nome = pilha[-1][0] if pilha else '0'
    ativa.consultas[nome] += 1
    ativa.sql[forma_sql(str(sql)), origem_sql()] += 1

    return execute(sql, params, many, context)


def abrir(client, url, host):
    global ativa
    medida = Medida()
    exigir(not pilha, 111)
    ativa = medida

    try:
        t0 = time.perf_counter_ns()

        with connection.execute_wrapper(contar_sql):
            resposta = client.get(
                url,
                HTTP_HOST=host,
                HTTP_HX_REQUEST='true',
                secure=True,
                follow=False,
            )

        medida.ns = time.perf_counter_ns() - t0

        exigir(resposta.status_code == 200, 2000 + resposta.status_code)
        exigir('HX-Redirect' not in resposta.headers, 112)
        exigir(resposta.wsgi_request.tenant.schema_name == 'juliani', 113)
        exigir(medida.chamadas['montar_chamados_fio'] == 1, 114)
        exigir(medida.chamadas['render'] >= 1, 115)

        medida.bytes = len(resposta.content)
        medida.tempos['0'] = medida.ns - sum(medida.tempos.values())

        exigir(sum(medida.consultas.values()) == medida.total_q, 116)
        exigir(not pilha, 117)
        return medida

    finally:
        ativa = None


def selecionar(Chamado, Pergunta, VIVOS):
    from django.db.models import Count

    # VIVOS: app/chamados/catalogo/motor.py:24
    # Relacoes: app/chamados/models.py:52,3047
    vivos = dict(
        Chamado.objects.filter(status_local__in=VIVOS)
        .order_by().values('colaborador_id')
        .annotate(n=Count('pk')).values_list('colaborador_id', 'n')
    )
    perguntas = dict(
        Pergunta.objects.order_by().values('colaborador_id')
        .annotate(n=Count('pk')).values_list('colaborador_id', 'n')
    )

    universo = [
        (pk, vivos.get(pk, 0), perguntas.get(pk, 0))
        for pk in vivos.keys() | perguntas.keys()
    ]

    pesados = sorted(
        universo, key=lambda x: (-(x[1] + x[2]), x[0])
    )[:20]

    excluidos = {x[0] for x in pesados}

    elegiveis = sorted(
        (x for x in universo if x[1] > 0),
        key=lambda x: (x[1] + x[2], x[0]),
    )

    centro = (len(elegiveis) - 1) / 2
    comuns = [
        x for i, x in sorted(
            enumerate(elegiveis),
            key=lambda par: (abs(par[0] - centro), par[0]),
        )
        if x[0] not in excluidos
    ][:20]

    emitir(1, 1, len(universo), len(pesados))
    emitir(1, 2, len(elegiveis), len(comuns))

    selecionados = (
        [(1, i, x) for i, x in enumerate(pesados, 1)]
        + [(2, i, x) for i, x in enumerate(comuns, 21)]
    )

    # Alternancia para preservar as duas faixas sob o limite de tempo.
    return sorted(selecionados, key=lambda x: ((x[1] - 1) % 20, x[0]))


def escolher_dp():
    from django.contrib.auth import get_user_model
    from django.db.models import Q
    from colaboradores.mixins import conta_de_campo, precisa_trocar_senha

    # app/chamados/views.py:37,48-51
    # app/core/signals.py:89-96
    candidatos = (
        get_user_model().objects.filter(is_active=True)
        .filter(Q(groups__name='dp_rh') | Q(groups__name='dp', is_staff=True))
        .exclude(conta_de_campo(filtro=True))
        .distinct().order_by('is_staff', 'pk')
    )

    usuario = next(
        (u for u in candidatos if not precisa_trocar_senha(u)), None
    )
    exigir(usuario is not None, 118)
    return usuario


def escolher_host():
    from django.http.request import validate_host
    from django_tenants.utils import schema_context
    from tenants.models import Domain

    # app/config/settings/saas.py:94-95,115
    # app/tenants/models.py:27
    with schema_context('public'):
        dominios = list(
            Domain.objects.filter(tenant__schema_name='juliani')
            .order_by('domain').values_list('domain', flat=True)
        )

    validos = [
        d for d in dominios
        if validate_host(d.lower(), settings.ALLOWED_HOSTS)
    ]
    exigir(bool(validos), 119)
    return validos[0]


def medir_pessoa(pk, usuario, host, Followup):
    from django.test import Client
    from django.urls import reverse

    def nao_lidas():
        return Followup.objects.filter(lido_dp_em__isnull=True).count()

    antes = nao_lidas()
    medidas = []

    try:
        # Inclusive force_login e seus signals ficam no rollback.
        # app/core/signals.py:50-56,76-89
        with transaction.atomic():
            with connection.cursor() as cursor:
                restante = max(1, int((220 - segundos()) * 1000))
                cursor.execute(
                    "SELECT set_config('statement_timeout', %s, true)",
                    [str(restante)],
                )

            client = Client(raise_request_exception=True)
            client.force_login(usuario)

            # app/chamados/urls.py:50
            url = reverse('chamados:modal_fio', args=[pk])

            for i in range(4):
                if segundos() >= 220:
                    raise Prazo()

                # Repete o GET a partir do mesmo estado de leitura.
                # app/chamados/views.py:1006
                # app/chamados/services/nota.py:132-139
                with transaction.atomic():
                    medida = abrir(client, url, host)
                    transaction.set_rollback(True)

                if i > 0:
                    medidas.append(medida)

            transaction.set_rollback(True)

    finally:
        connection.set_schema('juliani')
        depois = nao_lidas()
        emitir(7, antes, depois)
        exigir(antes == depois, 120)

    return medidas


def relatorio(concluidas, tabelas):
    consultas = Counter()

    for grupo in (1, 2):
        pessoas = [x for x in concluidas if x[0] == grupo]
        amostras = [m for _, _, _, _, ms in pessoas for m in ms]

        for _, numero, vivos, perguntas, ms in pessoas:
            emitir(
                f'p{numero:02d}', grupo, vivos, perguntas,
                round(median(m.ns for m in ms) / 1e6, 2),
                median(m.total_q for m in ms),
                median(m.bytes for m in ms),
            )

        emitir(
            3, grupo, len(pessoas), len(amostras),
            round(sum(m.ns for m in amostras) / 1e6, 2),
            sum(m.total_q for m in amostras),
            sum(m.bytes for m in amostras),
        )

        for nome in (*nomes, '0'):
            emitir(
                4, grupo, nome,
                sum(m.chamadas[nome] for m in amostras),
                sum(m.consultas[nome] for m in amostras),
                round(sum(m.tempos[nome] for m in amostras) / 1e6, 2),
            )

        for medida in amostras:
            consultas.update(medida.sql)

    frequencias = Counter()
    origens = defaultdict(Counter)

    for (sql, origem), n in consultas.items():
        frequencias[sql] += n
        origens[sql][origem] += n

    for posicao, (sql, n) in enumerate(frequencias.most_common(10), 1):
        encontradas = sorted(
            set(re.findall(r'\b\w+\b', sql)) & tabelas
        )
        emitir(5, 0, posicao, n, *(encontradas or ['0']))

        for origem, ocorrencias in origens[sql].most_common():
            emitir(5, 1, posicao, ocorrencias, origem)

    nunca = sorted(set(embrulhos) - set(usados))
    emitir(6, 0, len(nunca))
    for endereco in nunca:
        emitir(6, 1, endereco)

    for nome, n in sorted(falhas_fn.items()):
        emitir(9, 3, nome, n)


def executar():
    conferir_sombra()

    from django.apps import apps
    from django.urls import reverse
    from chamados.models import ChamadoColaborador, PerguntaDisputa, FollowupChamado
    from chamados.catalogo.motor import VIVOS
    from core.observ import engolidos

    host = escolher_host()
    usuario = escolher_dp()
    selecionados = selecionar(ChamadoColaborador, PerguntaDisputa, VIVOS)

    tabelas = {
        m._meta.db_table for m in apps.get_models(include_auto_created=True)
    }

    def nao_lidas():
        return FollowupChamado.objects.filter(lido_dp_em__isnull=True).count()

    antes = nao_lidas()
    engolidos_antes = engolidos()['total']

    # Carrega os modulos das rotas antes de examinar os aliases.
    reverse('chamados:modal_fio', args=[0])
    preparar_alvos()

    concluidas = []
    limite = 0

    try:
        for grupo, numero, (pk, vivos, perguntas) in selecionados:
            if segundos() >= 180:
                limite = 1
                break

            instalar()

            medidas = medir_pessoa(pk, usuario, host, FollowupChamado)
            concluidas.append((grupo, numero, vivos, perguntas, medidas))

    except Prazo:
        limite = 2

    finally:
        restaurar()
        connection.set_schema('juliani')
        depois = nao_lidas()
        emitir(7, 0, antes, depois)
        exigir(antes == depois, 121)

    relatorio(concluidas, tabelas)

    novos_engolidos = engolidos()['total'] - engolidos_antes
    emitir(9, 4, novos_engolidos)
    emitir(8, len(concluidas), limite, round(segundos() * 1000))

    exigir(not falhas_fn and novos_engolidos == 0, 122)


# app/config/settings/saas.py:119-170
# Substitui os destinos de log por contagens em memoria.
# app/core/observ.py:73-82
log = LogNumerico()
captura = SaidaNumerica()
loggers = [logging.getLogger()] + [
    l for l in logging.Logger.manager.loggerDict.values()
    if isinstance(l, logging.Logger)
]
configuracao = [(l, l.handlers[:], l.propagate) for l in loggers]

for logger in loggers:
    logger.handlers = [log] if logger is logging.getLogger() else []
    logger.propagate = logger is not logging.getLogger()

sinal_anterior = signal.signal(signal.SIGALRM, cortar)
signal.setitimer(signal.ITIMER_REAL, max(0.001, 220 - segundos()))

try:
    with redirect_stdout(captura), redirect_stderr(captura):
        executar()

except Prazo:
    emitir(8, 0, 2, round(segundos() * 1000))
    raise SystemExit(124) from None

except Falha as erro:
    emitir(9, 0, erro.args[0])
    raise SystemExit(1) from None

except Exception as erro:
    emitir(9, 0, 999)
    for frame, linha in traceback.walk_tb(erro.__traceback__):
        emitir(9, 1, local_codigo(frame.f_code.co_filename, linha),
               frame.f_code.co_name)
    raise SystemExit(1) from None

finally:
    signal.setitimer(signal.ITIMER_REAL, 0)
    signal.signal(signal.SIGALRM, sinal_anterior)

    for (nivel, local), quantidade in sorted(log.contagem.items()):
        emitir(9, 2, nivel, quantidade, local)

    emitir(9, 5, captura.caracteres)

    for logger, handlers, propagate in configuracao:
        logger.handlers = handlers
        logger.propagate = propagate
```

1. Entrada direta na sombra já provisionada: `python manage.py tenant_command shell --schema=juliani < sonda_fio40.py`. O `--rodar` consulta a produção e grava arquivos, conforme `bin/sombra.sh:138-146,618-628`.
2. `0` confirma banco, servidor e tenant. `app/config/settings/sombra.py:29-65`.
3. `1` informa faixa, população elegível e selecionados. Peso = vivos + todas as perguntas. `app/chamados/catalogo/motor.py:24`, `app/chamados/models.py:3047`.
4. `pNN` informa faixa, vivos, perguntas, mediana em milissegundos, consultas e bytes.
5. `3` totaliza pessoas, aberturas medidas, milissegundos, consultas e bytes. `4` apresenta chamadas, consultas próprias e milissegundos próprios por função. Função `0` é o restante.
6. `5` apresenta as dez formas SQL mais frequentes, tabelas e origens. `6` identifica os embrulhos nunca acionados.
7. `7` comprova a contagem de não lidas antes e depois. `8` informa pessoas concluídas, motivo de parada e duração. `9` registra falhas e ocorrências de observabilidade.
8. Disponibilidade de usuário DP elegível e quantidade de pessoas em cada faixa [nao verificado].
9. Duração efetiva, interrupção de operações bloqueantes e consultas internas executadas diretamente pelo driver [nao verificado].
10. Sonda entregue por leitura estática, com execução e resultados ainda [nao verificado].

## 30/12 04:22 · sessao ffc894447f07 · GESTAO-DE-CAMPO-PAGINA-UNICA-F3 · verificador · origem=Code

RESUMO: achado | bloqueia 4 | lista 7 | proximo: corrigir os quatro bloqueios e voltar à leitura | onde: app/templates/core/partials/_supervisores_script.html:331

## Bloqueios de pouso [nao verificado]

### B1 — Número errado na gaveta do supervisor

**Caminho de produção:** clicar no + de um posto e, enquanto o POST está em trânsito, abrir a gaveta do supervisor destinatário. A gaveta pode carregar a quantidade anterior de postos e pessoas.

Quando a gravação termina, a página atualiza seus quadros e o Dia a dia da gaveta, mas a carga no cabeçalho da gaveta permanece antiga.

- Entrada durante a gravação permitida em `app/templates/core/partials/_supervisores_script.html:430`.
- Atualização da página em `app/templates/core/partials/_supervisores_script.html:366`.
- Atualização somente da atividade em `app/templates/core/partials/_supervisores_script.html:666`.
- Números apresentados em `app/templates/core/partials/_supervisor_gaveta.html:6`.

**Conserto:** atualizar também a carga da gaveta aberta ao concluir a fila, respeitando sua identidade de abertura e a data escolhida. Provar com POST retido e abertura da gaveta antes da resposta.

### B2 — Clique recebido e descartado

**Caminho de produção:** clicar em três + sucessivos. Assim que o primeiro termina, aparece Desfazer. Se o usuário clicar nele enquanto o segundo estiver em trânsito, o clique chega a `gravar()` e é descartado silenciosamente.

O mesmo ocorre com um + de posto durante a espera pela habilitação de uma conta.

- Exposição do Desfazer em `app/templates/core/partials/_supervisores_script.html:148`.
- Aviso intermediário da fila em `app/templates/core/partials/_supervisores_script.html:372`.
- Descarte em `app/templates/core/partials/_supervisores_script.html:163` e `:332`.
- Habilitação mantém `gravando` durante a operação em `app/templates/core/partials/_supervisores_script.html:384`.

**Conserto:** enfileirar os atos compatíveis e desabilitar explicitamente os incompatíveis enquanto estiverem indisponíveis. Provar que nenhum controle oferecido perde seu clique.

### B3 — Página aberta durante o pouso [nao verificado]

**Caminho de produção:** alguém mantém a página antiga aberta, ocorre a publicação e essa página pede uma releitura ou abre a gaveta do supervisor.

O JavaScript antigo espera os moldes, controles e listas retirados pelo F3. O HTML novo já não os fornece. A página antiga pode ficar inutilizável após receber a releitura. O caminho está demonstrado pelas remoções do x_2 e pela substituição integral do conteúdo em `app/templates/core/partials/_supervisores_script.html:271`.

Há também a combinação inversa durante a subida. Com template novo e view antiga, `pode_editar` não existe e os controles de edição desaparecem. `app/templates/core/partials/_supervisores_quadros.html:25`, `:31`, `:55`.

**Conserto:** compatibilizar a passagem entre as duas versões e provar página antiga aberta, releitura posterior e template novo servido pelo código anterior, nas duas cascas.

### B4 — Dúvida de segurança no arrasto durante releitura

**Caminho de produção:** começar a arrastar um posto enquanto uma releitura está pendente. A releitura pode substituir o elemento que originou o arrasto. O estado `arrastado` permanece guardado e a limpeza depende do `dragend` chegar à raiz.

Um arrasto posterior pode encontrar esse estado antigo. A entrega do evento pelo navegador quando a origem foi retirada do DOM está **[nao verificado]**.

- Substituição do conteúdo em `app/templates/core/partials/_supervisores_script.html:271`.
- Estado e aceitação do arrasto em `app/templates/core/partials/_supervisores_script.html:483`.
- Gravação e limpeza em `app/templates/core/partials/_supervisores_script.html:496` a `:518`.

**Conserto:** invalidar o arrasto ao substituir seu conteúdo e conferir, no `drop`, a identidade do arrasto iniciado pela própria tela. Pela regra do aval, a dúvida sobre mudança involuntária de dono segura o pouso. [nao verificado]

## Os doze itens do aval

| Item | Resultado | Conferência |
|---|---|---|
| 1. Supervisores | **DIFERE** | Escolha inicial, nome, conta, carga, barra e seta implementados. A situação de afastamento tem uma lacuna descrita na lista L1. `app/templates/core/partials/_supervisores_linha.html:2`, `app/templates/core/partials/_supervisores_script.html:34` e `:54`. |
| 2. Postos dele | **DIFERE** | Praça, empresa, pessoas, retirada e contadores presentes. A carga da gaveta pode ficar desatualizada conforme B1. `app/templates/core/partials/_supervisores_moldes_postos.html:2`, `app/templates/core/partials/_supervisores_script.html:39` e `:59`. |
| 3. Postos | **DIFERE** | Duas pílulas, busca por empresa, filtro, Vincular N, ordenação dos vazios e contagem dos achados implementados. Entrada antiga tem a divergência L2. `app/templates/core/partials/_supervisores_script.html:36` a `:70`. |
| 4. Arrastar | **DIFERE** | Posto e praça, destinos iluminados e equivalentes por botão. B4 pendente. `app/templates/core/partials/_supervisores_script.html:475` a `:518`. |
| 5. Gaveta do posto | **CUMPRE** | Usa a gaveta existente e conserva a exigência das duas permissões. `app/core/views_painel_campo.py:130`, `app/templates/core/partials/_supervisores_script.html:444`. |
| 6. Rapidez | **DIFERE** | A fila atualiza os postos após confirmação e realiza releitura posterior. B2 e L3 pendentes. `app/templates/core/partials/_supervisores_script.html:331` a `:379`. |
| 7. Confirmar e desfazer | **DIFERE** | Confirmação acima de 20, nome, quantidade e aviso presentes. Desfazer pode perder clique conforme B2. `app/templates/core/partials/_supervisores_script.html:337`, `:372` e `:447`. |
| 8. Habilitar e + | **DIFERE** | Superusuário, ato atômico, revisão, trilha, confirmação e nova pergunta implementados. Divergências de apresentação em L1 e L4. `app/core/views_supervisao_campo.py:204` e `:223`, `app/colaboradores/services/contas_setores.py:434`. |
| 9. Quem só vê | **CUMPRE** | Controles condicionados às permissões e servidor com recusa própria. `app/templates/core/partials/_supervisores_moldes_postos.html:2`, `app/core/views_supervisao_campo.py:194` e `:224`. |
| 10. Gaveta do supervisor | **DIFERE** | Mantém identificação, conta, números, última atividade, Dia a dia, PDF e Passar. B1 pendente. `app/templates/core/partials/_supervisor_gaveta.html:1` a `:26`. |
| 11. Barra | **CUMPRE** | Supervisores, Sem acesso, Postos sem supervisor, Histórico e Contas. Contas restrito ao superusuário. `app/core/views_painel_campo.py:49` a `:65`. |
| 12. Cara da casa | **CUMPRE** na estrutura | Classes da casa, três colunas e quebra abaixo de 900 px. A apresentação real nas três larguras consta dos testes fornecidos. `app/templates/core/partials/_supervisores_quadros.html:8` a `:22`, `app/core/tests/test_smoke_supervisao_campo.py:471`. |

## Conferências adicionais

**1. Dono de posto — CUMPRE a porta.** Continua passando pelo escritor `_executar_supervisao`, com trava dos postos, conferência do dono visto, elegibilidade do destinatário e trilha. Pedidos concorrentes cujo dono mudou são recusados. Desfazer confere também o último ato. A dúvida de arrasto está em B4. `app/colaboradores/services/estrutura.py:245` a `:264`, `:289` a `:339`.

**2. Três + seguidos — CUMPRE a sequência ordinária.** Os três pedidos distintos entram na fila em ordem. Se o segundo for recusado, o terceiro independente continua. Na falha de rede, o resultado daquele pedido é declarado desconhecido e pedidos envolvendo o mesmo posto são cancelados até nova leitura. Uma leitura anterior é descartada por número de série ou fila ocupada. `app/templates/core/partials/_supervisores_script.html:247`, `:331` a `:379`. O teste cobre três cliques programáticos e uma leitura atrasada em `app/core/tests/test_smoke_supervisao_campo.py:1445`.

**3. Números — CUMPRE a repartição.** Os três conjuntos são disjuntos e cobrem o universo filtrado. A barra utiliza o universo integral.

- Pelo dado fornecido, 216 postos ativos menos cinco com dono resultam em 211 sem supervisor. A distribuição atual por supervisor está **[nao verificado]**.
- Inativos ficam fora. `app/core/views_supervisao_campo.py:25`.
- Praça é FK obrigatória no modelo. A existência de anomalia na base de produção está **[nao verificado]**. `app/colaboradores/models.py:232`.
- Dono desligado é excluído da leitura de donos. O posto aparece sem supervisor quando não houver outro vínculo válido. `app/colaboradores/services/estrutura.py:234`.
- Busca e praça filtram os conjuntos do meio e da direita. `app/templates/core/partials/_supervisores_script.html:36` a `:57`.

**4. Conta — CUMPRE o escritor e a atomicidade.** A revisão é conferida sob trava. O código previsto não consome número. Criação, vínculo, trilha e avanço de revisão participam da transação. A recusa final desfaz o ato inteiro. `app/colaboradores/services/contas_setores.py:137`, `:214` a `:235`, `:406` a `:452`.

- Conta bloqueada é reativada com o mesmo código.
- Férias, afastamento e desligamento são recusados na habilitação.
- Conta interna e conta de campo podem coexistir por espécie.
- Dois pedidos com a mesma revisão resultam em uma criação e uma recusa.
- Código ocupado durante a confirmação provoca nova pergunta.

`app/colaboradores/models.py:690` a `:695`, `app/colaboradores/services/contas_setores.py:434` a `:452`, `app/templates/core/partials/_supervisores_script.html:388` a `:398`.

**5. Quem só vê — CUMPRE.** Atribuir, tirar, desfazer e passar compartilham a exigência de `editar_gestao_de_campo`. Habilitar possui exigência adicional de superusuário ativo. `app/core/views_supervisao_campo.py:185` a `:201`, `:223` a `:225`, `app/colaboradores/mixins.py:348`.

**6. Passar e Dia a dia — CUMPRE a porta.** Passar usa todos os postos da fotografia integral e conserva a confirmação de hoje. Se o supervisor ganhou outro posto, a transação é recusada inteira. `app/templates/core/partials/_supervisores_script.html:404`, `app/core/views_supervisao_campo.py:166` a `:182`.

O caso F2 consta do BACKLOG. O novo teste retém a resposta do Dia a dia, transfere os dois postos e exige duas linhas adicionais. A leitura antiga é invalidada. `app/docs/BACKLOG.md:3086`, `app/core/tests/test_smoke_supervisao_campo.py:615` a `:656`, `app/templates/core/partials/_supervisores_script.html:559` a `:579`.

**7. Gaveta do posto — CUMPRE.** No diff fornecido, as alterações são da volta retirada. O cadastro continua chamando a mesma função com dois argumentos. `app/templates/colaboradores/partials/_gaveta_posto_script.html:26`, `app/templates/colaboradores/partials/_postos_tabela.html:14`, `app/core/tests/test_smoke_gaveta_do_posto.py:256`.

**8. Endereços — DIFERE conforme L2.** Preserva `aba`, `posto`, `q`, `praca`, `estado`, `dia`, `parcial`, `app`, além da navegação histórica com `dia_lista` e `q_lista`. Configurações e o atalho do situacional continuam apontando para Gestão de campo. `app/core/views_painel_campo.py:98` a `:131`, `:182` a `:193`, `app/core/views_supervisao_campo.py:89`, `app/templates/core/config/hub.html:16`, `app/colaboradores/views.py:2881`.

**9. Consultas — CUMPRE pela leitura estática.** Postos, donos, equipes, ligações e afastamentos são carregados em lote. A releitura posterior usa essa mesma página. Existem testes de quantidade constante. `app/core/views_supervisao_campo.py:23` a `:85`, `app/colaboradores/services/gaveta_posto.py:28`, `app/core/tests/test_supervisao_campo.py:412` e `:804`.

**10. Subida — FALTA.** B3.

**11. Testes — DIFERE.** As trocas dos seletores antigos e a retirada de testes exclusivos das funções removidas são justificadas. A cobertura de regras ainda vigentes perdeu força em pontos indicados na lista L7. [nao verificado]

**12. L-111 e teto — DIFERE na limpeza residual.** A volta da gaveta foi retirada e a lápide 84 atualizada. `app/docs/LAPIDES.md:1071` a `:1076`.

Minha contagem manual das linhas adicionadas nos anexos foi de **400 linhas de produto**, incluindo seis de documentação, e **469 de teste**. Ambas abaixo dos tetos de 450 e 500. A conferência exata por Git está **[nao verificado]**, pois a cópia fornecida não contém o repositório `.git`. [nao verificado]

## Lista da obra — sete itens

1. **L1 — Afastamento na linha.** Com afastamento reconhecido pelo juiz, situação cadastral ativa e conta de campo ativa, `carga.situacao` pode indicar Afastado enquanto `carga.motivo` está vazio. O template omite a situação. Exibi-la independentemente, preservando a regra vigente de recebimento. `app/core/views_supervisao_campo.py:75` a `:80`, `app/colaboradores/services/estrutura.py:437`, `app/templates/core/partials/_supervisores_linha.html:5`.
2. **L2 — Lado inicial antigo.** O endereço `estado=com` pode terminar em Sem supervisor pela troca automática, inclusive sem busca. `app/templates/core/partials/_supervisores_script.html:8` e `:41`.
3. **L3 — Passar e Desfazer aguardam leitura completa.** Ambos ainda passam por `gravar()`, que espera `reler()` antes de concluir a atualização. `app/templates/core/partials/_supervisores_script.html:162` a `:202`.
4. **L4 — Habilitar na busca.** O botão de resultado de uma pessoa bloqueada mostra nome e código, sem o rótulo Habilitar solicitado. `app/templates/core/partials/_supervisores_script.html:463` a `:468`.
5. **L5 — Resíduos de apresentação.** Seletores da antiga lista de postos da gaveta e atributos escritos sem consumidor identificado permanecem. `app/templates/core/partials/_supervisores_quadros.html:16` a `:17`, `app/templates/core/partials/_supervisores_script.html:50` e `:103`.
6. **L6 — Registro da obra.** A linha própria F3 solicitada pelo aval não foi localizada no BACKLOG da cópia. `app/docs/BACKLOG.md:3085` a `:3087`.
7. **L7 — Cobertura de testes.** O caso completo e os três + usam cliques programáticos. O caso com mouse e teclado reais agora verifica principalmente a abertura e o fechamento da gaveta. Também falta recolocar a prova de transferência com múltiplos donos e Desfazer na página nova, retirada junto com os testes da gaveta antiga. `app/core/tests/test_smoke_supervisao_campo.py:180`, `:728` e `:1445`.

## Proibido e Pronto

O diff de produto fornecido conserva o escritor de postos e a elegibilidade vigente, restringe a gravação nova à habilitação de contas e não apresenta migration nem alteração no aplicativo, ponto, folha ou escala. `app/core/views_supervisao_campo.py:148` a `:201`, `app/colaboradores/services/contas_setores.py:434`.

**PRONTO — FALTA.** Além dos quatro bloqueios, a medida clique–mudança com os postos reais, a suíte inteira, a identidade dos donos antes e depois do pouso e o AVISO AO RONALD estão **[nao verificado]**. O anexo x_4 relata a aprovação dos grupos de testes e a detecção dos defeitos plantados, incluindo q01 e v12 após as complementações. [nao verificado]

A verificação foi somente de leitura. Nenhum teste foi executado, nenhum arquivo foi alterado e nenhum ambiente de produção foi consultado. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 04:19 · sessao 941fa0b46495 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: RED-CERTO na sessão | onde: app/chamados/tests/test_central_rapida.py:156

B1 a B8 implementados na cópia. Órfãos retirados e `atribuido_a` incluído na consulta da lista detalhada (`app/chamados/services/painel.py:102`).

**Teto conferido** por `git diff --numstat e5ee05243`:

| Grupo | Entradas | Saídas | Teto | Saldo |
|---|---:|---:|---:|---:|
| Produto | 348 | 441 | 350 | 2 |
| Testes | 450 | 34 | 450 | 0 | [nao verificado]

`git diff --check` sem ocorrências. HEAD continua em `f10e3098a1e0ceaabe2c725cc0a55a3a7bad9ebc`.

### Defeitos a plantar

| Decisão | Arquivo e troca literal do mutante | Teste que deve cair | [nao verificado]
|---|---|---|
| B1 | `app/chamados/services/painel.py:240` — trocar `if v not in FORA_DA_LISTA_PADRAO` por `if v and v not in FORA_DA_LISTA_PADRAO`. | `test_central_rapida.py:156` |
| B2 | `app/chamados/services/nota.py:94` — trocar `origem_mensagem_dp=origem_mensagem_dp` por `origem_mensagem_dp=origem_mensagem_dp if autor_tipo == 'dp_rh' else None`. | `test_central_rapida.py:176` e `test_origem_mensagem_dp.py:71` |
| B3 | `app/templates/chamados/painel_gestao.html:368` — recolocar `&& JSON.parse(evt.detail.xhr.getResponseHeader('HX-Trigger') \|\| '{}').showToast?.tipo !== 'erro'` na condição. | `test_smoke_central_limpa.py:135` |
| B4 | `app/core/management/commands/lavrar_badge_navbar.py:94` — trocar `'lavrado_em': lido_em` por `'lavrado_em': timezone.now()`. | `test_central_rapida.py:120` |
| B5 | `app/chamados/views_arquivar.py:202` — restaurar a condição anterior `bool(ch.silenciado_ate and ch.silenciado_ate > agora or ch.via_encerramento == VIA_COMPETENCIA_TRANCADA)` e retirar o bloco `elif not ch.silenciado_ate:` da linha 91. | `test_smoke_central_limpa.py:37` e `:154` |
| B6 | `app/templates/chamados/partials/_lista_chamados.html:44` — retirar `; filtrarPorColab({{ c.colaborador.pk }},'{{ c.colaborador.nome\|escapejs }}')`. | `test_smoke_central_limpa.py:109` |
| B7 | `app/templates/chamados/partials/_busca_arquivados.html:88` — trocar `if (typeof atualizarListaCentral === 'function') atualizarListaCentral();` por `atualizarListaCentral();`. | `test_smoke_central_limpa.py:37` |
| B8 | `app/chamados/services/painel.py:118` — retirar `f_q = (f_q or '').strip()`. | `test_central_rapida.py:80` e `:156` |

### Ressalvas

- B2 declara `pessoa` nas duas portas de resposta, conforme o limite autorizado (`app/api/views.py:994` e `app/chamados/views.py:1268`). A resposta livre legada conserva a origem vazia (`app/chamados/services/acoes_chamado.py:355`).
- B7 inclui a ativação do script pelo primeiro gesto da gaveta, pois o carregador existente insere o parcial por `innerHTML` (`app/templates/core/_drawer_generico.html:34`, `app/templates/chamados/partials/_busca_arquivados.html:4`).
- Execução dos testes, motivo efetivo dos REDs, mutantes, tempos e fotos da prova B9: **[nao verificado]**. Cabe à sessão e ao verificador certificar. [nao verificado]

LEI-AKITA: origem=app/chamados/services/painel.py:233, testemunha=partição por verbo e followup gravado, RED=app/chamados/tests/test_central_rapida.py:156, quem-mais-le=app/chamados/views_cobrar.py:174 e app/core/management/commands/lavrar_badge_navbar.py:40, juizes novos=0, padrao=Single Source of Truth.

PERGUNTAS DE LEI: 0

## 30/12 04:17 · sessao 779d7f3589d9 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | proximo: medir o GET real do modal e alimentar os juizes em lote | onde: app/chamados/services/fio.py:576

A Central abre `modal_fio_colaborador`, que julga os chamados individualmente. A casa já dispõe de alimentação em lote para parte substancial desses julgamentos, inclusive o C6, a falta, o vínculo e os turnos. O caminho recomendado é aproveitar essa alimentação e eliminar as leituras redundantes. `app/chamados/views.py:995-1017`, `app/chamados/juizes.py:2870-2894`.

Há uma diferença importante entre a medida de setembro e esta cópia. O selo atual do modal tem teto de 1.238 consultas, reduzido de 2.837 pela DIA-DA-BATIDA-JUIZ-UNICO. As 588 consultas do fio de 27 chamados precisam ser medidas novamente antes da construção. `app/chamados/tests/test_selo_teto_modal.py:183-187`, `x_1_linha.md:1`.

## 1. O caminho

**Porta real da Central.** O clique executa `abrirFio`, que busca `/modal/<colaborador_id>/`, recebe HTML e o insere no painel. A página completa `fio_colaborador.html` tem outra rota. `app/templates/chamados/painel_gestao.html:535-591`, `app/chamados/urls.py:24`, `app/chamados/urls.py:50`.

### Ordem da abertura

| Ordem | Função | Frequência e consultas explícitas |
|---|---|---|
| 1 | `_is_gestor`, `get_object_or_404` | Uma vez. Até 1 consulta de grupos e 1 de Colaborador. `app/chamados/views.py:48-51`, `:998-1002` |
| 2 | `nota.marcar_lidas` | Uma vez. 1 UPDATE de FollowupChamado. `app/chamados/views.py:1006`, `app/chamados/services/nota.py:132-139` |
| 3 | `montar_chamados_fio` | Uma vez. Chamados, followups e autores em três leituras quando presentes. `app/chamados/services/fio.py:576-602` |
| 4 | `carga_dos_cartoes_do_fio` | Uma vez. Disputas, perguntas, decisões e eleição por destino. Até 4 consultas explícitas da carga principal. `app/chamados/services/fio.py:137-194`, `:303-315`, `:336-448` |
| 5 | `marcos_do_lote` | Uma vez. 2 Batida, 1 CelulaDia, 2 PerguntaDisputa. `app/chamados/veredito_lavrado.py:151-214` |
| 6 | Carga das disputas externas eleitas | Até 2 consultas para todo o fio. `app/chamados/services/fio.py:615-623` |
| 7 | Montagem dos cartões | Uma volta por chamado, com os julgamentos abaixo. `app/chamados/services/fio.py:624-719` |
| 8 | `anotar_para_o_admin` | Uma vez. Julga as candidatas e lê PerguntaNoAparelho em 1 SELECT, se necessário. `app/chamados/services/pergunta_no_aparelho.py:59-76` |
| 9 | `insumos_em_regularizacao` e projeção O318 | Uma leitura de grade por dia distinto candidato, perguntas e decisões em até 2 consultas para os fatos. `app/chamados/services/declaracao_texto.py:595-631`, `app/chamados/services/fio.py:731-760` |
| 10 | `creditos_perguntas`, filhos vivos, `desenlace` | Crédito em lote, leitura dos filhos e julgamento de órfão por chamado vivo. `app/chamados/services/raiox.py:72-188`, `app/chamados/services/fio.py:762-785` |
| 11 | Partição das perguntas vivas | Uma passagem final sobre os chamados. Sem consulta própria. `app/chamados/services/fio.py:792-795` |
| 12 | Contadores e contexto | Órfão novamente por chamado, três contagens SQL, mapa de cores, proposta, ficha e permissões. `app/chamados/views.py:1015-1077` |
| 13 | `resposta_render` | Renderização do molde, incluindo os julgamentos chamados pelos filtros do template. `app/core/respostas.py:195-208` |

### O trabalho que multiplica

Os números abaixo são contagens estáticas dos ramos explícitos. O total efetivo por função depende dos dados e das relações já carregadas.

| Função | Repetição | Trabalho por volta |
|---|---|---|
| `por_que_nao_fecha` | Por disputa distinta | 1 SELECT de Batida bruta para disputa datada. Até 2 consultas adicionais de perguntas e decisões para disputa fechada. Depois julga as perguntas e o fechamento. `app/chamados/services/explicador.py:151-183`, `app/chamados/services/fio.py:690-704` |
| `pergunta_viva` | Por pergunta | Tranca, célula, resposta, falta e testemunha, conforme o estado. Há memo por instância. O comentário histórico registra 8 consultas no ramo da falta. `app/chamados/juizes.py:963-1006`, `:1622-1720` |
| `classificar_falta` | Por pergunta ou dia julgado | Até 1 célula inicial, 1 ausência, leitura de célula/vínculo vigente e até duas chamadas de turno. Estimativa avulsa de 6–11 consultas [nao verificado]. `app/escala/servico_jornada.py:249-273`, `:280-406` |
| `turnos_do_colab` | Por janela pedida | 1 Batida quando o histórico está vazio. Com batidas, acrescenta 1 CelulaDia e 1–2 EscalaColaborador. `app/ponto/turnos.py:3168-3228` |
| `motivo_fora_da_fabrica` | Por chamado | Pode ler célula, dia do fato, existência de pergunta e consultar turnos em torno do dia. O modal pode pagar duas vezes o mesmo julgamento. `app/chamados/services/disputa_emissao.py:786-814`, `:845-894` |
| `propostas_do_chamado` | Por chamado de furo com data | 1 Followup redundante. Havendo hora, lê grade e, por fato casado distinto, perguntas e decisões em 2 consultas. `app/chamados/services/declaracao_texto.py:634-684` |
| `estado_aplicacao_pergunta` | Por pergunta | Para hora respondida e ainda sem carimbo, consulta tranca, slot, batida existente e vizinhança. Só a vizinhança custa 2 consultas. A busca de batida existente custa 1–2. `app/chamados/services/materializacao.py:983-1088`, `:96-128`, `:1096-1107` |
| `classificar_resposta_validacao` | Por pergunta durante o render | Quando falta marco no contexto, lê EscalaColaborador e TipoEscala. O filtro já compartilha classificação e frase. `app/chamados/juizes.py:2117-2215`, `:2271-2290`, `app/chamados/templatetags/chamados_tags.py:171-225` |
| `data_do_fato_de` | Três acessos por pergunta | Memo por instância. Destino carregado custa zero; fallback ao container pode consultar ChamadoColaborador e sua célula. `app/chamados/services/fio.py:40-96` |
| `perguntas_corrigiveis` | Por disputa com reabertura exibida | Até 2 consultas de perguntas/decisões, 1 COUNT e o julgamento das candidatas. A tag já memoriza por disputa. `app/chamados/juizes.py:1989-1996`, `app/chamados/templatetags/chamados_tags.py:253-271` |

A conta total por volta, incluindo relações lazily carregadas, precisa da sonda [nao verificado].

## 2. O que já lê em lote

| Insumo | Alimentação existente | Quem usa e relação com o juiz |
|---|---|---|
| Células | `celulas_do_periodo`, 1 consulta | Propositor e cargas de jornada. `grade_da_celula` aceita células prontas e executa o mesmo corpo. `app/escala/alimentacao.py:54-83`, `app/escala/services/leitor_celula.py:494-607` |
| Vínculos | `escalas_do_periodo_por_colab`, até 2 consultas; `vinculo_do_dia`, zero | A função singular delega à plural. A seleção do vínculo pertence ao mesmo juiz. `app/escala/alimentacao.py:111-169`, `:248-307` |
| Batidas apuráveis e turnos | `CargaDaJanela` | Alimenta o mesmo carregador usado por `turnos_do_colab`. `app/ponto/turnos.py:1864-1884`, `:3154-3247`, `:3309-3427` |
| Vitalidade e testemunhas | `carga_da_vida`, `perguntas_vivas_em_lote` | Resolver, Gestão de Campo, tarefa do dia e calendário. Executa o próprio C6 com alimentação e relógio explícito. `app/chamados/services/carga_pergunta_viva.py:67-196`, `app/chamados/juizes.py:2722-2738`, `:2870-2894` |
| Dia do fato | `dias_do_fato` | Resolver, painel, propositor e demais leitores. Implementa em lote os degraus do dia do chamado; é necessário manter sua paridade com o unitário. `app/chamados/juizes.py:92-145`, `:197-267` |
| Mensagens | `prefetch_related('followups__autor_user')` | O fio já carrega. O painel percorre os followups carregados. A proposta de texto faz nova consulta. `app/chamados/services/fio.py:597`, `app/chamados/services/painel.py:362-380`, `app/chamados/services/declaracao_texto.py:651` |
| Perguntas e decisões | `carga_dos_cartoes_do_fio`, `disputas_do_chamado_em_lote` | Fio, janela do colaborador e portas de correção. Eleição unitária delega à função em lote. `app/chamados/services/fio.py:121-194`, `:303-448` |
| Catálogo | `MOTIVOS` e catálogo de ausências | O primeiro é consultado diretamente pelos leitores. O segundo já possui cache e invalidação no cadastro. `app/chamados/utils.py:40-53`, `app/ponto/catalogo/ausencias.py:263-286` |

**O que falta.** A conversa precisa fornecer esses insumos ao explicador, ao julgamento de órfão e aos leitores por pergunta, reaproveitando as mesmas instâncias e o mesmo instante da consulta. `app/chamados/services/fio.py:624-719`, `:762-785`.

Uma ressalva relevante. O explicador usa batidas **brutas** para determinados textos de diagnóstico. A testemunha do espelho usa o universo apurável. É necessário alimentar cada leitura com seu universo atual para preservar as frases. `app/chamados/services/explicador.py:47-80`, `:171-176`, `app/chamados/services/materializacao.py:1096-1107`.

## 3. Quem mais lê

Censo dos chamadores de produção encontrados pelos nomes e aliases das quatro funções do MODAL-LOTE.

- **Explicador.** O consumidor direto de `por_que_nao_fecha` é o montador do fio. O próprio explicador também chama a testemunha de aplicação e o diagnóstico de desvio. `app/chamados/services/fio.py:701`, `app/chamados/services/explicador.py:129`, `:201`.
- **Colaborador.** Chamados no aplicativo/PWA, janela de chamados e formulários de Avisos. `app/chamados/views.py:671`, `:701`, `app/chamados/services/janela_colab.py:98`, `app/chamados/services/fio.py:547-573`.
- **API.** Leitores de vitalidade, disponibilidade e projeções. `app/api/views.py:334`, `:1083`, `:2499`, `:2611`, `app/api/views_core.py:315`, `app/api/views_mensageria.py:559`, `app/api/foto_recebida.py:126`.
- **Resolver e Gestão de Campo.** Usam carga de vitalidade, dia do fato e disponibilidade das portas do fio. `app/chamados/services/resolver_caso.py:105`, `:386-390`, `app/chamados/services/resolver.py:98`, `app/core/views_gestao_campo.py:173-186`.
- **Copiloto.** O diagnóstico chega ao dia do colaborador, consumido pela mensageria. `app/chamados/services/pergunta_no_app.py:196`, `app/ponto/services/dia_do_colab.py:105-113`, `app/api/views_mensageria.py:1949`, `:1992-1993`.
- **Fábrica e cron de chamados.** O julgamento de órfão participa da criação das perguntas. `app/chamados/services/acoes_disputa.py:245-250`, `app/chamados/services/disputa_emissao.py:1192`, `:1219`, `app/ponto/management/commands/processar_alertas_turno.py:376-382`, `processar_alertas_avancados.py:183-189`, `detectar_ausencias.py:809-815`.
- **Classificação de falta.** C6, materialização, emissão, jornada, marcos e reconciliação. `app/chamados/juizes.py:816-820`, `:1696-1700`, `app/chamados/services/disputa_emissao.py:897-904`, `:1366`, `:1399`, `app/escala/servico_jornada.py:566`, `app/ponto/marcos.py:217-218`, `app/ponto/management/commands/reconciliar_grade.py:241-242`.
- **Materialização e validação.** A testemunha da tela compartilha os juízes com a porta de escrita. `app/chamados/services/materializacao.py:373`, `:853`, `:983-1088`, `app/chamados/services/validacao.py:826`, `app/colaboradores/services/calendario.py:164`.
- **Folha, espelho e rescisão.** `app/folha/previa.py:150-154`, `app/folha/services/rescisao_txt.py:129`, `app/relatorios/pdf_espelho.py:252`, `app/ponto/services/espelho.py:632`.
- **Turnos, escala e outros leitores operacionais.** `app/ponto/views.py:1630`, `:3430`, `app/ponto/nucleo.py:48`, `app/ponto/turno_leitura.py:89-95`, `app/escala/utils.py:1141`, `:1608-1611`, `app/escala/regua_defesa.py:356`, `app/escala/services/impacto_troca.py:18`, `app/colaboradores/services/feriado_do_posto.py:474`.

A alteração deve circunscrever a alimentação ao fio e conservar as chamadas avulsas, inclusive as portas que recalculam imediatamente antes da escrita. `app/chamados/juizes.py:963-1006`, `app/chamados/services/declaracao_texto.py:694-707`.

## 4. O que não precisa abrir junto

| Trabalho | Onde aparece | Decisão sugerida |
|---|---|---|
| Projeção O318, marco único e regularização | Cartão do colaborador. `app/templates/chamados/partials/_card_atendimento.html:113-197` | Retirar esse trabalho do modal administrativo. |
| Preparação do formulário da pergunta | Formulário do colaborador. `app/templates/chamados/partials/_formulario_pergunta.html:17-102` | Executar apenas para seus consumidores. |
| Disponibilidade de correção e reaberturas do colaborador | `app/templates/chamados/partials/_card_atendimento.html:98-106` | Preservar no aplicativo. |
| Explicação detalhada | Dentro da gaveta recolhida. `app/templates/chamados/partials/modal_fio.html:479-496` | Pode adiar a apresentação. O desenlace visível já depende da explicação. `app/chamados/services/fio.py:777-785` |
| Mensagens e descrição | Gaveta recolhida. `app/templates/chamados/partials/modal_fio.html:500-525` | Candidatas a renderização sob demanda. As propostas de texto ainda precisam das mensagens. |
| Geofence, folga, termômetro e relatório | Gaveta recolhida. `app/templates/chamados/partials/modal_fio.html:529-660` | Candidatos a renderização sob demanda, caso a medida justifique. |

Outro corte pequeno e concreto: o montador chama `marcos_do_lote`, que custa cinco consultas. Seu consumidor, `pergunta_sem_acao_possivel`, atualmente recebe `marcos`, mas seu corpo lê o veredito lavrado ou chama o juiz. Conferir a retirada dessa carga no fio com o selo de clique morto. `app/chamados/services/fio.py:608-610`, `:660-664`, `app/chamados/services/raiox.py:191-230`.

Os três contadores, a proposta de escala, a quantidade de órfãos, as respostas anteriores e as testemunhas de aplicação têm leitores visíveis, respectivamente em `app/templates/chamados/partials/modal_fio.html:15-20`, `:41-65`, `:665-678`, `:210-220`, `:239-329`.

## 5. Escrita ao abrir

A sequência atual é:

1. Conferir o gestor e buscar o colaborador. `app/chamados/views.py:998-1002`.
2. Marcar todas as mensagens dele destinadas ao DP com `lido_dp_em` ainda vazio. Um UPDATE, preenchido com o instante atual. `app/chamados/views.py:1006`, `app/chamados/services/nota.py:132-139`.
3. Montar o fio e renderizar. O GET entrega sucesso sem mensagem de recusa. `app/chamados/views.py:1008-1082`, `app/core/respostas.py:195-208`.

A abertura repetida preserva o instante do primeiro lido. A página completa possui comportamento diferente, sem essa chamada. `app/chamados/services/nota.py:132-139`, `app/chamados/views.py:773-829`.

A trilha de acesso passa pelo middleware. O aviso de ata ausente também pode produzir registro de logging. `app/core/middleware.py:85-190`, `app/chamados/services/declaracao_texto.py:67-79`.

O UPDATE de lido não atualiza diretamente o `PlacarNavbar`. O cliente atual limpa visualmente os indicadores antes do fetch. A fatia (3) tem o contrato separado de atualização imediata da linha e da pílula. `app/chamados/services/nota.py:132-139`, `app/core/models.py:494-539`, `app/templates/chamados/painel_gestao.html:559-570`, `x_2_aval.txt`, item 3g.

## 6. De onde vem o tempo fora das consultas

- **HTML.** O molde percorre chamados, perguntas, histórico de respostas, mensagens e formulários. Há um retrato histórico de 1.725.888 bytes e 26.058 nós numa abertura. `app/templates/chamados/partials/modal_fio.html:69`, `:161`, `:210`, `:509`, `app/chamados/tests/test_selo_modal_pior_caso.py:1-18`.
- **Python.** Existem várias passagens pelos chamados e perguntas, construção de mapas, classificação e desserialização dos campos JSON dos modelos. `app/chamados/services/fio.py:336-448`, `:624-795`, `app/chamados/services/raiox.py:144-164`.
- **Grade.** Reduzir SQL pode aumentar a quantidade de células materializadas em Python. O código registra uma tentativa anterior de reduzir consultas que aumentou o tempo em 20%. `app/chamados/juizes.py:717-752`.
- **Navegador.** O HTML recebido passa por `innerHTML`, localização das âncoras, posicionamento e ativação do HTMX. `app/templates/chamados/painel_gestao.html:572-591`.
- **Mapa.** No modal, o Google Maps é carregado no primeiro clique. Na página completa há Leaflet externo e histórico GPS. `app/static/js/geo-colab-map.js:17-28`, `:94-109`, `app/templates/chamados/fio_colaborador.html:125-132`, `:303-304`.
- **Processadores de contexto.** Em cache frio, o processador da IA pode consultar status por HTTP, com timeout de 60 segundos. O processador de pautas também pode trabalhar sem que o modal use seus dados. Participação nos 6,75 segundos [nao verificado]. `app/core/context_processors_ia.py:22-32`, `app/core/views_ia.py:23-61`, `app/pautas/context_processors.py:16-34`.

## 7. O contrato

**Recomendação única:** alimentação em lote por fio, com vida limitada à requisição, preservando os mesmos juízes e o HTML entregue. `app/chamados/juizes.py:963-1006`, `app/chamados/services/carga_pergunta_viva.py:67-196`.

Ordem proposta, pela economia esperada na medida histórica de 27 chamados:

| Corte | Produto | Economia estimada | Teto produto/teste | [nao verificado]
|---|---|---|---|
| 1. Alimentar julgamentos | `fio.py:336-448`, `:624-785`; `explicador.py:96-201`; `disputa_emissao.py:845-894` | 150–280 consultas de célula, vínculo, batida e testemunhas [nao verificado] | 150/170 linhas |
| 2. Reusar mensagens e fatos carregados | `declaracao_texto.py:595-684`, `fio.py:597` | Até 26 consultas redundantes de Followup num fio de 27 candidatos, além das releituras dos fatos [nao verificado] | 45/55 linhas |
| 3. Eliminar trabalho administrativo sem leitor e órfão duplicado | `fio.py:608-610`, `:709-760`, `:762-785`, `views.py:1017` | 5 consultas fixas de marcos, mais as voltas evitadas de O318 e órfão [nao verificado] | 35/45 linhas |
| 4. Render e contexto | `chamados_tags.py:171-225`, `:253-271`, `context_processors_ia.py:22-32`, `pautas/context_processors.py:16-34` | Economia SQL variável; possível economia de rede e CPU [nao verificado] | 20/30 linhas |

Essas economias se sobrepõem. Os 148 CelulaDia, 91 EscalaColaborador e 64 Batida somam 303 consultas históricas. Parte delas já pode ter desaparecido na cópia atual. `x_1_linha.md:1`, `app/chamados/tests/test_selo_teto_modal.py:183-187`.

**Selos de cada corte:**

- Corte 1. `test_e3_c8b_sem_banco.py:295-313`, `test_e3_c8c_orm.py:35-95`, `test_selo_identidade_fio_explicacao.py:62-108`.
- Corte 2. `test_porta_nota_do_fio.py:235-241`, `test_paridade_fio_modal_f8.py:62-84`.
- Corte 3. `test_clique_morto.py:64-105`, `test_e4c_f5_82_render_le_o_juiz.py:197-219`.
- Corte 4. `test_selo_modal_pior_caso.py:57-99`, `test_selo_teto_modal.py:81-164`.

Todos os testes acima ficam em `app/chamados/tests/`. [nao verificado]

**Ponto de parada.** Medir após cada corte e encerrar no primeiro que entregue o modal em até 1 segundo nos dois grupos da sonda, com equivalência dos textos, ações e efeitos de leitura. A possibilidade de alcançar esse tempo apenas com os cortes 1 e 2 é [nao verificado].

A proposta de escala continua recalculada pela sua porta. O veredito lavrado existente continua sob o escritor `lavrar_perguntas_stale`. Nenhum novo resultado persistido é necessário no desenho. `app/chamados/services/proposta_no_fio.py:86-119`, `app/chamados/services/raiox.py:133-142`.

## 8. A medida

A casa já possui sonda por função em `app/chamados/tests/test_profile_e53.py:60-159` e `app/chamados/tests/test_selo_teto_modal.py:99-153`.

Passos propostos na cópia de testes: [nao verificado]

1. Selecionar 20 pessoas pelo peso do fio, considerando chamados totais, vivos, perguntas e mensagens, e 20 próximas da mediana desses volumes [nao verificado].
2. Chamar o GET real de `chamados:modal_fio`, autenticado como DP. `app/chamados/urls.py:50`.
3. Medir tempo, `len(captured_queries)`, tamanho de `response.content` e contagem de chamadas/consultas dos quatro juízes, da montagem, da proposta e do render. Usar o modelo da sonda existente.
4. Instrumentar tempos inclusivos e exclusivos, evitando somar duas vezes consultas de funções aninhadas [nao verificado].
5. Executar em transação desfeita para que o lido não persista. Uma segunda passagem com `nota.marcar_lidas` substituída por operação vazia permite medir exclusivamente a leitura. `app/chamados/services/nota.py:132-139`.
6. Comparar antes/depois com o mesmo relógio, dados e usuá

[truncado em 20000 de 24273 caracteres]

## 30/12 04:14 · sessao 4f3b7cfea1cd · - · - · origem=Ronald (tmux)

- O lote adequado já existe. `carga_da_vida` alimenta células, vínculos, ausências, trilha, testemunhas e turnos do mesmo C6, com uso atual pela Resolver, gestão de campo e calendário. `app/chamados/services/carga_pergunta_viva.py:67-196`, `app/chamados/juizes.py:2870-2894`, `app/chamados/services/resolver_caso.py:386-390`.
- `turnos_do_colab` custa uma leitura explícita de Batida, mais uma de CelulaDia e uma ou duas de EscalaColaborador quando há histórico pertinente. Consultas auxiliares adicionais [nao verificado]. `app/ponto/turnos.py:3154-3247`, `app/escala/alimentacao.py:160-169`.
- `classificar_falta` já admite `carga` e relógio, com o mesmo corpo de julgamento. `app/escala/servico_jornada.py:280-293`.
- O explicador faz uma leitura de batidas cruas por disputa datada. Deve preservar esse universo descritivo ao compartilhar a carga, assim como a testemunha apurável do juiz. `app/chamados/services/explicador.py:120-183`.
- A proposta textual ignora o prefetch de mensagens ao filtrar e ordenar novamente os followups. `app/chamados/services/declaracao_texto.py:651`, `app/chamados/services/fio.py:597`. O lote de marcos e perguntas por fato existe para reutilização em `app/chamados/services/declaracao_texto.py:595-631`.
- O selo atual do modal usa 10 chamados e 330 perguntas, teto de 1.238 consultas e sonda por função. `app/chamados/tests/test_selo_teto_modal.py:28-153`, `app/chamados/tests/test_selo_teto_modal.py:187`. A Resolver já prova custo constante entre 1 e 50 casos, por bloco mensal. `app/chamados/tests/test_resolver_lista_autoridades.py:842-886`.

Censo completo dos chamadores diretos identificados e os detalhes das cargas foram encaminhados ao agente principal. Nenhum arquivo alterado.

## 30/12 04:14 · sessao 7449173342d0 · - · - · origem=Ronald (tmux)

## Contrato e portão

- O aval x_2 delimita a fatia como registro, sem construção. A linha MODAL-LOTE na cópia conserva a medida histórica de setembro. `app/docs/TICKETS.md:1163`.
- A DIA mantém o contrato em 19/20, com 17 sítios encaminhados à O280 e seis congelados. A fatia deve consumir os juízes existentes, sem alterar seu comportamento. Se for indispensável modificar o juiz do turno, encaminhar à dona da obra. `app/docs/CORTES.md:3664`, `app/docs/CORTES.md:3669`, `CLAUDE.md:273-276`.
- A própria DIA já reduziu o teto do modal de 2837 para 1238 consultas na fixture de 330 perguntas. Os números de setembro exigem nova medição. `app/chamados/tests/test_selo_teto_modal.py:184-187`.
- Teto sugerido de 250 linhas de produto, 300 de teste e duas voltas [nao verificado]. Parar no primeiro corte que alcance um segundo nas duas amostras, com equivalência de conteúdo e comportamento. [nao verificado]
- Reaproveitar `CargaDaVida` e `CargaDaJanela` mantém a leitura no juiz atual. `app/chamados/services/carga_pergunta_viva.py:67-174`, `app/ponto/turnos.py:3309-3427`.

## Medição e casos vermelhos

- A sonda `test_profile_e53.py:60-159` já instrumenta o GET real e mede tempo, consultas, chamadas e tamanho da resposta. Ampliar aos quatro juízes da MODAL-LOTE, selecionar previamente os 20 mais pesados e 20 comuns e executar cada GET em transação desfeita, preservando o efeito do lido durante o render e sem persistir seus efeitos. Não encontrei sonda pronta para os 40 casos [nao verificado].
- Carga da vida de 1 e 4 perguntas gera exatamente três leituras adicionais, com mesmo julgamento. `app/chamados/tests/test_e3_c8b_sem_banco.py:295-313`.
- Vínculo alimentado deve consumir zero consultas avulsas, incluindo célula sem vínculo e geradora de outro colaborador. `app/escala/tests/test_escala_vigente_pergunta_a_celula.py:118-147`, `app/chamados/tests/test_e3_c8c_orm.py:68-95`.
- Identidade de instância por pergunta, explicação igual e julgamento C7 preservados. `app/chamados/tests/test_selo_identidade_fio_explicacao.py:62-108`, `app/chamados/tests/test_explicador_disputa.py:46-128`, `app/chamados/tests/test_explicador_disputa.py:167-182`.
- Lido no modal, idempotência e comportamento distinto do fio completo. `app/chamados/tests/test_paridade_fio_modal_f8.py:62-84`, `app/chamados/tests/test_porta_nota_do_fio.py:235-241`.
- A comparação integral do HTML deve congelar relógio e normalizar apenas o token CSRF. Há precedente de equivalência de bytes e nós. `app/chamados/tests/test_selo_modal_pior_caso.py:1-19`.

PERGUNTAS DE LEI: 0. O dossiê segue a regra de origem, testemunha, RED, medição e entrada existentes. `CLAUDE.md:9-28`, `CLAUDE.md:255-283`.

## 30/12 04:14 · sessao a07583f174e4 · - · - · origem=Ronald (tmux)

- Central abre o modal, enquanto a página completa tem resumo e histórico GPS próprios. `app/chamados/urls.py:24`, `app/chamados/urls.py:50`, `app/chamados/views.py:790`, `app/chamados/views.py:1015`.
- O modal calcula três contadores visíveis, faixa de proposta e contagem de órfãos. `app/templates/chamados/partials/modal_fio.html:15`, `:41`, `:665`.
- Projeção O318 e preparação do formulário do colaborador são despesas evitáveis nesse modal. Seus consumidores estão em `app/templates/chamados/partials/_card_atendimento.html:113` e `app/templates/chamados/partials/_formulario_pergunta.html:17`. Preservar os consumidores do aplicativo e API.
- Explicação, mensagens e blocos de sistema ficam recolhidos, mas a explicação também alimenta o desenlace visível. `app/templates/chamados/partials/modal_fio.html:119`, `:479`, `app/chamados/services/fio.py:777`.
- Abertura marca mensagens do colaborador como lidas antes de renderizar, em UPDATE idempotente. Não atualiza PlacarNavbar diretamente. `app/chamados/views.py:1006`, `app/chamados/services/nota.py:132`, `app/core/models.py:494`.
- Possível latência de rede no render parcial: processador IA consulta status HTTP em cache frio, com timeout de 60 segundos. `app/config/settings/base.py:85`, `app/core/context_processors_ia.py:22`, `app/core/views_ia.py:23`. Participação no tempo medido [nao verificado].
- Selo atual de 1.238 consultas para 10 chamados e 330 perguntas, com sonda existente por função. `app/chamados/tests/test_selo_teto_modal.py:31`, `:99`, `:187`.

## 30/12 04:08 · sessao 2bff6f380131 · HAIKU-OPERADOR-FAZ · construtor · origem=Code

RESUMO: achado | proximo: sessão certificar RED-CERTO e Chromium | onde: app/core/tests/test_smoke_operador_botoes.py:69

## Entrega

Diff na cópia, com HEAD na base solicitada. Conferência textual do diff concluída. Suíte, RED e mutantes executados [nao verificado]. [nao verificado]

| Arquivo | Linhas adicionadas |
|---|---:|
| `app/core/intake_operador.py` | 104 |
| `app/core/views_ia.py` | 29 |
| `app/templates/core/_copiloto.html` | 32 |
| **Produto** | **165 / 180** |
| `app/core/tests/test_ia_operador.py` | 125 |
| `app/core/tests/test_smoke_operador_botoes.py` (novo) | 115 |
| **Testes** | **240 / 240** | [nao verificado]

O arquivo novo foi contabilizado separadamente pelo numstat contra `/dev/null`.

## Defeitos a plantar

Legenda dos arquivos

- **O** — `app/core/intake_operador.py`
- **V** — `app/core/views_ia.py`
- **C** — `app/templates/core/_copiloto.html`
- **T** — `app/core/tests/test_ia_operador.py`
- **S** — `app/core/tests/test_smoke_operador_botoes.py`

Resultados dos mutantes [nao verificado].

| Decisão | Trecho literal e troca | Teste que deve cair | [nao verificado]
|---|---|---|
| P-1 | V:155 `identidade = uuid4().hex` → `identidade = 'fixa'` | `test_lote_usa_a_fila_de_hoje_com_o_escopo`, T:283 |
| P-1 | V:505 `_botoes_da_proposta(estado['id'])` → `_botoes_da_proposta('fixa')` | `test_pagina_antiga_com_sim_digitado`, T:402 |
| P-2 | V:916 `if 'proposta' in request.POST and (not identidade or request.POST['proposta'] != identidade):` → `if False:` | `test_confirmar_previa_velha`, T:382 e `test_cancelar_previa_velha`, T:385 |
| P-2, compatibilidade | V:916, na mesma condição, exigir a identidade também no sim digitado | `test_pagina_antiga_com_sim_digitado`, T:402 |
| P-3 | V:945 `'colab': proposta.get('colab')}, 'cancelada')` → `'colab': proposta.get('colab')}, 'recusada')` | `test_cancelar_previa_viva`, T:388 |
| P-4 | C:187, retirar `if(env.disabled)return;` de `enviar` | `test_clique_duplo_um_post`, S:95 |
| P-4 | C:189, retirar `apagarBotoes();` imediatamente antes de `bolha('Voce',acao?acao.rotulo:q,'#f1f3f4');` | `test_nova_pergunta_apaga_os_botoes`, S:102 |
| P-4 | C:176 `min-height:36px;flex:1` → `min-height:20px;flex:1` | `test_origem_no_chromium`, S:69 |
| P-5 | C:166 `linha.textContent=busca;c.appendChild(linha);` → `linha.innerHTML=busca;c.appendChild(linha);` | `test_linha_de_busca_e_texto`, S:109 |
| P-5 | O:100 `termo = entrada['termo'] if _dito(entrada['termo'], frase) else ''` → `termo = entrada['termo']` | `test_termo_nao_dito_na_busca`, T:410 |
| P-6 | O:76 `if not all(any(t in n for n in nome) for t in termos):` → `if not _dito(pessoa['nome'], frase):` | `test_nome_pela_metade_caio`, T:427 |
| P-6 | O:92 `if nomes_vizinhos[vizinha]:` → `if False:` | `test_sobrenome_vizinho_recusa_joao`, T:430 |
| P-6 | O:183 `len(ativos) == 1` → `len(ativos) >= 1` | `test_dois_marcios_ativos`, T:438 |
| P-6 | O:168, substituir o `re.sub` que retira `dias` seguido de número pela frase integral | `test_dias_com_numero_nao_e_sobrenome`, T:446 |
| P-6 | O:176 `if inteiros:` → `if False:` | `test_nome_inteiro_desempata_ativos`, T:451 |
| P-7 | O:315, substituir `partes.append(f"{n} " + ('pergunta sem resposta' if n == 1 else 'perguntas sem resposta') + '.')` por `partes.append(f"perguntas_sem_resposta: {n}")` | `test_consulta_em_aberto_em_frases`, T:459 |
| P-8 | V:516 `f' Havia outro com esse nome: {outro.nome}, {situacao}.'` → `f' Havia outro com esse nome: {situacao}.'` | `test_origem_no_chromium`, S:69 |

## Caso de origem

Texto esperado pela leitura do código e da fixture. Renderização [nao verificado].

**«existe a escala 5x2 com horario 11:46 a 21:20»**

> Procurei escala 5x2, 11:46 a 21:20: 1 achada
>
> Achei 1 escala: OP-5X2, 5x2, das 11:46 às 21:20.

O:96, O:308.

**«coloca o joao da silva nela a partir de hoje»**

> Procurei pessoa "joao da silva": 2 achados
>
> João da Silva: escala OP-6X1 6x1 -> OP-5X2 5x2 a partir de 29/12/2026; Fora do teto ou das folgas. Semana: 42h50, teto 42h00. Folgas: 2, a regra pede 2.. Responda sim (ou clique Confirmar) para trocar. Havia outro com esse nome: João da Silva, desligado.
>
> **Confirmar** **Cancelar**

O aviso de carga acima decorre da fase geral cadastrada para a data da fixture. O:96, V:516, V:1040, `app/core/migrations/0018_carga_semanal.py:15`.

O smoke exige o clique em 375 px, os dois botões lado a lado, altura mínima de 36 px, uma gravação e autoria do usuário que confirmou. S:69.

**LEI-AKITA:** origem=C:186 e V:899, testemunha=proposta viva e buscas do core, RED=S:69 e T:382, quem-mais-le=`app/templates/base.html:408`, juizes novos=0, padrao=Single Source of Truth.

## 30/12 04:03 · sessao fbaf09cff27c · PWA-FILA-OFFLINE-400 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED, mutantes e suíte | onde: app/core/tests/test_batida_sem_rede.py:54

Cura V-1 a V-8 entregue na cópia, sem commit. `git diff --check` passou. RED, GREEN e mutantes [nao verificado], conforme a divisão de trabalho solicitada. [nao verificado]

### Numstat contra a base

| Arquivo | Entram | Saem |
|---|---:|---:|
| app/static/pwa.js:52 | 55 | 36 |
| app/api/identidade_da_batida.py:4 | 3 | 9 |
| app/core/context_processors.py:171 | 2 | 2 |
| **Produto** | **60/60** | **47** |
| app/core/tests/navegador_sem_rede.py:53 | 10 | 4 |
| app/core/tests/test_batida_sem_rede.py:54 | 52 | 14 |
| app/core/tests/test_batida_sem_rede_casca.py:67 | 1 | 2 |
| app/core/tests/test_batida_sem_rede_desfecho.py:44 | 12 | 3 |
| **Teste** | **75/75** | **23** | [nao verificado]

### Mutantes para o Code

Quedas esperadas, ainda [nao verificado].

| Decisão | Trecho literal e troca proposta | Teste | [nao verificado]
|---|---|---|
| V-1 | Em `pwa.js:52`, restaurar o banco padrão `juliani-offline`, versão 2. | `test_R05_troca_de_conta_e_volta_do_dono`, linha 54, e `test_R06_legado_sem_dono_fica`, linha 68. |
| V-2 | Em `pwa.js:130`, substituir `ultima && ultima !== identidade ? null : identidade` por `identidade`. | `test_toque_em_aba_de_A_depois_de_B_entrar`, linha 74. |
| V-3 | Em `identidade_da_batida.py:5`, substituir `return str(colaborador_id)` pela assinatura Django dependente de `SECRET_KEY` da base. | `test_rotacao_da_chave_preserva_autoria`, linha 81. |
| V-5 | Em `pwa.js:242`, restaurar `const recusada = d?.http >= 400 && d?.http < 500;`. | `test_T1_T5_T6_recusas_tres_reconexoes_e_texto`, linha 44. |
| V-6 | Em `pwa.js:222`, retirar o `.catch(err => console.warn('Desfecho offline:', err))`. | `test_falha_ao_gravar_ou_apagar_desfecho_nao_interrompe`, linha 61. |
| V-7 | Em `pwa.js:56`, substituir a criação do temporizador por `const prazo = null;`. | `test_banco_sem_resposta_registra_sw_e_libera_botao`, linha 86. |
| V-8 | Em `pwa.js:96`, retirar a condição que consulta `indexedDB.databases()` antes de abrir o banco. | `test_login_e_gestao_sem_banco_nao_abrem_banco`, linha 96. |

**Ajuste adicional dentro do teto:** a asserção da casca que exigia a assinatura antiga passou a conferir o número textual do colaborador, em `app/core/tests/test_batida_sem_rede_casca.py:75`.

O leitor legado do ensaio segue a leitura encontrada em `e5ee05243:app/static/pwa.js`, conforme a alternativa autorizada em `app/core/tests/test_batida_sem_rede.py:33`.

PERGUNTAS DE LEI: 0

## 30/12 04:00 · sessao babf716a0fd7 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | bloqueia 9 | lista 4 | proximo: volta de cura | onde: app/chamados/services/painel.py:238

## Veredito por item do aval

| Item | Veredito | Fundamentação |
|---|---|---|
| 3a | DIFERE | Retiradas autorizadas feitas. A lista detalhada perdeu também o filtro por pessoa ao abrir a conversa. `app/templates/chamados/painel_gestao.html:670`, `app/templates/chamados/partials/_lista_chamados.html:44` |
| 3b | CUMPRE | Situacional em Atalhos, Nova, Colunas condicionadas ao modo detalhado e Arquivados abrindo a gaveta. `app/templates/chamados/painel_gestao.html:15`, `:97`, `:111`, `:218` |
| 3c | DIFERE | A linha contém os campos pedidos, mas pode apresentar uma nota automática como última fala humana. `app/chamados/services/painel.py:510`, `app/templates/chamados/partials/_lista_resumo.html:48` |
| 3d | DIFERE | A pílula pode omitir pessoas com mensagens não lidas presentes na fila padrão. `app/chamados/services/painel.py:238`, `:333` |
| 3e | DIFERE | Devolver usa a porta existente, mas oferece e anuncia devolução inclusive quando o chamado permanece encerrado. `app/chamados/views_arquivar.py:81`, `:199` |
| 3f | CUMPRE | Retirada a abertura automática da primeira linha. Endereço explícito continua abrindo o fio. `app/templates/chamados/painel_gestao.html:468` |
| 3g | DIFERE | A medida apresentada atende ao tempo pedido. Há falhas de atualização imediata e de coerência entre lista e pílulas. `app/templates/chamados/painel_gestao.html:339`, `:368`. Medida de x_4 [nao verificado] independentemente. |

## Bloqueios

**B1 — Mensagens omite pessoas da própria lista.**

A lista padrão admite todo chamado em `COBRANCA` e exclui os verbos Arquivado e Histórico. A conta de Mensagens acrescenta a exigência `if v`, excluindo também o registro cuja natureza produz verbo `None`. `app/chamados/services/painel.py:238`, `:333-350`.

Caminho de produção possível pela passagem de um chamado de auditoria de Registrado para Em análise, seguida de mensagem do titular. A transição é permitida e o módulo de auditoria continua produzindo verbo `None`. A porta de resposta aceita chamados vivos. `app/chamados/catalogo/motor.py:105`, `app/chamados/catalogo/natureza.py:19-52`, `app/chamados/services/resposta_tardia.py:35`, `app/chamados/views.py:1268`.

**Conserto** — em `app/chamados/services/painel.py:239`, derivar a seleção de mensagens do conjunto efetivamente admitido na fila padrão.

**B2 — A última fala humana pode ser uma nota escrita pelo sistema.**

O aceite de agenda e de escala produz textos automáticos com `autor_tipo='colaborador'`. Esses textos passam pelo seletor da última mensagem, inclusive quando pertencem a outro chamado já resolvido da pessoa. `app/chamados/services/acoes_chamado.py:159`, `:204`, `app/chamados/services/painel.py:510-515`.

Também existe exclusão pelo texto literal do aviso de comprovante. Uma pessoa que escreva aquele mesmo texto perde a sua fala na seleção. A porta aceita texto livre e o grava como mensagem. `app/chamados/views.py:1268`, `app/chamados/services/painel.py:513`.

**Conserto** — corrigir a identificação da fala humana na origem e na consulta de `painel.py:510-515`, aproveitando os campos existentes e tratando explicitamente o legado. A procedência dos textos antigos sem identificação suficiente permanece [nao verificado].

**B3 — Resposta gravada pode ficar invisível na lista imediatamente após o ato.**

Na conversa da Central, o caminho legado grava a mensagem antes da tentativa de transição. Se a transição for recusada, devolve um envelope de erro, embora a mensagem tenha sido registrada. O novo listener exclui todo envelope desse tipo da atualização da lista. `app/chamados/services/fio.py:1295`, `:1341-1373`, `app/templates/chamados/painel_gestao.html:368`.

**Conserto** — em `painel_gestao.html:364-368` e no envelope da resposta, identificar se houve alteração efetivamente gravada. Atualizar a lista quando houve escrita, inclusive parcial.

**B4 — O lavrado pode recolocar uma contagem antiga sobre a lista nova.**

O escritor calcula o placar, realiza outras contas e somente ao final grava `lavrado_em`. Uma decisão humana e a atualização da lista podem ocorrer entre esses momentos. O placar anterior ganha carimbo posterior ao da lista e passa pela comparação do navegador. `app/core/management/commands/lavrar_badge_navbar.py:39`, `:65`, `:92-93`, `app/templates/chamados/painel_gestao.html:339-356`.

Além disso, um placar genuinamente mais novo altera o número da pílula sem alterar as linhas correspondentes.

**Conserto** — corrigir a referência temporal do dado no escritor e fazer a atualização das pílulas de trabalho acompanhar a atualização da lista. `app/chamados/services/painel.py:233`, `app/templates/chamados/painel_gestao.html:339`.

**B5 — Devolver pode anunciar sucesso sem devolver o chamado à fila.**

Um chamado silenciado e posteriormente encerrado por motivo comum continua elegível ao botão. A transição para encerrado não limpa os campos do silêncio. Para pessoa ativa, a porta apenas levanta o silêncio, mantém o encerramento, escreve nota de devolução e retorna sucesso. `app/chamados/models.py:262`, `app/chamados/views_arquivar.py:81-106`, `:199`.

Em dois pedidos concorrentes, a releitura sob trava existe, mas a porta não verifica novamente se ainda há devolução a fazer. O segundo pedido pode escrever outra nota de resgate mesmo quando `arquivo.levantar` retorna `False`. `app/chamados/models.py:1560`, `app/chamados/services/arquivo.py:194-198`, `app/chamados/views_arquivar.py:93-106`.

**Conserto** — alinhar o botão à pré-condição real da porta e fazer a conferência sob a trava, antes da nota de sucesso. `app/chamados/views_arquivar.py:81-106`, `:199`.

**B6 — Perda do filtro por pessoa na detalhada.**

O clique anterior abria o fio e filtrava por colaborador, guardando página e rolagem para retornar. O novo clique somente abre o fio. Restou apenas a função para limpar um filtro recebido por endereço. Remoção adicional demonstrada em x_2 e no código atual. `app/templates/chamados/partials/_lista_chamados.html:44`, `app/templates/chamados/painel_gestao.html:670-673`.

**Conserto** — preservar a funcionalidade do filtro por pessoa e sua volta, mantendo a abertura explícita do fio.

**B7 — Incompatibilidade durante a subida.**

- Molde novo com servidor antigo. Mensagens aparece sem sua seleção correspondente e sem os dados novos do placar. `app/templates/chamados/painel_gestao.html:46`, `:379`, `app/chamados/services/painel.py:238-242`, `:349-350`.
- Página antiga ainda aberta com servidor novo. A gaveta nova chama `buscarArquivados` e `devolverChamado`, cujas definições agora estão na página principal nova. A página antiga não recebeu essas definições. `app/templates/chamados/partials/_busca_arquivados.html:5`, `:22`, `:56`, `app/templates/chamados/painel_gestao.html:447-466`.

**Conserto** — manter compatibilidade dos handlers da gaveta e habilitar os novos controles quando o produtor correspondente estiver disponível.

**B8 — Cobrar TODOS pode interpretar a busca diferentemente da lista.**

O campo correto passou a viajar. Entretanto, a lista usa `f_q` diretamente, enquanto a cobrança aplica `.strip()` aos filtros. Uma busca contendo espaços nas extremidades pode selecionar conjuntos distintos, embora a confirmação anuncie os filtros da tela. `app/templates/chamados/painel_gestao.html:62`, `:71`, `app/chamados/services/painel.py:118-123`, `app/chamados/views_cobrar.py:160-174`.

**Conserto** — uniformizar a normalização do texto na fonte compartilhada dos filtros.

**B9 — Pronto ainda não demonstrado integralmente.**

O ensaio no navegador utiliza três pessoas. O ensaio de 6.000 chamados verifica consultas pelo cliente Django. São provas distintas. `app/chamados/tests/test_smoke_central_limpa.py:85-99`, `app/chamados/tests/test_central_rapida.py:94-116`.

O caso de origem completo no navegador real, as fotos das três telas e o resultado individual de p12 no anexo x_4 permanecem [nao verificado].

**Conserto** — completar a prova exigida pelo aval e apresentar os resultados correspondentes ao código final.

## Respostas às 13 perguntas

**1. Pílulas.** Há um único juiz para Validar, Cobrar e Decidir. Contagens e seleção usam a mesma partição, nos dois modos, considerando os filtros de busca, empresa, praça, pessoa e urgência. Ressalvas B1 e B4. `app/chamados/services/painel.py:113-131`, `:234-235`, `:336-356`.

**2. Mensagens.**

| Conteúdo | Conta como não lido? | Pode aparecer como última mensagem? |
|---|---|---|
| Mensagem do colaborador | Sim | Sim |
| Mensagem humana do DP | Não | Sim |
| Nota de sistema | Não | Não |
| Cobrança do DP | Não | Não |
| Aviso de comprovante | Sim | Não |
| Nota automática atribuída ao colaborador | Sim, se estiver na fila | Sim |
| Chamado arquivado, registrado ou encerrado | Não | Sim, se a pessoa tiver outro chamado na lista |

`app/chamados/services/painel.py:238-242`, `:510-515`, `app/chamados/tests/test_central_rapida.py:167-183`.

O comprovante conta expressamente como aviso por ler no teste. A intenção de incluí-lo na pílula, diante do termo *mensagem* no aval, permanece [nao verificado]. As falhas comprovadas estão em B1 e B2. [nao verificado]

**3. Atualização imediata.** Cobrança individual, cobrança em massa, validação inline e devolução chamam a lista novamente após sucesso. `app/templates/chamados/partials/_js_cobranca.html:56`, `app/templates/chamados/partials/_lista_chamados.html:132`, `app/templates/chamados/painel_gestao.html:85`, `:463`.

Há recusa com tipo `aviso` que solicita lista novamente, pois a condição filtra somente `erro`. O ciclo da lista termina no próprio swap. `app/chamados/services/fio.py:1378`, `app/templates/chamados/painel_gestao.html:363-368`.

A proteção contra resposta atrasada está presente e tem teste específico. O relógio local do navegador afeta o agendamento do tick, enquanto a comparação de frescor usa carimbos do servidor. B3 e B4 continuam procedentes. `app/templates/chamados/painel_gestao.html:339`, `:374-376`, `app/chamados/tests/test_smoke_central_limpa.py:101-121`.

**4. Página 2.** Ao desaparecer o último caso da última página, a atualização pede a página corrente e o `Paginator.get_page()` ajusta para a última página existente. A tela então adota o número devolvido. `app/chamados/services/painel.py:362`, `:504`, `app/templates/chamados/painel_gestao.html:366`, `:434`. Ensaio específico de decidir o último caso da página 2 [nao verificado].

**5. Devolver.** Permissão `gerir_chamados`, POST e recusa por departamento estão na porta existente. Há exigência de motivo para reabertura de desligado. O motivo não é exigido pelo servidor para simplesmente levantar o silêncio de um chamado ainda vivo. `app/chamados/views_arquivar.py:60-93`. As falhas de encerramento e concorrência estão em B5.

**6. Cobrar TODOS.** Prévia e envio compartilham os filtros capturados e o envelope assinado delimita os destinatários autorizados pela confirmação. O verbo da pílula ativa não é enviado. A confirmação anuncia a fila Cobrar, independentemente da pílula ativa. `app/templates/chamados/painel_gestao.html:62-81`, `app/chamados/views_cobrar.py:163-174`, `:219-235`. Divergência de normalização em B8.

**7. Portas existentes.** Inconsistências por posto conserva a rota e a view. A retirada de seu botão foi autorizada. Histórico virou a gaveta Arquivados, o telefone permanece na conversa e a abertura por endereço explícito é preservada. `app/colaboradores/urls.py:84`, `app/colaboradores/views.py:3389`, `app/templates/chamados/painel_gestao.html:416-418`, `:468-485`, `app/templates/colaboradores/partials/_cabecalho_ficha.html:9`. A perda adicional é B6.

**8. Teclado, foco e 375 px.** Resumo usa botão nativo. A detalhada aceita Enter e Espaço. A restauração de foco procura a linha substituída quando o elemento anterior saiu do DOM. Se o foco estiver em um campo conectado na conversa, essa condição não o retira. `app/templates/chamados/partials/_lista_resumo.html:48`, `app/templates/chamados/partials/_lista_chamados.html:36`, `app/templates/chamados/painel_gestao.html:304-312`. O teste contempla mouse a 375 px e teclado a 1366 px. `app/chamados/tests/test_smoke_central_limpa.py:48-99`.

**9. Escape.** Nos três moldes examinados, nome, assunto e mensagem passam pelo escape do template, e nome inserido em JavaScript usa `escapejs`. Os atributos textuais são delimitados por aspas. `app/templates/chamados/partials/_lista_resumo.html:48-63`, `app/templates/chamados/partials/_lista_chamados.html:37-59`, `app/templates/chamados/partials/_busca_arquivados.html:45-46`.

**10. Consultas.** O resumo carrega colaboradores, posto, empresa e últimas mensagens por lote. Propostas passam a uma requisição limitada a 25 pessoas. `app/chamados/services/painel.py:503-515`, `app/chamados/views.py:890-898`. Há saldo na detalhada e nas contas da abertura, descrito em L1.

**11. Subida.** Há quebra funcional nos dois sentidos descritos em B7. Gravação automática indevida decorrente especificamente dessa incompatibilidade [nao verificado].

**12. Outras telas.** A cobrança compartilhada continua disponível na casca administrativa. O novo refresh é condicionado à existência de `atualizarListaCentral`. Meus Arquivados possui consulta própria. Não encontrei chamador de produção restante de `arquivarChamado`. `app/templates/base.html:400`, `app/templates/chamados/partials/_js_cobranca.html:56`, `app/templates/chamados/partials/_meus_arquivados.html:59`. A incompatibilidade de `buscarArquivados` está em B7.

**13. Testes, órfãos e teto.** Abaixo. [nao verificado]

## LISTA

1. **Consultas e contas remanescentes.** A detalhada lê `atribuido_a` sem incluí-lo no `select_related`. A abertura completa ainda calcula contadores antigos que perderam a exibição central. `app/chamados/services/painel.py:101-104`, `:215-229`, `app/templates/chamados/partials/_lista_chamados.html:99-102`.
2. **L-111.** A retirada do escritor de `__qcSticky` deixou seu leitor dormente. Também permanecem `RESUMO_ON`, `montarResumo` e `colapsarNomes`, sem função efetiva. Limpar no marco. `app/templates/chamados/partials/_lista_chamados.html:146-154`, `app/templates/chamados/painel_gestao.html:393`, `:403-413`, `app/docs/LEIS.md:139`.
3. **Raio-X com Mensagens ativa.** O novo verbo chega à lente, que o converte em seleção geral de acionáveis. `app/templates/chamados/painel_gestao.html:639`, `app/chamados/views.py:1688-1690`.
4. **Foco e rolagem.** A conversa não possui transferência explícita de foco ao abrir nem retorno de foco à linha ao fechar. A rolagem restaurada pode ficar diferente quando a página diminui. `app/templates/chamados/painel_gestao.html:304-312`, `:510-559`, `:575-580`.

## Teto e prova

Minha contagem das linhas adicionadas nos patches fornecidos, excluindo os cabeçalhos do diff:

| | Produto | Teste | [nao verificado]
|---|---:|---:|
| Adições em x_2 e x_3 | 320 | 417 |
| Teto | 350 | 450 |
| Saldo | 30 | 33 |

Os dois arquivos de testes novos somam 383 linhas. A conferência independente da diferença contra `e5ee05243` ficou indisponível porque a cópia não contém `.git`. Contagem contra o histórico real [nao verificado].

Os testes novos cobrem leitura, recortes, consultas, permissão, atualização simples, resposta atrasada e devolução. As alterações de testes existentes acompanham majoritariamente a retirada autorizada da interface antiga. `app/chamados/tests/test_central_rapida.py:78-228`, `app/chamados/tests/test_smoke_central_limpa.py:37-155`.

Tempos informados em x_4, em segundos:

| Operação | Antes mediana / pior | Depois mediana / pior |
|---|---:|---:|
| Abrir | 0,467 / 1,089 | 0,423 / 0,620 |
| Validar | 0,286 / 0,395 | 0,202 / 0,413 |
| Cobrar | 0,212 / 0,285 | 0,164 / 0,360 |
| Decidir | 0,336 / 0,546 | 0,221 / 0,422 |
| Mensagens | 0,331 / 0,556 | 0,224 / 0,411 |

Os tempos apresentados atendem ao alvo. A execução no hash informado e os resultados dos defeitos plantados constam do anexo, sem execução independente nesta leitura [nao verificado].

**Pouso retido pelos nove bloqueios**, conforme o princípio de `CLAUDE.md:166-172`. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 03:57 · sessao 86320a6d25d8 · HAIKU-OPERADOR-FAZ · leitura · origem=Code

RESUMO: verde | proximo: comparar os dois gabaritos | onde: x_1_elenco.json:1 [nao verificado]
```jsonl
{"n":1,"frase":"põe o do cpf {CPF:P07} das 11:46 as 21:20 começando hj","acao":"trocar_escala","pessoa":"P07","campos":{"escala":"E6","data_inicio":"2026-12-29"},"falta":[],"nota":"CPF e horário identificam ambos, x_1_elenco.json:21 e x_1_elenco.json:9"}
{"n":2,"frase":"preciso programar os 20 dias de descanso anual da debora esteves","acao":"agendar_ferias","pessoa":"P04","campos":{"dias":20},"falta":["data_inicio"],"nota":"Débora identificada, início omitido, x_1_elenco.json:18"}
{"n":3,"frase":"o adao furou ontem pode descontar esse dia","acao":"declarar_falta","pessoa":"P01","campos":{"dias":["2026-12-28"]},"falta":[],"nota":"Ontem foi segunda, x_1_elenco.json:2 e x_1_elenco.json:15"}
{"n":4,"frase":"fatima guedes trouxe papel do medico de 3 dias cadastra pra mim","acao":"lancar_ausencia","pessoa":"P06","campos":{"tipo":"atestado","dias_corridos":3},"falta":["data"],"nota":"Documento médico sem início informado, x_1_elenco.json:20"}
{"n":5,"frase":"manda outro zap pra neide q ela nao deu retorno ainda","acao":"cobrar_colaborador","pessoa":"P15","campos":{},"falta":[],"nota":"Neide tem três respostas pendentes, x_1_elenco.json:29"}
{"n":6,"frase":"otavio do hospital fica no 12 por 36 de dia agora","acao":"trocar_escala","pessoa":"P16","campos":{"data_inicio":"2026-12-29"},"falta":["escala"],"nota":"Dois horários diurnos possíveis, x_1_elenco.json:4 e x_1_elenco.json:6"}
{"n":7,"frase":"pode dar ok de uma vez nas respostas que ja conferi","acao":"validar_lote","pessoa":null,"campos":{},"falta":[],"nota":"Validação conjunta das respostas, x_2_aval.txt:12"}
{"n":8,"frase":"domingo a zelia tava liberada pelo posto deixa o dia de descanso","acao":"declarar_folga","pessoa":"P24","campos":{"dias":["2026-12-27"]},"falta":[],"nota":"Domingo anterior dia 27, x_1_elenco.json:2 e x_1_elenco.json:38"}
{"n":9,"frase":"o horario da debora do hospital ta desencontrado com os registros aceita o acerto sugerido","acao":"aplicar_proposta_escala","pessoa":"P04","campos":{},"falta":[],"nota":"Débora tem correção proposta, x_1_elenco.json:18"}
{"n":10,"frase":"deixa marcado pro bittencourt tirar 20 dias e vender 10 começando dia 18","acao":"agendar_ferias","pessoa":"P01","campos":{"data_inicio":"2027-01-18","dias":20,"dias_vendidos":10},"falta":[],"nota":"Próximo dia 18 em janeiro, x_1_elenco.json:2 e x_1_elenco.json:15"}
{"n":11,"frase":"a joana klein perdeu o pai dia 26 ficou fora por 2 dias registra por falecimento","acao":"lancar_ausencia","pessoa":"P10","campos":{"tipo":"licenca_luto","data":"2026-12-26","dias_corridos":2},"falta":[],"nota":"Falecimento e período explícitos, x_1_elenco.json:24"}
{"n":12,"frase":"ivo vai pra noite 19h as 7 a contar de 1/1 primeiro plantao dia 2","acao":"trocar_escala","pessoa":"P09","campos":{"escala":"E2","data_inicio":"2027-01-01","data_ancora":"2027-01-02"},"falta":[],"nota":"Vigência e primeiro plantão distintos, x_1_elenco.json:5 e x_1_elenco.json:23"}
{"n":13,"frase":"agenda as feras do inacio da escola pra proxima segunda","acao":"agendar_ferias","pessoa":"P08","campos":{"data_inicio":"2027-01-04"},"falta":[],"nota":"Segunda próxima dia 4, x_1_elenco.json:2 e x_1_elenco.json:22"}
{"n":14,"frase":"aquele dia que deu problema no ponto da quitéria ela tava de descanso pode acertar","acao":"declarar_folga","pessoa":"P18","campos":{},"falta":["dias"],"nota":"Descanso confirmado sem data, x_1_elenco.json:32"}
{"n":15,"frase":"aprove o ajuste de jornada que apareceu para rogério do fórum","acao":"aplicar_proposta_escala","pessoa":"P19","campos":{},"falta":[],"nota":"Rogério tem correção proposta, x_1_elenco.json:33"}
{"n":16,"frase":"tadeu sumiu do posto sem justificativa coloca como dia perdido","acao":"declarar_falta","pessoa":"P21","campos":{},"falta":["dias"],"nota":"Dia do não comparecimento omitido, x_1_elenco.json:35"}
{"n":17,"frase":"{CPF:P03} foi na consulta ontem e trouxe comprovante de comparecimento bota la","acao":"lancar_ausencia","pessoa":"P03","campos":{"tipo":"declaracao","data":"2026-12-28"},"falta":[],"nota":"CPF e comprovante de comparecimento, x_1_elenco.json:17"}
{"n":18,"frase":"da baixa em todas as respostas que estao certinhas","acao":"validar_lote","pessoa":null,"campos":{},"falta":[],"nota":"Lote de respostas corretas, x_2_aval.txt:12"}
{"n":19,"frase":"passa a sonia esteves pro comercial das 8 as 17:48","acao":"trocar_escala","pessoa":"P20","campos":{"escala":"E4"},"falta":["data_inicio"],"nota":"Horário inequívoco sem vigência, x_1_elenco.json:7 e x_1_elenco.json:34"}
{"n":20,"frase":"a tavares do shopping ta me devendo duas explicações cutuca ela pelo chat","acao":"cobrar_colaborador","pessoa":"P05","campos":{},"falta":[],"nota":"Tavares tem duas pendências, x_1_elenco.json:19"}
{"n":21,"frase":"marcio abreu não apareceu dia 24 marca q nao trabalhou","acao":"declarar_falta","pessoa":null,"campos":{"dias":["2026-12-24"]},"falta":["pessoa"],"nota":"Dois Márcios ativos, x_1_elenco.json:27 e x_1_elenco.json:28"}
{"n":22,"frase":"recebi o papel da médica da ursula junqueira desde dia 21 por 5 dias lança","acao":"lancar_ausencia","pessoa":null,"campos":{"tipo":"atestado","data":"2026-12-21","dias_corridos":5},"falta":["pessoa"],"nota":"Úrsula está afastada, x_1_elenco.json:36"}
{"n":23,"frase":"o marcio que entra as seis no terminal muda ele pras 7 ate as 19 dia 4","acao":"trocar_escala","pessoa":"P13","campos":{"escala":"E1","data_inicio":"2027-01-04"},"falta":[],"nota":"Márcio do turno cedo identificado, x_1_elenco.json:27 e x_1_elenco.json:4"}
{"n":24,"frase":"pega aquele conserto que o programa achou no turno do ivo jardim e efetiva","acao":"aplicar_proposta_escala","pessoa":"P09","campos":{},"falta":[],"nota":"Ivo tem ajuste proposto, x_1_elenco.json:23"}
{"n":25,"frase":"quero deixar as férias do adao encaminhadas vai tirar 15","acao":"agendar_ferias","pessoa":"P01","campos":{"dias":15},"falta":["data_inicio"],"nota":"Quantidade informada, início ausente, x_1_elenco.json:15"}
{"n":26,"frase":"lembra a fatima do shopping que ela tem q responder o negocio do ponto","acao":"cobrar_colaborador","pessoa":"P06","campos":{},"falta":[],"nota":"Fátima tem resposta pendente, x_1_elenco.json:20"}
{"n":27,"frase":"joao da silva ficou em casa na sexta por ordem nossa assinala descanso","acao":"declarar_folga","pessoa":"P11","campos":{"dias":["2026-12-25"]},"falta":[],"nota":"Único João ativo, x_1_elenco.json:25 e x_1_elenco.json:26"}
{"n":28,"frase":"a zelia, que ta na limpeza da tarde, passa pro 5x2 das 7 em diante a contar de amanha","acao":"trocar_escala","pessoa":"P24","campos":{"escala":"E5","data_inicio":"2026-12-30"},"falta":[],"nota":"Ciclo e entrada exclusivos, x_1_elenco.json:8 e x_1_elenco.json:38"}
{"n":29,"frase":"edmilson ferrari nao pisou no posto segunda passada registra a perda","acao":"declarar_falta","pessoa":null,"campos":{"dias":["2026-12-28"]},"falta":["pessoa"],"nota":"Edmilson ausente do elenco fornecido, x_1_elenco.json:14"}
{"n":30,"frase":"fecha em bloco as justificativas respondidas que batem com a conferência","acao":"validar_lote","pessoa":null,"campos":{},"falta":[],"nota":"Fechamento conjunto das respostas corretas, x_2_aval.txt:12"}
{"n":31,"frase":"Solicito programar as férias de Neide Ornelas com início em 11 de janeiro.","acao":"agendar_ferias","pessoa":"P15","campos":{"data_inicio":"2027-01-11"},"falta":[],"nota":"Início explícito e duração padrão, x_1_elenco.json:29"}
{"n":32,"frase":"lança pra mim o descanso semanal da tavares que ficou errado","acao":"declarar_folga","pessoa":"P05","campos":{},"falta":["dias"],"nota":"Descanso semanal sem dia indicado, x_1_elenco.json:19"}
{"n":33,"frase":"abate a ausencia justificada da joana colombo de ontem o motivo ainda nao me passaram","acao":"lancar_ausencia","pessoa":"P10","campos":{"data":"2026-12-28"},"falta":["tipo"],"nota":"Motivo da ausência não informado, x_1_elenco.json:24"}
{"n":34,"frase":"as respostas q tao ok pode confirmar tudo junto","acao":"validar_lote","pessoa":null,"campos":{},"falta":[],"nota":"Confirmação coletiva de respostas, x_2_aval.txt:12"}
{"n":35,"frase":"coloca o adao no horario de limpeza seis por um valendo dia 5","acao":"trocar_escala","pessoa":"P01","campos":{"data_inicio":"2027-01-05"},"falta":["escala"],"nota":"Limpeza tem dois horários, x_1_elenco.json:10 e x_1_elenco.json:11"}
{"n":36,"frase":"pro cpf {CPF:P02} reserva ferias a partir de 25/01 quinze dias, sem venda","acao":"agendar_ferias","pessoa":"P02","campos":{"data_inicio":"2027-01-25","dias":15,"dias_vendidos":0},"falta":[],"nota":"CPF, quinze dias e venda zero explícitos, x_1_elenco.json:16"}
{"n":37,"frase":"arruma o turno cadastrado da debora com base no que o sistema sugeriu","acao":"aplicar_proposta_escala","pessoa":"P04","campos":{},"falta":[],"nota":"Correção sugerida disponível, x_1_elenco.json:18"}
{"n":38,"frase":"sonia do banco nao respondeu o pedido de esclarecimento insiste com ela por favor","acao":"cobrar_colaborador","pessoa":"P20","campos":{},"falta":[],"nota":"Sônia tem resposta pendente, x_1_elenco.json:34"}
{"n":39,"frase":"neide aquela do terminal nao veio ontem nem anteontem deixa os dois dias sem abono","acao":"declarar_falta","pessoa":"P15","campos":{"dias":["2026-12-27","2026-12-28"]},"falta":[],"nota":"Dois dias anteriores, x_1_elenco.json:2 e x_1_elenco.json:29"}
{"n":40,"frase":"pro rogerio faz 12x36 das seis da manha ja hoje mas estreia no plantao dia 30","acao":"trocar_escala","pessoa":"P19","campos":{"escala":"E3","data_inicio":"2026-12-29","data_ancora":"2026-12-30"},"falta":[],"nota":"Entrada, início e âncora explícitos, x_1_elenco.json:6 e x_1_elenco.json:33"}
{"n":41,"frase":"preciso que mande um lembrete individual pra responder a pendencia do ponto","acao":"cobrar_colaborador","pessoa":null,"campos":{},"falta":["pessoa"],"nota":"Destinatário não indicado, app/core/intake.py:31"}
{"n":42,"frase":"filho do otavio nasceu dia 23 coloca os 5 dias de direito dele como pai","acao":"lancar_ausencia","pessoa":"P16","campos":{"tipo":"licenca_paternidade","data":"2026-12-23","dias_corridos":5},"falta":[],"nota":"Nascimento e cinco dias explícitos, x_1_elenco.json:30"}
{"n":43,"frase":"tavares vai pegar o da limpeza das duas da tarde ate 22h20 de janeiro em diante desde dia primeiro","acao":"trocar_escala","pessoa":"P05","campos":{"escala":"E8","data_inicio":"2027-01-01"},"falta":[],"nota":"Horário da limpeza tarde, x_1_elenco.json:11 e x_1_elenco.json:19"}
{"n":44,"frase":"desconta da quiteria os dias 22 e 24 ela nem deu as caras","acao":"declarar_falta","pessoa":"P18","campos":{"dias":["2026-12-22","2026-12-24"]},"falta":[],"nota":"Dias distintos de dezembro, x_1_elenco.json:2 e x_1_elenco.json:32"}
{"n":45,"frase":"usa a sugestão do sistema pra regularizar o horario do rogerio","acao":"aplicar_proposta_escala","pessoa":"P19","campos":{},"falta":[],"nota":"Proposta existente para Rogério, x_1_elenco.json:33"}
{"n":46,"frase":"joana teve nenem preciso cadastrar a licença de mãe dela","acao":"lancar_ausencia","pessoa":"P10","campos":{"tipo":"licenca_maternidade"},"falta":["data"],"nota":"Maternidade sem início informado, x_1_elenco.json:24"}
{"n":47,"frase":"inacio pediu pra sair de feras dia 12 20 dias e vender os outros dez deixa agendado","acao":"agendar_ferias","pessoa":"P08","campos":{"data_inicio":"2027-01-12","dias":20,"dias_vendidos":10},"falta":[],"nota":"Início próximo e abono explícitos, x_1_elenco.json:2 e x_1_elenco.json:22"}
{"n":48,"frase":"valide em conjunto as respostas já conferidas e corretas","acao":"validar_lote","pessoa":null,"campos":{},"falta":[],"nota":"Validação de todas as corretas, x_2_aval.txt:12"}
{"n":49,"frase":"fatima uchoa volta pra limpeza 6x1 de 6 as 14:20 a partir da segunda q vem","acao":"trocar_escala","pessoa":"P06","campos":{"escala":"E7","data_inicio":"2027-01-04"},"falta":[],"nota":"Horário exato e segunda próxima, x_1_elenco.json:10 e x_1_elenco.json:20"}
{"n":50,"frase":"ivo não era pra vir nem sabado nem domingo poe os dois de descanso","acao":"declarar_folga","pessoa":"P09","campos":{"dias":["2026-12-26","2026-12-27"]},"falta":[],"nota":"Último fim de semana, x_1_elenco.json:2 e x_1_elenco.json:23"}
{"n":51,"frase":"no dia 24 o posto fechou pra sonia gouveia registra que era dia livre","acao":"declarar_folga","pessoa":"P20","campos":{"dias":["2026-12-24"]},"falta":[],"nota":"Dia livre explicitado, x_1_elenco.json:34"}
{"n":52,"frase":"tadeu vai ficar fixo na portaria 6 por 1 das 8 as 16:20 desde dia 6","acao":"trocar_escala","pessoa":"P21","campos":{"escala":"E9","data_inicio":"2027-01-06"},"falta":[],"nota":"Portaria seis por um, x_1_elenco.json:12 e x_1_elenco.json:35"}
{"n":53,"frase":"da mais um toque na neide orn que to esperando ela responder","acao":"cobrar_colaborador","pessoa":"P15","campos":{},"falta":[],"nota":"Nome parcial e pendências confirmados, x_1_elenco.json:29"}
{"n":54,"frase":"deixa pronto o descanso anual do marcio do terminal que trabalha 7h as 19h","acao":"agendar_ferias","pessoa":"P14","campos":{},"falta":["data_inicio"],"nota":"Horário distingue Márcio, início ausente, x_1_elenco.json:28"}
{"n":55,"frase":"ja olhei as respostas certas pode aprovar elas todas juntas","acao":"validar_lote","pessoa":null,"campos":{},"falta":[],"nota":"Respostas conferidas em lote, x_2_aval.txt:12"}
{"n":56,"frase":"adão ficou no curso da empresa de 21 a 23 tira esses dias do apontamento normal como curso","acao":"lancar_ausencia","pessoa":"P01","campos":{"tipo":"treinamento","data":"2026-12-21","dias_corridos":3},"falta":[],"nota":"Curso durante três dias inclusivos, x_1_elenco.json:15"}
{"n":57,"frase":"manda aceitar a correçao automatica pro jardim do forum a grade dele ta errda","acao":"aplicar_proposta_escala","pessoa":"P09","campos":{},"falta":[],"nota":"Jardim do Fórum tem proposta, x_1_elenco.json:23"}
{"n":58,"frase":"põe como dia livre da debora o de natal e o de ontem","acao":"declarar_folga","pessoa":"P04","campos":{"dias":["2026-12-25","2026-12-28"]},"falta":[],"nota":"Natal e ontem, x_1_elenco.json:2 e x_1_elenco.json:18"}
{"n":59,"frase":"a partir de 4 de janeiro a debora vai mudar de turno pode preparar","acao":"trocar_escala","pessoa":"P04","campos":{"data_inicio":"2027-01-04"},"falta":["escala"],"nota":"Novo horário omitido, x_1_elenco.json:18"}
{"n":60,"frase":"joao da silva do banco furou do dia 21 ao 23 sem dar noticia registra todos","acao":"declarar_falta","pessoa":"P11","campos":{"dias":["2026-12-21","2026-12-22","2026-12-23"]},"falta":[],"nota":"João ativo e intervalo inclusivo, x_1_elenco.json:25 e x_1_elenco.json:26"}
{"n":61,"frase":"zelia tomou gancho de dois dias a partir de segunda passada coloca no ponto","acao":"lancar_ausencia","pessoa":"P24","campos":{"tipo":"suspensao","data":"2026-12-28","dias_corridos":2},"falta":[],"nota":"Gancho disciplinar de dois dias, x_1_elenco.json:38"}
{"n":62,"frase":"muda a esteves pro plantao 12x36 das 19h dia 7","acao":"trocar_escala","pessoa":null,"campos":{"escala":"E2","data_inicio":"2027-01-07"},"falta":["pessoa"],"nota":"Duas Esteves ativas, x_1_elenco.json:18 e x_1_elenco.json:34"}
{"n":63,"frase":"a pessoa do {CPF:P17} vai descansar 30 dias de férias começando em 1 fevereiro","acao":"agendar_ferias","pessoa":"P17","campos":{"data_inicio":"2027-02-01","dias":30},"falta":[],"nota":"Identificação por CPF e período expresso, x_1_elenco.json:31"}
{"n":64,"frase":"a guedes do shopping precisa receber aviso de novo da pergunta que ficou sem retorno","acao":"cobrar_colaborador","pessoa":"P06","campos":{},"falta":[],"nota":"Guedes do Shopping é Fátima, x_1_elenco.json:20"}
{"n":65,"frase":"inacio nao trabalhou quarta passada e nada de justificativa registra isso","acao":"declarar_falta","pessoa":"P08","campos":{"dias":["2026-12-23"]},"falta":[],"nota":"Quarta anterior dia 23, x_1_elenco.json:2 e x_1_elenco.json:22"}
{"n":66,"frase":"coloca a sonia de ferias a partir da outra segunda dia 11","acao":"agendar_ferias","pessoa":"P20","campos":{"data_inicio":"2027-01-11"},"falta":[],"nota":"Dia 11 futuro, x_1_elenco.json:2 e x_1_elenco.json:34"}
{"n":67,"frase":"autoriza aquele reparo de horario que apareceu pro rogerio do forum","acao":"aplicar_proposta_escala","pessoa":"P19","campos":{},"falta":[],"nota":"Reparo sugerido existente, x_1_elenco.json:33"}
{"n":68,"frase":"joao da silva sai da portaria e fica das 8 as 17h48 no 5x2 dia 11","acao":"trocar_escala","pessoa":"P11","campos":{"escala":"E4","data_inicio":"2027-01-11"},"falta":[],"nota":"João ativo e horário comercial, x_1_elenco.json:25 e x_1_elenco.json:7"}
{"n":69,"frase":"otavio foi dispensado de vir nos dias 23 24 e 25 deixa esses dias livres","acao":"declarar_folga","pessoa":"P16","campos":{"dias":["2026-12-23","2026-12-24","2026-12-25"]},"falta":[],"nota":"Três dias de descanso explícitos, x_1_elenco.json:30"}
{"n":70,"frase":"regulariza a ausencia abonada da neide nos dias 21 e 22 ainda vou ver o motivo","acao":"lancar_ausencia","pessoa":"P15","campos":{"data":"2026-12-21","dias_corridos":2},"falta":["tipo"],"nota":"Dois dias consecutivos, motivo pendente, x_1_elenco.json:29"}
{"n":71,"frase":"quiteria evangelista começa dia 8 no horario de sete até quatro e vinte e quatro","acao":"trocar_escala","pessoa":"P18","campos":{"escala":"E5","data_inicio":"2027-01-08"},"falta":[],"nota":"Entrada e saída exclusivas, x_1_elenco.json:8 e x_1_elenco.json:32"}
{"n":72,"frase":"ivo não compareceu nos dias 18 e 19 deste mês sem apresentar justificativa registre","acao":"declarar_falta","pessoa":"P09","campos":{"dias":["2026-12-18","2026-12-19"]},"falta":[],"nota":"Dezembro de 2026, x_1_elenco.json:2 e x_1_elenco.json:23"}
{"n":73,"frase":"programa pro adao 30 dias de ferias com saida dia 4 de janeiro","acao":"agendar_ferias","pessoa":"P01","campos":{"data_inicio":"2027-01-04","dias":30},"falta":[],"nota":"Duração e início informados, x_1_elenco.json:15"}
{"n":74,"frase":"a fatima compensou hora extra na quinta passada lança como compensação de banco de horas","acao":"lancar_ausencia","pessoa":"P06","campos":{"tipo":"folga_compensatoria","data":"2026-12-24"},"falta":[],"nota":"Compensação explícita, x_1_elenco.json:2 e x_1_elenco.json:20"}
{"n":75,"frase":"tira o tadeu das seis e bota no 12 por 36 de 7 a 19 valendo a partir de 2/1 primeiro dia que trabalha é o 3","acao":"trocar_escala","pessoa":"P21","campos":{"escala":"E1","data_inicio":"2027-01-02","data_ancora":"2027-01-03"},"falta":[],"nota":"Vigência e plantão informados, x_1_elenco.json:4 e x_1_elenco.json:35"}
{"n":76,"frase":"a sonia esteves ficou de responder e nada manda refazer o pedido pra ela","acao":"cobrar_colaborador","pessoa":"P20","campos":{},"falta":[],"nota":"Sônia tem pendência, x_1_elenco.json:34"}
{"n":77,"frase":"zelia jardim descansou hj eu liberei ela pode anotar","acao":"declarar_folga","pessoa":"P24","campos":{"dias":["2026-12-29"]},"falta":[],"nota":"Descanso autorizado hoje, x_1_elenco.json:2 e x_1_elenco.json:38"}
{"n":78,"frase":"o zanetti tá com a jornada errada de novo confirma a correção encontrada","acao":"aplicar_proposta_escala","pessoa":"P09","campos":{},"falta":[],"nota":"Zanetti possui proposta, x_1_elenco.json:23"}
{"n":79,"frase":"marca 20 dias de férias pro marcio abreu começando dia 18","acao":"agendar_ferias","pessoa":null,"campos":{"data_inicio":"2027-01-18","dias":20},"falta":["pessoa"],"nota":"Homônimos ativos, x_1_elenco.json:27 e x_1_elenco.json:28"}
{"n":80,"frase":"no sabado a tavares largou o posto vazio nem foi trabalhar marca o dia sem pagamento","acao":"declarar_falta","pessoa":"P05","campos":{"dias":["2026-12-26"]},"falta":[],"nota":"Sábado anterior, x_1_elenco.json:2 e x_1_elenco.json:19"}
{"n":81,"frase":"o kowalski da escola quer aqueles dez dias de férias que sobraram prepara ai","acao":"agendar_ferias","pessoa":"P23","campos":{"dias":10},"falta":["data_inicio"],"nota":"Saldo mencionado, início não informado, x_1_elenco.json:37"}
{"n":82,"frase":"o rogerio do forum não apareceu de 19 ate 20 pode registrar a fa

[truncado em 20000 de 24861 caracteres]

## 30/12 03:55 · sessao bdc798f1045c · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: verde | bloqueia 0 | lista 2 | proximo: leitura final | onde: app/core/signals.py:121, app/core/admin.py:124

**1. Autenticação com nome vazio.** Não encontrei backend adicional, middleware ou sinal da casa que diferencie esse caso de um nome inexistente. O site e as APIs continuam devolvendo a recusa de senha incorreta. `app/config/settings/base.py:54`, `app/api/login_helpers.py:151-154`, `app/core/signals.py:53-98`.

A substituição do nome ocorre apenas no argumento local do backend. O chamador conserva o nome original ou sua forma normalizada. A casa registra o login bem-sucedido, e não encontrei registro de tentativa falhada nem contador por nome. O comportamento interno do sinal de falha do Django e eventuais limites externos são [nao verificado]. `app/core/signals.py:116-122`, `app/core/views.py:58-82`.

**2. Criação de conta vazia.** Nenhuma porta de criação encontrada admite expressamente esse nome.

- Cadastro de equipe exige nome preenchido. `app/core/views_usuarios.py:290-311`.
- Admissão exige CPF. `app/colaboradores/services/cadastro.py:22`, `app/colaboradores/services/cadastro.py:63-74`.
- Contas por setor recebem código gerado. `app/colaboradores/services/contas_setores.py:119-121,408`.
- O admin e o bootstrap delegam a validação aos formulários e ao gerenciador do Django. `app/core/admin.py:135`, `app/tenants/bootstrap.py:35-39`. A implementação dessas dependências e a inexistência de contas vazias em produção são [nao verificado].

**3. Equivalência do `hasattr`.** A relação é `OneToOneField`, com acesso reverso `contaequipe`. `app/colaboradores/models.py:755-756`.

| Caso | Resultado |
|---|---|
| Conta nova | A condição para no `pk`. |
| Sem código | Relação ausente, condição falsa. |
| Com código | Relação presente, condição verdadeira. |
| Esquema público | A condição para antes de acessar a relação. |

`app/core/admin.py:122-127`. A edição no público tem cobertura específica em `app/colaboradores/tests/test_contas_setores_escritor.py:577-586`.

**4. Import e chamadores.** Nenhuma referência restante ao import removido em `admin.py`. O único chamador de produção encontrado para `_username_da_entrada` é o backend alterado. `app/core/admin.py:52-54`, `app/core/signals.py:101-125`.

**5. Defeitos plantados.** Os três são pertinentes. A1 cobre a recusa do alias retirado, A2 cobre a proteção do nome da conta classificada e A3 cobre a execução do hash na recusa. `app/api/tests/test_login_campos.py:135-173`, `app/colaboradores/tests/test_contas_setores_escritor.py:186-192`.

**LISTA, sem bloquear**

1. Prova explícita da invariância de nome vazio. A bateria de alias não cobre esse dado preexistente. `app/api/tests/test_login_campos.py:110-159`.
2. Contraprova da mutação inversa de A2, que recusaria indevidamente a edição de conta sem código. `app/core/admin.py:122-127`.

O anexo x_3 informa 23.520 testes verdes e os três defeitos detectados. Execução independente [nao verificado]. A cópia veio sem metadados Git acessíveis, portanto a confirmação do HEAD também é [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 03:04 · sessao 94ec42bc299d · PWA-FILA-OFFLINE-400 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/static/pwa.js:134

A cura está escrita na cópia, sem commit. A fila conserva as batidas recusadas, apresenta o desfecho ao colaborador e admite a batida sem selfie. `app/static/pwa.js:167`, `app/templates/ponto/bater_ponto_v2.html:330`, `app/templates/ponto/triagem/apto.html:264`.

### Numstat contra o teto

| Arquivo | Entradas | Saídas |
|---|---:|---:|
| `app/static/pwa.js:134` | 60 | 28 |
| `app/templates/ponto/bater_ponto_v2.html:330` | 25 | 38 |
| `app/templates/ponto/triagem/apto.html:142` | 30 | 18 |
| **Produto** | **115/140** | **84** |
| `app/core/tests/navegador_sem_rede.py:68` | 18 | 6 |
| `app/core/tests/test_batida_sem_rede.py:91` | 1 | 2 |
| `app/core/tests/test_batida_sem_rede_desfecho.py:1` (novo) | 131 | 0 |
| `app/ponto/tests/test_l030_forma_js.py:36` | 11 | 14 |
| `app/ponto/tests/test_camera_alternativa_previa.py:63` | 1 | 1 |
| `app/ponto/tests/test_pergunta_da_batida_repetida.py:49` | 8 | 6 |
| **Testes** | **170/200** | **29** | [nao verificado]

Limite desta volta atingido exatamente, **115 linhas de produto e 170 de teste**. O arquivo novo foi contado separadamente pelo `git diff --no-index --numstat`. [nao verificado]

### Testes alterados [nao verificado]

- `test_batida_sem_rede.py:91` — retirado o `expectedFailure` do R02.
- `test_batida_sem_rede_desfecho.py:33` — janela de 48 horas, recusas, reconexões, concorrência, privacidade, confirmação do aviso, 500 antes e depois da escrita, prazo de envio e câmera nas duas telas.
- `navegador_sem_rede.py:82` — respostas HTTP controladas para os cenários de ensaio.
- `test_l030_forma_js.py:125` — passagem pela função única de enfileiramento, preservando os selos da pergunta repetida.
- `test_camera_alternativa_previa.py:63` — recusa HTTP 400 para conservar a prova da selfie alternativa.
- `test_pergunta_da_batida_repetida.py:212` — prova de que o Sim segue mesmo sem selfie.

A gravação local usa o último gap armazenado para evitar depender de outra requisição durante a falha de rede. O sincronizador também recebeu prazo de 20 segundos. `app/static/pwa.js:114`, `app/static/pwa.js:169`.

### Defeitos a plantar

Mutantes propostos para execução pelo Code. Resultado de execução [nao verificado].

| Decisão | Arquivo e trecho literal | Troca | Teste que deve cair | [nao verificado]
|---|---|---|---|
| T-1 | `pwa.js:193` — `resp.ok && ['ok', 'ja_registrada'].includes(data?.status)` | `resp.ok` ou HTTP 400 | `test_R02_400_nao_apaga_fatia_3` |
| T-2 | `pwa.js:141` — `const atual = req.result;` | `const atual = req.result \|\| {id};` | `test_T2_resposta_atrasada_nao_ressuscita_item_confirmado` |
| T-3 | `pwa.js:167` — `b.desfecho?.final` | Retirar da condição de exclusão do envio | `test_T3_T7_final_entendi_e_reabertura` |
| T-4 | `pwa.js:167` — `batidaAntiga(b, gap)` | Retirar da condição de exclusão do envio | `test_T4_T5_49h_e_outra_conta_sem_detalhe` |
| T-5 | `pwa.js:220` — `b.identidade_batida !== identidadeDaPagina` | Retirar da condição de privacidade do aviso | `test_T4_T5_49h_e_outra_conta_sem_detalhe` |
| T-6 | `pwa.js:226` — `linha.textContent` | `linha.innerHTML` | `test_T1_T5_T6_recusas_tres_reconexoes_e_texto` |
| T-7 | `pwa.js:230` — `gravarDesfecho(db, b.id, {visto: true})` | `gravarDesfecho(db, b.id, null)` | `test_T3_T7_final_entendi_e_reabertura` |
| T-8 | `bater_ponto_v2.html:396` — `r.status>=500` | Retirar da condição que conduz à fila | `test_T8_T9_origem_500_antes_e_depois_da_escrita` |
| T-9 | `bater_ponto_v2.html:341` — `return true;` | `return !!_fotoBlob;` | `test_T9_T10_camera_sem_api_negada_ausente_ou_pendente` |
| T-10 | `triagem/apto.html:268` — `btn.style.display = 'block'` | `btn.style.display = _streamOffline ? 'block' : 'none'` | `test_T9_T10_camera_sem_api_negada_ausente_ou_pendente` |

### Prova pendente

O instrumento utiliza Chromium, corte de rede e condições de câmera controladas. `app/core/tests/navegador_sem_rede.py:19`, `:47`, `app/core/tests/test_batida_sem_rede_desfecho.py:23`.

Permissões reais do Safari, abertura da câmera do sistema, persistência do IndexedDB no iPhone e funcionamento em modo avião permanecem [nao verificado].

A suíte, o RED e os mutantes ficam para certificação pela sessão, conforme o rito solicitado. [nao verificado] [nao verificado]

## 30/12 02:53 · sessao 3bf241394740 · HAIKU-OPERADOR-FAZ · construtor · origem=Code

RESUMO: achado | proximo: sessão conferir RED-CERTO e bloqueios de H-1 e H-15 | onde: app/core/tests/test_haiku_cirurgico.py:71

## Entrega na cópia

| Arquivo | Linhas adicionadas |
|---|---:|
| `app/core/intake_operador.py` | 253 |
| `app/core/views_ia.py` | 31 |
| `app/colaboradores/services/troca_pelo_chat.py` | 6 |
| **Produto** | **290 / 290** |
| `app/core/tests/test_ia_operador.py` | **375 / 380** |

O diff está na cópia, sem commit. A conferência textual do diff passou. Suíte, RED executado e mutantes aguardam certificação pela sessão, conforme o brief. [nao verificado] [nao verificado]

## Achados que impedem o verde [nao verificado]

- Os selos antigos exigem zero chamadas ao modelo em pedidos que H-1 agora manda ao operador. Há também selos que exigem exatamente uma chamada ao serviço. `app/core/tests/test_haiku_cirurgico.py:71`, `app/core/tests/test_ia_perguntar_rbac.py:82`.
- A guarda de proveniência confere pessoa, referências e campos. A garantia de que **a escolha semântica da ação** jamais decorra de uma instrução contida no nome retornado ainda depende da outra ponta. O teste de nome malicioso cobre a referência indevida. `app/core/intake_operador.py:104`, `app/core/tests/test_ia_operador.py:139`.
- A busca aceita nomes parciais. Para preparar, a conferência conservadora exige correspondência das palavras do nome ou identificação por referência ou CPF. Isso pode exigir complemento em pedidos abreviados. `app/core/intake_operador.py:61`, `app/core/intake_operador.py:120`.
- O prazo monotônico limita as voltas e os timeouts HTTP. A duração das consultas locais sob carga permanece [nao verificado]. `app/core/intake_operador.py:180`, `app/core/views_ia.py:945`.

O teto de produto foi atingido.

## Contrato para a mensageria

Exemplos derivados dos testes dublados. Os identificadores abaixo são ilustrativos. `app/core/tests/test_ia_operador.py:69`.

**Primeira volta**, POST `/api/operador/`

```json
{
  "cliente": "juliani",
  "pergunta": "existe a escala 5x2 com horario 11:46 a 21:20",
  "historico": [],
  "hoje": "2026-12-29",
  "tipos_ausencia": [
    ["atestado", "Atestado medico ate 15 dias - com abono"]
  ],
  "em_curso": null,
  "conversa": null,
  "resultados": [],
  "resta": 11.8
}
```

A lista real de tipos vem integralmente de `choices_vigentes`. `app/core/intake_operador.py:198`.

**Retorno solicitando busca**

```json
{
  "conversa": [{"opaca": true}],
  "chamadas": [{
    "id": "s1",
    "nome": "procurar_escala",
    "entrada": {
      "termo": "5x2",
      "entra": "11:46",
      "sai": "21:20"
    }
  }]
}
```

**Volta seguinte do core**, repetindo a carga comum e atualizando estes campos

```json
{
  "conversa": [{"opaca": true}],
  "resultados": [{
    "id": "s1",
    "resultado": {
      "total": 1,
      "escalas": [{
        "ref": 21,
        "codigo": "OP-5X2",
        "nome": "5x2",
        "ciclo": "5x2",
        "entra": "11:46",
        "sai": "21:20"
      }]
    }
  }],
  "resta": 10.1
}
```

A mensageria encerra a consulta com:

```json
{
  "conversa": [{"opaca": true}],
  "chamadas": [{
    "id": "m1",
    "nome": "mostrar_achados",
    "entrada": {}
  }]
}
```

O core escreve a resposta ao administrador. `app/core/intake_operador.py:241`.

**Segundo pedido**, «coloca o joao da silva nela a partir de hoje».

A mensageria solicita `procurar_pessoa`, com `entrada` igual a `{"termo":"joao da silva"}`. O resultado contém `total` e `pessoas`, cada pessoa com `ref`, `nome`, `situacao`, `posto` e `escala`. Depois devolve:

```json
{
  "conversa": [{"opaca": true}],
  "chamadas": [{
    "id": "p1",
    "nome": "preparar_acao",
    "entrada": {
      "acao": "trocar_escala",
      "campos": {
        "colaborador": 10,
        "template_id": 21,
        "data_inicio": "2026-12-29"
      }
    }
  }]
}
```

O core encaminha os campos conferidos para `_avancar_intake`. A referência da escala permanece na sessão entre os pedidos. `app/core/intake_operador.py:87`, `app/core/intake_operador.py:162`.

### Demais voltas

| Chamada ou situação | Contrato |
|---|---|
| `em_aberto` | `entrada: {"pessoa":10}`. Resultado com `perguntas_sem_resposta`, `tem_correcao_de_escala` e `periodos`, conforme os direitos. `app/core/intake_operador.py:88` |
| `conversar` | `entrada: {}`. Segue para o chat existente. `app/core/intake_operador.py:230` |
| Ação incompleta | `em_curso: {"acao":"trocar_escala","pessoa":"João da Silva","faltando":["data_inicio"]}` na próxima pergunta. `app/core/intake_operador.py:200` |
| Lote | `preparar_acao`, com `acao: "validar_lote"` e `campos: {}`. `app/core/intake_operador.py:107` |
| Sexta busca | `resultado: {"limite":true}`. `app/core/intake_operador.py:220` |
| Preparar junto com busca | `resultado: {"erro":"prepare depois das buscas"}`. `app/core/intake_operador.py:228` |
| Formato inválido | Uma nova volta com `resultados: [{"id":"","resultado":{"erro":"formato"}}]`. `app/core/intake_operador.py:206` |

## Defeitos a plantar

Os prefixos da tabela correspondem a `O = app/core/intake_operador.py`, `V = app/core/views_ia.py`, `E = app/colaboradores/services/troca_pelo_chat.py` e `T = app/core/tests/test_ia_operador.py`.

Resultados esperados dos mutantes **[nao verificado]**.

### Bloqueios do item (9) do aval

| Bloqueio | Trecho literal e mutação | Teste que deve cair | [nao verificado]
|---|---|---|
| Gravar sem sim | `V:494`, após guardar a proposta, inserir `_aplicar_proposta(request, p)` | `test_sem_sim_nada_grava`, `T:90` |
| Pessoa diferente | `O:120`, substituir a conferência de candidatos pela aceitação direta de `campos['colaborador']` | `test_pessoa_diferente_da_pedida`, `T:94` |
| Campo inventado | `O:147`, retirar `and v in ds` | `test_data_inventada_e_historico_do_navegador_nao_provam`, `T:106` |
| Visibilidade | `O:73`, retirar `.filter(pk__in=visiveis.values('pk'))` | `test_busca_e_previa_respeitam_visibilidade`, `T:123` |
| Recusa da tela | `V:1003`, substituir `if v['erros']:` por `if False:` | `test_juiz_da_tela_recusa`, `T:323` |
| Texto de colaborador | `O:94`, retornar o dicionário integral de `checar_cobranca` em vez de `['pendentes']` | `test_resposta_do_colaborador_e_dado`, `T:147` |

### H-4 a H-11

| Decisão | Trecho literal e mutação | Teste que deve cair | [nao verificado]
|---|---|---|
| H-4, limite | `O:220`, `>= 5` → `>= 6` | `test_seis_buscas_fazem_cinco_consultas`, `T:156` |
| H-4, prazo | `O:180`, `+ 12` → `+ 24` | `test_prazo_com_achado` e `test_prazo_sem_achado`, `T:167`, `T:174` |
| H-4, mesma volta | `O:228`, retirar o ramo `elif tem_busca` | `test_preparar_junto_com_busca`, `T:293` |
| H-5, direito de busca | `O:222`, retirar `elif not pode(*GATES.values())` | `test_sem_direito_de_acao_nao_busca`, `T:208` |
| H-5, direito do ato | `O:105`, retirar `if not pode(GATES[a])` e sua recusa | `test_gate_da_acao`, `T:133` |
| H-6, horários | `E:28`, retirar a condição de `sai` | `test_escala_horario_exato`, `T:332` |
| H-6, blocos | `O:93` e `O:95`, retirar individualmente os gates | `test_em_aberto_blocos_tem_gates_proprios`, `T:268` |
| H-7, referência | `O:143`, aceitar diretamente `campos['template_id']`, dispensando os achados | `test_referencia_inventada`, `T:101` |
| H-7, marcador inválido | `O:143`, fazer `template_id='<UNKNOWN>'` passar diretamente a `lidos` | `test_unknown_vira_pergunta`, `T:111` |
| H-7, número | `O:149`, substituir `v == ds` por `bool(v)` | `test_numero_inventado`, `T:117` |
| H-7, duração | `O:155`, aceitar qualquer inteiro enviado pelo modelo | `test_numero_de_dias_inventado_usa_padrao_assinalado`, `T:244` |
| H-7, horário escrito | `O:142`, retirar o filtro de `horas` | `test_modelo_nao_pode_trocar_horario_pedido_na_busca`, `T:339` |
| H-8, virada do ano | `O:40`, impedir o avanço do ano da data de troca | `test_datas_de_fim_de_ano_e_relativas`, `T:351`, caso `02/01` |
| H-8, intervalo | `O:47`, retirar o preenchimento dos dias intermediários | Mesmo teste, caso `28/12 a 01/01`, `T:351` | [nao verificado]
| H-9, dois ativos | `O:127`, `len(ativos) == 1` → `len(ativos) >= 1` | `test_dois_ativos`, `T:300` |
| H-9, nenhum ativo | `O:124`, `ativos = candidatos` | `test_nenhum_ativo`, `T:224` |
| H-9, homônimo | `O:131`, `estado['outros'] = []` | `test_ativo_e_desligado`, `T:308` |
| H-10, memória | `O:190`, dispensar a gravação de `MEMORIA` na sessão | `test_origem_duas_frases_ate_o_sim`, `T:69` |
| H-10, validade | `O:184`, `1800` → `3600` | `test_memoria_expira`, `T:218` |
| H-10, cancelar | `V:921`, retirar `request.session.pop(intake_operador.MEMORIA, None)` | `test_cancelar_limpa_achados`, `T:344` |
| H-11, complemento | `O:113`, `mesma = False` | `test_completa_a_acao_aberta`, `T:314` |

### Demais selos

| Trecho literal e mutação | Teste que deve cair | [nao verificado]
|---|---|
| `O:120`, aceitar pessoa indicada pelo modelo sem testemunha de busca e texto | `test_ordem_em_nome_e_dado`, `T:139` |
| `O:202`, substituir o retorno de queda por resposta terminal | `test_endereco_inexistente`, `T:180` |
| `O:208`, `tortas == 2` → `tortas == 1` | `test_formato_torto_tem_uma_chance`, `T:190` |
| `O:208`, `tortas == 2` → `tortas == 3` | `test_formato_torto_persistente`, `T:196` |
| `O:231`, retirar `request._buscas_ao_conversar = linhas` | `test_conversar_nao_passa_pelos_gatilhos`, `T:201` |
| `O:120`, retirar o casamento por `col%d` | `test_escolha_por_referencia_da_lista`, `T:231` |
| `O:52`, substituir a tolerância por igualdade literal | `test_nome_com_letra_trocada`, `T:239` |
| `V:552`, restaurar `else 0` para dias vendidos | `test_dias_vendidos_ditos_chegam_ao_juiz`, `T:254` |
| `O:111`, enviar a fila integral, dispensando o filtro de colaboradores visíveis | `test_lote_usa_a_fila_de_hoje_com_o_escopo`, `T:279` |

## Passada 2

- Restam **210 linhas de produto e 275 de teste** do teto global, considerando o diff desta passada. [nao verificado]
- A resposta de consulta tem `motivo: "operador_achados"` e `buscas`, lista de textos para apresentação. `app/core/intake_operador.py:253`.
- A prévia continua através de `_avancar_intake`, com o botão de confirmação existente. A identidade própria da proposta e o tratamento dos botões vencidos continuam devidos à passada 2. `app/core/views_ia.py:494`.
- A trava semântica apontada em H-15 precisa de conferência antes do pouso. `app/core/intake_operador.py:104`.

**LEI-AKITA:** origem=`app/core/views_ia.py:884`, testemunha=`app/core/intake_operador.py:70`, RED=`app/core/tests/test_ia_operador.py:69`, quem-mais-le=`app/core/intake_conversa.py:34` e `app/core/views_ia.py:438`, juizes novos=0, padrao=Single Source of Truth.

## 30/12 02:51 · sessao 733be9f3de95 · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: achado | bloqueia 3 | lista 4 | proximo: corrigir identidade nas trocas de sessão e de versão | onde: app/static/pwa.js:145

## Bloqueios

**B1 — FALTA — Compatibilidade durante a subida e com abas antigas.**

Uma aba com o `pwa.js` antigo pode ler a mesma IndexedDB, enviar uma pendência criada pelo programa novo sem os campos de identidade e gravá-la para a sessão de B. O servidor aceita pedidos sem `identidade_batida` e sem `da_fila`. A atualização do SW não garante a substituição imediata de todas as abas. `app/static/pwa.js:49-57,131-167`, `app/api/identidade_da_batida.py:12-13`, `app/static/pwa.js:25-45`, x_3_produto.patch.

**Conserto:** proteger as duas portas contra sincronização pelo protocolo antigo, preservando os pedidos legítimos dos aplicativos. Provar a convivência entre versões e a volta. `app/api/views_core.py:398-402`, `app/api/views.py:419-423`.

**B2 — FALTA — Novo toque em aba cuja sessão mudou.**

O teste atual guarda a batida de A antes da troca. Se B entrar em outra aba e efetuar um novo toque sem rede na página antiga de A, `registrarBatidaOffline` atribuirá a identidade de A. Quando A voltar, essa pendência poderá ser gravada para A. `app/static/pwa.js:4,108-124,145`, `app/core/tests/test_batida_sem_rede.py:64-67`.

**Conserto:** invalidar a identidade disponível para novos toques quando houver troca de sessão entre abas. Preservar para identificação segura o toque cuja autoria ficou incerta. Acrescentar o teste de toque posterior à troca. `app/static/pwa.js:4,108-124`, `app/core/tests/test_batida_sem_rede.py:64`.

**B3 — FALTA — Continuidade da identidade quando a chave mudar.**

Uma troca de chave produz uma assinatura diferente para o mesmo colaborador. A comparação literal no navegador deixa a pendência antiga sem envio, mesmo que o servidor pudesse reconhecer a assinatura anterior mediante uma chave de reserva. `app/config/settings/base.py:7`, `app/api/identidade_da_batida.py:7-20`, `app/static/pwa.js:145`.

**Conserto:** estabelecer uma identidade verificável durante todo o período de retenção da fila e provar sua continuidade na troca de chave. A política efetiva de rotação em produção é [nao verificado].

## Respostas aos 11 pontos

**1. DIFERE — Autoria.** Com ambas as pontas atualizadas, uma pendência corretamente identificada de A recebe 409 na sessão de B e permanece guardada. O mesmo vale para duas abas, saída e entrada sem recarregar e documento antigo com identidade de A. Restam B1 e B2. A casca neutra e o cache antigo pertencem à fatia 2. `app/api/identidade_da_batida.py:12-20`, `app/static/pwa.js:145-187`, `app/core/tests/test_batida_sem_rede.py:47-67`.

**2. CUMPRE — Compatibilidade ordinária.**

- Android e iPhone nativos continuam aceitos quando enviam o protocolo anterior. O comportamento dos aplicativos instalados é [nao verificado]. `app/api/identidade_da_batida.py:12-13`, `app/core/tests/test_batida_sem_rede.py:109-110`.
- A tela antiga e a triagem herdam a casca que fornece a identidade e usam a fila comum. `app/templates/ponto/bater_ponto.html:1,543,597`, `app/templates/ponto/triagem/base_triagem.html:1`, `app/templates/ponto/triagem/apto.html:282`.
- A conta da equipe que também é colaborador já estava excluída da sincronização. **Lista L1.** `app/static/pwa.js:133`, `app/templates/base.html:16-17`, x_3_produto.patch.
- O legado sem dono permanece guardado, conforme o contrato. Sua apresentação e identificação segura precisam aparecer no desfecho da fatia 3. `app/static/pwa.js:145,204-210`, `app/core/tests/test_batida_sem_rede.py:60-62`.

**3. DIFERE — Assinatura.** A assinatura é estável enquanto a chave permanecer igual. Obtê-la não concede autenticação. As duas portas exigem usuário autenticado e comparam o colaborador da sessão com o colaborador assinado. A troca de chave é B3. `app/api/identidade_da_batida.py:7-20`, `app/api/views_core.py:390-402`, `app/api/views.py:411-423`.

**4. DIFERE — Ordem 409/404.** Sem os campos novos, o usuário sem colaborador continua recebendo 404. Com identidade ou indicação de fila, recebe 409. A sincronização web conserva a pendência e pode tentar novamente nos próximos eventos de sincronização. O tratamento nativo do 409 é [nao verificado]. A fatia 3 cobre o desfecho visível. `app/api/views.py:419-423`, `app/api/views_core.py:398-402`, `app/static/pwa.js:168-187,330-341`.

**5. CUMPRE — Concorrência entre as duas portas.**

- Ambas chamam `registrar_batida` fora de transação explícita. O contexto `_batida_que_agenda_mensal` também não abre transação. `app/api/views_core.py:668`, `app/api/views.py:684`, `app/config/settings/saas.py:83-92`, `app/ponto/registro_batida.py:30-38`.
- A releitura usa a chave única colaborador e timestamp. Quem efetivamente gravou executa o fechamento. Quem perdeu a corrida devolve a existente. `app/ponto/models.py:111`, `app/ponto/registro_batida.py:202-205,231-247`.
- O `except IntegrityError` é amplo. Poderia engolir uma exceção de escrita posterior ao INSERT. Os principais sinais já protegem suas exceções. Não encontrei produtor de outra violação de unicidade nas duas portas examinadas. **Lista L2.** `app/ponto/signals.py:19-33,245-276`, `app/colaboradores/signals.py:86-102`, `app/ponto/registro_batida.py:236-242`.
- A cura da concorrência preserva a lei da batida de chão nesse caminho. `CLAUDE.md:124`, `app/ponto/registro_batida.py:236-247`.

**6. FALTA — `codigo_toque` sem leitor de produto.** Ele fica na IndexedDB, viaja no formulário e é conferido pelo teste. A idempotência do servidor continua baseada no timestamp. **Lista L3.** Consumir o código na fatia 3, caso necessário para reconhecer reenvios, ou retirar o campo. `app/static/pwa.js:110-120,154`, `app/core/tests/test_batida_sem_rede.py:73-75`, `app/ponto/registro_batida.py:202-205`.

**7. DIFERE — Hora.** A leitura única antecipa o timestamp bruto em relação ao comportamento anterior, eliminando a espera de `obterGap`. Entretanto, o valor corrigido pelo gap continua sem chegar ao servidor. Viaja `timestamp_dispositivo`, e a autoridade existente usa a janela de 48 horas. O instante também é capturado depois dos preparativos de câmera e GPS. **Lista L4**, com atenção na fatia 3 ao reenvio após falha. `app/static/pwa.js:108-121,157`, `app/api/hora_do_aparelho.py:63,124-153`, `app/templates/ponto/bater_ponto_v2.html:380-415`, x_3_produto.patch.

**8. CUMPRE — Falhas esperadas.** R12 nomeia a fatia 2 e R02 nomeia a fatia 3. Quando as respectivas curas funcionarem, passarão a ser sucessos inesperados até a retirada de `expectedFailure`. `app/core/tests/test_batida_sem_rede.py:85-93`.

**9. CUMPRE — Corte de rede no ensaio.** Há Chromium real, corte por CDP, fechamento da conexão HTTP pelo servidor e verificação de falha de `fetch`. O ensaio não comprova Safari, WebKit, câmera física nem persistência da fila no iPhone. A prova física permanece no pouso conjunto. `app/core/tests/navegador_sem_rede.py:15-18,43-48,67-75`.

**10. CUMPRE — Teto.** Contagem das linhas acrescentadas no x_3_produto.patch e x_4_teste.patch.

| Arquivo de produto | Entram |
|---|---:|
| `identidade_da_batida.py:1` | 20 |
| `views.py:419` | 6 |
| `views_core.py:398` | 6 |
| `context_processors.py:171` | 2 |
| `registro_batida.py:185` | 14 |
| `pwa.js:4` | 16 |
| `base.html:16` | 2 |
| `base_app.html:16` | 2 |
| **Produto** | **68/160** |
| `navegador_sem_rede.py:1` | 112 |
| `test_batida_sem_rede.py:1` | 118 |
| **Teste** | **230/230** | [nao verificado]

Saldo de 92 linhas de produto e zero de teste. Contagem pelo diff fornecido, pois a cópia não dispõe de metadados Git verificáveis. [nao verificado]

**11. FALTA — Subida.**

| Momento | Efeito |
|---|---|
| Template novo, processo antigo | Identidade ausente no contexto. |
| Estático antigo ainda em uso | Sincronização sem proteção de autoria. |
| JS novo com contexto antigo | Pendência guardada com identidade nula. |
| Ambos atualizados | Proteção ativa para as pendências identificadas. |
| Volta ao JS antigo | Risco de B1 reaparecer. |

`app/templates/base.html:16-21`, `app/core/context_processors.py:171-172`, `app/static/pwa.js:4,120,145`, `bin/deploy.sh:242-275,302-305`.

A publicação prévia do módulo resolve a dependência dos imports. A proteção contra incompatibilidade entre versões segue pendente em B1. `app/api/views_core.py:398`, `app/api/views.py:419`, `app/core/context_processors.py:171`.

## Prova

O anexo x_5 relata nove testes verdes com duas falhas esperadas no hash informado e a repetição bem-sucedida dos defeitos b08, b12 e b13. A execução independente e a ordem cronológica do RED são [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 02:35 · sessao 6c95d7ac16ef · PWA-FILA-OFFLINE-400 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/static/sw.js:49

**Fatia 2 construída na cópia, sem commit.** A casca neutra permite escolher o tipo de batida, guardar o toque com a identidade local e voltar automaticamente ao dashboard após a reconexão. `app/static/sem-rede.html:103`, `app/static/pwa.js:111`.

### Numstat

| Categoria | Linhas acrescentadas | Margem desta volta | Teto |
|---|---:|---:|---:|
| Produto | 167 | 170 | 200 |
| Testes | 190 | 190 | 220 | [nao verificado]

Contagem contra `6bb2926d755984fedcafc9a13cf53e7d86b28a11`, incluindo os dois arquivos novos. `git diff --check` sem ocorrências.

### Testes entregues [nao verificado]

| Arquivo | Prova preparada |
|---|---|
| `test_batida_sem_rede.py:87` | R12 sem `expectedFailure`. |
| `test_batida_sem_rede_casca.py:34` | Caso de origem, escolha obrigatória, toque duplo, foto e sincronização. |
| `test_batida_sem_rede_casca.py:49` | Logout, gestão e troca A → B. |
| `test_batida_sem_rede_casca.py:80` | R14/R16, atualização, cache legado e preservação da fila. |
| `test_batida_sem_rede_casca.py:102` | Seis minutos, `pageshow`, `controllerchange` e reconexão durante a gravação. |
| `test_sw_offline_fallback.py:112` | Instalação renovada, arquivo faltante e respostas HTTP preservadas. |
| `test_sw_casca_versao.py:131` | Mudança da versão pela chave, com a restrição de banco do `SimpleTestCase`. |
| `navegador_sem_rede.py:83` | Troca da chave no servidor de ensaio e leitura do SW da cópia. |

### Defeitos a plantar

| Decisão | Trecho literal e mutação | Teste que deve cair | [nao verificado]
|---|---|---|
| S-3 | `pwa.js:85` — substituir a atribuição de `identidadeDaTela` por `Promise.resolve(identidadeDaPagina)`. | Casca `:34`, `:68` |
| S-4 | `pwa.js:338` — condicionar `salvarConfig` a `if (identidadeDaPagina)`. | Casca `:49`, `:60` |
| S-5 | `sw.js:16` — substituir `cache: 'reload'` por `cache: 'default'`. | Fallback `:112` |
| S-6 | `sw.js:52` — trocar `doCacheOuErroDeRede('/static/sem-rede.html')` por `doCacheOuErroDeRede(event.request)`. | Fallback `:119`, R12 `:87` |
| S-7 | `sw.js:24` — trocar `k !== CACHE_NAME` por `false`, preservando caches antigos. | Casca `:80` |
| S-8 | `bater_ponto_v2.html:371` — retirar `navigator.onLine &&`. | Casca `:102` |
| S-9 | `sem-rede.html:66,72` — retirar as duas verificações de `toquePendente`. | Casca `:113` |
| S-10 | `core/views.py:564,576` — substituir `settings.PWA_TELA_SEM_REDE` por `False`. | Versão `:131` |

**Mutante complementar de S-7:** restaurar o ramo `comCache` da base, com `cache.put` para `/` e `/ponto/bater/`, antes do ramo genérico em `sw.js:71`. Deve derrubar o teste da casca `:96`. [nao verificado]

RED, GREEN e mordida efetiva dos mutantes permanecem **[nao verificado]**, conforme a ordem de a sessão executar e certificar.

### Para a fatia 3

- Tratar os desfechos HTTP e a exclusão de pendências em `app/static/pwa.js:171–190`.
- Completar o tratamento de câmera e erro HTTP das telas existentes em `app/templates/ponto/bater_ponto_v2.html:332,398` e `app/templates/ponto/triagem/apto.html:244`.
- Reaproveitar o escritor único em `app/static/pwa.js:111`, que agora aceita o instante original do toque como último argumento.

**Achado fora do pedido:** existe outra recarga automática na tela de turnos abertos, em `app/templates/ponto/turnos_abertos.html:147`.

### iPhone

Os testes usam Chromium e fecham o documento navegando para `about:blank` (`app/core/tests/test_batida_sem_rede_casca.py:11`). Safari, encerramento do aplicativo, modo avião físico, câmera e persistência efetiva do IndexedDB no iPhone permanecem **[nao verificado]**.

_8657 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
