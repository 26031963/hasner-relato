# CODEX-ESTADO

> Ultima resposta processada: **22/12/2026 01:52** · publicado em **22/12/2026 01:52** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 22/12 01:52 · sessao dc96c6cb8439 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | proximo: executar a sonda na sombra | onde: app/ponto/services/fechamento.py:1377

A sonda usa a frota do mensal existente, conforme x_3, e força a derivação corrente inclusive nas empresas guardadas. `app/ponto/models.py:490`, `app/ponto/services/fechamento.py:648-676`.

Convenções da contagem:

- `2.3-2.1`, `2.3-2.2` e `2.3-outros` identificam exclusivamente casos em que a atribuição da herança foi efetivamente executada. `app/ponto/motor_calculo_v2.py:2756`.
- `1.4` e `3.1` são populações sobrepostas. A segunda exige confirmação pelos marcos da célula. `app/ponto/motor_calculo_v2.py:631-669`.
- `6.1-6.2` usa o juiz de pontualidade que empresta o próprio teto do motor, com os marcos ancorados no dia julgado. `app/ponto/calculador/regras.py:90-130,177-291`.
- A competência segue a janela do fechamento apurado. O detalhe conserva as datas civis e os dias julgados. `app/ponto/services/fechamento.py:859-871`.

**Sonda integral, não executada.** Funcionamento em produção e correspondência dos números `colNN` com as PKs reais [nao verificado].

```python
import sys

sys.dont_write_bytecode = True

import io
import logging

from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from datetime import date, datetime, timedelta
from functools import lru_cache
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from core.feriados import feriados_do_colab
from escala.models import CelulaDia
from escala.servico_jornada import (
    escala_vigente,
    marcos_turno,
    turno_cruza_meia_noite,
)
from escala.utils import (
    intervalo_declarado_do_dia,
    minutos_previstos_do_dia,
)
from ponto.calculador.regras import pontualidade_do_dia
from ponto.juiz_batida import (
    intervalo_cadastrado,
    periodos_do_dia,
)
from ponto.models import FechamentoMensal
from ponto.motor_calculo_v2 import (
    MotorBase,
    MotorTurnoPartido,
    localizar,
)
from ponto.services import fechamento
from ponto.services.credito_parcial import (
    abater_no_proprio_dia,
    creditos_por_dia,
    parciais_com_ponta_por_dia,
)
from ponto.turnos import dia_das_batidas, turnos_do_colab


ANO = 2026
MESES = (11, 12)
AGORA = datetime.fromisoformat("2026-12-22T02:00:00-03:00")
DIA = timedelta(days=1)

FORMAS = (
    "1.4",
    "3.1",
    "2.3-2.1",
    "2.3-2.2",
    "2.3-outros",
    "5.2",
    "6.0",
    "6.1-6.2",
    "6.4",
    "sem_dia",
)


# Dado fornecido, x_1, secoes 0 e 4.
def chave_nominal(cid, data):
    return cid, date.fromisoformat(data)


NOMEADOS_21 = {
    chave_nominal(174, "2026-11-15"),
    chave_nominal(382, "2026-12-18"),
    chave_nominal(382, "2026-12-19"),
    chave_nominal(382, "2026-12-20"),
    chave_nominal(474, "2026-12-18"),
    chave_nominal(474, "2026-12-19"),
    chave_nominal(1069, "2026-12-09"),
    chave_nominal(1102, "2026-12-19"),
}

NOMEADOS_22 = {
    chave_nominal(922, "2026-10-26"),
    chave_nominal(922, "2026-10-28"),
    chave_nominal(922, "2026-12-16"),
    chave_nominal(627, "2026-12-18"),
    chave_nominal(220, "2026-12-20"),
}


class ErroSonda(RuntimeError):
    pass


def par(p):
    return localizar(p.entrada), localizar(p.saida)


def horas(e, s):
    return f"{e.isoformat()}/{s.isoformat()}"


def minuto(x):
    return localizar(x).replace(second=0, microsecond=0)


def numero(x):
    return f"{float(x):.2f}"


def trabalho(p):
    return float(p.minutos_trabalhados or 0)


def fechado(p):
    return (
        p.entrada is not None
        and p.saida is not None
        and localizar(p.saida) > localizar(p.entrada)
        and not p.turno_aberto
    )


def apurar(mes, cid):
    recalcular = fechamento.recalcular_fechamento_mes
    forma_original = fechamento._forma_da_leitura
    pontualidade_original = MotorBase._julgar_pontualidade

    captura = {}
    contextos = {}
    batidas = {}
    julgados = set()
    partido_p1 = set()
    partido_intra = set()

    # Captura pelo mesmo portao do molde x_3.
    # app/ponto/services/fechamento.py:1377,2159
    def colher(objeto, retornar_objeto):
        frame = sys._getframe(1)

        if frame.f_code is recalcular.__code__:
            x = frame.f_locals

            if x.get("fechamento") is objeto:
                r = x["resultado"]
                publicados = [ [nao verificado]
                    (p, r.dia_da_jornada[id(p)])
                    for p in r.periodos + r.periodos_ft
                ]

                # Inclui os periodos do motor orfao efetivamente
                # aproveitados na soma do mensal.
                # fechamento.py:1034-1082
                if x["_dias_orfaos"]:
                    ro = x["_r_orfa"]
                    alvos = set(x["_dias_orfaos"])

                    publicados.extend( [nao verificado]
                        (p, localizar(p.entrada).date())
                        for p in ro.periodos + ro.periodos_ft
                        if localizar(p.entrada).date() in alvos
                    )

                captura.update(
                    colab=x["colab"],
                    janela=(x["_data_ini"], x["_data_fim"]),
                    publicados=publicados, [nao verificado]
                    normais={id(p) for p in r.periodos},
                    atrasos=dict(x["_atrasos_dia"]),
                    creditos=dict(x["_creditos_dia"]),
                    ausencias=dict(x["_dias_aus_inteira"]),
                )

                for b in x["batidas"]:
                    batidas[b.pk] = b

        return forma_original(objeto, retornar_objeto)

    # Registra que o periodo passou pela pontualidade objeto [nao verificado]
    # da construcao 7.
    # motor_calculo_v2.py:2330,3671,3936
    def colher_pontualidade(motor, periodo, entrada, saida, e):
        julgados.add(id(periodo))
        return pontualidade_original(
            motor, periodo, entrada, saida, e
        )

    codigo_base = MotorBase.calcular_mes.__code__
    codigo_partido = MotorTurnoPartido.calcular_mes.__code__

    # Observacao adicional da EXPRESSAO executada.
    # A atribuicao da heranca nao possui uma funcao propria.
    # motor_calculo_v2.py:2728,2756,2809,3354,3433
    def selecionar(frame, event, arg):
        if event != "call":
            return None

        if frame.f_code is codigo_base:
            anterior_herdado = None

            for b in frame.f_locals["batidas"]:
                batidas[b.pk] = b

            def observar_base(frame, event, arg):
                nonlocal anterior_herdado

                if event != "line":
                    return observar_base

                x = frame.f_locals
                linha = frame.f_lineno

                if linha == 2728:
                    anterior_herdado = None

                elif linha == 2756:
                    anterior_herdado = (
                        x["_prev_par"],
                        x["_prev_dj"],
                    )

                elif linha == 2809:
                    p = x["periodo"]

                    contextos[id(p)] = (
                        p,
                        x["self"],
                        anterior_herdado,
                    )

                return observar_base

            return observar_base

        if frame.f_code is codigo_partido:

            def observar_partido(frame, event, arg):
                if event != "line":
                    return observar_partido

                x = frame.f_locals

                if frame.f_lineno == 3354:
                    partido_intra.add(id(x["p_atual"]))

                elif frame.f_lineno == 3433 and x["_im"] == 0:
                    primeiro = x["_periodo_do_marco"].get(0)
                    if primeiro is not None:
                        partido_p1.add(id(primeiro))

                return observar_partido

            return observar_partido

        return None

    trace_anterior = sys.gettrace()

    with (
        patch.object(fechamento, "_forma_da_leitura", new=colher),
        patch.object(
            MotorBase,
            "_julgar_pontualidade",
            new=colher_pontualidade,
        ),
    ):
        try:
            sys.settrace(selecionar)

            leitura = recalcular(
                mes,
                ANO,
                colaborador_ids=[cid],
                somente_leitura=True,
                lavrar_dias_pagos=False,
                calcular_devido=True,
                retornar_objeto=True,
                propagar_falha=True,
                agora=AGORA,
            )
        finally:
            sys.settrace(trace_anterior)

    if cid not in leitura or not captura:
        raise ErroSonda("sem apuracao corrente")

    if captura["colab"].pk != cid:
        raise ErroSonda("captura de outro colaborador")

    captura.update(
        contextos=contextos,
        batidas=batidas,
        julgados=julgados,
        partido_p1=partido_p1,
        partido_intra=partido_intra,
    )

    return captura


def medir(mes, captura):
    colab = captura["colab"]
    cid = colab.pk
    ini, fim = captura["janela"]
    publicados = captura["publicados"] [nao verificado]

    casos = {}
    inconclusivo = False

    def incluir(forma, dia, identidade, minutos, detalhe):
        chave = forma, dia, identidade
        registro = (forma, cid, mes, dia, float(minutos), detalhe)

        if chave in casos and casos[chave] != registro:
            raise ErroSonda("periodo publicado em duplicidade divergente") [nao verificado]

        casos[chave] = registro

    # Juiz publico por PK, com margem para as duas bordas.
    # app/ponto/turnos.py:3027-3054,3105-3114
    mapa = dia_das_batidas(colab, ini - DIA, fim + DIA)
    turnos = turnos_do_colab(colab, ini - DIA, fim + DIA)

    batidas = dict(captura["batidas"])
    papeis = defaultdict(set)
    cabecas = {}
    turnos_por_dia = defaultdict(list)

    # Le os papeis lavrados pelo proprio pareador.
    # app/ponto/turnos.py:873-895,1304,1940-1960
    for t in turnos:
        for b in t.batidas:
            batidas[b.pk] = b

            papel = getattr(b, "_papel_ata", None)
            if papel in ("E", "S"):
                papeis[b.pk].add(papel)

        if t.entrada is not None:
            papeis[t.entrada.pk].add("E")
            turnos_por_dia[t.data_turno].append(t)

        if t.saida is not None:
            papeis[t.saida.pk].add("S")

    for dia, ts in turnos_por_dia.items():
        primeiro = min(ts, key=lambda t: localizar(t.entrada.timestamp))
        cabecas[primeiro.entrada.pk] = primeiro

    por_instante = defaultdict(dict)

    for pk, b in batidas.items():
        por_instante[localizar(b.timestamp)][pk] = b

    def identificar(instante, papel):
        nonlocal inconclusivo

        candidatos = por_instante.get(localizar(instante), {})

        if len(candidatos) == 1:
            return next(iter(candidatos))

        # Colisao: exige papel inequivoco em todas as PKs
        # concorrentes. Nunca escolhe a primeira pelo timestamp.
        compativeis = [
            pk for pk in candidatos
            if papeis[pk] == {papel}
        ]

        if (
            len(compativeis) == 1
            and all(len(papeis[pk]) == 1 for pk in candidatos)
        ):
            return compativeis[0]

        inconclusivo = True
        return None

    # Juizes reais de vinculo, previsto, intervalo e virada.
    # escala/servico_jornada.py:15-67,69-111
    # escala/utils.py:2362-2438
    @lru_cache(maxsize=None)
    def vinculo(dia):
        return escala_vigente(colab, dia)

    @lru_cache(maxsize=None)
    def previsto(dia):
        return minutos_previstos_do_dia(colab, dia)

    @lru_cache(maxsize=None)
    def intervalo(dia):
        return intervalo_declarado_do_dia(colab, dia)

    @lru_cache(maxsize=None)
    def marcos(dia):
        ec = vinculo(dia)
        if ec is None:
            return None
        return ec.marcos_do_dia(dia)

    def cruza(dia):
        m = marcos(dia)
        return bool(m and turno_cruza_meia_noite(m[0], m[1]))

    feriados = feriados_do_colab(
        colab, ini - DIA, fim + DIA
    )

    por_dia_motor = defaultdict(list)
    por_dia_juiz = defaultdict(list)
    entrada_pk = {}

    # Periodos efetivamente aproveitados pelo mensal.
    # motor_calculo_v2.py:208-275,2807-2809
    for p, publicado in publicados: [nao verificado]
        if not ini <= publicado <= fim: [nao verificado]
            raise ErroSonda("periodo fora da competencia")

        por_dia_motor[publicado].append(p) [nao verificado]

        if not fechado(p) and trabalho(p) <= 0:
            continue

        e, s = par(p)
        pk = identificar(e, "E")

        if pk is None:
            continue

        entrada_pk[id(p)] = pk
        d = mapa.get(pk)

        if d is None:
            if trabalho(p) > 0:
                incluir(
                    "sem_dia", publicado, (pk, s), [nao verificado]
                    trabalho(p),
                    f"pk_entrada={pk},par={horas(e, s)}",
                )
            continue

        por_dia_juiz[d].append(p)

    for p, publicado in publicados: [nao verificado]
        if not fechado(p):
            continue

        e, s = par(p)
        pk = entrada_pk.get(id(p))

        if pk is None:
            continue

        d = mapa.get(pk)
        t = cabecas.get(pk)
        contexto = captura["contextos"].get(id(p))

        # 1.4, 3.1, 5.2 e 6.1/6.2:
        # primeira entrada reconhecida pelo juiz, em D+1.
        if (
            d is not None
            and t is not None
            and t.saida is not None
            and t.data_turno == d
            and e.date() == d + DIA
            and cruza(d)
        ):
            detalhe = (
                f"par={horas(e, s)},"
                f"juiz={d},motor={publicado}" [nao verificado]
            )

            # 1.4: tipo gravado divergente do papel da ata.
            if (
                batidas[pk].tipo == "S"
                and getattr(t.entrada, "_papel_ata", None) == "E"
            ):
                incluir(
                    "1.4", d, (pk, s), trabalho(p),
                    detalhe + f",pk_entrada={pk},gravado=S,ata=E",
                )

                # 3.1: exige a ata da propria celula de D.
                # juiz_batida.py:225-304
                cel = CelulaDia.objects.filter(
                    colaborador_id=cid, data=d
                ).first()

                if cel is not None and (cel.dna or {}).get("marcos"):
                    resposta = periodos_do_dia(
                        cel, None, com_intervalo=False
                    )
                    ent = resposta.get("entrada")

                    if (
                        ent is not None
                        and not resposta.get("desalinhado")
                        and not resposta.get("em_aberto")
                        and minuto(ent) == minuto(e)
                    ):
                        incluir(
                            "3.1", d, (pk, s), trabalho(p),
                            detalhe + f",pk_entrada={pk},ata_dia={d}",
                        )

            # 5.2: compara respostas dos dois dias reais.
            p0, p1 = previsto(d), previsto(d + DIA)
            i0, i1 = intervalo(d), intervalo(d + DIA)

            if p0 != p1 or i0 != i1:
                incluir(
                    "5.2", d, (pk, s), trabalho(p),
                    detalhe + (
                        f",P_D={p0},P_D1={p1},"
                        f"I_D={i0},I_D1={i1}"
                    ),
                )

            # 6.1/6.2: zero na pontualidade do motor
            # e zero na rubrica diaria depois do credito.
            # fechamento.py:1265-1269
            atraso_publicado, _ = abater_no_proprio_dia(
                {e.date(): captura["atrasos"].get(e.date(), 0)},
                captura["creditos"],
            )

            if (
                id(p) in captura["julgados"]
                and not p.minutos_atraso
                and atraso_publicado == 0
                and p0 > 0
            ):
                ec = vinculo(d)
                md = marcos(d)

                absolutos = marcos_turno(
                    ec.tipo_escala, d, ec=ec
                )

                # Conserva a cabeca e a ultima ponta do turno.
                # O teto recebe o trabalho ja apurado e o
                # trabalho fora da janela de HE.
                # motor_calculo_v2.py:1335-1345
                ps = por_dia_juiz[d]
                saida_turno = localizar(t.saida.timestamp)

                # Para a forma 6.1/6.2 o turno deve estar
                # integralmente representado na apuracao.
                if (
                    len(turnos_por_dia[d]) != 1
                    or any(not fechado(q) for q in ps)
                    or min(par(q)[0] for q in ps) != e
                    or max(par(q)[1] for q in ps) != saida_turno
                    or not absolutos
                ):
                    inconclusivo = True
                else:
                    trab = sum(trabalho(q) for q in ps)
                    fora = sum(
                        float(q.minutos_fora_janela or 0)
                        for q in ps
                    )

                    # Pergunta pelas pontas externas do plantao.
                    # A funcao empresta tolerancia, L-084 e
                    # L-093 do motor, sem duplicar essas regras.
                    # calculador/regras.py:177-291
                    atraso, antecipada, cxr = pontualidade_do_dia(
                        d,
                        [
                            (
                                e,
                                saida_turno,
                                absolutos[0][1],
                                absolutos[-1][1],
                                trab,
                                fora,
                            )
                        ],
                        previsto_min=p0,
                        intervalo_marcos=md[2:4],
                        ausencia_inteira=captura["ausencias"].get(d),
                        parciais=parciais_com_ponta_por_dia(
                            colab, d, d
                        ).get(d, ()),
                    )

                    liquido, usado = abater_no_proprio_dia(
                        {d: atraso},
                        creditos_por_dia(colab, d, d),
                    )

                    if atraso > 0 and not cxr:
                        incluir(
                            "6.1-6.2", d, (pk, s), atraso,
                            detalhe + (
                                f",P={p0},T={numero(trab + fora)},"
                                f"antecipada={numero(antecipada)},"
                                f"credito_usado={numero(usado)},"
                                f"atraso_liquido={numero(liquido)}"
                            ),
                        )

        # 2.3: somente quando executou a heranca da linha 2756.
        # motor_calculo_v2.py:2730-2772
        if contexto is not None and contexto[2] is not None:
            _, _, herdado = contexto
            (e0, s0), dia_herdado = herdado

            if s0 is not None and e0 < s0 <= e:
                vao = (e - s0).total_seconds() / 60

                if 0 <= vao < 360:
                    k0 = identificar(e0, "E")
                    k1 = identificar(s0, "S")
                    k2 = identificar(s, "S")

                    if None not in (k0, k1, k2):
                        d0 = mapa.get(k0)
                        d1 = mapa.get(pk)

                        if (
                            d0 is not None
                            and d1 == d0 + DIA
                            and mapa.get(k1) == d0
                            and mapa.get(k2) == d1
                            and e.date() == d1
                            and publicado == dia_herdado == d0 [nao verificado]
                           

[truncado em 20000 de 29740 caracteres]

## 22/12 01:50 · sessao ec424375c4c7 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

**Cura construída na cópia.** Relatório completo em [r.md](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-220112/app/r.md:1).

- Os seis REDs reproduziram as reduções previstas. A matriz de 33 casos concordou em memória entre motor e calculador. `r.md:17`
- Caso 22, o calculador passou de 600 para 0 minutos, consumindo a decisão O73 do motor. `r.md:12` [nao verificado]
- Caso 14, preservei os 330 minutos do motor e corrigi exclusivamente a alimentação do teto em `reler`. `r.md:61`

**Evidência local:** 52 testes novos e 71 anteriores verdes em memória. Escrevi também o teste de zero consultas adicionais, cuja execução depende do Django. `r.md:129` [nao verificado]

**Mutantes exercitados em memória**

| Mutante | Teste | [nao verificado]
|---|---|
| Deduzir a pausa batida | T:224 |
| Deduzir sem batida | T:430 |
| Deduzir na pausa fixa | T:347 |
| Deduzir com dois turnos | T:452 |
| Deduzir em folga | T:464 |
| Deduzir com cauda | T:351 |
| Deduzir em dobro na segunda passagem | T:364 |
| Calculador ignorar a dedução | T:212 |
| Ignorar o override | T:475 |

T = [test_teto_pausa_batida.py](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-220112/app/ponto/tests/test_teto_pausa_batida.py). Os 20 mutantes estão detalhados em `r.md:100`.

**Portão pendente:** o runner Django falhou na importação de `django.core` (`app/manage.py:11`). Suíte oficial, certificação RED-CERTO e DIFF das competências 11 e 12 permanecem **[nao verificado]**, para o Code e o opus.

## 22/12 01:23 · sessao 998a43bcae10 · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: achado 2 | proximo: executar sonda SELECT para distinguir bloqueio de HE de perda de pareamento | onde: app/ponto/motor_calculo_v2.py:1653, app/ponto/turnos.py:1155

## 1. Caminhos que produzem os três resultados

**Existe uma hipótese no pareador capaz de explicar simultaneamente os três valores**, inclusive a perda exclusiva do segundo período do colaborador 924. Sua ocorrência em produção depende dos marcos de intervalo e das batidas posteriores ao dia 20. `app/ponto/turnos.py:1091-1174`

### Caminho comum do fechamento

1. O fechamento escolhe o vínculo responsável por cada dia, respeitando a escala geradora da célula dentro da sua vigência. `app/escala/alimentacao.py:281-298`
2. Apura as batidas por fatia de vínculo, com margem nas extremidades da competência. `app/ponto/services/fechamento.py:278-333,393-418`
3. O motor monta os períodos, atribui o dia da jornada, julga a folga, calcula o período e aplica a L-097. `app/ponto/motor_calculo_v2.py:2657-2815`
4. Os períodos de folga entram em `periodos_ft`. O fechamento separa feriado, folga comum e horas normais. `app/ponto/motor_calculo_v2.py:2817-2843`, `app/ponto/calculador/regras.py:398-455`
5. A parcela de feriado alimenta `DiaPago` e o mensal. O oráculo recebe a geometria produzida pelo mesmo cálculo. A concordância entre motor e oráculo também pode reproduzir uma perda anterior à lavratura. `app/ponto/services/fechamento.py:1222-1242,1441-1532`

### A — 43, dia 02/11, 4,08838 h

| Caminho possível | Dado discriminante | Código |
|---|---|---|
| Feriado em folga certa, consulta HE bem-sucedida e sem recusa | Decisões vazias ou ausência de recusa efetiva | `app/ponto/motor_calculo_v2.py:1649-1655` |
| HE autorizada | `estado='autorizado'` vigente | `app/ponto/motor_calculo_v2.py:1629-1630` |
| Empresa fora da vigência da janela HE | Janela ativa e data inicial | `app/ponto/motor_calculo_v2.py:1621-1625` |
| Previsto diferente de zero ou desconhecido | Resultado de `_previsto_do_dia` | `app/ponto/motor_calculo_v2.py:1626-1627` |
| Folga com escala considerada incerta | LIMBO, A2 ou A8 | `app/ponto/motor_calculo_v2.py:1641-1643`, `app/ponto/calculador/regras.py:370-376` |
| Período comum em feriado com dobra, caso o motor tenha julgado trabalho previsto | Dia e classificação efetivamente publicados | `app/ponto/motor_calculo_v2.py:1018-1038,2794-2843` |

Em todos esses caminhos, o período precisa chegar ao cálculo com duração positiva e ser classificado como feriado em dobra. O fechamento promove a folga-feriado e soma sua parcela. `app/ponto/services/fechamento.py:1222-1242`

O valor informado é compatível com a duração integral do par 06:57–11:02. Os segundos exatos das batidas estão [nao verificado].

### A — 43, dia 20/11, zero

Há quatro famílias de causas.

| Causa | Condição necessária | Código |
|---|---|---|
| Recusa de HE | Janela vigente, previsto zero, escala certa e recusa administrativa vigente ou recusa de sistema, inclusive revogada | `app/ponto/motor_calculo_v2.py:1570-1593,1621-1676` |
| Falha da consulta de HE | Mesmas condições, porém `_he_decisoes is None` | `app/ponto/motor_calculo_v2.py:1592-1593,1649-1676` |
| Período aberto | Saída absorvida como intervalo ou pareamento incapaz de fechar o turno | `app/ponto/turnos.py:1363-1383`, `app/ponto/motor_calculo_v2.py:3568-3573` |
| Perda ou deslocamento anterior ao cálculo | Batidas eliminadas da geometria, atribuídas a outra jornada ou fora da fatia válida | `app/ponto/motor_calculo_v2.py:2663-2779`, `app/ponto/services/fechamento.py:393-418` |

O quarto caminho exige explicar também a existência da linha DiaPago vazia. Um período de folga com duração zero já basta para produzir essa linha. `app/ponto/services/dia_pago.py:191-195,249-283`

Uma simples mudança da classificação de feriado para folga comum, mantendo o período positivo, produziria `horas_folga_trabalhada` ou `horas_trabalhadas`. Isso é incompatível com a linha integralmente zerada informada no anexo. `app/ponto/calculador/regras.py:370-376`

### B — 924, dia 20/11, 3,11577 h

| Caminho possível | Dado discriminante | Código |
|---|---|---|
| Primeiro par fechado e segundo aberto | Saída ausente no segundo período do motor | `app/ponto/motor_calculo_v2.py:3568-3573` |
| Segundo par eliminado no pareamento | Turnos retornados e marcas efetivamente consumidas | `app/ponto/motor_calculo_v2.py:506-559,2663-2669` |
| Segundo par atribuído a outro dia ou excluído da fatia | `dia_da_jornada` e resultado de cada fatia | `app/ponto/motor_calculo_v2.py:2730-2779`, `app/ponto/services/fechamento.py:393-418` |
| Segundo par submetido a outra condição de janela ou classificação | Dia, vínculo, previsto e decisão efetivos daquele par | `app/ponto/motor_calculo_v2.py:1595-1676` |
| Duração reduzida por intervalo ou base da dobra | Intervalos julgados, minutos trabalhados e intrajornada indenizada | `app/ponto/motor_calculo_v2.py:779-817`, `app/ponto/services/dia_pago.py:139-157` |

Uma única decisão de HE do dia 20, aplicada aos dois períodos com o mesmo vínculo e condições de folga, bloqueia ambos ou libera ambos. `app/ponto/models.py:1339-1342`, `app/ponto/motor_calculo_v2.py:1629-1676`

A sobreposição 1415/1416 também é insuficiente para explicar a perda seletiva. Pelas datas informadas, a célula aponta para 1416, que cobre 20/11. A seleção do vínculo é por dia. `app/escala/alimentacao.py:281-298`, `app/ponto/services/fechamento.py:393-418`

## 2. O achado que une A e B

O pareador possui um caminho particularmente compatível com os resultados.

- Uma saída próxima do marco cadastrado de intervalo pode ser absorvida como pausa, inclusive com `is_intervalo=False`. `app/ponto/turnos.py:1363-1383`
- A recuperação dessa saída exige uma batida posterior, capaz de demonstrar que a pausa terminou sem retorno. `app/ponto/turnos.py:1155-1173`
- O motor entrega ao pareador as batidas do seu recorte. O juiz de turnos também dispõe do conhecimento da última batida apurável do histórico. `app/ponto/motor_calculo_v2.py:556-559`, `app/ponto/turnos.py:1958-1961`
- Com corte 21, a competência 11 termina em 20/11 e a carga alcança 21/11. O corte efetivo das empresas dos dois colaboradores está [nao verificado]. `app/ponto/janelas.py:9-33,48-69`
- O motor possui recuperação de pares fechados dentro de turnos abertos, mas percorre exclusivamente `resultado.periodos`. Os períodos de folga estão em `resultado.periodos_ft`. `app/ponto/motor_calculo_v2.py:2841-2865`

Isso produz a seguinte hipótese testável.

| Dia | Hipótese [nao verificado] |
|---|---|
| 43 — 02/11 | Saída 11:02 recuperada porque existe batida posterior dentro do recorte. |
| 43 — 20/11 | Saída 11:01 absorvida como pausa, sem batida posterior dentro do recorte. Período aberto, zero. |
| 924 — 20/11 | Primeiro período fecha. Saída 18:27 absorvida como pausa, deixando o segundo período aberto. |

O fato de a ata registrar `folga_trabalhada` é compatível com essa hipótese. O juiz do realizado consegue encontrar uma saída que encerra um par mesmo dentro de um turno aberto. `app/ponto/turnos.py:592-605,717-754`

**Este é o primeiro caminho que eu investigaria.** Ele explica inclusive por que o primeiro período de B permanece pago. `app/ponto/motor_calculo_v2.py:2841-2865`

## 3. Quanto deveria entrar na rubrica 200

A L-086 foi corrigida para que o feriado siga a regra do ciclo. A L-097 recebeu a exceção de 27/11 para pagamento direto do feriado elegível e, em 29/11, a preservação das recusas de sistema. `app/docs/LEIS.md:117,120`

O ciclo 6x1 conserva a dobra. O cadastro CCT pode conceder dobra ao 12x36, sem suprimi-la do 6x1. `app/core/regua_cct.py:473-479`

Considerando feriado aplicável, períodos efetivamente fechados e ausência de recusa que bloqueie o pagamento:

| Colaborador | Dia | Trabalhado informado | HE100 feriado devida | Gravado informado |
|---|---|---:|---:|---:|
| 43 | 02/11 | 4h05 aproximadamente | **4,09 h** | 4,09 h |
| 43 | 20/11 | 3h56 aproximadamente | **3,93 h** | 0 |
| 924 | 20/11 | 3h07 + 4h16 = 7h23 aproximadamente | **7,38 h** | 3,12 h |

Os valores são calculados sobre as batidas fornecidas. Os centésimos exatos dos períodos ausentes dependem dos segundos [nao verificado]. A pausa pré-assinalada de cadastro fica excluída da folga sem previsão. A dobra desconta eventual intervalo suprimido pago na rubrica própria. `app/ponto/motor_calculo_v2.py:779-817,2094-2107`

**Diferença potencial aproximada de 8,20 horas nos dois dias 20/11.** [nao verificado] quanto à existência de recusa e aos segundos.

A recusa efetiva muda a resposta. O código atual preserva o bloqueio inclusive após a revogação da recusa automática, comportamento expressamente cobrado pelos testes da L-097. `app/ponto/tests/test_feriado_l097_c11.py:166-221`

A emissão da parcela depende também do cadastro de rubricas da empresa. `app/folha/export.py:437-460,1154-1161`

O corte de 17/12 sobre HE pendente trata da elegibilidade do colaborador para o TXT. `app/docs/CORTES.md:763`

## 4. É defeito do código atual?

| Resultado | Conclusão |
|---|---|
| 43 — 02/11 | Compatível com a regra e com o período integral. `app/docs/LEIS.md:117,120` |
| 43 — 20/11 | Pode ser bloqueio previsto pelo código ou perda de período fechado. Causa individual [nao verificado]. `app/ponto/motor_calculo_v2.py:1653-1676,2841-2865` |
| 924 — 20/11 | Forte candidato a perda de pareamento ou atribuição. A causa individual permanece [nao verificado]. `app/ponto/turnos.py:1155-1173`, `app/ponto/motor_calculo_v2.py:2841-2865` |

**O defeito estrutural potencial localizado é a exclusão de `periodos_ft` da recuperação de pares fechados em turno aberto**, combinada com a diferença de conhecimento da última batida entre motor e juiz. `app/ponto/motor_calculo_v2.py:556-559,2841-2865`, `app/ponto/turnos.py:1958-1961`

### Dados que fecham o diagnóstico

| Tabela/modelo | Campo e filtro | Interpretação |
|---|---|---|
| `ponto.DecisaoHE` | IDs 43/924, datas 02/11 e 20/11. `estado`, `origem`, `revogada_em`, `minutos_na_decisao`, `atualizada_em` | `nao` vigente bloqueia. `nao` de sistema revogada também bloqueia. Recusa administrativa revogada fica fora. `app/ponto/motor_calculo_v2.py:1570-1593` |
| `colaboradores.Empresa` | Empresa dos IDs. `janela_he_ativa`, `janela_he_desde`, `dia_inicio_competencia` | Determina incidência da janela e recorte de competência. `app/colaboradores/models.py:46-121` |
| `escala.TipoEscala` | Tipos dos EC 1411, 1415, 1416. `tipo_base`, horários de intervalo 1 e 2, duração | Permite provar absorção da saída como pausa. `app/escala/models.py:51-54,109` |
| `escala.CelulaDia` | IDs e dias vizinhos. `dna`, `trabalha`, `escala_geradora_id`, `ata`, `regenerada_em` | Determina marcos congelados, dono e possível reivindicação das marcas pela jornada vizinha. `app/escala/models.py:1843-1888,1930-1938` |
| `ponto.Batida` | IDs, janela da competência com margem e primeira batida posterior. `timestamp`, `tipo`, `sequencia`, `is_intervalo`, `retratada_em` | Confirma o universo do pareador e a condição de recuperação O95. `app/ponto/turnos.py:1091-1174,2992-3024` |
| `escala.EscalaColaborador` | Vínculos que cobrem o dia. `regua_classe`, `tipo_escala_id`, `posto_id` | Distingue certeza de escala, ciclo e alcance do feriado. `app/escala/services/escala_certa.py:19-51` |
| `core.Feriado` | Datas 02/11 e 20/11. `abrangencia`, `uf`, `municipio` | Confirma feriado aplicável ao posto do vínculo daquele dia. `app/core/feriados.py:57-83,124-167` |
| `ponto.DiaPago` | IDs, competências 11/12, ambas as versões, dias examinados e vizinhos. `versao_motor`, `detalhe`, `evento_origem`, `lavrado_em` | Distingue promoção FT, deslocamento e divergência temporal da lavra. `app/ponto/models.py:320-394` |

Uma consulta bem-sucedida hoje não demonstra que a consulta original também teve sucesso. Essa condição histórica permanece [nao verificado].

## 5. Sonda de leitura

A sonda abaixo usa o próprio fechamento em modo de derivação em memória, captura a partição dos períodos e instrumenta o pareador e o bloqueio L-097. Nenhuma lavratura é solicitada. `app/ponto/services/fechamento.py:648-672,744-746,1441-1442`

O denominador do censo é o tempo trabalhado reconhecido pelo juiz de turnos, medido com os timestamps completos. `DiaPago.minutos_realizados` não serve para esse denominador em folga, pois o mapa de realizado da lavratura é restrito pela grade. `app/ponto/turnos.py:690-778`, `app/ponto/services/dia_pago.py:399-434`

A contagem agrupa combinações de causas, de maneira que cada dia-colaborador deficitário conte uma vez. A ausência de DiaPago e as falhas de apuração recebem contadores próprios. A sonda foi preparada por leitura estática e sua execução está [nao verificado].

```python
from collections import Counter, defaultdict
from contextlib import ExitStack
from datetime import date, timedelta
from unittest.mock import patch
import logging
import re

from django.db import connections
from django.db.models import Q
from django.utils import timezone

from core.feriados import feriados_do_colab
from core.models import Feriado
from escala.models import CelulaDia, EscalaColaborador
from escala.servico_jornada import escala_vigente
from escala.services.escala_certa import motivo_escala_errada
from ponto import motor_calculo_v2 as m
from ponto import turnos as t
from ponto.calculador import regras
from ponto.janelas import (
    janela_fechamento, limites_das_batidas_da_apuracao,
)
from ponto.models import Batida, DecisaoHE, DiaPago
from ponto.services import fechamento as f
from ponto.services.dia_pago import dobra_da_folga_feriado


ANO = 2026
ALVOS = {43, 924}
DATAS_ALVO = {date(2026, 11, 2), date(2026, 11, 20)}
EPS = 0.01  # segundos, apenas tolerância numérica


class EscritaProibida(BaseException):
    pass


def somente_select(execute, sql, params, many, context):
    texto = sql.lstrip().upper()
    if not texto.startswith("SELECT ") or re.search(
        r"\bFOR\s+(UPDATE|SHARE|NO KEY UPDATE|KEY SHARE)\b",
        texto,
    ):
        raise EscritaProibida("SQL fora da sonda SELECT")
    return execute(sql, params, many, context)


def instante(ts):
    return timezone.localtime(ts).isoformat() if ts else None


def segundos(a, b):
    return max(0, (b - a).total_seconds())


def realizado_exato(c, d, turnos, ec):
    # Mesma geometria de realizado_dos_turnos,
    # preservando segundos para comparar com DiaPago.
    # ponto/turnos.py:690-754
    do_dia = [x for x in turnos if x.data_turno == d]
    pos = t._borda_posicional(do_dia)

    if pos:
        x, fim, (a, z) = pos
        return segundos(x.entrada.timestamp, fim.timestamp) - segundos(
            a.timestamp, z.timestamp
        )

    intervalo = ec.intervalo_do_dia(d) if ec else None
    livre = bool(ec and ec.tipo_escala._intervalo_livre())
    total = 0.0

    for x in do_dia:
        fim = t._fim_fechado(x)
        if x.entrada is None or fim is None:
            continue

        a, z = x.entrada.timestamp, fim.timestamp
        pausas = t.intervalos_do_turno(x)

        if pausas:
            desconto = sum(
                segundos(i, j) for i, j in pausas if j <= z
            )
        elif not livre and intervalo:
            marco = timezone.localtime(a).replace(second=0, microsecond=0)
            janela = t._janela_declarada(marco, intervalo)
            desconto = (
                segundos(max(a, janela[0]), min(z, janela[1]))
                if janela else 0
            )
        else:
            desconto = 0

        total += max(0, segundos(a, z) - desconto)

    return total


def main():
    contagem = defaultdict(Counter)
    grupos = defaultdict(list)

    nivel_log = logging.root.manager.disable
    logging.disable(logging.CRITICAL)  # evita saída nominal dos serviços

    try:
        with ExitStack() as guardas:
            for alias in connections:
                guardas.enter_context(
                    connections[alias].execute_wrapper(somente_select)
                )

            # Envelope possível dos cortes 2..28, comps 11 e 12.
            feriados = Feriado.objects.filter(
                data__range=(date(ANO, 10, 2), date(ANO, 12, 27))
            ).values_list("data", flat=True)

            celulas = CelulaDia.objects.filter(
                Q(trabalha=False, data__in=feriados)
                | Q(colaborador_id__in=ALVOS, data__in=DATAS_ALVO)
            ).select_related("colaborador__empresa").order_by(
                "colaborador_id", "data"
            )

            for cel in celulas.iterator():
                c = cel.colaborador
                for mes in (11, 12):
                    ini, fim = janela_fechamento(mes, ANO, c.empresa)
                    if ini <= cel.data <= fim:
                        grupos[c.pk, mes].append(cel)

            for (cid, mes), dias in grupos.items():
                c = dias[0].colaborador
                ini, fim = janela_fechamento(mes, ANO, c.empresa)
                lo, hi = limites_das_batidas_da_apuracao(ini, fim)
                fer = feriados_do_colab(c, ini, fim)
                ts = t.turnos_do_colab(c, ini, fim)
                ultima = t.batidas_apuraveis(c).order_by(
                    "-timestamp"
                ).values_list("timestamp", flat=True).first()

                apuracoes = {}
                particoes = {}
                bloqueios = []
                geometria = []

                ap_real = f.apurar_por_fatia
                part_real = regras.particionar_ft
                gate_real = m.MotorBase._dia_sem_previsto_fora_da_janela
                turn_real = m.turnos_via_autoridade

                def ap(colab, *args, **kw):
                    a = ap_real(colab, *args, **kw)
                    apuracoes[colab.pk] = a
                    return a

                def part(colab, resultado, *args, **kw):
                    p = part_real(colab, resultado, *args, **kw)
                    particoes[colab.pk] = p
                    return p

                def gate(self, d, entrada, p):
                    antes = p.minutos_trabalhados
                    gate_real(self, d, entrada, p)
                    mapa = getattr(self, "_he_decisoes", None)
                    bloqueios.append({
                        "dia": d,
                        "entrada": p.entrada,
                        "saida": p.saida,
                        "antes": antes,
                        "depois": p.minutos_trabalhados,
                        "fora": p.minutos_fora_janela,
                        "consultada": getattr(
                            self, "_he_decisoes_lidas", False
                        ),
                        "falha_consulta": mapa is None,
                        "estado": (mapa or {}).get(d),
                        "previsto": self._previsto_min.get(d),
                        "ec": getattr(getattr(self, "_ec", None), "pk", None),
                    })

                def turn(motor, batidas):
                    saida = turn_real(motor, batidas)
                    limite = max(
                        (b.timestamp for b in batidas), default=None
                    )

                    for x in saida:
                        last = x.batidas[-1] if x.batidas else None
                        geometria.append({
                            "dia": x.data_turno,
                            "ec": getattr(
                                getattr(motor, "_ec", None), "pk", None
                            ),
                            "entrada": (
                                x.entrada.timestamp if x.entrada else None
                            ),
                            "saida": (
                                x.saida.timestamp if x.saida else None
                            ),
                            "ultima_no_turno": last.timestamp if last else None,
                            "ultima_tipo": last.tipo if last else None,
                            "absorvida": bool(
                                last and getattr(last, "_intra_dur",

[truncado em 20000 de 34219 caracteres]

## 22/12 01:20 · sessao 9bc59ec1222a · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: vermelho | proximo: concluir as curas da 12 e certificar a entrada unica do juiz antes de retirar a heranca | onde: app/docs/CORTES.md:934
CONTAGEM: lugares 14 | construcoes 7 | perguntas de lei 1 | conflitos 2

## 1. Conferência do alcance

Os 14 lugares continuam inscritos como dívida J. A segunda ocorrência de `entrada_local.date()` em `calcular_mes`, na linha 2736, já está classificada P, assim como `_prev_fim.date()` na linha seguinte. A contagem correta permanece 14. `app/ponto/tests/test_contract_no_batida_date.py:299-310`.

O corte MOTOR-14-VOLTA estabelece a seguinte ordem:

1. Classes externas ao motor.
2. Entrada única do juiz e portão com os casos herdados da MOTOR.
3. Fallback de `calcular_mes`, sozinho.
4. Herança de `calcular_mes`, sozinha.
5. Os outros 12 lugares, agrupados por função.
6. D7, por último.

Cada fatia que toca o motor tem teto de uma volta, DIFF das competências 10, 11 e 12, baixa efetiva de J e certificação própria. `app/docs/CORTES.md:934`.

As quatro invariantes continuam vigentes: juiz único, ausência de default civil para dia desconhecido, respeito às regras de intervalo e tolerância, DIFF em sombra e opus final. `app/docs/CORTES.md:856,862-863`, `app/docs/PROMPTS.md:3700`.

### Convenções

As referências abreviadas usadas abaixo correspondem aos seguintes arquivos.

| Sigla | Arquivo |
|---|---|
| M | `app/ponto/motor_calculo_v2.py` |
| T | `app/ponto/turnos.py` |
| L | `app/docs/LEIS.md` |
| C | `app/docs/CORTES.md` |
| F | `app/ponto/services/fechamento.py` |
| E | `app/ponto/services/espelho.py` |
| DP | `app/ponto/services/dia_pago.py` |
| A | `app/ponto/calculador/alimentacao.py` |
| B | `app/ponto/tests/test_o280_bateria_da_lei.py` |
| J | `app/ponto/tests/test_contract_no_batida_date.py` |

Nos casos sintéticos, **D** representa o dia de início da jornada. Os valores são em minutos. P = previsto, T = trabalhado, G = intervalo gozado, A = atraso e antecipada, H = HE, N = noturno e I = intra indenizada. Os números são gabaritos pela regra, com autorização de HE quando expressamente indicada. `L:79-86,113,117-122,138`.

### Contrato comum que resolve a falta de resposta

O juiz público `dia_das_batidas` devolve o mapa por **PK da batida**. Uma marca viva reclamada por turno recebe `data_turno`. Uma marca viva sem turno reclamante recebe do próprio juiz o dia físico. `T:3027-3054,3105-3114`.

O mapa interno do motor ainda possui outro alcance. Guarda por timestamp as marcas gravadas como E, provenientes de uma montagem sem os papéis da ata. `M:971-999`.

Consequentemente, há três situações que precisam ser distinguidas em todos os lugares.

| Situação | Resposta exigida |
|---|---|
| Batida reclamada por jornada | Consumir o dia daquela jornada. L-085 e L-087. `L:119,121`. |
| Batida viva sem turno reclamante | Consumir o dia que o próprio T1 respondeu. Preservar o furo ou a pergunta cabível. `T:3030-3054`, `L:122`. |
| Identidade perdida, mapa incompleto ou fato insuficiente | Declarar desconhecimento, encaminhar o caso à lista e preservar a integridade da apuração. O corte proíbe que essa situação retenha TXT ou derrube o mensal. `C:934`, `L:115,124`. |

O mecanismo operacional completo de tratamento de um período positivo sem resposta no mapa, sem produzir novo dinheiro indevido, permanece [nao verificado].

---

## 2. Os 14 lugares

### M01 — `M:631`, `_periodos_pelo_marco`

**Decisão atual.** Seleciona as datas das células cujas atas serão consultadas. Uma jornada cujas quatro marcas ocorreram na madrugada de D+1 pode deixar a ata de D fora da seleção. O efeito alcança o pareamento, a pausa, o dinheiro e os alertas. `M:611-631,664-669`.

**Juiz.** O mapa já está disponível na instância durante `montar_periodos`, mas essa seleção ainda deriva o dia de cada marca. Deve receber a resposta por PK da entrada comum. `M:2664-2674`, `T:3027-3054`.

| Cadastro | Batidas | Dia e valor pela regra |
|---|---|---|
| 12x36 CLT, D23:50–D+1 11:50, pausa fixa 04–05 | E00:20 S04 E05 S11:50, todas em D+1 | D. P660, T630, G60, A30, H0, N251,43, I0. L-020/024/031/032/035/085. `L:71,75,79-85,119`. |
| Mesmo cadastro, CCT vigilantes com hora reduzida afastada | Mesmas batidas | D. T630 e N220. L-036, cláusula 38-d. `L:86,693`. |
| Diurno 08–17, pausa12–13, D+1 efetivamente trabalhado | E08 S12 E13 S17 | D+1, P=T480, A=H=N=I=0. `L:82,119`. |

**Vizinhos e ausência.** Conservar as guardas de ata desalinhada, aberta, órfã e a cobertura própria do Partido. Uma marca sem identificação suficiente precisa aparecer como cobertura desconhecida. `M:611-629,685-728`, `C:934`.

**Leitores.** `periodos_do_dia`, substituição dos períodos em M02, intervalos em M03 e apuração mensal. `M:664-669,738-774,2807-2810`.

**Conflito.** DIA/jga6, texto na catraca `J:299` e significado na alimentação do calculador `A:89-97,150-153`. O121, dependência de recálculo em `F:2207-2228`.

**Desde o laudo.** Linha 626 → 631. A seleção civil continua presente. O mapa entregue posteriormente à função continua sem ser utilizado neste lugar. `M:631,739-740`. Diff histórico do corpo da função [nao verificado].

**Veredito.** Trocar a seleção das atas pela resposta do juiz.

---

### M02 — `M:739`, `_periodos_pelo_marco`

**Decisão atual.** Decide quais períodos geométricos retirar quando uma ata legível fornece a jornada. Consulta `_dia_juiz_para_marco` e usa a data civil da entrada quando falta sua chave. Pode retirar uma cauda legítima de D ao substituir a ata de D+1. `M:729-741`.

**Juiz.** O mapa chega ao lugar. Falha quando a entrada real foi gravada S, quando a identidade se perdeu na representação do período ou quando a montagem interna diverge do juiz público. `M:988-999,2664-2674`, `T:3043-3054`.

| Cadastro | Batidas | Dia e valor pela regra |
|---|---|---|
| Plantão D21–05, retorno após pausa | E03:15 S05 de D+1, com ata confirmando retorno de D | O trecho de 105 min pertence a D. O valor integral do dia depende das demais pontas. L-085. `L:119`. |
| Plantão seguinte D+1, independente | E20:59 de D+1 S05 de D+2 | D+1. Span481; líquido conforme cadastro. L-085. `L:119`. |
| Entrada de madrugada gravada S, reconhecida E pela ata | Caso M01 | D, T630. L-087. `L:121`. |

**Vizinhos.** Preservar a substituição de um período por sua ata uma única vez e o controle do col218 em que uma cauda da véspera sobrevive ao processamento do dia seguinte. `app/ponto/tests/test_filtro_do_marco_pelo_dia_da_jornada.py:59-74`.

Esse teste ainda caracteriza a degradação civil quando falta o mapa. Essa caracterização exige revisão pelo corte vigente. `C:934`. [nao verificado]

**Leitores.** Lista de períodos consumida pelo laço mensal e pelo cálculo individual. `M:2725-2728,2807-2810`.

**Conflito.** DIA/jga6, catraca `J:300` e mapa de períodos utilizado em `A:89-97`. O121, significado em `F:991-1002`.

**Desde o laudo.** 734 → 739. A consulta do mapa e o default civil continuam ativos. `M:739`.

**Veredito.** Trocar a leitura, na mesma construção de M01 e M03.

---

### M03 — `M:740`, `_periodos_pelo_marco`

**Decisão atual.** Remove do dicionário os intervalos considerados pertencentes ao dia da ata substituta. Usa o mesmo mapa incompleto de M02. Pode conservar uma pausa duplicada ou perder a pausa do período que sobreviveu. `M:738-751`.

**Juiz.** A origem da chave de intervalo precisa acompanhar a identidade do período ao qual aquele intervalo pertence. O dia da chave deve concordar com M02. `M:739-740`, `T:3043-3054`.

| Cadastro | Batidas | Dia e valor pela regra |
|---|---|---|
| 12x36 D19–07, F00–01, CLT | E19 S00 E01 S07 | D, P=T660, G60, N411,43, A=H=I=0. `L:79-85,119`. |
| Comercial08–19, duas pausas12–13 e16–16:15 | Seis marcas nos marcos | D, P=T585, G75, A=H=I=0. L-032 e L-131. `L:82,154`. |
| Pausa de 49, devido60 | Jornada integral de 12h | T671, G49, I11, observadas as condições cadastrais. L-031 complemento. `L:80`. |

**Vizinhos.** Preservar todas as pausas reconhecidas, inclusive múltiplas, e os segundos das marcas originais. `M:649-662,742-774`, `app/ponto/tests/test_o119_intra_de_todas_as_pausas.py:13`.

**Leitores.** `intervalos_por_entrada`, `calcular_periodo`, `_pausa_pre_assinalada`, cálculo noturno e HE. `M:2807-2809,3126-3169,3593-3626`.

**Conflito.** DIA/jga6, catraca `J:301` e alimentação de pausas `A:150-153,616-619`. O121, resultado recebido em `F:991-1002`.

**Desde o laudo.** 735 → 740. A chave civil de contingência continua presente. A INTERVALO acrescentou consumidores financeiros da informação sobre pausa efetivamente descontada. `M:740,3126-3169,3593-3626`.

**Veredito.** Trocar junto com M01 e M02. A construção precisa provar que período e seus intervalos conservam a mesma identidade.

---

### M04 — `M:1055`, `MotorBase._dia_do_turno_do_par`

**Decisão atual.** Retorna o dia do par e a resposta original do mapa. Na ausência de chave usa `_ent.date()`. Decide principalmente o dia dos marcos da janela de HE. `M:1040-1055,1720-1738`.

**Juiz.** A entrada crua chega ao helper. O mapa está na instância no caminho mensal, mas contém apenas E por timestamp. O cálculo avulso pode chegar sem mapa. `M:988-999,1040-1055`.

| Cadastro | Batidas | Dia e valor pela regra |
|---|---|---|
| 12x36 D23:50–11:50, F04–05 | E00:20 S04 E05 S11:50 | D, P660, T630, A30, N251,43, H=I=0, CLT. Janela ancorada nos marcos de D. `L:85,113,117,119`. |
| Plantão previsto termina num domingo ou feriado | E19 S07, pausa fixa60 | Dia inicial, T660; sem dobra pelo simples fato de a saída cair no feriado. L-085/086. `L:119-120`. |
| Nova jornada reconhecida em D+1 | E08 S12 E13 S17 | D+1, T480 no cadastro correspondente. `L:119`. |

**Vizinhos.** Preservar as pontas físicas da janela e a classificação de HE autorizada ou pendente. `app/ponto/janela_he.py:20-61`, `L:117`.

**Ausência.** A transmissão de `None` para a montagem da janela precisa ser examinada, pois os leitores de marco possuem contingências próprias. O corte exige desconhecimento declarado. `M:1720-1738`, `C:934`.

**Leitores.** `_janela_do_dia`, `_janela_do_par` e classificação avulsa de feriado. `M:1720-1738,1951,3175,3630`.

**Conflito.** DIA/jga6, catraca `J:302` e geometria de segmentos `A:89-97,315-325`. O121, significado em `F:2207-2254`.

**Desde o laudo.** 1054 → 1055. Mudança importante no alcance atual: no mensal, o feriado já recebe `dia_jornada` quando disponível. A janela e o cálculo avulso ainda dependem deste helper. `M:3175,3630`.

**Veredito.** Trocar a leitura em fatia própria, preservando os dois componentes da resposta e a janela real.

---

### M05 — `M:1400`, `MotorBase._previsto_do_dia`

**Decisão atual.** Converte datetime em data para indexar o memo e consultar o previsto. O previsto alimenta o piso do intervalo, limite de HE e teto de pontualidade. `M:1376-1446,2079,1319`.

**Juiz.** Para datas já julgadas, a função recebe a chave adequada. Para datetimes, há chamadas que recebem a entrada efetiva após o recorte da janela e, no Partido, até a saída de um período. O timestamp passado pode ter deixado de identificar a batida original. `M:3144,3214-3219,3354,3611,3649-3650`.

| Cadastro | Batidas | Dia e valor pela regra |
|---|---|---|
| D com P660, D+1 folga P0 | Caso noturno de M01 | Consultar P660 de D; T630, A30. L-024/085/093. `L:75,113,119`. |
| Comercial08–17, duração60, pausa batida40 | E08:30 S12 E12:40 S17 | D, P480, T470, A10, I20. L-031/032/093. `L:80,82,113`. |
| Folga genuína | E08 S12 | P0; 240 min de fato trabalhado, pontualidade zero; pagamento conforme decisão aplicável. `L:113,117-120`. |

O segundo caso também é RED da cura do teto. A mudança de base contratual dessa cura tem autorização própria. `C:934,942`.

**Ausência.** Preservar a distinção entre previsto zero, que constitui resposta, e previsto desconhecido. `M:1390-1433`, `L:113`.

**Leitores.** `_jornada_do_dia`, `_intra_minima`, `_aplicar_teto_pontualidade`, falta e HE diária. O calculador possui receptor próprio do previsto por dia. `M:1435-1446,2059-2079,1319,3481,3750`, `app/ponto/calculador/regras.py:129-136`.

**Conflito.** DIA/jga6, catraca `J:303`, alimentar previsto em `A:616-619` e contrato dos memos em `app/ponto/calculador/nucleo.py:424-431`. O121, resultado apurado em `F:991`.

**Desde o laudo.** 1399 → 1400. A consulta por dia continua dependente do datetime recebido. Já existem caminhos que entregam a data julgada explicitamente. `M:1319,1626,1400`.

**Veredito.** Trocar os chamadores que ainda transportam datetime pela data julgada do período. Manter a autoridade de previsto existente.

---

### M06 — `M:1486`, `MotorBase._intervalo_descontado_no_dia`

**Decisão atual.** Escolhe o dia consultado em `intervalo_declarado_do_dia`. Sua resposta limita quanto da intra indenizada pode ser devolvido ao limite de HE, evitando pagar duas vezes a mesma supressão. `M:1480-1505,2047-2057`.

**Juiz.** Mesmo problema de identidade de M05. O instante pode ser efetivo, enquanto a pergunta é sobre o cadastro da jornada original. `M:3214-3219,3649-3650`.

| Cadastro | Batidas | Dia e valor pela regra |
|---|---|---|
| 12x36 CLT D23:50–11:50, F04–05, indenização declarada, D+1 folga | E00:20 S12:20, sem pausa | D, P660, T720, I60, H0 pelo limite660+60, A0. N320. `L:79-80,85,113,119`. |
| 12x36 D19–07, F01–02 pré-assinalada | E19 S07 | D, P=T660, G60, N411,43, H=I=0. `L:79,82,85`. |
| Duas pausas fixas, total75 | Batidas completas nos seis marcos | Preservar o previsto líquido e a soma do gozo. `L:82,154`. |

**Achado adjacente.** `intervalo_declarado_do_dia` conhece o primeiro par declarado, enquanto o previsto soma janelas fixas. A eventual divergência de múltiplas pausas exige tratamento de sua própria regra e medida. `app/escala/utils.py:2362-2393,2470-2485`, `C:934`.

**Ausência.** O retorno atual de zero para indisponibilidade cadastral precisa ser distinguido da ausência de dia do juiz. `M:1480-1505`, `C:934`.

**Leitores.** `_limite_com_suprimido`, cálculo de HE nos períodos e na soma diária. `M:2019-2057,3214-3219,3649-3650,3747-3754`.

**Conflito.** DIA/jga6, `J:304`, `A:616-619`, `app/ponto/calculador/nucleo.py:424-431`. O121, significado em `F:991`.

**Desde o laudo.** 1485 → 1486. O mesmo leitor civil continua ativo, inclusive nas chamadas das rotinas de intervalo atuais. `M:1486,2057`.

**Veredito.** Trocar a chave do dia em fatia própria, preservando o limite de devolução do intervalo efetivamente retirado do previsto.

---

### M07 — `M:2371`, `MotorBase._julgar_pontualidade`

**Decisão atual.** Escolhe o DNA e os marcos mediante `e.date()`. `e` pode ser a entrada efetiva depois da janela de HE. A seleção incorreta afeta distância das pontas, acusação CADASTRO × REALIDADE e cobrança. `M:2330-2371,2315-2328`.

**Juiz.** O mensal entrega `dia_jornada` a `calcular_periodo`. Comercial e 12x36 ainda chegam a `_julgar_pontualidade` sem transportar esse argumento. `M:2807-2809,3671,3925-3936`.

| Cadastro | Batidas | Dia e valor pela regra |
|---|---|---|
| D23:50–11:50, F04–05, CLT; DNA diferente em D+1 | E00:20 S04 E05 S11:50 | Consultar DNA de D. P660, T630, A30, N251,43. `L:71,85,113,119`. |
| Comercial diurno08–17 | E08 S12 E13 S17 | D, T480, A0. `L:75,82,113`. |
| Dia sem marco previsto | Par reconhecido pelo juiz | Trabalho real preservado; pontualidade zero quando previsto0. L-084/093. `L:113,118`. |

**Ausência.** O marco deve permanecer desconhecido quando a identidade do período falhar, sem escolher a célula vizinha. `C:934`.

**Leitores.** Marcos de entrada/saída dos lugares M08–M12, cálculo de pontualidade, alertas e CxR. `M:2315-2328,2411,2436,2490-2551`.

**Conflito.** DIA/jga6, texto `J:305` e significado `A:285-325`. O121, pontas consumidas em `F:1265-1269`.

**Desde o laudo.** 2306 → 2371. O predicado civil continua presente. Existe precedente de leitura por dia julgado no calculador. `A:315-325`.

**Veredito.** Trocar pela leitura do dia associado à entrada crua, conjuntamente com os outros cinco lugares da função.

---

### M08 — `M:2411`, `MotorBase._julgar_pontualidade`

**Decisão atual.** Usa `datetime.combine(e.date(), hora_prev)` para ancorar a entrada prevista. Uma madrugada pertencente a D pode receber entrada prevista em D+1, alterando a direção e a magnitude da diferença de pontualidade. `M:2411-2436`.

**Juiz.** A data precisa vir do mesmo período usado em M07. O instante efetivo continua sendo a grandeza comparada ao marco. `M:2330-2411`, `L:119`.

| Cadastro | Batidas | Dia e valor pela regra |
|---|---|---|
| 12x36 D19–07, pausa23–00 pré-assinalada | E00:30 S07 de D+1 | D, P660, T390, A270 pelo teto. `L:82,113,119`. |
| Mesmo cadastro | E02:30 S07 | D, T270, A390. `L:113,119`. |
| 12x36 diurno07–19, pausa12–13 | E07:20 S12 E13 S19 | D, T640, A20. `L:82,113`. |

Os dois primeiros gabaritos já estão representados na bateria I27. `B:4244-4269`.

**Ausência.** Falta de identidade suficiente impede afirmar o marco daquele par; o tratamento de furo continua pela L-088. `L:122`, `C:934`.

**Leitores.** Distância de entrada, classificação CxR, atraso, O73 e teto aritmético. `M:2315-2328,2411-2436,2535-2551,3022-3077`.

**Conflito.** DIA/jga6, `J:305`, `A:315-325`. O121, `F:1265-1269`.

**Desde o laudo.** 2346 → 2411. A ancoragem pela data de `e` permanece.

**Veredito.** Trocar a data de ancoragem. O RED deve conferir o marco absoluto e o dinheiro, pois o teto pode esconder uma distância bruta errada. `M:1335-1345`.

---

### M09 — `M:2436`, `MotorBase._julgar_pontualidade`

**Decisão atual.** Entrega a data civil ao alinhamento que reconhece a volta do intervalo. Um retorno legítimo da madrugada pode ser avaliado contra os marcos do plantão seguinte. `M:2436`, `app/escala/regua_defesa.py:454-490`.

**Juiz.** O par, seus papéis e a data da jornada precisam chegar conjuntamente. L-087 atribui os papéis à autoridade da ata contra o DNA. `L:121`.

| Cadastro | Batidas | Dia e valor pela regra |
|---|---|---|
| Partido D21–07, blocos21–00 e03–07 | E21 S00 E03 S07 | D, T420, A0. A entrada03 é início do segundo bloco. `L:118-119,121`. |
| Mesmo cadastro, entrada21:30 | E21:30 S00 E03 S07 | D, T390, A30. `L:113,118-119`. |
| Plantão com pausa fixa04–05 | Caso M01 | D, T630, A30 somente pela ponta externa. `L:80,82,113,119`. |

Controles I27d/e já constam da bateria. `B:4286-4309`.

**Vizinhos e ausência.** Conservar a identificação pela autoridade da volta e a cobrança de uma ponta externa legítima. Um retorno sem papel comprovado exige conferência da batida. `app/escala/regua_defesa.py:454-490`, `L:121,124`.

**Leitores.** Atraso do período, O73, teto do dia e lavratura de pontualidade. `M:2535-2551,3022-3077`, `DP:291-298`.

**Conflito.** DIA/jga6, `J:305`, `A:285-325` e precedente `app/ponto/calculador/regras.py:251-262`. O121, `F:1265-1269`.

**Desde o laudo.** 2371 → 2436. A função ainda recebe `e.date()`. O calculador já possui o equivalente usando `dia`. `app/ponto/calculador/regras.py:251-262`.

**Veredito.** Transportar o dia julgado ao alinhamento existente.

---

### M10 — `M:2516`, `MotorBase._julgar_pontualidade`

**Decisão atual.** Quando o horário previsto cruza a meia-noite e a entrada crua precede o horário de saída, escolhe a véspera como início previsto. `M:2490-2519`.

**Juiz.** A existência de uma jornada da véspera precisa vir do julgamento da marca. O horário isolado de uma E deixa essa pergunta incompleta. `T:255-316,3027-3054`.

| Cadastro | Batidas | Dia e valor pela regra |
|---|---|---|
| Noturno18:59–07, turno anterior encerrado, nova jornada confirmada | E05:52 S18 de D | D, span728. Ambas as pontas distantes exigem L-084; líquido e rubricas dependem do cadastro efetivo. `L:118-119`. |
| Plantão D23:50–11:50, F04–05 | E00:20 S04 E05 S11:50 | D, T630, A30; saída prevista em D+1 11:50. `L:82,113,119`. |

O primeiro cenário está documentado na geometria do juiz, a propósito do col616. `T:258-284`.

**Vizinhos.** A geometria que acrescenta um dia ao marco de saída de turno noturno permanece necessária. `M:2519`, `app/escala/servico_jornada.py:104-111`.

**Leitores.** Saída prevista, distância da saída, L-084, anteci

[truncado em 20000 de 64146 caracteres]

## 22/12 01:20 · sessao 971477bd489a · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: verde | proximo: abrir construtor com x_1 + x_5, antes de 02:15 | onde: app/docs/CORTES.md:958

## 1. Conferência das seis correções

| Correção | Veredito pela lei escrita |
|---|---|
| 1. Gabarito restrito à BATIDA | **Confere.** A L-032 e a L-093 fundamentam a cura. As caracterizações dos demais casos cumprem a preservação expressamente exigida pelo aval. `app/docs/LEIS.md:82,113,138`; `app/docs/CORTES.md:954-955`. |
| 2. Predicado inteiro | **Confere.** Delimita a classe autorizada, preserva os dias curtos e consome as autoridades cadastrais existentes. `app/docs/CORTES.md:768,816,954-955`; `app/ponto/juiz_batida.py:153-160`. |
| 3. Caso 22 | **Confere.** A paridade dos 33 casos já é obrigação literal. Consumir as pontas decididas pelo motor cumpre a L-002 e a LEI-AKITA 2. `app/docs/CORTES.md:956`; `app/docs/LEIS.md:60`; `CLAUDE.md:14-16`. |
| 4. Leitores e testes adicionais | **Confere.** A LEI-AKITA 5 exige conferir quem mais lê o dado alterado. O próprio aval admite prova de integridade. `CLAUDE.md:22-23`; `app/docs/CORTES.md:956`. |
| 5. DIFF por pessoa e dia | **Confere.** É necessário para comprovar a exclusão dos 95 dias em dúvida, inclusive dentro das nove pessoas autorizadas. `app/docs/CORTES.md:955,957`. |
| 6. Competência 11 | **Confere.** Delimita os atos desta obra conforme a L-113 vigente. A foto acrescenta prova de impacto. `app/docs/LEIS.md:160-161`; `app/docs/CORTES.md:959`. |

Nenhuma correção amplia o `!` do motor ou contradiz o alcance do aval. A autorização continua restrita à função do teto e à alimentação do calculador. `app/docs/CORTES.md:951,954-961`; `CLAUDE.md:31-32,189-192`.

Um cuidado na correção 2 é que `pausas=()` representa ausência de janela, enquanto `pausas=None` solicita a duração cadastrada. O construtor deve respeitar essa distinção e o modo efetivo do dia. `app/ponto/juiz_batida.py:153-160`; `app/escala/models.py:1313-1355`.

## 2. A correção 3 é executável?

**Sim, pela leitura estática.** A O73 já escreve diretamente `minutos_atraso = 0.0` e `minutos_saida_antecipada = 0.0` nas pontas internas dos períodos, antes de chamar o teto. `app/ponto/motor_calculo_v2.py:3064-3077`.

Os dois caminhos têm acesso aos próprios objetos do motor:

| Caminho | Transporte existente |
|---|---|
| Comum | `periodos_do_resultado` devolve os objetos originais. `pontualidade_por_dia` percorre cada `p`, tendo acesso às pontas financeiras já julgadas. `app/ponto/calculador/nucleo.py:397-405`; `app/ponto/calculador/alimentacao.py:264-285`. |
| `do_dia` | `pontualidade_por_dia` → `insumos_do_calculador` → `rubricas_por_dia` → `pontualidade_do_dia`. `app/ponto/calculador/alimentacao.py:339-342,599-641`; `app/ponto/calculador/regras.py:967-972`. |
| `reler` | `pontualidade_por_dia` → `pontualidade_no_dia` → `pontualidade_do_dia`. `app/ponto/calculador/periodo.py:603-610,821-826,466-475`. |

Hoje a alimentação transmite as batidas cruas e os marcos, descartando as pontas financeiras. `regras.py` volta a julgá-las pela tolerância. A cura pode transportar a decisão financeira existente pelos três arquivos autorizados. `app/ponto/calculador/alimentacao.py:315-326`; `app/ponto/calculador/regras.py:274-284`.

O construtor precisa preservar esse dado ao substituir a primeira tupla pelos totais do dia e evitar reaplicar abatimentos sobre pontas já julgadas. `app/ponto/calculador/alimentacao.py:605-608`; `app/ponto/calculador/periodo.py:469-474`; `app/ponto/calculador/regras.py:194-196`.

Paridade efetivamente executada no caso 22 [nao verificado].

## 3. Competência 11

**Correção 6 conforme.**

- A L-113 altera a L-092 e permite o recálculo genérico fora da guarda, preservando o TXT anterior, a trilha e o aviso ao DP com os dois números. `app/docs/LEIS.md:127,160-161`.
- A `GUARDA_COMPETENCIA` contém somente setembro/2026 e depende de exportação efetiva. Novembro está fora dela. `app/ponto/services/fechamento.py:39-53,1920-1932`.
- Criar proteção específica para a homologação exigiria corte próprio. `CLAUDE.md:175-179`.

O **DIFF na sombra** é o ato autorizado que ainda calcula a competência 11, em memória. A chamada deve usar `somente_leitura=True` e `lavrar_dias_pagos=False`. `app/docs/CORTES.md:957`; `app/ponto/services/fechamento.py:648-672,745-746`.

Em produção, estão vedados o recálculo explícito da 11 e qualquer apply da obra que a alcance. Os eventos ordinários continuam podendo chegar ao escritor mensal conforme a competência do fato. `app/docs/CORTES.md:959`; `app/ponto/services/fechamento.py:2253-2264`. Ocorrência efetiva desses eventos [nao verificado].

## 4. Impedimentos e medidas do construtor

**Nenhum impedimento adicional identificado para a abertura.** O construtor deve medir:

- Os 33 casos, com paridade motor, `do_dia` e `reler`, incluindo o zero do caso 22. `app/docs/CORTES.md:954-956`.
- Elegibilidade real da BATIDA, duração cadastrada, pausa retirada, minutos fora da janela, créditos parciais, rateio e idempotência. `app/ponto/motor_calculo_v2.py:1335-1345,3140-3151`; `app/docs/LEIS.md:138`.
- DIFF integral das comps 11 e 12 na sombra. Na 12, exclusivamente redução da 8069 nas nove pessoas e nos 58 dias autorizados, com alvo de 2.267 → 797 minutos. `app/docs/CORTES.md:953,957,962`.
- Foto da competência 11 antes e depois do pouso, com diferenças encaminhadas ao DP. `app/docs/LEIS.md:161`.

Resultados dessas medições [nao verificado].

Uma volta, testes nas pistas, DIFF antes do opus final e pouso próprio depois do cb1. Qualquer condição do aval que falhe implica `PAREI !` com os números. `app/docs/CORTES.md:957-962`; `CLAUDE.md:31-32`.

## 22/12 01:20 · sessao d754c3759299 · - · - · origem=Ronald (tmux)

A sonda pode usar `autoridade_do_periodo` para reproduzir a apuração em memória, incluindo suas fatias, e `turnos_do_colab` para obter o relógio independente do histórico inteiro. `particionar_ft` e `_rubricas_da_particao_ft` calculam a promoção para HE de feriado sem lavrar registros. [espelho.py:1031–1257](app/ponto/services/espelho.py), [turnos.py:1864](app/ponto/turnos.py), [regras.py:398](app/ponto/calculador/regras.py), [alimentacao.py:379](app/ponto/calculador/alimentacao.py).

O caminho adicional importante é a saída absorvida como intervalo pelo template. O fechamento limita a entrada do motor à competência e às suas bordas, enquanto o pareamento que conhece todo o histórico considera a última batida efetiva do colaborador. Isso pode deixar o segundo par aberto no motor e fechado na testemunha. O resgate dos pares fechados de turno aberto percorre `resultado.periodos`, excluindo `periodos_ft`. [fechamento.py:309](app/ponto/services/fechamento.py), [motor_calculo_v2.py:506](app/ponto/motor_calculo_v2.py), [turnos.py:1091](app/ponto/turnos.py), [turnos.py:1356](app/ponto/turnos.py), [motor_calculo_v2.py:2838](app/ponto/motor_calculo_v2.py).

Os discriminantes são os marcos de intervalo do template, DNA, batidas posteriores à saída absorvida, fatia efetivamente atribuída, decisão HE inclusive recusa revogada do sistema, cadastro da janela HE e certeza da escala por competência. [escala/models.py:51](app/escala/models.py), [motor_calculo_v2.py:1570](app/ponto/motor_calculo_v2.py), [motor_calculo_v2.py:1545](app/ponto/motor_calculo_v2.py), [escala_certa.py:19](app/escala/services/escala_certa.py).

Enviei ao agente principal o algoritmo do censo, os campos e filtros dos modelos, os pontos de instrumentação e a classificação das causas. Nenhum arquivo foi alterado.

## 22/12 01:19 · sessao b02b715fb3a5 · - · - · origem=Ronald (tmux)

O fechamento compõe o resultado por vínculo dono da célula, usando o dia como unidade de seleção. A sobreposição 1415/1416 não explica, isoladamente, a perda de um par dentro do mesmo dia. `app/ponto/services/fechamento.py:237-241,278-311,393-444`.

O bloqueio de feriado depende da combinação de janela vigente, previsto zero, escala certa e decisão:

- Sem decisão, consulta bem-sucedida, feriado 6x1: libera.
- Autorizado: libera.
- Recusa administrativa vigente ou recusa do sistema, inclusive revogada: bloqueia.
- Consulta de decisões indisponível: bloqueia.
- Folga sem escala certa: escapa do bloqueio, podendo receber dobra na classificação da competência 11.

`app/ponto/motor_calculo_v2.py:1545-1676`, `app/ponto/calculador/regras.py:370-376,398-455`, `app/ponto/tests/test_feriado_l097_c11.py:166-221`.

A recusa vigente que mantém o bloqueio está expressamente prevista no corte de 28/11, e a recusa automática revogada no complemento de 29/11. `app/docs/PROMPTS.md:3251,3302-3303`, `app/docs/LEIS.md:117`.

O mesmo resultado alimenta mensal, DiaPago motor e oráculo. A concordância entre os dois DiaPago pode reproduzir a perda anterior à lavratura. `app/ponto/services/fechamento.py:1215-1251,1441-1532`, `app/ponto/services/dia_pago.py:197-283`.

A sonda deve capturar `apurar_por_fatia` e `particionar_ft` durante `recalcular_fechamento_mes(..., somente_leitura=True, lavrar_dias_pagos=False, calcular_devido=True)`, com guarda SQL de SELECT. Essa execução deriva mensal em memória e não executa a lavratura. `app/ponto/services/fechamento.py:648-672,744-746,1104,1166-1184,1371-1377,1441-1442,1606-1609`.

Para a frota, a comparação do trabalhado deve usar a ata da célula ou o juiz de turnos, pois a grade do DiaPago exclui a folga do mapa de realizado. `app/ponto/services/cartorio.py:770-787`, `app/ponto/turnos.py:690-778`, `app/ponto/services/dia_pago.py:414-434`. Contagens e causas individuais de produção [nao verificado].

## 22/12 01:19 · sessao 644cea7111a5 · - · - · origem=Ronald (tmux)

**Achado principal.** A combinação entre absorção da última saída como intrajornada e limite da janela de batidas explica precisamente a forma dos três resultados, condicionada aos horários de pausa e batidas posteriores ainda [nao verificado].

- `app/ponto/turnos.py:1363–1383` absorve a saída próxima do marco de pausa mesmo com `is_intervalo=False`. O pós-processamento só fecha essa saída se houver outra batida posterior no universo consultado (`turnos.py:1155–1173`). O motor passa apenas o recorte de batidas (`motor_calculo_v2.py:556–559`), enquanto a autoridade em `turnos.py:1958–1961` recebe também o provedor da última batida.
- Se o corte da empresa for 21, a competência 11 termina em 20/11, com margem até 21/11. Consultar a batida posterior dentro desse recorte e os marcos de pausa do vínculo e DNA distingue A em 02/11 de A em 20/11, e pode explicar a perda exclusivamente do segundo par de B. `ponto/janelas.py:9–33,48–69`, `ponto/services/fechamento.py:317–318,394–418`, `escala/utils.py:85–109`.
- Período aberto vale zero (`motor_calculo_v2.py:3568–3573`). O resgate dos pares fechados de turno aberto percorre exclusivamente `resultado.periodos` (`motor_calculo_v2.py:2862–2865`), ficando os períodos de folga fora desse resgate (`motor_calculo_v2.py:2817–2843`). O juiz de realizado encontra a última S após E inclusive em turno aberto (`turnos.py:592–605,717–754`), explicando a coexistência de fato completo com pagamento inferior.
- Ausência de decisão HE, por si, deixa passar o feriado de folga certa em ciclo 6x1. Estado `nao` vigente ou de origem sistema, mesmo revogado, e falha na consulta de decisões permitem bloqueio integral se as demais condições da janela existirem. `motor_calculo_v2.py:1570–1676`. A decisão do mesmo dia não explica perda seletiva de um dos dois pares.
- A sobreposição de vínculos não divide duas batidas do mesmo dia entre vínculos. Domina o carimbo da célula dentro da vigência (`escala/alimentacao.py:281–298`), portanto 1416 no fato anexado. A classificação de folga consulta `CelulaDia.trabalha` (`escala/models.py:1234–1243`).
- A folga em feriado do 6x1 entra na rubrica de feriado pela partição e soma do fechamento (`calculador/regras.py:370–376,424–455`, `services/fechamento.py:1222–1242`). Escala incerta também preserva a dobra de feriado do ciclo, segundo a partição desta versão. A pausa pré-assinalada fica excluída na folga (`motor_calculo_v2.py:2094–2107`).
- A regra da dobra deduz somente o intervalo suprimido indenizado (`motor_calculo_v2.py:779–817`). Considerando os horários fornecidos e a pausa efetivamente batida, os valores de referência são 4,09 h, aproximadamente 3,93 h e aproximadamente 7,38 h. Os segundos exatos dos dois últimos resultados permanecem [nao verificado].

O registro `DiaPago.versao_motor`, `detalhe` e `lavrado_em` pode distinguir diferença de versão/lavratura (`ponto/models.py:378–385`). O realizado da ata ou do juiz de turnos é a referência para a frota, pois `DiaPago.minutos_realizados` tem teto pelo previsto (`ponto/models.py:350–356`).

## 22/12 01:17 · sessao 2d5a960c6080 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | proximo: reconferir a cl1 sobre a geometria atual e fechar a fronteira do DiaPago antes do credito parcial | onde: app/ponto/services/fechamento.py:253,1224,1487

CONTAGEM: lugares 12 | construcoes 10 | perguntas de lei 1 | conflitos 5

# 1. Censo conferido

A contagem correta é **30 lugares registrados, sendo 14 no motor e 16 fora dele**. Dos 16 externos, quatro possuem construção em outra cópia, deixando 12 pendentes. Portanto, faltam 26 lugares no conjunto da obra. A correção da contagem de 23 para 26 já consta no RELATO. (`app/ponto/tests/test_contract_no_batida_date.py:173-345`, `app/docs/RELATO.md:14`)

## Lugares em cópia

| Lugar | Conferência na cópia examinada | Dependência das pendências |
|---|---|---|
| `disputa_emissao.py:810` | Expressão civil ainda presente. Construção jga6 em outra cópia. | Grade e cartório precisam conservar a mesma identidade do turno. |
| `disputa_emissao.py:811` | Expressão civil ainda presente. Construção jga6 em outra cópia. | Mesma dependência. |
| `calculador/nucleo.py:141` | Fallback civil ainda presente. Construção jga6 em outra cópia. As linhas 80, 123 e 125 são comentários. | A APOSENTA precisa preservar o ramo de pares já julgados. |
| `folha/export.py:518` | Conversão civil ainda presente, com endereço da jornada publicado separadamente em 527-530. Construção gd. | As guardas físicas de JANELAS podem aproveitar a mesma distinção entre ocorrência e jornada. |

Fontes da situação das cópias: `app/docs/RELATO.md:14,966,970,1476,1532`. O conteúdo efetivo dos commits 686c64af0 e 9a3d7bc21 está [nao verificado].

## A lista está completa?

**Como reprodução das entradas J da catraca, sim. Como censo semântico de todos os possíveis segundos juízes, há dois achados adicionais.**

| Achado | Situação |
|---|---|
| `app/ponto/services/adesao.py:39-45`, `data_de_adesao` | Responde pela data civil da primeira batida viva. Fora do registro J. Busca textual encontrou somente chamadores de teste. Cabe retirada pela L-111, após conferir leitores dinâmicos. |
| `app/escala/utils.py:843`, `montar_grade_prevista` | Segundo destino civil de sobra, classificado E na catraca. O builder permanece acessível pelo caminho legacy em 1112 e 2249-2255. Sua classificação como mera exibição precisa ser provada. |

A flag `GRADE_POR_TURNO` tem default verdadeiro, mas o valor efetivo em produção está [nao verificado]. (`app/config/settings/base.py:160-166`, `app/ponto/tests/test_contract_no_batida_date.py:233`, `app/docs/LEIS.md:139`)

Há ainda dois pontos que devem acompanhar a construção da grade:

- As sobras alinhadas são publicadas em `app/escala/utils.py:1904`. A reconciliação posterior procura a saída pela aritmética da véspera/dia seguinte em 2114-2127.
- O vigia procura a sobra na linha civil em `app/ponto/services/vigia_pareador_celula.py:84-89,111`. A junção jga6 deliberadamente devolveu esse trecho à origem porque a grade continuava civil. (`app/docs/RELATO.md:970`)

A abertura intermitente também utiliza indexação civil. O corte autoriza a primeira marca livre sem âncora a abrir jornada com protesto. A equivalência integral desse caminho com o mapa do juiz permanece [nao verificado]. (`app/escala/utils.py:1664,1685-1719`, `app/docs/CORTES.md:747`)

A ausência desses achados no contador principal decorre do alcance lexical da catraca. Ela reconhece formas determinadas de conversão e lookup, além de expressões legadas explicitamente cadastradas. (`app/ponto/tests/test_contract_no_batida_date.py:48-83,110-142`)

# 2. Autoridades e regras comuns

Usarei **T1** como referência ao juiz existente `dia_das_batidas`, conforme o contrato em `app/ponto/turnos.py:3027-3054`.

| Situação | Resposta escrita |
|---|---|
| Batida reclamada por turno | Dia daquele turno. L-085. (`app/docs/LEIS.md:119`) |
| Batida viva sem reclamante | Dia físico, por decisão do próprio T1. (`app/ponto/turnos.py:3030-3034`, `app/docs/CORTES.md:418`) |
| Batida retratada | Excluída da apuração. L-025. (`app/docs/LEIS.md:76`) |
| PK sem resposta | Desconhecimento declarado. L-001, L-002 e L-085. (`app/docs/LEIS.md:59-60,119`) |
| Período com dia publicado | Leitura por identidade do período. (`app/ponto/motor_calculo_v2.py:318,3076`) |
| Dia conhecido sem par | Zero declarado para a apuração, com a palavra cabível na apresentação. L-102 e L-103. (`app/docs/LEIS.md:130-131`) |
| Competência exportada | Proteção expressa desta obra. (`app/docs/CORTES.md:934`) |

As tabelas seguintes expressam minutos de trabalho ou desconto, conforme a pergunta de cada lugar. Nos exemplos de jornada sem pausa, considero cadastro que admite esse expediente. Adicional noturno, HE, intervalo e demais rubricas seguem o cadastro e a régua aplicável. L-031, L-032, L-034, L-086 e L-097. (`app/docs/LEIS.md:79-84,117,120`)

# 3. Os 12 lugares pendentes

## 3.1. ESCALA — destino da sobra

**Local:** `app/escala/utils.py:1969`, `montar_grade_prevista_periodo_por_turno`.

**Decisão atual e efeito.** A marca ainda não consumida recebe uma linha pela data civil. Pode preencher slot de intervalo, ser publicada como órfã ou ficar fora da grade. Isso alcança tela, ata e cobrança. (`app/escala/utils.py:1962-2001,2033-2049`)

**Juiz.** A montagem já dispõe de turnos na pré-passagem e faz julgamento posterior com a ata corrente. Deve conservar o mapa por PK da passagem correspondente. A PK sem cobertura precisa ficar identificada como desconhecida, preservando sua existência. (`app/escala/utils.py:1582-1604,2013-2049`, `app/ponto/turnos.py:3027-3054,3220-3235`)

| Cadastro e batidas | Dia e valor pela regra |
|---|---|
| D 23:50–07:50. E00:02/S07:50 de D+1, ambas reclamadas por D. | D recebe 468 min de trabalho bruto e D+1 recebe zero desse turno. L-085. (`app/docs/LEIS.md:119`) |
| D 19:00–07:00, E19:00/S06:55, com E06:54 espúria sem reclamante. | Preservar o par de 715 min brutos em D. Publicar a sobra em D+1, sem fabricar intervalo. L-025, L-031 e L-085. (`app/docs/LEIS.md:76,79-82,119`, `app/docs/CORTES.md:418`) |
| S09:00 de D+1 genuinamente órfã. | D+1, zero de trabalho pareado e marca conservada. L-102/L-103. (`app/docs/LEIS.md:130-131`) |
| Duas ocorrências coincidentes. | Conservar ambas as identidades e o dia que T1 der a cada uma. (`app/ponto/turnos.py:3043-3054`) |
| S na borda inicial de ausência parcial. | Preservar a direção da marca e o dia julgado, sem transformar saída em entrada. (`app/docs/LEIS.md:121`, `app/ponto/turnos.py:2737-2765`) |

**Leitores:** cartório `app/ponto/services/cartorio.py:1388,1629`; razões da sobra `app/escala/utils.py:1028-1059,2234-2235`; vigia `app/ponto/services/vigia_pareador_celula.py:86-111`; apresentação `app/escala/services/leitor_celula.py:314-327`.

**Desde os laudos:** a cópia continua com o destino civil. As provas PK72/83 descritas em x_7/x_9 pertencem às construções anteriores. O teste atual em `app/escala/tests/test_razao_sobra_fonte.py:101-125,142-162` tem outros controles. Permanecem as expectativas antigas das duas famílias de tela em `app/escala/tests/test_sobra_na_borda_nao_vira_intervalo.py:233-246` e `app/ponto/tests/test_parcial_borda_v2_direcao.py:263-278`.

**Conflito:** O121, por significado, nos leitores de ata, cartório e calendário. O vigia precisa acompanhar a mudança da grade. (`app/docs/RELATO.md:970`, `app/ponto/services/cartorio.py:1388`)

**Veredito:** trocar a leitura em construção própria, levando sobras alinhadas, livres, reconciliação e vigia. Recensear o caminho legacy na mesma construção. O teto anterior da ga4 foi consumido. (`app/docs/CORTES.md:933-934`, `app/docs/RELATO.md:68,970`)

---

## 3.2. ORÁCULO — agrupamento por sequência

**Local:** `app/ponto/calculador/nucleo.py:241`, `minutos_do_oraculo`.

**Decisão atual e efeito.** O agrupador próprio escolhe o dia pelo primeiro timestamp, depois soma pares, pausas, envelope e horas. Alimenta diagnóstico e listas administrativas. (`app/ponto/calculador/nucleo.py:163-258`)

**Juiz.** A entrada desse ramo contém somente timestamps. O carregador tem o colaborador e poderia conservar as PKs antes de consultar T1. Para um grupo legado com marcas atribuídas a jornadas diferentes, trocar somente sua chave seria insuficiente. (`app/ponto/management/commands/e6_oraculo.py:155-163`, `app/ponto/turnos.py:3027-3062`)

| Cadastro e batidas | Dia e valor pela regra |
|---|---|
| Dois plantões 23:50–07:50. E/S00:02–07:50 e 00:10–07:50 nas madrugadas seguintes. | D=468, D+1=460, D+2=0 desse trabalho. L-085. (`app/docs/LEIS.md:119`) |
| Jornada 12:38–21:00, terceira marca intermediária às 17:00, com as pontas julgadas pelo marco. | 502 min do par julgado. L-087. (`app/docs/LEIS.md:121`) |
| Jornada D 18:53–07:00, pausa 01:00–02:00. | 667 min de trabalho e 60 de pausa em D. L-085, CLT art. 71 e L-031/L-032. (`app/docs/LEIS.md:79-82,119`) |
| Par fechado seguido de entrada solta. | Manter o trabalho fechado e declarar a abertura. L-088. (`app/docs/LEIS.md:122`) |
| PK desconhecida ou retratada. | Desconhecida declarada; retratada excluída. L-002/L-025. (`app/docs/LEIS.md:60,76`) |

**Leitores:** `app/ponto/management/commands/e6_oraculo.py:155-212`; `app/ponto/management/commands/diff_calculador.py:331-365,448`; `app/escala/services/cadastro_realidade.py:240,592,1390`; `app/ponto/services/teto_na_lista.py:72`; `app/ponto/services/cxr_na_lista.py:99`; `app/ferias/management/commands/listar_ferias_com_batida.py:53`.

**Desde x_4:** o oráculo de `InsumosDoDono` passou a ser propriedade cached e existe um caminho de dados batidos já atribuídos para determinados casos de cadastro. O ramo por sequência continua vivo nos demais usos. (`app/ponto/management/commands/e6_oraculo.py:133-163,197-212`)

**Conflito:** junção jga6 no mesmo arquivo e na catraca. Preservar o ramo de pares julgados em construção.

**Veredito:** esperar **APOSENTA-ORACULO** e migrar os leitores sobreviventes da L-099. A retirada do comando isoladamente deixaria o agrupador vivo. A dependência registrada atualmente é INTERVALO e TOLERANCIA. (`app/docs/BACKLOG.md:2948`, `app/docs/LEIS.md:124,139`)

---

## 3.3. JANELAS — competência fechada

**Local:** `app/ponto/janelas.py:96`, `competencia_fechada`.

**Decisão atual e efeito.** Verifica a competência física e, quando informado, o dia do turno. Sem `data_turno`, a autorização de escrita depende apenas da competência civil. (`app/ponto/janelas.py:87-104`)

**Juiz.** O flip já entrega T1. O escritor de batida dispõe de instante, tipo e colaborador e pode consultar a tentativa pelo próprio T1. Datas administrativas precisam de entrada explícita própria. (`app/ponto/services/flip_batida.py:38-45`, `app/ponto/registro_batida.py:185-210`, `app/ponto/turnos.py:3070-3096`)

| Cadastro e fato | Resposta pela regra |
|---|---|
| Corte 21. Turno 20/11 19:00–21/11 02:00. Novembro fechado. | Recusar ajuste. Jornada de 420 min brutos em 20/11. L-085/L-090. (`app/docs/LEIS.md:119,125`, `app/ponto/tests/test_dia_batida_leitores_c4.py:19-39`) |
| Mesmo turno, dezembro fechado. | Recusar igualmente, pela guarda física. (`app/ponto/tests/test_dia_batida_leitores_c4.py:19-39`) |
| Ambas abertas. | Guarda permite. O dia continua 20/11. Mesmo fundamento. |
| Ajuste sem dia julgado. | Desconhecimento declarado e ajuste sem autorização civil automática. L-001/L-002. (`app/docs/LEIS.md:59-60`) |
| Batida de chão. | Registrar o fato segundo L-030. (`app/docs/LEIS.md:78`) |
| Folga administrativa nas pontas da competência. | Consultar as competências das datas declaradas. L-090. (`app/docs/LEIS.md:125`) |

**Leitores:** `app/ponto/registro_batida.py:202-210`; `app/ponto/services/flip_batida.py:38-45`; `app/chamados/services/materializacao.py:913-931,1683-1693`; `app/escala/management/commands/lavrar_foto_folgas.py:85-98`.

**Desde x_5:** o contrato central persiste. As portas atuais de justificativa e veredito já tratam determinadas recusas de materialização. Ainda existem ajustes que chegam sem dia explícito. (`app/ponto/services/justificativa.py:371-387,701-717`, `app/ponto/services/veredito_celula.py:493-500`, `app/chamados/services/acoes_chamado.py:36-68`)

**Conflito:** O121 e LOTE, por significado, na igualdade entre testemunha e materialização. Sobreposição textual específica em `materializacao.py` [nao verificado].

**Veredito:** reclassificar J→P após separar a guarda de marca da guarda administrativa e tornar obrigatório o dia julgado da primeira. Preservar integralmente a guarda dupla.

---

## 3.4. PROPOSITOR — completude posicional

**Local:** `app/ponto/propositor.py:364`, `dia_posicional_completo`.

**Decisão atual e efeito.** Seleciona marcas pela data civil e consulta os marcos do template vigente. A resposta pode vetar a representação de turno aberto e, consequentemente, uma cobrança. (`app/ponto/propositor.py:341-368`)

**Juiz.** T1 entrega a seleção por PK. `primeiro_furo_posicional` recebe as marcas ordenadas. A substituição isolada do coletor ainda precisa respeitar o novo contrato D7, especialmente o DNA e a jornada observada. (`app/ponto/propositor.py:277-338`, `app/docs/CORTES.md:747,934`)

| Cadastro e batidas | Dia e valor pela regra |
|---|---|
| D−1 18:00–02:00, D 09:00–13:00, quatro pontas presentes. | D−1=480, D=240 min brutos. O dia D possui suas duas pontas. L-085. (`app/docs/LEIS.md:119`) |
| Mesmo cadastro sem S13:00. | D permanece aberto. Nenhum minuto de saída inventado. L-088. (`app/docs/LEIS.md:122`) |
| Tipos gravados invertidos, posição inequívoca. | Preservar os pares julgados pelos marcos. L-087. (`app/docs/LEIS.md:121`) |
| Marca retratada. | Excluir da apuração posicional. L-025. (`app/docs/LEIS.md:76`) |
| Ausência de resposta T1 ou posição ambígua. | Ausência de prova de completude. L-002. (`app/docs/LEIS.md:60`) |

**Leitor direto:** `app/chamados/reconciliador.py:113-115`, com efeitos nas portas de representação e retratação em 119-142 e 562-607.

**Desde x_3/x_6:** os rascunhos prop4/dna1 ainda não aparecem no coletor desta cópia. Houve mudança expressa de ordem, pois D7 passou a ser o último sítio da DIA. (`app/ponto/propositor.py:341-368`, `app/docs/CORTES.md:934`)

**Conflito:** nenhum arquivo direto no x_2, além da catraca compartilhada. Dependência expressa das fatias do motor.

**Veredito:** esperar D7. Construir depois dos 14 lugares do motor, conforme o aval vigente.

---

## 3.5. CARTÓRIO — piso de adesão

**Local:** `app/ponto/services/cartorio.py:1437`, `_julgar_colab_corpo`.

**Decisão atual e efeito.** A primeira batida viva da vida define o piso pela data civil. O supra-juiz usa esse piso para decidir pré-adoção. (`app/ponto/services/cartorio.py:1435-1437,1749`, `app/ponto/supra_juiz.py:344,398-416`)

**Juiz.** T1 pode devolver o histórico inteiro. Deve-se utilizar a resposta da primeira PK apurável em ordem cronológica. O menor dia existente no mapa pode corresponder a outra marca. (`app/ponto/turnos.py:3158-3160,3230-3235`)

| Cadastro e batidas | Dia e valor pela regra |
|---|---|
| Primeira jornada D 23:50–07:50. E00:02/S07:50 de D+1. | Piso D, jornada de 468 min brutos. L-085. (`app/docs/LEIS.md:119`) |
| Primeira marca retratada, primeira viva D+2. | Piso dado por T1 para a primeira viva; D sem fato permanece pré-adoção quando cabível. L-025. (`app/docs/LEIS.md:76`) |
| Primeira PK recebe D+1, uma PK posterior recebe D. | Piso D+1 conforme a primeira ocorrência. Controle existente. (`app/ponto/tests/test_pisos_adesao_f5.py:292-305`) |
| Nenhuma marca viva. | Ramo nunca bateu, sem fabricar piso. (`app/ponto/services/cartorio.py:1438-1515`) |
| Falha do julgamento histórico. | Desconhecimento, distinto de histórico vazio. L-002. (`app/docs/LEIS.md:60`) |

**Leitores:** `app/ponto/supra_juiz.py:344,398-416,535`; lavratura e emissão em `app/ponto/services/cartorio.py:2119-2227`.

**Desde x_6/x_8:** o recuo para a origem é confirmado. O piso continua civil, agora em 1437. O efeito financeiro ou de cobrança do caso de primeira jornada completa continua [nao verificado], pois pré-adoção depende dos demais fatos da célula.

**Conflito:** O121 altera exatamente `_julgar_colab_corpo` nos trechos próximos de 1433-1435, conforme x_2. Conflito de texto e significado.

**Veredito:** trocar a leitura após resolver O121. Incluir a retirada de `adesao.data_de_adesao` se confirmado o saldo de zero chamadores produtivos, pela L-111. (`app/ponto/services/adesao.py:39-45`, `app/docs/LEIS.md:139`)

---

## 3.6. CRÉDITO PARCIAL — dia do atraso

**Local:** `app/ponto/services/credito_parcial.py:77`, `dia_do_periodo`.

**Decisão atual e efeito.** Agrupa o atraso pela entrada civil e abate créditos declarados no mesmo dia. O resultado reduz diretamente o atraso mensal e alimenta a lavratura diária. (`app/ponto/services/credito_parcial.py:73-102`, `app/ponto/services/fechamento.py:1265-1268`)

**Juiz.** O chamador já dispõe de `resultado.dia_da_jornada[id(p)]`. Um período isolado sem mapa não possui identidade suficiente para recuperar inequivocamente suas marcas. (`app/ponto/motor_calculo_v2.py:208-267,318`, `app/ponto/services/fechamento.py:1265-1268`)

| Cadastro e batidas | Dia e valor pela regra |
|---|---|
| D 23:50–07:50, E00:20/S07:50 em D+1; atraso apurado de 30 min; crédito de 30 em D. | D=450 min brutos, atraso líquido zero. L-085/L-093 e CREDITO-NO-PROPRIO-DIA. (`app/docs/LEIS.md:113,119`, `app/docs/TICKETS.md:1108`) |
| Mesmo período, crédito em D+1. | D conserva os 30 min de atraso. Mesmo fundamento. |
| Crédito de 60 para atraso de 30, ambos em D. | Usar 30 min. Excedente sem transferência. (`app/docs/TICKETS.md:1108`) |
| Período sem dia, atraso positivo e crédito potencialmente aplicável. | Dia desconhecido. Quantia financeira sem solução escrita completa, questão 1 abaixo. |
| Período sem atraso. | Zero de alteração pelo abatimento. (`app/docs/LEIS.md:113`) |

**Leitores:** `app/ponto/services/fechamento.py:1265-1268,1454-1466`; `app/ponto/services/dia_pago.py:293-298`.

**Desde x_6:** o chamador permanece com o mapa disponível e continua chamando o agrupador civil. O corte posterior manda o crédito esperar o fechamento. (`app/docs/CORTES.md:937`)

**Conflito:** O121 no arquivo consumidor `fechamento.py`, por significado.

**Veredito:** trocar a leitura depois da fronteira de fechamento e do tratamento de dia desconhecido. Retirar o helper civil quando perder a finalidade.

---

## 3.7. DIA-PAGO — fallback do dia do período

**Local:** `app/ponto/services/dia_pago.py:132`, `_dia_de`.

**Decisão atual e efeito.** Lê o mapa quando disponível, retornando à entrada civil se a identidade estiver ausente. A chave afeta linhas diárias, agrupamento de dobra de feriado e testemunhas do TXT. (`app/ponto/services/dia_pago.py:109-157,198,250,262,276`)

**Juiz.** O mapa chega aos chamadores produtivos encontrados. Falta de identidade nele deve declarar cobertura incompleta. O período isolado não transporta PKs suficientes para outro casamento. (`app/ponto/motor_calculo_v2.py:208-267,318`, `app/ponto/services/fechamento.py:1231,1454-1466`)

| Cadastro e batidas | Dia e valor pela regra |
|---|---|
| 12x36, D 23:50–07:50 e folga D+1. E00:02/S07:50. | 468 min brutos em D. Nenhuma folga trabalhada fabricada em D+1. L-085/L-086. (`app/docs/LEIS.md:119-120`) |
| Véspera de feriado, turno 18:00–22:00 e 03:00–07:00 reconhecido como uma jornada. | 480 min de trabalho na véspera, sem dobra causada pela madrugada civil. L-085/L-086. |
| Mesmo turno, mapa incompleto, mensal já validamente apurado. | Preservar mensal e lavra anterior; declarar falta de cobertura diária. (`app/docs/CORTES.md:934`, `app/docs/LEIS.md:60,115`) |
| FT sem dia indispensável à classificação da própria rubrica mensal. | Questão 1. |
| Ausência real de período, com furo ou ajuste já identificado por dia. | Preservar a lavra do fato conhecido. L-088/L-095. (`app/docs/LEIS.md:115,122`) |

**Leitores:** `app/ponto/services/dia_pago.py:151,198,250,262,276`; `app/ponto/calculador/alimentacao.py:387,390,401,412`; `app/folha/porta_export.py:108,346`; `app/ponto/services/fechamento.py:1231,1454-1491`.

**Desde x_4/x_8:** duas constatações i

[truncado em 20000 de 67711 caracteres]

## 22/12 01:16 · sessao f7ae140f5fb5 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir os itens (3) e (6) do aval antes do construtor | onde: app/ponto/services/fechamento.py:39-54

A cura aritmética está fundamentada. Há dois impedimentos ao cumprimento literal do aval. A competência 11 continua alcançável por recálculo automático e o caso 22 já apresenta uma divergência entre motor e calculador que a alteração exclusiva do teto não resolve. `app/ponto/services/fechamento.py:2256-2264`, `app/ponto/motor_calculo_v2.py:3055-3077`, `app/ponto/calculador/regras.py:224-284`.

A identidade do HEAD está [nao verificado]. A cópia disponibilizada não permite consultar o histórico Git.

## 1. Conferência das premissas

| Premissa | Resultado | Prova |
|---|---|---|
| Sítio da cura | Confere. A função começa na linha 1150. A operação a corrigir está na linha 1337 | `app/ponto/motor_calculo_v2.py:1150,1335-1337` |
| Previsto bruto na duração | Confere | `app/escala/models.py:335-354`, `app/escala/utils.py:2434-2485` |
| Pausa batida retirada do trabalhado | Confere, quando passa pelo gatilho do respectivo motor | `app/ponto/motor_calculo_v2.py:3137-3162,3599-3622` |
| Teto compartilhado | Confere | `app/ponto/calculador/regras.py:115,281` |
| Apenas 8069 muda | Possível pelo isolamento da operação aritmética. Resultado efetivo [nao verificado] | `app/ponto/motor_calculo_v2.py:1335-1355` |
| Impacto de 9 pessoas, 58 dias, 1.470 min | Informado em x₂ D.1 e registrado no BACKLOG. Confirmação independente [nao verificado] | `app/docs/BACKLOG.md:1774` |
| Ordem e autorização do motor | Conferem com o corte mais recente | `app/docs/CORTES.md:951-963` |

### Chamadores e leitores

Os três chamadores internos estão corretos.

- `MotorBase.calcular_mes` — `app/ponto/motor_calculo_v2.py:3077`.
- `MotorTurnoPartido.calcular_mes` — `app/ponto/motor_calculo_v2.py:3548`.
- `MotorComercial.calcular_mes` — `app/ponto/motor_calculo_v2.py:3882`.

Os quatro arquivos do item (3) também conferem.

| Arquivo | Papel |
|---|---|
| `app/ponto/calculador/regras.py:115-176,281` | Empresta o método e constrói sua fronteira |
| `app/ponto/calculador/alimentacao.py:249-341,599-649` | Alimenta `do_dia` |
| `app/ponto/calculador/periodo.py:432-475,821-849` | Alimenta `reler` |
| `app/ponto/services/credito_parcial.py:80-101` | Consome o atraso depois do teto |

**Faltam no item (3)** as seguintes autoridades e leitores que precisam ser conferidos pelo DIFF ou pela prova de integridade.

- Cadastro efetivo e julgamento da pausa — `app/ponto/juiz_batida.py:136-188`, `app/escala/models.py:1313-1359`, `app/ponto/turnos.py:485-530`.
- Composição das fatias e fechamento — `app/ponto/services/fechamento.py:120-130,422-435,1261-1269`.
- Lavratura, espelho, exportação e cartão — `app/ponto/services/dia_pago.py:200-210`, `app/ponto/services/espelho.py:117-118`, `app/folha/export.py:400-417`, `app/relatorios/cartao_pela_celula.py:264-265`.
- Medição do calculador — `app/ponto/management/commands/diff_calculador.py:292-293`.

### Testes [nao verificado]

Os sete módulos nomeados no aval existem.

| Módulo | Referência de teste | [nao verificado]
|---|---|
| `test_l093_trabalhado_real.py` | `app/ponto/tests/test_l093_trabalhado_real.py:92,110` |
| `test_abono_parcial_abate_a_ponta.py` | `app/ponto/tests/test_abono_parcial_abate_a_ponta.py:188,281` |
| `test_fronteira_pontualidade_completa.py` | `app/ponto/tests/test_fronteira_pontualidade_completa.py:68,92` |
| `test_o271_pontualidade_no_comercial.py` | `app/ponto/tests/test_o271_pontualidade_no_comercial.py:65,89` |
| `test_o280_bateria_da_lei.py` | `app/ponto/tests/test_o280_bateria_da_lei.py:4070,6058` |
| `test_pontualidade_em_turno_aberto.py` | `app/ponto/tests/test_pontualidade_em_turno_aberto.py:78,143` |
| `test_s5b_regra_pontualidade.py` | `app/ponto/tests/test_s5b_regra_pontualidade.py:174,185` |

Acrescentar expressamente aos testes do aval: [nao verificado]

- `test_l093_teto_pontualidade.py` — `app/ponto/tests/test_l093_teto_pontualidade.py:90-115`.
- `test_intervalo_pre_assinalado_contrato.py` — `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:617-733`.
- `test_par_relampago_nao_se_julga.py` — `app/ponto/tests/test_par_relampago_nao_se_julga.py:54-96`.
- `test_s5b_porta_unica.py` — `app/ponto/tests/test_s5b_porta_unica.py:49,73,103`.
- `test_intervalo_piso_art71_cadastro.py` — `app/escala/tests/test_intervalo_piso_art71_cadastro.py:105,227`.

Execução dos testes [nao verificado]. [nao verificado]

## 2. Lei viva e divergências da tabela

**DECIDIDO PELA LEI L-032 e L-093: regra (1) correta | contestável.** A obrigação contratual usada pelo teto deve considerar a pausa cadastrada. A pausa efetivamente descontada determina a aplicação desta fatia. `app/docs/LEIS.md:82,113,138`.

A lista de preservação do item (2) é compatível com o corte específico para jornada curta e com a tolerância vigente da intrajornada. `app/docs/CORTES.md:768,942,956`.

Há correções necessárias na leitura do gabarito.

| Caso | Correção do texto |
|---|---|
| 14 | A conta contratual hipotética resulta em 390 min. O comportamento preservado nesta cura é 330 min, considerando o trabalhado atual integral de 330 e previsto 660. Execução [nao verificado]. `app/ponto/motor_calculo_v2.py:3137-3155,1335-1337` |
| 17, 20, 25 | A valoração da pausa por duração sem batida pertence à outra fatia. Preservar as pontas atuais. `app/docs/CORTES.md:955-956`, `app/ponto/motor_calculo_v2.py:2133-2149,3599-3622` |
| 19 | Preservar 480 min. O caso G5 da bateria fixa expressamente esse resultado para 240 min realizados, sem pausa batida. `app/ponto/tests/test_o280_bateria_da_lei.py:6058-6098` |
| 22 | O motor zera as pontas internas pelo O73. O calculador ainda pode julgá-las. Há divergência concreta, detalhada abaixo. `app/ponto/motor_calculo_v2.py:3055-3077`, `app/ponto/calculador/regras.py:224-284` |
| 31 | Preservar os atuais 0 min. A alteração para 11 min alcançaria a tolerância, expressamente excluída. `app/ponto/motor_calculo_v2.py:60-61,2324-2328`, `app/docs/CORTES.md:956` |

**Texto corrigido para o item (1)**

> Vale o gabarito da 8069 dos casos BATIDA. Nos demais casos, preservam-se os números atuais do motor nesta fatia, incluindo as caracterizações antigas cujo defeito pertence a outra obra.

Fundamento em `app/docs/CORTES.md:955-957` e `CLAUDE.md:31,39-44`.

O novo `!` permite a operação aritmética no teto. A decisão sobre cadastro e reconhecimento da pausa continua pertencendo às autoridades existentes. `app/docs/CORTES.md:816,951`.

A cura irmã perde a prioridade indicada anteriormente no BACKLOG pelo corte mais recente das 01:10. `app/docs/BACKLOG.md:2940`, `app/docs/CORTES.md:960`.

## 3. Predicado exato

Convenções nesta seção e na tabela abaixo:

- **M** = `app/ponto/motor_calculo_v2.py`.
- **J** = `app/ponto/juiz_batida.py`.
- **T** = `app/ponto/turnos.py`.
- **E** = `app/escala/models.py`.
- **U** = `app/escala/utils.py`.

`intra_descontada > 0` isoladamente é insuficiente. O campo também recebe descontos pré-assinalados. `M:250-267,3141-3151`.

O predicado conservador para o corte autorizado deve exigir a conjunção destas condições.

| Condição | Origem |
|---|---|
| Previsto conhecido, superior a 240 min | `M:1376-1433`, `app/docs/CORTES.md:768` |
| Dia contratual de trabalho, sem FT e sem feriado | `M:1077-1086,2796-2839`, `U:2395-2434` |
| Cadastro efetivo por duração, sem janela fixa no dia | `E:241-259,1313-1359` |
| Duração cadastrada `D`, com `0 < D < previsto` | `J:136-188` |
| Exatamente um turno fechado reconhecido pelo juiz e um período normal correspondente | `M:2721,2807-2809`, `app/ponto/adaptador_motor.py:61-82` |
| `p.turno_aberto == False`, entrada e saída completas | `M:1233-1271` |
| `p.pausa_pre_assinalada_min is None` | `M:265-267` |
| `p.intervalos_do_motor` contém a pausa reconhecida | `M:2160`, `T:485-530` |
| `p.intra_descontada > 0` e corresponde à soma dessas janelas efetivamente descontadas | `M:3130-3151,3595-3608` |
| `p.saida_da_base_da_he is None` e `p.minutos_base_da_he is None` | `M:1977-1994` |

A última condição preserva a classe de cauda fora da base, cuja inclusão permanece pendente de conferência, conforme x₂ D.2 [nao verificado].

A conta, exclusivamente para o teto, fica:

```text
P_teto = P - D, quando o predicado responde verdadeiro
P_teto = P, nos demais casos

T_real = soma(trabalhado + minutos_fora_janela)
teto   = max(0, P_teto - T_real)
8069   = min(pontas após abatimento da parcial, teto)
```

Preservam-se a ordem das guardas, o abatimento da parcial e o rateio proporcional. `M:1188-1319,1320-1355`, `app/docs/LEIS.md:113`.

### Cadastro, override e duração batida

- Template com duração e horário fixo simultaneamente declarados deriva modo fixo. O predicado responde falso. `E:241-250,928`.
- Override semanal manda nos horários daquele dia. Se declara pausa fixa, ela fica fora desta cura. Override que suprime a pausa de um template fixo também fica fora. `E:290-317,344-354`.
- Há um cuidado adicional. O ramo comum de `intervalo_cadastrado` pode retornar o primeiro par escalar do template quando existe apenas uma pausa no override. Deve-se consumir a pausa efetiva do dia pela autoridade `EscalaColaborador.pausas_do_dia`, usando o ramo `cadastro=True` do juiz. `J:153-188`, `E:1313-1359`.
- O DNA congela marcos e modo livre, mas o escritor atual não congela `intervalo_duracao_min` nesse registro. Duração histórica divergente do template atual permanece [nao verificado]. `app/ponto/management/commands/gerar_celulas.py:89-112`.
- Quando a pausa batida difere da cadastrada, subtrai-se **D** do previsto. A pausa efetivamente gozada já está em `T_real`. `app/docs/LEIS.md:80,82,113`, `M:3141-3151`.

### Os 33 casos

Valores em minutos de 8069, antes e depois da cura estreita. São os valores sintéticos de x₂ submetidos à leitura estática. A execução integrada de cada caso está [nao verificado].

| Caso | Predicado | 8069 antes → depois | Prova |
|---:|:---:|---:|---|
| 1 | Sim | 30 → 10 | `M:1335-1345,3605-3608` |
| 2 | Sim | 20 → 0 | `M:1335-1345,3605-3608` |
| 3 | Não | 0 → 0 | `U:2469-2485` |
| 4 | Sim | 30 → 20 | `M:1335-1345,3605-3615` |
| 5 | Sim | 0 → 0 | `M:1320-1324,3605-3608` |
| 6 | Sim, se ambas reconhecidas no mesmo turno | 30 → 0 | `T:393-440,527-530`, `M:3605-3608` |
| 7 | Não | 0 → 0 | `U:2469-2485` |
| 8 | Sim | 30 → 0 | `M:3137-3162,1335-1345` |
| 9 | Sim | 20 → 20 | `M:1335-1340` |
| 10 | Não | 20 → 20 | `U:2469-2485` |
| 11 | Sim, com a janela autorizada/desativada da hipótese de x₂ | 30 → 0 | `M:1927-1949,3137-3162` |
| 12 | Sim | 0 → 0 | `M:1320-1324,3141-3155` |
| 13 | Sim, no ramo Comercial | 20 → 20 | `M:3602-3608,1335-1340` |
| 14 | Não | 330 → 330, condicionado à geometria | `M:3137-3151,1335-1337` |
| 15 | Não | 30 → 30 | `M:2147,3137-3151` |
| 16 | Não | 0 → 0 | `M:3137-3162` |
| 17 | Não | 30 → 30 | `M:1320-1337,3141-3151` |
| 18 | Não | 20 → 20 | `app/docs/CORTES.md:768` |
| 19 | Não | 480 → 480 | `app/ponto/tests/test_o280_bateria_da_lei.py:6058-6098` |
| 20 | Não | 0 → 0 | `M:3599-3622` |
| 21 | Não | 0 → 0 | `M:1233-1271` |
| 22 | Não | Motor 0 → 0 | `M:3055-3077` |
| 23 | Não | 0 → 0 | `T:482,527-530`, `M:3141-3151` |
| 24 | Não | 15 → 15 | `M:1272-1319` |
| 25 | Não | 0 → 0 | `M:1946-1949,3137-3162` |
| 26 | Não | 0 → 0 | `M:2796-2839` |
| 27 | Não | 0 → 0 | `M:1018-1040` |
| 28 | Não | 0 → 0 | `M:3189` |
| 29 | Não | 0 → 0 | `M:60-61,2324-2328` |
| 30 | Não | 0 → 0 | `M:60-61,2324-2328` |
| 31 | Não | 0 → 0 | `M:60-61,2324-2328` |
| 32 | Não | 0 → 0 | `M:3218-3228` |
| 33 | Não | 0 → 0 | `M:3218-3228` |

No caso 11, se a janela produzir uma cauda registrada separadamente, o predicado conservador responde falso. A condição da autorização de HE deve estar explícita no teste desse caso. `M:1927-1949,1988-1994`. [nao verificado]

### Bloqueio concreto no caso 22

Com os dois períodos verdadeiros do gabarito, 07–08 e 18–19:

- O motor elimina a antecipada do primeiro bloco e o atraso do segundo pelo O73. Resultado esperado de 8069 igual a zero. `M:3055-3077`.
- O calculador entrega ambos os períodos contra os marcos externos 07–19. A primeira saída pode produzir 660 min de antecipada, limitada pelo teto a `720 − 120 = 600 min`. `app/ponto/calculador/alimentacao.py:315-327`, `app/ponto/calculador/regras.py:224-284`, `M:2290-2328,1335-1340`.

Resultado da execução integrada [nao verificado].

Para exigir igualdade literal nos 33 casos, o item (3) precisa autorizar o calculador a consumir também a decisão existente do O73. A alternativa é certificar, nos casos exteriores à BATIDA, a preservação de cada caminho e registrar a divergência anterior. `app/docs/LEIS.md:138`, `app/docs/CORTES.md:956-957`.

## 4. Os 95 dias em dúvida

O dado fornecido permite conferir a aritmética da seleção. A identificação dos fatos de cada período permanece [nao verificado].

| Classe de x₂ D.2 | Dias | Resposta do predicado |
|---|---:|---|
| MARCADA residual | 73 | Falso se ausência de pausa batida descontada. Classificação individual [nao verificado] |
| MULTIPLOS_TURNOS | 15 | Falso se confirmados os múltiplos turnos pelo juiz. [nao verificado] |
| CAUDA_FORA_DA_BASE | 4 | Falso se confirmado o carimbo de cauda. [nao verificado] |
| Realizado curto, sem o cadastro 504 | 3 | Falso se confirmado que nenhuma pausa foi retirada. [nao verificado] |
| **Total** | **95** | **Exclusão individual [nao verificado]** |

As condições correspondem a `M:263-267,1977-1994,2721,3137-3151,3599-3608`.

Os outros quatro dias residuais são os três de previsto até 240 min e o cadastro 504, conforme x₂ D.2 [nao verificado].

O DIFF na sombra precisa conferir a elegibilidade por **pessoa e dia**, inclusive quando uma mesma pessoa tiver dias BATIDA e dias de outra classe. O portão por pessoa sozinho é insuficiente para demonstrar o item (2). `app/docs/CORTES.md:956,958`.

Os 797,02 minutos são a estimativa aritmética fornecida. O valor efetivo da rubrica após crédito parcial, rateio e arredondamento permanece [nao verificado]. `app/ponto/services/fechamento.py:1261-1269`, `M:1342-1345`.

## 5. Transporte do mesmo dado ao calculador

O caminho existente comporta a cura, desde que o motor grave a decisão uma vez e os dois leitores a transportem. `app/ponto/calculador/alimentacao.py:330-341`, `app/ponto/calculador/periodo.py:603-610`.

Proposta de contrato mínimo, usando nomes de campos novos apenas para especificar a interface.

| Campo proposto | Escritor | Leitor |
|---|---|---|
| `_pausa_duracao_teto_min` | `_aplicar_teto_pontualidade`, no período normal elegível | `alimentacao.pontualidade_por_dia` |
| `previsto_teto_min` | Alimentação do `_ContextoPontualidade`, com a decisão do motor | Teto compartilhado |
| `_pausa_duracao_teto_min` em `_PeriodoPontualidade` | Construtor alimentado pelo carimbo original | Teto e selo da fronteira |

Fundamento da interface existente em `M:1150-1355`, `app/ponto/calculador/regras.py:117-176,278-281`.

É suficiente transportar a duração elegível, com `None` para os casos excluídos, e aplicar a subtração uma única vez. A decisão deve sobreviver às chamadas sucessivas do teto. `M:1181-1184,3077,3548,3882`.

Os caminhos são:

- **do_dia** — período do motor → `pontualidade_por_dia` → `rubricas_por_dia` → `regras.do_dia` → `pontualidade_do_dia` → contexto e período mínimo. `app/ponto/calculador/alimentacao.py:249-341,599-649`, `app/ponto/calculador/regras.py:968-972`.
- **reler** — período do motor → `pontualidade_por_dia` → `pontualidade_no_dia` → `pontualidade_do_dia` → contexto e período mínimo. `app/ponto/calculador/periodo.py:472-475,603-610,821-826`.

A alimentação precisa preservar o carimbo quando substitui os valores da primeira tupla pelos totais do dia. `app/ponto/calculador/alimentacao.py:605-607`, `app/ponto/calculador/periodo.py:467-474`.

Preferível carregar o dado no período, pois a composição das fatias já concatena esses objetos. Um campo adicional em `ResultadoMes` exigiria ampliar o contrato de composição. `app/ponto/services/fechamento.py:120-130,422-435`.

O selo AST da fronteira deve conferir todos os campos novos lidos pelo teto. O caso de rateio também deve conferir a soma dos centésimos após o arredondamento individual. `app/ponto/tests/test_fronteira_pontualidade_completa.py:68-95`, `M:1342-1345`, `app/docs/LEIS.md:138`.

Implementação e paridade efetiva [nao verificado].

## 6. A competência 11 pode recalcular sozinha?

**Sim.** Existem caminhos automáticos capazes de alcançar a competência 11.

| Caminho | Prova |
|---|---|
| Cron `processar_cartorio --apply` | `app/config/crons.py:671` |
| O cartório percorre células passadas sem limite de competência | `app/ponto/management/commands/processar_cartorio.py:48-70` |
| Lavra do cartório aciona o recálculo mensal pela porta da célula | `app/ponto/services/cartorio.py:2206-2239`, `app/ponto/portas/celula.py:1837,1567-1577` |
| Cron `consumir_eventos_celula`, a cada minuto | `app/config/crons.py:429` |
| Pedido financeiro de regeneração pendente recalcula a competência do próprio evento | `app/chamados/reconciliador.py:1700-1701,1744-1765` |
| Sinais de batida, ausência e justificativa acordam o julgamento | `app/ponto/signals.py:97-114,167-208` |
| Recálculo por evento chega ao escritor mensal | `app/ponto/services/fechamento.py:2256-2264,2279-2286` |

A ocorrência efetiva de eventos pendentes da competência 11 em produção está [nao verificado].

`gerar_celulas` utiliza por padrão a competência corrente. Para 22/12, o recorte normal informado alcança a competência 12. Os cortes efetivos de todas as empresas estão [nao verificado]. `app/ponto/management/commands/gerar_celulas.py:291-300,337-350`.

### A guarda existente não protege novembro

`GUARDA_COMPETENCIA` contém somente setembro de 2026. A proteção depende também de exportação efetiva. `app/ponto/services/fechamento.py:39-54,1920-1931`.

A L-113 permite o recálculo por evento fora dessa guarda e determina a preservação do TXT anterior. `app/docs/LEIS.md:160-161`.

**Para cumprir literalmente o item (6)**, o aval precisa determinar uma proteção temporária da escrita da competência 11, abrangendo inclusive eventos e pedidos financeiros pendentes, antes do pouso. A proteção deve ser aplicada no escritor existente e comprovada contra `FechamentoMensal` e `DiaPago`. Acrescentar novembro à lista atual depende da condição de exportação, que permanece [nao verificado]. `app/ponto/services/fechamento.py:745-795,855-857,1920-1931`.

A outra redação possível, pela L-113 vigente, é restringir a proibição ao recálculo de frota do pouso, admitindo relavraturas decorrentes de fatos novos. Isso exige aceitar expressamente esse alcance. `app/docs/LEIS.md:147,160-161`.

## Fecho

Os itens (1) e (2) admitem uma cura estreita. Os itens (3) e (6) precisam das correções indicadas para garantir igualdade nos 33 casos e preservar a homologação da competência 11. `app/docs/CORTES.md:955-959`.

O construtor deve aguardar essa resolução. `CLAUDE.md:31-32,224-226`.

Leitura encerrada sem criar, editar ou apagar arquivos.

## 22/12 01:13 · sessao 79582806cc7f · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: reduzir ao grupo (b) pelo LACO e certificar o saldo | onde: app/chamados/services/disputa_emissao.py:819

## 1. Bloqueio novo — dois turnos no mesmo dia julgado

A correção da disputa pode retirar da fábrica um chamado legítimo de turno aberto quando outro turno do mesmo dia julgado fechou na madrugada. A proteção da linha 806 contempla somente `saida_sem_entrada`. (`app/chamados/services/disputa_emissao.py:806-821`)

**Contraexemplo reproduzido em memória**, utilizando os corpos reais do pareador, de `dia_do_fato` e da fábrica, com a alimentação existente dos testes: [nao verificado]

- Escala prevista de 23:50 a 07:50.
- Batidas em 21/11: E 00:02, S 01:00, E 03:00.
- Chamado `turno_aberto_24h` cobrando a terceira batida, com `data_turno=20/11`.

| Resposta | Resultado |
|---|---|
| Primeiro turno | 20/11, fechado, cruzou a virada |
| Segundo turno | 20/11, aberto |
| Fábrica pela regra da origem de x_1 | Regularizável |
| Fábrica nesta junção | `turno_fechado_na_virada`, regularizável=False |

Referências da reprodução: `app/ponto/tests/dia_batida_c1_apoio.py:115`, `app/chamados/tests/e4_apoio.py:14`, `app/ponto/turnos.py:319`, `app/chamados/juizes.py:90`, `app/chamados/services/disputa_emissao.py:819,889,903`.

Existe produtor de produção para esse chamado. O emissor percorre os turnos abertos e grava tanto o dia julgado quanto o instante da entrada. O repasse descarta o chamado quando a fábrica devolve a recusa. (`app/ponto/management/commands/emitir_turno_aberto_retroativo.py:89-105,128,151-156`; `app/chamados/services/disputa_emissao.py:1228-1229`)

A própria casa já protege essa classe de erro no fechamento automático de chamados, preservando a cobrança quando sobra outro turno aberto no mesmo dia. (`app/ponto/services/triagem_batida.py:562-583`)

**Bloqueia pela regressão criada nesta fatia**, conforme `CLAUDE.md:165-170`. Ocorrência efetiva em produção e impacto monetário [nao verificado].

## 2. Destino dos laudos anteriores

| Achado anterior | Destino nesta árvore |
|---|---|
| x_2 — bloqueio do vigia | Resolvido. O vigia novamente procura a órfã na data civil e conserva a testemunha original. `app/ponto/services/vigia_pareador_celula.py:84,111`; `app/ponto/tests/test_vigia_pareador_celula.py:77-85`. |
| x_2 — fila da grade | Permanece. A sobra ainda é publicada na data civil. `app/escala/utils.py:1969-1984`. |
| x_3 — fila da cobertura do DIFF | Permanece. O DIFF pode excluir períodos antes de alcançar a guarda nova. `app/ponto/management/commands/diff_calculador.py:267-299`. |

A grade, o vigia, a lavratura motor, a porta de exportação e o piso de adesão estão fora do diff x_1. As restaurações anteriores da grade e dos arquivos do grupo (b) constam em `app/docs/RELATO.md:11317,11343`.

A comparação byte a byte contra `55ca14235a9fb6ab60ae113814ac0cef6dfa51d7` fica [nao verificado], pois a cópia não possui histórico Git. Os registros das catracas conferem integralmente com os sítios presentes.

## 3. Autoridades do dia

- **Disputa:** lê `t.data_turno` e `t.cross_meianoite`, produzidos pelo juiz de turno. Permanece uma comparação física com a janela civil exclusivamente para `saida_sem_entrada`, compatível com o significado legado desse chamado. (`app/ponto/turnos.py:319-331`; `app/chamados/services/disputa_emissao.py:804-821`)
- **Núcleo por pares:** exige o terceiro elemento e agrupa exclusivamente pelo dia recebido. (`app/ponto/calculador/nucleo.py:112-120`)
- **Núcleo por sequência:** conserva a derivação civil da primeira batida, contabilizada como dívida J. (`app/ponto/calculador/nucleo.py:220`; `app/ponto/tests/test_contract_no_batida_date.py:250`)
- **Motor:** conserva a atribuição por calendário na ausência de resposta e a herança por vão de seis horas. Portanto, o dia entregue ao núcleo ainda pode divergir do julgamento geométrico. (`app/ponto/motor_calculo_v2.py:2727-2753`; `app/docs/JUIZES.md:30-31`)

## 4. Catracas e testes [nao verificado]

Executei os dois censos estáticos existentes, em somente leitura. **Os registros conferem.** [nao verificado]

| Medida | Origem, conforme x_1/x_2 | Junção medida |
|---|---:|---:|
| J | 30 | 27 |
| A1 | 6 | 6 |
| B1 | 44 | 43 |
| Derivações | 47 | 46 |
| Ocorrências de derivação | 99 | 96 |
| Pareadores | 9 | 9 |

O contrato encontrou 165 sítios, distribuídos em J=27, P=83 e E=55, com zero ausentes e zero obsoletos. Identidades, contagens e composição do segundo censo também coincidiram. (`app/ponto/tests/test_contract_no_batida_date.py:386-432`; `app/core/tests/test_medida_turno_do_par.py:134-135,524-548`)

O J=25 projetado em x_2 foi superado pela redução de escopo do grupo (b). A disputa elimina duas ocorrências J e o núcleo elimina uma. (`x_1_diff.patch`; `app/ponto/tests/test_contract_no_batida_date.py:246-250`)

**Nenhum afrouxamento identificado nas asserções do diff.** As fixtures passaram a entregar o dia obrigatório. Os testes que aceitavam pares incompletos agora exigem recusa. As testemunhas de 667 minutos, pausa de 60 minutos e turno aberto permanecem. (`app/ponto/tests/test_calculador_regras.py:171-190`; `app/ponto/tests/test_feriado_um_juiz.py:918,937-939`; `app/ponto/tests/test_e6_oraculo_julga_impar.py:160-214`)

## 5. Escritores, leitores e significados

| Valor | Escritor e leitores |
|---|---|
| `Batida.timestamp` | Instante gravado por `ponto/registro_batida.py:171,223-224`. Localização em `America/Sao_Paulo`, com suporte a fuso. `app/config/settings/base.py:94-96`. |
| `Turno.data_turno`, `entrada`, `saida`, `aberto`, `cross_meianoite` | Produzidos por `_mk`, consumidos pela disputa e pelo mapa por PK. `app/ponto/turnos.py:319-331,3105-3114`. |
| Dia do chamado | A autoridade lê célula, contexto, batida e disputa. Os emissores atuais gravam o dia julgado. `app/chamados/juizes.py:90-138`; `app/ponto/services/triagem_batida.py:742-754`. |
| `resultado.dia_da_jornada` | Motor publica o mapa por identidade do período. O fechamento mescla os mapas das fatias. `app/ponto/motor_calculo_v2.py:2809,3076`; `app/ponto/services/fechamento.py:425-435`. |
| Pares efetivos e dia | Alimentação transporta o mapa para os segmentos integrais e da base da HE. O núcleo consome as tuplas. `app/ponto/calculador/alimentacao.py:89-102,154,173-183`; `app/ponto/calculador/nucleo.py:115-134`. |
| `sem_dia_da_jornada` | Escrito por `segmentos_do_motor`, lido pela guarda das rubricas e pelos contadores do DIFF. `app/ponto/calculador/alimentacao.py:95-98,449-450`; `app/ponto/management/commands/diff_calculador.py:357-358`. |

A incompatibilidade residual de significado continua na lavratura com atribuição civil, suas duas testemunhas de exportação, a adesão do cartório e o crédito parcial. (`app/ponto/services/dia_pago.py:132`; `app/folha/porta_export.py:108,346`; `app/ponto/services/cartorio.py:1437`; `app/ponto/services/credito_parcial.py:73`)

## 6. Destino da recusa por cobertura incompleta

| Chamador | Efeito |
|---|---|
| Fechamento | Registra colaborador, competência e motivo, incrementa `recusas_oraculo` e preserva mensal e lavratura motor pelo savepoint. A versão anterior do oráculo pode permanecer gravada. `app/ponto/services/fechamento.py:1499-1555`. |
| `diff_calculador` | A recusa escapa do comando, pois a chamada das rubricas está depois do `try` da alimentação. `app/ponto/management/commands/diff_calculador.py:344-350,448-460`. |
| `e6_oraculo` | Usa o ramo por sequência. A guarda nova das rubricas fica fora desse caminho. `app/ponto/management/commands/e6_oraculo.py:163`. |
| `periodo.py` | O ensaio por período passa dia explícito e contabiliza os períodos sem resposta antes do cálculo. `app/ponto/calculador/periodo.py:352,615-619`. |

**Fila 2:** o DIFF ainda pode comparar uma parcela do universo e declarar delta zero. A exclusão é contabilizada por `periodos_motor_sem_dia` e `minutos_trabalhados_motor_sem_dia`, inclusive em testemunha existente. (`app/ponto/management/commands/diff_calculador.py:273-299,586`; `app/ponto/tests/test_instrumentos_dia_do_turno.py:149-167`)

## 7. Junção, mutantes e dinheiro

A junção é aditiva nas catracas. Nenhuma interação funcional nova entre os dois grupos foi identificada. O bloqueio acima pertence à mudança da disputa. (`app/chamados/services/disputa_emissao.py:819`; `app/ponto/calculador/alimentacao.py:449`; `app/ponto/calculador/nucleo.py:115-120`)

Os quatro mutantes morrem pelas razões esperadas, segundo o placar fornecido:

| Mutante | Falhas | Motivo |
|---|---:|---|
| Disputa | 3 | Dia de cobrança incorreto. `app/chamados/tests/test_cross_meianoite_nucleo.py:59,87,101`. |
| Núcleo civil | 2 | Minutos e classificação de turno ímpar no dia errado. `app/ponto/tests/test_e6_oraculo_julga_impar.py:151,207`. |
| Núcleo sem dia | 2 | Aceitação indevida de entrada incompleta. `app/ponto/tests/test_e6_oraculo_julga_impar.py:172,182`. |
| Alimentação | 1 | Aceitação de cobertura parcial. `app/ponto/tests/test_e6_oraculo_julga_impar.py:188`. |

Fonte do placar: `x_4_placar.txt:3-6`. O mutante da disputa ainda passaria no contraexemplo adicional apresentado na seção 1, pois recupera a decisão da origem.

A guarda da alimentação protege contra uma lavratura incompleta do oráculo. Por exemplo, dois períodos de 240 minutos no mesmo dia, um deles sem dia atribuído, poderiam produzir rubricas parciais e substituir os valores daquele dia. (`app/ponto/calculador/alimentacao.py:95-98`; `app/ponto/services/dia_pago.py:341-360,394-395`)

O motor atribui o dia antes de inserir cada período nas listas de trabalho e FT. Produtor efetivo de período sem mapa [nao verificado]. (`app/ponto/motor_calculo_v2.py:2809,2841-2843,3076`)

Movimento financeiro efetivo, alteração de competência exportada e registros de produção afetados [nao verificado].

**Destino final:** pelo teto de voltas, cabe retirar o saldo bloqueado do grupo (a) e certificar o grupo (b), conforme `CLAUDE.md:231-233` e `app/docs/CORTES.md:928`. A volta inteira da junção estava rodando no momento do anexo. Seu resultado permanece [nao verificado]. (`x_5_volta.txt:1`)

## 22/12 01:12 · sessao a60dc5e69fd1 · - · - · origem=Ronald (tmux)

## Pontualidade — 6 sítios confirmados

Os seis registros correspondem a uma única função produtiva, `MotorBase._julgar_pontualidade`. A troca constitui uma fatia de J−6 e B1−6 ocorrências. As referências antigas de x4 avançaram 65 linhas. O diff histórico do corpo da função permanece [nao verificado]. `app/ponto/motor_calculo_v2.py:2330-2551`, `app/ponto/tests/test_contract_no_batida_date.py:305-306`, `app/core/tests/test_medida_turno_do_par.py:223,281`.

| Sítio atual (antigo) | Decisão e efeito | Veredito |
|---|---|---|
| `motor_calculo_v2.py:2371` (2306) | Escolhe os marcos DNA pelo dia de `e`, entrada eventualmente recortada pela janela HE. Pode obter horário ou cadastro do vizinho. | Ler marcos do dia da entrada crua, julgado por T1. |
| `:2411` (2346) | Constrói entrada prevista pela data de `e`, determinando distância, gate T8 e atraso. | Ancorar hora no dia julgado. |
| `:2436` (2371) | Entrega dia civil de `e` ao alinhamento que identifica retorno da pausa. Pode cobrar retorno como cabeça da jornada. | Entregar dia julgado ao mesmo alinhamento. |
| `:2516` (2451) | Se turno cruza e a entrada crua precede `hf`, escolhe a véspera como início previsto. | Ler dia julgado, independentemente da hora. |
| `:2518` (2453) | Outra alternativa do mesmo predicado, escolhendo início civil. | Ler dia julgado. |
| `:2528` (2463) | Para turno previsto sem virada, escolhe dia civil da entrada crua para ancorar saída. | Ler dia julgado. |

Nos três últimos sítios, preservar a geometria da saída prevista, que avança um dia quando a autoridade `turno_cruza_meia_noite` responde verdadeiro, inclusive quando início e fim coincidem. A escolha do dia de início nos três ramos é dívida J. `app/ponto/motor_calculo_v2.py:2490-2531`, `app/escala/servico_jornada.py:104-111`.

### Juiz e leitores

O mensal já entrega `dia_jornada` a `calcular_periodo`, mas os chamadores comercial e 12x36 não o transportam até `_julgar_pontualidade`. O mapa interno existente é por instante de marcas gravadas `E`. A autoridade por PK é `dia_das_batidas`. A ausência de resposta exige desconhecimento declarado, sem data civil inventada nem trava do TXT. `app/ponto/motor_calculo_v2.py:988-999,2721-2722,2807-2809,3671,3925-3936`, `app/ponto/turnos.py:3027-3054`, `app/docs/CORTES.md:934`.

Os seis locais escrevem indiretamente atraso, antecipada, alertas e acusação CADASTRO × REALIDADE. O73 e L-093 ainda podem retirar pontas internas, zerar e ratear valores. Consumidores conferidos `motor_calculo_v2.py:2315-2328,2535-2551,3022-3077,374`, `app/ponto/services/fechamento.py:1265-1269`, `app/ponto/services/dia_pago.py:291-298`, `app/ponto/services/espelho.py:117`, `app/folha/export.py:400-416`.

Há precedente de ancoragem correta já implementado em `app/ponto/calculador/alimentacao.py:285-325` e `app/ponto/calculador/regras.py:251-262`.

### Matriz pela regra

D é o dia de início julgado.

| Sítio | Cadastro e batidas | Dia, valor esperado e controle |
|---|---|---|
| 2371 | 12x36 CLT D 23:50–11:50, pausa04–05, E(D+1)00:20 S04 E05 S11:50, DNA D+1 distinto | D; previsto660, trabalho630, pausa60, atraso30, HE0, intra0, noturno251,43. Observar consulta do DNA de D. |
| 2411 | 12x36 19–07, pausa23–00. E(D+1)00:30 S07; alternativa E02:30 S07 | D. Trabalho390/270, atraso270/390 pelo teto, antecipada0, CxR0. Controle sem intervalo declarado 21–03, E00:30 S03, T150/A0. |
| 2436 | D21–07 partido, pausa00–03, E21 S00 E03 S07 | D, T420, A/SA0; ida às 00 e volta às 03 são pontas internas. Com entrada21:30, T390/A30. |
| 2516 | D−1 com turno já encerrado, cadastro noturno 18:59–07, E(D)05:52 S18 | Nova jornada de D, marco previsto da saída D+1 07. Trabalho bruto728; pausa, FT e rubricas definitivas [nao verificado]. Controle legítimo E(D+1)00:20 S07:50 em turno D23:50–07:50 continua D. |
| 2518 | 12x36 19–07, E18:51 S07:04 E07:32 S07:43, quando continuidade da cauda confirmada pelo juiz | A cauda pertence a D e o marco de saída é D+1 07. Com janela HE, autorização e demais condições, o valor segue L-097. Controle contra puxar automaticamente nova jornada após plantão fechado, caso col627 do anexo x3. Julgamento contemporâneo dessa geometria [nao verificado]. |
| 2528 | Comercial 08–17, pausa12–13, E08 S12 E13 S(D+1)00:10 | D, trabalho910 se HE autorizada/desligada, A/SA0. Marco da saída D17. Teto pode esconder erro bruto, portanto verificar a âncora diretamente. |

Fundamentos `app/docs/LEIS.md:71,75,79-82,85-86,113,117-122,155,693-694`, CLT art.58 §1 documentado em `motor_calculo_v2.py:48-69`. Os casos I27 estão escritos em `app/ponto/tests/test_o280_bateria_da_lei.py:4244-4347`; caso da cauda em `:5133-5185`; caso col616 em `app/ponto/turnos.py:258-284`. Execução atual [nao verificado].

### Cruzamento com as curas

Para todos os seis, a cura x7 compartilha os chamadores `MotorComercial.calcular_periodo` e `Motor12x36ComEscala.calcular_periodo` via super. Não compartilha o trecho de causa. A pausa modifica trabalhado e noturno antes da pontualidade, a qual lê pontas e marcos. `motor_calculo_v2.py:2114-2128,3126-3169,3593-3626,3671,3925-3936`.

A cura x8 consome as pontas que os seis produzem, após O73, junto do trabalho real. É dependência de significado da 8069, com sítio aritmético separado. `motor_calculo_v2.py:1335-1345,2535-2551,3022-3077,3548,3882`, `app/ponto/calculador/regras.py:274-285`.

Ordem proposta vinculada aos cortes: descanso primeiro, teto depois, DIA pelo portão, retirada do default, retirada da herança, função de pontualidade. `app/docs/BACKLOG.md:2940,1774`, `app/docs/CORTES.md:934,942`. Preservar os dois REDs nominais de descanso do anexo x7, RED de BATIDA por duração com T470/P480/A10/I20 do anexo x8 e I27a–g antes/depois. Impacto contemporâneo [nao verificado].

### Obras em voo

- DIA jga6: interseção textual nos registros de catraca e semântica na alimentação do calculador que lê o mapa por identidade. `app/ponto/tests/test_contract_no_batida_date.py:305-306`, `app/core/tests/test_medida_turno_do_par.py:281`, `app/ponto/calculador/alimentacao.py:285-325`.
- O121: dependência de significado da apuração e dos eventos de recálculo que produzem as novas pontas. `app/ponto/services/fechamento.py:991,1265-1269,2207,2228,2334,2357`. Hunches em voo efetivos [nao verificado].
- SELOS e LOTE: conflito concreto com estes seis lugares [nao verificado].

### Medição

Todos os pontos recebem `entrada`, `saida`, `periodo`, `e`. Nos três primeiros `e` é efetiva; nos dois ramos noturnos finais foi redefinida como entrada crua em `:2512`. Comparar o dia da expressão inteira de `:2516`, incluindo a subtração de um dia. Os ramos `:2516`, `:2518` e `:2528` são mutuamente exclusivos. `motor_calculo_v2.py:2330-2531`.

Sonda observacional pode contar passagens, pessoas, períodos, dias afetados e minutos expostos. Diferença monetária exige executar as funções reais com a leitura candidata, pois L-084, O73 e L-093 podem ocultar ou redistribuir o efeito. Não somar exposições de seis linhas como incidências independentes. Identidade PK perdida ou instante ambíguo exige contagem de erro. `motor_calculo_v2.py:2315-2328,2535-2551,3022-3077`, `app/ponto/turnos.py:3043-3054`.

Perguntas de lei novas nas seis ocorrências **0**. A questão distinta sobre FT no dia misto do teto segue registrada, com zero dias mistos em 950 dias carimbados na medida anterior. `app/docs/BACKLOG.md:2945`.

Nenhum arquivo escrito ou modificado. Banco, logs e execução de testes [nao verificado]. [nao verificado]

## 22/12 01:12 · sessao 1ea16a86ab24 · - · - · origem=Ronald (tmux)

**Motor, lugares 13 e 14.** Ambos continuam inscritos como J em `app/ponto/tests/test_contract_no_batida_date.py:307-310`. A segunda ocorrência de `entrada_local.date()`, em `motor_calculo_v2.py:2736`, está classificada P, assim como `_prev_fim.date()` em `:2737`.

### Lugar 13 — fallback de `calcular_mes`, :2728

- Hoje determina o dia da jornada quando a entrada falta no mapa. Atribui por data civil. Alimenta corte da competência, FT, apuração do período, faltas, DSR, pontualidade e mapa final. `app/ponto/motor_calculo_v2.py:2728,2778-2810,2935-2969,3076-3077`.
- O mapa nasce antes da montagem dos períodos e guarda somente batidas gravadas E, por instante. A ata pode reconhecer outros papéis, conforme L-087. `app/ponto/motor_calculo_v2.py:988-999,2664-2674`, `app/docs/LEIS.md:121`.
- O juiz público fornece todas as PKs vivas do recorte, inclusive marcas sem turno reclamante, às quais ele próprio atribui o dia físico. Usa histórico, papéis da ata e segmentos por dono. `app/ponto/turnos.py:1905,1923-1961,3027-3054,3105-3114,3187,3220-3232`. Isso distingue os dois casos col277, sem turno reclamante no dado antigo, de uma efetiva ausência de resposta em `dia_das_batidas`, ainda [nao verificado].
- Período sintético ou marca cuja identidade se perdeu exige declaração de desconhecimento, preservação da integridade da apuração e lista nominal, conforme o corte. `app/docs/CORTES.md:934`, `app/docs/LEIS.md:124`.

| Cadastro e batidas | Resultado pela regra |
|---|---|
| D 23:50–03:50, E00:02/S03:50 em D+1, inclusive E de papel gravada S | D, 228 min trabalhados, atraso 12, HE/intra zero. Noturno conforme regime. L-085/087/093, `LEIS.md:113,119,121`, corte `CORTES.md:764`. |
| Diurno D 08–17, pausa 12–13, quatro marcas com papéis reconhecidos | D, trabalhado480, HE/atraso/antecipada/intra zero. L-031/032/087, `LEIS.md:80,82,121`. |
| Col999 10 e 11/11, se confirmada jornada diurna independente pela ata | 10 e 11/11 respectivamente. Spans líquidos físicos aproximados 483 e 480 min pelas marcas truncadas, medida anterior 479 e 467 min. Valor final dependente de segundos, DNA e janela [nao verificado]. L-085, `LEIS.md:119`, anexo x_3. |
| Col1105, 17/12 17:50E, 18/12 02S 02:35E 02:59S, se confirmada jornada única | D=17/12, 514 min físicos, gozo35 e suprimido25 se devido60. Demais rubricas [nao verificado]. `LEIS.md:80,119`, anexo x_3. |
| Col277, marca suplementar sem turno reclamante | Dia da marca respondido pelo próprio juiz. Zero trabalhado sem par fechado. `turnos.py:3030-3032`, `LEIS.md:122`, anexo x_3. |

**Veredito:** trocar a leitura, transportar PK e dia julgados pela entrada comum. Construção isolada, depois do portão MOTOR. Os 15 casos de dias divergentes exigem gabarito pela regra, inclusive os quatro controles col354/999. `CORTES.md:934`.

### Lugar 14 — herança de `calcular_mes`, :2756

- Hoje herda `_prev_dj` quando o intervalo está entre zero e seis horas, inclusive. O entorno atual exige correspondência por ambas as pontas para a cobertura do Partido e concordância dos dois juízos para reconhecer a virada de vínculo. Há exclusão do período anterior aberto. `motor_calculo_v2.py:2694-2704,2730-2772`.
- O fechamento alimenta os dois juízos com donos e marcas da borda, oferece os papéis da ata ao ato e mescla os mapas de cada fatia. `app/ponto/services/fechamento.py:349-383,406-417,439-444`.
- Continua confirmado o defeito estrutural descrito em x_3. O dia pode ser substituído depois da resposta do juiz. O juiz ainda tem a guarda de véspera que recusa quando existe turno anterior aberto ou encerrado na data civil anterior e os ramos de identificação de pausa descritos no laudo. `turnos.py:1283-1290,1472-1499`. O ramo efetivamente percorrido em cada caso raspado permanece [nao verificado].

| Cadastro e batidas | Resultado pela regra |
|---|---|
| Cinco jornadas novas x_3 B.1, col922 26/10, 28/10, 16/12, col627 18/12 e col220 20/12, confirmada a independência das jornadas | Dia de cada começo, respectivamente spans medidos 970, 964, 990, 653 e 913 min. Total anterior 4.490 min. Rubricas definitivas [nao verificado]. L-085, `LEIS.md:119`. |
| Plantão CLT 12x36 D19–07, com pausa 04:30–05:30, E19 S04:30 E05:30 S07 | D, T660, pausa60, 0025=445,71; pela CCT de vigilantes que afasta hora reduzida, 390 min noturnos. `LEIS.md:80,82,85-86,119`. |
| Plantão CLT 12x36 D19–07, pausa 00–01, E19 S00 E01 S07 | D, T660, pausa60, 0025=411,43, sem nova jornada em D+1. `LEIS.md:80,82,85,119`. |
| Troca efetiva de vínculo, E22 S02, E06 S11 | D=240, D+1=300, alerta de descanso de 4h. CLT art. 66, L-132, `LEIS.md:155`. |
| Mesmo cadastro sem troca, hipótese específica do feriado regulada por RAMO2-LEI-A | D=540 min, conforme corte literal `CORTES.md:740`. |
| E22 aberta em D, nova E03 S11 em D+1 reconhecida pela autoridade | D aberto com pergunta, D+1=480 min. L-088, `LEIS.md:122`. |
| Plantão previsto termina no dia seguinte, que é feriado | O plantão continua no dia inicial. L-085/086, `LEIS.md:119-120`. |

A borda exata de seis horas já tem destino escrito. `app/docs/PROMPTS.md:3497`, `app/docs/TICKETS.md:1206`. A medida histórica foi de zero vãos exatamente iguais a seis horas em 44.935 pares. A colisão eventual do caso particular do feriado de `CORTES.md:740` com jornada inequivocamente nova dentro de seis horas exige conferir a classe e a decisão do corte mais recente, incluindo o separador por classe escrito em `PROMPTS.md:2852` e confirmado em `CORTES.md:767`.

**Veredito:** esperar o juiz corrigido e certificado. Retirar a atribuição por distância em construção própria. Os oito retornos positivos do x_3, somando 1.760 min na medida anterior, integram o RED da autoridade antes dessa retirada. `CORTES.md:934`.

### Leitores e conflitos dos dois sítios

- `app/ponto/services/espelho.py:54-119,367` agrupa apuração por jornada; `app/ponto/services/dia_pago.py:198-210,250-276` apropria rubricas; `app/ponto/calculador/alimentacao.py:89-97,264,560` alimenta o calculador com esse mapa.
- O121, significado em `app/ponto/services/fechamento.py:2207-2228,2242-2263,2334-2357`, recalcula competências alcançadas pelo fato. O arquivo do motor está ausente da relação em voo do x_2.
- LOTE e O121, significado em `app/chamados/services/materializacao.py:1503,1684-1685,1794,1808-1809`, produzem marcas usadas pelo julgamento. Sobreposição específica de hunks [nao verificado].
- DIA jga6, texto na catraca `app/ponto/tests/test_contract_no_batida_date.py:307-310` e significado na alimentação do calculador. A coincidência efetiva de hunks está [nao verificado].
- SELOS, dependência da fila e instrumentos. Sobreposição de código do motor pela lista x_2 inexistente.

### Relação com as curas da competência 12

| Sítio | Descanso após meia-noite | Pausa por duração |
|---|---|---|
| `:2728` | Dia atribuído alimenta `calcular_periodo` em `:2807-2809`, que chega a `_pausa_pre_assinalada:2114-2128`. Mapa por papel incompleto pode impedir reconhecimento da jornada. | Alimenta a jornada que será agrupada em `:3076-3077`, consumida pelo teto `:1334-1345`. |
| `:2756` | É o dissenso direto entre o dia herdado no dinheiro e os turnos consultados na guarda `:2114-2128`. Ocorre nos dois RED nominados col174/474 do anexo x_7. | A atribuição muda os grupos de períodos aos quais o teto aplica previsto, trabalho e pontas. `:1150,1334-1345,3076-3077,3548,3882`. |

Curas independentes, em sequência descanso → teto → motor 14, observada a precedência da entrada única e dos casos MOTOR estabelecida pelo corte. Se o descanso exigir corrigir a geometria do juiz, essa correção precisa anteceder a guarda do descanso e conservar os controles de jornadas efetivamente separadas. `CORTES.md:934,942`.

RED de descanso, D19–07 com pausa batida 00–01, T660 e N411,43. RED do teto, jornada comercial por duração60, E08:30 S12 E12:40 S17, P480/T470/atraso10/intra20. O segundo preserva os valores de trabalho e noturno corrigidos pelo primeiro. `LEIS.md:80,82,85,113`. Execução [nao verificado].

### Sonda

A porta real mensal admite `somente_leitura=True, lavrar_dias_pagos=False, calcular_devido=True, propagar_falha=True`, com universo de `universo_da_competencia`. `app/ponto/services/fechamento.py:505-565,648-676,746-754`.

`autoridade_do_periodo` e `somar_periodos(resultado, dentro=(dia,dia))` entregam a apuração diária real pelo mapa de jornada. `app/ponto/services/espelho.py:54-119,1031,1080-1081`. É necessário distinguir essa medida dos créditos, faltas e classificação FT do mensal, em `fechamento.py:1231-1269`.

Uma sonda sobre a cópia atual pode medir divergências de atribuição e minutos expostos, porém os deltas financeiros atribuíveis a cada construção exigem execução posterior da respectiva versão isolada. O script pode comparar as mesmas funções reais e universos em versões sucessivas, sem reproduzir a regra. `dia_pago.lavrar` escreve e não deve ser chamada nesta sonda. `app/ponto/services/dia_pago.py:396-398`.

As 31 ocorrências indecidíveis do anexo x_3 são pendências de fato documentadas, com cadastro e ata ausentes. As regras candidatas L-085, L-087, L-088, L-099, L-115 e L-132 respondem às classes após a conferência factual. `app/docs/LEIS.md:119,121-124,155,158`. Contagem contemporânea e resultado da sonda [nao verificado].

## 22/12 01:11 · sessao b56e5022abf7 · - · - · origem=Ronald (tmux)

**6 lugares confirmados**, todos com chamadores na apuração produtiva. Quatro construções pelo agrupamento de função, após a entrada única do juiz e as duas fatias isoladas de `calcular_mes`. `app/ponto/tests/test_contract_no_batida_date.py:299-304`, `app/docs/CORTES.md:934`.

| Lugar atual | Linha do laudo | Veredito |
|---|---:|---|
| `_periodos_pelo_marco`, M:631 | 626 | Selecionar atas pelo dia julgado das PKs |
| `_periodos_pelo_marco`, M:739 | 734 | Retirar substituição civil de períodos |
| `_periodos_pelo_marco`, M:740 | 735 | Retirar substituição civil de intervalos |
| `_dia_do_turno_do_par`, M:1055 | 1054 | Consumir resposta julgada, inclusive na janela |
| `_previsto_do_dia`, M:1400 | 1399 | Receber dia da jornada explicitamente |
| `_intervalo_descontado_no_dia`, M:1486 | 1485 | Receber dia da jornada explicitamente |

M = `app/ponto/motor_calculo_v2.py`. A comparação comportamental exata com os commits anteriores permanece [nao verificado].

**Achados adicionais**

- O mapa atual guarda somente batidas de tipo gravado E, por timestamp, enquanto o juiz canônico responde por PK, inclusive marcas sem turno reclamante. `M:988-999`, `app/ponto/turnos.py:3027-3054,3105-3114`.
- A REV1 já fornece `dia_jornada` para o feriado mensal. A janela e o cálculo avulso ainda dependem de M:1055. `M:1720-1738,3175,3630`.
- M:1400 e M:1486 recebem instantes efetivos após a aplicação da janela, além de datas já julgadas. A transmissão deve preservar a identidade do período original. `M:3144,3214,3219,3354,3611,3649-3650`.
- A cura do teto chama diretamente M:1400 e compartilha sua aritmética com o calculador. `M:1319,1335-1345`, `app/ponto/calculador/regras.py:115,129-136`.
- A cura do descanso consome a geometria e os intervalos produzidos pelos outros lugares. `M:2114-2128,3126-3169,3593-3626`. As duas curas ficam separadas da troca do dia, conforme a restrição do corte. `app/docs/CORTES.md:934,942`.

Os REDs, casos pela regra, leitores, detalhes das interferências e informações para instrumentação da sonda foram encaminhados ao agente principal. Contagens financeiras por lugar e execução dinâmica permanecem [nao verificado]. Nenhum arquivo alterado.

## 22/12 01:11 · sessao 678a56378d62 · - · - · origem=Ronald (tmux)

Conferidos os três lugares:

| Lugar | Veredito |
|---|---|
| `app/escala/utils.py:1969` | Trocar leitura pelo dia julgado por PK, incluindo sobras alinhadas em `:1904`, reconciliação em `:2127` e vigia. |
| `app/ponto/propositor.py:364` | Esperar a conclusão das fatias do motor. D7 é expressamente o último sítio, com contrato novo, conforme `app/docs/CORTES.md:934`. |
| `app/ponto/services/cartorio.py:1437` | Trocar leitura pela primeira PK do mapa histórico. Esperar a resolução do conflito textual com O121. |

Achados adjacentes:

- `app/ponto/services/adesao.py:39-45` responde pela data civil. Referências textuais exclusivamente em testes. Cabe retirada pela L-111, após confirmação de leitores dinâmicos.
- `app/escala/utils.py:843` mantém destino civil no builder legacy, registrado como E em `app/ponto/tests/test_contract_no_batida_date.py:233`. A flag ainda permite sua utilização (`app/escala/utils.py:2249-2255`). Estado da flag em produção [nao verificado].
- `app/ponto/services/vigia_pareador_celula.py:84-89,111` ainda procura a órfã na linha civil. Deve acompanhar a cura da grade.
- `app/escala/utils.py:1664,1685-1719` usa indexação civil para selecionar a abertura intermitente. O corte autoriza primeira marca livre com protesto sem âncora (`app/docs/CORTES.md:747`). A equivalência da montagem com o mapa por PK permanece [nao verificado].

O laudo x9 não corresponde integralmente à cópia. As provas PK72/83 mencionadas nele não estão nas linhas indicadas de `app/escala/tests/test_razao_sobra_fonte.py:101-162`. Permanecem as expectativas antigas de localização em `app/escala/tests/test_sobra_na_borda_nao_vira_intervalo.py:233-246` e `app/ponto/tests/test_parcial_borda_v2_direcao.py:263-278`.

Sonda, referências dos leitores e especificações dos REDs encaminhadas ao agente principal. Nenhum arquivo alterado. Nenhuma execução de sonda ou teste. Houve truncamento de uma saída de leitura, exigindo recuperação de trechos não apresentados, e uma janela inicial de 133 linhas. [nao verificado]

## 22/12 01:10 · sessao 3f3b21834a53 · - · - · origem=Ronald (tmux)

Cinco lugares confirmados, com as mesmas expressões civis dos anexos.

| Lugar | Veredito |
|---|---|
| `credito_parcial.py:77` | Trocar pela leitura do mapa, após fechamento e contrato de ausência de dia. |
| `dia_pago.py:132` | Trocar fallback, preservando mensal já apurado e declarando cobertura diária incompleta. |
| `fechamento.py:253` | Trocar pertencimento à fatia, preservando a geometria física de `:255`, expressamente P no registro. |
| `fechamento.py:1031` | Descobrir dias órfãos pelo mapa do juiz. |
| `fechamento.py:1077` | Apropriar somente períodos pertencentes ao alvo órfão, usando o mapa do resultado dessa passada. |

O mapa do motor agora está em `app/ponto/motor_calculo_v2.py:318,3076`. O fechamento adquiriu contexto por período de FT e dois julgamentos de borda para troca de vínculo. São mudanças relevantes nos contratos antigos de `app/ponto/services/fechamento.py:350-446,1224-1242`.

O corte vigente impede que dia desconhecido derrube mensal ou retenha TXT (`app/docs/CORTES.md:934`). A quantia financeira quando falta o próprio insumo de dia para classificar FT, usar crédito ou decidir inclusão de período órfão permanece sem resposta escrita identificada. A contagem sai da sonda.

O121 compartilha `fechamento.py`, com conflito de significado pela guarda e pelo ciclo mensal, conforme x_2. Sobreposição textual direta nos cinco lugares [nao verificado].

As âncoras, leitores, casos discriminantes e contratos para instrumentação de leitura foram enviados ao agente principal. Nenhum arquivo alterado. Sonda e testes não executados. [nao verificado]

## 22/12 01:10 · sessao 5a9723507900 · - · - · origem=Ronald (tmux)

Três sítios confirmados na cópia.

| Sítio | Veredito |
|---|---|
| `app/ponto/janelas.py:96` | Reclassificar J→P após tornar explícitos os modos de guarda de marca e de data administrativa, conservando a competência física e a da jornada. |
| `app/ponto/services/fechamento.py:1946` (aware) | Reclassificar J→P após restringir a normalização ao propósito civil e explicitar os dias julgados na porta de eventos. |
| `app/ponto/services/fechamento.py:1946` (naive) | Mesma reclassificação, com contrato próprio para data administrativa sem fuso. |

Os eventos produtivos de batida já transportam dias julgados em `app/ponto/registro_batida.py:267-277,435-447`. A seleção genérica permanece em `app/ponto/services/fechamento.py:2243`. REGEN e a coalescência de efeitos mensais são novidades relativamente ao desenho anterior (`app/ponto/services/fechamento.py:2258-2261,2280-2284`).

A guarda dupla está selada em `app/ponto/tests/test_dia_batida_leitores_c4.py:19-39`. Referências normativas são L-030, L-085, L-090 e L-110 (`app/docs/LEIS.md:78,119,125,138`) e o corte vigente `app/docs/CORTES.md:934`, que também determina PROPOSITOR como último sítio da obra.

Conflitos, leitores atuais, casos e sugestões para a sonda foram encaminhados ao agente principal. Impacto produtivo e registro histórico de tentativas administrativas [nao verificado]. Nenhum arquivo alterado.

## 22/12 00:48 · sessao 3b55f9205e82 · O121 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar o recorte, RED e mutantes da t8 | onde: app/ponto/services/fechamento.py:2007

[**r.md completo**](</tmp/tmp.Uc0GtaaoCu/r.md>), com a tabela D17, o comando do recorte e os 18 mutantes M59–M76 em diffs isolados.

## Entrega

- A composição existente conserva a passagem da O44 em competência trancada sem TXT. A F6 anterior permanece aplicável. `app/ponto/services/fechamento.py:2007`, `app/chamados/services/materializacao.py:921`.
- Migradas as portas de aprovação avulsa de justificativa e materialização de saída retroativa, incluindo oferta, escrita, célula e mensal. `app/ponto/views.py:1678`, `app/ponto/views.py:3375`, `app/ponto/services/justificativa.py:344`.
- Corrigidos os dublês da D19, a leitura em lote das folgas e a fixture C13. `app/ponto/tests/test_resolver_f1a_grade.py:171`, `app/chamados/tests/test_e4_backfill_porta_c3.py:561`, `app/escala/folgas.py:118`, `app/ponto/tests/test_revisar_par_relampago.py:40`.

O recorte local sem banco passou **188 testes**. O RED da validação em competência trancada sem TXT foi observado antes da cura. `app/ponto/tests/test_resolver_f1a.py:348`.

Suite ORM, certificação RED-CERTO e Opus [nao verificado]. [nao verificado]

## D17 — comparação com a base 7051de2c0

| Porta | Trancada sem TXT, base → t8 | Trancada com TXT, base → t8 | TXT sem tranca, base → t8 |
|---|---|---|---|
| Validação/materialização | Toque permitido → permitido, preservada F6 | K6/F6 nos ramos guardados → recusa humana com motivo | K6/F6 nos ramos guardados → ato avulso autorizado. `app/chamados/services/materializacao.py:921` |
| Declaração de folga | Declara e relavra → permitido | Foto escrita, célula protegida → recusa | Foto escrita, célula protegida → relavra avulsa. `app/ponto/services/declarar_dia.py:109` |
| Calendário de folga | Escolha e relavra → permitido | Foto escrita, célula protegida → recusa | Foto escrita, célula protegida → relavra. `app/escala/folgas.py:143` |
| Feriado vira trabalho | Edição permitida → permitida | K9 recusa → recusa com motivo | K9 recusa → edição e relavra. `app/ponto/portas/celula.py:767` |
| Cartório | Toque permitido → permitido | Guardas K6/K9 → recusa humana | Guardas K6/K9 → relavra humana. `app/ponto/services/cartorio.py:1107` |
| Regeneração | Permitida → permitida | K9 conserva → recusa humana | K9 conserva → relavra avulsa. `app/ponto/portas/celula.py:283` |
| Evento mensal | Evento L113 → evento legado | L113 fora da guarda → recusa da autorização nova | L113 fora da guarda → relavra e retrato no atomic. `app/ponto/services/fechamento.py:2257` |

Os selos O44 permaneceram sem edição. A execução integrada deles está [nao verificado].

## D19 e D21

O trace do backfill revelou primeiro a importação de `NAO_FECHADOS` no módulo dublado e, depois, o `TypeError` pelo argumento `ato_humano` ausente no lambda. Ambos corrigidos na fixture. `app/chamados/tests/test_e4_backfill_porta_c3.py:561`, `app/chamados/tests/test_e4_backfill_porta_c3.py:638`.

A catraca de folga passou na execução estrutural local. `app/ponto/tests/test_catraca_folga_lancada_um_juiz.py:177`.

A restauração C13 ganhou o superusuário ativo e a asserção do nascimento da pauta DP. Os quatro testes ORM de x_9 após essa correção estão [nao verificado]. `app/ponto/tests/test_revisar_par_relampago.py:40`, `app/ponto/tests/test_revisar_par_relampago.py:299`.

## Mutantes

| Mutante | Regra retirada ou adulterada |
|---|---|
| M59 | Voltar a trancar sem TXT |
| M60 | Dispensar F6 sem TXT |
| M61 | Retirar a recusa da tranca com TXT |
| M62 | Apagar a recusa F6 anterior |
| M63 | Retirar o leitor de folgas da pessoa |
| M64 | Consultar folgas por opção de calendário |
| M65 | Apagar o veto da oferta de aprovação |
| M66 | Retirar a autorização do POST de aprovação |
| M67 | Oferecer saída retroativa mesmo com veto |
| M68 | Retirar a autorização do POST de saída |
| M69 | Pular a relavra das decisões DP |
| M70 | Pular a relavra da célula |
| M71 | Pular o recálculo mensal |
| M72 | Retirar a trava de Empresa anterior à do colaborador |
| M73 | Recolocar F6 na abertura autorizada pelo TXT |
| M74 | Retirar a proteção do holerite |
| M75 | Retirar GUARDA_COMPETENCIA |
| M76 | Confundir F6 anterior com veto prévio à validação |

Os diffs e as respectivas mordidas constam integralmente no [r.md](</tmp/tmp.Uc0GtaaoCu/r.md:107>).

M59–M62, M69–M71 e M73–M76 produziram falhas de asserção nos ensaios locais em memória. M63–M68 e M72 aguardam execução pelo Code [nao verificado].

M46–M58 conservam os sítios de aplicação. A execução deles e a correspondência exata dos diffs M1–M45 estão [nao verificado], pois os diffs numerados M1–M45 não vieram no brief.

## Portas pendentes

- Central, inclusive aceite avulso de folga. `app/chamados/services/acoes_disputa.py:19`.
- Correção do vínculo. `app/colaboradores/services/vinculo.py:358`.
- Cobrança humana. `app/chamados/services/cobrar_dia.py:41`.

LEI-AKITA: origem=app/ponto/services/fechamento.py:2007, testemunha=app/folha/export.py:709, RED=app/ponto/tests/test_resolver_f1a.py:348, quem-mais-le=app/escala/folgas.py:143 e app/ponto/portas/celula.py:283, juizes novos=0, padrao=Single Writer Principle

Nenhum commit, operação de banco ou deploy executado. [nao verificado]

## 22/12 00:44 · sessao c1ed1a881ad8 · TETO-PAUSA-POR-DURACAO · leitura · origem=Code

RESUMO: achado | proximo: conferir bases equivalentes na sonda e decidir o ! da BATIDA | onde: app/ponto/motor_calculo_v2.py:1334

A comp. 12 tem **9 pessoas, 58 dias e 1.469,94 minutos de excesso aritmético na 8069**, na geometria informada pelos anexos. A confirmação do valor final de folha exige conferir a pausa efetivamente descontada, os minutos fora da janela e os créditos parciais. Fonte: `x_1_teto_classes.md:20`, `x_2_dias.txt:178-334`, `app/ponto/services/fechamento.py:1264-1269`.

O sítio do teto foi confirmado na cópia. A correspondência do hash com a main de produção, a execução dos testes e a execução da sonda estão [nao verificado]. [nao verificado]

# A. TABELA COMPLETA DE CASOS

## Convenções

Para reduzir a extensão das referências nesta tabela:

- **M** = `app/ponto/motor_calculo_v2.py`
- **L** = `app/docs/LEIS.md`
- **C** = `app/docs/CORTES.md`
- **T** = `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py`
- **B** = `app/ponto/tests/test_o280_bateria_da_lei.py`

A pausa tem duas dimensões independentes no cadastro:

- **Fixa ou duração** determina se existem horários declarados para o intervalo. `app/escala/models.py:241-259,335-354`.
- **Marca indenizável S/N** determina a intenção de indenizar a pausa não batida, sujeita à declaração com trilha. `L:79-80`, `C:828`, `T:60`.

A coluna MARCADA do anexo precisa ser conferida nessas duas dimensões. O próprio teste vivo contém escala por duração com marca indenizável verdadeira. `T:251-275`. [nao verificado]

## Regra da conta

Para dia previsto, com jornada bruta \(B\), pausa contratual devida \(D\), pausa efetivamente gozada \(G\), trabalho \(T_r\) e pontualidade apurada nas pontas \(R\):

- Previsto contratual = \(B-D\).
- Trabalhado = tempo efetivo do turno menos a pausa reconhecida e descontada.
- 8069 = \(\min(R,\max(0,B-D-T_r))\), considerando também a presença fora da janela prevista pela L-093.
- 0243 = suprimido integral quando \(D-G>10\), observadas as condições específicas do regime.
- HE respeita a jornada contratual, a autorização, o intervalo indenizado e a tolerância aplicável.

Fundamento: CLT arts. 58, 71 e 74, `L:79-82,113,117`, `M:1330-1345,2019-2057`, `C:938`.

Os horários abaixo são casos sintéticos de certificação, salvo aqueles expressamente identificados como medidos. A coluna main representa leitura estática e asserções dos testes existentes. A execução dos casos novos está [nao verificado]. Nos exemplos com compensação nas pontas, considera-se janela de HE autorizada ou desativada. [nao verificado]

### A.1. Pausa batida em jornada contínua

Todos os valores estão em minutos. A sequência numérica é **previsto / trabalhado / pausa / 8069 / HE / 0025 / 0243**.

| n | Cadastro | Batidas | Regra | Quanto o dia vale, com a conta | Main da cópia | Veredito e teste vivo | [nao verificado]
|---:|---|---|---|---|---|---|
| 1 | Comercial 08–17, CLT, duração 60, pré N | 08:30 E, 12 S, 12:40 E, 17 S | Art. 71 §4, L:80,82,113 | **480/470/40/10/0/0/20**. P=540−60; T=510−40; 8069=min(30,480−470); 0243=60−40 | 540/470/40/30/0/0/20. M:1334-1345,3599-3622 | **Muda −20 na 8069.** Teste análogo de intra: `app/ponto/tests/test_intervalo_universal.py:79`. Sem teste integrado exato |
| 2 | Comercial 08–17, CLT, duração 60, pré N | 07:40 E, 12 S, 13 E, 16:40 S | L:82,113,117 | **480/480/60/0/0/0/0**. T=540−60; min(20,0)=0 | 540/480/60/20/0/0/0. M:1334-1345 | **Muda −20.** `test_intervalo_universal.py:43` protege o gozo. Sem teste exato do teto | [nao verificado]
| 3 | Mesmo horário do caso 2, fixa 12–13, pré N | Mesmas batidas | L:82,113 | **480/480/60/0/0/0/0** | Igual. `app/escala/utils.py:2469-2485` | **NÃO PODE MUDAR.** T:292,524 |
| 4 | Comercial 08–17, CLT, duração 60, pré N | 08:30 E, 12 S, 12:50 E, 17 S | L:80,113 e C:938 | **480/460/50/20/0/0/0**. T=510−50; déficit=20; suprimido=10, tolerado | 540/460/50/30/0/0/0. M:1334,3612 | **Muda −10 na 8069.** T:517 protege 0243=0. Sem teste exato do teto | [nao verificado]
| 5 | Comercial 08–17, CLT, duração 60, pré N | 08 E, 12 S, 13:30 E, 17 S | L:80,82,113 | **480/450/90/0/0/0/0**. T=540−90; R=0 | 540/450/90/0/0/0/0. M:1334-1339 | **NÃO PODE MUDAR o dinheiro do dia.** Sem teste exato | [nao verificado]
| 6 | Comercial 08–17, CLT, duração 60, pré N | 08:30 E, 11 S, 11:30 E, 14 S, 14:30 E, 17:30 S | L:82,113 | **480/480/60/0/0/0/0**. T=540−30−30; min(30,0)=0 | 540/480/60/30/0/0/0, se ambas reconhecidas. M:1334 | **Muda −30.** `app/ponto/tests/test_r1_pausa_de_autoridade_mista.py:116` protege o trabalho entre as pausas. Sem teste exato |
| 7 | Comercial 08–19, duas fixas 12–13 e 16–16:15, pré N | E/S nos seis marcos | L:82,113 | **585/585/75/0/0/0/0**. 660−60−15 | Igual. `app/escala/utils.py:2469-2485` | **NÃO PODE MUDAR.** B:2039 |
| 8 | 12x36 diurno 07–19, CLT, duração 60, pré N | 07:30 E, 11:30 S, 12:30 E, 19:30 S | Art. 59-A, L:82,113 | **660/660/60/0/0/0/0**. 720−60; min(30,0)=0 | 720/660/60/30/0/0/0. M:3137-3162,1334 | **Muda −30.** T:292 protege a pausa fixa. Sem teste exato da duração | [nao verificado]
| 9 | 12x36 dia 07–19, duração 60, pré N | 07:20 E, 12 S, 13 E, 19 S | L:82,113 | **660/640/60/20/0/0/0**. T=700−60; min(20,20)=20 | 720/640/60/20/0/0/0 | **NÃO PODE MUDAR a cobrança legítima.** `app/ponto/tests/test_l093_teto_pontualidade.py:115` protege caso análogo fixo |
| 10 | 12x36 noturno 19–07, fixa 01–02, CLT, pré N | 19:20 E, 01 S, 02 E, 07 S | Arts. 59-A e 73, L:85,113,119 | **660/640/60/20/0/411,43/0**. Noturno=(420−60)×60/52,5 | Igual. M:1090-1126 | **NÃO PODE MUDAR.** `test_l093_teto_pontualidade.py:115` |
| 11 | 12x36 noturno 19–07, duração 60, CCT PR000251/2026, pré N, sem prorrogação cadastrada | 19:30 E, 23:30 S, 00:30 E, 07:30 S | CCT cl.38-d, L:86,113,119 | **660/660/60/0/0/360/0**. Noturno=420−60 | 720/660/60/30/0/360/0, se o pareador reconhece a pausa na mesma jornada. M:1334-1345,1090-1126 | **Muda −30.** `app/ponto/tests/test_cl38d_hora_reduzida_12x36.py:55` protege o fator. Interação com cura irmã em E |
| 12 | 12x36 07–19, duração 60, CLT, pré N | 07 E, 11 S, 11:49 E, 19 S | Art.71 §4, L:80 | **660/671/49/0/0/0/11**. 720−49; suprimido=11 | 720/671/49/0/0/0/11. M:3141-3162 | **NÃO PODE MUDAR a 0243.** T:517 protege fronteira de 10. Sem teste exato de 11 | [nao verificado]
| 13 | 6x1 07–13, duração 15, CLT, pré N | 07:20 E, 10 S, 10:15 E, 13 S | Art.71 §1, L:82,113 | **345/325/15/20/0/0/0**. 360−15; 340−15 | 360/325/15/20/0/0/0. M:3599-3622 | **NÃO PODE MUDAR a cobrança legítima.** Sem teste exato | [nao verificado]
| 14 | 12x36 07–19, fixa 12–13, CLT, turno interrompido, pré N | 09:30 E, 12 S, 13 E, 15 S | L:82,113 | **660/270/60/330/0/0/0**. T=330−60; min(150+240,390)=390, sujeito à régua de pontas; 8069 exata [nao verificado] | T=330, desconto intra=0 pelo gatilho de duração. M:3141-3155 | Defeito vizinho de valoração. Fora da BATIDA com pausa já retirada. B:2087 (`expectedFailure`) |

No caso 14, o valor de referência da pontualidade pelas pontas externas, se ambas forem julgadas integralmente, é 390 minutos. A geometria e o valor efetivamente emitido pelas pontas precisam ser confirmados. `L:113,118`, `M:2330-2535`.

### A.2. Pausa sem batida, jornada curta e partes abertas

| n | Cadastro | Batidas | Regra | Quanto o dia vale | Main da cópia | Veredito e teste vivo | [nao verificado]
|---:|---|---|---|---|---|---|
| 15 | 12x36 07–19, fixa 11–12, CLT, pré S | 07:30 E, 19 S | Art.74 §2, L:79,82,113 | **660/630/60/30/0/0/0**. 690−60; déficit=30 | Igual | **NÃO PODE MUDAR.** T:632-641 |
| 16 | 12x36 07–19, fixa 11–12, indenização declarada, pré N, supressão integral comprovada | 07 E, 19 S | Art.71 §4, L:79-82 | **660/720/0/0/0/0/60**. Presença integral; suprimido=60; limite HE=660+60 | Igual. M:2019-2057,3141-3162 | **NÃO PODE MUDAR.** T:321,466 |
| 17 | 12x36 07–19, duração 60, pré S, marca indenizável sem trilha | 07:30 E, 19 S | L:79,82,113, C:828 | **660/630/60/30/0/0/0**. 690−60 | 720/690/0/30/0/0/60 | Defeito conhecido de duração não batida. **8069 permanece 30 nesta cura.** T:251-275,617-631 |
| 18 | 6x1 sábado 07–11, duração padrão 60, pré N | 07 E, 10:40 S | Art.71, L:113, C:764 | **240/220/0/20/0/0/0**. Piso da jornada curta=0 | Igual | **NÃO PODE MUDAR.** `app/escala/models.py:6-19`; B:6058, caso análogo |
| 19 | 12x36 07–19, duração 60, interrompido, pré N | 07 E, 11 S | L:82,113,138, C:764 | **660/240/0/420/0/0/0** pela obrigação contratual e teto líquido. T integral=240 | 720/240/0/480/0/0/0 | Fora da BATIDA. Tensão com caracterização antiga do teto. B:6058-6098, T:380-401 |
| 20 | 6x1 07–13, duração 15, CLT, supressão comprovada, pré N | 07 E, 13 S | Art.71 §§1 e 4, L:80,82; `app/docs/BACKLOG.md:1761` | **345/360/0/0/0/0/15**. Suprimido de 15 | 360/360/0/0/0/0/0. M:3610 | Defeito O270. Fora do teto BATIDA. T:543 |
| 21 | 12x36 07–19, duração 60, pré N | 07 E, 11 S, 12 E, sem saída final | L:88,113, C:825 | **660/240/0/0/0/0/0** para a parte fechada. Pontualidade aguarda encerramento | Guarda zera 8069; crédito do trecho fechado. M:1233-1271,2841-2876 | **NÃO PODE MUDAR.** `app/ponto/tests/test_pontualidade_em_turno_aberto.py:78,143` |
| 22 | 12x36 07–19, duração 60, pré N, duas jornadas verdadeiras | 07 E, 08 S, 18 E, 19 S | L:82,113,118 | **660/120/0/0/0/0/0**. 60+60, vão=600 entre turnos; pontas externas cumpridas | 720/120/0/0/0/0/0, pela O73 em geometria confirmada. M:3023-3077 | **NÃO PODE MUDAR.** B:3796 e `app/ponto/tests/test_pausa_deslocada.py:46` |
| 23 | 12x36 07–19, duração 60, pré N, pausa interna de 2 min | 07 E, 12 S, 12:02 E, 19 S | Art.71, L:80,82 | **660/720/0/0/0/0/60**, pela valoração vigente da pausa abaixo do piso | 720/720/0/0/0/0/60 | **NÃO PODE MUDAR por esta cura.** `app/ponto/turnos.py:485-547`; `app/ponto/tests/test_bug100_intra_da_autoridade.py:87` |
| 24 | 12x36 07–19, fixa 11–12, pré S, parcial aprovada 07–07:15 | 07:30 E, 19 S | Lei 605/49 art.6, L:113 | **660/630/60/15/0/0/0**. Pontualidade 30−15 | Igual. M:1272-1311 | **NÃO PODE MUDAR.** T:687-733 |
| 25 | 12x36 19–07, duração 60, pré S, sem batida de pausa, cauda até 08 | 19 E, 08 S | L:82,85,117; C:825,828 | Com desconto primeiro na base e no trecho diurno, **660/720/60/0/0/480/0**, assumindo CLT, pré-assinalação e base encerrada às 07 | Previsto=720, trabalhado=780, intra=60, HE=0, noturno=480. T:456; M:1090-1126 | **NÃO PODE MUDAR o teto deste dia, que já é zero.** Valoração da duração sem batida é outra fatia |

### A.3. Folga, feriado e tolerâncias

| n | Cadastro | Batidas | Regra | Quanto o dia vale | Main da cópia | Veredito e teste vivo | [nao verificado]
|---:|---|---|---|---|---|---|
| 26 | 6x1/comercial 08–17, fixa 12–13, CLT, folga comum trabalhada | 08 E, 12 S, 13 E, 17 S | L:113,118,120 | **0/480/60/0/0/0/0**, mais 480 de FT | Igual. M:373-386,2818-2839 | **NÃO PODE MUDAR.** B:4624 |
| 27 | Comercial 08–17, fixa 12–13, CLT, feriado sujeito à dobra | 08 E, 12 S, 13 E, 17 S | Súmula 146, L:119-120 e M:1018-1040 | **0/480/60/0/480/0/0**, supondo dia fora da escala | Igual | **NÃO PODE MUDAR.** `app/ponto/tests/test_feriado_sumula146.py:74,81`; B:6285 |
| 28 | 12x36 07–19, fixa 12–13, CLT, feriado previsto | 07 E, 12 S, 13 E, 19 S | Art.59-A, L:119-120 | **660/660/60/0/0/0/0** | Igual | **NÃO PODE MUDAR.** T:588 |
| 29 | Comercial 08–17, fixa 12–13, CLT, pré N | 08:05 E, 12 S, 13 E, 16:55 S | Art.58 §1, tolerância legal 5/10; L:113 | **480/470/60/0/0/0/0** | Igual. M:2324-2328 | **NÃO PODE MUDAR.** B:5689,5770 |
| 30 | Comercial 08–17, fixa 12–13, CCT PR000251/2026, pré N | 08:10 E, 12 S, 13 E, 16:50 S | CCT cl.37, L:692 | **480/460/60/0/0/0/0**. Tolerância 10 por marca e 20 por dia | Igual. M:60-61,2324-2328 | **NÃO PODE MUDAR.** B:5689,5770 |
| 31 | Comercial 08–17, fixa 12–13, CLT, pré N | 08:06 E, 12 S, 13 E, 16:55 S | Art.58 §1 | **480/469/60/11/0/0/0**. 6+5=11 | 480/469/60/0/0/0/0. M:60-61,2324-2328 | Divergência conhecida de tolerância por regime. Fora desta cura. `app/docs/BACKLOG.md:1857` |
| 32 | 12x36 07–19, fixa 12–13, CLT, pré N, HE autorizada | 07 E, 12 S, 13 E, 19:10 S | Art.58 §1, L:117 | **660/670/60/0/0/0/0**. Excedente de 10 tolerado | Igual. M:3218-3228 | **NÃO PODE MUDAR.** B:3906 |
| 33 | Mesmo cadastro do caso 32 | 07 E, 12 S, 13 E, 19:11 S | Art.58 §1, Súmula 366, L:117 | **660/671/60/0/11/0/0**. Excedeu 10, conta integral | Igual. M:3218-3228 | **NÃO PODE MUDAR.** B:3906 |

A tolerância de pontualidade, a tolerância diária de HE e a tolerância sobre intervalo suprimido são grandezas distintas. A main mantém 10/20 na conformidade, 10 na HE diária e 10 no suprimido. `M:47-69`. A confirmação de 21/12 trata especificamente da última. `C:938`.

### A.4. Cadastros impossíveis ou excepcionais

| Cadastro/caso | Resposta pela regra e pelo cadastro | Teste vivo | [nao verificado]
|---|---|---|
| Comercial novo cruzando a meia-noite | Cadastro recusado. A geometria deve receber base compatível. `app/escala/models.py:364-378`, L:126 | Legado caracterizado em T:47-66,575 |
| Ciclo 12x36 novo com base Comercial | Cadastro recusado. `app/escala/models.py:364-378` | T:47-66 caracteriza legado |
| Modo duração com horários fixos de intervalo simultaneamente declarados | O modo derivado passa a fixo. `app/escala/models.py:241-250` | `app/escala/tests/test_intervalo_piso_art71_cadastro.py:105` |
| Duas pausas fixas sobrepostas | Cadastro inválido pela geometria das pausas. `app/escala/models.py:730-756` | `test_intervalo_piso_art71_cadastro.py:439` |
| Pausa de 30 em jornada superior a 6h com ajuste CCT cl.35 | A L-031 admite o ajuste. A validação vigente impõe o piso de 60, configurando problema cadastral separado. L:80; `app/escala/models.py:6-19,598-607` | `test_intervalo_piso_art71_cadastro.py:45`; cobertura do ajuste CCT sem teste exato |
| SDF com pausa batida ou não batida | 0243=0 pela parcela fixa. A identificação cadastral necessária à regra ainda consta sem leitor. L:81 | Sem teste | [nao verificado]

### A.5. Propriedades obrigatórias

| Propriedade | Critério de aceite |
|---|---|
| Partes somam o total | Atraso + antecipada precisam somar exatamente o teto rateado. Cada pausa é retirada uma vez. L:113,154; M:1340-1345 |
| Idempotência | Segunda chamada deve produzir os mesmos minutos e alertas. O teto atual arredonda cada ponta separadamente, exigindo caso específico para resíduos de centésimo. M:1342-1354; T:687-733 |
| Previsto independente do realizado | Os casos com cadastro idêntico mantêm a mesma obrigação contratual. O reconhecimento da pausa determina a aplicabilidade da cura. L:82,113,138 |
| Mesmo número para todos os leitores | Motor, oráculo, lavratura, fechamento, espelho, cartão e TXT devem concordar após a cura. L:60,115,124 |

# B. SÍTIO ÚNICO DA CURA

**`app/ponto/motor_calculo_v2.py:1334-1345`, `_aplicar_teto_pontualidade`.**

A mudança é fazer o teto consumir a obrigação contratual líquida quando o cadastro é por duração e a autoridade já reconheceu e retirou a pausa batida do trabalhado.

A cadeia causal é verificável:

1. O modo duração deliberadamente deixa de emitir os marcos de intervalo. `app/escala/models.py:335-354`.
2. O juiz do previsto subtrai as janelas fixas e deixa o span bruto nos demais casos. `app/escala/utils.py:2395-2485`.
3. O motor efetivamente desconta a intrajornada batida e registra `intra_descontada`. `M:3137-3162,3599-3622`.
4. O teto compara esse trabalhado com o previsto que recebeu. `M:1330-1345`.

Portanto, o defeito nasce na incompatibilidade entre as bases entregues ao teto. Para a BATIDA reconhecida, o pareador já realizou o julgamento necessário. `app/ponto/turnos.py:485-530`.

A autoridade de cadastro existente é `intervalo_cadastrado`, em `app/ponto/juiz_batida.py:136-188`. A prova do desconto está em `PeriodoCalculo.intra_descontada` e no carimbo de pré-assinalação. `M:250-267`.

Há uma ressalva estrutural importante. **Trocar globalmente `minutos_previstos_do_dia` pelo líquido alcança também HE, piso da intrajornada, faltas, abonos e indicadores.** `M:1376-1468,2059-2085`. Além disso, o leitor do intervalo já descontado atualmente conhece apenas o primeiro par fixo. `app/escala/utils.py:2362-2393`.

O ajuste aritmético pode ter um único sítio. Seus insumos precisam atravessar a fronteira do calculador. A certificação global do previsto permanece [nao verificado] se a obra se limitar à 8069.

# C. QUEM MAIS LÊ

## Leitores localizados

| Leitor | Efeito da cura estrita |
|---|---|
| `app/ponto/motor_calculo_v2.py:3077,3548,3882` | Os três caminhos do motor passam pelo mesmo teto |
| `app/ponto/calculador/regras.py:115,281,968-972` | O calculador importa e chama o teto. Recebe o novo número |
| `app/ponto/calculador/alimentacao.py:249-325,607-625` | Precisa transportar os insumos da pausa reconhecida |
| `app/ponto/calculador/periodo.py:821-849` | Releitura e distribuição das pontas precisam concordar |
| `app/ponto/services/credito_parcial.py:80-101` | Pode consumir menos crédito parcial quando diminuir o atraso |
| `app/ponto/services/fechamento.py:1264-1269` | Altera o fechamento após recomposição |
| `app/ponto/services/dia_pago.py:200-210,292-298,1023-1024` | Altera a lavratura diária das pontas |
| `app/folha/export.py:400-416,461-466` | Altera a 8069 com composição e arredondamento vigentes |
| `app/ponto/services/espelho.py:117-118,479,854` | Altera totais e linhas do espelho |
| `app/templates/ponto/espelho.html:53-54,310-324` | Altera minutos e, quando zerados, alertas apresentados |
| `app/relatorios/cartao_pela_celula.py:96-97,175-176,264-267` | Altera cartão e conferência com TXT |
| `app/relatorios/pdf_espelho.py:468-469,547-560` | Altera a apresentação das pontas |
| `app/colaboradores/services/calendario.py:775,806-807` | Pode diminuir ou eliminar o badge diário de atraso |
| `app/relatorios/views.py:559-606` | Altera extrato |
| `app/ponto/services/autorizacao_he_periodo.py:49-50,174-175` | Recebe os valores corrigidos nas comparações |
| `app/inteligencia/management/commands/calcular_scores.py:20-27` | Pode melhorar o indicador de pontualidade |
| `app/ponto/services/esmeril_espelho.py:215-222` | Pode retirar ocorrência que deixa de satisfazer o limiar da assinatura |
| `app/api/views.py:1636-1657` | Pode alterar inconsistência visual. O resumo dessa porta não contém 8069 |
| `app/colaboradores/services/ficha.py:201-213` | Trabalhadas, extras e turnos independem das pontas |
| `app/ponto/management/commands/diff_calculador.py:292-293` | Mede a divergência ou a redução entre autoridades |

O censo completo de leitores indiretos e o impacto numérico de cada apresentação permanecem [nao verificado].

## Selos e catracas

| Selo | Consequência esperada |
|---|---|
| `app/ponto/tests/test_fronteira_pontualidade_completa.py:69-78` | Acusa imediatamente campo novo lido pelo teto e ausente na fronteira do calculador. Sua queda indica integração incompleta |
| T:617-641,647-733 | Caracteriza duração sem batida, fixa, aberto, parcial, previsto zero/None e idempotência. Deve permanecer verde no escopo BATIDA | [nao verificado]
| T:657 | Caracteriza dois períodos com previsto bruto de 720 e 30 de atraso. Pode cair se a cura passar a abranger o vão contratual. Exige confirmação dessa classe |
| `app/ponto/tests/test_l093_teto_pontualidade.py:90-115` | Protege teto, trabalhado intacto e atraso legítimo de 20. Pode permanecer verde com o defeito atual porque utiliza o previsto devolvido pelo juiz |
| `app/ponto/tests/test_l093_trabalhado_real.py:73-110` | Protege presença fora da janela, rateio e compartilhamento da função |
| B:5663,6058-6098 | Caracteriza previstos brutos e cobrança de turno curto. Uma alteração global do previsto alcançaria esses casos |
| `app/relatorios/tests/test_cartao_pela_celula.py:211,221,234` | Protege a composição da 8069 |
| `app/folha/tests/test_porta_do_export.py:425` | Protege linha × badge |
| `app/folha/porta_export.py:691-698,713-737,779-780` | Protege divergências de cartão, TXT e badge após recálculo |
| `app/core/tests/test_medida_leitor_do_dia.py:63` e `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:214` | Protegem a lavratura

[truncado em 20000 de 42078 caracteres]

## 22/12 00:44 · sessao ae23993944da · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: RED dos dois dias provados e conferencia dos quatro dias restantes da comp 12 | onde: app/ponto/motor_calculo_v2.py:2114-2128

## A. Tabela de casos

A referência é a regra aplicada ao cadastro e às batidas, conforme L-110. Os números da main estão em coluna própria. A identificação do commit da cópia e a execução dos testes estão [nao verificado]. [nao verificado]

### Convenções da tabela

- **P** = previsto líquido. O previsto vem do cadastro do dia, conforme L-020 e L-024. `app/docs/LEIS.md:71,75`
- **T** = trabalhado, **G** = pausa gozada ou descontada, **A** = 8069, **H** = HE, **N** = 0025, **I** = 0243. Todos em minutos.
- **F** = pausa com horário fixo. **D** = pausa por duração. **Pre=S** significa `intervalo_indenizavel=False`. **Pre=N** significa `intervalo_indenizavel=True`. `app/docs/LEIS.md:79-82`
- **NV** = [nao verificado].
- **M** = `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py`.
- **O280** = `app/ponto/tests/test_o280_bateria_da_lei.py`.

### A.1. Dias dos anexos

As horas apresentadas nos anexos estão truncadas ao minuto. Os resultados exatos dependem dos segundos, dos marcos efetivos e da régua aplicável.

| n | Cadastro | Batidas | Regra | Quanto o dia vale | Main após recálculo | Decisão / teste | [nao verificado]
|---:|---|---|---|---|---|---|
| 1 | col474, 17/12. F, desconto de 60, Pre=S. Escala, horário e regime NV. | E19:35 S00:00 E01:00 S05:00 | L-031 complemento, L-032, L-085. CLT art. 71 e 74 §2. `LEIS.md:80,82,119` | T = 265 + 240 ≈ 505. Valor do laudo 504,9439. G≈60. A=0, N=411,3958, I=0. P,H absolutos NV. | T=444,9439, N=411,3958, A=I=0. `x_5_contagem_comp12.txt:2` | **MUDA — defeito provado.** +60 T, nenhuma rubrica TXT. Sem teste específico. `x_2_laudo_b1.md:23,35`, `BACKLOG.md:2940` | [nao verificado]
| 2 | col174, 14/11. 6x1, F, desconto de 60, Pre=S. Marcos exatos e regime NV. `BACKLOG.md:2945` | E18:31 S04:30 E05:30 S06:33 | L-031, L-032, L-035, L-085. `LEIS.md:80,82,85,119` | T bruto≈599+63=662, T efetivo do laudo=512,9277. G≈60,59, N≈390×60/52,5=445,71, A=I=0. P,H NV. | T452,9277, N377,4319, A=I=0. `x_6_contagem_comp11.txt:1` | **MUDA — defeito provado.** +60 T, +68,5714 N. I continua zero. Sem teste específico. `x_2_laudo_b1.md:24,33-36`, `BACKLOG.md:2940` | [nao verificado]
| 3 | col727, 25/11. F, Pre=S, demais dados NV. | E20:00 S21:00, E00:00 sem S apresentada | L-084, L-087, L-088, L-099. `LEIS.md:118,121-124` | Primeiro trecho ≈60. Vão=180,20445, acima do teto de 180. A segunda E está sem fechamento no dado. P,T efetivo,G,A,H,N,I finais NV. | T0,1911, A240,12, N=I=0. Desconto cadastrado 59,8795. `x_5_contagem_comp12.txt:11` | **CADASTRO provável.** A classificação definitiva precisa do DNA. A cura não pode somar a segunda entrada como trabalho por inferência. Sem teste específico. | [nao verificado]
| 4 | col922, 15/12. F, Pre=S, demais dados NV. | E23:11 S05:12, E07:09. Falta a S posterior e possivelmente outro turno. | L-087, L-088, L-099, L-115. `LEIS.md:121,122,124,158` | Primeiro par≈361. Vão=116,4948. O E07:09 sozinho não fecha outro trecho. P,T,G,A,H,N,I finais NV. | T1291,2278, N443,1116, A=0, I=60. `x_5_contagem_comp12.txt:12` | **BATIDA possivelmente trocada ou incompleta.** O total de 1291,23 demonstra que os três instantes apresentados são insuficientes para reconstruir o dia. Sem teste específico. | [nao verificado]
| 5 | col220, 19/12. F, Pre=S, demais dados NV. | E21:30 S03:08 S04:30 E07:00 | L-087 e L-115, papel pela ata e saída posicional depois de pausa fechada. `LEIS.md:121,158` | Se os papéis forem E/S/E/S, G≈82, T bruto≈338+150=488. Com fator reduzido e sem prorrogação, N bruto≈(308+30)×60/52,5=386,29. P,T efetivo,A,H,N definitivo,I NV. | T340,1445, N377,3080, A=I=0. `x_5_contagem_comp12.txt:9` | **TIPO POSSIVELMENTE TROCADO.** O vão de 150,1151 da sonda vai da saída da ata às 07:00, e não mede os 82 minutos da hipótese de descanso. Sem teste específico. | [nao verificado]
| 6 | col922, 20/12. F, Pre=S, demais dados NV. | E23:36 S06:05 E07:05 S09:21 | L-031, L-085, L-132. `LEIS.md:80,119,155` | T bruto≈389+136=525, G=59,5335. Se forem dois trechos da mesma jornada, T efetivo=525,2060. I=0 se devido=60, pois 60−59,5335=0,4665. P,A,H,N definitivos NV. | T465,2060, N301,3699, A=I=0. `x_5_contagem_comp12.txt:13` | **DEFEITO candidato forte.** Os tipos são coerentes com uma pausa batida. Conferir vínculo, DNA e jornada de D+1 antes de confirmar +60. Sem teste específico. | [nao verificado]
| 7 | col220, 10/11. F, Pre=S, demais dados NV. | E21:54 S03:35 S04:31 E06:00 | L-031, L-087, L-115. `LEIS.md:80,121,158` | Se E/S/E/S, T bruto≈341+89=430, G≈56, N=(420−56)×60/52,5=416, I=0. P,A,H,T efetivo NV. | T336,9572, N378,6438, A=I=0. `x_6_contagem_comp11.txt:6` | **TIPO POSSIVELMENTE TROCADO.** N condicional +37,4. `x_3_laudo_b1_lista.md:29-32`. Sem teste específico. | [nao verificado]
| 8 | col220, 12/11. F, Pre=S, demais dados NV. | E21:59 S04:01 S05:00 E06:00 | L-031, L-087, L-093, L-115. `LEIS.md:80,113,121,158` | Se E/S/E/S, T bruto≈362+60=422, G≈59, N≈(420−59)×60/52,5=412,57, I=0, A=0 conforme hipótese do laudo. P,H,T efetivo NV. | T361,6090, N411,4286, A58,39, I=0. `x_6_contagem_comp11.txt:7` | **TIPO POSSIVELMENTE TROCADO.** Tirar 58,39 de A se confirmado. N já próximo do devido. `x_3_laudo_b1_lista.md:29-32`. Sem teste específico. | [nao verificado]
| 9 | col820, 03/11. F, Pre=S, demais dados NV. | E16:53 S21:20, E00:32 | L-084, L-088, L-099. `LEIS.md:118,122,124` | Primeiro trecho≈267. Vão=192,1666, acima de 180. E posterior sem fechamento apresentado. P,T,G,A,H,N,I finais NV. | T207,0943, N=A=I=0. `x_6_contagem_comp11.txt:9` | **CADASTRO/BATIDA a conferir.** Sem prova de pausa batida pertencente à mesma jornada. Sem teste específico. | [nao verificado]

**Distinção essencial para os dias 4 e 5.** O laudo anterior mede uma queda de 68,6 minutos na 0025 e 60 na intrajornada para cada dia. Esses deltas históricos ainda dependem da interpretação das batidas. A última contagem apresenta I=60 para col922 e I=0 para col220. `x_3_laudo_b1_lista.md:34-36,48`, `x_5_contagem_comp12.txt:9,12`

### A.2. Vizinhos que a cura deve preservar

Os seguintes são cenários da bateria ou exemplos derivados da regra. As asserções identificadas são vivas no código da cópia. Sua execução nesta leitura está NV.

Para os exemplos diurnos sem variações de pontas, A=0 e N=0. Para as HE indicadas, considera-se janela desligada ou autorização aplicável, conforme L-097. `app/docs/LEIS.md:113,117`

| n | Cadastro | Batidas | Regra | Quanto o dia vale (P/T/G/A/H/N/I) | Main / teste vivo | Decisão | [nao verificado]
|---:|---|---|---|---|---|---|
| 10 | Comercial 6x1, CLT, 07–15:50, F13–14:30, 90, Pre=S | E06:56 S13:15 S15:57 | L-031/032/033, `LEIS.md:79-83` | 440 / 530−90=440 / 90 / 0 / 0 / 0 / 0 | T440, I0, H0. M:232 | **NAO PODE MUDAR** |
| 11 | Mesmo cadastro anterior | E06:52 S13:30 S15:50 | L-031/032/033, `LEIS.md:79-83` | 440 / 440 / 90 / 0 / 0 / 0 / 0 | M:241 | **NAO PODE MUDAR** |
| 12 | 12x36 diurno, CLT, 07–19, F11–12, 60, Pre=S | E07 S19 | L-031/032, `LEIS.md:79,82` | 660 / 720−60=660 / 60 / 0 / 0 / 0 / 0 | M:334 | **NAO PODE MUDAR** |
| 13 | Mesmo, Pre=N | E07 S19 | CLT art.71 §4, L-031, `LEIS.md:79-80` | 660 / 720 / 0 / 0 / 720−660−60=0 / 0 / 60 | M:466,588 | **NAO PODE MUDAR** |
| 14 | Mesmo, Pre=S | E07 S11 E11:20 S19 | L-031 complemento, `LEIS.md:80` | 660 / 720−20=700 / 20 / 0 / 0 / 0 / 60−20=40 | M:276 | **NAO PODE MUDAR** |
| 15 | Mesmo, Pre=N | E07 S11 E11:20 S19 | L-031 complemento, `LEIS.md:80` | 660 / 700 / 20 / 0 / 0 / 0 / 40 | M:284 | **NAO PODE MUDAR** |
| 16 | Mesmo, Pre=S | E07 S12 E13 S19 | L-032, CLT art.74 §2, `LEIS.md:82` | 660 / 660 / 60 / 0 / 0 / 0 / 0 | M:292 | **NAO PODE MUDAR** |
| 17 | Mesmo, Pre=N | E07 S12 E13 S19 | L-031/032, `LEIS.md:80,82` | 660 / 660 / 60 / 0 / 0 / 0 / 0 | M:524 | **NAO PODE MUDAR** |
| 18 | Mesmo, Pre=N ou S | E07 S11 E11:50 S19 | L-031 complemento, tolerância intra10, `LEIS.md:80` | 660 / 670 / 50 / 0 / 0 / 0 / 0, suprimido10 | M:515 | **NAO PODE MUDAR** |
| 19 | Mesmo, Pre=S | E07 S11 E11:49 S19 | L-031 complemento, `LEIS.md:80` | 660 / 671 / 49 / 0 / 0 / 0 / 11 | Regra explícita. Teste exato NV. `app/ponto/tests/test_intra_tolerancia.py:39` protege suprimido integral acima de 10 | **NAO PODE MUDAR** |
| 20 | Mesmo, Pre=S | E07 S11 E12:30 S19 | L-031/032, L-093, `LEIS.md:80,82,113` | 660 / 720−90=630 / 90 / 0 / 0 / 0 / 0 | `app/ponto/tests/test_motor.py:796` protege outro vão longo. Número exato NV | **NAO PODE MUDAR** |
| 21 | 12x36 noturno, CLT, 19–07, F01–02, 60, Pre=S | E19 S07 | CLT art.59-A, L-031/032/035/085, `LEIS.md:79,82,85,119` | 660 / 660 / 60 / 0 / 0 / (420−60)×60/52,5=411,4286 / 0 | M:302 | **NAO PODE MUDAR** |
| 22 | Mesmo, Pre=N | E19 S07 | L-031/035, `LEIS.md:79-80,85` | 660 / 720 / 0 / 0 / 0 / 420×60/52,5=480 / 60 | M:321 | **NAO PODE MUDAR** |
| 23 | Mesmo horário noturno, CCT vigilantes, Pre=S | E19 S07 | CCT PR000251 cl.38-d, L-036, `LEIS.md:86,693` | 660 / 660 / 60 / 0 / 0 / 420−60=360 / 0 | Teste exato NV | **NAO PODE MUDAR** | [nao verificado]
| 24 | 12x36 CLT, 19–07, F00–01, 60, Pre=S | E19 S00 E01 S07 | L-031/032/035/085 e aval x_1 item 1, `LEIS.md:80,82,85,119` | 660 / 300+360=660 / 60 / 0 / 0 / 411,4286 / 0 | Sem teste específico da volta separada em dois turnos | **MUDA se houver subtração duplicada** | [nao verificado]
| 25 | 12x36 diurno, 07–19, F11–12, 60, Pre=S | E07 S20 | L-031/032, CLT art.59, `LEIS.md:79,82,117` | 660 / 780−60=720 / 60 / 0 / 60 / 0 / 0 | M:328 | **NAO PODE MUDAR** |
| 26 | Comercial, 5x2, CLT, 08–19, F12–13 e 16–16:15, 75, Pre=S | E08 S12 E13 S16 E16:15 S19 | L-031/032/131, `LEIS.md:80,82,154` | 585 / 240+180+165=585 / 75 / 0 / 0 / 0 / 0 | O280:2039,3709 | **NAO PODE MUDAR** |
| 27 | 12x36/Comercial, 07–19, duas F10–11:25 e 14–15:25, 170, Pre=S | E07 S19 | L-031/032, `LEIS.md:79,82` | 550 / 720−170=550 / 170 / 0 / 0 / 0 / 0 | M:471 | **NAO PODE MUDAR** |
| 28 | Mesmo, Pre=S | E07 S20 | L-031/032, `LEIS.md:79,82` | 550 / 780−170=610 / 170 / 0 / 60 / 0 / 0 | M:476 | **NAO PODE MUDAR** |
| 29 | Mesmo, Pre=N | E07 S20 | L-031, `LEIS.md:79-80` | 550 / 780 / 0 / 0 / 780−550−170=60 / 0 / 170 | M:481. Comercial H60, 12x36 H145, saldo anterior | **NAO PODE MUDAR nesta cura** |
| 30 | 12x36, 07–19, F17–18, 60, Pre=S | E07 S16 | L-031/032/093, `LEIS.md:79,82,113` | 660 / 540 / 0 / min(180,120)=120 / 0 / 0 / 0 | M:434 assegura T/G/H/I. A NV | **NAO PODE MUDAR** |
| 31 | 12x36, 07–19, F08–09, 60, Pre=S | E07 S12 | L-031/032/093, `LEIS.md:79,82,113` | 660 / 300−60=240 / 60 / min(420,420)=420 / 0 / 0 / 0 | M:549. A NV | **NAO PODE MUDAR** |
| 32 | 12x36, 07–19, F11–12, 60, Pre=S | E11:15 S11:45 | L-032/084, `LEIS.md:82,118` | 660 / 30−30=0 / 30 / 0 pela L-084 / 0 / 0 / 0 | M:555. A NV | **NAO PODE MUDAR** |
| 33 | Comercial, 08–17, F12–13, 60, Pre=S | E09:30 S12 E13 S15 | L-031/032/093, `LEIS.md:80,82,113` | 480 / 330−60=270 / 60 / 90+120=210 / 0 / 0 / 0 | O280:2055,3718. A NV | **NAO PODE MUDAR** |
| 34 | 12x36, 07–19, F12–13, 60, Pre=S | E09:30 S12 E13 S15 | Mesmas leis, CLT art.71 | 660 / 270 / 60 / min(390,660−270)=390 / 0 / 0 / 0 | Main T330, G0. `motor_calculo_v2.py:3137-3152`; O280:2087, `expectedFailure` | **Saldo anterior, fora da cura** |
| 35 | 12x36, 07–19, F12–13, 60, Pre=S | E07 S08 E18 S19 | CLT arts.4 e 71, L-085/099, `LEIS.md:119,124` | 660 / 60+60=120 / 0, vão externo600 / A NV / 0 / 0 / 0 | O280:3796, dois turnos | **NAO PODE MUDAR** |
| 36 | Comercial, 08–17, F12–13, 60, Pre=S | E09:30, sem S | L-073/088, `LEIS.md:102,122` | 480 / 0 / 0 / A NV / 0 / 0 / 0, aberto | O280:3771 | **NAO PODE MUDAR** |
| 37 | Comercial, 08–17, F12–13, 60, Pre=S | E08:13 S12:06 E12:56, sem S final | L-073/088, `LEIS.md:102,122` | P480, T fechado233, G50 entre marcas, A/H/N/I do dia aberto NV | `app/ponto/tests/test_realizado_do_dia_autoridade.py:61` | **NAO PODE MUDAR** |
| 38 | 12x36 CLT, D60, Pre=N | E07 S19 | L-031/032, `LEIS.md:79,82` | P contratual660 / T720 / 0 / 0 / 0 / 0 / 60 | Main mantém limite legado720, T720/I60. M:251,260 | **NAO PODE MUDAR nesta cura** |
| 39 | 12x36 CLT, D60, Pre=S | E07 S19 | L-031/032, `LEIS.md:79,82` | P contratual660, T líquido660 pelo intervalo pré-assinalado, G60 sem posição conhecida, A/H/I=0, N=0 | Main T720, G0, I60. M:260 | **Saldo da duração, fora desta cura** |
| 40 | 12x36 CLT, D60, Pre=N | E07 S12:10 E13:10 S19 | L-031/032, `LEIS.md:80,82` | 660 / 660 / 60 / 0 / 0 / 0 / 0 | `app/ponto/tests/test_intervalo_universal.py:43` assegura I0. Demais NV | **NAO PODE MUDAR** |
| 41 | 12x36 CLT, D60, Pre=S | E07 S12 E12:40 S19:20 | L-031 complemento, `LEIS.md:80` | 660 / 740−40=700 / 40 / 0 / 700−660−20=20 / 0 / 20 | `app/ponto/tests/test_intervalo_universal.py:79` protege I20 | **NAO PODE MUDAR** |
| 42 | Comercial/12x36 legado, D60, Pre=N ou S, jornada realizada150/240 | Par único fechado | CLT art.71 §1, piso para a duração da jornada, `app/escala/models.py:593-606` | T150/240, G=I=H=0, P/A dependem do horário cadastrado | M:366,373,380,394 | **NAO PODE MUDAR** |
| 43 | Mesmo, realizado241 | Par único fechado | CLT art.71 §1, `app/escala/models.py:593-606` | Jornada acima de 4h requer observar o piso de intervalo. T bruto241, G0. P/A/I definitivos NV | Main T241, I0. M:387,401 | **NAO PODE MUDAR nesta cura** |
| 44 | Jornada prevista de 6h, 07–13, D15, Pre=N ou S | E07 S13 | CLT art.71 §1, L-031, `LEIS.md:79-80` | P contratual345. T bruto360; desconto ou indenização conforme marca. Posição da duração NV | Main T360, I0. M:537,543 | **Saldo da duração** |
| 45 | 12x36, 19–07, D60, Pre=N | E19 S07 | L-031/035, `LEIS.md:79,85` | 660 / 720 / 0 / 0 / 0 / 480 / 60, CLT | Main T720/I60/H0. M:575 | **NAO PODE MUDAR** |
| 46 | Comercial noturno legado, D60, Pre=N | E19 S07 | L-031/091, `LEIS.md:79,126` | P=720−60=660 se esse horário for a jornada declarada; excesso depende do regime de compensação. N depende da prorrogação | Main T720, I60, H240 pelo limite legado480. M:575 | **Saldo legado, fora da cura** |
| 47 | Comercial 6x1, feriado, 07–19, F11–12, Pre=S | E07 S19 | L-097, trabalho no feriado, `LEIS.md:117` | T660, G60, A0, H100=660, N=I=0. P da grade de feriado NV | M:588 | **NAO PODE MUDAR** |
| 48 | Mesmo, Pre=N | E07 S19 | L-031/097, `LEIS.md:79,117` | T720, G0, A0, H100=660, N0, I60 | M:588 | **NAO PODE MUDAR** |
| 49 | 12x36 CLT, feriado de plantão previsto, 07–19, F11–12, Pre=S | E07 S19 | Art.59-A e L-086, `LEIS.md:85,120` | 660 / 660 / 60 / 0 / 0 / 0 / 0 | M:588 | **NAO PODE MUDAR** |
| 50 | Mesmo, Pre=N | E07 S19 | L-031/086, `LEIS.md:79,120` | 660 / 720 / 0 / 0 / 0 / 0 / 60 | M:588 | **NAO PODE MUDAR** |
| 51 | 12x36, folga comum, P0, janela HE ativa, sem decisão | E06:30 S12 | L-093/097, `LEIS.md:113,117` | T real330, pago0, HE/FT pendente330, G=A=N=0, I NV | `app/ponto/tests/test_he100_dia_sem_previsto.py:69,76` | **NAO PODE MUDAR** |
| 52 | Mesma folga, autorizada | E06:30 S12 | L-097, `LEIS.md:117` | P0, T real/pago330, FT330, A=N=0, I NV | `app/ponto/tests/test_he100_dia_sem_previsto.py:83` | **NAO PODE MUDAR** |
| 53 | Comercial, 08–17, F12–13, Pre=S | E08 S12 E13 S17:08 | Tolerância diária de HE da casa, art.58 §1 e Súmula366. `motor_calculo_v2.py:48-60` | 480 / 488 / 60 / 0 / HE0 pela régua vigente / 0 / 0 | O280:3906 | **NAO PODE MUDAR** |
| 54 | Mesmo | E08 S12 E13 S17:15 | Art.58 §1, Súmula366, `motor_calculo_v2.py:48-60` | 480 / 495 / 60 / 0 / 15 integral / 0 / 0 | O280:3906 | **NAO PODE MUDAR** |
| 55 | 12x36, mudança de vínculo entre D e D+1 | E22 S02, E06 S11 | L-132, CLT art.66, `LEIS.md:155` | T240 em D e 300 em D+1. Vão240 é interjornada. P e rubricas conforme cada vínculo, NV | `app/ponto/tests/test_ramo2_heranca_vao.py:424-436` | **NAO PODE MUDAR** |
| 56 | Dia previsto, F60, Pre=S ou N | Nenhuma batida | L-088, `LEIS.md:122` | T=G=H=N=I=0. Falta/furo conforme encerramento e justificativa; A NV | M:602 | **NAO PODE MUDAR** |

### A.3. Cadastros impossíveis ou legados

| Caso | Regra e consequência |
|---|---|
| Horário comercial padrão atravessando meia-noite | O cadastro padrão tem validação impeditiva. Existem horários por dia e dados legados noturnos. `app/escala/models.py:366-379`, `app/ponto/tests/test_noturno_desconta_intervalo.py:133` |
| F18–19 em escala 10–18 | Cadastro novo recusado porque a pausa termina fora do turno. O legado é exercitado em M:408,421. `app/escala/models.py:624-676` |
| Duração de 30 minutos, jornada acima de 6h, Pre=S | A guarda atual pode recusar pelo piso60. A CCT permite 30 mediante ajuste individual. `app/escala/models.py:593-606`, `app/docs/LEIS.md:80,690`. Legado M:491 |
| Duração sem horário | Cadastro possível. A posição da pausa no relógio depende de evidência adicional. A ausência de horário impede recortar a pausa fixa por interseção. `app/escala/models.py:93-109`, `app/ponto/motor_calculo_v2.py:2133-2148` |

### A.4. Propriedades fixas

| Propriedade | Exigência para a cura | Teste existente | [nao verificado]
|---|---|---|
| Partes somam o total | Col474: dois trechos somam o trabalhado do dia, sem tirar a pausa duas vezes | O280:3709,3978; `app/ponto/tests/test_dia_pago_soma.py:79` |
| Idempotência | Reapurar e reler o mesmo fato entrega o mesmo valor | O280:3718; `app/ponto/tests/test_dia_pago_soma.py:160` |
| Previsto independente do realizado | O descanso batido modifica o realizado, preservando o previsto do DNA | L-024 `app/docs/LEIS.md:75`; O280:1339 |
| Todo leitor lê o mesmo número | Motor, período relido, DiaPago, fechamento e TXT precisam concordar dentro da mesma versão | L-095/114 `app/docs/LEIS.md:115,159`; M:133-210 |

A tolerância legal do art.58 §1 é de cinco minutos por marcação e dez no dia. O código documenta expressamente a régua empresarial de conformidade de dez por marcação e vinte no dia, a tolerância HE de dez por dia e a tolerância intrajornada de dez como decisões distintas. `app/ponto/motor_calculo_v2.py:48-69`

---

## B. Sítio único da cura

**Fonte financeira:** `app/ponto/motor_calculo_v2.py:2114-2128`, em `_pausa_pre_assinalada`.

**Mudança:** a decisão sobre descanso já batido deve consumir a evidência da jornada completa, incluindo os trechos posteriores à meia-noite que lhe pertencem, antes de descontar a pausa cadastrada.

O percurso atual explica o defeito:

1. A guarda procura turnos com `data_turno` igual ao dia em julgamento. `app/ponto/motor_calculo_v2.py:2114-2116`
2. A ata e as órfãs consultadas também se restringem àquele dia. `app/ponto/motor_calculo_v2.py:2121-2128`
3. O cálculo mensal junta trechos pela herança entre a saída anterior e a entrada seguinte de até seis horas, com exceções. `app/ponto/motor_calculo_v2.py:2725-2756,2772`
4. O cálculo do período acontece depois dessa atribuição. `app/ponto/motor_calculo_v2.py:2807-2809`

Há uma divergência adicional de alimentação. `_turnos_do_juiz` usa o pareamento sem o mapa de papéis da ata, enquanto `_periodos_via_autoridade` utiliza a autoridade que conhece esses papéis. `app/ponto/motor_calculo_v2.py:547-584,971-986`, `app/ponto/turnos.py:1526-1544`

**A causa financeira está na guarda. A causa geométrica que a alimenta precisa ser respeitada.** O separador de jornada não pode ser substituído pela mera presença de outro período em até seis horas. A regra vigente distingue Base, Partido, Plantão, pausa explícita da ata e mudança de vínculo. `app/docs/PROMPTS.md:2852`, `app/docs/LEIS.md:155`, `app/ponto/turnos.py:389,1464-1487,1798-1801,1830-1832`

O escritor único continua em `app/ponto/motor_calculo_v2.py:2147-2148`. Isso permite que os leitores recebam a mesma geometria e o mesmo valor.

A suficiência de uma alteração exclusivamente no motor depende de a autoridade existente disponibilizar a decisão necessária antes do primeiro período. [nao verificado]

---

## C. Quem mais lê

### C.1. Leitores diretos

| Sítio | Efeito |
|---|---|
| `app/ponto/motor_calculo_v2.py:3128-3169` | Ramo 12x36. Trabalho, intra e noturno |
| `app/ponto/motor_calculo_v2.py:3595-3626` | Ramo Comercial, incluindo 6x1. Trabalho, intra e noturno |
| `app/ponto/motor_

[truncado em 20000 de 43370 caracteres]

_6355 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
