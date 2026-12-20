# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 18:41** · publicado em **20/12/2026 18:41** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 18:41 · sessao 5a62feb83726 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: diverge | proximo: compatibilizar o FIFO com a precedência vigente e fechar o desenho pela PARADA 5 | onde: app/docs/CORTES.md:638

## 1. FATOS

**Confere quanto aos dois acessos diretos.**

- `bin/trava_teste.sh:21,35-36` abre a trava global e disputa a vez com `flock -w`.
- `bin/handoff_sessao.sh:263-274` tenta adquirir a mesma trava sem esperar, executa `true` e a libera.
- Os hooks PreCompact manual e automático chamam o handoff. `.claude/settings.json:20,29`.
- O selo do handoff também executa o script real e suas cópias, atingindo indiretamente a trava global. `bin/tests/test_handoff_sessao.sh:173,249-262`.

**A espiada pode furar a vez.** Existe uma janela em que o `flock -n` pode adquirir a trava antes de um esperante. O dispositivo atual carece de ordenação explícita por chegada. `bin/handoff_sessao.sh:270`, `bin/trava_teste.sh:35-36`.

As ultrapassagens e os tempos relatados às 18:18 constam do aval fornecido, mas sua comprovação independente permanece [nao verificado].

## 2. DONO E ENCAIXE

**Dona confirmada: ESMERIL-DA-FABRICA.**

- Integra a raia INSTRUMENTO vigente. `app/docs/BACKLOG.md:8-9`.
- TRAVA-SEM-DUPLICATA e TRAVA-HIST-E-ESTADO são complementos do dispositivo destinados ao runner da ESMERIL. `app/docs/BACKLOG.md:3425,3428`.
- O encaixe técnico compete ao Code pela PARADA 5. `CLAUDE.md:207-211`.

**Os dois selos existem:**

- `bin/tests/test_trava_teste.sh:20`
- `bin/tests/test_handoff_sessao.sh:38-39`

**Sobreposição com volta_a16c:** a cópia está sem `logs/ESMERIL-DA-FABRICA/volta_a16c/sha` e sem metadados Git. O conjunto de arquivos alterados pela a16c permanece [nao verificado].

## 3. CONTRA AS LEIS VIVAS

### Os “não respondem”

| Candidata | Conferência |
|---|---|
| O182 | Confere. Resolve a porta única e a exclusão mútua. `app/docs/BACKLOG.md:1637` |
| ESMERIL-3B original, V2 e V3 | Confere quanto aos contratos e substituições registrados. `app/docs/PROMPTS.md:3925-3934` |
| RUNNER-ORQUESTRADOR | Confere. Disciplina despacho e acionamento da sessão. `app/docs/CORTES.md:762-766` |
| DIAL-CODEX-2 | Confere. Disciplina vagas do Codex. `app/docs/CORTES.md:798` |
| ESTOQUE-PARADO | Confere. Destina os saldos ao orquestrador. `app/docs/CORTES.md:795` |
| ACORDA-FATIA2 | Confere. Está encerrada, com saldo destinado à ESMERIL. `app/docs/BACKLOG.md:2409` |

A antiga fatia “vez, falha e morte” refere-se ao elo da cadeia. Seu contrato integral permanece [nao verificado]. `app/docs/RELATO.md:7268,10325`.

### Existe lei sobre a ordem da vez?

Há precedências escritas que o V2 precisa contemplar.

- **L-074** exige um run por vez e preservação do rc. `app/docs/LEIS.md:103`.
- **PISTA-2-EM-USO-1611** determina que, se a pista estiver indisponível, a lateral entre na VM atrás da espinha. `app/docs/CORTES.md:638`. A revogação dessa precedência permanece [nao verificado].
- **ORDEM-VIVA-1912-1012** reserva a primeira vaga disponível de Codex, volta e pista às obras prioritárias. Sua incidência sobre pedidos já bloqueados na trava permanece [nao verificado]. `app/docs/CORTES.md:830`.
- **ESMERIL-VOLTA-SOZINHA-V2** estabeleceu uma exclusividade temporária, registrada como cumprida. `app/docs/CORTES.md:862`.

Uma regra FIFO geral de aquisição da trava permanece [nao verificado]. A divergência do V2 está em deixar indefinida a relação entre ordem de chegada e precedências vigentes. `app/docs/CORTES.md:638,830`.

### PROIBIDO e PRONTO

**O escopo nos dois arquivos e seus selos é plausível. Sua suficiência integral permanece [nao verificado].**

O desenho precisa preservar:

- `--espera`, default de 3600 segundos, rc 75 e rc do comando. `bin/trava_teste.sh:18-42`.
- A posse da trava herdada pelos filhos durante `--na-vez`. `bin/suite.sh:104-109`.
- A separação entre a trava de teste e a da sombra. `bin/handoff_sessao.sh:263-270`.

**Somente o `flock` atual é insuficiente para o objetivo.** A implementação carece de registro da posição dos esperantes, e `--quem` lê exclusivamente o titular registrado em `.quem`. `bin/trava_teste.sh:28,35-41`.

Reutilizar `.quem` como estado interno da fila é uma possibilidade de desenho [nao verificado]. Sua atualização concorrente e a retirada automática de esperantes mortos exigem prova. A espera por arquivo de sinal é uma regra existente. `bin/selo_espera_por_processo.sh:2-5`.

Também é necessário considerar as cópias antigas, pois a suite chama o dispositivo da própria árvore. `bin/suite.sh:37,888`.

O selo atual testa serialização e rc 75. `bin/tests/test_trava_teste.sh:116-136`. O selo do handoff cobra a sondagem por `flock`, mas carece de prova contra ultrapassagem. `bin/tests/test_handoff_sessao.sh:194-205`.

Os três REDs solicitados e a exibição correta da fila permanecem [nao verificado]. O pouso próprio de instrumento confere. `app/docs/LEIS.md:133`.

## 4. PÉTREA

| Arquivo | Pétrea | `do_opus` |
|---|---|---|
| `bin/trava_teste.sh` | Não | Não |
| `bin/handoff_sessao.sh` | Não | Não |
| `bin/tests/test_trava_teste.sh` | Não | Não |
| `bin/tests/test_handoff_sessao.sh` | Sim | Não |

O último selo nomeia `hook_stop_fila1`, integrante da JUIZ-FECHADA. `bin/tests/test_handoff_sessao.sh:208-216`, `bin/codex_pergunta.sh:345-358`.

**Quem constrói:** Codex, inclusive o selo pétreo. Opus confere pelo rito de concorrência e da cláusula pétrea, com APROVA-DIFF. `CLAUDE.md:171-175,279-281,297-303`.

**Conclusão:** o V2 corrige a divergência factual do handoff. Restam a compatibilização das precedências, a prova do desenho da fila e a conferência da sobreposição com a16c. `app/docs/CORTES.md:638,830`, `bin/trava_teste.sh:28-42`.

Conferência realizada exclusivamente por leitura.

## 20/12 18:41 · sessao f4e7d195f387 · - · - · origem=Ronald (tmux)

**i3c — sondagem na sombra com `SONDA_ARVORE` apontando para `app` da obra.** O envelope distingue árvore de código e banco, e monta o código somente para leitura. `bin/sonda_leitura.sh:227-240`. O resultado sobre dados mascarados representa a sombra, com equivalência integral à produção [nao verificado].

O parâmetro de retomada é `(INICIO, TAMANHO)`, alterado no topo do texto pela sessão. Começaria em `(0, 100)`, pois o anexo x_4 contém contagens agregadas, sem os IDs dos 18 dias previamente encontrados. Estimativa inicial de aproximadamente 30 segundos por 100 colab-comp, calculada a partir dos 787 processados em 240 segundos em x_4. O custo adicional da contraprova e do dono permanece [nao verificado]. A sonda adota prazo de 220 segundos e consulta limitada a 10 segundos, preservando margem para o envelope [nao verificado].

SONDA i3c:

```python
import hashlib
import io
import json
import logging
import signal
import sys

from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from datetime import datetime
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from folha.export import competencia_entregue
from ponto.services import fechamento as F
from ponto.calculador import regras as R
from ponto.calculador.alimentacao import (
    insumos_do_calculador,
    periodos_bloqueados_do_motor,
    rubricas_por_dia,
    tem_decisao_do_dia,
)
from ponto.management.commands.e6_oraculo import InsumosDoDono

ANO = 2026
MESES = (10, 11, 12)
INICIO = 0
TAMANHO = 100

# Copiar estes dois valores da primeira execução completa.
AGORA_ISO = None
SHA_UNIVERSO = None

agora = (
    datetime.fromisoformat(AGORA_ISO)
    if AGORA_ISO else timezone.now()
)
if not timezone.is_aware(agora):
    raise ValueError("AGORA_ISO precisa de fuso")

HE = (
    "horas_extras_50",
    "horas_extras_100",
    "horas_extras_100_feriado",
    "horas_extras_50_noturna",
    "horas_extras_100_noturna",
)
EPS = 1e-7
particionar_real = R.particionar_ft
do_dia_real = R.do_dia
apurados = set()
mensais = set()
normais = set()
sem_dia = set()
dias = []
entregues = {}
universo = []
lote = []


def emitir(tipo, dado):
    print(tipo, json.dumps(
        dado, ensure_ascii=True, sort_keys=True
    ), flush=True)


def comparar(real, sem_publicacao):
    deltas = {}
    indeterminadas_he = []

    for rubrica in R.RUBRICAS:
        if (
            rubrica in real.nao_decide
            or rubrica in sem_publicacao.nao_decide
            or rubrica not in real.valores
            or rubrica not in sem_publicacao.valores
        ):
            if rubrica in HE:
                indeterminadas_he.append(rubrica)
            continue

        delta = 60 * (
            float(real.valores[rubrica])
            - float(sem_publicacao.valores[rubrica])
        )
        deltas[rubrica] = (
            round(delta, 8) if abs(delta) > EPS else 0.0
        )

    return deltas, indeterminadas_he


def observar_consumidor(kw):
    # Observa os ramos reais de regras.py:825-826 e :905-907.
    ramos = set()

    def trace_local(frame, evento, arg):
        if evento == "line":
            if frame.f_lineno == 826:
                ramos.add("valoracoes")
            if frame.f_lineno == 907:
                ramos.add("he")
        return trace_local

    def trace_global(frame, evento, arg):
        if (
            evento == "call"
            and frame.f_code is do_dia_real.__code__
        ):
            return trace_local
        return None

    anterior = sys.gettrace()
    sys.settrace(trace_global)
    try:
        real = do_dia_real(**kw)
    finally:
        sys.settrace(anterior)

    observacao = {
        "chegou_consumidor": True,
        "he_argumento": kw.get("he_publicada") is not None,
        "he_ramo": "he" in ramos,
        "valoracoes_consumidas": "valoracoes" in ramos,
        "n_valoracoes_argumento": len(
            kw.get("valoracoes_intervalo") or ()
        ),
        "delta_min": {},
        "indeterminadas_he": [],
    }

    if "he" in ramos:
        # A mesma autoridade, com os demais insumos preservados
        # e sem a substituição das cinco rubricas pela publicação.
        sem_publicacao = do_dia_real(
            **dict(kw, he_publicada=None)
        )
        deltas, indeterminadas = comparar(
            real, sem_publicacao
        )
        observacao["delta_min"] = deltas
        observacao["indeterminadas_he"] = indeterminadas

    return real, observacao


def capturar(colab, resultado, contexto, cache, **kwargs):
    particao = particionar_real(
        colab, resultado, contexto, cache, **kwargs
    )
    frame = sys._getframe(1)

    if frame.f_code is not F.recalcular_fechamento_mes.__code__:
        return particao

    l = frame.f_locals
    mes = l["mes"]
    ck = (mes, colab.pk)
    ini, fim = l["_data_ini"], l["_data_fim"]

    if ck in apurados:
        raise RuntimeError("captura duplicada de colab-comp")
    apurados.add(ck)

    bloqueados = periodos_bloqueados_do_motor(resultado)
    por_dia = defaultdict(list)

    for p in resultado.periodos:
        if id(p) in bloqueados:
            continue
        d = resultado.dia_da_jornada.get(id(p))
        if d is None:
            sem_dia.add(ck)
        elif ini <= d <= fim:
            por_dia[d].append(p)

    normais.update((mes, colab.pk, d) for d in por_dia)

    # Classifica composição usando o leitor real de procedência.
    mistos = {
        d for d, ps in por_dia.items()
        if {
            tem_decisao_do_dia([p.decisao_intervalo])
            for p in ps
        } == {True, False}
    }
    if not mistos:
        return particao

    respostas = {}

    def observar(**kw):
        d = kw["dia"]
        if d not in mistos:
            return do_dia_real(**kw)
        if d in respostas:
            raise RuntimeError("consumidor repetido no dia")
        real, respostas[d] = observar_consumidor(kw)
        return real

    # A montagem é a da lavra do oráculo, fechamento.py:1514-1524.
    # O fechamento em leitura fornece os mesmos insumos em memória.
    with patch.object(R, "do_dia", observar):
        rubricas = rubricas_por_dia(
            colab, resultado, ini, fim,
            insumos=insumos_do_calculador(
                colab, resultado, ini, fim,
                celulas=l["_cels_lote"],
            ),
            celulas=l["_cels_lote"],
            certa_cache=cache,
            tipo_escala=l["tipo_escala"],
            escala_colaborador=l["esc"],
            feriados=l["feriados"],
            particao_ft=(
                particao if l["feriado_classificado"] else None
            ),
            feriado_classificado=l["feriado_classificado"],
            batidas_locais=[
                timezone.localtime(b.timestamp)
                for b in l["batidas"]
            ],
            dias_com_ausencia_inteira=l["_dias_aus_inteira"],
        )

    donos = InsumosDoDono(
        colab, ini, fim, timezone.localdate(agora),
        espelho={"resultado": resultado},
        agora=agora,
    )
    for d in sorted(mistos):
        obs = respostas.get(d)
        resposta = rubricas.get(d)

        if obs is not None:
            if resposta is None:
                raise RuntimeError("consumidor sem resposta final")
            if obs["he_ramo"]:
                estado = "publicacao_efetiva"
            elif obs["he_argumento"]:
                estado = "argumento_sem_publicacao"
            else:
                estado = "consumidor_sem_publicacao"
        elif resposta is None:
            estado = "sem_dia_valoravel"
        elif resposta.detalhe.get("pendencias_credito"):
            estado = "pendencia_credito"
        else:
            estado = "diagnostico_indeterminado"

        if obs is None:
            obs = {
                "chegou_consumidor": False,
                "he_argumento": False,
                "he_ramo": False,
                "valoracoes_consumidas": False,
                "n_valoracoes_argumento": 0,
                "delta_min": {},
                "indeterminadas_he": [],
            }

        ek = (colab.empresa_id, mes)
        if ek not in entregues:
            entregues[ek] = competencia_entregue(
                colab.empresa_id, mes, ANO, registro=True
            ) is not None

        afetado = any(
            abs(v) > EPS
            for v in obs["delta_min"].values()
        )
        dias.append({
            "mes": mes,
            "empresa_id": colab.empresa_id,
            "colab_id": colab.pk,
            "dia": d.isoformat(),
            "estado": estado,
            "entregue": entregues[ek],
            "dono_dia": donos.dono(d),
            "periodos_normais": len(por_dia[d]),
            "afetado_he": afetado,
            **obs,
        })

    return particao


def medir():
    for mes in MESES:
        qs = F.universo_da_competencia(mes, ANO)
        universo.extend(
            (mes, cid, eid)
            for cid, eid in qs.order_by("pk").values_list(
                "pk", "empresa_id"
            )
        )

    sha = hashlib.sha256(
        json.dumps(universo, separators=(",", ":")).encode()
    ).hexdigest()

    if SHA_UNIVERSO is not None and SHA_UNIVERSO != sha:
        raise RuntimeError("universo alterado entre lotes")

    if not (0 <= INICIO < len(universo) and TAMANHO > 0):
        raise ValueError("lote fora do universo")

    lote.extend(universo[INICIO:INICIO + TAMANHO])

    with patch.object(R, "particionar_ft", capturar):
        for mes in MESES:
            ids = [cid for m, cid, eid in lote if m == mes]
            if not ids:
                continue

            lido = F.recalcular_fechamento_mes(
                mes, ANO,
                colaborador_ids=ids,
                somente_leitura=True,
                lavrar_dias_pagos=False,
                calcular_devido=True,
                retornar_objeto=True,
                propagar_falha=True,
                agora=agora,
            )
            mensais.update((mes, cid) for cid in lido)

    esperados = {(m, cid) for m, cid, eid in lote}
    if apurados != esperados or mensais != esperados:
        raise RuntimeError("cobertura incompleta do lote")

    return sha


class Prazo(BaseException):
    pass


def interromper(*_):
    raise Prazo("prazo i3c")


# Erros interrompem a execução. A saída nominal do código real
# fica suprimida, e a exceção sobe sem dados pessoais da mensagem.
nivel = logging.root.manager.disable
logging.disable(logging.CRITICAL)
signal.signal(signal.SIGALRM, interromper)
signal.setitimer(signal.ITIMER_REAL, 220)

try:
    with transaction.atomic():
        try:
            with connection.cursor() as cursor:
                cursor.execute("SET TRANSACTION READ ONLY")
                cursor.execute(
                    "SET LOCAL statement_timeout = '10000ms'"
                )
            with redirect_stdout(io.StringIO()):
                with redirect_stderr(io.StringIO()):
                    sha = medir()
        finally:
            transaction.set_rollback(True)
except Exception as exc:
    raise RuntimeError(
        f"I3C falhou tipo={type(exc).__name__}"
    ).with_traceback(exc.__traceback__) from None
finally:
    signal.setitimer(signal.ITIMER_REAL, 0)
    logging.disable(nivel)

for dia in sorted(dias, key=lambda x: (
    x["mes"], x["colab_id"], x["dia"]
)):
    emitir("I3C_DIA", dia)

for mes in (*MESES, "total"):
    ds = [
        d for d in dias
        if mes == "total" or d["mes"] == mes
    ]
    a = {k for k in apurados if mes == "total" or k[0] == mes}
    n = {k for k in normais if mes == "total" or k[0] == mes}
    sd = {k for k in sem_dia if mes == "total" or k[0] == mes}
    afetados = {d["colab_id"] for d in ds if d["afetado_he"]}
    estados = Counter(d["estado"] for d in ds)

    emitir("I3C_MEDIDA", {
        "mes": mes,
        "apurados_colab_comp": len(a),
        "dias_normais": len(n),
        "sem_dia_colab_comp": len(sd),
        "mistos_dias": len(ds),
        "mistos_colabs": len({d["colab_id"] for d in ds}),
        "mistos_entregues_dias": sum(d["entregue"] for d in ds),
        "estados_dias": dict(estados),
        "chegou_consumidor_dias": sum(
            d["chegou_consumidor"] for d in ds
        ),
        "he_efetiva_colabs": len({
            d["colab_id"] for d in ds if d["he_ramo"]
        }),
        "valoracoes_consumidas_dias": sum(
            d["valoracoes_consumidas"] for d in ds
        ),
        "afetados_he_colabs": len(afetados),
        "afetados_he_ids": sorted(afetados),
        "afetados_he_dias": sum(d["afetado_he"] for d in ds),
        "indeterminadas_he_dias": sum(
            bool(d["indeterminadas_he"]) for d in ds
        ),
    })

    for rubrica in R.RUBRICAS:
        deltas = [
            d["delta_min"][rubrica]
            for d in ds if rubrica in d["delta_min"]
        ]
        if deltas or rubrica in HE:
            emitir("I3C_RUBRICA", {
                "mes": mes,
                "rubrica": rubrica,
                "comparacoes": len(deltas),
                "minutos_liquidos": round(sum(deltas), 8),
                "minutos_absolutos": round(
                    sum(abs(v) for v in deltas), 8
                ),
            })

emitir("I3C_LOTE", {
    "estado": "completo",
    "agora_iso": agora.isoformat(),
    "sha_universo": sha,
    "universo_colab_comp": len(universo),
    "universo_por_mes": dict(Counter(m for m, _, _ in universo)),
    "inicio": INICIO,
    "tamanho_real": len(lote),
    "primeiro": lote[0],
    "ultimo": lote[-1],
    "proximo": INICIO + len(lote),
    "fim": INICIO + len(lote) == len(universo),
})
```

Prosseguir pelo valor `proximo` exclusivamente depois de `I3C_LOTE estado=completo`, mantendo `AGORA_ISO` e `SHA_UNIVERSO`. Em caso de falha de prazo, repetir o mesmo `INICIO` com `TAMANHO` menor. A restrição real `colaborador_ids` filtra o universo do fechamento e `propagar_falha=True` relança suas falhas. `app/ponto/services/fechamento.py:648-676,746-755,1573-1581`.

**Interpretação para o LAÇO**

- A composição mista resulta do leitor de procedência e da exclusão real dos períodos bloqueados, no mesmo universo do publicador. `app/ponto/calculador/alimentacao.py:45-64,612-619`.
- Cada `I3C_DIA` identifica chegada e execução do ramo efetivo da publicação. Ausência do dia no retorno e pendência de crédito são observadas na montagem real. Um argumento `he_publicada` pode chegar a `do_dia` e retornar pelo ramo de folga antes da substituição. `app/ponto/calculador/alimentacao.py:595-643,720-759`, `app/ponto/calculador/regras.py:833-886,905-921`.
- `afetados_he_ids` identifica colaboradores cuja resposta numérica muda ao chamar o consumidor real com os mesmos insumos, retirando a publicação de HE. O sinal do delta é publicado menos régua sem publicação. A contraprova preserva outros insumos e computações do consumidor. `app/ponto/calculador/regras.py:905-921`.
- `valoracoes_consumidas_dias` registra o alcance do outro ramo de substituição, relativo a valorações e déficit. Seu efeito causal integral permanece [nao verificado]. Esvaziar apenas a tupla de valorações não desativa necessariamente esse ramo, pois há fallback para `decisao_intervalo`, cuja remoção também altera as demais bases. Portanto, zero `afetados_he_ids` não resolve sozinho eventual afetação por valorações parciais. `app/ponto/calculador/regras.py:798-830`.
- `dono_dia` consulta `InsumosDoDono.dono` com o resultado do motor já disponível. É o dono daquela divergência diária. A atribuição causal do TXT mensal necessita da comparação própria de TXT. `app/ponto/management/commands/e6_oraculo.py:128-196`.
- A consolidação deduplica os IDs de afetados entre competências e lotes. Os deltas são somados por rubrica, sem juntar HE 100% com HE 100% feriado, que têm sobreposição. `app/ponto/calculador/regras.py:905-913`. Os registros `I3C_DIA` alimentam a sonda TXT com `(mes, empresa_id, colab_id, dia)`.
- Menos de dez afetados exige cobertura integral, ausência de rubricas relevantes indeterminadas e conclusão da medida de dinheiro exportado. A condição permanece [nao verificado]. `CLAUDE.md:233-238`, `app/docs/CORTES.md:717`.

Todas as sondas acima permanecem sem execução [nao verificado].

## 20/12 18:40 · sessao 5408c0a50658 · - · - · origem=Ronald (tmux)

**i1c — usar sombra com `SONDA_ARVORE`**, com possibilidade de lotes de candidatos de 100 por execução. Estimativa de tempo [nao verificado], inicialmente 10–90 segundos por lote de 100, ajustando ao teto. A competência 10 tem versão aplicável 4 e as competências 11/12, versão 6, segundo `app/ponto/services/cartorio.py:162-165,291-307`. A guarda de versão anterior abrange qualquer DNA ordinário, portanto o filtro `dna__intervalo_livre=True` da i1 original eliminava candidatos antes do teste real. Impressões compostas também entram na investigação, preservando o caso legítimo de conservação do prefixo. `app/ponto/services/cartorio.py:1467-1494,595-608`.

SONDA i1c:
```python
import io
import logging
import re
import sys
from collections import defaultdict
from contextlib import redirect_stdout, redirect_stderr
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone
from django.utils.dateparse import parse_datetime

from colaboradores.models import Empresa
from core.models import LogAuditoria
from escala.models import CelulaDia, EscalaColaborador
from escala.services.regeneracao import reescrita_da_celula
from folha.export import competencia_entregue, janela_competencia
from chamados.services import vigia_fio
from ponto.services import cartorio

ANO = 2026
MESES = (10, 11, 12)
INICIO = 0
TAMANHO = 100
AGORA = timezone.now()
S = defaultdict(set)
M = defaultdict(lambda: [0, 0, 0])

def marcar(rotulo, k):
    S[rotulo].add(k)

def trilha(cel):
    # O DNA imediatamente anterior só prova o DNA da lavra
    # se também for possível provar que não houve outro passo.
    # portas/celula.py:350-356,737-770,1366-1386
    # escala/models.py:1872-1887
    r = reescrita_da_celula(cel.regenerada_em, cel.editada_em)
    if r == cel.editada_em:
        logs = LogAuditoria.objects.filter(
            acao="editar_dia", modelo="CelulaDia",
            objeto_id=cel.pk, criado_em__gte=cel.julgada_em,
        ).order_by("criado_em", "pk").values_list(
            "valor_antes", "valor_depois"
        )
        por_instante = {}
        for antes, depois in logs:
            if not isinstance(antes, dict) or not isinstance(depois, dict):
                continue
            instante = parse_datetime(depois["editada_em"])
            por_instante.setdefault(instante, []).append((antes, depois))
        atual = cel.dna
        t = r
        imediato = None
        sem_regen = (
            cel.regenerada_em is None
            or cel.regenerada_em <= cel.julgada_em
        )
        while t is not None and t > cel.julgada_em:
            pares = [
                (a, d) for a, d in por_instante.get(t, ())
                if d.get("dna") == atual
            ]
            if len(pares) != 1:
                return imediato, None, "edicao"
            antes, _ = pares[0]
            if imediato is None:
                imediato = antes.get("dna")
            atual = antes.get("dna")
            anterior = (
                parse_datetime(antes["editada_em"])
                if antes.get("editada_em") else None
            )
            if anterior is not None and anterior >= t:
                return imediato, None, "edicao"
            t = anterior
        return imediato, atual if sem_regen else None, "edicao"

    if isinstance(cel.dna_anterior, dict):
        unica = (
            cel.regeneracoes == 1
            and (
                cel.editada_em is None
                or cel.editada_em <= cel.julgada_em
            )
        )
        return (
            cel.dna_anterior,
            cel.dna_anterior if unica else None,
            "regeneracao",
        )

    antes = LogAuditoria.objects.filter(
        acao="regenerar_celulas_vinculo",
        modelo="EscalaColaborador",
        objeto_id__in=EscalaColaborador.objects.filter(
            colaborador_id=cel.colaborador_id
        ).values("pk"),
        descricao__startswith=f"celula {cel.data} REVERTIDA ",
        criado_em__gte=r,
        valor_depois__revertida=True,
        valor_depois__dna=cel.dna,
    ).order_by("criado_em", "pk").values_list(
        "valor_antes", flat=True
    ).first()
    return (antes or {}).get("dna"), None, "reversao"

real_entregue = vigia_fio.competencia_do_dia_entregue

def observar(cel, sem_guarda=False):
    obs = {"guardas": []}

    def entrega(*args, **kwargs):
        real = real_entregue(*args, **kwargs)
        # A contraprova muda somente a resposta à chamada da
        # guarda ordinária que já reproduziu a impressão.
        # cartorio.py:1467-1494; a guarda de 1789-1794 permanece.
        pai = sys._getframe(1)
        avô = pai.f_back
        if (
            sem_guarda and pai.f_code.co_name == "_competencia_entregue"
            and avô.f_globals is vars(cartorio)
            and avô.f_code.co_name == "_proteger_ata_entregue"
            and avô.f_locals.get("reproduz") is True
        ):
            return False
        return real

    def tracer(frame, evento, arg):
        if evento != "call" or frame.f_globals is not vars(cartorio):
            return None
        nome = frame.f_code.co_name
        if nome not in ("_proteger_ata_entregue", "_julgar_colab_corpo"):
            return None

        frame.f_trace_lines = False

        def local(f, ev, val):
            if ev != "return":
                return local
            l = f.f_locals
            if nome == "_proteger_ata_entregue":
                if val is True:
                    if l.get("reproduz") is not True:
                        classe = "sem_hora_ou_ponta"
                    elif "comum" not in l:
                        classe = "versao_anterior"
                    elif ":" in cel.impressao:
                        classe = "prefixo_composto"
                    else:
                        classe = "legado_mesma_versao"
                else:
                    classe = "nao_protege"
                obs["guardas"].append(classe)
            elif "_par_da_lavra" in l:
                # Resposta real da porta de leitura, 1905-1909.
                obs["par"] = l["_par_da_lavra"]
                obs["ata"] = dict(l["_ata_agora"].ata)
            elif "_ata_nb" in l:
                obs["ata_nb"] = dict(l["_ata_nb"] or {})
            return local
        return local

    anterior = sys.gettrace()
    sys.settrace(tracer)
    try:
        with patch.object(vigia_fio, "competencia_do_dia_entregue", entrega):
            obs["out"] = cartorio.julgar_celula(
                cel.colaborador, cel.data,
                agora=AGORA, apply_=False, forcar=True,
            )
    finally:
        sys.settrace(anterior)
    return obs

def medir():
    candidatos = []
    empresas = list(Empresa.objects.order_by("pk"))
    for mes in MESES:
        for emp in empresas:
            ini, fim = janela_competencia(emp, mes, ANO)
            reg = competencia_entregue(emp.pk, mes, ANO, registro=True)
            print(f"I1C comp={mes} empresa_id={emp.pk} "
                  f"txt_vigente={int(reg is not None)}")
            qs = CelulaDia.objects.filter(
                colaborador__empresa_id=emp.pk,
                data__range=(ini, fim),
            ).select_related("colaborador__empresa").order_by("pk")
            for cel in qs.iterator(chunk_size=500):
                k = (mes, cel.colaborador_id, cel.data)
                marcar("celulas", k)
                if reg is not None:
                    marcar("entrega", k)
                regra = cartorio.versao_para(cel.data, emp)
                marcar(f"versao_{regra}", k)
                if not cel.julgada_em:
                    continue
                marcar("julgadas", k)
                if cel.impressao:
                    if re.fullmatch(r"[0-9a-f]{64}", cel.impressao):
                        formato = "legada"
                    elif re.fullmatch(r"[0-9a-f]{47}:[0-9a-f]{16}", cel.impressao):
                        formato = "composta"
                    else:
                        formato = "outra"
                else:
                    formato = "ausente"
                marcar("impressao_" + formato, k)
                reescrita = reescrita_da_celula(
                    cel.regenerada_em, cel.editada_em
                )
                posterior = (
                    reescrita is not None and reescrita > cel.julgada_em
                )
                if posterior:
                    marcar("reescrita_pos_lavra", k)
                    marcar("reescrita_" + formato, k)
                if reg is None:
                    marcar("excluida_sem_entrega", k)
                elif (regra or 0) < cartorio.VERSAO_INTERVALO_ESCALAR:
                    marcar("excluida_horizonte", k)
                elif not cel.impressao:
                    marcar("excluida_sem_impressao", k)
                elif not posterior:
                    marcar("excluida_sem_reescrita", k)
                else:
                    marcar("candidatas", k)
                    candidatos.append((cel, k))

    candidatos.sort(key=lambda x: (x[1][0], x[0].pk))
    lote = candidatos[INICIO:INICIO + TAMANHO]
    print(f"I1C universo_candidatas={len(candidatos)} "
          f"inicio={INICIO} tamanho={len(lote)} "
          f"proximo={min(INICIO + len(lote), len(candidatos))}")

    for cel, k in lote:
        normal = observar(cel)
        marcar("consultadas", k)
        guardas = set(normal["guardas"])
        if not guardas:
            marcar("nao_chegou_guarda", k)
        for classe in guardas:
            marcar(classe, k)
        if not guardas.intersection(
            {"versao_anterior", "legado_mesma_versao"}
        ):
            continue
        marcar("reproducao_legada_pos_reescrita", k)
        imediato, da_lavra, origem = trilha(cel)
        if isinstance(imediato, dict) and imediato != cel.dna:
            marcar("dna_imediato_mudou", k)
            marcar("dna_imediato_mudou_" + origem, k)
        provou_dna = isinstance(da_lavra, dict)
        if not provou_dna:
            marcar("dna_da_lavra_indeterminado", k)
        elif da_lavra != cel.dna:
            marcar("reproducao_indevida_comprovada", k)
        else:
            marcar("dna_da_lavra_conservado", k)

        contra = observar(cel, sem_guarda=True)
        par = contra.get("par")
        if par is None:
            if (contra.get("out") or {}).get("nunca_bateu"):
                marcar("contraprova_sem_adesao_indeterminada", k)
            else:
                marcar("contraprova_nao_chegou_lavra", k)
            print(f"I1C caso comp={k[0]} colab_id={k[1]} dia={k[2]} "
                  f"origem={origem} par_disponivel=0")
            continue
        marcar("contraprova_chegou_lavra", k)
        mudou = tuple(par) != (cel.veredito, cel.veredito_via)
        if mudou:
            marcar("veredito_mudou", k)
        ata = cel.ata or {}
        ata_nova = contra["ata"]
        for campo in ("minutos_previstos", "minutos_realizados"):
            if campo not in ata or campo not in ata_nova:
                marcar("minutos_indeterminados", k)
                continue
            delta = ata_nova[campo] - ata[campo]
            n = M[k[0], campo]
            n[0] += delta
            n[1] += abs(delta)
            n[2] += 1
            if delta:
                mudou = True
                marcar("minutos_ata_mudaram", k)
        if mudou:
            marcar("efeito_relavra_observado", k)
            if provou_dna and da_lavra != cel.dna:
                marcar("afetados_comprovados", k)
        print(f"I1C caso comp={k[0]} colab_id={k[1]} dia={k[2]} "
              f"origem={origem} dna_lavra_conhecido={int(provou_dna)} "
              f"relavra_muda_veredito_ou_minutos={int(mudou)}")

logging.disable(logging.CRITICAL)
with transaction.atomic():
    try:
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ READ ONLY")
            cursor.execute("SET LOCAL statement_timeout = '10000ms'")
        # A saída do programa é controlada, inclusive os IDs.
        # A função real recebe write=None; nada é lavrado.
        medir()
    finally:
        transaction.set_rollback(True)

for mes in (*MESES, "total"):
    for nome in sorted(S):
        a = {k for k in S[nome] if mes == "total" or k[0] == mes}
        print(f"I1C comp={mes} medida={nome} "
              f"colabs={len({k[1] for k in a})} dia_colab={len(a)}")
for (mes, campo), (liquido, absoluto, n) in sorted(M.items()):
    print(f"I1C comp={mes} ata={campo} minutos_liquidos={liquido} "
          f"minutos_absolutos={absoluto} comparacoes={n}")
print("I1C estado=lote_completo")
```

A sessão deve consolidar candidatos/consultados e IDs dos casos entre lotes sem somar colabs distintos. A reprodução indevida comprovada é a medida de afetação contratual quando a trilha identifica mudança desde a lavra; a contraprova mede alteração comprovada do veredito retornado pela porta de leitura e dos minutos da ata real. `app/ponto/portas/celula.py:1582-1599`, `app/ponto/services/cartorio.py:784-797,1905-1909`. A trilha da regeneração comum guarda somente o DNA imediatamente anterior e o evento agregado, portanto múltiplas regenerações podem deixar indeterminada a identidade do DNA lavrado. `app/escala/models.py:1872-1887`, `app/ponto/portas/celula.py:444-460`. O ramo nunca-bateu classifica o veredito dentro de `apply_`, motivo pelo qual a sonda indica indisponibilidade explícita ali. `app/ponto/services/cartorio.py:1577-1609`.

A ausência de entrega, de julgamento, de impressão ou de versão aplicável explica inequivocamente as respectivas exclusões; ausência de reescrita posterior afasta o defeito específico da i1. `app/ponto/services/cartorio.py:1476-1494`. Caso o censo integral não encontre candidatos, o zero responde à i1. Candidatos com trilha indeterminada impedem deduzir zero afetados pelo mero resultado parcial. O limiar do LAÇO usa colabs distintos afetados pelas três medidas e a comprovação sobre dinheiro exportado. `CLAUDE.md:233-238`, `app/docs/CORTES.md:717`.

## 20/12 18:32 · sessao e78d19d4e9bc · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: medir | proximo: completar i1 e i3, conferir os casos de origem e aplicar o LACO ao escopo reduzido | onde: app/docs/CORTES.md:717

## 1. Decisão da obra

**Manter a decisão de REDUZIR da x_1. A abertura da f21g aguarda a conclusão da medida.** O LACO-MEDE-IMPACTO exige conhecer quantos colaboradores são efetivamente afetados antes de decidir a continuidade da construção. `app/docs/CORTES.md:717`.

| Classe | Resultado fornecido | Destino |
|---|---|---|
| i1 — proteção legada | Zero afetados em universo filtrado vazio | Completar cobertura. `cartorio.py:1476-1494` |
| i2 — reconciliador | Zero afetados em 558 colaboradores | Saída simples para o universo observado. `reconciliar_grade.py:193-201` |
| i3 — publicação mista | 13 expostos, 18 dia-colab, zero publicações capturadas | Completar medida de afetação. `alimentacao.py:720-753` |

Fonte numérica dos três resultados: anexos x_2, x_3 e x_4 fornecidos. Reprodução independente [nao verificado].

### Julgamento das três opções

- **Pousar a f21f com lista:** vedado. A proteção legada, a prevalência da ata obsoleta e a publicação mista apresentam defeitos no caminho da fatia. O PRINCIPIO considera esses achados bloqueadores do pouso independentemente do volume encontrado. `CLAUDE.md:162-173`. [nao verificado]
- **Construir a f21g reduzida:** caminho cabível se a medida justificar a continuidade da obra. `app/docs/CORTES.md:717,767`.
- **Fechar com saída simples:** exige demonstrar menos de dez colaboradores afetados e ausência de dinheiro errado exportado. As condições permanecem [nao verificado]. `CLAUDE.md:233-238`.

Há ainda uma medida obrigatória do problema original. O BACKLOG registra historicamente B1 com 207 dias/74 colaboradores e B2 com 93 dias/43 colaboradores. A incidência atual desses casos e sua cura pela f21f permanecem [nao verificado]. `app/docs/BACKLOG.md:2903`.

## 2. As lacunas exigem nova medida?

**Sim, para decidir entre construir e encerrar.** A lei já resolve o destino dos bloqueios de pouso e estabelece o limiar de continuidade. A satisfação desse limiar depende dos fatos medidos. `CLAUDE.md:162-170,233-238`, `app/docs/CORTES.md:717`.

### i1 — medida mínima

Completar a cobertura mediante uma contagem progressiva:

1. Competências 10, 11 e 12, empresas e entregas vigentes, células julgadas, versões aplicáveis, impressões legadas e reescritas posteriores à lavra. `app/ponto/services/cartorio.py:162-165,1476-1494`.
2. Examinar as exclusões da sonda e demonstrar que elas realmente afastam a reprodução indevida. Para os candidatos restantes, chamar `julgar_celula` em leitura e observar a guarda real. `app/ponto/services/cartorio.py:2533-2624`.
3. Confrontar os DNAs pela trilha existente e medir eventual relavratura impedida, mudança de veredito e minutos. `app/ponto/portas/celula.py:1366-1386`.

Se o censo completo comprovar ausência de competências entregues no universo pertinente, a própria condição da guarda resolve a incidência observada de i1. `app/ponto/services/cartorio.py:1460-1465,1489-1494`.

### i2 — medida suficiente para o snapshot

O zero observado sustenta saída simples para o passivo existente. A incidência depois da lavratura pela f21f permanece [nao verificado]. Caso o produtor escalar permaneça no contrato reduzido, a regressão do reconciliador continua sujeita ao portão do PRINCIPIO. `app/ponto/services/cartorio.py:1773-1800`, `CLAUDE.md:162-167`.

### i3 — medida mínima

A execução alcançou 787 de 1.352 colab-comp já enumerados. Novembro ficou incompleto e dezembro sequer foi alcançado, conforme x_4. A distribuição integral permanece [nao verificado].

- Completar novembro e dezembro em lotes pelo fechamento real, aproveitando a sonda existente. `app/ponto/services/fechamento.py:648-672,1222-1227`.
- Nos 18 dias conhecidos e nos novos dias mistos, identificar chegada ao consumidor, ausência de dia valorável, pendência de crédito, publicação efetiva ou falha de diagnóstico. `app/ponto/calculador/alimentacao.py:595-643,720-753`.
- Quando houver publicação mista, confrontar a resposta do consumidor com a régua aplicável pela autoridade existente. Medir colaboradores efetivamente afetados e diferenças de minutos por rubrica, líquidas e absolutas. `app/ponto/calculador/regras.py:905-921`, `app/docs/LEIS.md:61`.

Os 13 colaboradores satisfazem o limiar de **exposição**. A quantidade efetivamente afetada pela publicação indevida permanece [nao verificado].

### Dinheiro errado exportado

O zero fornecido corresponde à ausência de entregas entre os dias mistos observados. As comparações efetivas de TXT foram zero, conforme x_4. **Dinheiro errado exportado igual a zero permanece [nao verificado].**

A igualdade das cinco rubricas entre as duas versões gravadas em 16 dias também tem alcance limitado. O mensal recebe os valores do motor, enquanto o calculador lavra a versão oráculo e o TXT lê o mensal. `app/ponto/services/fechamento.py:1215-1221,1504-1543`, `app/folha/export.py:802-856`.

A medida mínima é censar os TXT vigentes nas competências pertinentes e, onde existirem entregas atingidas, confrontar o conteúdo entregue com o devido calculado em leitura, pela montagem real do TXT. Atribuir cada divergência ao seu dono. `app/folha/export.py:668-707,802-856`, `app/folha/services/vigia_txt.py:120-195`, `app/docs/LEIS.md:124`.

Mesmo admitindo zero dinheiro errado exportado como premissa, ainda falta conhecer a quantidade de colaboradores efetivamente afetados.

## 3. Escopo exato da eventual f21g reduzida

Se a medida justificar continuidade, o contrato é o seguinte.

| Componente | Escopo |
|---|---|
| Juiz da pausa | Preservar `periodos_do_dia` como autoridade declarada e o motor como consumidor da resposta em um único sítio. `app/docs/CORTES.md:767`, `app/core/juizes.py:1220` |
| i1 | Condicionar a reprodução legada à evidência de conservação dos insumos, respeitando reescritas posteriores à lavra. Preservar a proteção legítima da fotografia entregue. `app/ponto/services/cartorio.py:1476-1494` |
| i2 | Consumir o julgamento vigente da cobrança, preservar identidades escalares legítimas e faltas nominais devidas, respeitar cobertura e isenção antes das ações. `app/ponto/management/commands/reconciliar_grade.py:193-201,227-267,308-337` |
| i3 | Exigir cobertura integral da decisão para substituir rubricas e valorações. Preservar o bloqueio total e a régua existente para os demais casos. Conferir a mesma condição em `reler`. `app/ponto/calculador/alimentacao.py:646-674,720-759`, `app/ponto/calculador/periodo.py:622-648,821-844` |

A cura mínima ou a retirada efetiva dos caminhos regressivos é obrigatória para qualquer candidata ao pouso. O baixo volume observado permite reduzir investimento em funcionalidades, sujeito ao portão de regressão. `CLAUDE.md:162-180`. [nao verificado]

**Ficam na fila:**

- Duplicação histórica sem geradora, sob a O69, cuja reabertura exige caso medido. `app/docs/BACKLOG.md:1552`.
- Mecanismos adicionais para sobreposição cadastral e composição financeira parcial, sujeitos à ENTRADA-DE-OBRA e à identificação do dono. `CLAUDE.md:175-180,233-238`, `app/docs/LEIS.md:124`.
- Demais achados de x_1 elegíveis como saldo, após resolver eventual regressão no recorte mantido. `CLAUDE.md:162-170`.

**PRONTO:** casos da L-031, L-084 e turno curto, incluindo col1023 de 06/11 e os sete casos do laço c71, verdes pela autoridade real. Zero derivação própria da pausa no motor, DIFF 10/11/12 por dono e rito completo de mão única. `app/docs/CORTES.md:719,728,767`.

Os resultados atuais desses casos, os REDs das três curas e a certificação integral permanecem [nao verificado].

## 4. Registro

`DECIDIDO PELA LEI LACO-MEDE-IMPACTO-1712-1530: REDUZIR ESCOPO E COMPLETAR A MEDIDA ANTES DE ABRIR F21G OU ENCERRAR POR SAIDA SIMPLES | contestavel`

Fundamento: `app/docs/CORTES.md:717,728,767`, `CLAUDE.md:162-180,212-238`, `app/docs/LEIS.md:61,124`.

Comprovados menos de dez afetados e zero dinheiro errado exportado, encerra-se a candidata sem pouso, com saída simples registrada no RELATO e no BACKLOG. Confirmado impacto a partir de dez colaboradores ou dinheiro errado exportado, segue o rito do laço sobre o contrato reduzido. `CLAUDE.md:233-238`, `app/docs/CORTES.md:717`.

## 20/12 18:32 · sessao 4140943ad66f · O50-CELULA-APOS-DESLIGAMENTO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO e suíte, Opus conferir | onde: app/escala/tests/test_o143_batida_sem_vinculo.py:320

## O50 — volta 17, fatia 1/4

Cura construída sobre a BASE `18d40bd3270a789e9d030af822480010b72ec5a1`. Os nove arquivos Python alterados passaram em `ast.parse`. Os oito mutantes abaixo passaram na conferência de sintaxe e em `git apply --check`.

RED, verde, execução dos mutantes e contagem efetiva de consultas [nao verificado]. [nao verificado]

## 1. Decisões

| Decisão | Implementação |
|---|---|
| D1 | Conservada a seleção nominal pelo desligamento efetivado e pelo dia atribuído à batida. `app/escala/services/previsto_cego.py:147-170` |
| D2 | Conservado o recorte das três competências, inclusive entregues e trancadas para o fato posterior. `app/escala/services/previsto_cego.py:137-178` |
| D3 | O dono continua sendo respondido por `dono_da_divergencia`. `app/ponto/management/commands/e6_oraculo.py:102,195-213` |
| D4 | A C14 é revalidada pela batida atualmente apurável e pela situação cadastral. `app/escala/services/cadastro_realidade.py:1365-1380` |
| D5 | Conservada a carga nominal em lote e ampliada para a lista. `app/escala/services/previsto_cego.py:158-168`, `app/escala/services/cadastro_realidade.py:1345-1360` |
| D6 e D7b | A fábrica existente recebe a correção de texto e prazo. `app/chamados/services/fabrica_da_celula.py:382-424` |
| D7 | Preservado o teste das exclusões ordinárias. `app/escala/tests/test_o143_batida_sem_vinculo.py:220-235` |
| D8 | Pauta, C14 e agrupador usam o texto produzido por `texto_c14`. O tooltip recebe os rótulos efetivamente apresentados nas linhas, inclusive quando há ocorrências dos dois tipos. `app/escala/services/previsto_cego.py:64`, `app/chamados/services/fabrica_da_celula.py:310-342`, `app/escala/services/cadastro_realidade.py:1223,1259`, `app/templates/escala/cadastro_x_realidade.html:20` |
| D9 | A porta existente atualiza texto e prazo da pauta viva sem prazo, sob a trava do colaborador. A seleção conserva a regra de uma pauta por colaborador. A atualização preserva o identificador e relavra o contador. `app/chamados/services/fabrica_da_celula.py:397-424` |
| D10 | A permanência de qualquer C14 exige a batida atribuída ao dia na carga atual. A retirada independe da origem ordinária ou posterior da assinatura. `app/escala/services/cadastro_realidade.py:1365-1380` |
| D11 | O horizonte `agora` chega à carga unitária e à carga em lote. `app/ponto/management/commands/e6_oraculo.py:199`, `app/ponto/supra_juiz.py:234-235`, `app/escala/services/cadastro_realidade.py:1355` |
| D12 | A lista carrega colaboradores, células, vínculos e dias atribuídos por empresa. O oráculo é consultado sob demanda e o juiz recebe as marcas já carregadas no fato posterior. `app/escala/services/cadastro_realidade.py:1342-1360`, `app/ponto/management/commands/e6_oraculo.py:155-166,195-203` |

## 2. RED-CERTO

Os motivos de RED abaixo são deduzidos da BASE. A reprodução pelo Code permanece [nao verificado].

| Teste | Falha esperada sobre a BASE | [nao verificado]
|---|---|
| T10 | A pauta contém o diagnóstico falso de ausência de vínculo. Depois dessa correção, o rótulo antigo do agrupador constitui uma segunda falha independente. `app/escala/tests/test_o143_batida_sem_vinculo.py:328-331` |
| T11 | A guarda da pauta viva impede o preenchimento do prazo, que permanece nulo. `app/escala/tests/test_o143_batida_sem_vinculo.py:358` |
| T12 | A primeira leitura promove a C14 ordinária. Depois da retração, ela sobrevive porque o snapshot original carece da marca de desligamento. `app/escala/tests/test_o143_batida_sem_vinculo.py:367-380` |
| T13 | A marca futura sustenta indevidamente a C14 após a retração da marca passada. O teste também pergunta ao carregador unitário para selar o horizonte dele. `app/escala/tests/test_o143_batida_sem_vinculo.py:383-407` |
| T14 | Os dias adicionais provocam consultas unitárias adicionais. O selo compara um e três dias por pessoa e também acrescenta outra pessoa na mesma empresa. `app/escala/tests/test_o143_batida_sem_vinculo.py:409-438` |

## 3. Censo dos consumidores

| Consumidor | Efeito esperado |
|---|---|
| Cartório, `emitir_furo_retroativo` e comando `supra_juiz` | Conservam a classificação ordinária do cadastro. `app/ponto/services/cartorio.py:1336,1394`, `app/ponto/management/commands/emitir_furo_retroativo.py:79`, `app/ponto/management/commands/supra_juiz.py:155,204` |
| C5 e C11 | Recebem o mesmo horizonte da lista, conservando seus universos ordinários. `app/escala/services/cadastro_realidade.py:172,202,240,539,592` |
| E6 | A marca futura deixa de sustentar o insumo de desligamento posterior. `app/ponto/management/commands/e6_oraculo.py:199,396` |
| `pautas_discordantes` | Conserva a pergunta preliminar e recebe a carga temporal corrigida na pergunta final. `app/ponto/management/commands/pautas_discordantes.py:102,118` |
| Retenção | Conserva a pergunta pelo defeito de folga. `app/folha/portas_retencao.py:378` |
| Teto, CXR, censo de fase e férias com batida | Podem mudar de resposta quando a única marca posterior estiver além do horizonte. `app/ponto/services/teto_na_lista.py:72,86`, `app/ponto/services/cxr_na_lista.py:99,103`, `app/ponto/management/commands/censo_fase_12x36.py:288-290`, `app/ferias/management/commands/listar_ferias_com_batida.py:53-57` |
| O143 | Conserva a lavra nominal e entrega a pauta pela fábrica. `app/escala/services/previsto_cego.py:159-178`, `app/escala/management/commands/lavrar_previsto_cego.py:49-83` |
| HTML e PDF | Recebem rótulo e detalhe corrigidos. `app/templates/escala/cadastro_x_realidade.html:20,31`, `app/escala/services/cadastro_realidade.py:1493-1496` |
| Vigia do fio e fechadores da lista | Leem a lista revalidada com seus recortes existentes. `app/chamados/services/vigia_fio.py:192-197`, `app/escala/management/commands/fechar_avisos_regua_na_lista.py:27-28`, `app/ponto/management/commands/fechar_chamados_vinculo_na_lista.py:31-40` |

## 4. Mutantes de produção

Cada bloco é independente e foi conferido para aplicação sobre a cópia curada. A morte de cada mutante permanece [nao verificado].

**M10a — T10, restaura o texto falso da pauta.**

```diff
--- a/app/chamados/services/fabrica_da_celula.py
+++ b/app/chamados/services/fabrica_da_celula.py
@@ -403,5 +403,5 @@
             PAUTA_BATIDA_POS_DESLIGAMENTO.format(dia=f'{dia:%d/%m/%Y}', prazo=f'{prazo:%d/%m/%Y}',
                                                  demissao=f'{colaborador.data_demissao:%d/%m/%Y}')
-            if posterior else
+            if False else
             PAUTA_BATIDA_SEM_VINCULO.format(nome=colaborador.nome, dia=f'{dia:%d/%m/%Y}', prazo=f'{prazo:%d/%m/%Y}')
         )
```

**M10b — T10, restaura o rótulo falso no agrupador.**

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1257,6 +1257,5 @@
     # maior do que a propria lista debaixo dele.
     for _cod, _e in sorted(por_cod.items()):
-        por_ass[_cod] = {'o_que_se_repete': (' / '.join(sorted(_e['rotulos'])) if _e.get('rotulos')
-                                            else rotulos[_cod][0]),
+        por_ass[_cod] = {'o_que_se_repete': ('Batida sem vínculo' if _cod == 'C14' else rotulos[_cod][0]),
                          'dono': (' / '.join(sorted(_e['donos'])) if _e.get('donos')
                                   else rotulos[_cod][1]),
```

**M11 — T11, restaura o bloqueio da pauta viva sem prazo.**

```diff
--- a/app/chamados/services/fabrica_da_celula.py
+++ b/app/chamados/services/fabrica_da_celula.py
@@ -408,5 +408,5 @@
         # A selecao precisa ocorrer DEPOIS da trava, inclusive na segunda chamada.
         if pauta_cadastro_existente(cel.colaborador_id, cel.data):
-            if posterior:
+            if False:
                 pauta = (_pautas_cadastro().filter(ancora_id=str(cel.colaborador_id), prazo__isnull=True)
                          .select_for_update().order_by('pk').first())
```

**M11-prazo — T11 e T8, suprime a gravação do prazo.**

```diff
--- a/app/chamados/services/fabrica_da_celula.py
+++ b/app/chamados/services/fabrica_da_celula.py
@@ -413,5 +413,5 @@
                 if pauta is not None:
                     anterior = pauta.texto
-                    pauta.texto, pauta.prazo = texto, prazo
+                    pauta.texto, pauta.prazo = texto, None
                     pauta.save(update_fields=['texto', 'prazo'])
                     _trilha(pauta, 'pauta_atualizada', {'texto_anterior': anterior, 'texto': texto,
@@ -421,4 +421,4 @@
         escrever(autor_user=autor_sistema('ti'), destinatario_departamento='dp',
                  ancora_tipo=ANCORA_COLAB, ancora_id=str(cel.colaborador_id), remetente_informado='ti',
-                 texto=texto, prazo=prazo)
+                 texto=texto, prazo=None)
         return True
```

**M12 — T12, restaura a permanência da C14 ordinária sem batida atual.**

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1311,5 +1311,4 @@
 
     from colaboradores.models import Colaborador
-    from colaboradores.services.desligamento import esta_desligado
     from escala.services.previsto_cego import texto_c14
     from ponto.janelas import janela_atual
@@ -1366,8 +1365,8 @@
             if a['codigo'] != 'C14':
                 continue
-            if dia in dias_batidas[cid]:
+            if True:
                 cadastro = cadastros[cid](dia)
                 demissao = cadastro.get('data_desligamento_com_batida')
-                if demissao is not None or (not a.get('data_desligamento') and not esta_desligado(col[cid])
+                if demissao is not None or (not a.get('data_desligamento')
                                              and cadastro['sem_vinculo_no_dia']):
                     if demissao is not None:
```

**M13-lote — T13, retira o horizonte da lista.**

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1353,5 +1353,5 @@
         for cid in ids:
             marcas = {}
-            for pk, dia in carga.dia_das_batidas(col[cid], ate=agora).items():
+            for pk, dia in carga.dia_das_batidas(col[cid]).items():
                 marcas.setdefault(dia, []).append(pk)
             dias_batidas[cid] = marcas
```

**M13-unitario — T13, retira o horizonte do carregador unitário.**

```diff
--- a/app/ponto/supra_juiz.py
+++ b/app/ponto/supra_juiz.py
@@ -233,5 +233,5 @@
             from ponto.turnos import CargaDaJanela
             dias_batidas_do_colab = CargaDaJanela([colaborador], data, data).dia_das_batidas(
-                colaborador, ate=agora).values()
+                colaborador).values()
         else:
             dias_batidas_do_colab = dias_batidas
```

**M14 — T14, restaura as consultas de cadastro por dia.**

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1308,5 +1308,5 @@
     """
     import datetime
-    from functools import cache
+    from functools import cache, partial
 
     from colaboradores.models import Colaborador
@@ -1315,5 +1315,5 @@
     from ponto.janelas import janela_atual
     from ponto.management.commands.e6_oraculo import InsumosDoDono
-    from ponto.supra_juiz import cadastro_do_dia
+    from ponto.supra_juiz import cadastro_do_dia_carregado
     from ponto.turnos import CargaDaJanela
 
@@ -1356,7 +1356,5 @@
                 marcas.setdefault(dia, []).append(pk)
             dias_batidas[cid] = marcas
-            cadastros[cid] = cache(cadastro_do_dia(col[cid], carga.vinculos_de(cid),
-                                                   carga.celulas_de(cid, ini, fim), para_dono=True,
-                                                   dias_batidas=marcas))
+            cadastros[cid] = cache(partial(cadastro_do_dia_carregado, cid, agora=agora))
 
     ins, cxr_do = {}, None
```

## 5. Adequações de selos existentes

Três arquivos de teste adicionais precisaram de adequação ao contrato desta volta. [nao verificado]

- O selo da fábrica continua exigindo trava, guarda e escrita em atomic e passa a admitir a atualização dentro da guarda posterior. `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:209-249`
- O dublê da O66 passa a representar `CargaDaJanela` com o horizonte recebido. `app/chamados/tests/test_o66_classe_c_memoria.py:110-113`
- O dublê de falha no segundo dia passa a receber e encaminhar `agora`. `app/ponto/tests/test_col129_teto_vira_lista.py:126-130`

A testemunha anterior da carga unitária da C14 foi adaptada para conferir que o carregador em lote recebe a pergunta pelo mesmo colaborador e dia. `app/escala/tests/test_o143_batida_sem_vinculo.py:896-915`

## 6. Prova pendente

**LEI-AKITA:** origem=app/escala/services/previsto_cego.py:127, testemunha=app/ponto/management/commands/e6_oraculo.py:102, RED=app/escala/tests/test_o143_batida_sem_vinculo.py:320, quem-mais-le=censo da seção 3, juizes novos=0, padrao=Single Source of Truth

- Sintaxe dos nove arquivos alterados e aplicabilidade dos oito mutantes conferidas.
- Suíte, RED sobre a BASE, verde após a cura, morte dos mutantes, Ruff e preservação efetiva do acervo entregue [nao verificado]. [nao verificado]
- Certificação reservada ao Code e ao Opus verificador.

## 20/12 18:31 · sessao 4d9999e281ea · P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 1 | proximo: corrigir a comunicacao parcial e os efeitos externos anteriores ao commit | onde: app/chamados/services/acoes_disputa.py:164

## 1. Achados bloqueantes

**BLOQUEIA 1 — A regularização parcial ainda comunica resolução total.**

Contraexemplo concreto:

- Uma disputa contém duas perguntas respondidas. A primeira está validada, aguardando materialização. A segunda contém hora implausível, aguardando confirmação fundamentada. Ambas passam pela guarda de existência de resposta. `app/chamados/services/acoes_disputa.py:193-206`
- O materializador grava a primeira e conserva a segunda pendente. O resultado pode ser `materializadas=1, pendentes=1, disputa_fechada=False`. `app/chamados/services/materializacao.py:2376-2384,2466-2501`
- A nova função envia **“Supervisao resolveu sua disputa”** ao colaborador, enquanto o gestor recebe a informação de que resta uma pendência. `app/chamados/services/acoes_disputa.py:164-180,217-228`

O bloqueio 2 da mi3 foi curado para zero materializações sem fechamento. A mesma classe de comunicação falsa permanece no sucesso parcial, pelo modal e pelo detalhe. `app/chamados/services/fio.py:953-965`, `app/chamados/services/acoes_disputa.py:206-217`

**BLOQUEIA 2 — O rollback da validação pode deixar um push externo de cobrança já enviado.** [nao verificado]

Contraexemplo concreto pelo caminho de produção:

1. O gestor confirma uma hora implausível com motivo irregistrável. A materialização planta uma batida antes de tentar gravar `val_perg_disp`. `app/chamados/services/validacao.py:846-884`
2. O `post_save` da batida aciona o cartório, incluindo os dias anteriores aos dias julgados pelo salvamento. `app/ponto/signals.py:97-113,129-138,167-172`
3. Se um desses dias apresenta furo parcial sem chamado vivo, com célula existente e demais guardas satisfeitas, o cartório chama `_abrir_chamado`. Em escala operacional, esse emissor chama `push_supervisao` diretamente. `app/ponto/services/cartorio.py:2154-2166`, `app/ponto/management/commands/detectar_ausencias.py:588-601,788-799`
4. O envio chega a `webpush(...)` antes do desfecho da transação. Quando a trilha falha, o rollback desfaz a batida e o chamado criado, mas não recupera a notificação entregue, cujo endereço aponta para aquele chamado. `app/chamados/push_utils.py:34-46,89-111`, `app/chamados/services/validacao.py:882-895`

O teste de motivo irregistrável não verifica chamadas de push nem monta uma célula com emissão de cobrança nesse percurso. `app/chamados/tests/test_implausivel_exige_motivo.py:59-72,353-390`

Entrega efetiva em produção [nao verificado].

## 2. Portas e permissões

| Porta | Verificação |
|---|---|
| Detalhe | Encaminha confirmação e motivo ao escritor central. `app/chamados/views.py:515-534`, `app/chamados/services/acoes_disputa.py:27-31` |
| Fio e modal | Compartilham a casca e a validação sob trava. `app/chamados/services/fio.py:853-891`, `app/chamados/views.py:987-988` |
| Lote e copiloto | Reclassificam cada pergunta sob trava antes de validar. `app/chamados/services/validacao.py:1216-1244`, `app/core/views_ia.py:174-181` |
| Inline | Passa pela mesma guarda central. `app/chamados/views_cobrar.py:214-232` |
| Aplicativo, recebimento de foto | Delega sem confirmação automática. `app/api/foto_recebida.py:92-98` |
| Resolver da grade | **Porta adicional independente.** Encaminha confirmação, motivo e `somente_pergunta=True`. `app/ponto/services/veredito_celula.py:310-316` |
| Correção administrativa e declaração em texto | Delegam sem confirmação automática. `app/chamados/services/acoes_disputa.py:486`, `app/chamados/services/declaracao_texto.py:747-749` |
| Comando classe A | Delega sem confirmação automática. `app/chamados/management/commands/validar_classe_a.py:132` |

O bloqueio 1 da mi3 está fechado. O modal resolve o chamado pelo identificador e colaborador, verifica `pode_agir_chamado` e só então despacha a declaração. O detalhe conserva sua autorização contextual. `app/chamados/services/fio.py:824-836`, `app/chamados/views.py:453-455,511-513`

- Followup de outro chamado é recusado, pois as propostas são originadas em `ch.followups` e filtradas pelo identificador recebido. `app/chamados/services/declaracao_texto.py:638-639,680-683`
- Followup pertencente ao chamado de outro colaborador também fica fora desse conjunto. A hipótese de um followup de autoria alheia incorretamente vinculado ao próprio chamado permanece [nao verificado].
- A proposta é reconferida sob trava, e a validação recebe a resposta esperada. `app/chamados/services/declaracao_texto.py:685-693,747-749`

## 3. Atomicidade do motivo

O bloqueio 3 da mi3 está fechado quanto à persistência conjunta do aceite e da justificativa. `app/chamados/services/validacao.py:758,864-895`

| Caminho | Resultado |
|---|---|
| `devolvida=False` | Grava a trilha obrigatória dentro do atomic. `app/chamados/services/validacao.py:864-881` |
| `devolvida=True` | A devolução desfaz o carimbo de validação e recebe trilha própria. `app/chamados/services/validacao.py:303-339` |
| `devolvida=None` | Recusa repetida sem alteração de estado. Retorna antes da trilha de aceite comum. `app/chamados/services/validacao.py:327-328,902-906` |
| `somente_pergunta=True` | O fechamento eventual da disputa também antecede a trilha dentro do atomic. `app/chamados/services/validacao.py:860-884` |
| Aceite de folga | Segue sua porta e suas ações de auditoria próprias. `app/chamados/services/validacao.py:572-579,605-610,808-809` |
| Atomic externo do chamador | O rollback do atomic interno preserva a fronteira do chamador. `app/chamados/services/fio.py:878-891`, `app/chamados/services/validacao.py:758,882-895` |

**Falha SQL além do NUL:** o escritor possui savepoint próprio. Uma falha imediata do INSERT provoca rollback desse savepoint, é capturada pelo `engolir` e resulta em `None`. O serviço então marca o atomic do aceite para rollback. `app/core/observ.py:86-91,128-161`, `app/chamados/services/validacao.py:882-895`

A execução de falha SQL real, de restrição diferida ou de perda de conexão [nao verificado].

Há uma particularidade para `data_hora`. O juiz também a examina, enquanto o plantio avulso antecipado contempla `tipo_resposta='hora'`. Para `data_hora`, carimbo e motivo ficam juntos antes da materialização posterior. Uma recusa do plantio posterior pode deixar o aceite fundamentado registrado. `app/chamados/juizes.py:2265-2285`, `app/chamados/services/validacao.py:196-206,846-884,898-931`

## 4. Alcance do rollback e unicidade

- Batida, carimbo, atos de decisão, irmã validada no par e fechamento realizado dentro do atomic participam da mesma fronteira de rollback. `app/chamados/services/validacao.py:172-180,676-700,758-884`
- O recálculo mensal, o fechamento de becos e a retomada de regularizações são agendados por `on_commit`. Esses agendamentos feitos dentro do ato são descartados quando ele volta. `app/ponto/services/fechamento.py:2290-2296`, `app/chamados/signals.py:133-156,253-265`
- O tempo real da batida usa `pg_notify` pela conexão do banco, portanto participa da transação. `app/ponto/realtime.py:40-42`
- O push externo descrito no bloqueio 2 escapa dessa garantia. Escritas externas em cache ou arquivos de negócio [nao verificado]. [nao verificado]

As duas emissões de `val_perg_disp` são mutuamente exclusivas pelo predicado `imp`. A validação implausível aceita passa pelo escritor obrigatório, e a comum conserva `registrar_log`. `app/chamados/services/validacao.py:864-884,907-911`

A irmã implausível ainda sem validação continua impedida de receber aprovação por tabela. `app/chamados/services/materializacao.py:214-222`

Autoria e IP conservam a mesma derivação anterior, incluindo a requisição sintética sem request. `app/chamados/services/validacao.py:107-111,867-880`, `app/core/auditoria.py:18-23`, `app/core/observ.py:153-161`

Quanto ao número de erros, a trilha implausível agora conta `erros_proprios`, enquanto a comum continua contando a lista agregada. Os leitores específicos encontrados consultam existência ou conteúdo da trilha. Leitor que dependa do total agregado [nao verificado]. `app/chamados/services/validacao.py:871,898-911`, `app/chamados/tests/test_implausivel_exige_motivo.py:102-106,178-181`

## 5. Aviso de regularização

O controle positivo continua coberto quando ocorre materialização ou fechamento. `app/chamados/services/acoes_disputa.py:164-165`, `app/chamados/tests/test_implausivel_exige_motivo.py:326-345`

Existe escrita legítima fora dessa contagem. Uma colisão pode receber carimbo por fato ocupado e registro da recusa, enquanto `_materializar_uma` retorna falso. Se uma irmã continua pendente, o aviso fica suprimido. Isso é compatível com o critério D2 e exige cuidado com a linguagem de regularização, conforme o bloqueio 1. `app/chamados/services/materializacao.py:1899-1936,2184-2185,2490-2501`

## 6. REDs e mutantes

O placar da mi4 registra controle verde, RED e RED4 vermelhos e os onze mutantes mortos. `x_4_placar.txt:1-14` [nao verificado]

As mortes registradas são compatíveis com as seguintes asserções:

| Mutante | Proteção examinada |
|---|---|
| M1 | Ausência de motivo rejeitada. `app/chamados/tests/test_implausivel_exige_motivo.py:149-154` |
| M2 | Motivo composto por espaços rejeitado. Mesmo arquivo, `:149-154` |
| M3 | Preservação da hora plausível e da folga. Mesmo arquivo, `:167-195` |
| M4 | Motivo, horas e diferença presentes na trilha. Mesmo arquivo, `:102-110` |
| M5 | Declaração implausível permanece respondida sem plantio. Mesmo arquivo, `:228-243` |
| M6 | Despacho pelo modal. Mesmo arquivo, `:257-264` |
| M7 | Zero pushes sem regularização. Mesmo arquivo, `:305-324` | [nao verificado]
| M8 | Foto anterior preservada após falha da trilha. Mesmo arquivo, `:353-369` |
| M9 | Recusa com motivo irregistrável. Mesmo arquivo, `:377-385` |
| M10 | Permissão contextual do modal. Mesmo arquivo, `:266-292` |
| M11 | Pushes exigidos no controle positivo. Mesmo arquivo, `:342-345` | [nao verificado]

O RED4 apresenta as seis falhas correspondentes às curas da volta. O primeiro assert efetivamente atingido em cada execução e as causas dos nove erros do RED geral [nao verificado]. `x_4_placar.txt:2-3`

### Mi5 — teste sem banco [nao verificado]

O delta incorpora a função real `avisar_regularizacao` extraída da fonte, mantém os asserts anteriores e acrescenta a exigência de uma chamada a cada push. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:241-263`

O controle passou e os dois mutantes falharam no teste correspondente. `x_4_placar.txt:15-18` [nao verificado]

**FILA 1 — O RED sem banco pode morrer na montagem do teste.** [nao verificado]

Contraexemplo. Na base onde `avisar_regularizacao` ainda não existe, sua extração por `funcao(...)` pode levantar `StopIteration` antes de executar `regularizar`. A extração usa `next(...)` sem valor padrão. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:253`, `app/chamados/tests/e4_apoio.py:14-19`

O placar registra precisamente um erro nesse teste. A exceção efetiva e a correspondência individual dos dois mutantes da mi5 [nao verificado]. `x_4_placar.txt:16-18` [nao verificado]

A adequação da mi5 fortalece a prova comportamental. O mutante que retira a chamada ao aviso deve cair nos novos asserts, após os anteriores demonstrarem a materialização da irmã. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:257-263`

## 7. Classes históricas

- **Segundo juiz e derivação paralela:** permanece a consulta ao juiz existente. `app/chamados/services/validacao.py:795`, `app/chamados/juizes.py:2265-2285`
- **Ordem de trava:** preservada a aquisição anterior à releitura e à decisão. `app/chamados/services/validacao.py:758-786`
- **Competência entregue:** preservadas a consulta K6 anterior e a reconferência posterior ao plantio. `app/chamados/services/validacao.py:810-813,852-859`
- **Texto sem escape:** a descrição continua exibida por interpolação normal do template Django. `app/templates/core/log_auditoria.html:56,73`
- **Órfão:** curado o despacho inexistente da declaração pelo modal. `app/chamados/services/fio.py:824-836`
- **Selo sem mordida:** ressalva registrada na FILA 1, com os controles comportamentais preservados. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:257-263`

Os três itens de BACKLOG indicados não foram reabertos.

## 8. Certificação

O x_5 informa **20.972 testes, zero vermelhos, zero fora da catraca e Ruff zero**. `x_5_volta.txt:1` [nao verificado]

A reprodução independente, a identidade do HEAD Git da cópia e a incidência dos dois bloqueios em produção permanecem [nao verificado].

## 20/12 18:30 · sessao 1f3b820a9baa · MAPA-TRAVAS · sonda · origem=Code

RESUMO: saida simples | proximo: registrar aviso e fechar f6 | onde: CLAUDE.md:233-238

## 1. Resultado da sonda f6b

Execução completa segundo o dado fornecido (`sonda completa = 1/1`).

| Indicador | Resultado | Código de referência |
|---|---:|---|
| Contadores existentes e válidos | 4/4 | `app/pautas/models.py:159-171` |
| Contadores com chave inválida | 0 | `app/pautas/models.py:159-171` |
| Destinatários vivos sem contador | 0 | `app/pautas/services.py:382-391` |
| Contadores sem pauta viva | 0 | `app/pautas/models.py:57-64` |
| Contadores exatamente iguais | 4/4 | `app/pautas/services.py:394-395` |
| Contadores divergentes em não lidas | 0 | `app/pautas/services.py:394` |
| Contadores divergentes em atrasadas | 0 | `app/pautas/services.py:395` |

## 2. DIFF exato

| Indicador | Gravadas | Exatas | Faltantes | Excedentes |
|---|---:|---:|---:|---:|
| Não lidas | 919 | 919 | 0 | 0 |
| Atrasadas | 64 | 64 | 0 | 0 |

Fonte dos valores: dado raspado `f6b unidades_*`. Predicados conferidos em `app/pautas/services.py:394-395`.

- Divergência bruta: **0 destinatários**.
- Explicável pela última virada: **0**.
- Explicável por calendário antigo: **0**.
- Contadores lavrados antes de hoje: **0**.
- Divergência real: **0 destinatários**, com resíduo de 0 faltantes e 0 excedentes.

Fonte: dado raspado `f6b igualdade_exata`, `destinatario_anonimo` e `residuo_atrasadas_apos_calendario`. `app/pautas/models.py:163`, `app/pautas/services.py:389-395`, `app/pautas/management/commands/lavrar_pautas.py:1-9`.

## 3. Alcance

| Indicador | Universo | Divergência bruta | Divergência real | Referência |
|---|---:|---:|---:|---|
| Pautas | 920 | 0 | 0 | `app/pautas/models.py:57-64` |
| Colabs distintos identificados | 176 | 0 | 0 | `app/pautas/models.py:27-41` |
| Dia-colab distintos identificados | 117 | 0 | 0 | `app/chamados/juizes.py:90-136,346-350` |
| Pautas com competência identificada | 485 | 0 | 0 | `app/ponto/janelas.py:72-75` |
| Pautas em competência entregue | 199 | 0 | 0 | `app/folha/export.py:668-707` |
| Colabs em competência entregue | 54 | 0 | 0 | `app/folha/export.py:668-707` |
| Dia-colab em competência entregue | 94 | 0 | 0 | `app/folha/export.py:668-707` |

Fonte dos valores: dado raspado `f6b alcance_*`.

**Limite da identificação:** 723 pautas sem colab identificado, 869 sem dia-colab identificado e 170 de 301 referências a perguntas localizadas. O alcance integral dessas pautas permanece [nao verificado]. `app/pautas/models.py:27-41`, `app/chamados/services/competencia_trancada.py:252-253`.

## 4. Decisão da conferência_s5

**SAÍDA SIMPLES — aviso.** Os quatro contadores coincidem integralmente com os COUNTs exatos. A divergência real é zero, com zero colabs no alcance divergente. O corte de dez colabs não foi atingido. `app/pautas/services.py:382-398`, `CLAUDE.md:233-238`.

Dinheiro errado efetivamente exportado e vítimas históricas de concorrência: [nao verificado].

Nenhum arquivo criado, editado ou apagado durante a leitura.

## 20/12 18:29 · sessao 11b1cbea9451 · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: autorizar adequação do selo e do mutante anteriores à D1 | onde: app/ponto/tests/test_e4b_c5_sem_banco.py:1510

A D1 contradiz uma asserção existente que exige exatamente a ausência da trava do Colaborador durante a regeneração composta sem cobrança viva.

Dois arquivos fora da lista precisam de adequação:

- `app/ponto/tests/test_e4b_c5_sem_banco.py:1510-1512` — exige `cadastro.travar.assert_not_called()`.
- `app/chamados/tests/e4b_c7_mutantes.py:155-157` — o mutante existente protege precisamente o comportamento que D1 manda corrigir.

O conflito foi identificado por leitura estática. A execução permanece [nao verificado].

Interrompi conforme D6, antes de alterar arquivos. Preciso da autorização expressa para adequar esses dois selos ao novo contrato. Nenhuma suíte foi executada. [nao verificado]

## 20/12 18:28 · sessao 8494664e6fed · INTERVALO-PRE-ASSINALADO-CONTRATO · sonda · origem=Code

RESUMO: vermelho | proximo: completar i3 e diagnosticar a ausência de publicação nos dias mistos | onde: app/ponto/calculador/alimentacao.py:720-753

**Sonda parcial por prazo.** A saída registra `estado=parcial_prazo`, após o limite de 240 segundos previsto no anexo `mede.py`. A medida permanece inconclusiva para o LAÇO. `app/docs/CORTES.md:717`.

### Impacto observado

| Competência | Colabs apurados | Colabs distintos com dias mistos | Dia-colab misto | Colabs entregues com dias mistos |
|---|---:|---:|---:|---:|
| 10 | 698/698 | 11/512 | 16/7.745 | 0 |
| 11 | 89/654 | 2/81 | 2/1.192 | 0 |
| 12 | 0/0 | — | — | — |
| **Total** | **787/1.352 colab-comp** | **13/514** | **18/8.937** | **0** |

Fonte dos números: S3 raspado. Autoridades de apuração e classificação em `app/ponto/services/fechamento.py:1222-1227` e `app/ponto/calculador/alimentacao.py:45-64,612-619`.

- **13 colabs distintos, 18 dia-colab** apresentam composição mista. O universo de colabs efetivamente prejudicados permanece [nao verificado].
- **0/13 colabs e 0/18 dias** tiveram publicação capturada. Portanto, nenhuma contraprova financeira foi concluída. `app/ponto/calculador/alimentacao.py:720-753`.
- **11 colabs, 16 dias** possuem ambas as versões diárias gravadas, com divergência zero nas cinco rubricas examinadas. `app/ponto/services/fechamento.py:1453-1543`.
- **0/787 colab-comp** apresentou período normal sem dia atribuído, no recorte alcançado. `app/ponto/calculador/alimentacao.py:120-133`.

### Delta financeiro

Na competência 10, o S3 encontrou estas diferenças entre o mensal recalculado e o mensal gravado, em 11 comparações por rubrica. `app/ponto/services/fechamento.py:1215-1221`.

| Rubrica | Minutos líquidos | Minutos absolutos |
|---|---:|---:|
| HE 100% | +1.243,8 | 1.363,8 |
| HE 100% feriado | +1.243,8 | 1.363,8 |
| HE 100% noturna | −60 | 60 |
| HE 50% | 0 | 0 |
| HE 50% noturna | 0 | 0 |

As rubricas de HE 100% possuem sobreposição e sua soma duplicaria parcelas. `app/ponto/calculador/regras.py:905-913`.

A atribuição dessas diferenças à publicação mista está [nao verificado].

**Dinheiro errado exportado em reais: [nao verificado].** Houve zero TXT vigente capturado no universo alcançado e zero comparações efetivas de TXT. `app/folha/export.py:668-707,802-856`.

### Subestimação e superestimação

- **Subestimação:** novembro ficou parcial e dezembro sequer foi alcançado. O consumidor também pode deixar de chegar à publicação por ausência de dia valorável ou pendência de crédito. A causa concreta nos 18 dias está [nao verificado]. `app/ponto/calculador/alimentacao.py:595-643`.
- **Superestimação:** contar os 13 colabs mistos como afetados financeiramente confundiria exposição com alteração comprovada. A contraprova necessária compara a resposta com e sem publicação. `app/ponto/calculador/regras.py:905-921`.

**Decisão do LAÇO: vermelho.** Os 13 colabs expostos já ultrapassam o limiar de dez, mas a quantidade de afetados permanece [nao verificado]. A execução parcial e a ausência de comparação do dinheiro exportado impedem autorizar a saída simples. `CLAUDE.md:233-238`, `app/docs/CORTES.md:717`.

## 20/12 18:27 · sessao 555bb33e8075 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: diverge | proximo: voltar ao chat antes de registrar | onde: bin/handoff_sessao.sh:263-270

## 1. Fatos

- **Confere.** A trava usa `flock -w "$ESPERA" 9`, sem mecanismo explícito de ordenação por chegada. O código não garante FIFO. `bin/trava_teste.sh:35-42`.
- **Diverge.** `bin/handoff_sessao.sh` também tenta adquirir `/tmp/juliani_db_test.lock` mediante `flock -n "$_arq" true`. É uma sondagem breve de disponibilidade, sem execução de suite, mas adquire a mesma trava. `bin/handoff_sessao.sh:263-270`.

**O `ps` fornecido** mostra cinco processos `flock -w 43200 7` com idades de 03:18:21, 02:39:33, 02:33:46, 01:24:08 e 00:16:42. `anexo x_2_flock_vivos.txt:1-7`.

Há três limitações da prova:

- A cópia usa FD **9**, enquanto esses cinco processos usam FD **7**. `bin/trava_teste.sh:35-36`.
- O `ps` não identifica o arquivo aberto pelo FD 7, os chamadores, nem o instante de aquisição da trava. [nao verificado]
- As ultrapassagens atribuídas à volta_pr7 e à sonda_45b constam do aval, mas o `ps` isolado não as comprova. [nao verificado]

## 2. Dona pela ORDEM VIVA

**ESMERIL-DA-FABRICA.**

| Evidência | Conferência |
|---|---|
| `app/docs/BACKLOG.md:9` | ESMERIL-DA-FABRICA integra a raia INSTRUMENTO vigente. |
| `app/docs/BACKLOG.md:973` | TRAVA-MENOS-FILA trata da redução e medição da espera. |
| `app/docs/BACKLOG.md:3425` | TRAVA-SEM-DUPLICATA declara complemento de instrumento de `bin/trava_teste.sh`, com destino runner (ESMERIL). |
| `app/docs/BACKLOG.md:3428` | TRAVA-HIST-E-ESTADO tem o mesmo destino. |
| `app/docs/BACKLOG.md:1637` | O182 curada em 04/10, pela porta única da suite. |
| `app/docs/BACKLOG.md:2985` | ESMERIL-DA-FABRICA contém o programa de evolução do runner e seus contratos. |

O enquadramento como fatia da ESMERIL-DA-FABRICA confere. O encaixe técnico compete ao Code pela PARADA 5. `CLAUDE.md:207-211`, `app/docs/CORTES.md:756`.

## 3. Sobreposição com volta_a16c

**[nao verificado].** A cópia fornecida não contém `logs/ESMERIL-DA-FABRICA/` nem metadados Git para conferir:

- `volta_a16c/sha`;
- `volta_a16c/lanca.sh`;
- os arquivos alterados pelo commit testado; [nao verificado]
- o contrato integral dos itens 1 a 7.

O BACKLOG registra os contratos das etapas 3, 4 e 5, e o RELATO registra a dependência dos sete itens em relação à a13. Esses registros não demonstram o conjunto de arquivos da a16c. `app/docs/BACKLOG.md:2985`, `app/docs/RELATO.md:1891`, `app/docs/RELATO.md:1902`.

O encaixe sobre a a16c permanece [nao verificado].

## 4. CLAUDE.md, leis vivas e desenho

### Os “não respondem”

| Candidata | Conferência |
|---|---|
| O182 | Confere. Define a porta única e a exclusão mútua. `app/docs/BACKLOG.md:1637` |
| ESMERIL-3B, V2 e V3 | Confere quanto às substituições registradas. `app/docs/PROMPTS.md:3925-3934` |
| RUNNER-ORQUESTRADOR | Disciplina despacho dos passos e acionamento da sessão. `app/docs/CORTES.md:762-766` |
| DIAL-CODEX-2 | Disciplina vagas Codex. `app/docs/CORTES.md:798` |
| ESTOQUE-PARADO | Destina os saldos à etapa 3 da ESMERIL. `app/docs/CORTES.md:795` |
| ACORDA-FATIA2 | Encerrada em direção ao orquestrador. `app/docs/BACKLOG.md:2409` |

A ressalva é que o contrato anterior menciona uma fatia denominada “vez, falha e morte”. Seu conteúdo integral permanece [nao verificado]. `app/docs/RELATO.md:7268`.

### Existe lei escrita sobre a ordem da vez?

**Não encontrei uma regra FIFO geral para a aquisição da trava da VM.** Existem, contudo, precedências que precisam ser consideradas:

- **L-074** exige um run por vez e preservação do rc do processo. `app/docs/LEIS.md:103`.
- **PISTA-2-EM-USO-1611** determina que, quando a pista não responde, a lateral entra na VM atrás da espinha. As regras posteriores alteraram o roteamento, mas a revogação expressa dessa precedência permanece [nao verificado]. `app/docs/CORTES.md:638`, `app/docs/PROMPTS.md:2977`, `.claude/skills/suite-e-pistas/SKILL.md:16-19`.
- **ORDEM-VIVA-1912-1012** define precedência de vagas de Codex, volta e pista. Sua aplicação à aquisição de uma trava já solicitada permanece [nao verificado]. `app/docs/CORTES.md:830`.
- **ESMERIL-VOLTA-SOZINHA-V2** estabelece exclusividade temporária da VM durante a bateria de selos de host, seguida de retomada da fila. `app/docs/CORTES.md:862`.

A compatibilidade do FIFO com essas precedências merece conferência no encaixe da fatia. `CLAUDE.md:199-225`.

### PROIBIDO e PRONTO

**A implementação é plausível nos dois arquivos**, condicionada à conferência da a16c e à resolução da divergência sobre o handoff. O dispositivo e o selo isolado já existem. `bin/trava_teste.sh:21-42`, `bin/tests/test_trava_teste.sh:86-136`.

Desenho mínimo proposto, ainda [nao verificado]:

1. Registrar cada pedido com senha crescente, sob um `flock` curto do estado interno da própria fila. A chegada fica definida pelo instante desse registro.
2. Permitir somente ao primeiro da fila tentar adquirir o lock global existente.
3. Associar a cada pedido uma prova de posse por arquivo, liberada pelo kernel quando o esperante morre. PID vivo, sozinho, contraria a regra escrita. `bin/trava_teste.sh:11-12`.
4. Preservar o prazo de `--espera`, o default de 3600 segundos, o rc 75 e o rc do comando executado. `bin/trava_teste.sh:18-42`.
5. Preservar o FD da trava herdado pelos filhos, pois `suite.sh --na-vez` depende dessa posse. `bin/suite.sh:104-109`.
6. Manter o formato atual de `.quem` e acrescentar a fila à resposta de `--quem`. `bin/trava_teste.sh:28,37,40-41`.

O selo atual comprova serialização entre A e B e timeout com rc 75. Ainda faltam os REDs de três esperantes com ordem conhecida, morte na espera e exibição da fila. `bin/tests/test_trava_teste.sh:116-136`.

O pouso próprio de instrumento e o rito de concorrência continuam exigíveis, incluindo revisão, mutante e censo. `app/docs/LEIS.md:133`, `CLAUDE.md:171-175`.

### Censo de leitores

**Chamadores efetivos da trava:**

- `bin/suite.sh:888`
- `bin/pre-push.sh:142`
- `bin/regua.sh:165`
- `bin/regua_relogio.sh:51`
- `bin/vigia_arvore.sh:83,131`
- `bin/molde_fatia/rodar.sh:40`

**Outros consumidores do contrato:**

- `bin/handoff_sessao.sh:263-270` sonda diretamente o lock.
- `bin/tests/test_trava_teste.sh:102-114` copia e reaponta o script para isolamento.
- `bin/tests/test_suite_sh.sh:71-72` cobra a passagem pela trava.
- `bin/tests/test_handoff_sessao.sh:202` cobra a presença do lock no handoff.

**Arquivo `.quem`:** as leituras diretas encontradas estão no próprio script, em `bin/trava_teste.sh:28,37`. A interface de consulta para a sessão consta em `CLAUDE.md:144-149`. Leitores externos adicionais em produção [nao verificado].

## 5. ENTRADA-DE-OBRA e reincidência

ENTRADA-DE-OBRA não se aplica, pois a fatia pertence à obra existente. `CLAUDE.md:233-238`, `app/docs/BACKLOG.md:3425,3428`.

A repetição do episódio das 18:18 está **[nao verificado]**. O histórico `logs/trava_teste.hist` está indisponível nesta cópia. Existe contrato anterior para registrar pedido, início, fim, chamador, obra e rc. `app/docs/RELATO-ARQUIVO.md:48147`. Há também registro anterior da ausência desse histórico no main. `app/docs/RELATO-ARQUIVO.md:55046`.

**Conclusão:** dona identificada, desenho plausível, divergência comprovada na exclusividade de aquisição da trava, sobreposição e reincidência sem comprovação. O aval deve voltar ao chat antes do registro. `app/docs/BACKLOG.md:3425`, `bin/handoff_sessao.sh:263-270`, `anexo x_1_aval.txt:6`.

**Desvio da dieta:** a busca inicial listou de uma vez as 144 linhas de `bin/tests/test_trava_teste.sh`, excedendo a janela solicitada.

## 20/12 18:26 · sessao af3a6fba596f · - · - · origem=Ronald (tmux)

- L-074 exige exclusividade do banco e veredito pelo rc do processo. A regra viva do O182 fixa o comando da suite, o encaminhamento à trava e o significado do rc 75. Ambas deixam a ordem de aquisição indefinida. `app/docs/LEIS.md:103`, `CLAUDE.md:142-149`, `.claude/skills/suite-e-pistas/SKILL.md:13-25`.
- Candidata adicional relevante, PISTA-2-EM-USO-1611, estabelece que, na indisponibilidade da pista, a lateral entra na VM atrás da espinha. O roteamento posterior mudou os critérios de ingresso na VM, mas a revogação literal dessa precedência permanece [nao verificado]. `app/docs/CORTES.md:227`, `app/docs/CORTES.md:638`, `app/docs/PROMPTS.md:2977`, `.claude/skills/suite-e-pistas/SKILL.md:16-19`.
- ORDEM-VIVA-1912-1012 determina precedência de vagas Codex, volta e pista para SELOS-LENTOS → B3 → ESMERIL e PISTA-PESO. A aplicação dessa precedência à aquisição interna de uma trava já solicitada permanece [nao verificado]. `app/docs/CORTES.md:830`.
- A prioridade da principal sobre a raia BOs consta historicamente em `app/docs/PROMPTS.md:1101`; os limites dessa raia são referenciados em `.claude/skills/raias-e-pouso/SKILL.md:36-39`. ESMERIL-VOLTA-SOZINHA-V2 determinava exclusividade temporária durante a bateria de host da a11, já cumprida. `app/docs/CORTES.md:862`.
- RUNNER-ORQUESTRADOR, ESTOQUE-PARADO e DIAL-CODEX-2 tratam de despacho/acordar sessão, retirada de ACORDA da ordem viva e redução de vagas Codex, respectivamente. Nenhum estabelece FIFO da trava. `app/docs/CORTES.md:762-766`, `app/docs/CORTES.md:795`, `app/docs/CORTES.md:798`.
- A implementação deve respeitar RED primeiro, suite verde, verificação Codex, opus final, mutante e censo obrigatórios em concorrência, pouso próprio de instrumento e encaixe técnico pelo Code. `CLAUDE.md:171-175`, `app/docs/LEIS.md:133`, `CLAUDE.md:199-225`, `.claude/skills/paradas-e-avais/SKILL.md:41-46`.
- Para detectar desistências, a posse de um token por `flock` com liberação automática na morte é um desenho plausível [nao verificado]. PID como sinal suficiente contraria a lição escrita no próprio script. `bin/trava_teste.sh:11-12`, `.claude/skills/crons-e-tabuleiro/SKILL.md:19`. A divergência do outro adquirente, `bin/handoff_sessao.sh:263-270`, impede atestar exclusividade absoluta da solução restrita aos dois arquivos.
- ENTRADA-DE-OBRA incide sobre abertura de obra nova. `CLAUDE.md:233-238`.

## 20/12 18:25 · sessao 44c5df3ece8d · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: executar a sonda f6b em producao | onde: app/pautas/services.py:382-398

SONDA f6b:

```python
from collections import defaultdict
from datetime import date, timedelta
from functools import lru_cache
import logging
import re
import signal

from django.db import connection, transaction
from django.utils import timezone


def medir(hoje):
    from pautas.models import Pauta, ContadorPauta
    from pautas.services import _dia_da_ancora
    from chamados.models import ChamadoColaborador, PerguntaDisputa
    from chamados.juizes import dia_do_fato, _dia_de_turno_da_pergunta
    from chamados.services.fecho_runtime import MARCADOR
    from colaboradores.models import Colaborador, Empresa
    from ponto.janelas import janela_atual
    from folha.export import competencia_entregue
    from pautas.management.commands.pauta_pago_x_devido_exportada import (
        MARCA as MARCA_PAGO,
    )
    from ponto.services.autorizacao_he_periodo import MARCADOR_PAUTA as MARCA_HE

    linhas = []
    ontem = hoje - timedelta(days=1)

    def emitir(rotulo, **numeros):
        linhas.append(
            'f6b ' + rotulo + ' ' +
            ' '.join(f'{k}={int(v)}' for k, v in numeros.items())
        )

    # Universo REAL de pautas vivas.
    # app/pautas/models.py:57-64
    vivas = Pauta.objects.vivas().order_by()
    pautas = {
        p.pk: p for p in vivas.only(
            'destinatario_departamento',
            'destinatario_user_id',
            'ancora_tipo',
            'ancora_id',
            'texto',
        ).iterator(chunk_size=2000)
    }

    por_destino = defaultdict(set)
    for p in pautas.values():
        chave = (p.destinatario_departamento, p.destinatario_user_id)
        por_destino[chave].add(p.pk)

    # Fotografia integral dos valores lavrados.
    # app/pautas/models.py:159-171
    todos_cp = list(ContadorPauta.objects.order_by())

    cp = {}
    invalidos = []

    for c in todos_cp:
        if bool(c.departamento) == (c.user_id is not None):
            invalidos.append(c)
        else:
            cp[(c.departamento, c.user_id)] = c

    destinos_vivos = set(por_destino)
    destinos = set(cp) | destinos_vivos

    emitir(
        'universo',
        contadores=len(todos_cp),
        contadores_chave_valida=len(cp),
        contadores_chave_invalida=len(invalidos),
        destinatarios_vivos=len(destinos_vivos),
        destinatarios_uniao=len(destinos),
        destinatarios_vivos_sem_contador=len(destinos_vivos - cp.keys()),
        contadores_sem_pauta_viva=len(cp.keys() - destinos_vivos),
        pautas_vivas=len(pautas),
        invalidos_nao_lidas_gravadas=sum(c.nao_lidas for c in invalidos),
        invalidos_atrasadas_gravadas=sum(c.atrasadas for c in invalidos),
    )

    # Predicado literal de lavrar sobre o queryset REAL.
    # app/pautas/services.py:386-395
    def vencidas(base, dia):
        return base.filter(
            prazo__isnull=False,
            prazo__lt=dia,
        ).count()

    registros = {}
    divergentes = set()
    reais = set()
    so_virada = set()
    so_calendario_antigo = set()

    for i, chave in enumerate(
        sorted(destinos, key=lambda k: (k[0], k[1] or 0)), 1
    ):
        dep, uid = chave
        c = cp.get(chave)

        # Mesma selecao de destinatario de lavrar.
        # app/pautas/services.py:382-395
        base = (
            vivas.filter(destinatario_departamento=dep)
            if dep else vivas.filter(destinatario_user_id=uid)
        )

        n = base.filter(lido_em__isnull=True).count()
        a = vencidas(base, hoje)
        venceram_ontem = base.filter(prazo=ontem).count()

        ng = c.nao_lidas if c is not None else 0
        ag = c.atrasadas if c is not None else 0

        dn = n - ng
        da = a - ag

        # Contrafactual exclusivamente temporal, no universo vivo atual.
        # app/pautas/models.py:163
        # app/pautas/services.py:389-395
        # app/pautas/management/commands/lavrar_pautas.py:1-9
        dia_lavra = (
            timezone.localdate(c.lavrado_em)
            if c is not None else hoje
        )

        lavra_antiga = c is not None and dia_lavra < hoje

        a_data_lavra = (
            vencidas(base, dia_lavra) if lavra_antiga else a
        )

        novas_vencidas = a - a_data_lavra
        residuo = a_data_lavra - ag

        explicavel = (
            c is not None
            and lavra_antiga
            and da > 0
            and residuo == 0
        )

        a_virada = explicavel and novas_vencidas == venceram_ontem
        a_calendario_antigo = explicavel and not a_virada
        a_real = da != 0 and not explicavel

        bruto = c is None or dn != 0 or da != 0
        real = c is None or dn != 0 or a_real

        if bruto:
            divergentes.add(chave)
        if real:
            reais.add(chave)
        elif a_virada:
            so_virada.add(chave)
        elif a_calendario_antigo:
            so_calendario_antigo.add(chave)

        r = dict(
            linha=i,
            departamento=bool(dep),
            tem_contador=c is not None,
            vivas=len(por_destino[chave]),
            nao_lidas_gravadas=ng,
            nao_lidas_exatas=n,
            diff_nao_lidas=dn,
            atrasadas_gravadas=ag,
            atrasadas_exatas=a,
            diff_atrasadas=da,
            prazo_ontem=venceram_ontem,
            lavrado_antes_de_hoje=lavra_antiga,
            atrasadas_na_data_lavra=a_data_lavra,
            novas_vencidas_desde_lavra=novas_vencidas,
            diff_atrasadas_na_data_lavra=residuo,
            atrasadas_explicaveis_ultima_virada=a_virada,
            atrasadas_explicaveis_calendario_antigo=a_calendario_antigo,
            atrasadas_divergencia_real=a_real,
            divergencia_bruta=bruto,
            divergencia_real=real,
        )
        registros[chave] = r
        emitir('destinatario_anonimo', **r)

    valores = list(registros.values())
    existentes = [r for r in valores if r['tem_contador']]

    emitir(
        'igualdade_exata',
        contadores_comparados=len(existentes),
        contadores_iguais=sum(
            not r['divergencia_bruta'] for r in existentes
        ),
        contadores_diff_nao_lidas=sum(
            r['diff_nao_lidas'] != 0 for r in existentes
        ),
        contadores_diff_atrasadas=sum(
            r['diff_atrasadas'] != 0 for r in existentes
        ),
        contadores_diff_qualquer=sum(
            r['divergencia_bruta'] for r in existentes
        ),
        destinatarios_divergentes_brutos=len(divergentes),
        destinatarios_divergentes_reais=len(reais),
        destinatarios_somente_virada=len(so_virada),
        destinatarios_somente_calendario_antigo=len(so_calendario_antigo),
        contadores_atrasadas_explicaveis_ultima_virada=sum(
            r['atrasadas_explicaveis_ultima_virada'] for r in existentes
        ),
        contadores_atrasadas_explicaveis_calendario_antigo=sum(
            r['atrasadas_explicaveis_calendario_antigo'] for r in existentes
        ),
        contadores_atrasadas_divergencia_real=sum(
            r['atrasadas_divergencia_real'] for r in existentes
        ),
    )

    # Excesso e falta separados, sem cancelamento entre destinatarios.
    for campo in ('nao_lidas', 'atrasadas'):
        diffs = [r['diff_' + campo] for r in valores]
        emitir(
            'unidades_' + campo,
            gravadas=sum(r[campo + '_gravadas'] for r in valores),
            exatas=sum(r[campo + '_exatas'] for r in valores),
            faltantes=sum(max(d, 0) for d in diffs),
            excedentes=sum(max(-d, 0) for d in diffs),
        )

    residuos = [
        r['diff_atrasadas_na_data_lavra']
        for r in existentes if r['diff_atrasadas'] != 0
    ]
    emitir(
        'residuo_atrasadas_apos_calendario',
        faltantes=sum(max(d, 0) for d in residuos),
        excedentes=sum(max(-d, 0) for d in residuos),
    )

    # Identidade dos fatos pelas ancoras persistidas.
    # app/pautas/models.py:27-41
    # app/pautas/services.py:419-425
    donos = defaultdict(set)
    dias = defaultdict(set)
    competencias = {}
    chamado_por_pauta = {}
    perguntas_por_pauta = {}
    perguntas_declaradas = {}

    # Identificadores explicitos dos escritores de pautas de competencia.
    # app/chamados/services/fecho_runtime.py:43-84,116-125
    molde_e4b = re.compile(
        r'^' + re.escape(MARCADOR)
        + r' Lote [0-9a-f]{16}\. Competencia [^;]+;'
          r' chamado #(\d+)\. (\d+) pergunta\(s\):'
          r' (.*?)\. Reabertura recusada:'
    )

    # app/chamados/services/competencia_trancada.py:139,241-260
    molde_tranca = re.compile(
        r'^\[TRANCA\] Competencia \d{2}/\d{4} trancada: '
        r'(\d+) resposta\(s\).*? Perguntas: (.*)$'
    )

    # app/pautas/management/commands/pauta_pago_x_devido_exportada.py:37-54,169-171
    molde_pago = re.compile(
        r'^' + re.escape(MARCA_PAGO)
        + r' col(\d+) (\d{4}-\d{2})(?: -- | > )'
    )

    # app/ponto/services/autorizacao_he_periodo.py:180-189
    molde_he = re.compile(
        r'^' + re.escape(MARCA_HE)
        + r' col(\d+) \. competencia (\d{2})/(\d{4}) EXPORTADA \.'
    )

    teto = Pauta._meta.get_field('texto').max_length

    for pk, p in pautas.items():
        if p.ancora_tipo == 'dia':
            cid, dia = _dia_da_ancora(p.ancora_id)
            if cid is not None and dia is not None:
                donos[pk].add(cid)
                dias[pk].add((cid, dia))

        elif p.ancora_tipo == 'colab' and p.ancora_id.isdecimal():
            donos[pk].add(int(p.ancora_id))

        elif p.ancora_tipo == 'chamado' and p.ancora_id.isdecimal():
            chamado_por_pauta[pk] = int(p.ancora_id)

        elif p.ancora_tipo == 'competencia':
            try:
                eid, aaaamm = p.ancora_id.split(':', 1)
                d = date.fromisoformat(aaaamm + '-01')
                competencias[pk] = (int(eid), d.month, d.year)
            except ValueError:
                continue

            m = molde_e4b.match(p.texto)
            if m:
                chamado_por_pauta[pk] = int(m[1])
                perguntas_declaradas[pk] = int(m[2])
                perguntas_por_pauta[pk] = {
                    int(x) for x in re.findall(r'#(\d+)', m[3])
                }
                continue

            m = molde_tranca.match(p.texto)
            if m:
                lista = m[2]

                # Evita aceitar como PK um numero cortado no teto.
                # app/pautas/services.py:203-209
                if len(p.texto) == teto:
                    lista = re.sub(r'#\d+$', '', lista)

                perguntas_declaradas[pk] = int(m[1])
                perguntas_por_pauta[pk] = {
                    int(x) for x in re.findall(r'#(\d+)', lista)
                }
                continue

            m = molde_pago.match(p.texto)
            if m and m[2] == aaaamm:
                donos[pk].add(int(m[1]))
                continue

            m = molde_he.match(p.texto)
            if m and f'{m[3]}-{m[2]}' == aaaamm:
                donos[pk].add(int(m[1]))

    chamados = (
        ChamadoColaborador.objects.select_related('celula')
        .only(
            'colaborador_id', 'celula__data',
            'contexto_json', 'modulo_origem',
        )
        .in_bulk(set(chamado_por_pauta.values()))
    )

    qids = set().union(*perguntas_por_pauta.values())
    perguntas = (
        PerguntaDisputa.objects.select_related('disputa')
        .only('disputa__colaborador_id', 'conversa', 'data_evento')
        .in_bulk(qids)
    )

    # Dia forte do chamado e dia de turno da pergunta pelos juizes reais.
    # app/chamados/juizes.py:90-136,346-350
    for pk, chid in chamado_por_pauta.items():
        ch = chamados.get(chid)
        if ch is None:
            continue

        cid = ch.colaborador_id
        donos[pk].add(cid)

        if pautas[pk].ancora_tipo == 'chamado':
            d = dia_do_fato(ch, fortes=True)
            if d is not None:
                dias[pk].add((cid, d))

    for pk, ids in perguntas_por_pauta.items():
        for qid in ids & perguntas.keys():
            q = perguntas[qid]
            cid = q.disputa.colaborador_id
            donos[pk].add(cid)

            d = _dia_de_turno_da_pergunta(q)
            if d is not None:
                dias[pk].add((cid, d))

    colabs = (
        Colaborador.objects.select_related('empresa')
        .only('empresa_id', 'empresa__dia_inicio_competencia')
        .in_bulk(set().union(*donos.values()))
    )

    empresas = Empresa.objects.only('pk').in_bulk({
        t[0] for t in competencias.values()
    })

    comp_identificada = defaultdict(set)
    comp_entregue = defaultdict(set)
    colabs_entregues = defaultdict(set)
    dias_entregues = defaultdict(set)
    dias_com_comp = defaultdict(set)

    @lru_cache(None)
    def entregue(e, m, a):
        # Juiz unico da entrega vigente.
        # app/folha/export.py:668-707
        return competencia_entregue(e, m, a)

    for pk, p in pautas.items():
        donos[pk] &= colabs.keys()
        dias[pk] = {
            (cid, d) for cid, d in dias[pk]
            if cid in colabs
        }

        if p.ancora_tipo == 'competencia':
            t = competencias.get(pk)
            if t is not None and t[0] in empresas:
                comp_identificada[pk].add(t)
                dias_com_comp[pk] |= dias[pk]

                if entregue(*t):
                    comp_entregue[pk].add(t)
                    colabs_entregues[pk] |= donos[pk]
                    dias_entregues[pk] |= dias[pk]

            continue

        for cid, d in dias[pk]:
            emp = colabs[cid].empresa

            # Competencia que contem o dia, pelo corte real da empresa.
            # app/ponto/janelas.py:72-75
            _, fim = janela_atual(d, emp)
            t = (emp.pk, fim.month, fim.year)

            comp_identificada[pk].add(t)
            dias_com_comp[pk].add((cid, d))

            if entregue(*t):
                comp_entregue[pk].add(t)
                colabs_entregues[pk].add(cid)
                dias_entregues[pk].add((cid, d))

    def uniao(mapa, ids):
        return set().union(*(mapa[pk] for pk in ids))

    def alcance(rotulo, ids, **extras):
        cs = uniao(donos, ids)
        ds = uniao(dias, ids)

        emitir(
            rotulo,
            **extras,
            pautas=len(ids),
            colabs_distintos=len(cs),
            dia_colab_distintos=len(ds),
            pautas_competencia_identificada=sum(
                bool(comp_identificada[pk]) for pk in ids
            ),
            pautas_competencia_entregue=sum(
                bool(comp_entregue[pk]) for pk in ids
            ),
            colabs_competencia_entregue=len(
                uniao(colabs_entregues, ids)
            ),
            dia_colab_competencia_entregue=len(
                uniao(dias_entregues, ids)
            ),
            dia_colab_competencia_identificada=len(
                uniao(dias_com_comp, ids)
            ),
            pautas_sem_colab_identificado=sum(
                not donos[pk] for pk in ids
            ),
            pautas_sem_dia_colab_identificado=sum(
                not dias[pk] for pk in ids
            ),
            referencias_perguntas_declaradas=sum(
                perguntas_declaradas.get(pk, 0) for pk in ids
            ),
            referencias_perguntas_localizadas=sum(
                len(perguntas_por_pauta.get(pk, set()) & perguntas.keys())
                for pk in ids
            ),
        )

    alcance('alcance_universo', set(pautas))

    for chave in divergentes:
        alcance(
            'alcance_destinatario_anonimo',
            por_destino[chave],
            linha=registros[chave]['linha'],
        )

    alcance(
        'alcance_divergencia_bruta',
        uniao(por_destino, divergentes),
    )
    alcance(
        'alcance_divergencia_real',
        uniao(por_destino, reais),
    )
    alcance(
        'alcance_somente_virada',
        uniao(por_destino, so_virada),
    )
    alcance(
        'alcance_somente_calendario_antigo',
        uniao(por_destino, so_calendario_antigo),
    )

    # Contadores malformados podem apontar simultaneamente para dois
    # destinatarios. Mede o alcance identificavel dessas chaves.
    candidatos_invalidos = set()
    for c in invalidos:
        if c.departamento:
            candidatos_invalidos.add((c.departamento, None))
        if c.user_id is not None:
            candidatos_invalidos.add(('', c.user_id))

    alcance(
        'alcance_chaves_invalidas',
        uniao(por_destino, candidatos_invalidos),
    )

    return linhas


def limite(*args):
    raise TimeoutError()


nivel = logging.root.manager.disable
antigo = signal.signal(signal.SIGALRM, limite)
logging.disable(logging.CRITICAL)
signal.alarm(235)

try:
    with transaction.atomic():
        try:
            with connection.cursor() as cursor:
                cursor.execute(
                    'SET TRANSACTION ISOLATION LEVEL '
                    'REPEATABLE READ, READ ONLY'
                )
                cursor.execute("SET LOCAL statement_timeout = '30s'")
                cursor.execute('SELECT statement_timestamp()')
                instante = cursor.fetchone()[0]

            linhas = medir(timezone.localdate(instante))
        finally:
            transaction.set_rollback(True)

    for linha in linhas:
        print(linha)

    print('f6b sonda completa = 1/1')

except Exception:
    print('f6b sonda completa = 0/1')

finally:
    signal.alarm(0)
    signal.signal(signal.SIGALRM, antigo)
    logging.disable(nivel)
```

## 1. O que cada número responde

| Saída | Pergunta respondida | Fonte |
|---|---|---|
| `universo` | Quantos contadores existem, quantos destinatários têm pautas vivas e quantos estão sem contador? | `app/pautas/models.py:57-64,143-171` |
| `destinatario_anonimo` | Quais são os valores gravados, os COUNTs exatos e as diferenças de cada destinatário? | `app/pautas/services.py:382-398` |
| `igualdade_exata` | Quantos contadores coincidem integralmente com seus universos reais? | `app/pautas/services.py:386-395` |
| `unidades_nao_lidas` e `unidades_atrasadas` | Quantas unidades faltam ou sobram, inclusive quando diferenças entre destinatários se compensariam na soma? | `app/pautas/services.py:394-395` |
| `residuo_atrasadas_apos_calendario` | Quanto da diferença permanece após considerar a data da última lavra? | `app/pautas/models.py:163`, `app/pautas/services.py:389-395` |
| `alcance_divergencia_bruta` | Quantas pautas, colaboradores distintos e dia-colab pertencem aos destinatários com alguma divergência? | `app/pautas/models.py:27-41,57-64` |
| `alcance_divergencia_real` | Qual é o alcance identificado das divergências que exigem a decisão da conferência? | `CLAUDE.md:233-238` |
| `competencia_entregue` | Qual parcela desse alcance está associada a competência com TXT vigente? | `app/folha/export.py:668-707` |

A sonda chama o queryset real `Pauta.objects.vivas()` e aplica os filtros literais de leitura de `lavrar`. A função `lavrar` contém operações de escrita, enquanto os dois COUNTs estão disponíveis diretamente pelo queryset. `app/pautas/models.py:57-64`, `app/pautas/services.py:382-398`.

## 2. Separação da virada do dia

- **Última virada:** contador lavrado antes de hoje, déficit de atrasadas exatamente explicado pelas pautas atualmente vivas com prazo igual a ontem.
- **Calendário antigo:** déficit integralmente explicável pelos vencimentos acumulados desde uma lavra anterior.
- **Divergência real:** diferença de não lidas, ausência de contador ou diferença de atrasadas incompatível com a passagem da data no universo vivo atual.

A fundamentação está no campo `lavrado_em`, no predicado de vencimento e na finalidade declarada do cron. `app/pautas/models.py:163`, `app/pautas/services.py:389-395`, `app/pautas/management/commands/lavrar_pautas.py:1-9`

[truncado em 20000 de 21653 caracteres]

## 20/12 18:25 · sessao 4b9e0c460cc2 · - · - · origem=Ronald (tmux)

**Dono confirmado: ESMERIL-DA-FABRICA.** Está na raia INSTRUMENTO vigente (`app/docs/BACKLOG.md:9`). TRAVA-SEM-DUPLICATA e TRAVA-HIST-E-ESTADO têm destino explícito `runner (ESMERIL)` e citam o próprio `bin/trava_teste.sh` (`app/docs/BACKLOG.md:3425,3428`). TRAVA-MENOS-FILA trata da redução e medição da espera (`app/docs/BACKLOG.md:973`).

Os “não respondem” conferem, com ressalvas:

- O182 curada em 04/10 institui a porta única da suite (`app/docs/BACKLOG.md:1637`).
- Os avais anteriores do orquestrador foram substituídos (`app/docs/PROMPTS.md:3925,3931–3934`). O contrato antigo tinha uma fatia denominada “vez, falha e morte”, cujo conteúdo integral está [nao verificado] (`app/docs/RELATO.md:7268`).
- RUNNER-ORQUESTRADOR disciplina despacho de etapas e acionamento da sessão (`app/docs/CORTES.md:762–764`).
- DIAL regula vagas Codex; ESTOQUE-PARADO destina saldos ao orquestrador; ACORDA-FATIA2 foi encerrada (`app/docs/CORTES.md:798,795`, `app/docs/BACKLOG.md:2409`).

**Restrição de encaixe:** o corte da fatia REGISTRO DO JOB proíbe mudar fluxo ou ordem dos jobs (`app/docs/CORTES.md:756`). A cura da ordem da VM exige fatia própria, preservando a exclusividade da VM durante a bateria de selos de host da ESMERIL (`app/docs/CORTES.md:862`).

O diretório `logs/ESMERIL-DA-FABRICA` está ausente da cópia. Contratos integrais e sobreposição com a volta_a16c estão [nao verificado].

## 20/12 18:24 · sessao 2332dc682444 · - · - · origem=Ronald (tmux)

### Sobreposição — item 3

- A cópia fornecida não contém `logs/ESMERIL-DA-FABRICA/`, nem metadados Git. A leitura do `sha`, do `lanca.sh` e do diff testado pela `volta_a16c` é [nao verificado].
- O BACKLOG registra os contratos das etapas 3, 4 e 5, mas não enumera seus arquivos. O RELATO informa que sete itens dependem da a13. `app/docs/BACKLOG.md:2985`, `app/docs/RELATO.md:1891`, `app/docs/RELATO.md:1902`.
- A eventual sobreposição com `bin/trava_teste.sh` ou `bin/tests/test_trava_teste.sh` permanece [nao verificado].

### Histórico — item 5

- O contrato anterior previa histórico de pedido, início, fim, obra, chamador e rc. `app/docs/RELATO-ARQUIVO.md:48147`.
- Há registro anterior de que `trava_teste.hist` não existia no main. `app/docs/RELATO-ARQUIVO.md:55046`.
- O histórico está ausente da cópia fornecida. A própria regra de medição manda declarar essa lacuna. Repetição da ultrapassagem de 18:18 [nao verificado]. `app/docs/RELATO.md:12712`.

### Ressalvas sobre as regras vigentes

- A exclusividade da ESMERIL na VM termina com a bateria de selos de host. `app/docs/CORTES.md:862`, `app/docs/LEIS.md:573`.
- O fallback de lateral à VM prevê entrada atrás da espinha. `app/docs/CORTES.md:638`.
- A ORDEM VIVA possui precedência de despacho para determinadas obras na primeira vaga de Codex, volta ou pista. `app/docs/CORTES.md:830`.
- A decisão explícita por ordem de chegada sem ultrapassagem refere-se à PISTA-PESO. `app/docs/RELATO.md:11799`, `app/docs/RELATO.md:11844`.
- A L-074 determina um run por vez e veredito pelo rc. `app/docs/LEIS.md:103`.

## 20/12 18:22 · sessao 433ac2f692e6 · INTERVALO-PRE-ASSINALADO-CONTRATO · sonda · origem=Code

RESUMO: saida simples | proximo: consolidar i2 com i1 e i3 no LACO | onde: app/docs/CORTES.md:717

**i2 — resultado no snapshot fornecido.** Estado `completo`, com zero candidatos à sobreposição escalar examinada. `app/ponto/management/commands/reconciliar_grade.py:193-201`.

| Comp. | Colabs candidatos/universo | Dia-colab afetados | Colabs em comp. entregue |
|---|---:|---:|---:|
| 10 | 0/557 | 0/0 | 0/557 |
| 11 | 0/558 | 0/0 | 0/558 |
| 12 | 0/556 | 0/0 | 0/556 |
| **Total** | **0/558** | **0/0** | **0/558** |

Fonte numérica: dado raspado S2. Autoridades: `app/ponto/management/commands/reconciliar_grade.py:82-105,193-201`, `app/folha/export.py:668-707`.

- **1.671 colab-comp:** soma dos universos das três competências, correspondentes a 558 colaboradores distintos.
- **Zero afetados:** nenhuma ata escalar candidata, cobrança obsoleta ou falta nominal descartada observada. `reconciliar_grade.py:193-201,228-247,308-323`.
- **Grade obtida 0/0:** nenhum candidato chegou à avaliação da grade. `reconciliar_grade.py:115-120,193-201`.
- **Delta em dinheiro:** [nao verificado]. A entrega por TXT vigente foi zero no universo medido. `app/folha/export.py:668-707`.

**Limites**

- Subestima a incidência potencial após nova lavratura pela f21f, pois depende de atas escalares previamente gravadas. `app/ponto/services/cartorio.py:1773-1800`.
- Pode superestimar cobranças efetivamente alteradas ao incluir CREATE planejado e órfãs com fio preso. Nesta rodada, ambos deram zero. `reconciliar_grade.py:242-247,485-493`.

**LAÇO:** saída simples para o recorte observado de i2, com zero afetados e zero em competência entregue. A redução da obra inteira, a incidência pós-lavratura e a ausência histórica de dinheiro errado exportado permanecem [nao verificado]. `app/docs/CORTES.md:717`.

## 20/12 18:22 · sessao 0a5b5e98957c · O38 · construtor · origem=Code

RESUMO: achado | proximo: certificar REDs e mutantes no Code | onde: app/chamados/services/validacao.py:1284

## Diff

Cura construída na cópia da O38. Quatro arquivos alterados, com 246 inserções e 28 remoções.

- B1 — Releitura final da identidade da validação e da materialização. `app/chamados/services/validacao.py:1284`
- B2 — Avisos das irmãs filtrados pelo estado final, com atualização da causa por dono. Inline e lote usam a mesma função. `app/chamados/services/validacao.py:1256`, `app/chamados/views_cobrar.py:240`, `app/chamados/services/validacao.py:1419`
- B3 — Copiloto apresenta os avisos e condiciona “Todos entraram” à ausência de pendências. `app/templates/core/_copiloto.html:255`

A distinção entre batida criada e reaproveitada conserva a informação do materializador, condicionada ao carimbo final. `app/chamados/services/validacao.py:1243`, `app/chamados/services/validacao.py:1316`

## REDs e mutantes para certificação

| RED | Mutante |
|---|---|
| B1 inline — `test_validar_diz_o_desfecho.py:450` | Em `validacao.py:1307`, trocar `if sem_gravar:` por `if sem_gravar or erros:`. |
| B1 lote — `test_validar_diz_o_desfecho.py:493` | Em `validacao.py:1248`, trocar `pk not in validacoes` por `pk in validacoes`. |
| B2 irmã posteriormente materializada — `test_validar_diz_o_desfecho.py:526` | Em `validacao.py:1299`, retirar `sem_gravar and` da condição. |
| B2 mudança de causa — `test_validar_diz_o_desfecho.py:526` | Em `validacao.py:1256`, trocar a atribuição por `irmas.setdefault(dono, [erro])`. |
| B3 apresentação — `test_validar_diz_o_desfecho.py:573` | Remover `_copiloto.html:260`. |
| B3 mensagem de sucesso — `test_validar_diz_o_desfecho.py:573` | Em `_copiloto.html:258`, trocar o `else if` por `else`. |

## Prova

- `ast.parse` dos três arquivos Python e `git diff --check` passaram.
- Conferência isolada do JavaScript reproduziu B3 na base. Os quatro cenários passaram na cópia e os dois mutantes B3 falharam nessa conferência. `app/templates/core/_copiloto.html:248`
- Ruff indisponível e suíte Django não executada. REDs e mutantes B1/B2 aguardam certificação pelo Code. [nao verificado] [nao verificado]

LEI-AKITA: origem=app/chamados/services/validacao.py::recolher_validacoes_do_clique, testemunha=leitura do ato no fim do clique, RED=chamados.tests.test_validar_diz_o_desfecho, quem-mais-le=toast inline, JSON do lote, botao do Copiloto, chat do Copiloto, juizes novos=0, padrao=juiz unico.

## 20/12 18:20 · sessao 66d882c8a3e5 · INTERVALO-PRE-ASSINALADO-CONTRATO · sonda · origem=Code

RESUMO: vermelho | proximo: confirmar cobertura da i1 e apurar dinheiro exportado | onde: app/docs/CORTES.md:717

**S1 — execução completa**, uma execução, sem erro reportado no dado raspado. `mede.py:217-240` (anexo).

| Competência | Colabs distintos afetados | Dia-colab afetados | Colabs em entregue |
|---|---:|---:|---:|
| 10 | 0/0 | 0/0 | 0/0 |
| 11 | 0/0 | 0/0 | 0/0 |
| 12 | 0/0 | 0/0 | 0/0 |
| Total deduplicado | 0/0 | 0/0 | 0/0 |

Fonte: saída S1 fornecida, `mede.py:261-271`.

**O que os zeros respondem**

- `entregues`, `fora_horizonte`, `alvos`: universo filtrado vazio. `mede.py:118-168`.
- `julgados`, `guarda_examinada`, `sem_guarda_examinada`: nenhuma célula submetida ao julgamento. `mede.py:170-178`.
- `pulos_legados` e suas duas variantes: nenhuma reprodução observada. `mede.py:180-186`.
- `afetados` e suas subdivisões: nenhuma alteração de DNA demonstrada. `mede.py:188-206`.
- `trilha_inconclusiva`, `trilha_sem_contraexemplo`: nenhuma trilha examinada. `mede.py:188-206`.
- Delta financeiro em minutos ou reais: [nao verificado].

**Limites da sonda**

- **Subestima:** exclui impressões com separador, células sem reescrita posterior ao julgamento e competências fora do recorte. `mede.py:118-150`, `app/ponto/services/cartorio.py:595-608`.
- **Pode superestimar:** uma diferença de DNA com versão e marcos iguais pode ser contabilizada como afetação sem demonstrar mudança no veredito ou nas rubricas. `mede.py:194-204`.

**Decisão do LAÇO:** zero afetados no universo filtrado. A cobertura desse universo e a ausência de dinheiro errado exportado permanecem [nao verificado]. A condição para saída simples ainda não está demonstrada. `CLAUDE.md:233-238`, `app/docs/CORTES.md:717`.

## 20/12 18:18 · sessao 7da6cd29048f · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado — 2 obras, 3 fatias com saída simples e f6 dependente de uma medida | proximo: contratar f1 e f4-credenciais e medir a igualdade exata dos contadores da f6 | onde: CLAUDE.md:233-238, app/pautas/services.py:382-398

## 1. Resultado da ENTRADA-DE-OBRA

| Fatia | Decisão | Número decisivo |
|---|---|---|
| f1 — Vínculo, folga e célula | **OBRA** | 15 colabs e 106 dia-colab com mudança contrafactual de A2 |
| f2 — Regularização | **SAÍDA SIMPLES — aviso** | 0 colabs no universo auditado |
| f3 — Matrícula | **SAÍDA SIMPLES — aviso cadastral** | 0/1.016 colabs atualmente sem matrícula |
| f4 — Normalização | **SAÍDA SIMPLES — aviso cadastral** | 0 candidatos à normalização |
| f4 — Credenciais | **OBRA** | 220 desligados alcançáveis pelo reset padrão, com 702 dia-colab associados |
| f5 — Lotes de atendimento | **SAÍDA SIMPLES — aviso** | 0 colabs e 0 coortes de múltiplos donos no recorte |
| f6 — ContadorPauta | **MEDIDA PENDENTE** | 0/4 contadores certamente divergentes por excesso. Divergência exata [nao verificado] |

Fonte dos números: anexos x_1 a x_6 fornecidos. Critério decisório: `CLAUDE.md:233-238`.

**Ressalva da conferência.** Os anexos contêm os laudos com os números consolidados e referências ao `mede.py`. A saída bruta integral e o código das sondas não estão disponíveis. Foi possível conferir a coerência aritmética e os seletores de negócio na cópia. A recontagem independente dos universos e a identidade Git do hash informado permanecem [nao verificado].

O corte exige alcance medido em colaboradores e dias. Para f1, adoto o impacto contrafactual medido. Para f4-credenciais, o alcance direto do escritor existente quando executado. A quantidade de vítimas de concorrência efetivamente ocorrida permanece [nao verificado]. `CLAUDE.md:233-238`.

## 2. Conferência por fatia

### f1 — Vínculo, folga e célula

**1. JÁ FAZ? Parcialmente.**

Já existe produtor único do DNA e julgamento da célula. A regeneração adquire Empresa e Colaborador condicionalmente à presença de cobrança, enquanto a edição humana adquire Colaborador e CelulaDia antes da escrita. A regeneração ainda pode decidir sobre vínculo ultrapassado e sobrescrever o DNA de uma edição concorrente. `app/ponto/management/commands/gerar_celulas.py:73-90`, `app/ponto/portas/celula.py:267-282,341-357,726-741`.

**2. QUANTO AFETA?**

| Medida | Colabs | Dia-colab |
|---|---:|---:|
| Examinados | 723 | 55.165 |
| Geradora sem cobertura | 160 | 3.807 |
| Juiz sem dono | 156 | 4.760 |
| Dono diferente sem célula | 10 | 160 |
| DNA comparável | 693 | 50.623 |
| DNA divergente até hoje | 17 | 186 |
| DNA divergente futuro | 2 | 22 |
| Previsto mudaria | 17 | 119 |
| A2 mudaria | **15** | **106** |

Todos os recortes informados têm zero colabs e zero dias em competência entregue. Delta absoluto de previsto de 70.120 minutos. Fonte: x_1, referências `mede.py:220-248`.

Conferência dos contadores:

- 49.468 + 1.155 = 50.623 dias comparáveis. Restam 4.542 dias excluídos da comparação.
- 186 + 22 = 208 dias divergentes. Os colaboradores do passado e do futuro podem coincidir.
- Os 106 dias com A2 alterado pertencem ao universo de 208 dias divergentes.
- Edição × regeneração registrou somente 3 colabs e 3 dias coincidentes. Nas reescritas com alteração cadastral, houve 5/282 colabs e 47/7.598 dias com DNA divergente.

Fonte: x_1, referências `mede.py:220-248,260-318`.

A comparação financeira teve universo vazio. Dinheiro errado efetivamente exportado [nao verificado]. x_1, referência `mede.py:323-399`.

**Limites.** A sonda superestima possível dano ao incluir divergência histórica legitimamente irretroativa e coincidência por dia civil. Subestima ao excluir células editadas, ausentes e dias sem DNA comparável. A alteração de A2 inclui mudança em `era_dia_previsto`. `app/ponto/management/commands/tripwire_celulas.py:1-7`, `app/ponto/portas/celula.py:341-357`, x_1, referências `mede.py:208-215,220-228,260-318`.

**3. CABE NA ORIGEM? Sim.**

A aquisição antecipada e a releitura cabem nas portas existentes. É necessário alcançar também os chamadores que já escreveram vínculo ou travaram célula antes da regeneração. `app/colaboradores/services/vinculo.py:313-425`, `app/ponto/services/cadastro_futuro.py:30-66`.

**DECISÃO — OBRA**, pelo alcance contrafactual de 15 colabs e 106 dias, associado à lacuna estrutural demonstrada. `CLAUDE.md:233-238`, `app/ponto/portas/celula.py:267-357`, x_1.

### f2 — Regularização de turno

**1. JÁ FAZ? Parcialmente.** Utiliza o pareador oficial, mas decide antes do atomic e escreve Justificativa antes de tratar ausências e chamados. A aprovação do DP já oferece o molde de aquisição antecipada dos donos. `app/ponto/services/regularizacao.py:52-66,87-135`, `app/ponto/services/justificativa.py:319-335`.

**2. QUANTO AFETA?** Zero atos auditados, justificativas, colaboradores e dia-colab. Zero em entregue e zero justificativas comparadas nos dois TXT. O universo começa em 21/09/2026 e está vazio. x_2, referência `mede.py:25-78`.

A sonda subestima atos sem auditoria e estados posteriormente modificados. A auditoria admite falha sem desfazer o negócio. Uma coincidência temporal, caso existisse, poderia superestimar concorrência. `app/core/observ.py:94-154`, `app/ponto/services/regularizacao.py:98-121,143-151`.

**3. CABE NA ORIGEM? Sim.** Existe a aquisição antecipada utilizada pela aprovação, reaproveitável caso apareça alcance suficiente. `app/ponto/services/justificativa.py:319-335`.

**DECISÃO — SAÍDA SIMPLES, aviso de universo auditado vazio.** Número decisivo: **0 colabs observados**. Dano fora da auditoria e dinheiro errado exportado [nao verificado]. `CLAUDE.md:233-238`, x_2.

### f3 — Matrícula

**1. JÁ FAZ? Parcialmente.** O `save()` trava e relê a maior matrícula. Entretanto, a edição integral pode adquirir primeiro o colaborador editado, e uma gravação parcial pode deixar a matrícula calculada fora de `update_fields`. Sem atomic externo, a trava interna pode terminar antes do `save` principal. `app/colaboradores/models.py:419-439`, `app/colaboradores/services/colaborador.py:126-160`.

**2. QUANTO AFETA?**

| Medida | Colabs | Dia-colab |
|---|---:|---:|
| Matrícula ausente atual | **0/1.016** | — |
| Atos com trilha | 538 | 624 |
| Última atualização | 532 | 532 |
| Edição genérica | 171 | 176 |
| Adição ao posto | 20 | 21 |
| Transferência | 80 | 100 |
| Adição × transferência no mesmo dia | 0/99 | 0/121 |
| Adição × edição no mesmo dia | 0/190 | 0/197 |
| Adição × última atualização no mesmo dia | 1/537 | 1/552 |

Zero colabs e zero dias em entregue. Fonte: x_3, referências `mede.py:89-139`.

Os denominadores diários conciliam: 21 + 100 = 121, 21 + 176 = 197 e 21 + 532 − 1 = 552. Os universos de colaboradores são uniões de distintos. Os 538 colaboradores com trilha medem atividade cadastral. x_3, referências `mede.py:103-134`.

A sonda subestima matrículas historicamente ausentes e transações abortadas. Superestima conflito ao utilizar edição genérica e coincidência civil. O TXT utiliza `codigo_dominio`. `app/folha/export.py:838-850`, x_3, referências `mede.py:37-84,118-139`.

**3. CABE NA ORIGEM? Sim.** A geração da matrícula já está concentrada no escritor de Colaborador. `app/colaboradores/models.py:427-439`.

**DECISÃO — SAÍDA SIMPLES, aviso cadastral sem pendências atuais.** Número decisivo: **0/1.016**. Dano histórico e dinheiro errado exportado [nao verificado]. `CLAUDE.md:233-238`, x_3.

### f4 — Normalização e credenciais

Há dois resultados distintos nesta fatia.

**1. JÁ FAZ? Parcialmente.**

- Normalização já valida identificadores, mas escreve Colaborador antes de Empresa. `app/colaboradores/management/commands/normalizar_identificadores.py:89-112`.
- Credenciais já possui porta central. O reset grava User integralmente antes de atualizar Colaborador. O desligamento adquire Colaborador antes de bloquear User. `app/core/credenciais.py:47-80`, `app/colaboradores/services/desligamento.py:158,230-232`.

**2. QUANTO AFETA?**

| População | Colabs | Dia-colab |
|---|---:|---:|
| CPF candidato | 0 | 0 |
| CNPJ candidato | 0 | 0 |
| Mesmo par C-E | 0 | 0 |
| Reset padrão | 264 | 3.819 |
| Reset force | 1.016 | 54.034 |
| Desligados no padrão | **220** | **702** |
| Desligados no force | 443 | 9.076 |

Zero colabs e dias em entregue. Reset consumado, desligamento consumado e coincidências também aparecem zerados no recorte. Fonte: x_4.

O padrão está contido no force. Os 220 desligados do padrão estão contidos nos 443 do force. Os dias são associados às populações selecionadas. A notação «planejados/inválidos 0/1.016 e 0/7» é ambígua quanto à rotulagem dos denominadores. Quantidade independente de identificadores inválidos [nao verificado]. `app/colaboradores/management/commands/regerar_senhas_iniciais.py:21-48`, x_4.

A execução com aplicação alcançaria todos os candidatos aptos. O objeto utilizado pode ter sido carregado antes de um desligamento, e o `save()` integral permite repor estado antigo de acesso. A sonda mede exposição direta à porta escritora. Vítimas consumadas [nao verificado]. `app/colaboradores/management/commands/regerar_senhas_iniciais.py:64-70`, `app/core/credenciais.py:53-57`.

**3. CABE NA ORIGEM? Sim.** A ordem e a releitura cabem na própria porta de credenciais, compartilhada pelos chamadores. `app/core/credenciais.py:47-149`.

**DECISÃO:**

- **Normalização — SAÍDA SIMPLES**, aviso cadastral pelos **0 candidatos**.
- **Credenciais — OBRA**, pelo alcance direto de **220 desligados no reset padrão**, com 702 dias associados. O risco decorre da ordem e da escrita integral, independentemente da política de seleção dos desligados.

`CLAUDE.md:233-238`, x_4, `app/core/credenciais.py:47-64`.

### f5 — Lotes de atendimento

**1. JÁ FAZ? Parcialmente.** Arquivamento e revalidação adquirem travas por item. Os atomics externos podem conservar as travas anteriores enquanto o próximo dono é adquirido. A ordem coletiva já existe na porta de atendimento. `app/chamados/views_arquivar.py:146-159`, `app/chamados/services/arquivo.py:170-175`, `app/colaboradores/services/estrutura.py:66-78`, `app/colaboradores/signals.py:71-82`, `app/chamados/models.py:3277-3306`.

**2. QUANTO AFETA?** Zero colabs, zero dia-colab, zero coortes com múltiplos colaboradores, zero interseções com desligamento e zero em entregue na janela medida. x_5.

O acervo integral contém uma revalidação com carimbo utilizável fora da janela. O contador 0/1 corresponde às revalidações sem carimbo utilizável. x_5.

A sonda subestima transações abortadas e fatos sem trilha recuperável. Coortes reconstruídas por dia civil podem superestimar simultaneidade. `app/core/observ.py:94-139`, `app/chamados/juizes.py:177-236`.

**3. CABE NA ORIGEM? Sim.** `trava_na_ordem` já permite adquirir o conjunto aplicado pelo lote. `app/chamados/models.py:3277-3306`.

**DECISÃO — SAÍDA SIMPLES, aviso.** Número decisivo: **0 colabs e 0 coortes de múltiplos donos**. Deadlocks efetivos e dinheiro errado exportado [nao verificado]. `CLAUDE.md:233-238`, x_5.

### f6 — ORDEM-GLOBAL-CONTADORPAUTA

**1. JÁ FAZ? Parcialmente.** E4B adquire antecipadamente o contador do DP. As portas comuns escrevem Pauta antes de `lavrar`, que calcula os totais antes de atualizar ContadorPauta. `app/chamados/services/fecho_runtime.py:130-142`, `app/pautas/services.py:203-211,295-299,382-398`.

A identidade do contador na cobertura foi confirmada na cópia. Os dois ramos alcançam **supervisão**, um seguindo Pauta → contador → atendimento e o outro atendimento → Pauta → contador. `app/ponto/services/cobertura.py:244-249,312-347`.

**2. QUANTO AFETA?**

| Recorte | Colabs | Dia-colab | Colabs/dias em entregue |
|---|---:|---:|---:|
| 920 pautas vivas | 145 | 46 | 24/46 |
| Contadores certamente divergentes | 0 | 0 | 0/0 |
| E4B, 34 pautas | 12 | 34 | 12/34 |
| E4B × outras, mesmo contador/dia | 17 | 34 | 12/34 |
| E4B × outras, mesmo contador no intervalo | 88 | 34 | 12/34 |
| Donos comuns no intervalo | 3 | 0 | 0/0 |
| Cruzamentos de cobertura | 0 | 0 | 0/0 |

Fonte: x_6.

**O problema da medida está identificado.**

- 0/4 contadores certamente divergentes significa zero excessos detectados pelo limite superior.
- Os excessos mínimos de 0/919 e 0/64 não demonstram igualdade com os predicados reais.
- Os 17 e 88 colaboradores são uniões de populações. Somente três donos são comuns no intervalo.
- Das 920 pautas, 728 ficaram sem colaborador identificável e 874 sem dia-colab.

x_6, `app/pautas/services.py:382-398`, `app/pautas/models.py:27-41,57-64`.

**3. CABE NA ORIGEM? Sim.** A porta `travar_contador` já existe. Os destinatários e os donos do atendimento podem ser adquiridos na ordem existente, e os COUNTs calculados sob a proteção correspondente. `app/pautas/services.py:367-398`, `app/ponto/services/cobertura.py:312-347`.

#### A única medida que falta

**DIFF exato do contador contra seu universo real, com alcance por destinatário divergente.**

Em uma única fotografia consistente, mediante transação somente leitura:

1. Enumerar os contadores existentes e os destinatários das pautas vivas.
2. Para cada destinatário, contar as pautas vivas com `lido_em IS NULL` e as pautas vivas com prazo anterior à data local.
3. Comparar ambos os resultados com `nao_lidas` e `atrasadas` gravados.
4. Nos destinatários divergentes, medir as pautas e os colabs/dia-colab identificáveis, inclusive em competência entregue.

Esses são os predicados reais de `app/pautas/services.py:382-398`, `app/pautas/models.py:57-64`, com classificação de entrega em `app/folha/export.py:668-707`.

O comando `lavrar_pautas` em dry-run retorna zero sem calcular essa divergência. A aplicação escreve. A virada do dia também pode produzir divergência temporária de atrasadas. `app/pautas/management/commands/lavrar_pautas.py:1-9,42-52`.

**Decisão:** se o DIFF exato for zero, cabe aviso. Se houver divergência, aplica-se o corte de dez ao alcance identificado do contador errado, considerando eventual dinheiro errado exportado. O prejuízo individual causado pela concorrência permanece [nao verificado]. `CLAUDE.md:233-238`.

Com os números atuais, **a f6 continua pendente dessa única medida**.

## 3. Contratos mínimos das obras aprovadas

### ORDEM-CADASTRO-CELULA — f1

**O que muda e onde**

- Na origem dos atos, adquirir Empresa quando requerida a proteção da entrega, depois todos os Colaboradores envolvidos por PK, antes de escrever vínculo ou célula. Reutilizar as portas existentes. `app/folha/export.py:599-618`, `app/chamados/models.py:3239-3249,3277-3306`.
- Relêr colaborador, vínculo, vigência, célula e condições necessárias à decisão. Usar os objetos relidos na regeneração. `app/chamados/services/trava_do_colaborador.py:103-123`, `app/ponto/portas/celula.py:267-357`.
- Alcançar a origem da propagação em lote, a criação e alteração de vínculos, a folga e o cadastro futuro. `app/escala/services/cadastro_tipo.py:342-372`, `app/colaboradores/services/vinculo.py:313-425`, `app/escala/folgas.py:173-234,308-314`, `app/ponto/services/cadastro_futuro.py:30-66`.

A guarda condicionada à cobrança precisa deixar de determinar a proteção de Colaborador. O encaixe de Empresa precisa ocorrer nos chamadores, pois adquirir C antecipadamente pode alterar a fronteira da lavra. `app/ponto/portas/celula.py:267-282`, `app/ponto/services/cartorio.py:2444-2458`.

**RED a escrever**

- Regeneração sem cobrança × edição humana, com barreira depois da leitura. A edição deve conservar seu DNA.
- Vínculo futuro com aceite × desligamento ou edição da célula futura.
- Foto mensal de folgas × plano com cobrança viva.
- Propagação de template em lote × alteração de cadastro de um dos donos.

Mutantes devem restaurar a trava condicional, o objeto anterior à releitura e a aquisição intercalada de donos. `app/ponto/portas/celula.py:267-357,726-741`, `app/colaboradores/services/vinculo.py:313-425`, `app/escala/services/cadastro_tipo.py:342-372`.

**Quem mais lê:** produtor do DNA, cartório, fechamento e reconciliação pós-vínculo. A cobertura de x_8 acrescenta `pos_vinculo.py`, `regua_defesa.py` e o gerador ao exame das fronteiras transacionais. `app/ponto/management/commands/gerar_celulas.py:73-90`, `app/ponto/portas/celula.py:519-547`, `app/colaboradores/services/pos_vinculo.py:80`, `app/escala/regua_defesa.py:717-723`.

### ORDEM-CREDENCIAL — f4

**O que muda e onde**

- Atomizar reset e senha temporária na porta existente, adquirir Colaborador antes de User, reler ambos e gravar somente os campos do ato. `app/core/credenciais.py:47-80`.
- No comando em lote, adquirir todos os colaboradores por PK antes da primeira escrita e reconfirmar a seleção sob a proteção. `app/colaboradores/management/commands/regerar_senhas_iniciais.py:21-48,64-70`.
- Cobrir os escritores da mesma credencial que alteram acesso, perfil ou a troca obrigatória de senha. A troca pelo próprio dono também possui gravações separadas de User e Colaborador. `app/core/credenciais.py:84-149,207-231`, `app/api/views_core.py:1230-1238`, `app/api/views.py:2895-2903`, `app/core/views.py:292-305`.

**RED a escrever**

- Carregar uma instância de credencial ativa, efetivar o desligamento pela porta real e executar reset a partir da instância antiga. O acesso deve conservar o estado de desligamento.
- Reset individual × desligamento e reset em lote × desligamento, com duas conexões e verificação do término e estado final.
- Troca pelo próprio dono × reset, verificando que senha e flag de troca obrigatória correspondem ao ato vencedor.

Mutantes devem restaurar `User → Colaborador`, gravação integral e aquisição de Colaborador por iteração. `app/core/credenciais.py:47-124,207-231`, `app/colaboradores/services/desligamento.py:157-184,230-232`.

**Quem mais lê:** telas de cadastro, diagnóstico de login, autenticação do aplicativo e web, reativação e auditoria de credenciais. `app/colaboradores/views.py:1614,1631,1723,1738`, `app/colaboradores/management/commands/diagnostico_login.py:32-34`, `app/api/views.py:121,240`, `app/api/views_core.py:175,224`, `app/colaboradores/services/desligamento.py:315-330`.

## 4. Ordem e dependências

**F1 e F4 são independentes por código nos contratos delimitados.** Ambas reutilizam a aquisição de Colaborador que já existe. A correção de credenciais pode avançar em paralelo. `app/chamados/models.py:3277-3306`, `app/core/credenciais.py:47-149`, `app/ponto/portas/celula.py:267-357`.

F1 tem precedência de entrega por desbloquear **P4-SYNC-FERIADO**, dependência expressamente registrada em `app/docs/BACKLOG.md:2214-2215`.

A quarta pergunta do corte posterior também exige conferir se alguma entrada de juiz alcançada pela f1 está em unificação na DIA-DA-BATIDA-JUIZ-UNICO. A f1 usa o cartório existente e seu contrato trata da serialização e releitura. A coincidência integral com entradas ainda em construção permanece [nao verificado]. `app/docs/CORTES.md:854-855`, `app/docs/BACKLOG.md:1929`, `app/ponto/portas/celula.py:530-547`.

## 5. Fechamento

A cobertura x_8 examinou 24 famílias, com zero certificadas até a última trava de todos os ramos. Esse dado impede declarar encerrado o censo universal, cuja certificação permanece [nao verificado].

Os dois contratos propostos realizam a ordenação e a releitura pelas portas existentes. Os resultados cadastrais e os universos vazios ficam com seus avisos. A única medição adicional requerida para decidir a f6 é a comparação exata dos contadores. `CLAUDE.md:175-180,233-238`, `app/pautas/services.py:382-398`.

**Zero leis novas necessárias.** Os contratos utilizam as proteções existentes, conforme a L-117. `app/docs/LEIS.md:140`.

Nenhum arquivo criado, editado ou apagado nesta leitura.

## 20/12 18:17 · sessao ef21752e59f8 · - · - · origem=Ronald (tmux)

**f2 — SAÍDA SIMPLES, aviso.** O pareador existe, mas a regularização julga antes do atomic e escreve Justificativa antes do atendimento. A aprovação DP já oferece a ordem correta. `app/ponto/services/regularizacao.py:52-135`, `app/ponto/services/justificativa.py:281-335`. O número decisivo é zero colaboradores, zero dias e zero entregues no universo auditado. `x_2_sonda_f2.md`, `mede.py:25-78`. A auditoria pode falhar, de modo que alcance histórico e dano financeiro permanecem [nao verificado].

**f3 — SAÍDA SIMPLES, aviso cadastral.** Zero matrículas ausentes dentre 1.016 colaboradores. Os 538 colaboradores/624 dias de atos representam exposição. O máximo cruzamento diário é 1/537 colaboradores, 1/552 dias. `x_3_sonda_f3.md`, `mede.py:99-139`. A alocação já trava e relê a maior matrícula, embora sua transação interna termine antes do `super().save()` quando inexiste atomic externo. Saves parciais podem omitir a matrícula calculada. `app/colaboradores/models.py:427-439`, `app/colaboradores/services/colaborador.py:126-160`. O TXT usa `codigo_dominio`. `app/folha/export.py:841`.

**f4 — OBRA para credenciais, saída simples para normalização.** A normalização tem zero candidatos CPF/CNPJ e zero pares C–E no dado fornecido. A geração padrão alcançaria 264 colaboradores, 220 deles desligados, e a forçada 1.016, incluindo 443 desligados. Os 702 dias do conjunto padrão desligado representam células existentes. Zero atos concorrentes auditados e zero competência entregue. `x_4_sonda_f4.md`, `app/colaboradores/management/commands/regerar_senhas_iniciais.py:21-70`. A obra se justifica pelo universo direto medido de 220 colaboradores, com dano consumado [nao verificado]. O reset integral de User pode restaurar estado antigo de acesso e inverte a precedência do desligamento. `app/core/credenciais.py:47-80`, `app/colaboradores/services/desligamento.py:157-184,230-232`.

**ORDEM-CREDENCIAL:** adquirir C pela porta existente, reler cadastro/User, escrever campos específicos de User e flag do colaborador no mesmo atomic. No lote adquirir todos C por PK antes da primeira escrita e reconfirmar seleção. `app/chamados/models.py:3239-3306`, `app/core/credenciais.py:47-149`, `app/colaboradores/management/commands/regerar_senhas_iniciais.py:64-70`.

A troca do próprio dono também separa a escrita User da flag C e precisa da mesma porta. `app/core/credenciais.py:207-231`, `app/api/views_core.py:1230-1238`, `app/api/views.py:2895-2903`, `app/core/views.py:292-305`. A tela de usuários de sistema aceita User staff vinculado a C, exigindo conferir essa condição. `app/core/views_usuarios.py:325-353`.

RED principal: carregar C/User ativo, desligar e então resetar a partir da instância antiga. O acesso deve continuar bloqueado e senha/flag corresponderem ao reset. RED concorrente em duas transações, incluindo lote multidono, deve verificar conclusão e ordem de aquisição, matando o retorno de User → C. Preservar os testes de trilha e segredo. `app/core/tests/test_bug116_credencial_deixa_trilha.py:65-124`.

F4 pode avançar independentemente de F1, pois reutiliza a trava C já existente. F1 tem prioridade pela dependência registrada de P4. `app/chamados/models.py:3239-3306`, `app/docs/BACKLOG.md:2214-2215`.

As saídas simples seguem `CLAUDE.md:233-238`. Recontagem independente das sondas permanece [nao verificado], pois o dado entregue contém os laudos e tabelas, sem os arquivos integrais de saída ou os scripts `mede.py`. Nenhum arquivo foi criado, editado ou apagado.

## 20/12 18:16 · sessao 88a31fcf57d9 · - · - · origem=Ronald (tmux)

**F5 — SAÍDA SIMPLES, aviso.** Zero colaboradores, zero dia-colab, zero competência entregue no universo observado. O arquivamento adquire travas por item dentro do atomic, e a revalidação faz o mesmo pelo signal. A aquisição coletiva já existe na origem. A única revalidação do acervo ocorreu fora da janela da sonda. `app/chamados/views_arquivar.py:146-159`, `app/chamados/services/arquivo.py:170-175`, `app/colaboradores/signals.py:71-82`, `app/chamados/models.py:2516-2524,3277-3306`. Dano histórico e dinheiro errado exportado [nao verificado].

**F6 — falta uma medida decisória.** Os zero contadores certamente divergentes de quatro medem somente excesso sobre pautas vivas. Os 17 e 88 colaboradores representam uniões, com apenas três donos comuns e zero dia-colab comum. Dano efetivo [nao verificado].

Medir, numa fotografia consistente somente leitura, a divergência exata por destinatário entre:

- `nao_lidas` gravadas e pautas vivas com `lido_em IS NULL`.
- `atrasadas` gravadas e pautas vivas com prazo anterior à data local.

Contar os destinatários divergentes e o alcance identificável em colaboradores, dia-colab e competência entregue. Os colaboradores vinculados ao destinatário constituem alcance do contador errado, enquanto o prejuízo individual permanece [nao verificado]. `app/pautas/services.py:382-398`, `app/pautas/models.py:57-64`, `app/folha/export.py:668-707`.

**Atenção:** o comando `lavrar_pautas` em dry-run retorna zero sem calcular divergências. O `--apply` escreve. A medição exige consultas de leitura com os predicados acima. A virada do dia também explica divergência temporária de atrasadas. `app/pautas/management/commands/lavrar_pautas.py:1-9,42-52`.

A identidade do contador na cobertura foi confirmada na cópia. Os dois ramos usam **supervisao**, com ordem invertida CP → atendimento e atendimento → CP. O E4B trava separadamente o contador **dp**. `app/ponto/services/cobertura.py:244-249,312-347`, `app/chamados/services/fecho_runtime.py:130-142`.

As tabelas fornecidas permitem conferir a coerência dos números relatados. Recontagem independente das saídas integrais e do `mede.py` [nao verificado].

_5870 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
