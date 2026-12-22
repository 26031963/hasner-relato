# CODEX-ESTADO

> Ultima resposta processada: **22/12/2026 12:17** · publicado em **22/12/2026 12:18** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 22/12 12:17 · sessao 883b9d97f62d · SELOS-LENTOS-CENSO-300 · construtor · origem=Code

RESUMO: verde | proximo: Code validar suite e opus final APROVA-DIFF | onde: bin/tests/test_rc_sem_colher.sh:1642

**Resultado local: 116,85 s, rc 0.** Margem de 83,15 s sobre o teto de 200 s. (`rc-provas.f3ylRd/final/tempo:1`)

### Inventário preservado

| Unidades | Antes | Depois |
|---|---:|---:|
| Casos da raiz | 156 | 156 |
| Controles | 156 | 156 |
| Mutantes | 185 | 185 |
| **Total** | **497** | **497** |

Comparação literal confirmou os corpos dos casos e todas as âncoras e trocas dos mutantes. Foram executadas 382 unidades em paralelo e 115 em série, com até quatro trabalhadores. (`bin/tests/test_rc_sem_colher.sh:1262-1489,1609-1674`)

### Medições

Quatro núcleos disponíveis. Carga expressa pelos três valores de `loadavg`.

| Execução | Duração | Carga inicial | Carga final |
|---|---:|---|---|
| Base fornecida | 207 s | [nao verificado] | [nao verificado] |
| Base local | 233,33 s | 7,22 / 7,27 / 5,67 | 6,37 / 6,77 / 5,80 |
| Cura final | **116,85 s** | 4,75 / 6,31 / 5,71 | 5,13 / 5,99 / 5,67 |

Fontes: `x_2_tempos.txt:4-5`, `rc-antes.Us3Fn3/tempo-corrigido:1`, `rc-antes.Us3Fn3/carga-corrigida:1-3`, `rc-provas.f3ylRd/final/tempo:1`, `rc-provas.f3ylRd/final/carga:1-3`.

A primeira medição local da base foi invalidada pela dependência ausente na fixture de medição. Repeti-a com a dependência presente e obtive rc 0. (`bin/disjuntor.py:216`, `rc-antes.Us3Fn3/saida:1-4`)

### RED do próprio selo

Três mutações em cópias temporárias independentes.

| Mutação | Resultado |
|---|---|
| Forçar falha de `caso_orfao` na passagem da raiz | rc 2, 497 vereditos, unidade VERMELHO |
| Suprimir o lançamento de `caso_orfao` após sua declaração | rc 2, 496 vereditos, SEM VEREDITO |
| Matar o trabalhador com SIGKILL após publicar seu veredito verde | rc 2, 497 vereditos, trabalhador rc -9 | [nao verificado]

Provas: `rc-provas.f3ylRd/falha/saida:1-4`, `some/saida:1-4`, `morto/saida:1-3` no mesmo diretório.

### Fecho

- TERM e KILL ensaiados com zero sobras nas raízes temporárias do selo. (`rc-provas.f3ylRd/sinal-TERM/prova:1`, `sinal-KILL/prova:1`)
- `bash -n` e `git diff --check` verdes. Único arquivo alterado: `bin/tests/test_rc_sem_colher.sh`. (`rc-provas.f3ylRd/verificacao:1-6`)
- Evidências em `/tmp/tmp.Ge3C97JL04/`. A remoção adicional das pastas de medição foi recusada pelo ambiente por falha na solicitação de aprovação.
- Medição na VM vazia, suite integral e certificação Code/opus: [nao verificado]. [nao verificado]

LEI-AKITA: origem=bin/tests/test_rc_sem_colher.sh:1262, testemunha=x_2_tempos.txt:4-5, RED=bin/tests/test_rc_sem_colher.sh:1508,1519,1625, quem-mais-le=bin/suite_impacto_host.sh:16-67 e bin/volta_intermediaria.sh:16-32 e bin/regua.sh:138-146, juizes novos=0, padrao=n/a (instrumento)

## 22/12 12:17 · sessao 236f837ea7c5 · RESOLVER-F1 · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda dos dois dias | onde: app/ponto/services/veredito_celula.py:387

## 1. Tela e GET

O admin abre o **Calendário de Ponto** do colaborador e encontra a opção **Resolver dia** na célula correspondente. Para dezembro, o GET é:

`GET /colaboradores/502/calendario/?mes=12&ano=2026&modo=mes`

Referências: `app/config/urls.py:26`, `app/colaboradores/urls.py:24`, `app/colaboradores/views.py:2082`.

O drawer de diagnóstico também utiliza esse componente, pelo GET `/colaboradores/colab/502/diagnostico-drawer/`. `app/colaboradores/urls.py:86`, `app/colaboradores/services/drawer.py:141–143`.

Antes do clique:

- **Trabalhou no horário da escala** apresenta uma explicação genérica. Os horários que serão materializados são calculados dentro do ato. `app/templates/ponto/partials/_veredito_dia.html:39–54`, `app/ponto/services/veredito_celula.py:387–476`.
- Havendo perguntas de horário elegíveis, o painel também apresenta a pergunta, a hora declarada, a previsão de aplicação e, quando permitido, o botão **Validar**. `app/colaboradores/services/calendario.py:107–139`, `app/templates/ponto/partials/_veredito_dia.html:9–35`.
- Quem monta o conteúdo é `contexto_calendario`, que chama `_ligar_resolver_f1a` e `_opcoes_resolver_f1a`. `app/colaboradores/services/calendario.py:142–165`, `app/colaboradores/services/calendario.py:898–904`.

## 2. O GET escreve?

| Estado | Constatação |
|---|---|
| Batidas, veredito e materialização | Os caminhos examinados do calendário são leitores. `app/colaboradores/views.py:2082–2117`, `app/ponto/services/dia_pago.py:930–953` |
| Auditoria do Resolver | Gravada pelo ato de resolução. `app/ponto/services/veredito_celula.py:545–548` |
| Sessão | A aplicação utiliza sessões em banco. A view do calendário não altera explicitamente a sessão. `app/config/settings/base.py:143`, `app/colaboradores/views.py:2082–2117`. Comportamento completo em produção [nao verificado]. |
| Contadores | O resumo do calendário é calculado em memória. `app/colaboradores/services/calendario.py:906–925` |
| Efeitos laterais | O render pode preencher caches de IA e pautas. Falhas capturadas por middlewares podem incrementar o contador de engolidos. Há configuração de access log. `app/core/context_processors_ia.py:22–29`, `app/pautas/context_processors.py:24–33`, `app/core/middleware.py:117–122`, `app/core/observ.py:73–84`, `app/gunicorn.conf.py:42` |

## 3. Limite da conferência

Existem testes especificamente para os dois resultados esperados. [nao verificado]

| Dia | Batidas da fixture | Materialização esperada |
|---|---|---|
| 09/12/2026 | E 06:00, S 18:02 | S 14:00, E 15:00 |
| 13/12/2026 | E 06:01, S 13:01, S 18:11 | E 14:01, com ausência de E 15:00 |

`app/ponto/tests/test_veredito_view.py:386–396`.

A segunda situação utiliza a saída real do intervalo somada à duração da pausa cadastrada. `app/ponto/services/veredito_celula.py:442–455`.

**Sem clique**, é possível conferir a oferta da tela, as batidas existentes, os marcos e a combinação vencedora em memória, utilizando `grade_dia` e `dia_perfeito`. `app/ponto/services/veredito_celula.py:395–479`, `app/ponto/services/simular_dia.py:5–25`.

O clique autorizado do admin e a leitura posterior comprovam a execução dos escritores, a criação efetiva das batidas, o encerramento do fio, a auditoria e o resultado apresentado no retorno. `app/ponto/services/veredito_celula.py:489–548`, `app/ponto/views.py:3613–3638`.

O anexo fornecido contém o código da sonda, sem registros dos dois dias de col502. Resultado efetivo em produção [nao verificado].

## 4. Script de leitura

A sonda chama `contexto_calendario` e renderiza o próprio template do Resolver, sem requisição HTTP. Para calcular o plano de **Trabalhou**, reproduz a seleção de candidatos que está dentro do escritor, utilizando os juízes reais de escala e simulação. `app/colaboradores/views.py:2097`, `app/ponto/services/veredito_celula.py:395–479`.

```python
import datetime as dt
import html
import logging
import re
from types import SimpleNamespace

from django.db import connection, transaction
from django.template.loader import render_to_string
from django.utils import timezone
from django.utils.html import strip_tags

from colaboradores.models import Colaborador
from colaboradores.services.calendario import contexto_calendario
from chamados.juizes import (
    dia_da_pergunta_trancado,
    pergunta_respondida,
    pergunta_viva,
    um_colaborador_por_identidade,
)
from chamados.models import DecisaoPergunta
from ponto.catalogo.ausencias import choices_vigentes
from ponto.services.veredito_celula import (
    ORIGENS_INTOCAVEIS,
    _abs_marcos,
    _marcos_do_dia,
    _perguntas_do_dia,
)
from ponto.services.simular_dia import (
    grade_dia,
    dia_perfeito,
    com_flips,
)
from ponto.turnos import batidas_apuraveis, decidir_tipo_estrito

CID = 502
DIAS = {
    dt.date(2026, 12, 9): [('S', '14:00'), ('E', '15:00')],
    dt.date(2026, 12, 13): [('E', '14:01')],
}

# Evita imprimir dados pessoais presentes em mensagens de diagnóstico.
logging.disable(logging.CRITICAL)


def hora(ts):
    return timezone.localtime(ts).strftime('%H:%M')


def marca(b):
    return b.tipo, hora(b.timestamp)


def texto_sem_identidade(texto, col):
    texto = html.unescape(strip_tags(texto))
    if col.nome:
        texto = re.sub(
            re.escape(col.nome), 'col502', texto, flags=re.I
        )
    texto = re.sub(
        r'(?<!\d)\d{3}\.?\d{3}\.?\d{3}-?\d{2}(?!\d)',
        '[CPF removido]',
        texto,
    )
    return ' '.join(texto.split())


def plano(col, dia, agora):
    # app/ponto/services/veredito_celula.py:386-414
    _, marcos, pausas = _marcos_do_dia(col, dia)
    j0 = timezone.make_aware(dt.datetime.combine(dia, dt.time.min))
    j1 = j0 + dt.timedelta(days=2)

    reais = list(
        batidas_apuraveis(col, j0).filter(timestamp__lt=j1)
    )

    def grade(bs):
        return grade_dia(
            col, bs, dia,
            agora=agora,
            janela_ensaio=(j0, j1),
        )

    m0, d0 = grade(reais)

    if d0.get('tipo_dia') != 'trabalho':
        return 'escala sem trabalho', [], []

    if dia_perfeito(m0, d0):
        return 'dia ja completo', [], []

    if not marcos or not marcos[0]:
        return 'sem marcos', [], []

    absolutos = _abs_marcos(dia, marcos, pausas=pausas)
    indices = {
        (tipo, ts.strftime('%H:%M')): (i, ts)
        for i, (tipo, ts) in enumerate(absolutos)
    }

    print('Marcos:', [(tipo, hora(ts)) for tipo, ts in absolutos])

    duracao = (
        absolutos[2][1] - absolutos[1][1]
        if len(absolutos) == 4 else None
    )

    # app/ponto/services/veredito_celula.py:418-426
    flips = []
    for b in reais:
        if b.origem in ORIGENS_INTOCAVEIS or b.aprovada_por_id:
            continue
        tipo = decidir_tipo_estrito(
            marcos, timezone.localtime(b.timestamp), b.tipo
        )
        if tipo != b.tipo:
            flips.append((b, tipo))

    # app/ponto/services/veredito_celula.py:428-460
    def preenchimentos(ms, dd):
        faltantes = []
        ocupantes = {}

        for i, c in enumerate(dd.get('celulas') or []):
            if c is None or i >= len(ms):
                continue

            marco = indices.get((ms[i]['tipo'], ms[i]['hora']))
            if marco is None:
                continue

            if c.get('missing'):
                faltantes.append(marco)
            elif i in dd['_ocupantes_ensaio']:
                ocupantes[marco[0]] = dd['_ocupantes_ensaio'][i]

        faltam = {i for i, _ in faltantes}
        novas = []

        for i, ts in faltantes:
            tipo = absolutos[i][0]

            if duracao is not None and i in (1, 2):
                vizinho = 2 if i == 1 else 1
                if vizinho not in faltam:
                    b = ocupantes.get(vizinho)
                    if b is None or b.tipo != absolutos[vizinho][0]:
                        return None
                    ts = (
                        b.timestamp - duracao if i == 1
                        else b.timestamp + duracao
                    )

            if not j0 <= ts < j1:
                return None

            novas.append(SimpleNamespace(
                pk=-(i + 1),
                colaborador_id=col.pk,
                tipo=tipo,
                timestamp=ts,
                is_intervalo=len(absolutos) == 4 and i in (1, 2),
                origem='sim',
                aprovada_por_id=None,
                criado_em=None,
                retratada_em=None,
            ))
        return novas

    # app/ponto/services/veredito_celula.py:461-479
    for fl in ([flips] if flips else []) + [[]]:
        base = com_flips(reais, fl)
        m1, d1 = grade(base)

        if dia_perfeito(m1, d1):
            return 'simulacao perfeita', fl, []

        novas = preenchimentos(m1, d1)

        if novas and dia_perfeito(*grade(base + novas)):
            return 'simulacao perfeita', fl, novas

    return 'recusa: dia ambiguo', [], []


def conferir(col, d, agora):
    dia = d['data']
    print('\ncol502', dia.isoformat())

    # app/colaboradores/services/calendario.py:849-865
    print('Status:', d['status'])
    print('Batidas exibidas:', [marca(b) for b in d['batidas']])
    print('Oferta:', d['resolver_dia_oferecido'])
    print('Impedimento:', d.get('resolver_f1a_impedimento'))

    # app/templates/colaboradores/partials/_calendario_grade.html:151-158
    if d['resolver_dia_oferecido'] and not d.get(
        'resolver_f1a_impedimento'
    ):
        painel = render_to_string(
            'ponto/partials/_veredito_dia.html',
            {
                'colab_pk': col.pk,
                'data': dia,
                'volta': '/colaboradores/502/detalhe/',
                'opcoes_f1a': d.get('resolver_f1a_opcoes', []),
                'tipos_ausencia': [
                    (k, r) for k, r in choices_vigentes()
                    if k != 'falta'
                ],
                'csrf_token': 'NOTPROVIDED',
            },
        )
        print('Painel:', texto_sem_identidade(painel, col))
    else:
        print('Painel Resolver indisponivel na grade.')

    # app/ponto/services/veredito_celula.py:375-385
    print(
        'Competencia trancada:',
        dia_da_pergunta_trancado(colaborador=col, dia=dia),
    )

    perguntas = um_colaborador_por_identidade(
        _perguntas_do_dia(col, dia), {col.pk: col}
    )
    abertas = sum(
        1 for p in perguntas
        if pergunta_viva(p, agora=agora)
        and not pergunta_respondida(
            DecisaoPergunta.composta(p, agora=agora)
        )
    )
    print('Motivo obrigatorio:', bool(abertas))

    estado, flips, novas = plano(col, dia, agora)
    previstas = [marca(b) for b in novas]

    print('Plano:', estado)
    print('Flips:', [
        (b.tipo, tipo, hora(b.timestamp)) for b, tipo in flips
    ])
    print('Novas batidas propostas:', previstas)
    print('Esperado:', DIAS[dia])
    print(
        'Concorda com esperado:',
        estado == 'simulacao perfeita'
        and not flips
        and previstas == DIAS[dia],
    )
    print('Escrita efetiva: [nao verificado]')


def executar():
    # bin/sonda_leitura.sh:235-240
    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute(
                'SET TRANSACTION ISOLATION LEVEL '
                'REPEATABLE READ, READ ONLY'
            )
            cursor.execute(
                "SELECT current_user, current_database(), "
                "current_setting('transaction_read_only')"
            )
            role, banco, leitura = cursor.fetchone()

        if (
            role != 'leitor'
            or banco != 'saas_hasner'
            or leitura != 'on'
            or connection.schema_name != 'juliani'
        ):
            raise RuntimeError('Porta de leitura inesperada')

        col = Colaborador.objects.select_related(
            'posto__praca'
        ).get(pk=CID)
        agora = timezone.now()

        # Mesma entrada da tela para administrador habilitado.
        # app/colaboradores/views.py:2096-2097
        ctx = contexto_calendario(
            col,
            {'mes': '12', 'ano': '2026', 'modo': 'mes'},
            agora=agora,
            com_resolver_f1a=True,
        )

        for d in ctx['dias']:
            if d['data'] in DIAS:
                conferir(col, d, agora)


try:
    executar()
except Exception as exc:
    print('col502: leitura falhou:', type(exc).__name__)
    print('[nao verificado]')
```

**Limites da sonda**

- A porta executa Django no schema `juliani`, com a role `leitor` e acesso ao PostgreSQL por rede própria. `bin/sonda_leitura.sh:23–25`, `bin/sonda_leitura.sh:235–240`.
- O escritor real exige trava de linha e operações de gravação. A sonda calcula a proposta, enquanto a aceitação definitiva pelo escritor continua pendente, incluindo deduplicação e guardas de competência. `app/chamados/models.py:3304`, `app/ponto/registro_batida.py:171–235`.
- O próprio wrapper mantém credenciais, GRANTs e trilha operacional. Sua execução também produziria esses efeitos administrativos previstos. `bin/sonda_leitura.sh:117–181`, `bin/sonda_leitura.sh:248–250`.

Script entregue em texto. Execução em produção e resultados dos dois casos [nao verificado].

## 22/12 12:06 · sessao c867c03202f4 · SELOS-LENTOS-CENSO-300 · construtor · origem=Code

RESUMO: verde | proximo: certificacao pelo Code e opus verificador na VM vazia | onde: bin/tests/test_suite_pouso_na_pista.sh:1126

## Inventário e tempo

| Medida | Antes | Depois |
|---|---:|---:|
| Casos verdes | 53 | 53 |
| Mutantes mortos | 65 | 65 |
| Tempo local | 254,84 s | **86,59 s** |
| Rc | 0 | 0 |

Inventário original na BASE, linhas 879-888 e 1034-1216. Inventário entregue em `bin/tests/test_suite_pouso_na_pista.sh:976,1181,1404`.

- Referência fornecida pelo anexo x_2, 239 s.
- Medição local com quatro núcleos disponíveis. Carga de um minuto antes da cura, 4,48 → 15,41. Depois da cura, 12,72 → 7,58.
- Economia local medida de 168,25 s. Cumprimento na VM vazia [nao verificado].

## Cura

- Até quatro trabalhadores, com fixture, HOME, TMPDIR e resultados próprios (`:109-144,1112-1143`).
- Conferência de nomes, cardinalidade, vereditos individuais e rc dos trabalhadores (`:1117-1175,1404`).
- Certificador original restaurado por unidade. Os 12 mutantes posteriores a `sha_do_log_ignorado` morreram pelo critério original (`:144,987-996,1350-1404`).
- Guarda subreaper responsável pela coleta dos descendentes e limpeza da raiz (`:12-99`).

## RED do próprio selo

Mutações executadas em cópias temporárias descartadas.

| Mutante introduzido | Resultado | Onde |
|---|---|---|
| Trocar o rc esperado de `caso_rota` de 0 para 99 | Rc 1, caso vermelho | `:479` |
| Retornar antes de lançar `caso_rota` | Rc 1, 52 vereditos de 53 | `:1130` |
| Matar o trabalhador com SIGKILL após publicar seu veredito | Rc 1, trabalhador rc 137 | `:1142` |

**Limpeza medida:** SIGTERM, rc 143, 16 descendentes observados. SIGKILL, rc -9, 13 descendentes observados. Ambas terminaram com zero descendentes observados vivos e zero pastas temporárias restantes (`:12-99`).

Diff restrito a `bin/tests/test_suite_pouso_na_pista.sh`. `bash -n` e `git diff --check` passaram. HEAD permaneceu na BASE informada.

LEI-AKITA: origem=bin/tests/test_suite_pouso_na_pista.sh:976,1181, testemunha=conferencia dos vereditos:1146, RED=falha/omissao/morte do trabalhador, quem-mais-le=bin/suite_impacto_host.sh:46-59, bin/volta_intermediaria.sh:16-32, bin/regua.sh:138-146, juizes novos=0, padrao=test_suite_motivo.sh:28-50 e test_codex_n_vagas.sh:31-111.

## 22/12 12:03 · sessao f0c6985df0c5 · PORTA-MEDE-A-QUE-VAI-SAIR · leitura · origem=Code

RESUMO: verde | proximo: rodar na vez da sombra | onde: bin/sombra.sh:618

```python
# OITO-DA-01-TEM-DONO-V2-2212-1155 — somente leitura, rollback.
#
# Comando real: app/relatorios/management/commands/cartao_x_txt_divergentes.py:20
# Comparador real: app/relatorios/cartao_pela_celula.py:207
# Juiz real: app/ponto/services/fechamento.py:2083
# Unicidade por pessoa e competencia: app/ponto/models.py:490
# Carimbos: app/ponto/models.py:458,469,484
# Horario local: app/config/settings/base.py:94
# Banco e servidor: app/config/settings/sombra.py:49
# Tenant e porta: bin/sombra.sh:625
#
# A porta repoe a lavra na sombra antes deste roteiro (bin/sombra.sh:624).
# A prova de rollback cobre a transacao deste roteiro.
# A porta imprime um echo depois do Python (bin/sombra.sh:628).
# O sinal verde da leitura e CONTAGEM status=verde seguido de FIM_OK. [nao verificado]
#
# [nao verificado] Execucao, total desta rodada, IDs, classificacoes,
# carimbos, igualdade efetiva dos fechamentos e mascara da sombra.
# [nao verificado] Excecoes internas engolidas sem propagacao ou log.

import io
import logging
import re
import sys
from collections import Counter
from contextlib import redirect_stdout, redirect_stderr
from unittest.mock import patch
from zoneinfo import ZoneInfo

fora = sys.stdout
MES, ANO = 1, 2027

erros = []
erros_log = set()
ids = []
respostas = []
total = None
antes = depois = None
rollback_ok = False

# Bloqueia inclusive os handlers com streams previamente abertos.
# O logger de fechamento recebe nome e excecao:
# app/ponto/services/fechamento.py:1561-1568.
# Handlers de console e arquivo: app/config/settings/saas.py:133-181.
def log_mudo(self, record):
    if record.levelno >= logging.ERROR:
        tipo = (record.exc_info or sys.exc_info())[0]
        erros_log.add(tipo.__name__ if tipo else "ERROR")


# Formato publicado pelo comando: [nao verificado]
# app/relatorios/management/commands/cartao_x_txt_divergentes.py:40-41,71-78.
# Chaves e pares numericos: app/relatorios/cartao_pela_celula.py:240-268.
NUMERO = r"-?(?:[0-9]+(?:\.[0-9]+)?(?:e[+-]?[0-9]+)?|inf|nan)"
CHAVE = (
    r"(?:total_extras_50|total_extras_100|total_extras_100_feriado|"
    r"total_noturnas|total_intra_indenizada|dias_falta|"
    r"total_extras|atraso_diurno)"
)
PAR = rf"'{CHAVE}': \({NUMERO}, {NUMERO}\)"
LINHA_COL = re.compile(
    r"  col([0-9]+) \{" + PAR + r"(?:, " + PAR + r")*\}"
)
LINHA_TOTAL = re.compile(r"cartao_x_txt_divergentes=([0-9]+|\?)")
LINHAS_GERAIS = (
    re.compile(
        r"competencia 01/2027: [0-9]+ colaborador\(es\) "
        r"elegiveis ao TXT, [0-9]+ divergente\(s\)"
    ),
    re.compile(
        r"dias em aberto \(furo sem decisao\): "
        r"[0-9]+ dia\(s\) em [0-9]+ colaborador\(es\)"
    ),
    re.compile(r"dias_em_aberto=[0-9]+"),
    re.compile(r"sem lavra da certificacao: sem competencia de referencia"),
)


def publicar_saida(texto):
    encontrados = []
    numeros = []

    for linha in texto.splitlines():
        col = LINHA_COL.fullmatch(linha)
        numero = LINHA_TOTAL.fullmatch(linha)

        if col:
            encontrados.append(int(col.group(1)))
        elif numero:
            numeros.append(numero.group(1))
        elif not any(p.fullmatch(linha) for p in LINHAS_GERAIS):
            erros.append("saida_do_comando_fora_do_formato")
            continue

        print(linha, file=fora, flush=True)

    if len(numeros) != 1:
        erros.append("numero_do_comando_ausente_ou_repetido")
        return None, encontrados

    if numeros[0] == "?":
        erros.append("comando_devolveu_?")
        return None, encontrados

    return int(numeros[0]), encontrados


def carimbo_local(valor):
    if valor is None:
        return "NULL"
    return timezone.localtime(valor, ZoneInfo("America/Sao_Paulo")).isoformat()


def classificar(cid):
    classe = "INDETERMINADO"
    carimbos = "? ? ?"

    try:
        # Savepoint para preservar a leitura das demais pessoas.
        with transaction.atomic():
            linhas = list(
                fechamentos.filter(colaborador_id=cid)
                .order_by("pk")
                .values_list("derivado_em", "previsto_em", "atualizado_em")[:2]
            )

            if not linhas:
                motivo = "fechamento_ausente"
            elif len(linhas) != 1:
                motivo = "fechamento_multiplo"
            else:
                carimbos = " ".join(carimbo_local(v) for v in linhas[0])

                # A classificacao consulta exclusivamente o juiz real.
                # app/ponto/services/fechamento.py:2111-2114.
                vencido = projecoes_vencidas_qs(
                    mes=MES, ano=ANO
                ).filter(colaborador_id=cid).exists()

                if vencido:
                    classe = "GRAVADO VENCIDO"
                    motivo = "presente_no_juiz"
                else:
                    classe = "CONTA DIFERENTE"
                    motivo = "ausente_do_juiz_e_divergente_no_comando"

    except Exception as exc:
        classe = "INDETERMINADO"
        motivo = type(exc).__name__

    derivado, previsto, atualizado = carimbos.split()

    print(
        f"col{cid} {classe} motivo={motivo} "
        f"derivado_em={derivado} previsto_em={previsto} "
        f"atualizado_em={atualizado}",
        file=fora,
        flush=True,
    )
    return cid, classe


etapa = "inicializacao"

with (
    redirect_stdout(io.StringIO()),
    redirect_stderr(io.StringIO()),
    patch.object(logging.Logger, "callHandlers", log_mudo),
):
    try:
        from django.conf import settings
        from django.core.management import call_command
        from django.db import connection, transaction
        from django.utils import timezone
        from ponto.models import FechamentoMensal
        from ponto.services.fechamento import projecoes_vencidas_qs

        etapa = "guarda_sombra"
        banco = settings.DATABASES["default"]

        if banco["HOST"] != "sombra_db" or banco["NAME"] != "sombra":
            raise RuntimeError

        if connection.in_atomic_block or not connection.get_autocommit():
            raise RuntimeError

        fechamentos = FechamentoMensal.objects.filter(mes=MES, ano=ANO)

        def foto():
            # Todas as colunas concretas, inclusive textos e carimbos,
            # mantidas em memoria e jamais publicadas. [nao verificado]
            return list(fechamentos.order_by("pk").values())

        with transaction.atomic():
            try:
                # Barreira adicional de leitura, como bin/sombra.sh:257.
                with connection.cursor() as cursor:
                    cursor.execute(
                        "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
                    )
                    cursor.execute("SELECT current_database(), current_schema()")

                    if cursor.fetchone() != ("sombra", "juliani"):
                        raise RuntimeError

                    cursor.execute("SHOW transaction_read_only")

                    if cursor.fetchone() != ("on",):
                        raise RuntimeError

                etapa = "foto_antes"
                antes = foto()

                etapa = "comando"
                buf = io.StringIO()
                comando_ok = True

                try:
                    call_command(
                        "cartao_x_txt_divergentes",
                        mes=MES,
                        ano=ANO,
                        ids=True,
                        stdout=buf,
                        stderr=io.StringIO(),
                    )
                except BaseException as exc:
                    erros.append(f"comando_excecao={type(exc).__name__}")
                    comando_ok = False

                total, ids = publicar_saida(buf.getvalue())

                etapa = "classificacao"
                if comando_ok and total is not None:
                    for cid in sorted(set(ids)):
                        respostas.append(classificar(cid))

            finally:
                etapa = "rollback"
                transaction.set_rollback(True)

        rollback_ok = True

    except BaseException as exc:
        erros.append(f"{etapa}_excecao={type(exc).__name__}")

    finally:
        if antes is not None:
            try:
                # Consulta nova, depois da saida do atomic e do rollback.
                depois = foto()
            except BaseException as exc:
                erros.append(f"foto_depois_excecao={type(exc).__name__}")

for tipo in sorted(erros_log):
    erros.append(f"logger_erro={tipo}")

iguais = antes is not None and depois is not None and antes == depois

print(
    f"FECHAMENTOS fonte=sombra competencia=01/2027 "
    f"antes={len(antes) if antes is not None else '?'} "
    f"depois={len(depois) if depois is not None else '?'} "
    f"iguais={'sim' if iguais else 'nao'} "
    f"rollback={'sim' if rollback_ok else 'nao'}",
    file=fora,
    flush=True,
)

if not iguais or not rollback_ok:
    erros.append("prova_de_leitura_falhou")

contagens = Counter(classe for _, classe in respostas)
vencidos = contagens["GRAVADO VENCIDO"]
diferentes = contagens["CONTA DIFERENTE"]
indeterminados = contagens["INDETERMINADO"]
soma = vencidos + diferentes + indeterminados

if len(ids) != len(set(ids)):
    erros.append("id_repetido_no_comando")

if Counter(cid for cid, _ in respostas) != Counter(ids):
    erros.append("respostas_por_pessoa_inconsistentes")

if total is None or len(ids) != total or soma != total:
    erros.append("contagem_inconsistente")

for erro in erros:
    print(f"ERRO {erro}", file=fora, flush=True)

verde = not erros [nao verificado]

print(
    f"CONTAGEM status={'verde' if verde else 'vermelho'} " [nao verificado]
    f"comando={total if total is not None else '?'} "
    f"gravado_vencido={vencidos} "
    f"conta_diferente={diferentes} "
    f"indeterminado={indeterminados} soma={soma}",
    file=fora,
    flush=True,
)

if verde: [nao verificado]
    print("FIM_OK", file=fora, flush=True)
else:
    raise SystemExit(1)
```

## 22/12 11:59 · sessao 7abd936e7737 · PORTA-MEDE-A-QUE-VAI-SAIR · verificador · origem=Code

RESUMO: verde | proximo: roteiro Codex e sonda na vez da sombra | onde: app/ponto/services/fechamento.py:2111

1. **Sim.** A V2 acrescenta INDETERMINADO e adia corretamente a atribuição de dono por dia. `app/docs/CORTES.md:1112`, `app/ponto/management/commands/e6_oraculo.py:54–57`.

2. **Sim.** O juiz seleciona fechamentos com `derivado_em` nulo. A ligação é `FechamentoMensal.colaborador_id = Colaborador.pk`. A restrição de unicidade permite zero ou um fechamento por pessoa e competência. `app/ponto/services/fechamento.py:2111–2114`, `app/ponto/models.py:410–414,490`.

3. **Sim.** Os argumentos selecionam janeiro de 2027 e imprimem cada ID divergente com as chaves e os valores mensais do cartão e do gravado. `app/relatorios/management/commands/cartao_x_txt_divergentes.py:20–76`, `app/relatorios/cartao_pela_celula.py:240–268`.

4. **Sim**, para cada pessoa devolvida pelo comando.

   - GRAVADO VENCIDO: carimbo nulo.
   - CONTA DIFERENTE: carimbo preenchido e divergência constatada.
   - INDETERMINADO: fechamento indisponível ou leitura inconclusiva, com motivo registrado.

   O carimbo preenchido, isoladamente, não prova frescor cronológico. `app/ponto/models.py:459–469`, `app/ponto/services/fechamento.py:2094–2114`.

5. **Leitura somente.** O recálculo usa `somente_leitura=True` e o juiz apenas filtra. A saída normal contém IDs, rubricas e valores. Há uma ressalva: o caminho de erro registra `colab.nome`, mascarado na sombra pelo mecanismo existente. A máscara efetiva dessa rodada está [nao verificado]. `app/ponto/services/fechamento.py:1371–1377,1567,2172–2174`, `app/relatorios/management/commands/cartao_x_txt_divergentes.py:73–78`, `bin/sombra_mascara.py:65–67`.

6. **Sem divergência de lei para esta leitura.** A lista deve voltar ao chat antes da atribuição de dono ou construção, conforme L-099 e FOLHA-ESTRATIFICA. `app/docs/LEIS.md:124`, `.claude/skills/estrutural/SKILL.md:14`, `CLAUDE.md:263–269`, `app/docs/CORTES.md:784`.

O anexo 3 confirma os oito divergentes na 01 e zero na 12, por competência (`x_3_medida_sombra.txt:11–16`, `app/docs/RELATO.md:1037`, `app/docs/BACKLOG.md:1788`). Identidades, classificação efetiva e declarações do ATALHO [nao verificado].

## 22/12 11:54 · sessao e4354f0b2687 · SELOS-LENTOS-CENSO-300 · censo · origem=Code

RESUMO: achado | proximo: paralelizar os casos e mutantes do pouso e sobrepor casos e controles do RC, com isolamento e medida | onde: bin/tests/test_suite_pouso_na_pista.sh:1010, bin/tests/test_rc_sem_colher.sh:1257

## 1. Ordem de custo

### Medição fornecida

| Selo | Duração medida | Excesso sobre 200 s | Fonte |
|---|---:|---:|---|
| `test_suite_pouso_na_pista.sh` | 239 s | 39 s | x_1_tempos.txt:2 |
| `test_rc_sem_colher.sh` | 207 s | 7 s | x_1_tempos.txt:4 |
| `test_rc_sem_colher.sh` | 207 s | 7 s | x_1_tempos.txt:5 |

Considerando o erro de até 4 s informado na sonda, convém buscar economias superiores a 43 s e 11 s, respectivamente. Tempo individual dos casos, carga da VM, resultado de cada execução e duração por fase estão [nao verificado]. O anexo 2 veio vazio.

### A. `test_suite_pouso_na_pista.sh`

**Inventário da execução normal:** 53 casos e 65 mutantes, contando as expansões dos laços. Os casos verdes antecedem os mutantes. (bin/tests/test_suite_pouso_na_pista.sh:879-888,1010-1218)

#### Casos em ordem de execução

Os nomes abaixo omitem o prefixo comum `caso_`, salvo `c_255_com_saida_contraditoria`. Cada chamada a `pouso` ou `roda` abre outro processo Bash de `suite.sh`, limpa os recibos anteriores e restaura a fixture. (bin/tests/test_suite_pouso_na_pista.sh:347-363)

| Ordem | Casos | Trabalho ou espera | Fonte |
|---|---|---|---|
| 1 | `rota` | Dois pousos certificados | bin/tests/test_suite_pouso_na_pista.sh:373-386 |
| 2–6 | `recibo_parcial`, `imagem_com_tab`, `recibo_antes_da_queda`, `recibo_sem_sucesso`, `recibo_mais_novo` | Coleta, releitura e preservação dos recibos. Até três esperas | bin/tests/test_suite_pouso_na_pista.sh:388-449 |
| 7–10 | `c_255_com_saida_contraditoria`, `perde_oom`, `releitura_rc71`, `releitura_sha` | Duas esperas, contradição ou julgamento do OOM | bin/tests/test_suite_pouso_na_pista.sh:450-512 |
| 11–13 | `releitura_identica`, `releitura_identica_2x`, `releitura_retorna` | Três esperas nas duas primeiras e duas na última | bin/tests/test_suite_pouso_na_pista.sh:518-532 |
| 14–17 | `releitura_duplicada`, `releitura_cr`, `releitura_vt`, `releitura_ff` | Duas leituras, recusa da contradição | bin/tests/test_suite_pouso_na_pista.sh:514-543 |
| 18–23 | `cabecalho_cr`, `cabecalho_vt`, `cabecalho_ff`, `cabecalho_legado`, `oom_contraditorio`, `parcial_255` | Duas esperas, validação das duplicidades e do transporte | bin/tests/test_suite_pouso_na_pista.sh:545-576 |
| 24–27 | `legado_cabecalho`, `legado_oom`, `legado_imagem_de_outro`, `legado_rc_contraditorio` | Julgamento do recibo legado, inclusive imagem ausente e rc contraditório | bin/tests/test_suite_pouso_na_pista.sh:578-605 |
| 28–31 | `estimativa_brancos`, `estimativa_duplicada`, `estimativa_inicio_repetido`, `estimativa_fim_repetido` | Consulta ao histórico simulado da fila | bin/tests/test_suite_pouso_na_pista.sh:607-630 |
| 32 | `certificacao` | Certificador real sobre provas da fixture | bin/tests/test_suite_pouso_na_pista.sh:632-641 |
| 33 | `fora` | Laço de oito modos de indisponibilidade | bin/tests/test_suite_pouso_na_pista.sh:678-695 |
| 34–35 | `vermelho`, `raiz_limpa` | Laços de dois e três modos | bin/tests/test_suite_pouso_na_pista.sh:697-719 |
| 36–38 | `sha_log`, `sha_vm`, `infra` | SHA divergente, troca de HEAD, duas execuções de infra | bin/tests/test_suite_pouso_na_pista.sh:721-741 |
| 39 | `limites` | Sete chamadas de `suite.sh`, incluindo recorte, `--seco`, `REGUA_DB`, flags extras e pre-opus | bin/tests/test_suite_pouso_na_pista.sh:851-876 |
| 40–45 | `recibo_misto`, `imagem_de_outro`, `verde_outro_job`, `vermelho_outro_job`, `ignorado_no_log`, `ignorado_na_trava` | Recibos, identidade do log e alteração física da árvore | bin/tests/test_suite_pouso_na_pista.sh:743-796 |
| 46–49 | `recorte_por_metodo`, `edicao_ao_montar`, `esparsa`, `ignorado_fora_pouso` | Rota VM simulada, montagem, checkout esparso e guarda de alteração | bin/tests/test_suite_pouso_na_pista.sh:812-849 |
| 50–53 | `sem_ok_verde`, `sem_ok_vermelho`, `oom_no_cabecalho`, `outra_raiz` | Veredito do certificador e cópia de `bin/` para outra raiz | bin/tests/test_suite_pouso_na_pista.sh:643-676,799-810 |

#### Mutantes em ordem de execução

Cada mutante restaura `suite.sh`, executa Python para substituir uma âncora única, verifica a sintaxe com `bash -n` e repete o caso indicado. A morte exige o diagnóstico específico esperado. (bin/tests/test_suite_pouso_na_pista.sh:890-898,1015-1032)

| Ordem | Mutantes e casos exercitados | Fonte |
|---|---|---|
| 1–8 | `inteira_na_vm` → rota; `coleta_para_no_primeiro_bloco` → recibo parcial; `imagem_so_sem_recuo` e `/legado` → TAB e OOM legado; `sobrescreve_recibo_com_leitura_vazia`; `guarda_recibo_sem_sucesso`; `ignora_recibo_novo`; `contradicao_medida_no_bloco_isolado` | bin/tests/test_suite_pouso_na_pista.sh:1034-1055 |
| 9–11 | `preserva_guardado_ao_perder_oom`, `/rc71`, `ignora_sha_da_releitura` | bin/tests/test_suite_pouso_na_pista.sh:1066-1071 |
| 12–17 | Para CR, VT, FF, nesta ordem, `separa_so_espaco_tab` e `cabecalho_awk_campo_1` | bin/tests/test_suite_pouso_na_pista.sh:1072-1078 |
| 18–23 | `legado_ignora_cabecalho_duplicado`, `legado_le_resposta_inteira`, `legado_ignora_contradicao`, `aceita_primeiro_campo_contraditorio`, `coletor_exige_oom`, `/duplicado` | bin/tests/test_suite_pouso_na_pista.sh:1079-1090 |
| 24–29 | `255_aceita_bytes_novos`, `legado_so_espaco/cabecalho`, `/oom`, `estimativa_so_espaco`, `estimativa_awk_campo_1`, `historico_duplicado_vira_infra` | bin/tests/test_suite_pouso_na_pista.sh:1091-1103 |
| 30–33 | Para inicio, fim, `estimativa_aceita_campo_repetido` e `historico_data_vira_infra` | bin/tests/test_suite_pouso_na_pista.sh:1104-1109 |
| 34–40 | `rejeita_releitura_identica`, `grava_erc_normalizado`, `origem_sobrescrita_a_cada_leitura`, `reaproveita_pelo_rc_do_ssh`, `compara_pelo_rc_do_ssh`, `ignora_leitura_ssh_nao_zero`, `ignora_blocos_duplicados` | bin/tests/test_suite_pouso_na_pista.sh:1110-1129 |
| 41–44 | `sem_juiz`, `corta_saida_do_juiz`, `recibo_reconstruido`, `rota_vm_nao_segue` | bin/tests/test_suite_pouso_na_pista.sh:1130-1140 |
| 45–52 | `pouso_volta_a_vm`, `pouso_infra_apos_infra_na_vm/edicao`, `pouso_volta_a_vm/esparsa`, `/regua_db`, `sem_guarda_raiz`, `repete_teste_vermelho`, `aceita_suja`, `inclui_recorte` | bin/tests/test_suite_pouso_na_pista.sh:1143-1163 |
| 53 | `sha_do_log_ignorado`, mutação do próprio certificador | bin/tests/test_suite_pouso_na_pista.sh:1164-1165 |
| 54–56 | `recibo_sem_isolamento` para recibo misto, imagem de outro e verde de outro job | bin/tests/test_suite_pouso_na_pista.sh:1167-1175 |
| 57–61 | `log_sem_identidade/vermelho_outro_job`, `seco_rc7`, `ignora_extra_so_no_pouso`, `metodo_cobre_inteira`, `ignorado_com_aspas_fora_pouso` | bin/tests/test_suite_pouso_na_pista.sh:1176-1188 |
| 62–65 | `ok_antes_do_juiz/verde`, `/vermelho`, `oom_antes_do_juiz`, `job_antes_do_juiz` | bin/tests/test_suite_pouso_na_pista.sh:1197-1216 |

Os modos históricos `--red-base` são caminhos adicionais de prova contra versões anteriores. A execução normal da bateria chega ao inventário acima sem esses argumentos. (bin/tests/test_suite_pouso_na_pista.sh:900-1010, bin/suite_impacto_host.sh:46-47)

#### Ordem estimada de custo do pouso [nao verificado]

1. **Releituras de recibo.** O código real executa `/usr/bin/sleep 3` entre tentativas, com três tentativas no máximo. Duas leituras custam uma pausa de 3 s e três leituras custam duas pausas, totalizando 6 s. (bin/suite.sh:688-733)
2. **Só nos casos verdes**, três cenários com três esperas e dezesseis com duas esperas representam pelo menos 66 s de pausas programadas, pelos caminhos esperados nas asserções. Os mutantes repetem muitos desses cenários, inclusive os de três tentativas. A soma efetiva da fase de mutantes está [nao verificado]. (bin/tests/test_suite_pouso_na_pista.sh:388-576,1034-1129)
3. **Casos de vários disparos.** `fora`, `limites`, `vermelho`, `raiz_limpa`, `rota` e `infra` multiplicam a inicialização de Bash, os comandos externos e as verificações da árvore. (bin/tests/test_suite_pouso_na_pista.sh:373-386,678-741,851-876)
4. **VM simulada.** O executor real abre um filho, espera o arquivo de rc e dorme em intervalos de 0,5 s. Há ainda pausa de 0,1 s no tratamento de sinal. (bin/suite.sh:909-923)
5. **Timeouts e cópias.** Há tetos de Git, sondagem e pedido SSH de 20, 30 ou 60 s. Os executáveis são dublês locais. A árvore de aplicação tem dois pequenos arquivos de teste, e `arvore_do_push.sh` simulado copia essa árvore. O custo efetivo dessas operações está [nao verificado]. (bin/suite.sh:429,501-523,559-568, bin/tests/test_suite_pouso_na_pista.sh:19-35,83-345)

### B. `test_rc_sem_colher.sh`

**Inventário:** 156 casos na raiz original, os mesmos 156 controles em cópia sem mutação e 185 mutantes. Total de 497 chamadas de caso previstas. São 154 mutantes de `rc_sem_colher.py`, 23 de `hook_stop_fila1.py` e oito de `disjuntor.py`. (bin/tests/test_rc_sem_colher.sh:1257-1490)

#### Casos em ordem de execução

Prefixo `caso_` omitido. Nas listas seguintes, `ociosa_`, `raias_`, `proxima_` e `aval_` repetidos entre parênteses representam o prefixo de cada caso. A segunda passagem, dos controles, repete exatamente esta ordem. (bin/tests/test_rc_sem_colher.sh:1257-1274)

| Ordem | Casos | Trabalho ou espera | Fonte |
|---|---|---|---|
| 1–9 | `orfao`, `colhido`, `marca`, `refeita`, `prosa`, `velho`, `min_idade`, `ilegivel`, `vazio` | Recriam árvore, inicializam Git e executam juiz | bin/tests/test_rc_sem_colher.sh:103-127,872-895 |
| 10–13 | `espera`, `rename`, `quebrado`, `forma` | Espera real com teto 4 s, filho que publica após 1 s, falha do juiz e validação da forma | bin/tests/test_rc_sem_colher.sh:896-931 |
| 14–21 | `proxima`, `proxima_lancada`, `proxima_recente`, `proxima_encerrada`, `proxima_vazia`, `proxima_meia_noite`, `proxima_fracao`, `proxima_espera` | Árvores novas, relógio simulado ou prova de saída antes do laço | bin/tests/test_rc_sem_colher.sh:130-183 |
| 22–34 | `um_estado_troca`, `um_estado_ilegivel`, `um_relogio`, `misto`, `prazo_fim_do_minuto`, `leitura_removido`, `leitura_trocado`, `dia_da_marca`, `dia_da_marca_ontem`, `resumo`, `resumo_vazio`, `vencido_ilegivel`, `troca_stat_open` | Python, Git e relógio fixo; prazo e resumo executam três cenários cada | bin/tests/test_rc_sem_colher.sh:185-357 |
| 35–46 | `dst_dois_dias`, `dst_dois_dias_lista`, `dst_repetida`, `dst_repetida_1a`, `dst_repetida_2a`, `marca_so_real`, `caracas_cedo`, `caracas_tarde`, `moncton`, `moncton_cedo`, `perdedor_ilegivel`, `perdedor_ilegivel_antes` | Instantes absolutos e TZ por processo, sem espera de calendário real | bin/tests/test_rc_sem_colher.sh:358-390,401-407 |
| 47–48 | `vinculo_lease_acorda`, `sp_dia_mais_2` | `flock` com filho dormindo 3 s e `wait`; cenário de horário de verão | bin/tests/test_rc_sem_colher.sh:384,391-399 |
| 49–68 | `ociosa`, `ociosa_(parei, parei_bang, parei_censo, parei_censo_vivo, parei_fundo, parei_outra, parei_respondida, lease_troca, parei_censo_janela2, parei_censo_crase, parei_censo_crase_colada, parei_sep, lease, lease_residual, lease_outra, meta_ocupada, sem_pasta, velha, sem_linha)` | Git, Python, travas reais de fixture e wrappers vivos com pausa de 0,3 s | bin/tests/test_rc_sem_colher.sh:412-481,614-635,680-711 |
| 69–81 | `raias_(ausente, velhas, torta, suja, depois, ausente_rc, torta_rc, velhas_rc, resumo_defeito, sem_carimbo, carimbo_velho, reafirmada, carimbo_antes)` | Commits, alterações da árvore e comparação com HEAD | bin/tests/test_rc_sem_colher.sh:428-465,727-754,854-857 |
| 82–90 | `ociosa_(esperando, esperando_morto, esperando_outra, esperando_arquivo, esperando_outro_relato, parei_b3, parei_b3_colado, espera)`, `bytecode` | Produtores reais, prova de PID, pausas de 0,3 s, saída antes do laço e importação sem bytecode | bin/tests/test_rc_sem_colher.sh:484-490,755-759,853-871 |
| 91–112 | `ociosa_(esperando_arquivo_andou, esperando_arquivo_parado, esperando_so_arquivo, esperando_so_arquivo_outra, esperando_toctou)`, `raias_(carimbo_espaco, ponteiro_suja, ponteiro_ausente, ponteiro_parado)`, `ociosa_(esperando_divergente, esperando_so_arquivo_ponto, esperando_so_arquivo_dois, esperando_sem_pid, esperando_sem_pid_outra)`, `raias_ponteiro_parado_no_head`, `ociosa_(esperando_so_arquivo_link, esperando_so_arquivo_troca, esperando_so_arquivo_ausente, esperando_alias, esperando_so_arquivo_ponto_cala, esperando_so_arquivo_relativo)`, `raias_ponteiro_parado_na_arvore` | Processos vivos, symlinks, memória do Stop, Git e ganchos de troca de estado | bin/tests/test_rc_sem_colher.sh:484-490,518-574,641-675,760-784,851 |
| 113–116 | `prova_stop_caminho_ausente`, `pid_interprete_sem_script`, `pid_reciclado_cwd`, `pid_reciclado_controle` | Prova de arquivo e três provas de processo com pausas de 0,3 s | bin/tests/test_rc_sem_colher.sh:785-850 |
| 117–124 | `encadeado`, `trava_satisfeita`, `espera_encadeado`, `espera_pendente`, `espera_pendente_vence`, `espera_rc1`, `dois_rc`, `quebrado_laco` | Trilhas de ACORDA, dois casos que aguardam todo o teto de 4 s, filhos com pausa de 1 s e juiz que quebra no laço | bin/tests/test_rc_sem_colher.sh:936-973,1040-1119 |
| 125–137 | `ociosa_(pousada, pousada_antes, revertida, re_pouso, pouso_de_outra, proxima_encerrada, proxima_armada, proxima_encerrada_antes, job_abs, job_rel, job_rel_outro_cwd, job_wt, job_prefixo)` | Histórico Git, PROXIMO e cinco produtores filhos | bin/tests/test_rc_sem_colher.sh:463-475,492-501,712-726 |
| 138–142 | `classes_nenhuma_real`, `classes_uma_real`, `fim_colher`, `fim_proxima`, `fim_parada` | Duas fixtures com job e lease, pausa de 0,4 s, commits históricos | bin/tests/test_rc_sem_colher.sh:979-1038 |
| 143–145 | `colhe_proximo`, `colhe_lanca`, `colhe_guardas` | Árvores e trilha de colheita | bin/tests/test_rc_sem_colher.sh:1124-1153 |
| 146–156 | `aval_(hook9g, raiz, marca, confere, velho, min_idade, nao_cala_parada, movido, hospedeira, hhmm_outro, obra_intacta)` | Árvores de recibos, marcas e chamadas do juiz | bin/tests/test_rc_sem_colher.sh:1171-1255 |

#### Mutantes em ordem de execução

Todos passam por `_mutante`, que remove e recompõe `M`, copia os módulos, aplica a substituição e executa seu caso correspondente. O retorno diferente de zero do caso conta como morte. (bin/tests/test_rc_sem_colher.sh:1261-1273)

| Ordem no arquivo | Mutantes, na ordem declarada |
|---|---|
| bin/tests/test_rc_sem_colher.sh:1275-1288 | `espera-so-newer`, `espera-so-newer-forma`, `espera-mtime`, `espera-rc-do-find`, `marca-sem-hora`, `marca-sem-linha`, `marca-no-meio`, `marca-desligada`, `sem-criterio-vercodex`, `sem-24h`, `sem-min-idade`, `walk-engole`, `rc-sempre-zero`, `rc-sempre-achou` |
| bin/tests/test_rc_sem_colher.sh:1289-1318 | `proxima-desligada`, `proxima-ignora-etapa`, `proxima-sem-15min`, `prazo-do-inicio-do-minuto`, `dois-walks`, `dois-walks-ilegivel`, `dois-relogios`, `proxima-desligada-espera`, `proxima-vazia-espera`, `proxima-ignora-superado`, `proxima-sem-virada`, `proxima-piso-fracao`, `le-tarde-removido`, `le-tarde-trocado`, `marca-mais-recente`, `marca-mais-recente-caracas`, `marca-mais-recente-dia`, `marca-sem-teto`, `resumo-trocado`, `resumo-soma`, `resumo-sem-min-idade`, `marca-sem-dia-mais-2` |
| bin/tests/test_rc_sem_colher.sh:1319-1341 | `ociosa-limiar-estrito`, `ociosa-limiar-folgado`, `a-ociosa-sem-pasta-lista`, `a-ociosa-velha-lista`, `a-ociosa-sem-linha-lista`, `ociosa-parei-ignorado`, `ociosa-censo-ignorado`, `ociosa-parei-sem-bang-cala`, `ociosa-parei-do-corpo`, `ociosa-censo-sem-prova`, `ociosa-parei-janela-inteira`, `ociosa-parei-respondida-cala`, `ociosa-parei-linha-toda`, `ociosa-parei-sep-com-espaco`, `ociosa-parei-b3-fronteira`, `ociosa-sem-lease`, `ociosa-lease-sem-flock`, `ociosa-lease-qualquer-obra`, `ociosa-meta-ignorada`, `ociosa-json-antes-da-meta` |
| bin/tests/test_rc_sem_colher.sh:1342-1357 | `ociosa-raia-inteira`, `ociosa-pousada-conta`, `ociosa-sem-linha-esconde`, `ociosa-fora-do-rc`, `ociosa-relogio-proprio`, `ociosa-resumo-zero`, `raias-ausente-cala`, `raias-sem-frescor`, `raias-arvore-ignorada`, `raias-carimbo-ignorado`, `raias-carimbo-invertido`, `raias-sem-carimbo-aceito`, `raias-derruba-listas`, `raias-derruba-listas-velhas`, `raias-rc-do-achado`, `raias-resumo-inventa` |
| bin/tests/test_rc_sem_colher.sh:1358-1385 | `ociosa-esperando-ignorado`, `ociosa-esperando-qualquer-obra`, `ociosa-esperando-arquivo-qualquer-obra`, `ociosa-vinculo-so-produtor`, `ociosa-vinculo-literal`, `ociosa-vinculo-literal-ponto`, `ociosa-vinculo-qualquer-um`, `ociosa-vinculo-qualquer-um-dois`, `ociosa-vinculo-produtor-sem-pid`, `prova-chave-literal`, `prova-nao-estrita`, `prova-nao-estrita-stop`, `prova-segunda-resolucao`, `prova-relativo-ao-cwd`, `pid-identidade-declarada`, `pid-falso-vira-prova`, `pid-cwd-fora-da-janela`, `pid-identidade-perdida`, `ociosa-esperando-grava-memoria`, `ociosa-esperando-rele-relato`, `hook-consulta-grava`, `hook-consulta-trava`, `hook-consulta-ignora-memoria`, `hook-parado-andou` |
| bin/tests/test_rc_sem_colher.sh:1386-1412 | `raias-carimbo-so-palavra`, `raias-ponteiro-veredito-ignorado`, `raias-ponteiro-denylist`, `raias-ponteiro-so-head`, `raias-ponteiro-so-arvore`, `raias-ponteiro-da-arvore`, `raias-defeito-antes-das-listas`, `raias-cala-proxima`, `ociosa-esperando-sem-prova`, `ociosa-esperando-outro-relato`, `raias-torta-aceita`, `bytecode-grava`, `bytecode-sai-antes`, `abre-vencido`, `mtime-do-stat`, `marca-sem-dia-anterior`, `marca-por-mktime`, `marca-sem-piso`, `marca-piso-sem-minuto`, `marca-sem-conferir-hora`, `abre-so-candidato`, `relogio-de-parede`, `filtra-obra-com-lease`, `resumo-mudo-no-zero` |
| bin/tests/test_rc_sem_colher.sh:1413-1434 | `encadeado-desligado`, `encadeado-desligado-espera`, `encadeado-sem-zero`, `encadeado-sem-zero-espera`, `encadeado-sem-hora`, `encadeado-linha-parcial`, `parada-repete-colher`, `parada-sem-arquivo`, `parada-sem-encadeado`, `parada-sem-pendente`, `parada-caminho-desligado`, `pouso-desligado`, `pouso-sem-juiz`, `pouso-so-1o-id`, `parada-fora-do-rc`, `parada-fora-do-resumo` |
| bin/tests/test_rc_sem_colher.sh:1436-1446 | `espera-acorda-no-find`, `espera-acorda-no-find-pendente`, `espera-sem-recuo`, `espera-laco-engole-erro`, `a-lancar-desligado`, `pendente-sem-teto`, `escolhe-o-mais-novo`, `outro-conta-cadeia` |
| bin/tests/test_rc_sem_colher.sh:1448-1466 | `b-fim-desligado`, `b-fim-desligado-ociosa`, `b-fim-desligado-proxima`, `b-fim-sem-instante`, `b-fim-sem-instante-colher`, `b-fim-sem-instante-parada`, `b-fim-sem-instante-encerrada`, `b-revert-nao-reabre`, `b-revert-nao-reabre-colher`, `b-sem-re-pouso`, `b-proxima-ignorada`, `b-proxima-ignorada-classes`, `b-proxima-qualquer-estado`, `b-git-ignorado`, `b-colher-sem-fim`, `b-proxima-sem-fim`, `b-parada-sem-fim`, `b-parada-sem-fim-pouso`, `b-ociosa-sem-fim` |
| bin/tests/test_rc_sem_colher.sh:1467-1475 | `c-jobs-desligado`, `c-jobs-desligado-ociosa`, `c-relativo-ignorado`, `c-qualquer-raiz`, `c-qualquer-cwd`, `c-parada-sem-job`, `c-parada-sem-lease`, `c-ociosa-sem-job`, `d-pasta-de-aval-e-obra` |
| bin/tests/test_rc_sem_colher.sh:1477-1490 | `av-sem-avais`, `av-sem-v`, `av-sem-raiz`, `av-marca-ignorada`, `av-chave-caminho`, `av-sem-hospedeira`, `av-chave-so-id`, `av-hospedeira-conta-obra`, `av-hospedeira-colhe-obra`, `av-qualquer-rc`, `av-sem-janela`, `av-sem-min-idade`, `av-cala-parada` |

#### Ordem estimada de custo do RC

1. **Espera de relógio real.** `_forma` reduz o timeout de 300 para 4 s e a pausa de 5 para 1 s. `espera`, `espera_encadeado` e `espera_pendente` consomem aproximadamente 12 s em cada passagem íntegra. Somando caso e controle, são aproximadamente 24 s, antes dos mutantes. (bin/tests/test_rc_sem_colher.sh:896-908,1053-1066)
2. **Lease de 3 s.** `vinculo_lease_acorda` espera o término do detentor do flock, mesmo depois de o juiz responder. O caso, seu controle e dois mutantes o chamam, representando aproximadamente 12 s programados. (bin/tests/test_rc_sem_colher.sh:391-399,1278,1411)
3. **Preparação repetida.** São 341 reconstru

[truncado em 20000 de 31164 caracteres]

## 22/12 11:49 · sessao e1c49743aae5 · PORTA-MEDE-A-QUE-VAI-SAIR · verificador · origem=Code

RESUMO: vermelho | proximo: voltar ao chat para corrigir os itens (2) e (3) | onde: app/ponto/services/fechamento.py:2083

**1. Referências.** RELATO.md:1029, CORTES.md:1030, porta_export.py:693 e LEIS.md:124 conferem. O anexo 2, linhas 11–16, confirma 8 na 01 e 0 na 12, por competência. A referência ao O292 está deslocada para BACKLOG.md:1788. O arquivo original da medida e as declarações do ATALHO estão [nao verificado].

**2. `--ids`.** Existe e imprime `colID {rubrica: (cartão, TXT)}`. São chaves internas e valores mensais arredondados, calculados sobre o fechamento gravado. Faltam os códigos numéricos das rubricas caso sejam exigidos, e a leitura do TXT efetivamente emitido. Usar `--mes 1 --ano 2027` explicitamente. (app/relatorios/management/commands/cartao_x_txt_divergentes.py:20–43,73–76; app/relatorios/cartao_pela_celula.py:240–269).

**3. Frescor.** `FechamentoMensal.derivado_em` carimba a derivação inteira, `atualizado_em` o último toque e `previsto_em` somente o previsto (app/ponto/models.py:458–484). Os fatos relevantes incluem:

- Batida, sincronização, aprovação e retratação (app/ponto/models.py:28,72–84).
- Ausência, justificativa e decisão de HE (app/ponto/models.py:169–185,825–829,1368–1387).
- Disputa e validação (app/chamados/models.py:3051–3052,4854).
- Vínculo, escala, folga e célula (app/colaboradores/models.py:568–584; app/escala/models.py:1705–1756,1860–1903).

Já existe `projecoes_vencidas_qs`, que responde pelo carimbo `derivado_em` nulo. A prova cronológica do último fato exige investigação adicional, inclusive porque uma invalidação pode atualizar `atualizado_em` (app/ponto/services/fechamento.py:2069,2083–2114).

**4. Dono.** O juiz recebe insumos de um **dia-colaborador divergente**. O comando aceita competência aberta, porém compara minutos diários do espelho com o oráculo de batidas. A divergência mensal de rubricas precisa primeiro ser localizada por dia (app/ponto/management/commands/e6_oraculo.py:54–56,294–348,349–390).

**5. Terceira resposta possível.** INDETERMINADO. Um carimbo nulo pode significar projeção nunca derivada, invalidada ou restaurada. Também pode haver mudança de regra ou vencimento de prazo sem nova batida (app/ponto/services/fechamento.py:2094–2096; app/escala/models.py:2015–2017). Quantos dos oito estão nessa situação: [nao verificado].

**6. Volta ao chat.** Corrigir a classificação obrigatoriamente binária e a atribuição mensal de dono. A L-099 permanece aplicável aos dias com divergência demonstrada. O antecedente FOLHA-ESTRATIFICA também é pertinente (app/docs/LEIS.md:124; app/docs/CORTES.md:783; .claude/skills/estrutural/SKILL.md:14; CLAUDE.md:29–32).

## 22/12 11:41 · sessao 39df3dbee04e · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: LACO para fechar a validade da prova reutilizada | onde: bin/tests/test_censo_antes_da_vaga.sh:167

## 1. Chave da prova por entrada

**B1 — BLOQUEIA. A chave permite dispensar mutantes cuja execução teria falhado.**

A chave compara 17 arquivos:

- 11 arquivos de `bin/`, incluindo os imports tardios.
- Cinco arquivos de `app/core/`.
- O próprio selo.

Compara os bytes com os blobs do commit certificado, exige arquivos regulares e procura módulos concorrentes em cinco diretórios. `bin/tests/test_censo_antes_da_vaga.sh:133-219`

**Contraprova pela permissão.** Retirar a permissão de escrita de `hook_stop_fila1.py`, preservando leitura e conteúdo, satisfaz a comparação. Entretanto, o executor copia os arquivos preservando permissões e a mão precisa abrir o arquivo para escrita ao aplicar o mutante `faixa-some`. A dispensa pula justamente essa operação. Para um usuário comum, a execução integral pode cair enquanto a prova permanece elegível. Contraprova estática, execução [nao verificado]. `bin/tests/test_censo_antes_da_vaga.sh:204-219`, `:1125-1155`, `:3041-3066`, `:3152`

Também ficam fora da comparação as versões das ferramentas, a biblioteca padrão instalada, o `PATH` e as demais variáveis de ambiente além das quatro expressamente verificadas. O selo efetivamente executa Python, Git e ferramentas do sistema. `bin/tests/test_censo_antes_da_vaga.sh:145-150`, `:167-219`, `:1322`, `:1394-1398`

A busca ampla por `confere.rc` continua sendo executada, assim como as famílias de origem e controle. Existe proteção contra mudanças nessa entrada indireta. `bin/tests/test_censo_antes_da_vaga.sh:115-120`, `:945-946`, `:2276-2280`, `:3029-3052`

**Produtor e consumidor do defeito:** `entradas_iguais()` autoriza o SHA e `_mutante()` o consome antes de tentar a mutação. `bin/tests/test_censo_antes_da_vaga.sh:336-347`, `:3055-3065`

## 2. Origem e autoridade da prova

| Recibo | Produtor identificado |
|---|---|
| Resumo integral do censo | `bin/tests/test_censo_antes_da_vaga.sh:396-399` |
| Fecho verde da bateria | `bin/suite_impacto_host.sh:83-84` |
| Certificação Django | `bin/pista_certifica.sh:113-115` |
| Publicação da colheita no RELATO | `bin/colher_rc.py:155-167` |
| `r.rc` dos lançadores de host, inteira e pouso | [nao verificado] | [nao verificado]

O pai consulta os recibos, decide o SHA, publica-o na fila temporária e os quatro lotes o recebem. `bin/tests/test_censo_antes_da_vaga.sh:930-954`

**B2 — BLOQUEIA. O leitor aceita recibos editados ou desvinculados da execução que os produziu.**

Há três defeitos na validação:

- `rc_verde()` verifica somente o primeiro token. O SHA eventualmente presente no `r.rc` de host ou inteira fica sem conferência contra o SHA do log. `bin/tests/test_censo_antes_da_vaga.sh:222-249`
- `recibos()` aceita qualquer `.log` ou `.out` das etapas com prefixos `host`, `inteira` ou `pouso`. O certificado pode reunir as duas provas de etapas diferentes sem estabelecer o vínculo com a execução colhida. `bin/tests/test_censo_antes_da_vaga.sh:238-249`, `:323-333`
- A expressão que reconhece `CERTIFICA` aceita quaisquer três contagens decimais. O produtor verdadeiro exige a relação entre encontrados, podados e executados. `bin/tests/test_censo_antes_da_vaga.sh:327-331`, `bin/pista_certifica.sh:106-115`

**Contraprova já presente no instrumento:** a fixture escreve diretamente os recibos verdes, sem executar a bateria ou o certificador, e espera obter a dispensa. Isso demonstra que a coerência textual basta para o leitor. A edição efetiva de recibos reais está [nao verificado]. `bin/tests/test_censo_antes_da_vaga.sh:488-505`, `:507-562`, `:748`

Há ainda uma segunda interpretação da colheita. O produtor existente confere caminho, mtime e marca pelo juiz de colheita. O porteiro introduz sua própria expressão regular e ignora o mtime da marca. `bin/colher_rc.py:94-113`, `bin/rc_sem_colher.py:162`, `:190-198`, `bin/tests/test_censo_antes_da_vaga.sh:285-311`

As demais recusas funcionam assim:

| Situação | Resultado pela leitura |
|---|---|
| Prova antiga com entradas iguais | Aceita, conforme o aval. `:315-344` |
| Primeiro token do recibo vermelho | Recusa. `:222-226` |
| Ausência de uma das duas provas | Recusa. `:323-334` |
| Commit de pouso fora da main | Recusa. `:315-319` | [nao verificado]
| Árvores certificada e pousada divergentes fora de `app/docs` | Recusa. `:230-235`, `:261-263` |
| Erro de leitura ou Git | Volta integral. `:336-347`, `:948-954` |

Referências da tabela em `bin/tests/test_censo_antes_da_vaga.sh`.

**F1 — FILA.** Um commit histórico podado pode interromper a busca de um certificado aproveitável. O formato estrito do recibo de pouso também pode perder certificados legítimos. Ambos provocam execução integral. O formato concreto de `pouso_dl` mencionado em x₂ está [nao verificado]. `bin/tests/test_censo_antes_da_vaga.sh:295-347`, `x_2_laudo_p4.md:7`

## 3. Primeira volta e testemunhas RED

Os 168 executados e zero por prova de x₅ são compatíveis com a primeira volta. O porteiro exige que a versão do selo já esteja no histórico da main. A causa exata da ausência de dispensa em x₅ está [nao verificado]. `bin/tests/test_censo_antes_da_vaga.sh:280-284`, `x_5_volta_p2.txt:8`

Existe testemunha pela cadeia real de guarda, pai, lotes, `_vez`, `_mutante` e julgamento, com corpos leves de família e mão:

- Com `--volta-intermediaria`, exige 16 passagens e 168 dispensados.
- Sem argumento, exige 168 mutações e zero dispensados. `bin/tests/test_censo_antes_da_vaga.sh:865-902`

**F2 — FILA.** A cadeia completa ainda merece o RED intermediário com um byte alterado e, separadamente, comparação indisponível. Essas recusas são testadas diretamente em `decidir()`, enquanto a testemunha da cadeia integral usa ausência do argumento de ocasião. O encadeamento está implementado. `bin/tests/test_censo_antes_da_vaga.sh:728-755`, `:889-902`, `:948-954`

## 4. Contrato dos chamadores e cura do LAÇO

A regressão B2 de x₃ está fechada. O resumo fica retido até o último selo verde. Um selo posterior vermelho conserva o diagnóstico inicial que `_roda_host()` classifica como rc 1. `bin/suite_impacto_host.sh:54-84`, `bin/volta_intermediaria.sh:18-28`

O teste pela porta real exige precisamente rc 1, diagnóstico vermelho no início e ausência do resumo verde. `bin/tests/test_suite_impacto.py:743-761`

| Chamador | Contrato |
|---|---|
| `suite_impacto.py` | Passa a ocasião positiva e propaga rc. `bin/suite_impacto.py:301-306` |
| `volta_intermediaria.sh` | Preserva classificação dos retornos e contagem de labels. `bin/volta_intermediaria.sh:18-33`, `:87-106` |
| Pre-opus e pouso | Chamam a bateria sem a ocasião de dispensa. `bin/volta_intermediaria.sh:75-85`, `bin/suite.sh:266-269` |
| Régua | Executa cada selo sem argumento. `bin/regua.sh:138-145` |
| Pre-push | Mantém seus próprios portões e suite do commit. `bin/pre-push.sh:13-40`, `:184-200` |

A saída verde ganha o resumo do censo previsto no aval. O fecho `SELOS HOST: N verde(s)` permanece. `bin/suite_impacto_host.sh:83-84`, `x_4_aval.txt:2`

## 5. Inventário e teto

| Medida | Resultado |
|---|---:|
| Selos verdes em x₅ | 143 |
| Mutantes históricos executados | 168 |
| Origens | 8 |
| Controles | 8 |
| Teto do censo | 420 s |

`x_5_volta_p2.txt:8-9`, `bin/tests/test_censo_antes_da_vaga.sh:34`, `bin/suite_impacto_host.sh:27-28`

A leitura da lista confirma 168 declarações históricas. Entraram adicionalmente 29 mutantes do porteiro, executados em toda bateria do censo. Esses têm julgamento próprio e ficam fora do contador dos 168. `bin/tests/test_censo_antes_da_vaga.sh:760-862`, `:912`, `:947`, `:3075-3382`

O x₅ comprova uma passagem integral verde dentro do teto aplicado pelo runner. Tempo individual do selo, carga comparável e economia efetiva após o pouso estão [nao verificado]. [nao verificado]

## 6. Classes de reprovação

| Classe | Juízo |
|---|---|
| Segundo juiz | **BLOQUEIA — B2.** Leitura paralela da colheita. `bin/colher_rc.py:94-113`, `bin/tests/test_censo_antes_da_vaga.sh:285-311` |
| Segundo escritor | A tomada por `mkdir` continua exclusiva por unidade. `bin/tests/test_censo_antes_da_vaga.sh:1025-1027` |
| Selo sem mordida | Os mutantes novos exigem falha da testemunha. `bin/tests/test_censo_antes_da_vaga.sh:709-719` |
| Ordem de trava | A prova lê recibos sem a proteção de consistência empregada pela colheita. Incluído em B2. `bin/colher_rc.py:155-167`, `bin/tests/test_censo_antes_da_vaga.sh:238-249` |
| Instrumento sem leitor | O resumo integral tem consumidor em `host_integral()`. `bin/tests/test_censo_antes_da_vaga.sh:252-267` |
| Rc novo sem leitor | Pai mantém rc 0/2 e lotes rc 3. `bin/tests/test_censo_antes_da_vaga.sh:954-974` |
| Fallback | Execução integral autorizada pelo aval quando falta prova. `x_4_aval.txt:3`, `bin/tests/test_censo_antes_da_vaga.sh:948-954` |

**Veredito:** x₅ demonstra a execução integral verde. Os dois bloqueios afetam precisamente a dispensa futura, cuja validade ainda precisa ser fechada. `x_5_volta_p2.txt:8-10`, `bin/tests/test_censo_antes_da_vaga.sh:336-347`

Laudo em leitura estática, sem alterações. Comparação independente dos objetos Git da base e do hash informado [nao verificado].

## 22/12 11:41 · sessao 23fce7d68834 · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e opus | onde: bin/tests/test_juiz_novo_tem_corte.sh:86

- **Cura:** `rmdir "${_tmp:?}"` — única linha alterada.
- **RED → verde:** x_1 passou de 1 para 0 (`bin/tests/test_rm_com_guarda.sh:67`).
- **Mutante:** retirar `:?` reproduz o RED medido antes da cura.
- **Juiz novo:** OK, 90 autoridades (`bin/tests/test_juiz_novo_tem_corte.sh:117`).

Selo integral `test_rm_com_guarda.sh` [nao verificado], pois o trecho 176–184 acessa a árvore viva.

LEI-AKITA: origem=bin/tests/test_juiz_novo_tem_corte.sh:86, testemunha=bin/tests/test_rm_com_guarda.sh:65, RED=x_1, quem-mais-le=bin/tests/test_rm_com_guarda.sh:65, juizes novos=0, padrao=n/a (instrumento).

## 22/12 11:39 · sessao 07a6468526e8 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: verde | proximo: concluir p5 e refazer a volta da P3 | onde: app/docs/RELATO.md:1004

1. **Referências conferem.** O aval corresponde a `PROMPTS.md:4186`. O FOCO consta em `PROMPTS.md:4180`, a volta_p3 em `RELATO.md:1878` e o cumprimento da parada em `RELATO.md:1881`. Texto literal do chat e ausência de processos após cinco minutos [nao verificado].

2. O aval manda parar exclusivamente o laço e os processos da `wt-piramide-jp4`. A suspensão era temporária, originalmente até o PODE-EMITIR da comp 11. Trabalho posterior na obra é permitido (`PROMPTS.md:4180,4186`).

3. **Construtor p5 permitido.** As condições vigentes foram cumpridas.

   - PODE-EMITIR registrado às 23:43 (`RELATO.md:17-19`).
   - Tempo 3 liberado pelo pouso do cb1 às 03:26 (`CORTES.md:1022`, `RELATO.md:1230`). [nao verificado]
   - Parada da PIRAMIDE respondida às 03:38 (`RELATO.md:100`).
   - p5 despachado às 11:37 (`RELATO.md:1004`). A P4 continua condicionada ao fechamento da P3 e ao censo (`CORTES.md:937-939`).

4. Nenhuma divergência demonstrada que exija retorno ao chat. A retomada respeita o escopo literal (L-004, `LEIS.md:62`) e a ordem vigente (`BACKLOG.md:8-10`, `CLAUDE.md:211-215`).

## 22/12 10:49 · sessao e2421d59e269 · O121 · censo · origem=Code

RESUMO: achado | proximo: executar a_ensaio.py na sombra [nao verificado] | onde: bin/sombra.sh:618

```python
# a_ensaio.py
import hashlib
import inspect
import json
import logging
import os
import sys
import threading
import traceback
from collections import Counter
from contextlib import ExitStack, redirect_stdout, redirect_stderr
from unittest.mock import patch

from django.conf import settings
from django.contrib.auth import get_user_model
from django.core.management import call_command
from django.db import connections, transaction
from django.db.backends.base.base import BaseDatabaseWrapper
from django.test import RequestFactory
from django.utils import timezone

from chamados.models import DecisaoPergunta, PerguntaDisputa
from chamados.services.trava_do_colaborador import _TravaDoColaborador
from colaboradores.models import Colaborador, Empresa
from colaboradores.services.calendario import contexto_calendario
from escala.alimentacao import vinculos_dos_dias
from escala.models import CelulaDia, EscalaColaborador, FolgaDia
from folha import porta_export
from folha.export import (
    _TravaDaEntrega,
    classificar_export,
    competencia_entregue,
    conteudo_do_txt,
    hash_do_txt,
    montar_linhas_export,
    motivos_retencao_celula,
    validar_layout_dominio,
)
from folha.fora_da_folha import dias_que_seguram
from folha.models import ExportacaoDominio
from folha.views import gerar_dominio_txt
from ponto.janelas import janela_fechamento
from ponto.models import DiaPago, FechamentoMensal
from ponto.services.cartorio import julgar_celula
from ponto.services.declarar_dia import checar_declaracao, declarar_dia
from ponto.services.fechamento import (
    competencia_do_fato,
    competencia_trancada,
    motivo_que_barra_ato_humano,
    recalcular_fechamento_mes,
)
from ponto.services.veredito_celula import resolver_horario

MES, ANO, EMPRESA = 11, 2026, 2
CONN = connections["default"]
SAIDA = sys.stdout

[nome] = {
    "ambiente": "app/config/settings/sombra.py:47",
    "candidatos": "app/folha/fora_da_folha.py:129",
    "primeiro": "app/folha/views.py:298",
    "hora": "app/ponto/services/veredito_celula.py:343",
    "folga": "app/ponto/services/declarar_dia.py:221",
    "callbacks": "app/chamados/services/foto_e4b.py:70",
    "celula": "app/escala/models.py:1903",
    "dia_pago": "app/ponto/services/dia_pago.py:391",
    "mensal": "app/ponto/services/fechamento.py:1434",
    "fora_primeiro": "app/folha/export.py:34",
    "dentro_segundo": "app/folha/views.py:260",
    "primeiro_preservado": "app/folha/models.py:174",
    "segundo_vigente": "app/folha/export.py:668",
    "alcance_atos": "app/ponto/services/fechamento.py:2320",
    "alcance_segundo": "app/folha/views.py:237",
    "rollback": "app/chamados/services/foto_e4b.py:18",
    "rede": "app/config/settings/sombra.py:53",
}

RESULTADO = {
    k: "[nao verificado]" for k in [nome]
}


class Achado(Exception):
    pass


class Recusa(Exception):
    pass


class FalhaRegistrada(BaseException):
    pass


class SaidaProibida(BaseException):
    pass


class Descartar:
    def write(self, s):
        return len(s)

    def flush(self):
        pass


def imprimir(chave, dados, onde):
    print(
        chave,
        json.dumps(dados, default=str, ensure_ascii=False),
        onde,
        file=SAIDA,
        flush=True,
    )


def marcar(chave, ok, **dados):
    RESULTADO[chave] = bool(ok)
    imprimir(
        chave,
        {"ok": bool(ok), **dados},
        [nome][chave],
    )


def exigir(condicao, codigo):
    if not condicao:
        raise Achado(codigo)


def impedir_log(logger, registro):
    # Inclusive os erros engolidos pelas bordas best-effort.
    # app/core/observ.py:73
    if registro.exc_info or registro.levelno >= logging.WARNING:
        raise FalhaRegistrada()


def proibir(*args, **kwargs):
    raise SaidaProibida()


def cerca_rede(evento, argumentos):
    # A conexao PostgreSQL ja aberta permanece disponivel.
    # Guarda adicional do ensaio. Cobertura de extensoes nativas
    # fora do Django [nao verificado].
    if evento.startswith("socket.") or evento in {
        "subprocess.Popen",
        "os.system",
        "os.exec",
        "os.posix_spawn",
        "os.fork",
        "os.forkpty",
        "pty.spawn",
    }:
        raise SaidaProibida()


def conferir_ambiente():
    # bin/sombra.sh:80,182,618
    # app/config/settings/sombra.py:29,47,49,60,65
    cfg = CONN.settings_dict
    exigir(
        os.environ.get("DJANGO_SETTINGS_MODULE")
        == "config.settings.sombra"
        and settings.SETTINGS_MODULE == "config.settings.sombra"
        and settings.HASNER_SOMBRA is True
        and settings.BANCO_DE_ENSAIO is True
        and cfg["NAME"] == "sombra"
        and cfg["HOST"] == "sombra_db"
        and str(cfg["PORT"]) == "5432",
        "settings_ou_destino_incorretos",
    )
    exigir(
        not CONN.in_atomic_block and CONN.get_autocommit(),
        "transacao_preexistente",
    )

    with CONN.cursor() as cur:
        cur.execute(
            "SELECT current_database(), current_schema(), current_user"
        )
        banco, schema, usuario = cur.fetchone()

        cur.execute("SHOW transaction_read_only")
        leitura = cur.fetchone()[0]

    exigir(
        (banco, schema) == ("sombra", "juliani")
        and CONN.schema_name == "juliani"
        and usuario == cfg["USER"]
        and usuario != "leitor"
        and leitura == "off",
        "banco_schema_ou_role_incorretos",
    )
    marcar("ambiente", True, empresa=EMPRESA, mes=MES, ano=ANO)


def fotografia_banco():
    # Fotografa todas as tabelas de dados de juliani e public.
    # Somente contagem e SHA256 saem desta funcao.
    # Prova adicional de rollback proposta para o ensaio.
    fotos = {}

    with CONN.cursor() as cur:
        cur.execute("""
            SELECT schemaname, tablename
            FROM pg_catalog.pg_tables
            WHERE schemaname IN ('juliani', 'public')
            ORDER BY schemaname, tablename
        """)
        tabelas = cur.fetchall()

        exigir(
            any(schema == "juliani" for schema, _ in tabelas),
            "schema_sem_tabelas",
        )

        for schema, tabela in tabelas:
            q = CONN.ops.quote_name
            alvo = f"{q(schema)}.{q(tabela)}"

            cur.execute(
                f"SELECT to_jsonb(t)::text FROM {alvo} AS t "
                'ORDER BY (to_jsonb(t)::text) COLLATE "C"'
            )

            h = hashlib.sha256()
            n = 0

            while True:
                lote = cur.fetchmany(2000)
                if not lote:
                    break

                for (linha,) in lote:
                    b = linha.encode("utf-8")
                    h.update(len(b).to_bytes(8, "big"))
                    h.update(b)
                    n += 1

            fotos[(schema, tabela)] = (n, h.hexdigest())

    return fotos


def callbacks_pendentes():
    # Mantem as sentinelas que registram as travas fisicas.
    # app/folha/export.py:582,617
    # app/chamados/services/trava_do_colaborador.py:32,84
    # Consome tambem os callbacks nascidos durante outros callbacks,
    # conforme o molde de app/chamados/services/foto_e4b.py:70.
    sentinelas = (_TravaDaEntrega, _TravaDoColaborador)
    pos = 0
    executados = 0

    while pos < len(CONN.run_on_commit):
        entrada = CONN.run_on_commit[pos]
        fn = entrada[1]
        pos += 1

        if isinstance(fn, sentinelas):
            continue

        # Este callback possui uma guarda explicita contra a execucao
        # em atomic. Reproduzimos a sua chamada real ao escritor,
        # com os argumentos capturados pelo proprio callback.
        # app/ponto/services/cartorio.py:2461-2469
        if (
            getattr(fn, "__module__", "") == "ponto.services.cartorio"
            and getattr(fn, "__qualname__", "")
            == (
                "julgar_celula.<locals>.adiar_lavra"
                ".<locals>.julgar_apos_commit"
            )
        ):
            args = inspect.getclosurevars(fn).nonlocals
            julgar_celula(
                args["colaborador"],
                args["data"],
                agora=args["agora"],
                write=args["write"],
                forcar=args["forcar"],
                teto_de_hoje=args["teto_de_hoje"],
                toque=args["toque"],
                ato_humano=args["ato_humano"],
            )
        else:
            fn()

        executados += 1
        exigir(CONN.in_atomic_block, "callback_saiu_do_atomic")
        exigir(not CONN.needs_rollback, "callback_quebrou_transacao")

    CONN.run_on_commit[:] = [
        e for e in CONN.run_on_commit
        if isinstance(e[1], sentinelas)
    ]
    return executados


def request_post(admin, dados):
    request = RequestFactory().post("/", dados)
    request.user = admin
    request.tenant = CONN.tenant
    return request


def vigente():
    return competencia_entregue(
        EMPRESA, MES, ANO, registro=True,
    )


def foto_txt(registro):
    return registro.pk, registro.conteudo, registro.hash_sha256


def esta_no_txt(c, conteudo):
    # app/folha/export.py:34,841
    codigo = (c.codigo_dominio or "").strip()
    if not codigo:
        return False

    prefixo = (
        "10" + codigo.zfill(10) + f"{ANO:04d}{MES:02d}"
    )
    return any(
        linha.startswith(prefixo)
        for linha in conteudo.splitlines()
    )


def conferir_porta_txt(empresa):
    # A view exige o carimbo real da tentativa vigente.
    # app/folha/views.py:161,164
    # app/folha/porta_export.py:1367,1448
    estado = porta_export.estado_da_porta(empresa, MES, ANO)

    if estado["codigo"] != porta_export.PRONTA:
        imprimir(
            "MEDICAO_REAL",
            {"empresa": EMPRESA, "estado": estado["codigo"]},
            "app/relatorios/management/commands/"
            "selo_leitores_no_mesmo_numero.py:114",
        )

        # O comando real, executado nesta conexao e no mesmo atomic.
        # Evita disparar o processo externo da medicao.
        call_command(
            "selo_leitores_no_mesmo_numero",
            empresa=EMPRESA,
            mes=MES,
            ano=ANO,
            origem="manual",
            stdout=Descartar(),
            stderr=Descartar(),
        )
        callbacks_pendentes()

    estado = porta_export.estado_da_porta(empresa, MES, ANO)
    carimbo = estado["carimbo"]

    imprimir(
        "PORTA_TXT",
        {
            "estado": estado["codigo"],
            "carimbo_id": carimbo.pk if carimbo else None,
            "falhas": carimbo.valor if carimbo else None,
        },
        "app/folha/porta_export.py:1367",
    )
    exigir(
        estado["codigo"] == porta_export.PRONTA
        and carimbo is not None
        and carimbo.valor == 0,
        "porta_real_do_txt_recusou",
    )


def gerar_txt(empresa, admin):
    conferir_porta_txt(empresa)
    anterior = vigente()

    # app/folha/views.py:125,127,285,298
    resposta = gerar_dominio_txt(
        request_post(admin, {
            "empresa": EMPRESA,
            "mes": MES,
            "ano": ANO,
        })
    )
    exigir(
        resposta.status_code == 200
        and resposta.has_header("Content-Disposition")
        and resposta["Content-Type"].startswith("text/plain"),
        "view_nao_entregou_txt",
    )

    callbacks_pendentes()

    novo = vigente()
    exigir(novo is not None, "txt_sem_registro_vigente")
    exigir(
        anterior is None or novo.pk != anterior.pk,
        "view_nao_criou_nova_exportacao",
    )
    exigir(
        novo.conteudo == resposta.content.decode("utf-8")
        and hash_do_txt(novo.conteudo) == novo.hash_sha256,
        "txt_http_diverge_do_registro",
    )
    return novo


def previa_txt(empresa, agora):
    # Mesma alimentacao da view do cliente.
    # app/folha/views.py:203,209,260,277,281
    fechamentos = list(recalcular_fechamento_mes(
        MES, ANO,
        empresa_id=empresa.pk,
        somente_leitura=True,
        retornar_objeto=True,
        propagar_falha=True,
        agora=agora,
    ).values())

    abertos = dict(FechamentoMensal.objects.filter(
        colaborador__empresa_id=EMPRESA,
        mes=MES,
        ano=ANO,
        status__in=("aberto", "aprovado"),
    ).values_list("colaborador_id", "turnos_abertos"))

    itens = classificar_export(
        empresa, MES, ANO,
        fechamentos=fechamentos,
        abertos_gravados=abertos,
    )
    linhas, entram = montar_linhas_export(
        empresa, MES, ANO,
        itens=itens, fechamentos=fechamentos,
    )
    exigir(
        not validar_layout_dominio(linhas),
        "previa_txt_layout_invalido",
    )
    return conteudo_do_txt(linhas), set(entram)


def retencoes(c, agora):
    ini, fim = janela_fechamento(MES, ANO, c.empresa)
    return motivos_retencao_celula(
        c, ini, fim,
        hoje=timezone.localdate(agora),
        com_dias=True,
    )


def ofertas(c, tipo, dias, agora):
    # Reaproveita a selecao funcional de x_2.
    # app/colaboradores/services/calendario.py:107,365
    # app/escala/alimentacao.py:346
    # app/escala/models.py:1388
    # app/ponto/services/declarar_dia.py:135
    datas = {
        d["data"] for d in dias
        if competencia_do_fato(c, d["data"]) == (MES, ANO)
    }

    if tipo == "hora":
        contexto = contexto_calendario(
            c,
            {
                "modo": "competencia",
                "mes": str(MES),
                "ano": str(ANO),
            },
            agora=agora,
            com_resolver_f1a=True,
        )

        return sorted({
            (
                d["data"],
                int(o["alvo"]),
                bool(o.get("aviso")),
            )
            for d in contexto["dias"]
            if d["data"] in datas
            for o in d.get("resolver_f1a_opcoes", ())
            if o.get("acao") == "validar_hora"
        }, key=lambda x: (x[2], x[0], x[1]))

    pares = {(c.pk, d) for d in datas}
    vinculos = vinculos_dos_dias(pares)
    candidatos = []

    for d in sorted(datas):
        ec = vinculos[c.pk, d]

        if ec is None or not ec.defeito_folga_nao_definida(d):
            continue

        previa = checar_declaracao(
            colaborador=c, dias=[d], tipo="folga",
            ato_humano=True,
        )
        exigir(not previa["erros"], "erro_na_previa_folga")

        if previa["ok"] and not previa["recusados"]:
            candidatos.append((d, ec.pk, False))

    return candidatos


def fotos_ato(c, dia):
    celula = CelulaDia.objects.filter(
        colaborador_id=c.pk, data=dia,
    ).values().first()

    dp = {
        r["id"]: r
        for r in DiaPago.objects.filter(
            colaborador_id=c.pk,
            mes=MES, ano=ANO, versao="motor",
        ).values()
    }

    mensal = FechamentoMensal.objects.filter(
        colaborador_id=c.pk, mes=MES, ano=ANO,
    ).values().first()

    return celula, dp, mensal


def aplicar_ato(c, tipo, oferta, admin, publicar=False):
    dia, alvo, aviso = oferta
    exigir(
        competencia_do_fato(c, dia) == (MES, ANO),
        "ato_fora_da_competencia",
    )
    exigir(vigente() is not None, "ato_sem_primeiro_txt")

    if motivo_que_barra_ato_humano(c, dia):
        raise Recusa("veto_ato_humano")

    antes_c, antes_dp, antes_m = fotos_ato(c, dia)
    inicio = timezone.now()

    if tipo == "hora":
        # app/ponto/views.py:3598-3615
        # app/ponto/services/veredito_celula.py:343
        dados = {
            "acao_f1a": "validar_hora",
            "alvo_f1a": str(alvo),
        }

        if aviso:
            # Simulacao explicita da confirmacao do admin no ensaio.
            # Usa a resposta ja registrada e a porta original.
            # app/chamados/services/validacao.py:801
            dados.update({
                "confirmar_implausivel": "1",
                "motivo_implausivel": (
                    "Ensaio transacional O121 da resposta registrada"
                ),
            })

        ok, _ = resolver_horario(
            c, dia, "validar_hora", alvo,
            request_post(admin, dados),
        )
        if not ok:
            raise Recusa("resolver_recusou")

    else:
        # Porta humana avulsa, que chama o escritor unico da folga.
        # app/ponto/services/declarar_dia.py:163,221
        # app/escala/folgas.py:491,527
        r = declarar_dia(
            colaborador=c,
            dias=[dia],
            tipo="folga",
            autor=admin,
            request=request_post(admin, {}),
            ato_humano=True,
        )

        exigir(not r["erros"], "declarar_dia_erros")
        if (
            not r["ok"]
            or r["recusados"]
            or set(r["feitos"]) != {dia}
        ):
            raise Recusa("declarar_folga_recusou")

    n_callbacks = callbacks_pendentes()

    depois_c, depois_dp, depois_m = fotos_ato(c, dia)

    celula_ok = bool(
        depois_c
        and depois_c != antes_c
        and depois_c["julgada_em"]
        and depois_c["julgada_em"] >= inicio
    )

    dp_novos = [
        r for pk, r in depois_dp.items()
        if r != antes_dp.get(pk)
        and r["lavrado_em"] >= inicio
    ]
    dp_ok = bool(dp_novos and any(
        r["tipo"] == DiaPago.TIPO_AJUSTE
        for r in depois_dp.values()
    ))

    mensal_ok = bool(
        depois_m
        and depois_m != antes_m
        and depois_m["derivado_em"]
        and depois_m["derivado_em"] >= inicio
    )

    if tipo == "hora":
        p = PerguntaDisputa.objects.get(
            pk=alvo,
            disputa__colaborador_id=c.pk,
            data_evento=dia,
        )
        materializado = bool(
            p.materializada_em
            and DecisaoPergunta.composta(p).validada_em
        )
    else:
        ec = EscalaColaborador.objects.get(pk=alvo)
        materializado = (
            FolgaDia.objects.filter(
                escala_colaborador_id=alvo,
                data=dia,
                tipo="FD",
            ).exists()
            and not ec.defeito_folga_nao_definida(dia)
            and bool(depois_c)
            and depois_c["trabalha"] is False
        )

    prova = {
        "tipo": tipo,
        "id": c.pk,
        "dia": dia,
        "alvo_id": alvo,
        "aviso": aviso,
        "materializado": materializado,
        "celula_id": depois_c["id"] if depois_c else None,
        "celula_relavrada": celula_ok,
        "dia_pago_relavrado": dp_ok,
        "dia_pago_linhas_relavradas": len(dp_novos),
        "dia_pago_no_dia_antes": sum(
            r["data"] == dia for r in antes_dp.values()
        ),
        "dia_pago_no_dia_depois": sum(
            r["data"] == dia for r in depois_dp.values()
        ),
        "mensal_id": depois_m["id"] if depois_m else None,
        "mensal_relavrado": mensal_ok,
        "callbacks": n_callbacks,
    }

    if publicar or not all((
        materializado, celula_ok, dp_ok, mensal_ok,
    )):
        imprimir(
            "LAVRA",
            prova,
            "app/ponto/services/veredito_celula.py:287; "
            "app/escala/folgas.py:422; "
            "app/ponto/services/fechamento.py:2320",
        )

    if not all((materializado, celula_ok, dp_ok, mensal_ok)):
        raise Recusa("materializacao_ou_relavratura_incompleta")

    return prova


def procurar_plano(c, tipo, semente, empresa, admin, agora, contas):
    plano = []
    tentadas = set()
    disponiveis = [semente]

    while disponiveis:
        oferta = disponiveis.pop(0)
        if oferta in tentadas:
            continue
        tentadas.add(oferta)

        try:
            # Uma recusa ou prova incompleta desfaz este ato.
            with transaction.atomic():
                aplicar_ato(c, tipo, oferta, admin)
        except Recusa as e:
            contas[e.args[0]] += 1
            if not plano:
                return None
            continue

        plano.append(oferta)
        _, dias = retencoes(c, agora)
        disponiveis 

[truncado em 20000 de 36100 caracteres]

## 22/12 10:40 · sessao 61da7a477ca7 · O121 · censo · origem=Code

RESUMO: achado | proximo: rodar as tres sondas na sombra | onde: app/ponto/services/fechamento.py:2358

```python
# a_origem.py
import json
import logging
import re
import sys
import traceback
from datetime import datetime
from unittest.mock import patch

from django.contrib.auth import get_user_model
from django.db import connection, transaction
from django.test import RequestFactory
from django.utils import timezone
from django_tenants.utils import schema_context

from colaboradores.models import Empresa
from colaboradores.services.calendario import contexto_calendario
from escala.alimentacao import vinculos_dos_dias
from folha.models import ExportacaoDominio
from folha.export import (
    classificar_export, competencia_entregue, montar_linhas_export,
    conteudo_do_txt, validar_layout_dominio, hash_do_txt,
)
from folha.fora_da_folha import dias_que_seguram
from ponto.models import FechamentoMensal
from ponto.services.declarar_dia import checar_declaracao, declarar_dia
from ponto.services.fechamento import (
    motivo_que_barra_ato_humano, recalcular_fechamento_mes,
)
from ponto.services.veredito_celula import resolver_horario

AGORA = datetime.fromisoformat("2026-12-22T08:00:00-03:00")
MES, ANO, EMPRESA = 11, 2026, 2


def imprimir(chave, valor):
    print(chave, json.dumps(valor, default=str, ensure_ascii=False), flush=True)


class EscritaInterceptada(BaseException):
    pass


class FalhaRegistrada(BaseException):
    pass


def impedir_log(logger, registro):
    if registro.exc_info or registro.levelno >= logging.ERROR:
        raise FalhaRegistrada()


class Cerca:
    def __init__(self):
        self.consultas = 0
        self.travas = 0
        self.estado = None
        self.foto = None
        self.ultimo = None

    def __call__(self, execute, sql, params, many, context):
        verbo = sql.lstrip().split()[0].upper()

        if verbo in ("INSERT", "UPDATE", "DELETE"):
            alvo = re.match(
                r'\s*(?:INSERT\s+INTO|UPDATE|DELETE\s+FROM)\s+("[^"]+")',
                sql, re.I,
            )
            self.ultimo = (
                verbo, alvo.group(1) if alvo else "tabela_indeterminada"
            )
            raise EscritaInterceptada()

        if verbo in ("SAVEPOINT", "RELEASE", "ROLLBACK"):
            return execute(sql, params, many, context)

        if verbo != "SELECT" or many:
            raise RuntimeError("SQL inesperado")

        self.consultas += 1

        # Somente a aquisição física da trava é substituída.
        # O registro das travas e as reconferências do escritor permanecem.
        sql, n = re.subn(
            r'\s+FOR\s+(?:NO\s+KEY\s+)?UPDATE\b.*$',
            '', sql, flags=re.I,
        )
        self.travas += n

        # Fonte de K6, inclusive a leitura de anotar_vigencia.
        # folha/export.py:668; folha/models.py:203
        tabela = connection.ops.quote_name(
            ExportacaoDominio._meta.db_table
        )
        if self.estado is not None and tabela in sql:
            prefixo = (
                f'WITH {tabela} AS ('
                f'SELECT * FROM "juliani".{tabela} '
                'WHERE NOT (empresa_id = %s AND mes = %s AND ano = %s) '
                'UNION ALL '
                f'SELECT * FROM jsonb_populate_recordset('
                f'NULL::"juliani".{tabela}, %s::jsonb)) '
            )
            linhas = [self.foto] if self.estado else []
            params = (
                EMPRESA, MES, ANO, json.dumps(linhas)
            ) + tuple(params or ())
            sql = prefixo + sql

        return execute(sql, params, many, context)


def esta_no_txt(colab, conteudo):
    # Layout do registro 10. folha/export.py:34,802
    prefixo = "10" + colab.codigo_dominio.strip().zfill(10)
    return any(linha.startswith(prefixo) for linha in conteudo.splitlines())


def historico():
    return list(
        ExportacaoDominio.objects.filter(
            empresa_id=EMPRESA, mes=MES, ano=ANO,
        ).order_by("pk").values_list("pk", "conteudo", "hash_sha256")
    )


def montar_foto(empresa):
    # Mesmas funções e alimentação do gerador.
    # folha/views.py:201,211,260,281
    fechamentos = list(recalcular_fechamento_mes(
        MES, ANO, empresa_id=empresa.pk,
        somente_leitura=True, retornar_objeto=True,
        propagar_falha=True, agora=AGORA,
    ).values())

    abertos = dict(FechamentoMensal.objects.filter(
        colaborador__empresa=empresa, mes=MES, ano=ANO,
        status__in=("aberto", "aprovado"),
    ).values_list("colaborador_id", "turnos_abertos"))

    itens = classificar_export(
        empresa, MES, ANO, fechamentos=fechamentos,
        abertos_gravados=abertos,
    )
    linhas, entra = montar_linhas_export(
        empresa, MES, ANO, itens=itens, fechamentos=fechamentos,
    )
    if not linhas or validar_layout_dominio(linhas):
        raise RuntimeError("Foto inicial sem linhas validas")

    return conteudo_do_txt(linhas), set(entra)


def tentar(cerca, porta, chamada):
    cerca.ultimo = None
    q0 = cerca.consultas
    try:
        with transaction.atomic():
            try:
                retorno = chamada()
                # Projeta somente os campos seguros do retorno.
                if isinstance(retorno, tuple):
                    saida = {"ok": retorno[0]}
                else:
                    saida = {
                        "ok": retorno["ok"],
                        "feitos": retorno.get("feitos", []),
                        "recusados": len(retorno.get("recusados", [])),
                        "erros": len(retorno.get("erros", [])),
                    }
                imprimir("RETORNO", {"porta": porta, **saida})
                return False
            finally:
                transaction.set_rollback(True)
    except EscritaInterceptada as erro:
        imprimir("INTERCEPTADA", {
            "porta": porta,
            "escrita": cerca.ultimo,
            "pilha": [
                (q.filename, q.lineno)
                for q in traceback.extract_tb(erro.__traceback__)
                if "/app/" in q.filename
            ],
            "retorno": "[nao verificado] interrompida antes do retorno",
        })
        return True
    finally:
        imprimir("CONSULTAS_ATO", {
            "porta": porta, "total": cerca.consultas - q0,
        })


def coletar():
    cerca = Cerca()

    with schema_context("juliani"), transaction.atomic():
        with connection.cursor() as cur:
            cur.execute(
                "SET TRANSACTION ISOLATION LEVEL "
                "REPEATABLE READ, READ ONLY"
            )
            cur.execute("SELECT current_database(), current_schema(), current_user")
            assert cur.fetchone() == ("sombra", "juliani", "leitor")
            cur.execute("SHOW transaction_read_only")
            assert cur.fetchone() == ("on",)

        with connection.execute_wrapper(cerca):
            empresa = Empresa.objects.get(pk=EMPRESA)
            admin = get_user_model().objects.filter(
                is_active=True, is_superuser=True,
            ).order_by("pk").first()
            assert admin is not None

            inicial = historico()
            vigente = competencia_entregue(
                EMPRESA, MES, ANO, registro=True,
            )

            # Congela a seleção no estado anterior ao TXT.
            cerca.estado = False
            assert not competencia_entregue(EMPRESA, MES, ANO)

            universo = dias_que_seguram(
                empresa, MES, ANO, hoje=AGORA.date(),
            )
            pares = {
                (cid, dia["data"])
                for cid, (_, dias) in universo["dias"].items()
                for dia in dias
            }
            assert pares
            colabs = universo["colabs"]

            imprimir("UNIVERSO", {
                "empresa": EMPRESA, "dias": len(pares),
                "pessoas": len({cid for cid, _ in pares}),
            })

            conteudo, entram = montar_foto(empresa)

            # Quando a sombra já possui TXT vigente, usa o registro real.
            # Caso contrário, oferece a foto construída em memória à fonte K6.
            if vigente is None:
                primeiro = conteudo
                cerca.foto = {
                    "id": -1, "empresa_id": EMPRESA,
                    "mes": MES, "ano": ANO,
                    "gerado_em": AGORA.isoformat(),
                    "gerado_por_id": admin.pk,
                    "nome_arquivo": "sonda.txt",
                    "conteudo": primeiro,
                    "hash_sha256": hash_do_txt(primeiro),
                    "total_linhas": primeiro.count("\n"),
                    "reexportacao": False,
                    "invalidada_em": None,
                    "invalidada_motivo": "",
                    "substituida_por_id": None,
                }
                imprimir("PRIMEIRO_TXT", {
                    "origem": "memoria", "registro_fisico": False,
                })
            else:
                primeiro = vigente.conteudo
                imprimir("PRIMEIRO_TXT", {
                    "origem": "banco", "id": vigente.pk,
                    "hash": vigente.hash_sha256,
                })

            candidatos_hora = []
            candidatos_folga = []

            # Oferta real do Resolver. calendario.py:107-142,365
            for cid, c in sorted(colabs.items()):
                if cid in entram or esta_no_txt(c, primeiro):
                    continue

                contexto = contexto_calendario(
                    c, {"modo": "competencia", "mes": "11", "ano": "2026"},
                    agora=AGORA, com_resolver_f1a=True,
                )
                for dia in contexto["dias"]:
                    d = dia["data"]
                    if (cid, d) not in pares:
                        continue
                    for opcao in dia.get("resolver_f1a_opcoes", ()):
                        if opcao.get("acao") == "validar_hora":
                            candidatos_hora.append((
                                cid, d, opcao["alvo"],
                                bool(opcao.get("aviso")),
                            ))

            # Juiz do vínculo e fonte única do defeito 6x1.
            # escala/alimentacao.py:346; escala/models.py:1388
            vinculos = vinculos_dos_dias(pares)
            defeitos = {}

            for cid, d in sorted(pares):
                c = colabs[cid]
                if cid in entram or esta_no_txt(c, primeiro):
                    continue
                ec = vinculos[cid, d]
                if ec is None:
                    continue
                chave = ec.pk, d.year, d.month
                if chave not in defeitos:
                    defeitos[chave] = ec.defeito_folga_nao_definida(d)
                if defeitos[chave]:
                    previa = checar_declaracao(
                        colaborador=c, dias=[d], tipo="folga",
                        ato_humano=True,
                    )
                    assert not previa["erros"]
                    if previa["ok"]:
                        candidatos_folga.append((cid, d, ec.pk))

            # Prioriza resposta sem confirmação de implausibilidade e
            # pessoas com menos dias retidos, usando somente IDs e datas.
            tamanho = {
                cid: len(dias)
                for cid, (_, dias) in universo["dias"].items()
            }
            candidatos_hora.sort(
                key=lambda x: (x[3], tamanho[x[0]], x)
            )
            candidatos_folga.sort(
                key=lambda x: (tamanho[x[0]], x)
            )

            caso = next(
                ((h, f) for h in candidatos_hora
                 for f in candidatos_folga if h[0] != f[0]),
                None,
            )
            assert caso is not None, "Caso de origem indisponivel"

            (cid_h, dia_h, pergunta, implausivel), (cid_f, dia_f, ec_id) = caso
            hora, folga = colabs[cid_h], colabs[cid_f]

            imprimir("CASO", {
                "hora": {
                    "id": cid_h, "dia": dia_h, "pergunta": pergunta,
                    "aviso_implausivel": implausivel,
                    "dias_retidos": tamanho[cid_h],
                },
                "folga": {
                    "id": cid_f, "dia": dia_f, "ec": ec_id,
                    "dias_retidos": tamanho[cid_f],
                },
                "ambos_fora_do_primeiro": True,
            })

            cerca.estado = True if vigente is None else None
            registro = competencia_entregue(
                EMPRESA, MES, ANO, registro=True,
            )
            assert registro is not None
            imprimir("K6_COM", {"vigente": True, "id": registro.pk})

            for c, dia in ((hora, dia_h), (folga, dia_f)):
                imprimir("FECHO_HUMANO", {
                    "id": c.pk, "dia": dia,
                    "livre": not motivo_que_barra_ato_humano(c, dia),
                })

            previa = checar_declaracao(
                colaborador=folga, dias=[dia_f], tipo="folga",
                ato_humano=True,
            )
            assert not previa["erros"]
            imprimir("PREVIA_FOLGA", {
                "ok": previa["ok"],
                "aceitos": previa["aceitos"],
                "recusados": len(previa["recusados"]),
            })

            # Mesmo serviço chamado pelo POST do Resolver.
            # ponto/views.py:3604-3615; veredito_celula.py:261
            request = RequestFactory().post("/", {
                "acao_f1a": "validar_hora", "alvo_f1a": pergunta,
            })
            request.user = admin
            escrita_hora = tentar(cerca, "resolver_horario", lambda:
                resolver_horario(
                    hora, dia_h, "validar_hora", pergunta, request,
                )
            )

            # Porta da declaração avulsa do chat.
            # ponto/services/declarar_dia.py:163,199,221
            escrita_folga = tentar(cerca, "declarar_dia", lambda:
                declarar_dia(
                    colaborador=folga, dias=[dia_f], tipo="folga",
                    autor=admin, ato_humano=True,
                )
            )

            cerca.estado = None
            assert historico() == inicial

            imprimir("RESULTADO", {
                "hora_chegou_a_escrita": escrita_hora,
                "folga_chegou_a_escrita": escrita_folga,
                "historico_fisico_igual": True,
                "primeiro_txt_fisico_existia": vigente is not None,
                "hora_materializada": "[nao verificado]",
                "folga_materializada": "[nao verificado]",
                "ambos_no_segundo_txt": "[nao verificado]",
                "preservacao_na_reexportacao_real": "[nao verificado]",
                "consultas": cerca.consultas,
                "travas_fisicas_interceptadas": cerca.travas,
            })

        transaction.set_rollback(True)

    print("VEREDITO ACHADO origem_parcial PRONTO_integral=[nao verificado]")
    print("FIM", flush=True)


try:
    with patch.object(timezone, "now", return_value=AGORA), \
            patch.object(logging.Logger, "handle", impedir_log):
        coletar()
except BaseException as erro:
    print("ERRO", type(erro).__name__, file=sys.stderr)
    for q in traceback.extract_tb(erro.__traceback__):
        print(f"{q.filename}:{q.lineno}", file=sys.stderr)
    raise SystemExit(1) from None
```

```python
# b_portas.py
import json
import logging
import re
import sys
import traceback
from collections import Counter, defaultdict
from datetime import datetime
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context

from colaboradores.models import Empresa, Colaborador
from colaboradores.services.calendario import contexto_calendario
from chamados.services.tarefa_do_dia import ADMIN, carga_da_tarefa, porta_da_tarefa
from chamados.services.validacao import entrega_que_barra_a_validacao
from chamados.models import PerguntaDisputa
from escala.alimentacao import vinculos_dos_dias
from escala.models import EscalaColaborador, FolgaCalendario
from escala.folgas import (
    previa_folgas, meses_da_foto_do_calendario,
    datas_que_o_calendario_manda, alcance_calendarios_de_folga,
)
from folha.models import ExportacaoDominio
from folha.export import competencia_entregue
from folha.fora_da_folha import dias_que_seguram
from ponto.models import Justificativa
from ponto.services.declarar_dia import checar_declaracao
from ponto.services.fechamento import motivo_que_barra_ato_humano
from ponto.services.par_relampago_na_lista import pendentes

AGORA = datetime.fromisoformat("2026-12-22T08:00:00-03:00")
MES, ANO = 11, 2026
FATIA = "1/3"
PENDENTES = "2/3+3/3"


class FalhaRegistrada(BaseException):
    pass


def impedir_log(logger, registro):
    if registro.exc_info or registro.levelno >= logging.ERROR:
        raise FalhaRegistrada()


def imprimir(chave, valor):
    print(chave, json.dumps(valor, default=str, ensure_ascii=False), flush=True)


class FonteTXT:
    """Substitui somente as linhas da tabela de TXT da competência 11."""

    def __init__(self, empresas):
        self.estado = False
        self.consultas = 0
        self.leituras_txt = 0
        self.registros = [
            {
                "id": -emp.pk, "empresa_id": emp.pk,
                "mes": MES, "ano": ANO,
                "gerado_em": AGORA.isoformat(),
                "nome_arquivo": "sonda.txt",
                "conteudo": "", "hash_sha256": "0" * 64,
                "total_linhas": 0, "reexportacao": False,
                "invalidada_em": None,
                "invalidada_motivo": "",
                "substituida_por_id": None,
            }
            for emp in empresas
        ]

    def __call__(self, execute, sql, params, many, context):
        verbo = sql.lstrip().split()[0].upper()
        if verbo in ("SAVEPOINT", "RELEASE", "ROLLBACK"):
            return execute(sql, params, many, context)

        if verbo != "SELECT" or many or re.search(
            r"\bFOR\s+(?:NO\s+KEY\s+)?UPDATE\b", sql, re.I,
        ):
            raise RuntimeError("Escrita ou trava inesperada na leitura")

        self.consultas += 1

        # K6 consulta esta tabela; anotar_vigencia também.
        # folha/export.py:698; folha/models.py:203
        tabela = connection.ops.quote_name(
            ExportacaoDominio._meta.db_table
        )
        if tabela in sql:
            self.leituras_txt += 1
            prefixo = (
                f'WITH {tabela} AS ('
                f'SELECT * FROM "juliani".{tabela} '
                'WHERE NOT (mes = %s AND ano = %s) '
                'UNION ALL '
                f'SELECT * FROM jsonb_populate_recordset('
                f'NULL::"juliani".{tabela}, %s::jsonb)) '
            )
            linhas = self.registros if self.estado else []
            params = (
                MES, ANO, json.dumps(linhas)
            ) + tuple(params or ())
            sql = prefixo + sql

        return execute(sql, params, many, context)


def motivo_publicavel(texto):
    # Só publica razões de fecho reconhecíveis, sem transportar texto livre,
    # nomes, respostas de perguntas ou conteúdo de chamados.
    if not texto:
        return "sem impedimento publicado" [nao verificado]

    texto = str(texto).lower()
    for trecho, categoria in (
        ("trancad", "competencia_trancada"),
        ("holerite", "holerite_publicado"),
        ("guarda_competencia", "GUARDA_COMPETENCIA"),
        ("entregue", "competencia_entregue"),
        ("exportad", "competencia_exportada"),
        ("sem vinculo", "sem_vinculo"),
        ("ja e folga", "folga_existente"),
        ("gerido por calendario", "folga_gerida_por_calendario"),
        ("mais de", "teto_antiguidade"),
        ("competencia fechada", "competencia_fechada"),
        ("competência fechada", "competencia_fechada"),
 

[truncado em 20000 de 56479 caracteres]

## 22/12 09:34 · sessao 721cafbae4fe · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: Code rodar os quatro casos com Django e encaminhar ao opus | onde: app/ponto/services/fechamento.py:860

- **Cura D1** aplicada. Import de `cache` deslocado para imediatamente antes do laço. Provedor preservado. `app/ponto/services/fechamento.py:860–869`.
- Conferido o diff da obra. `cache` era a única nova dependência global da função extraída.
- **Verde local:** quatro casos passaram, com isolamento em memória de `_hoje` devido à ausência de Django. `app/chamados/veredito_lavrado.py:90–104`.
- **Mutante:** removido em memória o import local. Os quatro casos voltaram a falhar por `NameError` em `@cache`. `app/ponto/services/fechamento.py:866`.

Diff restrito ao arquivo autorizado, uma linha removida e uma inserida. `git diff --check` passou. [nao verificado]

Suite inteira e impacto em produção [nao verificado]. Certificação a cargo do Code e do opus. [nao verificado]

## 22/12 09:16 · sessao 04ba58084f38 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | proximo: Code executar REDs, mutantes e suite | onde: app/ponto/services/fechamento.py:867

### Entrega ud4

- D1 — provedor preguiçoso com cache por colaborador, compartilhado entre suas fatias. `app/ponto/services/fechamento.py:865-869`.
- D2 — duas pessoas, duas consultas, com os minutos preservados. `app/ponto/tests/test_ultimo_dia_da_competencia.py:153-163`.
- D3 — gravação e retratação intercaladas com o escritor real do mensal. Os testes conferem a ordem efetiva da apuração e simulam a relavra individual do evento. `app/ponto/tests/test_ultimo_dia_da_competencia.py:165-224`.
- D4 — duas fatias do mesmo colaborador, uma consulta e 472,60 minutos. `app/ponto/tests/test_ultimo_dia_da_competencia.py:241-257`.
- D5 — selo de zero consultas preservado. `app/ponto/tests/test_ultimo_dia_da_competencia.py:276-285`.

Sintaxe AST e `git diff --check` aprovados nos dois arquivos autorizados.

### RED-CERTO

Resultados esperados na BASE, pendentes de execução pelo Code:

| RED | Falha esperada |
|---|---|
| D3 gravação, teste linha 210 | Mensal regravado com 0 h em vez de 3,94 h | [nao verificado]
| D3 retratação, teste linha 215 | Mensal regravado com 3,94 h em vez de 0 h | [nao verificado]
| D2, teste linha 153 | Uma consulta em vez de duas | [nao verificado]

As falhas monetárias de D3 devem ocorrer na asserção de `app/ponto/tests/test_ultimo_dia_da_competencia.py:117`. REDs, mutantes e suíte [nao verificado].

### Mutantes

**(f) Restaurar o lote preguiçoso.** Devem cair os dois D3 e D2.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -11,7 +11,6 @@
 import typing
 from collections import ChainMap
 from contextlib import contextmanager, nullcontext
-from functools import cache
 
 from django.utils import timezone
 
@@ -858,16 +857,20 @@
     processados = 0
     # Recusas da lavra do oráculo por colaborador/competência. Um dia BUG-144 basta para recusar a lavra (R1).
     tentativas_oraculo = recusas_oraculo = falhas_tecnicas_oraculo = 0
+    # A primeira pergunta do pareador carrega o lote; o laco ja avaliou o queryset.
+    _ultimas_batidas_lote = None
+
+    def _ultima_batida_do_colab(colaborador_id):
+        nonlocal _ultimas_batidas_lote
+        if _ultimas_batidas_lote is None:
+            from ponto.turnos import ultimas_batidas_apuraveis
+            _ultimas_batidas_lote = ultimas_batidas_apuraveis([c.pk for c in colabs_do_laco])
+        return _ultimas_batidas_lote.get(colaborador_id)
+
     for colab in colabs_do_laco:
         if colab.empresa_id in empresas_guardadas_na_escrita:
             barrados_na_escrita[colab.pk] = (colab.empresa_id, 'competencia_entregue')
             continue
-        # A primeira pergunta desta pessoa le o fato atual, partilhado pelas suas fatias.
-        @cache
-        def _ultima_batida(pk=colab.pk):
-            from ponto.turnos import ultimas_batidas_apuraveis
-            return ultimas_batidas_apuraveis([pk]).get(pk)
-
         # F2.1-B1 — janela da competencia respeitando o corte da empresa
         _data_ini, _data_fim = janela_fechamento(mes, ano, colab.empresa if colab.empresa_id else None)
         inicio = timezone.make_aware(datetime.datetime(_data_ini.year, _data_ini.month, _data_ini.day))
@@ -1004,7 +1007,7 @@
         _ap = apurar_por_fatia(colab, inicio.date(), fim.date(), batidas,
                                escalas_periodo, _cels_lote, _montar_motor, competencia=(ano, mes),
                                carregar_bordas_da_geometria=True,
-                               ultima_batida=_ultima_batida)
+                               ultima_batida=lambda cid=colab.pk: _ultima_batida_do_colab(cid))
         resultado = _ap.resultado
         # O85 BURACO DE VINCULO: quais dias alguma fatia REALMENTE visitou. Sem este conjunto nao ha
         # como saber que um dia com batida ficou de fora -- e era assim que 159,25 h em 5 colabs
```

**(g) Devolver o maior instante do lote.** Deve cair `test_posterior_de_outro_colaborador_do_lote`, linha 270.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -866,7 +866,7 @@
         @cache
         def _ultima_batida(pk=colab.pk):
             from ponto.turnos import ultimas_batidas_apuraveis
-            return ultimas_batidas_apuraveis([pk]).get(pk)
+            return max(ultimas_batidas_apuraveis([c.pk for c in colabs_do_laco]).values(), default=None)
 
         # F2.1-B1 — janela da competencia respeitando o corte da empresa
         _data_ini, _data_fim = janela_fechamento(mes, ano, colab.empresa if colab.empresa_id else None)
```

**(i) Remover o cache por pessoa.** Deve cair D4 na contagem de consultas, linha 257.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -11,7 +11,6 @@
 import typing
 from collections import ChainMap
 from contextlib import contextmanager, nullcontext
-from functools import cache
 
 from django.utils import timezone
 
@@ -863,7 +862,6 @@
             barrados_na_escrita[colab.pk] = (colab.empresa_id, 'competencia_entregue')
             continue
         # A primeira pergunta desta pessoa le o fato atual, partilhado pelas suas fatias.
-        @cache
         def _ultima_batida(pk=colab.pk):
             from ponto.turnos import ultimas_batidas_apuraveis
             return ultimas_batidas_apuraveis([pk]).get(pk)
```

Mutantes descritos para aplicação pelo Code. Certificação pendente do rito RED-CERTO e opus final [nao verificado].

## 22/12 09:14 · sessao f473ef9b2096 · O121 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/ponto/services/fechamento.py:2323

O121 j3 implementada nos quatro arquivos autorizados.

- D1 — Caixa de seleção disponível para o lote, preservando o veto avulso de Trabalhou. `_calendario_grade.html:157`.
- D2 — Consulta ao universo somente quando o ato humano produz zero lavras. `fechamento.py:2323`.
- D3 — `RuntimeError` e `ValueError` da relavra retornam recusa com rollback integral. `justificativa.py:818`.
- D4 — Oito testes novos e a inversão da asserção existente. `test_o121_gerar_txt_nao_fecha.py:829,837,1145,1160,1169,1178,1220,1223,1226`. [nao verificado]

AST, compilação em memória dos três arquivos Python e `git diff --check` passaram. RED, execução dos mutantes e suíte [nao verificado]. [nao verificado]

**Observação D4(iii)** — A aprovação com somente TXT da competência 11 relavra exclusivamente a competência 11. Esse caso é de preservação em j2 pela leitura de `justificativa.py:332-354`. Sua execução e possíveis recusas anteriores estão [nao verificado].

LEI-AKITA: origem=fechamento.py:2323 e justificativa.py:818 e _calendario_grade.html:157, testemunha=fechamento.py:505, RED=test_o121_gerar_txt_nao_fecha.py:837,1145,1169,1178,1220,1223, quem-mais-le=justificativa.py:344,457; flip_batida.py:107; veredito_celula.py:382,661; views.py:3376,3632; calendario.py:227; fechamento.py:752, juizes novos=0, padrao=Single Source of Truth / Aggregate Root (app/docs/GLOSSARIO.md:11)

## Mutantes independentes

Patches sobre a cura, com três linhas de contexto. Compilação em memória dos mutantes Python conferida. Resultado de execução [nao verificado].

**(a)** Reintroduzir o veto na caixa. RED esperado em `test_o121_gerar_txt_nao_fecha.py:829,872`.

```diff
--- a/app/templates/colaboradores/partials/_calendario_grade.html
+++ b/app/templates/colaboradores/partials/_calendario_grade.html
@@ -154,7 +154,9 @@
     {% if pode_veredito and dia.resolver_dia_oferecido %}{# VEREDITO-CELULA #}
     <div style="margin-top:3px;text-align:center;display:flex;flex-wrap:wrap;align-items:center;justify-content:center;gap:2px;">
       {% if not dia.resolver_f1a_impedimento %}
+      {% if not dia.trabalhou_impedimento %}
       <input type="checkbox" name="datas" value="{{ dia.data|date:'Y-m-d' }}" form="lote-veredito" title="Selecionar este dia para resolver em lote" style="margin:0;">
+      {% endif %}
       {% include 'ponto/partials/_veredito_dia.html' with colab_pk=colaborador.pk data=dia.data volta=volta_url opcoes_f1a=dia.resolver_f1a_opcoes trabalhou_impedimento=dia.trabalhou_impedimento %}
       {% endif %}
       <button type="button" title="Abrir Pauta DP sobre este dia (leva colaborador e data)" onclick="hxPautasAbrir('dp', {colab: {{ colaborador.pk }}, data: '{{ dia.data|date:'Y-m-d' }}'})" style="cursor:pointer;font-size:9px;padding:1px 3px;border-radius:999px;background:#eef2ff;color:#3730a3;border:1px solid #c7d2fe;font-weight:700;line-height:1.2;white-space:nowrap;">DP</button>
```

**(b)** Retirar a consulta ao universo e sua saída autorizada. RED esperado em `test_o121_gerar_txt_nao_fecha.py:1145,1169,1178`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2320,12 +2320,6 @@
         lavrados, barrados = recalcular_fechamento_mes(
             _m, _a, colaborador_ids=[colaborador.pk], motivo_exportada=motivo,
             propagar_falha=True, retornar_barrados=True)
-        if (not lavrados and ato_humano
-                and not universo_da_competencia(_m, _a, colaborador.empresa_id).filter(pk=colaborador.pk).exists()):
-            _log.getLogger(__name__).info(
-                'fechamento por evento: colab=%s fora do universo da competencia=%02d/%s motivo=%s',
-                colaborador.pk, _m, _a, motivo)
-            return
         if not lavrados and (ato_humano or barrados.get(colaborador.pk) != 'competencia_entregue'):
             raise RuntimeError('evento %s sem lavra: colab=%s competencia=%02d/%s veto=%s'
                                % (motivo, colaborador.pk, _m, _a, barrados.get(colaborador.pk)))
```

**(c)** Aceitar qualquer zero lavras no ato humano. RED esperado em `test_o121_gerar_txt_nao_fecha.py:1226`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2320,8 +2320,7 @@
         lavrados, barrados = recalcular_fechamento_mes(
             _m, _a, colaborador_ids=[colaborador.pk], motivo_exportada=motivo,
             propagar_falha=True, retornar_barrados=True)
-        if (not lavrados and ato_humano
-                and not universo_da_competencia(_m, _a, colaborador.empresa_id).filter(pk=colaborador.pk).exists()):
+        if not lavrados and ato_humano:
             _log.getLogger(__name__).info(
                 'fechamento por evento: colab=%s fora do universo da competencia=%02d/%s motivo=%s',
                 colaborador.pk, _m, _a, motivo)
```

**(d)** Deixar escapar `RuntimeError`. RED esperado nas duas rotas em `test_o121_gerar_txt_nao_fecha.py:1220`.

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -817,7 +817,7 @@
             valor_depois={'batida_id': batida_s.pk, 'chamados_fechados': n_fechados})
         try:
             _relavrar_justificativa_avulsa(j, entregues, motivo='saída materializada #%s' % j.pk)
-        except (RuntimeError, ValueError) as erro:
+        except ValueError as erro:
             _tx.set_rollback(True)
             return (False, None, str(erro), 'form')
 
```

**(e)** Deixar escapar `ValueError`. RED esperado nas duas rotas em `test_o121_gerar_txt_nao_fecha.py:1223`.

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -817,7 +817,7 @@
             valor_depois={'batida_id': batida_s.pk, 'chamados_fechados': n_fechados})
         try:
             _relavrar_justificativa_avulsa(j, entregues, motivo='saída materializada #%s' % j.pk)
-        except (RuntimeError, ValueError) as erro:
+        except RuntimeError as erro:
             _tx.set_rollback(True)
             return (False, None, str(erro), 'form')
 
```

**(f)** Retornar a recusa permitindo a gravação parcial. RED esperado na comparação da foto após o POST avulso em `test_o121_gerar_txt_nao_fecha.py:1216`.

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -818,7 +818,6 @@
         try:
             _relavrar_justificativa_avulsa(j, entregues, motivo='saída materializada #%s' % j.pk)
         except (RuntimeError, ValueError) as erro:
-            _tx.set_rollback(True)
             return (False, None, str(erro), 'form')
 
     return (True, None, f'Saida materializada para {j.colaborador.nome} em {hora_local(ts_saida, "%d/%m/%Y %H:%M")}. {n_fechados} chamado(s) fechado(s).', 'fila')
```

## 22/12 09:04 · sessao 232cdb55e125 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: conferir concorrencia lote/evento e colher volta completa e DIFF 10/11/12 | onde: app/ponto/services/fechamento.py:867

**O bloqueio é a possibilidade de o lote gravar dinheiro usando uma última batida que já foi alterada por outro ato.** É uma dúvida concreta de concorrência, abrangida pelo PRINCÍPIO. A reprodução concorrente está [nao verificado]. `CLAUDE.md:166-171`, `app/ponto/services/fechamento.py:861-886`.

### 1. Escopo do aval

**Dentro do ! do item (3).** O motor declara o atributo e entrega o argumento ao pareador existente. O cadastro do memo e sua alimentação externa respeitam o desenho autorizado. O pareamento auxiliar continua sem receber o fato, conforme determinado pelo aval. `app/ponto/motor_calculo_v2.py:563,849,991`, `app/ponto/calculador/nucleo.py:410`, `app/ponto/services/fechamento.py:345-348`.

### 2. Escritores e leitores

- O escritor do atributo é `apurar_por_fatia`, depois de construir cada motor. `app/ponto/services/fechamento.py:342-348`.
- Os produtores financeiros são o lote da folha e o provedor do espelho. Ambos consultam `Max('timestamp')` por colaborador, sem limite de competência, incluindo pendentes e excluindo retratadas. `app/ponto/turnos.py:2993-3033`, `app/ponto/services/fechamento.py:863-868,1010`, `app/ponto/services/espelho.py:1227-1233`.
- O consumidor efetivo é a O95, que compara instantes e exige uma marca estritamente posterior à saída absorvida. O juiz do histórico já recebe esse mesmo fato, respeitando a versão histórica consultada. `app/ponto/turnos.py:1141-1174,3164-3174,3225-3226`.
- Os timestamps do banco são compatíveis com o contrato aware. `app/ponto/models.py:28`, `app/config/settings/base.py:96`.

### 3. Paridade entre as portas

Folha e espelho compartilham a alimentação por fatia. TXT, tela, PDF e app alcançam essas autoridades. `app/ponto/services/fechamento.py:1008-1010`, `app/ponto/services/espelho.py:1231-1233,1309`, `app/folha/views.py:203-210`, `app/ponto/views.py:162`, `app/relatorios/pdf_espelho.py:240-243`, `app/api/views.py:1314`.

**A paridade integral ainda depende do momento da leitura.** O TXT consulta o contador de abertos gravado, e o cartão pode consumir DiaPago previamente lavrado. `app/folha/views.py:208`, `app/relatorios/cartao_pela_celula.py:337-386`.

Há montadores externos sem o fato, incluindo órfãs, espelho sem vigência e esmeril. Este último inclusive persiste seu retrato e alimenta pautas. Uma divergência em minutos nesses caminhos está [nao verificado]. `app/ponto/services/fechamento.py:1071-1083`, `app/ponto/services/espelho.py:1249-1252`, `app/ponto/services/esmeril_espelho.py:193-217,367-375`.

### 4. Provedores e atos de alteração

Em execução sequencial, o lote consulta uma vez quando surge a primeira necessidade. A captura do PK na lambda protege contra troca de pessoa. O cache do espelho nasce a cada chamada da autoridade. `app/ponto/services/fechamento.py:861-868,1010`, `app/ponto/services/espelho.py:1225-1233`.

Criação, retratação e exclusão entregam ao recálculo os dias afetados. O juiz compara as assinaturas do histórico anterior e posterior, podendo incluir uma jornada de outra competência. A revisão restaura e recalcula no próprio ato. `app/ponto/registro_batida.py:225-229,380-389,417-420,439-447`, `app/ponto/turnos.py:3255-3295`, `app/ponto/services/fechamento.py:2259-2301`.

**B1 — Concorrência no lote.** O seguinte entrelaçamento é permitido pelo código:

1. A pergunta do colaborador A carrega o máximo também de B.
2. B grava uma posterior fora da janela da competência. Seu evento recalcula o dia anterior.
3. O lote chega a B, reutiliza o máximo antigo e pode sobrescrever o mensal com o número anterior ao evento.

A carga dos máximos precede a leitura individual de batidas. A proteção específica de escrita da competência guardada não serializa esse cálculo nas comps 10/11/12. O botão de recálculo alcança diretamente esse escritor. `app/ponto/services/fechamento.py:861-886,1010,1121-1154,1402,1430`, `app/ponto/views.py:1278`.

Com a figura do col43, a diferença potencial é de aproximadamente 236,30 minutos. A retratação da única posterior permite o movimento inverso. A reprodução desse entrelaçamento por porta está [nao verificado]. `app/ponto/tests/test_ultimo_dia_da_competencia.py:132-140,183-187`.

### 5. Guardas temporais

| Caso | Julgamento |
|---|---|
| Última marca E | Permanece aberto. `app/ponto/turnos.py:1156-1160` |
| Almoço sem posterior | Permanece aberto. `app/ponto/tests/test_ultimo_dia_da_competencia.py:178-181` |
| Último dia de contrato sem posterior | Permanece aberto. `app/ponto/tests/test_ultimo_dia_da_competencia.py:261-268` |
| Posterior meses depois | Confirma a saída antiga, respeitados o piso e o teto existentes. `app/ponto/turnos.py:1158-1174` |
| Noturno com saída em D+1 | Pertence à jornada iniciada na competência. Teste exige 720 minutos. `app/ponto/tests/test_ultimo_dia_da_competencia.py:237-252` |

Incidência real de posterior distante envolvendo novo contrato está [nao verificado].

### 6. Saldo do pareamento auxiliar

- **L-084 do dia.** Se as duas pontas do dia estiverem afastadas mais de três horas e o último turno auxiliar continuar aberto, falta a saída para reconhecer o deslocamento. Um par intermediário pode sofrer recorte de HE indevido. Na figura do col924, em dia trabalhado com janela ativa, a entrada 14:11:16 está 28min44s antes do marco 14:40. Esse minuto pode ficar fora do pagamento pela ausência do julgamento completo do dia. A variante trabalhada está [nao verificado]. `app/ponto/motor_calculo_v2.py:1830-1866,1957-1966`, `app/ponto/janela_he.py:107-139`.
- **Teto da pontualidade.** O auxiliar aberto impede a dedução da duração cadastrada da pausa batida. Se as demais condições de elegibilidade forem satisfeitas, o teto fica maior em até essa duração, permitindo desconto excessivo de atraso ou saída antecipada. Produtor efetivo dessa combinação no recorte está [nao verificado]. `app/ponto/motor_calculo_v2.py:1155-1203,1382-1414`.
- **Pré-assinalação.** O leitor exige um único turno auxiliar sem pares de pausa e uma ata fechada com pontas coincidentes. No E–S simples, transformar a última S em borda não cria um par S–E. A simples ausência do fato no auxiliar, portanto, não demonstra diferença de pausa. Um caso efetivo envolvendo mudança dos pares marcados está [nao verificado]. `app/ponto/motor_calculo_v2.py:2185-2218`, `app/ponto/turnos.py:781-868`.

### 7. Testes e mutantes [nao verificado]

Os testes entram pelo escritor mensal **em modo leitura** e pela autoridade do espelho, comparando minutos e horas mensais. As marcas são semeadas com `bulk_create`, deixando a reatividade dos atos fora dessa bateria. `app/ponto/tests/test_ultimo_dia_da_competencia.py:77-98,109-118`.

O placar fornecido informa os seguintes resultados.

| Mutante | Motivo da queda |
|---|---|
| RED, M_a, M_e | Minutos dos casos de origem e da borda interna. `app/ponto/tests/test_ultimo_dia_da_competencia.py:132-176` |
| M_b | Posterior retratada. `app/ponto/tests/test_ultimo_dia_da_competencia.py:183-187` |
| M_c | Fechamento indevido sem posterior e perda da consulta esperada. `app/ponto/tests/test_ultimo_dia_da_competencia.py:151-161,178-193,261-268` |
| M_d | Primeira fatia privada do fato. `app/ponto/tests/test_ultimo_dia_da_competencia.py:163-176` |
| M_f | Quantidade de consultas. `app/ponto/tests/test_ultimo_dia_da_competencia.py:151-161` |
| M_g | Mistura entre colaboradores. `app/ponto/tests/test_ultimo_dia_da_competencia.py:189-193` |
| M_h | Teto de duração. `app/ponto/tests/test_ultimo_dia_da_competencia.py:208-220` |

M_f tem finalidade de desempenho. M_c também alcança a asserção de desempenho. O placar não traz os tracebacks das asserções efetivamente atingidas [nao verificado].

### 8. Os 630 e 570 minutos de x_6

O diagnóstico permite explicar os dois números.

- **Aberto, dia trabalhado:** R3 recupera o par E–S até a última saída e transporta seus 630 minutos trabalhados. A indenização de intra calculada no período temporário não é transportada para o período aberto. `app/ponto/turnos.py:592-604`, `app/ponto/motor_calculo_v2.py:2962-2989`.
- **Fechado:** o período passa pelo cálculo integral de intrajornada. Os 630 minutos continuam sendo trabalhados, mas 60 minutos de intra suprimida saem da HE100 de feriado pela regra `FERIADO-SEM-LIMITE-DO-SUPRIMIDO`. Restam 570 na rubrica de dobra. `app/ponto/motor_calculo_v2.py:3679-3692,783-822`, `app/ponto/services/dia_pago.py:139-158`.

Em x_6 a guarda impede justamente esse fechamento, pois 630 ultrapassam o teto de 600 minutos. `app/ponto/turnos.py:73-90,1168-1170`, `app/ponto/tests/test_ultimo_dia_da_competencia.py:208-220`.

**Contraexemplo adicional para medir:** na montagem A de x_6, deslocar a E de 01:30 para 02:30. Com as demais condições preservadas, o par de 570 minutos passa a caber no teto. A expectativa aritmética é HE100 de 570 quando aberto e 510 quando fechado, com 60 de intra indenizada. Esse resultado pela porta e sua ocorrência real estão [nao verificado]. `app/ponto/motor_calculo_v2.py:2973-2989,3679-3692,783-822`.

### 9. Dinheiro, competência guardada e conclusão

A guarda da 09 permanece vigente. O diff não contém ordem de recálculo de competência. `app/ponto/services/fechamento.py:39-53,870-874,1123-1153`, `x_1_diff.patch`.

A mudança de contador desacompanhada de minutos está autorizada pelo V3. Os deltas finais de 10, 11 e 12, por rubrica e dia, estão [nao verificado]. `x_2_aval.txt:10`.

**Fila 3**

1. Saldo do pareamento auxiliar, com medida em minutos e ! próprio. `app/ponto/motor_calculo_v2.py:991`.
2. Montadores externos e retratos persistidos que permanecem sem alimentação do fato. `app/ponto/services/esmeril_espelho.py:193-217,375`.
3. Medida do dia trabalhado dentro do teto, incluindo intra indenizada e HE100. `app/ponto/motor_calculo_v2.py:3679-3692`.

**Próximo portão:** resolver B1, colher a volta completa e julgar o DIFF exigido pelo Pronto literal do V3. `CLAUDE.md:166-177`, `x_2_aval.txt:10`.

Ressalva da inspeção. Fiz somente leitura, mas excedi a dieta na janela iniciada em `app/ponto/turnos.py:430` e houve sobreposição de janelas em `app/ponto/services/fechamento.py:1121`.

## 22/12 08:59 · sessao acf63207f093 · O121 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 4 | proximo: decidir os achados pelo PRINCIPIO e colher os 78 mutantes | onde: app/ponto/views.py:3632

**Limite do laudo.** O material recebido termina durante x_2. Os anexos x_3 a x_6 estão ausentes, assim como os metadados Git da cópia. A conferência literal dos laudos, dos commits e dos resultados da pista fica [nao verificado]. [nao verificado]

### 1. Os quatro bloqueios da t9

A identificação dos quatro está registrada em `app/docs/RELATO.md:1097`.

| Achado | Destino nesta árvore | Contraexemplo examinado |
|---|---|---|
| D33 | Corrigido para execução sequencial | Invalidar o previsto de competência com TXT e tranca preserva o carimbo. `app/ponto/services/fechamento.py:2081`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:306` |
| D37 | Corrigido | Cron encontra foto faltante em competência entregue e preserva inclusive a origem das fotos existentes. `app/escala/folgas.py:295`, `app/escala/folgas.py:328`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:329` |
| D38 | Correção parcial | A recusa da relavra de Trabalhou e Flip chega ao envelope. A saída retroativa ainda tem uma exceção que escapa. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:892`, `app/ponto/views.py:3376` |
| D39 | Correção parcial | O calendário consulta os fechos do ato avulso para habilitar a seleção em lote. São autorizações diferentes. `app/colaboradores/services/calendario.py:201`, `app/ponto/views.py:3632` |

D34, D35, D36 e D40, individualmente, ficam [nao verificado]. O registro disponível confirma o adiamento de Central, vínculo e cobrança para a fatia 2/3 e do calendário parcial para a 3/3. `app/docs/RELATO.md:1088`

### 2. Bloqueios encontrados

**B1 — D39 permanece na seleção em lote.**

A grade habilita o checkbox pela previsão de Trabalhou avulso. O formulário coletivo oferece Trabalhou, Faltas e Justificados. `app/templates/colaboradores/partials/_calendario_grade.html:156`, `app/templates/ponto/partials/_veredito_lote_barra.html:3`

Contraexemplo pela porta HTTP:

- Dois dias furados da mesma pessoa, competência com TXT, mensal aprovado e sem os três fechos. A previsão avulsa pode habilitar ambos.
- O admin seleciona os dois. O POST desliga `ato_humano` pela quantidade de datas.
- A criação de uma marca faltante encontra a F6 do mensal aprovado e recusa.

`app/ponto/services/fechamento.py:2065`, `app/ponto/views.py:3632`, `app/ponto/services/veredito_celula.py:588`, `app/ponto/registro_batida.py:205`

O inverso também existe. Um veto exclusivo de Trabalhou retira o checkbox que servia ao lote de Faltas e Justificados. `app/templates/colaboradores/partials/_calendario_grade.html:157`

A execução do contraexemplo está [nao verificado].

**B2 — D38 permanece na saída retroativa.**

`materializar_saida_dp` agora exige relavra síncrona quando há TXT. O escritor mensal pode devolver zero pessoas processadas, situação convertida em `RuntimeError`. A view chama o serviço diretamente, sem converter essa exceção em resposta de recusa. `app/ponto/services/justificativa.py:344`, `app/ponto/services/justificativa.py:818`, `app/ponto/services/fechamento.py:2323`, `app/ponto/views.py:3376`

Contraexemplo pela porta real. Com corte 21, colaborador desligado em 20/11, justificativa do turno de 20/11, saída em 21/11 e TXT de dezembro vigente. A pessoa está fora do universo mensal de dezembro. A tentativa pode chegar à relavra sem pessoa processada, desfazer o atomic e escapar do envelope. `app/ponto/urls.py:44`, `app/ponto/services/fechamento.py:554`, `app/ponto/services/fechamento.py:752`

Execução e existência desse caso no acervo [nao verificado].

**B3 — A publicação do holerite pode atravessar a guarda do ato.**

A abertura avulsa trava a Empresa e consulta o holerite publicado. A publicação efetiva trava a linha de `LoteHolerite`. O mensal subsequente reconfirma a GUARDA_COMPETENCIA, enquanto a publicação usa outro caminho de trava. `app/folha/export.py:599`, `app/ponto/services/fechamento.py:2039`, `app/holerite/management/commands/processar_lote_holerite.py:124`, `app/ponto/services/fechamento.py:1106`

Contraexemplo concorrente. Publicação termina entre a última consulta do holerite e a gravação mensal do Flip avulso. O mensal pode ser alterado depois da publicação. `app/ponto/services/flip_batida.py:96`

A corrida em banco está [nao verificado]. A dúvida sobre escrita em competência protegida entra no PRINCIPIO de `CLAUDE.md:166`.

### 3. Portas abertas, fechadas e alcance do ato

O TXT vigente deixa de impedir os atos avulsos alcançados pela nova composição. Ela preserva holerite próprio e, havendo TXT no ato, tranca e GUARDA_COMPETENCIA. `app/ponto/services/fechamento.py:2012`

- **Ainda fecha pelo TXT:** Central dos retidos, validação legada de intervalo e regeneração automática. `app/folha/fora_da_folha.py:61`, `app/chamados/services/materializacao.py:890`, `app/ponto/portas/celula.py:248`.
- **Ainda escreve sob autorização histórica:** Plano de Folgas usa `apesar_da_lavra`, inclusive para relavra da célula guardada. O dinheiro guardado recebe cálculo somente em leitura e Pauta DP. `app/escala/folgas.py:574`, `app/escala/folgas.py:1045`, `app/escala/tests/test_folga_alcanca_o_dia.py:267`.
- **Tranca sem TXT:** folga genérica e feriado continuam admitindo certos atos O44. O Resolver consulta adicionalmente a tranca do acervo. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:567`, `app/ponto/tests/test_kaua_feriado_pela_tela.py:224`, `app/ponto/services/veredito_celula.py:281`.

A relavra mensal explícita utiliza `colaborador_ids=[colaborador.pk]`. Pode alcançar outras competências da mesma pessoa na virada do turno, além dos dias afetados pelo pareamento. `app/ponto/services/fechamento.py:2321`, `app/ponto/services/veredito_celula.py:650`, `app/ponto/services/flip_batida.py:100`

A troca de calendário também alcança o mês civil corrente, o próximo e células futuras existentes, com tratamento próprio dos períodos preservados. `app/escala/folgas.py:102`, `app/escala/folgas.py:833`

### 4. Escritores e leitores dos campos

| Campo ou significado | Autoridade e consumidores |
|---|---|
| TXT vigente | `ExportacaoDominio.registrar`, konsumido por K6 e pela classificação de entrega. `app/folha/models.py:174`, `app/folha/export.py:668` |
| Tranca | `PeriodoFechado.reaberto_em` pela porta de trancar/reabrir, lido por K7 e pela composição avulsa. `app/ponto/services/fechamento.py:1759`, `:1823`, `:2050` |
| Holerite publicado | Carimbo do lote, consultado por pessoa e competência. `app/holerite/management/commands/processar_lote_holerite.py:131`, `app/folha/export.py:734` |
| Status mensal | `aprovado` e `exportado` são valores consumidos por F6. `app/ponto/services/fechamento.py:1621`, `app/ponto/janelas.py:102` |
| Batida e seu tipo | Escritores `registrar_batida` e `anotar`. Pareador, cartório e mensal consomem o universo apurável. `app/ponto/registro_batida.py:171`, `:330`, `app/ponto/turnos.py:2997` |
| Folga, DNA e lavra | `FolgaDia`, portas de célula e cartório. Os leitores usam vínculo, precedência e ata. `app/escala/folgas.py:491`, `app/ponto/portas/celula.py:689`, `:1697`, `app/docs/JUIZES.md:129` |
| Previsto e gravado | `invalidar_previsto`, `recalcular_fechamento_mes` e `retratar_exportada`. `app/ponto/services/fechamento.py:2081`, `:648`, `app/ponto/services/dia_pago.py:491` |

Os significados de F6, K6, K7 e K9 continuam distintos. O dia do turno vem da pergunta ou do pareador. O instante vira dia civil local antes de determinar a competência. `app/ponto/janelas.py:87`, `app/folha/export.py:709`, `app/chamados/juizes.py:346`, `app/ponto/services/fechamento.py:1935`

### 5. Semente da carga do calendário

**Equivalência em fotografia estável, confirmada pelo código.**

- Universo: todas as batidas apuráveis da própria pessoa.
- Corte: `timestamp <= agora`.
- Ordem: `(timestamp, pk)`.
- Histórico integral: guardado separadamente do histórico cortado.

`app/colaboradores/services/calendario.py:439`, `app/ponto/turnos.py:2997`, `:3163`

O teste compara a carga semeada com a consulta original, inclusive marca posterior, retratada, marca no limite e economia de uma consulta. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1321`

A resposta pode divergir se uma batida nascer, mudar ou for retratada entre as leituras. É uma janela de concorrência cuja ocorrência está [nao verificado].

A geradora alheia do dia anterior ao pad ganhou índice próprio e teste comparativo com o avulso. `app/ponto/turnos.py:3329`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1240`

### 6. Junção e portões

O código contém a simulação da RESOLVER-F1, a recusa de reuso indevido e a relavra avulsa da O121. `app/ponto/services/veredito_celula.py:388`, `:598`, `:650`

O teto do calendário permanece 55 consultas. A catraca dos escritores de foto passou a conferir também os chamadores internos. `app/core/tests/test_selo_performance.py:260`, `app/escala/tests/test_foto_folga_continua.py:267`

A comparação integral de asserções com os dois pais da junção e a confirmação dos portões ficam [nao verificado].

### 7. Fila identificável nesta leitura

1. Central, vínculo e cobrança humana, fatia 2/3. `app/docs/RELATO.md:1088`
2. Calendário parcial, fatia 3/3. `app/docs/RELATO.md:1088`
3. Divergência singular/plural da geradora alheia na alimentação histórica do Flip. O estoque atual desse caso está [nao verificado]. `app/docs/BACKLOG.md:1096`, `app/colaboradores/services/calendario.py:167`
4. Conferir a relavra das duas competências na validação de horário overnight. A conclusão explícita relavra a competência do turno, enquanto o escritor da batida agenda os demais dias julgados. `app/ponto/services/veredito_celula.py:287`, `app/ponto/registro_batida.py:267`

### 8. Dinheiro e escrita silenciosa

O positivo principal conserva a pessoa alheia e o conteúdo/hash do TXT anterior, enquanto modifica mensal e DiaPago da pessoa corrigida. O teste exige uma segunda exportação com os novos elegíveis. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:497`

O risco material encontrado é B3. Sua manifestação em dinheiro real está [nao verificado].

### 9. MESMA CLASSE?

- **B1, sim.** D39, «oferta diferente da escrita». `app/docs/RELATO.md:1097`
- **B2, sim.** D38, «recusa que some da resposta». `app/docs/RELATO.md:1097`
- **B3, comparação literal [nao verificado].** É uma questão de serialização da escrita com o fecho, abrangida pelo PRINCIPIO. `CLAUDE.md:166`

Os trechos integrais do laudo anterior e o resultado dos 78 mutantes permanecem [nao verificado].

## 22/12 08:51 · sessao c98ee9760a2c · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar teste e mutante | onde: app/ponto/tests/test_ultimo_dia_da_competencia.py:212

- D1 aplicada com `trabalha=False` e comentário explicativo. [nao verificado]
- Sintaxe e `git diff --check` OK. Alteração restrita a `app/ponto/tests/test_ultimo_dia_da_competencia.py:211-212`.
- Mutante: remover o bloco `if dur_s > teto_s` em `app/ponto/turnos.py:1168-1170`. Pelo anexo x_2, a asserção deve falhar com 570 minutos.
- RED informado da BASE: `0 != 630.0`. Execução do teste e do mutante [nao verificado]. A máquina não possui banco. [nao verificado]

## 22/12 08:41 · sessao 2903bc0c6b59 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar os seis testes e os mutantes | onde: app/ponto/tests/test_ultimo_dia_da_competencia.py:208

**Ud2 construída.**

- D1 — imports movidos para dentro dos provedores. `app/ponto/services/fechamento.py:866` e `app/ponto/services/espelho.py:1228`.
- D2 — montagem corrigida com duração de 630 minutos, teto de 600 e saída absorvida como pausa. As asserções foram preservadas. `app/ponto/tests/test_ultimo_dia_da_competencia.py:208`.

**Conferência local**

- Quatro testes passaram após reproduzirem o ImportError da base. `app/ponto/tests/test_razao_sobra_fechamento.py:161`.
- Sonda isolada do pareador confirmou turno aberto e saída absorvida. `app/ponto/turnos.py:1168`.
- Quinto teste bloqueado pela ausência de `django.db`. `app/chamados/veredito_lavrado.py:90`.
- Teste integrado do teto e certificação dos mutantes [nao verificado]. [nao verificado]

**Mutante (h)**

Diff conferido com `git apply --check`. A remoção da guarda deve fechar o turno e derrubar `test_acima_do_teto_da_jornada`, em `app/ponto/tests/test_ultimo_dia_da_competencia.py:219`.

```diff
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1165,9 +1165,6 @@
             _declara_degenerado(t.entrada, _last)
             out.append(t)
             continue
-        if dur_s > teto_s:
-            out.append(t)
-            continue
         out.append(t._replace(
             saida=_last, aberto=False,
             cross_meianoite=data_local(_last.timestamp) != t.data_turno))
```

Os diffs dos mutantes (a)–(g) não vieram nos anexos. Sua aplicabilidade permanece [nao verificado].

Diff da ud2 restrito aos três arquivos autorizados.

## 22/12 08:29 · sessao c9e6536604dc · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED, mutantes, suite e DIFF 10/11/12 | onde: app/ponto/services/fechamento.py:345

**Entrega ud1 construída.** [r.md completo](</tmp/tmp.yLFAYdzF6O/r.md>).

## Stat

```text
app/ponto/calculador/nucleo.py                    |   1 +
app/ponto/motor_calculo_v2.py                    |   4 +++-
app/ponto/services/espelho.py                    |  10 ++++++++--
app/ponto/services/fechamento.py                 |  21 +++++++++++++++++++--
app/ponto/turnos.py                              |   9 +++++++++
app/ponto/tests/test_ultimo_dia_da_competencia.py | 280 + (novo)

6 files changed, 320 insertions(+), 5 deletions(-)
```

## Decisões

| Decisão | Implementação |
|---|---|
| D1 | Kwarg e anotação sem valor. `app/ponto/motor_calculo_v2.py:563,849` |
| D2 | Escritor único por fatia, precedido de `exige_memos`. `app/ponto/services/fechamento.py:345-348` |
| D3 | Memo `sob_demanda`. `app/ponto/calculador/nucleo.py:410` |
| D4 | Agregação pelo universo apurável. `app/ponto/turnos.py:3027-3033` |
| D5 | Lote preguiçoso na folha e cache individual no espelho. `app/ponto/services/fechamento.py:860-870,1010`, `app/ponto/services/espelho.py:1227-1232` |
| D6 | Argumento opcional, órfã e sem vigência pelos caminhos existentes. `app/ponto/services/fechamento.py:345,1073`, `app/ponto/services/espelho.py:1247` |
| D7 | Contagens AST de `.date()` e `parear_turnos` preservadas. `app/ponto/services/fechamento.py:1007-1010`, `app/ponto/motor_calculo_v2.py:559-563` |
| D8 | Testes pelas portas de produção. `app/ponto/tests/test_ultimo_dia_da_competencia.py:92-98` |
| D9 | Guarda vigente preservada. `app/ponto/services/fechamento.py:39-53` |

## RED e controles

Os 15 testes estão em `app/ponto/tests/test_ultimo_dia_da_competencia.py`.

| Caso | Expectativa | Linha |
|---|---|---:|
| col43 | 236,30 min | 132 |
| col924 | 442,84 min | 142 |
| Lote | Dois casos corretos, uma agregação | 151 |
| Borda interna | 236,30 min na primeira fatia | 163 |
| Almoço sem posterior | Aberto | 178 |
| Posterior retratada | Aberto | 183 |
| Posterior de outro colaborador | Aberto | 189 |
| Pausa com volta | 480 min e zero agregações | 195 |
| Acima do teto | Aberto | 208 |
| Par degenerado | Aberto | 220 |
| Meio do mês | 236,30 min | 226 |
| Noturno de fim | 720 min | 235 |
| Turno de fim+1 | Zero | 252 |
| Último dia do contrato | Aberto | 259 |
| Segunda rodada | Idêntica à primeira | 268 |

Adotei tolerância de um segundo na medida bruta, pois os horários fornecidos do col924 somam 442,85 min, enquanto a sonda publica 442,84 min. `app/ponto/tests/test_ultimo_dia_da_competencia.py:109-118`.

## Mutantes individuais

Todos partem da cura. Resultados esperados, execução **[nao verificado]**.

**(a) Retirar o kwarg.** RED dos casos de origem, linhas 132 e 142 do teste novo. [nao verificado]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -559,8 +559,7 @@
     return parear_turnos(batidas, marcos_intervalo=_mi, marcos_borda=_mb, marcos_por_dia=_mpd,
                          intra_max_s=motor.AUT_INTRA_MAX_S,
                          cont_max_s=motor.AUT_CONT_MAX_S,
-                         papel_por_minuto=_papel,
-                         ultima_batida=getattr(motor, 'ultima_batida', None))
+                         papel_por_minuto=_papel)
 
 
 def _periodos_via_autoridade(motor, batidas):
```

**(b) Universo cru.** A posterior retratada fecha indevidamente o turno, linha 183.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -3027,8 +3027,9 @@
 def ultimas_batidas_apuraveis(colaborador_ids):
     """Ultimo instante apuravel de cada colaborador do lote, sem corte de janela."""
     from django.db.models import Max
-
-    linhas = (batidas_apuraveis(None).filter(colaborador_id__in=colaborador_ids)
+    from ponto.models import Batida
+
+    linhas = (Batida.objects.filter(colaborador_id__in=colaborador_ids)
               .order_by().values('colaborador_id').annotate(ultima=Max('timestamp')))
     return {linha['colaborador_id']: linha['ultima'] for linha in linhas}
 
```

**(c) Agora como fato posterior.** Fecha indevidamente o almoço, linha 178.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -345,7 +345,7 @@
             if ultima_batida is not None:
                 from ponto.calculador.nucleo import exige_memos as _exige_memos
                 _exige_memos(motor)
-                motor.ultima_batida = ultima_batida
+                motor.ultima_batida = timezone.now()
             from core.regua_cct import impressao_da_regua as _impressao_da_regua
             _carimbo_regua = _impressao_da_regua(motor)
             from core.regua_cct import fonte_da_regua as _fonte_da_regua
```

**(d) Alimentar somente a última fatia.** Perde os minutos da primeira fatia, linha 163.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -342,7 +342,7 @@
         from escala.alimentacao import celulas_do_ato as _celulas_do_ato
         with _celulas_do_ato(escalas, ini, fim, celulas):
             motor = montar_motor(esc, fatia_ini, fatia_fim)
-            if ultima_batida is not None:
+            if ultima_batida is not None and esc is escalas[-1]:
                 from ponto.calculador.nucleo import exige_memos as _exige_memos
                 _exige_memos(motor)
                 motor.ultima_batida = ultima_batida
```

**(e) Alimentar somente a folha.** Divergência do espelho nos casos de origem, linhas 132 e 142.

```diff
--- a/app/ponto/services/espelho.py
+++ b/app/ponto/services/espelho.py
@@ -1229,7 +1229,7 @@
 
         _ap = _apurar_por_fatia(colaborador, ini, fim, batidas, _escalas, _celulas, _montar_motor,
                                 competencia=competencia, celulas_da_geometria=_celulas_da_geometria,
-                                carregar_bordas_da_geometria=True, ultima_batida=_ultima_batida)
+                                carregar_bordas_da_geometria=True)
         resultado, motor = _ap.resultado, _ap.motor
         regua_por_fatia = _ap.regua_por_fatia
         contexto_por_periodo_ft = _ap.contexto_por_periodo_ft
```

**(f) Consulta por pessoa.** Duas agregações em lugar de uma, linha 151.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -858,14 +858,8 @@
     # Recusas da lavra do oráculo por colaborador/competência. Um dia BUG-144 basta para recusar a lavra (R1).
     tentativas_oraculo = recusas_oraculo = falhas_tecnicas_oraculo = 0
     from ponto.turnos import ultimas_batidas_apuraveis
-    # A primeira pergunta do pareador carrega o lote; o laco ja avaliou o queryset.
-    _ultimas_batidas_lote = None
-
     def _ultima_batida_do_colab(colaborador_id):
-        nonlocal _ultimas_batidas_lote
-        if _ultimas_batidas_lote is None:
-            _ultimas_batidas_lote = ultimas_batidas_apuraveis([c.pk for c in colabs_do_laco])
-        return _ultimas_batidas_lote.get(colaborador_id)
+        return ultimas_batidas_apuraveis([colaborador_id]).get(colaborador_id)
 
     for colab in colabs_do_laco:
         if colab.empresa_id in empresas_guardadas_na_escrita:
```

**(g) Usar a última batida de outra pessoa do lote.** Fecha indevidamente o turno do col43, linha 189.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -865,7 +865,7 @@
         nonlocal _ultimas_batidas_lote
         if _ultimas_batidas_lote is None:
             _ultimas_batidas_lote = ultimas_batidas_apuraveis([c.pk for c in colabs_do_laco])
-        return _ultimas_batidas_lote.get(colaborador_id)
+        return max(_ultimas_batidas_lote.values(), default=None)
 
     for colab in colabs_do_laco:
         if colab.empresa_id in empresas_guardadas_na_escrita:
```

## Recorte

- `ponto.tests.test_ultimo_dia_da_competencia`.
- Contrato e composição — `test_s5b_porta_unica`, `test_composicao_de_fatias_e_total`, `test_contract_no_batida_date`, `test_medida_turno_do_par`, `test_tripwire_b5j_universo_de_apuracao`.
- Geometria e dinheiro — `test_o142_turno_invariante_na_janela`, `test_o316_par_de_um_minuto_nao_e_par`, `test_dupla_contagem_dia20`, `test_feriado_um_juiz`, `test_feriado_um_juiz_porta`, `test_selo_turnos_abertos_gravados`.
- Performance — `test_selo_chokepoint_escrita`, `test_selo_performance`, `test_e4cal_l1_calendario_le_o_d4`.

Referências dos módulos e do censo registradas no [r.md](</tmp/tmp.yLFAYdzF6O/r.md>).

## Verificação

Sintaxe das seis fontes compilada em memória. `git diff --check` sem ocorrência. Os sete diffs de mutação também passaram pela análise de sintaxe.

RED na BASE, execução dos testes, morte dos mutantes, suíte, tetos efetivos e DIFF por minuto e rubrica das competências 10/11/12 **[nao verificado]**. Certificação reservada à sessão. [nao verificado]

Houve truncamento da saída inicial de leitura, com pequena sobreposição nas janelas retomadas de `fechamento.py`.

## Mensagem de commit sugerida [nao verificado]

```text
DIA-DA-BATIDA-JUIZ-UNICO ud1: alimentar fato posterior em cada fatia

LEI-AKITA: origem=motor_calculo_v2.py::turnos_via_autoridade, testemunha=turnos.py::parear_turnos, RED=test_ultimo_dia_da_competencia.py, quem-mais-le=motores e composição por fatia, folha/TXT, espelho/tela/PDF/app, ficha/calendário, rescisão, autorização e retratos de HE/CXR, eventos e comandos de recálculo, leitores do gravado pelo censo, juizes novos=0, padrao=juiz unico
```

_6484 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
