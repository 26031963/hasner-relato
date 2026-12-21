# CODEX-ESTADO

> Ultima resposta processada: **21/12/2026 08:16** · publicado em **21/12/2026 08:17** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 21/12 08:16 · sessao 8b02b7b43933 · FOLGA-TRABALHADA-RESOLVE · leitura · origem=Code

RESUMO: verde | proximo: rodar a sonda | onde: app/ponto/services/fechamento.py:648

```python
# Executar no ambiente Django inicializado, pelo leitor da sombra.
# Resultado da execução: [nao verificado].

import datetime as dt
import json
import logging
import signal
import sys

from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from copy import copy
from decimal import Decimal
from types import SimpleNamespace
from unittest.mock import patch


def medir():
    ANO, MES = 2026, 12
    INI = dt.date(2026, 11, 21)
    FIM = dt.date(2026, 12, 20)
    UM = dt.timedelta(days=1)
    NV = '[nao verificado]'
    RUBRICAS = ('200', '243', 'trabalhadas')

    saida = sys.stdout
    falhas = Counter()
    erros = Counter()
    erros_internos = Counter()
    excecoes_motor = Counter()
    alvos = set()
    emitidos = set()
    comparados = set()
    exportacoes = {}
    varredura_finalizada = False

    class Prazo(BaseException):
        pass

    class Indeterminado(Exception):
        pass

    class HipoteseNaoConsumida(Exception):
        pass

    class Mudo:
        def write(self, texto):
            return len(texto)

        def flush(self):
            pass

    class Coletor(logging.Handler):
        def emit(self, registro):
            if registro.exc_info and registro.exc_info[0]:
                erros_internos[registro.exc_info[0].__name__] += 1
            elif registro.levelno >= logging.ERROR:
                erros_internos['ErroDeLogSemClasse'] += 1

    def emitir(registro, **campos):
        print(json.dumps(
            {'registro': registro, **campos},
            ensure_ascii=False,
            allow_nan=False,
        ), file=saida, flush=True)

    def parar(*_):
        raise Prazo()

    # Mesmo controle de falhas engolidas de x_1.
    # app/core/observ.py:60
    def ler(etapa, funcao):
        antes = engolidos()['total']
        logs_antes = sum(erros_internos.values())
        try:
            with transaction.atomic():
                resposta = funcao()
                if (
                    engolidos()['total'] != antes
                    or sum(erros_internos.values()) != logs_antes
                    or connection.needs_rollback
                ):
                    raise Indeterminado()
            return resposta
        except Exception as exc:
            falhas[etapa] += 1
            erros[type(exc).__name__] += 1
            return NV

    def instante(dia):
        return timezone.make_aware(
            dt.datetime.combine(dia, dt.time.min)
        )

    # app/ponto/turnos.py:2992,3295,3380
    # app/escala/utils.py:2488
    # app/ponto/catalogo/vereditos.py:16
    def identificar(c):
        ini, fim = janela_fechamento(MES, ANO, c.empresa)

        carga = turnos.CargaDaJanela(
            [c], ini, fim, dias_anteriores=1,
        )
        mapa = carga.dia_das_batidas(c, ate=agora)
        historico = carga._batidas_lidas.get(agora, {}).get(c.pk, [])

        if set(mapa) - {b.pk for b in historico}:
            raise Indeterminado()

        grupos = defaultdict(list)
        for b in historico:
            d = mapa.get(b.pk)
            if d is not None and INI <= d <= FIM and ini <= d <= fim:
                grupos[d].append(b)

        if not grupos:
            return []

        marcas = sorted(
            {
                b.pk: b
                for t in carga.turnos(c, ate=agora)
                for b in t.batidas
            }.values(),
            key=lambda b: (b.timestamp, b.pk),
        )

        grade = grade_espelho_janela(
            c, marcas, ini, fim, agora=agora, carga=carga,
        )['dias']

        if len(grade) != (fim - ini).days + 1:
            raise Indeterminado()

        celulas = CelulaDia.objects.filter(
            colaborador=c, data__range=(ini, fim),
        )
        humanas = datas_com_decisao_humana(celulas)
        por_dia = {
            cel.data: cel
            for cel in celulas
        }

        resultado = []
        for d, bs in sorted(grupos.items()):
            bs.sort(key=lambda b: (b.timestamp, b.pk))
            tipo = grade[(fim - d).days].get('tipo_dia')

            if not tipo:
                raise Indeterminado()

            if tipo != 'folga' or d in humanas or len(bs) % 2:
                continue

            alteracoes = {
                b.pk: ('E' if i % 2 == 0 else 'S', b.timestamp)
                for i, b in enumerate(bs)
                if b.tipo != ('E' if i % 2 == 0 else 'S')
            }

            if alteracoes:
                resultado.append({
                    'dia': d,
                    'batidas': bs,
                    'alteracoes': alteracoes,
                    'celula': por_dia.get(d),
                    'janela': (ini, fim),
                })

        return resultado

    def algum(valores):
        if True in valores:
            return True
        if NV in valores:
            return NV
        return False

    # app/folha/models.py:75
    # app/folha/export.py:668
    def exportacao_12(eid):
        if eid not in exportacoes:
            exportacoes[eid] = ler('exportacao_12', lambda: {
                'existe_registro': ExportacaoDominio.objects.filter(
                    empresa_id=eid, mes=MES, ano=ANO,
                ).exists(),
                'vigente': competencia_entregue(eid, MES, ANO),
            })
        return exportacoes[eid]

    # app/ponto/janelas.py:87
    # app/chamados/juizes.py:1092
    # app/escala/alimentacao.py:301
    # app/folha/export.py:668,709
    def guardas(c, r):
        dias = {r['dia']}
        dias |= {timezone.localdate(b.timestamp) for b in r['batidas']}

        detalhes = []
        empresas = {c.empresa_id}

        def estado(empresa, d, origem):
            cc = copy(c)
            cc.empresa = empresa

            fim = janela_atual(d, empresa)[1]
            ts = timezone.make_aware(
                dt.datetime.combine(d, dt.time(12))
            )

            return {
                'data': d.isoformat(),
                'origem': origem,
                'empresa_id': empresa.pk,
                'entregue': competencia_entregue(
                    empresa.pk, fim.month, fim.year,
                ),
                'fechada': bool(competencia_fechada(
                    cc, ts, data_turno=d,
                )),
                'trancada': dia_da_pergunta_trancado(
                    colaborador=cc, dia=d,
                ),
                'fechada_para_celula': competencia_fechada_para_celula(
                    empresa.pk, fim.month, fim.year,
                    colaborador_id=c.pk,
                ),
            }

        for d in sorted(dias):
            detalhes.append(estado(c.empresa, d, 'atual'))
            v = vinculo_do_dia_carregado(c.pk, d)

            if v is None:
                detalhes.append({
                    'data': d.isoformat(),
                    'origem': 'historica',
                    'empresa_id': NV,
                    'entregue': NV,
                    'fechada': NV,
                    'trancada': NV,
                    'fechada_para_celula': NV,
                })
            else:
                empresa = v.posto.empresa
                empresas.add(empresa.pk)
                detalhes.append(estado(empresa, d, 'historica'))

        agregado = {
            chave: algum([x[chave] for x in detalhes])
            for chave in (
                'entregue', 'fechada', 'trancada',
                'fechada_para_celula',
            )
        }
        protegida_x1 = algum([
            agregado['entregue'],
            agregado['fechada'],
            agregado['trancada'],
        ])

        return {
            **agregado,
            'protegida_x1': protegida_x1,
            'protegida': algum([
                protegida_x1, agregado['fechada_para_celula'],
            ]),
            'detalhes': detalhes,
            'exportacoes_12': {
                eid: exportacao_12(eid) for eid in sorted(empresas)
            },
        }

    # app/ponto/services/gestao_he.py:69,98
    # app/ponto/models.py:1315,1322
    def estado_he(c, d):
        vivo = estado_por_dia([c.pk], d, d)
        linha = DecisaoHE.objects.filter(
            colaborador=c, data=d,
        ).values('estado', 'origem', 'revogada_em').first()

        return {
            'estado_vigente': estado_do_dia(vivo, c.pk, d),
            'estado_registrado': linha['estado'] if linha else None,
            'origem': linha['origem'] if linha else None,
            'revogada': bool(linha['revogada_em']) if linha else False,
        }

    def minutos(horas):
        valor = Decimal(str(horas)) * Decimal(60)
        if not valor.is_finite():
            raise Indeterminado()
        return valor

    # Mesmo vetor de x_1, pela rubrica efetiva da empresa.
    # app/folha/export.py:388,421,1154
    def vetor(fech, rubricas):
        if fech is None:
            return {k: NV for k in RUBRICAS}

        valores = defaultdict(Decimal)
        faltantes = 0

        for evento, horas in eventos_do_fechamento_da_competencia(fech):
            if not horas:
                continue

            rub = rubricas.get(evento)
            if (
                rub is None
                or rub.tipo != 'horas'
                or not rub.codigo_fopag.isascii()
                or not rub.codigo_fopag.isdigit()
            ):
                faltantes += 1
                continue

            valores[int(rub.codigo_fopag)] += minutos(horas)

        def n(v):
            return float(v.quantize(Decimal('0.0001')))

        return {
            '200': NV if faltantes else n(valores[200]),
            '243': NV if faltantes else n(valores[243]),
            'trabalhadas': n(minutos(fech.horas_trabalhadas)),
            'eventos_sem_rubrica_mensuravel': faltantes,
        }

    # Projeção exclusivamente em memória dos campos diários consumidos
    # pelo exportador. Reproduz a aritmética da linha DiaPago do motor.
    # app/ponto/services/dia_pago.py:109,139,191-298
    # app/ponto/services/fechamento.py:1450-1486
    def projetar_dia(c, d, insumos):
        resultado = insumos['resultado']
        mapa = resultado.dia_da_jornada

        campos = {
            'horas_trabalhadas': 'minutos_trabalhados',
            'horas_noturnas': 'minutos_noturnos_legais',
            'horas_extras_50': 'minutos_extra_50',
            'horas_extras_100': 'minutos_extra_100',
            'horas_extras_100_feriado': 'minutos_extra_100_feriado',
            'horas_intra_indenizada': 'minutos_intrajornada_indenizada',
            'horas_saida_antecipada': 'minutos_saida_antecipada',
        }
        h = dict.fromkeys(campos, 0.0)
        h['horas_folga_trabalhada'] = 0.0
        h['horas_atraso'] = 0.0
        presente = False

        for p in resultado.periodos:
            if _dia_de(p, mapa) == d:
                presente = True
                for campo, atributo in campos.items():
                    h[campo] += (getattr(p, atributo) or 0) / 60

        for lista, campo in (
            ('_ft_certa', 'horas_folga_trabalhada'),
            ('_ft_sem_escala', 'horas_trabalhadas'),
        ):
            for p in insumos[lista]:
                if _dia_de(p, mapa) == d:
                    presente = True
                    h[campo] += (p.minutos_trabalhados or 0) / 60
                    h['horas_noturnas'] += (p.minutos_noturnos_legais or 0) / 60
                    h['horas_intra_indenizada'] += (
                        p.minutos_intrajornada_indenizada or 0
                    ) / 60

        for (p, _, legais), dobra, _ in dobra_da_folga_feriado(
            insumos['_ft_feriado'], mapa,
        ):
            if _dia_de(p, mapa) == d:
                presente = True
                h['horas_extras_100'] += dobra / 60
                h['horas_extras_100_feriado'] += dobra / 60
                h['horas_noturnas'] += (legais or 0) / 60
                h['horas_intra_indenizada'] += (
                    p.minutos_intrajornada_indenizada or 0
                ) / 60

        atraso = insumos['_atrasos_dia'].get(d, 0) or 0
        credito = insumos['_creditos_dia'].get(d, 0) or 0

        h['horas_atraso'] += max(atraso - min(atraso, credito), 0) / 60
        h['horas_trabalhadas'] += (
            insumos['_orfaos_por_dia'].get(d, 0) or 0
        ) / 60

        presente = presente or any(
            d in insumos[chave] for chave in (
                '_atrasos_dia', '_orfaos_por_dia',
                '_faltas_por_dia', '_abono_dia',
                '_prev_dia_m', '_real_dia_m',
                '_furos_afirmaveis',
            )
        )

        if not presente:
            return None

        return SimpleNamespace(
            colaborador=c, mes=MES, ano=ANO, **h,
        )

    # Captura os insumos da mesma passagem do motor de x_1.
    # app/ponto/services/fechamento.py:648,746,1371,1606
    def calcular(c, d, rubricas):
        captura = {}
        chaves = (
            'resultado', '_ft_certa', '_ft_feriado',
            '_ft_sem_escala', '_orfaos_por_dia',
            '_atrasos_dia', '_creditos_dia',
            '_faltas_por_dia', '_abono_dia',
            '_prev_dia_m', '_real_dia_m', '_furos_afirmaveis',
        )
        excecoes_antes = sum(excecoes_motor.values())

        def local(frame, evento, arg):
            if evento == 'exception':
                classe = arg[0]
                if not issubclass(
                    classe, (StopIteration, GeneratorExit, Prazo),
                ):
                    excecoes_motor[classe.__name__] += 1

            elif evento == 'return':
                for chave in chaves:
                    if chave in frame.f_locals:
                        captura[chave] = frame.f_locals[chave]
            return local

        def rastrear(frame, evento, arg):
            if (
                evento == 'call'
                and frame.f_code is recalcular_fechamento_mes.__code__
            ):
                frame.f_trace_lines = False
                return local
            return None

        anterior = sys.gettrace()
        try:
            sys.settrace(rastrear)
            f = recalcular_fechamento_mes(
                MES, ANO,
                colaborador_ids=[c.pk],
                somente_leitura=True,
                lavrar_dias_pagos=False,
                calcular_devido=True,
                retornar_objeto=True,
                propagar_falha=True,
                agora=agora,
            ).get(c.pk)
        finally:
            sys.settrace(anterior)

        if f is None or sum(excecoes_motor.values()) != excecoes_antes:
            raise Indeterminado()

        return {
            'mensal': vetor(f, rubricas),
            'dia': ler('projecao_dia', lambda: vetor(
                projetar_dia(c, d, captura), rubricas,
            )),
            'grade_indeterminada': any(
                getattr(f, campo) is None
                for campo in (
                    'minutos_previstos',
                    'minutos_realizados',
                    'minutos_abonados',
                )
            ),
        }

    # Hipótese E,S,E,S de x_1, limitada às PKs deste dia-alvo.
    # app/ponto/turnos.py:2992
    # app/ponto/services/fechamento.py:868-870
    def calcular_ordenado(c, r, rubricas):
        alteracoes = r['alteracoes']
        li, lf = limites_das_batidas_da_apuracao(*r['janela'])
        recebidas = set()
        real_bap = turnos.batidas_apuraveis

        def bap(colab, ini=None, fim=None, *, batidas=None):
            resposta = real_bap(colab, ini, fim, batidas=batidas)
            carga_motor = (
                getattr(colab, 'pk', colab) == c.pk
                and ini == li and fim == lf
            )

            def copiar(b):
                if b.pk in alteracoes:
                    if carga_motor:
                        recebidas.add(b.pk)
                    copia = copy(b)
                    copia.tipo = alteracoes[b.pk][0]
                    return copia
                return b

            if batidas is not None:
                return [copiar(b) for b in resposta]

            class Copiadas(resposta._iterable_class):
                def __iter__(self):
                    for b in super().__iter__():
                        yield copiar(b)

            resposta._iterable_class = Copiadas
            return resposta

        with patch.object(turnos, 'batidas_apuraveis', bap):
            resposta = calcular(c, r['dia'], rubricas)

        if not set(alteracoes).issubset(recebidas):
            raise HipoteseNaoConsumida()

        return resposta

    def comparar(g, a, o):
        def obter(v, codigo):
            return v.get(codigo, NV) if isinstance(v, dict) else NV

        return {
            codigo: {
                'gravado': obter(g, codigo),
                'devido_atual': obter(a, codigo),
                'devido_ordenado': obter(o, codigo),
            }
            for codigo in RUBRICAS
        }

    # app/ponto/models.py:286,330,403
    def financeiro(c, r):
        d = r['dia']
        rubricas = _rubricas_map(c.empresa)

        gravado = ler('mensal_gravado', lambda: vetor(
            FechamentoMensal.objects.filter(
                colaborador=c, mes=MES, ano=ANO,
            ).first(),
            rubricas,
        ))

        gravado_dia = ler('dia_gravado', lambda: vetor(
            DiaPago.objects.filter(
                colaborador=c, mes=MES, ano=ANO,
                data=d, tipo=DiaPago.TIPO_DIA, versao='motor',
            ).first(),
            rubricas,
        ))

        atual = ordenado = NV

        if r['janela'] == (INI, FIM):
            atual = ler('devido_atual', lambda: calcular(
                c, d, rubricas,
            ))
            ordenado = ler('devido_ordenado', lambda: calcular_ordenado(
                c, r, rubricas,
            ))

        def parte(resposta, chave):
            return resposta[chave] if isinstance(resposta, dict) else NV

        mensal = comparar(
            gravado, parte(atual, 'mensal'), parte(ordenado, 'mensal'),
        )
        diario = comparar(
            gravado_dia, parte(atual, 'dia'), parte(ordenado, 'dia'),
        )

        return {
            'minutos_competencia': mensal,
            'minutos_dia': diario,
            'grade_indeterminada_atual': parte(
                atual, 'grade_indeterminada',
            ),
            'grade_indeterminada_ordenada': parte(
                ordenado, 'grade_indeterminada',
            ),
        }

    def executar():
        ini, fim = turnos.janela_com_pad(INI, FIM)

        ids = list(
            turnos.batidas_apuraveis(None)
            .filter(
                timestamp__gte=instante(ini),
                timestamp__lt=instante(fim + UM),
                timestamp__lte=agora,
            )
            .order_by('colaborador_id')
            .values_list('colaborador_id', flat=True)
            .distinct()
        )

        for cid in ids:
            c = ler('colaborador', lambda: Colaborador.objects
                    .select_related('empresa').get(pk=cid))
            if c == NV:
                continue

            rows = ler('identificacao', lambda: identificar(c))
            if rows == NV:
                continue

            for r in rows:
                d = r['dia']
                alvos.add((cid, d))
                cel = r['celula']

                g = ler('guardas', lambda: guardas(c, r))
                he = ler('decisao_he', lambda: estado_he(c, d))
                f = ler('financeiro', lambda: financeiro(c, r))

                if f != NV and all(
                    v != NV
                    for rubrica in f['minutos_dia'].values()
                    for v in rubrica.values()
                ):
                    comparados.add((cid, d))

                emitir(
                    'DP_comp12',
                    colaborad

[truncado em 20000 de 26205 caracteres]

## 21/12 08:16 · sessao ff4209db4abe · ESMERIL-DA-FABRICA · construtor · origem=Code

**ESMERIL-DA-FABRICA — censo_420: selo verde, meta de tempo não atingida.** [nao verificado]

Alterei exclusivamente `bin/tests/test_censo_antes_da_vaga.sh`, com reaproveitamento dos payloads, preparação dos avais e execução das sondas pelo forno existente. (`:635,727,1532,1809,2164,2265`)

| Medição | Origem | Controle | Mutantes mortos | Tempo | RC |
|---|---:|---:|---:|---:|---:|
| Base | 8 | 8 | 168 | 389,67 s | 0 |
| Curado | 8 | 8 | 168 | 601,84 s | 0 |

Fontes: `censo-validacao.log:14-20` e `bin/tests/test_censo_antes_da_vaga.sh:34,156-161`.

A carga inicial foi de 8,51 na base e 16,19 na candidata. A equivalência das condições de carga ficou **[nao verificado]**. (`censo-validacao.log:19,27`)

**RED comprovado:** substituí `brief.md` por `brief_ruim.md` na devolução do payload reutilizado. O controle falhou em `agent-aval-sem-confere-nega`, e o selo inteiro saiu rc 2. A candidata limpa foi restaurada. (`censo-red.log:5,180-182`; `censo-validacao.log:25`)

- `bash -n` verde. Shellcheck indisponível. (`censo-validacao.log:1-2,26`) [nao verificado]
- Tabela dos 168 mutantes idêntica à base. (`censo-validacao.log:6`)
- SHA-256 do arquivo entregue: `cc745c79bebd2929a47a47759a019723cab284586733b1d5b6d555f276e20f0f`. (`censo-validacao.log:4`)

O commit fica reservado ao wrapper pela proibição expressa nas REGRAS. SHA do commit **[nao verificado]**. [nao verificado]

**Encerrado conforme D4**, pois a medição integral superou 360 s. Certificação e pouso pendentes **[nao verificado]**. [nao verificado]

## 21/12 08:16 · sessao 414100bd9c97 · BO-ROTULO-FILA-DO-VERIF-RF2 · construtor · origem=Code

## RF2 — cura construída, certificação pendente

**Base conferida:** `4d7a522c175e33f4605d5f97ec75756ad5f20d67`. Árvore `a3f751dcf74afc91d59f9c2d7ae025db6b05f757`.

Somente os três arquivos autorizados foram alterados.

- Texto vigente da projeção, instante do ato e instância ORM preservada. (`app/chamados/services/fio.py:314–330`)
- RED pelo GET, com controle de textos divergentes, julgamento C6 e validação pelo ato. (`app/api/tests/test_rotulo_da_espera_no_app.py:206–260`)
- Convergência no GET seguinte à janela consulta–prefetch, tanto na resposta quanto na correção. (`app/api/tests/test_rotulo_da_espera_no_app.py:534–602`)
- Órfão `perguntas_julgadas` removido, preservadas as três asserções. (`app/folha/tests/test_os6_botao_do_dia_c6.py:319–326`)

## Evidências de execução

Prova complementar em memória, executando os corpos reais da redução, do wrapper e da espera. (`app/chamados/models.py:5024–5077,5150–5163`, `app/chamados/services/fio.py:252–264,314–330`)

| Execução | Casos | Falhas | RC |
|---|---:|---:|---:|
| Base | 7 | 5 | 1 |
| Cura | 7 | 0 | 0 |
| Mutante | 7 | 5 | 1 |

**Mutante M1:** restaurar `return self._leitura.resposta_colab` em `app/chamados/services/fio.py:326`. Executado em memória. Reproduziu as cinco falhas da base, incluindo `07:13` entregue quando a projeção estava vazia.

**RED pelo GET e módulos:** [nao verificado]. A tentativa antes da cura e a execução posterior dos sete módulos pararam na importação do Django.

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test \
  api.tests.test_rotulo_da_espera_no_app \
  chamados.tests.test_e4c_f2_leitura_do_ato \
  chamados.tests.test_e4c_f5_opus_models \
  folha.tests.test_os6_botao_do_dia_c6 \
  api.tests.test_chamados_v2_destino \
  api.tests.test_f2_teto_consultas_app \
  api.tests.test_hx_api_chamado_vivo \
  --settings=config.settings_test
```

Resultado: `ModuleNotFoundError: No module named 'django.core'`, rc 1. (`app/manage.py:11–16`)

Ruff: `command not found`, rc 127 [nao verificado]. Compilação em memória dos três Python e `git diff --check` passaram.

## Censo dos leitores

- GET do app, janela, C6, espera e correção. (`app/chamados/services/janela_colab.py:94–99`, `app/chamados/services/pergunta_no_app.py:86–89`, `app/api/views.py:1098,1124,1152`, `app/chamados/juizes.py:1599`)
- Web, fio administrativo e modelo conservam o caminho de carga convencional. (`app/chamados/views.py:235`, `app/chamados/services/fio.py:349–351,517,567`, `app/chamados/models.py:2725`)
- Aviso, cobrança e consulta avulsa conservam a consulta convencional. (`app/chamados/services/aviso_pendencia.py:9`, `app/chamados/services/cobranca.py:48`, `app/api/views.py:2471`)

## Entrega à sessão coordenadora

Linha para o corpo do commit, conforme `CLAUDE.md:55–65` e `app/docs/GLOSSARIO.md:11`.

```text
LEI-AKITA: origem=chamados/services/fio.py:325, testemunha=DecisaoPergunta.composta, RED=test_RED_RF2_GET_le_instante_do_ato_e_texto_da_projecao, quem-mais-le=GET app/web/C6/janela/fio/cobranca/aviso, juizes novos=0, padrao=Single Source of Truth
```

Registrar na E4D a janela consulta–prefetch aceita pelo aval 2112-0745. (`app/docs/BACKLOG.md:2433`)

Novo SHA, RED-CERTO pelo GET, inteira e opus final permanecem **[nao verificado]**, sujeitos à execução pelo Code. O commit ficou a cargo do wrapper, conforme as restrições expressas do despacho. [nao verificado]

## 21/12 08:13 · sessao 4a64ebd5a5b7 · NOTURNO-NAO-APURADO · leitura · origem=Code

RESUMO: verde | proximo: rodar a sonda | onde: app/ponto/services/fechamento.py:648

```python
import json
from collections import Counter, defaultdict
from contextlib import ExitStack
from datetime import timedelta
from types import SimpleNamespace
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from escala.servico_jornada import turno_cruza_meia_noite
from escala.utils import marcos_dna_periodo
from folha.export import _rubricas_map
from folha.models import ExportacaoDominio
from ponto import motor_calculo_v2 as motor
from ponto.calculador.nucleo import periodos_do_resultado
from ponto.calculador.regras import particionar_ft
from ponto.janelas import janela_fechamento, periodo_apuracao
from ponto.models import DiaPago, FechamentoMensal
from ponto.services import fechamento
from ponto.turnos import _data_do_turno

MES, ANO = 12, 2026
INI, FIM = periodo_apuracao(MES, ANO, 21)
EPS = 0.00001
MINIMO_LEGAL = 0.6  # 0,01 hora; app/docs/RELATO.md:13115

FONTE_REGRA = (
    "app/docs/CORTES.md:755; app/docs/CORTES.md:766; "
    "app/ponto/motor_calculo_v2.py:1089"
)


def emitir(tipo, dados, fonte):
    print(tipo, json.dumps(
        dict(dados, fonte=fonte),
        ensure_ascii=False, default=str, sort_keys=True,
    ))


def suspeita_d1(m, dia, p):
    # Triagem conservadora pela geometria da vespera.
    # app/ponto/turnos.py:255 e :1241.
    _, dia_juiz = m._dia_do_turno_do_par(p.entrada)
    if dia_juiz is not None and dia_juiz != dia:
        return "D+1: divergencia de dia do turno [nao verificado]"

    if p.saida is None or timezone.localdate(p.entrada) != dia:
        return None

    ontem = dia - timedelta(days=1)
    previsto = m._previsto_do_dia(ontem)
    if previsto is None:
        return "insumo da vespera indisponivel [nao verificado]"
    if previsto <= 0:
        return None

    marcos = marcos_dna_periodo(
        m._colab_do_calculo, ontem, ontem,
        celulas=m.celulas_alimentadas,
    ).get(ontem)

    if not marcos:
        leitor = getattr(m, "_marcos_do_dia_fn", None)
        marcos = leitor(ontem) if callable(leitor) else None

    if not marcos or not all(marcos[:2]):
        return "marcos da vespera indisponiveis [nao verificado]"

    if turno_cruza_meia_noite(*marcos[:2]):
        dia_geometrico = _data_do_turno(
            SimpleNamespace(timestamp=p.entrada),
            marcos[:2],
            SimpleNamespace(timestamp=p.saida),
        )
        if dia_geometrico == ontem:
            return "D+1: possivel fragmento da vespera [nao verificado]"

    return None


def apurar(colab, agora):
    intervalos = {}
    janelas = {}
    mudancas = {}
    apuracoes = []

    bloquear = motor.MotorBase._dia_sem_previsto_fora_da_janela
    janela_original = motor.MotorBase._janela_do_dia
    compor = fechamento.apurar_por_fatia

    def observar_janela(self, entrada, saida=None):
        j = janela_original(self, entrada, saida)
        janelas[id(self), entrada, saida] = (self, j)
        return j

    def observar_periodo(original):
        def calcular(self, entrada, saida, intervalos=(), **kwargs):
            pausas = tuple(intervalos or ())
            p = original(self, entrada, saida, pausas, **kwargs)
            registro_pausas[id(p)] = (p, pausas)
            return p
        return calcular

    registro_pausas = intervalos

    def observar_bloqueio(self, dia, entrada, p):
        antes = len(self._sem_previsto_fora)
        legal = float(p.minutos_noturnos_legais or 0)
        e, s = p.efetivo_entrada, p.efetivo_saida

        bloquear(self, dia, entrada, p)

        motivos = []
        if len(self._sem_previsto_fora) != antes:
            if self.eh_feriado(dia):
                return
            caso, novo = "folga", legal
        else:
            if not (p.entrada and e and s
                    and p.entrada < e and p.entrada < s):
                return

            caso, novo = "entrada", None
            registro = intervalos.get(id(p))
            janela = janelas.get((id(self), p.entrada, p.saida))
            j = janela[1] if janela and janela[0] is self else None

            if j is None:
                motivos.append("janela original indisponivel")
            else:
                if j["dia"] != dia:
                    motivos.append("D+1: dia da janela diverge da apuracao")
                if not (
                    isinstance(self, (motor.Motor12x36, motor.MotorComercial))
                    and self.CAUDA_DO_TURNO_QUE_CRUZA_NO_TRABALHADO
                    and turno_cruza_meia_noite(j["hi"], j["hf"])
                ):
                    motivos.append("fora do alcance do aval 1915")

            if registro and registro[0] is p:
                pausas = self._intervalos_na_janela(
                    p.entrada, s, registro[1],
                )
                _, novo = self.calcular_noturnas(p.entrada, s, pausas)
            else:
                motivos.append("pausa original indisponivel")

        decisoes = getattr(self, "_he_decisoes", None)
        estado = (
            "incerto" if decisoes is None
            else decisoes.get(dia) or "pendente"
        )

        if estado not in ("nao", "pendente"):
            motivos.append("decisao HE incerta ou incompatível")

        # Analisa a vespera somente para candidatos a deficit.
        if novo is None or novo - float(p.minutos_noturnos_legais or 0) > EPS:
            risco = suspeita_d1(self, dia, p)
            if risco:
                motivos.append(risco)

        mudancas[id(p)] = {
            "periodo": p,
            "caso": caso,
            "novo": novo,
            "estado": estado,
            "fator": self.fator_hora_noturna,
            "motivos": motivos,
        }

    def observar_composicao(*args, **kwargs):
        ap = compor(*args, **kwargs)
        if (args[0].pk == colab.pk
                and kwargs.get("competencia") == (ANO, MES)
                and kwargs.get("carregar_bordas_da_geometria")):
            apuracoes.append(ap)
        return ap

    with ExitStack() as patches:
        for classe in (
            motor.Motor12x36,
            motor.MotorTurnoPartido,
            motor.MotorComercial,
        ):
            patches.enter_context(patch.object(
                classe, "calcular_periodo",
                observar_periodo(classe.calcular_periodo),
            ))

        patches.enter_context(patch.object(
            motor.MotorBase, "_janela_do_dia", observar_janela,
        ))
        patches.enter_context(patch.object(
            motor.MotorBase, "_dia_sem_previsto_fora_da_janela",
            observar_bloqueio,
        ))
        patches.enter_context(patch.object(
            fechamento, "apurar_por_fatia", observar_composicao,
        ))

        mensais = fechamento.recalcular_fechamento_mes(
            MES, ANO,
            empresa_id=colab.empresa_id,
            colaborador_ids=[colab.pk],
            somente_leitura=True,
            lavrar_dias_pagos=False,
            retornar_objeto=True,
            calcular_devido=True,
            propagar_falha=True,
            agora=agora,
        )

    if colab.pk not in mensais or len(apuracoes) != 1:
        return None

    return mensais[colab.pk], apuracoes[0], mudancas


def linhas(colab, leitura, rubrica):
    mensal, ap, mudancas = leitura
    r = ap.resultado

    _, feriados, _ = particionar_ft(
        colab, r, ap.contexto_por_periodo_ft, {},
        competencia=(ANO, MES),
    )
    promovido = {
        id(f.periodo): f.minutos_noturnos_legais for f in feriados
    }

    por_dia = defaultdict(list)
    atuais = defaultdict(float)
    pares = Counter()

    for p in periodos_do_resultado(r):
        dia = r.dia_da_jornada[id(p)]
        por_dia[dia].append(p)
        atuais[dia] += float(
            promovido.get(id(p), p.minutos_noturnos_legais) or 0
        )
        if p.saida is not None:
            pares[p.entrada, p.saida] += 1

    lavra = defaultdict(list)
    for dia, tipo, horas in DiaPago.objects.filter(
        colaborador=colab, mes=MES, ano=ANO, versao="motor",
    ).values_list("data", "tipo", "horas_noturnas"):
        if tipo == DiaPago.TIPO_DIA:
            lavra[dia].append(float(horas or 0) * 60)

    gravado = FechamentoMensal.objects.filter(
        colaborador=colab, mes=MES, ano=ANO,
    ).first()

    total_lavra = round(sum(sum(v) for v in lavra.values()) / 60, 2)
    concilia_mes = (
        gravado is not None
        and abs(total_lavra - float(gravado.horas_noturnas or 0)) < EPS
        and abs(total_lavra - float(mensal.horas_noturnas or 0)) < EPS
    )

    for dia, ps in sorted(por_dia.items()):
        if not INI <= dia <= FIM:
            continue

        candidatos = [
            (p, mudancas[id(p)]) for p in ps if id(p) in mudancas
        ]
        if not candidatos:
            continue

        motivos = {
            motivo
            for _, m in candidatos
            for motivo in m["motivos"]
        }
        admin = set()

        fechados = sorted(
            (p.entrada, p.saida) for p in ps if p.saida is not None
        )

        if any(p.turno_aberto or p.saida is None for p in ps):
            admin.add("par aberto: conferir batida faltante")

        if (any(pares[par] > 1 for par in fechados)
                or any(s > e2 for (_, s), (e2, _) in
                       zip(fechados, fechados[1:]))):
            admin.add(
                "par repetido ou sobreposto: conferir batidas e pareamento"
            )

        if any(id(p) in promovido for p, _ in candidatos):
            motivos.add("promocao de feriado")

        pago = lavra[dia][0] if len(lavra[dia]) == 1 else None
        if (pago is None or abs(pago - atuais[dia]) >= EPS
                or not concilia_mes):
            motivos.add("DiaPago/mensal sem conciliacao")

        codigo = getattr(rubrica, "codigo_fopag", None)
        if not codigo or getattr(rubrica, "tipo", None) != "horas":
            motivos.add("rubrica adicional_noturno ausente ou unidade invalida")

        delta = relogio = None
        if all(m["novo"] is not None for _, m in candidatos):
            parcelas = [
                (float(m["novo"]) - float(p.minutos_noturnos_legais or 0),
                 m["fator"])
                for p, m in candidatos
            ]
            delta = sum(v for v, _ in parcelas)
            relogio = sum(v / fator for v, fator in parcelas)
            if any(v < -EPS for v, _ in parcelas):
                motivos.add("variacao negativa no candidato")
        else:
            motivos.add("deficit nao quantificavel")

        if delta is not None and abs(delta) < EPS and not (motivos or admin):
            continue

        # Categorias mutuamente exclusivas por colaborador e dia.
        # app/docs/CORTES.md:755; app/docs/PROMPTS.md:3992.
        motivos.update(admin)
        confirmado = None

        if any(m.startswith("D+1:") for m in motivos):
            categoria = "EXCLUIDO"
        elif admin:
            categoria = "ADMIN BATIDA L-099"
        elif motivos:
            categoria = "EXCLUIDO"
        elif delta <= EPS:
            continue
        elif delta + EPS < MINIMO_LEGAL:
            categoria = "EXCLUIDO"
            motivos.add("abaixo de 0,01 hora")
            confirmado = delta
        else:
            categoria = "DP"
            confirmado = delta

        yield {
            "categoria": categoria,
            "colab_id": colab.pk,
            "empresa_id": colab.empresa_id,
            "data": dia,
            "rubrica": codigo,
            "casos": sorted({m["caso"] for _, m in candidatos}),
            "he": sorted({m["estado"] for _, m in candidatos}),
            "motivos": sorted(motivos),
            "minutos_legais": confirmado,
            "minutos_relogio": relogio if confirmado is not None else None,
            "estimativa_bruta_nao_confirmada": (
                delta if confirmado is None else None
            ),
        }


def resumo(registros):
    confirmados = [
        x["minutos_legais"] for x in registros
        if x["minutos_legais"] is not None
    ]
    estimativas = [
        x["estimativa_bruta_nao_confirmada"] for x in registros
        if x["estimativa_bruta_nao_confirmada"] is not None
    ]
    return {
        "linhas_colab_dia": len(registros),
        "colabs_distintos": len({x["colab_id"] for x in registros}),
        "linhas_deficit_confirmado": len(confirmados),
        "minutos_legais_confirmados": round(sum(confirmados), 6),
        "linhas_com_estimativa_nao_confirmada": len(estimativas),
        "minutos_legais_estimativa_bruta": (
            round(sum(estimativas), 6) if estimativas else None
        ),
        "linhas_sem_estimativa": (
            len(registros) - len(confirmados) - len(estimativas)
        ),
    }


def main():
    if connection.settings_dict["NAME"] != "sombra":
        raise SystemExit("Esta sonda exige o banco sombra.")

    agora = timezone.now()
    registros = []
    sem_apuracao = []
    rubricas = {}

    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute(
                "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
            )

        exportacoes = list(ExportacaoDominio.objects.filter(
            mes=MES, ano=ANO,
        ).values_list("pk", "empresa_id"))

        emitir("EXP", {
            "mes": MES,
            "ano": ANO,
            "existe": bool(exportacoes),
            "quantidade": len(exportacoes),
            "id_empresa": exportacoes,
        }, "app/folha/models.py:75")

        colabs = list(fechamento.universo_da_competencia(
            MES, ANO,
        ).select_related("empresa").order_by("pk"))

        for colab in colabs:
            empresa_id = colab.empresa_id

            if janela_fechamento(MES, ANO, colab.empresa) != (INI, FIM):
                sem_apuracao.append(colab.pk)
                emitir("SEM_APURACAO", {
                    "colab_id": colab.pk,
                    "motivo": "corte da empresa diverge de 21",
                }, "app/ponto/janelas.py:66")
                continue

            if empresa_id not in rubricas:
                rubricas[empresa_id] = _rubricas_map(
                    colab.empresa
                ).get("adicional_noturno")

                rub = rubricas[empresa_id]
                emitir("RUB", {
                    "empresa_id": empresa_id,
                    "codigo": getattr(rub, "codigo_fopag", None),
                    "tipo": getattr(rub, "tipo", None),
                }, "app/folha/export.py:1154")

            try:
                with transaction.atomic():
                    leitura = apurar(colab, agora)
                    if leitura is not None:
                        registros.extend(list(linhas(
                            colab, leitura, rubricas[empresa_id],
                        )))
            except Exception as exc:
                sem_apuracao.append(colab.pk)
                emitir("SEM_APURACAO", {
                    "colab_id": colab.pk,
                    "motivo": type(exc).__name__,
                    "estado": "[nao verificado]",
                }, "app/ponto/services/fechamento.py:1562")
                continue

            if leitura is None:
                sem_apuracao.append(colab.pk)
                emitir("SEM_APURACAO", {
                    "colab_id": colab.pk,
                    "motivo": "apuracao indisponivel [nao verificado]",
                }, "app/ponto/services/fechamento.py:991")

        grupos = defaultdict(list)
        excluidos = defaultdict(list)

        for x in registros:
            grupos[x["categoria"]].append(x)
            if x["categoria"] == "EXCLUIDO":
                excluidos[tuple(x["motivos"])].append(x)

        emitir("COBERTURA", {
            "inicio": INI,
            "fim": FIM,
            "universo": len(colabs),
            "apurados": len(colabs) - len(sem_apuracao),
            "sem_apuracao": len(sem_apuracao),
            "estado": "incompleto" if sem_apuracao else "medido",
        }, "app/ponto/services/fechamento.py:505")

        emitir("TOTAL", resumo(registros), FONTE_REGRA)

        for categoria in ("DP", "ADMIN BATIDA L-099", "EXCLUIDO"):
            emitir("CONTAGEM", dict(
                resumo(grupos[categoria]), categoria=categoria,
            ), "app/docs/PROMPTS.md:3992; app/docs/LEIS.md:124")

        for motivos, itens in sorted(excluidos.items()):
            emitir("CONTAGEM_EXCLUIDOS", dict(
                resumo(itens), motivos=motivos,
            ), FONTE_REGRA)

        for x in sorted(registros, key=lambda v: (
            v["categoria"], v["empresa_id"], v["colab_id"], v["data"],
        )):
            saida = dict(x)
            for campo in (
                "minutos_legais",
                "minutos_relogio",
                "estimativa_bruta_nao_confirmada",
            ):
                if saida[campo] is not None:
                    saida[campo] = round(saida[campo], 6)

            if x["categoria"] == "DP":
                saida["reconferir_he_antes_de_lancar"] = True

            emitir(x["categoria"], saida, FONTE_REGRA)


main()
```

**Diferenças para x_1**

- Competência 12/2026, universo integral do fechamento e janela de 21/11 a 20/12. `app/ponto/janelas.py:22`, `app/ponto/services/fechamento.py:505`.
- Removidos os PKs e as exclusões nominais da competência anterior. D+1 passa por triagem conservadora pela geometria da véspera. A atribuição definitiva permanece [nao verificado]. `app/ponto/turnos.py:255`.
- Aplicado o alcance do aval 1915 e mantido o mínimo de 0,01 hora legal. `app/docs/CORTES.md:766`, `app/docs/RELATO.md:13115`.
- Par aberto, repetido ou sobreposto encaminhado para conferência administrativa, inclusive possível duplicação estrutural. `app/docs/PROMPTS.md:3992`, `app/docs/RELATO.md:13116`.
- Rubrica resolvida por empresa, contagens por destino e consulta `ExportacaoDominio` da competência 12. `app/folha/export.py:1154`, `app/folha/models.py:75`.
- Roteiro elaborado somente por leitura. Quantidades, exportação existente e execução na sombra [nao verificado].

## 21/12 08:12 · sessao 1ee39cfa5cfe · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: limpo | bloqueia 0 | fila 0 | proximo: liberar cl1d | onde: app/ponto/services/fechamento.py:319

**1. Bloqueio curado.** O juiz do dia recebe `escalas_ata=None` e volta a ler os vínculos geradores das células, inclusive os do pad. O motor conserva sua alimentação explícita e seu teto. (`fechamento.py:276-290,318-324,463-464`; `turnos.py:1596-1607,1905`).

- Partido: teto de 0 h, com os dois períodos preservados. (`motor_calculo_v2.py:3172`; `test_premarcacao_sem_marcos.py:314-327`).
- Plantão: teto de 8 h preservado. (`motor_calculo_v2.py:3806`).
- 12x36: teto de 3 h e controle de 420 minutos preservados. (`motor_calculo_v2.py:826,3024`; `test_premarcacao_sem_marcos.py:233,576-581`).

Igualdade monetária integral em produção [nao verificado].

**2. RED correto e mutante morto.** O teste usa a geradora encerrada em 20/10, presente na célula do pad e ausente da lista de vínculos passada à competência. Confere os papéis e a recusa tanto do juiz do dia quanto do motor. (`test_premarcacao_sem_marcos.py:243-288`). [nao verificado]

- Controle: 357 testes verdes. (`x_4_placar.txt:1`). [nao verificado]
- RED: falha nominal no teste exigido. (`x_4_placar.txt:2`). [nao verificado]
- M_ata: falha nominal no mesmo teste. (`x_4_placar.txt:3`). [nao verificado]
- Volta integral: 21.141 testes, zero vermelhos, zero fora da catraca, Ruff verde. (`x_5_volta.txt:1`). [nao verificado]

A revisão efetivamente usada na execução do RED é identificada pelo enunciado. Sua confirmação independente [nao verificado].

**3. Escopo atendido conforme a entrega.** A cura e o novo RED correspondem ao corte literal da cl1d. (`fechamento.py:319`; `test_premarcacao_sem_marcos.py:235-288`; `x_2_construtor.md:3-5,44`). O diff isolado contra a cl1c [nao verificado], pois a cópia carece de metadados Git.

| Medida | Resultado | Evidência |
|---|---:|---|
| Dívida J | 29 | `test_contract_no_batida_date.py:173-344,409` |
| Catraca | 47 | `test_medida_turno_do_par.py:131` |
| B1 de `apurar_por_fatia` | 1 | `test_medida_turno_do_par.py:294` |

**4. Dinheiro.** Há um caminho de alteração potencial em relação à base, decorrente da cura original da cl1. Na sobreposição A/B/A, o filtro pela jornada recupera o par de 468 minutos para D. Essa apuração alimenta o fechamento mensal e a lavratura de DiaPago. (`fechamento.py:452-455,1048-1051,1462-1469,1507-1509`; `test_composicao_de_fatias_e_total.py:335-374`).

Nenhuma regressão monetária adicional identificada na cura da cl1d. Impacto monetário efetivo em produção [nao verificado].

**Veredito:** o bloqueio da cl1c está resolvido e o placar fornecido satisfaz o recorte da última volta. (`fechamento.py:319`; `x_4_placar.txt:1-3`; `x_5_volta.txt:1`).

## 21/12 08:12 · sessao 5e788c014c3d · ORDEM-VIVA-1912-1012 · leitura · origem=Code

RESUMO: diverge 3 | proximo: colher O50, despachar as listas e corrigir as tres travas omitidas | onde: app/docs/RELATO.md:1150,1726,1689; app/docs/CORTES.md:931

## Divergências de fundo — 3

1. **FOLGA-TRABALHADA-RESOLVE** espera também a DIA-DA-BATIDA-JUIZ-UNICO. A ORDEM-CADASTRO-CELULA recebeu a parte das travas da COMPETENCIA, mas a dependência da DIA continua. `app/docs/RELATO.md:1726,1202`

2. **ATA-X-TURNO-PAUSA** espera também a fatia da entrada única do juiz da DIA. O contrato do acusador registra expressamente essa dependência. `app/docs/RELATO.md:1689`

3. **EC141** tem passo próprio de leitura e construção suspensa. A comp 01 foi decidida pelo cadastro, com nova sonda em 05/01 e eventual saldo devolvido ao Ronald. Falta explicitar essa condição na raia nova. `app/docs/CORTES.md:929,931`

## Contagem e redação

- A raia anterior tem efetivamente quatro obras. A nova tem onze. `app/docs/BACKLOG.md:9`; `x_1_aval_0815.txt:2`.
- Na VAO, cabe preservar a ressalva de que o sítio `:2691` já passou para a DIA. O restante permanece na ESMERIL-V2 até o 20/20. `app/docs/BACKLOG.md:2416`
- As menções antigas à INTERVALO na EC141 e à COMPETENCIA na FOLGA precisam ser atualizadas conforme os cortes posteriores. `app/docs/BACKLOG.md:2026,1160`; `app/docs/CORTES.md:929,931`

## 1. Conferência dos fatos

| Fato | Resultado | Lastro |
|---|---|---|
| COMPETENCIA encerrada às 02:12 | Confere. Sem pouso. | `app/docs/RELATO.md:1202` |
| VAO estacionada | Confere, com a ressalva do sítio `:2691`. | `app/docs/BACKLOG.md:2416` |
| NOTURNO solta desde 20/12 19:06 | Confere. | `app/docs/CORTES.md:925` |
| e4 sobre a INTERVALO | Confere. Patch guardado sem commit, com falhas herdadas da INTERVALO. | `app/docs/RELATO.md:12643,12664` |
| P14 e O38 pousadas | Confere. Às 03:06 e 03:55, respectivamente. | `app/docs/BACKLOG.md:1143,1500` |
| ABSOLVIDA e BUG-ORFAO no emissor | Confere a origem da cura. | `app/docs/RELATO.md:1772,1926` |
| ORDEM-CADASTRO sem PROXIMO | O anexo x_3 omite esse arquivo. Inexistência em produção [nao verificado]. | |
| `!` da NOTURNO | Existe. A reconstrução está autorizada dentro do escopo dos cortes citados. | `app/docs/PROMPTS.md:2838`; `app/docs/CORTES.md:755,766` |

Quanto à O50, o erro do módulo inexistente e o relançamento das 00:44 estão registrados. O `bloqueia 0` das 00:50, a ausência do novo `r.rc` e sua causa dependem do dado do aval e do laudo original [nao verificado]. `app/docs/RELATO.md:1133,1150`

## 2. LOTE — solta

Nenhum dos 16 sítios registrados da DIA fora do motor pertence a `validacao.py` ou `materializacao.py`. Também não aparece interseção com os escopos documentados da O50, c420 e RF2b. `app/docs/RELATO.md:1172,1124`; `app/docs/CORTES.md:931,932`

O juiz que o contrato da LOTE consome já existe. `app/docs/RELATO.md:1720`; `app/ponto/turnos.py:3070`

**Nenhum grupo da DIA demonstrado como impedimento.** A exclusividade dos dois arquivos no contrato da LOTE e os diffs completos das obras em voo ficam [nao verificado].

## 3. BUG-ORFAO — entrada única

A fatia é **MOTOR-LE-O-TURNO**, incorporada como k/N da DIA-DA-BATIDA-JUIZ-UNICO. Unifica a entrada do juiz usada pelo espelho, fechamento e C9, com os casos da MOTOR como portão.

Estado: pendente, depois das classes fora do motor e antes dos 14 sítios do motor. `app/docs/CORTES.md:855-856,928`; `app/docs/RELATO.md:1192`

Os dois sítios de `disputa_emissao.py` estão registrados na dívida J. A atribuição específica ao grupo (a) consta do aval fornecido, com seu contrato integral [nao verificado]. `app/ponto/tests/test_contract_no_batida_date.py:172-174`

## 4. A-TELA-PARTE-2 — continua travada

A leitura `at1`, colhida às 19:27, decidiu que o botão Resolver dia e o texto do calendário dividem juiz com a FOLGA, tornando A-TELA uma fatia posterior ao pouso dela. `app/docs/RELATO.md:3595`

O contrato da FOLGA exige precisamente a alteração da oferta desse botão. O código concentra a decisão em `resolver_dia_oferecido`, consumida pelo calendário e pelo template. `app/docs/BACKLOG.md:1160,2187`; `app/colaboradores/services/calendario.py:93-105,897-901`; `app/templates/colaboradores/partials/_calendario_grade.html:154`

Dossiê original em `logs/` [nao verificado].

## 5. Travas da raia nova

| Obra | Travada por | Lastro |
|---|---|---|
| DIA-DA-BATIDA-JUIZ-UNICO | Pré-requisito: colheita cl1d, grupos em curso e vaga para os restantes. | `app/docs/RELATO.md:1246`; `app/docs/CORTES.md:931` |
| O50-CELULA-APOS-DESLIGAMENTO | Nada para colher pelo laudo, conforme item (1). | `x_1_aval_0815.txt:3`; `app/docs/RELATO.md:1150` |
| NOTURNO-NAO-APURADO | Vaga de construtor. Lista liberada. | `app/docs/CORTES.md:925`; `x_1_aval_0815.txt:4` |
| LOTE-CONHECE-A-IRMA | Vaga. | `app/docs/RELATO.md:1172,1246` |
| ABSOLVIDA-PELA-FOLGA | Pré-requisito: grupo (a) da DIA. | `x_1_aval_0815.txt:6`; `app/docs/RELATO.md:1772` |
| BUG-ORFAO-COM-PAR | Pré-requisito: grupo (a) e entrada única da DIA. | `x_1_aval_0815.txt:6`; `app/docs/CORTES.md:856` |
| ORDEM-CADASTRO-CELULA | Vaga. | `app/docs/BACKLOG.md:2217`; `app/docs/CORTES.md:931` |
| FOLGA-TRABALHADA-RESOLVE | Pré-requisito: ORDEM-CADASTRO-CELULA e DIA. | `app/docs/RELATO.md:1202,1726` |
| A-TELA-PARTE-2 | Pré-requisito: FOLGA. | `app/docs/RELATO.md:3595` |
| ATA-X-TURNO-PAUSA | Pré-requisito: NOTURNO e entrada única da DIA. | `x_1_aval_0815.txt:8`; `app/docs/RELATO.md:1689` |
| EC141-JORNADA-42H-1012-1110 | Pré-requisito: roteiro da lista DP. Lei: construção suspensa, ressonda em 05/01. | `app/docs/RELATO.md:1246`; `app/docs/CORTES.md:929,931` |

As travas declaradas mortas conferem. A jan4 encerrou sem pouso, a INTERVALO encerrou e a COMPETENCIA transferiu K1 à ORDEM-CADASTRO. `app/docs/RELATO.md:1146,1202`; `app/docs/CORTES.md:925`

## 6. Colisão com a lei

Nenhuma colisão demonstrada, respeitados os limites seguintes.

- **PRECEDENCIA:** SELOS-LENTOS, B3, ESMERIL e PISTA-PESO conservam prioridade nas vagas elegíveis. `app/docs/CORTES.md:843`
- **PROIBIDOS:** motor somente no `!` específico. Exportada, escala e vínculo sujeitos à PARADA 2. As listas seguem liberadas. `CLAUDE.md:119,190-193`
- **PETREA:** c420 exige mão única, opus final e `APROVA-DIFF`, já registrados no despacho. `CLAUDE.md:301-303`; `app/docs/RELATO.md:1245`
- **VAGAS:** duas, conforme configuração da cópia. `bin/codex_vagas.conf:1`
- **L-117:** as correções decorrem dos contratos e cortes existentes. `app/docs/LEIS.md:140`

**Limite da conferência:** laudos originais, diffs das cópias em voo, contagens atuais de produção e arquivos de `logs/` [nao verificado]. Nenhum arquivo foi alterado.

## 21/12 08:10 · sessao 98d982ab14f3 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

**Cura B1 entregue na cópia autorizada**, sobre a base `5a7e7f6c67165aa3a22b6d55a1c6550c042a6632`, nos nove arquivos previstos.

### Resultado

- **Disputa:** a cobrança segue o dia do turno julgado, inclusive quando ambas as batidas ocorrem na madrugada seguinte. `app/chamados/services/disputa_emissao.py:810`
- **Grade e vigia:** as sobras seguem o mapa por identidade da batida, inclusive nas bordas da janela. `app/escala/utils.py:1970`, `app/ponto/services/vigia_pareador_celula.py:90`
- **Catracas:** dívida J de **30 para 27**. Pareadores permanecem em 9 e derivações de dia passam de 47 para 46. `app/ponto/tests/test_contract_no_batida_date.py:406`, `app/core/tests/test_medida_turno_do_par.py:133`

### RED e mutantes

Execução em memória, com os corpos reais do código e alimentação controlada.

| Execução | Falhas | Erros | RC |
|---|---:|---:|---:|
| Base | 11 | 0 | 1 |
| Cura | 0 | 0 | 0 |
| Disputa pela data civil | 2 | 0 | 1 |
| Grade pela data civil | 10 | 0 | 1 |
| Sobra alinhada pela data civil | 2 | 0 | 1 |
| Reconciliação pela data civil | 2 | 0 | 1 |
| Vigia pela data civil | 1 | 0 | 1 |
| Supressão do mapa julgado | 10 | 0 | 1 |
| Supressão da publicação em lote | 5 | 0 | 1 |
| Supressão da publicação avulsa | 5 | 0 | 1 |

Testemunhas em `app/chamados/tests/test_cross_meianoite_nucleo.py:58`, `app/escala/tests/test_razao_sobra_fonte.py:85` e `app/ponto/tests/test_vigia_pareador_celula.py:17`.

As duas catracas passaram em memória, **54 testes verdes**, com os detectores e critérios originais. `app/core/tests/test_medida_turno_do_par.py:519`, `app/ponto/tests/test_contract_no_batida_date.py:427`

### Censo de leitores

Disputa, cartório, fechamento, espelho, calendário, PDF, simulação e reconciliador da grade. `app/chamados/services/disputa_emissao.py:879`, `app/ponto/services/cartorio.py:1388`, `app/ponto/services/fechamento.py:600`, `app/ponto/services/espelho.py:512`, `app/colaboradores/services/calendario.py:447`, `app/relatorios/pdf_espelho.py:280`, `app/ponto/services/simular_dia.py:7`, `app/ponto/management/commands/reconciliar_grade.py:117`

`LEI-AKITA: origem=disputa_emissao.py:786 e escala/utils.py:1960, testemunha=dia_das_batidas e Turno.data_turno, RED=DiaDaCobrancaTest/DiaDaSobraTest/VigiaDiaJulgadoTest, quem-mais-le=censo acima, juizes novos=0, padrao=juiz unico`

### Pendências de certificação

- Ruff indisponível no ambiente. Sintaxe dos nove Python e `git diff --check` passaram.
- Módulos Django completos bloqueados pela ausência de `django.test`. [nao verificado]
- DIFF monetário das competências 10, 11 e 12 depende do banco, vedado neste despacho. [nao verificado]
- Commit reservado ao wrapper pela proibição expressa de `git commit`. SHA do commit final e homologação Code/opus [nao verificado]. [nao verificado]

**Perguntas de lei abertas: 0.**

## 21/12 08:10 · sessao 58e8d3992337 · FOLGA-TRABALHADA-RESOLVE · leitura · origem=Code

RESUMO: achado | proximo: identificar nominalmente os 5 dias de 5 colabs da comp 12 para lançamento pelo DP | onde: x_2_medida.txt:21,28

### (a) Contagem confirmada

Na competência 12/2026, a medida registra:

- 7 dias com pares fora da ordem, envolvendo 6 colaboradores.
- **5 dias sem veredito humano, de 5 colaboradores distintos.**
- 2 dias com veredito humano.
- 5 de 5 dias-alvo medidos.

`x_1_contrato_ft6.md:21`, `x_2_medida.txt:21,28`.

A ausência de veredito humano da célula e o estado da decisão de HE são perguntas diferentes. O estado individual da HE está [nao verificado]. `app/ponto/portas/he.py:178-189`.

### (b) Lista do DP — 21/11 a 20/12/2026

| Caso | ID colab | Data | Minutos devidos | Rubrica | Unidade |
|---|---|---|---|---|---|
| 1 | [nao verificado] | [nao verificado] | [nao verificado] | 0200* | Horas decimais |
| 2 | [nao verificado] | [nao verificado] | [nao verificado] | 0200* | Horas decimais |
| 3 | [nao verificado] | [nao verificado] | [nao verificado] | 0200* | Horas decimais |
| 4 | [nao verificado] | [nao verificado] | [nao verificado] | 0200* | Horas decimais |
| 5 | [nao verificado] | [nao verificado] | [nao verificado] | 0200* | Horas decimais |

Os cinco registros são posições na lista pendente de identificação. Os anexos fornecem contagens e totais financeiros agregados. `x_2_medida.txt:21,28,65-77`.

\* Rubrica padrão da folga trabalhada remunerada a 100%. O enquadramento individual e a configuração efetiva da rubrica por empresa estão [nao verificado]. `app/folha/migrations/0008_folga_trabalhada_rubrica_200.py:1-10`, `app/folha/export.py:1154-1161`.

**Caminho do dinheiro no código**

- Motor: `resultado.periodos_ft`, campo `minutos_trabalhados`. `app/ponto/motor_calculo_v2.py:2752-2778`.
- Partição pela escala certa, feriado e regime. `app/ponto/calculador/regras.py:370-455`.
- Fechamento: `horas_folga_trabalhada = round(soma_minutos / 60, 2)`. `app/ponto/services/fechamento.py:1243-1244`.
- Exportação: evento `folga_trabalhada_diurna`, rubrica padrão 200, formatada como 0200, em horas centesimais no TXT. `app/folha/export.py:34-45,458-460,840-849`.

**Regra aplicável, conforme registrada na cópia**

- Repouso trabalhado sem compensação: remuneração em dobro, conforme CLT art. 67, Lei 605/49 e Súmula 146, com L-086. `app/docs/FILA.md:19`, `app/docs/LEIS.md:120`.
- Folga com escala certa: adicional de 100%. Sem escala certa, no caso de folga comum, as horas entram em trabalhadas sem esse adicional. `app/ponto/calculador/regras.py:370-377`, `app/ponto/services/fechamento.py:1243-1252`.
- Noturno e intrajornada devidos seguem suas regras próprias, inclusive CLT arts. 71 e 73, CCT cl. 38-d quando aplicável, L-036 e L-084. `app/ponto/services/dia_pago.py:215-244`, `app/docs/LEIS.md:86,118`, `app/docs/PROMPTS.md:299`.

**Limite da medida financeira**

| Indicador da ordenação simulada | Delta em minutos | Fonte |
|---|---:|---|
| Horas trabalhadas, líquido | +548,4 | `x_2_medida.txt:77` |
| Empresa 2 — rubrica 200 | 0 | `x_2_medida.txt:67` |
| Empresa 2 — rubrica 243 | −49,8 | `x_2_medida.txt:68` |
| Empresa 3 — rubrica 200 | −49,2 | `x_2_medida.txt:70` |

O acréscimo de 548,4 minutos em trabalhadas é uma diferença agregada da simulação, envolvendo três colaboradores. Os minutos efetivamente lançáveis para cada um dos cinco casos estão [nao verificado]. `x_2_medida.txt:77`.

### (c) Risco de pagamento duplicado

**Existe risco.** A cura permitirá corrigir os pares mediante ato administrativo, e a autorização de HE pode liberar os minutos bloqueados pela L-097 e disparar novo cálculo da competência. `app/docs/BACKLOG.md:1160`, `app/ponto/motor_calculo_v2.py:1627-1629,1656-1675`, `app/ponto/portas/he.py:249-251`.

O DP deve conciliar o lançamento manual com a rubrica posteriormente apurada, por colaborador e dia, antes do pagamento. A L-095 exige uma única lavratura financeira, e o exportador mantém a folga separada das demais HE para evitar duplicidade. `app/docs/LEIS.md:115`, `app/folha/export.py:454-460`.

### (d) A competência 12 já foi exportada?

- **Na medida fornecida:** nenhum dos sete dias com pares fora da ordem estava entregue ou protegido. `x_2_medida.txt:21`.
- **Exportação vigente da competência inteira, no momento atual:** [nao verificado]. A confirmação depende do registro `ExportacaoDominio` vigente por empresa, mês e ano, consultado pela autoridade K6. `app/folha/export.py:668-709`.

**Pendência para o DP:** obter os cinco pares `(colaborador_id, data)`, suas batidas, minutos apurados, estado da HE e rubrica efetiva. Esses dados individuais estão [nao verificado].

## 21/12 08:10 · sessao d328bbdf54ba · - · - · origem=Ronald (tmux)

**LOTE** solta para a fila de vaga. Os 16 sítios da DIA fora do motor estão enumerados em `app/docs/RELATO.md:1172`, sem `validacao.py` ou `materializacao.py`. O50-c21 e RF2b também não apresentam esses arquivos nos respectivos escopos documentados (`RELATO.md:1122`, `1246`; `CORTES.md:931`). Diffs completos e testes compartilhados [nao verificado].

- P14 fechada após pouso às 03:06 (`app/docs/RELATO.md:1251`).
- O38 pousada em `a682f237e`, deploy às 03:55:50 (`app/docs/RELATO.md:1228`).
- ABSOLVIDA toca `disputa_emissao.py` e `fabrica_da_celula.py` (`app/docs/RELATO.md:1772`).
- BUG-ORFAO volta ao emissor (`app/docs/RELATO.md:1926`), onde os dois sítios J constam em `app/ponto/tests/test_contract_no_batida_date.py:172-174`. A atribuição desses sítios especificamente ao grupo (a) [nao verificado] sem o texto integral do aval 0205.

**Entrada única** é a fatia k/N da DIA que incorporou MOTOR-LE-O-TURNO, encerrada sem pouso. Unifica a entrada do juiz utilizada pelo espelho, fechamento e C9, com os REDs e casos da MOTOR. Aguarda as classes fora do motor, conforme `app/docs/CORTES.md:855-856`, `928` e `app/docs/RELATO.md:1192`, `1246`.

A jan4 encerrou sem pouso (`RELATO.md:1146`). APP-MSG-0 pousou e soltou ABSOLVIDA (`RELATO.md:1070`, `1496`). DESLIGADO teve sua fatia de prevenção pousada (`RELATO.md:13203`), restando o tratamento do passivo (`BACKLOG.md:2370`). Dependência desse passivo para BUG-ORFAO [nao verificado]. [nao verificado]

A lista de competências entregues segue vinculada ao `!` (`BACKLOG.md:2748`; `RELATO.md:1986`).

## 21/12 08:10 · sessao 55a3034b76a8 · - · - · origem=Ronald (tmux)

- Rubrica `adicional_noturno` vem de `FechamentoMensal.horas_noturnas`; seu código efetivo é resolvido por empresa, com fallback global. TXT usa horas centesimais. `app/folha/export.py:35-45`, `:461`, `:844-854`, `:1154-1161`.
- Minutos legais = minutos de relógio descontados os intervalos × fator 1 ou 60/52,5. O campo mensal divide por 60 e arredonda em duas casas. `app/ponto/motor_calculo_v2.py:1089-1112`, `:324-341`, `app/ponto/services/fechamento.py:1215`.
- Excluir diferença inferior a 0,6 minuto legal (0,01 h), conforme lista anterior. `app/docs/RELATO.md:13115`.
- Folga com HE recusada ou pendente e entrada antecipada somente em turno previsto que cruza meia-noite, 12x36 ou Comercial. `app/docs/CORTES.md:755`, `:766`, `app/escala/servico_jornada.py:104`.
- Par aberto/repetido segue ao admin. Duplicação causada pelo motor também exige tratamento estrutural e bloqueia lançamento. `app/docs/PROMPTS.md:3992`, `app/docs/RELATO.md:13116`.
- HE autorizada posteriormente pode recompor o noturno. Registrar estado efetivamente lido pelo motor, distinguindo consulta ausente de decisão pendente. `app/ponto/motor_calculo_v2.py:1569-1592`, `:1613-1620`, `:1880-1893`.
- Conciliação diária usa minutos legais armazenados como horas sem arredondamento diário; a mensal usa duas casas. `app/ponto/services/dia_pago.py:197-203`, `:238-240`, `app/ponto/models.py:332`, `:418`.

## 21/12 08:10 · sessao 2442e6aadd2c · - · - · origem=Ronald (tmux)

- NOTURNO solta desde 20/12 19:06 e reconstrução sobre a main procede. O e4 herdou falhas da INTERVALO, ficando o patch guardado sem commit. `app/docs/CORTES.md:925`, `app/docs/RELATO.md:802,12529,12643,12664`.
- O `!` NOTURNO-NAO-APURADO-V2-2311-1700 existe e autoriza a cura dentro do mesmo pareamento. Os cortes posteriores explicitam folga e entrada, limitando esta aos turnos Comercial e 12x36 que cruzam meia-noite. O diff completo do e4 permanece [nao verificado]. `app/docs/PROMPTS.md:2838`, `app/docs/CORTES.md:755,766`, `CLAUDE.md:119`.
- NOTURNO **travada por: vaga** para construção. Lista de leitura liberada pelo x1. `app/docs/CORTES.md:925`.
- ATA-X-TURNO-PAUSA **travada por: entrada única da DIA + NOTURNO**. O aval omite a primeira dependência, expressamente registrada em `app/docs/RELATO.md:1689`. ABONO já pousou (`app/docs/BACKLOG.md:2330`). O pouso exige também 10/10 pausas explicadas e dinheiro igual, pelo `!` próprio (`app/docs/CORTES.md:531`).
- EC141 **travada por: roteiro da lista DP** conforme x3. A leitura é imediata e a comp 01 foi decidida pelo cadastro. Construção permanece suspensa, com nova medida em 05/01 e sobra remetida ao chat. `app/docs/CORTES.md:929,931`. A menção antiga à INTERVALO no `app/docs/BACKLOG.md:2026` é redação residual. A precedência da B3 para trabalhos que tomem vaga segue escrita em `app/docs/CORTES.md:843`.
- O código confirma recorte da entrada e tratamento da saída em `app/ponto/janela_he.py:107,174`. A EC141 confirma o uso de `legais` na régua CCT (`app/core/regua_cct.py:378`) e do teto semanal no saldo de banco (`app/ponto/motor_calculo_v2.py:3745`).

## 21/12 08:09 · sessao ede47457eb5e · - · - · origem=Ronald (tmux)

- Folga comum trabalhada paga noturno com HE pendente ou recusada. A entrada antecipada entra somente em turno previsto que cruza a meia-noite, nos motores 12x36 e Comercial. `app/docs/CORTES.md:755`, `app/docs/CORTES.md:766`.
- Reutilizar `turno_cruza_meia_noite(j['hi'], j['hf'])` e a flag `CAUDA_DO_TURNO_QUE_CRUZA_NO_TRABALHADO`, conforme o tratamento da saída. `app/ponto/motor_calculo_v2.py:1944`.
- Detectar possível D+1 consultando `_data_do_turno` com os marcos previstos da véspera. Excluir quando a resposta indicar véspera, mas a apuração atribuir o período ao dia civil. `app/ponto/turnos.py:292`, `app/ponto/turnos.py:1241`. A certeza da atribuição individual permanece [nao verificado].
- Par aberto, repetido ou sobreposto impede lançamento manual e segue para conferência administrativa. `app/docs/LEIS.md:124`, `app/docs/RELATO.md:13115`.
- Resolver rubrica por empresa, com fallback global. `app/folha/export.py:1154`. Excluir diferenças inferiores a 0,6 minuto legal, conforme o critério de 0,01 hora do anexo x₂. [nao verificado]

## 21/12 08:09 · sessao a416b25cdfd6 · - · - · origem=Ronald (tmux)

- Universo integral da competência: `fechamento.universo_da_competencia(12, 2026).select_related("empresa").order_by("pk")`. O filtro considera desligamento pela janela da empresa. `app/ponto/services/fechamento.py:505-566`.
- Recorte 21/11–20/12: `periodo_apuracao(12, 2026, 21)`. Conferir o corte efetivo por empresa em `janela_fechamento`. `app/ponto/janelas.py:22-33`, `:66-69`.
- Preservar `somente_leitura=True`, `lavrar_dias_pagos=False`, `retornar_objeto=True`, `calcular_devido=True` e `propagar_falha=True`. `app/ponto/services/fechamento.py:648-676`, `:746-753`.
- Para exclusão D+1, confrontar o dia usado pela janela, retornado por `_dia_do_turno_do_par`, com o dia da jornada recebido no hook após a herança. `app/ponto/motor_calculo_v2.py:1039-1054`, `:2663-2691`, `:2742-2745`. Divergência pertence à MOTOR-LE-O-TURNO, conforme `app/docs/CORTES.md:755`.
- A entrada antecipada exige motor 12x36 ou Comercial e turno previsto que cruza meia-noite. Usar `turno_cruza_meia_noite(hi, hf)` e excluir Partido, Plantão e Intermitente. `app/docs/CORTES.md:766`, `app/ponto/motor_calculo_v2.py:1944-1947`, `:3805-3877`, `app/escala/servico_jornada.py:104-111`.
- Rubrica deve ser consultada por empresa, com fallback global. `app/folha/export.py:1154-1161`. Horas centesimais conforme `app/folha/export.py:34-45`. O piso da lista anterior de 0,01 h corresponde a 0,6 minuto legal [nao verificado no dado de dezembro].
- O executor tem role leitor, transação somente leitura por padrão e árvore montada RO. `bin/sonda_leitura.sh:142`, `:178-179`, `:235-240`.

## 21/12 08:09 · sessao bc58ac6b0c14 · - · - · origem=Ronald (tmux)

- **A-TELA-PARTE-2:** travada por FOLGA-TRABALHADA-RESOLVE. A leitura `at1` confirmou o juiz compartilhado e determinou que a obra vire fatia da FOLGA após seu pouso. `app/docs/RELATO.md:3595`, `app/docs/BACKLOG.md:1160,2187`. O código confirma a dependência em `app/colaboradores/services/calendario.py:93-105,782-783,897-901` e `app/templates/colaboradores/partials/_calendario_grade.html:154-158`. Dossiê original [nao verificado].

- **FOLGA-TRABALHADA-RESOLVE:** travada por DIA e ORDEM-CADASTRO-CELULA (K1). O aval omite a dependência viva da DIA. `app/docs/RELATO.md:1585,1726,1202`, `app/docs/BACKLOG.md:2217`, x_3 PROXIMO 21/12 07:50.

- **ORDEM-CADASTRO-CELULA:** travada por vaga. A COMPETENCIA encerrou sem pouso e transferiu K1 e fila residual. `app/docs/RELATO.md:1202,1246`, `app/docs/BACKLOG.md:2217`. A ordem de aquisição tem lastro em `app/ponto/portas/celula.py:267-282`. Ausência do PROXIMO em produção [nao verificado], embora declarado no aval e omitido no x_3.

## 21/12 07:51 · sessao 4ecd97a77058 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: diverge 9 | aval confere; brief tem 6 divergências de fundo e 3 de redação (x_1_aval_0750.txt:1; x_3_brief_c420.md:12-17).

## 1. Fatos do aval

Todos conferem na cópia.

| Fato | Evidência |
|---|---|
| Cura (a) decidida pela lei às 01:37 | app/docs/RELATO.md:1185; app/docs/CORTES.md:821 |
| Teto exclusivo de 420 s | bin/suite_impacto_host.sh:18-27; bin/tests/test_suite_impacto.py:957-987 |
| 168 mutantes | 168 declarações `_mutante` e inventário obrigatório de 8 origens, 8 controles e 168 mutantes. bin/tests/test_censo_antes_da_vaga.sh:34,157-160 |
| Terceira cura | Pousos registrados em 18/12 (`8338ce24e`) e 19/12 (`90bcd7bdb`). app/docs/BACKLOG.md:1532 |
| Selo pétreo, construção pelo Codex | Nomeia `disjuntor.py`, integrante da JUIZ-FECHADA. Exige mão única, opus final e APROVA-DIFF. bin/tests/test_censo_antes_da_vaga.sh:25; bin/codex_pergunta.sh:345-358; CLAUDE.md:293-305 |

A queda da VÍNCULO com carga inferior a 4 na largada consta do RELATO. A execução original e os tempos atuais permanecem [nao verificado]. (app/docs/RELATO.md:1236)

## 2. Conferência do brief

**O escopo de arquivos e os PROIBIDOS conferem.** Basta alterar o selo. D1-D3 preservam o teto, os mutantes, a bateria e os julgamentos independentes. (x_3_brief_c420.md:5,12-14; app/docs/CORTES.md:766,821)

### Divergências de fundo (6)

1. **Três medidas ausentes.** D4 pede uma medição antes e depois. Deve exigir três execuções verdes da candidata, todas em até 360 s sob carga normal, com tempos registrados no RELATO. (x_1_aval_0750.txt:1; x_3_brief_c420.md:15)
2. **Fechamento incompleto.** Falta exigir a `volta_a16c` julgada e explicitar o limite de uma volta de construtor e verificador. (x_1_aval_0750.txt:1; x_3_brief_c420.md:15-17)
3. **Commit pelo construtor proibido.** D6 manda commitar na cópia. O wrapper recusa avanço do HEAD. A mensagem LEI-AKITA deve ser entregue à sessão ou à porta `--encadeia`, que fará o commit. (bin/codex_pergunta.sh:413,677-694,962-964)
4. **Censo de leitores incompleto.** Faltam `bin/codex_pergunta.sh`, que lê o texto do selo para classificar a permissão, e `bin/mao_unica.py`, que o lê para julgar a petreidade. (bin/codex_pergunta.sh:406-416; bin/mao_unica.py:254-289)
5. **RED insuficientemente especificado.** D5 deve produzir vermelho pela asserção afetada pelo reaproveitamento, com evidência anterior à cura. Falha do executor não serve como mutante morto. A prova adicional cabe no rito existente, preservados os 168 mutantes. (CLAUDE.md:22-23; bin/tests/test_censo_antes_da_vaga.sh:2245-2256)
6. **Recortes ausentes no material fornecido.** O corte CONSTRUTOR-COM-RECORTE exige anexar as linhas de código recortadas pela leitura anterior. Os anexos fornecidos trazem referências. A presença dos recortes na chamada efetiva permanece [nao verificado]. (app/docs/CORTES.md:872)

### Divergências de redação (3)

1. Os anexos estão invertidos no brief. `x_1` contém o aval e `x_2` a leitura. As referências antigas `CORTES.md:762,817` correspondem hoje a `:766,821`. (x_3_brief_c420.md:2,13)
2. Os payloads `_pl_agent` e `_pl_bash` pertencem às demais famílias. As 113 passadas de `casos_rc` concentram a repetição da bateria de aval. O campo `origem` da LEI-AKITA deve refletir os sítios efetivamente alterados. (bin/tests/test_censo_antes_da_vaga.sh:956,1488-1489,1549-2050; CLAUDE.md:59)
3. D4 diz **abaixo de 360 s**. O aval autoriza **até 360 s**, inclusive. (x_1_aval_0750.txt:1; x_3_brief_c420.md:15)

## 3. Comando para medir o PRONTO

Na raiz da cópia candidata, na VM sob carga normal:

```bash
for rodada in 1 2 3; do
  printf 'Rodada %s\n' "$rodada"
  cat /proc/loadavg
  TIMEFORMAT='Parede: %3R s'
  time env -u SO_CASOS -u SO_BIN PYTHONDONTWRITEBYTECODE=1 \
    timeout -v --foreground -k 5 420 \
    bash bin/tests/test_censo_antes_da_vaga.sh
  printf 'rc=%s\n' "$?"
  cat /proc/loadavg
done
```

O comando usa o selo integral e o teto existente. Cada rodada exige rc 0, 168 mutantes mortos e tempo de parede ≤ 360 s. A carga durante as execuções precisa ser comprovada pela medição da VM. (bin/suite_impacto_host.sh:47-48; bin/tests/test_censo_antes_da_vaga.sh:157-160,2212-2216)

Resultado das três medições [nao verificado]. Toda a conferência aplica as regras existentes, conforme L-117. (app/docs/LEIS.md:140)

## 21/12 07:49 · sessao 89d5ddc0a883 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: bloqueia 1 (ambiente de teste) | proximo: Code executar RED-CERTO | onde: app/manage.py:11

Cura aplicada em [fechamento.py:319](ponto/services/fechamento.py:319). O juiz do dia recebe `escalas_ata=None`. O motor conserva sua carga explícita e seu teto (`fechamento.py:463-464`).

O [RED](ponto/tests/test_premarcacao_sem_marcos.py:235) protege os papéis e a recusa quando a geradora da véspera está fora da competência.

**Resultados**

| Verificação | Resultado |
|---|---|
| Ruff 0.17.4, disponível no cache local | All checks passed! |
| Compilação dos dois arquivos | OK |
| J (`test_contract_no_batida_date.py:409`) | 29, zero divergências |
| Catraca (`test_medida_turno_do_par.py:131`) | 47 |
| B1 de `apurar_por_fatia` | 1 |

**RED e mutante**

Comando executado antes da cura, depois da cura e com o mutante:

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test ponto.tests.test_premarcacao_sem_marcos.PremarcacaoSemMarcosTest.test_RED_fechamento_juiz_do_dia_le_geradora_da_vespera_fora_da_competencia --settings=config.settings.base --noinput
```

As três execuções retornaram rc 1:

```text
ModuleNotFoundError: No module named 'django.core'
```

Vermelho pela regra, verde após a cura e morte do mutante **[nao verificado]**. [nao verificado]

Mutante aplicado e revertido: [nao verificado]

```diff
-                                  colab.pk, escalas_ata=None)
+                                  colab.pk, escalas_ata={colab.pk: escalas})
```

Os quatro módulos solicitados também foram chamados e pararam na mesma importação (`app/manage.py:11`).

**Entrega para o commit** [nao verificado]

Base: `8e9537b4260c9ff0fc2bbebcf1a0febcc862234e`. Diff nos dois arquivos autorizados. O commit fica pendente pela proibição expressa do wrapper.

```text
DIA cl1d: restaura a leitura das geradoras das células pelo juiz do dia

LEI-AKITA: origem=app/ponto/services/fechamento.py::apurar_por_fatia, testemunha=ata do dia com os vinculos das celulas (turnos.py:1600-1604), RED=test_RED_fechamento_juiz_do_dia_le_geradora_da_vespera_fora_da_competencia, quem-mais-le=fechamento.py:1048 e espelho.py:1224, juizes novos=0, padrao=juiz unico
```

## 21/12 07:47 · sessao 89168ea3876e · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: diverge 1 | 1 de redação na premissa do pouso, 0 de fundo no aval | grupos a, b parcial e d liberados | app/docs/RELATO.md:1202, app/docs/BACKLOG.md:2552

## A. Conferência do aval

### Divergências de contagem ou redação

**1. COMPETENCIA-PAGA-UM-JUIZ:** encerrou às 02:12 **sem pouso**. A m11, `799a61f00`, ficou guardada fora da main. O registro libera expressamente `folha/export.py` e transfere K1 e três itens da fila à ORDEM-CADASTRO-CELULA. A redação do item (1) do aval, que diz «fechou», está correta. A premissa de pouso da consulta precisa dessa correção. (`app/docs/RELATO.md:1202`, `app/docs/BACKLOG.md:2552`)

A conferência pelo `git log main` ficou [nao verificado]. A cópia disponibilizada carece dos metadados Git.

### Conferência dos cinco itens

**(1) DIA-EM-PARALELO — confere.**

| Grupo | Sítios J | Fonte |
|---|---:|---|
| a — disputa e escala | 3 | `app/ponto/tests/test_contract_no_batida_date.py:173-174,238` |
| b — cartório, crédito, núcleo e DiaPago | 4 | `app/ponto/tests/test_contract_no_batida_date.py:251,320,324,327` |
| c — fechamento e janelas | 6 | `app/ponto/tests/test_contract_no_batida_date.py:258,338-345` |
| d — folha | 1 | `app/ponto/tests/test_contract_no_batida_date.py:244` |
| **Total abrangido** | **14** | Mesmos registros |
| Reservados — oráculo e D7 | 2 | `app/ponto/tests/test_contract_no_batida_date.py:255,314` |
| Motor | 14 | `app/ponto/tests/test_contract_no_batida_date.py:299-310` |

Os cinco de fechamento são cl1, descoberta de órfãos, apropriação de períodos órfãos e as duas normalizações de `_so_a_data`. A meta **J = 30 − 14 = 16** confere, condicionada à baixa efetiva dos 14. Se a cl1 cair novamente, seu sítio permanece na dívida. (`app/ponto/tests/test_contract_no_batida_date.py:338-345,391-410`, `x_1_aval_0745.txt:1`)

**(2) cl1 — confere.** A segunda volta resolve exatamente a regressão dos vínculos da ata. O juiz existente recebe `escalas_ata=None` e busca também os vínculos geradores das células carregadas, incluindo a geradora da véspera. A recusa anterior está registrada às 03:13. (`app/ponto/turnos.py:3140-3143,3214-3225`, `app/docs/RELATO.md:1217`)

**(3) RF2 — confere.** `DecisaoPergunta.composta()` cita expressamente o item 1c do RESPOSTAS-F5-CONSTROI-1911-1735. Na leitura vigente, o texto vem de `p.resposta_colab`, da projeção, enquanto `respondida_em` e `validada_em` vêm do ato. A unificação posterior pertence à E4D-PROJECAO-UM-ESCRITOR. (`app/chamados/models.py:5150-5163`, `app/docs/BACKLOG.md:2433`)

O aval original está referenciado em `app/docs/PROMPTS.md:2657`. Seu anexo integral [nao verificado].

**(4) EC141 — confere.** O corte anterior deixou cadastro e cálculo guardados e reservou a escolha da comp 01. O novo aval resolve essa escolha pelo cadastro, com lista ao DP e nova medida em 05/01. (`app/docs/CORTES.md:927`, `app/docs/BACKLOG.md:2026`, `x_1_aval_0745.txt:1`)

**(5) Destravas — confere.** A saída da COMPETENCIA libera as dependências de ocupação de arquivo. As dependências funcionais recebem as novas travas indicadas na seção D. (`app/docs/RELATO.md:1202`, `app/docs/BACKLOG.md:2217,2552`)

### Divergências de fundo

**Zero no aval literal.** O item (5) já prevê atribuir um passo ou uma nova trava a cada obra. A correção da premissa de pouso permite aplicar o corte conforme a PARADA 3, sem nova consulta ao Ronald. (`CLAUDE.md:194-228`, `app/docs/LEIS.md:140`)

## B. Briefs prontos

### Decisões comuns aos briefs B1–B4

Incorporar estas decisões em cada despacho.

- **D1.** Escrever os casos pela regra e evidenciar o RED antes da cura. Executar mutantes específicos, controles e censo de quem mais lê. Incluir a linha LEI-AKITA no commit. (`CLAUDE.md:10-65`) [nao verificado]
- **D2.** Construir em cópia própria, executar ruff nos Python tocados e os módulos indicados. Revisão Codex, opus final e inteira sobre a árvore que pousará. (`CLAUDE.md:158-174`)
- **D3.** Nas fatias de dinheiro, DIFF de impacto das comps 10, 11 e 12 conforme o aval anterior. Certificação pelos casos da regra. (`x_2_conferencia_par1.md`, `app/docs/LEIS.md:159`, `app/ponto/services/diff_frota.py:45-99`)
- **D4.** PROIBIDOS do aval: tocar motor, dados de escala ou vínculo, competência exportada, criar juiz ou afrouxar catraca ou teste. (`x_1_aval_0745.txt:1`, `CLAUDE.md:189-192`) [nao verificado]
- **D5.** Coordenar as baixas das duas catracas na junção, no commit da respectiva cura. Uma inteira por árvore, espera máxima de 30 minutos para comboio. (`app/ponto/tests/test_contract_no_batida_date.py:431-437`, `app/core/tests/test_medida_turno_do_par.py:518-550`, `.claude/skills/raias-e-pouso/SKILL.md:41-45`)

A BASE dos grupos externos é o SHA completo fornecido na consulta. A identidade Git local desse SHA [nao verificado].

### B1. Grupo (a) — disputa e escala

**PAPEL:** construir  
**OBRA:** DIA-DA-BATIDA-JUIZ-UNICO — grupo (a)  
**BASE:** `0d12b213d9c3cfb736dccab4cf7f48f31d33989c`

**ARQUIVOS:**

- `app/chamados/services/disputa_emissao.py`
- `app/chamados/tests/test_cross_meianoite_nucleo.py`
- `app/escala/utils.py`
- `app/ponto/turnos.py`
- `app/ponto/services/vigia_pareador_celula.py`
- `app/escala/tests/test_razao_sobra_fonte.py`
- `app/ponto/tests/test_vigia_pareador_celula.py`
- `app/ponto/tests/test_contract_no_batida_date.py`
- `app/core/tests/test_medida_turno_do_par.py`

Escopo conforme `x_2_conferencia_par1.md`, seção 6, e os três sítios em `app/ponto/tests/test_contract_no_batida_date.py:173-174,238`.

**DECISÕES:** D1–D5 comuns, mais:

- **D6.** Disputa: plantão D com E00:02/S07:50 em D+1 resolve a cobrança de D. Plantão E19h/S07h resolve D, preservando a cobrança cabível de D+1. Controle de saída de intervalo e turno ainda aberto. Mutante restaura as datas civis como autoridade da cobrança. (`app/chamados/services/disputa_emissao.py:786-814`)
- **D7.** Grade: sobra reclamada pelo turno D aparece uma vez na linha D, inclusive na borda. Marca sem reclamante conserva o dia respondido pelo juiz. Reutilizar mapa por identidade da batida. Mutante restaura a escolha civil da linha. (`app/escala/utils.py:1960-2001,2070-2197`, `app/ponto/turnos.py:3027-3054`)
- **D8.** Baixa esperada: três J. (`app/ponto/tests/test_contract_no_batida_date.py:173-174,238`)

**Módulos:** `chamados.tests.test_cross_meianoite_nucleo`, `escala.tests.test_razao_sobra_fonte`, `ponto.tests.test_vigia_pareador_celula`, `ponto.tests.test_instrumentos_dia_do_turno` e as duas catracas.

**Perguntas de lei:** 0.

### B2. Grupo (b) — cartório, núcleo e DiaPago

**PAPEL:** construir  
**OBRA:** DIA-DA-BATIDA-JUIZ-UNICO — grupo (b) parcial  
**BASE:** `0d12b213d9c3cfb736dccab4cf7f48f31d33989c`

**ARQUIVOS:**

- `app/ponto/services/cartorio.py`
- `app/ponto/tests/test_pisos_adesao_f5.py`
- `app/ponto/calculador/nucleo.py`
- `app/ponto/calculador/alimentacao.py`
- `app/ponto/services/dia_pago.py`
- `app/folha/porta_export.py`
- `app/ponto/tests/test_e6_oraculo_julga_impar.py`
- `app/ponto/tests/test_o116_lavratura_le_o_dia_do_motor.py`
- `app/ponto/tests/test_dia_pago_soma.py`
- `app/ponto/tests/test_contract_no_batida_date.py`
- `app/core/tests/test_medida_turno_do_par.py`

Escopo conforme `x_2_conferencia_par1.md`, seção 6. `credito_parcial.py` espera `fechamento.py`, conforme `app/ponto/services/fechamento.py:1261-1268`.

**DECISÕES:** D1–D5 comuns, mais:

- **D6.** Cartório: primeira jornada da vida D, ambas as marcas em D+1. O supra-juiz recebe piso D, excluídas marcas retratadas. Mutante restaura a data civil da primeira marca. (`app/ponto/services/cartorio.py:1426-1434,1732-1740`)
- **D7.** Núcleo: nos pares já julgados, exigir o dia atribuído. Caso de jornada D com cauda em D+1 conserva todos os minutos em D. Resposta ausente declara cobertura incompleta. O pareamento antigo do oráculo permanece reservado. (`app/ponto/calculador/nucleo.py:134-158,251-255`, `app/ponto/calculador/alimentacao.py:87-95`)
- **D8.** DiaPago: mapa atribui D ao período iniciado civilmente em D+1. Todas as rubricas seguem D. Ausência de autoridade precisa preservar a lavra íntegra e ser declarada nas testemunhas. Usar a fronteira existente de recusa e rollback. Mutante restaura `_dia_de` pela entrada civil. (`app/ponto/services/dia_pago.py:109-135,198,250-276`, `app/ponto/services/fechamento.py:1450-1497`)
- **D9.** Os testes antigos que afirmam a derivação civil documentam o contrato substituído nestes sítios. Substituir pelas exigências mais fortes de autoridade e ausência explícita, com mutantes que mordam. (`app/ponto/tests/test_o116_lavratura_le_o_dia_do_motor.py:55-77`, `app/ponto/tests/test_e6_oraculo_julga_impar.py:172-194`)
- **D10.** Se a cura precisar alterar o chamador mensal, devolver esse encaixe para a junção com a cl1d. Baixa esperada desta entrega: três J. (`app/ponto/services/fechamento.py:1450-1497`, `app/ponto/tests/test_contract_no_batida_date.py:251,320,327`)

**Módulos:** `ponto.tests.test_pisos_adesao_f5`, `ponto.tests.test_e6_oraculo_julga_impar`, `ponto.tests.test_o116_lavratura_le_o_dia_do_motor`, `ponto.tests.test_dia_pago_soma` e as duas catracas.

**Perguntas de lei:** 0.

### B3. Grupo (d) — folha

**PAPEL:** construir  
**OBRA:** DIA-DA-BATIDA-JUIZ-UNICO — grupo (d)  
**BASE:** `0d12b213d9c3cfb736dccab4cf7f48f31d33989c`

**ARQUIVOS:**

- `app/folha/export.py`
- `app/folha/tests/test_ferias_com_batida.py`
- `app/folha/tests/test_retrato_portas_ferias_com_batida.py`
- `app/ponto/tests/test_contract_no_batida_date.py`
- `app/core/tests/test_medida_turno_do_par.py`

O arquivo foi liberado pelo encerramento da COMPETENCIA. Incluí o teste da porta real de retenção para certificar a fonte. (`app/docs/RELATO.md:1202`, `app/folha/tests/test_ferias_com_batida.py:74-80`)

**DECISÕES:** D1–D5 comuns, mais:

- **D6.** Caso pela regra: entrada em 06/11, saída em 07/11, primeiro dia de férias em 07/11. A presença física retém o TXT; a porta do Calendário abre 06/11. (`app/folha/export.py:501-530`, `app/folha/tests/test_retrato_portas_ferias_com_batida.py:76-115`)
- **D7.** Evidenciar RED por mutante que use o dia do turno para selecionar presença física em férias. Controle de batida retratada e de competência na borda.
- **D8.** A implementação atual já distingue presença física e dia do turno. Certificar essa distinção e reclassificar o sítio de J para P. A baixa esperada é um J. Qualquer mudança funcional adicional exige prova específica. (`app/folha/export.py:513-528`, `app/ponto/tests/test_contract_no_batida_date.py:244`)

**Módulos:** `folha.tests.test_ferias_com_batida`, `folha.tests.test_retrato_portas_ferias_com_batida`, `folha.tests.test_contrato_export_um_juiz` e as duas catracas.

**Perguntas de lei:** 0.

### B4. RF2 — volta após o laudo i10b

**PAPEL:** construir  
**OBRA:** BO-ROTULO-FILA-DO-VERIF-RF2  
**BASE:** i10b, commit `4d7a522c1`, árvore `a3f751dcf74afc91d59f9c2d7ae025db6b05f757`  
**CÓPIA:** `/home/ronald/wt-codex-bo-rotulo-fila-do-verif-rf2-012503`

Usar o SHA completo que `git rev-parse HEAD` confirmar nessa cópia. O SHA completo do commit [nao verificado]. A RF2 saiu do comboio in4; sua base de trabalho continua sendo a i10b. (`x_4_proximo_rf2.md:1-3`, `app/docs/RELATO.md:1227-1231`)

**ARQUIVOS:**

- `app/chamados/services/fio.py`
- `app/api/tests/test_rotulo_da_espera_no_app.py`
- `app/folha/tests/test_os6_botao_do_dia_c6.py`

**DECISÕES:** D1–D2 e D4 comuns, mais:

- **D6.** RED pelo GET: ato com resposta `07:13`, projeção vazia. App e web mostram espera, C6 julga pelo texto vigente da projeção, instante e validação permanecem os do ato. Controle com textos diferentes nas duas fontes. (`app/chamados/tests/test_e4c_f2_leitura_do_ato.py:546-569`, `app/chamados/models.py:5150-5163`)
- **D7.** `_PerguntaDoApp.resposta_colab` entrega o texto da projeção. Preservar as demais curas B1, B2 e B3 da i10, inclusive a ausência de escrita do par no ORM. A cura B2 recua exclusivamente quanto ao texto. (`app/docs/RELATO.md:1210-1211`, `app/chamados/models.py:5150-5163`)
- **D8.** Aceitar a janela consulta–prefetch de uma leitura e provar a convergência na seguinte. Registrar essa pendência na linha E4D-PROJECAO-UM-ESCRITOR do BACKLOG pela sessão coordenadora. (`x_1_aval_0745.txt:1`, `app/docs/BACKLOG.md:2433`)
- **D9.** Remover `perguntas_julgadas={}` órfão no mesmo commit. Preservar as três asserções do teste folha. (`app/folha/tests/test_os6_botao_do_dia_c6.py:301-325`, `app/docs/LEIS.md:139`)
- **D10.** Mutante restaura texto do ato no wrapper; o RED deve mordê-lo. Uma volta, nova inteira e novo opus final. Nova reprovação DESENHO estaciona RF2 na E4D. (`x_1_aval_0745.txt:1`, `CLAUDE.md:158-174`)

**Módulos:** `api.tests.test_rotulo_da_espera_no_app`, `chamados.tests.test_e4c_f2_leitura_do_ato`, `chamados.tests.test_e4c_f5_opus_models`, `folha.tests.test_os6_botao_do_dia_c6`, `api.tests.test_chamados_v2_destino`, `api.tests.test_f2_teto_consultas_app`, `api.tests.test_hx_api_chamado_vivo`.

**Perguntas de lei:** 0.

### Paralelismo

| Brief | Com os demais | Com cl1d |
|---|---|---|
| B1 | Produção disjunta | Sim, pelo escopo da cl1d |
| B2 | Produção disjunta | Sim, condicionado ao chamador mensal |
| B3 | Produção disjunta | Sim |
| B4 | Produção e testes disjuntos | Sim | [nao verificado]

A conclusão decorre das listas acima e do escopo da cl1 em `app/docs/RELATO.md:1217`. B1–B3 e cl1d compartilham as duas catracas. As baixas precisam ser coordenadas na junção. A ocupação efetiva das cópias [nao verificado].

Permanece o dial registrado de duas vagas Codex, cedidas pela ordem viva, preservando os construtores em voo. (`app/docs/CORTES.md:809`)

## C. EC141 — roteiro da sonda de leitura

**Destino na VM:** `logs/EC141-JORNADA-42H-1012-1110/listas_comp12/lista_dp.md`.

### C1. Preparação

Reutilizar o roteiro da corrida anterior e os TSV `lista_a_acima_do_teto.tsv`, `lista_b_menos_de_dois_repousos.tsv` e `lista_c_tipos_de_escala.tsv`. Os anexos x_5 e x_6 fornecem o inventário e a especificação. O conteúdo individual das listas [nao verificado]. (`app/docs/RELATO.md:1196-1203`)

Executar na VM:

```bash
bin/sonda_leitura.sh <caminho-do-roteiro.py>
```

Produção, empresas 2, 3 e 4, role `leitor`, horário local impresso e confirmação de `transaction_read_only`. Renderizar a saída em `lista_dp.md`, fora do app. (`bin/sonda_leitura.sh:4-15,35-45,156-183`)

### C2. Listas a e b

| Lista | Apuração | Ação do DP |
|---|---|---|
| a — excesso semanal | Semana 14–20/12. Residual por colab: `max(0, base − 42h34min17s − HE diária reconhecida)` | Conferir residual comprovado e encaminhar pela via vigente; ajustar cadastro para a comp 01. |
| b — repousos | Por dia, registrar separadamente repouso pela célula e pelas batidas apuráveis | Conciliar trabalho efetivo com cadastro e tratar repousos conforme o regime correspondente. |
| Incompletos e sem resposta | Dia, motivo e valor parcial, quando disponível | Regularizar a pendência e repetir a medida antes de concluir. |

Fontes da apuração: `x_6_listas_comp12_q.md`, `app/ponto/services/espelho.py:54-119,971-990,1031-1129`, `app/escala/models.py:1216-1244`.

O relatório individual deve conter PK do colab, dia, vínculo, escala, minutos trabalhados, HE diária reconhecida, estado de repouso pelas duas fontes, incompletude, motivo e ação DP. O residual semanal fica em linha própria do colaborador. (`app/ponto/services/espelho.py:1031-1129`, `app/docs/CORTES.md:927`)

Reusar `autoridade_do_periodo`, seu mapa `resultado.dia_da_jornada` e `somar_periodos`, preservando a base e a fórmula da sonda anterior. (`app/ponto/services/espelho.py:54-119,1220-1230`, `app/ponto/motor_calculo_v2.py:208-313`)

### C3. Refazer a lista c

Recontar todo o universo de escalas.

| Lista | Regra de seleção | Ação do DP |
|---|---|---|
| c1 — semana fixa | Semanal, 5x2, 6x1 e personalizada comprovadamente semanal. Previsto acima de 2.520 min ou menos de dois repousos | Ajustar carga para 42 h e dois repousos pelo cadastro. |
| c2 — ciclos | 12x36, 24x48 e demais ciclos comprovados. Somar o previsto por mês completo, pela fase e pelo vínculo vigentes | Conferir o cadastro pela resposta mensal das PA do dossiê v3. |

Fontes cadastrais: `app/escala/models.py:25-42,449-468,1399-1500`, `app/escala/utils.py:2395-2485`, `app/escala/alimentacao.py:54,83,165,240-290`.

Para c2, abrir na VM a resposta literal das PA do DOSSIE_v3 e aplicar seu critério mensal. O limiar mensal exato desse dossiê [nao verificado]. O divisor 210 registrado na PA9 tem finalidade monetária. (`app/docs/PROMPTS.md:3680,3751`)

A lista c2 deve mostrar mês, tipo de escala, PK, fase, dias previstos, minutos previstos e repousos. Regimes ou fases indeterminados entram com motivo em `nao_mediu`. O mês de avaliação dos ciclos e a competência empresarial 21–20 precisam estar identificados. (`app/escala/models.py:1399-1500`, `app/ponto/janelas.py:22-34`)

### C4. Contagens para o RELATO

Referência histórica da sonda anterior, sem nomes. (`app/docs/RELATO.md:1203`)

| Medida | Resultado anterior |
|---|---:|
| Colaboradores | 600 |
| a — completos | 14 / 3.434 min |
| a — incompletos | 15 / 1.193 min parciais |
| b — pela célula | 143 |
| b — pelas batidas | 59 |
| b — por ambas | 53 |
| b — indeterminados, célula / batidas | 13 / 168 |
| c — tipos sinalizados no critério antigo | 314 de 408 |
| c — tipos com ativos / colaboradores | 170 / 526 |
| Saldo de banco diferente de zero | 176 |

Novas contagens de c1 e c2 [nao verificado].

Em 05/01, repetir a sonda, conservar a referência histórica e destacar o remanescente na comp 01 pelos dias já encerrados, com avaliação cadastral mensal dos ciclos. O que sobrar volta ao chat com números. (`x_1_aval_0745.txt:1`)

## D. Destravas após o encerramento da COMPETENCIA

### Obras do x_8 — texto para o PROXIMO

| Obra | Passo ou nova trava |
|---|---|
| BECO-FATIA-3-EXPORT-FORA | Completar sonda 11/12 e situação dos TXT. Aguarda liberação de `folha/export.py` pelo grupo (d). DINHEIRO 1 antes do ato. (`app/docs/RELATO.md:1858,1869,1921`, `app/docs/BACKLOG.md:1550`) |
| DIA-FILA-ABANDONO-COMPETENCIA | Recompor ab4 sobre a main viva, conferir junção, inteira, opus final APROVA-DIFF e pouso. Apply continua condicionado à conferência das competências. (`app/docs/RELATO.md:1959-1960,2302`, `app/docs/BACKLOG.md:1932`) |
| FOLGA-TRABALHADA-RESOLVE | Contrato ft6 pronto. Aguarda DIA e ORDEM-CADASTRO-CELULA, que recebeu K1 e a ordem das travas. (`app/docs/RELATO.md:1709-1718`, `app/docs/BACKLOG.md:1160,2217`) |
| FURO-APURADO-FALSE-EM-VEZ-DE-NONE | Dossiê pronto, 328 linhas/296 pessoas. Aguarda grupo (c) por `fechamento.py` e grupo (b) por `dia_pago.py`. Depois, brief existente de sete arquivos. (`app/docs/RELATO.md:685-687`, `app/docs/BACKLOG.md:1855`) |
| SAIDA-NOTURNA-NO-DIA-CERTO — D3 | D1/D2 no ar. D3 guardada em `129db3b1b`. Aguarda K1 e ordem das travas da ORDEM-CADASTRO-CELULA. (`app/docs/RELATO.md:7418-7420,9031`, `app/docs/BACKLOG.md:3362`) |
| COMPETENCIA-PAGA-UM-JUIZ | Terminal desde 02:12. K1 e fila de três itens transferidos à ORDEM-CADASTRO-CELULA. (`app/docs/RELATO.md:1202`, `app/docs/BACKLOG.md:2552`) |

### Dependências adicionais encontradas no BACKLOG

- **ORDEM-CADASTRO-CELULA:** entrada e contrato andáveis, incorporando K1 e a ordem B1/B2/B3/B5 das travas. P4-SYNC-FERIADO permanece dependente dela. (`app/docs/BACKLOG.md:2215,2217`)
- **RELAVRA-11-DOS-50:** recompor foto e reversão após liberar os arquivos compartilhados pela DIA, com as provas de TXT, hash e dinheiro. Situação atual dos 47 [nao verificado]. (`app/docs/BACKLOG.md:2429`)
- **E4B-NOS-24:** releitura andável. Apply dos sete dias da competência 10 paga externamente permanece condicionado à solução de competência paga. (`app/docs/BACKLOG.md:2430`)
- **CARTORIO-CALLBACK-ROBUSTO** está fechada desde 13/12 e **PAGA-COM-CHAMADO-EM-ANALISE** foi absorvida. (`app/docs/BACKLOG.md:2553-2554`)

**Conclusão:** aval conferido com a correção factual do encerramento sem pouso. Os quatro briefs estão entregues para despacho. A execução da sonda, as novas contagens e a ocupação atual das raias permanecem [nao 

[truncado em 20000 de 20078 caracteres]

## 21/12 07:45 · sessao 0179202796a1 · - · - · origem=Ronald (tmux)

**A(1)** Confere a contagem corrigida, 3 + 4 + 6 + 1 = 14 sítios tratáveis, mais 2 reservados. Dívida J 30 → 16 quando todas as baixas ocorrerem. `app/ponto/tests/test_contract_no_batida_date.py:173-174,238,244,251-258,299-327,338-345`

Divergência de redação sobre o pouso: a COMPETENCIA encerrou às 02:12 **sem pouso**, m11 guardada fora da main. A liberação de `folha/export.py` confere. `app/docs/BACKLOG.md:2552`, `app/docs/RELATO.md:1202`. Git log [nao verificado], cópia sem metadados Git.

**A(2)** Confere. A autoridade existente recebe `escalas_ata=None` e carrega os vínculos das células, inclusive suas geradoras. `app/ponto/turnos.py:3027-3054,3140,3214-3225`; `app/docs/RELATO.md:4,1217`.

**A(3)** Confere. O compositor cita nominalmente o item 1c e implementa instante e validação do ato, texto vigente da projeção e texto histórico do ato. `app/chamados/models.py:5150-5163`. Literal original [nao verificado], referenciado em `app/docs/PROMPTS.md:2657`. Unificação futura registrada em `app/docs/BACKLOG.md:2433`.

**B4**

PAPEL: construir  
OBRA: BO-ROTULO-FILA-DO-VERIF-RF2  
BASE: i10b `4d7a522c1`, cópia `/home/ronald/wt-codex-bo-rotulo-fila-do-verif-rf2-012503`, árvore `a3f751dcf74afc91d59f9c2d7ae025db6b05f757` (x_3 e x_4, `app/docs/RELATO.md:1227-1230`). SHA completo [nao verificado].

ARQUIVOS:

- `app/chamados/services/fio.py`
- `app/api/tests/test_rotulo_da_espera_no_app.py`
- `app/folha/tests/test_os6_botao_do_dia_c6.py`

Censo do delta pelo x_3. Registro pela sessão em `app/docs/BACKLOG.md:2433`.

DECISOES:

- D1. RED pelo GET real, resposta só no ato e projeção vazia, espera igual à web. Controle com texto divergente e nova leitura após a corrida. `app/chamados/tests/test_e4c_f2_leitura_do_ato.py:535-569`.
- D2. A propriedade do wrapper devolve o texto da projeção. Preservar os instantes do ato, o C6 e os leitores históricos. `app/chamados/models.py:5150-5163`, `app/chamados/services/fio.py:240-252`.
- D3. Registrar a janela aceita de consulta/prefetch na linha da E4D. `app/docs/BACKLOG.md:2433`, x_1 item 3.
- D4. Retirar `perguntas_julgadas={}` no mesmo commit, preservando os três asserts. `app/docs/LEIS.md:139`, `app/folha/tests/test_os6_botao_do_dia_c6.py:301-325`, x_3 F1.
- D5. Mutante devolve texto do ato novamente. Ruff, recorte nos módulos dos três arquivos, `chamados.tests.test_e4c_f5_opus_models`, `chamados.tests.test_e4c_f2_leitura_do_ato`, `api.tests.test_chamados_v2_destino`, `api.tests.test_f2_teto_consultas_app`, `api.tests.test_hx_api_chamado_vivo`. Inteira e novo opus final de mão única. `CLAUDE.md:159-174`, x_1 item 3.
- D6. PROIBIDOS do aval. Uma volta, nova reprovação por desenho estaciona na E4D. x_1 item 3.

Perguntas de lei: 0.

Paralelo com a, b, d e cl1d pelos arquivos delimitados no x_2 e x_3. Vagas e ocupação real [nao verificado].

## 21/12 07:45 · sessao 19147aacbc3a · - · - · origem=Ronald (tmux)

**A4 — Confere.** O corte anterior deixou o cadastro e o cálculo guardados, aguardando a escolha da comp 01. O aval x_1:1 escolhe cadastro, sem construtor. `app/docs/CORTES.md:927`, `app/docs/BACKLOG.md:2026`, `app/docs/RELATO.md:449`.

**C — Roteiro para Code na VM**

1. Reutilizar `logs/EC141-JORNADA-42H-1012-1110/listas_comp12/corrida/roteiro.py` e os TSV de x_5, preservando a seleção das empresas 2, 3 e 4. Executar `bin/sonda_leitura.sh <roteiro.py>` em produção, role `leitor`, com horário local e verificação de transação somente leitura. Renderizar o resultado em `lista_dp.md`. `bin/sonda_leitura.sh:4-15,35-45`, `app/docs/RELATO.md:1196-1203`.
2. **A:** semana 14–20/12, residual por colaborador `max(0, base − 42h34min17s − HE diária reconhecida)`. Acrescentar linhas por dia com minutos, escala/vínculo, HE reconhecida, incompletude e motivo. O DP verifica o residual para liquidação pela via vigente e regulariza as pendências de batidas antes de concluir. Preservar a fórmula e os campos da sonda original. `x_6`, `app/ponto/services/espelho.py:54-119,1031-1080`, `app/ponto/motor_calculo_v2.py:208-285,313`.
3. **B:** por colaborador/dia, registrar repouso pela célula e pela batida apurável, separadamente, com indeterminados. O DP concilia as fontes, resolve pendências e trata os repousos pelo regime correspondente. `app/ponto/services/espelho.py:1081-1129`, `app/escala/models.py:1216-1244`.
4. **C1:** recontar todo o universo de tipos e respectivos colaboradores ativos. Escalas de semana fixa, incluindo personalizados de semana fixa comprovada, sinalizadas por previsto superior a 2.520 minutos ou menos de dois repousos. DP ajusta a grade cadastrada. `app/escala/models.py:25-42,449-468`, `app/escala/utils.py:2395-2485`.
5. **C2:** 12x36, 24x48 e demais ciclos, por colaborador, vínculo e fase, somando os dias do mês completo. Aplicar literalmente o critério mensal do DOSSIE_v3/PA, que o Code deve conferir na VM. Limite mensal literal [nao verificado]. O divisor monetário 210 da PA9 não determina esse limite. `app/escala/models.py:1399-1500`, `app/docs/PROMPTS.md:3680,3751`. Sem regime/fase/marcos respondidos, registrar indeterminado.
6. Repetir em 05/01, preservando a base histórica para comparação e destacando o que permanece na comp 01. Usar os dias encerrados nas medições de batidas e mês completo na avaliação cadastral dos ciclos. `x_1`, `app/ponto/janelas.py:22-34`.

**Contagens históricas disponíveis** — 600 colaboradores. A: 14 completos/3.434 min e 15 incompletos/1.193 min parciais. B: 143 pela célula, 59 pelas batidas, 53 por ambos, respectivamente 13 e 168 indeterminados. C anterior: 314/408 tipos, 170 tipos com ativos/526 colaboradores. Banco: 176/600 com saldo diferente de zero. `app/docs/RELATO.md:1203`.

Identidades, dia a dia, critério mensal literal do dossiê e novas contagens C1/C2 [nao verificado]. Nenhum arquivo criado ou alterado.

## 21/12 07:45 · sessao 45433ce08046 · - · - · origem=Ronald (tmux)

**A — item (5).** Confere a liberação das dependências de arquivo. A COMPETENCIA-PAGA-UM-JUIZ encerrou às 02:12 **sem pouso**, com m11 `799a61f00` guardada fora da main. O grupo (d) foi liberado expressamente. Dependências funcionais do juiz continuam pendentes. `app/docs/RELATO.md:1202`, `app/docs/BACKLOG.md:2552`. Histórico Git [nao verificado], pois a cópia não contém repositório Git.

**D — textos para o PROXIMO**

| Obra | Passo ou trava |
|---|---|
| BECO-FATIA-3-EXPORT-FORA | Completar medidas 11/12 e verificar entrega dos TXT. Serializar o construtor com grupo (d), ambos em `folha/export.py`. DINHEIRO 1 e lista antes. `RELATO.md:1858,1869,1921`, `BACKLOG.md:1550`, `.claude/skills/raias-e-pouso/SKILL.md:36-39`. |
| DIA-FILA-ABANDONO-COMPETENCIA | Recompor ab4 sobre main, verificar junção, inteira, opus final APROVA-DIFF e pouso. Nenhum apply. A guarda vigente cobre entrega por TXT. `RELATO.md:720,1959,2302`, `BACKLOG.md:1932`, `app/folha/export.py:668-707`. |
| FOLGA-TRABALHADA-RESOLVE | Contrato ft6 pronto. Trava DIA e ORDEM-CADASTRO-CELULA, que recebeu K1 e a ordem das travas. `RELATO.md:1572-1577,1709-1718`, `BACKLOG.md:1160,2217`. |
| FURO-APURADO-FALSE-EM-VEZ-DE-NONE | Dossiê pronto, 328 linhas/296 pessoas. Espera cl1d/grupo (c) por `fechamento.py` e grupo (b) por `dia_pago.py`. Depois, brief de sete arquivos, sem migration. `RELATO.md:685-687`, `BACKLOG.md:1855`. |
| SAIDA-NOTURNA-NO-DIA-CERTO | D1/D2 pousadas. D3 guardada em `129db3b1b`, espera K1/juiz de competência paga e ordem em ORDEM-CADASTRO-CELULA. `RELATO.md:5106,5114,7418-7420,9031`, `BACKLOG.md:3362`. |
| COMPETENCIA-PAGA-UM-JUIZ | Terminal. K1 e fila de três itens transferidos à ORDEM-CADASTRO-CELULA. `RELATO.md:1202`, `BACKLOG.md:2552`. |

Dependências adicionais registradas no BACKLOG:

- ORDEM-CADASTRO-CELULA disponível para entrada e contrato com escopo acrescido de K1 e travas B1/B2/B3/B5. Base histórica m11, fila K10/K6 C11/F1 e portão LU2-06. P4-SYNC-FERIADO espera essa obra. `BACKLOG.md:2215,2217`.
- RELAVRA-11-DOS-50 pode recompor foto/reversão após liberar os arquivos compartilhados pela DIA, com provas de TXT/hash/dinheiro. Situação atual dos 47 [nao verificado]. `BACKLOG.md:2429`.
- E4B-NOS-24 registra 14 dias abertos aplicados e sete da competência 10 paga fora jamais aplicados. O portão de apply permanece dependente da solução de competência paga. `BACKLOG.md:2430`. [nao verificado]
- CARTORIO-CALLBACK-ROBUSTO fechada em 13/12 e PAGA-COM-CHAMADO-EM-ANALISE absorvida. `BACKLOG.md:2553-2554`.

Os caminhos curtos `BACKLOG.md` e `RELATO.md` acima correspondem aos arquivos em `app/docs/`.

_6073 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
