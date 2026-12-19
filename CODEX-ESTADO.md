# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 02:46** · publicado em **19/12/2026 02:46** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 02:46 · sessao d6a81d050f0f · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 9 | proximo: rodar as sondas parciais em leitura e encaminhar os deltas restantes à sombra | onde: app/docs/CORTES.md:724

Das 18 dívidas, 9 admitem medição parcial pela autoridade existente. Execução, tempo de processamento, hash da cópia, FP/FN e impacto financeiro em produção [nao verificado].

| linha | obra | medida no script? | se nao, por que e onde se mede (sombra com motor, reproducao de porta, trilha inexistente) |
|---|---|---|---|
| 2079 | V3-ALIMENTACAO-VAZIA | Não | Sombra com motor e lavratura. `app/ponto/calculador/alimentacao.py:416`, `app/ponto/services/dia_pago.py:394` |
| 2091 | MODO-COMUM-PASSE-LIVRE-PELO-DIA | Parcial | Retenção pela vigência reconstruível da trilha. `app/colaboradores/views.py:191`, `app/folha/export.py:1356` |
| 2135 | REG-EXTERNA-FATO-DE-CHAO | Parcial | Exposição de batidas institucionais posteriores ao TXT vigente. Pauta e diferença financeira exigem reprodução. `app/chamados/services/regularizacao_ext.py:67`, `app/folha/export.py:668` |
| 2137 | NOTURNO-A-ACHADOS-OPUS-V10B | Não | Sombra com motor, recortes e pontas efetivas. `app/ponto/motor_calculo_v2.py:1950`, `:2663` |
| 2139 | PARTIDO-HE-NOTURNA-SAIDA-BRUTA | Não | Sombra com motor. O juiz precisa dos insumos por período. `app/ponto/motor_calculo_v2.py:430`, `:1127` |
| 2141 | INTERVALO-12X36-PAUSA-ENTRE-PARES | Não | Sombra com motor. `app/ponto/motor_calculo_v2.py:3072` |
| 2151 | E1-PREVISAO-24H | Parcial | Cadeia do DNA superior a 24 h e validação de intervalo dos tipos atuais. Veredito integral pendente. `app/escala/utils.py:354`, `app/escala/models.py:625`, `:1782` |
| 2155 | E1-INTERMITENTE-PAR-LONGO | Parcial | Pares fechados superiores a 24 h. Faixa até 26 h autorizada. `app/ponto/turnos.py:390`, `:1440`, `app/docs/CORTES.md:721` |
| 2163 | MESA-VALIDA-SEM-BATIDA | Parcial | Aplicação declarada com slot atualmente sem testemunha. Retorno histórico da porta exige reprodução. `app/chamados/services/materializacao.py:968`, `app/chamados/juizes.py:756` |
| 2170 | PORTA-DO-RESOLVER-CONFERE-OFERTA | Não | Reprodução do POST. Oferta histórica [nao verificado]. `app/ponto/services/veredito_celula.py:349`, `app/colaboradores/services/calendario.py:96` |
| 2358 | FDS-C6-ESC12-SAIDA-NA-PAUSA | Parcial | Turno aberto com saída absorvida pelo template, em folga cujo DNA não contém pausa. `app/ponto/turnos.py:1217`, `:1363` |
| 2405 | INVENTARIO-CLASSES-SEM-OBRA-T2 | Parcial | ESC-12 e AUS-03 no 12x36. CMP-14 exige sombra com motor. `app/escala/utils.py:1274`, `app/ponto/motor_calculo_v2.py:3756` |
| 2410 | RELAVRA-11-DOS-50 | Não | Reprodução da relavratura, foto e reversão em sombra. `app/ponto/management/commands/recalcular_fechamento.py:57`, `:130` |
| 2416 | E4D-CONTRATO-ATO-FUTURO | Sim | Divergência entre horizontes do juiz real e da tarefa. `app/chamados/models.py:5023`, `app/chamados/services/tarefa_do_dia.py:387` |
| 2475 | INVALIDAR-PREVISTO-ALCANCA-EXPORTADA | Não | Reprodução da invalidação. Trilha específica da alteração do carimbo ausente nesse escritor. `app/ponto/services/fechamento.py:2019`, `app/escala/signals.py:137` |
| 2512 | PORTA-EXPORT-FOTO-NAO-INVALIDA | Não | Reprodução da porta em sombra com nova medição dos insumos. `app/folha/porta_export.py:540`, `:784`, `:1367` |
| 2536 | V2-I2-FILA | Não | Sombra com motor, testemunhas e esmeril. `app/ponto/motor_calculo_v2.py:1127`, `app/ponto/services/esmeril_espelho.py:155` |
| 2596 | E4B-FILA-OPUS-C14 | Parcial | Planejamento real da recusa, com `executar=False`. Escrita da Pauta e backfill exigem reprodução. `app/chamados/services/disputa_emissao.py:2082`, `app/chamados/services/fecho_runtime.py:118` |

O campo `exportada_errada` fica `nao_medido`. O juiz `txt_vigente_x_gravado` compara o TXT vigente com o gravado atual. A atribuição da divergência à causa e aos insumos da exportação permanece [nao verificado]. `app/folha/export.py:743`, `app/docs/CORTES.md:724`.

```python
# REGISTRO-LIMPO — medida em leitura, pelo bin/sonda_leitura.sh.
# Universo integral: app/ponto/services/fechamento.py:505.
# Estratificação: app/docs/CORTES.md:724.
# Comps 10, 11 e 12; períodos históricos e anteriores quando pertinentes.
# Contagens parciais têm o recorte explícito em obs.
# Minutos financeiros, erro causal no TXT e FP/FN: [nao verificado].

import io
import logging
from collections import defaultdict
from contextlib import redirect_stdout, redirect_stderr
from copy import copy
from datetime import date, timedelta
from functools import lru_cache

from django.db.models import Q, Prefetch
from django.utils import timezone

logging.disable(logging.CRITICAL)

AGORA = timezone.now()
HOJE = timezone.localtime(AGORA).date()
UM_DIA = timedelta(days=1)
BASE = {(2026, m) for m in (10, 11, 12)}


@lru_cache(maxsize=1)
def exportacoes_vigentes():
    # anotar_vigencia(regs): app/folha/models.py:203.
    # competencia_entregue(empresa_id, mes, ano, registro=False,
    #     *, exportacoes=None): app/folha/export.py:668.
    from folha.models import ExportacaoDominio, anotar_vigencia
    from folha.export import competencia_entregue

    registros = anotar_vigencia(list(
        ExportacaoDominio.objects.only(
            "pk", "empresa_id", "mes", "ano",
            "gerado_em", "invalidada_em",
        )
    ))
    grupos = defaultdict(list)
    for r in registros:
        grupos[(r.empresa_id, r.mes, r.ano)].append(r)

    vigentes = {}
    for chave, regs in grupos.items():
        vig = competencia_entregue(
            *chave, registro=True, exportacoes=regs
        )
        if vig is not None:
            vigentes[chave] = vig
    return vigentes


def periodos_exportados():
    comps = {
        (ano, mes)
        for _, mes, ano in exportacoes_vigentes()
        if ano == 2026
    }
    anteriores = {
        date(ano, mes, 1) - UM_DIA
        for ano, mes in comps
    }
    return comps | {(d.year, d.month) for d in anteriores}


class Competencia:
    def __init__(self, ano, mes):
        # universo_da_competencia(mes, ano, empresa_id=None):
        # app/ponto/services/fechamento.py:505.
        # janela_fechamento(mes, ano, empresa=None):
        # app/ponto/janelas.py:64.
        from ponto.services.fechamento import universo_da_competencia
        from ponto.janelas import janela_fechamento

        self.ano = ano
        self.mes = mes
        self.colabs = list(
            universo_da_competencia(mes, ano)
            .select_related("empresa").order_by("pk")
        )
        self.por_id = {c.pk: c for c in self.colabs}
        self.ids = list(self.por_id)
        self.janelas = {}
        self.grupos = defaultdict(list)
        self._cargas = {}

        for c in self.colabs:
            janela = janela_fechamento(mes, ano, c.empresa)
            self.janelas[c.pk] = janela
            self.grupos[janela].append(c)

        if self.ids:
            self.ini = min(i for i, _ in self.grupos)
            self.fim = max(f for _, f in self.grupos)

    def contem(self, cid, dia):
        if dia is None or cid not in self.janelas:
            return False
        ini, fim = self.janelas[cid]
        return ini <= dia <= fim

    def cargas(self):
        # CargaDaJanela(colaboradores, ini, fim, *, dias_anteriores=0):
        # app/ponto/turnos.py:3304.
        from ponto.turnos import CargaDaJanela

        for janela, cs in self.grupos.items():
            ini, fim = janela
            if janela not in self._cargas:
                self._cargas[janela] = CargaDaJanela(cs, ini, fim)
            yield ini, fim, cs, self._cargas[janela]


def perguntas_da_competencia(ctx, **filtros):
    # Identidade e campos: app/chamados/models.py:3005.
    # _dia_de_turno_da_pergunta(p): app/chamados/juizes.py:351.
    from chamados.models import PerguntaDisputa, DecisaoPergunta
    from chamados.juizes import _dia_de_turno_da_pergunta

    qs = (
        PerguntaDisputa.objects.filter(
            colaborador_id__in=ctx.ids,
            conversa=False,
            data_evento__range=(ctx.ini, ctx.fim),
            **filtros,
        )
        .select_related(
            "disputa__colaborador__empresa",
            "disputa__chamado",
            "chamado_destino",
            "celula",
        )
        .prefetch_related(Prefetch(
            "decisoes",
            queryset=DecisaoPergunta.objects.select_related(
                "absorcao_ausencia"
            ),
        ))
        .distinct()
    )
    return [
        p for p in qs
        if ctx.contem(p.colaborador_id, _dia_de_turno_da_pergunta(p))
    ]


def medir_2091(ctx):
    # LogAuditoria: app/core/models.py:285.
    # Escrita estruturada da flag: app/colaboradores/views.py:191-194.
    # isento_ponto(colab): app/core/constants.py:13.
    # motivos_retencao_celula(colab, ini, fim, hoje=None,
    #     com_dias=False): app/folha/export.py:1356.
    from core.models import LogAuditoria
    from core.constants import isento_ponto
    from folha.export import motivos_retencao_celula
    from colaboradores.services.desligamento import esta_desligado

    trilhas = defaultdict(list)
    qs = (
        LogAuditoria.objects.filter(
            modelo="Colaborador",
            objeto_id__in=ctx.ids,
            criado_em__lte=AGORA,
        )
        .filter(
            Q(valor_antes__has_key="isento_ponto")
            | Q(valor_depois__has_key="isento_ponto")
            | Q(descricao__startswith="Passe livre (isencao Art.62): ")
        )
        .order_by("objeto_id", "-criado_em", "-pk")
        .values_list(
            "objeto_id", "criado_em",
            "valor_antes__isento_ponto",
            "valor_depois__isento_ponto",
        )
    )
    for cid, quando, antes, depois in qs:
        trilhas[cid].append((
            timezone.localtime(quando).date(), antes, depois
        ))

    atingidos = set()
    indeterminados = 0

    for c in ctx.colabs:
        if esta_desligado(c):
            continue

        ini, fim = ctx.janelas[c.pk]
        ini = max(ini, c.data_admissao or ini)
        fim = min(fim, c.data_demissao or fim, HOJE - UM_DIA)

        eventos = trilhas[c.pk]
        atual = isento_ponto(c)
        estado = atual if eventos else None
        pos = 0
        dias_causa = set()
        d = fim

        while d >= ini:
            while pos < len(eventos) and eventos[pos][0] > d:
                _, antes, depois = eventos[pos]
                if (
                    type(antes) is bool
                    and type(depois) is bool
                    and estado is not None
                    and estado == depois
                ):
                    estado = antes
                else:
                    estado = None
                pos += 1

            if (
                estado is None
                or (pos < len(eventos) and eventos[pos][0] == d)
            ):
                indeterminados += 1
            elif estado != atual:
                dias_causa.add(d)
            d -= UM_DIA

        if not dias_causa:
            continue

        outro = copy(c)
        outro.isento_ponto = not atual

        _, a = motivos_retencao_celula(
            c, ini, fim, hoje=HOJE, com_dias=True
        )
        _, b = motivos_retencao_celula(
            outro, ini, fim, hoje=HOJE, com_dias=True
        )
        mudaram = (
            {r["data"] for r in a} ^ {r["data"] for r in b}
        ) & dias_causa

        atingidos.update((c.pk, d) for d in mudaram)

    # Completude da trilha best-effort: [nao verificado].
    return atingidos, f"retencao_trilha_condicional,indet={indeterminados}"


def medir_2135(ctx):
    # RegularizacaoItemBatida: app/chamados/models.py:5521.
    # Origem institucional: app/chamados/services/regularizacao_ext.py:67.
    # Batida.criado_em: app/ponto/models.py:84.
    # dias_das_batidas_identificadas(batidas):
    # app/ponto/turnos.py:3057.
    from chamados.models import RegularizacaoItemBatida
    from ponto.turnos import dias_das_batidas_identificadas

    vigentes = exportacoes_vigentes()
    por_colab = {
        c.pk: vigentes.get((c.empresa_id, ctx.mes, ctx.ano))
        for c in ctx.colabs
    }
    ids = [cid for cid, exp in por_colab.items() if exp is not None]

    itens = RegularizacaoItemBatida.objects.filter(
        regularizacao__colaborador_id__in=ids,
        regularizacao__status__in=("confirmada", "materializada"),
        acao="adicionar",
    ).select_related(
        "regularizacao", "batida_entrada", "batida_saida"
    )

    candidatas = {}
    for item in itens:
        cid = item.regularizacao.colaborador_id
        exp = por_colab[cid]
        for b in (item.batida_entrada, item.batida_saida):
            if (
                b is not None
                and b.colaborador_id == cid
                and b.origem == "reg_externa"
                and b.criado_em > exp.gerado_em
            ):
                candidatas[b.pk] = b

    mapa = (
        dias_das_batidas_identificadas(list(candidatas.values()))
        if candidatas else {}
    )
    atingidos = set()
    marcas = 0
    sem_dia = 0

    for pk, b in candidatas.items():
        d = mapa.get(pk)
        if d is None:
            sem_dia += 1
        elif ctx.contem(b.colaborador_id, d):
            atingidos.add((b.colaborador_id, d))
            marcas += 1

    return atingidos, f"exposicao_pos_txt={marcas},sem_dia={sem_dia}"


def medir_2151(ctx):
    # celulas_do_periodo(colaborador_ids, data_ini, data_fim):
    # app/escala/alimentacao.py:54.
    # marcos_dna_periodo(colab_id, ini, fim, celulas=None):
    # app/escala/utils.py:85.
    # pausas_dna_periodo(colab_id, ini, fim, celulas=None):
    # app/escala/utils.py:28.
    # cadeia_do_dia(dia, marcos, pausas): app/escala/utils.py:354.
    # TipoEscala._validar_intervalo_dentro_do_turno(self):
    # app/escala/models.py:625, chamado em :365.
    from django.core.exceptions import ValidationError
    from escala.alimentacao import celulas_do_periodo
    from escala.models import TipoEscala
    from escala.utils import (
        cadeia_do_dia, marcos_dna_periodo, pausas_dna_periodo
    )

    cels = celulas_do_periodo(ctx.ids, ctx.ini, ctx.fim)
    grupos = defaultdict(dict)
    for chave, cel in cels.items():
        grupos[chave[0]][chave] = cel

    atingidos = set()
    tipos = set()
    sem_cadeia = 0

    for cid, mapa in grupos.items():
        ini, fim = ctx.janelas[cid]
        marcos = marcos_dna_periodo(cid, ini, fim, celulas=mapa)
        pausas = pausas_dna_periodo(cid, ini, fim, celulas=mapa)

        for (_, d), cel in mapa.items():
            if not ctx.contem(cid, d) or cel.trabalha is not True:
                continue

            if cel.escala_geradora_id:
                tipos.add(cel.escala_geradora.tipo_escala_id)

            cadeia = cadeia_do_dia(
                d, marcos.get(d), pausas.get(d, ())
            )
            if not cadeia:
                sem_cadeia += 1
            elif cadeia[-1][1] - cadeia[0][1] > timedelta(hours=24):
                atingidos.add((cid, d))

    invalidos = 0
    for te in TipoEscala.objects.filter(pk__in=tipos):
        try:
            te._validar_intervalo_dentro_do_turno()
        except ValidationError:
            invalidos += 1

    return atingidos, (
        f"dna_gt24,tipos_atuais_intervalo_invalido={invalidos},"
        f"sem_cadeia={sem_cadeia}"
    )


def medir_2155(ctx):
    # CargaDaJanela.turnos(self, colab, *, ate=None):
    # app/ponto/turnos.py:3354.
    # CargaDaJanela.vinculo(self, colab, data): :3385.
    # Turno: app/ponto/turnos.py:43.
    # ENVELOPE_FECHO_SEGUNDOS: app/ponto/turnos.py:390.
    # Limiar de 24 h: app/docs/BACKLOG.md:2155.
    from escala.models import TipoEscala
    from ponto.turnos import ENVELOPE_FECHO_SEGUNDOS

    atingidos = set()
    ate_teto = acima_teto = 0

    for _, _, cs, carga in ctx.cargas():
        for c in cs:
            for t in carga.turnos(c, ate=AGORA):
                if not t.entrada or not t.saida or len(t.batidas) != 2:
                    continue
                ec = carga.vinculo(c, t.data_turno)
                if (
                    ec is None
                    or ec.tipo_escala.tipo_ciclo
                    != TipoEscala.CICLO_INTERMITENTE
                ):
                    continue

                dur = (t.saida.timestamp - t.entrada.timestamp).total_seconds()
                if dur <= 24 * 3600:
                    continue

                atingidos.add((c.pk, t.data_turno))
                if dur <= ENVELOPE_FECHO_SEGUNDOS:
                    ate_teto += 1
                else:
                    acima_teto += 1

    return atingidos, (
        f"pares_fechados,24a26_autorizados={ate_teto},"
        f"acima26_aceitos={acima_teto}"
    )


def medir_2163(ctx):
    # estado_aplicacao_pergunta(disputa, p):
    # app/chamados/services/materializacao.py:968.
    # DecisaoPergunta.composta(p, *, agora=None):
    # app/chamados/models.py:5149.
    # _decisao_materializacao_de_fato(p, hoje=None, *,
    #     carga=None, agora=None): app/chamados/juizes.py:756.
    # carga_da_tarefa(colaboradores, ini, fim, agora, *,
    #     pela_guarda=False): app/chamados/services/tarefa_do_dia.py:1259.
    # carga_da_vida(tarefa, perguntas):
    # app/chamados/services/carga_pergunta_viva.py:67.
    from chamados.models import DecisaoPergunta
    from chamados.services.materializacao import estado_aplicacao_pergunta
    from chamados.juizes import (
        _decisao_materializacao_de_fato, _dia_de_turno_da_pergunta
    )
    from chamados.services.tarefa_do_dia import carga_da_tarefa
    from chamados.services.carga_pergunta_viva import carga_da_vida

    ps = perguntas_da_competencia(
        ctx, tipo_resposta="hora", materializada_em__lte=AGORA
    )
    por_janela = defaultdict(list)

    for p in ps:
        leitura = DecisaoPergunta.composta(p, agora=AGORA)
        estado = estado_aplicacao_pergunta(p.disputa, p) or {}
        if leitura.validada_em is not None and estado.get("estado") == "aplicada": [nao verificado]
            por_janela[ctx.janelas[p.colaborador_id]].append(p)

    atingidos = set()
    n = 0

    for (ini, fim), candidatas in por_janela.items():
        ids = {p.colaborador_id for p in candidatas}
        tarefa = carga_da_tarefa(
            [ctx.por_id[cid] for cid in ids], ini, fim, AGORA
        )
        vida = carga_da_vida(tarefa, candidatas)

        for p in candidatas:
            ok, ramo, _ = _decisao_materializacao_de_fato(
                p, hoje=HOJE, carga=vida, agora=AGORA
            )
            if not ok and ramo == "slot_sem_lastro":
                atingidos.add((
                    p.colaborador_id, _dia_de_turno_da_pergunta(p)
                ))
                n += 1

    return atingidos, f"aplicada_sem_slot_atual={n}" [nao verificado]


def esc12(ctx):
    # Carimbo real da absorção: app/ponto/turnos.py:1363-1379.
    # marcos_do_template(te): app/ponto/turnos.py:1513.
    # data_local(ts): app/ponto/turnos.py:52.
    # CelulaDia.marcos_presentes(marcos): app/escala/models.py:1831.
    from ponto.turnos import marcos_do_template, data_local
    from escala.models import CelulaDia

    chaves_pausa = {
        k for par in CelulaDia.PARES_PAUSA_DNA for k in par
    }
    atingidos = set()

    for _, _, cs, carga in ctx.cargas():
        for c in cs:
            for t in carga.turnos(c, ate=AGORA):
                if (
                    not t.aberto
                    or t.entrada is None
                    or t.saida is not None
                    or len(t.batidas) != 2
                ):
                    continue

                e, s = t.batidas
                if (
                    e.pk != t.entrada.pk
                    or e.tipo != "E"
                    or s.tipo != "S"
                    or s.is_intervalo
                    or getattr(s, "_intra_ata", False)
                    or not getattr(s, "_intra_dur", False)
                    or data_local(e.timestamp) != t.data_turno
                    or

[truncado em 20000 de 30068 caracteres]

## 19/12 02:45 · sessao 9692a41f7c66 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado 1 | proximo: executar as duas coletas na sombra | onde: app/ponto/services/fechamento.py:2171

O fechamento devolve 26 campos, incluindo mês e ano. Os demais são referências de folha em horas, minutos, dias e contagens. O impacto final em R$ depende do cálculo da folha Domínio e permanece [nao verificado]. (`app/ponto/management/commands/aplicar_09_corte_b.py:71-78`, `app/folha/export.py:419-475`).

**Conferências da cópia**

- A leitura usa o fechamento real, inclusive nas competências guardadas, com `calcular_devido=True`. `app/ponto/services/fechamento.py:648-678,792-810`
- O juiz de exportação e de guarda aceita o escopo explícito de todas as empresas. A guarda da cópia contém somente setembro de 2026. `app/ponto/services/fechamento.py:39-53,1867-1944`
- As empresas efetivamente exportadas em outubro, novembro e dezembro na sombra estão [nao verificado].
- O diário será capturado da apuração real, pelo dia da jornada. Minutos órfãos recuperados posteriormente no fechamento podem ficar fora desse diário. `app/ponto/services/fechamento.py:991-998,1065-1084,1248-1250`
- Eventuais campos de grade `None` serão preservados e contabilizados como lacuna. `app/ponto/services/fechamento.py:1360-1371`

### 1. coleta.py

```python
# coleta.py
import json
import logging
import sys
import traceback
from collections import defaultdict
from datetime import datetime
from decimal import Decimal
from unittest.mock import patch

ALVO = ("2026-10", "2026-11", "2026-12")
AGORA = "2026-12-19T02:00:00-03:00"

# app/ponto/services/fechamento.py:2171-2175
# app/ponto/management/commands/aplicar_09_corte_b.py:71-78
CAMPOS = (
    "mes",
    "ano",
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
    "turnos_abertos",
    "minutos_previstos",
    "dias_incertos",
    "minutos_abonados",
    "minutos_realizados",
    "dias_previstos",
    "semanas_dsr_ok",
    "semanas_dsr_perdido",
    "horas_reflexo_dsr",
    "saldo_banco_horas",
    "inconsistencias",
)


def decimal_exato(valor):
    if isinstance(valor, bool) or not isinstance(
        valor, (Decimal, float, int)
    ):
        raise TypeError("Valor numerico inesperado")

    numero = Decimal(str(valor))
    if not numero.is_finite():
        raise ValueError("Valor numerico nao finito")

    return numero


def guardar_valores(linha, mes, ano):
    if set(linha) != set(CAMPOS):
        raise ValueError("Campos do fechamento divergentes")

    if linha["mes"] != mes or linha["ano"] != ano:
        raise ValueError("Competencia divergente")

    # Preserva todos os campos, inclusive os None da grade.
    # app/ponto/services/fechamento.py:1360-1379
    return {
        campo: (
            None if linha[campo] is None
            else str(decimal_exato(linha[campo]))
        )
        for campo in CAMPOS
    }


def coletar():
    from django.db import connection, transaction
    from django_tenants.utils import schema_context

    from colaboradores.models import Empresa
    from ponto.calculador.nucleo import periodos_do_resultado
    from ponto.janelas import janela_fechamento
    from ponto.services import fechamento

    agora = datetime.fromisoformat(AGORA)

    dados = {
        "agora": AGORA,
        "campos": list(CAMPOS),
        "escopos": {},
    }

    # Mesma protecao transacional do anexo x_1.
    with schema_context("juliani"), transaction.atomic():
        with connection.cursor() as cur:
            cur.execute(
                "SET TRANSACTION ISOLATION LEVEL "
                "REPEATABLE READ, READ ONLY"
            )
            cur.execute(
                "SELECT current_database(), "
                "current_schema(), current_user"
            )

            if cur.fetchone() != ("sombra", "juliani", "leitor"):
                raise RuntimeError("Banco, schema ou role incorretos")

            cur.execute("SHOW transaction_read_only")
            if cur.fetchone() != ("on",):
                raise RuntimeError("Transacao permite escrita")

        empresas = list(Empresa.objects.all().order_by("pk"))
        empresa_ids = [emp.pk for emp in empresas]

        for comp in ALVO:
            ano, mes = map(int, comp.split("-"))

            # Juiz da casa, incluindo empresas inativas
            # mediante IDs explicitos.
            # app/ponto/services/fechamento.py:1867-1889
            exportadas = set(
                fechamento.empresas_exportadas_no_escopo(
                    mes, ano, empresa_ids=empresa_ids,
                )
            )

            # app/ponto/services/fechamento.py:1932-1944
            guardadas = set(
                fechamento.empresas_com_competencia_guardada(
                    mes,
                    ano,
                    empresa_ids=empresa_ids,
                    exportadas=exportadas,
                )
            )

            dados["escopos"][comp] = {}

            for emp in empresas:
                ini, fim = janela_fechamento(mes, ano, emp)

                # Universo oficial da competencia.
                # app/ponto/services/fechamento.py:505-568
                universo = set(
                    fechamento.universo_da_competencia(
                        mes, ano, emp.pk,
                    ).values_list("pk", flat=True)
                )

                observadas = {}
                apurar_real = fechamento.apurar_por_fatia

                # Assinatura real em fechamento.py:167-169.
                # Chamada do escritor real em fechamento.py:991-998.
                def observar(colab, *args, **kwargs):
                    ap = apurar_real(colab, *args, **kwargs)

                    if colab.pk in observadas:
                        raise RuntimeError("Apuracao duplicada")

                    minutos = defaultdict(Decimal)
                    r = ap.resultado

                    # Inclui periodos normais e folgas trabalhadas.
                    # app/ponto/calculador/nucleo.py:395-405
                    # app/ponto/motor_calculo_v2.py:213,313
                    for p in periodos_do_resultado(r):
                        dia = r.dia_da_jornada[id(p)]

                        if not ini <= dia <= fim:
                            raise ValueError("Jornada fora da janela")

                        minutos[dia.isoformat()] += decimal_exato(
                            p.minutos_trabalhados
                        )

                    observadas[colab.pk] = {
                        "dias_cobertos": sorted(
                            d.isoformat() for d in ap.dias_cobertos
                        ),
                        "minutos_trabalhados_por_dia": {
                            dia: str(valor)
                            for dia, valor in sorted(minutos.items())
                        },
                    }

                    return ap

                with patch.object(
                    fechamento, "apurar_por_fatia", new=observar
                ):
                    # app/ponto/services/fechamento.py:648-678
                    # app/ponto/services/fechamento.py:746-762
                    # app/ponto/services/fechamento.py:792-810
                    calculado = (
                        fechamento.recalcular_fechamento_mes(
                            mes,
                            ano,
                            empresa_id=emp.pk,
                            colaborador_ids=sorted(universo),
                            somente_leitura=True,
                            lavrar_dias_pagos=False,
                            calcular_devido=True,
                            propagar_falha=True,
                            agora=agora,
                        )
                        if universo else {}
                    )

                if set(calculado) - universo:
                    raise ValueError("Fechamento fora do universo")

                if set(observadas) - universo:
                    raise ValueError("Apuracao fora do universo")

                escopo = {
                    "ini": ini.isoformat(),
                    "fim": fim.isoformat(),
                    "exportada": emp.pk in exportadas,
                    "guardada": emp.pk in guardadas,
                    "universo": sorted(universo),
                    "linhas": {},
                }

                for cid, linha in sorted(calculado.items()):
                    escopo["linhas"][str(cid)] = {
                        "valores": guardar_valores(linha, mes, ano),
                        "jornada": observadas.get(cid),
                    }

                dados["escopos"][comp][str(emp.pk)] = escopo

    return dados


def main():
    # Evita incluir mensagens internas potencialmente pessoais.
    logging.disable(logging.CRITICAL)

    try:
        dados = coletar()
        serializado = json.dumps(
            dados, sort_keys=True, allow_nan=False
        )
    except Exception as erro:
        # Falha explicita, com tipo e localizacao, sem texto pessoal.
        print("ERRO_COLETA", type(erro).__name__, file=sys.stderr)
        for quadro in traceback.extract_tb(erro.__traceback__):
            print(
                f"{quadro.filename}:{quadro.lineno}",
                file=sys.stderr,
            )
        raise SystemExit(1) from None

    print("COLETA " + serializado, flush=True)
    print("FIM", flush=True)


main()
```

### 2. compara.py

Tolerância absoluta inferior a `0.000000001` na unidade original de cada campo. Os decimais são comparados sem conversão para `float`. Isso preserva inclusive a precisão de quatro casas de `horas_reflexo_dsr`. (`app/ponto/services/fechamento.py:1376-1377`).

```python
# compara.py
import json
import sys
from decimal import Decimal

ALVO = ("2026-10", "2026-11", "2026-12")
AGORA = "2026-12-19T02:00:00-03:00"
TOLERANCIA = Decimal("0.000000001")

ONDE = "app/ponto/services/fechamento.py:2171"


def exigir(condicao, motivo):
    if not condicao:
        raise ValueError(motivo)


def ler(caminho):
    coleta = None
    fim = False

    with open(caminho, encoding="utf-8") as arquivo:
        for linha in arquivo:
            if linha.startswith("COLETA "):
                exigir(coleta is None and not fim, "COLETA duplicada")
                coleta = json.loads(linha[7:])

            elif linha.strip() == "FIM":
                exigir(coleta is not None and not fim, "FIM invalido")
                fim = True

    exigir(coleta is not None and fim, "Coleta incompleta")

    exigir(
        set(coleta) == {"agora", "campos", "escopos"},
        "Chaves da coleta divergentes",
    )
    exigir(coleta["agora"] == AGORA, "Instante divergente")
    exigir(
        set(coleta["escopos"]) == set(ALVO),
        "Competencias divergentes",
    )

    campos = coleta["campos"]
    exigir(len(set(campos)) == len(campos), "Campos duplicados")
    exigir({"mes", "ano"} <= set(campos), "Identidade ausente")

    chaves_escopo = {
        "ini", "fim", "exportada", "guardada",
        "universo", "linhas",
    }

    empresas = set(coleta["escopos"][ALVO[0]])

    for comp in ALVO:
        escopos = coleta["escopos"][comp]

        exigir(
            set(escopos) == empresas,
            "Lista de empresas incompleta na coleta",
        )

        ano, mes = map(int, comp.split("-"))
        vistos = set()

        for eid, escopo in escopos.items():
            exigir(set(escopo) == chaves_escopo, "Escopo invalido")

            ids = escopo["universo"]
            universo = {str(cid) for cid in ids}

            exigir(len(universo) == len(ids), "Universo duplicado")
            exigir(not vistos & universo, "Colaborador duplicado")
            vistos.update(universo)

            exigir(
                set(escopo["linhas"]) <= universo,
                "Linha fora do universo",
            )

            for registro in escopo["linhas"].values():
                exigir(
                    set(registro) == {"valores", "jornada"},
                    "Chaves do registro divergentes",
                )

                valores = registro["valores"]
                exigir(
                    set(valores) == set(campos),
                    "Rubricas divergentes",
                )

                exigir(
                    Decimal(valores["mes"]) == mes
                    and Decimal(valores["ano"]) == ano,
                    "Competencia da linha divergente",
                )

                for valor in valores.values():
                    if valor is not None:
                        exigir(
                            isinstance(valor, str)
                            and Decimal(valor).is_finite(),
                            "Valor numerico invalido",
                        )

    return coleta


def unidade(campo):
    if campo.startswith("horas_") or campo == "saldo_banco_horas":
        return "horas"
    if campo.startswith("minutos_"):
        return "minutos"
    if campo.startswith("dias_"):
        return "dias"
    if campo.startswith("semanas_"):
        return "semanas"
    return "contagem"


def chave_caso(caso):
    return (
        -abs(Decimal(caso["delta"])),
        caso["empresa"],
        caso["id"],
    )


def comparar(base, nova):
    exigir(
        set(base["campos"]) == set(nova["campos"]),
        "Rubricas diferentes entre as arvores",
    )

    campos = sorted(set(base["campos"]) - {"mes", "ano"})

    saida = {
        "agora": AGORA,
        "tolerancia": str(TOLERANCIA),
        "escopos": [],
        "lacunas": [],
        "exportadas_alteradas": [],
        "competencias": {
            comp: {
                campo: {
                    "unidade": unidade(campo),
                    "casos": [],
                }
                for campo in campos
            }
            for comp in ALVO
        },
    }

    lacunas = saida["lacunas"]
    sem_leitura = {"base": set(), "nova": set()}
    mudaram = set()
    sem_mudanca = set()
    pessoas_com_lacuna = set()

    for comp in ALVO:
        eb = base["escopos"][comp]
        en = nova["escopos"][comp]

        for eid in sorted(eb.keys() | en.keys(), key=int):
            a = eb.get(eid)
            b = en.get(eid)

            ub = set(a["universo"]) if a else set()
            un = set(b["universo"]) if b else set()
            la = a["linhas"] if a else {}
            lb = b["linhas"] if b else {}

            exportada = {
                "base": a["exportada"] if a else None,
                "nova": b["exportada"] if b else None,
            }

            guardada = {
                "base": a["guardada"] if a else None,
                "nova": b["guardada"] if b else None,
            }

            saida["escopos"].append({
                "competencia": comp,
                "empresa": int(eid),
                "exportada": exportada,
                "guardada": guardada,
                "universo_base": len(ub),
                "universo_nova": len(un),
                "somente_base": sorted(ub - un),
                "somente_nova": sorted(un - ub),
            })

            janela_igual = (
                a is not None and b is not None
                and (a["ini"], a["fim"]) == (b["ini"], b["fim"])
            )

            if not janela_igual:
                lacunas.append({
                    "competencia": comp,
                    "empresa": int(eid),
                    "motivo": "escopo_ou_janela_divergente",
                })

            if ub != un:
                lacunas.append({
                    "competencia": comp,
                    "empresa": int(eid),
                    "motivo": "universo_divergente",
                    "somente_base": sorted(ub - un),
                    "somente_nova": sorted(un - ub),
                })

            for cid in sorted(ub | un):
                chave = (comp, int(eid), cid)
                identidade = {
                    "id": cid,
                    "empresa": int(eid),
                    "competencia": comp,
                }

                ra = la.get(str(cid))
                rb = lb.get(str(cid))

                faltantes = []

                if ra is None:
                    sem_leitura["base"].add(chave)
                    faltantes.append("base")

                if rb is None:
                    sem_leitura["nova"].add(chave)
                    faltantes.append("nova")

                if faltantes:
                    lacunas.append({
                        **identidade,
                        "motivo": "sem_leitura",
                        "lados": faltantes,
                    })
                    pessoas_com_lacuna.add(cid)
                    continue

                if not janela_igual:
                    pessoas_com_lacuna.add(cid)
                    continue

                inicio_lacunas = len(lacunas)
                mudou = False

                for lado, registro in (("base", ra), ("nova", rb)):
                    if registro["jornada"] is None:
                        lacunas.append({
                            **identidade,
                            "motivo": "sem_apuracao_observada",
                            "lado": lado,
                        })

                for campo in campos:
                    va = ra["valores"][campo]
                    vb = rb["valores"][campo]

                    if va is None or vb is None:
                        lacunas.append({
                            **identidade,
                            "motivo": "campo_indisponivel",
                            "rubrica": campo,
                            "antes": va,
                            "depois": vb,
                        })
                        continue

                    delta = Decimal(vb) - Decimal(va)

                    if abs(delta) < TOLERANCIA:
                        continue

                    mudou = True

                    caso = {
                        **identidade,
                        "rubrica": campo,
                        "antes": va,
                        "depois": vb,
                        "delta": str(delta),
                    }

                    saida["competencias"][comp][campo][
                        "casos"
                    ].append(caso)

                    if exportada["base"] or exportada["nova"]:
                        saida["exportadas_alteradas"].append({
                            **caso,
                            "exportada": exportada,
                            "guardada": guardada,
                        })

                if mudou:
                    mudaram.add(chave)

                if len(lacunas) != inicio_lacunas:
                    pessoas_com_lacuna.add(cid)
                elif not mudou:
                    sem_mudanca.add(chave)

    for rubricas in saida["competencias"].values():
        for resultado in rubricas.values():
            casos = resultado["casos"]
            casos.sort(key=chave_caso)

            deltas = [Decimal(c["delta"]) for c in casos]

            resultado["colaboradores_mudam"] = len({
                c["id"] for c in casos
            })
            resultado["soma_sobe"] = str(
                sum((d for d in deltas if d > 0), Decimal(0))
            )
            resultado["soma_desce"] = str(
                sum((-d for d in deltas if d < 0), Decimal(0))
            )
            resultado["maiores_15"] = casos[:15]

    saida["exportadas_alteradas"].sort(key=chave_caso)

    ids_mudaram = {cid for _, _, cid in mudaram}
    ids_sem_mudanca = {cid for _, _, cid in sem_mudanca}
    faltantes = sem_leitura["base"] | sem_leitura["nova"]

    saida["total"] = {
        "colaborador_competencia_mudam": len(mudaram),
        "col

[truncado em 20000 de 23464 caracteres]

## 19/12 02:44 · sessao a661beac6978 · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 18 | proximo: rodar as 7 sondas parciais em leitura | onde: app/docs/CORTES.md:724

| linha | obra | medida no script? | se nao, por que e onde se mede (sombra com motor, reproducao de porta, trilha inexistente) |
|---:|---|---|---|
| 2193 | [nome]-PRECEDENCIA-FERIADO-EDITADA | Sim, dias com precedência divergente | Dinheiro na sombra. `app/ponto/precedencia.py:358-418` |
| 2254 | LASTRO-FAIXA-SEM-DEFAULT | Sim, catálogo e incidência efetiva | Dinheiro na sombra. `app/ponto/precedencia.py:52-79,408` |
| 2830 | FAIXA-NO-CADASTRO | Parcial, mesma incidência da 2254 | Efeito da futura faixa cadastrada [nao verificado]. `app/docs/BACKLOG.md:2830` |
| 1706 | CARIMBO-SEM-VIGENCIA | Não | Relavra na sombra. Trilha histórica de vigência incompleta. `app/escala/services/vigencia_sem_trilha.py:1-30` |
| 2699 | B5-F4-DONA-DO-PROTESTO | Não | Reprodução do backfill. Identidade anterior da cobertura [nao verificado]. `app/ponto/portas/celula.py:1856-1876` |
| 2844 | TIPO-ATA-12-CHAVES-B | Parcial, lâmpadas de fatos reais sem instante com fuso | Demais chaves [nao verificado]. `app/ponto/services/cartorio.py:744-756` |
| 2700 | GUARDA-09-TODO-ESCRITOR | Não | Reprodução dos escritores na sombra, considerando a exceção histórica da apuração de furo. `app/ponto/services/dia_pago.py:631-719` |
| 2799 | H12H06-B-FILA-OPUS | Parcial, carimbos futuros e precoces | Demais subitens na sombra. `app/ponto/models.py:472`, `app/docs/BACKLOG.md:2799` |
| 2266 | FOLHA-JULGA-DIA-ORFAO-COL741 | Não | Sombra com motor. O estoque O85 mede pagamento de órfãos e a divergência efetiva entre leitores permanece [nao verificado]. `app/ponto/services/dia_pago.py:300-303`, `app/ponto/services/espelho.py:798-804` |
| 2241 | PONTA-ACHADOS-OPUS-V4 | Não | Sombra e reprodução de concorrência. Eventos baixados são expurgados. `app/ponto/services/he_pendente_lavrado.py:85-90`, `app/chamados/reconciliador.py:1631` |
| 1522 | K6-SITIOS-FORA-DO-CARTORIO | Não | Reprodução das portas. Trilha integral dos atos [nao verificado]. `app/chamados/services/materializacao.py:1375-1397` |
| 2195 | [nome]-VIEW-EMPRESAS-VISIVEIS | Não | Reprodução das views. Visibilidade histórica no instante do ato [nao verificado]. `app/colaboradores/queries.py:78-87`, `app/ponto/portas/celula.py:758-776` |
| 1549 | O67b | Parcial, item 9 | Itens 6 a 8 na sombra. `app/ponto/services/dia_decidido.py:485,543-556`, `app/relatorios/pdf_espelho.py:636-646` |
| 2782 | PWA-FILA-OFFLINE-400 | Não | Trilha inexistente dos descartes e reprodução das falhas HTTP. `app/static/pwa.js:166-175`, `app/templates/ponto/bater_ponto_v2.html:366-381` |
| 2692 | TRIAGEM-OFFLINE-SEM-CAMERA | Não | Reprodução do clique offline. A perda precede o enfileiramento. `app/templates/ponto/triagem/apto.html:242-282` |
| 2718 | TRIAGEM-OFFLINE-FILA | Não | Reprodução da sincronização. Valores originais omitidos indisponíveis. `app/static/pwa.js:107-158` |
| 1930 | ATA-X-TURNO-PAUSA | Não | Sombra com motor para reproduzir o alinhamento e classificar pela L-084. `app/escala/utils.py:617-656` |
| 1941 | VINCULO-DE-HOJE-FORA-DO-CENSO | Parcial, dias excluídos do drawer apesar de vínculo válido | Demais leitores na sombra. `app/colaboradores/services/drawer.py:114-126`, `app/escala/alimentacao.py:240` |

As medidas de minutos divergentes e a certificação final FP/FN da FOLHA-ESTRATIFICA permanecem [nao verificado]. O script mede a incidência observável pelas funções reais e consulta a existência de entrega vigente. (`app/docs/CORTES.md:724`, `app/folha/export.py:668`)

Execução e duração em produção [nao verificado].

```python
from collections import defaultdict
from contextlib import redirect_stdout, redirect_stderr
from datetime import datetime, timedelta
from functools import lru_cache
import logging


PADRAO = {(11, 2026), (12, 2026)}

OBRAS = {
    2193: "[nome]-PRECEDENCIA-FERIADO-EDITADA",
    2254: "LASTRO-FAIXA-SEM-DEFAULT",
    2830: "FAIXA-NO-CADASTRO",
    2844: "TIPO-ATA-12-CHAVES-B",
    2799: "H12H06-B-FILA-OPUS",
    1549: "O67b",
    1941: "VINCULO-DE-HOJE-FORA-DO-CENSO",
}


class Descarte:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


@lru_cache(maxsize=1)
def hoje():
    from django.utils import timezone

    return timezone.localdate()


@lru_cache(maxsize=1)
def universo(mes, ano):
    # app/ponto/services/fechamento.py:505
    from ponto.services.fechamento import universo_da_competencia

    # app/ponto/janelas.py:66
    from ponto.janelas import janela_fechamento

    colabs = list(
        universo_da_competencia(mes, ano)
        .select_related("empresa")
        .order_by("pk")
    )
    janelas = {
        c.pk: janela_fechamento(mes, ano, c.empresa)
        for c in colabs
    }
    return colabs, janelas


def dias_inclusivos(inicio, fim):
    for n in range((fim - inicio).days + 1):
        yield inicio + timedelta(days=n)


def resultado(pares, obs):
    return {cid for cid, _ in pares}, len(pares), obs


@lru_cache(maxsize=1)
def carga(mes, ano):
    # app/escala/alimentacao.py:54,83,107
    from escala.alimentacao import (
        celulas_do_periodo,
        escalas_do_periodo_por_colab,
        folgas_do_periodo,
    )

    colabs, janelas = universo(mes, ano)
    inicio = min(i for i, f in janelas.values())
    fim = max(f for i, f in janelas.values())

    celulas = celulas_do_periodo(
        [c.pk for c in colabs], inicio, fim
    )

    por_colab = defaultdict(dict)
    for chave, celula in celulas.items():
        por_colab[chave[0]][chave] = celula

    geradoras = {
        cel.escala_geradora_id
        for cel in celulas.values()
        if cel.escala_geradora_id is not None
    }

    vinculos = escalas_do_periodo_por_colab(
        [c.pk for c in colabs],
        inicio,
        fim,
        mais=list(geradoras),
    )

    folgas = folgas_do_periodo(
        list({
            v.pk
            for lista in vinculos.values()
            for v in lista
        }),
        inicio,
        fim,
    )

    return celulas, por_colab, vinculos, folgas


@lru_cache(maxsize=1)
def fatos_da_competencia(mes, ano):
    # app/core/feriados.py:96,135
    from core.feriados import carregar, feriados_do_colab

    # app/ponto/precedencia.py:259
    from ponto.precedencia import fatos_do_periodo

    colabs, janelas = universo(mes, ano)
    _, por_colab, vinculos, folgas = carga(mes, ano)

    inicio = min(i for i, f in janelas.values())
    fim = max(f for i, f in janelas.values())
    feriados = carregar(inicio, fim)

    fatos = {}
    for c in colabs:
        i, f = janelas[c.pk]
        cs = por_colab.get(c.pk, {})
        vs = vinculos.get(c.pk, [])

        feriados_dia = feriados_do_colab(
            c, i, f,
            carregados=feriados,
            vinculos=vs,
            celulas=cs,
        )

        fatos[c.pk] = fatos_do_periodo(
            c, i, f,
            feriados=feriados_dia,
            vinculos=vs,
            folgas_foto=folgas,
            celulas_geradoras=cs,
        )

    return fatos


def medir_2193(mes, ano):
    # Juiz de vínculo: app/escala/alimentacao.py:240
    from escala.alimentacao import vinculo_do_dia

    # Origem/trabalha: app/escala/models.py:1841-1850
    # Resposta do juiz: app/ponto/precedencia.py:358-418
    celulas, por_colab, vinculos, _ = carga(mes, ano)
    fatos = fatos_da_competencia(mes, ano)

    candidatos = set()
    atingidos = set()

    for cid, dias in fatos.items():
        cs = por_colab.get(cid, {})
        vs = vinculos.get(cid, [])

        for dia, fato in dias.items():
            cel = celulas.get((cid, dia))

            if not cel or cel.origem != "editada":
                continue
            if cel.trabalha is not True:
                continue
            if vinculo_do_dia(
                cid, dia, vs, celulas=cs
            ) is None:
                continue

            if fato["fatos"]["feriado"]:
                candidatos.add((cid, dia))

            if (
                fato["faixa"] == "feriado"
                and "trabalho" in fato["suprimidos"]
            ):
                atingidos.add((cid, dia))

    return resultado(
        atingidos,
        f"fp_filtro={len(candidatos - atingidos)},"
        f"fn_filtro={len(atingidos - candidatos)}",
    )


@lru_cache(maxsize=1)
def incidencia_sem_faixa(mes, ano):
    # app/ponto/models.py:583-615
    from ponto.models import TipoAusencia

    # Mapa e juiz reais: app/ponto/precedencia.py:52-79
    from ponto.precedencia import _FAIXA_DE_TIPO, faixa_de

    ativos = set(
        TipoAusencia.objects.filter(ativo=True)
        .values_list("codigo", flat=True)
    )

    respostas = {tipo: faixa_de(tipo) for tipo in ativos}
    fora = ativos.difference(_FAIXA_DE_TIPO)

    fallback = {
        tipo
        for tipo in fora
        if respostas[tipo] == "atestado"
    }

    fatos = fatos_da_competencia(mes, ano)
    atingidos = set()
    tipos_incidentes = set()

    # Lista de ausências efetivamente incidentes:
    # app/ponto/precedencia.py:408
    for cid, dias in fatos.items():
        for dia, fato in dias.items():
            incidentes = (
                set(fato["fatos"]["ausencias"]) & fallback
            )
            if incidentes:
                atingidos.add((cid, dia))
                tipos_incidentes.update(incidentes)

    return (
        atingidos,
        len(ativos),
        len(fora),
        len(fallback),
        len(tipos_incidentes),
    )


def medir_2254(mes, ano):
    pares, ativos, fora, fallback, incidentes = (
        incidencia_sem_faixa(mes, ano)
    )
    return resultado(
        pares,
        f"ativos={ativos},sem_faixa={fora},"
        f"fallback_atestado={fallback},incidentes={incidentes}",
    )


def medir_2830(mes, ano):
    # Causa compartilhada com 2254:
    # app/docs/BACKLOG.md:2254,2830
    pares, ativos, fora, _, incidentes = (
        incidencia_sem_faixa(mes, ano)
    )
    return resultado(
        pares,
        f"mesma_causa_2254,ativos={ativos},"
        f"sem_faixa={fora},incidentes={incidentes}",
    )


def instante_com_fuso(valor):
    # Validação do formato, conforme o contrato da chave:
    # app/ponto/services/cartorio.py:744-756
    if not isinstance(valor, str):
        return False

    try:
        instante = datetime.fromisoformat(
            valor.replace("Z", "+00:00")
        )
        return instante.utcoffset() is not None
    except ValueError:
        return False


def medir_2844(mes, ano):
    # estado_da_lampada(lampada, *, somente_lavrado=True)
    # app/ponto/marcos.py:20-29
    from ponto.marcos import estado_da_lampada

    # app/ponto/models.py:12-16
    from ponto.models import Batida

    _, janelas = universo(mes, ano)
    celulas, _, _, _ = carga(mes, ano)

    atingidos = set()
    quantidade = 0
    tipos_reais = dict(Batida.TIPO_CHOICES)

    for (cid, dia), cel in celulas.items():
        inicio, fim = janelas[cid]
        if not inicio <= dia <= fim:
            continue

        # Escritor das lâmpadas: cartorio.py:744-756
        for lampada in (cel.ata or {}).get("lampadas") or []:
            if not isinstance(lampada, dict):
                continue
            if estado_da_lampada(lampada) is not True:
                continue
            if lampada.get("tipo_real") not in tipos_reais:
                continue
            if lampada.get("isencao") or lampada.get("dispensada"):
                continue

            luz = lampada.get("luz")
            if luz and not instante_com_fuso(luz):
                atingidos.add((cid, dia))
                quantidade += 1

    return resultado(
        atingidos,
        f"lampadas_sem_instante={quantidade}",
    )


def medir_2799(mes, ano):
    # app/ponto/models.py:403-474
    from ponto.models import FechamentoMensal
    from django.utils import timezone

    colabs, janelas = universo(mes, ano)

    carimbos = (
        FechamentoMensal.objects.filter(
            mes=mes,
            ano=ano,
            colaborador_id__in=[c.pk for c in colabs],
            derivado_em__isnull=False,
        )
        .values_list("colaborador_id", "derivado_em")
    )

    futuros = set()
    precoces = set()

    for cid, derivado_em in carimbos:
        inicio, _ = janelas[cid]

        data_carimbo = (
            timezone.localtime(derivado_em).date()
            if timezone.is_aware(derivado_em)
            else derivado_em.date()
        )

        # Janela real da competência: app/ponto/janelas.py:66
        if inicio > hoje():
            futuros.add(cid)

        if inicio > data_carimbo:
            precoces.add(cid)

    afetados = futuros | precoces

    # Dias abrangidos pelas janelas dos carimbos encontrados.
    # Impacto diário em dinheiro: [nao verificado].
    dias = sum(
        (janelas[cid][1] - janelas[cid][0]).days + 1
        for cid in afetados
    )

    return (
        afetados,
        dias,
        f"carimbos_futuros={len(futuros)},"
        f"carimbos_precoces={len(precoces)},"
        "dias=cobertura_das_janelas",
    )


def medir_1549(mes, ano):
    # CargaDaJanela(colaboradores, ini, fim, *, dias_anteriores=0)
    # cobertura(self, colab, para) -> {data: Ausencia}
    # app/ponto/turnos.py:3295,3404-3415
    from ponto.turnos import CargaDaJanela

    # app/ponto/models.py:316-372
    from ponto.models import DiaPago

    # rotulo_de(ausencia): app/ponto/services/dia_decidido.py:543
    from ponto.services.dia_decidido import rotulo_de

    # ate_ontem(data_fim, *, hoje)
    # app/relatorios/cartao_pela_celula.py:37-39
    from relatorios.cartao_pela_celula import ate_ontem

    colabs, janelas = universo(mes, ano)
    fatos = fatos_da_competencia(mes, ano)

    inicio = min(i for i, f in janelas.values())
    fim = max(f for i, f in janelas.values())

    carga_periodo = CargaDaJanela(colabs, inicio, fim)

    # Leitura do estoque lavrado.
    # app/ponto/services/dia_pago.py:726-740
    linhas = {
        (cid, dia): minutos
        for cid, dia, minutos in (
            DiaPago.objects.filter(
                mes=mes,
                ano=ano,
                versao="motor",
                tipo=DiaPago.TIPO_DIA,
                colaborador_id__in=[c.pk for c in colabs],
            )
            .values_list(
                "colaborador_id", "data", "minutos_abonados"
            )
        )
    }

    atingidos = set()
    sem_linha = set()
    rotulos = {}

    for c in colabs:
        i, f = janelas[c.pk]
        f = ate_ontem(f, hoje=hoje())

        for dia, ausencia in carga_periodo.cobertura(
            c, "folha"
        ).items():

            if not i <= dia <= f or ausencia.tipo != "atestado":
                continue

            fato = fatos[c.pk].get(dia)
            if not fato:
                continue

            # app/ponto/precedencia.py:383-411
            if (
                fato["tipo_do_dia"] != "atestado"
                or "folga" not in fato["suprimidos"]
                or fato["fatos"]["feriado"]
            ):
                continue

            if ausencia.pk not in rotulos:
                rotulos[ausencia.pk] = rotulo_de(ausencia)

            # Palavra usada pelo PDF:
            # app/relatorios/pdf_espelho.py:636-646
            if not rotulos[ausencia.pk].endswith("(abonado)"):
                continue

            chave = (c.pk, dia)
            if chave not in linhas:
                sem_linha.add(chave)
            elif linhas[chave] == 0:
                atingidos.add(chave)

    return resultado(
        atingidos,
        f"item9_rotulo_abonado_abono_zero,"
        f"sem_linha_lavrada={len(sem_linha)}",
    )


def medir_1941(mes, ano):
    # piso_visual(colaborador, hoje)
    # app/ponto/services/espelho.py:17-53
    from ponto.services.espelho import piso_visual

    # app/ponto/janelas.py:72,78
    from ponto.janelas import janela_atual, janela_anterior

    # app/escala/alimentacao.py:240
    from escala.alimentacao import vinculo_do_dia

    # app/core/constants.py:5
    from core.constants import DATA_INICIO_OPERACAO

    colabs, janelas = universo(mes, ano)
    _, por_colab, vinculos, _ = carga(mes, ano)

    atingidos = set()
    dias_examinados = 0

    for c in colabs:
        i, f = janelas[c.pk]

        # Alcance efetivo do drawer:
        # app/colaboradores/services/drawer.py:114-126
        anterior = janela_anterior(hoje(), c.empresa)
        atual = janela_atual(hoje(), c.empresa)

        inicio = max(i, anterior[0], DATA_INICIO_OPERACAO)
        fim = min(f, atual[1], hoje())

        if inicio > fim:
            continue

        piso = piso_visual(c, hoje())
        cs = por_colab.get(c.pk, {})
        vs = vinculos.get(c.pk, [])

        for dia in dias_inclusivos(inicio, fim):
            dias_examinados += 1

            if dia >= piso:
                continue

            if vinculo_do_dia(
                c.pk, dia, vs, celulas=cs
            ) is not None:
                atingidos.add((c.pk, dia))

    return resultado(
        atingidos,
        f"drawer_vinculo_valido_excluido,"
        f"dias_examinados={dias_examinados}",
    )


@lru_cache(maxsize=1)
def exportada_errada(mes, ano):
    # ExportacaoDominio: app/folha/models.py:75-104
    # anotar_vigencia(regs): app/folha/models.py:203-222
    from folha.models import ExportacaoDominio, anotar_vigencia

    # competencia_entregue(empresa_id, mes, ano, registro=False,
    #                      *, exportacoes=None)
    # app/folha/export.py:668-706
    from folha.export import competencia_entregue

    registros = anotar_vigencia(list(
        ExportacaoDominio.objects.filter(mes=mes, ano=ano)
        .only(
            "pk", "empresa_id", "mes", "ano",
            "gerado_em", "invalidada_em",
        )
        .order_by()
    ))

    grupos = defaultdict(list)
    for r in registros:
        grupos[r.empresa_id].append(r)

    for empresa_id, grupo in grupos.items():
        if competencia_entregue(
            empresa_id, mes, ano,
            registro=True,
            exportacoes=grupo,
        ) is not None:
            # Atribuição monetária à causa: [nao verificado].
            return "nao_medido"

    # Nenhuma entrega vigente nessa competência.
    return "nao"


def competencias_2799():
    # app/ponto/models.py:403-474
    from ponto.models import FechamentoMensal

    comps = PADRAO | {(5, 2026), (6, 2026)}

    carimbadas = (
        FechamentoMensal.objects
        .filter(ano__gte=2026, derivado_em__isnull=False)
        .order_by()
        .values_list("mes", "ano")
        .distinct()
    )

    for mes, ano in carimbadas:
        if (ano, mes) >= (2026, 12):
            comps.add((mes, ano))
            anterior = (
                (12, ano - 1) if mes == 1 else (mes - 1, ano)
            )
            comps.add(anterior)

    return comps


def executar(linha, funcao, mes, ano, amostras):
    prefixo = (
        f"MEDIDA {linha} {OBRAS[linha]} comp={mes:02d}/{ano}"
    )

    try:
        with redirect_stdout(Descarte()), redirect_stderr(Descarte()):
            colabs, _ = universo(mes, ano)

            if colabs:
                ids, dias, obs = funcao(mes, ano)
                exportada = exportada_errada(mes, ano)

        if not colabs:
            print(f"{prefixo} universo=SEM UNIVERSO")
            return

        # Limite acumulado de 10 IDs distintos por dívida.
        restantes = 10 - len(amostras[linha])
        novos = sorted(ids - amostras[linha])[:restantes]
        amostras[linha].update(novos)

        if novos:
            obs += ",ids=" + ",".join(str(int(pk)) for pk in novos)

        print(
            f"{prefixo} universo={len(colabs)} "
            f"colabs={len(ids)} dias={dias} "
            f"minutos=nao_medido exportada_errada={exportada} "
            f"obs={obs}"
        )

    except Exception as erro:
        print(f"ERRO {linha} {type(erro).__name__}")


def principal():
    logging.disable(logging.CRITICAL)

    try:
        with redirect_stdout

[truncado em 20000 de 21101 caracteres]

## 19/12 02:43 · sessao 9504d6467f33 · SELOS-LENTOS-CENSO-300 · verificador · origem=Code

RESUMO: vermelho | proximo: resolver o alcance da reabertura por lei | onde: app/docs/PROMPTS.md:3998

**A. Conferência do aval**

- Confirmados 86 de 86, com um vermelho herdado, e pouso em `8338ce24e`, às 12:44:43 (x_3, PROXIMO de 12:17 e registro do pouso). A íntegra dos respectivos recibos está [nao verificado].
- Mapa entregue às 12:50, rc=0, bloqueia 0. Congelamento registrado. A fatia seguinte recebeu corte próprio. `app/docs/BACKLOG.md:2965`, `app/docs/CORTES.md:729`.
- Os seis componentes citados existem. `bin/disjuntor.py:2`, `bin/hook_stop_fila1.py:2`, `bin/codex_pergunta.sh:2`, `bin/rc_sem_colher.py:2`, `bin/suite.sh:2`, `bin/acorda.py:2`.
- Cobertura integral dos oito tipos de job, sete dias, seis conceitos e classificação das peças [nao verificado]. O corpo do mapa não foi fornecido.

**B. Alcance do PROIBIDO**

**A sessao nao abre o construtor.** O item 1 de x_1 autorizou seguir o pouso em curso, já consumado. O PROIBIDO está redigido sem ressalva que autorize nova construção da SELOS. Estender essa autorização à volta posterior exige resolver seu alcance literal. `x_1_aval.txt:2–7`, `CLAUDE.md:31`, `app/docs/LEIS.md:62`.

Há uma lacuna sobre reabertura autônoma. A obra está **NO AR**, estado terminal pelo juiz existente. `app/docs/BACKLOG.md:1528` (recorte x_3), `bin/hook_stop_fila1.py:66`, `:157–178`.

**perguntas de lei: 1**

1. Pode reabrir essa obra de instrumento já pousada para os três barateamentos?

   - SELOS-LENTOS-JA e CURAS-PELO-OPUS autorizam expressamente o barateamento Git, já aplicado. Não explicitam a volta posterior. `app/docs/CORTES.md:727`, `app/docs/PROMPTS.md:3983`, `bin/disjuntor.py:1498–1523`.
   - TRES-LEIS altera a ordem e as tentativas da n9. `app/docs/PROMPTS.md:3982`.
   - B3-SOLTA-PRAZO-CUMPRIDO delimita a p9 à cura do vermelho da p8b. A autorização adicional para SELOS permanece [nao verificado].
   - A moratória preserva obras em comboio e admite exceção por bug provado que trave pouso de produto. Seu encerramento e essa condição no caso atual estão [nao verificado]. `app/docs/BACKLOG.md:3326–3328`, `app/docs/PROMPTS.md:3870`.
   - A autonomia geral autoriza curas, mas a reabertura após pouso sob este corte continua sem resposta expressa. `app/docs/LEIS.md:66`, `CLAUDE.md:25–31`.

**C. Leis vivas**

O congelamento original da 3b foi parcialmente corrigido pelo RUNNER-ORQUESTRADOR, agora condicionado ao pouso do registro do job. `app/docs/CORTES.md:735–739`.

O rito proposto em x_2 respeita os requisitos de mão única, opus final e preservação dos mutantes. Isso não resolve a autorização de escopo. `CLAUDE.md:301`, `app/docs/CORTES.md:720`.

**D. PRONTO**

- Mapa entregue. Completude das partes (a), (b) e (c) [nao verificado].
- SELOS ainda fora da meta. O dado fornecido registra 423,4 s, excedendo em 3,4 s o teto vigente de 420 s. `logs/B3-SOLTA-INSTAVEL/mede_censo_p9/r.rc:1` (x_3), `bin/suite_impacto_host.sh:25–26`.
- PRONTO original verificável por oito origens, oito controles e 168 mutantes mortos em até 300 s, com folga medida na VM, seguido da n9 verde. `bin/tests/test_censo_antes_da_vaga.sh:34`, `:157–161`, `app/docs/BACKLOG.md:1528`, `app/docs/CORTES.md:727`.

Os ganhos dos três barateamentos e a identidade Git da cópia estão [nao verificado]. Essas lacunas não alteram a decisão de manter o construtor fechado.

## 19/12 02:42 · sessao f7ebb528f408 · - · - · origem=Ronald (tmux)

- A apuração real pode ser observada com `patch.object(fechamento, "apurar_por_fatia", new=observar)`. O observador chama a função original, captura `resultado` e `dias_cobertos`, e retorna a mesma apuração. `app/ponto/services/fechamento.py:85-99,167-169,991-998`.
- O agrupamento diário usa `resultado.dia_da_jornada[id(p)]` e `p.minutos_trabalhados`, incluindo folgas trabalhadas e períodos abertos. Períodos abertos podem conter minutos creditados de pares fechados. `app/ponto/calculador/nucleo.py:367-372,395-405`, `app/ponto/motor_calculo_v2.py:213,313,2797-2857`.
- Os períodos são recortados pela data da jornada antes de serem classificados como normais ou folga trabalhada. `app/ponto/motor_calculo_v2.py:2708-2716,2742-2745,2776-2778`.
- O diário da apuração possui limites de cobertura. O fechamento recupera minutos órfãos posteriormente e classifica as folgas para compor as rubricas finais. `app/ponto/services/fechamento.py:1065-1084,1215-1255`.
- `propagar_falha=True` relança erros do colaborador. A grade tem tratamento interno que pode produzir `None`, valor que precisa ser preservado. `app/ponto/services/fechamento.py:1354-1373,1573-1579`.
- Os registros de sucesso examinados carregam identificadores, sem nomes. Exceções internas do motor podem registrar tracebacks, cujo conteúdo pessoal permanece [não verificado]. `app/ponto/services/fechamento.py:1083-1084,1254-1255`, `app/ponto/motor_calculo_v2.py:667-669,1428-1430,1502-1506,1537-1541`.
- Compatibilidade da outra árvore e execução na sombra permanecem [não verificado].

## 19/12 02:42 · sessao 0eceb590e2b7 · - · - · origem=Ronald (tmux)

- `recalcular_fechamento_mes` aceita todos os parâmetros do modelo, com `somente_leitura=True`, `lavrar_dias_pagos=False`, `calcular_devido=True`, `propagar_falha=True` e `agora` fixo. `app/ponto/services/fechamento.py:648–653,746,792,1389,1573–1579`.
- O retorno padrão contém exatamente 26 chaves numéricas, incluindo mês e ano. `app/ponto/management/commands/aplicar_09_corte_b.py:71–78`, `app/ponto/services/fechamento.py:2171–2175`.
- Cinco campos podem retornar `None` quando a grade não responde. Preserve esse estado e contabilize a indisponibilidade. `app/ponto/services/fechamento.py:1360–1371`.
- `inconsistencias` contém uma contagem inteira. `app/ponto/services/fechamento.py:1373,1379`.
- A guarda vigente no código da cópia inclui somente setembro de 2026. Exportação efetiva das empresas nas três competências solicitadas [nao verificado]. `app/ponto/services/fechamento.py:39–53,1867–1889,1932–1944`.
- O fechamento retorna horas, minutos e contagens. O TXT encaminha quantidades ao Domínio, que calcula reflexos de DSR. O impacto monetário em reais permanece [nao verificado]. `app/ponto/models.py:417–474`, `app/folha/export.py:34–43,419–476,843–853`.

Todos os arquivos permaneceram intactos. Uma janela de leitura teve 129 linhas, excedendo ligeiramente a meta de aproximadamente 120.

## 19/12 02:42 · sessao 364ced0766f3 · - · - · origem=Ronald (tmux)

- `empresas_exportadas_no_escopo(mes, ano, empresa_ids=ids)` consulta o juiz K6 e aceita IDs explícitos, incluindo empresas inativas. Cite `app/ponto/services/fechamento.py:1867-1911`.
- O predicado K6 exige TXT vigente sem invalidação. Cite `app/folha/export.py:668-706`.
- `empresas_com_competencia_guardada(mes, ano, empresa_ids=ids, exportadas=exportadas)` determina quais empresas estão efetivamente guardadas. Cite `app/ponto/services/fechamento.py:1932-1944`.
- A guarda da cópia contém somente setembro de 2026. Outubro, novembro e dezembro estão fora dela. Cite `app/ponto/services/fechamento.py:39-53`.
- `calcular_devido=True` com leitura pura permite calcular até competências guardadas, medindo o devido hipotético. Cite `app/ponto/services/fechamento.py:648-678,746-762,792-810`.
- As exportações efetivas da sombra estão [não verificado].
- O fechamento retorna 26 campos, incluindo mês, ano e quantitativos em horas, minutos, dias e contagens. Cite `app/ponto/management/commands/aplicar_09_corte_b.py:71-78`, `app/ponto/services/fechamento.py:2171-2175`. O impacto em reais está [não verificado]. O Domínio calcula reflexos da folha. Cite `app/folha/export.py:419-475`.

## 19/12 02:41 · sessao 01a96a46a392 · BO-ROTULO-TERCEIRO-VOCABULARIO · construtor · origem=Code

RESUMO: achado 0 | proximo: Code executar RED-CERTO, suite e mutantes | onde: app/escala/services/cadastro_realidade.py:1222

## Cura

- Supressão pela identidade medida em `ecs_a11` e pelo mês civil de `medido_ate`. Retirada a consulta ao vínculo vigente no fim medido. `app/escala/services/cadastro_realidade.py:1027,1134-1139,1222-1226`.
- Ajustados os controles de identidade desconhecida. `app/folha/tests/test_dono_cadastral_do_dia.py:527-530,738-765`.

## RED

- `test_a11_datada_representa_lavra_apos_troca_retroativa_no_fim_medido` exige exclusivamente a datada de A, seu endereço e uma ocorrência no placar. `app/folha/tests/test_dono_cadastral_do_dia.py:579-616`.
- `test_a11_datada_representa_lavra_apos_encerrar_vinculo_sem_sucessor` exige exclusivamente a datada após o encerramento de A. `app/folha/tests/test_dono_cadastral_do_dia.py:618-635`.
- Ajustado `test_a11_datada_representa_agregada_do_mes_e_vinculo_medidos` para exigir ambas quando falta `ecs_a11`. `app/folha/tests/test_dono_cadastral_do_dia.py:520-535`.

## Mutantes

Cada diff foi conferido individualmente com `git apply --check`. A execução dos respectivos testes está [nao verificado]. [nao verificado]

### M1 — Restaurar a exigência do vínculo vigente no fim medido

Deve morrer nos dois RED novos. `app/folha/tests/test_dono_cadastral_do_dia.py:579,618`.

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1219,8 +1219,11 @@
                 continue
             if cod == 'A11':
                 da_lavra.add(cid)
+                from escala.alimentacao import vinculo_do_dia_carregado
                 ec_medido = (d.get('ecs_a11') or {}).get(str(cid))
-                if ec_medido is not None and mes_da_lavra is not None and any(
+                ec_da_lavra = (getattr(vinculo_do_dia_carregado(cid, dia_da_lavra), 'pk', None)
+                               if dia_da_lavra is not None else None)
+                if ec_medido is not None and ec_medido == ec_da_lavra and mes_da_lavra is not None and any(
                         a['codigo'] == 'A11' and a['ec_do_dia'] == ec_medido
                         and a['data'][:7] == mes_da_lavra for a in cad.get(cid, ())):
                     continue
```

### M2 — Ignorar a igualdade do EC

Deve morrer em `test_a11_agregada_do_vinculo_de_ontem_e_datada_do_novo`. `app/folha/tests/test_dono_cadastral_do_dia.py:511`.

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1221,7 +1221,7 @@
                 da_lavra.add(cid)
                 ec_medido = (d.get('ecs_a11') or {}).get(str(cid))
                 if ec_medido is not None and mes_da_lavra is not None and any(
-                        a['codigo'] == 'A11' and a['ec_do_dia'] == ec_medido
+                        a['codigo'] == 'A11'
                         and a['data'][:7] == mes_da_lavra for a in cad.get(cid, ())):
                     continue
                 _e = por_cod.setdefault(cod, {'colabs': set(), 'ocorrencias': 0})
```

### M3 — Ignorar a igualdade do mês

Deve morrer em `test_a11_agregada_e_datada_do_mes_anterior_do_mesmo_vinculo`. `app/folha/tests/test_dono_cadastral_do_dia.py:501`.

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1221,8 +1221,7 @@
                 da_lavra.add(cid)
                 ec_medido = (d.get('ecs_a11') or {}).get(str(cid))
                 if ec_medido is not None and mes_da_lavra is not None and any(
-                        a['codigo'] == 'A11' and a['ec_do_dia'] == ec_medido
-                        and a['data'][:7] == mes_da_lavra for a in cad.get(cid, ())):
+                        a['codigo'] == 'A11' and a['ec_do_dia'] == ec_medido for a in cad.get(cid, ())):
                     continue
                 _e = por_cod.setdefault(cod, {'colabs': set(), 'ocorrencias': 0})
                 _e['colabs'].add(cid)
```

### M4 — Inferir o EC ausente pelo cadastro atual

Deve morrer em `test_a11_datada_representa_agregada_do_mes_e_vinculo_medidos`. `app/folha/tests/test_dono_cadastral_do_dia.py:528-530`.

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1220,6 +1220,9 @@
             if cod == 'A11':
                 da_lavra.add(cid)
                 ec_medido = (d.get('ecs_a11') or {}).get(str(cid))
+                if ec_medido is None and dia_da_lavra is not None:
+                    from escala.alimentacao import vinculo_do_dia_carregado
+                    ec_medido = getattr(vinculo_do_dia_carregado(cid, dia_da_lavra), 'pk', None)
                 if ec_medido is not None and mes_da_lavra is not None and any(
                         a['codigo'] == 'A11' and a['ec_do_dia'] == ec_medido
                         and a['data'][:7] == mes_da_lavra for a in cad.get(cid, ())):
```

## Entrega

- [r.md](/tmp/tmp.FJHngBzV9N/r.md) com o relato e os quatro mutantes.
- Validação sintática e `git diff --check` concluídos nos dois arquivos autorizados.
- RED, suíte e execução dos mutantes reservados à certificação pelo Code [nao verificado]. [nao verificado]

## 19/12 02:41 · sessao db53be6e1a13 · - · - · origem=Ronald (tmux)

O item 9 da O67b é mensurável em leitura mediante cobertura aprovada de atestado, folga suprimida pelo juiz de precedência, rótulo real de abono e linha diária lavrada com zero minutos abonados. O PDF utiliza esse mesmo rótulo. `app/ponto/precedencia.py:383-411`, `app/ponto/services/dia_decidido.py:485,543-556`, `app/relatorios/pdf_espelho.py:176-249,636-646`.

O código proposto foi enviado ao agente principal. Os demais itens dependem da sombra.

## 19/12 02:40 · sessao db53be6e1a13 · - · - · origem=Ronald (tmux)

- **2799 — parcial verificável.** Carimbos de competências futuras mediante `FechamentoMensal.derivado_em` e `janela_fechamento`. app/ponto/models.py:403-474, app/ponto/janelas.py:66.
- **1941 — parcial verificável.** O drawer eleva efetivamente seu limite inferior pelo `piso_visual`. Confrontar os dias excluídos com `vinculo_do_dia`, utilizando alimentação em lote. app/colaboradores/services/drawer.py:114-126, app/ponto/services/espelho.py:17-53, app/escala/alimentacao.py:54-164,240-300.
- **1549 — item 9 verificável.** Confrontar `rotulo_de` sobre atestado incidente em folga com abono lavrado igual a zero. app/ponto/services/dia_decidido.py:485,543-556, app/ponto/precedencia.py:358-411, app/ponto/services/dia_pago.py:726-740, app/relatorios/pdf_espelho.py:636-646.
- **2266 — sombra.** O estoque O85 tem minutos identificáveis, mas o espelho já lê a linha paga. app/ponto/services/dia_pago.py:300-303, app/ponto/services/espelho.py:798-804.
- **2241 — sombra e trilha incompleta.** A apuração dos minutos chama o espelho, enquanto eventos processados são expurgados. app/ponto/services/he_pendente_lavrado.py:85-90, app/chamados/reconciliador.py:1631.
- **1930 — sombra.** A prova causal exige reproduzir o alinhamento com a classificação L-084. app/escala/utils.py:617-656.

## 19/12 02:39 · sessao 945bcee6d264 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 7 | proximo: certificar REDs, mutantes e suíte da F21 | onde: app/ponto/tests/test_pisos_adesao_f5.py:196

## 1. B1 da F5 — curado na origem

Os três comandos passaram a obter o piso da mesma carga que contém a resposta do juiz.

| Comando | Conferência |
|---|---|
| `emitir_furo_retroativo` | Piso e contagem saem do mesmo mapa histórico. `app/ponto/management/commands/emitir_furo_retroativo.py:59-65` |
| `supra_juiz` | Mesma garantia. `app/ponto/management/commands/supra_juiz.py:109-115` |
| `reconciliar_grade` | Uma carga histórica em lote fornece o piso de cada colaborador. `app/ponto/management/commands/reconciliar_grade.py:103-115` |

A ordem está garantida na autoridade:

1. A consulta exclui retratadas. `app/ponto/turnos.py:3017`
2. O histórico é ordenado por colaborador, timestamp e PK. `app/ponto/turnos.py:3162`
3. O dicionário conserva essa ordem, e a projeção substitui somente os valores das chaves existentes. `app/ponto/turnos.py:3187,3105-3114`
4. Sem recorte de apresentação, todas as PKs dessa carga permanecem no resultado. `app/ponto/turnos.py:3226-3232`

### Corridas

| Intercalamento | Resultado atual |
|---|---|
| Nova primeira batida depois da carga | O piso já obtido permanece válido para aquela carga. |
| Retratação da primeira batida depois da carga | A resposta já obtida permanece disponível. |
| Alteração antes da carga | O juiz lê o universo apurável resultante da alteração. |
| Todas as marcas retratadas antes da carga | Histórico legitimamente vazio. Os classificadores pulam o colaborador. A grade conserva o tratamento de ausência de piso. |

`app/ponto/turnos.py:3158-3193`, `app/ponto/management/commands/emitir_furo_retroativo.py:60-65`, `app/ponto/management/commands/supra_juiz.py:110-115`, `app/ponto/management/commands/reconciliar_grade.py:105-115`.

**Limite da garantia:** se a primeira marca viva nascer depois de uma carga efetivamente vazia, `reconciliar_grade` ainda poderá conservar `flo=None` enquanto sua consulta posterior à grade já vê a marca. Essa defasagem entre cargas era possível na volta anterior. A perda de resposta para uma PK viva presente no histórico, objeto do B1, foi eliminada. `app/ponto/management/commands/reconciliar_grade.py:105-117`, `app/escala/utils.py:1454`, `app/ponto/turnos.py:3162-3193`.

### Equivalência sem corrida

**Preservada.** A seleção anterior da primeira PK por `(timestamp, pk)` equivale à primeira chave do histórico completo. Isso vale para diurnos, noturnos, saídas órfãs e colaboradores sem marca apurável. `app/ponto/turnos.py:3057-3061,3105-3114,3162-3163,3187`.

O controle adicional distingue corretamente o dia da primeira marca do menor dia julgado. Uma S de intervalo isolada às 00h01 pode pertencer a D+1, enquanto o par posterior pertence a D. `app/ponto/tests/test_pisos_adesao_f5.py:292-305`.

## 2. Selos novos

- **B1, classificadores:** os quatro casos intercalam criação ou retratação após a resposta real do juiz. Exigem piso D+2, `FURO_PRE_ADOCAO` e ausência de `FURO_SEM_COBRANCA`. Mordida pela regra. `app/ponto/tests/test_pisos_adesao_f5.py:196-237`
- **B1, grade:** os três casos distinguem inserção anterior à primeira viva, nascimento da primeira viva e retratação com saída sobrevivente. Conferem a quantidade de dias pré-adesão. `app/ponto/tests/test_pisos_adesao_f5.py:239-276`
- **Lote:** o observador passou a conferir as primeiras PKs devolvidas pela autoridade efetivamente chamada. Permanece a exigência de um lote e quantidade constante de consultas. `app/ponto/tests/test_pisos_adesao_f5.py:307-339`

A criação, a retratação e a gravação de marcas de intervalo possuem produtores reais. `app/ponto/registro_batida.py:222-230,392-400`, `app/ponto/services/veredito_celula.py:448,490-492`.

Execução das fixtures com banco e morte comportamental dos oito mutantes [nao verificado].

## 3. Item 8 da fila anterior — curado

Os dois selos novos isolam exatamente a combinação que faltava: retratada dentro do pad e marcas vivas dez dias antes. A regressão somente no `Exists` admitiria o colaborador e produziria uma chamada ao classificador, contrariando `vistos == {}`. `app/ponto/tests/test_pisos_adesao_f5.py:278-290`, `app/ponto/management/commands/supra_juiz.py:107-109`, `app/ponto/management/commands/emitir_furo_retroativo.py:57-59`, `app/ponto/turnos.py:1848-1862`.

Mordida confirmada por leitura do caminho. Execução dos mutantes M4 e M5 [nao verificado].

## 4. Catracas

Executei independentemente os dois medidores reais em memória, com Python sem gravação de bytecode. [nao verificado]

| Medida | Volta anterior informada | Medida atual |
|---|---:|---:|
| J | 30 | 30 |
| P | 83 | 83 |
| E | 55 | 55 |
| Pareadores | 9 | 9 |
| Derivações | 47 | 47 |
| A1 | 6 | 6 |
| A2 | 15 | 15 |
| B1 | 44 | 44 |
| B2 | 165 | 165 |
| Composição | 54 | 54 |

Primeira catraca com diferenças vazias nos dois sentidos. Segunda catraca com os quatro testes de números, identidades, multiplicidades, composição e `CLASSIFICAR` aprovados. `app/ponto/tests/test_contract_no_batida_date.py:391-437`, `app/core/tests/test_medida_turno_do_par.py:480-550,616-620`.

## 5. FILA — sete itens remanescentes de x_12

| Nº | Achado |
|---|---|
| 1 | **B3:** histórico de completude usa marcos fixos de d0. Escalas diferentes na segunda e terça podem divergir da atribuição histórica. Saldo ao BACKLOG. `app/ponto/management/commands/reconciliar_fantasmas.py:69-104`, `app/docs/BACKLOG.md:1925` |
| 2 | **F4:** mapa parcial recuperado pelo juiz pode deixar `erro_dia_da_jornada` em zero. `app/ponto/management/commands/diff_calculador.py:215-280`. Produtor efetivo desse mapa parcial [nao verificado]. |
| 3 | **F4:** dois turnos independentes separados por sete horas podem formar um bloco com todos os minutos atribuídos à primeira PK. `app/ponto/management/commands/e6_piso_autopsia.py:84-106` |
| 4 | **F2:** saída offline às 06h50, recebida às 12h, conserva a hora de recepção em `hora_tentativa`. `app/api/views.py:631-632,751-756`, `app/api/views_core.py:619-620,739-744` |
| 5 | **F5:** cartório ainda obtém piso civil. Uma primeira entrada reclamada pela véspera produz pisos diferentes entre consumidores. `app/ponto/services/cartorio.py:1417-1419`, `app/ponto/management/commands/supra_juiz.py:110-115` |
| 6 | **F7:** texto legado com timestamp válido, sem tipo e PK, perde a resposta anterior mesmo quando contém `entrada_timestamp`. `app/chamados/juizes.py:148-174` |
| 7 | **F7:** tentativas textuais sem PK continuam gerando consultas individuais. `app/chamados/juizes.py:174,233-234`, `app/chamados/tests/test_dia_do_fato_f7.py:178-189` |

## 6. Dinheiro e lei

O delta F21 altera o piso consumido pela classificação, pelo plano da grade e pela eventual emissão de cobrança. `app/ponto/management/commands/emitir_furo_retroativo.py:105-160`, `app/ponto/management/commands/supra_juiz.py:192-208`, `app/ponto/management/commands/reconciliar_grade.py:115-137,249-256`.

Impacto financeiro efetivo, competências exportadas e suíte Django completa [nao verificado]. Identidade criptográfica da cópia [nao verificado], pois a cópia não contém metadados Git. [nao verificado]

L-001/L-002 sustentam a leitura da autoridade, L-025 define o universo apurável, L-085 resolve o dia da jornada e L-110 exige a mordida pela regra. `app/docs/LEIS.md:59-60,76,119,138`.

**perguntas de lei: 0**

## 19/12 02:39 · sessao 63af9398f4eb · - · - · origem=Ronald (tmux)

`anotar_vigencia(regs)` modifica os objetos e retorna a lista recebida. Para consultar entregas sem carregar o TXT, selecionar `pk`, `empresa_id`, `mes`, `ano`, `gerado_em` e `invalidada_em`. `app/folha/models.py:75–104,203–222`.

## 19/12 02:39 · sessao 33b4207c811d · - · - · origem=Ronald (tmux)

- **2416** — Medível pela divergência causal entre os horizontes da leitura de atos futuros, com `DecisaoPergunta.leitura` e `_fatos_das_perguntas`. `app/chamados/models.py:5023`, `app/chamados/services/tarefa_do_dia.py:387`.
- **2596** — Medível parcialmente pela recusa planejada que encaminharia limbo sem exportação ou ancoraria Pauta em competência aberta. `app/chamados/services/disputa_emissao.py:2082`, `app/chamados/services/fecho_runtime.py:118`.
- **2163** — Medível parcialmente pela divergência atual entre aplicação declarada e ausência de testemunha no slot, usando a carga em lote. `app/chamados/services/materializacao.py:968`, `app/chamados/juizes.py:756`, `app/chamados/services/carga_pergunta_viva.py:67`.
- **2135** — Medível como exposição institucional posterior ao TXT vigente. O impacto causal sobre rubricas e a Pauta exige reprodução. `app/chamados/services/regularizacao_ext.py:67`, `app/folha/export.py:668`.
- **2170** — Exige reprodução da porta. A oferta histórica de cada POST está [nao verificado]. `app/ponto/services/veredito_celula.py:349`, `app/colaboradores/services/calendario.py:96`.

Assinaturas, filtros, cargas e limitações foram encaminhados ao agente principal. Nenhum arquivo foi alterado.

## 19/12 02:39 · sessao a7bb03997afe · - · - · origem=Ronald (tmux)

- **2091: mensurável parcialmente.** A trilha estruturada (`app/colaboradores/views.py:191-194`) permite reconstruir a flag e comparar a retenção efetiva pelo juiz `motivos_retencao_celula` (`app/folha/export.py:1356-1391`). Código enviado ao agente principal. Minutos e integridade do TXT [nao verificado].
- **2079:** requer insumos do motor e reprodução da lavratura em sombra (`app/ponto/calculador/alimentacao.py:416-545`, `app/ponto/services/dia_pago.py:394-395`).
- **2410:** requer foto anterior e reprodução da relavratura em sombra (`app/ponto/management/commands/recalcular_fechamento.py:57-72`, `:115-151`).
- **2475:** a invalidação escreve diretamente, sem trilha temporal específica. O carimbo nulo sozinho não comprova que a invalidação ocorreu após entrega (`app/escala/signals.py:138-146`, `app/ponto/services/fechamento.py:2019-2025`, `app/ponto/models.py:461-466`).
- **2512:** requer reprodução da porta, com nova medição em sombra. O medidor chama espelho e PDF com motor (`app/folha/porta_export.py:540-547`, `app/ponto/services/espelho.py:1222-1240`). O carimbo não preserva identidade dos insumos (`app/folha/porta_export.py:784-822`).

## 19/12 02:39 · sessao 6215b3f24c12 · - · - · origem=Ronald (tmux)

- **2155:** mede exposição de turnos intermitentes fechados acima de 24 h pela `CargaDaJanela.turnos`. A faixa até 26 h está autorizada e os pares recusados pelo envelope não recebem carimbo próprio. `app/ponto/turnos.py:390`, `:1440`, `:190`, `:3354`.
- **2358:** mede parcialmente a absorção da saída em folga com DNA sem pausa, pelo carimbo efetivo `_intra_dur` do turno aberto. Impacto financeiro requer sombra. `app/ponto/turnos.py:1217`, `:1363`, `:3354`.
- **2405:** reutiliza a medida ESC-12 e mede AUS-03 pela transformação da folga cadastrada em ausência, chamando `_marcar_ausencias` sobre a lista mensal em memória. CMP-14 requer motor. `app/escala/utils.py:1274`, `app/folha/tests/_inventario_c3_mutantes.py:455`, `app/ponto/motor_calculo_v2.py:3756`.
- **2137, 2139, 2141 e 2536:** requerem resultado do motor para demonstrar o efeito causal. O juiz puro `he_noturna` exige HE por período, pontas efetivas e intervalos que o agregado diário persistido não fornece. `app/ponto/motor_calculo_v2.py:430`, `:1127`, `:1950`, `:3072`, `app/ponto/models.py:322`.

Código sugerido e assinaturas foram encaminhados ao agente principal. Nenhuma execução sobre dados de produção [nao verificado].

## 19/12 02:38 · sessao 63af9398f4eb · - · - · origem=Ronald (tmux)

As seis dívidas investigadas ficam fora da medição causal completa em produção.

| Linha | Onde medir |
|---|---|
| 2700 | Reprodução dos escritores na sombra. A apuração histórica de furo possui exceção autorizada. `app/ponto/services/dia_pago.py:631–719` |
| 1522 | Reprodução das portas autônomas na sombra. A trilha existente cobre atos específicos, sem comprovar toda a classe. `app/chamados/services/materializacao.py:1375–1397`, `app/docs/BACKLOG.md:1522` |
| 2195 | Reprodução das views na sombra. A visibilidade histórica da empresa não consta na trilha de edição. `app/colaboradores/queries.py:78–87`, `app/ponto/portas/celula.py:758–776` |
| 2782 | Trilha inexistente dos descartes offline. `app/static/pwa.js:166–175`, `app/templates/ponto/bater_ponto_v2.html:366–381` |
| 2692 | Reprodução do clique offline, cuja falha precede o enfileiramento. `app/templates/ponto/triagem/apto.html:242–282` |
| 2718 | Reprodução da sincronização. Os valores originalmente capturados e omitidos ficam indisponíveis ao servidor. `app/static/pwa.js:107–158`, `app/api/views.py:661–674` |

Para identificar entregas vigentes em lote, usar `anotar_vigencia(regs)` e `competencia_entregue(empresa_id, mes, ano, registro=True, exportacoes=grupo)`. `app/folha/models.py:203`, `app/folha/export.py:668`.

Atribuição monetária à causa permanece [nao verificado]. O confronto TXT–gravado responde pela divergência, exigindo investigação causal adicional. `app/folha/services/vigia_txt.py:120–152`.

## 19/12 02:38 · sessao 4cbf3d8ae4c5 · - · - · origem=Ronald (tmux)

- 2193 — medida causal de dias cuja célula editada declara trabalho, mas `fatos_do_periodo` devolve feriado e suprime trabalho, com vínculo válido. `app/ponto/precedencia.py:259,358-418`.
- 2254 e 2830 — incidência dos tipos ativos ausentes do mapa, confirmada por `faixa_de` e `fatos_do_periodo`. `app/ponto/precedencia.py:52-79,408`, `app/ponto/models.py:583-615`.
- 2844 — medida parcial das lâmpadas de batidas reais com hora sem instante com fuso. `app/ponto/marcos.py:20-29`, `app/ponto/services/cartorio.py:744-756`.
- 1706 — excluir. A trilha histórica tem lacunas e ambiguidade de identidade. `app/escala/services/vigencia_sem_trilha.py:1-30`.
- 2699 — excluir. O backfill conserva apenas a FK atual, sem testemunha da substituição anterior. `app/ponto/portas/celula.py:1856-1876`.

Minutos e efeito sobre TXT dessas classes dependem de sombra com motor, [nao verificado]. Código de integração e assinaturas encaminhados ao agente principal.

## 19/12 02:35 · sessao a2a3b835d11b · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 19 | proximo: rodar sonda de 6 dividas e completar impacto financeiro na sombra | onde: app/docs/CORTES.md:724

| linha | obra | medida no script? | se nao, por que e onde se mede |
|---:|---|---|---|
| 2693 | APP-MENSAGENS-MSG-0 | Parcial. Divergência entre os juízes das duas portas. | Gravação na sombra. `app/ponto/services/justificativa.py:16` |
| 2711 | BATIDA-DEDUP-RESIDUOS | Não | Reprodução concorrente da porta. Trilha das tentativas [nao verificado]. `app/ponto/registro_batida.py:171-230` |
| 2691 | BO-0611-05-RESTO-DA-CLASSE | Não | Reprodução das portas e do aparelho. `app/api/views_core.py:669`, `app/static/pwa.js:158` |
| 2562 | E1-FILA-V2-3-A-6 | Não | Reprodução de troca de dono e relógio na sombra. `app/chamados/juizes.py:654,921` |
| 2725 | ABSOLVIDA-PELA-FOLGA | Parcial. Remanescente identificável pelo turno atual. | Histórico recomposto e dinheiro na sombra. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:95,169` |
| 2565 | E1-FILA-V2-2-OUTRAS-PORTAS | Não | Reprodução concorrente das travas. `app/chamados/services/disputa_emissao.py:1030` |
| 2780 | PLANTIO-SILENCIO-SEM-DIA | Não | Descarte registrado apenas pelo logger. Incidência histórica [nao verificado]. `app/chamados/services/disputa_emissao.py:453-457` |
| 2606 | REGULARIZAR-TRAVA-PELO-DIA | Parcial. Itens confirmados sujeitos à guarda atual sem pergunta viva no dia. | Materialização e dinheiro na sombra. `app/chamados/services/regularizacao_ext.py:118`, `app/chamados/juizes.py:974` |
| 2200 | P4-SYNC-FERIADO | Não | Reprodução concorrente da sincronização. `app/colaboradores/management/commands/sincronizar_feriado_admin.py:45-73` |
| 2196 | [nome]-BOTAO-EM-FOLGA-DA-ESCALA | Não | DP e reprodução da edição. `app/ponto/portas/celula.py:663` |
| 2239 | FERIADO-NASCER-ACHADOS-V1 | Parcial. Estrato (b), exposição dos vínculos futuros com mudança efetiva do juiz. | Propagação e dinheiro na sombra. `app/colaboradores/services/feriado_do_posto.py:181-225` |
| 2240 | FERIADO-NASCER-ACHADOS-V2 | Não | Reprodução da reabertura e do relógio. Trilha inequívoca da chave no ato [nao verificado]. `app/colaboradores/services/vinculo.py:1163-1190`, `app/escala/services/vigencia_sem_trilha.py:43` |
| 2184 | CDV-D3-SAVE-INTEGRAL | Não | Reprodução concorrente da gravação integral. `app/colaboradores/services/colaborador.py:152-160` |
| 2197 | FERIADO-VINCULO-CHAVE-PELA-TELA | Não | DP e reprodução da porta existente. `app/colaboradores/services/vinculo.py:897-952` |
| 2198 | FERIADO-MARCA-DO-POSTO-NO-POST | Não | DP e reprodução da porta existente. `app/colaboradores/services/feriado_do_posto.py:271-374` |
| 2695 | APP-MENSAGENS-BECO-ACEITE-AGENDA | Não | Reprodução da conversa e do aceite. Intenção de aceitar em mensagem livre [nao verificado]. `app/chamados/services/acoes_chamado.py:84` |
| 1828 | CADASTRO-DE-CCT-SEM-CARTORIO | Não | Sombra, competências 09/10 e 11/12. A associação histórica entre aplicação e régua lavrada [nao verificado]. `app/core/regua_cct.py:297-425`, `app/ponto/services/fechamento.py:167-180` |
| 2708 | DATA-EVENTO-CRU | Parcial. Conversas com trilha de validação e chave civil divergente do juiz. | Consequência no recálculo na sombra. `app/chamados/services/validacao.py:819-821,872` |
| 1553 | O70 | Parcial. Células sem geradora com vínculo reconhecido pelo juiz. | Diferença financeira na sombra. `app/escala/alimentacao.py:240-298`, `app/ponto/services/fechamento.py:236-274` |

São medidas dos estratos de estoque descritos na tabela. Impacto financeiro, erro efetivo no TXT, FP/FN financeiros e execução da sonda em produção permanecem [nao verificado]. `app/docs/CORTES.md:724`.

```python
import io
import logging
from contextlib import redirect_stdout, redirect_stderr
from datetime import timedelta
from copy import copy

UM_DIA = timedelta(days=1)
ANO = 2026


class Escopo:
    def __init__(self, mes, ano):
        # universo_da_competencia(mes, ano, empresa_id=None)
        # app/ponto/services/fechamento.py:505
        from ponto.services.fechamento import universo_da_competencia

        # janela_fechamento(mes, ano, empresa=None)
        # app/ponto/janelas.py:66
        from ponto.janelas import janela_fechamento

        self.colabs = {
            c.pk: c
            for c in universo_da_competencia(mes, ano)
            .select_related("empresa")
            .order_by("pk")
        }
        self.ids = list(self.colabs)
        self.janelas = {
            cid: janela_fechamento(mes, ano, c.empresa)
            for cid, c in self.colabs.items()
        }
        if self.janelas:
            self.ini = min(j[0] for j in self.janelas.values())
            self.fim = max(j[1] for j in self.janelas.values())

    def contem(self, cid, dia):
        if cid not in self.janelas or dia is None:
            return False
        ini, fim = self.janelas[cid]
        return ini <= dia <= fim

    def pares(self):
        for cid, (ini, fim) in self.janelas.items():
            for i in range((fim - ini).days + 1):
                yield cid, ini + timedelta(days=i)


def carga_escala(s):
    # celulas_do_periodo(colaborador_ids, data_ini, data_fim)
    # escalas_do_periodo_por_colab(colaborador_ids, data_ini,
    #                            data_fim, mais=())
    # app/escala/alimentacao.py:54,107
    from escala.alimentacao import (
        celulas_do_periodo,
        escalas_do_periodo_por_colab,
    )

    cels = celulas_do_periodo(s.ids, s.ini, s.fim)
    geradoras = {
        c.escala_geradora_id
        for c in cels.values()
        if c.escala_geradora_id is not None
    }
    escs = escalas_do_periodo_por_colab(
        s.ids, s.ini, s.fim, mais=geradoras
    )
    return cels, escs


def medir_2693(s, agora):
    from chamados.models import ChamadoColaborador
    from chamados.catalogo.modulos import COBRANCAS_DO_TURNO
    from chamados.catalogo.motor import VIVOS

    # dias_do_fato(chamados)
    # app/chamados/juizes.py:179
    from chamados.juizes import dias_do_fato

    # cobranca_da_justificativa(colaborador, dia, *,
    #                         entrada_selecionada=False,
    #                         exigir_celula=False)
    # app/ponto/services/justificativa.py:16
    from ponto.services.justificativa import cobranca_da_justificativa

    chamados = list(
        ChamadoColaborador.objects.filter(
            colaborador_id__in=s.ids,
            modulo_origem__in=COBRANCAS_DO_TURNO,
            status_local__in=VIVOS,
        ).select_related("celula")
    )

    dias = dias_do_fato(chamados)
    candidatos = {
        (ch.colaborador_id, dias[ch.pk])
        for ch in chamados
        if s.contem(ch.colaborador_id, dias[ch.pk])
    }

    atingidos = set()

    # A autoridade da escolha não oferece interface em lote.
    # Somente dias de cobrança identificados pelo juiz em lote.
    for cid, dia in candidatos:
        # Chamada real da API: app/api/views.py:1948
        api, erro_api = cobranca_da_justificativa(cid, dia)

        # Ramo web sem entrada selecionada:
        # app/ponto/views.py:1657-1664
        web, erro_web = cobranca_da_justificativa(
            cid, dia, exigir_celula=True
        )

        resultado_api = (
            api.pk if api else None,
            bool(erro_api),
        )
        resultado_web = (
            web.pk if web else None,
            bool(erro_web),
        )

        if resultado_api != resultado_web:
            atingidos.add((cid, dia))

    return atingidos, "divergencia_cobranca_sem_entrada"


def medir_2725(s, agora):
    from django.db.models import Prefetch
    from chamados.models import PerguntaDisputa, DecisaoPergunta

    # dia_sem_trabalho(cel), pergunta_respondida(p)
    # app/chamados/juizes.py:507,1783
    from chamados.juizes import (
        dia_sem_trabalho,
        pergunta_respondida,
    )

    # _fonte_viva(p, colab, turnos)
    # app/chamados/management/commands/
    # migrar_data_evento_dia_do_turno.py:95
    from chamados.management.commands.migrar_data_evento_dia_do_turno import (
        _fonte_viva,
        _Fora,
    )

    # CargaDaJanela(colaboradores, ini, fim, *, dias_anteriores=0)
    # .turnos(colab, *, ate=None)
    # .dia_das_batidas(colab, *, ate=None)
    # app/ponto/turnos.py:3295,3358,3380
    from ponto.turnos import CargaDaJanela

    # Identidade e via: app/chamados/models.py:3028-3038,3093
    # Carimbo da absolvição: app/chamados/reconciliador.py:753
    perguntas = list(
        PerguntaDisputa.objects.filter(
            colaborador_id__in=s.ids,
            motivo="orfao_14h",
            conversa=False,
            via_resolucao=PerguntaDisputa.VIA_CELULA_ABSOLVEU,
            materializada_em__isnull=False,
            data_evento__range=(s.ini, s.fim + UM_DIA),
        )
        .select_related("disputa", "celula")
        .prefetch_related(
            Prefetch(
                "decisoes",
                queryset=DecisaoPergunta.objects.select_related(
                    "absorcao_ausencia"
                ).order_by("ato_em", "pk"),
            )
        )
    )

    candidatas = []
    sem_prova = 0

    for p in perguntas:
        cid = p.colaborador_id
        ini, fim = s.janelas[cid]

        if not ini <= p.data_evento <= fim + UM_DIA:
            continue

        # DecisaoPergunta.composta(p, *, agora=None)
        # app/chamados/models.py:5149
        if pergunta_respondida(DecisaoPergunta.composta(p)):
            continue

        if (
            p.disputa.colaborador_id != cid
            or p.celula_id is None
            or p.celula.colaborador_id != cid
            or p.celula.data != p.data_evento
        ):
            sem_prova += 1
            continue

        if p.celula.trabalha is False and dia_sem_trabalho(p.celula):
            candidatas.append(p)

    atingidos = set()

    if candidatas:
        ids = {p.colaborador_id for p in candidatas}
        carga = CargaDaJanela(
            [s.colabs[cid] for cid in ids],
            s.ini - 2 * UM_DIA,
            s.fim + UM_DIA,
        )

        turnos = {
            cid: carga.turnos(s.colabs[cid])
            for cid in ids
        }
        mapas = {
            cid: carga.dia_das_batidas(s.colabs[cid])
            for cid in ids
        }

        for p in candidatas:
            cid = p.colaborador_id

            # Reutiliza o identificador de fonte do migrador.
            # O migrador exclui esta classe da escrita na linha 169.
            # Aqui se pergunta apenas pelo turno reconhecível agora.
            try:
                fonte_turno = _fonte_viva(
                    p, s.colabs[cid], turnos[cid]
                )
            except _Fora:
                sem_prova += 1
                continue

            if fonte_turno is None:
                sem_prova += 1
                continue

            fonte, turno = fonte_turno

            if (
                p.batida_origem_id is not None
                and p.batida_origem_id != fonte.pk
            ):
                sem_prova += 1
                continue

            dia_real = mapas[cid].get(fonte.pk)

            if (
                dia_real is None
                or dia_real != turno.data_turno
                or dia_real + UM_DIA != p.data_evento
            ):
                sem_prova += 1
                continue

            # Competência do turno real, inclusive na borda do corte.
            if s.contem(cid, dia_real):
                atingidos.add((cid, dia_real))

    return atingidos, (
        f"turno_aberto_reconhecivel_agora,sem_prova={sem_prova}"
    )


def medir_2606(s, agora):
    from chamados.models import RegularizacaoItemBatida

    # colaborador_em_disputa(colaborador)
    # app/chamados/services/disputa_emissao.py:39
    from chamados.services.disputa_emissao import colaborador_em_disputa

    # pergunta_viva(p, hoje=None, *, carga=None, agora=None)
    # _dia_de_turno_da_pergunta(p)
    # app/chamados/juizes.py:974,351
    from chamados.juizes import (
        pergunta_viva,
        _dia_de_turno_da_pergunta,
    )

    # carga_da_tarefa(colaboradores, ini, fim, agora, *,
    #                 pela_guarda=False)
    # app/chamados/services/tarefa_do_dia.py:1259
    from chamados.services.tarefa_do_dia import carga_da_tarefa

    # carga_da_vida(tarefa, perguntas)
    # app/chamados/services/carga_pergunta_viva.py:67
    from chamados.services.carga_pergunta_viva import carga_da_vida

    # Modelos: app/chamados/models.py:5464,5521
    # Guarda e estoque confirmado:
    # app/chamados/services/regularizacao_ext.py:118,211
    itens = {
        (cid, dia)
        for cid, dia in RegularizacaoItemBatida.objects.filter(
            regularizacao__colaborador_id__in=s.ids,
            regularizacao__status="confirmada",
            regularizacao__materializada_em__isnull=True,
            data__range=(s.ini, s.fim),
        ).values_list("regularizacao__colaborador_id", "data")
        if s.contem(cid, dia)
    }

    # Uma chamada da guarda real por colaborador candidato.
    bloqueados = {
        cid
        for cid in {cid for cid, _ in itens}
        if colaborador_em_disputa(s.colabs[cid]) is not None
    }
    candidatos = {
        par for par in itens if par[0] in bloqueados
    }

    if not candidatos:
        return set(), "guard_atual_itens_confirmados,ambiguos=0"

    tarefa = carga_da_tarefa(
        [s.colabs[cid] for cid in bloqueados],
        s.ini,
        s.fim,
        agora,
    )

    # Carga de todas as perguntas do fato da janela.
    # app/chamados/services/tarefa_do_dia.py:571-584
    perguntas = []
    ambiguos = set()

    for grupo in tarefa._perg.values():
        for p in grupo:
            chave = (
                p.colaborador_id,
                _dia_de_turno_da_pergunta(p),
            )
            if chave not in candidatos:
                continue

            if p.colaborador_id != p.disputa.colaborador_id:
                ambiguos.add(chave)
                continue

            perguntas.append(p)

    vivos = set()

    if perguntas:
        carga = carga_da_vida(tarefa, perguntas)
        for p in perguntas:
            if pergunta_viva(p, carga=carga, agora=agora):
                vivos.add(
                    (
                        p.colaborador_id,
                        _dia_de_turno_da_pergunta(p),
                    )
                )

    atingidos = candidatos - vivos - ambiguos

    return atingidos, (
        f"guard_atual_itens_confirmados,ambiguos={len(ambiguos)}"
    )


def medir_2239(s, agora):
    from django.utils import timezone

    # vinculo_do_dia(colaborador_id, data, escalas, celulas=None)
    # vinculo_cobre_a_data(ec, data)
    # folgas_do_periodo(escala_colaborador_ids, data_ini, data_fim)
    # app/escala/alimentacao.py:240,213,83
    from escala.alimentacao import (
        vinculo_do_dia,
        vinculo_cobre_a_data,
        folgas_do_periodo,
    )

    # segue_a_marca(tipo_escala, cargo)
    # chave_ao_nascer(posto, tipo_escala, cargo, herdada)
    # vinculos_que_seguem_a_marca(*, hoje, posto=None, vinculo_pk=None)
    # app/colaboradores/services/feriado_do_posto.py:181,193,209
    from colaboradores.services.feriado_do_posto import (
        segue_a_marca,
        chave_ao_nascer,
        vinculos_que_seguem_a_marca,
    )

    # carregar(data_ini, data_fim)
    # feriados_de(municipio, data_ini, data_fim=None, carregados=None)
    # lugar_do_vinculo(vinculo)
    # app/core/feriados.py:96,70,124
    from core.feriados import (
        carregar,
        feriados_de,
        lugar_do_vinculo,
    )

    hoje = timezone.localdate(agora)

    alcance = {
        ec.pk for ec in vinculos_que_seguem_a_marca(hoje=hoje)
    }

    cels, escs = carga_escala(s)
    folgas = folgas_do_periodo(
        [ec.pk for grupo in escs.values() for ec in grupo],
        s.ini,
        s.fim,
    )

    feriados = carregar(s.ini, s.fim)
    feriados_por_lugar = {}
    atingidos = set()

    for cid, dia in s.pares():
        ec = vinculo_do_dia(
            cid, dia, escs.get(cid, []), celulas=cels
        )

        if ec is None or not vinculo_cobre_a_data(ec, dia):
            continue

        # Estrato (b): vínculo futuro excluído do alcance atual.
        # app/docs/BACKLOG.md:2239
        if ec.data_inicio <= hoje or ec.pk in alcance:
            continue

        cargo = s.colabs[cid].cargo

        if (
            ec.posto_id is None
            or ec.posto.opera_em_feriado is None
            or not segue_a_marca(ec.tipo_escala, cargo)
        ):
            continue

        chave = chave_ao_nascer(
            ec.posto,
            ec.tipo_escala,
            cargo,
            ec.trabalha_em_feriado,
        )

        if chave == ec.trabalha_em_feriado:
            continue

        lugar = lugar_do_vinculo(ec)
        lugar_id = lugar.pk if lugar else None

        if lugar_id not in feriados_por_lugar:
            feriados_por_lugar[lugar_id] = feriados_de(
                lugar, s.ini, s.fim, carregados=feriados
            )

        fs = feriados_por_lugar[lugar_id]

        # Altera exclusivamente a chave na cópia em memória.
        novo = copy(ec)
        novo.trabalha_em_feriado = chave

        # eh_dia_trabalho_calculado(self, data, folgas=None, *,
        #                          feriados=None)
        # feriado_vira_folga(self, data, escala=None, *, feriados=None)
        # app/escala/models.py:1399,1529
        antes = (
            ec.eh_dia_trabalho_calculado(
                dia, folgas=folgas, feriados=fs
            ),
            ec.feriado_vira_folga(dia, feriados=fs),
        )
        depois = (
            novo.eh_dia_trabalho_calculado(
                dia, folgas=folgas, feriados=fs
            ),
            novo.feriado_vira_folga(dia, feriados=fs),
        )

        if antes != depois:
            atingidos.add((cid, dia))

    return atingidos, "exposicao_futura_muda_juiz_hoje"


def medir_2708(s, agora):
    from chamados.models import PerguntaDisputa
    from core.models import LogAuditoria

    # _dia_de_turno_da_pergunta(p)
    # app/chamados/juizes.py:351
    from chamados.juizes import _dia_de_turno_da_pergunta

    # Usa o dono lido pelo próprio consumidor da data crua.
    # app/chamados/services/validacao.py:819-821
    perguntas = list(
        PerguntaDisputa.objects.filter(
            disputa__colaborador_id__in=s.ids,
            data_evento__range=(s.ini, s.fim),
        )
        .select_related("disputa")
        .only(
            "id",
            "data_evento",
            "conversa",
            "disputa__colaborador_id",
        )
    )

    divergentes = [
        p
        for p in perguntas
        if s.contem(p.disputa.colaborador_id, p.data_evento)
        and _dia_de_turno_da_pergunta(p) != p.data_evento
    ]

    # Trilha do ramo de validação que alcança o recálculo.
    # app/chamados/services/validacao.py:819-821,872-878
    # Campos da auditoria: app/core/models.py:295-307
    validadas = set(
        LogAuditoria.objects.filter(
            acao="val_perg_disp",
            modelo="PerguntaDisputa",
            objeto_id__in=[p.pk for p in divergentes],
        ).values_list("objeto_id", flat=True)
    )

    atingidos = {
        (p.disputa.colaborador_id, p.data_evento)
        for p in divergentes
        if p.pk in validadas
    }

    return atingidos, "trilha_validacao_chave_civil_atual"


def medir_1553(s, agora):
    # vinculo_do_dia(colaborador_id, data, escalas, celulas=None)
    # app/escala/alimentacao.py:240
    from escala.alimentacao import vinculo_do_dia

    cels, escs = carga_escala(s)
    atingidos = set()

    for (cid, dia), cel in cels.items():
        if not s.contem(cid, dia):
            continue

        vinculo = vinculo_do_dia(
            cid, dia, escs.get(cid, []), celulas=cels
        )

        # O próprio juiz distingue a falta do carimbo
        # dos dias para os quais não há vínculo.
        # app/escala/alimentacao.py:280-298
     

[truncado em 20000 de 22825 caracteres]

## 19/12 02:35 · sessao c7a5f34aef08 · APP-MENSAGENS-MSG-0 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, controles, mutantes e suite | onde: app/chamados/reconciliador.py:1102

## Cura entregue

- `app/chamados/reconciliador.py:1102-1134` — o mesmo `transaction.atomic()` abrange a trava do colaborador, a consulta preexistente e `abrir`. O veto retorna dentro do atomic. A costura permanece após seu término (`:1166`).
- `app/chamados/reconciliador.py:993` e `app/ponto/management/commands/processar_alertas_turno.py:412-413` — comentários corrigidos.
- `app/chamados/tests/test_emissao_reemite_c2.py:249-441` — acrescentados R1, R2 e R3, preservadas as asserções anteriores.
- `app/chamados/tests/test_e4b_c4v11_memoria.py:86,115` — acrescentados exclusivamente os dois dublês necessários.

## Ordem das travas

**(a) Censo dos chamadores.**

- Emissão de perguntas: `_trava_da_emissao` adquire primeiro o Colaborador. A própria porta de nascimento da pergunta também respeita essa ordem. `app/chamados/services/disputa_emissao.py:704-720,769,498`, `app/chamados/models.py:3501`.
- Batida: o reconciliador chega ao C2 pelo reate. A retratação anterior adquire o Colaborador antes das demais entidades. `app/ponto/signals.py:245-257`, `app/chamados/reconciliador.py:726-746,1781-1782,1905,2000`.
- Encerramento do filho: o callback roda em `on_commit`. `app/chamados/signals.py:397-403`.
- A aquisição da trava do Colaborador já integrava `abrir`, antes do dedup. A antecipação preserva essa ordem. `app/chamados/models.py:998-1005,3230-3247`.

**(b) Leituras entre a trava e `abrir`.**

C8, a consulta complementar, `motivos_atendidos` e `dia_do_fato(fortes=True)` usam leituras simples. `app/chamados/reconciliador.py:1110-1121`, `app/chamados/juizes.py:90-133,2481-2492,2505-2521`.

Ressalva do caminho preexistente: `_ctx_c2` pode solicitar uma lavra quando faltam lâmpadas na ata. O cartório possui tratamento da ordem Empresa → Colaborador, inclusive adiamento da lavra quando necessário. `app/chamados/reconciliador.py:884-895`, `app/ponto/services/cartorio.py:1055-1091,2421-2445,2495-2499`. Execução concorrente desse caminho específico [nao verificado].

## RED e controles

| Caso | Resultado esperado | Fonte |
|---|---|---|
| R1 — alertador primeiro, mesmo dia | Base falha pela duplicação. Cura devolve `False`, conserva uma cobrança e a pergunta órfã. | `app/chamados/tests/test_emissao_reemite_c2.py:402-428` |
| R2 — alertador primeiro, outro dia | C2 emite e costura sua cobrança. | `app/chamados/tests/test_emissao_reemite_c2.py:430-434` |
| R3 — C2 primeiro | Alertador termina pela regra vigente de dedup por módulo. | `app/chamados/tests/test_emissao_reemite_c2.py:436-441` |

O intercalamento usa duas conexões, prazo, eventos e comprovação do bloqueador por `pg_blocking_pids` e `pg_stat_activity`, conferindo a instrução `FOR NO KEY UPDATE`. O nascimento concorrente executa `ChamadoColaborador.abrir` real. A fixture congela o relógio e neutraliza o rejulgamento incidental do cartório. `app/chamados/tests/test_emissao_reemite_c2.py:261-264,298-384`.

Resultados ORM, RED na base e mutantes [nao verificado].

## Selos de memória

A busca por `reemitir_chamado_do_dia` encontrou o extrator executável em `app/chamados/tests/test_e4b_c4v11_memoria.py:112`. Os demais leitores estruturais encontrados, incluindo `app/chamados/tests/test_o261_veto_na_porta.py:52` e `app/chamados/tests/test_cobparc5_parcial_sem_periodo_so_lista.py:327`, analisam a fonte e dispensam os dublês.

Executei o selo de memória ajustado, com **2 testes OK**. Conferi também a sintaxe dos quatro arquivos alterados. A certificação ORM fica com o Code. [nao verificado]

## Mutantes

### M1 — Remove a trava anterior à consulta

RED esperado em R1 pela existência de duas cobranças (`app/chamados/tests/test_emissao_reemite_c2.py:419-421`).

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1100,7 +1100,6 @@
     if _so_no_alcance_novo and not _viva_em_competencia_aberta(p, colab, dia):
         return False
     with transaction.atomic():
-        PerguntaDisputa.trava_do_colaborador(colab)
         if not _costura_no_vivo:
             from itertools import chain
 
```

### M2 — Adquire a trava depois da consulta

RED esperado em R1 pela decisão tomada antes da confirmação concorrente (`app/chamados/tests/test_emissao_reemite_c2.py:419-421`).

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1100,7 +1100,6 @@
     if _so_no_alcance_novo and not _viva_em_competencia_aberta(p, colab, dia):
         return False
     with transaction.atomic():
-        PerguntaDisputa.trava_do_colaborador(colab)
         if not _costura_no_vivo:
             from itertools import chain
 
@@ -1119,6 +1118,7 @@
                    and dia_do_fato(ch, fortes=True) == _d_hz
                    for ch in chain((_vivo,) if _vivo is not None else (), _outros)):
                 return False
+        PerguntaDisputa.trava_do_colaborador(colab)
         ch_novo, _cr = ChamadoColaborador.abrir(
             colaborador=colab, **_chave_c2,
             defaults={
```

### M3 — Solta a trava antes da consulta e de `abrir`

Neste intercalamento, a consulta pode encontrar a cobrança confirmada. R1 possui uma asserção adicional que exige a trava efetivamente registrada durante a consulta real, prendendo essa soltura prematura. `app/chamados/tests/test_emissao_reemite_c2.py:407-428`.

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1101,37 +1101,37 @@
         return False
     with transaction.atomic():
         PerguntaDisputa.trava_do_colaborador(colab)
-        if not _costura_no_vivo:
-            from itertools import chain
-
-            from chamados.catalogo.modulos import MOTIVOS
-            from chamados.juizes import cobranca_viva_do_dia, dia_do_fato, motivos_atendidos
-
-            _vivo = cobranca_viva_do_dia(colab, MOTIVOS, _d_hz)
-            # C8 elege a mais nova. Outra cobranca pode responder ao motivo, inclusive
-            # a do acervo sem FK e com a chave de dia declarada no catalogo.
-            _outros = ChamadoColaborador.objects.filter(
-                colaborador=colab, modulo_origem__in=MOTIVOS, status_local__in=VIVOS,
-            ).select_related('celula')
-            if _vivo is not None:
-                _outros = _outros.exclude(pk=_vivo.pk)
-            if any(p.motivo in motivos_atendidos(ch.categoria, ch.subcategoria)
-                   and dia_do_fato(ch, fortes=True) == _d_hz
-                   for ch in chain((_vivo,) if _vivo is not None else (), _outros)):
-                return False
-        ch_novo, _cr = ChamadoColaborador.abrir(
-            colaborador=colab, **_chave_c2,
-            defaults={
-                'assunto': 'Batida nao realizada -- %s' % colab.nome,
-                'titulo': 'Batida nao realizada -- %s' % colab.nome,
-                'descricao': ('Re-emissao (c2): pergunta viva com turno aberto no '
-                              'nucleo; chamado do dia nunca emitido.'),
-                'area': 'supervisao', 'categoria': 'Ausencia',
-                'subcategoria': 'Batida nao realizada',
-                'urgencia': 'normal',
-                'contexto_json': _ctx_c2(colab, dia, data_ctx),
-            },
-        )
+    if not _costura_no_vivo:
+        from itertools import chain
+
+        from chamados.catalogo.modulos import MOTIVOS
+        from chamados.juizes import cobranca_viva_do_dia, dia_do_fato, motivos_atendidos
+
+        _vivo = cobranca_viva_do_dia(colab, MOTIVOS, _d_hz)
+        # C8 elege a mais nova. Outra cobranca pode responder ao motivo, inclusive
+        # a do acervo sem FK e com a chave de dia declarada no catalogo.
+        _outros = ChamadoColaborador.objects.filter(
+            colaborador=colab, modulo_origem__in=MOTIVOS, status_local__in=VIVOS,
+        ).select_related('celula')
+        if _vivo is not None:
+            _outros = _outros.exclude(pk=_vivo.pk)
+        if any(p.motivo in motivos_atendidos(ch.categoria, ch.subcategoria)
+               and dia_do_fato(ch, fortes=True) == _d_hz
+               for ch in chain((_vivo,) if _vivo is not None else (), _outros)):
+            return False
+    ch_novo, _cr = ChamadoColaborador.abrir(
+        colaborador=colab, **_chave_c2,
+        defaults={
+            'assunto': 'Batida nao realizada -- %s' % colab.nome,
+            'titulo': 'Batida nao realizada -- %s' % colab.nome,
+            'descricao': ('Re-emissao (c2): pergunta viva com turno aberto no '
+                          'nucleo; chamado do dia nunca emitido.'),
+            'area': 'supervisao', 'categoria': 'Ausencia',
+            'subcategoria': 'Batida nao realizada',
+            'urgencia': 'normal',
+            'contexto_json': _ctx_c2(colab, dia, data_ctx),
+        },
+    )
     # BUG-C2-REUSA-CADAVER (06/09, achado no proprio apply do ITEM 6c). O
     # dedup de `abrir` casa por `data_turno` e NAO filtra estado: no acervo ele
     # devolveu o ch#10184, que existia desde 03/08 e fora RETRATADO em 26/08
```

Os três mutantes foram gerados sobre a fonte final e conferidos sintaticamente em memória. Seus resultados RED dependem da certificação do Code [nao verificado].

## 19/12 02:34 · sessao 70d467338ad5 · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 6 | proximo: rodar a sonda de leitura e encaminhar as demais dividas conforme tabela | onde: app/docs/CORTES.md:724

| linha | obra | medida no script? | se nao, por que e onde se mede (sombra com motor, reproducao de porta, trilha inexistente) |
|---:|---|---|---|
| 2841 | RELOGIO-NA-BORDA-OPUS-C5E | Não | Reprodução de porta com virada do relógio e falha técnica. `app/colaboradores/services/vinculo.py:702-781` |
| 2832 | LASTRO-FILA-PREVERIF-C11 | Parcial | Faixa sem declaração pelo juiz real. Exceções engolidas exigem reprodução. `app/ponto/precedencia.py:76,259`, `app/escala/services/semana_do_posto.py:168-179` |
| 2236 | FERIADO-PREVISTO-EM-SEM-RECORTE | Não | Reprodução da porta. A auditoria da marca não guarda o carimbo anterior. `app/colaboradores/services/vinculo.py:924-934` |
| 2840 | RELOGIO-NA-BORDA | Não | Reprodução de porta com relógio controlado. `app/escala/signals.py:67,119` |
| 1369 | PAR-NAO-ADJACENTE | Parcial | Divergência dos papéis frente ao par do juiz. Dinheiro na sombra. `app/escala/utils.py:450-485` |
| 2311 | ABONO-LE-O-CATALOGO | Sim, abono atual | Minutos positivos diante do efeito vigente SUPRIME. Erro histórico do TXT [nao verificado]. `app/ponto/services/dia_pago.py:399-438` |
| 1402 | BUG-8792 | Sim, divergência atual | Confronto entre datas do export e falta lavrada. `app/folha/export.py:169`, `app/ponto/services/dia_pago.py:879` |
| 1593 | SITUACAO-E-LAMPADA | Não | Reprodução de leitor residual. O filtro cru identificado pertence à trava de aprovação sem âncora. `app/folha/export.py:930`, `app/relatorios/services.py:124-130` |
| 1787 | O304 | Não | Sombra com motor. Depende dos períodos efetivamente alimentados à pontualidade. `app/ponto/calculador/alimentacao.py:241-318` |
| 2744 | REVERTER-IDA-TRILHA-FRACA | Não | Reprodução de porta e ausência de hash por ato. `app/ponto/management/commands/aplicar_col900.py:207-254` |
| 2845 | TIPO-DNA-9-CHAVES | Não | Reprodução de leitor tipado. Alteração causal do julgamento temporal [nao verificado]. `app/ponto/marcos.py:117-139` |
| 1550 | O68 | Não | Sombra com instrumento existente do plano B. `app/ponto/management/commands/plano_b_no_dinheiro.py:62-115` |
| 2328 | PAUSA-INTERNA-NO-PARTIDO | Não | Sombra com seleção real do motor. `app/core/regua_cct.py:428-482` |
| 2330 | PAR-RELAMPAGO-ACHADOS-OPUS-2611 | Não | Identidade histórica conjunta das duas batidas [nao verificado]. Reprodução em sombra. `app/ponto/services/par_relampago_na_lista.py:258-279` |
| 2350 | E1C-LIMITE-COMERCIAL | Não | Sombra com motor Comercial. `app/ponto/motor_calculo_v2.py:3676-3699` |
| 2702 | FERIADO-L097-FILA-OPUS-FINAL | Parcial | Recusas revogadas expostas ao predicado adicional. Dinheiro e falha do retrato na sombra. `app/ponto/models.py:1315-1319`, `app/ponto/motor_calculo_v2.py:1585-1590` |
| 2235 | REGENERA-TOMA-CELULA-DE-OUTRO-VINCULO | Parcial | Exposição atual à troca indevida de geradora. Dano consumado exige reprodução de porta. `app/escala/alimentacao.py:240-298`, `app/ponto/portas/celula.py:336-357` |
| 2788 | O10-B-FILA | Não | Reprodução de concorrência, reversão e carta multidiária. `app/ponto/portas/celula.py:710-728,1393-1397` |
| 2837 | O10-C | Não | Lista do admin. Identificação estruturada do par legado [nao verificado]. `app/docs/PROMPTS.md:1907`, `app/ponto/tests/test_o10b_editar_dia_troca.py:351-355` |

**Limite da medida:** os confrontos disponíveis calculam FP e FN durante a execução. Para as exposições parciais sem veredito independente, esses contadores permanecem `nao_medido`. O hash do TXT mede divergência frente ao gravado atual (app/folha/export.py:743-788). A atribuição histórica à dívida, os resultados e a duração em produção estão [nao verificado].

```python
from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from decimal import Decimal
from functools import lru_cache
from types import SimpleNamespace
import logging

from django.db import transaction
from django.utils import timezone


NAO_MEDIDO = "nao_medido"

# Competências históricas citadas na peneira e anterior correspondente.
COMPS_BASE = (10, 11, 12)
COMPS_PASSIVO = (9, 10, 11, 12)
COMPS_HISTORICO = (8, 9, 10, 11, 12)


class SaidaNula:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


# Evita emitir mensagens internas que contenham dados pessoais.
NULO = SaidaNula()
logging.disable(logging.CRITICAL)


def decimal(valor):
    return Decimal(str(valor))


def contextos_da_competencia(mes, ano):
    from colaboradores.models import Empresa, Colaborador
    from folha.models import ExportacaoDominio, anotar_vigencia
    from folha.export import competencia_entregue, partes_da_linha
    from ponto.services.fechamento import universo_da_competencia
    from ponto.janelas import janela_fechamento

    # app/folha/models.py:203 — anotar_vigencia(regs)
    exportacoes = anotar_vigencia(list(
        ExportacaoDominio.objects.filter(mes=mes, ano=ano)
    ))

    por_empresa = defaultdict(list)
    for registro in exportacoes:
        por_empresa[registro.empresa_id].append(registro)

    contextos = []

    for emp in Empresa.objects.all().order_by("pk"):
        # app/ponto/janelas.py:66 — janela_fechamento(mes, ano, empresa=None)
        ini, fim = janela_fechamento(mes, ano, emp)

        # app/ponto/services/fechamento.py:505
        # universo_da_competencia(mes, ano, empresa_id=None)
        colabs = {
            c.pk: c
            for c in universo_da_competencia(
                mes, ano, empresa_id=emp.pk
            ).select_related("empresa").order_by("pk")
        }

        registros = por_empresa[emp.pk]

        # app/folha/export.py:668
        # competencia_entregue(empresa_id, mes, ano,
        #                      registro=False, *, exportacoes=None)
        vigente = competencia_entregue(
            emp.pk, mes, ano,
            registro=True, exportacoes=registros
        )

        cobertura = Counter()

        if vigente is not None:
            matriculas = set()

            # app/folha/export.py:224 — partes_da_linha(linha)
            for linha in (vigente.conteudo or "").splitlines():
                parte = partes_da_linha(linha)

                if parte is None:
                    cobertura["linhas_txt_invalidas"] += 1
                elif parte["reg"] == "10":
                    matriculas.add(parte["matricula"])

            if not vigente.conteudo and vigente.total_linhas:
                cobertura["txt_sem_conteudo"] += 1

            # Mesma representação de matrícula da montagem do TXT.
            # app/folha/export.py:841,1120-1125
            mapa = defaultdict(set)

            for cid, codigo in Colaborador.objects.filter(
                empresa_id=emp.pk
            ).values_list("pk", "codigo_dominio"):
                codigo = (codigo or "").strip()
                if codigo:
                    mapa[codigo.zfill(10)].add(cid)

            participantes = set()

            for matricula in matriculas:
                encontrados = mapa[matricula]

                if len(encontrados) == 1:
                    participantes.update(encontrados)
                elif encontrados:
                    cobertura["txt_ambiguos"] += 1
                else:
                    cobertura["txt_nao_mapeados"] += 1

            for c in Colaborador.objects.filter(
                pk__in=participantes - set(colabs)
            ).select_related("empresa"):
                colabs[c.pk] = c

            cobertura["participantes_txt"] = len(participantes)

        contextos.append(SimpleNamespace(
            emp=emp,
            mes=mes,
            ano=ano,
            ini=ini,
            fim=fim,
            colabs=list(colabs.values()),
            ids=set(colabs),
            vigente=vigente,
            tem_historico_txt=bool(registros),
            cobertura=cobertura,
            carga=None,
            estado_txt=None,
        ))

    return contextos


def carga_da_janela(ctx):
    from ponto.turnos import CargaDaJanela

    # app/ponto/turnos.py:3304
    # CargaDaJanela(colaboradores, ini, fim, *, dias_anteriores=0)
    if ctx.carga is None:
        ctx.carga = CargaDaJanela(ctx.colabs, ctx.ini, ctx.fim)

    return ctx.carga


def conferir_txt(ctx):
    from folha.export import montar_linhas_export, txt_vigente_x_gravado

    if ctx.vigente is None:
        return "sem_txt_vigente"

    if ctx.estado_txt is None:
        try:
            with transaction.atomic():
                # app/folha/export.py:802
                # montar_linhas_export(empresa, mes, ano,
                #                      itens=None, fechamentos=None)
                linhas, _ = montar_linhas_export(
                    ctx.emp, ctx.mes, ctx.ano
                )

                # app/folha/export.py:743
                # txt_vigente_x_gravado(empresa, mes, ano, linhas=None)
                resposta = txt_vigente_x_gravado(
                    ctx.emp, ctx.mes, ctx.ano, linhas=linhas
                )

                ctx.estado_txt = (
                    "hash_divergente" if resposta["divergente"]
                    else "hash_igual"
                )

        except Exception:
            ctx.estado_txt = "txt_consulta_erro"

    return ctx.estado_txt


def medir_2832(ctx):
    from ponto.models import TipoAusencia
    from ponto.precedencia import (
        _FAIXA_DE_TIPO, faixa_de, fatos_do_periodo,
    )

    # Causa declarada em app/docs/BACKLOG.md:2254,2832.
    # app/ponto/precedencia.py:52,76 — mapa e faixa_de(tipo)
    sem_faixa = set(
        TipoAusencia.objects.filter(ativo=True)
        .values_list("codigo", flat=True)
    ) - set(_FAIXA_DE_TIPO)

    afetados = set()
    obs = Counter(tipos_sem_faixa=len(sem_faixa))

    if not sem_faixa:
        return afetados, None, obs

    carga = carga_da_janela(ctx)

    for c in ctx.colabs:
        # app/ponto/precedencia.py:259
        # fatos_do_periodo(colab, data_ini, data_fim, *,
        #   feriados=None, vinculos=None, folgas_foto=None,
        #   celulas_geradoras=None)
        fatos = fatos_do_periodo(
            c, ctx.ini, ctx.fim,
            vinculos=carga.vinculos_de(c.pk),
            celulas_geradoras=carga.celulas_de(
                c.pk, ctx.ini, ctx.fim
            ),
        )

        # Estrutura da resposta: app/ponto/precedencia.py:397-413.
        for dia, fato in fatos.items():
            tipo = fato["tipo_do_dia"]

            if tipo not in sem_faixa:
                continue

            if fato["faixa"] == faixa_de(tipo):
                afetados.add((c.pk, dia))
            else:
                obs["divergencia_faixa"] += 1

    return afetados, None, obs


def medir_1369(ctx):
    from escala.utils import _papeis_do_turno
    from ponto.turnos import intervalos_do_turno, pausas_abaixo_do_piso

    carga = carga_da_janela(ctx)
    afetados = set()
    obs = Counter(fp=0, fn=0)

    for cid in ctx.ids:
        # app/ponto/turnos.py:3358 — CargaDaJanela.turnos(cid)
        for turno in carga.turnos(cid):
            if not ctx.ini <= turno.data_turno <= ctx.fim:
                continue

            locais = sorted(
                (timezone.localtime(b.timestamp), b.tipo)
                for b in turno.batidas
            )
            pos = {instante: i for i, (instante, _) in enumerate(locais)}

            # Juízes dos pares: app/ponto/turnos.py:485,532.
            pares = set(intervalos_do_turno(turno))
            pares.update(pausas_abaixo_do_piso(turno))

            internos = {
                (s, e) for s, e in pares
                if s in pos and e in pos
                and 0 < pos[s] < pos[e] < len(locais) - 1
            }

            if not internos:
                continue

            # O corte preserva o tratamento de pares conflitantes.
            # app/docs/PROMPTS.md:2003
            conflitantes = {
                (s, e) for s, e in internos
                if any(
                    s < outro_s < e < outro_e
                    or outro_s < s < outro_e < e
                    for outro_s, outro_e in internos
                )
            }
            obs["pares_conflitantes"] += len(conflitantes)
            internos -= conflitantes

            # app/escala/utils.py:450 — _papeis_do_turno
            # Chama o consumidor real dos pares.
            papeis = _papeis_do_turno(
                turno, locais, [False] * len(locais)
            )

            if papeis is None:
                obs["turnos_sem_papeis"] += 1
                continue

            publicados = defaultdict(dict) [nao verificado]

            for indice, papel in papeis:
                if isinstance(papel, tuple) and papel[0] == "par":
                    publicados[papel[1]][papel[2]] = locais[indice][0] [nao verificado]

            pares_publicados = {
                (p["S"], p["E"]) for p in publicados.values() [nao verificado]
                if "S" in p and "E" in p
            }

            # Atributo causal independente: distância entre as pontas.
            filtro = {
                (s, e) for s, e in internos
                if pos[e] - pos[s] > 1
            }

            omitidos = internos - pares_publicados

            obs["fp"] += len(filtro - omitidos)
            obs["fn"] += len(omitidos - filtro)
            obs["pares_omitidos"] += len(filtro & omitidos)

            if filtro & omitidos:
                afetados.add((cid, turno.data_turno))

    return afetados, None, obs


def medir_2311(ctx):
    from escala.services.leitor_celula import grade_da_celula
    from ponto.services.dia_pago import por_dia_da_grade
    from ponto.catalogo.ausencias import SUPRIME, efeito_vigente

    carga = carga_da_janela(ctx)
    afetados = set()
    minutos = Decimal(0)
    obs = Counter(fp=0, fn=0)

    # app/ponto/catalogo/ausencias.py:293 — efeito_vigente(tipo)
    efeito = lru_cache(maxsize=None)(efeito_vigente)

    for c in ctx.colabs:
        # app/ponto/turnos.py:3331,3339,3400 — cargas por colaborador.
        celulas = {
            dia: cel
            for (_, dia), cel in carga.celulas_de(
                c.pk, ctx.ini, ctx.fim
            ).items()
        }

        cobertura = carga.cobertura(c, "folha")

        suprimidos = {
            dia for dia, ausencia in cobertura.items()
            if efeito(ausencia.tipo) == SUPRIME
        }

        # app/escala/services/leitor_celula.py:487
        # grade_da_celula(colab, ini, fim, *,
        #                 celulas=None, escalas=None)
        grade = grade_da_celula(
            c, ctx.ini, ctx.fim,
            celulas=celulas,
            escalas=carga.vinculos_de(c.pk),
        )

        # app/ponto/services/dia_pago.py:399
        # por_dia_da_grade(grade) -> abono, previsto, realizado
        abono, _, _ = por_dia_da_grade(grade)

        candidatos = {
            dia["data"] for dia in grade["dias"]
            if dia["tipo_dia"] == "ausencia"
            and dia["data"] in suprimidos
        }

        positivos = {
            dia for dia, valor in abono.items()
            if dia in suprimidos and valor > 0
        }

        obs["fp"] += len(candidatos - positivos)
        obs["fn"] += len(positivos - candidatos)

        for dia in positivos:
            afetados.add((c.pk, dia))
            minutos += decimal(abono[dia])

            # Detecta possível alteração posterior à ata.
            # app/ponto/models.py:829, app/escala/models.py:1903
            cel = celulas.get(dia)

            if cel is None or cel.julgada_em is None:
                obs["sem_data_ata"] += 1
            elif cobertura[dia].atualizado_em > cel.julgada_em:
                obs["cobertura_posterior_ata"] += 1

    return afetados, minutos, obs


def medir_1402(ctx):
    from folha.export import (
        datas_falta_janela, minutos_de_falta_por_dia,
    )
    from ponto.services.dia_pago import linhas_do_periodo

    afetados = set()
    minutos = Decimal(0)
    obs = Counter(fp=0, fn=0)

    for c in ctx.colabs:
        # app/folha/export.py:169
        # datas_falta_janela(colaborador, ini, fim)
        vivo = set(datas_falta_janela(c, ctx.ini, ctx.fim))

        # app/ponto/services/dia_pago.py:879
        # linhas_do_periodo(colab, ini, fim, *, versao='motor')
        # Leitura da versão persistida de DiaPago.
        lavra = linhas_do_periodo(c, ctx.ini, ctx.fim)

        # A falta decidida possui o marcador inclusive quando vale zero.
        # app/ponto/services/dia_pago.py:305-308,373-379
        faltas_lavradas = {
            dia for dia, linha in lavra.items()
            if "falta_min" in (linha.detalhe or {})
        }

        # app/folha/export.py:125
        # minutos_de_falta_por_dia(colaborador, ini, fim)
        rateio = minutos_de_falta_por_dia(c, ctx.ini, ctx.fim)

        comparaveis = set(lavra)
        obs["dias_com_lavra"] += len(comparaveis)
        obs["faltas_sem_lavra"] += len(vivo - comparaveis)

        if not lavra:
            obs["colabs_sem_lavra"] += 1

        filtro = (set(rateio) ^ faltas_lavradas) & comparaveis
        divergencia = (vivo ^ faltas_lavradas) & comparaveis

        obs["fp"] += len(filtro - divergencia)
        obs["fn"] += len(divergencia - filtro)

        for dia in divergencia:
            afetados.add((c.pk, dia))

            if dia in vivo and dia not in rateio:
                obs["minutos_indeterminados"] += 1
                continue

            gravado = (lavra[dia].detalhe or {}).get("falta_min", 0)
            minutos += abs(
                decimal(rateio.get(dia, 0)) - decimal(gravado)
            )

            # Furo apurado tem campo próprio.
            # app/ponto/models.py:362-377
            if lavra[dia].furo_apurado:
                obs["com_furo_apurado"] += 1

    if obs["faltas_sem_lavra"] or obs["minutos_indeterminados"]:
        minutos = None

    return afetados, minutos, obs


def medir_2702(ctx):
    from ponto.models import DecisaoHE

    qs = DecisaoHE.objects.filter(
        colaborador_id__in=ctx.ids,
        data__range=(ctx.ini, ctx.fim),
    )

    # app/ponto/models.py:1315 — DecisaoHEQuerySet.vigentes()
    vigentes = set(qs.vigentes().values_list("pk", flat=True))

    # Atributos da causa do predicado adicional registrado em
    # app/ponto/motor_calculo_v2.py:1585-1590.
    recusas = list(qs.filter(
        origem=DecisaoHE.ORIGEM_SISTEMA,
        estado=DecisaoHE.NAO,
    ).values_list("pk", "colaborador_id", "data", "revogada_em"))

    filtro = {
        (cid, dia) for pk, cid, dia, revogada in recusas
        if revogada is not None
    }

    fora_do_juiz = {
        (cid, dia) for pk, cid, dia, revogada in recusas
        if pk not in vigentes
    }

    obs = Counter(
        fp=len(filtro - fora_do_juiz),
        fn=len(fora_do_juiz - filtro),
    )

    return filtro & fora_do_juiz, None, obs


def medir_2235(ctx):
    from escala.alimentacao import (
        celulas_do_periodo, escalas_do_periodo_por_colab,
        vinculo_do_dia, vinculo_cobre_a_data,
    )
    from folha.export import competencia_fechada_para_celula

    # app/escala/alimentacao.py:54,107 — cargas em lote.
    celulas = celulas_do_periodo(
        list(ctx.ids), ctx.ini, ctx.fim
    )

    vinculos = escalas_do_periodo_por_colab(
        list(ctx.ids), ctx.ini, ctx.fim,
        mais={
            cel.escala_geradora_id for cel in celulas.values()
            if cel.escala_geradora_id is not None
        },
    )

    candidatos = set()

    for (cid, dia), cel in celulas.items():
        if cel.origem != "gerada":
            continue

        ecs = vinculos.get(cid, [])

        # app/escala/alimentacao.py:240
        # vinculo_do_dia(cid, dia, escalas, celulas)
        dona = vinculo_do_dia(cid, dia, ecs, celulas)

        if dona is None or dona.pk != cel.escala_geradora_id:
            continue

        # app/escala/alimentacao.py:213 — vinculo_cobre_a_data(ec, dia)
        if not vinculo_cobre_a

[truncado em 20000 de 24760 caracteres]

_4747 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
