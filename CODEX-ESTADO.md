# CODEX-ESTADO

> Ultima resposta processada: **21/12/2026 02:00** · publicado em **21/12/2026 02:00** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 21/12 02:00 · sessao cdb8661ef6b1 · EC141-JORNADA-42H-1012-1110 · leitura · origem=Code

RESUMO: diverge | divergencias 1 | roteiro pronto | proximo: acertar a redacao do impacto no chat e rodar a sonda | onde: x_3_saida_1712b.txt:33

# PARTE A — Conferência do aval

## 1. Os 16 PA — confere

| Aval | Decisões respondidas | Prova |
|---|---|---|
| EC141-FECHA-PA-1012-1812 | PA1–PA8, PA11–PA14 e PA16 | `app/docs/PROMPTS.md:3680`, `app/docs/RELATO.md:4417,4427,4429` |
| EC141-MOTOR-1112-0815 | PA15, zero minutos de dobra pela CCT examinada | `app/docs/PROMPTS.md:3733`, `app/docs/RELATO.md:4884` |
| EC141-PA9-PA10-1112-1250 | PA9, TXT em horas e divisor 210 no Domínio. PA10, liquidação na folha seguinte com origem dezembro | `app/docs/PROMPTS.md:3751`, `app/docs/RELATO.md:4980,12219,12221` |

São 16 decisões respondidas. A linha `lei:` ainda conserva a pendência anterior aos avais. Cabe registrá-la como respondida. `app/docs/RELATO.md:431–432`, `CLAUDE.md:193–210`.

## 2. INTERVALO — confere

Encerrada sem pouso em 20/12 às 19:06. A linha da EC141 permanece com a trava antiga. `app/docs/BACKLOG.md:2026,2935`, `app/docs/CORTES.md:920`, `app/docs/LEIS.md:585`.

## 3. Motor e TXT — confere

- A fábrica produtiva seleciona `relogio` ou `legais`. A opção `semanal_44` tem implementação no motor, sem chamador produtivo encontrado que a selecione. `app/core/regua_cct.py:39–40,374–380,448–459`, `app/ponto/motor_calculo_v2.py:3405–3476,3928,4003`.
- O comercial apura HE diária pelos marcos da jornada. `JORNADA_SEMANAL_MINUTOS` é definido em 3493 e consumido exclusivamente na conta do saldo do banco, em 3745. `app/ponto/motor_calculo_v2.py:3676–3749`.
- O saldo é gravado no fechamento mensal e levado à linha de ajuste do DiaPago. Também é consumido pelo painel e pela rescisão. `app/ponto/services/fechamento.py:1365,1457`, `app/ponto/services/dia_pago.py:381–384`, `app/templates/ponto/partials/painel_fechamento.html:37–38`, `app/folha/services/rescisao.py:71–85`.
- O TXT lê o `FechamentoMensal` gravado. A enumeração das rubricas exclui o saldo do banco. `app/folha/export.py:823–849,388–397,419–475`.

Trocar exclusivamente a constante de 44 h por 42 h alteraria o saldo do banco comercial, sem alterar a HE exportada. `app/ponto/motor_calculo_v2.py:3493,3717–3749`, `app/folha/export.py:453–466`.

## 4. Impacto — uma divergência de redação

| Indicador da sonda anterior | Resultado |
|---|---:|
| Universo | 599 |
| Medidos pelo teto semanal | 191 |
| Medidos com batida incompleta | 131 |
| Passam de zero a HE semanal positiva | 15 |
| Delta agregado misto versus 44 h | 1.737,95733 min |
| HE semanal adicional no cenário misto | 2.992,54904 min |

Fonte: `x_3_saida_1712b.txt:26,33`.

Os **15** são os novos positivos, enquanto os **1.738 minutos** correspondem ao delta de todos os medidos. Como o delta individual máximo é `600/7` minutos, pelo menos 21 colaboradores tiveram delta positivo. A quantidade exata está [nao verificado]. `x_2_roteiro_1712b.py`, função `somar`; `x_4_laudo_1712b.md:3`; `x_3_saida_1712b.txt:33`.

Redação corrigida para o aval: **15 colaboradores passam a ter HE semanal; aumento agregado de 1.738 minutos na simulação.**

## 5. Commit e306d1243

O registro local identifica `e306d1243` na worktree `wt-ec141-main-1330`, contendo os três commits de cadastro sobre a main. As voltas subsequentes foram interrompidas por infraestrutura. `app/docs/RELATO.md:13106,13115,13420,13477`.

A existência do objeto no host foi informada no enunciado. A cópia disponível carece de metadados Git, portanto a presença do commit no histórico atual da main e a integridade dos diffs de `construtor_cad1` e `construtor_cad3` permanecem [nao verificado]. [nao verificado]

# PARTE B — Roteiro da sonda

A sonda conserva a metodologia de `x_2` para a HE residual, aplicando o valor absoluto acima do teto de `17880/7` minutos. Para os repousos, utiliza o realizado da autoridade do espelho e a previsão da célula. Turnos incompletos conservam os minutos apuráveis e os dias indeterminados. `x_5_dossie_v2.md`, C1; `app/ponto/services/espelho.py:250,262,1031`; `app/escala/models.py:1844–1847`.

Para a lista C, o previsto do tipo vivo é projetado em memória pela função oficial. Os ciclos 12×36 e 24×48 têm todas as fases possíveis examinadas. O catálogo é global e a contagem de ativos fica restrita às empresas 2, 3 e 4. `app/escala/models.py:952–1004,1399–1445`, `app/escala/utils.py:2395`, `app/escala/alimentacao.py:332`, `app/escala/views.py:126–131`.

O banco de horas é consultado pela autoridade mensal utilizada pelo cartão na competência 12. `app/ponto/services/fechamento.py:2166–2174`, `app/relatorios/cartao_pela_celula.py:55–68,107`.

```python
import json
import logging
import sys

from collections import Counter, defaultdict
from datetime import date, timedelta
from fractions import Fraction
from types import SimpleNamespace

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador  # app/colaboradores/models.py:283
from core.constants import isento_ponto  # app/core/constants.py:13
from escala.alimentacao import (
    celulas_do_periodo,  # app/escala/alimentacao.py:54
    folgas_do_periodo,  # app/escala/alimentacao.py:83
    vinculo_do_dia,  # app/escala/alimentacao.py:240
    vinculos_do_dia_carregado,  # app/escala/alimentacao.py:332
)
from escala.models import (
    TipoEscala,  # app/escala/models.py:23
    EscalaColaborador,  # app/escala/models.py:1007
)
from escala.utils import minutos_previstos_do_dia  # app/escala/utils.py:2395
from ponto.calculador.regras import (
    intermitente_do_tipo,  # app/ponto/calculador/regras.py:366
    particionar_ft,  # app/ponto/calculador/regras.py:398
)
from ponto.janelas import janela_fechamento  # app/ponto/janelas.py:66
from ponto.motor_calculo_v2 import (
    ResultadoMes,  # app/ponto/motor_calculo_v2.py:289
    _trabalhado_da_base_da_he,  # app/ponto/motor_calculo_v2.py:281
)
from ponto.services.espelho import (
    autoridade_do_periodo,  # app/ponto/services/espelho.py:1031
    datas_anomalia_janela,  # app/ponto/services/espelho.py:250
    _realizado_do_dia_tela,  # app/ponto/services/espelho.py:262
)
from ponto.services.fechamento import (
    universo_da_competencia,  # app/ponto/services/fechamento.py:505
    fechamento_lido,  # app/ponto/services/fechamento.py:2166
)
from ponto.turnos import (
    turnos_do_colab,  # app/ponto/turnos.py:1864
    dias_encerrados,  # app/ponto/turnos.py:2094
)

MES, ANO = 12, 2026
EMPRESAS = (2, 3, 4)
SEG, DOM = date(2026, 12, 14), date(2026, 12, 20)
SEMANA = tuple(SEG + timedelta(days=i) for i in range(7))
DIAS = frozenset(SEMANA)

TETO = Fraction(2 * 2640 + 5 * 2520, 7)
CICLOS_COM_TETO = frozenset({"5x2", "6x1", "semanal", "personalizado"})

total = Counter()
saldo = Counter()
falhas_colabs = set()
falhas_tipos = set()
residual_soma = Fraction(0)


def emitir(tabela, **dados):
    print(json.dumps(
        {"tabela": tabela, **dados},
        ensure_ascii=False,
        allow_nan=False,
    ))


def numerico(valor):
    return round(float(valor), 6) if valor is not None else None


def minutos(valor):
    return Fraction(str(round(valor, 9)))


def datas_string(datas):
    return [d.isoformat() for d in sorted(datas)]


def nao_mediu(ref, alvo, motivo, excecao=None, **dados):
    if "colab_pk" in ref:
        falhas_colabs.add(ref["colab_pk"])
    if "tipo_pk" in ref:
        falhas_tipos.add(ref["tipo_pk"])

    emitir(
        "nao_mediu",
        **ref,
        alvo=alvo,
        motivo=motivo,
        excecao=excecao,
        **dados,
    )


def tentar(ref, alvo, funcao):
    # Savepoint de leitura por operação, como em x_2.
    # A mensagem da exceção pode conter nome ou outro dado pessoal.
    try:
        with transaction.atomic():
            return funcao()
    except Exception as exc:
        nao_mediu(ref, alvo, "falha_da_autoridade", type(exc).__name__)
        return None


def carregar(pessoa):
    celulas = celulas_do_periodo([pessoa.pk], SEG, DOM)

    # Lista INTEIRA, exigida pelo leitor do previsto.
    # app/escala/utils.py:2415–2420
    escalas = list(pessoa.escalas.select_related("tipo_escala"))

    vinculos = {
        d: vinculo_do_dia(pessoa.pk, d, escalas, celulas)
        for d in SEMANA
    }

    folgas = folgas_do_periodo(
        [v.pk for v in vinculos.values() if v is not None],
        SEG, DOM,
    )

    grade = {}
    trabalha = {}

    for d, v in vinculos.items():
        if v is None or intermitente_do_tipo(v.tipo_escala):
            trabalha[d] = None
            grade[d] = None
            continue

        # Celula soberana, fallback oficial.
        # app/escala/models.py:1216–1243
        trabalha[d] = v.eh_dia_trabalho(
            d, celulas=celulas, folgas=folgas,
        )

        if trabalha[d] is True:
            grade[d] = minutos_previstos_do_dia(
                pessoa, d,
                celulas=celulas,
                folgas=folgas,
                escalas=escalas,
            ) or None
        else:
            grade[d] = 0 if trabalha[d] is False else None

    return celulas, escalas, vinculos, trabalha, grade


def medir_he(pessoa, aut, dias_teto):
    # Mesma base e mesma partição de x_2.
    # app/ponto/motor_calculo_v2.py:281,3652,3736
    # app/ponto/services/fechamento.py:1216
    resultado = aut.resultado
    dono = resultado.dia_da_jornada

    normais = [
        p for p in resultado.periodos
        if dono[id(p)] in dias_teto
    ]
    folgas = [
        p for p in resultado.periodos_ft
        if dono[id(p)] in dias_teto
    ]

    dias_em_dobra = {
        dono[id(p)] for p in normais
        if p.minutos_extra_100_feriado > 0
    }
    normais = [
        p for p in normais
        if dono[id(p)] not in dias_em_dobra
    ]

    _, _, ft_comum = particionar_ft(
        pessoa,
        ResultadoMes(periodos_ft=folgas, dia_da_jornada=dono),
        aut.contexto_por_periodo_ft,
        {},
        competencia=(ANO, MES),
    )

    base = minutos(sum(
        _trabalhado_da_base_da_he(p) for p in normais
    ))
    base += minutos(
        60 * ResultadoMes(periodos=ft_comum).horas_trabalhadas
    )

    diarios = ResultadoMes(periodos=[
        p for p in normais
        if not any(a.startswith("HE semanal:") for a in p.alertas)
    ])

    diaria = minutos(
        60 * (diarios.horas_extra_50 + diarios.horas_extra_100)
    )
    residual = max(Fraction(0), base - TETO - diaria)

    return base, diaria, residual


def faixa_repousos(trabalho, sem_trabalho):
    minimo = len(sem_trabalho)
    maximo = len(DIAS - trabalho)

    if maximo < 2:
        deficit = "sim"
    elif minimo >= 2:
        deficit = "nao"
    else:
        deficit = "indeterminado"

    return {
        "repousos": minimo if minimo == maximo else None,
        "repousos_min": minimo,
        "repousos_max": maximo,
        "menos_de_dois": deficit,
        "dias_trabalho": datas_string(trabalho),
        "dias_sem_trabalho": datas_string(sem_trabalho),
        "dias_indeterminados": datas_string(
            DIAS - trabalho - sem_trabalho
        ),
    }


def medir_repousos(pessoa, aut, carga, agora):
    celulas, escalas, vinculos, trabalha, grade = carga
    resultado = aut.resultado
    dono = resultado.dia_da_jornada

    # Autoridade do pareador e do encerramento.
    # O corte inclui a jornada iniciada no domingo.
    turnos = turnos_do_colab(pessoa, SEG, DOM, ate=agora)
    encerramento = dias_encerrados(
        pessoa, SEG, DOM,
        agora=agora,
        celulas=celulas,
        turnos=turnos,
        motivos=True,
    )

    periodos = [
        p for p in resultado.periodos + resultado.periodos_ft
        if dono[id(p)] in DIAS
    ]

    trabalho_real = {
        dono[id(p)] for p in periodos
        if p.minutos_trabalhados > 0 or p.minutos_fora_janela > 0
    }

    abertos = {
        dono[id(p)] for p in periodos if p.turno_aberto
    }
    anomalias = datas_anomalia_janela(
        resultado.anomalias, SEG, DOM,
    )
    cobertos = set().union(
        aut.efeitos["justificadas"],
        aut.efeitos["suprimidas"],
        aut.efeitos["dia_inteiro"],
    )

    previstos = {
        d for d in SEMANA
        if trabalha[d] is True
        or (trabalha[d] is None and d in aut.previstas)
    }

    batida_pendente = defaultdict(set)
    cadastro_pendente = defaultdict(set)
    sem_trabalho = set()
    isento = isento_ponto(pessoa)

    for d in SEMANA:
        # Mesmo leitor utilizado na linha do espelho.
        real = _realizado_do_dia_tela(
            pessoa, d, turnos, escalas, celulas,
        )

        if real.minutos is not None and real.minutos > 0:
            trabalho_real.add(d)

        if d in abertos or real.aberto:
            batida_pendente[d].add("turno_aberto")

        if d in anomalias:
            batida_pendente[d].add("anomalia_do_motor")

        if (
            encerramento[d] is not None
            and (d in previstos or not real.sem_turno)
        ):
            batida_pendente[d].add(encerramento[d])

        if vinculos[d] is None:
            cadastro_pendente[d].add("vinculo_sem_resposta")
        elif grade[d] is None:
            cadastro_pendente[d].add("grade_sem_resposta")

        if (
            d in previstos
            and d not in trabalho_real
            and d not in cobertos
            and not isento
        ):
            batida_pendente[d].add("previsto_sem_trabalho_apuravel")

        if (
            d not in trabalho_real
            and not real.sem_turno
            and not real.aberto
        ):
            batida_pendente[d].add("turno_sem_minutos_positivos")

        if d in trabalho_real:
            continue

        if isento:
            cadastro_pendente[d].add("isento_sem_prova_de_trabalho")
            continue

        if batida_pendente.get(d):
            continue

        if d in cobertos or (
            trabalha[d] is False and vinculos[d] is not None
        ):
            sem_trabalho.add(d)

    # Repouso pela célula materializada.
    # app/escala/models.py:1844–1847
    trabalho_celula = set()
    repouso_celula = set()

    for d in SEMANA:
        cel = celulas.get((pessoa.pk, d))

        if cel is not None and cel.trabalha is True:
            trabalho_celula.add(d)
        elif cel is not None and cel.trabalha is False:
            repouso_celula.add(d)

    motivos = {
        d.isoformat(): sorted(batida_pendente[d])
        for d in sorted(batida_pendente)
        if batida_pendente[d]
    }
    cadastro = {
        d.isoformat(): sorted(cadastro_pendente[d])
        for d in sorted(cadastro_pendente)
        if cadastro_pendente[d]
    }

    return {
        "apuravel": faixa_repousos(trabalho_real, sem_trabalho),
        "celula": faixa_repousos(trabalho_celula, repouso_celula),
        "incompleta": "sim" if motivos else "nao",
        "motivo_incompleta": motivos,
        "cadastro_indeterminado": cadastro,
        "dias_cobertos_ausencia": datas_string(DIAS & cobertos),
        "dias_sem_celula": datas_string(
            d for d in SEMANA
            if (pessoa.pk, d) not in celulas
        ),
    }


def sondar(pessoa, janela, agora):
    global residual_soma

    ref = {
        "colab_pk": pessoa.pk,
        "empresa_pk": pessoa.empresa_id,
    }

    carga = tentar(ref, "grade_e_vinculo", lambda: carregar(pessoa))

    ini, fim = janela
    aut = tentar(
        ref,
        "autoridade_do_periodo",
        lambda: autoridade_do_periodo(
            pessoa, min(ini, SEG), max(fim, DOM),
            competencia=(ANO, MES),
        ),
    )

    if carga is None or aut is None:
        total["a_nao_mediu"] += 1
        total["b_nao_mediu"] += 1

        nao_mediu(
            ref, "lista_a", "insumo_sem_resposta",
            incompleta="indeterminada",
        )
        nao_mediu(
            ref, "lista_b", "insumo_sem_resposta",
            incompleta="indeterminada",
        )
        return

    celulas, escalas, vinculos, trabalha, grade = carga

    b = tentar(
        ref, "lista_b",
        lambda: medir_repousos(pessoa, aut, carga, agora),
    )

    if b is None:
        total["b_nao_mediu"] += 1
    else:
        emitir("lista_b", **ref, **b)

        if b["incompleta"] == "sim":
            total["batida_incompleta"] += 1

        for fonte in ("apuravel", "celula"):
            deficit = b[fonte]["menos_de_dois"]
            total["b_" + fonte + "_" + deficit] += 1

            if b[fonte]["repousos"] is None:
                nao_mediu(
                    ref, "lista_b",
                    "repousos_indeterminados_" + fonte,
                    incompleta=b["incompleta"],
                    dias=b[fonte]["dias_indeterminados"],
                    motivo_incompleta=b["motivo_incompleta"],
                )

    ciclos = {
        d: (
            "intermitente" if intermitente_do_tipo(v.tipo_escala)
            else v.tipo_escala.tipo_ciclo
        )
        for d, v in vinculos.items()
        if v is not None
    }

    dias_teto = {
        d for d, ciclo in ciclos.items() if ciclo in CICLOS_COM_TETO
    }
    dias_sem_regime = DIAS - {
        d for d, ciclo in ciclos.items() if ciclo
    }

    if isento_ponto(pessoa):
        total["a_fora_do_teto"] += 1
        return

    if not dias_teto:
        if dias_sem_regime:
            total["a_nao_mediu"] += 1
            nao_mediu(
                ref, "lista_a", "regime_semanal_sem_resposta",
                dias=datas_string(dias_sem_regime),
                incompleta=b["incompleta"] if b else "indeterminada",
            )
        else:
            total["a_fora_do_teto"] += 1
        return

    medida = tentar(
        ref, "lista_a",
        lambda: medir_he(pessoa, aut, dias_teto),
    )

    if medida is None:
        total["a_nao_mediu"] += 1
        return

    base, diaria, residual = medida

    cadastro_indeterminado = {
        d for d in dias_teto if grade[d] is None
    } | dias_sem_regime

    incompleta = b["incompleta"] if b else "indeterminada"
    motivos = b["motivo_incompleta"] if b else {
        "semana": ["apuracao_de_repousos_sem_resposta"]
    }

    parcial = (
        incompleta != "nao"
        or bool(cadastro_indeterminado)
    )

    # Em semana parcial, zero apurável não autoriza afirmar zero final.
    valor_apuravel = residual if residual > 0 or not parcial else None
    valor_final = None if parcial else residual

    emitir(
        "lista_a",
        **ref,
        ciclos=sorted(set(ciclos.values()) - {None}),
        dias_teto=datas_string(dias_teto),
        teto_misto_min=numerico(TETO),
        base_apuravel_min=numerico(base),
        he_diaria_apuravel_min=numerico(diaria),
        residual_apuravel_min=numerico(valor_apuravel),
        residual_min=numerico(valor_final),
        situacao="parcial" if parcial else "medida",
        incompleta=incompleta,
        motivo_incompleta=motivos,
        dias_cadastro_indeterminado=datas_string(
            cadastro_indeterminado
        ),
        vinculo_misto=len({
            v.pk for v in vinculos.values() if v is not None
        }) > 1,
    )

    total["a_medida_parcial" if parcial else "a_medida_completa"] += 1

    if residual > 0:
        residual_soma += residual
        total["a_positivos_apuraveis"] += 1

        if not parcial:
            total["a_positivos_completos"] += 1

    if parcial:
        nao_mediu(
            ref, "lista_a", "residual_final_indeterminado",
            incompleta=incompleta,
            motivo_incompleta=motivos,
            dias_cadastro_indeterminado=datas_string(
                cadastro_indeterminado
            ),
        )


def projetar_tipo(tipo):
    # Projeção do cadastro em memória.
    # Nenhuma instância será persistida.
    #
    # app/escala/models.py:1007,1216,1399–1445,1523–1546
    # app/escala/utils.py:2307,2395
    if intermitente_do_tipo(tipo):
        return None

    fases = {"12x36": 2, "24x48": 3}.get(tipo.tipo_ciclo, 1)
    pessoa_virtual = SimpleName

[truncado em 20000 de 27898 caracteres]

## 21/12 01:59 · sessao 8d0b337e0125 · DIA-DA-BATIDA-JUIZ-UNICO · sonda · origem=Code

RESUMO: casos 59 | juiz certo 16 | juiz errado 12 | indecidivel 31 | proximo: corrigir o reconhecimento da continuidade do plantao no juiz | onde: app/ponto/turnos.py:1283

## Critério da sonda

A L-085 atribui toda a jornada ao dia em que começou o plantão, inclusive os trechos trabalhados depois da meia-noite. `app/docs/LEIS.md:119`.

O anexo contém 59 casos. Utilizei os cabeçalhos `CASO`, as batidas `B` e os turnos `T` fornecidos. A reexecução do `mede.py`, os arquivos de logs, o cadastro efetivo, os marcos DNA e os papéis da ata estão [nao verificado].

**Há seis divergências entre o dia do juiz informado no cabeçalho e o dia do turno `T` apresentado.** Isso importa porque o motor consulta `turnos_de_batidas`, enquanto `turnos_do_colab` fornece também os papéis da ata e trabalha por segmentos de vínculo. `app/ponto/motor_calculo_v2.py:975-985`, `app/ponto/turnos.py:1905`, `app/ponto/turnos.py:1958-1961`. A origem exata do dia informado em cada cabeçalho está [nao verificado].

As tabelas usam o turno `T` como resposta de `turnos_do_colab`. A classificação pela L-085 é uma leitura da geometria das batidas apresentadas. Os minutos são os do cabeçalho da medida.

## A. MUDO_OUTRO_DIA — 15 casos

O mapa do motor só registra instantes de batidas com tipo gravado `E`. Uma batida gravada `S`, mesmo reconhecida como entrada pelo juiz, pode ficar sem chave e receber o dia civil. `app/ponto/motor_calculo_v2.py:987-998`, `app/ponto/motor_calculo_v2.py:2660-2663`.

Fonte das batidas de cada linha: `CASO` correspondente no anexo. Dia pela regra: `app/docs/LEIS.md:119`.

| Col | Batida em questão | Batidas relevantes, localtime | Motor | Juiz cabeçalho | Juiz T | L-085 | Julgamento | Min |
|---|---|---|---|---|---|---|---|---:|
| col354 | 24/09 07:01 | 23/09 06:59E 11:08S 12:00E 16:02E → 24/09 07:01S 11:27E 12:30S 16:00E | 24/09 | 23/09 | 24/09 | 24/09 | Jornada diurna nova. T certo, motor certo, cabeçalho errado | 475 |
| col354 | 25/09 07:01 | 24/09 07:01S 11:27E 12:30S 16:00E → 25/09 07:01S 11:20E 12:22S 16:04E | 25/09 | 24/09 | 25/09 | 25/09 | Jornada diurna nova. T certo, motor certo, cabeçalho errado | 476 |
| col999 | 10/11 07:56 | 09/11 17:01E → 10/11 07:56S 11:05E 12:02S 16:56E | 10/11 | 09/11 | 10/11 | 10/11 | Jornada diurna nova. T certo, motor certo, cabeçalho errado | 479 |
| col999 | 11/11 07:51 | 10/11 07:56S 11:05E 12:02S 16:56E → 11/11 07:51S 10:59E 12:11S 17:03E | 11/11 | 10/11 | 11/11 | 11/11 | Jornada diurna nova. T certo, motor certo, cabeçalho errado | 467 |
| col37 | 15/11 02:00 | 15/11 02:00S 03:00E 07:01S | 15/11 | 14/11 | 14/11 | ? | Provável plantão da véspera. Entrada inicial ausente [nao verificado] | 0 |
| col200 | 30/10 02:00 | 28/10 22:00E → 29/10 02:00S 03:00E 06:00S. Em 30/10, 02:00S 03:00E 06:00S | 30/10 | 29/10 | 29/10 | ? | Padrão noturno, provável entrada inicial faltante [nao verificado] | 0 |
| col727 | 11/11 01:00 | 11/11 01:00S 02:00E 07:07S | 11/11 | 10/11 | 10/11 | ? | Provável plantão da véspera. Entrada inicial ausente [nao verificado] | 0 |
| col841 | 16/11 03:53 | 15/11 18:48E → 16/11 03:53S 06:51E | 16/11 | 15/11 | 16/11 | 15/11 | T e motor errados pela sequência E–S. Cabeçalho certo | 0 |
| col37 | 15/12 02:00 | 15/12 02:00S 03:00E 07:01S | 15/12 | 14/12 | 14/12 | ? | Mesmo padrão de novembro, início real ausente [nao verificado] | 0 |
| col272 | 04/12 00:42 | 04/12 00:42S 01:37E 05:54S | 04/12 | 03/12 | 03/12 | ? | Provável plantão anterior com entrada faltante [nao verificado] | 0 |
| col515 | 07/12 01:51 | 07/12 01:51S 02:50E 06:59S | 07/12 | 06/12 | 06/12 | ? | Provável pausa do plantão anterior, início ausente [nao verificado] | 0 |
| col852 | 16/12 01:00 | 16/12 01:00S 01:55E 06:57S | 16/12 | 15/12 | 15/12 | ? | Provável plantão anterior, entrada inicial ausente [nao verificado] | 0 |
| col857 | 06/12 00:59 | 04/12 21:03E → 05/12 01:04S 07:00S. Em 06/12, 00:59S 02:01E 06:57S | 06/12 | 05/12 | 05/12 | ? | Padrão noturno observado. Início do plantão específico ausente [nao verificado] | 0 |
| col992 | 18/12 00:00 | 17/12 19:36E → 18/12 00:00S 01:02E 03:00S 05:00S | 18/12 | 17/12 | 18/12 | 17/12 | T e motor errados. Sequência de plantão noturno com pausa após meia-noite | 0 |
| col1105 | 18/12 02:00 | 17/12 17:50E → 18/12 02:00S 02:35E 02:59S 05:59S | 18/12 | 17/12 | 17/12 | 17/12 | Juiz certo, motor errado. A batida integra o T de 17/12 | 0 |

### A.1 — O juiz leu a marca como saída da véspera?

- **col354 e col999, quatro casos:** `T` apresenta a própria batida `S` como ponta inicial da jornada diurna. Os 1.897 minutos já estão no dia sustentado pela L-085 no motor. A diferença de dia está no cabeçalho da medida. O juiz pode reinterpretar o tipo gravado conforme o papel da ata. `app/ponto/turnos.py:1186-1189`, `app/ponto/turnos.py:1384-1389`.

- **col37, col200, col727, col272, col515, col852 e col857, oito casos:** `T` apresenta a hora da batida `S` como início do turno atribuído à véspera. Falta a entrada anterior que confirmaria o começo real. A hipótese de plantão iniciado na véspera é forte pelo padrão noturno observado. O cadastro específico está [nao verificado]. `app/ponto/turnos.py:308-331`.

- **col841 e col992:** há `E` na véspera seguida da `S` em questão na madrugada. `T` deixa a entrada anterior aberta e apresenta a madrugada como turno civil separado. Pela sequência observada, a `S` pertence ao plantão da véspera. A alimentação que provocou essa separação está [nao verificado]. `app/docs/LEIS.md:119`, `app/ponto/turnos.py:1389-1427`.

- **col1105:** o turno apresentado começa em 17/12 às 17:50 e termina em 18/12 às 02:59, com quatro batidas. A `S` das 02:00 pertence ao turno da véspera e aparenta ser a ida à pausa. O juiz atribui corretamente o dia 17/12. `app/docs/LEIS.md:119`.

### A.2 — MUDO_fora_de_turno

| Col | Batida | Plantão anterior | Motor | Juiz | L-085 | Min |
|---|---|---|---|---|---|---:|
| col277 | 03/10 06:56E | 02/10 18:30E → 03/10 01:01S 02:32E 06:34S | 02/10 | None | ? | 0 |
| col277 | 19/10 06:56E | 18/10 18:30E → 19/10 01:01S 02:02E 06:32S | 18/10 | None | ? | 0 |

**Confirmados os dois casos com zero minuto no anexo.** Ambos têm uma entrada suplementar após um plantão fechado de quatro batidas. A finalidade da marca suplementar e seu pertencimento a uma jornada estão [nao verificado]. O código permite consumir determinadas marcas internas sem turno corrente. O predicado efetivamente acionado nesses casos está [nao verificado]. `app/ponto/turnos.py:1378-1383`, `app/ponto/turnos.py:1402-1408`.

## B. HERANCA — `motor_calculo_v2.py:2691`

O motor pode transmitir `_prev_dj` ao período seguinte quando o intervalo entre períodos está entre zero e seis horas. Essa transmissão pode ser sucessiva. O ramo possui exceções para cobertura de turno partido e virada de vínculo. `app/ponto/motor_calculo_v2.py:2665-2694`, `app/ponto/motor_calculo_v2.py:2707`.

### B.1 — Cinco jornadas inteiras

As cinco sequências apresentam jornadas extensas iniciadas perto das 07h, com encerramento à noite do próprio dia. A leitura pela L-085 dá o dia civil da nova entrada. Fonte das batidas: anexo. Regra: `app/docs/LEIS.md:119`.

| Col | Entrada | Batidas relevantes, localtime | Motor | Juiz T | L-085 | Quem erra | Min |
|---|---|---|---|---|---|---|---:|
| col922 | 26/10 07:00 | 25/10 23:06E → 26/10 03:20S. 26/10 07:00E 23:10S | 25/10 | 26/10 | 26/10 | Motor. Jornada nova de 16h10 | 970 |
| col922 | 28/10 07:02 | 27/10 23:07E → 28/10 03:51S. 28/10 07:02E 23:06S | 27/10 | 28/10 | 28/10 | Motor. Jornada nova de 16h04 | 964 |
| col922 | 16/12 07:09 | 15/12 23:11E → 16/12 05:12S. 16/12 07:09E 23:39S | 15/12 | 16/12 | 16/12 | Motor. Jornada nova de 16h30 | 990 |
| col627 | 18/12 07:06 | 17/12 18:56E → 18/12 02:00S 03:00E 06:56S. 18/12 07:06E 13:03S 14:03E 19:00S | 17/12 | 18/12 | 18/12 | Motor. Plantão noturno completo seguido de jornada diurna | 653 |
| col220 | 20/12 07:00 | 19/12 21:30E → 20/12 03:08S 04:30S. 20/12 07:00E 22:13S | 19/12 | 20/12 | 20/12 | Motor. Jornada nova de 15h13 | 913 |
| **Total** | | | | | | **5 juiz certo** | **4.490** |

O caso de col627 demonstra por que o intervalo de apenas dez minutos entre dois períodos é insuficiente para decidir continuidade. O primeiro plantão já apresenta entrada, pausa, retorno e saída final. `app/docs/LEIS.md:119`, `app/ponto/motor_calculo_v2.py:2666-2691`.

### B.2 — Os 13 trechos de madrugada com minutos positivos

| Col | Entrada | Batidas relevantes, localtime | Motor | Juiz T | L-085 | Julgamento | Min |
|---|---|---|---|---|---|---|---:|
| col439 | 11/10 02:22 | 10/10 09:00E 16:00S 18:57E 21:00S → 11/10 02:22E 03:43S | 10/10 | 11/10 | 11/10 | Motor erra. Jornada anterior diurna, encerrada às 21h, seguida de intervalo de 5h22 | 81 |
| col788 | 26/09 03:54 | 25/09 07:05E 21:55S → 26/09 03:54E 04:53S | 25/09 | 26/09 | 26/09 | Motor erra. Jornada anterior extensa, seguida de intervalo de 5h59 | 59 |
| col174 | 15/11 05:30 | 14/11 18:31E → 15/11 04:30S 05:30E 06:33S | 14/11 | 15/11 | 14/11 | Juiz erra. Retorno após pausa de 1h dentro do plantão noturno | 62 |
| col922 | 27/10 03:35 | 26/10 07:00E 23:10S → 27/10 03:35E 04:40S | 25/10 | 27/10 | 27/10 | Motor erra. Novo trecho após jornada de 16h10 e intervalo de 4h25 | 65 |
| col922 | 29/10 04:07 | 28/10 07:02E 23:06S → 29/10 04:07E 07:02S | 27/10 | 29/10 | 29/10 | Motor erra. Novo trecho após jornada de 16h04 e intervalo de 5h01 | 174 |
| col382 | 18/12 00:58 | 17/12 19:24E → 18/12 00:07S 00:58E 04:58S | 17/12 | 18/12 | 17/12 | Juiz erra. Retorno da pausa de 51 min | 239 |
| col382 | 19/12 01:27 | 18/12 19:25E → 19/12 00:47S 01:27E 05:03S | 18/12 | 19/12 | 18/12 | Juiz erra. Retorno da pausa de 40 min | 215 |
| col382 | 20/12 03:01 | 19/12 19:25E → 20/12 01:37S 03:01E 05:01S | 19/12 | 20/12 | 19/12 | Juiz erra. Retorno da pausa de 1h24 | 119 |
| col474 | 18/12 01:00 | 17/12 19:35E → 18/12 00:00S 01:00E 05:00S | 17/12 | 18/12 | 17/12 | Juiz erra. Retorno da pausa de 1h | 239 |
| col474 | 19/12 01:00 | 18/12 19:34E → 19/12 00:00S 01:00E 05:00S | 18/12 | 19/12 | 18/12 | Juiz erra. Mesmo padrão da noite anterior | 240 |
| col922 | 19/12 06:16 | 18/12 23:51E → 19/12 05:16S 06:16E 09:23S | 18/12 | 19/12 | ? | Provável retorno após pausa de 1h. Há também padrão de trabalho matinal com saída às 09:24. Cadastro decisivo [nao verificado] | 187 |
| col1069 | 09/12 01:05 | 08/12 18:04E 23:54S → 09/12 01:05E 05:58S | 08/12 | 09/12 | 08/12 | Juiz erra. Retorno da pausa de 1h11 | 292 |
| col1102 | 19/12 01:00 | 18/12 18:56E → 19/12 00:00S 01:00E 06:55S | 18/12 | 19/12 | 18/12 | Juiz erra. Retorno da pausa de 1h | 354 |
| **Total** | | | | | | **4 certos, 8 errados, 1 indecidível** | **2.326** |

Fonte: `CASO`, `B` e `T` correspondentes do anexo. Classificação por `app/docs/LEIS.md:119`. Os horários contratuais exatos estão [nao verificado].

### B.3 — Onde está o erro do juiz nos retornos de pausa

Há oito casos positivos nos quais a herança do motor preserva o dia sustentado pela L-085, somando **1.760 minutos**.

O mecanismo a examinar primeiro está em `app/ponto/turnos.py:1241-1290`, dentro de `_vespera`. A guarda de `:1283-1286` devolve `None` quando encontra qualquer turno da véspera fechado dentro daquele dia civil ou ainda aberto. `_data_do_turno` então pode devolver o dia civil em `:294-295`.

| Caso | Evidência do anexo | Sítio do juiz |
|---|---|---|
| col1069 09/12 | Primeiro trecho fecha em 08/12 às 23:54. Retorno às 01:05 | `app/ponto/turnos.py:1283-1286`. A guarda corresponde à geometria apresentada |
| col1102 19/12 | Há também um turno curto em 18/12, 10:35–10:41, antes do plantão noturno | `app/ponto/turnos.py:1283-1286`. Esse fechamento civil pode bloquear a consulta à véspera |
| col382 19 e 20/12 | O T da madrugada anterior já foi atribuído ao dia civil e nele encerrou | `app/ponto/turnos.py:1283-1286`. O erro anterior pode bloquear a continuidade da noite seguinte |
| col474 19/12 | O T anterior das 01:00–05:00 foi atribuído a 18/12 | `app/ponto/turnos.py:1283-1286`. Mesmo mecanismo de propagação |
| col174 15/11 | Saída às 04:30, retorno às 05:30, saída final às 06:33 | `app/ponto/turnos.py:1472-1499`, `app/ponto/turnos.py:1287-1290`, `app/ponto/turnos.py:294-316`. Ramo efetivo [nao verificado] |
| col382 18/12 | Primeiro trecho cruza meia-noite, seguido de pausa de 51 min | Mesmos sítios de col174. Ramo efetivo [nao verificado] |
| col474 18/12 | Primeiro trecho cruza meia-noite, seguido de pausa de 1h | Mesmos sítios de col174. Ramo efetivo [nao verificado] |

A decisão de separar a jornada também pode nascer anteriormente, no reconhecimento da pausa. O pareador considera os marcos, a distância das bordas e a marcação interna pela ata. Se a primeira `S` fecha o turno, a `E` seguinte abre outro. `app/ponto/turnos.py:1318-1333`, `app/ponto/turnos.py:1363-1383`, `app/ponto/turnos.py:1472-1499`, `app/ponto/turnos.py:1424-1427`.

Para localizar o ramo efetivo de cada caso faltam `marcos_por_dia`, `marcos_intervalo`, `papel_por_minuto` e os carimbos das batidas. [nao verificado]

### B.4 — Caso positivo adicional às 07:03

O anexo contém ainda um trecho positivo posterior às 07h.

| Col | Entrada | Batidas relevantes, localtime | Motor | Juiz T | L-085 | Julgamento | Min |
|---|---|---|---|---|---|---|---:|
| col219 | 14/11 07:03 | 13/11 19:07E → 14/11 02:00S 04:11S 05:11S 07:03E 07:04S | 13/11 | 14/11 | ? | Sequência de três S e par final de um minuto. Pode ser ajuste, cauda ou jornada distinta [nao verificado] | 1 |

### B.5 — Demais 23 casos HERANCA com zero minuto

Fonte das batidas: anexo. Regra aplicada: `app/docs/LEIS.md:119`. `?` indica pertencimento indecidível com as marcas disponíveis.

| Col | Entrada | Batidas relevantes, localtime | Motor | Juiz T | L-085 | Julgamento | Min |
|---|---|---|---|---|---|---|---:|
| col439 | 11/10 07:28 | 11/10 02:22E 03:43S 07:28E | 10/10 | 11/10 | 11/10 | Motor erra. Compatível com o novo dia já iniciado na madrugada | 0 |
| col516 | 23/09 07:04 | 22/09 19:06E 22:14S → 23/09 01:00E 07:04S 07:04E | 22/09 | 23/09 | ? | Duas PKs com tipos diferentes no mesmo minuto [nao verificado] | 0 |
| col788 | 26/09 06:00 | 26/09 03:54E 04:53S 06:00E | 25/09 | 26/09 | 26/09 | Motor erra. Compatível com a jornada nova da madrugada | 0 |
| col820 | 06/10 00:11 | 05/10 20:14E 21:22S → 06/10 00:11E | 05/10 | 06/10 | ? | Retorno após 2h49 possível. Saída ausente | 0 |
| col879 | 17/10 08:00 | 16/10 19:55E → 17/10 00:00S 01:00E 05:00S 08:00E | 16/10 | 17/10 | ? | Plantão completo e entrada suplementar aberta | 0 |
| col922 | 27/09 12:09 | 26/09 23:09E → 27/09 07:00S 12:09E | 26/09 | 27/09 | ? | Provável jornada nova. Saída ausente | 0 |
| col949 | 17/10 01:32 | 16/10 18:00E → 17/10 00:26S 01:32E 06:00E | 16/10 | 17/10 | ? | Provável retorno após 1h06. Entradas sucessivas sem saída | 0 |
| col81 | 12/11 00:05 | 11/11 15:58E 18:36S 19:37E → 12/11 00:00S 00:05E | 11/11 | 12/11 | ? | Entrada suplementar cinco minutos após jornada completa | 0 |
| col130 | 30/10 07:06 | 29/10 18:56E → 30/10 00:33E 01:31S 07:06E | 29/10 | 30/10 | ? | Entradas sucessivas e retorno aberto após 5h35 | 0 |
| col220 | 11/11 06:00 | 10/11 21:54E → 11/11 03:35S 04:31S 06:00E | 10/11 | 11/11 | ? | Duas S sucessivas, retorno aberto | 0 |
| col250 | 07/11 08:00 | 06/11 18:00E → 07/11 01:00S 02:00E 06:01S 08:00E | 06/11 | 07/11 | ? | Plantão completo seguido de entrada aberta | 0 |
| col515 | 28/10 07:10 | 27/10 18:52E → 28/10 01:50S 02:48E 07:01S 07:10E | 27/10 | 28/10 | ? | Entrada nove minutos após plantão completo | 0 |
| col820 | 29/10 00:43 | 28/10 19:06E 23:28S → 29/10 00:43E | 28/10 | 29/10 | ? | Provável retorno após 1h15. Saída correspondente ausente | 0 |
| col820 | 04/11 00:32 | 03/11 16:53E 21:20S → 04/11 00:32E | 03/11 | 04/11 | ? | Intervalo de 3h12 e entrada aberta | 0 |
| col1011 | 04/11 06:09 | 03/11 18:07E → 04/11 00:35S 06:09E | 03/11 | 04/11 | ? | Intervalo de 5h34 e entrada aberta | 0 |
| col250 | 19/12 08:00 | 18/12 18:00E → 19/12 01:00S 01:59E 06:00S 08:00E | 18/12 | 19/12 | ? | Plantão completo e entrada suplementar aberta | 0 |
| col474 | 20/12 01:00 | 19/12 19:31E → 20/12 00:00S 01:00E 05:00S | 19/12 | 20/12 | 19/12 | Juiz erra. Terceira repetição do mesmo plantão com pausa de 1h | 0 |
| col474 | 21/12 01:00 | 20/12 19:34E → 21/12 00:00S 01:00E | 20/12 | 21/12 | 20/12 | Juiz erra pelo padrão repetido nos três plantões anteriores. Saída final ausente | 0 |
| col865 | 14/12 05:24 | 13/12 19:51E 23:56E → 14/12 00:56S 05:24E | 13/12 | 14/12 | ? | Entradas sucessivas, intervalo de 4h28 e retorno aberto | 0 |
| col922 | 11/12 05:51 | 10/12 23:09E → 11/12 04:46S 05:51E | 10/12 | 11/12 | ? | Provável retorno após 1h05. Saída ausente | 0 |
| col1052 | 10/12 06:11 | 09/12 21:00E → 10/12 02:01S 03:00E 05:00S 06:11E | 09/12 | 10/12 | ? | Plantão completo seguido de entrada suplementar | 0 |
| col1052 | 13/12 11:00 | 12/12 19:13E → 13/12 01:00S 02:00E 07:00S 11:00E | 12/12 | 13/12 | ? | Provável jornada nova. Entrada aberta quatro horas depois | 0 |
| col1103 | 21/12 00:22 | 20/12 18:54E 23:21S → 21/12 00:22E | 20/12 | 21/12 | ? | Provável retorno após 1h01. Saída final ausente | 0 |

Nos 19 casos marcados `?`, a natureza da entrada suplementar está [nao verificado]. O zero representa o minuto informado pela medida. Col474 em 20/12, por exemplo, apresenta um turno fechado das 01:00 às 05:00, embora o cabeçalho indique zero.

## Contagem por classe

Contagem dos cabeçalhos do anexo, com julgamento segundo `app/docs/LEIS.md:119`.

| Classe | Casos | Juiz T certo | Juiz T errado | Indecidível | Minutos |
|---|---:|---:|---:|---:|---:|
| A — MUDO_OUTRO_DIA | 15 | 5 | 2 | 8 | 1.897 |
| A — MUDO_fora_de_turno | 2 | 0 | 0 | 2 | 0 |
| B — Jornadas inteiras | 5 | 5 | 0 | 0 | 4.490 |
| B — Madrugada positiva | 13 | 4 | 8 | 1 | 2.326 |
| B — Positivo às 07:03 | 1 | 0 | 0 | 1 | 1 |
| B — Zero minuto | 23 | 2 | 2 | 19 | 0 |
| **Total** | **59** | **16** | **12** | **31** | **8.714** |

Se a contagem utilizar o dia indicado no cabeçalho da medida como resposta do juiz, são **14 certos, 14 errados e 31 indecidíveis**, em consequência das seis divergências demonstradas na tabela A.

## Lista dos indecidíveis

As 31 entradas com `?` estão individualizadas nas tabelas, com seus respectivos motivos. A distribuição é:

- **8 sem entrada inicial observada**, em A. O começo real do plantão está [nao verificado].
- **2 sem turno reclamante**, ambos col277. Zero minuto confirmado pelo anexo.
- **1 retorno matinal positivo**, col922 em 19/12. A pausa de uma hora favorece a véspera, enquanto a repetição da saída às 09:24 permite a hipótese de bloco matinal independente.
- **1 par de um minuto**, col219 em 14/11. A sequência de saídas sucessivas torna ambígua a marca das 07:03.
- **19 entradas de zero minuto**, em B. Faltam o fechamento, a identificação da marca suplementar ou a confirmação de continuidade do plantão.

## Próximo passo

A prioridade é resolver os oito retornos de pausa positivos do juiz, incluindo a propagação em col382 e col474. A remoção da herança em `app/ponto/motor_calculo_v2.py:2691` hoje deslocaria **1.760 minutos** desses casos para o dia civil indicado em `T`, contrariando a leitura das jornadas pela L-085.

A investigação deve começar pela guarda de `app/ponto/turnos.py:1283-1286` e pelo reconhecimento de pausa em `app/ponto/turnos.py:1472-1499`. A confirmação dos predicados efetivamente acionados exige os marcos e papéis da ata ausentes do anexo. [nao verificado]

## 21/12 01:56 · sessao cdd547bc2c12 · - · - · origem=Ronald (tmux)

**C — por tipo de escala.** Projete todos os `TipoEscala` do catálogo global, utilizando um `EscalaColaborador` exclusivamente em memória, sem persistência. Para ciclos 12×36 e 24×48, simule respectivamente as duas e três fases possíveis. Para cada fase, consulte `eh_dia_trabalho` e `minutos_previstos_do_dia`, acumulando minutos e repousos somente quando todos os dias tiverem resposta. O intermitente fica indeterminado como carga contratual semanal. `app/escala/models.py:952–1004,1216,1399–1523`, `app/escala/utils.py:2395–2480`, `app/ponto/calculador/regras.py:366`.

Conte os colaboradores atualmente ativos das empresas 2, 3 e 4 por meio de `vinculos_do_dia_carregado`, cuja autoridade também é usada na lista de tipos da aplicação. O universo global permite apresentar tipos com zero ativos no recorte. `app/escala/alimentacao.py:332–345`, `app/escala/views.py:126–131,166–186`, `app/colaboradores/models.py:323`.

**B — repousos.** Considere trabalhado o dia publicado em `dia_da_jornada` com minutos trabalhados positivos ou minutos positivos fora da janela. Turno aberto, anomalia, ausência de batidas em dia previsto sem cobertura ou cadastro desconhecido deixam o resultado parcial. Pela célula, `trabalha=False` confirma repouso previsto, `True` confirma trabalho previsto e `None` ou célula ausente deixa a resposta indeterminada. `app/ponto/motor_calculo_v2.py:230–236,1325–1335,2780–2792`, `app/ponto/services/espelho.py:250,1031`, `app/ponto/services/efeito_ausencia.py:11–24,28,51–65`, `app/escala/models.py:1844–1847`.

A execução da nova projeção no Django de produção está [nao verificado].

## 21/12 01:56 · sessao a4f2f178ec04 · - · - · origem=Ronald (tmux)

- O item 3 confere. As réguas produtivas selecionam `relogio` ou `legais`. O ramo `semanal_44` existe no motor, com seleção produtiva ausente na cópia pesquisada. `app/core/regua_cct.py:40,378,428–459`, `app/ponto/motor_calculo_v2.py:3405–3476,3928`.
- `JORNADA_SEMANAL_MINUTOS` alimenta exclusivamente o saldo do banco, gravado no fechamento e na linha de ajuste do DiaPago. `app/ponto/motor_calculo_v2.py:3493,3717–3749`, `app/ponto/services/fechamento.py:1365,1457`, `app/ponto/services/dia_pago.py:384`.
- O TXT lê o `FechamentoMensal` gravado e suas rubricas enumeradas, sem saldo do banco. `app/folha/export.py:823–849,388–397,419–475`.
- Para medir o saldo mensal pela autoridade usada pelo cartão, chamar `fechamento_lido(pessoa, 12, 2026, agora=agora)` e ler `saldo_banco_horas`, registrando ausência de resposta. A porta respeita a guarda e usa objetos em memória no modo leitura. `app/ponto/services/fechamento.py:2166–2174,656–670,746,792–805`, `app/relatorios/cartao_pela_celula.py:55–68,107`.
- Para a borda temporal da semana, existe `dias_encerrados(..., motivos=True)` com alimentação de células e resposta por dia. `app/ponto/turnos.py:2096–2122`.
- A saída x_3 registra 15 pessoas que passam de zero para HE semanal positiva. O delta de 1.737,95733 minutos inclui também outras pessoas, totalizando pelo menos 21 afetadas pela redução do teto. A quantidade exata de afetados está [nao verificado].

## 21/12 01:54 · sessao c9aecb008231 · - · - · origem=Ronald (tmux)

**PA1–PA16:** Os três avais existem. FECHA-PA resolve 13 decisões, MOTOR resolve PA15 com zero minutos de dobra, PA9-PA10 resolve as duas restantes. A linha `lei:` permanece literalmente aberta no RELATO, embora as decisões posteriores estejam registradas. `app/docs/PROMPTS.md:3680,3733,3751`; `app/docs/RELATO.md:431,4417,4427,4429,4884,4980,12219,12221`.

**INTERVALO:** encerrada sem pouso em 20/12 às 19:06. A trava antiga permanece na linha da EC141. `app/docs/BACKLOG.md:2935,2026`; `app/docs/CORTES.md:388,920`; `app/docs/LEIS.md:585`.

**Impacto:** 15 novos positivos e 1.737,95733 minutos adicionais agregados, arredondados para 1.738. Se interpretado como 15 afetados ao todo, diverge. O máximo individual do delta é 600/7 minutos, portanto pelo menos 21 pessoas tiveram mudança positiva. `x_3_saida_1712b.txt:33`; `x_4_laudo_1712b.md:3`.

**Commit:** `e306d1243` está documentado na worktree `wt-ec141-main-1330`, com três commits sobre a main e voltas posteriores interrompidas por infraestrutura. `app/docs/RELATO.md:13106,13115,13420,13477`. A cópia carece de metadados Git. A ancestralidade atual da main e a integridade dos diffs estão [nao verificado].

## 21/12 01:49 · sessao bdc806491a39 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: confere | divergencias 0 | proximo: registrar o aval, guardar r14b e colher cl1 | onde: app/docs/BACKLOG.md:1930

## 1. Termos da lei viva

**DIA-DA-BATIDA-DIVIDA-A-ZERO-1812-1410 — confere.**

- “OBJETIVO: zerar a catraca DIVIDA_DIA_DA_BATIDA [...] cada sitio deixa de derivar o dia da batida e pergunta ao juiz ponto/turnos.py::dia_das_batidas, um sitio por vez, o motor so lendo o juiz que ja existe.” (`app/docs/CORTES.md:788`)
- “O ! do motor (motor_calculo_v2.py) vale so para os 14 sitios da catraca, cada um trocando a derivacao propria pela leitura do juiz; nada alem disso no motor.” (`app/docs/CORTES.md:789`)
- “PROIBIDO: juiz novo; afrouxar a catraca ou a allowlist; mudar regra de calculo junto com a troca do sitio.” (`app/docs/CORTES.md:791`)

O PRONTO exige dívida zero, célula verde, 20/20 e DIFF das competências 10, 11 e 12 antes de cada pouso que toque o motor. (`app/docs/CORTES.md:790`)

**MOTOR-VIRA-FATIA-V4-1912-1150 — confere.**

- Item (1): “MOTOR-LE-O-TURNO encerrada sem pouso, como a PAR; vira fatia k/N da DIA-DA-BATIDA-JUIZ-UNICO (nome canonico).” O portão recebe os 11 pares inteiros do HJ-026, os três domingos da comp 10, col879 de 16/10, col988 e os contraexemplos de verif_n1v e verif_n1y. “A entrada unica do juiz para as portas vem antes dos 14 sitios do motor.” (`app/docs/CORTES.md:851`)
- Item (2): “Mantido do 1020: os 14 sitios do motor no ! de 10/12 (COMBOIO-PELA-REGRA-1012-2130) sob as 4 invariantes; os 6 desenhos colhidos valem”. (`app/docs/CORTES.md:852`)

As quatro invariantes são:

1. “sem juiz novo”
2. “sem default fora do juiz nem data civil (sem dia = nao sei)”
3. “L-031/L-032/CLT 58 par.1, indenizacao SO pela flag”
4. “DIFF sombra + opus final”

(`app/docs/PROMPTS.md:3700`)

**DOIS-DO-TOPO-0612-2005, item (1) — confere.**

“PAREI ! motor-2691: :2691 fica no ACHADO-MOTORBASE-VAO-6H, dono VAO-DA-JORNADA-JUIZ (BACKLOG, aval QUATRO-B-0412-1335 item 3); a fatia 1 PAR segue com os 13.” (`app/docs/PROMPTS.md:3609`)

**TRES-NUM-0512-1830, item (3) — confere.**

“VAO-DA-JORNADA-JUIZ vira fatia da ESMERIL-V2, sem vez antes do 20/20”. (`app/docs/PROMPTS.md:3545`; `app/docs/BACKLOG.md:2416`)

O novo corte resolve expressamente a dependência circular de :2691. (`x_1_aval_motor14_volta.txt:4`; `app/ponto/tests/test_contract_no_batida_date.py:307-310,600-606`)

**ENTRADA-DE-OBRA-1112-1620 — confere.**

“nenhuma obra nova abre [...] sem o Codex responder, com arquivo:linha” às perguntas:

- “JA FAZ?”
- “QUANTO AFETA?”
- “CABE NA ORIGEM?”

(`CLAUDE.md:233-238`)

A lei viva inclui a quarta pergunta sobre dependência de juiz em obra e a emenda de apetite, que exige teto escrito e prioriza saídas existentes. (`app/docs/CORTES.md:863,922`)

**L-085 — confere.**

“A JORNADA PERTENCE AO DIA DE INICIO, inclusive para domingo, feriado, contagem de semana e DSR: hora depois da meia-noite herda o dia em que o plantao COMECOU, e nunca cria trabalho no dia seguinte”. (`app/docs/LEIS.md:119`)

## 2. Conferência dos números

| Medida | Comp 10 | Comp 11 | Comp 12 | Total |
|---|---:|---:|---:|---:|
| Pares | 8.143 | 8.424 | 8.122 | **24.689** |
| MUDO, mesmo dia | 31 | 28 | 34 | **93** |
| MUDO, outro dia | 2 | 6 | 7 | **15** |
| MUDO, fora de turno | 2 | 0 | 0 | **2** |
| HERANCA | 9 | 14 | 19 | **42** |

Fonte integral das somas: `x_2_r14b.out:3-77`.

- Sem resposta do mapa: 93 + 15 + 2 = **110**.
- Conhecidos pelo juiz: 93 + 15 = **108**.
- Os dois desconhecidos são col277, ambos com zero minuto. (`x_2_r14b.out:15-17`)

Todos os números conferem.

### Casos nominados

| Caso | Dia usado → dia do juiz | Minutos | Prova |
|---|---|---:|---|
| col354, 24/09 | 24/09 → 23/09 | 475 | x_2:19 |
| col354, 25/09 | 25/09 → 24/09 | 476 | x_2:20 |
| col999, 10/11 | 10/11 → 09/11 | 479 | x_2:44 |
| col999, 11/11 | 11/11 → 10/11 | 467 | x_2:45 |
| col922, 26/10 | 25/10 → 26/10 | 970 | x_2:33 |
| col922, 28/10 | 27/10 → 28/10 | 964 | x_2:35 |
| col922, 16/12 | 15/12 → 16/12 | 990 | x_2:61 |
| col627, 18/12 | 17/12 → 18/12 | 653 | x_2:58 |
| col220, 20/12 | 19/12 → 20/12 | 913 | x_2:49 |

Os 13 candidatos de madrugada também são identificáveis entre as ocorrências HERANCA com minutos positivos e horário anterior às 07h, distribuídos em 2 + 3 + 8. (`x_2_r14b.out:5-13,24-37,49-67`)

Que sejam efetivamente retornos de pausa, que os cinco casos sejam jornadas inteiras e qual seja o impacto no fechamento [nao verificado]. A saída contém marcas, dias e minutos, sem a reconstrução integral das jornadas.

## 3. Sítios e catracas

| Sítio | Conferência |
|---|---|
| `app/ponto/motor_calculo_v2.py:996` | Confere. O filtro guarda marcas cujo tipo começa por E. |
| `app/ponto/motor_calculo_v2.py:2663` | Confere. Na ausência de resposta do mapa, usa `entrada_local.date()`. |
| `app/ponto/motor_calculo_v2.py:2691` | Confere. Atribui `_prev_dj`, herdando o dia anterior sob as condições do intervalo e da geometria. |

O comportamento completo consta em `app/ponto/motor_calculo_v2.py:987-998,2660-2692`.

### Dívida J

| Função do motor | Sítios | Quantidade |
|---|---|---:|
| `_periodos_pelo_marco` | 626, 734, 735 | 3 |
| `_dia_do_turno_do_par` | 1054 | 1 |
| `_previsto_do_dia` | 1399 | 1 |
| `_intervalo_descontado_no_dia` | 1485 | 1 |
| `_julgar_pontualidade` | 2306, 2346, 2371, 2451, 2453, 2463 | 6 |
| `calcular_mes` | 2663, 2691 | 2 |
| **Total motor** | | **14** |

Os 16 sítios externos também conferem com o registro AST, totalizando **J = 30**. (`app/ponto/tests/test_contract_no_batida_date.py:173-174,238,244,251,255,258,299-345,391-410`)

Instrumentos vivos:

- `test_registro_por_sitio`, catraca que compara o registro com as ocorrências AST. (`app/ponto/tests/test_contract_no_batida_date.py:431-437`)
- `test_celula_vermelha_enquanto_houver_divida`, que mantém a célula vermelha enquanto J for positivo. (`app/ponto/tests/test_contract_no_batida_date.py:600-606`)
- `derivacoes_de_dia`, contador secundário de 47, composto por 44 funções B1 e três sítios nomeados. (`app/core/medida_turno_do_par.py:10-19,425-438`; `app/core/tests/test_medida_turno_do_par.py:131-132,518-550`)
- `ler`, leitor do contador no ESTADO. (`bin/turno_do_par_estado.py:24-43`)

Execução dinâmica das catracas [nao verificado].

### D7

Confere o sítio civil do coletor posicional em `app/ponto/propositor.py:341-368`. O reconciliador importa o coletor na linha 113 e o chama na 114. (`app/chamados/reconciliador.py:113-114`)

O mapa fornecido identifica D7 na bateria v3, parado. (`x_3_mapa_classes_b.md:20,27`) O RELATO confirma que D7 é o único restante da jan4, ainda com delta e RED pendentes. (`app/docs/RELATO.md:852,871-878`)

A inscrição nominal de D7 no registro original da bateria v3 [nao verificado].

## 4. O38 e mi7b

| Referência | Conferência |
|---|---|
| `app/chamados/services/validacao.py:912-913` | Retorno genérico “Pergunta validada e ponto gravado no espelho.” |
| `app/chamados/services/acoes_disputa.py:60-74` | Consumidor da mensagem. |
| `app/chamados/services/declaracao_texto.py:747-749` | Consumidor da mensagem. |
| `app/ponto/services/veredito_celula.py:310-315` | Consumidor da mensagem. |
| `app/chamados/tests/test_validar_diz_o_seu.py:87` | Exige a frase no caso de horário. |
| `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:289-290` | Exige a ausência da frase na recusa de folga. |

Os dois testes controlam a frase em situações distintas. A escolha pode ser materializada sem criar batida, conforme `app/chamados/services/materializacao.py:1865-1884,2184-2196`.

**A ordem proposta é compatível.** A partição da P14 separa fornecedores da mi7a e consumidores da mi7b. Depois do pouso da mi7b, a correção pode ser localizada no retorno da origem, preservando os consumidores e os controles existentes. (`app/docs/RELATO.md:850,858-859,875-876`; `app/chamados/services/validacao.py:912-913`)

O diff efetivo da mi7b, seus hunks específicos e seu pouso [nao verificado]. [nao verificado]

O fechamento da O38 às 01:32 [nao verificado]. A cópia registra o estado anterior da O38 e da ROTULO incorporada. O novo aval determina expressamente a redução e a devolução da ROTULO à linha própria. (`app/docs/BACKLOG.md:1500,2526`; `app/docs/RELATO.md:882-884,936`; `x_1_aval_motor14_volta.txt:6`)

## 5. Compatibilidade com a lei viva

- **Zona inviolável:** o ! é explícito, restrito aos 14 sítios e às quatro invariantes. Satisfaz o requisito de aval explícito do motor. (`CLAUDE.md:118-119,189-192`; `app/docs/CORTES.md:789,852`)
- **L-117:** a moratória admite lei por corte literal do Ronald. As alterações de ordem estão expressas no aval. (`app/docs/LEIS.md:140`; `x_1_aval_motor14_volta.txt:2-5`)
- **Proibições anteriores:** o aval preserva juiz único, catraca e competência exportada. O mapa fornecido também registra a proteção de escala e vínculo sem autorização. (`x_1_aval_motor14_volta.txt:2,7`; `x_3_mapa_classes_b.md:11`) O texto literal integral dos dois avais de 21/12 [nao verificado].
- **Classe `localdate`:** contém três sítios, incluindo D7. A retirada expressa de D7 para o último passo constitui a exceção de ordem determinada pelo novo corte. (`x_3_mapa_classes_b.md:20`; `x_1_aval_motor14_volta.txt:2,5`)
- **ORDEM-VIVA:** a DIA está à frente da raia PRODUTO, respeitada a precedência da cadeia de instrumentos quando houver passo andável. (`app/docs/BACKLOG.md:9,2025`)

### cl1 em voo

A cl1 continua na ordem autorizada. Sua classe tem um único sítio externo ao motor, em `app/ponto/services/fechamento.py:253`.

O construtor relata uso do juiz existente, conservação da geometria civil e baixa esperada de J de 30 para 29, com os 14 sítios do motor preservados. (`x_4_construtor_cl1.md:5-8,24-32`)

RED-CERTO, morte comportamental dos mutantes, suite e impacto financeiro da cl1 [nao verificado]. [nao verificado]

## 6. Passos andáveis

| Passo | Insumo ou condição |
|---|---|
| 1. Guardar r14b e registrar o aval conferido | Sessão com acesso à VM e registro em CORTES/BACKLOG. O destino já está determinado. `x_1_aval_motor14_volta.txt:1,9` |
| 2. Colher cl1 | Code executar RED-CERTO, mutantes, suite, medida de impacto e certificação. Baixa J30→29 após pouso. `x_4_construtor_cl1.md:1,18,24-32` | [nao verificado]
| 3. Preparar as demais classes externas | Brief por classe, RED, leitores, escritos, impacto e teto de uma volta. D7 reservado para o fim. `app/ponto/tests/test_contract_no_batida_date.py:173-345`; `x_1_aval_motor14_volta.txt:2,5` |
| 4. Preparar a entrada única e o portão MOTOR | Incorporar os casos do V4 e seus REDs. Pouso antes dos sítios do motor, conforme a ordem. `app/docs/CORTES.md:850-852` |
| 5. Escrever os casos RED de :2663 | Determinar pela L-085 e pelas jornadas completas a resposta dos 15 casos de outro dia, começando pelos quatro discriminantes nominais. Listar os dois desconhecidos. `x_1_aval_motor14_volta.txt:3`; `app/docs/LEIS.md:119` |
| 6. Preparar o dossiê de :2691 | Cinco casos nominais, 13 candidatos de madrugada e confirmação do dia de início. Se a autoridade errar, curá-la antes da retirada da herança. `x_1_aval_motor14_volta.txt:4` |
| 7. Preparar contrato novo de D7 | Colher o delta, estabelecer RED e atualizar seu destino. Construção por último. `app/docs/RELATO.md:852,871-878`; `x_1_aval_motor14_volta.txt:5` |
| 8. Atualizar o registro da O38 e da ROTULO | A sobra da O38 espera o pouso da mi7b. A ROTULO pode passar pelas perguntas de entrada. `x_1_aval_motor14_volta.txt:6`; `app/docs/CORTES.md:922` |

A sequência de execução do motor permanece :2663 sozinho, :2691 sozinho, demais 12 agrupados por função e D7 por último. Cada fatia que toque o motor exige DIFF 10/11/12 e teto de uma volta. (`x_1_aval_motor14_volta.txt:2,5,8`)

**Conclusão:** zero divergências demonstradas. A identificação Git efetiva do HEAD [nao verificado], pois a cópia não disponibilizou o repositório Git. A conferência utilizou somente a cópia e os anexos fornecidos.

## 21/12 01:47 · sessao cfad4269472d · - · - · origem=Ronald (tmux)

**Questões 1 e 5 — nenhuma divergência documental comprovada.**

- **DIA-DA-BATIDA-DIVIDA-A-ZERO-1812-1410** determina zerar `DIVIDA_DIA_DA_BATIDA`, autoriza expressamente os 14 sítios do motor, exige DIFF das competências 10, 11 e 12 antes de cada pouso e proíbe juiz novo, afrouxar a catraca ou alterar simultaneamente a regra de cálculo. `app/docs/CORTES.md:786-792`.
- **MOTOR-VIRA-FATIA-V4-1912-1150**, item (1), determina a entrada única do juiz antes dos 14 sítios e os casos da MOTOR como portão do pouso. Item (2) mantém os 14 sítios sob as quatro invariantes. `app/docs/CORTES.md:850-852`.
- As quatro invariantes são “(a) sem juiz novo (b) sem default fora do juiz nem data civil (sem dia = nao sei) (c) L-031/L-032/CLT 58 par.1, indenizacao SO pela flag (d) DIFF sombra + opus final”. `app/docs/PROMPTS.md:3700`.
- **DOIS-DO-TOPO-0612-2005**, item (1), atribui `:2691` à VAO-DA-JORNADA-JUIZ. **TRES-NUM-0512-1830**, item (3), determina que a VAO seja fatia da ESMERIL-V2, sem vez antes de 20/20. O corte novo resolve expressamente essa dependência. `app/docs/PROMPTS.md:3609,3545`, x_1, item (3).
- **ENTRADA-DE-OBRA-1112-1620** exige respostas a JA FAZ?, QUANTO AFETA? e CABE NA ORIGEM? Recebeu a quarta pergunta DEPENDE DE JUIZ EM OBRA? e a exigência de teto escrito. `CLAUDE.md:233-238`, `app/docs/CORTES.md:863,922`.
- **L-085** determina que a jornada pertence ao dia do início, inclusive após meia-noite. A identificação dos 13 trechos de madrugada como retornos de pausa permanece [nao verificado]. `app/docs/LEIS.md:119`.
- O `!` explícito de Ronald satisfaz a zona inviolável dentro dos 14 sítios autorizados. L-117 admite cortes literais de Ronald, como x_1. `CLAUDE.md:118-119,189-192`, `app/docs/LEIS.md:140`.
- O texto literal anterior de DIA-POR-CLASSE e TRES-RESPOSTAS está [nao verificado]. As proibições descritas no x_3 são compatíveis com x_1 e com as limitações do aval em `CLAUDE.md:189-192`.

## 21/12 01:47 · sessao ba3207af96ad · - · - · origem=Ronald (tmux)

**Questão 3 — confere. Divergências comprovadas: 0.**

- O mapa guarda somente marcas com `tipo` iniciado por `E`, associando seu instante ao dia do turno. `app/ponto/motor_calculo_v2.py:987-998`.
- O sítio `:2663` aplica o dia civil quando falta resposta do mapa. O sítio `:2691` substitui o dia pela herança do período anterior, sob as condições de distância, cobertura e virada. `app/ponto/motor_calculo_v2.py:2660-2692`.
- A dívida soma 14 sítios do motor e 16 externos, totalizando 30. `app/ponto/tests/test_contract_no_batida_date.py:173-174,238,244,251,255,258,299-345,391-410`.
- A catraca da dívida é `test_registro_por_sitio`. A célula permanece vermelha enquanto houver dívida. `app/ponto/tests/test_contract_no_batida_date.py:431-437,600-606`.
- O contador secundário `derivacoes_de_dia` registra 47 itens, sendo 44 funções B1 e três sítios nomeados. `app/core/medida_turno_do_par.py:10-19,425-438`, `app/core/tests/test_medida_turno_do_par.py:131-132,518-550`. Seu leitor no ESTADO é `bin/turno_do_par_estado.py:24-43`.
- D7 é o filtro civil do coletor posicional. O reconciliador importa o coletor na linha 113 e o chama na 114. `app/ponto/propositor.py:341-368`, `app/chamados/reconciliador.py:107-116`. O contrato jan4 registra exclusivamente D7, ainda com delta e RED pendentes. `app/docs/RELATO.md:852`.

Execução das catracas e identidade Git efetiva da cópia [nao verificado].

## 21/12 01:47 · sessao 6a5a757e4793 · - · - · origem=Ronald (tmux)

**Questão 4 — confere, com ressalvas de alcance.**

- `app/chamados/services/validacao.py:912-913` contém o retorno genérico indevido. A escolha pode ser materializada sem criar batida (`app/chamados/services/materializacao.py:1865-1884,2184-2196`).
- Os consumidores repassam a mensagem da origem: `app/chamados/services/acoes_disputa.py:60-74`, `app/chamados/services/declaracao_texto.py:747-749` e `app/ponto/services/veredito_celula.py:310-315`.
- `app/chamados/tests/test_validar_diz_o_seu.py:87` exige a frase no caso de horário. Já `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:289-290` exige sua ausência na recusa. Ambos são controles a preservar.
- A ordenação após mi7b é compatível com a separação entre fornecedores e consumidores registrada em `app/docs/RELATO.md:850,858-859`. Diff efetivo e pouso da mi7b [nao verificado].
- O fechamento das 01:32 [nao verificado]. A cópia registra o estado anterior de O38 e ROTULO em `app/docs/BACKLOG.md:1500,2526` e `app/docs/RELATO.md:882-884,936`. O aval determina expressamente uma nova ordem.

Nenhuma divergência comprovada nessa questão.

## 21/12 01:43 · sessao e2f5a76c1777 · P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: provar troca dos workers da mi7a2c e pousar mi7b | onde: app/chamados/services/materializacao.py:2484

## 1. Recorte dos 13 hunks B — CONFERE

Comparei os corpos de x_1 e x_8 com a partição de x_6.

| Hunk original B | Local na cópia |
|---|---|
| -21,6 | app/chamados/services/acoes_disputa.py:30 |
| -37,7 | app/chamados/services/acoes_disputa.py:47 |
| -150,20 | app/chamados/services/acoes_disputa.py:189 |
| -744,6 | app/chamados/services/declaracao_texto.py:747 |
| -816,7 | app/chamados/services/fio.py:819 |
| -825,6 | app/chamados/services/fio.py:828 |
| -947,22 | app/chamados/services/fio.py:953 |
| -113,7 | app/chamados/services/validacao.py:116 |
| -509,9 | app/chamados/views.py:512 |
| -310,6 | app/ponto/services/veredito_celula.py:313 |
| -83,6 | app/templates/chamados/partials/_pergunta_card.html:86 |
| -303,6 | app/templates/chamados/partials/modal_fio.html:306 |
| -24,6 | app/templates/ponto/partials/_veredito_dia.html:27 |

**13/13**, com corpos iguais. As três adaptações de coordenadas em `acoes_disputa.py` são exclusivamente posicionais. Os nove hashes de blob de produção calculados na cópia coincidem com os destinos de x_1 e x_8. A identidade do commit histórico permanece [nao verificado], pois a cópia carece de metadados Git. [nao verificado]

## 2. Portas de validação — CONFERE

- **Detalhe, inline, fio, modal e lote** convergem na casca que transporta `confirmar_implausivel` e `motivo_implausivel`. `app/chamados/views.py:534`, `app/chamados/views_cobrar.py:226`, `app/chamados/services/fio.py:885`, `app/chamados/services/validacao.py:1244`, `app/chamados/services/acoes_disputa.py:27-31`.
- **Resolver** transporta os mesmos dois campos ao escritor. `app/ponto/services/veredito_celula.py:310-316`.
- **Declaração textual** perdeu a confirmação automática. Pode gravar a resposta canônica, deixando a pergunta RESPONDIDA, pendente de validação fundamentada. `app/chamados/services/declaracao_texto.py:735-749`.
- **Recusa** sem confirmação, sem motivo, com espaços ou motivo acima de 300 caracteres antecede carimbo e plantio. A trilha irregistrável também impede o aceite. `app/chamados/services/validacao.py:795-841`.
- **Plausível e folga** conservam o caminho anterior, com controles positivos de persistência e auditoria. `app/chamados/services/validacao.py:795-809,907-912`, `app/chamados/tests/test_implausivel_exige_motivo.py:196-233`.

A declaração textual de 08:03 diante do marco de 17:00 tem teste específico de ausência de validação, materialização e nova batida. `app/chamados/tests/test_implausivel_exige_motivo.py:403-417`.

## 3. L-111 — CONFERE, com uma ressalva

O grep independente das mensagens de regularização encontrou exclusivamente o helper e seus dois chamadores. Cada invocação emite uma chamada web e uma FCM quando o materializador informa materialização ou fechamento. `app/chamados/services/acoes_disputa.py:131-157,189`, `app/chamados/services/fio.py:954`.

Os testes conferem ausência de aviso sem plantio, aviso único por canal e repetição sequencial do POST após fechamento. `app/chamados/tests/test_implausivel_exige_motivo.py:485-559`.

**FILA 1 — aviso duplicado em regularizações concorrentes.**

Contraexemplo deduzido do código. Dois POSTs selecionam a mesma pergunta validada P, enquanto outra pergunta respondida Q mantém a disputa aberta. O primeiro materializa P. O segundo, ao reler P já materializada, incrementa `n_mat` e prossegue. Seu resultado também autoriza o aviso parcial, embora esse segundo ato não tenha materializado P. O contador pressupõe que a materialização ocorreu pela irmã no mesmo laço. `app/chamados/services/materializacao.py:2464-2499`, `app/chamados/services/acoes_disputa.py:133-155`.

Classificação FILA por comportamento herdado dos avisos incondicionais da BASE, sem regressão de dinheiro ou nova cópia do push. Destino ESMERIL do contrato de resultado do materializador. Ocorrência em produção [nao verificado]. [nao verificado]

## 4. Mistura de workers — CONFERE CONDICIONALMENTE

Os fornecedores exigidos por B estão presentes em A. O argumento novo é opcional e exclusivamente nomeado, e os dois símbolos auxiliares já existem. `app/chamados/services/validacao.py:705-707`, `app/chamados/services/acoes_disputa.py:13-16,131-157`.

Os testes de inline e Resolver exercitam importação anterior do escritor, operação plausível, recusa sem motivo e aceite fundamentado. `app/chamados/tests/test_implausivel_exige_motivo.py:112-167,320-373`. A execução com dois módulos oriundos de versões históricas diferentes permanece [nao verificado].

A mistura incompatível indicada em x_6:89 fica excluída **se a substituição integral dos workers for comprovada antes de B**. A prova do pouso exige: [nao verificado]

- Inventário não vazio dos PIDs anteriores ao HUP nas três cascas.
- Inventário posterior válido, com workers novos e nenhum PID anterior remanescente.
- Confirmação de que a mi7a2c estava publicada durante a substituição. [nao verificado]

O deploy pode prosseguir quando não consegue listar os PIDs anteriores. Também pode interpretar uma listagem posterior vazia como ausência dos antigos. A prova de rota roda em processo separado. `bin/deploy.sh:330-353,373-397`.

Na volta, reverter B, comprovar a troca dos workers e somente então admitir a reversão de A. `bin/deploy.sh:330-353`, `app/chamados/services/validacao.py:705-707`. Troca efetiva em produção [nao verificado].

## 5. Templates e permissão — CONFERE

| Tela | Campo e POST |
|---|---|
| Detalhe | app/templates/chamados/partials/_pergunta_card.html:80-91 |
| Modal/fio | app/templates/chamados/partials/modal_fio.html:300-311 |
| Resolver | app/templates/ponto/partials/_veredito_dia.html:16-33 |

Os três formulários possuem CSRF, `name="motivo_implausivel"`, `required` e `maxlength="300"`. O campo introduzido é estático e seu conteúdo segue pelo POST. Os leitores usam exatamente esse nome. `app/chamados/services/acoes_disputa.py:30`, `app/ponto/services/veredito_celula.py:313`.

A declaração textual entra após a conferência de permissão do chamado e do colaborador. O detalhe conserva o portão anterior e o Resolver conserva `regularizar_batida`. `app/chamados/services/fio.py:821-830`, `app/chamados/views.py:454-456,511-534`, `app/ponto/views.py:3559-3596`.

## 6. RED e mutantes — CONFERE

| Prova | Placar | Mordida identificada no código |
|---|---:|---|
| RED | 29 FAIL | Motivo descartado, formulário ausente, declaração fora do portão e avisos legados. `test_implausivel_exige_motivo.py:119-177,419-559` |
| M1 | 6 FAIL | POST fundamentado recusado pela casca comum. `test_implausivel_exige_motivo.py:163-167,338-346,604-613` |
| M2 | 1 FAIL | POST fundamentado recusado pelo Resolver. `test_implausivel_exige_motivo.py:359-373` |
| M3 | 2 FAIL | Confirmação automática produz a recusa de motivo ausente, contrariando o aviso de confirmação explícita. `test_implausivel_exige_motivo.py:403-417` |
| M4 | 12 FAIL | Duplicação detectada pelas contagens do helper e dos pushes. `test_implausivel_exige_motivo.py:511-545,582-588` | [nao verificado]
| M5 | 2 FAIL | Declaração deixa de alcançar a ação comum e a recusa de permissão. `test_implausivel_exige_motivo.py:437-475` |

Referências de testes da tabela sob `app/chamados/tests/`. [nao verificado]

O placar registra controle de 181 testes OK e exclusivamente FAIL nos REDs e mutantes, sem ERROR registrado. As asserções conferem com os defeitos introduzidos. Tracebacks individuais e execução RED específica do teste sem banco [nao verificado]. `x_4_placar.txt:1-7`, `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:254-264`.

A volta fornecida registra 21.156 testes, zero vermelhos, zero fora da catraca e Ruff zero para o hash solicitado. `x_5_volta.txt:1`. [nao verificado]

## 7. Classes de reprovação — CONFERE

- Segundo juiz — zero introduzidos. `app/chamados/juizes.py:2265`, `app/chamados/services/validacao.py:795`.
- Campo com dois significados — o motivo fundamenta o aceite e integra sua trilha. `app/chamados/services/validacao.py:800-831`.
- Consulta extra — nenhuma introduzida nos caminhos preexistentes pelos 13 hunks B. Medição de consultas em produção [nao verificado].
- Selo sem mordida — os cinco mutantes possuem falhas observadas compatíveis com seus respectivos defeitos. `x_4_placar.txt:3-7`.
- Dinheiro e exportada — as guardas K6 anterior e posterior ao ato permanecem. O plantio fundamentado passa pelo escritor existente. `app/chamados/services/validacao.py:811-813,868-878`, `app/ponto/services/veredito_celula.py:261-268`. Alterações efetivas em produção [nao verificado].

**Veredito:** mi7b apta ao pouso ordenado, condicionado à comprovação da troca dos workers da mi7a2c. `bin/deploy.sh:330-353`.

Nenhum arquivo criado, editado ou apagado.

## 21/12 01:39 · sessao 16da3152122f · BO-ROTULO-FILA-DO-VERIF-RF2 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO, mutantes e suite | onde: app/chamados/services/fio.py:314

Construção da i9 entregue sobre a base `7ee6c8afc3d317c52933f2bf6c1c06e2c7322abc`, conferida por `git rev-parse HEAD`.

A compilação dos seis arquivos solicitados terminou com rc 0. A execução dos testes e a morte dos mutantes permanecem **[nao verificado]**. [nao verificado]

## Decisões

**D1.** Preservada a união do universo do app com as perguntas das disputas eleitas, acrescentando as candidatas da janela. O C6 permanece a autoridade de vitalidade. `app/chamados/services/fio.py:342-406`, `app/chamados/services/pergunta_no_app.py:66-89`.

**D2 — B1.** A consulta inicial conserva as disputas sem perguntas. As disputas apontadas pelas perguntas carregadas substituem suas instâncias anteriores antes da eleição definitiva e da composição do fio. A reabertura administrativa ocorrida entre as consultas passa a integrar a mesma fotografia utilizada pelo cartão. `app/chamados/services/fio.py:337-362`.

**D3 — B2.** O par `resposta_colab` e `respondida_em` em memória recebe o resultado de `DecisaoPergunta.leitura` antes do julgamento C6. Essa projeção alimenta a espera, a correção e o serializador. `app/chamados/services/fio.py:401-405`, `app/chamados/services/fio.py:263-269`, `app/api/views.py:1098-1152`.

**D4 — B3.** A janela fornece ao GET a fotografia compartilhada. A consulta do app reúne as perguntas por PK, incluindo as exclusivas da janela, e aquece o memo existente com o mesmo `hoje` utilizado pela janela, pela correção e pelo rótulo. O caminho tradicional da janela conserva suas consultas. `app/chamados/services/janela_colab.py:87-129`, `app/chamados/services/pergunta_no_app.py:66-89`, `app/api/views.py:996-1012`, `app/chamados/juizes.py:936-978`.

**D5.** Preservados os critérios de eleição, a precedência do destino, a ordenação e a partição do app. A paridade executada com a i8 permanece **[nao verificado]**. `app/chamados/services/fio.py:157-195`, `app/chamados/services/pergunta_no_app.py:69-89`, `app/api/views.py:1013-1020,1159-1161`.

A carga SQL passou a incluir candidatas à eleição de container antes de conhecer a vencedora. O recorte do universo julgado é realizado depois da eleição. O custo dessa ampliação permanece **[nao verificado]**. `app/chamados/services/fio.py:342-362,387-406`.

## RED-CERTO

**T1 — B1.** `test_RED_i9_B1_reabertura_antes_da_consulta_das_perguntas` executa a reabertura administrativa real imediatamente antes da consulta ORM das perguntas. Exige a pergunta recém-nascida, sua disputa eleita, a espera do titular e a indisponibilidade de correção. Na i8, a falha esperada é `disputa_id=None`. `app/api/tests/test_rotulo_da_espera_no_app.py:428-458`.

**T2 — B2, resposta.** `test_RED_i9_B2_resposta_entre_consulta_e_prefetch` executa o POST real de resposta entre a consulta principal e o prefetch. Exige texto, instante, apresentação, rótulo e disponibilidade de correção coerentes. Na i8, a falha esperada é a coluna de resposta vazia. `app/api/tests/test_rotulo_da_espera_no_app.py:460-495`.

**T2 — B2, correção.** `test_RED_i9_B2_correcao_entre_consulta_e_prefetch` executa a solicitação real de correção na mesma fronteira. Exige a retirada do texto e do instante, a espera do titular e a indisponibilidade de nova correção. Na i8, a falha esperada é a exposição de «Confirmo.» após a retirada da resposta pelo ato. `app/api/tests/test_rotulo_da_espera_no_app.py:497-520`.

**T3 — B3.** `test_RED_i9_B3_encerrado_antigo_carrega_e_julga_uma_vez_por_pk` exercita dois chamados antigos encerrados, com disputas aberta e fechada. Inclui uma pergunta morta exclusiva do universo da janela. Exige uma materialização ORM e um julgamento frio por PK, além do conteúdo dos cartões. Na i8, a falha esperada é a repetição de PKs carregadas. `app/api/tests/test_rotulo_da_espera_no_app.py:522-561`.

**T4.** Os testes anteriores e suas asserções foram preservados. R1–R10, titular gestor, C1, OS6, paridade dos leitores e tetos de consultas permanecem pendentes da execução pelo Code. `app/api/tests/test_rotulo_da_espera_no_app.py:103-426`, `app/chamados/tests/test_c1_janela_colab.py:139-228`, `app/folha/tests/test_os6_botao_do_dia_c6.py:301-326`.

## Comandos para certificação pelo Code

Recorte de controle, incluindo os testes anteriores e os quatro REDs novos. [nao verificado]

```bash
copia=/home/ronald/wt-codex-bo-rotulo-fila-do-verif-rf2-012503
bash "$copia/bin/suite.sh" --dir "$copia" --only "\ [nao verificado]
api.tests.test_rotulo_da_espera_no_app \
api.tests.test_chamados_v2_destino \
api.tests.test_f2_teto_consultas_app \
chamados.tests.test_c1_janela_colab \
chamados.tests.test_c2_endpoints_janela \
chamados.tests.test_contract_pergunta_viva \
chamados.tests.test_pergunta_no_app \
chamados.tests.test_e4c_f5_82c3c_cartao_misto \
folha.tests.test_os6_botao_do_dia \
folha.tests.test_os6_botao_do_dia_c2 \
folha.tests.test_os6_botao_do_dia_c3 \
folha.tests.test_os6_botao_do_dia_c4 \
folha.tests.test_os6_botao_do_dia_c5 \
folha.tests.test_os6_botao_do_dia_c6"
```

Recorte RED, para a base contendo os testes novos e para cada mutante aplicado individualmente à i9. [nao verificado]

```bash
copia=/home/ronald/wt-codex-bo-rotulo-fila-do-verif-rf2-012503
classe=api.tests.test_rotulo_da_espera_no_app.RotuloDaEsperaNoAppTest

bash "$copia/bin/suite.sh" --dir "$copia" --only "\ [nao verificado]
$classe.test_RED_i9_B1_reabertura_antes_da_consulta_das_perguntas \
$classe.test_RED_i9_B2_resposta_entre_consulta_e_prefetch \
$classe.test_RED_i9_B2_correcao_entre_consulta_e_prefetch \
$classe.test_RED_i9_B3_encerrado_antigo_carrega_e_julga_uma_vez_por_pk"
```

Execução dos comandos **[nao verificado]**.

## Mutantes

Os três patches passaram individualmente por `git apply --check --recount --unidiff-zero`, com rc 0, sobre a árvore entregue. A morte pelos testes permanece **[nao verificado]**. [nao verificado]

### M1 — Volta a eleger antes da carga

Deve morrer em T1 pela perda da disputa recém-reaberta. `app/api/tests/test_rotulo_da_espera_no_app.py:428-458`.

```diff
diff --git a/app/chamados/services/fio.py b/app/chamados/services/fio.py
--- a/app/chamados/services/fio.py
+++ b/app/chamados/services/fio.py
@@ -338,5 +338,5 @@
             chamado_ids=chamado_ids, historico_de=(colaborador_id,),
         )
-        por_pk = {d.pk: d for d in carregadas}
+        carga_disputas = _universo_das_disputas_do_fio((colaborador_id,), carregadas, abertas_por_container)
         proprio = Q(disputa__colaborador_id=colaborador_id)
         no_app = proprio & PerguntaDisputa.q_vivas()
@@ -353,12 +353,4 @@
             no_app=Case(When(no_app, then=Value(True)), default=Value(False), output_field=BooleanField()),
         ))
-        for p in perguntas:
-            if p.disputa.chamado_id is not None:
-                por_pk[p.disputa_id] = p.disputa
-            else:
-                por_pk.pop(p.disputa_id, None)
-        carregadas = sorted(por_pk.values(), key=lambda d: (d.aberta_em, d.pk), reverse=True)
-        abertas_por_container = _abertas_por_container(carregadas)
-        carga_disputas = _universo_das_disputas_do_fio((colaborador_id,), carregadas, abertas_por_container)
     todas_disputas, disputas_proprias, disputas_abertas_ids, disputas_fechadas_ids = carga_disputas
     # ANCORA NO CHAMADO DO DIA, nao no chamado da disputa. `chamado_destino`
```

### M2 — Volta a expor as colunas cruas

Retira o alinhamento da projeção em memória ao ato carregado. Deve morrer nas duas variantes de T2. `app/api/tests/test_rotulo_da_espera_no_app.py:477-520`.

```diff
diff --git a/app/chamados/services/fio.py b/app/chamados/services/fio.py
--- a/app/chamados/services/fio.py
+++ b/app/chamados/services/fio.py
@@ -321,5 +321,5 @@
     """
     from django.db.models import BooleanField, Case, Q, Value, When
-    from chamados.models import DecisaoPergunta, PerguntaDisputa
+    from chamados.models import PerguntaDisputa

     # S81+S93-2 — anexa disputas (abertas E fechadas). Quando ha mais de
@@ -397,11 +397,4 @@
             if na_janela:
                 cartoes_antigos[cartao].append(p)
-            if not (p.no_app or p.disputa_id in abertas_ids or na_janela):
-                continue
-            # As instâncias vivem só neste GET. A projeção em memória recebe
-            # o par do ato carregado antes do C6, da correção e do payload.
-            leitura = DecisaoPergunta.leitura(p)
-            p.resposta_colab = leitura.resposta_colab
-            p.respondida_em = leitura.respondida_em
         perguntas_carregadas.extend(perguntas_do_fio)
     elif disputas_abertas_ids or disputas_fechadas_ids:
```

### M3 — Faz a janela julgar novamente

Descarta o memo das instâncias compartilhadas imediatamente antes da decisão de visibilidade. Deve morrer na contagem dos julgamentos frios de T3. `app/api/tests/test_rotulo_da_espera_no_app.py:559-561`.

```diff
diff --git a/app/chamados/services/janela_colab.py b/app/chamados/services/janela_colab.py
--- a/app/chamados/services/janela_colab.py
+++ b/app/chamados/services/janela_colab.py
@@ -111,4 +111,8 @@
             for p in perguntas_do_cartao:
                 por_chamado[chamado_que_lista(p)].append(p)
+        else:
+            for ps in por_chamado.values():
+                for p in ps:
+                    p.__dict__.pop('_pv_memo', None)
         with tranca_da_consulta(perguntas_do_cartao) if fotografia is None else nullcontext():
             com_pergunta.update(pk for pk, ps in por_chamado.items() if fio_vivo(ps, hoje=hoje))
```

## Prova local e limites

`python3 -m py_compile` terminou com rc 0 nos seis arquivos indicados, usando `PYTHONDONTWRITEBYTECODE=1` e um diretório temporário para o bytecode, removido após a compilação. `git diff --check` também terminou com rc 0.

O `git status --short` confirmou cinco arquivos modificados, todos dentro do escopo. O teste C1 existente foi conservado. Houve uma janela de conferência de 135 linhas em `app/api/tests/test_rotulo_da_espera_no_app.py:417-551`, excedendo a dieta de leitura.

**FILA O318 — compartilhamento dos insumos da projeção por marco.** Permanece fora desta volta, conforme D1. `app/api/views.py:1066-1091`, `app/chamados/services/declaracao_texto.py:612-620`.

LEI-AKITA: origem=app/chamados/services/fio.py:314; testemunha=app/chamados/juizes.py:936; RED=app/api/tests/test_rotulo_da_espera_no_app.py:428; quem-mais-le=app/chamados/views.py:235, app/chamados/models.py:2725, app/chamados/services/aviso_pendencia.py:9, app/chamados/services/cobranca.py:48; juizes novos=0; padrao=Single Source of Truth.

Certificação funcional, custo executado e ocorrência das corridas em produção **[nao verificado]**.

## 21/12 01:36 · sessao 230c1754cbf2 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: a | proximo: baratear o selo existente, preservar os 168 mutantes e medir sob carga normal | onde: app/docs/CORTES.md:817

**A lei já decidiu expressamente pela opção (a)** no corte TRES-PARADAS-1912-0850. O teto de 420 s permanece até haver medida com folga para reduzi-lo a 300 s. `app/docs/CORTES.md:762,817`

## 1. Onde o selo gasta tempo

O selo executa oito famílias de casos na origem, oito no controle e 168 mutantes, distribuídos em quatro lotes paralelos. São **184 execuções de famílias**, cada uma contendo várias verificações. Cada mutante percorre sua família de casos. `bin/tests/test_censo_antes_da_vaga.sh:28-33,136-165,2245-2567`

| Família | Passadas | Chamadas `_dj` por passada |
|---|---:|---:|
| rc, incluindo aval | 113 | 253 |
| pretool | 23 | 84 |
| topo | 9 | 21 |
| papel | 3 | 0 |
| import | 5 | 9 |
| linha | 8 | 3 |
| pertenca | 12 | 21 |
| caminho | 11 | 0 |

Contagem estática nominal dos casos e seus auxiliares em `bin/tests/test_censo_antes_da_vaga.sh:810-1472,1549-2130,2260-2567`.

Incluindo a preparação dos quatro lotes, são aproximadamente **31.043 pedidos ao executor `_dj`**, dos quais cerca de 29.800 executam o CLI do disjuntor ou sua variante com injeção. Condicionais dos mutantes podem alterar a contagem efetiva. `bin/tests/test_censo_antes_da_vaga.sh:700-750,1036-1040,1488-1494,2260-2567`

A família `casos_rc` concentra aproximadamente 92% desses pedidos. Cada uma de suas 113 passadas chama também toda a bateria de aval. `bin/tests/test_censo_antes_da_vaga.sh:955-956,981-1472`

### Custo fixo e dependência da VM

| Componente | Achado | Referência |
|---|---|---|
| Interpretador Python | O próprio selo identifica a subida e compilação do interpretador como grande custo histórico. O forno existente reaproveita código compilado e isola cada execução por fork. | `bin/tests/test_censo_antes_da_vaga.sh:220-232,477-486` |
| Git | A conferência faz quatro consultas Git no caminho normal, cada uma sujeita ao limite de 10 s. | `bin/disjuntor.py:1495-1518,3481-3490` |
| Wrapper | Zero chamadas ao wrapper real. Há 12 execuções do stub de `codex_pergunta.sh`. | `bin/tests/test_censo_antes_da_vaga.sh:658-686,1759-1778` |
| Sleep | Quatro sleeps de 0,3 s por passada de `casos_papel`, somando 3,6 s nominais nas três passadas. | `bin/tests/test_censo_antes_da_vaga.sh:1759-1778` |
| Leitura | `read -t 1` preserva atualmente o fragmento recebido e admite até 60 tentativas. | `bin/tests/test_censo_antes_da_vaga.sh:533-550` |
| Trava | Há contenção sintética no caso de concorrência do topo, com espera limitada a 40 × 0,05 s por tentativa de escrita. | `bin/tests/test_censo_antes_da_vaga.sh:1846-1861`, `app/core/esteira_vigia.py:851-866` |

A espera pela trava da suite Django ocorre posteriormente. O teto de 420 s envolve diretamente o Bash do selo dentro do isolamento de host, sem configuração própria de cpuset nesse caminho. `bin/suite.sh:255-277,887-894`, `bin/suite_impacto_host.sh:47-48,189-221`

O volume de trabalho é determinado pelo código. Sua duração depende do escalonamento dos processos, CPU e I/O disponíveis. A parcela dos 420 s atribuível a outras suites, ao Codex ou a cada operação individual permanece **[nao verificado]**.

Os anexos x_2 a x_5 demonstram estouros do censo. O x_1 demonstra estouro de outro selo, `test_hook_stop_borda.sh`. Os 878 s de x_6 antecedem a cura da leitura parcial. A duração atual, após as otimizações presentes nesta cópia, permanece **[nao verificado]**.

## 2. Origem do teto de 420 s

Existe origem escrita.

- **Aval SELOS-LENTOS-TETO-1312-1115**, de 13/12, institui os 420 s exclusivos para o censo. `app/docs/PROMPTS.md:3873`
- O BACKLOG registra pouso no commit `9a9ce8eb9`, com candidata de 168 mutantes em 362,8 s. `app/docs/BACKLOG.md:1531` O conteúdo histórico do commit permanece [nao verificado], pois a cópia está sem metadados Git.
- A implementação mantém 300 s como padrão e 420 s para esse selo. `bin/suite_impacto_host.sh:18-27`

**Há selo que copia o número.** `bin/tests/test_suite_impacto.py:957-972` cobra literalmente os 420 s e os 300 s dos demais. O teste seguinte repete os 420 s e confere o rc 71 e a interrupção da bateria. `bin/tests/test_suite_impacto.py:974-987`

## 3. Qual cura e seu custo

### (a) Baratear o selo — DECIDIDO PELA LEI

A primeira oportunidade está no trabalho acessório repetido pelas 113 passadas de `casos_rc`, incluindo toda a bateria de aval. `bin/tests/test_censo_antes_da_vaga.sh:810-1472`

Duas possibilidades dentro do instrumento existente, preservando todos os casos:

- Reaproveitar por lote os payloads determinísticos gerados por `_pl_agent` e `_pl_bash`. São 1.021 pedidos nominais ao gerador, cujos bytes podem ser reaproveitados mantendo cada julgamento independente. `bin/tests/test_censo_antes_da_vaga.sh:1478-1489,1549-2050`
- Aproveitar o forno existente para as sondas Python que ainda sobem interpretadores avulsos, preservando a execução de origem. `bin/tests/test_censo_antes_da_vaga.sh:1738-1749,2055-2099,2109`

O A/B histórico registrado no BACKLOG reduziu a média de 336,8 para 285,4 s, economia de 51,4 s, com os mesmos casos. O ganho adicional dessas duas possibilidades permanece [nao verificado]. `app/docs/BACKLOG.md:1532`

A lei exige todos os casos e os 168 mutantes, sem amostragem, com prova sob carga normal. `app/docs/BACKLOG.md:1532`, `app/docs/CORTES.md:817`

### (b) Aumentar o teto

O corte proíbe aumentar qualquer teto. A duração histórica de 878 s também antecede a cura da leitura. `app/docs/CORTES.md:762`, `app/docs/PROMPTS.md:3983`

Um hipotético teto de 900 s acrescentaria oito minutos à tentativa e deixaria apenas 22 s de margem sobre aquele episódio. Sua suficiência atual permanece [nao verificado].

O número autorizado é **420 s agora, 300 s quando a medida demonstrar folga**. `app/docs/CORTES.md:762`

### (c) Selecionar individualmente o selo pelo diff

Existe precedente escrito dessa intenção no corte de 10/12. O item foi posteriormente encaminhado à etapa 3 da ESMERIL. `app/docs/PROMPTS.md:3641`, `app/docs/CORTES.md:803`

A regra operacional vigente seleciona a bateria inteira pelos caminhos do diff. O corte posterior específico do censo proíbe retirá-lo da bateria. `CLAUDE.md:146-150`, `app/docs/CORTES.md:741,762`

O custo seria alterar o seletor e suas provas de cobertura. A economia por volta permanece [nao verificado]. `bin/suite_impacto.py:199-217`, `bin/tests/test_suite_impacto.py:740-798`

**A resposta do PRINCIPIO é (a)**, pela cura na origem, RED primeiro e escopo literal do aval. `CLAUDE.md:11-13,22-23,171-174`

## 4. MAPA.md permite dispensar a bateria?

**Não.**

O seletor considera qualquer caminho sob `app/docs/`, inclusive `MAPA.md`. O comportamento é cobrado por selo próprio. `bin/suite_impacto.py:199-217`, `bin/tests/test_suite_impacto.py:740-749`

A regra viva está em `CLAUDE.md:146-150`. Pular teste exigiria `!` expresso. `CLAUDE.md:189-192` [nao verificado]

Há precedente autorizado de reservar a VM durante a bateria de host da ESMERIL e liberar a fila imediatamente após seu término. `app/docs/CORTES.md:870`

Essa é a saída provisória compatível com a lei escrita enquanto se comprova a cura do selo existente.

## 21/12 01:35 · sessao 6fa479d0f892 · - · - · origem=Ronald (tmux)

A cura registrada no HEAD é **A**, com meta de 300 s, 168 mutantes preservados e execução integral dos casos. O BACKLOG registra essa cura em 90bcd7bdb como **NO AR SEM EFEITO**. A duração desse HEAD em produção permanece [nao verificado]. (app/docs/BACKLOG.md:1532)

- São 184 unidades em quatro lotes paralelos, incluindo oito famílias de origem, oito de controle e 168 mutantes. (bin/tests/test_censo_antes_da_vaga.sh:28-34,136-165)
- A contagem nominal é de aproximadamente 31 mil pedidos `_dj`, dos quais 28.589 vêm das 113 passadas de `casos_rc`, incluindo `casos_aval_rc`. A quantidade efetivamente executada varia quando uma prova intermediária falha. (bin/tests/test_censo_antes_da_vaga.sh:810-1472,2220-2567)
- Há 3,6 s acumulados de sleeps explícitos nas três passadas de `casos_papel`, usando doze wrappers simulados. (bin/tests/test_censo_antes_da_vaga.sh:1759-1781,2460)
- O forno já evita recompilar o CLI a cada chamada. Ainda cria processos separados, inclusive para gerar payloads JSON determinísticos que podem ser reaproveitados por lote, preservando cada julgamento. (bin/tests/test_censo_antes_da_vaga.sh:220-232,470-486,1478-1489)
- O timeout abrange diretamente o selo de host. A trava da suíte Django ocorre depois, no caminho do container. (bin/suite_impacto_host.sh:47-48,bin/suite.sh:255-275,887-894)

O ganho adicional com reaproveitamento dos payloads, sondas Python pelo forno e redução do custo de seu protocolo depende de medição [nao verificado]. Toda execução pode manter os casos e mutantes existentes. (bin/tests/test_censo_antes_da_vaga.sh:1478-1489,1738-1749,2055-2099,2109,533-550)

## 21/12 01:34 · sessao b96a19c87ff4 · - · - · origem=Ronald (tmux)

**Opção (a)**, pelo corte `SELOS-LENTOS-JA-1712-2020` e sua atualização `TRES-PARADAS-1912-0850`. Baratear o selo existente preservando os 168 mutantes e o teto de 420 s, com prova sob carga normal da fábrica. Reduzir para 300 s somente após medida com folga. `app/docs/CORTES.md:762`, `app/docs/CORTES.md:817`.

- O A/B registrado aponta média de 336,8 → 285,4 s, economia de 51,4 s (15,3%). A prova da duração sob carga atual permanece [nao verificado]. `app/docs/BACKLOG.md:1532`.
- Aumentar o teto ou retirar o selo da bateria está expressamente proibido. `app/docs/CORTES.md:762`, `app/docs/PROMPTS.md:3983`.
- O corte anterior de 10/12 previa seleção individual dos selos pelo diff. `app/docs/PROMPTS.md:3641`. Revogação literal desse item [nao verificado]. A regra operacional posterior seleciona a bateria inteira pelos quatro caminhos e a vedação específica de 17/12 resolve o caso atual. `CLAUDE.md:146-150`, `app/docs/CORTES.md:741`, `app/docs/CORTES.md:762`.
- **MAPA.md não tem dispensa vigente.** O seletor verifica `app/docs/` literalmente, sem distinguir arquivo gerado, e seu selo exige a bateria para `app/docs/x`. `bin/suite_impacto.py:199-217`, `bin/tests/test_suite_impacto.py:740-749`. Pular teste exige `!`. `CLAUDE.md:189-192`.
- Enquanto a cura não pousa, há precedente de exclusividade da VM apenas durante a bateria de host, liberando a fila quando ela termina. `app/docs/CORTES.md:870`.

## 21/12 01:33 · sessao 75dda67c4371 · - · - · origem=Ronald (tmux)

**Escolha (a).** O corte TRES-PARADAS-1912-0850 manda explicitamente baratear o selo, preservando os 168 mutantes e o teto de 420 s, com medição sob carga normal da fábrica. `app/docs/CORTES.md:817`.

- **Origem do teto.** Aval SELOS-LENTOS-TETO-1312-1115, registrado em `app/docs/PROMPTS.md:3873`. Pouso registrado em 13/12 às 14:22, commit `9a9ce8eb9`, candidata o10 com 168 mutantes em 362,8 s. `app/docs/BACKLOG.md:1531`. Conteúdo histórico do commit [nao verificado], pois a cópia não possui repositório Git acessível.
- **Selos que copiam o número.** `bin/tests/test_suite_impacto.py:957-972` exige exatamente 420 s para o censo e 300 para os demais. `:974-987` repete 420 s, exige rc 71, mensagem de timeout e interrupção da bateria.
- **Custo de (a).** O registro do A/B anterior aponta 336,8 → 285,4 s, redução de 51,4 s (15,3%), com os mesmos casos. `app/docs/BACKLOG.md:1532`. Ganho adicional atual [nao verificado].
- **Custo de (b).** Elevar o teto mantém o trabalho e permite maior duração da tentativa. O aval CURAS-PELO-OPUS-1812-0120 proíbe elevar teto e permite 420 → 300 somente com folga medida. `app/docs/PROMPTS.md:3983`. Uma execução historicamente registrada em 878 s, anterior à correção de leitura, não fundamenta um novo teto atual [nao verificado].
- **Custo de (c).** Evitaria o custo desse selo nas voltas dispensadas, mas exige alteração da regra vigente e contraria o corte que proíbe tirar selo da bateria. `app/docs/CORTES.md:762`, `app/docs/PROMPTS.md:3983`. A regra atual manda executar a bateria quando o diff toca `app/docs/`, inclusive MAPA.md, e exige a bateria inteira no pre-opus e no pouso. `CLAUDE.md:146-150`, `.claude/skills/suite-e-pistas/SKILL.md:20-23`.

O PRINCIPIO preserva cura na origem, RED primeiro e escopo literal. `CLAUDE.md:171-174`. Os cortes posteriores conferidos mudam precedência e ordenação da VM, mantendo a bateria de host do instrumento. `app/docs/CORTES.md:834-838,899,921`.

## 21/12 01:30 · sessao 875370b2686d · O38 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 0 | proximo: encerrar sem pouso pelo teto da dz16 | onde: app/chamados/services/acoes_disputa.py:35

## 1. Desfecho factual — aprovado

O delta dz15 → dz16 preserva integralmente o bloco que decide autoria, contagem, reaproveitamento, folga e prova de batida. `validacao.py:1326-1360`.

As provas permanecem:

- Autoria, espelho e contagem após intervenção de outro administrador. `test_validar_diz_o_desfecho.py:625-629`.
- Preservação do registro nos 16 cenários de K6 e espera_163. `test_validar_diz_o_desfecho.py:647-721`.
- Reaproveitamento, folga e retratação. `test_validar_diz_o_desfecho.py:775-874`.

Nenhum enfraquecimento dessas asserções identificado no delta fornecido.

## 2. Aviso das irmãs

| Superfície | Parecer | Evidência |
|---|---|---|
| Inline | Recibo factual | `views_cobrar.py:230-253` |
| Lote | Recibo factual | `validacao.py:1436-1467` |
| Copiloto | Repassa o recibo | `_copiloto.html:256-261` |
| Chat | Repassa o recibo | `views_ia.py:206-208` |
| Detalhe | Frase antiga | `views.py:534` |
| Fio | Frase antiga | `services/fio.py:891` |

**BLOQUEIA 1 — contrato do recibo incompleto nos consumidores expressamente exigidos pelo item 2.**

Detalhe e fio chamam `aviso_das_irmas` sem `releitura=True`. Recebem a formulação no presente, acompanhada da causa e da ação sugerida. `acoes_disputa.py:35-36`, `validacao.py:1027-1033`.

Contraexemplo concreto: uma irmã recusada por competência aprovada produz nesses consumidores a frase `seguem sem gravar:`, seguida do diagnóstico do catálogo. O próprio teste exige essa forma antiga para detalhe e fio, reservando a identificação temporal da tentativa aos agregadores. `test_validar_diz_o_desfecho.py:966-977`, `catalogo/recusa.py:54-58`.

Classifico pelo descumprimento textual do recibo exigido no item 2. A atualidade da causa entre tentativas concorrentes permanece matéria do B1 remetido ao ESMERIL.

## 3. Limpeza — aprovado

A busca na cópia encontrou zero referências restantes a `motivos_no_ato` e aos dois mutantes retirados. O acumulador conserva apenas o erro nominal. `validacao.py:1268-1284`.

Os dublês c45 e resolver_f1a perderam as adaptações específicas da fotografia. A c48 reutiliza o segundo. `test_saida_noturna_c45_sem_banco.py:88-89`, `test_resolver_f1a.py:48-52`, `test_saida_noturna_c48_sem_banco.py:12-20`.

Nenhum leitor remanescente da chave removida foi encontrado.

## 4. RED e mutantes

| Prova | Parecer |
|---|---|
| RED | A frase da dz15 falha no novo requisito textual da linha 696. |
| M1 | A remoção do PK compromete as asserções das linhas 695-696. |
| M2 | A remoção da pendência relida compromete a linha 696. |

As mutações correspondem aos requisitos do recibo. `e4c_f5_voltaD_mutantes.py:48-61`, `test_validar_diz_o_desfecho.py:695-705`.

O placar registra 16 falhas do teste dos vetos em cada execução RED, M1 e M2. Os tracebacks individuais que confirmariam as linhas efetivamente atingidas estão [nao verificado]. `x_5_placar.txt:2-4`. [nao verificado]

A volta fornecida registra 21.020 testes verdes e Ruff zero. `x_6_volta.txt:1`. [nao verificado]

## 5. Classes de regressão

| Classe | Parecer sobre o delta |
|---|---|
| Segundo juiz | Ausente. Mantém os juízes existentes. `validacao.py:1318-1323` |
| Consulta extra | Retirada a consulta da fotografia. `validacao.py:889-896` |
| Campo com dois significados | Ausente na redução. `validacao.py:1261-1284` |
| Relógio fora da borda | Nenhuma leitura de relógio acrescentada pelo delta. `validacao.py:995-1034` |
| Selo sem mordida | M1 e M2 apresentam falhas no placar. `x_5_placar.txt:3-4` |
| Competência exportada | Veto K6 preservado antes da materialização. `materializacao.py:2150-2154` |

Custo global de consultas, dados de produção e hash Git independente [nao verificado].

**Saldo do laço:** B1 residual e pendências anteriores seguem ao ESMERIL, conforme `x_8_laco_dz15.md`, seção 4.

Somente leitura. Houve uma solicitação de janela de 157 linhas, com saída truncada, acima do limite solicitado. Nenhum arquivo alterado.

## 21/12 01:27 · sessao fa1ff7d4e6d1 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e mutantes | onde: app/ponto/services/fechamento.py:419

## Entrega — cl1

- A seleção da fatia passou a consumir o dia julgado por PK, calculado uma vez para a carga pela autoridade existente. (`app/ponto/services/fechamento.py:268-291`, `app/ponto/turnos.py:1885-1965,3105-3114`)
- A projeção civil continua delimitando o envelope físico e alimentando a geometria da virada. (`app/ponto/services/fechamento.py:259-265,408-434`)
- Os caminhos em memória preservam os objetos originais entregues ao motor, inclusive quando a geometria é fornecida separadamente. (`app/ponto/tests/test_composicao_de_fatias_e_total.py:346-369`)
- Juízes novos: **0**. (`app/ponto/services/fechamento.py:227-230,288-291`)

## RED deduzido da BASE

`test_RED_entrada_e_saida_na_madrugada_pertencem_a_fatia_da_vespera`

Na BASE, as PKs 201 e 202 têm dia civil D+1, pertencente a B. O filtro as excluiria da fatia A, apesar de serem marcas da jornada de D. A asserção das PKs falharia. (`app/ponto/services/fechamento.py:253,394-396` da BASE, `app/ponto/tests/test_composicao_de_fatias_e_total.py:312-367`)

O teste exige também exatamente um período de 468 minutos atribuído a D, com a identidade correspondente no mapa diário. (`app/ponto/tests/test_composicao_de_fatias_e_total.py:370-374`)

Execução do RED e confirmação do resultado financeiro [nao verificado].

## Catracas medidas

| Medida | BASE | Curada |
|---|---:|---:|
| Dívida J total | 30 | **29** |
| J fora do motor | 16 | 15 |
| J no motor | 14 | 14 |
| B1 de `apurar_por_fatia` | 2 | **1** |
| Catraca secundária | 47 | 47 |

Medição pelo instrumento AST existente. Registro P renumerado para ordinal 1 e contagem B1 atualizada. (`app/ponto/tests/test_contract_no_batida_date.py:338,409`, `app/core/medida_turno_do_par.py:197-229,425-438`, `app/core/tests/test_medida_turno_do_par.py:131,236,294`)

A célula turno/marcos permanece vermelha, com 29 sítios J. (`app/core/contratos_estruturais.py:225-231`, `app/ponto/tests/test_contract_no_batida_date.py:599-605`)

## Mutantes

Os três diffs passaram pelo `git apply --check --recount` sobre a cópia curada. Sua morte comportamental permanece [nao verificado].

### M1 — restaurar a seleção civil

A asserção das PKs da fatia A deve falhar. (`app/ponto/tests/test_composicao_de_fatias_e_total.py:367`)

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -418,8 +418,7 @@
             # das jornadas nas bordas, dentro do mesmo envelope físico.
             batidas_fatia = [b for b, dia in batidas_com_dia
                              if fatia_ini_busca <= dia <= fatia_fim_busca
-                             and (dias_julgados[chaves[id(b)]] in _dias_da_fatia
-                                  or not fatia_ini <= dias_julgados[chaves[id(b)]] <= fatia_fim)]
+                             and (dia in _dias_da_fatia or not fatia_ini <= dia <= fatia_fim)]
             ata_do_ato = nullcontext()
             if isinstance(motor, MotorBase):
                 celulas_da_ata = {dia: celula for (cid, dia), celula in
```

### M2 — usar dia julgado no recorte físico

As PKs 101 e 102, fisicamente no pad D−1 e julgadas em D−2, devem desaparecer indevidamente da carga A. A asserção das PKs deve falhar. (`app/ponto/tests/test_composicao_de_fatias_e_total.py:339-367`)

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -417,7 +417,7 @@
             # Na sobreposição, a fatia recebe as jornadas do vínculo e o contexto
             # das jornadas nas bordas, dentro do mesmo envelope físico.
             batidas_fatia = [b for b, dia in batidas_com_dia
-                             if fatia_ini_busca <= dia <= fatia_fim_busca
+                             if fatia_ini_busca <= dias_julgados[chaves[id(b)]] <= fatia_fim_busca
                              and (dias_julgados[chaves[id(b)]] in _dias_da_fatia
                                   or not fatia_ini <= dias_julgados[chaves[id(b)]] <= fatia_fim)]
             ata_do_ato = nullcontext()
```

### M3 — apropriar o par também na fatia vizinha

Amplia a janela de apropriação do motor ao pad esquerdo. A fatia B passa a poder contabilizar novamente o par de D. A asserção do período único deve falhar. (`app/ponto/motor_calculo_v2.py:2713-2716`, `app/ponto/tests/test_composicao_de_fatias_e_total.py:370-374`)

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -437,7 +437,7 @@
                 _leitura_do_corte_da_virada(motor, turnos_na_virada) if turnos_na_virada else nullcontext(),
             ):
                 r_fatia = motor.calcular_mes(
-                    batidas_fatia, fatia_ini, fatia_fim,
+                    batidas_fatia, fatia_ini_busca, fatia_fim,
                     tipo_escala=tipo_escala,
                     escala_colaborador=esc,
                     colaborador_id=colab.id,
```

## Prova da construção

`python3 -m py_compile` concluído com sucesso nos quatro arquivos autorizados. Os quatro bytecodes temporários foram removidos. `git diff --check` passou. [nao verificado]

Controles de fuso, pad e virada preservados no código dos testes. Seus resultados permanecem [nao verificado]. (`app/ponto/tests/test_composicao_de_fatias_e_total.py:298,376,386`, `app/ponto/tests/test_ramo2_heranca_vao.py:424-437`)

A equivalência com o julgamento histórico além da carga recebida e o impacto financeiro na frota permanecem [nao verificado].

LEI-AKITA: origem=app/ponto/services/fechamento.py:419, testemunha=app/ponto/turnos.py:3105-3114, RED=test_RED_entrada_e_saida_na_madrugada_pertencem_a_fatia_da_vespera, quem-mais-le=app/ponto/services/fechamento.py:449-463,1017-1020,1478-1492,1541-1549,2233 e app/ponto/services/espelho.py:1224-1227, juizes novos=0, padrao=juiz unico

Suite, certificação RED-CERTO e commit ficam com a sessão. [nao verificado]

## 21/12 01:25 · sessao d0793f7e3e77 · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

RESUMO: verde | proximo: Code rodar RED-CERTO, suite e mutantes; opus verificar diff | onde: app/folha/management/commands/carregar_competencias_pagas.py:66

## Entrega m11

Construção sobre a BASE indicada. Foram alterados ou criados 53 arquivos, todos da lista autorizada.

- `python3 -m py_compile` passou nos 51 arquivos Python, com cache temporário removido. [nao verificado]
- Os cinco patches mutantes passaram individualmente em `git apply --check --recount`.
- Suite, REDs executados e morte dos mutantes [nao verificado]. A certificação cabe ao Code e ao opus. [nao verificado]
- A migration 0014 da m9 entra integralmente. A última migration da BASE é a 0013, sua dependência declarada em `app/folha/migrations/0014_competenciapagaforadosistema.py:51`. Migration e makemigrations não executados.

[Relatório r.md](/tmp/tmp.9lyuRMcYNW/r.md)

## D5 — carga por Empresa

Cada Empresa tem seu atomic, aquisição da trava, releitura do plano, marcação pela porta e commit. [nao verificado]

O manifesto prévio abrange as triplas autorizadas. Após confirmação ou falha, as triplas efetivamente marcadas são apuradas pelo `carga_id` persistido. O rerun preserva as marcas e identificadores anteriores. A reversão consulta, sob a trava de cada Empresa, a interseção do identificador da carga, das triplas do manifesto original e das marcas ativas.

Evidência em `app/folha/management/commands/carregar_competencias_pagas.py:23-53,89-119,121-159`.

## Recomposição

A coluna de origem refere-se à m9, `f309e69d1`.

| Arquivo:linha | O que ficou | Origem m9 |
|---|---|---|
| app/chamados/services/cobranca_folha.py:47 | K10 e contador por fonte | 20-70 |
| app/chamados/services/tarefa_do_dia.py:619 | Eleição no acervo carregado | 619 |
| app/chamados/tests/test_atalho_he_na_central.py:136 | Dublê K10 e teto de consultas | 136,286-305 |
| app/chamados/tests/test_cobrar_so_o_que_muda_a_folha.py:157 | Selo K10 | 157 |
| app/chamados/tests/test_e3_c8b_sem_banco.py:479 | Dublê e RED da leitura única | 479-571 |
| app/chamados/tests/test_e3_degrau_dono_e_porta.py:507 | Dublê da identidade | 507 |
| app/chamados/tests/test_e3_r3_c5_sem_banco.py:159 | Dublê da identidade | 159 |
| app/chamados/tests/test_e3_r3_c6_sem_banco.py:295 | Dublê da identidade | 295 |
| app/chamados/tests/test_e3_volta7_sem_banco.py:36 | Empresa e situação | 36-37 |
| app/chamados/tests/test_e4_backfill_porta_c3.py:199 | Dublê K10 | 199-200 |
| app/chamados/tests/test_e4c_f5_duble_conforme.py:20 | Quatro asserts do RED TXT | 20-21 |
| app/chamados/tests/test_o261e_f5_alcance.py:540 | Dublê do universo de competências | 540-542 |
| app/colaboradores/management/commands/corrigir_escala_retroativa.py:62 | Motivo de lavra normalizado | 62-64 |
| app/core/censo_escritas.py:43 | Censo de escrita pelo admin | 43-692 |
| app/core/portas.py:78 | Família e porta K1 | 78,512 |
| app/core/tests/testes_sem_relogio.txt:340 | Contrato agora com relógio congelado | 341 |
| app/escala/services/cadastro_realidade.py:536 | C11, identidade relida e janelas por pagamento | 122-124,495-612,626-658,1120 |
| app/folha/admin.py:12 | Gestão pela porta | 1-56 |
| app/folha/export.py:699 | K6 com acervo completo; K9 compõe K10 e holerite | 699-733 |
| app/folha/haiku_export.py:69 | Acervo completo | 69 |
| app/folha/management/commands/carregar_competencias_pagas.py:66 | Carga e reversão recompostas por Empresa | 1-128, D5 |
| app/folha/management/commands/regerar_txt_dominio.py:75 | Leitura única | 75-76 |
| app/folha/migrations/0014_competenciapagaforadosistema.py:1 | Migration integral | 1-97 |
| app/folha/models.py:77 | Modelo K1 e acervo completo opcional | 77-105,234-264 |
| app/folha/services/competencia_paga.py:37 | K10, contrato reduzido e K1 | 1-144 |
| app/folha/services/vigia_txt.py:215 | Acervo completo | 215,300 |
| app/folha/tests/test_chokepoint_folha_gate.py:77 | Selos do escritor único e admin | 77,90-162 |
| app/folha/tests/test_competencia_ja_paga.py:70 | K6/K10, K1, commits reais e migration | 70-424,496-579, D5 |
| app/folha/tests/test_competencia_paga_lote2.py:81 | L1, L3, L5 e L6 de esquema | 33-92,146-188,222-259 |
| app/folha/tests/test_consumidores_competencia_paga.py:92 | T1/T2/T3/T5/T6/T7/T8/T6h, B4 e F1 | 84-183,224-276,495-585,946-997, B4/F1 |
| app/folha/tests/test_os6_fio_unico_sem_banco.py:21 | Dublê empresa/situação | 21 |
| app/folha/views.py:158 | Empresa relida após trava existente | 158 |
| app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:101 | K10, fonte, col<ID>, encerramento da BASE | 6-7,30-47,105-143,176-190, D7 |
| app/ponto/management/commands/aplicar_col900.py:144 | Motivo normalizado na reversão | 144,150 |
| app/ponto/management/commands/gerar_celulas.py:157 | Enumeração de marcas ativas e fonte | 157,160,172-173,213-215 |
| app/ponto/management/commands/marcar_abandono_provisorio.py:100 | K10 sob travas existentes | 24-25,95,100 |
| app/ponto/management/commands/materializar_turnos.py:40 | F1, K10 e marcos existentes | Novo D2, BASE 37-48 |
| app/ponto/portas/celula.py:140 | Motivo e trilha de reversão | 140-144,175,714,924,1363,1425-1426 |
| app/ponto/portas/he.py:385 | K10 na guarda original | 320-324,394,410-411 |
| app/ponto/portas/regen_exportada.py:95 | Motivo normalizado | 95,102 |
| app/ponto/services/gestao_he.py:478 | Corrente paga sai do resumo | 465,476-477,519 |
| app/ponto/services/he_pendente_lavrado.py:344 | Anterior aberta por K10 | 335-353 |
| app/ponto/services/ponta_pequena.py:58 | K10 por tripla com memo | 21,35,42-44,58-64 |
| app/ponto/tests/test_abandono_nucleo.py:131 | Testemunha K10 sob guarda original | 130-149 |
| app/ponto/tests/test_cadastro_futuro_c5.py:71 | Dependência normalizador | 71 |
| app/ponto/tests/test_contract_competencia_lavrada.py:113 | Selos funcionais s1/s2 | 21-363 |
| app/ponto/tests/test_os6_ordem_trava_he_memoria.py:95 | Dublê K10 e ordem da BASE | 94-99 |
| app/ponto/tests/test_ponta_pequena_na_borda.py:104 | Motivo e retorno paga | 107,110 |
| app/ponto/tests/test_ponta_pequena_prazo_evento.py:306 | K10 e selo LOCK TABLE | 309,321,350-384 |
| app/ponto/tests/test_reverter_exportada_sem_banco.py:31 | Normalizador real no dublê | 31-42,166-167,511,544 |
| app/ponto/tests/test_tela_gestao_he_filtros.py:396 | Texto de pagamento | 392,397 |
| app/relatorios/tests/test_index_enxuto.py:116 | Contrato todas_pagas | 114,117-118 |
| app/templates/relatorios/index.html:127 | Texto pago com condição da main | 112,129-130 |

A assinatura de `_carga_do_cadastro` com `agora` da main está preservada em `app/escala/services/cadastro_realidade.py:186-203,581`.

## D3 — exclusões da m9

| Trecho retirado | Sítio da BASE preservado |
|---|---|
| Regeneração com E adicional e deslocamento da guarda | app/ponto/portas/celula.py:254-285 |
| Edição com E antes/depois de C | app/ponto/portas/celula.py:716-735 |
| Reversão com E/C adicional | app/ponto/portas/celula.py:1350-1363 |
| HE com aquisição ampliada e exigência de E anterior | app/ponto/portas/he.py:151-167,369-397 |
| Atomic extra da recusa no outbox | app/chamados/reconciliador.py:1703-1718 |
| Antecipação de E no fechamento em lote | app/ponto/services/fechamento.py:774-791,1109-1138 |
| Reata com E/C e releitura adicional | app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:107-119 |
| Pauta com E/C e complemento incremental | app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:99-144 |
| Publicador com E/C adicional | app/holerite/management/commands/processar_lote_holerite.py:124-136 |
| Segundo callback E2 | app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:332-335 |
| Alteração do mutante regen_trava_sem_cobranca | app/chamados/tests/e4b_c7_mutantes.py:155 |

O sentinela E2 exige um callback e teto de quatro consultas.

Ficaram excluídos T4, T9/T9a-c, T10, T6b-g, T8a/b/d, L2 e L4/L4b, por dependerem das fronteiras retiradas (`m9 app/folha/tests/test_consumidores_competencia_paga.py:185-222,278-493,696-945,1000-1236`; `m9 app/folha/tests/test_competencia_paga_lote2.py:93-140,189-221`).

T8c incremental e reconhecimento pelo nome foram substituídos pelos selos D7 em `app/folha/tests/test_consumidores_competencia_paga.py:325-400`. T6h permanece em `:471-522`.

## Prova textual das travas

Na busca das adições de produção por `select_for_update|travar_entrega|Empresa.objects.*for_update|LOCK TABLE`, incluindo os arquivos novos, as chamadas acrescentadas são:

```text
app/folha/services/competencia_paga.py:109:    travar_entrega(empresa_id)
app/folha/services/competencia_paga.py:131:    travar_entrega(empresa_id)
app/folha/management/commands/carregar_competencias_pagas.py:102:                    travar_entrega(empresa_id)
app/folha/management/commands/carregar_competencias_pagas.py:153:                travar_entrega(empresa_id)
```

Os demais resultados são o import dividido de `app/ponto/management/commands/marcar_abandono_provisorio.py:24` e docstrings de `app/ponto/portas/he.py:323` e `app/ponto/services/ponta_pequena.py:25`.

A aquisição utiliza o `select_for_update` existente em `app/folha/export.py:608-609`. Depois da aquisição, K1 executa leitura da tripla, escrita, trilha e commit em `app/folha/services/competencia_paga.py:110-144` e `app/folha/management/commands/carregar_competencias_pagas.py:103-118,154-157`.

As travas presentes nas fixtures de `app/folha/tests/test_consumidores_competencia_paga.py:86,240,273` pertencem ao preparo de TestCase. A prova de fronteiras reais está em TransactionTestCase, `app/folha/tests/test_competencia_ja_paga.py:435-570`.

A entrada de cron permanece reservada à sessão em `app/config/crons.py:825`.

## RED-CERTO deduzido da BASE

Os motivos abaixo são deduções. A execução permanece [nao verificado].

### K1, K6, K10 e esquema

Arquivo `app/folha/tests/test_competencia_ja_paga.py`.

| Teste:linha | RED deduzido e mutação | [nao verificado]
|---|---|
| K6 TXT entre leituras:70 | A eleição relia o acervo. Retirar acervo_completo. |
| K10 individual/lote:74,78 | Retirar acervo_completo na eleição K10. |
| Vigência empate/revogação:85 | Mutar desempate ou consultar novamente no modo completo. |
| Admin:111 | Escrita direta, motivo dispensado ou exclusão histórica. |
| TXT revogado e marca desfeita:155 | Retirar a marca ativa da resposta K10. |
| Lote e custo:179 | Retirar composição K6 ou consultar por tripla. |
| Tripla:214 | Fixar corte em vez da janela da empresa. |
| Holerite:221 | Trocar K9 por K6 ou usar holerite de qualquer pessoa. |
| Duplicata:234 | Retirar retorno idempotente da ativa ou apagar no desfazer. |
| Ator/motivo:252 | Retirar validação de cada ato. |
| Trava e fotografia:269 | M2, retirada da trava de desfazer ou da trilha estrita. |
| Falha de trilha:301 | Retirar atomicidade ou estrito. |
| Carga e reversão:314 | Dispensar manifesto prévio, repetir ativa ou alterar interseção. |
| Manifesto de outro banco:400 | Retirar existência do carga_id ou considerar marcas inativas. |
| Commit parcial da carga:476 | M1. E1 perde seu commit quando a segunda trilha de E2 falha. | [nao verificado]
| Commit parcial da reversão:511 | M1. E1 perde sua confirmação quando E2 falha. | [nao verificado]
| Trava somente da Empresa da marca:541 | M2. A trilha é chamada sem a aquisição esperada. |
| Recusa setembro:558 | Retirar o limite histórico. |
| Migration sem índice:575 | Retirar conferência da restrição parcial. |
| Migration sem coluna:597 | Retirar conferência das colunas. |
| Ida/volta da migration:619 | Excluir fisicamente o histórico na reversão. |

K1 estava ausente na BASE, conforme `BASE app/folha/models.py:75`. Os testes sobre a marca também encontrariam essa ausência.

### Consumidores

Arquivo `app/folha/tests/test_consumidores_competencia_paga.py`.

| Teste:linha | RED deduzido e mutação | [nao verificado]
|---|---|
| T1:92 | Voltar a K6 na cobrança, perder memo ou fonte. |
| T2 anterior:113 | M3. Anterior marcada volta ao universo elegível. |
| T2 central:123 | Voltar a K6 na corrente ou M3 na anterior. |
| T3:143 | Retirar K10 da leitura ou da porta de recusa. |
| T7:166 | Voltar a K6 na recusa automática. Decisão humana é controle. |
| T8:207 | Voltar a K6 no consumidor do outbox. |
| T5:246 | Voltar a K6 no alcance adicional do abandono. |
| T6:278 | Voltar a K6 ou reconhecer somente uma marca de cabeça. |
| T6 corrente paga:325 | Retirar K10 da seleção de abertas ou inclusão da corrente paga na lista. |
| B4 nomes:339 | M4. A legada passa a imputar data ao candidato com nome reutilizado. |
| B4 cabeça:379 | Controle da BASE. Restaurar incremental faz nascer filha adicional. |
| T6h transferência:471 | Retirar conferência da empresa depois da carga de colaboradores. |
| T6h multiempresa:489 | Retirar conferência da empresa da célula por janela. |
| T6h inativação:507 | Retirar conferência da situação depois da segunda carga. |
| F1:527 | M5. Marca externa sem TXT/holerite permite backfill. |

### Demais selos

- L1, regeneração, edição e reversão, em `app/folha/tests/test_competencia_paga_lote2.py:81,84,87`. Retirar a marca da enumeração ou K9 voltando a K6 elimina a proteção.
- L3 em `app/folha/tests/test_competencia_paga_lote2.py:115`. Retirar releitura da Empresa mantém o corte anterior.
- L5 em `app/folha/tests/test_competencia_paga_lote2.py:137`. Controle. Trocar indevidamente K6 por K10 no fechamento barra recálculo autorizado.
- L6 de esquema em `app/folha/tests/test_competencia_paga_lote2.py:150`. Retirar a conferência das FKs na migration.
- Gate em `app/folha/tests/test_chokepoint_folha_gate.py:91,101,109,120,144`. Retirar K1 do gate, retirar censo do admin, permitir gerente reverso ou incluir escrita direta na porta do admin.
- Leitura única do TXT em `app/chamados/tests/test_e3_c8b_sem_banco.py:559`. Retirar acervo_completo permite que a segunda leitura desclassifique a foto já carregada.
- Selos de lavra em `app/ponto/tests/test_contract_competencia_lavrada.py:192,195,198,201,216,228,263`. Retirar normalização permite motivo composto apenas por espaços.
- Selos de trilha em `app/ponto/tests/test_contract_competencia_lavrada.py:282,296,337`. Retirar strip ou o motivo da trilha de reversão. O teste de guarda fechada em `:313` é controle contra abertura indevida.

## Mutantes aplicáveis

### M1 — atomic global de volta

RED esperado em `app/folha/tests/test_competencia_ja_paga.py:476,511`.

```diff
diff --git a/app/folha/management/commands/carregar_competencias_pagas.py b/app/folha/management/commands/carregar_competencias_pagas.py
--- a/app/folha/management/commands/carregar_competencias_pagas.py
+++ b/app/folha/management/commands/carregar_competencias_pagas.py
@@ -63,6 +63,7 @@
         parser.add_argument('--ator-id', type=int, help='ID do responsável pela aplicação ou reversão.')
         parser.add_argument('--reverter', metavar='JSON', help='Arquivo da carga em logs/ para planejar a reversão.')
 
+    @transaction.atomic
     def handle(self, *args, desde, apply, ator_id, reverter, **options):
         if bool(desde) == bool(reverter):
             raise CommandError('Informe --desde AAAA-MM ou --reverter JSON.')
```

### M2 — marcar sem travar a Empresa

RED esperado em `app/folha/tests/test_competencia_ja_paga.py:269,541`.

```diff
diff --git a/app/folha/services/competencia_paga.py b/app/folha/services/competencia_paga.py
--- a/app/folha/services/competencia_paga.py
+++ b/app/folha/services/competencia_paga.py
@@ -106,7 +106,6 @@
     motivo = _motivo_obrigatorio(motivo)
     if getattr(ator, 'pk', None) is None:
         raise ValueError('Informe o responsável pela marcação.')
-    travar_entrega(empresa_id)
     chave = {'empresa_id': empresa_id, 'mes': mes, 'ano': ano}
     registro = CompetenciaPagaForaDoSistema.objects.filter(**chave, ativo=True).first()
     if registro is not None:
```

### M3 — consumidor volta a K6

RED esperado em `app/folha/tests/test_consumidores_competencia_paga.py:113`.

```diff
diff --git a/app/ponto/services/he_pendente_lavrado.py b/app/ponto/services/he_pendente_lavrado.py
--- a/app/ponto/services/he_pendente_lavrado.py
+++ b/app/ponto/services/he_pendente_lavrado.py
@@ -336,12 +336,12 @@
     (`folha/services/competencia_paga.py::competencia_ja_paga`) disser que ainda nao foi paga.
     A competencia sai do JUIZ de janela (`ponto/janelas.py`).
     """
-    from folha.services.competencia_paga import competencia_ja_paga
+    from folha.export import competencia_entregue
     from ponto import janelas
     _ini, _fim = janelas.janela_atual(hoje, empresa)
     out = [(_fim.month, _fim.year)]
     _ini_a, _fim_a = janelas.janela_anterior(hoje, empresa)
-    if not competencia_ja_paga(empresa.pk, _fim_a.month, _fim_a.year):
+    if not competencia_entregue(empresa.pk, _fim_a.month, _fim_a.year):
         out.append((_fim_a.month, _fim_a.year))
     return out
 
```

### M4 — imputa legada pelo nome atual

RED esperado em `app/folha/tests/test_consumidores_competencia_paga.py:339`.

```diff
diff --git a/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py b/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py
--- a/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py
+++ b/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py
@@ -123,6 +123,16 @@
             total_colabs += len(por)
             ancora = '%s:%04d-%02d' % (emp.pk, ano, mes)
             cab = _cabeca(mes, ano, emp, len(dias), len(por), fonte)
+            legada = Pauta.objects.nao_canceladas().filter(
+                Q(texto__startswith=MARCA) | Q(texto__startswith=MARCA_PAGA_FORA),
+                ancora_tipo='competencia', ancora_id=ancora, pai__isnull=True,
+            ).first()
+            if legada:
+                for cid, ds in por.items():
+                    if Colaborador.objects.filter(nome=nomes[cid]).count() == 1:
+                        por[cid] = [d for d in ds if not legada.respostas.nao_canceladas().filter(
+                            texto__contains='%s: %s/%s' % (nomes[cid], d[8:10], d[5:7])).exists()]
+                por = {cid: ds for cid, ds in por.items() if ds}
             itens = ['col%s - %s: %s' % (cid, nomes[cid], ', '.join('%s/%s' % (d[8:10], d[5:7]) for d in sorted(ds)))
                      for cid, ds in sorted(por.items(), key=lambda kv: (-len(kv[1]), str(nomes.get(kv[0], ''))))]
             filhas = partir_em_pautas(itens)
```

### M5 — F1 sem guarda K10

RED esperado em `app/folha/tests/test_consumidores_competencia_paga.py:527`.

```diff
diff --git a/app/ponto/management/commands/materializar_turnos.py b/app/ponto/management/commands/materializar_turnos.py
--- a/app/ponto/management/commands/materializar_turnos.py
+++ b/app/ponto/management/commands/materializar_turnos.py
@@ -22,7 +22,6 @@
     def handle(self, *args, **options):
         from colaboradores.models import Empresa
         from colaboradores.queries import colaboradores_em_uso
-        from folha.services.competencia_paga import competencia_ja_paga
         from ponto.nucleo import recompute_turnos
         from ponto.services.dia_pago import competencias_do_intervalo
         from ponto.services.fechamento import marcos_da_competencia
@@ -37,11 +36,6 @@
             for mes, ano in dict.fromkeys(competencias):
                 marcos = marcos_da_competencia(empresa.pk, mes, ano)
                 motivos = [marco for marco in ("exportada", "paga") if marcos[marco]]
-                fonte = competencia_ja_paga(empresa.pk, mes, ano, fonte=True)
-                if fonte == "exportacao" and not marcos["exportada"]:
-                    motivos.append("exportada")
-                if fonte == "paga_fora_do_sistema":
-                    motivos.append("paga fora do sistema")
                 if motivos:
                     bloqueadas.append(
                         f"empresa {empresa.pk} ({empresa.razao_social}), {mes:02d}/{ano} — {' e '.join(motivos)}"
```

**Construção e compilação concluídas.** Certificação funcional, RED-CERTO e verificação final [nao verifica

[truncado em 20000 de 20048 caracteres]

## 21/12 01:24 · sessao 9abdd20be432 · BO-ROTULO-FILA-DO-VERIF-RF2 · leitura · origem=Code

RESUMO: decisao (a) | proximo: i9 restrita, REDs nas fronteiras e unificacao com a janela | onde: app/chamados/services/fio.py:320-380

**DECIDIDO PELA LEI CLAUDE.md, 7b PRINCIPIO: CONTINUAR | contestavel.** A i8 resolveu a duplicação principal, mas permanece uma entrega obrigatória incompleta e duas dúvidas sobre coerência. `app/chamados/services/fio.py:342-381`, `CLAUDE.md:162-167`.

### 1. B1 e B2 bloqueiam?

| Achado | Comparação com a main pelo diff fornecido | Decisão |
|---|---|---|
| B1 — eleição anterior ao nascimento da pergunta | A main carregava primeiro as perguntas. Admitia a incoerência inversa. A i8 introduziu outra ordem, capaz de apresentar uma pergunta nova sem disputa eleita. `app/api/views.py:996-1018`, `app/chamados/services/fio.py:320-380` | Bloqueia por dúvida de regressão. |
| B2 — coluna antiga e ato novo | A consulta anterior já separava a leitura ORM do prefetch. A mistura entre `resposta_colab`, `respondida_em` e `resposta_display` era possível na main. `app/chamados/services/pergunta_no_app.py:51-61`, `app/chamados/models.py:4477-4482`, `app/api/views.py:1146-1148` | Bloqueia por dúvida quanto à coerência do novo rótulo. |

A reprodução das duas corridas está **[nao verificado]**. Os produtores existem, respectivamente na reabertura administrativa e na correção pelo colaborador. `app/chamados/services/acoes_disputa.py:271-285`, `app/chamados/models.py:2788-2815`.

O PRINCIPIO exige reprodução por porta de produção ou dado real para caracterizar bug provado. Também estabelece regressão, mistura silenciosa de dados e dúvida como fundamentos autônomos de bloqueio. `CLAUDE.md:162-167`.

O caráter transitório da inconsistência reduz sua gravidade. A porta de correção revalida a disponibilidade sob trava. `app/chamados/models.py:2788-2815`. Dano financeiro, exportada atingida e ocorrência das corridas em produção **[nao verificado]**.

### 2. B3 — separar os dois casos

- **Janela: bloqueia por T2.** A mesma pergunta pode ser julgada pelo C6 na seleção dos chamados antigos encerrados e novamente na consulta unificada. Existe inclusive teste da primeira passagem pelo juiz. `app/chamados/services/janela_colab.py:84-103`, `app/chamados/tests/test_c1_janela_colab.py:139-149`, `app/chamados/services/pergunta_no_app.py:64-67`.
- **O318: domínio legítimo distinto.** Julga a canônica do fato e a possibilidade de declarar o marco mediante as guardas existentes. A releitura das perguntas existe, mas esse caminho não executa outro C6. Portanto, cabe FILA nomeada para compartilhamento dos insumos. `app/chamados/services/declaracao_texto.py:259-287,497-507,612-620`, `app/chamados/services/fio.py:1592-1603`.

O texto integral de D1 e T2 está **[nao verificado]**. A decisão sobre T2 utiliza seu requisito expresso no enunciado e a confirmação pelo código.

### 3. Decisão e custo

| Opção | Julgamento |
|---|---|
| **(a) CONTINUAR** | Menor intervenção admissível. Reproduzir B1/B2 pelas portas existentes e compartilhar as instâncias com a janela, conservando seus critérios. `CLAUDE.md:24-25,162-167` |
| **(b) REDUZIR ESCOPO e pousar i8** | Menor custo imediato, porém deixaria T2 incompleto e as dúvidas de coerência abertas. `CLAUDE.md:164-167` |
| **(c) REDESENHAR** | Maior custo estrutural. Ampliaria novamente a carga que a i8 acabou de unificar. `app/chamados/services/fio.py:320-381`, `CLAUDE.md:175-179` |

Inverter a ordem das consultas desloca a fronteira da corrida. Uma consulta única precisaria abranger disputas, perguntas e atos. Sua viabilidade sem complexidade adicional está **[nao verificado]**. `app/chamados/services/fio.py:292-360`.

`REPEATABLE READ` seria uma alteração do mecanismo de concorrência da rota, sujeita ao rito proporcional. O GET também carimba notas como lidas, circunstância relevante para o desenho transacional. `CLAUDE.md:171-179`, `app/api/views.py:1019-1021`.

**Impacto e teto.** O BACKLOG registra 380 colaboradores e 3.687 chamados para o problema original do rótulo. `app/docs/BACKLOG.md:2738`. O alcance específico de B1–B3 e o custo executado das opções estão **[nao verificado]**. O corte exige medir o impacto e respeitar o teto contratado. `app/docs/CORTES.md:752,922`. Teto disponível para i9 **[nao verificado]**. A abertura do construtor depende dessa conferência.

### 4. Brief i9 em seis linhas

1. **DECISOES:** preservar a união da i8, o C6 e os universos existentes, com O318 em FILA. `fio.py:342-381`, `app/chamados/services/declaracao_texto.py:612-620`.
2. **RED B1:** executar reabertura administrativa entre eleição e carga, exigindo coerência entre pergunta, disputa e espera. `app/chamados/services/acoes_disputa.py:271-285`.
3. **RED B2:** executar resposta e correção entre consulta principal e prefetch, comparando main e i8 pelos campos serializados. `app/chamados/services/fio.py:292-303`, `app/api/views.py:1146-1157`.
4. **RED B3:** GET de chamado antigo encerrado com pergunta viva, exigindo uma carga e um julgamento frio por PK. `app/chamados/tests/test_c1_janela_colab.py:139-149`.
5. Compartilhar as instâncias desde a seleção das candidatas da janela, com o mesmo horizonte do C6 e aproveitamento do memo existente. `app/chamados/services/janela_colab.py:74-103`, `app/chamados/juizes.py:936-978`.
6. **ARQUIVOS:** `app/api/views.py:996-1018`, `app/chamados/services/fio.py:292-381`, `app/chamados/services/janela_colab.py:50-105`, `app/chamados/services/pergunta_no_app.py:45-83`, `app/api/tests/test_rotulo_da_espera_no_app.py:265-394`.

Procedimento somente leitura. A busca inicial foi ampla e houve releitura pontual de `app/api/views.py:1019-1025`. Suite, mutantes e hash **[nao verificado]**.

## 21/12 01:19 · sessao e41ef28f10f6 · BO-ROTULO-FILA-DO-VERIF-RF2 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 5 | proximo: corrigir as fronteiras da fotografia compartilhada | onde: app/chamados/services/fio.py:320-380

# Laudo da i8 — BO-ROTULO-FILA-DO-VERIF-RF2

A i8 elimina a duplicação das duas cargas principais da i6. Ainda existem leituras independentes capazes de produzir uma resposta incoerente no mesmo GET. `app/api/views.py:996-1018`, `app/chamados/services/fio.py:320-380`.

O anexo x_5 registra 21.155 testes verdes e Ruff zero. A cópia disponível não contém metadados Git. Certificação independente do hash e comparação direta com a main [nao verificado]. A comparação abaixo utiliza x_7 e o código disponível. `x_5_volta.txt:1`. [nao verificado]

## 1. Paridade do rótulo com o detalhe web

Com dados estáveis, para o titular comum, os dois caminhos utilizam o mesmo predicado de espera. `app/api/views.py:1122`, `app/chamados/views.py:223-236`.

| Situação | Resultado |
|---|---|
| Disputa própria eleita | Mesma espera. `app/chamados/services/fio.py:268-284` |
| Disputa própria não eleita | A pergunta viva pode aparecer no payload sem determinar o rótulo. `app/api/tests/test_rotulo_da_espera_no_app.py:179-188` |
| Disputa externa eleita | Perguntas externas excluídas do corpo. `app/chamados/services/fio.py:273-283` |
| Disputa fechada | Excluída do universo da espera do colaborador. `app/chamados/services/fio.py:339-342` |
| Destino distinto | Prevalece o destino. Na ausência dele, o container. `app/chamados/services/fio.py:98-118` |
| Chamado silenciado | Ausente do GET e com rótulo de estado no detalhe. `app/chamados/services/janela_colab.py:66-69`, `app/chamados/views.py:223-236` |
| GLPI correspondente ao registro local | Mesmo predicado de espera. `app/chamados/views.py:279-291` |

**Exceção autorizada:** o titular que também é gestor recebe «Falta a sua resposta» no GET e «Com o DP» no detalhe de um chamado aberto com pergunta pendente. O teste exigido pelo brief preserva essa divergência. `app/chamados/views.py:38-41,223-226`, `app/api/tests/test_rotulo_da_espera_no_app.py:419-426`, `x_3_brief.md:25`.

### FILA 1 — Colisão de identificadores GLPI

Chamado interno #42 e chamado #7 com `ticket_id_glpi=42`. O detalhe GLPI redireciona para #42, enquanto o GET serializa #7. Defeito anterior à obra. `app/chamados/views.py:244-250`, `app/api/views.py:1116-1122`.

Ocorrência em produção [nao verificado].

## 2. Instâncias, correção e coerência

A substituição por PK saiu do GET. As perguntas presentes nos dois universos são as mesmas instâncias, julgadas antecipadamente pelo C6. A correção é calculada antes do rótulo. `app/chamados/services/fio.py:347-381`, `app/chamados/services/pergunta_no_app.py:64-83`, `app/api/views.py:1094-1122`.

### BLOQUEIA 1 — A disputa pode mudar entre a eleição e a carga das perguntas

**Contraexemplo com a porta administrativa existente.**

1. O GET encontra chamado aberto, visível, com uma única disputa fechada. Carrega as disputas e determina os IDs das abertas. `app/api/views.py:996-1008`, `app/chamados/services/fio.py:137-158,320-321`.
2. O administrador reabre essa disputa e cria uma conversa sem destino explícito. A porta grava ambos os atos dentro da transação. `app/chamados/services/acoes_disputa.py:271-285`, `app/chamados/models.py:2655-2669,3443-3452`.
3. A consulta unificada carrega a pergunta nova, pelo universo do app. Entretanto, a disputa continua ausente de `disputas_abertas_ids`, calculado anteriormente. `app/chamados/services/fio.py:342-360`.
4. A pergunta entra na lista, mas fica fora de `perguntas_do_fio`. Sem destino explícito, também não elege a disputa pelo caminho alternativo. `app/chamados/services/fio.py:176-190,365-380`, `app/api/views.py:1010-1018`.

Resultado deduzido para esse GET:

| Campo | Resultado |
|---|---|
| `perguntas_disputa` | Contém a pergunta pendente |
| `status_display` | Com o DP |
| `disputa_id` | `null` |
| `pode_solicitar_correcao` | `False` |

`app/api/views.py:1091-1122,1131-1157`.

O RED de nascimento intervém **depois** da carga completa das perguntas. A fronteira entre disputas e perguntas permanece descoberta. `app/api/tests/test_rotulo_da_espera_no_app.py:265-283,311-335`.

Classificação por regressão da coerência exigida pela volta, com produtor identificado. Reprodução executada e frequência em produção [nao verificado].

### BLOQUEIA 2 — Uma instância pode carregar a coluna antiga e o ato novo

A carga faz a consulta principal das perguntas e o prefetch de decisões em operações separadas. `app/chamados/services/fio.py:292-303`.

**Contraexemplo:** única conversa respondida com «Confirmo.», ainda viva e corrigível.

1. A consulta principal lê `resposta_colab='Confirmo.'` e `respondida_em` preenchido. `app/chamados/services/fio.py:296-298`.
2. Antes do prefetch, o titular solicita correção. A porta grava a reabertura na sequência, limpa a resposta e incrementa o contador da disputa. `app/api/views.py:2654-2670`, `app/chamados/models.py:2788-2815`, `app/chamados/services/disputa_emissao.py:1834-1839,1871-1892`.
3. O prefetch recebe a reabertura nova. `DecisaoPergunta.leitura` reduz a sequência e encontra resposta retirada. `app/chamados/models.py:5038-5055,5067-5077`.
4. A espera usa a leitura composta, enquanto o payload continua expondo as colunas antigas. `app/chamados/services/fio.py:248-260`, `app/chamados/models.py:5150-5163`, `app/api/views.py:1146-1148`.

| Campo | Resultado deduzido |
|---|---|
| `status_display` | Falta a sua resposta |
| `resposta_colab` | Confirmo. |
| `respondida_em` | Instante antigo |
| `resposta_display` | Vazio |
| `pode_solicitar_correcao` | `False` |

`app/chamados/models.py:2700-2706,4477-4482`, `app/api/views.py:1122,1146-1157`.

O POST de resposta entre essas operações também produz a variante inversa, com texto novo em `resposta_display` e colunas antigas vazias. `app/chamados/services/disputa_emissao.py:1700-1703,1735-1740`, `app/chamados/models.py:4477-4482`.

T1 intervém após o prefetch. T4 intervém antes do carregador inteiro. Nenhum dos dois sela essa fronteira. `app/api/tests/test_rotulo_da_espera_no_app.py:265-309,396-417`.

Classificação por mistura de fotografias na entrega obrigatória do rótulo. Execução da corrida [nao verificado].

## 3. Consumidores de `status_display`

O código do web utiliza o filtro `espera`, que delega ao mesmo `rotulo_para_pessoa`. As cores dependem de `status_local`. `app/chamados/templatetags/chamados_tags.py:72-79`, `app/templates/chamados/detalhe_local.html:45-54`, `app/templates/chamados/detalhe.html:38-47`, `app/templates/chamados/partials/_card_atendimento.html:18-24`.

O GET continua fornecendo o código em `status` e o texto em `status_display`. `app/api/views.py:1120-1122`.

A busca na cópia não encontrou consumidor JS ou nativo desse campo. Compatibilidade das comparações, filtros e cores do aplicativo instalado [nao verificado].

## 4. Custo

A duplicação da consulta da tranca por pergunta morta, identificada na i6, foi eliminada no cenário de T3. As perguntas compartilham o lote de tranca e os resultados do C6. `app/chamados/services/pergunta_no_app.py:64-67`, `app/chamados/juizes.py:963-978,1308-1332`.

Permanecem os seguintes caminhos dependentes do tamanho do universo.

| Caminho | Número de consultas |
|---|---|
| Followups ordenados novamente no laço | Uma por chamado, além do prefetch inicial. `app/api/views.py:996,1103` |
| Autor de followup com FK fria | Uma por followup com autor. `app/api/views.py:1111` |
| Resposta `posto_dropdown` ou `escala_dropdown` | Uma por pergunta respondida desse tipo. `app/chamados/models.py:4483-4495` |
| Fallback do C6 para a classificação da falta | Pelo menos uma consulta de ausências por pergunta que alcance esse degrau. `app/chamados/juizes.py:1666-1673`, `app/escala/servico_jornada.py:347-351` |
| O318 | Uma execução de `_marcos_faltantes` por dia distinto e duas consultas adicionais quando há fatos com perguntas, incluindo decisões. `app/chamados/services/declaracao_texto.py:599-620` |

As contagens são derivadas do código. Medição integral em produção [nao verificado].

### FILA 2 — O lote novo paga tranca inclusive pelas previamente excluídas pelo SQL

Contraexemplo construível pelas portas existentes: disputa aberta com uma conversa pendente e cinco perguntas datadas, já validadas, de competências distintas. A emissão agrega perguntas de novos dias à mesma disputa. A validação pode conservar a disputa aberta enquanto houver pendências. `app/chamados/services/disputa_emissao.py:720-775`, `app/chamados/services/validacao.py:165-180`, `app/chamados/services/materializacao.py:2285-2306`.

Na main, as validadas ficavam fora da consulta do app. No C6, a validação também retorna antes da tranca. Na i8, o lote recebe todas elas e prepara a tranca antes de executar esse primeiro degrau. `app/chamados/models.py:4277-4280`, `app/chamados/juizes.py:1328-1330,1599-1606`, `app/chamados/services/fio.py:342-360`.

Nesse cenário, são cinco consultas de competência, uma por competência distinta, contra zero nesse caminho anterior. Pode haver mais uma consulta de Empresa e as consultas em lote do toque humano. `app/chamados/juizes.py:1163-1208,1212-1218`, `app/ponto/services/fechamento.py:1823-1829`.

T3 utiliza cinco dias consecutivos com a mesma tranca. Seu teto não cobre essa ampliação do universo. `app/api/tests/test_rotulo_da_espera_no_app.py:247-263`.

O número dessas disputas em produção [nao verificado].

## 5. POST e demais rotas

| Rota | Retorno |
|---|---|
| POST chamados v2 | Status da operação e aviso. `app/api/views.py:966-985` |
| POST abrir chamado | ID, aviso e classificação. `app/api/views.py:2138-2146` |
| POST responder pergunta | Status, ID e instante da resposta. `app/api/views.py:2598-2602` |
| POST solicitar correção | Status e contador de reaberturas. `app/api/views.py:2666-2670` |
| GET disputa/perguntas | Perguntas, respondidas e histórico. `app/api/views.py:2531-2541` |
| Chamados v1 | HTTP 410. `app/api/views.py:867-872` |

O único produtor de `status_display` de chamado encontrado na API é o GET v2. Os demais produtores localizados pertencem a ausências, justificativas, férias e benefícios. `app/api/views.py:1122,1852,2025,2177,2210`.

## 6. Teste OS6 [nao verificado]

**Preservado.** Continua executando o laço real do serializador para disputa própria e externa. As três asserções originais permanecem sobre ID, disponibilidade de correção e rótulo. `app/folha/tests/test_os6_botao_do_dia_c6.py:301-326`.

O teste utiliza cartão sem perguntas e simula a disponibilidade de correção. Sua cobertura permanece nesse recorte. `app/folha/tests/test_os6_botao_do_dia_c6.py:312-321`.

### FILA 3 — Resíduo da estratégia da i6

O ambiente artificial do teste ainda injeta `perguntas_julgadas={}`. A chave ficou ociosa após a retirada do mapa por PK. `app/folha/tests/test_os6_botao_do_dia_c6.py:319`, `app/api/views.py:1094-1096`.

## 7. RED, mutantes e classes de reprovação

O placar registra controle verde, RED com 21 falhas e os quatro mutantes mortos. `x_4_placar.txt:1-6`. [nao verificado]

| Prova | Falhas | Motivo compatível com o código |
|---|---:|---|
| RED | 21 | Ausência da nova espera, duplicação das cargas e ordem anterior da correção. `app/api/tests/test_rotulo_da_espera_no_app.py:88-188,204-263,285-378,396-426` |
| M1 | 6 | Volta das cargas independentes, com incoerência e julgamento adicional. `app/api/tests/test_rotulo_da_espera_no_app.py:222-239,285-378,396-417` |
| M2 | 2 | Descarte do memo da morta, permitindo novo julgamento frio. `app/api/tests/test_rotulo_da_espera_no_app.py:222-224,252-263,348-378` |
| M3 | 1 | Perda da pergunta viva da disputa não eleita. `app/api/tests/test_rotulo_da_espera_no_app.py:185-188` |
| M4 | 1 | Perda da morta excluída por `q_vivas`, cuja passagem pelo C6 é exigida. `app/api/tests/test_rotulo_da_espera_no_app.py:148-157` |

Os nomes das falhas são compatíveis com os mecanismos dos mutantes. A asserção exata que falhou em cada execução [nao verificado].

R10 e T3 podem falhar pelo requisito de calcular a correção antes do rótulo ou pela contagem de julgamentos, antes de alcançar a asserção de quantidade de consultas. Portanto, o RED registrado não prova isoladamente a regressão do número de consultas. `app/api/tests/test_rotulo_da_espera_no_app.py:208-224,239,263`.

| Classe | Julgamento |
|---|---|
| Segundo juiz | Nenhum novo localizado. C6, C21 e o predicado de espera permanecem as autoridades. `app/chamados/services/pergunta_no_app.py:65-67`, `app/chamados/services/fio.py:234-260` |
| Segundo escritor | Nenhum novo escritor de pergunta, disputa ou folha identificado. A escrita de leitura das notas e o `get_or_create` do sistema são preexistentes. `app/api/views.py:1020-1021`, `app/chamados/juizes.py:1403-1409`, `app/core/utils.py:6-18` |
| Relógio fora da borda | Permanece. FILA 4. |
| Derivação paralela | A espera reutiliza o predicado existente. A fotografia continua fragmentada nos BLOQUEIAS 1–3. `app/api/views.py:1122`, `app/chamados/services/fio.py:234-245` |
| Selo sem mordida | Os mutantes fornecidos possuem asserções pertinentes. As fronteiras dos BLOQUEIAS 1–3 ficaram descobertas. `app/api/tests/test_rotulo_da_espera_no_app.py:204-283,396-417` |
| Campo com dois significados | `status_display` representa o estado ou a espera, conforme o predicado aprovado. Compatibilidade nativa [nao verificado]. `app/chamados/services/verbos.py:162-167` |

### FILA 4 — Relógio ainda lido dentro dos julgamentos

O GET não fixa um `agora` compartilhado. O C6 pode ler `localdate()` e o classificador da falta pode ler `now()` durante a avaliação de cada pergunta. `app/api/views.py:1010`, `app/chamados/juizes.py:649-661,1666-1673`, `app/escala/servico_jornada.py:385-389`.

Contraexemplo: GET atravessando o instante de fim do turno de perguntas que alcançam o fallback. Uma pode ser julgada antes do teto e outra depois. Trata-se de uma limitação preexistente do caminho avulso. Ocorrência efetiva [nao verificado].

## 8. Resolução de x_9 e independência da REABRIR

| Achado da i6 | Situação na i8 |
|---|---|
| Resposta concorrente entre as duas antigas cargas | Curado naquela fronteira. Permanece BLOQUEIA 2. `app/api/tests/test_rotulo_da_espera_no_app.py:285-309` |
| Pergunta nascida entre as cargas | Curado quando nasce após a carga completa. Permanece BLOQUEIA 1. `app/api/tests/test_rotulo_da_espera_no_app.py:311-335` |
| Memo aquecido pelo rótulo antes da correção | Curado. A união recebe C6 previamente e a correção vem primeiro. `app/chamados/services/pergunta_no_app.py:64-67`, `app/api/views.py:1096,1122` |
| Colisão GLPI | FILA 1 |
| Tranca repetida por morta datada | Curada no recorte de T3. Permanece FILA 2. `app/api/tests/test_rotulo_da_espera_no_app.py:252-263` |

**REABRIR:** nenhum dos sete símbolos enumerados em x_8 aparece no caminho acrescentado pelo delta. A i8 utiliza as autoridades existentes e os parâmetros introduzidos pela própria obra. `app/api/views.py:954-957,1006-1010`, `app/chamados/services/fio.py:161-190,306-381`.

Três dos nomes pesquisados continuam existindo em código da cópia, com consumidores próprios:

- `corrigiveis_sob_a_trava`. `app/chamados/services/acoes_disputa.py:105`, `app/chamados/views.py:1473-1476`.
- `recobrar_questionario`. `app/chamados/services/disputa_emissao.py:1987`, `app/chamados/views.py:1492-1493`.
- `respostas_que_o_reabrir_apaga`. `app/chamados/templatetags/chamados_tags.py:251-268`.

A independência funcional do delta está sustentada pela leitura. Certificação da ausência integral de resíduos específicos de rq1–rq5 na árvore, mediante comparação independente com a main [nao verificado].

`pode_solicitar_correcao` conserva o predicado anterior. Seus resultados concorrentes podem divergir da main, inclusive deliberadamente em T2, que preserva o julgamento anterior à reabertura da competência. `app/chamados/models.py:2700-2706`, `app/api/tests/test_rotulo_da_espera_no_app.py:348-378`.

## 9. Cumprimento de x_10 e do brief

| Decisão | Julgamento |
|---|---|
| D1 | Parcial. União principal implementada, unicidade global descumprida. BLOQUEIAS 1–3. |
| D2 | Preservada nos caminhos sem os parâmetros novos. `app/chamados/services/fio.py:178-190,361-381` |
| D3 | Cumprida no GET. `app/api/views.py:1006-1018,1094-1096` |
| D4 | Cumprida para o universo principal. `app/chamados/services/pergunta_no_app.py:64-67`, `app/api/views.py:1096,1122` |
| D5 | Paridade estável condicionada à continência de `q_vivas`. Ver FILA 5. |
| D6 | O delta fornecido não altera juízes, models, views do detalhe, templates ou bin/. Conferência Git independente [nao verificado]. |

### BLOQUEIA 3 — O GET ainda pode carregar e julgar a mesma pergunta duas vezes

Há uma leitura adicional anterior à união, na própria janela de visibilidade. Para chamado encerrado fora da competência corrente com candidata de destino explícito, a janela carrega as perguntas, seus atos, a tranca e executa C6. `app/api/views.py:996`, `app/chamados/services/janela_colab.py:74-103`.

**Contraexemplo já coberto em outro teste:** chamado encerrado antigo mantido visível por uma pergunta viva. O teste existente demonstra expressamente a passagem dessa pergunta pelo C6 durante a seleção da janela. `app/chamados/tests/test_c1_janela_colab.py:139-149`.

Depois, o GET carrega novamente a pergunta pelo universo da consulta compartilhada e executa outro julgamento frio. `app/api/views.py:1006-1010`, `app/chamados/services/fio.py:348-360`, `app/chamados/services/pergunta_no_app.py:64-67`.

São duas cargas de instâncias e pelo menos dois julgamentos frios daquela pergunta. A exigência expressa de T2 de um único julgamento por pergunta no GET não foi cumprida nesse caminho. `x_3_brief.md:21`.

**O318 também conserva sua leitura independente.** Quando há marco faltante, a projeção consulta o domínio do fato e obtém outras instâncias, incluindo outro prefetch de decisões. A escolha da canônica e a guarda da validação podem, portanto, observar um ato posterior ao da união. `app/api/views.py:1064-1081`, `app/chamados/services/declaracao_texto.py:259-287,497-507,612-620`, `app/chamados/services/fio.py:1592-1603`.

A lista, o rótulo e a correção principais compartilham as instâncias fornecidas pela união. A seleção dos cartões e os marcos O318 continuam sujeitos a outras fotografias. Classificação por entrega obrigatória D1/T2 incompleta. `CLAUDE.md:162-169`, `x_3_brief.md:12,21`.

## 10. Eleição pelo destino

Com dados estáveis, os dois caminhos elegem a mesma disputa. `app/chamados/services/fio.py:161-190,349-357`.

| Caso | Resultado |
|---|---|
| Pergunta morta | Continua candidata ao cabeçalho |
| Disputa externa | Continua candidata ao cabeçalho |
| Várias perguntas candidatas | Vence a de maior PK |
| Disputa própria aberta do container | Tem precedência sobre o destino |
| Desempate entre disputas do container | `-aberta_em`, `-pk` |

`app/chamados/services/fio.py:153-190,353-357`.

A anotação `no_universo` restringe as perguntas que serão julgadas, enquanto a eleição recebe a lista completa de candidatas. A propriedade `aberta` equivale a `fechada_em is None`. `app/chamados/services/fio.py:354-360,380`, `app/chamados/models.py:2078-2080`.

A presença de destinos externos válidos no estoque atual [nao verificado]. As portas atuais recusam costura para outro colaborador. `app/chamados/services/fio.py:2134-2150`.

A equivalência sob alteração concorrente da disputa permanece comprometida pelo BLOQUEIA 1.

## 11. Mortas, conteúdo e ordem

A ordem continua determinada por dia, ausência de dia e PK. A partição continua delegando ao C21 e ao estado da disputa. `app/chamados/services/ordem_perguntas.py:1-3`, `app/chamados/services/pergunta_no_app.py:110-122`.

Julgar todas as mortas pode encarecer o GET, conforme FILA 2.

### FILA 5 — O resultado depende de `q_vivas` conter efetivamente todas as vivas

Existe um contraexemplo lógico para uma fotografia de acervo com divergência entre ato e projeção:

- Pergunta datada, sem validação, com resposta vigente na se

[truncado em 20000 de 22492 caracteres]

_6040 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
