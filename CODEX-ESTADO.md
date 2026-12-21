# CODEX-ESTADO

> Ultima resposta processada: **21/12/2026 20:58** · publicado em **21/12/2026 20:58** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 21/12 20:58 · sessao 3d5bcc54b234 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: verde | bloqueia 0 | proximo: sessao rodar a sonda na sombra e conferir os remanescentes antes do PODE-EMITIR [nao verificado] | onde: bin/sombra.sh:618

```python
import json
import logging
import sys
from collections import defaultdict
from contextlib import ExitStack, redirect_stdout, redirect_stderr
from datetime import datetime, timedelta
from io import StringIO
from types import SimpleNamespace
from unittest.mock import patch

from django.db import connection, transaction

from ponto.models import DiaPago, FechamentoMensal
from ponto.motor_calculo_v2 import (
    MotorBase,
    Motor12x36,
    MotorComercial,
    MotorTurnoPartido,
    localizar,
)
from ponto.juiz_batida import intervalo_cadastrado
from ponto.turnos import intervalos_do_turno, pausas_abaixo_do_piso
from ponto.services import fechamento, dia_pago


ANO = 2026
MES = 11
AGORA = datetime.fromisoformat("2026-12-21T16:52:00-03:00")
ALVOS = {255, 282}
NV = "[nao verificado]"
UM_DIA = timedelta(days=1)
MOTOR = "app/ponto/motor_calculo_v2.py"

# Linhas dos returns da funcao ORIGINAL nesta copia.
RETORNOS = {
    2120: "SEM_CONTEXTO_OU_REGIME",
    2122: "BATIDA_OU_FOLGA",
    2126: "SEM_ALIMENTACAO",
    2129: "SEM_CELULA_DO_VINCULO",
    2131: "SEM_ATA",
    2134: "MARCADA",
    2141: "TURNOS_OU_PAUSA",
    2147: "ATA_BATIDA_OU_IRREGULAR",
    2149: "ATA_INCOMPLETA",
    2152: "PAR_DIVERGE_DA_ATA",
    2172: "FIXA_RECORTE",
    2173: "JANELAS_FIXAS_INVALIDAS",
    2176: "SEM_DURACAO_NO_DNA",
    2180: "DURACAO_ATE_4H",
    2183: "DURACAO_SEM_BASE_INTEGRAL",
    2204: "DURACAO_APLICADA",
}


class ErroSonda(RuntimeError):
    pass


def serializar(registro):
    return "JSONDUMP " + json.dumps(
        registro, allow_nan=False, sort_keys=True
    )


def emitir(**registro):
    print(serializar(registro), flush=True)


def erro_seguro(exc):
    # Mensagens de excecoes externas podem conter dados pessoais.
    tb = exc.__traceback__
    while tb and tb.tb_next:
        tb = tb.tb_next

    return {
        "tipo": type(exc).__name__,
        "codigo": str(exc) if isinstance(exc, ErroSonda) else NV,
        "linha": tb.tb_lineno if tb else None,
    }


def arred(valor):
    return round(float(valor), 9)


def pares_normalizados(pares):
    return {
        (localizar(a), localizar(z))
        for a, z in pares
        if a is not None and z is not None and a <= z
    }


def pares_do_turno(turno):
    # Le as duas classes de pares ja julgados.
    # app/ponto/turnos.py:525-549
    return pares_normalizados(
        list(intervalos_do_turno(turno))
        + list(pausas_abaixo_do_piso(turno))
    )


def detalhe_guarda(linha, dados):
    # A linha e a causa primária. Os detalhes leem os operandos
    # da guarda efetivamente alcancada.
    if linha == 2120:
        if dados["ec"] is None:
            return "SEM_VINCULO"
        if dados["dia"] is None:
            return "SEM_DIA"
        return "REGIME_EXCLUIDO"

    if linha == 2122:
        return "INTERVALOS" if dados["intervalos"] else "FOLGA"

    if linha == 2126:
        return "SEM_MAPA" if not dados["cels"] else "CID_INVALIDO"

    if linha == 2129:
        return (
            "SEM_CELULA" if dados["cel"] is None
            else "OUTRO_VINCULO"
        )

    if linha == 2141:
        turnos = dados["turnos"]
        if not turnos:
            return "SEM_TURNO"
        if len(turnos) != 1:
            return "MULTIPLOS_TURNOS"
        if intervalos_do_turno(turnos[0]):
            return "PAUSA_BATIDA"
        if pausas_abaixo_do_piso(turnos[0]):
            return "PAUSA_ABAIXO_DO_PISO"
        return NV

    if linha == 2147:
        resposta = dados["resposta"]
        if dados["pausa"].get("fonte") == "batido":
            return "ATA_BATIDA"
        if resposta["desalinhado"]:
            return "DESALINHADO"
        return "EM_ABERTO"

    if linha == 2149:
        resposta = dados["resposta"]
        return "+".join(
            k for k, condicao in (
                ("NAO_SEI", resposta["nao_sei"]),
                ("ORFAS", resposta["orfas"]),
                ("SEM_ENTRADA", not resposta["entrada"]),
                ("SEM_SAIDA", not resposta["saida"]),
            ) if condicao
        )

    if linha == 2183:
        if not dados["cadastrado"]:
            return "SEM_VALOR_CADASTRADO"
        if dados["s"] != dados["s_he"]:
            return "CAUDA_FORA_DA_BASE"
        return "DURACAO_MAIOR_QUE_PAR"

    return ""


def apurar(cid):
    original_pausa = MotorBase._pausa_pre_assinalada
    original_minima = MotorBase._intra_minima
    original_fatias = fechamento.apurar_por_fatia
    original_forma = fechamento._forma_da_leitura
    recalcular = fechamento.recalcular_fechamento_mes

    chamadas = {}
    minimas = {}
    contexto_por_periodo = {}
    contextos_por_dia = defaultdict(list)
    captura = {}

    def pausa(self, periodo, intervalos, dia, e, s, s_he):
        observado = {}

        def trace_local(frame, evento, arg):
            if evento == "return":
                observado["linha"] = frame.f_lineno
                observado["dados"] = dict(frame.f_locals)
            return trace_local

        def trace_global(frame, evento, arg):
            if frame.f_code is original_pausa.__code__:
                frame.f_trace_lines = False
                return trace_local
            return None

        anterior = sys.gettrace()
        try:
            sys.settrace(trace_global)
            retorno = original_pausa(
                self, periodo, intervalos, dia, e, s, s_he
            )
        finally:
            sys.settrace(anterior)

        linha = observado.get("linha")
        if linha not in RETORNOS:
            raise ErroSonda("return_da_pausa_desconhecido")

        dados = observado["dados"]
        chamadas[id(periodo)] = {
            "periodo": periodo,
            "dia": dia,
            "motor": type(self).__name__,
            "linha": linha,
            "motivo": RETORNOS[linha],
            "detalhe": detalhe_guarda(linha, dados),
            "vazia": not bool(retorno),
            "intervalos_batidos": pares_normalizados(intervalos or ()),
            "ata_batida": (
                (dados.get("pausa") or {}).get("fonte") == "batido"
            ),
        }
        return retorno

    def minima(self, quando, bruto_min=None):
        valor = original_minima(self, quando, bruto_min)
        chamador = sys._getframe(1)
        dados = chamador.f_locals

        # Consome o minimo realmente retornado ao escritor da intra.
        # motor:3199,3400-3416,3666.
        if chamador.f_code in (
            Motor12x36.calcular_periodo.__code__,
            MotorComercial.calcular_periodo.__code__,
        ):
            p = dados["periodo"]
            minimas[id(p)] = {
                "periodo": p,
                "minimo": valor,
                "pares_partido": set(),
            }

        elif chamador.f_code is MotorTurnoPartido.calcular_mes.__code__:
            p = dados["p_prox"]
            par = dados["_par"]
            pares = pares_do_turno(dados["_t_saida"])
            minimas[id(p)] = {
                "periodo": p,
                "minimo": valor,
                "pares_partido": {par} if par in pares else set(),
            }

        return valor

    def fatias(
        colab, ini, fim, batidas, escalas, celulas,
        montar_motor, **kwargs
    ):
        with ExitStack() as stack:

            def montar(esc, fatia_ini, fatia_fim):
                # Le a cobertura decidida pelo escritor.
                # fechamento.py:330-342
                chamador = sys._getframe(1)
                dias = set(chamador.f_locals["_dias_da_fatia"])

                motor = montar_motor(esc, fatia_ini, fatia_fim)
                calcular = motor.calcular_mes

                def calcular_capturado(*args, **kw):
                    if kw.get("escala_colaborador") is not esc:
                        raise ErroSonda("vinculo_da_fatia_divergente")

                    resultado = calcular(*args, **kw)
                    ctx = SimpleNamespace(
                        motor=motor,
                        esc=esc,
                        te=esc.tipo_escala,
                        celulas=celulas,
                        turnos=tuple(
                            getattr(motor, "_turnos_juiz_calc", ()) or ()
                        ),
                    )

                    for dia in dias:
                        contextos_por_dia[dia].append(ctx)

                    for p in resultado.periodos + resultado.periodos_ft:
                        if id(p) in contexto_por_periodo:
                            raise ErroSonda("periodo_em_duas_fatias")
                        contexto_por_periodo[id(p)] = ctx

                    return resultado

                stack.enter_context(
                    patch.object(motor, "calcular_mes", calcular_capturado)
                )
                return motor

            return original_fatias(
                colab, ini, fim, batidas, escalas, celulas,
                montar, **kwargs
            )

    def colher(objeto, retornar_objeto):
        chamador = sys._getframe(1)
        if chamador.f_code is recalcular.__code__:
            dados = chamador.f_locals

            if dados.get("fechamento") is objeto:
                resultado = dados["resultado"]
                captura.update(
                    colab=dados["colab"],
                    janela=(dados["_data_ini"], dados["_data_fim"]),
                    resultado=resultado,
                    insumos=dict(
                        periodos=resultado.periodos,
                        ft_certa=dados["_ft_certa"],
                        ft_feriado=dados["_ft_feriado"],
                        ft_sem_escala=dados["_ft_sem_escala"],
                        orfaos_por_dia=dados["_orfaos_por_dia"],
                        faltas_por_dia=dados["_faltas_por_dia"],
                        atraso_por_dia=dados["_atrasos_dia"],
                        credito_por_dia=dados["_creditos_dia"],
                        reflexo_dsr=objeto.horas_reflexo_dsr,
                        banco=objeto.saldo_banco_horas,
                        abono_por_dia=dados["_abono_dia"],
                        previsto_por_dia=dados["_prev_dia_m"],
                        realizado_por_dia=dados["_real_dia_m"],
                        dia_da_jornada=resultado.dia_da_jornada,
                        furos_do_motor=dados["_furos_afirmaveis"],
                        regua_por_dia=dados["_regua_por_dia"],
                        versao_motor=dados["_carimbo_regua"],
                    ),
                )

        return original_forma(objeto, retornar_objeto)

    with (
        patch.object(MotorBase, "_pausa_pre_assinalada", pausa),
        patch.object(MotorBase, "_intra_minima", minima),
        patch.object(fechamento, "apurar_por_fatia", fatias),
        patch.object(fechamento, "_forma_da_leitura", colher),
    ):
        leitura = recalcular(
            MES, ANO,
            colaborador_ids=[cid],
            somente_leitura=True,
            lavrar_dias_pagos=False,
            retornar_objeto=True,
            propagar_falha=True,
            agora=AGORA,
        )

    if cid not in leitura:
        raise ErroSonda("fechamento_ausente")

    if not captura or captura["colab"].pk != cid:
        raise ErroSonda("apuracao_corrente_ausente")

    captura.update(
        chamadas=chamadas,
        minimas=minimas,
        contexto_por_periodo=contexto_por_periodo,
        contextos_por_dia=contextos_por_dia,
    )
    return captura


def diario_em_memoria(captura):
    # Mesmo destino em memoria de x_2 e x_3.
    # app/ponto/services/dia_pago.py:377-396
    linhas = []
    destino = SimpleNamespace(
        filter=lambda **kw: SimpleNamespace(delete=lambda: None),
        bulk_create=linhas.extend,
    )

    with patch.object(DiaPago, "objects", new=destino):
        total = dia_pago.lavrar(
            captura["colab"], MES, ANO,
            versao="motor",
            **captura["insumos"],
        )

    diario = {
        p.data: p for p in linhas if p.tipo == DiaPago.TIPO_DIA
    }
    ajustes = sum(p.tipo == DiaPago.TIPO_AJUSTE for p in linhas)

    if ajustes != 1 or len(diario) + 1 != total or total != len(linhas):
        raise ErroSonda("lavra_incompleta_ou_duplicada")

    return diario


def pares_batidos_do_periodo(p, ctx, captura):
    chamada = captura["chamadas"].get(id(p))
    minimo = captura["minimas"].get(id(p))
    pares = set()

    if chamada:
        pares.update(chamada["intervalos_batidos"])

    if minimo:
        pares.update(minimo["pares_partido"])

    if p.saida is not None:
        for turno in ctx.turnos:
            pares.update(
                (a, z) for a, z in pares_do_turno(turno)
                if p.entrada <= a <= z <= p.saida
            )

    return pares


def identificar_A(p, ctx, captura, chamadas_do_dia):
    chamada = captura["chamadas"].get(id(p))
    minimo = captura["minimas"].get(id(p))
    pares = pares_batidos_do_periodo(p, ctx, captura)

    batido = arred(ctx.motor._intra_real(pares))
    minimo_min = float(minimo["minimo"]) if minimo else NV

    if pares and minimo:
        curta = batido < minimo_min
    elif minimo is None or (chamada and chamada["ata_batida"]):
        curta = NV
    else:
        curta = False

    if chamada:
        motivo = chamada["motivo"]
        detalhe = chamada["detalhe"]
        linha = chamada["linha"]
        vazia = chamada["vazia"]
    else:
        motivo = (
            "NAO_CHAMADA_NO_PERIODO"
            if chamadas_do_dia else "NAO_CHAMADA"
        )
        detalhe = type(ctx.motor).__name__
        linha = None
        vazia = None

    return dict(
        vinculo=ctx.esc.pk,
        tipo_escala=ctx.te.pk,
        motor=type(ctx.motor).__name__,
        folga_trabalhada=bool(p.folga_trabalhada),
        minutos=arred(p.minutos_intrajornada_indenizada),
        motivo=motivo,
        detalhe=detalhe,
        linha_return=linha,
        retorno_vazio=vazia,
        grupo="BATIDA_A_MENOR" if curta is True else "DEMAIS",
        batida_a_menor=curta,
        pausa_batida_min=batido if pares else (
            NV if chamada and chamada["ata_batida"] else 0.0
        ),
        minimo_motor_min=minimo_min,
        pausa_descontada_min=arred(p.intra_descontada or 0),
    )


def modalidade(ctx, cid, dia):
    # Cadastro do DIA, inclusive quando houve batida.
    # escala/models.py:252-259,1313-1355
    cel = (ctx.celulas or {}).get((cid, dia))
    dna = (cel.dna or {}) if cel is not None else {}
    pausas = ctx.esc.pausas_do_dia(dia, celulas=ctx.celulas)

    if pausas:
        modo = "FIXA"
        cad, _ = intervalo_cadastrado(
            ctx.te, dia, cadastro=True, pausas=pausas
        )
        fonte = "DNA" if cel is not None else "TEMPLATE"
    else:
        livre = (
            dna.get("intervalo_livre") if cel is not None
            else ctx.te._intervalo_livre()
        )
        fonte = "DNA" if cel is not None else "TEMPLATE"

        if livre is True:
            cad, _ = intervalo_cadastrado(
                ctx.te, dia, cadastro=True, pausas=None
            )
            modo = "DURACAO" if cad else "DURACAO_SEM_VALOR"
        elif livre is False:
            modo, cad = "SEM_PAUSA", 0
        else:
            modo, cad = NV, NV

    return dict(
        modalidade=modo,
        modalidade_template=ctx.te.intervalo_modo,
        fonte_modalidade=fonte,
        pausa_cadastrada_min=cad,
        vinculo=ctx.esc.pk,
        tipo_escala=ctx.te.pk,
        motor=type(ctx.motor).__name__,
        celula_vinculo=cel.escala_geradora_id if cel else None,
    )


def medir_B(cid, dia, ps, contextos, captura, diario):
    linha = diario.get(dia)
    atraso = float(getattr(linha, "horas_atraso", 0) or 0) * 60
    antecipada = (
        float(getattr(linha, "horas_saida_antecipada", 0) or 0) * 60
    )
    trabalhado = sum(
        float(p.minutos_trabalhados or 0)
        + float(p.minutos_fora_janela or 0)
        for p in ps
    )

    pares = set()
    ata_batida = False

    for p in ps:
        ctx = captura["contexto_por_periodo"][id(p)]
        pares.update(pares_batidos_do_periodo(p, ctx, captura))

        chamada = captura["chamadas"].get(id(p))
        ata_batida |= bool(chamada and chamada["ata_batida"])

        # Le o turno que efetivamente contem a entrada do periodo.
        for turno in ctx.turnos:
            if any(
                localizar(b.timestamp) == p.entrada
                for b in turno.batidas
            ):
                pares.update(pares_do_turno(turno))

    batida = True if pares else (NV if ata_batida else False)

    registro = dict(
        dia=dia.isoformat(),
        modalidade=NV,
        pausa_batida=batida,
        pausa_batida_min=arred(MotorBase._intra_real(pares))
        if pares else (NV if ata_batida else 0.0),
        previsto_bruto_min=NV,
        previsto_motor_min=NV,
        previsto_liquido_min=NV,
        trabalhado_min=arred(trabalhado),
        atraso_min=arred(atraso),
        antecipada_min=arred(antecipada),
        excesso_min=NV,
    )

    if len(contextos) != 1:
        registro["motivo_medicao"] = (
            "SEM_FATIA" if not contextos else "MULTIPLAS_FATIAS"
        )
        registro["modalidades"] = [
            modalidade(ctx, cid, dia) for ctx in contextos
        ]
        return registro

    ctx = contextos[0]
    registro.update(modalidade(ctx, cid, dia))
    modo = registro["modalidade"]
    cad = registro["pausa_cadastrada_min"]

    # Autoridade do previsto que o proprio motor consulta (motor:1390-1447).
    previsto = ctx.motor._previsto_do_dia(dia)
    if previsto is None:
        registro["motivo_medicao"] = "PREVISTO_INDISPONIVEL"
        return registro

    previsto = float(previsto)
    registro["previsto_motor_min"] = previsto

    if previsto == 0:
        bruto = liquido = 0.0
    else:
        hi, hf, _, _ = ctx.esc.marcos_do_dia(
            dia, celulas=ctx.celulas
        )
        bruto = float(ctx.te._jornada_bruta_cadastro(hi, hf))
        registro["previsto_bruto_min"] = bruto

        if modo == NV or bruto < previsto:
            registro["motivo_medicao"] = "PREVISTO_OU_MODO_DIVERGENTE"
            return registro

        if modo == "DURACAO":
            # A duracao cadastrada sai UMA vez, inclusive com batida.
            # escala/utils.py:2470-2485; motor:2058-2062.
            if previsto != bruto:
                registro["motivo_medicao"] = "DURACAO_PREVISTO_NAO_BRUTO"
                return registro

            liquido = max(0.0, bruto - float(cad))
        else:
            liquido = previsto

    deficit = max(0.0, liquido - trabalhado)
    excesso = max(0.0, atraso + antecipada - deficit)

    registro.update(
        previsto_bruto_min=arred(bruto),
        previsto_liquido_min=arred(liquido),
        deficit_real_min=arred(deficit),
        excesso_min=arred(excesso),
    )
    return registro


def medir_colab(cid, captura, diario):
    ini, fim = captura["janela"]
    resultado = captura["resultado"]

    todos = defaultdict(list)
    normais = defaultdict(list)
    linhas_por_dia = defaultdict(list)

    for p in resultado.periodos + resultado.periodos_ft:
        dia = resultado.dia_da_jornada.get(id(p))
        if dia is None or not ini <= dia <= fim:
            raise ErroSonda("periodo_sem_dia_valido")

        if id(p) not in captura["contexto_por_periodo"]:
            raise ErroSonda("periodo_sem_vinculo_capturado")

        todos[dia].append(p)

    if sum(map(len, todos.values())) != len({
        id(p) for ps in todos.values() for p in ps
    }):
        raise ErroSonda("periodo_final_duplicado")

    for p in resultado.periodos:
        normais[resultado.dia_da_jornada[id(p)]].append(p)

    for chamada in captura["chamadas"].values():
        linhas_por_dia[chamada["dia"]].append(chamada["linha"])

    casos_A, casos

[truncado em 20000 de 31944 caracteres]

## 21/12 20:55 · sessao 71f85e12f6fb · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: opcao (b) do aval 1920 | onde: app/ponto/motor_calculo_v2.py:1351

## 1. L-093 — bloqueio no arredondamento

Os casos do aval conferem pela regra, em minutos.

| Caso | Previsto líquido | Trabalhado real | Desconto |
|---|---:|---:|---:|
| R1 — 07:30–19:30 | 660 | 660 | 0 |
| R2 — 07:30–19:00 | 660 | 630 | 30 |
| R3 — pausa fixa | 660 | 630 | 30 |
| R4 — dia aberto | 720 | 690 | 0 |
| R5 — abono parcial de 15 min | 660 | 630 | 15 |

Fontes: `app/ponto/motor_calculo_v2.py:1272-1359`, `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:597-613,669-700`.

**Contraexemplo à garantia literal da L-093:** escala 07–19, duração 60, batidas 07:30:01–18:29:59.

- Trabalhado líquido: 599,966667 min.
- Déficit real: 60,033333 min.
- Atraso e antecipada arredondados individualmente: 30,02 + 30,02 = **60,04 min**.

O rateio conserva o excesso sobre o teto, inclusive quando comparado ao déficit arredondado de 60,03. Trata-se de limitação herdada do arredondamento anterior, demonstrável também na pré-assinalação por duração. (`app/ponto/motor_calculo_v2.py:1351-1359,2592-2604`)

Demais casos adversariais:

- **Partido:** 630 trabalhados, carimbo único de 60, teto 30. A matriz usa o segundo par como portador. (`app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:619-662`)
- **Previsto zero:** teto zero. **None:** conserva o desconto anterior, conforme L-093. (`app/ponto/motor_calculo_v2.py:1332-1351`, `app/docs/LEIS.md:113`)
- **Meia-noite:** 19:30–07:00, com base integral e duração 60, resulta em 630 trabalhados e teto 30. (`app/escala/utils.py:2430-2440`, `app/ponto/motor_calculo_v2.py:1350-1351`)
- **HE fora da janela:** 630 trabalhados mais 30 bloqueados resultam em déficit zero. (`app/ponto/motor_calculo_v2.py:1348-1351`)

## 2. Helper e trabalhado real — verde [nao verificado]

O helper único soma os carimbos. O teto e o limite da HE consomem essa mesma soma, cada qual em sua fórmula. O trabalhado do teto continua incluindo os minutos bloqueados pela janela. (`app/ponto/motor_calculo_v2.py:1348-1351,2034-2036,2060-2062`)

## 3. Leitores — bloqueio no dia misto

`regras.py` empresta o método do motor e transporta a duração exclusivamente no primeiro período. `periodo.py` soma duração, trabalhado e minutos fora da janela sobre `_carimbados`. (`app/ponto/calculador/regras.py:115,288-290`, `app/ponto/calculador/periodo.py:822-830`)

**A igualdade com o motor falha para um resultado misto recebido pelos leitores.**

| Período do mesmo dia | Trabalhado | Duração carimbada |
|---|---:|---:|
| Normal, 07:30–19:00 | 630 | 60 |
| Folga trabalhada, 19:00–19:30 | 30 | 0 |

Com previsto bruto 720:

- Motor considera somente `resultado.periodos` e devolve teto 30.
- Releitura considera `_trabalho + _folga` e devolve teto zero.

A diferença decorre dos universos efetivamente consumidos. (`app/ponto/motor_calculo_v2.py:1193-1203`, `app/ponto/calculador/periodo.py:822-830`). Ocorrência desse resultado misto em produção **[nao verificado]**.

Há ainda uma diferença herdada para `None`. `pontualidade_do_dia` preserva essa resposta, enquanto `pontualidade_no_dia` a converte em zero. (`app/ponto/calculador/regras.py:129-136`, `app/ponto/calculador/periodo.py:474`)

Nenhum outro chamador direto de produção do teto foi localizado além das três chamadas do motor e da fronteira do calculador. (`app/ponto/motor_calculo_v2.py:3132,3603,3938`, `app/ponto/calculador/regras.py:289`)

## 4. Selo da fronteira — verde [nao verificado]

A AST encontra o helper pelo argumento `ps`, independentemente do nome do método. O caso fabricado usa `qualquer_nome`. As duas igualdades, campos faltantes e campos excedentes, continuam exatas. (`app/ponto/tests/test_fronteira_pontualidade_completa.py:55-65,87-92,105-127`)

P5 morreu nas duas asserções pertinentes. (`x_7_placar.txt:28`)

## 5. Escopo contra tr5b — verde [nao verificado]

- O diff funcional do motor está circunscrito ao teto e à extração da soma antes existente no limite da HE. (`x_2_diff_tr6.patch`, `app/ponto/motor_calculo_v2.py:1350-1351,2034-2036,2060`)
- Intra, trabalhadas, noturno, extras e banco preservam a apuração da tr5b pelo cotejo do diff.
- Interseção literal das adições não vazias com x_a = **0**. (`x_2_diff_tr6.patch`, `x_a_noturno_proibida.patch`, `x_9_verif_tr5b.md`, seção 5)
- Cadastro, escala, vínculo e fechamento estão fora dos arquivos alterados em x_1. Preservação efetiva das competências exportadas em produção **[nao verificado]**.

## 6. Dinheiro — fila 1

| Competência | Colaboradores na sonda anterior | Desconto indevido |
|---|---:|---:|
| 11/2026 | 4 | 181 min |
| 12/2026 | 3 | 143 min |

Fonte: `x_5_aval_1920.txt:3`.

A rubrica atingida pela tr6 é `atraso_diurno`, evento **8069 — HORAS FALTAS PARCIAL**, que soma atraso e saída antecipada. (`app/folha/export.py:400-416,465-466`)

Sonda posterior com zero colaboradores, DIFF monetário das demais rubricas, lista individual para o DP e valores em reais **[nao verificado]**.

## 7. Tr6c — verde no selo, fila 2 na prova por hash [nao verificado]

O `rg` confirma os 14 ajudantes privados em `MotorBase`. O comentário RELIDO descreve fielmente o helper e seus dois chamadores. A igualdade exata e o conjunto de portas públicas permanecem. (`app/ponto/tests/test_contract_juiz_batida.py:118-155,330-366`, `app/ponto/motor_calculo_v2.py:2034-2036`)

As últimas cinco linhas do placar conferem, conforme o recorte declarado. Controle verde, RED e M1–M3 mortos. (`x_7_placar.txt:29-33`) [nao verificado]

A exclusividade da alteração desde `460820fc9` é declarada em x_c. Verificação independente dos hashes **[nao verificado]**, pois a cópia não disponibiliza metadados Git.

**Certificação fornecida:** recorte com 367 testes verdes e volta de 21.235 testes, rc=0, no hash solicitado. (`x_7_placar.txt:1`, `x_8_volta.txt:20-39`) [nao verificado]

Os dois contraexemplos são estáticos. Sua incidência e seu impacto financeiro em produção permanecem **[nao verificado]**.

## 21/12 20:53 · sessao e3b1bd3eed2d · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e verificador | onde: bin/tests/test_reversao_o263.sh:351

**Entrega rev5**

- DRY e APPLY exercitados com `subTest`, dublês reiniciados e sequências próprias de estados. `bin/tests/test_reversao_o263.sh:359-374`
- Alvo congelado `[1, 2, 3]`, universo atual `[2, 3, 4]`. `bin/tests/test_reversao_o263.sh:30,354-356`
- Exclusões únicas com filtros exatos, nenhuma recriação, porta de restauração sem chamadas e transação encerrada sem erro. Rollback exigido somente no DRY. `bin/tests/test_reversao_o263.sh:375-391`

**RED-CERTO**

`bash bin/tests/test_reversao_o263.sh` — 14 testes verdes, RC 0. `bin/tests/test_reversao_o263.sh:351-391`

Mutante executado em memória com `if dry or not mensais:` em `bin/restore_o263_comp10.py:170`.

- Antes da alteração: RC 0.
- Após a alteração: RC 1, falha no APPLY em `bin/tests/test_reversao_o263.sh:391`.

```text
AssertionError: Expected 'set_rollback' to not have been called. Called 1 times.
Calls: [call(True)].
FAILED (failures=1)
```

Mutante adicional de consulta ao universo vivo falhou nos dois modos, RC 1. `bin/tests/test_reversao_o263.sh:375`

Somente o selo foi editado. SHA-256 dos instrumentos e do ensaio conferidos antes e depois, idênticos. `bin/restore_o263_comp10.py:1`, `bin/snapshot_o263_comp10.py:1`, `bin/ensaio_reversao_o263_sombra.sh:1`

Certificação pelo Code e pelo opus [nao verificado].

LEI-AKITA: origem=bin/tests/test_reversao_o263.sh:351, testemunha=bin/restore_o263_comp10.py:140-176, RED=test_RED_foto_vazia_alvo_congelado, quem-mais-le=bin/suite_impacto_host.sh:438, juizes novos=0, padrao=n/a (instrumento)

## 21/12 20:45 · sessao f34c34eee8b6 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: recuperar a testemunha de APPLY da foto vazia com alvo congelado | onde: bin/tests/test_reversao_o263.sh:351

## 1. Cobertura da rev1

| Cobertura | Parecer | Testemunha atual |
|---|---|---|
| 28 derivados | Verde | `app/ponto/tests/test_reversao_mensal.py:30-37` |
| Conversão dos campos reais | Verde | `app/ponto/tests/test_reversao_mensal.py:39-60` |
| Motor e oráculo | Verde | `bin/tests/test_reversao_o263.sh:246-265` |
| Abertura exclusiva `x` | Verde | `bin/tests/test_reversao_o263.sh:267-291` |
| Guarda e identidade do restore | Verde | `bin/tests/test_reversao_o263.sh:368-424,450-465` |
| Snapshot e restore integrados | Recuperada | `bin/ensaio_reversao_o263_sombra.sh:174-222` |
| Rollback real após divergência | Recuperada | `bin/ensaio_reversao_o263_sombra.sh:140-171` |
| APPLY da foto vazia com universo alterado | **Bloqueia** | `bin/tests/test_reversao_o263.sh:351-366` |

**Bloqueio 1.** O verificador da rev2 registrou a perda do APPLY real da foto vazia após desligamento e entrada de colaboradores. O host atual exercita esse cenário somente em DRY. O ensaio integrado exige mensais e diários presentes na foto. Portanto, aquela cobertura permanece perdida. `x_7_verif_rev2.md:13`, `bin/tests/test_reversao_o263.sh:351-366`, `bin/ensaio_reversao_o263_sombra.sh:114`

Contraexemplo adversarial: trocar `if dry:` por `if dry or not mensais:` imediatamente antes de `transaction.set_rollback(True)`. Um APPLY de foto vazia reverteria as exclusões indevidamente. O caso vazio do host, a pista e os ensaios apresentados continuariam verdes. Contraexemplo estático, execução [nao verificado]. `bin/restore_o263_comp10.py:170-171`, `bin/tests/test_reversao_o263.sh:351-366`, `app/ponto/tests/test_reversao_mensal.py:245-266`, `bin/ensaio_reversao_o263_sombra.sh:114`

## 2. Controle integrado e M4 — VERDE [nao verificado]

Os sete passos foram registrados como OK em ambas as competências.

| Passo | 11/2026 | 12/2026 |
|---|---:|---:|
| Foto — alvo | 654 | 603 |
| Recálculo — processados | 654 | 603 |
| Restore APPLY | OK | OK |
| Conferência dos derivados | 17.192 valores | 16.660 valores |
| Divergência provocada e rollback | OK | OK |
| DRY e rollback | OK | OK |
| Independência das competências e integridade da foto | OK | OK |

`x_9_ensaio_controle.log:4-7,74-82,210-219`

**M4 morreu pela causa esperada.** Passou pela foto, recálculo, APPLY normal e conferência. A divergência provocada chegou à comparação posterior e produziu `AssertionError: rollback APPLY: FM=False DiaPago=False`, com RC 1. `x_a_ensaio_M4.log:74-110`, `x_4_placar.txt:7` [nao verificado]

O código exige a mensagem específica de divergência mensal e compara integralmente FM e DiaPago após o rollback, inclusive IDs e carimbos. A testemunha integrada recupera o contraexemplo original da rev2. `bin/ensaio_reversao_o263_sombra.sh:140-171`

### Achado de fila 1 — recusas do oráculo

O controle registrou 65 recusas de lavratura na competência 11 e 126 na 12. A porta contabiliza colaboradores processados mesmo diante de `RecusaDeProcedencia` do oráculo. O ensaio comprova a reversão, mas o sucesso integral da relavratura do oráculo permanece [nao verificado]. `x_9_ensaio_controle.log:9-73,84-209`, `app/ponto/services/fechamento.py:1533-1559`

A origem dessas recusas na base ou na candidata permanece [nao verificado].

## 3. Carga e origem dos instrumentos — VERDE [nao verificado]

- O host resolve a raiz da candidata pelo próprio caminho e carrega os instrumentos por caminho explícito. `bin/tests/test_reversao_o263.sh:5-24,89-96`
- A carga ocorre uma vez em `setUpModule`, antes dos testes. O RED registra RC 5. `bin/tests/test_reversao_o263.sh:98-111`, `x_4_placar.txt:2`
- O ensaio copia os instrumentos da candidata e confere a origem dos módulos importados. `bin/ensaio_reversao_o263_sombra.sh:21-27,71-75`
- Controle, RED e M1–M3 apresentam os resultados esperados. `x_4_placar.txt:1-5`

## 4. Fábrica e isolamento — VERDE pelo diff fornecido [nao verificado]

Suite, montagem, wrapper, disjuntor e runner estão fora dos arquivos alterados nos diffs apresentados. `x_1_diff.patch:1`, `x_8_diff_rev3.patch:1,245`, `x_b_construtor_rev4.md:4-5`, `app/docs/CORTES.md:751`

A guarda de produção permanece nas duas entradas executáveis. Antes de importar os instrumentos, o ensaio exige banco efetivo `sombra`, tenant `juliani` e ausência de transação externa. `bin/snapshot_o263_comp10.py:45-67,195`, `bin/restore_o263_comp10.py:198`, `bin/ensaio_reversao_o263_sombra.sh:59-75`

A porta existente monta o app da candidata em leitura somente e utiliza as configurações da sombra. `bin/sombra.sh:182-192,618-628`, `app/config/settings/sombra.py:47-51`

## 5. Rev4 — VERDE [nao verificado]

A guarda `${ESTAGIO:?}` está presente nos argumentos do trap, conforme a correção apresentada. `$SONDA` está em `rm -f`, permitido pelo selo. `bin/ensaio_reversao_o263_sombra.sh:19`, `bin/tests/test_rm_com_guarda.sh:4-9`, `x_b_construtor_rev4.md:4-11`

Executei somente o varredor em memória, em leitura: **233 scripts, zero violações** do contrato de `rm` recursivo e `rmdir`. `bin/tests/test_rm_com_guarda.sh:23-60`

A volta da rev4 registra o SHA solicitado, 21.191 testes, 143 selos de host verdes e RC 0. `x_5_volta.txt:29-39` [nao verificado]

## 6. Dinheiro e exportada — VERDE quanto ao código [nao verificado]

O restore continua pela porta canônica, incluindo a trilha de competência exportada. Os diffs apresentados preservam a lógica de cálculo e de exportação. `bin/restore_o263_comp10.py:153-158`, `app/ponto/services/fechamento.py:1744-1756`, `x_8_diff_rev3.patch:1`

Estado efetivo dos dados em produção e identidade Git independente da cópia [nao verificado].

**Conclusão:** os dois defeitos centrais da rev2 foram corrigidos e a guarda da rev4 está conforme. Permanece o bloqueio de cobertura do APPLY da foto vazia, pelo requisito explícito de preservar toda a cobertura da rev1. `bin/ensaio_reversao_o263_sombra.sh:140-222`, `bin/tests/test_reversao_o263.sh:98-111,351-366`

## 21/12 20:40 · sessao f0445024c99c · SELOS-LENTOS-CENSO-300 · construtor · origem=Code

RESUMO: verde 0 | proximo: Code confere RED-CERTO, opus final e medida no tempo 2 | onde: bin/tests/test_hook_stop_borda.sh:664

Entrega: [diff](</tmp/tmp.bhYbtRwSNY/borda1.diff>) · [r.md](</tmp/tmp.bhYbtRwSNY/r.md>) · [arnês RED](</tmp/tmp.bhYbtRwSNY/arnes_borda.py>) · [log](</tmp/tmp.bhYbtRwSNY/arnes_borda.log>)

## Censo

| Universo | Antes | Depois |
|---|---:|---:|
| Casos | 18 | 18 |
| Controles | 18 | 18 |
| Mutantes | 46 | 46 |
| **Execuções** | **82** | **82** |

O diff das listas de nomes ficou vazio. Os corpos dos 18 casos e as 46 mutações foram conferidos integralmente. (`confere_listas.log:1-3`)

## Esperas nominais

| Parcela | Antes | Depois |
|---|---:|---:|
| Trava ocupada | 20 s | 5 s |
| Borda sem prazo | 20 s | 20 s |
| FIFO | 60 s | 30 s |
| Trava presa na queda | 60 s | 60 s |
| Coleta | 4 s | 1 s |
| **Total** | **164 s** | **60 s** |

A parcela simultânea corresponde a `max(5, 20, 30, 60, 1) = 60 s`. São 12 execuções simultâneas e 70 em fila. (`bin/tests/test_hook_stop_borda.sh:664-666,922-934`)

O isolamento caminho por caminho está documentado em `r.md:30-46`.

## RED-CERTO

O arnês confirmou:

- Filho morto, resultado ausente ou ilegível contabilizados como falha.
- Caso, controle e mutante com pastas próprias e saídas inteiras.
- Motivo inesperado do mutante e âncora ausente contabilizados como falha.
- TERM, INT e teto simulado com limpeza dos processos e pastas.
- `SO_CASOS` com rc 3.

(`arnes_borda.log:1-20`)

**M1** — filho sem resultado contado como verde (`bin/tests/test_hook_stop_borda.sh:893`).

```diff
+    except FileNotFoundError:
+        return 0
     except (OSError, ValueError) as erro:
```

O arnês acusou falso verde e falhou. (`arnes_borda.log:21`) [nao verificado]

**M2** — execuções com pasta compartilhada (`bin/tests/test_hook_stop_borda.sh:646`).

```diff
-  local pasta="$1" _tmp="$1" R="$2"
+  local pasta="$1" _tmp="${1%/*}" R="$2"
```

O arnês acusou pasta compartilhada e falhou. (`arnes_borda.log:22`)

**Bateria real, duração e confirmação dinâmica dos 46 motivos de falha:** [nao verificado]. A certificação fica com o Code e o opus verificador, e a medida com o tempo 2.

LEI-AKITA: origem=bin/tests/test_hook_stop_borda.sh, testemunha=veredito do proprio selo (18 casos, 46 mutantes), RED=M1 e M2, quem-mais-le=bin/suite_impacto_host.sh, juizes novos=0, padrao=n/a (instrumento)

## 21/12 20:36 · sessao efc122889533 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: verde | proximo: tr6c, recorte com mutante, volta e opus em paralelo, inteira apos verificador verde | onde: app/ponto/tests/test_contract_juiz_batida.py:355

**CONFERÊNCIA DO BRIEF**

- **Fato confere.** Uma falha em 21.235 testes, por 13 != 14. O ajudante adicional é `_pausa_por_duracao_do_dia`. (app/docs/RELATO.md:11219).
- **Item (1) — verde.** O brief exige a releitura. O ajudante é privado, soma a duração carimbada nos períodos recebidos e atende ao teto da pontualidade e ao limite de HE. Responde uma PARTE do dia, com autoridade do PAR. (x_7_brief_tr6c.md:8, x_5_motor_tr6.patch:31, app/docs/CORTES.md:479).
- **Item (2) — verde.** As quatro atualizações anteriores, 8→10→11→12→13, têm comentário RELIDO. O brief segue esse molde, atualizando também a mensagem da assertiva. (app/ponto/tests/test_contract_juiz_batida.py:338-356).
- **PROIBIDOS — verde.** O brief restringe a escrita ao teste, preserva a igualdade exata, o varredor e as demais assertivas, dentro da própria tr6. (x_7_brief_tr6c.md:1-2, :12, :24). [nao verificado]
- **Item (3) — pendente do recorte.** O mutante com ajudante adicional não declarado deverá ficar vermelho. (x_1_aval.txt:3, app/ponto/tests/test_contract_juiz_batida.py:355).

**Correção de redação:** o 14º ajudante está demonstrado em x_3 e x_5. O x_4 contém o censo anterior. No RELIDO, convém citar também o aval específico TR6-SELO-DO-CENSO-2112-2036. (x_7_brief_tr6c.md:5, :9, x_1_aval.txt:1).

**RITMO — verde.** O corte literal de Ronald autoriza a mudança pontual da ordem de SUITE-ANTES-DO-OPUS. Abrir o opus em paralelo à volta e largar a inteira após o verificador verde está expressamente autorizado. (x_1_aval.txt:5, CLAUDE.md:209-211, .claude/skills/cura-e-selos/SKILL.md:50-51).

O pouso exige inteira verde e aprovação final da árvore correspondente, inclusive para a liberação do B3. (CLAUDE.md:171-173, .claude/skills/paradas-e-avais/SKILL.md:29-30).

**Pendências:** diff do tr6c, mutante, hashes do motor e calculador, nova volta, verificador, inteira e opus final [nao verificado].

## 21/12 20:34 · sessao 4a3d84cc49c2 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: verde | proximo: Code rodar a suite e opus verificar | onde: app/ponto/tests/test_contract_juiz_batida.py:360

- Censo atualizado de 13 para 14, com comentário de releitura, data de 21/12 e igualdade exata preservada (`app/ponto/tests/test_contract_juiz_batida.py:355–361`).
- Helper privado que soma os carimbos dos pares recebidos, sem autoridade nova (`app/ponto/motor_calculo_v2.py:2034–2036`).
- RED isolado: `13 != 14`. Após o ajuste, 14 encontrados. Mutante removendo o helper somente na AST em memória falhou com `14 != 13` (`app/ponto/tests/test_contract_juiz_batida.py:360`).

Diff restrito ao arquivo solicitado. Suite inteira e certificação pelo Code e opus [nao verificado]. [nao verificado]

## 21/12 20:33 · sessao 3f77dcb47c0e · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: verde | proximo: complemento tr6c somente no teste, volta e verificador | onde: app/ponto/tests/test_contract_juiz_batida.py:355
COMPLEMENTO-TR6C: cabe

## Parte A — Aval confere

- **Indenização zero até quatro horas.** O corte INTERVALO-TURNO-CURTO cita expressamente a pausa sem horário. A extensão à pausa com horário e flag True é coerente com a L-031, que indeniza somente o suprimido, e com o piso legal zero até 240 minutos. (app/docs/CORTES.md:759, app/docs/LEIS.md:79, app/escala/models.py:16).
- **Desconto somente do pedaço alcançado.** É precisamente a opção (A) do DOIS-DAS-OITO, item 2. A L-032 estabelece a regra geral e o corte determina seu alcance. (app/docs/PROMPTS.md:3990, app/docs/LEIS.md:82).
- **Impacto confere com a pergunta.** 2 colaboradores, 6 dias, 360 minutos na primeira questão. 18 colaboradores, 23 dias na segunda. (app/docs/RELATO.md:3). Medição independente em produção [nao verificado].
- **B3.** A linha DESENHO e a marca RESPONDIDA estão registradas conforme a PARADA 4. A autorização exige o novo opus final aprovado. (app/docs/RELATO.md:1, app/docs/RELATO.md:3, .claude/skills/paradas-e-avais/SKILL.md:29).

Ajuste de redação: explicitar que a inteira verde precede o opus final, sobre a árvore que será aprovada. (.claude/skills/cura-e-selos/SKILL.md:50).

## Parte B — Escopo do complemento

**Argumento contrário:** o aval 1920 determina a opção (b) se a tr6 reprovar. O teto de apetite e a literalidade do corte impedem outra volta de cura. (app/docs/PROMPTS.md:4194, app/docs/CORTES.md:927, CLAUDE.md:31).

**Argumento decisivo:** o precedente tr5b ocorreu sob o mesmo apetite de uma volta. O controle vermelho por uma assertiva de teste foi corrigido exclusivamente no teste, seguido de volta e verificador verdes. A reprovação material veio posteriormente, na classificação da pontualidade. (app/docs/RELATO.md:11172, :11173, :11174, :11188, :11189, :11195).

O caso atual tem fundamento ainda mais direto:

- O próprio censo manda reler a lista quando sua contagem mudar. As revisões de 10 para 11, 11 para 12 e 12 para 13 documentam essa operação. (app/ponto/tests/test_contract_juiz_batida.py:343-356).
- O novo auxiliar privado soma a duração já carimbada nos períodos. Responde uma **PARTE** do dia, compartilhada pelo teto da pontualidade e pelo limite de HE. (x_6, app/ponto/motor_calculo_v2.py:2034, :1350, :2060).
- A autoridade declarada do PAR continua sendo `MotorBase.calcular_periodo`. As guardas das portas públicas e da ausência de `calcular_dia` devem permanecer integrais. (app/core/juizes.py:1221, app/ponto/tests/test_contract_juiz_batida.py:332-375).

**DECIDIDO PELA LEI:** cabe o tr6c exclusivamente para atualizar o censo de 13 para 14, incluindo a mensagem da assertiva e o comentário da releitura, seguindo o precedente tr5b e o rito da volta intermediária. (CLAUDE.md:149, app/ponto/tests/test_contract_juiz_batida.py:351-356).

Seguem volta e verificador. A opção (b) permanece obrigatória caso a tr6 reprove materialmente. (app/docs/PROMPTS.md:4194).

A aprovação da tr6c, os resultados posteriores e o inteiro teor da árvore 460820fc9 estão [nao verificado].

## 21/12 20:26 · sessao 54b20e131cff · SELOS-LENTOS-CENSO-300 · verificador · origem=Code

RESUMO: verde | proximo: colher recibo e abrir construtor_borda1 no Codex | onde: app/docs/RELATO.md:11215

**Divergências de lei: 0.**

1. **Abertura do tempo 3 — confere.** O corte Ronald pode alterar a ordem. O PRODUTO abre no pouso do cb1 ou na segunda queda com VM exclusiva, estacionando somente a obra reprovada. `CLAUDE.md:188-211`, `app/docs/PROMPTS.md:4199`.

2. **Duas pistas — confere.** Uma vaga para cada pista, com empréstimo conforme o ESPINHA-E-FABRICA. O dial vigente tem duas vagas. Preserva-se a ordem completa do item (3) do V2, inclusive VINCULO depois da PIRAMIDE. `bin/codex_vagas.conf:1`, `app/docs/RELATO.md:1392`, anexo x_5.

3. **REGRA DO TETO — confere.** Exclusividade da VM até o rc, suites nas pistas externas, precedência da FABRICA e pousos próprios. `app/docs/CORTES.md:875`, `app/docs/CORTES.md:926`, `app/docs/LEIS.md:133`.

4. **Selo da borda — confere.** São 18 casos, 18 controles e 46 mutantes, totalizando 82 execuções. O teto é 300 s. `bin/tests/test_hook_stop_borda.sh:609-734`, `bin/suite_impacto_host.sh:19-35`.

   A soma nominal das esperas é 20 + 20 + 60 + 60 + 4 = **164 s**. A execução simultânea em ambientes independentes preserva as esperas individuais exigidas pelas provas. `bin/tests/test_hook_stop_borda.sh:275`, `:234`, `:681-685`, `:578-601`, anexo x_8.

5. **Quem constrói — Codex.** A obra é posterior ao corte de 12/12. O selo nomeia `hook_stop_fila1.py` e `disjuntor.py`, ambos entregues ao Codex pela CLAUSULA PETREA. O pouso exige mão única, opus final completo e APROVA-DIFF. `app/docs/CORTES.md:767`, `CLAUDE.md:293-305`, `bin/codex_pergunta.sh:338-358`, `bin/tests/test_hook_stop_borda.sh:639-665`.

**Precisões de redação**

- O método nv1 deixa intactos os 164 s de espera deliberada. Sua eventual economia de montagem e compilação está [nao verificado].
- A soma nominal das esperas individuais deve continuar em 164 s após a construção. O ganho de tempo corrido será apurado no tempo 2. `bin/tests/test_hook_stop_borda.sh:234`, `:275`, `:681-685`, `app/docs/RELATO.md:11215`.
- O marcador contempla a abertura antecipada. As sete esperas do PRODUTO devem contemplar também a segunda queda do cb1 com VM vazia. `app/docs/BACKLOG.md:9-10`, `app/docs/RELATO.md:12-19`.

**[nao verificado]** O fim efetivo da bateria da REV1 às 20:09 consta do aval, sem recibo de execução fornecido. A duração após a paralelização e o cumprimento da meta de 200 s aguardam a medida do tempo 2.

**AVAL VERDE.** Segue pelo construtor Codex encadeado ao recibo verde, conforme `app/docs/RELATO.md:11215`. Nenhum arquivo alterado.

## 21/12 20:07 · sessao 2d26a073aa80 · SELOS-LENTOS-CENSO-300 · leitura · origem=Code

RESUMO: achado de montagem repetida, economia temporal [nao verificado] | proximo: b3_solta ?% nao | onde: bin/tests/test_b3_solta_sozinho.sh:263-289

**Decisão:** ainda não há prova de economia superior a um terço. O anexo x_4 comprova quedas no teto de 300 s. O custo individual das operações permanece [nao verificado]. (`logs/EC141-JORNADA-42H-1012-1110/volta_cad7/volta.log:6`, `bin/suite_impacto_host.sh:19`)

## 1. Inventário

| Parte | Casos | Controles | Mutantes | Autoprovas |
|---|---:|---:|---:|---:|
| 0 | 27 | 27 | 35 | 7 |
| 1 | 27 | 27 | 30 | 11 |
| 2 | 27 | 27 | 36 | 8 |
| **Total** | **81** | **81** | **101** | **26** |

São **289 execuções de funções de caso** no percurso esperado. Os 101 mutantes compreendem 96 de `disjuntor.py` e cinco de `hook_stop_fila1.py`. (`bin/tests/test_b3_solta_sozinho.sh:1853-1887,1926-1935,2269,2279-2674`)

Inventário nominal no código:

- Casos de solta, desenho, independência, árvores, merge, rearme e clear, incluindo `c_achado_solta` e `c_rearma_parcial`. Lista literal completa em `bin/tests/test_b3_solta_sozinho.sh:1562-1570`.
- Sete incrementais: `c_inc_append_lido`, `c_inc_posicao_corrompida`, `c_inc_inode_novo`, `c_inc_handback_dividido`, `c_inc_agente_novo`, `c_inc_meta_muda`, `c_inc_le_so_o_novo`. (`bin/tests/test_b3_solta_sozinho.sh:1847-1848`)
- Mutantes declarados individualmente por `_mutante`, com nome, arquivo, substituição, caso e passo de morte. Inventário integral em `bin/tests/test_b3_solta_sozinho.sh:2279-2491,2504-2506`.
- Autoprovas C4, C5, C6 e C7, incluindo reversões do comparador. (`bin/tests/test_b3_solta_sozinho.sh:2515-2674`)

## 2. Onde vai o tempo

**Espera fixa nominal de 9 s, somada entre as partes.**

| Espera deliberada | Multiplicação |
|---|---:|
| `c_git_oserror_nao_perde_outra`, trava do estado | 3 × 1 s |
| `c_estado_ilegivel_recusa`, trava do estado | 2 × 1 s |
| `c_rearma_parcial`, trava do RELATO | 2 × 2 s |

(`bin/tests/test_b3_solta_sozinho.sh:743,790,980,2359,2362,2443-2444`, `bin/disjuntor.py:379-386`, `app/core/esteira_vigia.py:850-863`)

As partes concorrem. O pai sonda seu término a cada 0,05 s. O Git tem prazo de 10 s por consulta, cujo esgotamento normal está [nao verificado]. (`bin/tests/test_b3_solta_sozinho.sh:114-119,228-231`, `bin/disjuntor.py:1495-1516`)

**Processos por operação, contagem estática:**

| Operação | Python | Git | Cópia de árvore |
|---|---:|---:|---:|
| `_arv` | 0 | 0 | 1 |
| `_parada` / `_armada` | 2 | 0 | 0 |
| `_merge` com MH | 1 | 2, mais 3 se HEAD ausente | 0 |
| `_solta` | 2 | 2, mais 3 se HEAD ausente | 0 |
| `_tree_docs` | 0 | 5 | 0 |
| Controle, além do caso | 0 | 0 | 1 por hardlinks |
| Mutante, além do caso | 2 | 0 | 1 por hardlinks |

(`bin/tests/test_b3_solta_sozinho.sh:261-292,335-369,2220-2244`)

Contagem nominal agregada dos comandos disparados pelo selo, seguindo os passos previstos:

| Parcela | Python | Git | `_arv` |
|---|---:|---:|---:|
| 81 casos completos | ≈690 | 433 | 117 |
| 81 controles | ≈690 | 433 | 117 |
| 101 mutantes até a morte esperada | ≈601 | ≈376 | ≈124 |
| 26 autoprovas | ≈92 | ≈70 | 22 |

(`bin/tests/test_b3_solta_sozinho.sh:372-1846,2279-2674`)

Além disso, o executor dispara 127 Python para substituições, 127 para comparações e 208 `cp -rl`. A quantidade efetiva de Git dentro das portas julgadas permanece [nao verificado]. (`bin/tests/test_b3_solta_sozinho.sh:2220-2244`, `bin/disjuntor.py:1516`)

## 3. Reuso pelo método nv1

| Sítio | Reuso candidato | Economia por contagem |
|---|---|---:|
| `:261-285` | Obter TA–TD durante a construção do próprio esqueleto | 27 Git nas três partes |
| `:287-292` | Molde conjunto de árvore e projeto, com cópias privadas | 2 comandos externos por `_arv` |
| `:1576-1585` | Pré-montar os blocos determinísticos de 3, 30, 40 e 60 registros | 49 lançamentos Python nominais |
| `:2086-2145` | Comparador persistente por parte, com rastros frescos | Até 124 lançamentos Python, estimado |

Arquivo de todos os sítios: `bin/tests/test_b3_solta_sozinho.sh`.

Já existem molde de código com hardlinks, cache de compilação por conteúdo, montagem dos handbacks em Bash e controle único por caso. (`bin/tests/test_b3_solta_sozinho.sh:304-328,1888-1934,2195-2269`)

## 4. Fração recuperável

- **Contagem:** aproximadamente 760 comandos de montagem, 27 Git e 49 Python recuperáveis mediante os três primeiros candidatos.
- **Estimativa por quantidade de processos:** cerca de 15% das invocações contabilizadas, chegando a aproximadamente 18% com o comparador persistente. (`bin/tests/test_b3_solta_sozinho.sh:263-289,1576-1585,2086-2145,2220-2244`)

Essas proporções medem invocações. O custo temporal de cada parcela e a parte crítica das três execuções concorrentes estão [nao verificado].

**Passa de um terço do tempo integral? [nao verificado].**

## 5. O que preservar

- Estado, refs, permissões, inodes e arquivos independentes de cada cenário. (`bin/tests/test_b3_solta_sozinho.sh:569-576,686-701,1669-1711`)
- Intercalações durante o Git, identidade da chamada, publicação do estado e rastros completos. (`bin/tests/test_b3_solta_sozinho.sh:1077-1139,1247-1291,1952-2074`)
- A segunda chamada de `commit-tree`, cuja quebra é testemunha explícita da autoprova C4. (`bin/tests/test_b3_solta_sozinho.sh:2515-2518`)
- Prazos deliberados, timestamps vivos, anexação e leitura incremental. (`bin/tests/test_b3_solta_sozinho.sh:777-798,1588-1606,1739-1846`)

## 6. Encaminhamento

**Não encaminhar ao construtor pelo corte de 1/3 nesta rodada.** A contagem identifica montagem eliminável, mas a economia no relógio permanece [nao verificado].

Leitura somente. Selo não executado. Nenhum arquivo criado, editado ou apagado.

## 21/12 20:04 · sessao 16aa62dd07e2 · SELOS-LENTOS-CENSO-300 · leitura · origem=Code

RESUMO: 164 s nominais de espera obrigatória | proximo: borda [nao verificado]% nao | onde: bin/tests/test_hook_stop_borda.sh:622

## 1. Inventário

**18 casos, 18 controles e 46 mutantes. Total de 82 execuções de casos.** A lista `CASOS`, o laço dos controles e as chamadas `_mutante` geram a bateria. (bin/tests/test_hook_stop_borda.sh:609–734)

| Caso (prefixo `casos_`) | Mutantes | Onde |
|---|---|---|
| borda | aviso-repetido-no-mesmo-estado, sumiu-nao-zera, fila-sempre-avisa, fila-sem-linha-crua, fila-pela-linha-inteira | bin/tests/test_hook_stop_borda.sh:639–644 |
| chaves | estado-antes-da-trilha, trava-presa-na-queda, chave-sem-obra, estado-nao-lido, chave-repetida-keyerror | bin/tests/test_hook_stop_borda.sh:673,681,689,690,722 |
| superado | estado-pela-palavra-solta, estado-so-com-negrito, estado-sem-superada, estado-prefixo-de-palavra, estado-sublinhado-fecha, andaveis-com-veredito-proprio | bin/tests/test_hook_stop_borda.sh:645–650,691 |
| leitura | fila-rele-o-backlog, parei-rele-o-backlog | bin/tests/test_hook_stop_borda.sh:652,655 |
| b3 | b3-sem-n, b3-pelo-maximo, b3-trilha-sem-cauda | bin/tests/test_hook_stop_borda.sh:660–665 |
| trava | borda-sem-trava, borda-sem-prazo, prazo-cala | bin/tests/test_hook_stop_borda.sh:666–672 |
| limpeza | limpeza-no-finally | bin/tests/test_hook_stop_borda.sh:686 |
| prova | borda-desvincula, borda-prova-espera | bin/tests/test_hook_stop_borda.sh:679,687 |
| porta | borda-antes-da-prova | bin/tests/test_hook_stop_borda.sh:675 |
| handoff | handoff-imprime-topo-parado | bin/tests/test_hook_stop_borda.sh:688 |
| handoff_leitura | handoff-lista-rele, handoff-proximo-rele | bin/tests/test_hook_stop_borda.sh:656–659 |
| ilegivel | ilegivel-cai-aberto, leitor-estrito, leitura-antes-do-b4, leitura-antes-do-orcamento, orc-libera-vira-bloqueio | bin/tests/test_hook_stop_borda.sh:696–705,732 |
| trilha | trilha-sempre-confirma, diz-confirma-sem-trilha | bin/tests/test_hook_stop_borda.sh:707–712 |
| foto | borda-grava-nao-dito, foto-fora-da-trava | bin/tests/test_hook_stop_borda.sh:713–714 |
| foto_unica | foto-backlog-com-exists, foto-um-valor-so | bin/tests/test_hook_stop_borda.sh:718–721 |
| zera_foto | libera-zerando-sem-foto | bin/tests/test_hook_stop_borda.sh:723 |
| coleta | coleta-antes-da-trava, coleta-fora-do-ramo-sem-trava | bin/tests/test_hook_stop_borda.sh:724–731 |
| backlog_estado | backlog-estado-pela-palavra | bin/tests/test_hook_stop_borda.sh:651 |

## 2. Onde vai o tempo

**Espera fixa nominal, seguindo os caminhos previstos até completar o selo.**

| Parcela | Conta | Onde |
|---|---:|---|
| Trava ocupada, caso, controle e dois mutantes com prazo | 4 × 5 = 20 s | bin/tests/test_hook_stop_borda.sh:275,666–672; bin/hook_stop_fila1.py:1081 |
| Mutante borda-sem-prazo | 20 s | bin/tests/test_hook_stop_borda.sh:275,670 |
| Dois mutantes do FIFO | 2 × 30 = 60 s | bin/tests/test_hook_stop_borda.sh:234,656–659 |
| Mutante trava-presa-na-queda. Primeira transição prende, outras 12 esperam | 12 × 5 = 60 s | bin/tests/test_hook_stop_borda.sh:94–120,681–685; bin/hook_stop_fila1.py:1081–1095 |
| Coleta com prazo de 1 s, caso, controle e dois mutantes | 4 × 1 = 4 s | bin/tests/test_hook_stop_borda.sh:578,601,724–731 |
| **Total** | **164 s** | Soma acima |

Os demais `timeout` limitam execuções. Sua duração efetiva é [nao verificado].

**Processos por execução de cada caso.** P = Python do roteiro e do painel. Q = Python adicional do checador de RELATO chamado pelo Stop. G = Git explícito da montagem e do painel. C = `cp` de conjunto de arquivos. Contagem nominal antes de eventuais saídas antecipadas.

| Caso | Execuções | P | Q | G | C | Onde |
|---|---:|---:|---:|---:|---:|---|
| borda | 7 | 66 | 66 | 0 | 0 | bin/tests/test_hook_stop_borda.sh:49–76 |
| chaves | 7 | 3 | 0 | 0 | 0 | bin/tests/test_hook_stop_borda.sh:79–125 |
| superado | 8 | 1 | 0 | 0 | 0 | bin/tests/test_hook_stop_borda.sh:128 |
| leitura | 4 | 2 | 2 | 0 | 0 | bin/tests/test_hook_stop_borda.sh:189–219 |
| b3 | 5 | 3 | 3 | 0 | 0 | bin/tests/test_hook_stop_borda.sh:249–262 |
| trava | 5 | 2 | 2 | 0 | 0 | bin/tests/test_hook_stop_borda.sh:275,281 |
| limpeza | 3 | 1 | 1 | 0 | 0 | bin/tests/test_hook_stop_borda.sh:292 |
| prova | 4 | 2 | 1 | 0 | 0 | bin/tests/test_hook_stop_borda.sh:304,325 |
| porta | 3 | 1 | 1 | 0 | 0 | bin/tests/test_hook_stop_borda.sh:344 |
| handoff | 3 | 4 | 0 | 7 | 1 | bin/tests/test_hook_stop_borda.sh:353–361 |
| handoff_leitura | 4 | 4 | 0 | 7 | 1 | bin/tests/test_hook_stop_borda.sh:226–234 |
| ilegivel | 7 | 3 | 3 | 0 | 0 | bin/tests/test_hook_stop_borda.sh:372–419 |
| trilha | 4 | 3 | 3 | 0 | 0 | bin/tests/test_hook_stop_borda.sh:427–432 |
| foto | 4 | 1 | 0 | 0 | 0 | bin/tests/test_hook_stop_borda.sh:438 |
| foto_unica | 4 | 1 | 0 | 0 | 0 | bin/tests/test_hook_stop_borda.sh:479 |
| zera_foto | 3 | 2 | 2 | 0 | 0 | bin/tests/test_hook_stop_borda.sh:527–566 |
| coleta | 4 | 2 | 2 | 0 | 0 | bin/tests/test_hook_stop_borda.sh:595,601 |
| backlog_estado | 3 | 4 | 0 | 0 | 1 | bin/tests/test_hook_stop_borda.sh:170–181 |
| **Total nominal** | **82** | **633** | **552** | **49** | **10** | Soma ponderada |

- Cada mutante acrescenta **1 Python de mutação e 2 cp**. Cada controle acrescenta 2 cp. Total nominal de 1.231 Python e 138 cp, incluindo as montagens internas. (bin/tests/test_hook_stop_borda.sh:623–638; bin/hook_stop_fila1.py:1830–1856)
- O painel executa quatro Python e seis Git por geração prevista, além do `git init`. (bin/handoff_sessao.sh:36–48,235,294,305,329)
- Cada abertura bem-sucedida da trilha acrescenta um Git `rev-parse HEAD`. Somente `borda` prevê 462 decisões de Stop. O total dinâmico de Git, incluindo ramos condicionais, é [nao verificado]. (bin/hook_stop_fila1.py:40–57,1819–1823; bin/tests/test_hook_stop_borda.sh:52–76)

## 3. Reaproveitamento possível

- **Molde imutável de bin/**. Os 64 controles e mutantes copiam os mesmos 77 arquivos Python, o handoff e a base do checador. Montar uma vez e clonar por links, publicando a mutação por `os.replace`. O B3 já implementa esse mecanismo. (bin/tests/test_hook_stop_borda.sh:623–635; bin/tests/test_b3_solta_sozinho.sh:2195–2207,2220–2229)
- **Compilação por conteúdo.** O B3 já tem cache por SHA-256 e bytecode de imports com `checked-hash`. A borda oferece 494 invocações diretas do script do hook, com 15 conteúdos distintos previstos. A equivalência do lançador adaptado a `-B` é [nao verificado]. (bin/tests/test_b3_solta_sozinho.sh:1889–1921,2203–2204; bin/tests/test_hook_stop_borda.sh:49,275,281,292,325,344,639–712)
- **Git vazio do painel.** Sete inicializações podem partir de um molde único, com uma cópia independente da `.git` para cada execução. (bin/tests/test_hook_stop_borda.sh:228,360)

O método nv1 permite reaproveitar montagem identificada pelo conteúdo, conservando cada operação julgada. (anexos x_1 e x_3, bin/tests/test_codex_n_vagas.sh:185–195)

## 4. Economia e decisão

| Parcela | Redução de trabalho prevista por contagem | Economia temporal |
|---|---:|---|
| Montagem externa de bin/ | 64 cópias de conteúdo → 1 molde | [nao verificado] |
| Processos `cp` externos | 128 → 66, incluindo clones | [nao verificado] |
| Compilação direta do hook | Até 479 compilações evitáveis | [nao verificado] |
| Inicialização Git | 7 → 1, acrescida da clonagem | [nao verificado] |
| Esperas deliberadas | 164 s preservados | 0 s |

Fontes das parcelas: bin/tests/test_hook_stop_borda.sh:49,228,275,281,292,325,344,360,578,623–638,681; bin/tests/test_b3_solta_sozinho.sh:1889–1921.

No referencial de 300 s, restam 136 s além das esperas nominais. Para retirar mais de um terço seriam necessários mais de 100 s de economia, equivalentes a 73,5% desses 136 s. O limite teórico nesse referencial é 45,3%. (bin/suite_impacto_host.sh:19 e conta da seção 2)

O dado raspado comprova o corte em 300 s, rc 124. Duração integral e custo de cada montagem são [nao verificado]. (logs/PIRAMIDE-DOS-JUIZES/volta_jp4/volta.log.infra1:2, anexo x_4)

## 5. Estado que precisa ser independente

- BACKLOG, RELATO, TSV e trilha entre execuções de casos. (bin/tests/test_hook_stop_borda.sh:54–75,425–432)
- Travas, morte de processos, FIFO e prazos. (bin/tests/test_hook_stop_borda.sh:107–120,229–236,275,601)
- Permissões, hardlinks e alterações da foto. (bin/tests/test_hook_stop_borda.sh:288–334,436–566)
- Veredito do checador de RELATO e decisões do Stop a cada chamada. (bin/hook_stop_fila1.py:1830–1856)

## 6. Encaminhamento

**Não há prova de economia superior a um terço.** O brief de construção fica condicionado à medição integral das parcelas identificadas em `bin/tests/test_hook_stop_borda.sh:49,623–635`. Ganho temporal [nao verificado].

## 21/12 20:02 · sessao 496bff2d4652 · - · - · origem=Ronald (tmux)

**Reuso aplicável, economia temporal [nao verificado].**

- `_arv`: reunir árvore e fixture de projeto num molde, copiando ambos com um `cp -r`. Elimina dois processos externos por chamada, preservando cópias privadas. (`bin/tests/test_b3_solta_sozinho.sh:280-292`)
- `_G`: eliminar a montagem duplicada dos quatro trees e obter os OIDs durante a construção de `_ESQ`. Economia de nove Git por parte. (`bin/tests/test_b3_solta_sozinho.sh:261-285`)
- `_pad`: montar os quatro blocos determinísticos de 3, 30, 40 e 60 registros em variáveis e acrescentá-los com `printf`. Economia nominal de 49 Python entre casos, controles e mutantes incrementais. Preservar os 682 bytes por registro e anexar ao inode corrente. (`bin/tests/test_b3_solta_sozinho.sh:1576-1585`, `:1611`, `:1658-1745`, `:2427-2432`)
- Já existem cache de compilação por conteúdo, molde de código com hardlinks, geração de transcripts em Bash e controle único por caso. (`bin/tests/test_b3_solta_sozinho.sh:304-328`, `:1888-1934`, `:2195-2269`)
- Preservar chamadas de `commit-tree` do `_merge`, cuja segunda chamada é alvo explícito da prova de preparo. (`bin/tests/test_b3_solta_sozinho.sh:2494-2518`)
- Preservar processos das portas, rastros, arquivos de estado, relógio dos handbacks e identidade/fronteiras dos transcripts. (`bin/tests/test_b3_solta_sozinho.sh:1588-1606`, `:1669-1711`, `:1952-2074`)

A fração do tempo total eliminada permanece **[nao verificado]**.

## 21/12 20:01 · sessao eb5d330fb9c1 · - · - · origem=Ronald (tmux)

**Inventário confirmado:** 81 casos, 81 controles, 101 mutantes distintos (96 de `disjuntor.py`, 5 de `hook_stop_fila1.py`) e 26 autoprovas. São 289 execuções de funções de caso no percurso esperado. (`bin/tests/test_b3_solta_sozinho.sh:44,1562-1570,1847-1848,1926-1935,2269,2279-2506,2515-2674`)

| Parte | Casos | Controles | Mutantes | Autos |
|---|---:|---:|---:|---:|
| 0 | 27 | 27 | 35 | 7 |
| 1 | 27 | 27 | 30 | 11 |
| 2 | 27 | 27 | 36 | 8 |

Contagem pela associação explícita das partes aos casos e pelas chamadas dos mutantes e autoprovas. (`bin/tests/test_b3_solta_sozinho.sh:1853-1887,2279-2674`)

**Custo adicional do executor:**

- 208 cópias de árvore por hardlinks, 81 cópias de rastro do controle. (`bin/tests/test_b3_solta_sozinho.sh:2220,2238`)
- 127 Python para aplicar mutações e 127 para comparar rastros. (`bin/tests/test_b3_solta_sozinho.sh:2222-2230,2244`)
- Três moldes com três comandos de cópia e um de compilação cada. (`bin/tests/test_b3_solta_sozinho.sh:2195-2204`)
- Sete Python adicionais nas provas de normalização. (`bin/tests/test_b3_solta_sozinho.sh:2152,2178-2192`)

Os sete casos incrementais totalizam 242 chamadas Python feitas pelo selo e 38 cópias `_arv`, considerando casos, controles e seus três mutantes até o passo esperado. (`bin/tests/test_b3_solta_sozinho.sh:1576-1846,2425-2432`)

O comentário sobre 0,3 s de montagem e os pesos 271/272/271 registra uma estimativa anterior. A duração da cópia atual e a economia temporal superior a um terço permanecem [nao verificado]. (`bin/tests/test_b3_solta_sozinho.sh:1851-1852`)

## 21/12 20:01 · sessao 38deb0302767 · - · - · origem=Ronald (tmux)

**Tempo fixo nominal: 9 s somados nas três partes**, com mutantes morrendo nos passos nomeados previstos.

| Caso | Execuções que esgotam prazo | Espera |
|---|---:|---:|
| `c_git_oserror_nao_perde_outra` | Caso, controle, `retorno-descartado` | 3 × 1 s |
| `c_estado_ilegivel_recusa` | Caso e controle | 2 × 1 s |
| `c_rearma_parcial` | Caso e controle | 2 × 2 s |

Referências: `bin/tests/test_b3_solta_sozinho.sh:743,790,980,2359,2362,2443,2444`; `bin/disjuntor.py:379-386`; `app/core/esteira_vigia.py:850-863`.

Esses 9 s distribuem-se em 3, 2 e 4 s nas partes concorrentes (`bin/tests/test_b3_solta_sozinho.sh:1854,1861,1868`). O impacto no relógio integral é [nao verificado].

O pai dorme 0,05 s por sondagem, conforme o término dos filhos (`bin/tests/test_b3_solta_sozinho.sh:114-119`). Git tem teto de 10 s por consulta (`bin/disjuntor.py:1495,1516`), sem evidência de esgotamento real. A sonda git124 devolve 124 imediatamente (`bin/tests/test_b3_solta_sozinho.sh:2621`).

Preservar integralmente as esperas deliberadas, o DIFF com trava ocupada, os mtimes retroativos e a quebra da segunda chamada de `commit-tree`, testemunhada pelo executor (`bin/tests/test_b3_solta_sozinho.sh:818,825,832,2515-2518`). Percentual temporal recuperável [nao verificado].

## 21/12 19:47 · sessao 7b759f975bf6 · - · - · origem=Ronald (tmux)

**B3: 81 casos, 81 controles, 101 mutantes e 26 autoprovas**, em três partes paralelas. Inventários conferidos em `bin/tests/test_b3_solta_sozinho.sh:43`, `:1562–1570`, `:1847–1874`, `:2279–2674`. Os vetores por caso, por prefixo de mutante e o contrato nominal de cada mutante foram enviados ao agente principal.

A montagem já reutiliza o esqueleto Git, gera handbacks em Bash, compartilha arquivos imutáveis por hardlink, usa cache de compilação pelo conteúdo e reutiliza o controle instrumentado por caso. (`:280–327`, `:1888–1935`, `:2195–2276`)

A eliminação do repositório redundante `_G` economizaria nove chamadas Git por parte, 27 ao todo. (`:262–284`). Sob a premissa de custo uniforme por chamada Git, Python e cópia, representa aproximadamente **0,65–0,74%** das chamadas nominais consideradas, antes dos demais custos. A fração de tempo real permanece [nao verificado]. **Não passa de um terço pela estimativa.**

As esperas deliberadas somam nominalmente nove segundos de trabalho, repartidos em 3, 2 e 4 segundos pelas três partes. (`:743–749`, `:777–795`, `:975–982`, `bin/disjuntor.py:378–386`, `app/core/esteira_vigia.py:850–861`). O timeout Git de dez segundos é um limite por operação. (`bin/disjuntor.py:1495–1516`). O tempo total de execução na VM [nao verificado].

Nenhum arquivo foi criado, editado ou apagado.

## 21/12 19:44 · sessao 19b6e55e889a · - · - · origem=Ronald (tmux)

**Método nv1 — nenhum dos dois selos demonstrou redução superior a 1/3.** A fração integral em produção permanece [nao verificado].

- **Borda:** 462 Stops completos, cada qual preservando processo próprio, checagem do RELATO e transição sob trava. Cache de compilação por conteúdo e molde imutável podem reduzir trabalho repetido. Os 164 s nominais de espera permanecem. (`bin/tests/test_hook_stop_borda.sh:49–77,623–644,666–685,724–731`; `bin/hook_stop_fila1.py:1081–1095,1827–1857`)
- **B3:** já reutiliza esqueleto Git, código compilado por SHA256, molde por hardlinks, controle por caso e shims implementados com builtins. A eliminação de `_G` redundante economizaria 27 chamadas Git nas três partes. O cache da árvore vazia depende da identidade e existência do objeto no repositório, incluindo o cenário SHA256. (`bin/tests/test_b3_solta_sozinho.sh:262–291,346–363,569–570,1888–1935,2048–2069,2195–2277`)
- As consultas Git das provas, publicações, decisões intercaladas e rastros de falha precisam conservar suas execuções. (`bin/disjuntor.py:1495–1518,2045–2050,2115–2125,2510–2559`; `bin/tests/test_b3_solta_sozinho.sh:2215–2267,2514–2518`)

Os cálculos detalhados e premissas relativas de custo foram encaminhados ao agente principal.

## 21/12 19:43 · sessao c2feb26ea5c3 · - · - · origem=Ronald (tmux)

**Borda — 18 casos, 46 mutantes, 18 controles, 82 execuções de casos.** `bin/tests/test_hook_stop_borda.sh:609–734`.

- Tempo fixo nominal de **164 s**. FIFO dos dois mutantes, 60 s. Trava, 40 s. Descritor vazado, 60 s. Coleta sob trava, 4 s. `bin/tests/test_hook_stop_borda.sh:79–125,222–242,270–284,569–608`; `bin/hook_stop_fila1.py:1081–1094,1133–1176`.
- O caso `casos_borda` sozinho executa 462 Stops nas sete rodadas, com 462 processos Python adicionais do checador de RELATO. `bin/tests/test_hook_stop_borda.sh:49–77,638–644`; `bin/hook_stop_fila1.py:1827–1857`.
- Molde de código reutilizável reduziria nominalmente 206 chamadas externas de preparação. Um interpretador de patch persistente poderia reduzir outras 45. `bin/tests/test_hook_stop_borda.sh:623–638`.
- Premissa de custo uniforme por processo, computando a parcela variável, rende limites estimados de **7,42%** e **9,04%**, respectivamente. O tempo fixo reduz essas frações. O custo relativo da cópia de árvore e a fração real são [nao verificado].
- **Não construir pela régua de um terço.** A evidência fornecida não demonstra economia superior ao limiar. As tabelas completas e critérios individuais dos 46 mutantes foram encaminhados ao agente principal.

## 21/12 19:42 · sessao db5c8e921f86 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: verde | proximo: Code executar suite e mutantes, opus verificar | onde: app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:597

**Cura entregue nos quatro arquivos solicitados.**

- Duração transportada em um único período para o teto do motor (`app/ponto/calculador/regras.py:288`).
- Releitura alimentada pelos mesmos períodos que fornecem o trabalhado (`app/ponto/calculador/periodo.py:829`).
- Selo AST ampliado para seguir helpers (`app/ponto/tests/test_fronteira_pontualidade_completa.py:55`).

**RED e verde observados na execução isolada**, em minutos (`app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:619`).

| Caso | Base | Cura |
|---|---:|---:|
| R1, ambas as portas | 30 | 0 |
| Turno partido, ambas as portas | 90 | 30 |

**Mutantes exercitados em memória**

- Retirar o repasse em `regras.py:980` ou `periodo.py:476`.
- Retirar a soma em `periodo.py:829`.
- Repetir a duração em todos os períodos em `regras.py:288`.
- Restringir o varredor ao corpo do teto em `test_fronteira_pontualidade_completa.py:55`.

Todos produziram falhas de asserção na sondagem isolada.

**Pendência:** matriz R1–R3 com cadastro e lavratura, suíte Django e certificação pelo Code e opus [nao verificado]. O ambiente local exigiu adaptação em memória dos imports Django. [nao verificado]

[Relatório r.md](/tmp/tmp.0Zk20xHdcb/r.md)

## 21/12 19:41 · sessao b12f140030ba · SELOS-LENTOS-CENSO-300 · verificador · origem=Code

RESUMO: verde | proximo: leitura Codex dos dois selos; construtor condicionado ao rc da volta_rev4b e ao corte estimado de 1/3 | onde: app/docs/RELATO.md:11199

## 1. Fatos e números

- **`test_hook_stop_borda.sh`: confere.** Derrubou a volta_jp4 da PIRAMIDE às 09:03, rc 71, teto de 300 s, com a VM carregada. Também atingiu o teto na host_cj4. Ausência de obra dona específica [nao verificado]. `app/docs/RELATO.md:1354,2054`.
- **`test_b3_solta_sozinho.sh`: confere.** B3-SOLTA-INSTAVEL fechada em 20/12 às 01:28, após 142 selos verdes. Nova queda colhida em 21/12 às 02:08, teto de 300 s, carga 7–10 na largada e 12 no fim. `app/docs/BACKLOG.md:1201`, `app/docs/RELATO.md:1246,1592`.
- **Correção de redação dos 375 → 243 s.** Foram duas rodadas individuais, com 57 casos, 88 mutantes e M1/M2 mortos pelo motivo esperado. A redução observada foi de 35,2%, mas a mesma base também deu 257 s, cuja comparação com 243 s representa 5,4%. Ganho confirmado após pouso [nao verificado]. `app/docs/RELATO.md:2391,2590`.
- O método nv1 atacou o custo da sondagem de descritores dos processos git e python3, consumida pelo caso `lease_fds`, mediante leitura agregada. Aplicabilidade aos dois novos selos [nao verificado]. `app/docs/RELATO.md:1871,2448`.

## 2. Comboio e ordem

- **cb1 `1cb984406`: confere.** A cadeia documental registra nv1 em `e90303660`, sua inclusão na in1 e as recomposições até cb1. Integridade dos respectivos blobs [nao verificado]. `app/docs/RELATO.md:1883,2261,2269,861,1269,1276,1383`.
- O FOCO-NO-TXT-2112-1145 e o V2 preservam a precedência do TXT. O novo aval autoriza expressamente antecipar a construção da letra d, condicionada à disponibilidade de uma vaga e à liberação da VM pela REV1. `app/docs/PROMPTS.md:4180,4190-4193`; anexo x_1.
- A volta_rev4b foi relançada às 19:20 sobre `cba5e88bc` e seguia nos selos de host às 19:29. Seu rc posterior [nao verificado]. A REV1 toca `bin/ensaio_reversao_o263_sombra.sh`, justificando a bateria do cb1 após a junção com a main nova. `app/docs/RELATO.md:11194-11199`.
- Ajustar a redação da espera da SELOS-LENTOS para refletir a exceção de construção no tempo 1. Bateria e pouso continuam subordinados ao tempo 2. `app/docs/RELATO.md:19`, `app/docs/PROMPTS.md:4191-4193`; anexo x_1.

## 3. Leis

**CLÁUSULA PÉTREA — Codex construtor, opus confere.** Ambos os selos nomeiam integrantes da JUIZ-FECHADA entregues ao Codex. A SELOS-LENTOS-CENSO-300 foi aberta em 13/12, após o corte 0950. A autorização excepcional CURAS-PELO-OPUS de 18/12 atendia às curas anteriores ao pouso da PÉTREA. O rito vigente exige MÃO ÚNICA, opus final completo e APROVA-DIFF antes do merge. `CLAUDE.md:293-307`, `bin/codex_pergunta.sh:338-359`, `bin/tests/test_hook_stop_borda.sh:35,661`, `bin/tests/test_b3_solta_sozinho.sh:25`, `app/docs/RELATO.md:213`, `app/docs/PROMPTS.md:3983`.

**REGRA DO TETO — confere.** Desde o tempo 2, VM exclusiva da largada ao rc, carga de 1 min inferior a 5, registro da queda e uma repetição exclusiva, seguida de PAREI ! da obra se reincidir. A conferência do V2 já registrou o bloqueio específico do pouso do cb1. `app/docs/PROMPTS.md:4193`, `app/docs/RELATO.md:11190`, anexo x_5.

**PROIBIDO — confere.**

- Aumentar teto ou retirar selo da bateria. `app/docs/CORTES.md:767`.
- Pular ou amostrar mutantes, preservando casos e razões das mortes. `app/docs/BACKLOG.md:1535`, `app/docs/PROMPTS.md:3983`.
- Tocar os dois juízes, antecipar pouso ao cb1, disputar recursos do TXT ou alterar o dial. Anexos x_1 e x_5, `app/docs/PROMPTS.md:4191-4193`.

## 4. Correções e conclusão

O objetivo de até 200 s por selo está correto. No tempo 1, o corte de pelo menos um terço será uma **estimativa da leitura**, cuja confirmação medida pertence ao tempo 2. `app/docs/PROMPTS.md:4193`; anexo x_1.

As omissões do TETO-HOST vencido, da ordem anterior da n9 e do defeito de máscara são justificadas. `app/docs/CORTES.md:742`, `app/docs/PROMPTS.md:3982-3983`, `app/docs/RELATO.md:201`, `app/docs/BACKLOG.md:1204`. A irrelevância integral das demais obras omitidas [nao verificado].

**Divergências de LEI identificadas: zero.** Segue a conferência verde, com as precisões acima. `CLAUDE.md:293-307`, `app/docs/PROMPTS.md:4191-4193`.

Validação independente do hash HEAD e dos logs brutos [nao verificado].

## 21/12 19:34 · sessao 4e78ba234f5e · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: verde | proximo: construtor_tr6b dentro da tr6 | onde: app/docs/PROMPTS.md:4194

**O aval confere e o brief x_a cabe integralmente no seu escopo literal.** Nenhuma divergência de lei ou de corte vigente. (`app/docs/PROMPTS.md:4194`, `app/docs/RELATO.md:11199-11200`).

### 1. Conferência do aval

- **Autorização:** o INTERVALO-FECHA-2112-1652 autorizava a tr5. O corte 1920 autoriza expressamente mais uma volta, restrita ao teto da pontualidade, com o mesmo `!` do motor. Confere com a zona inviolável e a L-117. (`app/docs/PROMPTS.md:4190,4194`, `CLAUDE.md:119,189-198`, `app/docs/LEIS.md:140`).
- **L-093:** confere. A soma diária de atraso e saída antecipada está limitada ao déficit efetivo, preservando previsto zero, `None` e rateio proporcional. (`app/docs/LEIS.md:113`).
- **L-TETO-USA-O-TRABALHADO-REAL:** confere. O teto soma `minutos_trabalhados` e `minutos_fora_janela`, conforme a lei de 01/10. (`app/docs/PROMPTS.md:14`, `app/ponto/motor_calculo_v2.py:1334-1336`).
- **Autoridade do previsto:** `_jornada_do_dia` consulta `_previsto_do_dia`, cuja fonte é `minutos_previstos_do_dia`. A precisão necessária é consumir o previsto líquido **antes da recomposição do suprimido** no limite de HE. O juiz do previsto desconta pausas com horário e expressamente ignora `intervalo_duracao_min`. (`app/ponto/motor_calculo_v2.py:1375-1449,2018-2056`, `app/escala/utils.py:2395-2399,2470-2483`, x_7, hunk `@@ -2047`).
- **ENTRADA-IGUAL-SAIDA-V2-1712-1915:** confere. O alcance da entrada antecipada permanece restrito ao turno que cruza a meia-noite, no 12x36 e Comercial, com pontualidade regida pelo trabalhado real. (`app/docs/CORTES.md:766`).
- **Proibições:** preservar as rubricas aprovadas, inclusive o noturno pela L-036, e respeitar a competência exportada é compatível com os cortes vigentes. (`app/docs/LEIS.md:86`, `app/docs/RELATO.md:11192`, `app/docs/PROMPTS.md:3700`, `CLAUDE.md:189-192`).

### 2. Números e casos pela regra

| Competência | Colabs | Dias | Excesso indevido |
|---|---:|---:|---:|
| 11 | 4 | 11 | 180,7393 min |
| 12 | 3 | 10 | 143,1359 min |

Os arredondamentos de **181 e 143 minutos** conferem. Sonda encerrada às 19:10:25, com 141 dias, zero erros e rc=0. (`x_8_sonda_rc.txt:2`, `app/docs/RELATO.md:11194`).

| Caso do aval | Previsto líquido | Trabalhado real | Teto |
|---|---:|---:|---:|
| Duração, 07:30–19:30 | 660 | 660 | 0 |
| Duração, 07:30–19:00 | 660 | 630 | 30 |
| Fixa, 07:30–19:00 | 660 | 630 | 30 |

Os três casos conferem aritmeticamente pela L-093 e pela L-032. (`app/docs/LEIS.md:82,113`, `app/docs/PROMPTS.md:14`).

Dia aberto e abono parcial têm suas guardas definidas no teto existente. Igualdade dos resultados com a main [nao verificado]. (`app/ponto/motor_calculo_v2.py:1257-1307`).

### 3. Escopo do brief tr6b

**Cabe no aval, sem novo `!`.**

- O calculador empresta o próprio teto do motor. Transportar a duração carimbada atende à LEI-AKITA 2. (`app/ponto/calculador/regras.py:115,160,278-281`, `CLAUDE.md:14-16`).
- A duração em um único portador diário segue o desenho existente do trabalhado real. (`app/ponto/calculador/periodo.py:428-470,811-816`).
- Os RED nos dois caminhos, a prova do turno partido e os mutantes da fronteira atendem à LEI-AKITA 5 e 6. (`app/ponto/tests/test_fronteira_pontualidade_completa.py:68-97`, `CLAUDE.md:22-25`).
- O complemento tr6b está registrado dentro da mesma volta, com motor intocado. (`app/docs/RELATO.md:11199-11200`).

### 4. Correções de referência e limites da evidência

- O PAREI citado como `RELATO:1` está em `app/docs/RELATO.md:4`, também na linha 4 do recorte x_4.
- A sonda concluída está em `app/docs/RELATO.md:11194`.
- No censo do brief, a chamada de `do_dia` está em `app/ponto/calculador/regras.py:959` e a de `pontualidade_no_dia` em `app/ponto/calculador/periodo.py:468`.
- As referências específicas ao escritor do carimbo, ao parâmetro de alimentação e à fixture `_matriz` na candidata tr6 ficam [nao verificado]. O helper compartilhado consta no x_7 e no registro `app/docs/RELATO.md:11199`.

### 5. Encaminhamento

Seguir tr6b, mantendo como condições de pronto a sonda zerada nas duas competências, o DIFF das demais rubricas e a lista ao DP. Em caso de reprovação, opção (b) diretamente, conforme o corte 1920. (`x_1_aval.txt:6-7`, `app/docs/PROMPTS.md:4194`, `x_5_proximo.txt:2`).

Cumprimento futuro dessas condições e hash Git da cópia [nao verificado].

Conferência realizada em leitura somente.

_6265 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
