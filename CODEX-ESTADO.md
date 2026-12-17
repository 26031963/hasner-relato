# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 19:56** · publicado em **17/12/2026 19:55** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 19:56 · sessao dab9b41dd62c · REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE · leitura · origem=Code

RESUMO: achado — o fechamento permite calcular o devido em memória, inclusive em exportadas (app/ponto/services/fechamento.py:650), quantitativos [nao verificado] | proximo: rodar o roteiro na sombra | onde: app/ponto/services/fechamento.py:167

```python
# Uso: bin/sonda_leitura.sh --sombra <roteiro.py>
# Tenant juliani, banco sombra, role de leitura.
# bin/sonda_leitura.sh:136,216,239
#
# OBRA: REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE
# HASH informado: 21d230c64dffc61d92b26975bf6021d61c1352cc
# Identidade Git e execução deste roteiro: [nao verificado]
#
# Cinco registros JSON: competências 10, 11, 12, hoje e lavra efetiva.
# A janela da folha respeita o corte de cada empresa.
# app/ponto/janelas.py:66
#
# A comparação financeira usa objetos destacados em memória.
# app/ponto/services/fechamento.py:627,650,1356
#
# Braço A: vínculo do fim aplicado à janela inteira. [nao verificado]
# Braço B: apuração real por fatia.
# app/ponto/services/esmeril_espelho.py:165
# app/ponto/services/fechamento.py:167
#
# DSR é comparável no mensal. Seu valor no holerite do Domínio
# permanece [nao verificado].
# app/folha/export.py:467
#
# A atribuição diária final do DiaPago fica [nao verificado].
# A chamada que lavra os valores está no ramo de escrita.
# app/ponto/services/fechamento.py:1417

import json
import logging
import sys

from collections import Counter, defaultdict
from contextlib import nullcontext, redirect_stdout, redirect_stderr
from datetime import datetime, time, timedelta
from functools import lru_cache
from io import TextIOBase
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador
from colaboradores.queries import (
    colaboradores_comuns,
    colaboradores_em_operacao,
)
from colaboradores.services.cadastro import codigo_dominio_e_numerico
from core.constants import isento_ponto
from core.observ import engolidos
from core.regua_cct import (
    fonte_da_regua,
    get_motor_cct,
    impressao_da_regua,
)
from escala.alimentacao import (
    celulas_do_ato,
    celulas_do_periodo,
    escalas_do_periodo_por_colab,
    tem_vigencia_declarada,
    vinculo_cobre_a_data,
    vinculo_do_dia,
    vinculo_do_dia_carregado,
)
from folha.export import (
    competencia_entregue,
    eventos_do_fechamento_da_competencia,
    hash_do_txt,
    montar_linhas_export,
    partes_da_linha,
)
from folha.services.vigia_txt import _desmontar
from ponto.calculador.nucleo import exige_memos
from ponto.janelas import janela_atual, janela_fechamento
from ponto.juiz_batida import atas_no_ato
from ponto.motor_calculo_v2 import MotorBase
from ponto.services import esmeril_espelho, fechamento
from ponto.turnos import (
    batidas_apuraveis,
    dias_com_ausencia_inteira_do_periodo,
    papel_por_minuto_da_ata,
)

ANO = 2026
MESES = (10, 11, 12)
NV = "[nao verificado]"
UM_DIA = timedelta(days=1)
AGORA = timezone.now()
HOJE = timezone.localdate(AGORA)

APURAR_REAL = fechamento.apurar_por_fatia
SAIDA = sys.stdout
ERROS_LOG = Counter()

CLASSES = (
    "sobreposicao",
    "geradora_vencida",
    "geradora_ausente_da_carga",
    "geradora_antes_da_vigencia",
    "geradora_sem_vigencia_declarada",
    "celula_sem_geradora",
    "sem_vigencia",
    "sem_resposta_do_juiz",
)

CAMPOS_HORAS = (
    "horas_trabalhadas",
    "horas_noturnas",
    "horas_extras",
    "horas_extras_50",
    "horas_extras_50_noturna",
    "horas_extras_100",
    "horas_extras_100_feriado",
    "horas_extras_100_noturna",
    "horas_folga_trabalhada",
    "horas_atraso",
    "horas_saida_antecipada",
    "horas_falta",
    "horas_intra_indenizada",
    "horas_reflexo_dsr",
    "saldo_banco_horas",
)

CAMPOS_DSR = (
    "semanas_dsr_ok",
    "semanas_dsr_perdido",
    "horas_reflexo_dsr",
)

CAMPOS_GRADE = (
    "minutos_previstos",
    "minutos_realizados",
    "minutos_abonados",
)

CAMPOS_PERIODO = (
    "minutos_trabalhados",
    "minutos_noturnos_legais",
    "minutos_extra",
    "minutos_extra_50",
    "minutos_extra_100",
    "minutos_extra_100_feriado",
    "minutos_extra_50_noturna",
    "minutos_extra_100_noturna",
    "minutos_atraso",
    "minutos_saida_antecipada",
    "minutos_intrajornada_indenizada",
)

METRICAS = (
    "exportada",
    "A1_mudou",
    "A6_mudou",
    "A1_ou_A6_mudou",
    "data_publicada_A1_mudou",
    "data_publicada_A6_mudou",
    "motor_minutos_no_dia_mudaram",
    "mensal_minutos_mudaram",
    "grade_minutos_mudaram",
    "dsr_mudou",
    "eventos_da_folha_mudaram",
    "rubricas_txt_mudaram",
    "porta_txt_mudou",
    "folha_minutos_ou_rubricas_mudaram",
    "folha_sem_vinculo_no_fim",
)

METRICAS_EXPORTADA = (
    "vigente_diverge_do_fim",
    "vigente_diverge_da_fatia",
    "vigente_porta_diverge_da_fatia",
    "fim_bate_com_vigente_e_fatia_diverge",
)


class Descarte(TextIOBase):
    def write(self, texto):
        return len(texto)


def contar_log(logger, registro):
    # Captura somente a quantidade. Nenhuma mensagem nominal.
    # app/ponto/services/fechamento.py:1535
    if registro.levelno >= logging.ERROR:
        ERROS_LOG["total"] += 1


def tentativa(funcao, *args, **kwargs):
    # Savepoint exclusivamente de leitura para isolar falhas.
    antes = ERROS_LOG["total"], engolidos()["total"]
    try:
        with transaction.atomic():
            resultado = funcao(*args, **kwargs)
            depois = ERROS_LOG["total"], engolidos()["total"]
            if depois != antes or connection.needs_rollback:
                raise RuntimeError(NV)
        return resultado
    except Exception:
        return None


def dias(ini, fim):
    return (
        ini + timedelta(days=i)
        for i in range(max(0, (fim - ini).days + 1))
    )


def contagem(pares):
    ids = {cid for cid, _ in pares}
    return {
        "colabs": len(ids),
        "pares_colab_dia": len(pares),
        "ids_exemplo": sorted(ids)[:5],
    }


def censo(janelas):
    # Carga em lote por janela, incluindo geradoras nomeadas.
    # app/escala/alimentacao.py:54,107,150,157
    grupos = defaultdict(list)
    for cid, (_, ini, fim) in janelas.items():
        if ini <= fim:
            grupos[ini, fim].append(cid)

    classes = {classe: set() for classe in CLASSES}

    for (ini, fim), ids in grupos.items():
        celulas = celulas_do_periodo(ids, ini, fim)
        mais = {
            cel.escala_geradora_id
            for cel in celulas.values()
            if cel.escala_geradora_id
        }
        escalas = escalas_do_periodo_por_colab(
            ids, ini, fim, mais=mais,
        )

        for cid in ids:
            vinculos = escalas.get(cid, [])
            por_id = {esc.pk: esc for esc in vinculos}

            for dia in dias(ini, fim):
                par = (cid, dia)
                cel = celulas.get(par)
                ger_id = getattr(cel, "escala_geradora_id", None)
                ger = por_id.get(ger_id)

                # As duas autoridades reais.
                # app/escala/alimentacao.py:213,281
                cobrem = {
                    esc.pk for esc in vinculos
                    if vinculo_cobre_a_data(esc, dia)
                }
                dono = vinculo_do_dia(cid, dia, vinculos, celulas)

                if len(cobrem) >= 2:
                    classes["sobreposicao"].add(par)

                if (
                    ger is not None
                    and ger.data_fim is not None
                    and ger.data_fim < dia
                    and dono is None
                ):
                    classes["geradora_vencida"].add(par)

                if ger_id and ger is None:
                    classes["geradora_ausente_da_carga"].add(par)

                if ger is not None:
                    if ger.data_inicio > dia:
                        classes["geradora_antes_da_vigencia"].add(par)
                    if not tem_vigencia_declarada(ger):
                        classes["geradora_sem_vigencia_declarada"].add(par)

                if cel is not None and not ger_id:
                    classes["celula_sem_geradora"].add(par)

                if not cobrem:
                    classes["sem_vigencia"].add(par)

                if dono is None:
                    classes["sem_resposta_do_juiz"].add(par)

    classes["uniao"] = (
        classes["sobreposicao"] | classes["geradora_vencida"]
    )
    classes["uniao_todas_as_classes"] = set().union(
        *(classes[k] for k in CLASSES)
    )
    return classes


def sinais(resultado):
    # Reprodução literal da agregação A1/A6 para a testemunha
    # da sonda, sobre períodos produzidos pelo motor real.
    # app/ponto/services/esmeril_espelho.py:180-191
    grandes = sorted({
        timezone.localtime(p.entrada).date()
        for p in resultado.periodos
        if (p.minutos_saida_antecipada or 0) > 180
        or (p.minutos_atraso or 0) > 180
    })

    he = defaultdict(list)
    for p in resultado.periodos:
        if (p.minutos_extra or 0) >= 10:
            he[round(p.minutos_extra / 10)].append(
                timezone.localtime(p.entrada).date()
            )

    maior = max(he.values(), key=len) if he else []

    return {
        "A1": tuple(grandes) if len(grandes) >= 3 else (),
        "A6": tuple(sorted(maior)) if len(maior) >= 3 else (),
    }


def carregar_batidas(c, ini, fim):
    # Mesma margem do leitor Esmeril.
    # app/ponto/services/esmeril_espelho.py:167
    return list(batidas_apuraveis(
        c,
        timezone.make_aware(datetime.combine(ini - UM_DIA, time.min)),
        timezone.make_aware(datetime.combine(fim + UM_DIA, time.max)),
    ))


@lru_cache(maxsize=None)
def comparar_esmeril(c, ini, fim):
    def leitura(por_fatia):
        celulas = celulas_do_periodo([c.pk], ini, fim)

        # Guarda de entrada do Esmeril.
        # app/ponto/services/esmeril_espelho.py:101
        if not celulas:
            return {"A1": (), "A6": ()}

        escalas = escalas_do_periodo_por_colab(
            [c.pk], ini, fim,
            mais={cel.escala_geradora_id for cel in celulas.values()},
        ).get(c.pk, [])
        escalas.sort(key=lambda esc: esc.data_inicio)

        ausencias = dias_com_ausencia_inteira_do_periodo(c, ini, fim)
        batidas = carregar_batidas(c, ini, fim)

        def montar_motor(esc, de, ate):
            motor = get_motor_cct(c, de, tipo_escala=esc.tipo_escala)
            exige_memos(motor)
            motor.dias_com_ausencia_inteira = ausencias
            if por_fatia:
                motor.celulas_alimentadas = celulas
            return motor

        if por_fatia:
            # Porta real, inclusive composição e geometria.
            # app/ponto/services/fechamento.py:167,350,413
            ap = APURAR_REAL(
                c, ini, fim, batidas, escalas, celulas, montar_motor,
                carregar_bordas_da_geometria=True,
            )
            return sinais(ap.resultado)

        # Braço histórico do leitor.
        # app/ponto/services/esmeril_espelho.py:165-177
        esc = vinculo_do_dia(c.pk, fim, escalas, celulas)
        if esc is None or not esc.tipo_escala_id:
            return {"A1": (), "A6": ()}

        motor = montar_motor(esc, ini, fim)
        resultado = motor.calcular_mes(
            batidas, ini, fim,
            tipo_escala=esc.tipo_escala,
            escala_colaborador=esc,
            colaborador_id=c.pk,
        )
        return sinais(resultado)

    # Cargas frescas e motores próprios em ambos os braços.
    # app/ponto/services/fechamento.py:1011
    a = tentativa(leitura, False)
    b = tentativa(leitura, True)

    if a is None or b is None:
        return {}

    resultado = {}
    for codigo in ("A1", "A6"):
        resultado[codigo + "_mudou"] = a[codigo] != b[codigo]
        antes, depois = Counter(a[codigo]), Counter(b[codigo])
        resultado["data_publicada_" + codigo + "_mudou"] = {
            d for d in antes.keys() | depois.keys()
            if antes[d] != depois[d]
        }

    resultado["A1_ou_A6_mudou"] = (
        resultado["A1_mudou"] or resultado["A6_mudou"]
    )
    return resultado


def apuracao_vinculo_do_fim(
    c, ini, fim, batidas, escalas, celulas, montar_motor, **kwargs
):
    # Adaptador local do braço contrafactual da folha.
    # Reutiliza a montagem real do escritor e o motor real.
    # app/ponto/services/fechamento.py:935,965
    #
    # Uma janela inteira visitada pelo vínculo do fim.
    # A geometria por fatia é exercitada integralmente no braço B.
    # app/ponto/services/esmeril_espelho.py:165-177

    esc = vinculo_do_dia(c.pk, fim, escalas, celulas)
    if esc is None or not esc.tipo_escala_id:
        raise ValueError(NV)

    batidas = batidas_apuraveis(None, batidas=batidas)

    with celulas_do_ato(escalas, ini, fim, celulas):
        motor = montar_motor(esc, ini, fim)
        contexto_ata = nullcontext()

        # Mesma alimentação da autoridade no caminho da folha.
        # app/ponto/services/fechamento.py:398-408
        if isinstance(motor, MotorBase):
            atas = {
                dia: cel
                for (cid, dia), cel in (
                    motor.celulas_alimentadas or {}
                ).items()
                if cid == c.pk
            }
            if atas:
                papeis = papel_por_minuto_da_ata(
                    c, ini, fim,
                    celulas=atas,
                    batidas=batidas,
                    intra_max_s=motor.AUT_INTRA_MAX_S,
                    escalas={c.pk: escalas},
                )
                contexto_ata = atas_no_ato(c.pk, papeis, atas)

        with contexto_ata:
            r = motor.calcular_mes(
                batidas, ini, fim,
                tipo_escala=esc.tipo_escala,
                escala_colaborador=esc,
                colaborador_id=c.pk,
            )

    # Mesmo contrato de retorno que o consumidor financeiro recebe.
    # app/ponto/services/fechamento.py:85,440
    cobertos = set(dias(ini, fim))
    carimbo = impressao_da_regua(motor)

    return fechamento._Apuracao(
        resultado=r,
        dias_cobertos=cobertos,
        regua_por_dia={d: carimbo for d in cobertos},
        carimbo_regua=carimbo,
        esc=esc,
        motor=motor,
        contexto_por_periodo_ft={
            id(p): (motor, esc) for p in r.periodos_ft
        },
        regua_por_fatia=(
            (ini, fim, fonte_da_regua(motor), carimbo),
        ),
    )


def minutos_por_jornada(resultado):
    # Leitura dos minutos do motor pelo dia publicado por ele. [nao verificado]
    # app/ponto/motor_calculo_v2.py:208,313
    # app/ponto/services/dia_pago.py:109
    por_dia = defaultdict(Counter)

    for classe, periodos in (
        ("regular", resultado.periodos),
        ("ft", resultado.periodos_ft),
    ):
        for p in periodos:
            dia = resultado.dia_da_jornada[id(p)]
            for campo in CAMPOS_PERIODO:
                por_dia[dia][classe, campo] += getattr(p, campo) or 0

    return {
        dia: {
            campo: round(valor, 6)
            for campo, valor in valores.items()
            if round(valor, 6) != 0
        }
        for dia, valores in por_dia.items()
    }


def fechar_em_memoria(c, mes, ano, por_fatia):
    capturado = {}

    def capturar(*args, **kwargs):
        porta = APURAR_REAL if por_fatia else apuracao_vinculo_do_fim
        ap = porta(*args, **kwargs)
        capturado["minutos"] = minutos_por_jornada(ap.resultado)
        return ap

    # Interceptação restrita ao processo da sonda.
    # A derivação do mensal, O85, FT, créditos, faltas e DSR
    # permanece no serviço real.
    # app/ponto/services/fechamento.py:979,1136,1195,1238,1347
    with patch.object(fechamento, "apurar_por_fatia", capturar):
        mensal = fechamento.recalcular_fechamento_mes(
            mes, ano,
            colaborador_ids=[c.pk],
            somente_leitura=True,
            retornar_objeto=True,
            calcular_devido=True,
            lavrar_dias_pagos=False,
            propagar_falha=True,
            agora=AGORA,
        ).get(c.pk)

    if mensal is None or mensal.pk is not None or "minutos" not in capturado:
        raise RuntimeError(NV)

    return mensal, capturado["minutos"]


def diferem(a, b, campos):
    valores = [(getattr(a, k), getattr(b, k)) for k in campos]
    if any(x is None or y is None for x, y in valores):
        return None
    return any(round(float(x), 6) != round(float(y), 6)
               for x, y in valores)


def ou_conhecido(*valores):
    if True in valores:
        return True
    if all(v is False for v in valores):
        return False
    return None


@lru_cache(maxsize=None)
def entrega(empresa_id, mes, ano):
    # Tupla distingue leitura bem-sucedida sem export de falha.
    # app/folha/export.py:668-706
    return tentativa(
        lambda: (competencia_entregue(
            empresa_id, mes, ano, registro=True,
        ),)
    )


def ler_txt(linhas, mes, ano):
    # Desmontagem oficial, incluindo datas filhas de faltas.
    # app/folha/export.py:224
    # app/folha/services/vigia_txt.py:53
    competencia = f"{ano:04d}{mes:02d}"

    for linha in linhas:
        parte = partes_da_linha(linha)
        if parte is None:
            raise ValueError(NV)
        if parte["reg"] == "10" and parte["competencia"] != competencia:
            raise ValueError(NV)

    valores, datas, desconhecidas, sem_dono = _desmontar(linhas)
    if desconhecidas or sem_dono:
        raise ValueError(NV)
    return valores, datas


def codigo_interno_do_txt(codigo):
    codigo = (codigo or "").strip()
    if not codigo_dominio_e_numerico(codigo) or len(codigo) > 10:
        return None
    return codigo.zfill(10)


@lru_cache(maxsize=None)
def ocorrencias_codigo(empresa_id):
    # Proteção da associação interna nesta fotografia.
    # app/colaboradores/models.py:311
    return Counter(
        codigo_interno_do_txt(codigo)
        for codigo in Colaborador.objects.filter(
            empresa_id=empresa_id,
        ).values_list("codigo_dominio", flat=True)
    )


def perfil_do_codigo(txt, codigo):
    valores, datas = txt
    return (
        {rub: v for (mat, rub), v in valores.items() if mat == codigo},
        {
            rub: tuple(sorted(ds))
            for (mat, rub), ds in datas.items()
            if mat == codigo
        },
    )


def presente(perfil):
    return bool(perfil[0])


def rubricas_diferem(a, b):
    if a is None or b is None:
        return None
    if not presente(a) or not presente(b):
        return None
    return a != b


def porta_difere(a, b):
    if a is None or b is None:
        return None
    return presente(a) != presente(b)


def txt_simulado(mensal):
    # Porta real de emissão, com mensal injetado em memória.
    # app/folha/export.py:802-857
    c = mensal.colaborador
    linhas, _ = montar_linhas_export(
        c.empresa, mensal.mes, mensal.ano, fechamentos=[mensal],
    )

    codigo = codigo_interno_do_txt(c.codigo_dominio)
    if linhas and codigo is None:
        raise ValueError(NV)

    return perfil_do_codigo(
        ler_txt(linhas, mensal.mes, mensal.ano),
        codigo,
    )


@lru_cache(maxsize=None)
def arquivo_vigente(empresa_id, mes, ano):
    resposta = entrega(empresa_id, mes, ano)
    if resposta is None or resposta[0] is None:
        return None

    reg = resposta[0]

    def leitura():
        # Verificação da prova gravada.
        # app/folha/export.py:568
        if not reg.conteudo or hash_do_txt(reg.conteudo) != reg.hash_sha256:
            raise ValueError(NV)
        return ler_txt(
            reg.conteudo.splitlines(), mes, ano,
        )

    return tentativa(leitura)


def perfil_vigente(c, mes, ano):
    codigo = codigo_interno_do_txt(c.codigo_dominio)
    if codigo is None or ocorrencias_codigo(c.empresa_id)[codigo] != 1:
        return None
    txt = arquivo_vigente(c.empresa_id, mes, ano)
    if txt is None:
        return None
    return perfil_do_codigo(txt, codigo)


def eventos(m

[truncado em 20000 de 30450 caracteres]

## 17/12 19:49 · sessao e375b0d73ff3 · FOLHA-ESTRATIFICA-1712-1845 · leitura · origem=Code

RESUMO: a união ainda tem FP/FN em 09 (4/144), 10 (11/11) e 12 (0/4) | proximo: b — rodada 3, testar o alcance de cada regra no dia e recuperar a referência histórica do gravado | onde: x_1_saida_estrat2.txt:3

## 1. Tabela da rodada 2

As linhas de causa vêm de `por_causa.<causa>` e usam `afetadas`, `falsos_positivos`, `falsos_negativos`, `minutos_recalculo_menos_gravado_por_campo` e `afetadas_que_mudariam_linha_txt`. O FN de cada causa isolada conta todas as afetadas da competência que ficaram fora daquele filtro. Há sobreposição em `sobreposicao_por_par`, então os resultados por causa não se somam para obter a união. A coluna TXT traz a contagem de afetadas. A identificação de quem mudaria a linha é [nao verificado]. `x_1_saida_estrat2.txt:3`

| Comp | Causa | Afetadas | FP | FN | Minutos por campo, recálculo − gravado | TXT |
|---|---|---:|---:|---:|---|---:|
| 09 | `batida_criada` | 3 | 0 | 418 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` +439,8 cada · `horas_intra_indenizada` +120 · `horas_noturnas` +420 · `horas_trabalhadas` +1339,8 · `minutos_previstos` −420 · `minutos_realizados` +1340 · `saldo_banco_horas` +180 | 1 |
| 09 | `cauda_do_turno_que_cruza_na_janela_he` | 147 | 1 | 274 | `horas_atraso` −846 · `horas_extras` +265,8 · `horas_extras_100` +25,8 · `horas_extras_100_feriado` −690,6 · `horas_extras_100_noturna` +465 · `horas_extras_50` +240 · `horas_extras_50_noturna` +34,2 · `horas_folga_trabalhada` −39304,2 · `horas_intra_indenizada` +1200 · `horas_noturnas` −81991,2 · `horas_saida_antecipada` −549 · `horas_trabalhadas` +61894,2 · `minutos_abonados` +10365 · `minutos_previstos` −15360 · `minutos_realizados` +12463 · `saldo_banco_horas` +234 | 36 |
| 09 | `dobra_de_feriado_sem_intrajornada_suprimida` | 11 | 0 | 410 | `horas_atraso` +4,8 · `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` −43,2 cada · `horas_extras_100_noturna` +70,2 · `horas_folga_trabalhada` −1164 · `horas_intra_indenizada` −420 · `horas_noturnas` +1066,8 · `horas_saida_antecipada` +90,6 · `horas_trabalhadas` +2730 · `minutos_previstos` −7973 · `minutos_realizados` −7076 · `saldo_banco_horas` −29,4 | 4 |
| 09 | `feriado_herdado_pelo_dia_do_turno` | 2 | 0 | 419 | `horas_extras` +1,8 · `horas_extras_100` −238,2 · `horas_extras_100_feriado` −954,6 · `horas_extras_100_noturna` −202,8 · `horas_extras_50` +240 · `horas_extras_50_noturna` +34,2 · `horas_folga_trabalhada` −480 · `horas_intra_indenizada` 0 · `horas_noturnas` −2530,8 · `horas_trabalhadas` +2190 · `minutos_realizados` −1174 | 0 |
| 09 | `folga_trabalhada_sem_marco_da_janela` | 33 | 0 | 388 | `horas_atraso` +1054,8 · `horas_extras` −234 · `horas_extras_100` +6 · `horas_extras_100_feriado` +805,8 · `horas_extras_100_noturna` +202,2 · `horas_extras_50` −240 · `horas_folga_trabalhada` −76645,8 · `horas_intra_indenizada` +125,4 · `horas_noturnas` −1873,2 · `horas_reflexo_dsr` −265,86 · `horas_saida_antecipada` +1090,8 · `horas_trabalhadas` +84531 · `minutos_abonados` +5 · `minutos_previstos` −8083 · `minutos_realizados` +3189 · `saldo_banco_horas` +4309,2 | 9 |
| 09 | `janela_he_ancorada_no_dia_do_turno` | 12 | 0 | 409 | `horas_atraso` −5,4 · `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` −60 cada · `horas_extras_100_noturna` −446,4 · `horas_folga_trabalhada` −3877,2 · `horas_intra_indenizada` −240 · `horas_noturnas` −12167,4 · `horas_saida_antecipada` −208,8 · `horas_trabalhadas` +7309,8 · `minutos_abonados` −369 · `minutos_realizados` +406 | 0 |
| 09 | `liberacao_l097_da_folga_no_feriado` | 2 | 0 | 419 | `horas_atraso` +43,2 · `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` +685,2 cada · `horas_folga_trabalhada` −1180,2 · `horas_intra_indenizada` +10,2 · `horas_trabalhadas` +368,4 · `minutos_previstos` −440 · `minutos_realizados` +1608 · `saldo_banco_horas` +367,8 | 1 |
| 09 | `noturno_sem_a_pausa_batida` | 2 | 0 | 419 | `horas_atraso` +95,4 · `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` +61,2 cada · `horas_extras_100_noturna` +1020,6 · `horas_folga_trabalhada` −240,6 · `horas_noturnas` −3216,6 · `horas_saida_antecipada` +231 · `horas_trabalhadas` +870,6 · `minutos_realizados` −172 · `saldo_banco_horas` +234 | 2 |
| 09 | `pausa_batida_recortada_na_janela_efetiva` | 2 | 0 | 419 | `horas_atraso` −314,4 · `horas_intra_indenizada` +24 · `horas_saida_antecipada` +9,6 · `horas_trabalhadas` +83,4 · `minutos_realizados` −114 · `saldo_banco_horas` +24 | 1 |
| 09 | `pontualidade_no_motor_comercial` | 114 | 3 | 307 | `horas_atraso` +7513,8 · `horas_extras` −656,4 · `horas_extras_100` −481,8 · `horas_extras_100_feriado` +987,6 · `horas_extras_100_noturna` +883,8 · `horas_extras_50` −174 · `horas_extras_50_noturna` −114 · `horas_folga_trabalhada` −26142 · `horas_intra_indenizada` −1160,4 · `horas_noturnas` −6468 · `horas_reflexo_dsr` +101,364 · `horas_saida_antecipada` +13057,8 · `horas_trabalhadas` +40939,2 · `minutos_abonados` +5238 · `minutos_previstos` −1960 · `minutos_realizados` +21766 · `saldo_banco_horas` +10105,8 | 39 |
| 09 | `vinculo_alterado` | 1 | 0 | 420 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` −60 cada | 0 |
| 09 | Demais 13 causas, cada uma | 0 | 0 | 421 | `{}` | 0 |
| 10 | `cauda_do_turno_que_cruza_na_janela_he` | 134 | 8 | 27 | `horas_atraso` +57,6 · `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` −11,4 cada · `horas_extras_100_noturna` +124,2 · `horas_noturnas` +2534,4 · `horas_reflexo_dsr` −11,028 · `horas_trabalhadas` +7336,2 · `minutos_abonados` +54 · `minutos_previstos` −420 | 4 |
| 10 | `dobra_de_feriado_sem_intrajornada_suprimida` | 9 | 3 | 152 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` +869,4 cada · `horas_extras_100_noturna` +90 · `horas_intra_indenizada` +120 · `horas_noturnas` +102,6 · `horas_trabalhadas` −813 | 1 |
| 10 | `liberacao_l097_da_folga_no_feriado` | 11 | 0 | 150 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` +4375,8 cada · `horas_extras_100_noturna` +90 · `horas_intra_indenizada` +60 · `horas_noturnas` +102,6 · `horas_trabalhadas` −1639,2 | 5 |
| 10 | Demais 21 causas, cada uma | 0 | 0 | 161 | `{}` | 0 |
| 11 | Todas as causas, cada uma | 0 | 0 | 0 | `{}` | 0 |
| 12 | Todas as causas, cada uma | 0 | 0 | 4 | `{}` | 0 |

Na 09, as 13 causas agrupadas são `ajuste_automatico_de_escala`, `ajuste_manual_de_batida`, `ausencia_lancada_decidida_ou_editada`, `batida_retratada_ou_reapresentada`, `celula_editada`, `celula_gerada`, `celula_regenerada`, `contrato_intervalo_mudou_no_dna`, `decisao_he_alterada`, `escala_mudou_no_dna`, `feriado_alterou_alcance`, `justificativa_aprovada` e `template_editado_no_admin`. Na 10, o grupo inclui também as oito causas que só têm linha própria na 09. `x_1_saida_estrat2.txt:3`, `por_causa`

| Comp | Universo comparável | `total.afetadas` | `uniao.falso_positivo` | `uniao.falso_negativo` | `total.afetadas_que_mudariam_linha_txt` |
|---|---:|---:|---:|---:|---:|
| 09 | 579 | 421 | 4 | 144 | 133 |
| 10 | 653 | 161 | 11 | 11 | 12 |
| 11 | 614 | 0 | 0 | 0 | 0 |
| 12 | 591 | 4 | 0 | 4 | 0 |

A soma das uniões mensais é **15 FP e 159 FN** em pares pessoa–competência. A contagem de pessoas distintas entre meses é [nao verificado]. Na 12, as quatro afetadas ficaram fora da união. O `total.minutos_recalculo_menos_gravado_por_campo` registra `horas_trabalhadas` −3259,2 e `horas_intra_indenizada` −14,4. Na 09, `total.pessoas_com_txt_indeterminado` é 4. `x_1_saida_estrat2.txt:3`, `uniao`, `total`, `universo_com_gravado_e_recalculo`

## 2. FP, FN e fonte incompleta

| Comp | FP com atributo observado | FN com atributo observado |
|---|---|---|
| 09 | 1 em `exposicao_cauda_do_turno_que_cruza_na_janela_he` e 3 em `exposicao_pontualidade_no_motor_comercial`. Os 4 têm `derivado_em_ausente`, `referencia_txt_sem_derivacao_mensal` e `regra_de_motor_sem_derivacao_mensal`. | Dos 144, 143 têm `derivado_em_ausente`, 108 `dia_12x36`, 50 `intervalo_sem_horario`, 18 `dia_noturno` e 18 `turno_cruza_meia_noite`, 13 `jornada_fechada_ate_4h_sem_pausa_batida`, 4 `turno_curto_sem_pausa_batida_com_intervalo_sem_horario` e 1 `vinculo_sem_par_de_fotos`. |
| 10 | 8 em `exposicao_cauda_do_turno_que_cruza_na_janela_he` e 3 em `exposicao_dobra_de_feriado_sem_intrajornada_suprimida`. Os 8 da cauda têm também os atributos de 12x36, noturno, cruzamento de meia-noite e intervalo sem horário. | Dos 11, 4 têm `jornada_fechada_ate_4h_sem_pausa_batida`, 4 `vinculo_sem_par_de_fotos`, 1 `dia_12x36` e 1 `intervalo_sem_horario`. |
| 12 | 0 | Dos 4, 2 têm `jornada_fechada_ate_4h_sem_pausa_batida`. A interseção com `intervalo_sem_horario` é [nao verificado]. |

As contagens vêm de `atributos_dos_falsos_positivos.pessoas_por_atributo_presente` e `atributos_dos_falsos_negativos.pessoas_por_atributo_presente`. Elas mostram exposição e presença de atributos. A explicação causal dos erros é [nao verificado]. `falhas_por_atributo_e_tipo` está vazio nas quatro competências. `x_1_saida_estrat2.txt:3`

**Fonte incompleta** para quatro atributos em todo o universo comparável de cada comp: `contrato_intervalo_historico_completo_do_template`, `feriado_data_de_importacao_sem_trilha`, `restauracao_direta_do_mensal_data_da_derivacao_original` e `rubrica_data_da_alteracao`. Cada chave registra 579 na 09, 653 na 10, 614 na 11 e 591 na 12, em `fonte_incompleta_pessoas`. A atribuição por dia também tem lacunas. `dia.lacunas_por_campo` registra, entre outros, `horas_trabalhadas.sem_leitor_diario_em_memoria` em 142 na 10 e 4 na 12. Na 09, `dia` está vazio. `x_1_saida_estrat2.txt:3`

## 3. Conferência da 09

**A 09 foi rodada. A conferência sem ajuste específico para a 09 é [nao verificado].** O pedido e o BACKLOG exigem esse controle. O anexo mostra o resultado da competência e o delta contra a rodada 1, mas a identidade do predicado aplicado nas competências é [nao verificado]. `x_2_q_estrat2.md:1`, `app/docs/BACKLOG.md:2618`, `x_1_saida_estrat2.txt:3`, `2026-09.uniao`, `2026-09.mudanca_uniao_vs_rodada_1`

**Os 416 FN são da rodada 1.** `mudanca_uniao_vs_rodada_1.falso_negativo = -272`, e a rodada 2 termina com 144 FN e 277 VP. O pedido atribui os 416 a regras de motor posteriores à exportação. A atribuição dos 416 a regras e versões específicas é [nao verificado]. `x_2_q_estrat2.md:1`, `x_1_saida_estrat2.txt:3`, `2026-09.uniao`, `2026-09.mudanca_uniao_vs_rodada_1`

## 4. Destinos pelo aval

**TXT confirmado como já enviado → L-113, lista ao DP, com o gravado exportado preservado.** Na 09, `avisos_txt.empresas_com_txt_vigente` registra 3 empresas e há 133 afetadas cuja linha mudaria. Em 10, 11 e 12, o indicador de TXT vigente é 0. A confirmação de envio por causa é [nao verificado]. **Cadastro ou batida confirmados → lista do admin pela L-099**, incluindo os candidatos `vinculo_alterado` e `batida_criada`. A atribuição individual desses casos é [nao verificado]. `x_3_aval.txt:1`, `app/docs/BACKLOG.md:2618`, `app/docs/LEIS.md:124`, `app/docs/LEIS.md:160`, `x_1_saida_estrat2.txt:3`, `avisos_txt`, `por_causa`, `total`

| Causa de motor | Obra do BACKLOG |
|---|---|
| `cauda_do_turno_que_cruza_na_janela_he` · `60b7c7c0a` | **RAMO2-B-EM-TURNO-QUE-CRUZA**. `app/docs/BACKLOG.md:2326`, `app/docs/RELATO.md:7113` |
| `dobra_de_feriado_sem_intrajornada_suprimida` · `03e430f59` | **FERIADO-SEM-LIMITE-DO-SUPRIMIDO**. `app/docs/BACKLOG.md:2141` |
| `feriado_herdado_pelo_dia_do_turno` · `54f9b267e` | **RAMO2-HERANCA-VAO**. `app/docs/BACKLOG.md:2351`, `app/docs/RELATO.md:14901` |
| `folga_trabalhada_sem_marco_da_janela` · `8c851906` | **O263-FT / FT-SEM-MARCO-NAO-SE-RECORTA**. `app/docs/BACKLOG.md:1744`, `app/docs/RELATO-ARQUIVO.md:42625` |
| `janela_he_ancorada_no_dia_do_turno` · `0d1e5ddf5` | **NOTURNO-A-JANELA-NO-DIA-DO-TURNO**. `app/docs/BACKLOG.md:2129`, `app/docs/FABRICANTE.md:104` |
| `liberacao_l097_da_folga_no_feriado` · `b81fa076e` | **FERIADO-L097-MOTOR**. `app/docs/BACKLOG.md:2333` |
| `noturno_sem_a_pausa_batida` · `5d157d1f` | **O263 / NOTURNO-NO-SITIO-UNICO**. `app/docs/BACKLOG.md:1743`, `app/docs/RELATO-ARQUIVO.md:42724` |
| `pausa_batida_recortada_na_janela_efetiva` · `aad64415` | **O272 / BUG-INTRA-FORA-DA-JANELA**. `app/docs/BACKLOG.md:1753` |
| `pontualidade_no_motor_comercial` · `7ea7d4028` | **O271 / BUG-COMERCIAL-SEM-PONTUALIDADE**. `app/docs/BACKLOG.md:1752` |

Os commits da tabela são de `por_causa.<causa>.commit`. No recorte 10/12 do aval, duas causas atingem 10 colabs na 10: cauda (134, 4 linhas TXT mudariam) e liberação L-097 (11, 5 linhas mudariam). Na 09, atingem 10: cauda (147), dobra (11), folga sem marco (33), janela ancorada (12) e pontualidade comercial (114). Dinheiro errado já exportado por causa e passagem completa pela **ENTRADA-DE-OBRA** são [nao verificado]. A FOLHA-ONLINE consta encerrada sem pouso. `x_1_saida_estrat2.txt:3`, `por_causa`, `avisos_txt`, `CLAUDE.md:233`, `app/docs/BACKLOG.md:2617`, `x_3_aval.txt:1`

## 5. Rodada 3

Para cada filtro, exigir que o fato seja posterior à referência histórica do gravado, que recaia no dia julgado da competência e que altere um insumo lido naquele dia. Para regra de motor, exigir que a versão que mudou o ramo seja posterior à versão usada no gravado ou no TXT de referência. Se faltar a referência, registrar `fonte_incompleta_pessoas`. Aplicar o mesmo predicado na 09 e usar a diferença de minutos só para contar FP e FN no universo comparável. `x_2_q_estrat2.md:3`, `x_3_aval.txt:1`, `app/docs/BACKLOG.md:2618`, `x_1_saida_estrat2.txt:3`

| Causa ou hipótese | Predicado a testar |
|---|---|
| **Cauda** · FP em 09/10 | Par fechado em turno cujo marco cruza meia-noite, janela aplicável, saída fora do marco efetivo após piso e decisão do dia, ramo com `CAUDA_DO_TURNO_QUE_CRUZA_NO_TRABALHADO` ativo. Exigir trecho trabalhado entre o fim da base de HE e a saída. `app/ponto/motor_calculo_v2.py:1933`, `app/ponto/motor_calculo_v2.py:1950`, `app/ponto/motor_calculo_v2.py:3511` |
| **Dobra** · FP em 10 | `_feriado_dobra_no_dia(data_jornada)` verdadeiro, base de HE positiva e intrajornada suprimida indenizada com incidência sobre a dobra no mesmo dia. `app/ponto/motor_calculo_v2.py:1017`, `app/ponto/motor_calculo_v2.py:1994` |
| **Pontualidade comercial** · FP em 09 | Par fechado em `MotorComercial`, dia com marco válido segundo a L-084 e atraso ou saída antecipada que passa pelo juiz de tolerância daquele dia. `app/ponto/motor_calculo_v2.py:1677`, `app/ponto/motor_calculo_v2.py:2468`, `app/ponto/motor_calculo_v2.py:3589` |
| **Demais ramos de motor medidos** | Feriado herdado: o dia do turno e a data civil do par mudam a classificação de feriado. Janela ancorada: a troca de data muda a vigência ou um marco aplicado ao par. Folga sem marco: par efetivamente classificado como folga pelo juiz do dia, com a versão histórica da janela aplicável. Liberação L-097: folga trabalhada, previsto zero, escala certa, feriado elegível, leitura de decisão confirmada sem recusa e ciclo fora dos de feriado simples. Noturno: pausa batida com interseção no trecho noturno do ramo alterado. Recorte de pausa: pausa batida com trecho fora da janela efetiva. `app/ponto/motor_calculo_v2.py:1039`, `app/ponto/motor_calculo_v2.py:1114`, `app/ponto/motor_calculo_v2.py:1620`, `app/ponto/motor_calculo_v2.py:1643`, `app/ponto/motor_calculo_v2.py:1677`, `app/ponto/motor_calculo_v2.py:2098` |
| **Vínculo, escala, célula e template** | Exigir duas fotos dos insumos e mudança efetiva no vínculo vigente, no previsto, na folga ou nos marcos lidos no dia. Edição de template só entra se o dia lê o template vivo por ausência do DNA aplicável. Sem par de fotos, a atribuição é [nao verificado]. `app/escala/models.py:1208`, `app/escala/models.py:1237`, `x_1_saida_estrat2.txt:3`, `atributos_dos_falsos_negativos` |
| **Batida e decisão de HE** | Exigir que a criação, ajuste ou retratação altere o par ou a pausa efetivamente lidos no dia. Para HE, exigir transição de estado que mude a autorização de um trecho fora da janela no próprio `DecisaoHE.data`. Na 12, `por_causa.decisao_he_alterada.mudanca_vs_rodada_1` registra −60 FP e +2 FN. A decisão de HE como causa desses dois FN é [nao verificado]. `app/ponto/motor_calculo_v2.py:2738`, `app/ponto/motor_calculo_v2.py:1933`, `app/ponto/models.py:1322`, `x_1_saida_estrat2.txt:3` |
| **Jornada curta** · hipótese para FN em 09/10/12 | Medir a interseção `jornada fechada ≤ 240 min ∧ sem pausa batida ∧ intervalo sem horário fixo` e se o contrato aplicado ao dia previa desconto sem pausa. O BACKLOG nomeia **INTERVALO-PRE-ASSINALADO-CONTRATO** para esse recorte. A causa e o commit que explicariam os FN da 10 e da 12 são [nao verificado]. `app/docs/BACKLOG.md:2902`, `app/ponto/motor_calculo_v2.py:3515`, `x_1_saida_estrat2.txt:3`, `atributos_dos_falsos_negativos` |

A rodada 3 precisa medir também o grupo complementar dos FN da 10 e da 12. Com os atributos publicados, a causa desses resíduos é [nao verificado]. O pronto do aval exige FP e FN zerados por competência, a 09 conferida sem ajuste e a tabela final no RELATO. `x_1_saida_estrat2.txt:3`, `uniao`, `atributos_dos_falsos_negativos`, `x_3_aval.txt:1`, `app/docs/BACKLOG.md:2618`

## 17/12 19:48 · sessao 4fd7518a54dc · BO-[nome]-DESTRAVA · leitura · origem=Code

RESUMO: achado | proximo: abrir o construtor c10 | onde: app/colaboradores/views.py:1076
```markdown
# BO-[nome]-DESTRAVA — brief do construtor c10 (Codex)

**BASE** — `main` da cópia identificada como `21d230c64dffc61d92b26975bf6021d61c1352cc`. A cópia não tem metadados Git para confirmar a ref e o hash [nao verificado].

**ENTRADA-DE-OBRA** — A gaveta não mostrou o aviso em nenhum dia do recorte B. Em 11/2026 foram 210 dias de 56 colaboradores e em 12/2026 foram 281 dias de 76 colaboradores, com o mesmo resultado para DP e editor. O filtro causal deu FP=0 e FN=0 nas duas competências e na conferência da anterior. Cabe publicar um aviso simples na lavra e lê-lo na gaveta. `x_3_medida.txt:3–6` `x_2_decisao_C.md:22` `app/folha/retrato_folha.py:1215` `app/colaboradores/views.py:1076`

## ARQUIVOS

- `app/folha/retrato_folha.py` — publicar o aviso em `montar_linhas`, preservar o aviso na união das linhas do colaborador e apresentá-lo na saída diária da gaveta. A view e o template já transportam e renderizam o texto por data. `app/folha/retrato_folha.py:979` `app/folha/retrato_folha.py:1021` `app/folha/retrato_folha.py:1178` `app/colaboradores/views.py:1090` `app/templates/folha/_retrato_o_que_fazer.html:92`
- `app/folha/tests/test_bo_deise_destrava.py` — novo teste da lavra até o HTML da gaveta. Usar os testes existentes como referência para as duas entradas. `app/folha/tests/test_retrato_por_que_por_dia.py:315` `app/folha/tests/test_retrato_folha_drawer.py:508`

## CENSO FECHADO — do cadastro à apresentação

| Papel | Sítio e contrato |
|---|---|
| Escritores dos insumos | A folga semanal do tipo é atribuída e salva em `app/escala/services/cadastro_tipo.py:263` e `app/escala/services/cadastro_tipo.py:309`. A folga do vínculo é registrada pela porta manual em `app/escala/folgas.py:356` e pela foto do calendário em `app/escala/folgas.py:209–213`. O veredito da célula é escrito em `app/ponto/portas/celula.py:1696`. |
| Juízes e carregadores | `app/escala/alimentacao.py:346–370` carrega o vínculo de cada par colaborador/data pelo juiz da data. `app/escala/models.py:1380–1389` julga a falta de definição da folga 6x1 pelo vínculo e mês civil. `app/ponto/supra_juiz.py:190–224` é o leitor avulso de referência desse cadastro. `app/ponto/management/commands/e6_oraculo.py:98–110` devolve `CADASTRO` para a falta de folga e também para outras causas. |
| Produtor do dia retido | `app/folha/export.py:1377–1384` deriva `espelho_indefinida` do veredito retido. `app/folha/export.py:1415–1441` publica o dia. `app/folha/fora_da_folha.py:119–126` lê o retentor e `app/folha/fora_da_folha.py:251–279` entrega os pares data/motivo e as publicações do C19. |
| Escritor do aviso | Em c10, `app/folha/retrato_folha.py:1215–1265` monta o aviso na linha da foto a partir desses pares. O escritor persistente continua sendo `app/folha/management/commands/lavrar_retrato_folha.py:65` e `app/folha/management/commands/lavrar_retrato_folha.py:72–79`, com o `--apply` existente. |
| Gaveta e sonda | `app/folha/retrato_folha.py:970–989` lê e reúne as linhas. `app/folha/retrato_folha.py:1036–1059` entrega os estados e os botões diários a `app/colaboradores/views.py:1074–1090`. O painel inclui o bloco em `app/templates/colaboradores/partials/painel_colaborador.html:26` e o texto por data sai em `app/templates/folha/_retrato_o_que_fazer.html:92–95`. A sonda de botões chama o leitor com `somente_estados=True` e usa o rótulo em uma contagem por igualdade em `app/folha/management/commands/sondar_botoes_do_retrato.py:69–82`. |
| PDF do Retrato, lista e raio-X | Leem os motivos da foto por `motivos_diarios`, que usa `motivos_por_dia`. O aviso da gaveta fica em campo próprio, fora desses leitores. `app/folha/retrato_folha.py:101–121` `app/folha/views_retrato.py:294` `app/folha/views_retrato.py:442–455` `app/folha/views_retrato.py:537` |
| Espelho de ponto e seu PDF | A tela e o PDF leem `espelho_do_colab`. O PDF também lê o vínculo para o cartão. Esse caminho não consome o aviso da foto do Retrato. `app/ponto/views.py:162` `app/ponto/services/espelho.py:1250` `app/relatorios/pdf_espelho.py:240–249` `app/relatorios/pdf_espelho.py:314–323` |

## DECISÕES

1. Na lavra, selecionar os pares já publicados com `motivo == 'espelho_indefinida'`. Carregar os vínculos em lote, perguntar `defeito_folga_nao_definida(data)` e reaproveitar a resposta por vínculo e mês civil dentro da lavra. Para a causa confirmada, ler `dono_da_divergencia` pelo ramo `folga_nao_definida` e gravar o aviso se devolver `CADASTRO`. O ramo direto resolve essa pergunta sem consultar o motor. `app/folha/retrato_folha.py:1215–1217` `app/escala/alimentacao.py:346–370` `app/escala/models.py:1380–1389` `app/ponto/supra_juiz.py:221–224` `app/ponto/management/commands/e6_oraculo.py:98–99`
2. Gravar em `avisos_cadastrais` a data ISO, o dono cadastral e o texto **“Cadastro de folga pendente. Defina a folga do 6x1 no Plano de Folgas, para o vínculo desta data e seu mês civil.”** É texto simples, independente da existência de LIMBO, da permissão de editar e do fio do C19. O Plano é o local de cadastro existente. `app/escala/urls.py:8–10` `app/escala/views_plano_folgas.py:170–174` `app/docs/LEIS.md:124` `app/docs/LEIS.md:151` `x_3_medida.txt:3–6`
3. **Testemunha lê, não recalcula.** Na união das linhas, preservar os avisos por data. Na saída visual da gaveta, ler a chave lavrada e exibir o texto ao lado da data, preservando o rótulo diário existente quando houver. Uma foto legada sem a chave fica sem aviso até a lavra normal. Aplicar a apresentação após a saída de `somente_estados`, para preservar a contagem da sonda. Nenhuma condição de perfil, ação, botão ou contador novo. `CLAUDE.md:14–16` `app/folha/retrato_folha.py:979–984` `app/folha/retrato_folha.py:1040–1059` `app/folha/management/commands/sondar_botoes_do_retrato.py:69–82` `app/templates/folha/_retrato_o_que_fazer.html:92–95`
4. **Padrão — juiz único / escritor único (Single Writer Principle).** O juiz cadastral responde pela causa, o lavrador publica o resultado e a gaveta o lê. Juízes novos = 0. `app/docs/GLOSSARIO.md:12` `CLAUDE.md:58–66` `app/escala/models.py:1380` `app/folha/management/commands/lavrar_retrato_folha.py:77`

## RED

Rodar o teste pela lavra e pelo GET real da gaveta, com relógio fixo. Conferir o texto junto da data no HTML. `CLAUDE.md:22–23` `app/folha/management/commands/lavrar_retrato_folha.py:65` `app/colaboradores/urls.py:48` `app/folha/tests/test_retrato_folha_drawer.py:539–546`

- **a.** Dia retido `indefinida`, vínculo 6x1 sem folga definida no mês civil. A data traz o aviso com o que falta e onde cadastrar, inclusive sem LIMBO. `app/folha/export.py:1377–1384` `app/escala/models.py:1380–1389` `x_3_medida.txt:3–6`
- **b.** Dia definido fica sem aviso. Controle causal: dia ainda `indefinida` com folga semanal no tipo ou `FolgaDia` no mês também fica sem aviso. `app/folha/export.py:1437–1443` `app/escala/models.py:1385–1389`
- **c.** Outro motivo de retenção fica sem este aviso, mesmo com o mesmo defeito cadastral no vínculo. Um `CADASTRO` por falta de vínculo também fica sem o aviso de folga. `app/folha/export.py:1365–1374` `app/ponto/management/commands/e6_oraculo.py:98–99`
- **d.** DP e editor autorizados veem o mesmo texto nas mesmas datas, inclusive quando seus portões de ação diferem. Abrir a foto gravada com o juiz cadastral vigiado pelo teste e exigir zero chamadas a ele no GET. `app/colaboradores/views.py:969–994` `app/colaboradores/views.py:1074–1090` `CLAUDE.md:14–16`
- **e.** O aviso convive com resposta devida pelo C19 na mesma data. Foto legada sem a chave abre normalmente. `app/docs/LEIS.md:151` `app/folha/retrato_folha.py:1033–1047` `x_1_laco.md:9`

## LIMITES

Ficam fora o botão do Plano, o resumo, a entrega, a competência e os contadores. As portas existentes seguem seus portões, inclusive qualquer link de LIMBO já publicado. Sem ação ou link novo, sem alteração do fio C19, sem `except` novo, sem `skip`, sem `models/`, sem `crons.py` e sem mudança de schema. Minutos e efeito no export [nao verificado]. `x_1_laco.md:9–10` `x_3_medida.txt:3–6` `app/colaboradores/views.py:982–994` `app/folha/portas_retencao.py:247–263` `CLAUDE.md:233–247`

## ENTREGA

Primeira linha da resposta do c10 no formato `RESUMO: verde|achado | proximo: conferir o diff | onde: arquivo:linha`. Entregar o patch em um bloco cercado `diff` e cada mutante aplicável sobre a entrega em seu próprio bloco cercado `diff`, com o teste que o derruba. Cobrir a omissão do aviso, a perda da guarda de `indefinida`, o alargamento para outro `CADASTRO`, o filtro indevido por perfil e o recálculo no GET. Registrar o RED da base e o resultado após a cura. Execução sem evidência fica [nao verificado]. `x_5_brief_c9.md:42–44` `CLAUDE.md:14–23` [nao verificado]
```

## 17/12 19:46 · sessao 960e180de52b · REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE · leitura · origem=Code

RESUMO: c5 e c6 bloquearam no mesmo arquivo, 2 → 2 | proximo: B — reduzir ao Esmeril como leitor e medir o passivo antes de abrir construtor | onde: app/docs/CORTES.md:702

**DECIDIDO PELA LEI L-001, L-002 e L-099: B | contestável.** A c6 corrigiu a dupla apuração e fez a falha de carga da borda subir antes da lavra. Os dois bloqueios seguintes são regressões do caminho compartilhado com a folha. No primeiro caso do laudo, o filtro pela data civil corta a saída de uma jornada com dono, perdendo 720 min e o noturno. No segundo, a montagem pelo intervalo inteiro recoloca o dia órfão no previsto, cria falta no motor e derruba o reflexo de DSR de 20 min para zero. A cópia contém o filtro civil e a montagem pelo intervalo, em linhas diferentes das citadas na c6. `CLAUDE.md:212` `app/docs/LEIS.md:59` `app/docs/LEIS.md:60` `app/docs/LEIS.md:124` `app/ponto/services/fechamento.py:394` `app/ponto/services/fechamento.py:940` `app/ponto/motor_calculo_v2.py:2888` `x_2_verif_c6.md:1`

### O que fica e quem recebe o restante

- **Esmeril, dono Code.** A1/A6 passam a consumir `apurar_por_fatia` pela porta existente e a agregar os períodos no fim da janela. O escritor já monta a régua por fatia. Na cópia, o Esmeril ainda usa o vínculo do fim para a janela inteira. O padrão é *single source of truth / um juiz por pergunta*. O RED pela entrada do Esmeril deve conferir vínculo e minutos por jornada numa troca no meio da janela, além dos sinais publicados. `app/docs/BACKLOG.md:1811` `app/docs/PLANO-PADROES.md:55` `app/docs/LEIS.md:138` `app/ponto/services/fechamento.py:342` `app/ponto/services/esmeril_espelho.py:165`
- **Folha, dono Code do fechamento.** Sai deste diff a mudança compartilhada de propriedade dos dias, recorte de batidas e montagem do previsto. Os casos da saída noturna e do DSR ficam como REDs de fronteira para qualquer futura mudança do escritor. A dupla apuração latente tem destino explícito na **O69**, sem construtor até aparecer caso medido. Diferença comprovada em exportada segue ao DP com os dois números, pelo corte vigente. `app/docs/BACKLOG.md:1551` `app/docs/CORTES.md:702` `app/docs/CORTES.md:710` `app/docs/LEIS.md:161`
- **Cadastro, dono admin.** Geradora vencida vai para correção pela porta de vínculo e de regeneração de células. A juíza já devolve `None` nesse caso, mesmo quando outro vínculo cobre a data. A porta de vínculo já trata a sobreposição na origem ao reescrever a linha do tempo. Isso aplica a MENOS-E-MAIS ao passivo cadastral e deixa a migração de A1/A6 no leitor que ainda precisa dela. **Vigia, dono Code do instrumento**, fica na linha existente, com pouso próprio depois do produto. `CLAUDE.md:175` `app/escala/alimentacao.py:281` `app/colaboradores/services/vinculo.py:754` `app/ponto/portas/celula.py:139` `app/docs/BACKLOG.md:1811` `app/docs/CORTES.md:50`

### Quanto afeta

**Hoje, colaboradores distintos e colab-dias com sobreposição ou geradora vencida: [nao verificado].** O corte registra **303 sobreposições**, todas com célula, e **zero casos de crédito duplo** naquela sonda da PAR. O dossiê relata **122 colabs / 4.581 dias** no Esmeril e **41 / 610** no vigia com **outro vínculo** na janela. Essas são contagens de exposição à régua escolhida. O arquivo da sonda `x_medida.txt:3` está [nao verificado] na cópia. `app/docs/CORTES.md:702` `app/docs/BACKLOG.md:1551`

1. Fixar a data de referência. Contar o dia de hoje em uma linha e a janela efetiva da lavra em outra, pois ela termina ontem. Para impacto financeiro, usar o universo e a janela da folha por competência. `app/colaboradores/queries.py:50` `app/ponto/services/esmeril_espelho.py:53` `app/ponto/services/esmeril_espelho.py:231` `app/ponto/janelas.py:66`
2. Carregar células e vínculos em lote, incluindo as geradoras da própria janela via `mais=`. Por pessoa e data, contar **sobreposição** quando dois ou mais vínculos passam em `vinculo_cobre_a_data`. Contar **geradora vencida** quando a geradora carregada terminou antes da data e `vinculo_do_dia` devolve `None`. Registrar geradora ausente da carga e falta de vigência em linhas próprias. Deduplicar colaboradores e pares `(colab, dia)` em cada classe e na união. `app/escala/alimentacao.py:54` `app/escala/alimentacao.py:150` `app/escala/alimentacao.py:213` `app/escala/alimentacao.py:281`
3. Pela porta real, em leitura, medir por competência os sinais A1/A6 alterados e os minutos ou rubricas afetados, incluindo DSR e eventual divergência do exportado. Conferir os rótulos por causa no universo inteiro e na competência anterior. **Abaixo de 10 colabs e sem dinheiro errado já exportado**, a saída do achado é aviso ou lista ao DP. A decisão de escopo acima mantém a apuração da folha fora desta obra. A abertura do construtor fica pendente dessa medida e da conferência do Code. `app/docs/LEIS.md:61` `app/docs/LEIS.md:159` `app/docs/CORTES.md:703` `app/docs/CORTES.md:710` `CLAUDE.md:215`

Identidade Git da cópia, execução independente da suíte e ocorrência em produção dos dois bloqueios da c6 [nao verificado]. [nao verificado]

## 17/12 19:46 · sessao c5ba56ac27a7 · RECALCULO-APAGA-APROVACAO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: comprovar os REDs de C2–C4 contra o serviço integral da base | onde: app/ponto/tests/test_recalculo_apaga_aprovacao.py:214

### 0. Bloqueios da c2

- **Escrita na competência errada ou diária sem mensal — curado em competência aberta.** Refeito pela leitura: o recálculo lê dezembro e outra transação exclui a linha ou move a mesma PK para novembro. O `UPDATE` agora exige PK, colaborador, mês e ano. Nos dois casos afeta zero linhas e levanta antes da lavra de `DiaPago`. Na aprovação individual, a mesma troca faz `linha.get()` levantar `DoesNotExist`. Se a identidade ainda existe e já foi aprovada, o `UPDATE` afeta zero e a aprovação devolve o `ValueError` previsto. C9, C10 e C11 montam esses contraexemplos. `app/ponto/services/fechamento.py:1386` · `app/ponto/services/fechamento.py:1421` · `app/ponto/services/fechamento.py:1624` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:319` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:331` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:343`
- **REDs de C2–C4 na base — continua bloqueando a entrega.** O anexo relata 138 testes com `rc=0` na candidata e um RED parcial em que falham C9–C11. No RED integral, o `save()` antigo do recálculo repõe o carimbo em C2 e repõe também a observação em C3. Em C4, o `save()` antigo da aprovação repõe as cifras e a derivação da linha lida antes do recálculo. Os pontos de falha esperados são as comparações finais abaixo. A execução da base nessas três asserções segue [nao verificado]. `x_3_brief_c3.md:25` · `x_5_laudo_c2.md:7` · `x_9_red.txt:1` · `x_9_red.txt:2` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:214` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:232` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:251`

### 1–7 e 9. Escrita, guarda e transação

**Ordem dos commits.** Para a mesma identidade em competência aberta, o recálculo escreve cifras e derivação. A aprovação individual escreve status, autor e instante, com a condição aplicada no próprio `UPDATE`. Lote e TXT carimbam linhas ainda abertas, e só o lote fornece observação. As três reaberturas limpam o carimbo. Qualquer ordem preserva as colunas fora da escrita de cada ato. `atualizado_em` é compartilhado pelo recálculo, pela aprovação individual e pela reabertura de período. O TXT monta as rubricas a partir da apuração que leu e registra o arquivo pela própria porta. As corridas residuais estão na fila. `app/ponto/services/fechamento.py:1390` · `app/ponto/services/fechamento.py:1599` · `app/ponto/services/fechamento.py:1628` · `app/ponto/services/fechamento.py:1642` · `app/ponto/services/fechamento.py:1786` · `app/ponto/views.py:1386` · `app/folha/views.py:181` · `app/folha/views.py:215` · `app/folha/views.py:237` · `app/folha/views.py:265`

**Cobertura.** Os 28 campos calculados ou derivados do modelo estão no `UPDATE`, mais o carimbo de toque. `app/ponto/models.py:417` · `app/ponto/models.py:437` · `app/ponto/models.py:459` · `app/ponto/services/fechamento.py:1390`

| Campos conferidos | Modelo e escrita |
|---|---|
| `horas_trabalhadas`, `horas_noturnas`, `horas_extras`, `horas_extras_50`, `horas_extras_50_noturna`, `horas_extras_100`, `horas_extras_100_feriado`, `horas_extras_100_noturna`, `horas_folga_trabalhada`, `horas_atraso`, `horas_saida_antecipada`, `horas_falta`, `horas_intra_indenizada` | `app/ponto/models.py:417` · `app/ponto/services/fechamento.py:1392` |
| `turnos_abertos`, `inconsistencias`, `semanas_dsr_ok`, `semanas_dsr_perdido`, `horas_reflexo_dsr`, `saldo_banco_horas` | `app/ponto/models.py:435` · `app/ponto/models.py:471` · `app/ponto/services/fechamento.py:1405` |
| `minutos_previstos`, `dias_previstos`, `dias_incertos`, `minutos_abonados`, `minutos_realizados`, `motivos_espelho`, `causa_espelho`, `previsto_em`, `derivado_em` | `app/ponto/models.py:438` · `app/ponto/models.py:457` · `app/ponto/models.py:470` · `app/ponto/services/fechamento.py:1411` |
| `atualizado_em` é explícito. PK, colaborador, mês, ano, `criado_em`, status, autor, instante da aprovação e observação ficam fora do `SET`. | `app/ponto/models.py:410` · `app/ponto/models.py:477` · `app/ponto/services/fechamento.py:1387` |

**Criação e erro.** O `get_or_create` insere a linha aberta com defaults e chave única. O mesmo `atomic` completa a linha e lavra `DiaPago` `motor`. Uma falha no `motor` marca rollback do conjunto. No caso de zero linhas mensais, o `RuntimeError` sai do `atomic` antes da diária e antes de incrementar `processados`. O `except` por colaborador registra o erro e continua a empresa. No botão, o usuário recebe o toast de sucesso com a contagem efetiva, inclusive zero, sem o motivo individual. Com `propagar_falha=True`, o serviço relança um `RuntimeError` encadeado ao original e interrompe a chamada. `app/ponto/models.py:415` · `app/ponto/models.py:483` · `app/ponto/models.py:490` · `app/ponto/services/fechamento.py:1077` · `app/ponto/services/fechamento.py:1171` · `app/ponto/services/fechamento.py:1421` · `app/ponto/services/fechamento.py:1473` · `app/ponto/services/fechamento.py:1534` · `app/ponto/services/fechamento.py:1539` · `app/ponto/views.py:1276` · `app/core/respostas.py:148`

**Entregue e guardada.** Com a vigência estável, o recorte conserva os dois caminhos da exportada fora da guarda: `save()` integral se o mensal foi lido aberto, `UPDATE` por PK nos demais estados. A Pauta própria continua dispensando o aviso do recálculo sem mudar essa escolha. Na 09/2026 entregue, a guarda pula a escrita antes do mensal e das diárias, com reconferência quando adquire a trava da empresa. C8 compara mensal inteiro e diárias. A proteção é do recálculo. Fora da guarda, a entregue ainda admite relavratura pelo fluxo anterior. `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:731` · `app/ponto/services/fechamento.py:834` · `app/ponto/services/fechamento.py:1085` · `app/ponto/services/fechamento.py:1100` · `app/ponto/services/fechamento.py:1159` · `app/ponto/services/fechamento.py:1363` · `app/ponto/services/fechamento.py:1386` · `app/ponto/services/fechamento.py:1531` · `app/ponto/portas/regen_exportada.py:274` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:299`

**Censo de `save()` e consumidores.** Na operação, há dois `save()` integrais no ramo entregue, recálculo e aprovação individual, e um parcial na reabertura. A criação indireta fica nos dois `get_or_create`. Os dois scripts de restauração gravam `VALOR` por `update_fields`. Os demais `save()` diretos encontrados são testes. `app/ponto/services/fechamento.py:1165` · `app/ponto/services/fechamento.py:1171` · `app/ponto/services/fechamento.py:1370` · `app/ponto/services/fechamento.py:1621` · `app/ponto/services/fechamento.py:1652` · `bin/restore_o263_comp10.py:50` · `bin/restore_relavratura_10_2026.py:81` · `app/ponto/tests/test_ferias_dia21.py:154` · `app/ponto/tests/test_disputa_sinaliza.py:115` · `app/ponto/tests/test_retrato_exportada.py:231` · `app/folha/tests/test_isento_cargo_export.py:67` · `app/folha/tests/test_isento_cargo_export.py:74` · `app/folha/tests/test_cadastro_zero_com_batida.py:157` · `app/relatorios/tests/test_s3_cartao_le_dia_pago.py:436`

A view descarta o retorno de `aprovar()` e usa o nome do colaborador da instância recebida. Os testes chamadores consultam o marco no banco ou fazem `refresh_from_db()`. A aprovação individual termina na resposta. As trilhas de reabertura e TXT têm chamadas próprias. A view deixa passar o `DoesNotExist` da aprovação concorrente, como C11 exige, sem toast de recusa nesse caminho. `app/ponto/views.py:1477` · `app/ponto/views.py:1539` · `app/folha/views.py:223` · `app/ponto/tests/test_marco_da_competencia.py:41` · `app/ponto/tests/test_marco_da_competencia.py:54` · `app/folha/tests/test_porta_folha.py:63` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:348`

O `save()` do modelo verifica dupla aprovação e chama `super().save()`, sem `full_clean()` próprio. Os `UPDATE`s novos repõem `atualizado_em` explicitamente e a criação mantém `auto_now_add`. A busca na árvore não encontrou receptor de `pre_save` ou `post_save` do mensal nem histórico dependente desse `save()`. Gatilhos ou receptores instalados no ambiente ficam [nao verificado]. `app/ponto/models.py:483` · `app/ponto/models.py:497` · `app/ponto/apps.py:7` · `app/ponto/services/fechamento.py:1391` · `app/ponto/services/fechamento.py:1629`

### 8. Provas e fila

Para os mutantes da entrega, descartar a contagem faz C9 e C10 cobrarem zero processados no toast. Filtrar o recálculo só pela PK faz C10 atualizar novembro e cair no mesmo toast. Filtrar a aprovação só pela PK faz C11 deixar de receber `DoesNotExist`. Retirar `previsto_em` mantém o valor antigo da semente e cai na comparação nova de C4. No RED integral, C9 e C10 também devem cair na contagem e C11 na exceção. As asserções exatas dessas execuções seguem [nao verificado]. C1, C5, C6, C7 e C8 verificam criação, segunda aprovação, reabertura, veto e guarda. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:67` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:90` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:196` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:248` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:253` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:271` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:288` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:299` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:319` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:348`

Os dublês da c3 mantêm as asserções anteriores. O filtro devolve zero quando a identidade diverge e ainda rejeita colunas inexistentes. C11 sem banco parte de um turno gravado para exigir a transição a zero, e C15N usa o valor anterior da própria competência. Na c4, cada chave do dublê de feriado ganha sua linha e PK. O novo teste falharia com o dublê fixo da c3 já ao comparar a identidade da segunda pessoa. `app/ponto/tests/test_razao_sobra_fechamento.py:28` · `app/ponto/tests/test_razao_sobra_fechamento.py:157` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:551` · `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:149` · `app/ponto/tests/test_feriado_um_juiz.py:290` · `app/ponto/tests/test_feriado_um_juiz.py:340` · `app/ponto/tests/test_feriado_um_juiz.py:630`

1. **Corridas da entregue.** Um recálculo que leu o mensal aberto pode repor carimbo ou observação pelo `save()` integral. Uma aprovação individual que leu antes do recálculo pode repor cifras e derivação pelo mesmo mecanismo. Fora da guarda, um TXT também pode confirmar depois da foto de `_exportadas` e antes da lavra, que então segue sem a Pauta de exportada. São caminhos que já existiam na base. `app/ponto/services/fechamento.py:731` · `app/ponto/services/fechamento.py:1370` · `app/ponto/services/fechamento.py:1531` · `app/ponto/services/fechamento.py:1621` · `app/folha/views.py:265`
2. **Decisões entre leitura e escrita.** Uma reabertura individual atrasada pode limpar a aprovação posterior a outra reabertura. Lote e TXT contam antes do `UPDATE`, então a resposta ou a trilha pode contar linhas que outro ato já aprovou. O lote também escreve pelas PKs escolhidas sem reconferir mês e ano. Esses caminhos já existiam na base. `app/ponto/views.py:1384` · `app/ponto/views.py:1465` · `app/ponto/services/fechamento.py:1652` · `app/folha/views.py:219`
3. **Dois recálculos.** O `UPDATE` mensal serializa a publicação da mesma linha antes de substituir as diárias `motor`. Duas passadas bem-sucedidas deixam o mensal e as diárias `motor` da última escrita, com o mesmo resultado de entrada. A apuração começa antes da trava, então uma apuração mais antiga pode publicar por último. O oráculo pode conservar a versão anterior se seu savepoint falhar. O teste de soma confere rubricas a duas casas em uma passada. Dois recálculos concorrentes em execução ficam [nao verificado]. `app/ponto/services/fechamento.py:965` · `app/ponto/services/fechamento.py:1390` · `app/ponto/services/fechamento.py:1435` · `app/ponto/services/fechamento.py:1485` · `app/ponto/services/dia_pago.py:393` · `app/ponto/tests/test_dia_pago_soma.py:78`
4. **Limites dos testes.** A corrida é real no desenho: `TransactionTestCase` em PostgreSQL, espera após leitura real, dois PIDs distintos e liberação do atrasado depois que o primeiro retornou a autocommit fora do `atomic`. As barreiras têm 30 s, a espera de lock 8 s e o SQL 20 s. `wait()` e o encerramento do executor podem segurar a suíte se um worker travar fora desses limites. Sob `--parallel`, um worker atrasado também pode estourar a barreira. Remover só `ano` ou `colaborador_id` do filtro de produção sobreviveria aos casos novos de troca, que variam apenas o mês. O teste de isolamento da c4 chama o dublê diretamente. Execução com `--parallel` e desses mutantes fica [nao verificado]. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:26` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:118` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:139` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:162` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:176` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:315` · `app/ponto/tests/test_feriado_um_juiz.py:615`

Revisão estática em série, somente leitura. Identidade Git do SHA na cópia sem `.git`, incidência em produção e impacto em dinheiro entregue ficam [nao verificado].

## 17/12 19:43 · sessao 4a11799a4aa5 · REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | proximo: preservar as pontas da jornada e restringir previsto e DSR aos dias atribuídos | onde: app/ponto/services/fechamento.py:349

Os dois bloqueios da c5 estão curados. A c6 ainda pode perder uma jornada que tem dono e gravar DSR errado quando os dias de uma fatia têm um buraco interno. São contraexemplos pelo código. Ocorrência em produção, execução independente da suíte e identidade Git do hash [nao verificado]. `app/ponto/services/fechamento.py:240`, `app/ponto/services/fechamento.py:349`, `app/ponto/services/fechamento.py:899`, `app/ponto/services/esmeril_espelho.py:224`

## BLOQUEIO

1. **Uma saída em dia sem dono pode sumir da jornada da véspera.** Monte 09–11/11 com A vigente nos três dias, células de A em 09 e 11, e célula de geradora vencida em 10. Marque só `09 19:00 E` e `10 07:00 S`, nos marcos do plantão. Na main, A era a única vigência que cobria 10 e a fatia recebia as duas pontas. Na c6, A fica com `{09, 11}`. O dia 10 fica dentro de `min…max`, de modo que o filtro elimina a saída antes do motor. A entrada de 09 fica aberta, com zero minuto do par. O O85 pode reler as duas batidas, mas credita pela data civil da **entrada**, 09, que está fora do conjunto órfão `{10}`. Perdem-se as 12 h do par sem pausa e o respectivo noturno. O espelho também recebe o período sem a saída. `x_1_diff.patch`, hunk da main em `app/ponto/services/fechamento.py:276`; `app/escala/alimentacao.py:286`, `app/ponto/services/fechamento.py:281`, `app/ponto/services/fechamento.py:349`, `app/ponto/motor_calculo_v2.py:3044`, `app/ponto/motor_calculo_v2.py:3058`, `app/ponto/services/fechamento.py:965`, `app/ponto/services/fechamento.py:1007`, `app/ponto/services/espelho.py:1214`

2. **O previsto recoloca o dia sem dono no DSR da folha.** Em outra fixture, A tem jornadas diurnas fechadas na segunda, terça e quarta, e folga na quinta. Segunda, quarta e quinta têm célula de A. Terça tem célula `trabalha=True` de geradora vencida. Fixe 60 min de HE computável na segunda, sem feriado nem ausência. Na main, a vigência única de A recolhia a terça. A semana tinha três dias trabalhados e um repouso no recorte, com `1/3 h` de reflexo. Na c6, a terça sai dos períodos de A, mas `_montar_motor` percorre segunda a quinta e `eh_dia_trabalho` lê `cel.trabalha=True`. A mesma terça entra como falta do motor e derruba o DSR. O O85 pode devolver as horas simples da terça, enquanto o reflexo gravado cai para zero. A rubrica de **falta descontada** vem do mapa de ausências e, nesta fixture, fica em zero. O reflexo chega ao mensal e ao ajuste do `DiaPago`. `x_1_diff.patch`, hunk da main em `app/ponto/services/fechamento.py:276`; `app/ponto/services/fechamento.py:899`, `app/escala/models.py:1226`, `app/ponto/motor_calculo_v2.py:2888`, `app/ponto/motor_calculo_v2.py:2926`, `app/ponto/services/fechamento.py:1094`, `app/ponto/services/fechamento.py:1362`, `app/ponto/services/dia_pago.py:383`

Os dois efeitos alcançam o recálculo que grava. A guarda explícita cobre `09/2026` nas empresas cuja entrega aciona a guarda. Nas demais competências exportadas, há caminho de recálculo com atualização do mensal e do `DiaPago` e trilha para o DP. Alteração efetiva de competência exportada [nao verificado]. `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:685`, `app/ponto/services/fechamento.py:1036`, `app/ponto/services/fechamento.py:1343`, `app/ponto/services/fechamento.py:1385`, `app/ponto/services/fechamento.py:1480`

## Os dois contraexemplos da c5

- **Dupla apuração curada.** Em 09 e 10/11, com dois vínculos 6x1 ativos, uma célula sem geradora e dois pares de 08h–17h, a c5 entregava os dois dias às duas fatias. Eram quatro períodos, 2.160 min e A6 com quatro ocorrências em dois dias. A c6 entrega os dois dias ao ativo mais recente, pula a outra fatia e compõe dois períodos, 1.080 min e A6 ausente. O controle do vínculo inativo citado só no pad também fecha: ele fica fora dos candidatos da janela, e o par de 08h–10h continua sem período. `x_4_laudo_c5.md:5`, `app/escala/alimentacao.py:150`, `app/escala/alimentacao.py:298`, `app/ponto/services/fechamento.py:240`, `app/ponto/services/fechamento.py:281`, `app/ponto/services/esmeril_espelho.py:87`, `app/ponto/tests/test_esmeril_regua_por_dia.py:172`, `app/ponto/tests/test_esmeril_regua_por_dia.py:266`
- **Falha na borda curada.** Na janela de 09–13/11, a primeira fatia acumula três ocorrências de A1. A carga de 14/11, `fim+1`, levanta o `OSError` ao preparar a segunda. A c6 deixa sair a mesma exceção antes de `gravar_lavra` e antes de abrir o caminho do arquivo. Se a exceção sai de `calcular_mes`, o Esmeril emite um `WARNING` com ID, janela e classe da causa, e entrega os demais sinais, incluindo A5 no controle. `app/ponto/services/fechamento.py:269`, `app/ponto/services/fechamento.py:365`, `app/ponto/services/esmeril_espelho.py:213`, `app/ponto/services/esmeril_espelho.py:371`, `app/ponto/tests/test_esmeril_regua_por_dia.py:339`, `app/ponto/tests/test_esmeril_regua_por_dia.py:377`

## Dia, número e chamador

Uma troca limpa no meio do mês, com A encerrando no dia 11 e B começando no dia 12, conserva a divisão na folha e no espelho. No Esmeril da main, o vínculo do fim respondia pelos dois lados. Na c6, os dias 09–11 usam A e a CCT do início da sua fatia, e os dias a partir de 12 usam B. Se houver sobreposição, a geradora válida vence. Sem geradora, vence o ativo mais recente que cobre a data, inclusive com `data_fim=None`. O encerrado ainda pode responder até seu último dia, inclusive. O inativo sem fim só entra como dono pela geradora expressa que passa pelo ramo da célula. Geradora vencida ou ausente da carga deixa o dia sem dono, inclusive quando outra vigência o cobre. `x_1_diff.patch`, hunk da main em `app/ponto/services/esmeril_espelho.py:157`; `app/escala/alimentacao.py:213`, `app/escala/alimentacao.py:286`, `app/ponto/services/fechamento.py:281`, `app/ponto/services/esmeril_espelho.py:195`, `app/ponto/services/esmeril_espelho.py:207`, `app/ponto/tests/test_esmeril_regua_por_dia.py:212`, `app/ponto/tests/test_esmeril_regua_por_dia.py:236`

| Chamador | O que muda |
|---|---|
| **Fechamento da folha** | Na sobreposição do RED, perde a segunda cópia dos 1.080 min. Saem também as rubricas que aquela cópia gerava. Num dia civil isolado que perde dono, o O85 pode manter as horas simples e tirar HE e noturno da apuração normal. DSR e faltas do motor seguem os recortes das fatias, com a regressão demonstrada acima. A falta descontada segue o mapa de ausências. `app/ponto/services/fechamento.py:922`, `app/ponto/services/fechamento.py:965`, `app/ponto/services/fechamento.py:1094`, `app/ponto/services/fechamento.py:1145`, `app/ponto/services/fechamento.py:1181` |
| **Autoridade do espelho** | Recebe a mesma troca de dono e perde os períodos do buraco. Com candidatos e zero fatias, devolve o composto vazio. Sem candidatos, usa o motor avulso sobre as batidas. A tela e o cartão podem mostrar as marcações, e a linha de pagamento lê `DiaPago`. A saída do motor também alimenta abertos, furos e recortes de HE. `app/ponto/services/espelho.py:394`, `app/ponto/services/espelho.py:798`, `app/ponto/services/espelho.py:842`, `app/ponto/services/espelho.py:1212`, `app/ponto/services/espelho.py:1229` |
| **Esmeril** | Publica A1 e A6 a partir dos períodos normais compostos. No teste intermitente, os três pares de 340 min ficam no vínculo antigo, sem A1 de atraso ou antecipada inventada e sem `periodos_ft`. O motor intermitente mantém horas e noturno. LIMBO é uma classificação do vínculo consultado para A11 no fim, e a propriedade dos dias continua vindo da vigência e da célula. A lavra da frota exige cobertura hoje. O diagnóstico individual pode chegar a um vínculo encerrado que cobria parte da janela. `app/ponto/services/esmeril_espelho.py:118`, `app/ponto/services/esmeril_espelho.py:232`, `app/ponto/services/esmeril_espelho.py:244`, `app/ponto/tests/test_esmeril_regua_por_dia.py:428`, `app/ponto/motor_calculo_v2.py:3868`, `app/colaboradores/queries.py:63` |

Pelo espelho, a porta do TXT compara horas trabalhadas por jornada com o `DiaPago`. A autorização de HE e `aplicar_09_he_intra` recebem as rubricas recalculadas, inclusive reflexo e banco. `diff_calculador` e `diff_janela_he` também recebem a apuração alterada. O delta de cada execução em pessoas reais [nao verificado]. `app/folha/porta_export.py:77`, `app/folha/porta_export.py:107`, `app/ponto/services/autorizacao_he_periodo.py:72`, `app/ponto/services/autorizacao_he_periodo.py:96`, `app/ponto/management/commands/aplicar_09_he_intra.py:87`, `app/ponto/management/commands/diff_calculador.py:148`, `app/ponto/management/commands/diff_janela_he.py:59`

**Batida sem dono.** Com candidatos, um par isolado de 10h–12h recuperado pelo O85 dá 2 h simples no mensal e o detalhe `o85_dia_sem_vinculo_min` no `DiaPago`. Sem candidato, a folha pula o O85. No Esmeril, o par fica fora de A1/A6 e o buraco, por si só, não gera assinatura. A5 lê órfãs da ata. Na main, um buraco já reconhecido tinha o mesmo tratamento na folha. Já uma célula vencida podia cair na fatia da vigência única e render as rubricas dessa escala. O motor único do Esmeril também podia incluir o dia se houvesse vínculo resolvido no fim. `app/ponto/services/fechamento.py:960`, `app/ponto/services/fechamento.py:1007`, `app/ponto/services/dia_pago.py:300`, `app/ponto/services/esmeril_espelho.py:159`, `app/ponto/services/esmeril_espelho.py:232`, `x_1_diff.patch`, hunks da main em `app/ponto/services/fechamento.py:276` e `app/ponto/services/esmeril_espelho.py:157`

**Meia-noite.** Na virada coberta pelos testes, o plantão de 19h–07h com pausa de 60 min entra uma vez, com 660 min no vínculo da véspera. No outro caso, `00h–04h` pertence à jornada da véspera e `09h–13h` à do dia, 240 min em cada janela, com as pontas conferidas. `donos_dos_turnos` é o cache local dos julgamentos de borda. O primeiro bloqueio mostra o limite dessa prova: se a saída cair num buraco interno, podem entrar zero pares fechados. `app/ponto/tests/test_esmeril_regua_por_dia.py:247`, `app/ponto/tests/test_esmeril_regua_por_dia.py:279`, `app/ponto/services/fechamento.py:265`, `app/ponto/services/fechamento.py:309`, `app/ponto/motor_calculo_v2.py:2678`

## Custo e falha de carga

- **Folha.** São **zero consultas novas para decidir o dono de cada data**. A decisão usa os candidatos e as células em memória. O total por pessoa pode mudar com as fatias que rodam. Cada borda externa efetivamente consultada custa 1–2 consultas de vínculos, mais uma de célula se faltar a carga. Um novo acionamento do O85 relê as batidas e monta outro motor. `app/escala/alimentacao.py:148`, `app/escala/alimentacao.py:286`, `app/ponto/services/fechamento.py:240`, `app/ponto/services/fechamento.py:269`, `app/ponto/services/fechamento.py:982`
- **Lavra da frota, contra a main.** No caminho comum em que os dois lados chegam ao motor e nenhuma geradora exige a consulta suplementar, há **+1 consulta de carga fixa por pessoa**. Saem as duas do segundo carregamento do vínculo do fim, entram uma de vínculos da janela e duas da carga de feriados. Batidas e ausências já eram carregadas. Somam-se **0–4** consultas nas duas bordas e **uma consulta do switch CCT por motor adicional**. Com a CCT ligada há também a resolução do cadastro por motor. O feriado injetado evita consultas avulsas do motor, e as folgas continuam sob demanda. O saldo total de SQL por pessoa e o custo na frota [nao verificado]. `x_1_diff.patch`, hunk da main em `app/ponto/services/esmeril_espelho.py:157`; `app/escala/alimentacao.py:301`, `app/ponto/services/esmeril_espelho.py:195`, `app/core/feriados.py:150`, `app/core/regua_cct.py:323`, `app/core/regua_cct.py:444`, `app/ponto/motor_calculo_v2.py:1085`, `app/escala/models.py:1425`
- **Uma pessoa pode abortar toda a lavra nova.** O laço da frota deixa a exceção sair antes de publicar. Isso alcança `esmeril_espelho --apply` das 08:52. `pautas_do_esmeril` das 09:05 declara essa dependência. A API de anomalias com `termo` também deixa a falha sair da requisição individual. O copiloto a traduz em `core_indisponivel`. Consulta da frota, Cadastro x Realidade e PDF leem o snapshot publicado. A folha usa `so_escala` na decisão de 100% e sai antes das cargas novas do Esmeril. Uma exceção do **apurador da própria folha** já ficava antes do `try` por colaborador e pode encerrar aquele recálculo. `app/ponto/services/esmeril_espelho.py:135`, `app/ponto/services/esmeril_espelho.py:278`, `app/ponto/services/esmeril_espelho.py:371`, `app/config/crons.py:694`, `app/ponto/management/commands/esmeril_espelho.py:17`, `app/api/views_mensageria.py:1810`, `app/api/views_mensageria.py:1825`, `mensageria/nucleo/ferramentas.py:1047`, `app/escala/views.py:526`, `app/escala/services/cadastro_realidade.py:1060`, `app/escala/services/escala_certa.py:42`, `app/ponto/services/fechamento.py:922`, `app/ponto/services/fechamento.py:1030`

## Testes e mutantes [nao verificado]

- **Os REDs centrais têm asserções pertinentes.** Sobreposição exige PK, dois períodos e 1.080 min. Geradora exige PK, períodos e `dias_cobertos`. Borda exige a mesma exceção depois de A1 e zero chamadas de publicação. O x_9 registra 135 testes verdes na candidata e 131 no RED, com duas falhas e um **erro** no caso da geradora. A causa desse erro e a equivalência das duas listas executadas [nao verificado]. `app/ponto/tests/test_esmeril_regua_por_dia.py:172`, `app/ponto/tests/test_esmeril_regua_por_dia.py:189`, `app/ponto/tests/test_esmeril_regua_por_dia.py:377`, `x_9_red.txt:1`
- **Os outros casos cobram efeitos distintos.** Tipos diferentes e fases distintas cobram períodos e A6/A1 agregados. CCT cobra a data de montagem. Virada e buraco cobram 660 e zero minutos, respectivamente. Pad negativo cobra a lista de candidatos, enquanto o positivo confere jornada, PK e pontas do par. Feriado cobra `[240, 0]` de dobra. Folgas comparam a classificação ao método real. O caso de vínculo único é controle de 480 min e A6. Intermitente cobra classe, minutos e ausência de FT. O teste de exceção também cobra propagação das cargas de feriados e ausências e o aviso da falha de cálculo. RED individual pelo motivo certo para todos esses casos [nao verificado]. `app/ponto/tests/test_esmeril_regua_por_dia.py:212`, `app/ponto/tests/test_esmeril_regua_por_dia.py:224`, `app/ponto/tests/test_esmeril_regua_por_dia.py:236`, `app/ponto/tests/test_esmeril_regua_por_dia.py:247`, `app/ponto/tests/test_esmeril_regua_por_dia.py:257`, `app/ponto/tests/test_esmeril_regua_por_dia.py:266`, `app/ponto/tests/test_esmeril_regua_por_dia.py:279`, `app/ponto/tests/test_esmeril_regua_por_dia.py:299`, `app/ponto/tests/test_esmeril_regua_por_dia.py:317`, `app/ponto/tests/test_esmeril_regua_por_dia.py:339`, `app/ponto/tests/test_esmeril_regua_por_dia.py:417`, `app/ponto/tests/test_esmeril_regua_por_dia.py:428`
- **Os dublês deixam passar os dois bloqueios da folha.** O teste usa o motor real, mas monta a CCT por data na fixture, substitui `turnos_do_colab` por `[]` e simula cargas e métodos do vínculo na maioria dos casos. Assim, ele não exercita o previsto da folha, o crédito O85, a persistência nem a integração de A9. Faltaram REDs na porta da folha para a saída em buraco interno e para o DSR do dia órfão. Os mutantes correspondentes devem reinstalar, isoladamente, o filtro civil que corta a saída e o previsto construído pelo intervalo inteiro. Para o pad, o diff entregue combina duas mudanças. O teste negativo pode cair só pela lista de candidatos. O ensaio que desliga apenas a consulta de borda positiva é relatado, mas seu diff isolado e seu resultado [nao verificado]. `app/ponto/tests/test_esmeril_regua_por_dia.py:41`, `app/ponto/tests/test_esmeril_regua_por_dia.py:75`, `app/ponto/tests/test_esmeril_regua_por_dia.py:93`, `app/ponto/tests/test_esmeril_regua_por_dia.py:109`, `app/ponto/tests/test_esmeril_regua_por_dia.py:266`, `app/ponto/services/fechamento.py:349`, `app/ponto/services/fechamento.py:899`, `x_3_entrega.md`, mutante 3
- **A nota x_5 se sustenta quanto a m04 e c6_4.** Mover as cargas para dentro do `try`, fora do contexto de `calcular_mes`, preserva a propagação de uma exceção comum. Voltar a `except Exception` engole o `OSError` de `fim+1` e deixa o fluxo avançar para a publicação. A execução dos m02 e m03 reescritos [nao verificado]. `app/ponto/services/esmeril_espelho.py:198`, `app/ponto/services/esmeril_espelho.py:213`, `app/ponto/services/esmeril_espelho.py:224`, `app/ponto/tests/test_esmeril_regua_por_dia.py:377`, `x_5_mutantes.txt:1`

## FILA

1. A1/A6 publicam a data civil da entrada, e A6 pode contar três períodos de uma mesma data. A regra já existia na main. `app/ponto/services/esmeril_espelho.py:83`, `x_1_diff.patch`, hunk da main em `app/ponto/services/esmeril_espelho.py:157`
2. Uma janela inteira sem células sai do Esmeril antes do motor, como na main. `app/ponto/services/esmeril_espelho.py:126`, `x_1_diff.patch`, hunk da main em `app/ponto/services/esmeril_espelho.py:89`
3. O último dia do pad do Esmeril inclui as frações de segundo depois de `23:59:59`, diferença herdada em relação à folha. Efeito observado em A1/A6 [nao verificado]. `app/ponto/services/esmeril_espelho.py:199`, `app/ponto/janelas.py:12`, `x_1_diff.patch`, hunk da main em `app/ponto/services/esmeril_espelho.py:157`
4. A fábrica de CCT ainda captura internamente a falha de leitura do switch e usa a régua histórica. A c6 propaga as exceções que saem da fábrica. O fallback interno já existia. `app/core/regua_cct.py:441`, `app/ponto/services/esmeril_espelho.py:207`, `app/ponto/services/fechamento.py:300`

## 17/12 19:40 · sessao 92625dd137bb · B3-SOLTA-INSTAVEL · leitura · origem=Code

RESUMO: o selo repete 289 execuções de caso e pode confundir nomes temporários com mudança no ponto da exceção | proximo: normalizar o rastro e eliminar subprocessos auxiliares do selo | onde: bin/tests/test_b3_solta_sozinho.sh:1698,1742,1858,1890

**1. Onde gasta tempo**

- São **81 casos na cópia original, 81 controles instrumentados, 101 mutantes e 26 execuções de autoprova do executor**. Cada mutante roda só o seu caso, até o passo em que falha. Contando as chamadas das portas, `pretool-sem-tool-use-id` faz **1**, `foto-perdida` **5** (controle **6**), `retorno-descartado` **6** (controle **8**) e `arvore-abreviada` **24** (controle **26**). `bin/tests/test_b3_solta_sozinho.sh:104–138,326–345,438–447,497–516,1251–1257,1327–1335,1612–1623,1839–1892,1942,1962,1975,2119–2283`
- Cada controle instrumentado e mutante copia os arquivos de `bin/`. Cada chamada instrumentada lança um Python e **11 comandos auxiliares** para temporários, stderr e trilha. Somam-se o Python das fixtures, o Git que monta `MERGE_HEAD`, as consultas do B3 via `sh → timeout → git` e cerca de 1 s de espera deliberada no caso da trava ocupada. `bin/tests/test_b3_solta_sozinho.sh:80–95,115–133,507–510,1742–1764,1844–1858` `bin/disjuntor.py:379–386,1495–1515`
- **Tempo sem carga neste hash [nao verificado].** O registro versionado tem **302 s com load 2,59** em outra cópia e uma rodada de **332 s**, dos quais **208 s antes do primeiro mutante**. Nos anexos, `x_1` chegou às autoprovas e `x_2` cortou após o décimo mutante. `app/docs/RELATO.md:2696,5497` `x_1_ec141_porque_1936.txt:2,122–123` `x_2_ec141_porque_1928.txt:2,12–13`

**2. Por que aparece “fora do ponto do controle”**

`foto-perdida` tira a recuperação da amarra já gravada. A fixture remove a escrita do diretório inteiro, e o `PermissionError` esperado pode nascer já no `mkstemp`. `retorno-descartado` ignora o recibo de gravação no commit. Seu `ENOMEM` é fabricado pela fixture anterior, que intercepta qualquer `subprocess.run` com um argumento igual a `git` ou terminado em `/git`. As duas injeções têm escopo mais amplo que a operação que cada caso quer provar. `bin/tests/test_b3_solta_sozinho.sh:438–447,481–516,1962,1972–1975` `bin/disjuntor.py:396–411,2047–2054,4333–4338`

Há um defeito demonstrável **no rastro do selo**. O comparador exige a mesma classe, mensagem, três funções internas e o mesmo `#W` na chamada correspondente. `_norm` mascara `0x…` antes do sufixo temporário. Com isso, `.disjuntor_estado.ab0x1cdz` vira `.disjuntor_estado.ab0x*z` e escapa da máscara de oito caracteres. Isso pode mudar o caminho na mensagem do `PermissionError` ou no `#W` do `ENOMEM`, mesmo quando a origem é idêntica. A causa exata das rodadas citadas e uma falha do disjuntor nelas ficam **[nao verificado]**. `bin/tests/test_b3_solta_sozinho.sh:1654–1661,1698–1701,1710–1721,1784–1789,1816–1835`

**3. Menor cura e teto**

No próprio selo, canonicalizar os nomes temporários antes de mascarar endereços. Fixar o `EACCES` no `mkstemp` do estado, só no merge do passo 3, e o `ENOMEM` no argv de `rev-parse … ^{tree}` da prova, preservando as autoprovas de erro antes e depois da gravação de Y. Para ganhar margem, fazer a coleta de stderr e do trecho novo da trilha em um lançador Python, mantendo a porta em processo filho e preservando `END`, `#W`, os códigos de saída, os passos nomeados e a bateria integral. O tempo após essa cura, inclusive com load 9–10, fica **[nao verificado]**. `bin/tests/test_b3_solta_sozinho.sh:438–447,481–495,1698–1764,1816–1887,2237–2281` `bin/disjuntor.py:1561–1571`

Os **300 s por selo** moram em `bin/suite_impacto_host.sh`, com **420 s só para o censo**. A volta delega a esse executor, que classifica o estouro confirmado como infra, `rc 71`. O número é um limite operacional respaldado pelo aval `SELOS-LENTOS-TETO-1312-1115`. Alterá-lo para o B3 exige novo corte. A dispensa temporária anterior expirava no pouso de `SELOS-LENTOS` ou em 15/12 às 07:15. `bin/volta_intermediaria.sh:16–32` `bin/suite_impacto_host.sh:6–37` `app/docs/PROMPTS.md:3873` `app/docs/BACKLOG.md:1526` `app/docs/CORTES.md:688`

**4. Quem constrói**

O selo é **pétreo** porque nomeia `bin/disjuntor.py`. Para obra aberta depois do corte **1212-0950**, **Codex constrói após o pouso da fatia do wrapper/disjuntor**, com mão única, Opus final completo e `APROVA-DIFF`. A cópia ainda contém a recusa do wrapper, e o BACKLOG registra essa fatia como aberta. Para obra aberta antes do corte, **Opus constrói**. A data formal de abertura de `B3-SOLTA-INSTAVEL` fica **[nao verificado]**. `bin/tests/test_b3_solta_sozinho.sh:11–18` `bin/codex_pergunta.sh:293–303,353–365` `CLAUDE.md:293–305` `app/docs/BACKLOG.md:2965`

## 17/12 19:39 · sessao 268f338d7f11 · BO-[nome]-DESTRAVA · censo · origem=Code

RESUMO: achado | proximo: rodar o roteiro na sombra | onde: app/folha/retrato_folha.py:1021
Função real da gaveta `portas_e_dias_da_linha`, com os botões autorizados passados a `o_que_fazer` como na view. `app/folha/retrato_folha.py:1021` `app/colaboradores/views.py:1076` `app/colaboradores/views.py:1079` Execução na sombra, identidade com os 476 pares, minutos e efeito no TXT [nao verificado].

```python
# Uso: bin/sonda_leitura.sh --sombra <roteiro.py>. bin/sonda_leitura.sh:239
# O envelope prepara a role, o temporário e a trilha. O roteiro usa READ ONLY.
# bin/sonda_leitura.sh:136 bin/sonda_leitura.sh:216 bin/sonda_leitura.sh:248
import json
import logging
import re
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from datetime import date
from functools import lru_cache, partial
from io import StringIO
from unittest.mock import patch
from urllib.parse import parse_qs, urlsplit

from django.contrib.auth import get_user_model
from django.db import connection, transaction
from django.urls import Resolver404, resolve
from django.utils import timezone

from chamados.catalogo.motor import VIVOS
from chamados.models import ChamadoColaborador
from chamados.services.tarefa_do_dia import COLABORADOR, RESPONDER, carga_da_tarefa
from chamados.utils import pode_agir_chamado
from colaboradores.mixins import competencias_do_user
from colaboradores.models import Colaborador
from colaboradores.queries import empresas_visiveis
from colaboradores.views import _pode_abrir_porta_do_retrato, _pode_ver_retratos_na_gaveta
from core.observ import engolidos
from escala.alimentacao import vinculos_dos_dias
from escala.models import CelulaDia
from folha.export import competencia_entregue, janela_competencia, motivos_retencao_celula
from folha.fora_da_folha import DESTRAVA
from folha.models import RetratoFolha
from folha.portas_retencao import datas_da_fonte
from folha.retrato_folha import linhas_por_colab_do_retrato, o_que_fazer, portas_e_dias_da_linha
from ponto.management.commands.e6_oraculo import dono_da_divergencia
from ponto.services.fechamento import competencia_do_fato, periodo_trancado
from ponto.supra_juiz import cadastro_do_dia_carregado

ANO = 2026
MESES = (11, 12)
PERFIS = ("DP", "editor_escala")
MOTIVO = "espelho_indefinida"
NAO_VERIFICADO = "[nao verificado]"
AVISO_CADASTRAL = re.compile(
    r"\bcadastr(?:o|al)\b|\blimbo[- ]folgas\b|"
    r"\bfolgas?\b.*\b(?:sem defini|n[aã]o (?:defin|cadastr))|\bsem folga definida\b",
    re.IGNORECASE,
)


def diagnostico():
    return {
        "falhas_leitura": Counter(),
        "avisos_por_operacao": Counter(),
        "exemplos": defaultdict(lambda: defaultdict(list)),
    }


def exemplo(placar, eixo, rotulo, ids):
    amostra = placar["exemplos"][eixo][rotulo]
    if ids and len(amostra) < 5:
        amostra.append(ids)


def ler(placares, etapa, funcao, *args, **kwargs):
    # O contador dá a operação real, inclusive quando exc_info não tem classe.
    # O savepoint isola a exceção SQL que interrompe a chamada.
    # app/core/observ.py:60 app/core/observ.py:73
    antes = Counter(engolidos()["por_operacao"])
    valor, falha = None, None
    try:
        with transaction.atomic():
            valor = funcao(*args, **kwargs)
    except Exception as erro:
        falha = f"{etapa}.{type(erro).__name__}"
    avisos = Counter(engolidos()["por_operacao"]) - antes
    for placar in placares:
        placar["avisos_por_operacao"].update(avisos)
        if falha:
            placar["falhas_leitura"][falha] += 1
    return valor, falha


def contas_reais():
    # DP por setor ativo, grupo legado ou perfil explícito do colaborador.
    # Ordem por PK dentro de cada tipo de conta. Prefere uma editora distinta.
    # app/colaboradores/mixins.py:126 app/colaboradores/models.py:351
    # app/colaboradores/views.py:969 app/colaboradores/views.py:991
    perfis_dp = {"dp", "dp_rh"}
    dp, editor, editor_alternativo = None, None, None
    contas = get_user_model().objects.filter(is_active=True).select_related(
        "colaborador"
    ).order_by("is_superuser", "pk")
    for conta in contas.iterator(chunk_size=100):
        if not _pode_ver_retratos_na_gaveta(conta):
            continue
        if dp is None and (
            competencias_do_user(conta) & perfis_dp
            or conta.groups.filter(name__in=perfis_dp).exists()
            or getattr(getattr(conta, "colaborador", None), "perfil", None) in perfis_dp
        ):
            dp = conta
        if _pode_abrir_porta_do_retrato(conta, "plano_folgas"):
            if editor is None:
                editor = conta
            elif editor_alternativo is None:
                editor_alternativo = conta
        if dp and editor and (editor.pk != dp.pk or editor_alternativo):
            break
    if dp and editor and editor.pk == dp.pk and editor_alternativo:
        editor = editor_alternativo
    return {"DP": dp, "editor_escala": editor}


def retidos_da_competencia(mes, hoje):
    # A janela vigente cobre a frota visível. As datas explícitas da foto
    # também passam pelo juiz, preservando divergências após mudança do corte.
    # app/colaboradores/views.py:973 app/colaboradores/views.py:1072
    # app/folha/export.py:47 app/folha/export.py:1311 app/folha/portas_retencao.py:136
    empresas = list(empresas_visiveis().order_by("pk"))
    fotos = {
        foto.empresa_id: linhas_por_colab_do_retrato(foto)
        for foto in RetratoFolha.objects.filter(
            empresa_id__in=[empresa.pk for empresa in empresas], mes=mes, ano=ANO
        )
    }
    retidos = {}
    for empresa in empresas:
        ini, fim = janela_competencia(empresa, mes, ANO)
        linhas = fotos.get(empresa.pk, {})
        datas_foto = {
            int(cid): {date.fromisoformat(dia) for dia in datas_da_fonte(linha)}
            for cid, linha in linhas.items() if linha.get("colab")
        }
        datas_gravadas = {dia for datas in datas_foto.values() for dia in datas}
        celulas = CelulaDia.objects.filter(
            colaborador__empresa_id=empresa.pk,
            veredito="indefinida",
            data__range=(min(datas_gravadas | {ini}), max(datas_gravadas | {fim})),
        ).values_list("colaborador_id", "data")
        candidatos = defaultdict(set)
        for cid, dia in celulas:
            if ini <= dia <= fim or dia in datas_foto.get(cid, ()):
                candidatos[cid].add(dia)
        colabs = Colaborador.objects.filter(pk__in=candidatos).select_related("empresa")
        for colab in colabs.order_by("pk"):
            datas = candidatos[colab.pk]
            _, dias = motivos_retencao_celula(
                colab, min(datas), max(datas), hoje=hoje, com_dias=True
            )
            for dia in dias:
                if dia["data"] in datas and dia["motivo"] == MOTIVO:
                    retidos[colab.pk, dia["data"]] = (colab, dia, linhas.get(str(colab.pk)))
    return retidos


def filtro_cadastral(mes, hoje):
    # A referência avulsa do supra-juiz confere o filtro em lote em todo
    # o universo de indefinidas retidas, inclusive na competência anterior.
    # app/escala/alimentacao.py:346 app/escala/models.py:1380
    # app/ponto/supra_juiz.py:190 app/ponto/management/commands/e6_oraculo.py:98
    auditoria = diagnostico()
    contagens = auditoria["contagens"] = Counter({
        "indefinidas_retidas": 0, "incluidas": 0, "excluidas": 0,
        "falsos_positivos": 0, "falsos_negativos": 0, "inconclusivas": 0,
    })
    auditoria["competencia"] = f"{mes:02d}/{ANO}"
    retidos, erro = ler((auditoria,), "retencao", retidos_da_competencia, mes, hoje)
    if erro:
        return None, auditoria
    contagens["indefinidas_retidas"] = len(retidos)
    vinculos, erro = ler((auditoria,), "vinculos", vinculos_dos_dias, retidos)
    if erro:
        contagens["inconclusivas"] = len(retidos)
        return None, auditoria

    @lru_cache(maxsize=None)
    def defeito(ec, ano, mes):
        return ec.defeito_folga_nao_definida(date(ano, mes, 1))

    universo = defaultdict(list)
    for (cid, dia), (colab, retido, linha) in sorted(retidos.items()):
        ec = vinculos[cid, dia]
        ids = {"colaborador_id": cid, "celula_id": retido["celula_id"]}
        if ec is not None:
            ids["vinculo_id"] = ec.pk
        folga, falha_filtro = ler(
            (auditoria,), "defeito_folga", defeito, ec, dia.year, dia.month
        ) if ec is not None else (False, None)
        insumos, falha_ref = ler(
            (auditoria,), "cadastro_do_dia", cadastro_do_dia_carregado, cid, dia
        )
        if falha_filtro or falha_ref:
            contagens["inconclusivas"] += 1
            exemplo(auditoria, "filtro", "inconclusivas", ids)
        if falha_filtro:
            continue

        incluido = bool(folga and dono_da_divergencia(
            (), False, folga_nao_definida=folga
        ) == "CADASTRO")
        rotulo = "incluidas" if incluido else "excluidas"
        contagens[rotulo] += 1
        exemplo(auditoria, "filtro", rotulo, ids)
        if not falha_ref:
            referencia = insumos["folga_nao_definida"] and dono_da_divergencia(
                (), False, **insumos
            ) == "CADASTRO"
            if incluido != referencia:
                divergencia = "falsos_positivos" if incluido else "falsos_negativos"
                contagens[divergencia] += 1
                exemplo(auditoria, "filtro", divergencia, ids)
        if incluido:
            universo[cid].append((dia, colab, ec, linha, ids))
            # A marca lavrada é um testemunho adicional da causa no dia.
            # app/ponto/supra_juiz.py:408 app/ponto/supra_juiz.py:434
            if "PREVISTO_COM_DIA_INDEFINIDO" in retido["protestos"]:
                contagens["incluidas_com_protesto_de_indefinicao"] += 1
            if "PARCIAL_SEM_PERIODO" in retido["protestos"]:
                contagens["incluidas_com_protesto_de_ausencia_parcial"] += 1
    return universo, auditoria


def limbos_vivos(colaborador_ids):
    # Mesmo tipo e estados de pais_limbo_vivos. Preserva todos os pais vivos
    # para conferir o PK da URL e o vínculo daquela data.
    # app/chamados/services/limbo_folgas.py:214 app/chamados/catalogo/motor.py:24
    # app/ponto/management/commands/detectar_ausencias.py:224
    por_colab = defaultdict(dict)
    for chamado in ChamadoColaborador.objects.filter(
        colaborador_id__in=colaborador_ids,
        modulo_origem="sem_previsao_escala",
        subcategoria="folga_nao_definida",
        status_local__in=VIVOS,
    ).order_by("pk"):
        por_colab[chamado.colaborador_id][chamado.pk] = chamado
    return por_colab


def limbo_da_url(porta, colab, mesmos, usuario):
    # A data vem do botão. A autorização usa os portões da tela e do chamado.
    # app/colaboradores/views.py:982 app/chamados/utils.py:68
    # app/chamados/views.py:344 app/chamados/views.py:356
    # app/templates/chamados/painel_gestao.html:475
    tela = porta["tela"]
    if tela not in {"chamado", "central_chamados"}:
        return None
    if not _pode_abrir_porta_do_retrato(usuario, tela):
        return None
    try:
        url = urlsplit(porta["href"])
        if url.scheme or url.netloc or not url.path.startswith("/"):
            return None
        rota = resolve(url.path)
    except (ValueError, Resolver404):
        return None
    if rota.view_name in {"chamados:painel_chamado_turno", "chamados:detalhe_local"}:
        chamado = mesmos.get(rota.kwargs.get("chamado_id"))
        if chamado and rota.view_name == "chamados:detalhe_local" and chamado.ticket_id_glpi is not None:
            return None
    elif rota.view_name in {"chamados:painel_gestao", "chamados:lista"}:
        consulta = parse_qs(url.query)
        if consulta.get("colab_id") != [str(colab.pk)]:
            return None
        chamado = next(
            (ch for pk, ch in mesmos.items() if consulta.get("chamado_id") == [str(pk)]),
            None,
        )
    else:
        return None
    return chamado.pk if chamado and pode_agir_chamado(usuario, chamado) else None


def gaveta(linha, colab, usuario, agora):
    # Mesma chamada da view, com botões habilitados e reutilizados no resumo.
    # app/colaboradores/views.py:1074 app/colaboradores/views.py:1076
    if linha is None:
        return {}, {}, "", []
    portas, estados = portas_e_dias_da_linha(
        linha, colab=colab, agora=agora, usuario=usuario,
        pode_abrir=partial(_pode_abrir_porta_do_retrato, usuario),
    )
    resumo = {item["chave"]: item for item in o_que_fazer(
        linha, hoje=agora.date(), portas_visiveis=portas
    )}
    por_data = defaultdict(list)
    for porta in portas:
        if porta.get("data"):
            por_data[porta["data"]].append(porta)
    return por_data, estados, resumo["destrava"]["valor"], resumo["motivo"].get("motivos_diarios", [])


def mostra_aviso_cadastral(iso, botoes, estado, motivos):
    # Conta texto cadastral exibido com a data. O botão genérico do Plano,
    # o rótulo mensal e a existência do chamado têm medidas próprias.
    # app/folha/retrato_folha.py:101 app/templates/folha/_retrato_o_que_fazer.html:37
    # app/templates/folha/_retrato_o_que_fazer.html:87 app/templates/folha/_retrato_o_que_fazer.html:92
    textos = [estado.get("rotulo") or ""]
    textos.extend(
        f"{p.get('motivo') or ''} {p['rotulo']}" for p in botoes if p["tela"] != "c5"
    )
    for motivo in motivos:
        rotulo, _, datas = motivo.partition(": ")
        if iso in datas.split(", "):
            textos.append(rotulo)
    return any(AVISO_CADASTRAL.search(texto) for texto in textos)


@lru_cache(maxsize=None)
def guardas(empresa_id, mes, ano):
    return bool(periodo_trancado(empresa_id, mes, ano)), competencia_entregue(empresa_id, mes, ano)


def situacao_competencia(colab, dia, mes_foto):
    # Tranca vigente e entrega da competência real do fato.
    # app/ponto/services/fechamento.py:1770 app/ponto/services/fechamento.py:1926
    # app/folha/export.py:668
    comp = competencia_do_fato(colab, dia)
    trancada, entregue = guardas(colab.empresa_id, *comp)
    if comp != (mes_foto, ANO):
        return "competencia_divergente"
    if trancada:
        return "competencia_trancada"
    if entregue:
        return "competencia_entregue"
    return "livre"


def c19(carga, colab, dia):
    # RESPONDER vem da instância da data, inclusive quando falta porta no app.
    # app/chamados/services/tarefa_do_dia.py:798 app/chamados/services/tarefa_do_dia.py:814
    tarefa = carga.tarefa(colab, dia)
    if tarefa["nao_sei"]:
        return "inconclusiva"
    responde = any(
        acao["acao"] == RESPONDER and acao["de"] == COLABORADOR
        for instancia in tarefa["instancias"] for acao in instancia["acoes"]
    )
    return "resposta_devida" if responde else "sem_resposta_devida"


def placar_novo(mes, perfil):
    return dict(
        diagnostico(), competencia=f"{mes:02d}/{ANO}", perfil=perfil,
        conta_pk=NAO_VERIFICADO, universo=NAO_VERIFICADO, colaboradores=NAO_VERIFICADO,
        a=0, b=0, outros=Counter(), plano_folgas=0, limbo=Counter(),
        estado_diario=Counter(), c19=Counter(), guardas=Counter(),
        aviso_B=Counter({"com_aviso": 0, "sem_aviso": 0, "inconclusiva": 0}),
        colaboradores_por_aviso_B=Counter(),
        filtro_causal=NAO_VERIFICADO, filtro_competencia_anterior=NAO_VERIFICADO,
        identidade_com_dossie=NAO_VERIFICADO, minutos=NAO_VERIFICADO,
        efeito_no_export=NAO_VERIFICADO,
    )


def contar(placar, eixo, rotulo, ids):
    placar[eixo][rotulo] += 1
    exemplo(placar, eixo, rotulo, ids)


def medir_competencia(mes, universo, usuarios, saida, agora):
    todos = tuple(saida.values())
    for placar in todos:
        placar["universo"] = sum(map(len, universo.values()))
        placar["colaboradores"] = len(universo)
    pais, falha_pais = ler(todos, "limbos_vivos", limbos_vivos, universo)
    pessoas_aviso = defaultdict(set)

    for cid, dias in universo.items():
        _, colab, _, linha, _ = dias[0]
        pais_colab = pais.get(cid, {}) if pais is not None else {}
        perfis_ativos = [saida[p] for p in PERFIS if usuarios.get(p)]
        leituras, tarefas, situacoes = {}, {}, {}
        if perfis_ativos:
            carga, _ = ler(
                perfis_ativos, "carga_c19", carga_da_tarefa, [colab],
                dias[0][0], dias[-1][0], agora,
            )
            for dia, _, _, _, _ in dias:
                tarefas[dia] = ler(perfis_ativos, "c19", c19, carga, colab, dia)[0] if carga else None
                situacoes[dia] = ler(
                    perfis_ativos, "guardas", situacao_competencia, colab, dia, mes
                )[0]
            for perfil in PERFIS:
                if usuarios.get(perfil):
                    leituras[perfil] = ler(
                        (saida[perfil],), "gaveta", gaveta, linha, colab, usuarios[perfil], agora
                    )[0]

        for dia, _, ec, _, ids in dias:
            mesmos = {
                pk: ch for pk, ch in pais_colab.items()
                if str((ch.contexto_json or {}).get("escala_id")) == str(ec.pk)
            }
            limbo = (
                "inconclusiva" if falha_pais else "mesmo_vinculo" if mesmos
                else "outro_vinculo" if pais_colab else "sem_limbo"
            )
            iso = dia.isoformat()
            for perfil, placar in saida.items():
                usuario = usuarios.get(perfil)
                leitura = leituras.get(perfil)
                tarefa = tarefas.get(dia)
                guarda = situacoes.get(dia)
                contar(placar, "limbo", limbo, ids)
                contar(placar, "c19", tarefa or "inconclusiva", ids)
                contar(placar, "guardas", guarda or "inconclusiva", ids)

                botoes, frase = (), ""
                if leitura is None:
                    estado_diario, aviso = "inconclusiva", "inconclusiva"
                else:
                    portas, estados, frase, motivos = leitura
                    botoes = portas.get(iso, ())
                    estado = estados.get(iso, {})
                    estado_diario = estado.get("estado") or ("sem_linha" if linha is None else "fora_do_leitor")
                    aviso = "com_aviso" if mostra_aviso_cadastral(iso, botoes, estado, motivos) else "sem_aviso"
                contar(placar, "estado_diario", estado_diario, ids)
                contar(placar, "aviso_B", aviso, ids)
                pessoas_aviso[perfil, aviso].add(cid)
                if any(p["tela"] == "plano_folgas" for p in botoes):
                    placar["plano_folgas"] += 1
                    exemplo(placar, "plano_folgas", "visivel", ids)

                # As guardas precedem a e b. O aviso B mede a saída da gaveta
                # mesmo quando C19 ou uma guarda deixa a classificação inconclusiva.
                if usuario is None:
                    rotulo = placar["conta_pk"]
                elif tarefa in (None, "inconclusiva"):
                    rotulo = "c19_inconclusiva"
                elif guarda is None:
                    rotulo = "guardas_inconclusivas"
                elif guarda != "livre":
                    rotulo = guarda
                elif leitura is None:
                    rotulo = "gaveta_inconclusiva"
                elif linha is None:
                    rotulo = "sem_linha_na_gaveta"
                elif falha_pais:
                    rotulo = "limbo_inconclusiva"
                else:
                    alvo, falha_alvo = ler(
                        (placar,), "limbo_da_url",
                        lambda: next((
                            pk for porta in botoes
                            if (pk := limbo_da_url(porta, colab, mesmos, usuario)) is not None
                        ), None),
                    )
                    if falha_alvo:
                        rotulo = "destino_inconclusiva"
                    elif alvo is not None:
    

[truncado em 20000 de 23163 caracteres]

## 17/12 19:37 · sessao d82ae526c87f · NOTURNO-NAO-APURADO · construtor · origem=Code

RESUMO: achado | proximo: Code conferir a suíte Django, o RED e os mutantes | onde: app/ponto/tests/test_entrada_igual_saida.py:172

A e1 aumentava indevidamente o desconto da pausa de **20 para 30 minutos**. No 12x36 e no Comercial de 19h a 7h, com 60 minutos cadastrados e pausa julgada das 18h50 às 19h20, a entrada às 18h40 recupera 10 minutos líquidos. O trabalhado passa de **780 para 790**, o desconto fica em **20**, a indenização em **40** e a base de HE em **700**. `app/ponto/tests/test_ramo2b_c2h_saida.py:229`, `app/ponto/tests/test_entrada_igual_saida.py:172`

O diff está na cópia sobre `153c671f91ad8044d57bbe145f82fa0e7820572e`. O motor usa a pausa julgada para recortar o trabalho e o noturno recuperados e publica o desconto pela faixa anterior. O calculador conserva esse desconto inclusive quando a pausa termina no marco e o desconto é zero. `app/ponto/motor_calculo_v2.py:2125`, `app/ponto/motor_calculo_v2.py:2168`, `app/ponto/calculador/alimentacao.py:40`, `app/ponto/calculador/alimentacao.py:583`

| Caso herdado | Gabarito escrito no teste | [nao verificado]
|---|---|
| 12x36 de 19h a 0h e de 19h a 7h | Ambos cruzam. **310** e **730** trabalhados, com **20** de desconto em cada. `app/ponto/tests/test_ramo2b_c2u_escopo.py:38` |
| Releitura da pausa no 12x36 e no Comercial | Ambos cruzam. **790** trabalhados, base **700**, desconto **20**, indenização **40** e HE **0**. `app/ponto/tests/test_ramo2b_c2h_saida.py:247` |
| Segmentos da pausa no 12x36 e no Comercial | Ambos cruzam. Faixa de trabalho desde **18h40**, com o vão de **18h50 a 19h20**. A base mede os **20** minutos de pausa a partir das 19h. `app/ponto/tests/test_ramo2b_c2h_saida.py:265` |
| 12x36 de 19h a 7h, batidas às 18h51 e 7h06 | Cruza. **675** trabalhados e HE **0**. `app/ponto/tests/test_janela_he_saida.py:83` |
| Mesmo turno, saída às 7h | Cruza. **669** trabalhados e HE **0**. `app/ponto/tests/test_janela_he_saida.py:100` |

O RED novo falhou por asserção nos quatro subcasos sobre a base e1. A e1 devolvia **30** quando o desconto esperado era **20**, e **10** quando era **0**. Na candidata, passaram **21 testes com compatibilidade em memória**, incluindo os oito da e1. No teste de borda da e1, corrigi o gabarito do desconto de **40 para 20** e mantive as asserções de trabalho, noturno e base de HE. Os dois gabaritos de `test_janela_he_saida.py` passaram com os pares e o dia de jornada fornecidos em memória. A execução deles pelo ORM e a suíte Django integral ficam [nao verificado]. `app/ponto/tests/test_entrada_igual_saida.py:151`, `app/ponto/tests/test_entrada_igual_saida.py:172`, `app/ponto/tests/test_janela_he_saida.py:65`

**Mutantes independentes executados em memória**

Retirar a recuperação da entrada derruba os cinco casos herdados atualizados. Nos dois casos simulados de `test_janela_he_saida.py`, voltam **666** e **660**. `app/ponto/motor_calculo_v2.py:1917`, `app/ponto/tests/test_ramo2b_c2u_escopo.py:38`, `app/ponto/tests/test_ramo2b_c2h_saida.py:247`, `app/ponto/tests/test_ramo2b_c2h_saida.py:265`, `app/ponto/tests/test_janela_he_saida.py:83`, `app/ponto/tests/test_janela_he_saida.py:100`

```diff
-        e = entrada if preservar and fe and s is not None and entrada < s else e_anterior
+        e = e_anterior
```

Publicar como desconto de pausa o valor usado no cálculo do trabalho derruba o RED novo e o teste de borda da e1. `app/ponto/motor_calculo_v2.py:2168`, `app/ponto/tests/test_entrada_igual_saida.py:172`, `app/ponto/tests/test_entrada_igual_saida.py:151`

```diff
-        periodo.intra_descontada = medida.desconto
+        periodo.intra_descontada = medida.desconto_no_trabalho
```

Omitir a pausa da faixa de trabalho quando o desconto é zero derruba os dois subcasos do RED em que a pausa termina às 19h. O leitor passa de **810 para 820** trabalhados. `app/ponto/calculador/alimentacao.py:40`, `app/ponto/tests/test_entrada_igual_saida.py:172`

```diff
-    return desconto, pausas if desconto > 0 or entrada_da_base is not None else ()
+    return desconto, pausas if desconto > 0 else ()
```

Incluir o vão anterior ao marco na conferência do desconto derruba os quatro subcasos do RED por registrar uma divergência indevida. `app/ponto/calculador/alimentacao.py:159`, `app/ponto/tests/test_entrada_igual_saida.py:172`

```diff
-        _desconto_medido = _tirado - _pausa_antes_da_base + _sem_horario
+        _desconto_medido = _tirado + _sem_horario
```

Incluir o mesmo vão na pausa publicada pela rubrica derruba os quatro subcasos do RED. `app/ponto/calculador/alimentacao.py:583`, `app/ponto/tests/test_entrada_igual_saida.py:172`

```diff
-            minutos_trabalhados=mins, pausa_min=v.pausas.get(k_str, 0.0) - _pausa_antes_da_base,
+            minutos_trabalhados=mins, pausa_min=v.pausas.get(k_str, 0.0),
```

## 17/12 19:32 · sessao 1af55829cf75 · BO-[nome]-DESTRAVA · leitura · origem=Code

RESUMO: a gaveta não entrega o aviso cadastral por data da opção B | proximo: C refazer a medida com conta real de DP e validação do LIMBO da data | onde: app/folha/portas_retencao.py:247

**Já faz? Não.** A gaveta monta os botões a partir dos verbos gravados por data. A lavra publica o dono do fio do C19, e o resumo pode exibir “o colaborador responder” para a linha mensal inteira. O recorte B pede o aviso do juiz cadastral no dia `indefinida` com folga 6x1 sem definição. No editor, os `a` foram **2/1** e os `b` **1/6** em novembro/dezembro. O roteiro aceita Plano de Folgas em `a` e atribui a frase mensal à data em `b`. Quantos dias já têm o link exato do LIMBO e quantos têm defeito do recorte B ficam [nao verificado]. `app/docs/BACKLOG.md:1157` `app/folha/portas_retencao.py:247` `app/folha/portas_retencao.py:287` `app/folha/retrato_folha.py:1100` `x_3_roteiro.py:200` `x_3_roteiro.py:250` `x_4_saida.txt:3`

| Rótulo de `outros` | Nov/Dez | Julgamento |
|---|---:|---|
| Resposta devida no C19 | 163/250 | **Correto hoje.** A resposta continua com o colaborador naquela data, mesmo que o admin já possa validar. `app/docs/LEIS.md:151` `app/chamados/services/tarefa_do_dia.py:814` `x_4_saida.txt:3` |
| Sem permissão para agir no chamado da data | 3/6 | **Fora da obra — DP.** Respeitar o portão e encaminhar pessoa e data ao DP para tratar com o departamento autorizado. O alvo recusado ser o LIMBO do vínculo fica [nao verificado]. `app/chamados/services/tarefa_do_dia.py:1047` `app/chamados/utils.py:68` `x_4_saida.txt:3` |
| O formulário da ação não está disponível no cartão da data | 0/2 | **Fora da obra — ESMERIL.** A gaveta respeita a guarda do formulário. A causa concreta da indisponibilidade e eventual defeito do cartão ficam [nao verificado]. `app/chamados/services/fio.py:405` `app/chamados/services/tarefa_do_dia.py:1047` `CLAUDE.md:168` `x_4_saida.txt:3` |
| sem ação exigível | 25/5 | **Correto hoje como estado da foto.** A classe inclui dias gravados sem porta ou sem leitura. A falta do aviso B nesses dias precisa de confirmação pela causa cadastral e pelo C19 da data. `app/folha/portas_retencao.py:174` `app/folha/retrato_folha.py:1046` `x_4_saida.txt:3` |
| Falha de leitura em Conta elegível ausente | 200/276 | **Fora da obra — ESMERIL, na sonda.** O seletor deixou todo o perfil DP sem leitura. `x_3_roteiro.py:93` `x_4_saida.txt:3` |
| Falha de leitura em gaveta.registrar_engolido.Aviso | 6/6 | **Fora da obra — ESMERIL, na sonda.** O roteiro descartou a leitura da pessoa e contou todos os seus dias quando capturou o aviso. `x_3_roteiro.py:69` `x_3_roteiro.py:80` `x_3_roteiro.py:273` `x_4_saida.txt:3` |

**DP e o aviso.** A falta de conta impede concluir a cobertura do DP e fechar a obra pela medida. Use o PK de uma conta DP ativa que já abre o Retrato, seguindo o parâmetro `--usuario` da sonda existente. No roteiro, carregue essa conta e valide `_pode_ver_retratos_na_gaveta` e os portões reais, sem exigir que o DP falhe no portão do Plano. Rode `portas_e_dias_da_linha` com os botões habilitados e passe-os a `o_que_fazer`, como a view faz. O PK e a existência dessa conta na sombra ficam [nao verificado]. `app/folha/management/commands/sondar_botoes_do_retrato.py:15` `app/colaboradores/views.py:969` `app/colaboradores/views.py:982` `app/colaboradores/views.py:1076` `x_3_roteiro.py:93`

`registrar_engolido` registra um evento de *best effort* com `exc_info=True`. O `.Aviso` é o nome que o roteiro dá quando o registro chega sem classe de exceção. O erro demonstrado é promover esse evento a falha da leitura inteira. A operação que disparou o aviso e o efeito em produção ficam [nao verificado]. `app/core/observ.py:73` `x_3_roteiro.py:69` `x_3_roteiro.py:80`

**C — correção exata da medida**

1. Na mesma transação `READ ONLY` e no mesmo instante, use a conta DP explícita e a conta editora. Preserve o retorno da gaveta quando houver aviso, conte os avisos à parte por operação e registre como falha a exceção que interrompe a chamada. Quando o C19 devolver `nao_sei`, conte a data como inconclusiva. `x_3_roteiro.py:69` `x_3_roteiro.py:80` `app/chamados/services/tarefa_do_dia.py:798` `bin/sonda_leitura.sh:239`
2. Forme o universo pelo juiz de retenção e pela causa no vínculo da data. Mantenha no denominador os dias sem LIMBO. Confira divergência de competência, tranca e entrega **antes** de classificar `a` ou `b`. Em `a`, exija URL do LIMBO vivo do mesmo vínculo e permissão na tela e no chamado. Conte Plano à parte. Em `b`, confronte a frase da linha com `RESPONDER` no C19 da data e registre separadamente o estado diário da gaveta. `app/folha/export.py:1311` `app/escala/alimentacao.py:346` `app/chamados/services/limbo_folgas.py:214` `app/ponto/management/commands/detectar_ausencias.py:224` `app/ponto/services/fechamento.py:1770` `app/ponto/services/fechamento.py:1926` `app/folha/export.py:668` `x_3_roteiro.py:135` `x_3_roteiro.py:240`
3. **Quanto afeta?** Os 476 pessoa-dias são o total recomposto pela sonda. A identidade com os pares do dossiê, os colaboradores afetados por causa, os minutos e o efeito no export ficam [nao verificado]. Publique os agregados por perfil e competência e valide o filtro causal no universo inteiro e na competência anterior. **Cabe na origem?** Sim. O juiz já devolve `CADASTRO` para a folga 6x1 sem definição. Confirmada a lacuna, cabe aviso simples na lavra e leitura pela gaveta. O acerto cadastral e os casos sem porta autorizada vão à lista do DP. `x_3_roteiro.py:4` `x_4_saida.txt:3` `app/docs/CORTES.md:703` `app/docs/CORTES.md:710` `CLAUDE.md:233` `app/escala/models.py:1380` `app/ponto/management/commands/e6_oraculo.py:98` `app/docs/LEIS.md:115` `app/docs/LEIS.md:124`

## 17/12 19:31 · sessao 4ed350a43cae · BO-ROTULO-TERCEIRO-VOCABULARIO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte Django/Node e os mutantes | onde: app/templates/chamados/meu_atendimento.html:152

A URL continua determinando a chegada, e `meuAtendPos` é removido ao fim de cada carregamento. Quando `aba=sol` aponta para um painel ausente, a troca abre a primeira aba presente. `app/templates/chamados/meu_atendimento.html:152` · `app/templates/chamados/meu_atendimento.html:202`

**RED local.** No recorte em V8, com DOM e sessão simulados e marcação extraída da cópia, os dois casos falharam na base, passaram com a cura e voltaram a falhar cada um com seu mutante. Os cenários de navegação da c7 também passaram nesse recorte. Suíte Django/Node completa e renderização pelo Django [nao verificado]. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:69` · `app/chamados/tests/test_rotulo_do_estado_um_nome.py:111` · `app/chamados/tests/test_rotulo_do_estado_um_nome.py:125` · `app/chamados/tests/test_rotulo_do_estado_um_nome.py:484`

**Diff da entrega.** As alterações estão na cópia, nos dois arquivos indicados. `git diff --check` passou. [meu_atendimento.html](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-192552/app/templates/chamados/meu_atendimento.html:152) · [test_rotulo_do_estado_um_nome.py](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-192552/app/chamados/tests/test_rotulo_do_estado_um_nome.py:111) [nao verificado]

```sh
git diff -- templates/chamados/meu_atendimento.html chamados/tests/test_rotulo_do_estado_um_nome.py
```

**Mutante 1.** Remove a posição só quando a URL vem sem `aba`. A primeira visita abre o cartão 12 e a segunda ainda abre Solicitações e rola até o cartão 22. Cai `test_url_consume_posicao_salva_para_a_proxima_visita`. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:111`

```diff
diff --git a/app/templates/chamados/meu_atendimento.html b/app/templates/chamados/meu_atendimento.html
--- a/app/templates/chamados/meu_atendimento.html
+++ b/app/templates/chamados/meu_atendimento.html
@@ -214,7 +214,7 @@
       if (alvo) alvo.scrollIntoView({block: 'center'});
       else if (pos.y) window.scrollTo(0, pos.y);
     } finally {
-      sessionStorage.removeItem('meuAtendPos');
+      if (q.get('aba') === null) sessionStorage.removeItem('meuAtendPos');
     }
   } catch(_e) {}
 });
```

**Mutante 2.** Retira a conferência da existência do painel. Com `?aba=sol` e o painel ausente, nenhum painel fica visível. Cai `test_url_para_aba_ausente_abre_a_primeira_aba_presente`. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:125`

```diff
diff --git a/app/templates/chamados/meu_atendimento.html b/app/templates/chamados/meu_atendimento.html
--- a/app/templates/chamados/meu_atendimento.html
+++ b/app/templates/chamados/meu_atendimento.html
@@ -151,10 +151,6 @@
 <script>
 function trocarAba(aba) {
   var abas = ['just', 'cham', 'sol'];
-  if (!document.getElementById('aba-' + aba)) {
-    aba = abas.find(function(n) { return document.getElementById('aba-' + n); });
-    if (!aba) return;
-  }
   if (aba === 'cham' || aba === 'sol') {
     try {
       var _vistos = new Set(JSON.parse(localStorage.getItem('chamLidos')||'[]'));
```

## 17/12 19:29 · sessao 35d98eceba95 · NOTURNO-NAO-APURADO · construtor · origem=Code

RESUMO: achado | proximo: Code conferir a suíte, os RED e os mutantes | onde: app/ponto/tests/test_ramo2b_c2u_escopo.py:48

A cura está na cópia. `_janela_do_par` resolve o alcance das duas pontas pelo turno previsto. A antecipação recuperada entra no trabalho e no adicional noturno. A base elegível conserva suas próprias pontas, e o Comercial continua passando a entrada anterior ao juiz de pontualidade. `app/ponto/motor_calculo_v2.py:1903`, `app/ponto/motor_calculo_v2.py:1936`, `app/ponto/motor_calculo_v2.py:3591`, `app/ponto/calculador/alimentacao.py:157`, `app/ponto/calculador/periodo.py:758`

Os **8 testes novos** falharam por asserção na base e passaram na candidata. O mutante que suprime a recuperação fez os 8 falharem novamente. A rodada local selecionada passou **26 testes** com `unittest` e uma camada de compatibilidade em memória, pois o Django completo estava indisponível. A suíte Django integral, a identidade do `HEAD` e o efeito em produção ficam [nao verificado]. `app/ponto/tests/test_entrada_igual_saida.py:61`

**Achado para a certificação.** Três testes herdados falharam na execução local porque exigem a entrada ou o início da pausa no marco de 19h. Em um deles, o trabalhado passa de **780 para 790**, a pausa descontada passa de **20 para 30** e a base de HE continua em **700**. Esses três testes ficam fora dos arquivos autorizados pelo brief. Há também dois gabaritos de entrada recortada na suíte Django que ficaram [nao verificado] em execução. `app/ponto/tests/test_ramo2b_c2u_escopo.py:48`, `app/ponto/tests/test_ramo2b_c2h_saida.py:256`, `app/ponto/tests/test_ramo2b_c2h_saida.py:272`, `app/ponto/tests/test_janela_he_saida.py:90`, `app/ponto/tests/test_janela_he_saida.py:103`

### RED e campos por caso

| Caso | Vermelho observado na base e resultado da candidata |
|---|---|
| **a. 12x36** | `efetivo_entrada` e o início do carimbo passam do marco à batida. Trabalho **720 → 750** e fora da janela **30 → 0**. No turno das 19h, os 30 min são diurnos. No turno das 22h30, o noturno de relógio passa de **390 → 420** e o legal aumenta **34,29 min**. Atraso e HE seguem em **0**. `app/ponto/tests/test_entrada_igual_saida.py:61` |
| **b. Comercial** | Trabalho e noturno de relógio **240 → 270**, noturno legal **+34,29** e fora da janela **30 → 0**. A base fica em **240** e o gatilho conserva **0** de desconto de pausa, indenização e HE. `app/ponto/tests/test_entrada_igual_saida.py:82` |
| **c. Alcance pelo previsto** | O diurno conserva **540** trabalhados e **30** fora. A saída real após meia-noite também conserva o resultado quando o previsto termina no mesmo dia. O RED aparece no controle positivo cujo previsto cruza e a batida termina no mesmo dia, com trabalho e noturno **50 → 80**. O par inteiramente anterior ao marco tem **20** de trabalho, base **0** e **10** fora. `app/ponto/tests/test_entrada_igual_saida.py:94` |
| **d. 23h–05h, batidas 22h30–04h30** | A cobertura troca **330 trabalhados + 30 fora** por **360 + 0**. A base fica em **330**, o noturno de relógio vai a **360** e o desconto final segue em **0** no motor e na releitura. `app/ponto/tests/test_entrada_igual_saida.py:113` |
| **e. Retorno da pausa** | O primeiro par passa de **60 → 90** trabalhados e de **30 → 0** fora. O atraso do dia continua em **90**. O teste adicional da virada confirma que o Comercial consulta os marcos pela data da entrada anterior à recuperação. `app/ponto/tests/test_entrada_igual_saida.py:129`, `app/ponto/tests/test_entrada_igual_saida.py:138` |
| **f. Pausa na borda e famílias excluídas** | Na borda, trabalho **370 → 380**, pausa descontada **20 → 40**, noturno de relógio **340 → 350** e fora **30 → 20**. A base fica em **340**, com **40** de HE50 noturna. Partido, Plantão e Intermitente conservam **360 trabalhados, 60 fora e 360 de noturno de relógio**. O controle positivo de 12x36 falhava por perder a entrada recuperada. `app/ponto/tests/test_entrada_igual_saida.py:151`, `app/ponto/tests/test_entrada_igual_saida.py:170` |

### Mutantes executados em memória

Cada hunk representa um mutante independente. Os testes apontados nos hunks falharam por asserção. `app/ponto/tests/test_entrada_igual_saida.py:61`

```diff
@@ Decisão 1 · alcance pelo previsto · motor_calculo_v2.py:1914 · teste:94 @@ [nao verificado]
- and j is not None and turno_cruza_meia_noite(j['hi'], j['hf']))
+ and j is not None)

@@ Decisão 1 · recuperar a entrada · motor_calculo_v2.py:1917 · oito testes @@ [nao verificado]
- e = entrada if preservar and fe and s is not None and entrada < s else e_anterior
+ e = e_anterior

@@ Decisão 2 · cobertura sem duplicar · motor_calculo_v2.py:2165 · testes:113,138,151 @@ [nao verificado]
- janela[2] - medida.antecipacao_creditada
+ janela[2]

@@ Decisão 2 · gatilho de pausa · motor_calculo_v2.py:2102 · teste:82 @@ [nao verificado]
- sum(segundos_por_par) <= 240 * 60
+ sum(max(0, (j[1] - j[0]).total_seconds()) for _, _, j, _ in pares) <= 240 * 60

@@ Decisão 2 · entrada da pontualidade · motor_calculo_v2.py:3591 · teste:129 @@ [nao verificado]
- return self._julgar_pontualidade(periodo, entrada, saida, e_base)
+ return self._julgar_pontualidade(periodo, entrada, saida, e)

@@ Decisão 2 · entrada da base no oráculo · alimentacao.py:161 · testes:94,151 @@ [nao verificado]
- segmentos_do_par(_e_he, _s_he, _pausas_he, _dia)
+ segmentos_do_par(e, _s_he, _pausas_he, _dia)

@@ Decisão 3 · Plantão e Intermitente · motor_calculo_v2.py:1913 · teste:170 @@ [nao verificado]
- com_base_da_he and self.CAUDA_DO_TURNO_QUE_CRUZA_NO_TRABALHADO
+ com_base_da_he

@@ Decisão 3 · Partido · motor_calculo_v2.py:1913 · teste:170 @@ [nao verificado]
- com_base_da_he and self.CAUDA_DO_TURNO_QUE_CRUZA_NO_TRABALHADO
+ self.CAUDA_DO_TURNO_QUE_CRUZA_NO_TRABALHADO

@@ Decisão 4 · trava indevida por mês · motor_calculo_v2.py:1917 · teste:61 @@ [nao verificado]
- e = entrada if preservar and fe and s is not None and entrada < s else e_anterior
+ e = entrada if preservar and fe and s is not None and entrada < s and j['dia'].month >= 12 else e_anterior
```

## 17/12 19:25 · sessao 4c4e73bac4c7 · PAUTA-09-TERCEIRO-LADO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte e os REDs pelo call_command | onde: app/pautas/management/commands/pauta_pago_x_devido_exportada.py:177

A filha de texto agora diz que a conta inclui apenas os dias de trabalho e de ausência da grade de hoje, exclui folgas e limita o realizado de cada dia ao previsto daquele dia. A contagem exibe `1 dia` ou `2 dias` conforme o resultado. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:175`

A sintaxe e o `git diff --check` passaram nos dois arquivos. A sonda em memória passou com a cura e falhou na asserção esperada para cada um dos quatro mutantes. Os quatro patches passaram no `git apply --check` a partir da raiz da cópia. Suíte Django, REDs pelo `call_command` e certificação do Code e do opus [nao verificado]. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:251` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:297` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:359` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:360`

## Diff da cura e dos testes [nao verificado]

```diff
diff --git a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
index f80fd0a53..d7ff8ec15 100644
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -174,10 +174,13 @@ class Command(BaseCommand):
                 realizados = devido.get('minutos_realizados')
-                texto_realizado = ('sem resposta para minutos realizados' if realizados is None
-                                   else f'{realizados} minutos realizados')
-                nota = (f'{mes:02d}/{ano:04d} entregue. Gravado da folha preservado. Na apuracao de hoje a grade soma '
-                        f'0 minutos previstos e {texto_realizado}. A causa esta em conferencia. '
-                        'Os dois valores seguem para conciliacao com o Dominio.')
+                texto_realizado = ('Sem resposta para minutos realizados' if realizados is None
+                                   else f'O total e de {realizados} minutos realizados')
+                nota = (f'{mes:02d}/{ano:04d} entregue. Gravado da folha preservado. Na grade de hoje, entram na conta '
+                        'so os dias de trabalho e de ausencia. Folgas ficam fora da conta. O realizado de cada dia e '
+                        f'limitado ao previsto do dia. Sao 0 minutos previstos. {texto_realizado}. '
+                        'A causa esta em conferencia. Os dois valores seguem para conciliacao com o Dominio.')
                 dias = devido.get('dias_previstos') or 0
-                if dias > 0:
-                    nota += f' {dias} dia(s) consta(m) como previsto(s), com 0 minutos.'
+                if dias == 1:
+                    nota += ' 1 dia consta como previsto, com 0 minutos.'
+                elif dias > 1:
+                    nota += f' {dias} dias constam como previstos, com 0 minutos.'
                 filhas = _ps.partir_em_pautas([nota], prefixo=prefixo) + filhas
diff --git a/app/pautas/tests/test_pauta_pago_x_devido_exportada.py b/app/pautas/tests/test_pauta_pago_x_devido_exportada.py
index 4736aaecb..f5f2ce5eb 100644
--- a/app/pautas/tests/test_pauta_pago_x_devido_exportada.py
+++ b/app/pautas/tests/test_pauta_pago_x_devido_exportada.py
@@ -228,4 +228,5 @@ class PautaPagoXDevidoExportadaTest(_Cenario, TestCase):
         self.assertEqual(mensal.minutos_previstos, 60)
+        self.assertEqual(mensal.minutos_realizados, 60)
         self._exporta(self.emp, mes=9)
-        celula.update(trabalha=False, ata=None)
+        celula.update(trabalha=False, ata={'tipo_dia': 'folga', 'minutos_previstos': 0, 'minutos_realizados': 240})
         grade = grade_do_fechamento(mensal)['dias']
@@ -233,2 +234,3 @@ class PautaPagoXDevidoExportadaTest(_Cenario, TestCase):
         self.assertEqual({d['tipo_dia'] for d in grade}, {'folga'})
+        self.assertEqual(sum(d['minutos_realizados'] for d in grade), 240)
 
@@ -242,5 +244,6 @@ class PautaPagoXDevidoExportadaTest(_Cenario, TestCase):
 
-        nota = ('09/2026 entregue. Gravado da folha preservado. Na apuracao de hoje a grade soma '
-                '0 minutos previstos e 0 minutos realizados. A causa esta em conferencia. '
-                'Os dois valores seguem para conciliacao com o Dominio.')
+        nota = ('09/2026 entregue. Gravado da folha preservado. Na grade de hoje, entram na conta '
+                'so os dias de trabalho e de ausencia. Folgas ficam fora da conta. O realizado de cada dia e '
+                'limitado ao previsto do dia. Sao 0 minutos previstos. O total e de 0 minutos realizados. '
+                'A causa esta em conferencia. Os dois valores seguem para conciliacao com o Dominio.')
         ids = self._ids(self.muda, self.igual, self.sem_fm)
@@ -255,2 +258,3 @@ class PautaPagoXDevidoExportadaTest(_Cenario, TestCase):
             self.assertIn('minutos_previstos: pago 60 -> devido 0', ' '.join(filhas[1:]))
+            self.assertIn('minutos_realizados: pago 60 -> devido 0', ' '.join(filhas[1:]))
             self.assertIn('minutos_previstos: pago 60 -> devido 30', ' '.join(filhas[1:]))
@@ -279,3 +283,16 @@ class PautaPagoXDevidoExportadaTest(_Cenario, TestCase):
         filha = self._pautas(mes=9).filter(pai__isnull=False).order_by('pk').first()
-        self.assertIn('1 dia(s) consta(m) como previsto(s), com 0 minutos.', filha.texto)
+        self.assertIn('1 dia consta como previsto, com 0 minutos.', filha.texto)
+
+    def test_RED_dois_dias_previstos_com_zero_minutos_sao_contados_na_filha(self):
+        from escala.models import CelulaDia
+        from ponto.models import FechamentoMensal
+
+        for dia in (5, 6):
+            CelulaDia.objects.create(colaborador=self.muda, data=datetime.date(2026, 9, dia), trabalha=True,
+                                     ata={'tipo_dia': 'ausencia', 'minutos_previstos': 0})
+        FechamentoMensal.objects.create(colaborador=self.muda, mes=9, ano=2026, minutos_previstos=60)
+        self._exporta(self.emp, mes=9)
+
+        saida = self._roda('--colabs', self._ids(self.muda), '--dry', mes=9)
+        self.assertIn('2 dias constam como previstos, com 0 minutos.', saida)
 
@@ -310,3 +327,3 @@ class PautaPagoXDevidoExportadaTest(_Cenario, TestCase):
                 dry = self._roda('--colabs', ids, '--dry', mes=9)
-            self.assertIn('0 minutos previstos e sem resposta para minutos realizados.', dry)
+            self.assertIn('Sao 0 minutos previstos. Sem resposta para minutos realizados.', dry)
             self.assertIn('ja_existia=1 ja_divergente=1 escritas=0', dry)
@@ -318,2 +335,32 @@ class PautaPagoXDevidoExportadaTest(_Cenario, TestCase):
 
+    def test_RED_a_pauta_b9_diverge_so_no_texto_e_avisa_sem_reescrever(self):
+        from ponto.models import FechamentoMensal
+
+        self._celula_de_folga(self.muda, mes=9)
+        FechamentoMensal.objects.create(colaborador=self.muda, mes=9, ano=2026, minutos_previstos=60)
+        self._exporta(self.emp, mes=9)
+        ids = self._ids(self.muda)
+        nota_b9 = (f'{MARCA} col{self.muda.pk} 2026-09 > 09/2026 entregue. Gravado da folha preservado. '
+                   'Na apuracao de hoje a grade soma 0 minutos previstos e 0 minutos realizados. '
+                   'A causa esta em conferencia. Os dois valores seguem para conciliacao com o Dominio.')
+
+        with tempfile.TemporaryDirectory() as tmp:
+            self._escreve(tmp, colabs=ids, mes=9)
+            pautas = self._pautas(mes=9).order_by('pk')
+            filha = pautas.filter(pai__isnull=False).first()
+            pautas.filter(pk=filha.pk).update(texto=nota_b9)
+            gravadas = list(pautas.values_list('pk', 'pai_id', 'texto'))
+
+            rev, saida = self._escreve(tmp, 'rev2.json', colabs=ids, mes=9)
+            filhas = [linha.removeprefix('  FILHA : ') for linha in saida.splitlines()
+                      if linha.startswith('  FILHA : ')]
+            self.assertIn('minutos_previstos: pago 60 -> devido 0', ' '.join(filhas[1:]))
+            self.assertEqual(filhas[1:], [texto for pk, pai_id, texto in gravadas if pai_id and pk != filha.pk])
+            self.assertIn('ja_existia=1 ja_divergente=1 escritas=0', saida)
+            self.assertIn('ATENCAO: as filhas de HOJE diferem das gravadas; '
+                          '--reverter e escrever de novo e ato do DP', saida)
+            self.assertEqual(list(pautas.values_list('pk', 'pai_id', 'texto')), gravadas)
+            with open(rev, encoding='utf-8') as f:
+                self.assertEqual(json.load(f)['pautas'], [])
+
     def test_RED_a_pauta_leva_os_dois_numeros_pela_autoridade(self):
```

## Mutantes sobre a cura

**1. Frase antiga.** No caso da folga com 240 minutos na grade, a asserção da frase no `--dry` recebe zero ocorrências. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:251`

```diff
diff --git a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -173,10 +173,9 @@
             if devido.get('minutos_previstos') == 0 and (pago.get('minutos_previstos') or 0) > 0:
                 realizados = devido.get('minutos_realizados')
-                texto_realizado = ('Sem resposta para minutos realizados' if realizados is None
-                                   else f'O total e de {realizados} minutos realizados')
-                nota = (f'{mes:02d}/{ano:04d} entregue. Gravado da folha preservado. Na grade de hoje, entram na conta '
-                        'so os dias de trabalho e de ausencia. Folgas ficam fora da conta. O realizado de cada dia e '
-                        f'limitado ao previsto do dia. Sao 0 minutos previstos. {texto_realizado}. '
-                        'A causa esta em conferencia. Os dois valores seguem para conciliacao com o Dominio.')
+                texto_realizado = ('sem resposta para minutos realizados' if realizados is None
+                                   else f'{realizados} minutos realizados')
+                nota = (f'{mes:02d}/{ano:04d} entregue. Gravado da folha preservado. Na apuracao de hoje a grade soma '
+                        f'0 minutos previstos e {texto_realizado}. A causa esta em conferencia. '
+                        'Os dois valores seguem para conciliacao com o Dominio.')
                 dias = devido.get('dias_previstos') or 0
                 if dias == 1:
```

**2. Contagem positiva fixa em 1.** O caso com duas ausências de zero minutos recebe `1 dia` e falha na asserção de `2 dias`. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:297`

```diff
diff --git a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -179,5 +179,5 @@
                         f'limitado ao previsto do dia. Sao 0 minutos previstos. {texto_realizado}. '
                         'A causa esta em conferencia. Os dois valores seguem para conciliacao com o Dominio.')
-                dias = devido.get('dias_previstos') or 0
+                dias = min(devido.get('dias_previstos') or 0, 1)
                 if dias == 1:
                     nota += ' 1 dia consta como previsto, com 0 minutos.'
```

**3. Pauta antiga comparada só pelas rubricas.** A Pauta b9 tem rubricas iguais e texto diferente. O mutante retorna `ja_divergente=0`, e o caso exige `ja_divergente=1`. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:358` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:359`

```diff
diff --git a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -260,5 +260,5 @@
         velhas = list(ja.respostas.nao_canceladas().filter(texto__startswith=chave + ' > ')
                       .order_by('pk').values_list('texto', flat=True))
-        diverge = velhas != list(filhas)
+        diverge = [f for f in velhas if ': pago ' in f] != [f for f in filhas if ': pago ' in f]
         self.stdout.write('  pauta #%s ja existe (%s; idempotente)%s' % (
             ja.pk, 'feita' if ja.feito_em else 'viva',
```

**4. Aviso de divergência removido.** O contador do caso da Pauta b9 passa e a asserção da mensagem `ATENCAO` falha. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:359` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:360`

```diff
diff --git a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -261,8 +261,6 @@
                       .order_by('pk').values_list('texto', flat=True))
         diverge = velhas != list(filhas)
-        self.stdout.write('  pauta #%s ja existe (%s; idempotente)%s' % (
-            ja.pk, 'feita' if ja.feito_em else 'viva',
-            ' -- ATENCAO: as filhas de HOJE diferem das gravadas; --reverter e escrever de novo e ato do DP'
-            if diverge else ''))
+        self.stdout.write('  pauta #%s ja existe (%s; idempotente)' % (
+            ja.pk, 'feita' if ja.feito_em else 'viva'))
         return 1 if diverge else 0
 
```

## 17/12 19:25 · sessao ebe4555fd862 · BO-ROTULO-TERCEIRO-VOCABULARIO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 7 | proximo: consumir a posição salva uma vez e validar a existência da aba antes de ativá-la | onde: app/templates/chamados/meu_atendimento.html:197

## BLOQUEIO

**O bloqueio da c6 fechou na chegada inicial.** Os detalhes local e GLPI geram `aba` e `cid` com o mesmo `eh_solicitacao` que divide os cartões. A URL vence a posição salva e o script abre o painel antes de rolar. Com a abertura de solicitações desligada, o painel de Solicitações ainda existe para quem tem uma solicitação visível. `app/chamados/views.py:213`, `app/chamados/views.py:280`, `app/chamados/views.py:574`, `app/chamados/views.py:638`, `app/chamados/views.py:667`, `app/templates/chamados/meu_atendimento.html:197`

1. **Uma posição descartada pela URL reaparece na visita seguinte.** A c7 remove `meuAtendPos` apenas no carregamento sem `aba`. No recorte do JS com a mesma sessão em dois carregamentos, `?aba=cham&cid=12` abriu o cartão 12 e deixou `sol/22` guardado. A visita seguinte sem query abriu o cartão 22. Se Solicitações já tiver sumido, essa visita esconde os dois painéis restantes. A main consumia a posição no primeiro carregamento, inclusive com `aba`; a retenção entre visitas entrou na c7. A porta é `GET /chamados/meu-atendimento/`, inclusive a chegada pelo painel do colaborador com `?aba=cham`. `app/templates/chamados/meu_atendimento.html:183`, `app/templates/chamados/meu_atendimento.html:197`, `app/templates/chamados/meu_atendimento.html:172`, `app/chamados/urls.py:17`, `app/templates/core/dashboard_colaborador_v2.html:78`, `x_2_delta_c7.patch` (hunk `-196,+196`)
2. **Um link de Solicitações que perdeu o último cartão deixa a área de abas vazia.** Com a abertura desligada e a última solicitação fora da janela ou silenciada, o servidor omite `aba-sol`. Ao recarregar o link anterior, `trocarAba('sol')` esconde Justificativas e Pendências mesmo assim. Confirmei esse resultado no recorte do JS. A troca para painel inexistente já era possível na main com `?aba=sol` fornecido à mão. A c7 passa a emitir esse endereço pelos dois detalhes, portanto o titular pode chegar ao vazio recarregando um link que funcionava. É a segunda falha e persiste mesmo com a sessão vazia. `app/chamados/views.py:228`, `app/chamados/views.py:667`, `app/chamados/services/janela_colab.py:67`, `app/templates/chamados/meu_atendimento.html:132`, `app/templates/chamados/meu_atendimento.html:172`, `app/templates/chamados/meu_atendimento.html:207`, `app/docs/LEIS-UI.md:39`

| Caso pedido | Resultado |
|---|---|
| Resposta clássica e recarga | O POST nativo do questionário, tanto no sucesso quanto na recusa de uma pergunta do titular, redireciona para Meu Atendimento **sem query**. Esse GET consome a posição salva. Se houver recarga do endereço anterior ainda com `aba`, a URL volta a mandar e qualquer posição que ainda esteja na sessão fica guardada. O capturador também grava para formulários que depois interceptam o submit e usam `fetch`, dando um caminho para a sobra sem redirect. `app/templates/chamados/partials/_card_atendimento.html:80`, `app/chamados/views.py:1269`, `app/chamados/views.py:1293`, `app/chamados/views.py:1303`, `app/core/respostas.py:166`, `app/templates/chamados/meu_atendimento.html:183`, `app/templates/chamados/meu_atendimento.html:399` |
| `cid` ausente ou fora da página | Com painel existente, abre a aba e segue sem rolagem. Com `cid` de outra aba, o seletor global encontra um cartão oculto. O link recém-gerado já sai com o par correto. A ausência do painel inteiro é o bloqueio 2. `app/templates/chamados/meu_atendimento.html:200`, `app/templates/chamados/meu_atendimento.html:207`, `app/chamados/views.py:228` |
| POST recusado no detalhe | O POST clássico local usa `resposta_acao`. Quando retorna ao detalhe, o GET recalcula a pílula e o link. O ramo HTMX genérico devolve `204` com feedback, e as ações por pergunta podem devolver só o cartão. No GLPI, o formulário vai à porta de follow-up, que redireciona no erro tratado; o defeito legado do ID está na fila 7. Um POST direto à URL do detalhe GLPI passa pela mesma preparação do GET, se chegar ao render com registro local. `app/chamados/views.py:234`, `app/chamados/views.py:280`, `app/chamados/views.py:314`, `app/chamados/views.py:325`, `app/chamados/views.py:414`, `app/chamados/views.py:439`, `app/chamados/views.py:574`, `app/core/respostas.py:154` |

### Quanto afeta

O script conta **chamados e titulares elegíveis** pelos dois detalhes e destaca a exposição a um link da última solicitação com abertura desligada. A sobra da posição também alcança a entrada pelo painel. Sessões, cliques, recargas e incidência real em produção **[nao verificado]**. Script de censo **[nao verificado]** em banco. `app/chamados/views.py:38`, `app/chamados/views.py:213`, `app/chamados/views.py:235`, `app/chamados/views.py:269`, `app/chamados/views.py:638`, `app/chamados/views.py:667`, `app/templates/core/dashboard_colaborador_v2.html:78`

```python
# Shell Django, por esquema. Somente leituras.
from chamados.models import ChamadoColaborador
from chamados.rotulos import eh_solicitacao
from chamados.services.fio import aguarda_o_colaborador, carga_dos_cartoes_do_fio
from chamados.services.janela_colab import chamados_visiveis_colab
from chamados.services.solicitacoes_no_app import solicitacoes_no_app
from chamados.views import _is_gestor
from colaboradores.models import Colaborador

grupos = ("local", "glpi", "ultima_sol_flag_desligada", "total_cta")
chamados = {grupo: set() for grupo in grupos}
pessoas = {grupo: set() for grupo in grupos}

titulares = Colaborador.objects.filter(usuario__is_active=True).select_related("usuario", "empresa")
for titular in titulares.iterator(chunk_size=200):
    if _is_gestor(titular.usuario):
        continue
    visiveis = list(chamados_visiveis_colab(titular))
    if not visiveis:
        continue
    solicitacoes = [ch.pk for ch in visiveis if eh_solicitacao(ch)]
    ultima_sol = (
        solicitacoes[0] if len(solicitacoes) == 1
        and not solicitacoes_no_app(titular.empresa_id) else None
    )
    _, perguntas, *_ = carga_dos_cartoes_do_fio(titular.pk, [ch.pk for ch in visiveis])
    for ch in visiveis:
        if not aguarda_o_colaborador(perguntas.get(ch.pk, ())):
            continue
        ticket = ch.ticket_id_glpi
        porta = "local" if ticket is None else "glpi"
        if ticket is not None:
            if ChamadoColaborador.objects.filter(pk=ticket, ticket_id_glpi__isnull=True).exists():
                continue
            eleito = ChamadoColaborador.objects.filter(
                colaborador=titular, ticket_id_glpi=ticket
            ).first()
            if eleito is None or eleito.pk != ch.pk:
                continue
        recortes = [porta, "total_cta"]
        if ch.pk == ultima_sol:
            recortes.append("ultima_sol_flag_desligada")
        for recorte in recortes:
            chamados[recorte].add(ch.pk)
            pessoas[recorte].add(titular.pk)

for grupo in grupos:
    print(grupo, "chamados", len(chamados[grupo]), "pessoas", len(pessoas[grupo]))
```

## Estado, leitores e selos

- **Quem escreve e lê.** `abrir` e `criar` gravam o estado inicial. `transicionar` passa por `_gravar_estado`, que carimba o terminal e limpa o carimbo ao voltar à vida. `_vivas_entre` simula o próximo estado em memória e restaura o anterior. Motor, fila, histórico e APIs leem o código persistido. `verbos.py` declara `ESPERA_COLAB` para a espera da pessoa e `ESTADO_TITLE` para o estado diagnosticado. A fila e o seletor de movimento leem o segundo com texto próprio. O `status` GET do histórico é código literal; na gestão, `historico` também nomeia um recorte. `app/chamados/models.py:141`, `app/chamados/models.py:242`, `app/chamados/models.py:247`, `app/chamados/models.py:383`, `app/chamados/models.py:398`, `app/chamados/models.py:1005`, `app/chamados/models.py:1162`, `app/chamados/services/verbos.py:100`, `app/chamados/services/verbos.py:114`, `app/chamados/services/verbos.py:140`, `app/chamados/services/painel.py:302`, `app/api/views.py:1113`, `app/relatorios/views.py:767`
- **Quem lê as telas.** Meu Atendimento é do colaborador vinculado. A pergunta viva sem texto do próprio cartão prevalece sobre o estado, inclusive em destino terminal ainda visível. Com a última resposta, volta o rótulo do estado. Os detalhes também atendem ao gestor. Para ele, a pílula mantém o vocabulário de espera, como **Com o DP**, e o link pessoal fica ausente. A fila administrativa usa verbo operacional. Histórico e painel lateral da justificativa são de quem tem `ver_relatorios` e `ver_justificativas`. Neles, o desfecho terminal aparece no texto, e o histórico usa **Encerrado em** quando há carimbo. `app/chamados/views.py:213`, `app/chamados/views.py:584`, `app/chamados/services/fio.py:602`, `app/chamados/services/verbos.py:149`, `app/chamados/services/verbos.py:162`, `app/chamados/services/verbos.py:170`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:301`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:326`, `app/relatorios/views.py:750`, `app/ponto/views.py:1741`, `app/templates/relatorios/historico_chamados.html:130`
- **Filtro do histórico.** Os quatro valores continuam por igualdade e em AND com os demais filtros. Opção e linha compartilham **Com o DP**, **Em apuracao**, **Encerrado · Resolvido** e **Encerrado · Fechado**. `Todos` envia o valor vazio. O caso fora do seletor está na fila 3. `app/chamados/catalogo/motor.py:29`, `app/chamados/templatetags/chamados_tags.py:89`, `app/templates/relatorios/historico_chamados.html:55`, `app/templates/relatorios/historico_chamados.html:122`, `app/relatorios/views.py:797`
- **Pauta tardia.** O escritor continua sendo `pautas.services.escrever`, com âncora `chamado`, destinatário DP e marcador `[RESPOSTA-TARDIA]`. A API da pauta entrega o corpo e o Copiloto o mostra como texto. A aba filtra destinatário e estado. A busca textual do histórico consulta assunto, título, descrição e followups. O dedupe semanal e a regex da fábrica usam marcadores próprios. O teste antigo exige a âncora e `RESPOSTA-TARDIA`. Dependência da frase anterior em outro consumidor **[nao verificado]**. `app/chamados/services/resposta_tardia.py:59`, `app/pautas/services.py:203`, `app/pautas/services.py:327`, `app/pautas/views.py:40`, `app/templates/core/_copiloto.html:406`, `app/relatorios/views.py:807`, `app/pautas/semanal.py:199`, `app/chamados/services/fabrica_da_celula.py:326`, `app/chamados/tests/test_resposta_tardia.py:66`
- **Includes e leis.** As duas abas incluem o cartão, que carrega `chamados_tags` e fecha seu próprio `with`. Os dois detalhes e o histórico também carregam a biblioteca localmente. O painel de justificativa é renderizado pela porta AJAX e carrega `tz` e `chamados_tags`. Aba e lista compartilham o juiz de L2, a pílula e o formulário compartilham a vitalidade da pergunta, e o tooltip vem da fonte comum de L7. Os dois botões PDF conferidos usam o partial de L9. L4 falha na navegação descrita acima. L6 e L10 têm passivos na fila. `app/templates/chamados/meu_atendimento.html:127`, `app/templates/chamados/meu_atendimento.html:144`, `app/templates/chamados/partials/_card_atendimento.html:4`, `app/templates/chamados/partials/_card_atendimento.html:18`, `app/templates/chamados/partials/_card_atendimento.html:79`, `app/templates/chamados/detalhe.html:4`, `app/templates/chamados/detalhe_local.html:4`, `app/templates/chamados/detalhe_local.html:118`, `app/templates/relatorios/historico_chamados.html:2`, `app/templates/relatorios/historico_chamados.html:80`, `app/ponto/views.py:1764`, `app/templates/ponto/partials/painel_justificativa.html:1`, `app/docs/LEIS-UI.md:23`, `app/docs/LEIS-UI.md:39`, `app/docs/LEIS-UI.md:77`, `app/docs/LEIS-UI.md:95`
- **O que os testes pegam.** Na leitura, M01 e M02 quebram a asserção da aba no `href`, M03 quebra a precedência com sessão conflitante, M04 quebra a rolagem. O teste de lote prende a contagem de consultas e os casos ORM prendem pergunta mista, destino, silêncio, morte e gestor. Os testes de renderização calculam parte do esperado pela mesma fonte que a tela. Já os desfechos têm a expectativa do modelo, e o teste da pauta prende o texto na chamada a `escrever`. Os testes antigos localizados preservam **Fechado** no tooltip de movimento, **Encerrado** na pílula de espera e o marcador na pauta. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:85`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:134`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:176`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:182`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:239`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:301`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:354`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:437`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:459`, `app/chamados/tests/test_bo_rotulo_encerrado.py:99`, `app/chamados/tests/test_o137_esmeril_chamado.py:123`, `app/chamados/tests/test_resposta_tardia.py:68`
- **Onde os selos deixam passar.** O falso do cartão injeta vitalidade e pendência separadamente e usa `tipo_resposta='texto'`. O ORM cobre escolha real, mas o GLPI está simulado fora do ar. O falso do navegador cria uma sessão por cenário, executa apenas `DOMContentLoaded` e retorna visibilidade e rolagem. Faltam os mutantes que preservam a chegada e deixam a posição reaparecer no próximo GET, ou ativam uma aba que o servidor omitiu. Falta GET por HTTP aferindo os conjuntos do histórico e POST recusado seguido do detalhe. O anexo relata 101 testes verdes e seis falhas no RED. A asserção exata de cada falha e a execução dos mutantes sobre a suíte ficam **[nao verificado]**. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:38`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:66`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:97`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:149`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:223`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:362`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:444`, `x_9_red.txt:1`, `x_9_red.txt:2`
- **Classes de regressão.** Os dois detalhes reutilizam o juiz de aba e o lote, e a obra mantém as portas de escrita de estado e pauta. A derivação paralela preexistente está no filtro HTML/PDF e nos recortes de crédito da gestão. O campo homônimo com dois usos é `status` na query de relatórios e de gestão. Na c7, o selo mede a primeira chegada, porém deixa escapar o ciclo de consumo da posição e o painel ausente. `app/chamados/views.py:219`, `app/chamados/views.py:638`, `app/chamados/models.py:214`, `app/pautas/services.py:175`, `app/relatorios/views.py:799`, `app/relatorios/views.py:974`, `app/chamados/services/painel.py:302`, `app/chamados/services/raiox.py:166`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:441`

## FILA

1. **API e app.** `/api/chamados/v2/` expõe o código em `status`. Seu mapa manual devolve **Aberto**, **Resolvido**, **Fechado** e tem a chave `em_atendimento`. Para `em_analise`, `registrado`, `cancelado` e `superado`, `status_display` devolve o código cru. A mensageria também transmite códigos. O texto visto no APK e nos consumidores **[nao verificado]**. `app/api/urls.py:73`, `app/api/views.py:1113`, `app/api/views_mensageria.py:430`, `app/api/views_mensageria.py:1101`, `app/chamados/services/historico.py:158`
2. **PDF e L6.** Quem tem `ver_relatorios` vê `status_local` cru na linha do PDF. HTML e PDF aplicam o filtro em funções distintas. `app/relatorios/pdf_chamados.py:116`, `app/relatorios/views.py:799`, `app/relatorios/views.py:933`, `app/relatorios/views.py:974`, `app/docs/LEIS-UI.md:68`
3. **Estado fora do seletor.** `registrado`, `cancelado` e `superado` filtram normalmente pela URL. Um literal desconhecido devolve vazio sem correspondência. O seletor cai visualmente em **Todos**, e o próximo envio, inclusive o PDF, pode perder o recorte. `app/relatorios/views.py:767`, `app/relatorios/views.py:799`, `app/templates/relatorios/historico_chamados.html:55`, `app/templates/relatorios/historico_chamados.html:80`
4. **Vocabulário legado visível.** Titular e gestor ainda leem **Resolvido em** e, no ramo fechado, **Este chamado está fechado**. O manual mantém nomes antigos e o SLA escreve **chamado aberto há**. Há emojis legados em desacordo com L10. A tabela GLPI mostra o estado remoto por mapa próprio. No JS da fila, o código local fica no atributo de filtro e a célula mostra o verbo. Nos pushes conferidos, o corpo vem da mensagem ou do motivo. E-mail, outras notificações ou outros JS mostrando o código local **[nao verificado]**. `app/templates/chamados/detalhe.html:61`, `app/templates/chamados/detalhe.html:153`, `app/templates/chamados/detalhe_local.html:68`, `app/templates/chamados/detalhe_local.html:411`, `app/templates/core/manual.html:207`, `app/chamados/management/commands/alertar_chamados_sla.py:44`, `app/docs/LEIS-UI.md:120`, `app/chamados/glpi_client.py:126`, `app/templates/chamados/partials/tabela_chamados.html:43`, `app/templates/chamados/partials/_lista_chamados.html:80`, `app/templates/chamados/painel_gestao.html:392`, `app/chamados/services/acoes_chamado.py:310`, `app/chamados/services/disputa_emissao.py:1924`
5. **Vocabulário do gestor.** O gestor que abre o detalhe do titular pode ver **Com o DP** mesmo quando a própria fila lhe atribui um verbo. Esse vocabulário de espera já existia no detalhe. Também permanece no painel de turno, no fio e no modal administrativo, inclusive no fragmento de recusa do POST HTMX. `app/chamados/views.py:215`, `app/templates/chamados/detalhe_local.html:45`, `app/templates/chamados/partials/painel_chamado_turno.html:19`, `app/templates/chamados/fio_colaborador.html:192`, `app/templates/chamados/partials/modal_fio.html:103`, `app/chamados/views.py:1425`, `app/chamados/services/verbos.py:149`
6. **Crédito da fila e cartão podem divergir.** A pergunta conversacional segue o destino no cartão e cai no pai quando não tem destino. Na fila, o destino só recebe crédito se pertencer ao conjunto vivo; senão, o crédito pode voltar ao pai. Um destino cancelado ainda visível pode ter o formulário enquanto a fila credita o pai. Um destino vivo silenciado pode continuar no universo de crédito, com o cartão fora de Meu Atendimento. Com uma resposta e outra pergunta pendente, a fila pode priorizar **Validar** enquanto o cartão ainda pede resposta. `app/chamados/services/fio.py:98`, `app/chamados/services/fio.py:344`, `app/chamados/services/fio.py:602`, `app/chamados/services/raiox.py:65`, `app/chamados/services/raiox.py:150`, `app/chamados/services/raiox.py:166`, `app/chamados/catalogo/natureza.py:41`, `app/chamados/services/janela_colab.py:70`
7. **POST de comentário GLPI.** O formulário legado passa `chamado.pk` a uma rota cujo argumento é `ticket_id`. Quando divergem e o titular não tem outro chamado vinculado ao número enviado, o POST pode terminar em 404 antes do retorno ao detalhe. `app/templates/chamados/detalhe.html:127`, `app/chamados/urls.py:13`, `app/chamados/views.py:294`, `app/chamados/views.py:305`

Os 12 blobs conferidos coincidem com o diff fornecido. A identidade do commit no hash pedido fica **[nao verificado]**. A verificação executada nesta leitura foi o recorte do JavaScript com DOM e sessão simulados. Navegador real, suíte Django e incidência em produção **[nao verificado]**. `app/templates/chamados/meu_atendimento.html:152`, `app/templates/chamados/meu_atendimento.html:183`, `app/templates/chamados/meu_atendimento.html:197`, `x_1_diff.patch:1`, `x_9_red.txt:1`

## 17/12 19:24 · sessao 393e8333d34f · BO-[nome]-DESTRAVA · censo · origem=Code

RESUMO: achado | proximo: rodar o roteiro na sombra | onde: app/folha/retrato_folha.py:1103

A gaveta chama `portas_e_dias_da_linha` com o usuário e o portão da tela, depois passa os botões retornados a `o_que_fazer`. Se os botões não rendem texto e o fio gravado é `colab`, o resumo ainda usa a frase mensal. `app/colaboradores/views.py:1076` `app/folha/retrato_folha.py:1098`

```python
# Executar com bin/sonda_leitura.sh --sombra <arquivo.py>. bin/sonda_leitura.sh:239
# O anexo fornece totais, sem a lista dos pares. O recorte abaixo cruza a foto
# da competência com a célula, o defeito cadastral e o LIMBO vivos na sombra.
# Identidade com os 476 pares originais e tempo observado [nao verificado].
# app/folha/retrato_folha.py:1254 app/escala/models.py:1380 app/chamados/services/limbo_folgas.py:214
# DP sem edição do Plano e editor com os dois portões do Plano, em contas reais.
# Quando há mais de uma conta elegível, usa a primeira por PK.
# app/colaboradores/mixins.py:126 app/colaboradores/views.py:991 app/escala/views_plano_folgas.py:25

import json
import logging
import signal
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from datetime import date
from functools import lru_cache, partial
from io import StringIO
from unittest.mock import patch
from urllib.parse import parse_qs, urlsplit

from django.contrib.auth import get_user_model
from django.db import connection, transaction
from django.db.models import Q
from django.urls import resolve
from django.utils import timezone

from chamados.juizes import dias_trancados
from chamados.services.limbo_folgas import pais_limbo_vivos
from chamados.services.tarefa_do_dia import COLABORADOR, RESPONDER, carga_da_tarefa
from chamados.utils import pode_agir_chamado
from colaboradores.mixins import competencias_do_user
from colaboradores.models import Colaborador
from colaboradores.queries import empresas_visiveis
from colaboradores.views import _pode_abrir_porta_do_retrato, _pode_ver_retratos_na_gaveta
from escala.alimentacao import vinculo_cobre_a_data, vinculos_dos_dias
from escala.models import CelulaDia
from folha.export import competencia_entregue, motivo_do_veredito_retido
from folha.fora_da_folha import DESTRAVA
from folha.models import RetratoFolha
from folha.portas_retencao import ROTULOS_DO_BOTAO_DA_DATA
from folha.retrato_folha import linhas_por_colab_do_retrato, o_que_fazer, portas_e_dias_da_linha
from ponto.management.commands.e6_oraculo import dono_da_divergencia
from ponto.services.fechamento import competencia_do_fato

ANO = 2026
MESES = (11, 12)
PERFIS = ("DP", "editor_escala")
MOTIVO = "espelho_indefinida"
SAIDA = {
    f"{mes:02d}/{ANO}": {
        perfil: {"universo": 0, "a": 0, "b": 0, "outros": Counter(),
                 "falhas_leitura": Counter()}
        for perfil in PERFIS
    }
    for mes in MESES
}
AVISOS = []
PENDENTES = set(SAIDA)


class PrazoDaSonda(BaseException):
    pass


def encerrar_por_prazo(_sinal, _quadro):
    raise PrazoDaSonda()


def capturar_log(_logger, registro):
    # O calendário pode devolver desconhecimento depois de registrar a exceção.
    # Só saem nomes de funções e classes, sem mensagem, traceback ou identificador.
    # app/colaboradores/services/calendario.py:245 app/chamados/services/tarefa_do_dia.py:798
    if registro.levelno >= logging.WARNING and (
        registro.exc_info or registro.name == "colaboradores.services.calendario"
    ):
        erro = registro.exc_info[0] if registro.exc_info else None
        AVISOS.append(f"{registro.funcName}.{erro.__name__ if erro else 'Aviso'}")


def ler(etapa, funcao, *args):
    inicio = len(AVISOS)
    try:
        with transaction.atomic():
            valor = funcao(*args)
    except Exception as erro:
        return None, f"{etapa}.{type(erro).__name__}"
    avisos = sorted(set(AVISOS[inicio:]))
    if avisos:
        return None, f"{etapa}.{'+'.join(avisos)}"
    return valor, None


def escolher_usuarios():
    permissao = "rbac_ver_folha"
    contas = get_user_model().objects.filter(is_active=True, is_superuser=False).filter(
        Q(groups__permissions__codename=permissao) |
        Q(user_permissions__codename=permissao)
    ).distinct().order_by("pk")
    escolhidos = {}
    for usuario in contas.iterator(chunk_size=100):
        if not _pode_ver_retratos_na_gaveta(usuario):
            continue
        if _pode_abrir_porta_do_retrato(usuario, "plano_folgas"):
            escolhidos.setdefault("editor_escala", usuario)
        elif (competencias_do_user(usuario) & {"dp", "dp_rh"}
              or usuario.groups.filter(name__in=("dp", "dp_rh")).exists()):
            escolhidos.setdefault("DP", usuario)
        if len(escolhidos) == len(PERFIS):
            break
    return escolhidos


def universo(mes):
    # Escopo da gaveta e mesma junção de linhas que linha_do_colab.
    # app/colaboradores/views.py:973 app/folha/retrato_folha.py:970
    empresas = set(empresas_visiveis().values_list("pk", flat=True))
    fotos = {
        foto.empresa_id: linhas_por_colab_do_retrato(foto)
        for foto in RetratoFolha.objects.filter(empresa_id__in=empresas, mes=mes, ano=ANO)
    }
    candidatos = set()
    for linhas in fotos.values():
        for cid, linha in linhas.items():
            if not linha.get("colab"):
                continue
            registros = linha.get("motivos_por_dia") or [
                r for r in linha.get("tarefas_retencao", ()) if r.get("data")
            ]
            datas = (
                [r["data"] for r in registros if r["motivo"] == MOTIVO]
                if registros else linha.get("datas") or ()
            )
            candidatos.update((int(cid), date.fromisoformat(dia)) for dia in datas)

    pais = pais_limbo_vivos({cid for cid, _ in candidatos})
    candidatos = {(cid, dia) for cid, dia in candidatos if cid in pais}
    celulas = CelulaDia.objects.filter(
        colaborador_id__in={cid for cid, _ in candidatos},
        data__in={dia for _, dia in candidatos},
        veredito="indefinida",
    )
    pares = set()
    for celula in celulas:
        par = (celula.colaborador_id, celula.data)
        protestos = celula.protestos or ()
        if (par in candidatos and "PARCIAL_SEM_PERIODO" not in protestos
                and motivo_do_veredito_retido(celula, protestos) == MOTIVO):
            pares.add(par)

    vinculos = vinculos_dos_dias(pares)
    defeitos = {}
    por_pessoa = defaultdict(dict)
    for (cid, dia), ec in vinculos.items():
        if ec is None or not ec.tipo_escala_id:
            continue
        chave = (ec.pk, dia.year, dia.month)
        if chave not in defeitos:
            defeitos[chave] = ec.defeito_folga_nao_definida(dia)
        if defeitos[chave] and dono_da_divergencia((), False, folga_nao_definida=True) == "CADASTRO":
            por_pessoa[cid][dia] = ec

    colabs = Colaborador.objects.select_related("empresa").in_bulk(por_pessoa)
    return fotos, pais, colabs, por_pessoa, len(empresas - fotos.keys())


def c19(colab, datas, agora):
    # Uma carga por pessoa e competência para conferir a ação de cada data.
    # app/chamados/services/tarefa_do_dia.py:1235 app/chamados/juizes.py:1161
    carga = carga_da_tarefa([colab], min(datas), max(datas), agora)
    tarefas = {dia: carga.tarefa(colab, dia) for dia in datas}
    trancados = dict(zip(datas, dias_trancados([(colab, dia) for dia in datas])))
    return tarefas, trancados


def gaveta(linha, colab, usuario, agora):
    portas, dias = portas_e_dias_da_linha(
        linha, colab=colab, agora=agora, usuario=usuario,
        pode_abrir=partial(_pode_abrir_porta_do_retrato, usuario),
    )
    resumo = o_que_fazer(linha, hoje=agora.date(), portas_visiveis=portas)
    destrava = next(item["valor"] for item in resumo if item["chave"] == "destrava")
    por_data = defaultdict(list)
    for porta in portas:
        if porta.get("data"):
            por_data[porta["data"]].append(porta)
    return por_data, dias, destrava


def destino_certo(porta, colab, dia, ec, pai, usuario):
    tela = porta["tela"]
    if tela not in {"plano_folgas", "chamado", "central_chamados"}:
        return False
    if not _pode_abrir_porta_do_retrato(usuario, tela):
        return False
    url = urlsplit(porta["href"])
    if url.scheme or url.netloc:
        return False
    rota = resolve(url.path)
    consulta = parse_qs(url.query)
    if tela == "plano_folgas":
        # O Plano pode abrir a grade do mês civil com o vínculo acessível na grade.
        # app/chamados/services/tarefa_do_dia.py:945 app/escala/views_plano_folgas.py:46
        return (
            rota.view_name == "escala:plano_folgas"
            and consulta.get("empresa") == [str(colab.empresa_id)]
            and consulta.get("mes") == [str(dia.month)]
            and consulta.get("ano") == [str(dia.year)]
            and consulta.get("posto", [str(ec.posto_id)]) == [str(ec.posto_id)]
            and consulta.get("ec", [str(ec.pk)]) == [str(ec.pk)]
            and vinculo_cobre_a_data(ec, dia)
        )
    # O emissor grava o vínculo em escala_id. app/ponto/management/commands/detectar_ausencias.py:224
    if str((pai.contexto_json or {}).get("escala_id")) != str(ec.pk):
        return False
    if rota.view_name in {"chamados:painel_chamado_turno", "chamados:detalhe_local"}:
        alvo_certo = rota.kwargs.get("chamado_id") == pai.pk
    else:
        alvo_certo = (
            rota.view_name == "chamados:painel_gestao"
            and consulta.get("chamado_id") == [str(pai.pk)]
            and consulta.get("colab_id") == [str(colab.pk)]
        )
    return alvo_certo and pode_agir_chamado(usuario, pai)


@lru_cache(maxsize=None)
def entregue(empresa_id, mes, ano):
    return competencia_entregue(empresa_id, mes, ano)


def classificar(mes, colab, datas, pai, usuario, leitura, tarefas_e_trancas):
    portas, estados, destrava = leitura
    tarefas, trancados = tarefas_e_trancas
    totais = Counter()
    for dia, ec in datas.items():
        iso = dia.isoformat()
        tarefa = tarefas[dia]
        botoes = portas[iso]
        estado = estados.get(iso, {})
        if any(destino_certo(p, colab, dia, ec, pai, usuario) for p in botoes):
            comp = competencia_do_fato(colab, dia)
            if comp != (mes, ANO):
                rotulo = "Competência da data diverge da foto"
            elif trancados[dia]:
                rotulo = "Competência trancada"
            elif entregue(colab.empresa_id, *comp):
                rotulo = "Competência entregue"
            else:
                rotulo = "a"
        elif destrava == DESTRAVA["colab"]:
            # A frase é mensal. A ação RESPONDER é conferida na data,
            # inclusive quando o C19 não conseguiu publicar porta para o app.
            # app/folha/retrato_folha.py:1100 app/chamados/services/tarefa_do_dia.py:815
            if any(
                acao["acao"] == RESPONDER and acao["de"] == COLABORADOR
                for instancia in tarefa["instancias"] for acao in instancia["acoes"]
            ):
                rotulo = "Resposta devida no C19"
            elif tarefa["nao_sei"]:
                rotulo = "C19 sem leitura conclusiva"
            else:
                rotulo = "b"
        else:
            rotulo = (
                estado.get("rotulo")
                or " ou ".join(sorted({p["rotulo"] for p in botoes}))
                or ROTULOS_DO_BOTAO_DA_DATA.get(estado.get("estado"), "Sem rótulo na data")
            )
        totais[rotulo] += 1
    return totais


def rodar(agora):
    usuarios, erro_usuarios = ler("escolher_usuarios", escolher_usuarios)
    usuarios = usuarios or {}
    for mes in MESES:
        competencia = f"{mes:02d}/{ANO}"
        resultado = SAIDA[competencia]
        recorte, erro_recorte = ler("universo", universo, mes)
        if erro_recorte:
            for placar in resultado.values():
                placar["falhas_leitura"][erro_recorte] += 1
            PENDENTES.remove(competencia)
            continue
        fotos, pais, colabs, por_pessoa, fotos_ausentes = recorte
        total = sum(map(len, por_pessoa.values()))
        for perfil, placar in resultado.items():
            placar["universo"] = total
            if fotos_ausentes:
                placar["falhas_leitura"]["RetratoFolha ausente"] += fotos_ausentes
            if perfil not in usuarios:
                erro = erro_usuarios or "Conta elegível ausente"
                placar["falhas_leitura"][erro] += 1
                if total:
                    placar["outros"][f"Falha de leitura em {erro}"] += total

        for cid, datas in por_pessoa.items():
            colab = colabs.get(cid)
            linha = fotos.get(colab.empresa_id, {}).get(str(cid)) if colab else None
            if linha is None:
                for perfil in usuarios:
                    resultado[perfil]["outros"]["Sem linha na gaveta"] += len(datas)
                continue
            if not usuarios:
                continue
            tarefas, erro_c19 = ler("tarefa_do_dia", c19, colab, datas, agora)
            for perfil, usuario in usuarios.items():
                placar = resultado[perfil]
                leitura, erro_gaveta = ler("gaveta", gaveta, linha, colab, usuario, agora)
                erro = erro_gaveta or erro_c19
                if erro is None:
                    totais, erro = ler(
                        "classificar", classificar, mes, colab, datas, pais[cid],
                        usuario, leitura, tarefas,
                    )
                if erro:
                    placar["outros"][f"Falha de leitura em {erro}"] += len(datas)
                    continue
                placar["a"] += totais.pop("a", 0)
                placar["b"] += totais.pop("b", 0)
                placar["outros"].update(totais)
        PENDENTES.remove(competencia)


def executar():
    destino = StringIO()
    sinal_anterior = signal.signal(signal.SIGALRM, encerrar_por_prazo)
    signal.setitimer(signal.ITIMER_REAL, 27 * 60)
    falha = None
    try:
        with redirect_stdout(destino), redirect_stderr(destino):
            with patch.object(logging.Logger, "handle", capturar_log), transaction.atomic():
                with connection.cursor() as cursor:
                    cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
                    cursor.execute("SET LOCAL statement_timeout = '25s'")
                    cursor.execute("SELECT current_database(), transaction_timestamp()")
                    banco, instante = cursor.fetchone()
                if banco != "sombra":
                    raise RuntimeError("BancoForaDaSombra")
                with patch.object(timezone, "now", return_value=instante):
                    rodar(timezone.localtime(instante))
    except PrazoDaSonda:
        falha = "PrazoDaSonda"
    except Exception as erro:
        falha = f"executar.{type(erro).__name__}"
    finally:
        signal.setitimer(signal.ITIMER_REAL, 0)
        signal.signal(signal.SIGALRM, sinal_anterior)

    if falha:
        for competencia in PENDENTES:
            for placar in SAIDA[competencia].values():
                placar["falhas_leitura"][falha] += 1
                faltam = placar["universo"] - placar["a"] - placar["b"] - sum(placar["outros"].values())
                if faltam:
                    placar["outros"][f"Falha de leitura em {falha}"] += faltam
    print(json.dumps(SAIDA, ensure_ascii=False, sort_keys=True))


executar()
```

## 17/12 19:24 · sessao b3ddd7203b03 · FOLHA-ESTRATIFICA-1712-1845 · censo · origem=Code

RESUMO: seis causas com FP admitem aperto por fato do dia, e a cobertura dos 416 FN da 09 segue [nao verificado] | proximo: rodar o roteiro na sombra | onde: x_7_saida_estrat1.txt:3

### Apertos

| Causa | Predicado da rodada 2 |
|---|---|
| `batida_criada` e `ajuste_manual_de_batida` | Exigir criação posterior à derivação e mudança de entrada, saída ou pausa no turno fechado que o juiz atribui à competência. Rejulgar a geometria em memória sem as marcas criadas no intervalo. Para o ajuste manual, retirar somente as marcas de origem `manual`. `app/ponto/services/fechamento.py:833` · `app/ponto/turnos.py:2992` · `app/ponto/turnos.py:3140` · `app/ponto/turnos.py:3226` |
| `ausencia_lancada_decidida_ou_editada` | Exigir que o ato posterior mude o insumo da ausência aprovada que vence a cobertura de um dia. Ler a trilha de situação, tipo, datas, minutos e pontas. `app/ponto/services/ausencia.py:164` · `app/ponto/services/ausencia.py:1139` · `app/ponto/services/ausencia.py:1267` · `app/ponto/turnos.py:2888` · `app/ponto/turnos.py:2901` · `app/ponto/views.py:3068` |
| `vinculo_alterado` | Exigir foto anterior e posterior com campo consumido. Resolver o vínculo e comparar vigência efetiva, trabalho previsto, ciclo, marcos, pausas e feriado do dia. Um registro de `HistoricoVinculo` sem par de fotos fica como lacuna. `app/colaboradores/services/vinculo.py:29` · `app/escala/alimentacao.py:281` · `app/escala/models.py:1208` · `app/escala/models.py:1512` · `app/ponto/services/fechamento.py:935` |
| `decisao_he_alterada` | Exigir transição posterior do estado **efetivo** naquele dia e passagem pelo ramo que o consome. Na janela de um par, a autorização precisa mudar o recorte de uma ponta. Em dia sem previsto, a transição precisa mudar o bloqueio do par. A recusa do sistema mantém seu efeito no motor após a revogação. `app/ponto/portas/he.py:61` · `app/ponto/portas/he.py:438` · `app/ponto/motor_calculo_v2.py:1583` · `app/ponto/motor_calculo_v2.py:1612` · `app/ponto/motor_calculo_v2.py:1878` · `app/ponto/motor_calculo_v2.py:1930` |
| `liberacao_l097_da_folga_no_feriado` | Exigir pouso posterior e par positivo no ramo real de folga com escala certa, feriado do turno, previsto zero, janela vigente e ciclo elegível. O estado efetivo do dia precisa cair na condição de liberação introduzida por `b81fa076e`. `app/ponto/motor_calculo_v2.py:1620` · `app/ponto/motor_calculo_v2.py:1637` · `app/docs/RELATO-ARQUIVO.md:57960` |
| `cauda_do_turno_que_cruza_na_janela_he` | Exigir pouso posterior e cauda **líquida positiva** num par fechado que chega ao ramo de `60b7c7c0a`. Observar o marco da base da HE e o trabalhado depois do desconto da pausa no motor real. `app/ponto/motor_calculo_v2.py:1927` · `app/ponto/motor_calculo_v2.py:1945` · `app/ponto/motor_calculo_v2.py:3063` · `app/ponto/motor_calculo_v2.py:3093` · `app/docs/RELATO.md:7113` |

### Causas novas e conferência

- **10.** Dos 29 FN, 17 têm turno que cruza a meia-noite, cinco têm intervalo sem horário e dez têm jornada fechada de até 4 h sem pausa batida. São contagens marginais. Testaria `54f9b267e` quando a herança troca o dia efetivo do par **e** muda a incidência de feriado, e `03e430f59` quando um par da dobra tem supressão de intrajornada que sai da HE100. O roteiro também testa `0d1e5ddf5` quando a troca da âncora muda o recorte de uma ponta. A cobertura desses predicados sobre os 29 FN é [nao verificado]. `x_7_saida_estrat1.txt:3` · `app/ponto/motor_calculo_v2.py:2663` · `app/ponto/motor_calculo_v2.py:3105` · `app/ponto/motor_calculo_v2.py:1994` · `app/docs/RELATO.md:14896` · `app/docs/RELATO-ARQUIVO.md:58555` · `app/docs/RELATO.md:10229`
- **12.** Um dos dois FN tem jornada fechada de até 4 h sem pausa batida. O atributo a medir é a combinação com **pausa contratual só por duração** no mesmo dia. A c56 trata esse ramo, e o RELATO registra construção em 17/12 às 17:32, depois do instante fixo da sonda. Commit de pouso aplicável aos dois FN e causa do segundo FN [nao verificado]. O roteiro conta a combinação como atributo diagnóstico, sem crédito causal. `x_7_saida_estrat1.txt:3` · `app/escala/models.py:241` · `app/ponto/motor_calculo_v2.py:3525` · `app/docs/RELATO.md:9339`
- **09.** Aplicar os mesmos predicados de motor às quatro competências. Para testar exposição com derivação ausente, o roteiro usa a lavratura diária disponível e o TXT vigente como referência da foto exportada, registrando o uso desse substituto. O x_7 tem 412 FN sem `derivado_em`. A data do TXT estabelece a exportação, e a associação da linha mensal atual àquela foto fica [nao verificado] quando falta o carimbo. A lista de regras inclui também O263, O263-FT, O271 e O272, com seus atributos diários. Cobertura dos 416 sem ajuste [nao verificado]. `x_7_saida_estrat1.txt:3` · `app/ponto/models.py:379` · `app/ponto/models.py:459` · `app/folha/models.py:80` · `app/folha/export.py:700` · `app/docs/RELATO-ARQUIVO.md:42625` · `app/docs/RELATO-ARQUIVO.md:43672`
- **Medição.** FN de uma causa isolada é o total rotulado pelo juiz menos os afetados capturados por ela. O JSON conserva o formato do x_6 e acrescenta a métrica e a variação por causa e para a união. As chaves internas servem aos cruzamentos ORM e à projeção TXT do x_6. A saída traz agregados. Execução e tempo real da rodada 2 [nao verificado]. `x_7_saida_estrat1.txt:3` · `app/folha/export.py:802` · `app/ponto/management/commands/aplicar_09_corte_b.py:71` · `app/ponto/services/fechamento.py:627`

```python
import io
import json
import logging
import signal
import sys
from collections import Counter, defaultdict
from contextlib import ExitStack, contextmanager, redirect_stderr, redirect_stdout
from copy import copy
from datetime import date, datetime, time, timedelta
from decimal import Decimal
from itertools import combinations
from types import SimpleNamespace
from unittest.mock import patch

sys.dont_write_bytecode = True

ANO = 2026
MESES = (9, 10, 11, 12)
AGORA = datetime.fromisoformat("2026-12-17T02:21:04.520076-03:00")
DIA = timedelta(days=1)
EPS = Decimal("0.000001")
ZERO = Decimal(0)
ESPERADO = {10: 161, 11: 0, 12: 4}

CRIADA = "batida_criada"
MANUAL = "ajuste_manual_de_batida"
RETRATADA = "batida_retratada_ou_reapresentada"
AUSENCIA = "ausencia_lancada_decidida_ou_editada"
VINCULO = "vinculo_alterado"
HE = "decisao_he_alterada"
ANCORA_HE = "janela_he_ancorada_no_dia_do_turno"
L097 = "liberacao_l097_da_folga_no_feriado"
HERANCA = "feriado_herdado_pelo_dia_do_turno"
CAUDA = "cauda_do_turno_que_cruza_na_janela_he"
DOBRA = "dobra_de_feriado_sem_intrajornada_suprimida"
NOTURNO = "noturno_sem_a_pausa_batida"
FOLGA = "folga_trabalhada_sem_marco_da_janela"
PONTUALIDADE = "pontualidade_no_motor_comercial"
PAUSA = "pausa_batida_recortada_na_janela_efetiva"

DADOS = (
    CRIADA, RETRATADA, MANUAL, "celula_gerada", "celula_regenerada",
    "celula_editada", "escala_mudou_no_dna", "contrato_intervalo_mudou_no_dna",
    "justificativa_aprovada", AUSENCIA, HE, VINCULO,
    "ajuste_automatico_de_escala", "template_editado_no_admin",
    "feriado_alterou_alcance",
)

# Intervalos de pouso segundo as fontes citadas acima. Quando a fonte informa [nao verificado]
# apenas o dia, o intervalo é o dia inteiro.
POUSOS = {
    ANCORA_HE: ("0d1e5ddf5", "2026-11-25T06:30:00", "2026-11-25T06:40:00"),
    L097: ("b81fa076e", "2026-11-29T20:30:00", "2026-11-29T21:02:00"),
    HERANCA: ("54f9b267e", "2026-12-04T19:33:00", "2026-12-04T20:26:00"),
    CAUDA: ("60b7c7c0a", "2026-12-05T11:40:41", "2026-12-05T11:40:41"),
    DOBRA: ("03e430f59", "2026-11-29T09:20:00", "2026-11-29T09:22:00"),
    NOTURNO: ("5d157d1f", "2026-10-13T15:30:00", "2026-10-13T15:40:00"),
    FOLGA: ("8c851906", "2026-10-14T18:20:00", "2026-10-14T18:30:00"),
    PONTUALIDADE: ("7ea7d4028", "2026-10-15T12:20:00", "2026-10-15T12:30:00"),
    PAUSA: ("aad64415", "2026-10-14T00:00:00", "2026-10-15T00:00:00"),
}
POUSOS = {
    causa: (commit, datetime.fromisoformat(inicio + "-03:00"), [nao verificado]
            datetime.fromisoformat(fim + "-03:00"))
    for causa, (commit, inicio, fim) in POUSOS.items() [nao verificado]
}
FILTROS = DADOS + tuple(POUSOS)
FILTROS_R1 = set(DADOS) | {ANCORA_HE, L097, HERANCA, CAUDA}
FONTES_INCOMPLETAS = (
    "contrato_intervalo_historico_completo_do_template",
    "rubrica_data_da_alteracao",
    "feriado_data_de_importacao_sem_trilha",
    "restauracao_direta_do_mensal_data_da_derivacao_original",
)

# x_7_saida_estrat1.txt:3. Pares (afetadas capturadas, FP) da R1.
R1_CAUSAS = {
    9: {CRIADA: (3, 0), VINCULO: (2, 3), CAUDA: (1, 0)},
    10: {CRIADA: (1, 1), MANUAL: (0, 1), AUSENCIA: (3, 2),
         VINCULO: (15, 33), L097: (11, 14), CAUDA: (102, 32)},
    11: {CRIADA: (0, 1), AUSENCIA: (0, 1), VINCULO: (0, 19)},
    12: {HE: (2, 60)},
}
R1_UNIAO = {
    9: (5, 3, 416, 155), 10: (132, 82, 29, 410),
    11: (0, 21, 0, 593), 12: (2, 60, 2, 527),
}
R1_AFETADAS = {9: 421, 10: 161, 11: 0, 12: 4}


class PrazoDaSonda(BaseException):
    pass


class DescartarSaida(io.TextIOBase):
    def write(self, texto):
        return len(texto)


class Leituras:
    def __init__(self, transacao):
        self.transacao = transacao
        self.falhas = defaultdict(Counter)
        self.incertos = set()

    def obter(self, fonte, consulta, padrao, chaves=()):
        try:
            with self.transacao.atomic():
                return consulta()
        except Exception as exc:
            self.falhas[fonte][type(exc).__name__] += 1
            self.incertos.update(chaves)
            return padrao


def dec(valor):
    return None if valor is None else Decimal(str(valor))


def publicar(somas):
    return {campo: float(round(valor, 6)) for campo, valor in sorted(somas.items())}


def agrupar(linhas, chave):
    grupos = defaultdict(list)
    for linha in linhas:
        grupos[chave(linha)].append(linha)
    return grupos


def por_pessoa(linhas):
    return agrupar(linhas, lambda linha: linha.colaborador_id)


def dias_de(ini, fim):
    return (ini + n * DIA for n in range((fim - ini).days + 1))


def data_foto(valor):
    return date.fromisoformat(valor) if valor not in (None, "", "None") else None


def hora_foto(valor):
    return time.fromisoformat(valor) if valor not in (None, "", "None") else None


def posterior(instante, referencia):
    return bool(referencia and instante and referencia < instante <= AGORA)


def fotos(log):
    antes, depois = log.valor_antes, log.valor_depois
    return (antes if isinstance(antes, dict) else None,
            depois if isinstance(depois, dict) else None)


def campos_mudados(antes, depois, campos):
    return {c for c in campos if c in antes and c in depois and antes[c] != depois[c]}


def contrato_dna(dna):
    marcos = dna.get("marcos") or {}
    return (dna.get("intervalo_livre"), *(marcos.get(c) for c in
             ("hii", "hfi", "hii2", "hfi2")))


class Evidencias:
    def __init__(self, gravados, janelas, entregas, dias_lavrados):
        self.gravados = gravados
        self.janelas = janelas
        self.entregas = entregas
        self.dias_lavrados = dias_lavrados
        self.fatos = defaultdict(set)
        self.atributos = defaultdict(set)
        self.estados_he = defaultdict(list)

    def dentro(self, chave, dia):
        return chave in self.janelas and self.janelas[chave][0] <= dia <= self.janelas[chave][1]

    def marcar(self, chave, dia, instante, causa):
        if self.dentro(chave, dia) and posterior(instante, self.gravados[chave].derivado_em):
            self.fatos[chave].add(causa)

    def pouso(self, chave, dia, causa): [nao verificado]
        if not self.dentro(chave, dia):
            return
        _, inicio, fim = POUSOS[causa]
        f = self.gravados[chave]
        txt = self.entregas.get(f.colaborador.empresa_id)
        carimbo_txt = txt.gerado_em if txt else None
        diaria = self.dias_lavrados.get((chave, dia))
        referencias = [v for v in (f.derivado_em, diaria, carimbo_txt) if v]
        atributos = self.atributos[chave]
        if not referencias:
            atributos.add("regra_de_motor_sem_referencia_temporal")
            return
        ref = max(referencias)
        if inicio <= ref < fim:
            atributos.add("carimbo_na_faixa_do_pouso_" + causa)
        if ref < inicio and fim <= AGORA:
            if f.derivado_em is None:
                atributos.add("regra_de_motor_sem_derivacao_mensal")
                if carimbo_txt:
                    atributos.add("referencia_txt_sem_derivacao_mensal")
            atributos.add("exposicao_" + causa)
            self.fatos[chave].add(causa)


def estado_he(foto, modelo):
    if not foto:
        return None
    estado = foto.get("estado")
    if foto.get("origem") == modelo.ORIGEM_SISTEMA and estado == modelo.NAO:
        return estado
    return estado if not foto.get("revogada_em") else None


def ler_decisoes(e, linhas, logs, leituras):
    from ponto.models import DecisaoHE

    for he in linhas:
        chave, dia = he.colaborador_id, he.data
        if not e.dentro(chave, dia):
            continue
        for log in logs.get(("DecisaoHE", he.pk), ()):
            antes, depois = fotos(log)
            if depois is None or "estado" not in depois:
                continue
            if antes is None and log.valor_antes is not None:
                continue
            estado_anterior, estado_posterior = (
                estado_he(f, DecisaoHE) for f in (antes, depois)
            )
            if estado_anterior != estado_posterior and posterior(
                log.criado_em, e.gravados[chave].derivado_em
            ):
                e.estados_he[chave, dia].append((log.criado_em, estado_anterior, estado_posterior))
        if not logs.get(("DecisaoHE", he.pk)) and any(
            posterior(t, e.gravados[chave].derivado_em)
            for t in (he.decidida_em, he.atualizada_em, he.revogada_em)
        ):
            e.atributos[chave].add("decisao_he_sem_foto_do_estado")


def recorte(j, entrada, saida, dia, *, com_cauda):
    from ponto import janela_he as janela
    from escala.servico_jornada import turno_cruza_meia_noite

    entrada_util, _, _ = janela.entrada_efetiva(
        entrada, j["hi"], piso_min=j["piso"], teto_min=j["teto_entrada"],
        extra_min=j.get("extra_antes") or 0, dia=dia,
    )
    saida_util = base = saida
    if j["saida_ativa"] and j["hf"]:
        marco = janela.marco_de_saida(saida, j["hi"], j["hf"], entrada, dia=dia)
        corte, fora, _ = janela.saida_efetiva(
            saida, marco, piso_min=j["piso"], teto_min=j["teto_saida"],
            extra_min=j.get("extra_depois") or 0, dia=dia,
        )
        if fora:
            base = corte
            if not (com_cauda and turno_cruza_meia_noite(j["hi"], j["hf"])):
                saida_util = corte
    base = min(max(base, entrada_util), saida_util)
    return (entrada_util, saida_util, base) if saida_util > entrada_util else None


@contextmanager
def observar_motor(e):
    from escala.services.escala_certa import escala_certa_no_dia
    from ponto import motor_calculo_v2 as m
    from ponto.models import DecisaoHE

    base = m.MotorBase
    janela_original = base._janela_do_dia
    bloquear_original = base._dia_sem_previsto_fora_da_janela
    noturno_original = base._escrever_noturnas
    pontualidade_original = base._julgar_pontualidade
    dobra_original = base._escrever_dobra_do_dia

    def chave_motor(motor):
        return (getattr(motor, "_colab_do_calculo", None)
                or getattr(getattr(motor, "_ec", None), "colaborador_id", None))

    def janela_observada(motor, entrada, saida=None):
        j = janela_original(motor, entrada, saida)
        chave = chave_motor(motor)
        if j is None or saida is None or entrada is None or entrada >= saida:
            return j
        dia = j["dia"]
        if not e.dentro(chave, dia):
            return j

        com_cauda = motor.CAUDA_DO_TURNO_QUE_CRUZA_NO_TRABALHADO
        geometria = recorte(j, entrada, saida, dia, com_cauda=com_cauda)
        if geometria != (entrada, saida, saida):
            for instante, antes, depois in e.estados_he.get((chave, dia), ()):
                if (antes == DecisaoHE.AUTORIZADO) != (depois == DecisaoHE.AUTORIZADO):
                    e.marcar(chave, dia, instante, HE)

        civil = m.localizar(entrada).date()
        if not j["autorizado"] and civil != dia:
            antigo = recorte(j, entrada, saida, civil, com_cauda=com_cauda)
            if antigo != geometria:
                e.pouso(chave, dia, ANCORA_HE) [nao verificado]
        return j

    def bloqueio_observado(motor, dia, entrada, periodo):
        chave = chave_motor(motor)
        if not e.dentro(chave, dia) or entrada is None or periodo.saida is None:
            return bloquear_original(motor, dia, entrada, periodo)

        trabalhado = float(periodo.minutos_trabalhados or 0)
        folga = bool(getattr(motor, "_folga_do_par", {}).get(m.localizar(entrada)))
        feriado = motor.eh_feriado(dia)
        elegivel = False
        if (trabalhado > 0 and (folga or feriado)
                and motor._empresa_da_janela_do_dia(dia) is not None
                and motor._previsto_do_dia(dia) == 0):
            certa = not folga or escala_certa_no_dia(
                chave, dia, getattr(motor, "_escala_certa_cache", None),
            )
            if certa:
                elegivel = (folga and feriado and getattr(motor.escala, "tipo_ciclo", None)
                            not in m.CICLOS_FERIADO_SIMPLES)
                motor._carregar_decisoes_he()
                estados = motor._he_decisoes
                if estados is not None:
                    def libera(estado):
                        return (estado == DecisaoHE.AUTORIZADO
                                or (elegivel and estado != DecisaoHE.NAO))

                    for instante, antes, depois in e.estados_he.get((chave, dia), ()):
                        if libera(antes) != libera(depois):
                            e.marcar(chave, dia, instante, HE)
                    estado = estados.get(dia)
                    if elegivel and estado not in (DecisaoHE.NAO, DecisaoHE.AUTORIZADO):
                        e.pouso(chave, dia, L097) [nao verificado]

        civil = m.localizar(entrada).date()
        if (trabalhado > 0 and civil != dia and feriado != motor.eh_feriado(civil)
                and (motor.feriado_em_dobra or elegivel)):
            e.pouso(chave, dia, HERANCA) [nao verificado]

        retorno = bloquear_original(motor, dia, entrada, periodo)
        if (getattr(periodo, "saida_da_base_da_he", None) is not None
                and float(periodo.minutos_trabalhados or 0)
                > float(periodo.minutos_base_da_he or 0) + float(EPS)):
            e.pouso(chave, dia, CAUDA) [nao verificado]

        if folga and periodo.minutos_trabalhados and motor._empresa_da_janela_do_dia(dia):
            marcos = getattr(motor, "_marcos_do_dia_fn", None)
            hi, hf, *_ = (marcos(dia) or (None, None)) if callable(marcos) else (None, None)
            if hi and hf:
                # Reexecuta a janela antiga da folga sobre uma cópia do estado.
                sonda = copy(motor)
                sonda.__dict__ = motor.__dict__.copy()
                sonda._folga_do_par = dict(motor._folga_do_par)
                sonda._folga_do_par[m.localizar(entrada)] = False
                for atributo in ("_janela_fora_por_l084", "_cadastro_x_realidade"):
                    setattr(sonda, atributo, list(getattr(sonda, atributo, ()) or ()))
                sonda._l084_do_dia_acusado = set(getattr(sonda, "_l084_do_dia_acusado", ()) or ())
                j = janela_original(sonda, entrada, periodo.saida)
                if j and not j["autorizado"] and recorte(
                    j, entrada, periodo.saida, j["dia"], com_cauda=False
                ) != (entrada, periodo.saida, periodo.saida):
                    e.pouso(chave, dia, FOLGA) [nao verificado]
        return retorno

    def noturno_observado(

[truncado em 20000 de 55555 caracteres]

## 17/12 19:21 · sessao 9feb903084bc · EC141-JORNADA-42H-1012-1110 · construtor · origem=Code

RESUMO: achado 7 | proximo: Code rodar a suíte e os mutantes na pista | onde: app/core/regua_cct.py:356

Diff entregue na cópia. Seis casos passaram na conferência local e falharam com os mutantes abaixo. Usei leituras simuladas para a régua e um resolvedor de rotas por AST para executar o gerador do selo. A suíte com Django e o `mypy` ficam [nao verificado]. [nao verificado]

### Sete falhas do x_1

1. **`test_sem_sindicato_devolve_legal`** — A comparação de junho ainda esperava o dicionário anterior à cad1. Agora exige também 2640 minutos, um repouso e a fonte da fase geral. `app/core/tests/test_regua_para.py:38`
2. **`test_date_continua_passando`** — O `date` válido passava pela guarda, mas a comparação de agosto desconhecia as três chaves. A expectativa inclui a vigência da data e mantém a asserção sobre a fonte convencional. Quando falta vigência, a régua devolve `None`, `None` e `falta cadastro de carga semanal`. `app/core/tests/test_regua_valida_tipo.py:74`, `app/core/regua_cct.py:310`
3. **`test_regua_para_LE_a_aplicacao_de_convencao`** — A cad1 transferiu a consulta para fora do corpo examinado pelo selo. `regua_para` voltou a chamar `_aplicacao_vigente` diretamente. Comparei as respostas da cad1 e da cad3 em 54 combinações com leituras simuladas. `app/core/regua_cct.py:356`, `app/core/regua_cct.py:389`, `app/core/tests/test_regua_pela_empresa.py:312`
4. **`test_o_numero_do_E0_esta_de_pe`** — O E0 ainda esperava 39 consumidos e 64 declarações. Agora exige 45 consumidos e 72 declarações, com os seis campos de `CargaSemanal` nomeados: `inicio`, `fim`, `posto`, `minutos_semana`, `repousos_semana` e `ativo`. `app/core/configuracao_efeito.py:237`, `app/core/tests/test_contract_configuracao_nao_mente.py:255`
5. **`test_mypy_zero`** — `queryset=None` deixava o tipo de `posto` sem inferência no x_1. O campo recebeu a anotação `ModelChoiceField[Posto]`. O resultado do selo está [nao verificado]. `app/core/views_config.py:452`, `app/core/tests/test_contract_mypy.py:19`
6. **`test_MORDE_o_mmd_commitado_bate_com_o_codigo`** — O mapa ainda contava 199 rotas de escrita. O gerador contou 202 e gravou `MAPA.md`. O `ARQUITETURA.mmd` regenerado saiu byte a byte igual. `app/core/urls.py:54`, `app/docs/MAPA.md:239`, `app/core/management/commands/gerar_diagrama.py:911`
7. **`test_MORDE_uma_aresta_a_mais_no_mmd_derruba_o_selo`** — Depois de restaurar o diagrama, o teste ainda encontrava o mapa antigo e recebia `rc=1`. Com os dois arquivos conferidos pelo gerador, a checagem final voltou a `rc=0`. `app/core/tests/test_selo_diagrama_do_codigo.py:85`, `app/core/tests/test_selo_diagrama_do_codigo.py:98`

### Mutantes isolados

**1. Retirar a carga do retorno sem aplicação de CCT.** Cai `test_sem_sindicato_devolve_legal`.

```diff
--- a/app/core/regua_cct.py
+++ b/app/core/regua_cct.py
@@ -395,3 +395,3 @@
                             % ('empate' if motivo.startswith('empate') else 'sem aplicacao',
-                               getattr(_emp, 'razao_social', '') or getattr(_emp, 'pk', '?'))) | carga
+                               getattr(_emp, 'razao_social', '') or getattr(_emp, 'pk', '?')))
     r = {c: getattr(sind, c, REGUA_LEGAL[c]) for c in _CAMPOS}
```

**2. Retirar a carga do retorno para empresa sem regime declarado.** Cai `test_date_continua_passando`.

```diff
--- a/app/core/regua_cct.py
+++ b/app/core/regua_cct.py
@@ -387,3 +387,3 @@
         return _regua_legal(tipo_ciclo, 'legal (empresa sem regime declarado: %s)'
-                            % (getattr(_emp, 'razao_social', '') or getattr(_emp, 'pk', '?'))) | carga
+                            % (getattr(_emp, 'razao_social', '') or getattr(_emp, 'pk', '?')))
     sind, motivo = _aplicacao_vigente(_emp, praca, competencia)
```

**3. Trocar a consulta vigente por uma resposta fixa.** Cai `test_regua_para_LE_a_aplicacao_de_convencao`.

```diff
--- a/app/core/regua_cct.py
+++ b/app/core/regua_cct.py
@@ -388,3 +388,3 @@
                             % (getattr(_emp, 'razao_social', '') or getattr(_emp, 'pk', '?'))) | carga
-    sind, motivo = _aplicacao_vigente(_emp, praca, competencia)
+    sind, motivo = None, 'sem_aplicacao'
     if sind is None:
```

**4. Trocar os estados de `ativo` e `fonte`, preservando os totais.** Cai a asserção nominal do E0.

```diff
--- a/app/core/configuracao_efeito.py
+++ b/app/core/configuracao_efeito.py
@@ -241,4 +241,4 @@
     ('CargaSemanal', 'repousos_semana'): (CONSUMIDO, None, 'core/regua_cct.py::regua_para: repousos_semana'),
-    ('CargaSemanal', 'ativo'): (CONSUMIDO, None, 'core/regua_cct.py::regua_para: apenas vigências ativas'),
-    ('CargaSemanal', 'fonte'): (CADASTRO, None, 'core/regua_cct.py::regua_para: procedência em carga_fonte'),
+    ('CargaSemanal', 'ativo'): (CADASTRO, None, 'core/regua_cct.py::regua_para: apenas vigências ativas'),
+    ('CargaSemanal', 'fonte'): (CONSUMIDO, None, 'core/regua_cct.py::regua_para: procedência em carga_fonte'),
     ('CargaSemanal', 'motivo'): (CADASTRO, None, 'core/services/carga_semanal.py: trilha da criação e correção'),
```

**5. Remover a anotação de `posto`.** O RED esperado é `[var-annotated]` em `test_mypy_zero` [nao verificado].

```diff
--- a/app/core/views_config.py
+++ b/app/core/views_config.py
@@ -451,3 +451,3 @@
 class FormCargaSemanal(FormMotivoCargaSemanal):
-    posto: 'forms.ModelChoiceField[Posto]' = forms.ModelChoiceField(
+    posto = forms.ModelChoiceField(
         queryset=None, label='Posto', required=False, empty_label='Regra geral',
```

**6. Restaurar a contagem antiga no mapa.** Caem os dois selos do diagrama com `DIVERGE: docs/MAPA.md`.

```diff
--- a/app/docs/MAPA.md
+++ b/app/docs/MAPA.md
@@ -239,2 +239,2 @@
-- portas de escrita no codigo: 202 · portas sem trilha (sem registrar_log no fonte da view): 177 -- core/portas_da_tela.py::portas_do_codigo (a metade estatica do censo), urlconf config.urls_ci
+- portas de escrita no codigo: 199 · portas sem trilha (sem registrar_log no fonte da view): 174 -- core/portas_da_tela.py::portas_do_codigo (a metade estatica do censo), urlconf config.urls_ci
 - padroes proibidos: 0 -- sem varredor de sitio novo: nao sei
```

**7. Deixar uma aresta extra no diagrama de partida.** Cai a checagem após a restauração em `test_MORDE_uma_aresta_a_mais_no_mmd_derruba_o_selo`.

```diff
--- a/app/docs/ARQUITETURA.mmd
+++ b/app/docs/ARQUITETURA.mmd
@@ -435,2 +435,3 @@
     vg_hasner_esteira_timer -.->|mede| ct_4
   end
+  c_gerar_celulas --> c_health_crawl
```

## 17/12 19:19 · sessao ebb0fced0dea · PAUTA-09-TERCEIRO-LADO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: explicitar o recorte do realizado e provar com folga trabalhada | onde: app/pautas/management/commands/pauta_pago_x_devido_exportada.py:177

## BLOQUEIO

**A filha apresenta o realizado da rubrica como soma da grade inteira.** O código soma apenas `trabalho` e `ausencia` e limita o realizado de cada dia ao previsto daquele dia. A árvore já traz o contraexemplo de uma folga com 240 minutos na grade que ficam fora da soma. Com previsto pago positivo e uma janela assim zerada para a rubrica, a filha imprime “a grade soma 0 minutos previstos e 0 minutos realizados”. O zero da rubrica está correto. A frase precisa dizer quais minutos entram na conta e que o realizado tem teto diário pelo previsto. O teste novo apaga a ata ao trocar trabalho por folga, então exige essa frase sem exercitar a folga com realizado positivo. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:173` · `app/ponto/services/dia_pago.py:421` · `app/escala/tests/test_montador_realizado_pela_autoridade.py:484` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:230`

**Demais casos.** Folga fica fora da soma. Ausência, inclusive férias e afastamento quando lavrados como `ausencia`, entra em `dias_previstos` mesmo com zero minutos. Dia incerto marcado `sem_ancora` entra se for `trabalho` ou `ausencia`, e também alimenta `dias_incertos`. Desligado fora do universo dá `sem_devido`. Para quem entra no universo, dias `fora_vinculo` ficam fora da soma, e todos os dias dentro do vínculo em `sem_celula` dão `sem_devido`, sem filha. A frase adicional usa a contagem de dias do resultado. O anexo relata zero dia sem célula física nos quatro casos e um dia previsto com zero minutos para col212. Minutos brutos por dia e pagamento efetivo no Domínio estão [nao verificado]. `app/escala/utils.py:1275` · `app/ponto/services/fechamento.py:556` · `app/ponto/services/fechamento.py:1289` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:128` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:180` · `x_6_causa.md:5`

## Leitores, divergência e gravado

- **Dry, escrita e reversão.** A mesma lista ordenada vai para o stdout e para a escrita sob a cabeça. O comando conta filhas no stdout e `escritas` por cabeça. A reversão lê os PKs, usa o prefixo como guarda e cancela cada Pauta elegível, preservando as feitas. O teto de 500 caracteres vem do modelo e o empacotador valida o texto com prefixo antes da escrita. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:169` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:213` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:279` · `app/pautas/services.py:145` · `app/pautas/models.py:89`
- **Telas e contadores.** A aba DP inclui filhas como linhas próprias e também mostra respostas no fio por data de criação. O Copiloto renderiza o corpo como texto. Cada filha nova soma uma não lida ao DP quando criada, sem prazo. O helper por âncora também conta as filhas vivas. Nos leitores localizados, a ordem serve à apresentação, à comparação textual ou ao percurso dos PKs. Leitor que interprete a primeira filha como número [nao verificado]. `app/pautas/models.py:134` · `app/pautas/views.py:37` · `app/templates/core/_copiloto.html:417` · `app/pautas/services.py:345` · `app/pautas/services.py:357` · `app/pautas/services.py:382`
- **Pauta antiga.** `_diz_existente` compara a lista completa das filhas não canceladas com o prefixo, em ordem de PK. Só a diferença de texto já produz o aviso e `ja_divergente=1`. A pessoa segue no mesmo balde, com `ja_existia=1` e `escritas=0`. A divergência por si só termina normalmente, sem alterar a Pauta. A rodada com `--escrever` ainda cria o arquivo de reversão, sem PK novo para esse caso. Ato do DP ou de consumidor externo a partir do aviso [nao verificado]. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:155` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:188` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:208` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:238` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:247`
- **Gravado da 09.** A b9 monta a nota com valores em memória e acrescenta zero consultas de apuração. Na escrita, cada nota acrescenta uma chamada ao escritor de Pauta, com inserção, trilha e atualização do contador. No diff acumulado contra a main, `calcular_devido=True` passa a percorrer a apuração para a 09 guardada. O caminho `somente_leitura=True` entrega o mensal em memória e deixa a lavratura de `DiaPago` fora do ato. O teste da 09 compara todas as colunas de ambos antes e depois. Igualdade byte a byte em produção [nao verificado]. `x_1_diff.patch:1` · `x_2_delta_b9.patch:1` · `app/pautas/services.py:203` · `app/ponto/services/fechamento.py:720` · `app/ponto/services/fechamento.py:766` · `app/ponto/services/fechamento.py:1356` · `app/ponto/services/fechamento.py:1417` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:118`

## Provas da b9

O anexo registra **182 testes verdes** na candidata e **3 falhas** sem a cura, com `rc=1` em 33 testes. Pela árvore, as primeiras asserções esperadas são a nota ausente no dry (`:248`), a frase de um dia ausente (`:280`) e a nota ausente na segunda rodada (`:307`). Os dois controles negativos passam sem a cura e mordem “filha sempre” em `:258`. “Só no dry” morde na primeira filha gravada (`:254`). O recorte do anexo traz nomes dos testes, sem os tracebacks das asserções nem o resultado individual dos quatro mutantes [nao verificado]. `x_9_red.txt:1` · `x_4_entrega.md:5` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:248` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:254` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:280` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:307`

## FILA

1. **Limites da tela e reversão no fio.** A nota ocupa uma das 50 posições da aba e uma das 20 respostas exibidas no fio. A view já lia respostas canceladas na base. Se a cabeça feita for preservada na reversão, o fio ainda pode exibir o texto cancelado, agora também o da nota. `app/pautas/views.py:46` · `app/pautas/views.py:61` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:279`
2. **Alcance da prova do gravado.** O hash do comando já era truncado, excluía carimbos do mensal e cobria apenas `FechamentoMensal`. A igualdade de todas as colunas de `FechamentoMensal` e `DiaPago` vem do teste, para o cenário dele. `app/ponto/portas/regen_exportada.py:35` · `app/ponto/portas/regen_exportada.py:56` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:118`
3. **Mutantes faltantes.** Fixar a contagem em `1` quando há dias previstos sobrevive às asserções atuais. Falta um caso com dois dias previstos a zero. Também falta o mutante que compara só as rubricas, que deve cair no caso da Pauta antiga em `:316`. O mutante que restaura o aviso “os números diferem” sobrevive porque o teste confere o contador e o texto da filha, sem conferir o aviso. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:180` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:257` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:268` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:308`

Os blobs locais do comando e do teste coincidem com os índices do delta b9. A identidade Git integral da cópia com o hash pedido está [nao verificado]. `x_2_delta_b9.patch:1` [nao verificado]

## 17/12 19:18 · sessao a60a1018bad3 · BO-[nome]-DESTRAVA · leitura · origem=Code

RESUMO: verde | proximo: B reduzir ao aviso de cadastro e conferir a gaveta real antes de abrir construtor | onde: CLAUDE.md:212 [nao verificado]

**DECIDIDO PELA LEI CLAUDE.md:212–219: B | contestável.** A c8 apontou 2 bloqueios e a c9 apontou 6 no mesmo arquivo. A c9 corrigiu, nos cenários originais em memória, a tranca e a entrega posterior, além da resposta devida na mesma data da folga. Os seis achados seguintes vêm da forma como a candidata integrou a orientação à gaveta, à sonda e à lavra. O pedido original é mais estreito: gravar o dono **CADASTRO** por dia com o juiz existente e fazer a gaveta apontar para o chamado de cadastro correspondente. `x_2_verif_c8.md:1` `x_1_verif_c9.md:1` `app/docs/BACKLOG.md:1157`

**Lei que manda.** O PRINCÍPIO julga cada achado pela prova e pelo efeito. Regressão da volta, bug provado no caminho e supressão silenciosa de dado seguram o pouso. Reprodução em memória só segue como saldo quando se demonstra que as portas pertinentes não produzem o caso. MENOS-E-MAIS e ENTRADA-DE-OBRA mandam usar validação ou aviso simples na origem quando bastarem. A L-099 encaminha o acerto cadastral ao admin/DP, a L-129 preserva a resposta devida pelo colaborador e a L-095 veda recalcular na leitura. `CLAUDE.md:162–180` `CLAUDE.md:233–238` `app/docs/LEIS.md:115` `app/docs/LEIS.md:124` `app/docs/LEIS.md:151`

**Quanto afeta.** O dado raspado registra 476 pessoa-dias de 76 pessoas, com a frase atribuída ao colaborador em 402 pessoa-dias de 64 pessoas **na leitura da foto**. A gaveta real passa os botões autorizados para o resumo. Quantos casos continuam errados por perfil e competência, se o Plano já aparece e qual é o impacto em minutos ficam [nao verificado]. O corte exige medir pela função real e conferir o filtro de causa no universo da competência e na anterior. A cópia local mantém o leitor anterior, por isso os comportamentos da c9 abaixo vêm do diff e dos laudos anexados. `x_4_dossie.md:3–4` `app/colaboradores/views.py:1076–1079` `app/folha/portas_retencao.py:247` `app/docs/CORTES.md:703` `app/docs/CORTES.md:710`

- **Fica** o aviso por data para indefinida com folga do 6x1 comprovadamente sem definição, publicado na lavra pelo juiz cadastral existente. Se a gaveta real confirmar o erro, ela lê esse aviso e só oferece o link original quando o LIMBO vivo for do vínculo da data e a porta estiver autorizada e aberta. Resposta realmente devida continua sob o C19. Se a gaveta já oferece o destino correto, fecha a obra. `app/docs/BACKLOG.md:1157` `app/escala/models.py:1380` `app/ponto/management/commands/e6_oraculo.py:98` `app/chamados/services/limbo_folgas.py:214–223` `app/docs/LEIS.md:151` `x_4_dossie.md:4`
- **Sai** o botão novo do Plano e a recomposição geral de resposta, resumo, entrega, competência e contadores. Os acertos cadastrais e os casos sem destino autorizado vão à **lista do DP**, por pessoa e data. A divergência da sonda e os problemas estruturais da base que persistirem após o recorte vão à **fila do ESMERIL**, com prova própria antes de virar fatia. Os efeitos exclusivos da c9 são retirados do diff. O próximo despacho é conferir o recorte e a medida pela gaveta existente antes de abrir construtor. `app/docs/BACKLOG.md:1157` `CLAUDE.md:168–170` `CLAUDE.md:212–217` `app/docs/CORTES.md:703`

| Bloqueio da c9 | Escopo, reprodução e efeito no pouso | [nao verificado]
|---|---|
| **1. Resposta nova some em outra data** | **Acréscimo da gaveta e do resumo.** Reproduzido em memória, com dublês. Há porta real para o C19 publicar `RESPONDER`, mas a c9 só inclui na lista de respostas as datas com folga ou já gravadas como `colab`. É uma regressão da linha mista e segura a c9. Retirar a seleção nova e preservar a resposta por data no recorte. `app/folha/portas_retencao.py:259` e `:277` na c9, `app/chamados/services/tarefa_do_dia.py:814–847`, `app/docs/LEIS.md:151` |
| **2. Entrega diverge entre sonda e gaveta** | **Acréscimo da sonda e da guarda de entrega.** Reproduzido em memória. O comando real omite a competência, e a gaveta da c9 resolve os botões comuns antes da guarda do Plano. A divergência do contador vai à fila. O botão remanescente demonstra uma oferta na tela, com alteração de exportada [nao verificado]. Retirar a composição nova. `app/folha/management/commands/sondar_botoes_do_retrato.py:69` `app/folha/portas_retencao.py:283–300` na c9 |
| **3. Entrega consulta a competência errada após mudar o corte** | **Acréscimo da competência passada pela URL.** Reproduzido em memória. Com a troca de corte de 21 para 28, `25/10` passa de novembro para outubro pela janela vigente. A c9 consulta novembro, enquanto a prévia do Plano consulta outubro. Escrita ou efeito financeiro [nao verificado]. A dúvida segura a oferta da c9. No recorte, caso entregue ou com competência ambígua vai ao DP. `app/ponto/janelas.py:36–45` `app/chamados/juizes.py:1232–1236` `app/folha/portas_retencao.py:288` na c9, `app/escala/folgas.py:745–755` |
| **4. Resumo só da foto perde verbo gravado** | **Acréscimo do resumo usado pela sonda do dossiê.** Reproduzido em memória, chamando o leitor sem botões. A gaveta local passa `portas_visiveis`. Reprodução dessa chamada pela porta de produção [nao verificado]. Saldo de diagnóstico, sem bloqueio próprio demonstrado. Retirar o ramo novo. `app/colaboradores/views.py:1076–1079` `app/folha/retrato_folha.py:1138–1153` na c9 |
| **5. Abrir a gaveta pode alcançar o motor** | **Acréscimo da gaveta, com violação de um limite do pedido original.** O diff põe a data com folga e sem verbo na carga antes da guarda. O caminho de produção é rastreável pelo Resolver, calendário e espelho até o motor. A execução ponta a ponta e o custo em produção ficam [nao verificado]. Segura a c9 pelo contrato de leitura. Retirar essa chamada introduzida. `app/docs/BACKLOG.md:1157` `app/folha/portas_retencao.py:274` na c9, `app/chamados/services/tarefa_do_dia.py:758–767`, `app/colaboradores/services/calendario.py:685`, `app/ponto/services/espelho.py:394`, `app/ponto/services/fechamento.py:413` |
| **6. Orientação contradiz o indicador e apaga testemunho** | **Acréscimo da gaveta e da lavra dos indicadores.** Contradição visual reproduzida em memória. O diff altera o produtor real: um dia com fio `nao_sei` e orientação deixa de entrar em `dias_sem_leitura`, que o `--apply` grava no Retrato e o vigia soma. Ocorrência gravada em produção [nao verificado]. A supressão silenciosa segura a c9. Retirar o acoplamento e preservar o testemunho do fio. `app/folha/fora_da_folha.py:270` na c9, `app/folha/management/commands/lavrar_retrato_folha.py:77–79`, `app/folha/vigia_retido_calado.py:84–87` |

## 17/12 19:15 · sessao b287a01388b0 · NOTURNO-NAO-APURADO · verificador · origem=Code

RESUMO: verde | proximo: soltar o RED da entrada e provar a vigência antes do pouso | onde: app/docs/PROMPTS.md:14

**1. Lei vigente.** A opção (a) resolve o conflito do 1820. A L-093 continua usando o trabalhado real anterior à janela de HE. O minuto recuperado passa a aparecer no trabalhado e no noturno e continua entrando uma única vez na cobertura do teto. A L-097 ainda traz o marco como início da contagem. O corte 1505 já autoriza a emenda no pouso, e o V2 fixa seu alcance no ramo de saída que está na cópia. A proibição de tocar exportada vale para esta cura. A L-113 continua regendo o fluxo geral. `x_1_aval.txt:1`, `app/docs/PROMPTS.md:14`, `app/docs/LEIS.md:113`, `app/docs/LEIS.md:117`, `app/docs/LEIS.md:161`, `app/docs/CORTES.md:701`

**2. Alcance do `!` do 1505.** O item (3) cobre a âncora literal e os sítios em que a mudança propaga o mesmo efeito. `app/docs/CORTES.md:701`, `CLAUDE.md:119`, `CLAUDE.md:189`

| Sítio | Veredito |
|---|---|
| `janela_he.entrada_efetiva` e `MotorBase._entrada_efetiva` | **Cobertos.** A primeira é a âncora literal. A segunda já entrega o limite de HE e a sobra, com aviso de cadastro acima do teto. A chamada direta para pontualidade conserva a entrada que usa hoje. `app/ponto/janela_he.py:107`, `app/ponto/motor_calculo_v2.py:1885`, `app/ponto/motor_calculo_v2.py:3851` |
| `_janela_do_par` e ramo de `_saida_efetiva` | **Cobertos** para compartilhar o predicado e entregar as duas faixas a partir da mesma janela resolvida. `app/ponto/motor_calculo_v2.py:1944`, `app/ponto/motor_calculo_v2.py:1965` |
| Contas do **12x36** | **Cobertas.** O mesmo `e` hoje inicia o trabalhado e a base da HE. A cura alcança duração, interseção da pausa, carimbo e noturno. `app/ponto/motor_calculo_v2.py:3053`, `app/ponto/motor_calculo_v2.py:3061`, `app/ponto/motor_calculo_v2.py:3093` |
| Contas do **Comercial** | **Cobertas** pelo mesmo acoplamento. O Comercial também precisa continuar passando o `e` de hoje ao juiz de pontualidade. `app/ponto/motor_calculo_v2.py:3509`, `app/ponto/motor_calculo_v2.py:3525`, `app/ponto/motor_calculo_v2.py:3551`, `app/ponto/motor_calculo_v2.py:3600` |
| Base da HE | **Coberta.** `_gravar_base_da_he` só abre base distinta quando a saída difere. A porta precisa representar também uma diferença só na entrada. Conferir os leitores diretos das pontas no split noturno da HE, no oráculo, na releitura e no crédito de pares fechados ao dia aberto. `app/ponto/motor_calculo_v2.py:1976`, `app/ponto/motor_calculo_v2.py:1987`, `app/ponto/motor_calculo_v2.py:1138`, `app/ponto/motor_calculo_v2.py:2841`, `app/ponto/calculador/alimentacao.py:123`, `app/ponto/calculador/alimentacao.py:169`, `app/ponto/calculador/periodo.py:759` |
| Mudar a régua da pontualidade, a política de pausa, a decisão de HE ou o dia/pareamento D+1 | **Fora.** O `!` cobre transportar a nova geometria e preservar a resposta dessas regras. `app/docs/CORTES.md:701`, `app/docs/BACKLOG.md:2537`, `app/docs/BACKLOG.md:2902`, `app/docs/PROMPTS.md:14` |

**3. Menor cura.** Em `_janela_do_par`, depois de resolver `j` uma vez, compartilhar nas duas pontas o predicado `com_base_da_he and self.CAUDA_DO_TURNO_QUE_CRUZA_NO_TRABALHADO and turno_cruza_meia_noite(j['hi'], j['hf'])`, com janela válida e os controles atuais de cada ponta. A virada é a do **turno previsto**. Havendo recorte elegível na entrada de um par fechado, a batida abre a faixa de trabalho e o limite atual abre a base da HE. A base é a interseção do par com os dois limites de HE, vazia se eles se encontram ou se invertem. Cada faixa desconta a pausa julgada que a intercepta. **Partido** chama sem `com_base_da_he`. **Plantão** delega ao 12x36 e **Intermitente** o herda, ambos com a flag desligada. Os três conservam o recorte atual. `app/ponto/motor_calculo_v2.py:1881`, `app/ponto/motor_calculo_v2.py:1925`, `app/ponto/motor_calculo_v2.py:1944`, `app/ponto/motor_calculo_v2.py:1965`, `app/escala/servico_jornada.py:104`, `app/ponto/motor_calculo_v2.py:3198`, `app/ponto/motor_calculo_v2.py:3809`, `app/ponto/motor_calculo_v2.py:3833`, `app/ponto/motor_calculo_v2.py:3877`

**4. Campos e RED.** Mudam `efetivo_entrada`, o carimbo da faixa de trabalho, `minutos_trabalhados`, `minutos_noturnos_relogio` e `minutos_noturnos_legais`, conforme a interseção com a pausa e com a faixa noturna. `minutos_fora_janela` deixa de carregar a parcela já creditada como trabalhada. A sobra para a Gestão de HE e o aviso de cadastro continuam pela régua vigente. Batidas cruas, base elegível, rubricas de HE, atraso, saída antecipada e teto conservam o resultado de hoje. Para isso, o juiz de pontualidade conserva também seu `e` atual para escolher marcos, e o motor e o oráculo mantêm a cobertura do teto sem dupla contagem. O RED deve conferir as bordas com pausa e a passagem pelo gatilho de duração do Comercial. `app/ponto/motor_calculo_v2.py:1893`, `app/ponto/motor_calculo_v2.py:1334`, `app/ponto/motor_calculo_v2.py:2306`, `app/ponto/motor_calculo_v2.py:2350`, `app/ponto/motor_calculo_v2.py:2470`, `app/ponto/motor_calculo_v2.py:3093`, `app/ponto/motor_calculo_v2.py:3530`, `app/ponto/janela_he.py:234`, `app/ponto/calculador/alimentacao.py:596`

**Sim, 23h–05h com batidas 22h30–04h30 continua com desconto zero.** No RED sem pausa e com os 30 minutos recortados hoje, a cobertura passa de `330 trabalhados + 30 fora` para `360 trabalhados + 0 fora`. O previsto é 360 e o teto é zero nos dois casos. O aval declara 9 colaboradores, 862 minutos de noturno e zero mudança de pontualidade. A sonda anexada mede o **1820** e mostra, na 11, diferença de saída antecipada para 2 pessoas em 3 dias, somando 41,74 min. O impacto do V2 em produção fica [nao verificado]. `x_1_aval.txt:1`, `x_6_sonda_teto.txt:21`, `x_6_sonda_teto.txt:29`, `app/ponto/motor_calculo_v2.py:1334`

**5. Competências exportadas.** **09/2026** é a única linha ativa da `GUARDA_COMPETENCIA` e está documentada como exportada. **10/2026** está documentada como paga à mão, sem TXT, e sua linha foi retirada. **11/2026** é tratada como exportada nos cortes de 17/12 e está fora da guarda. Para **12/2026**, a guarda também está ausente e o TXT vigente fica [nao verificado]. Há registro histórico de TXT da **08/2026**, empresa 2. A lista atual de TXT vigentes por empresa e competência fica [nao verificado]. O juiz é `competencia_entregue`, que consulta o registro vigente por empresa, mês e ano. `app/ponto/services/fechamento.py:39`, `app/docs/CORTES.md:704`, `app/docs/CORTES.md:707`, `app/docs/BACKLOG.md:1538`, `app/folha/export.py:668`, `app/folha/export.py:700`

**Há caminho que furaria a proibição se a cura entrasse sem vigência.** Fora da guarda, o escritor registra a passagem por exportada e segue. Botão, comando e eventos de batida, célula e decisão de HE chegam a esse escritor e podem mudar `FechamentoMensal` e `DiaPago`. O TXT também reapura em memória e registra uma nova exportação. O pouso precisa provar que a regra nova fica fora do cálculo das exportadas nesses dois caminhos, por empresa e competência do dia julgado. Para a 11, vale a régua anterior no fluxo do TXT e a diferença vai à lista do DP, “a conferir”. `versao_para` oferece o horizonte pela competência. A condição de exportada vem do juiz existente. `app/docs/CORTES.md:701`, `app/docs/LEIS.md:147`, `app/docs/LEIS.md:161`, `app/ponto/services/cartorio.py:284`, `app/ponto/services/fechamento.py:720`, `app/ponto/services/fechamento.py:1425`, `app/ponto/services/fechamento.py:2195`, `app/ponto/views.py:1276`, `app/ponto/management/commands/recalcular_fechamento.py:130`, `app/ponto/registro_batida.py:261`, `app/ponto/portas/celula.py:1396`, `app/ponto/portas/he.py:250`, `app/folha/views.py:181`, `app/folha/views.py:266`

**6. Construção e pouso.** A ordem escrita põe **INTERVALO antes de MOTOR-LE-O-TURNO**. Para os trechos compartilhados, o encaixe técnico é **INTERVALO → entrada do NOTURNO → MOTOR-LE-O-TURNO**. A leitura e o RED da entrada podem começar já. A INTERVALO assenta primeiro a pausa julgada, com a medida da 11 e o controle `540/0/540`. A entrada integra e pousa sobre essa base. A MOTOR reconfere e integra depois o pareamento e o D+1. A PAR encerrou sem pouso e deixou de travar a MOTOR. O `!` antigo de `2663–2690` traz condição expressa de pouso do comboio, a conferir no escopo reapontado antes de editar ali. O sítio `2691` pertence à VAO-DA-JORNADA-JUIZ. Os pousos seguem mão única, com verificador e opus final. `app/docs/BACKLOG.md:9`, `app/docs/BACKLOG.md:2537`, `app/docs/BACKLOG.md:2902`, `app/docs/CORTES.md:698`, `app/docs/CORTES.md:699`, `app/docs/PROMPTS.md:3609`, `app/docs/PROMPTS.md:3787`, `CLAUDE.md:159`, `CLAUDE.md:171`, `CLAUDE.md:208`

_3950 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
