# CODEX-ESTADO

> Ultima resposta processada: **03/12/2026 15:43** · publicado em **03/12/2026 15:45** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 03/12 15:43 · sessao 25fd652e3cb4 · TURNO-ABERTO-CLASSE · leitura · origem=Code

RESUMO: 0/5 canonicos | fora: 5 | exportada: [nao verificado] | proximo: DINHEIRO

Os cinco entram em `fora` pela regra do `q.md` para casos sem prova. Para os rótulos 493, 259, 298, 843 e 137, o escritor, o autor e a trilha causal estão [nao verificado].

**Diagnóstico do `rc 4`**

- **A falha mais provável está na consulta de auditoria.** Em `sonda.py`, `trilhas()` usa `valor_depois__regularizacao_pk__in=regs.order_by().values("pk")`. O lado esquerdo é uma chave extraída como `jsonb` e o direito é uma subconsulta de PKs `bigint`. Ao avaliar `logs`, o PostgreSQL pode rejeitar a comparação com `operator does not exist: jsonb = bigint`. A correção extrai a chave como texto com `KT` e converte a PK da subconsulta para texto. O erro efetivo em PROD está [nao verificado]. [app/core/models.py:301](/home/ronald/codex_ws/fad1a0e27ab5fde12602a96bb818abe363e25b67/app/core/models.py:301) · [app/chamados/migrations/0021_regularizacaoexterna_regularizacaoitembatida_and_more.py:21](/home/ronald/codex_ws/fad1a0e27ab5fde12602a96bb818abe363e25b67/app/chamados/migrations/0021_regularizacaoexterna_regularizacaoitembatida_and_more.py:21)
- **O `4` vem do chamador.** `bin/codex_pergunta.sh` devolve `4` para qualquer retorno não zero do envelope nessa etapa. O envelope devolve o status do `docker run` após o filtro de saída, e o chamador remove o temporário no `EXIT`. `FIM-DA-SONDA` é um requisito da entrega. O caminho da mensagem reportada decide pelo status do processo. [bin/codex_pergunta.sh:793](/home/ronald/codex_ws/fad1a0e27ab5fde12602a96bb818abe363e25b67/bin/codex_pergunta.sh:793) · [bin/codex_pergunta.sh:741](/home/ronald/codex_ws/fad1a0e27ab5fde12602a96bb818abe363e25b67/bin/codex_pergunta.sh:741) · [bin/sonda_leitura.sh:235–251](/home/ronald/codex_ws/fad1a0e27ab5fde12602a96bb818abe363e25b67/bin/sonda_leitura.sh:235)
- **Settings, schema e permissões.** O caminho padrão fornece `config.settings.saas`, banco `saas_hasner`, host `saas_db`, schema `juliani` e papel `leitor`. O `tenant_command` já seleciona o tenant. A sonda corrigida confere banco, schema e papel pela própria conexão e faz as consultas em uma transação `READ ONLY`. Falha real de bootstrap, import, conexão, migration ou permissão está [nao verificado]. [bin/sonda_leitura.sh:38–46](/home/ronald/codex_ws/fad1a0e27ab5fde12602a96bb818abe363e25b67/bin/sonda_leitura.sh:38) · [bin/sonda_leitura.sh:93–97](/home/ronald/codex_ws/fad1a0e27ab5fde12602a96bb818abe363e25b67/bin/sonda_leitura.sh:93) · [bin/sonda_leitura.sh:128–142](/home/ronald/codex_ws/fad1a0e27ab5fde12602a96bb818abe363e25b67/bin/sonda_leitura.sh:128) · [bin/sonda_leitura.sh:235–240](/home/ronald/codex_ws/fad1a0e27ab5fde12602a96bb818abe363e25b67/bin/sonda_leitura.sh:235) · [app/config/settings/saas.py:83–95](/home/ronald/codex_ws/fad1a0e27ab5fde12602a96bb818abe363e25b67/app/config/settings/saas.py:83)

A sonda confere o ID pelo carimbo exato, consulta a exportação vigente das empresas 2 e 3 e imprime os IDs e horários das trilhas. Nas duas vias de escrita canônica, o recálculo preenche `derivado_em`. Um carimbo exato com `derivado_em` nulo é incompatível com essas vias na cópia, e o escritor específico segue [nao verificado]. Um ajuste de `DiaPago` identifica a origem da lavra. A autoria do carimbo mensal exige um vínculo com aquele toque, que as trilhas consultadas podem deixar [nao verificado]. A grade mostra horários previstos, e o registro de execução do cron fica no placar do host. Validei a sintaxe em memória e o formato da saída com dados simulados. Execução em PROD [nao verificado]. [app/ponto/models.py:456–490](/home/ronald/codex_ws/fad1a0e27ab5fde12602a96bb818abe363e25b67/app/ponto/models.py:456) · [app/ponto/services/fechamento.py:1238–1298](/home/ronald/codex_ws/fad1a0e27ab5fde12602a96bb818abe363e25b67/app/ponto/services/fechamento.py:1238) · [app/ponto/services/fechamento.py:1752–1758](/home/ronald/codex_ws/fad1a0e27ab5fde12602a96bb818abe363e25b67/app/ponto/services/fechamento.py:1752) · [app/ponto/services/dia_pago.py:367–395](/home/ronald/codex_ws/fad1a0e27ab5fde12602a96bb818abe363e25b67/app/ponto/services/dia_pago.py:367) · [app/folha/export.py:661–699](/home/ronald/codex_ws/fad1a0e27ab5fde12602a96bb818abe363e25b67/app/folha/export.py:661) · [bin/cron_run.sh:5–13](/home/ronald/codex_ws/fad1a0e27ab5fde12602a96bb818abe363e25b67/bin/cron_run.sh:5)

```python SONDA
import json
from datetime import datetime, timedelta

from django.db import connection, transaction
from django.db.models import Case, CharField, F, Func, Q, TextField, Value, When
from django.db.models.fields.json import KT
from django.db.models.functions import Cast

from chamados.models import (
    ChamadoColaborador, DecisaoPergunta, DisputaSupervisao, FollowupChamado,
    PerguntaDisputa, RegularizacaoExterna, RegularizacaoItemBatida,
)
from colaboradores.models import Colaborador, HistoricoVinculo
from config import crons
from core.models import LogAuditoria
from escala.models import CelulaDia, EscalaColaborador, EventoCelula
from folha.export import competencia_entregue
from folha.models import ExportacaoDominio, anotar_vigencia
from ponto.models import (
    Ausencia, Batida, DecisaoHE, DiaPago, FechamentoMensal, Justificativa, PeriodoFechado,
)
from ponto.services.fechamento import competencia_trancada

NV = "[nao verificado]"
MES, ANO = 10, 2026
RECIBO = datetime.fromisoformat("2026-12-03T08:11:00-03:00")
TOQUES = (
    (2, 493, "10:14:18.717026"),
    (2, 259, "10:15:30.431219"),
    (2, 298, "10:15:59.529346"),
    (2, 843, "10:16:18.269894"),
    (3, 137, "09:36:54.872198"),
)
LIMITE = 6
MENSAL = "app/ponto/models.py:456-490"
SERVICO = "app/ponto/services/fechamento.py"
CANONICO = SERVICO + ":recalcular_fechamento_mes"
CRON = "app/config/crons.py:1905-1935"
AUDITORIA = "app/core/models.py:295-307"
COMP = f"{MES:02d}/{ANO}"
ATORES = {"sistema:" + crons.nome_do_cron(e) for e in crons.todas_as_entradas()}
ATORES.add("sistema:recalcular_fechamento")
ACOES = {
    "reabrir_fech_colab": "app/ponto/views.py:1482-1486",
    "reavaliar_vazios": "app/ponto/views.py:1452-1459",
    "regen_em_exportada": "app/ponto/portas/regen_exportada.py:174-217",
    "recalculo_barrado_guarda": SERVICO + ":1410-1426",
    "aprovacao_por_geracao": "app/folha/views.py:254-264",
    "export_txt": "app/folha/views.py:294-308",
    "apurar_furo_da_exportada": "app/ponto/services/dia_pago.py:678-713",
    "corrigir_batida": "app/chamados/services/regularizacao_ext.py:150-165",
    "remover_batida": "app/chamados/services/regularizacao_ext.py:132-141",
}
ACOES.update({acao: AUDITORIA for acao in ("criar", "editar", "aprovar")})


def serializar(valor):
    if isinstance(valor, datetime):
        return valor.astimezone(RECIBO.tzinfo).isoformat()
    return valor.isoformat()


def emitir(tag, dados):
    print(tag, json.dumps(dados, default=serializar, separators=(",", ":")), flush=True)


def amostra(qs):
    linhas = list(qs[:LIMITE + 1])
    return {"linhas": linhas[:LIMITE], "mais": len(linhas) > LIMITE}


def ocupa(expr, valor):
    return any(parte == "*" or
               (parte.startswith("*/") and valor % int(parte[2:]) == 0) or
               (parte.isdigit() and int(parte) == valor)
               for parte in expr.split(","))


def horarios(emp, de, ate):
    inicio = de.replace(second=0, microsecond=0)
    saida = []
    for entrada in crons.CRONS:
        expr = dict.get(entrada, "sched")  # app/config/crons.py:57-99,350,594
        if not isinstance(expr, str):
            continue
        empresas = crons.EMPRESAS if entrada.get("por_empresa") else (None,)
        for indice, escopo in enumerate(empresas):
            if escopo not in (None, emp):
                continue
            campos = crons._minuto_mais(expr, indice * entrada.get("passo", 0)).split()
            minuto = inicio
            while minuto <= ate:
                valores = (minuto.minute, minuto.hour, minuto.day, minuto.month,
                           minuto.isoweekday() % 7)
                if de <= minuto and all(ocupa(c, v) for c, v in zip(campos, valores)):
                    saida.append((crons.nome_do_cron(entrada), escopo, minuto))
                minuto += timedelta(minutes=1)
    return {"previstos": saida, "execucao": NV, "fonte": CRON}


def competencia(emp):
    exports = list(ExportacaoDominio.objects.filter(empresa_id=emp, mes=MES, ano=ANO)
                   .only("pk", "empresa_id", "mes", "ano", "gerado_em", "gerado_por_id",
                         "invalidada_em", "substituida_por_id").order_by("-gerado_em", "-pk"))
    vigente = competencia_entregue(emp, MES, ANO, registro=True,
                                    exportacoes=anotar_vigencia(exports))
    periodos = PeriodoFechado.objects.filter(empresa_id=emp, mes=MES, ano=ANO)
    return {
        "empresa_id": emp,
        "trancada": competencia_trancada(emp, MES, ANO),
        "periodos": list(periodos.values(
            "pk", "fechado_em", "fechado_por_id", "reaberto_em", "reaberto_por_id")),
        "exportada": vigente is not None,
        "exportacao_vigente_id": vigente.pk if vigente else None,
        "exportacoes": amostra(ExportacaoDominio.objects.filter(
            empresa_id=emp, mes=MES, ano=ANO).order_by("-gerado_em", "-pk").values(
                "pk", "gerado_em", "gerado_por_id", "invalidada_em", "substituida_por_id")),
        "fonte": SERVICO + ":1591-1607; app/folha/export.py:661-699",
    }


def por_objeto(qs, modelo=None):
    return Q(modelo=modelo or qs.model._meta.object_name,
             objeto_id__in=qs.order_by().values("pk"))


def auditoria(pk, cid, empresas, de, ate, fontes, regs, batidas, chamados):
    reg_pks = regs.order_by().annotate(pk_texto=Cast("pk", TextField())).values("pk_texto")
    alvos = Q(modelo="FechamentoMensal", objeto_id=pk) & ~Q(acao="regen_em_exportada")
    alvos |= Q(modelo="FechamentoMensal", objeto_id=cid, acao="regen_em_exportada",
               descricao__startswith=f"REGEN-EM-EXPORTADA competencia {COMP},")
    alvos |= Q(modelo="FechamentoMensal", acao="recalculo_barrado_guarda",
               descricao__startswith=f"{COMP} ", valor_depois__colaboradores__contains=[cid])
    for emp in empresas:
        alvos |= Q(modelo="FechamentoMensal", objeto_id=0, acao="reavaliar_vazios",
                   descricao__startswith=f"Reavaliacao {COMP} empresa {emp}:")
        alvos |= Q(modelo="FechamentoMensal", objeto_id=0, acao="aprovacao_por_geracao",
                   descricao__startswith=f"Competencia {COMP} empresa {emp}:")
    alvos |= Q(modelo="ExportacaoDominio", objeto_id=0, acao="export_txt",
               valor_depois__empresa__in=empresas, valor_depois__mes=MES,
               valor_depois__ano=ANO)
    alvos |= Q(modelo="DiaPago", objeto_id=cid, acao="apurar_furo_da_exportada",
               descricao__startswith=f"O140 backfill de furo_apurado em {COMP} ")
    alvos |= Q(modelo="Batida") & (Q(valor_depois__colaborador_id=cid)
                                  | Q(reg_pk_texto__in=reg_pks))
    alvos |= por_objeto(chamados, "Chamado") | por_objeto(batidas, "ParRelampago")
    modelos = {"FechamentoMensal", "DiaPago", "Chamado", "ParRelampago"}
    for qs in fontes:
        alvos |= por_objeto(qs)
        modelos.add(qs.model._meta.object_name)

    logs = LogAuditoria.objects.alias(reg_pk_texto=KT("valor_depois__regularizacao_pk"))
    logs = logs.filter(alvos, criado_em__range=(de, ate)).annotate(
        reg_pk=F("valor_depois__regularizacao_pk"),
        pks=Func(F("descricao"), Value(r"\(pks ([0-9,]+(?:\.\.\.)?)\)\.$"),
                 function="substring", output_field=CharField()),
    ).order_by("criado_em", "pk").values(
        "pk", "acao", "modelo", "objeto_id", "usuario_id", "ator", "criado_em", "reg_pk", "pks")
    dados = amostra(logs)
    for log in dados["linhas"]:
        pks = log.pop("pks")
        fonte = ACOES.get(log["acao"])
        if log["acao"] == "reavaliar_vazios" and pks:
            lista = pks.removesuffix("...").split(",")
            log["fechamento_listado"] = (True if str(pk) in lista
                                          else NV if pks.endswith("...") else False)
        log["fonte"] = fonte or AUDITORIA
        log["acao"] = log["acao"] if fonte else NV
        log["modelo"] = log["modelo"] if log["modelo"] in modelos else NV
        log["ator"] = log["ator"] if log["ator"] in ATORES else NV
        log["reg_pk"] = log["reg_pk"] if type(log["reg_pk"]) is int else None
    return dados


def trilhas(f, emp, t, de, ate):
    pk, cid = f["pk"], f["colaborador_id"]
    empresas = {emp, f["colaborador__empresa_id"]} - {None}
    batidas = Batida.objects.filter(colaborador_id=cid)
    regs = RegularizacaoExterna.objects.filter(colaborador_id=cid)
    itens = RegularizacaoItemBatida.objects.filter(regularizacao__colaborador_id=cid)
    disputas = DisputaSupervisao.objects.filter(colaborador_id=cid)
    perguntas = PerguntaDisputa.objects.filter(
        Q(colaborador_id=cid) | Q(disputa__colaborador_id=cid))
    chamados = ChamadoColaborador.objects.filter(
        Q(colaborador_id=cid) | Q(pk__in=regs.order_by().values("chamado_id"))
        | Q(pk__in=disputas.order_by().values("chamado_id"))
        | Q(pk__in=perguntas.order_by().values("chamado_destino_id")))
    escopo = dict(empresa_id__in=empresas, mes=MES, ano=ANO)
    por_colab = dict(colaborador_id=cid)
    vinculos = HistoricoVinculo.objects.filter(**por_colab).annotate(
        transferencia=Case(When(motivo="transferencia", then=Value(True)), default=Value(False)),
        mudou_empresa=Case(When(motivo="transferencia", obs__contains=" [CNPJ mudou: ",
                                 then=Value(True)), default=Value(False)),
    )
    fontes = (
        (batidas, "app/ponto/models.py:65-82", ("timestamp", "pergunta_origem_id"),
         ("criado_em",), ("retratada_em",), ("aprovada_em", "aprovada_por_id")),
        (regs, "app/chamados/models.py:5211-5230", ("chamado_id",),
         ("confirmada_em",), ("materializada_em", "materializada_por_id")),
        (itens, "app/chamados/models.py:5256-5287",
         ("regularizacao_id", "batida_alvo_id", "batida_entrada_id", "batida_saida_id"), ("aplicada_em",)), [nao verificado]
        (disputas, "app/chamados/models.py:1930-1952", ("chamado_id",),
         ("aberta_em",), ("fechada_em", "fechada_por_id")),
        (perguntas, "app/chamados/models.py:4034-4059", ("disputa_id", "chamado_destino_id"),
         ("validada_em", "validada_por_id"), ("materializada_em", "materializada_por_id")),
        (DecisaoPergunta.objects.filter(pergunta_id__in=perguntas.order_by().values("pk")),
         "app/chamados/models.py:4591-4594", ("pergunta_id",), ("ato_em", "ato_por_id")),
        (chamados, "app/chamados/models.py:64-80", ("celula_id",),
         ("criado_em",), ("resolvido_em", "respondido_por_id")),
        (FollowupChamado.objects.filter(chamado_id__in=chamados.order_by().values("pk")),
         "app/chamados/models.py:1841-1847", ("chamado_id",), ("criado_em", "autor_user_id")),
        (EventoCelula.objects.filter(**por_colab), "app/chamados/reconciliador.py:1547-1565",
         ("celula_id", "tentativas"), ("criado_em",), ("processado_em",)),
        (CelulaDia.objects.filter(**por_colab), "app/escala/models.py:1743-1746",
         ("data",), ("editada_em", "editada_por_id")),
        (DecisaoHE.objects.filter(**por_colab), "app/ponto/models.py:1329-1356",
         ("data",), ("decidida_em", "decidida_por_id"), ("revogada_em",)),
        (Justificativa.objects.filter(**por_colab), "app/ponto/models.py:162-183",
         ("batida_gerada_id", "chamado_origem_id"), ("aprovada_em", "aprovada_por_id")),
        (Ausencia.objects.filter(**por_colab), "app/ponto/models.py:814-827",
         ("agendamento_ferias_id",), ("criado_em", "registrado_por_id"), ("aprovada_em", "aprovado_por_id")),
        (vinculos, "app/colaboradores/views.py:1435-1458",
         ("posto_id", "posto__empresa_id", "transferencia", "mudou_empresa"),
         ("criado_em", "registrado_por_id")),
        (Colaborador.objects.filter(pk=cid), "app/colaboradores/models.py:380-381",
         ("empresa_id",), ("atualizado_em",)),
        (PeriodoFechado.objects.filter(**escopo), SERVICO + ":1559-1579",
         ("empresa_id",), ("reaberto_em", "reaberto_por_id")),
    )
    marcas = []
    for qs, fonte, extras, *campos in fontes:
        for campo, *autor in campos:
            dados = amostra(qs.filter(**{campo + "__range": (de, ate)})
                            .order_by(campo, "pk").values_list("pk", campo, *autor, *extras))
            if dados["linhas"]:
                marcas.append(dict(dados, modelo=qs.model._meta.object_name, fonte=fonte,
                                   colunas=("pk", campo, *autor, *extras)))
    modelos = [qs for qs, *_ in fontes]
    modelos.extend((ExportacaoDominio.objects.filter(**escopo),
                    EscalaColaborador.objects.filter(**por_colab)))
    dp = DiaPago.objects.filter(**por_colab, mes=MES, ano=ANO, tipo=DiaPago.TIPO_AJUSTE,
                                versao="motor", lavrado_em__range=(de, ate))
    ajustes = amostra(dp.order_by("lavrado_em", "pk")
                       .values("pk", "lavrado_em", "evento_origem"))
    origens = {"recalcular_fechamento_mes", "backfill", "retrato"}
    for linha in ajustes["linhas"]:
        if linha["evento_origem"] not in origens:
            linha["evento_origem"] = NV
    derivado = f["derivado_em"]
    ajustes_coerentes = [
        a["pk"] for a in ajustes["linhas"]
        if a["evento_origem"] == "recalcular_fechamento_mes" and derivado is not None
        and de <= derivado <= a["lavrado_em"] and t <= a["lavrado_em"]
    ]
    outros = FechamentoMensal.objects.filter(
        colaborador_id=cid, atualizado_em=t, previsto_em__isnull=True,
    ).exclude(pk=pk).order_by("pk").values_list("pk", "mes", "ano")
    return {
        "mensal": f, "fonte_mensal": MENSAL, "carimbos": marcas,
        "auditoria": auditoria(pk, cid, empresas, de, ate, modelos, regs, batidas, chamados),
        "ajustes": ajustes, "fonte_ajustes": SERVICO + ":1238-1298,1326-1342",
        "ajustes_coerentes": ajustes_coerentes,
        "escritor_indicado_pela_lavra": CANONICO if ajustes_coerentes else NV,
        "outros_mensais_mesmo_carimbo_sem_previsto": amostra(outros),
        "fonte_previsto": SERVICO + ":1752-1758",
    }


def sondar_toque(emp, rotulo, hora):
    t = datetime.fromisoformat(f"2026-12-03T{hora}-03:00")
    de = max(RECIBO, t - timedelta(minutes=3))
    ate = t + timedelta(minutes=1)
    candidatos = list(FechamentoMensal.objects.filter(mes=MES, ano=ANO).filter(
        Q(pk=rotulo) | Q(colaborador_id=rotulo)
    ).order_by("pk").values("pk", "colaborador_id", "colaborador__empresa_id",
                            "criado_em", "atualizado_em", "derivado_em", "previsto_em",
                            "aprovado_em", "aprovado_por_id"))
    exatos = [f for f in candidatos if f["atualizado_em"] == t]
    f = exatos[0] if len(exatos) == 1 else None
    identificador = NV
    if f:
        identificador = ("ambos" if f["pk"] == f["colaborador_id"]
                         else "fechamento_id" if f["pk"] == rotulo else "colaborador_id")
    # Estes campos registram a versao atual. O ajuste prova a origem da lavra,
    # e seu carimbo pode sobreviver a outro toque no mensal.
    classe = "fora" if f is not None and f["derivado_em"] is None else NV
    return {
        "empresa_v12_id": emp, "rotulo_v12": rotulo, "toque": t, "janela": (de, ate),
        "fechamento_id": f["pk"] if f else NV,
        "colaborador_id": f["colaborador_id"] if f else NV, "tipo_id_v12": identificador,
        "classificacao": classe, "escritor_do_toque": NV, "autor_id": NV,
        "fonte_classificacao": SERVICO + ":1238-1298" if classe == "fora" else NV,
        "candidatos": [trilhas(c, emp, t, de, ate) for c in exatos or candidatos],
        "cron": horarios(emp, de, ate),
    }


def sondar():
    if connection.vendor != "postgresql" or not connection

[truncado em 20000 de 22005 caracteres]

## 03/12 15:42 · sessao 4e3ac24668c2 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · leitura · origem=Code

**A=32 B=0 C=0. Próximo passo — construtor c8 sobre a `main` `7fdaec9a3`, com 29 falhas de comportamento para corrigir na origem e 3 ajustes de teste.** `app/chamados/services/tarefa_do_dia.py:774`, `app/folha/portas_retencao.py:85`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:120`, `.git/refs/heads/main:1`.

| Teste | Classe | Prova na c7 | [nao verificado]
|---|---|---|
| `test_ruff_zero` | A · teste | Os dois B023 vêm do mesmo `lambda` que captura `dia` no laço. `app/core/tests/test_contract_esmeril.py:24`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:120`. |
| `test_tres_leitores_duas_cargas_e_ordens` | A · teste | A fixture usa `__new__` e omite `_cels`. O hunk passou a ler esse atributo. `app/chamados/tests/test_e4c_f6f7_c13_caso_pela_regra.py:40`, `app/chamados/services/tarefa_do_dia.py:778`. |
| `test_carga_da_tarefa_pergunta_ao_c6_avulso_lote_e_idempotencia` | A · teste | O dublê de `folha.export` só fornece `competencia_entregue`. O hunk passou a importar `motivo_do_veredito_retido`, que existe no módulo real. `app/chamados/tests/test_e3_c8b_sem_banco.py:234`, `app/folha/portas_retencao.py:85`, `app/folha/export.py:1367`. |
| `test_RED_terminal_no_C11_apply_reata_ao_pai_na_fila_e_sai_do_beco` | A · produção | A falha é na premissa, com C11 vazio antes do apply. `plano_folgas` vira porta e exclui o dia. `app/chamados/tests/test_f3_beco1_reata_limbo.py:59`, `app/chamados/services/tarefa_do_dia.py:781`, `app/escala/services/cadastro_realidade.py:557`. |
| `test_RED_pai_silenciado_fora_da_fila_nao_recebe_reata` | A · produção | O comando recebe zero dias e perde o caso «pai fora da fila». `app/chamados/tests/test_f3_beco1_reata_limbo.py:129`, `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:54`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_RED_pai_silenciado_DEPOIS_da_selecao_nao_recebe_reata` | A · produção | Cai na premissa do C11, antes de exercitar a releitura do pai sob trava. `app/chamados/tests/test_f3_beco1_reata_limbo.py:146`, `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:103`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_MORDE_sem_pai_fica_na_lista_e_nenhum_pai_nasce` | A · produção | Com o dia excluído do C11, o comando fica sem item para contar em `sem_pai`. `app/chamados/tests/test_f3_beco1_reata_limbo.py:93`, `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:72`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_MORDE_pai_cujo_silencio_ja_venceu_volta_a_fila_e_reata` | A · produção | O C11 já vem vazio antes de testar a reata após o fim do silêncio. `app/chamados/tests/test_f3_beco1_reata_limbo.py:170`, `app/escala/services/cadastro_realidade.py:557`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_MORDE_dry_nao_escreve` · chamados | A · produção | A primeira falha é o C11 vazio na premissa do dry. `app/chamados/tests/test_f3_beco1_reata_limbo.py:80`, `app/escala/services/cadastro_realidade.py:557`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_RED_m1_usa_instante_do_ato_no_horizonte` | A · produção | A resposta anterior ao horizonte passa na premissa. A porta nova exclui o dia antes da regra M1. `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:268`, `app/escala/services/cadastro_realidade.py:557`, `app/escala/services/cadastro_realidade.py:583`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_RED_k1_c11_porta_do_beco` | A · produção | A asserção compara as perguntas devolvidas pelo C11. O lote da fixture usa âncora terminal e passa pelo filtro que exclui `plano_folgas`. O valor observado foi truncado no anexo. `app/chamados/tests/test_e4c_f5_voltaA_lotes.py:223`, `app/chamados/tests/test_e4c_f5_voltaA_lotes.py:230`, `app/escala/services/cadastro_realidade.py:557`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_RED_k2_c11_vivas_do_beco` | A · produção | Mesmo caminho de K1, pela mesma comparação de perguntas. O valor observado foi truncado no anexo. `app/chamados/tests/test_e4c_f5_voltaA_lotes.py:230`, `app/chamados/tests/test_e4c_f5_voltaA_lotes.py:237`, `app/escala/services/cadastro_realidade.py:557`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_RED_F6_C9_lavrado_divergente_nao_tira_o_dia_CADASTRO_da_mesa` | A · produção | O hunk retira C11. Com apenas o C9 lavrado como `BATIDA`, `um_dono_por_dia` segue sem a divergência que acionaria a conciliação. `app/escala/tests/test_f3_beco1_folga_na_lista.py:341`, `app/escala/services/cadastro_realidade.py:1210`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_RED_F1_lista_le_o_instante_de_quem_chama` | A · produção | A lista passa o `agora` recebido. O dia some no filtro de porta do C11. `app/escala/tests/test_f3_beco1_folga_na_lista.py:295`, `app/escala/services/cadastro_realidade.py:638`, `app/escala/services/cadastro_realidade.py:557`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_RED_dia_da_competencia_aberta_vai_a_lista_com_dono_CADASTRO` | A · produção | A tarefa esperada sem porta passa a publicar `admin/porta_acao/plano_folgas`. `app/escala/tests/test_f3_beco1_folga_na_lista.py:146`, `app/folha/portas_retencao.py:29`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_RED_contraex2_ancora_viva_fora_da_fila_nao_e_porta` | A · produção | A tarefa já publicava `validar` com modal. O hunk troca a ação por `plano_folgas`. `app/escala/tests/test_f3_beco1_folga_na_lista.py:280`, `app/chamados/services/tarefa_do_dia.py:814`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_RED_contraex1_chamado_da_celula_na_fila_sem_pergunta_NAO_e_porta` | A · produção | O hunk sobrescreve `porta_fila/decidir` com `porta_acao/plano_folgas` e esvazia `fila`. `app/escala/tests/test_f3_beco1_folga_na_lista.py:246`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_MORDE_F5_queries_nao_crescem_com_os_dias` | A · produção | A premissa dá 0/0 dias em vez de 1/5. A asserção de custo fica depois dessa premissa. `app/escala/tests/test_f3_beco1_folga_na_lista.py:402`, `app/escala/services/cadastro_realidade.py:557`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_MORDE_competencia_anterior_NAO_exportada_vai` | A · produção | O dia da competência anterior aberta entra na janela e é excluído pelo filtro de porta. `app/escala/tests/test_f3_beco1_folga_na_lista.py:174`, `app/escala/services/cadastro_realidade.py:632`, `app/escala/services/cadastro_realidade.py:557`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_ancora_terminal_sem_modal_vai_ao_C11_com_dono_CADASTRO` | A · produção | A tarefa recebe `plano_folgas` apesar da premissa de âncora terminal sem modal. `app/escala/tests/test_f3_beco1_folga_na_lista.py:74`, `app/folha/portas_retencao.py:29`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_premissa_o_dia_C5_esta_retido_e_sem_porta` | A · produção | `nunca_bateu` ganha ação `c5` pelo mapa novo e cai em `porta_acao`. `app/escala/tests/test_classe_d_c5_por_dia.py:272`, `app/folha/portas_retencao.py:58`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_MORDE_dia_C5_de_dono_CADASTRO_e_fio_do_admin` | A · produção | O vigia classifica `porta_acao` e sai do laço daquele dia antes de chegar ao ramo `fio_do_admin`. `app/escala/tests/test_classe_d_c5_por_dia.py:278`, `app/chamados/services/vigia_fio.py:636`, `app/chamados/services/vigia_fio.py:647`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_MORDE_dia_C5_sem_dono_fica_no_alarme_como_e` | A · produção | A porta automática toma o lugar do caso `sem_porta/e/dia_na_lista_dono_nenhum`. `app/escala/tests/test_classe_d_c5_por_dia.py:285`, `app/chamados/services/vigia_fio.py:647`, `app/folha/portas_retencao.py:58`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_RED_exportada_gera_uma_cabeca_idempotente_e_nao_toca_o_gravado` | A · produção | A Pauta DP recebe zero dias do predicado que compartilha com o C11 e pula a criação. `app/pautas/tests/test_f3_beco1_pauta_exportada.py:51`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:105`, `app/escala/services/cadastro_realidade.py:557`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_MORDE_dry_nao_escreve` · pautas | A · produção | O dry reporta zero candidatos após o filtro comum. `app/pautas/tests/test_f3_beco1_pauta_exportada.py:88`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:105`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_RED_F3_queda_entre_cabeca_e_filhas_nao_deixa_meia_pauta` | A · produção | Sem candidato, o comando pula a escrita da filha onde o teste injeta a queda. `app/pautas/tests/test_f3_beco1_pauta_exportada.py:153`, `app/pautas/tests/test_f3_beco1_pauta_exportada.py:158`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:106`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_MORDE_F3_nao_toca_fechamento_chamado_nem_pergunta` | A · produção | A premissa encontra zero cabeças, antes da comparação do gravado. `app/pautas/tests/test_f3_beco1_pauta_exportada.py:180`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:106`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_RED_F3_cabeca_feita_pelo_dp_nao_gera_segunda` | A · produção | O `DoesNotExist` vem da busca pela primeira cabeça, que o comando pulou ao receber zero dias. `app/pautas/tests/test_f3_beco1_pauta_exportada.py:102`, `app/pautas/tests/test_f3_beco1_pauta_exportada.py:113`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:106`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_RED_F3_reverter_nao_estoura_em_pauta_feita` | A · produção | A mesma busca falha antes de chamar `--reverter`. `app/pautas/tests/test_f3_beco1_pauta_exportada.py:102`, `app/pautas/tests/test_f3_beco1_pauta_exportada.py:124`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:106`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_MORDE_C11_le_a_lista_lavrada_e_nao_chama_o_motor` | A · produção | A fixture falha em `plano_folgas` antes de preparar a lavra com o dia. `app/ponto/tests/test_cxr_tela_le_o_motor.py:386`, `app/ponto/tests/test_cxr_tela_le_o_motor.py:410`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_MORDE_C11_lavra_que_cobre_sem_dia_e_lista_vazia_sem_motor` | A · produção | A mesma fixture falha antes de preparar a lavra coberta e vazia. `app/ponto/tests/test_cxr_tela_le_o_motor.py:386`, `app/ponto/tests/test_cxr_tela_le_o_motor.py:423`, `app/chamados/services/tarefa_do_dia.py:781`. |
| `test_MORDE_C11_fora_da_lavra_fica_sem_resposta_e_nao_chama_o_motor` | A · produção | A mesma fixture falha antes da leitura do caso sem cobertura da lavra. `app/ponto/tests/test_cxr_tela_le_o_motor.py:386`, `app/ponto/tests/test_cxr_tela_le_o_motor.py:430`, `app/chamados/services/tarefa_do_dia.py:781`. |

### Escopo do construtor c8

- **Produção.** Corrigir a precedência no juiz da tarefa. Preservar a porta exigível do colaborador, do chamado ou do modal de validação. Publicar a ação cadastral do DP com seu dono pelo mesmo juiz, preservando a elegibilidade ao C11, à reata e à Pauta DP, e o alarme C5 quando o dia segue sem dono. O corte da OS6 exige coerência entre balde e botão. L-002 e PLANO-PADROES mantêm os leitores na mesma autoridade. L-129, LU-01 e LU-03 protegem as portas já exigíveis. L-040 e L-099 regem a lista e o dono do dia. L-092, com a emenda L-113, rege a preservação do TXT anterior. Manter os selos de horizonte, lote e leitura da lavra. `main:app/docs/PROMPTS.md:3400`, `app/docs/LEIS.md:60`, `app/docs/LEIS.md:88`, `app/docs/LEIS.md:122`, `app/docs/LEIS.md:125`, `app/docs/LEIS.md:149`, `app/docs/LEIS.md:155`, `app/docs/CORTES.md:534`, `app/docs/CORTES.md:535`, `app/docs/CORTES.md:537`, `app/docs/PLANO-PADROES.md:55`, `app/docs/PLANO-PADROES.md:101`, `app/escala/services/cadastro_realidade.py:489`, `app/escala/services/cadastro_realidade.py:517`, `app/escala/services/cadastro_realidade.py:591`.
- **Testes.** Vincular `dia` no `lambda` do Ruff, inicializar `_cels` no dublê do C13 e completar o dublê do C6 para fornecer o helper de retenção com os insumos da fixture. L-001 manda corrigir na origem. O selo do Ruff aponta para o arquivo infrator e a carga real inicializa `_cels` no construtor. `app/docs/LEIS.md:59`, `app/core/tests/test_contract_esmeril.py:24`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:120`, `app/ponto/turnos.py:3071`, `app/chamados/tests/test_e3_c8b_sem_banco.py:234`.

### Recomposição

**Sim, antes da próxima inteira.** A `main` local está 104 commits à frente de `8cca5719b`. `git log 8cca5719b..main -- <os 31 arquivos do diff>` retornou vazio, e o `git merge-tree` em modo de leitura mostrou zero marcas de conflito. O risco de integração está nas dependências vizinhas. O commit `57796e460` alterou o fechamento de disputa e a passagem de `agora` em `fio_vivo`. A base e a `main` ainda devolvem a tarefa sem a sobreposição da c7. Nenhum commit de cura desses 32 achados foi identificado. Passagem dos testes na base, na `main` ou na recomposição `[nao verificado]`. `.git/refs/heads/main:1`, `main:app/chamados/models.py:2350`, `main:app/chamados/juizes.py:1617`, `8cca5719b:app/chamados/services/tarefa_do_dia.py:773`, `main:app/chamados/services/tarefa_do_dia.py:773`.

## 03/12 15:38 · sessao b53f7e4b9d40 · ROTA-PISTA-PRIMEIRO · construtor · origem=Code

**RESUMO** A suite agora escolhe a pista por vaga, certifica o pouso no host do aceite e refaz na pista 2 somente o vermelho exclusivo do smoke Chromium. `test_suite_sh.sh` saiu com rc 0. Os seis casos propostos passaram com dublês locais, e os seis mutantes deram rc 1. `bin/suite.sh:463–610,622–760` · `bin/tests/test_suite_sh.sh:146–175`

O **rc 0 do selo vigente ficou pendente**. O arquivo intocado exige a linha de aceite sem `host=` e usa `pista3` literal na âncora de um mutante. A execução integral também chama `git commit` na fixture, operação vedada para esta volta. A prova local dos casos novos usou dublês de SSH, Git e trava com o certificador real. Recibos, camadas e logs das pistas em produção [nao verificado]. `bin/tests/test_suite_rota_pista.sh:149–156,177,504–508` · `bin/pista_certifica.sh:41–72,79–108`

| Item | Sítio | Correção | rc observado com dublês |
|---|---|---|---|
| a | `bin/suite.sh:463–515,559–571` | Prioriza vaga na `pista3`, depois na `pista`. Compara as estimativas de cada host e usa a VM quando nenhuma cabe no limite. | 0 na pista e na trava dublada |
| b | `bin/suite.sh:601–610,738–744,763–774` | Envia a inteira de pouso com as `LABELS` da régua e exige certificação. | 0 |
| c | `bin/suite.sh:83–95,119–169,537–539,577–590` | Rota, foto e remedição usam os destinos da porta de montagem e o mesmo filtro de resíduos. Mudanças rastreadas contam como fonte. | 0 com resíduos cobertos e 3 na remedição com mudança rastreada |
| d | `bin/suite.sh:622–631,641–719` | Aceita ID válido com SSH 255. `espera` e `log` usam o host do aceite. | 0 com ID válido e 71 após esgotar a coleta |
| e | `bin/suite.sh:738–744` · `bin/pista_certifica.sh:41–72,79–108` | Aplica o mesmo certificador às provas das duas pistas. A recusa encerra a execução com infra. | 0 com provas válidas e 71 com camadas divergentes |
| f | `bin/suite.sh:440–462,601–608,746–760` · `app/core/tests/test_smoke_chromium.py:128` | Confere todos os cabeçalhos `FAIL` e `ERROR` e seus totais. Abre novo pedido com o mesmo SHA e seleção quando todas as falhas são de `SmokeChromiumTest`. | 0 após repetição verde e 1 no vermelho misto |

Os REDs observaram a perda da vaga ou da menor estimativa, o desvio do pouso, a perda do HEAD limpo, a coleta no host errado, a aceitação de camadas divergentes e a inversão dos dois resultados de Chromium. Três mutações complementares também deram rc 1 nos respectivos casos. Remover o limite fez a rota pedir com as duas pistas acima do teto. Remover o filtro da foto levou resíduos junto com a fonte nova. Remover o filtro da remedição fez `--na-vez` recusar os resíduos da montagem. `bin/suite.sh:155,440–462,514,537–539,559–571,583–589,643,738–755` · `bin/tests/test_suite_sh.sh:158–173`

```text SELO
# No selo vigente, alinhar as asserções de aceite e o carimbo do mutante:
#   ROTA PISTA: job=  →  ROTA PISTA: host=pista3 job=
# Em coleta_espera, atualizar a âncora de `pista3 espera "$id"` para `"$host" espera "$id"`.
# Inserir o bloco abaixo antes de _arvore "$T/vivo". Usa _arvore, _roda, _n, _trava e _falha.

_par_ssh() {
  local a="$1"
  cp "$R/bin/arvore_do_push.sh" "$a/bin/arvore_do_push.sh" || return
  mkdir -p "$a/app/staticfiles" || return
  printf 'fixture\n' > "$a/app/staticfiles/dado"
  cat > "$a/fakebin/ssh" <<'SSH'
#!/usr/bin/env bash
set -uo pipefail
B=$(dirname "$(dirname "$0")")
while [ "${1:-}" = -o ]; do shift 2; done
host="$1"; shift
case "$host" in
  pista3) modo=${SELO_3:-livre}; n=1126120003; amostra=1126090003_cccccccc; minuto=20 ;;
  pista) modo=${SELO_2:-livre}; n=1126120002; amostra=1126090002_dddddddd; minuto=10 ;;
  *) exit 2 ;;
esac
printf '%s %s\n' "$host" "$*" >> "$B/ssh.chamadas"
case "$1" in
  ping)
    [ "$modo" != fora ] || exit 255
    printf 'pista ok %s nucleos=8 2026-11-26 12:00:00\n' "$host" ;;
  estado)
    if [[ "$modo" == cheia* ]]; then
      printf '%s fim rc=0\n' "$amostra"
      printf '%s rodando desde 2026-11-26 11:59:00\n' 1126115900_aaaaaaaa 1126115901_bbbbbbbb
      if [ "$modo" = cheia_longa ]; then
        printf '%s na fila\n' 1126115902_aaaaaaaa 1126115903_bbbbbbbb 1126115904_cccccccc 1126115905_dddddddd 1126115906_eeeeeeee
      fi
    fi ;;
  pede)
    s="$2"; shift 3
    git -C "$B" ls-tree -r --name-only "refs/pista/$s" > "$B/pede.arvore" || exit 2
    printf '%s\n%s\n' "$s" "$*" > "$B/pede.$host"
    printf '%s_%s\n' "$n" "${s:0:8}"
    if [ "$modo" = aceita255 ]; then exit 255; fi ;;
  espera|log)
    if [ "$1:$2" = "espera:$amostra" ]; then
      printf 'id=%s rc=0 inicio=2026-11-26 09:00:00 fim=2026-11-26 09:%s:00\n' "$amostra" "$minuto"
      exit 0
    fi
    [ -s "$B/pede.$host" ] || exit 2
    { read -r s; read -r labels; } < "$B/pede.$host"
    [ "$2" = "${n}_${s:0:8}" ] || exit 2
    rc=0; total=0; camadas=sha256:camadas-duble
    case "$modo" in chromium) rc=1; total=1 ;; misto) rc=1; total=2 ;; sem_prova) camadas=sha256:outras ;; esgota_log) [ "$1" != log ] || exit 255 ;; esac
    if [ "$1" = espera ]; then
      printf 'id=%s sha=%s rc=%s inicio=2026-11-26 12:00:01 fim=2026-11-26 12:01:00\nimagem=duble oom=0\n' "$2" "$s" "$rc"
      exit "$rc"
    fi
    [ "$3" = 1000000 ] || exit 2
    printf 'AMBIENTE job=%s\nAMBIENTE sha=%s\nAMBIENTE imagem_camadas=%s\nAMBIENTE argv=%s\nFound 2 test(s).\n' "$2" "$s" "$camadas" "$labels"
    if [ "$total" -gt 0 ]; then
      printf 'FAIL: test_sem_erro_de_console_nas_DUAS_cascas (core.tests.test_smoke_chromium.SmokeChromiumTest.test_sem_erro_de_console_nas_DUAS_cascas)\n'
    fi
    if [ "$total" = 2 ]; then printf 'FAIL: test_a (appA.tests.test_x.T.test_a)\n'; fi
    printf 'Ran 2 tests in 0.5s\n'
    if [ "$rc" = 0 ]; then echo OK; else printf 'FAILED (failures=%s)\n' "$total"; fi ;;
  *) exit 2 ;;
esac
SSH
  chmod +x "$a/fakebin/ssh"
}
_par_pouso() {
  SELO_3="$2" SELO_2="$3" _roda "$1" --dir "$1"_copia --motivo "pouso SELO" "${@:4}" [nao verificado]
}
_par_prova() {
  local a="$1" host="$2" n="$3" sha="$4" id
  id="${n}_${sha:0:8}"
  grep -qxF "$host pede $sha --only appA appB" "$a/ssh.chamadas" &&
  grep -qxF "$host espera $id" "$a/ssh.chamadas" &&
  grep -qxF "$host log $id 1000000" "$a/ssh.chamadas" &&
  grep -qxF "ROTA PISTA: host=$host job=$id sha=$sha" "$a/out" &&
  grep -qxF "ROTA PISTA: fim job=$id sha=$sha rc=0 certifica_rc=0" "$a/out" &&
  grep -q "^CERTIFICA sha=$sha " "$a/out" && [ "$(cat "$a/rc")" = 0 ] && [ "$(_trava "$a")" = 0 ]
}
_par_casos() {
  local a="$1" c="$1"_copia sha d foto
  sha=$(git -C "$c" rev-parse HEAD) || return 1

  _par_pouso "$a" livre livre
  _par_prova "$a" pista3 1126120003 "$sha" && [ "$(_n ' pede ' "$a/ssh.chamadas")" = 1 ] \
    || _falha 'pouso: esperava um pedido certificado na pista3' [nao verificado]

  for d in .ruff_cache .hypothesis .mypy_cache staticfiles logs media __pycache__; do
    mkdir -p "$c/app/$d"
    printf 'fixture\n' | tee "$c/app/$d/residuo.log" > "$c/app/$d/residuo.dat"
  done
  _par_pouso "$a" livre livre
  _par_prova "$a" pista3 1126120003 "$sha" && [ "$(_n ' pede ' "$a/ssh.chamadas")" = 1 ] \
    || _falha 'cache: o pouso perdeu o HEAD certificado' [nao verificado]
  printf 'x = 2\n' > "$c/app/appA/novo.py"
  SELO_3=livre SELO_2=livre _roda "$a" --dir "$c" --only appA
  foto=$(sed -n '1p' "$a/pede.pista3")
  [ "$(cat "$a/rc")" = 0 ] && [ "$foto" != "$sha" ] &&
    grep -qxF 'app/appA/novo.py' "$a/pede.arvore" && ! grep -q '/residuo\.' "$a/pede.arvore" \
    || _falha 'cache: a foto perdeu a fonte nova ou incluiu resíduo'
  rm -- "$c/app/appA/novo.py"

  SELO_3=cheia_longa SELO_2=cheia_longa _roda "$a" --dir "$c" --only appA
  [ "$(cat "$a/rc")" = 0 ] && grep -q '^ROTA VM:' "$a/out" &&
    [ "$(_trava "$a")" = 1 ] && [ "$(_n ' pede ' "$a/ssh.chamadas")" = 0 ] \
    || _falha 'pistas cheias: esperava VM uma vez sem pedido'
  _par_pouso "$a" cheia cheia
  _par_prova "$a" pista 1126120002 "$sha" || _falha 'pistas cheias: perdeu a menor estimativa'

  _par_pouso "$a" cheia aceita255
  _par_prova "$a" pista 1126120002 "$sha" && [ "$(_n ' pede ' "$a/ssh.chamadas")" = 1 ] \
    || _falha 'pista3 cheia: esperava vaga, aceite e provas da pista 2'
  _par_pouso "$a" cheia sem_prova
  [ "$(cat "$a/rc")" = 71 ] && grep -q 'certificador rc=1' "$a/out" && [ "$(_trava "$a")" = 0 ] \
    || _falha 'pista 2: camadas divergentes passaram ou caíram na VM'
  _par_pouso "$a" cheia esgota_log
  [ "$(cat "$a/rc")" = 71 ] && [ "$(_n '^pista log ' "$a/ssh.chamadas")" = 3 ] && [ "$(_trava "$a")" = 0 ] \
    || _falha 'pista 2: transporte pós-aceite perdeu o host ou o rc 71'

  _par_pouso "$a" chromium livre
  _par_prova "$a" pista 1126120002 "$sha" &&
    [ "$(awk '$2 == "pede" || $2 == "log" { print $1, $2 }' "$a/ssh.chamadas")" = \
      "$(printf '%s\n' 'pista3 pede' 'pista3 log' 'pista pede' 'pista log')" ] \
    || _falha 'Chromium só: esperava novo pedido na pista 2 após o log da pista3'

  _par_pouso "$a" misto livre
  [ "$(cat "$a/rc")" = 1 ] && grep -qxF 'FAILED (failures=2)' "$a/out" &&
    [ "$(_trava "$a")" = 0 ] && [ "$(_n '^pista3 pede ' "$a/ssh.chamadas")" = 1 ] &&
    [ "$(_n '^pista pede ' "$a/ssh.chamadas")" = 0 ] \
    || _falha 'Chromium misto: esperava vermelho sem repetição'
}
_arvore "$T/duas" "$R/bin/suite.sh" && _par_ssh "$T/duas" && _par_casos "$T/duas" \ [nao verificado]
  || _falha 'fixture de duas pistas'
```

O texto abaixo substitui o parágrafo da rota e a linha de certificação da skill. `.claude/skills/suite-e-pistas/SKILL.md:15–19,45` · `bin/suite.sh:537–571,622–631,738–760`

```text SKILL
A rota de suite com `--dir` atende recortes `--only` e `--volta` e inteiras [nao verificado]
`--motivo "pre-opus <OBRA>"` e `--motivo "pouso <OBRA>"`. Escolhe `pista3` [nao verificado]
com vaga, depois a pista 2 (`pista`) com vaga. Com as duas cheias, escolhe
a menor estimativa dentro do limite de 30 minutos ou de `--espera`, quando
menor. Na decisão por capacidade, a VM entra pela trava quando nenhuma
pista está disponível dentro do limite. A rota lê os resíduos pela mesma
fonte do `--na-vez`. No aceite sai `ROTA PISTA: host=<h> job=<id> sha=<40>`.
`espera` e `log` usam esse host. Falha de transporte após o aceite sai
`ERRO-INFRA PISTA` rc 71. Vermelho exclusivo do smoke Chromium na pista3
abre um novo pedido na pista 2 com o mesmo SHA e seleção depois de
encerrado o primeiro job.

PISTA 2 (`ssh pista`) e pista3 certificam o pouso inteiro com [nao verificado]
`bin/pista_certifica.sh <sha> <log> <saida-do-espera>` rc 0. Colha log e
recibo do mesmo job no host do aceite. As provas são camadas da imagem
iguais às da VM, `AMBIENTE sha=` igual ao SHA do pouso e execução inteira [nao verificado]
com todas as `LABELS` uma vez, `Ran = Found − QUARENTENA-PODADO`, `rc=0`
e `oom=0` no recibo. Recusa da certificação encerra a rota com rc 71.
```

```json
{
  "mutantes": [
    {
      "nome": "primeira_estimativa_serve",
      "arquivo": "bin/suite.sh", [nao verificado]
      "antes": "      melhor=$estimativa",
      "depois": "      melhor=$estimativa\n      break"
    },
    {
      "nome": "pouso_inteiro_na_vm",
      "arquivo": "bin/suite.sh", [nao verificado]
      "antes": "then _RP_POUSO=1; fi",
      "depois": "then _RP_POUSO=0; fi"
    },
    {
      "nome": "remover_filtro_da_rota",
      "arquivo": "bin/suite.sh", [nao verificado]
      "antes": "st=$(_status_sem_residuos \"$st\" \"${alvos[@]}\")\n  ign=",
      "depois": "st=$st\n  ign="
    },
    {
      "nome": "espera_pouso_no_host_fixo",
      "arquivo": "bin/suite.sh", [nao verificado]
      "antes": "\"$host\" espera \"$id\" > \"$_RP_PROVAS/espera\"",
      "depois": "pista3 espera \"$id\" > \"$_RP_PROVAS/espera\""
    },
    {
      "nome": "certificador_rc_ignorado",
      "arquivo": "bin/suite.sh", [nao verificado]
      "antes": "[ \"$cert_rc\" = 0 ] || { _rota_infra",
      "depois": "true || { _rota_infra"
    },
    {
      "nome": "inverter_condicao_chromium",
      "arquivo": "bin/suite.sh", [nao verificado]
      "antes": "        _rp_so_chromium \"$lg\" \"$ver_l\"; then",
      "depois": "        ! _rp_so_chromium \"$lg\" \"$ver_l\"; then"
    }
  ]
}
```

```text
OBRA: ROTA-PISTA-PRIMEIRO

Escolhe a pista de suite por vaga e vincula as provas ao host do aceite. [nao verificado]

LEI-AKITA: origem=bin/suite.sh::_rota_pista, testemunha=bin/tests/test_suite_sh.sh:146 e bloco SELO, RED=base e seis mutantes rc 1 com dublês; selo vigente pendente em bin/tests/test_suite_rota_pista.sh:177, quem-mais-le=bin/volta_intermediaria.sh:32 e bin/pista_certifica.sh:22, juizes novos=0, padrao=n/a (instrumento).
```

## 03/12 15:35 · sessao 39d9710bf913 · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · construtor · origem=Code

RESUMO. O juiz trata o `.rc` com recibo `LANCADO` e primeiro token `rc=0` ou `0` como colhido. A regra vale para as três listas e para `--filtra-encadeados`. `bin/rc_sem_colher.py:137`, `:152`, `:156`, `:403`, `:501`.

| Item | Sítio | Correção | rc observado |
|---|---|---|---|
| (a) rc zero | `bin/rc_sem_colher.py:152`, `bin/tests/test_rc_sem_colher.sh:895` | `rc=1` com recibo continua listado. O mutante elimina a exigência de zero. | `3` |
| (a) `LANCADO` | `bin/rc_sem_colher.py:147`, `:501`, `bin/tests/test_rc_sem_colher.sh:878` | O zero com recibo sai das três listas. O zero fora da trilha continua listado, inclusive com trilha ausente ou vazia. O mutante elimina a exigência de recibo. | `3` |
| (b) `RESERVADO` | `bin/rc_sem_colher.py:147`, `bin/tests/test_rc_sem_colher.sh:900` | A reserva sem lançamento mantém o rc na lista. O mutante aceita a reserva como recibo. | `3` |
| (b) trilha incompleta | `bin/rc_sem_colher.py:144`, `:485`, `bin/tests/test_rc_sem_colher.sh:905` | Linha sem quebra final, coluna vazia ou total diferente de sete gera diagnóstico. O mutante desativa a validação. | `1` em ambos os modos |
| (c) filtro | `bin/rc_sem_colher.py:156`, `:488`, `bin/tests/test_rc_sem_colher.sh:920` | Lê caminhos relativos e absolutos e devolve os três pendentes na ordem e na grafia da entrada. O mutante repassa toda a entrada. | `0` |

**RED local.** Na base, os cinco casos novos retornaram `1`. O juiz listava o intermediário, aceitava a trilha de seis colunas e rejeitava a flag como desconhecida. Com a correção, os cinco casos retornaram `0` e cada mutante fez seu caso retornar `1`. `bin/tests/test_rc_sem_colher.sh:878`, `:895`, `:900`, `:905`, `:920`, `:1085`.

A execução adaptada usou um `HEAD` simulado nas fixtures e aplicou as mutações em memória. Passaram 109 controles e caíram 95 mutantes. Ficaram de fora 11 controles e 30 mutantes vigentes. O `rc 0` do selo integral fica **[não verificado]** porque o selo cria commits nas fixtures, copia arquivos da lista fechada e exercita a gravação de bytecode. `bin/tests/test_rc_sem_colher.sh:70`, `:79`, `:446`, `:937`, `:1071`.

Na cópia, `python3 bin/rc_sem_colher.py --raiz <wt>` retornou `1` com `logs/ ausente`, sem traceback. `bin/rc_sem_colher.py:491`. Certificação pelo Code e pelo opus, disparo real e medidas das 22h **[não verificado]**.

```json
{
  "mutantes": [
    {
      "nome": "encadeado-sem-rc-zero",
      "arquivo": "bin/rc_sem_colher.py",
      "antes": "return rc_rel in lancados and txt.split()[:1] in (['rc=0'], ['0'])",
      "depois": "return rc_rel in lancados"
    },
    {
      "nome": "encadeado-sem-lancado",
      "arquivo": "bin/rc_sem_colher.py",
      "antes": "return rc_rel in lancados and txt.split()[:1] in (['rc=0'], ['0'])",
      "depois": "return txt.split()[:1] in (['rc=0'], ['0'])"
    },
    {
      "nome": "encadeado-aceita-reservado",
      "arquivo": "bin/rc_sem_colher.py",
      "antes": "if campos[1] == 'LANCADO':",
      "depois": "if campos[1] in ('LANCADO', 'RESERVADO'):"
    },
    {
      "nome": "encadeado-aceita-trilha-invalida",
      "arquivo": "bin/rc_sem_colher.py",
      "antes": "if not linha.endswith('\\n') or len(campos) != 7 or not all(campos):",
      "depois": "if False:"
    },
    {
      "nome": "encadeado-sem-filtro",
      "arquivo": "bin/rc_sem_colher.py",
      "antes": "        _filtra_encadeados(raiz, lancados)",
      "depois": "        print(sys.stdin.read(), end='')"
    }
  ]
}
```

```text
OBRA: CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA

LEI-AKITA: origem=bin/rc_sem_colher.py, testemunha=logs/acorda/disparos.tsv, RED=bin/tests/test_rc_sem_colher.sh:878 e :1085, quem-mais-le=ESPERA_UNICA (bin/disjuntor.py:2772) e vercodex (bin/rc_sem_colher.py:4), juizes novos=0, padrao=n/a (instrumento)
```

## 03/12 15:35 · sessao 15b7938af191 · RAZAO-DA-SOBRA · construtor · origem=Code

A c19 corrige o teste para executar o helper real junto com o prólogo do calendário. Com `agora=AGORA`, o teste verifica zero leituras de `now` e `localtime(AGORA)`. Sem `agora`, verifica uma leitura e o repasse do instante devolvido. A guarda AST cobre as chamadas diretas a `now` após a atribuição de `hoje`. [Teste corrigido](/home/ronald/wt-codex-razao-da-sobra-121013/app/chamados/tests/test_e3_degrau_dono_e_porta.py:647) [nao verificado]

**Verificação local.** Reproduzi o `0 != 1` na base. Com a cura, os 12 testes do recorte passaram. O módulo completo teve 72 sucessos e um erro de importação de `django.utils`, também reproduzido na base. O mutante em memória produziu uma falha de asserção e zero erros (`rc 1`), pois `now` foi chamado mesmo com `agora=AGORA`. Usei a âncora abaixo porque o executor histórico ainda aponta para a expressão anterior à c18. [Resultados](/home/ronald/wt-codex-razao-da-sobra-121013/app/r.md:3) [Executor histórico](/home/ronald/wt-codex-razao-da-sobra-121013/app/chamados/tests/e3_degrau_mutantes.py:127) [nao verificado]

O commit ficou pendente porque os metadados Git da cópia ficam fora dos diretórios autorizados para escrita. O `r.md` tem o resumo na primeira linha e as linhas `LEI-AKITA` e `OBRA` para uso com `-F`. Certificação pelo Code e pelo Opus [nao verificado]. [r.md](/home/ronald/wt-codex-razao-da-sobra-121013/app/r.md:1) [nao verificado]

```json MUTANTES
[
  {
    "arquivo": "app/colaboradores/services/calendario.py",
    "ancora": "    return agora if agora is not None else timezone.now()",
    "troca": "    return timezone.now()"
  }
]
```

## 03/12 15:34 · sessao 4ba32d32e51c · RAMO2-HERANCA-VAO · leitura · origem=Code

**RESUMO** — Rascunho para `r.md` com a foto de reversão de 11/2026 de todas as empresas de `juliani`, o lançamento destacado com SHA-256 e a comparação do TXT vigente antes e depois do apply. [bin/sonda_leitura.sh:239] [app/docs/RELATO.md:344] [app/folha/export.py:677]

O model usado pelo recálculo é `FechamentoMensal`. A sonda lê os 24 campos numéricos de `RUBRICAS` diretamente do gravado. Na linha `EMPRESA`, `periodo_fechado_id` identifica o registro do período, quando existe, e `status` é o marco da competência. Cada linha `COLAB` traz o ID do colaborador e o seu fechamento mensal, com `fechamento_id=null` se ainda não houver registro. [app/ponto/models.py:401] [app/ponto/models.py:923] [app/ponto/models.py:952] [app/ponto/services/fechamento.py:1648] [app/ponto/management/commands/recalcular_fechamento.py:54]

- `horas_trabalhadas`, `horas_noturnas`, `horas_extras`, `horas_extras_50`, `horas_extras_50_noturna`, `horas_extras_100`, `horas_extras_100_feriado`, `horas_extras_100_noturna`, `horas_folga_trabalhada`, `horas_atraso`, `horas_saida_antecipada`, `horas_falta`, `horas_intra_indenizada`. [app/ponto/models.py:415–431] [app/ponto/services/fechamento.py:1263–1275]
- `turnos_abertos`, `minutos_previstos`, `dias_incertos`, `minutos_abonados`, `minutos_realizados`, `dias_previstos`. [app/ponto/models.py:432–449] [app/ponto/services/fechamento.py:1276–1286]
- `semanas_dsr_ok`, `semanas_dsr_perdido`, `horas_reflexo_dsr`, `saldo_banco_horas`, `inconsistencias`. [app/ponto/models.py:468–472] [app/ponto/services/fechamento.py:1277–1281]

`logs/RAMO2-HERANCA-VAO/reversao/snap.py` usa o schema selecionado pelo wrapper e faz a foto em uma transação `REPEATABLE READ, READ ONLY`. A consulta percorre todos os IDs de empresa e de colaborador em ordem crescente. Os `Decimal` saem como texto, preservando as casas decimais. [bin/sonda_leitura.sh:239] [app/chamados/tests/cef_c3_sonda.py:21] [app/colaboradores/models.py:40] [app/colaboradores/models.py:321] [app/ponto/models.py:415]

```python SNAP
import json

from django.db import connection, transaction
from django.db.models import F

from colaboradores.models import Colaborador, Empresa
from folha.export import competencia_entregue, hash_do_txt
from ponto.management.commands.recalcular_fechamento import RUBRICAS
from ponto.models import FechamentoMensal, PeriodoFechado
from ponto.services.fechamento import marcos_da_competencia


MES = 11
ANO = 2026


def emitir(tipo, **dados):
    print(tipo, json.dumps(dados, sort_keys=True, default=str))


if connection.schema_name != "juliani" or connection.settings_dict["NAME"] != "saas_hasner":
    raise RuntimeError("A sonda exige o schema juliani no banco saas_hasner.")

with transaction.atomic(), connection.cursor() as cursor:
    cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
    emitir("SNAP", schema="juliani", mes=MES, ano=ANO)

    empresas = Empresa.objects.order_by("pk").values_list("pk", flat=True)
    for empresa_id in empresas:
        periodo_id = (
            PeriodoFechado.objects.filter(empresa_id=empresa_id, mes=MES, ano=ANO)
            .values_list("pk", flat=True)
            .first()
        )
        marcos = marcos_da_competencia(empresa_id, MES, ANO)
        vigente = competencia_entregue(empresa_id, MES, ANO, registro=True)

        emitir(
            "EMPRESA",
            empresa_id=empresa_id,
            periodo_fechado_id=periodo_id,
            status=marcos["marco"],
            trancada=marcos["trancada"],
        )
        emitir(
            "TXT",
            empresa_id=empresa_id,
            exportada="sim" if vigente is not None else "nao",
            exportacao_id=vigente.pk if vigente is not None else None,
            hash_sha256=vigente.hash_sha256 if vigente is not None else None,
            sha256_conteudo=hash_do_txt(vigente.conteudo) if vigente is not None else None,
        )

        fechamentos = FechamentoMensal.objects.filter(
            colaborador__empresa_id=empresa_id, mes=MES, ano=ANO
        ).order_by("colaborador_id").values(
            "colaborador_id", "status", *RUBRICAS, fechamento_id=F("pk")
        )
        por_colaborador = {linha["colaborador_id"]: linha for linha in fechamentos}

        colaboradores = (
            Colaborador.objects.filter(empresa_id=empresa_id)
            .order_by("pk")
            .values_list("pk", flat=True)
        )
        for colaborador_id in colaboradores:
            linha = por_colaborador.get(colaborador_id)
            if linha is None:
                linha = {
                    "colaborador_id": colaborador_id,
                    "fechamento_id": None,
                    "status": None,
                }
            emitir("COLAB", empresa_id=empresa_id, **linha)

print("FIM-DA-SONDA")
```

**Lançamento antes do pouso.** A partir da raiz do repo, com `snap.py` no caminho indicado, o bloco destaca a captura e publica `r.rc` ao terminar. `rc=0` passa pela captura, pela conferência da última linha e por `sha256sum -c`. O SHA publicado preserva a foto de referência contra relançamento. Antes do apply, valide novamente com `(cd logs/RAMO2-HERANCA-VAO/reversao && sha256sum -c comp11_antes.sha256)`. [app/docs/RELATO.md:344] [.claude/skills/dinheiro-e-exportacao/SKILL.md:20] [.claude/skills/raias-e-pouso/SKILL.md:59] [bin/tests/test_acorda.sh:75]

```bash LANCA
(
    umask 077
    R="$PWD/logs/RAMO2-HERANCA-VAO/reversao"
    setsid -f bash -euo pipefail -c '
        R=$1
        exec 9<"$R"
        flock -n 9
        if [[ -e "$R/comp11_antes.sha256" ]]; then
            printf "%s\n" "A foto anterior ja tem SHA publicado." >&2 [nao verificado]
            exit 1
        fi

        gravar_rc() {
            rc=$?
            printf "rc=%s %s\n" "$rc" "$(date +%T)" >"$R/r.rc.novo"
            mv -T -- "$R/r.rc.novo" "$R/r.rc"
        }
        trap gravar_rc EXIT

        bash bin/sonda_leitura.sh "$R/snap.py" >"$R/comp11_antes.out"
        test "$(tail -n 1 "$R/comp11_antes.out")" = FIM-DA-SONDA

        cd "$R"
        sha256sum comp11_antes.out >comp11_antes.sha256.novo
        sha256sum -c comp11_antes.sha256.novo
        mv -T -- comp11_antes.sha256.novo comp11_antes.sha256
    ' bash "$R" </dev/null >>"$R/lanca.out" 2>&1
)
```

**Prova depois do apply.** Rode o mesmo `snap.py` pelo wrapper e capture `comp11_depois.out`. Com as duas capturas bem-sucedidas e terminadas em `FIM-DA-SONDA`, compare todas as linhas `^TXT ` de `comp11_antes.out` e `comp11_depois.out` por `empresa_id`. Para cada empresa exportada, a linha deve manter `exportada="sim"`, o mesmo `exportacao_id` e os mesmos dois hashes. Em cada captura, `hash_sha256` deve ser igual a `sha256_conteudo`. Isso verifica a identidade do registro vigente e o conteúdo guardado do TXT. Se todas as linhas trouxerem `exportada="nao"` nos dois lados, o resultado é ausência de TXT vigente nas duas fotos de 11/2026. [bin/sonda_leitura.sh:239–243] [app/folha/export.py:677–699] [app/folha/models.py:83–86] [app/folha/models.py:174–186] [app/folha/export.py:568–579]

A entrega é o rascunho acima. A execução, o estado atual por empresa e o resultado pós-apply estão [nao verificado].

## 03/12 15:34 · sessao 938aa7538940 · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 03/12 15:31 · sessao 5327f6320301 · INSTRUMENTO-SO-COM-EFEITO · leitura · origem=Code

RESUMO — 20 linhas auditadas: **9 COM EFEITO**, **8 NO AR SEM EFEITO**, **2 SEM CHAMADOR**, **1 [nao verificado]**. Completude do censo [nao verificado]. `anexo2.txt §§1–3`

| obra | pouso | arquivo | chamador | efeito (arquivo:linha hora) | veredito | [nao verificado]
|---|---|---|---|---|---|
| PAR-RELAMPAGO-A-LISTA-DO-ADMIN — cron | `e216b756a`, 26/11 12:49 pelo RELATO. `app/docs/RELATO.md:973` | `app/config/crons.py:605`, `app/ponto/management/commands/detectar_par_relampago.py:214` | **Nenhum para a forma pousada.** O crontab das 06:26 ainda passa `--retratar`, opção retirada do comando. `anexo2.txt §2`, `app/docs/RELATO.md:973`, `app/ponto/management/commands/detectar_par_relampago.py:214` | A execução válida imprime `APPLY` na linha 277. `logs/par_relampago.log` tem 248 linhas e mtime 03/12 06:26. Execução válida e primeira/última entrada [nao verificado]. `anexo2.txt §3` | **SEM CHAMADOR** |
| CODEX-3-JA | `f69a1cebf`, 26/11, já no main às 16:26. Hora Git [nao verificado]. `app/docs/PROMPTS.md:3058`, `app/docs/RELATO.md:869`, `app/docs/RELATO.md:895` | `bin/codex_vagas.conf`, `bin/codex_admissao.py:54`, `bin/codex_pergunta.sh:542` | Sessão via `app/docs/MODO-CHAT-CODEX.md:24`; wrapper lê a configuração e chama a admissão em `bin/codex_pergunta.sh:542`, `:609`. O teto atual é 4. `bin/codex_vagas.conf:1` | Vaga 3 em uso em 26/11 17:48; três admissões observadas em 29/11 17:37. `app/docs/RELATO.md:841`, `:18009`. Escrita em `logs/codex/vagas.log` e `logs/vagas/vaga.k.json` em `bin/codex_pergunta.sh:587`, `:662`, `:664`. Extremos [nao verificado], agregados no `anexo2.txt §3`. | **COM EFEITO** |
| CLEAR-NAO-PARA-A-NOITE v4b | `b4798cbf4`, 26/11 18:54. `anexo2.txt §1` | `bin/hook_stop_fila1.py:1370`, `bin/orcamento_contexto.py:95` | Stop. `.claude/settings.json:9`, `anexo2.txt §2` | `CLEAR-NOITE` é escrito em `logs/sessao/orcamento.log`. `bin/hook_stop_fila1.py:1131`, `:1396`, `:1403`. Aviso observado em 28/11 16:18 e sessão seguindo a fila em 02/12 18:05. `app/docs/RELATO.md:687`, `:68`. Último carimbo geral 03/12 15:21:57; extremos de `CLEAR-NOITE` [nao verificado]. `anexo2.txt §3` | **COM EFEITO** |
| VIGIA-DISCO v3 | `c335fc504`, 26/11 18:55. `anexo2.txt §1` | `bin/disco_estado.py`, `bin/retencao_disco.py`, `bin/relato.sh:44` | `hasner-relato.timer` → serviço → `bin/relato.sh:44` e `:46`. `anexo2.txt §2`, `bin/hasner-relato.service:15` | Em 03/12, mtime 15:19 de `logs/disco/df.tsv` (1.319 linhas), `retencao.tsv` (1.386) e `linha.md`; `consumidores.tsv` às 14:26. Escritores `bin/disco_estado.py:216`, `:254`, `:352`, `bin/retencao_disco.py:490`. Primeira/última hora de entrada e volume removido [nao verificado]. `anexo2.txt §3` | **COM EFEITO** |
| SUITE-ROTEIA-PARA-PISTA | `b0cf0c2cd`, 26/11 19:35. `anexo2.txt §1`, `app/docs/RELATO.md:15027` | `bin/suite.sh:459` | `bin/volta_intermediaria.sh:33` chama `--volta`. | Pedido e recibo de suite em `bin/suite.sh:464`, `:471`, `:514`; saída capturada em `$OUT.log` por `bin/volta_intermediaria.sh:48`. Sem efeito elegível demonstrado além das rodadas de teste. Primeira/última entrada do arquivo do chamador [nao verificado]. `anexo2.txt §3` | **NO AR SEM EFEITO** |
| AGENTE-NO-MODELO-NA-FONTE v6 | `78cb8aee4`, 26/11 20:29. `anexo2.txt §1`, `app/docs/RELATO.md:15037` | `bin/disjuntor.py:2739`, `CLAUDE.md`. `app/docs/RELATO.md:816` | PreToolUse. `.claude/settings.json:68`, `anexo2.txt §2` | `logs/sessao/disjuntor.log` recebe `NEGOU`. `bin/disjuntor.py:213`, `:3178`. Cópia raspada de `NEGOU POLLING` em 26/11 21:38:10 e 03/12 15:09:15. `app/docs/RELATO.md:12359`, `:11733`. O último horário coincide com o último carimbo geral do anexo; linhas privadas [nao verificado]. `anexo2.txt §3` | **COM EFEITO** |
| SUITE-ROTEIA-F2 | `a6e4ed534`, 26/11 20:59. `anexo2.txt §1`, `app/docs/RELATO.md:15058` | `bin/suite.sh:519` | Sessão, inteira com `--dir` e motivo `pre-opus`. `.claude/skills/suite-e-pistas/SKILL.md:12`, `bin/suite.sh:521`, `app/docs/RELATO.md:17811` | Recibo de teste via stdout em `bin/suite.sh:513`. Rodada posterior documentada em 29/11 12:31. `app/docs/RELATO.md:17840`. Sem efeito elegível demonstrado; primeira/última entrada de trilha [nao verificado]. `anexo2.txt §3` | **NO AR SEM EFEITO** |
| V6-LISTA-ORFAS | `123713978`, 26/11 21:45 pelo RELATO. `app/docs/RELATO.md:15095`, `app/docs/BACKLOG.md:2328` | `bin/rc_sem_colher.py`, `bin/disjuntor.py:2772` | Espera única da sessão. `bin/disjuntor.py:2772`, `app/docs/RELATO.md:15062` | Sem trilha persistente própria. O juiz imprime `RC SEM COLHER` e devolve o status à espera. `bin/rc_sem_colher.py:454`, `:463`, `bin/disjuntor.py:2772` | **NO AR SEM EFEITO** |
| CODEX-CONSTROI-MOTOR — guarda `p_teste` | `279aac944`, 28/11 00:25 pelo RELATO. `app/docs/BACKLOG.md:2330`, `app/docs/RELATO.md:16053` | `bin/codex_pergunta.sh`, `bin/disjuntor.py`, `CLAUDE.md`. `app/docs/RELATO.md:15948` | **Nenhum para `p_teste` no HEAD.** A fase 1 do wrapper retirou a guarda. `bin/disjuntor.py:2766`, `:2834` | Efeito isolado de 28/11 00:25 até a substituição às 23:33 [nao verificado]. As trilhas atuais do wrapper são partilhadas. `app/docs/RELATO.md:16849`, `bin/codex_pergunta.sh:709`, `anexo2.txt §3` | **SEM CHAMADOR** |
| CUSTO-DE-COORDENACAO F1 v8 | `824500282`, 28/11, entre o rearme às 15:26:20 e a conferência às 15:47. Hora Git [nao verificado]. `app/docs/RELATO.md:744`, `:16533` | `bin/disjuntor.py`, `bin/hook_stop_fila1.py`, `bin/mao_unica.py`. `app/docs/BACKLOG.md:2336`, `app/docs/RELATO.md:16533` | PreToolUse, Stop e guarda de merge. `.claude/settings.json:9`, `:68`, `bin/commit_msg.sh:39`, `bin/disjuntor.py:1885` | Negativas de CENSO em 28/11 16:43:28 e 03/12 15:07:00 na cópia raspada. `app/docs/RELATO.md:12149`, `:11737`. Escrita em `logs/sessao/disjuntor.log` por `bin/disjuntor.py:213`, `:3178`, `:3603`. Extremos privados [nao verificado]. `anexo2.txt §3` | **COM EFEITO** |
| PISTA3-NA-ESTEIRA — ROTA-PISTA3, host fixo | `b836e7d63` associado à rota viva; troca registrada em 28/11 16:29. Hora Git [nao verificado]. `app/docs/RELATO.md:77`, `:16555` | `bin/suite.sh:360`, `:397`, `:478` | `bin/volta_intermediaria.sh:33` e sessão. `app/docs/RELATO.md:102` | Três pedidos encaminhados à pista3 em 03/12 14:47, todos de suite ou mutantes. `app/docs/RELATO.md:102`. `bin/suite.sh:471` imprime a rota. Sem efeito elegível demonstrado; extremos do arquivo do chamador [nao verificado]. `anexo2.txt §3` | **NO AR SEM EFEITO** |
| clear_auto — CUSTO F5(d) | Host, em uso documentado em 28/11 21:23. Commit e hora Git do script/timer [nao verificado]. `app/docs/PROMPTS.md:3275`, `app/docs/RELATO.md:687` | `~/clear_auto.py`, `clear-auto.timer`, `clear-auto.service`. `app/docs/PROMPTS.md:3275`, `anexo2.txt §2` | Timer → serviço, último acionamento em 03/12 15:22:12. `ExecStart` instalado [nao verificado]. `anexo2.txt §2` | Clears atribuídos ao automático em 28/11 21:23 e 03/12 04:59 no RELATO. `app/docs/RELATO.md:687`, `:47`. `logs/sessao/ultimo_clear.json` tem carimbo 03/12 15:21:22 e é gravado pelo SessionStart de `clear` ou `compact`. Escritor e extremos da trilha do serviço externo [nao verificado]. `.claude/settings.json:44`, `:57`, `bin/marco_de_clear.py:59`, `anexo2.txt §3` | **[nao verificado]** |
| CODEX-FAZ-TUDO-WRAPPER fase 1 | `c833c0c83`, 28/11 23:33 pelo RELATO. `app/docs/RELATO.md:16849` | `bin/codex_pergunta.sh`, `bin/disjuntor.py`. `app/docs/RELATO.md:16676` | Sessão via `lanca.sh` da obra. `app/docs/MODO-CHAT-CODEX.md:24` | Abertura do construtor em obra real às 01:03 de 29/11 e nova volta de construção às 01:19. `app/docs/RELATO.md:16863`, `:16869`. `logs/codex/chamadas.log` recebe início e fim em `bin/codex_pergunta.sh:729`, `:772`. Extremos [nao verificado], agregado no `anexo2.txt §3`. | **COM EFEITO** |
| CODEX-FAZ-TUDO-WRAPPER-2 | `c8fe9d364`, 29/11 14:13 pelo kit. `app/docs/KIT-EMERGENCIA.md:32` | `bin/codex_pergunta.sh:282`, `bin/disjuntor.py:2029`, `bin/commit_msg.sh:39` | Sessão via `lanca.sh` e hook de merge. `app/docs/MODO-CHAT-CODEX.md:24`, `bin/hooks.sh:73`, `bin/commit_msg.sh:39` | Recusa de merge por APROVA-DIFF às 14:21 de 29/11 e recusa de construção por JUIZ-FECHADA às 14:39, repetida noutra obra em 30/11 00:41. `app/docs/RELATO.md:17903`, `:17919`, `:17227`. O wrapper grava `.inventario` e `.recusa` em `bin/codex_pergunta.sh:1019`, `:1024`. Linhas e extremos dos arquivos por obra [nao verificado]. `anexo2.txt §3` | **COM EFEITO** |
| N-PELA-MEDIDA | `4c9321cdc`, 30/11 00:35 pelo kit; deploy registrado às 00:36. `app/docs/KIT-EMERGENCIA.md:35`, `app/docs/RELATO.md:17221` | `bin/codex_pergunta.sh:636`, `bin/codex_health.sh`, `bin/codex_admissao.py`, `bin/codex_vagas.conf:1` | Wrapper chama a admissão e a sonda de saúde. `bin/codex_pergunta.sh:609`, `:636`, `bin/codex_health.sh:11` | Recusa pela nova comparação de latência em 30/11 00:36; primeira rajada com vaga 4 às 00:40 e 4/4 às 00:41. `app/docs/RELATO.md:17220`, `:17224`, `:17226`. Escrita de `logs/codex/vagas.log` e `logs/vagas/vaga.k.json` em `bin/codex_pergunta.sh:662`, `:664`. Extremos [nao verificado], agregados no `anexo2.txt §3`. | **COM EFEITO** |
| CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA c6 | `fd34afb9d`, 30/11 00:48. `anexo2.txt §1`, `app/docs/RELATO.md:17233` | `bin/rc_sem_colher.py`, `bin/hook_stop_fila1.py`. `app/docs/RELATO.md:17130`, `app/docs/BACKLOG.md:2334` | Espera única e Stop. `bin/disjuntor.py:2772`, `.claude/settings.json:9` | `OBRA OCIOSA` chegou à sessão por stdout, com ocorrência documentada em 30/11 02:14. `bin/rc_sem_colher.py:460`, `app/docs/RELATO.md:17343`. Sem trilha própria do despertar. O Stop escreve trilha compartilhada; ocorrências específicas da prova de PID [nao verificado]. `bin/hook_stop_fila1.py:47`, `:1827`, `anexo2.txt §3` | **NO AR SEM EFEITO** |
| CLAUDE-MD-ENXUTO-2 | `f10f329c0`, 02/12 21:50 pelo RELATO; marco documental `b83e72304` às 21:51. `app/docs/RELATO.md:474`, `app/docs/TICKETS.md:801` | `CLAUDE.md`, `.claude/skills/*/SKILL.md`, selos de preservação. `app/docs/RELATO.md:508`, `CLAUDE.md:114`, `bin/tests/test_claude_md_regras_preservadas.sh:26` | `hasner-relato.service` chama o publicador que lê `CLAUDE.md`. Carregamento efetivo das skills por sessão [nao verificado]. `bin/hasner-relato.service:15`, `bin/relato.sh:142`, `anexo2.txt §2` | Sem trilha própria de carregamento ou consumo. O publicador usa o repositório de destino e o anexo registra `logs/codex_estado/relato.lock` vazio às 15:16. Publicação da revisão e medida posterior de consumo [nao verificado]. `bin/relato.sh:27`, `:156`, `:158`, `anexo2.txt §3` | **NO AR SEM EFEITO** |
| B3-SOLTA | `ba5074c67`, 02/12, no main às 22:37; deploy verde às 23:46:57. Hora Git [nao verificado]. `app/docs/RELATO.md:444`, `:446`, `:410` | `bin/disjuntor.py`, `bin/hook_stop_fila1.py`, `.claude/skills/paradas-e-avais/SKILL.md`. `app/docs/RELATO.md:465`, `:449` | PreToolUse, Stop e guarda de merge; rearme pelo terminal. `.claude/settings.json:9`, `:68`, `bin/commit_msg.sh:39`, `bin/disjuntor.py:3662` | Rearmes manuais documentados em 03/12 00:55. `app/docs/RELATO.md:53`. Escritor de `REARMA` em `bin/disjuntor.py:1691`, com atualização do RELATO em `:1639`. Primeira/última linha em `logs/sessao/disjuntor.log` e liberação automática `LIBERA (erro-bobo)` [nao verificado]. `bin/disjuntor.py:1412`, `anexo2.txt §3` | **COM EFEITO** |
| DASHBOARD-V2-ROTULO-A-MAO | `cd4f90648`, 03/12 02:33, revertido por `f5381f8e2`; re-pouso `cf4ddbd76` com deploy 02:45. Hora Git do re-pouso [nao verificado]. `app/docs/RELATO.md:18193`, `:18198`, `:18218`, `app/docs/BACKLOG.md:1971` | `app/core/views.py:253`, `app/templates/core/dashboard_colaborador_v2.html:79` | Rota HTTP do dashboard. `app/core/urls.py:17`, `app/core/views.py:274` | A view entrega o rótulo ao template na resposta HTTP. Sem trilha própria de render; smoke após o deploy [nao verificado]. O histórico de deploy registra a publicação. `app/core/views.py:255`, `:271`, `app/templates/core/dashboard_colaborador_v2.html:80`, `bin/deploy.sh:442`, `app/docs/RELATO.md:42` | **NO AR SEM EFEITO** |
| CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA — fatia 2 | `01987fb8b`, 03/12 14:56 pelo RELATO. `app/docs/RELATO.md:91`, `app/docs/BACKLOG.md:2338` | `bin/acorda.py:45`, `bin/pausar.sh:34` | A sessão chamou `--uma-vez` antes da espera, com rc 0, registrado às 15:20. A espera em código ainda chama apenas `rc_sem_colher.py`; o cron de `~/despertador/acorda_code.sh` é outro instrumento. `app/docs/RELATO.md:87`, `bin/disjuntor.py:2772`, `app/docs/BACKLOG.md:2359` | **Sem disparo.** `logs/acorda/disparos.tsv` tem 0 linhas, mtime 03/12 15:18. O código abre a trilha na linha 62 e grava `RESERVADO` e `LANCADO` nas linhas 84 e 90. Primeira e última entradas inexistentes na captura. `bin/acorda.py:47`, `anexo2.txt §3` | **NO AR SEM EFEITO** |

### Sem efeito — fatia na própria obra

- **PAR-RELAMPAGO-A-LISTA-DO-ADMIN** — acertar a chamada do cron das 06:26 e registrar a primeira execução válida da lavra. `app/config/crons.py:605`, `app/docs/RELATO.md:973`
- **SUITE-ROTEIA-PARA-PISTA**, **SUITE-ROTEIA-F2** e **PISTA3-NA-ESTEIRA / ROTA-PISTA3** — colher o recibo do encaminhamento de uma obra real, com arquivo, linha e hora. A fatia ROTA-PISTA-PRIMEIRO já pede recibo da próxima inteira de pouso. `bin/suite.sh:471`, `bin/volta_intermediaria.sh:48`, `app/docs/BACKLOG.md:2272`
- **V6-LISTA-ORFAS** e **ACORDA c6** — registrar na própria espera um despertar real com obra, motivo e hora, seguindo a prova que o juiz já devolve à sessão. `bin/disjuntor.py:2772`, `bin/rc_sem_colher.py:454`, `:460`, `app/docs/BACKLOG.md:2274`
- **CLAUDE-MD-ENXUTO-2** — fechar a medida de consumo pós-pouso da própria cura. A base anterior está registrada. `app/docs/RELATO.md:542`, `:17631`
- **DASHBOARD-V2-ROTULO-A-MAO** — colher o smoke do cartão após o re-pouso e registrar a observação do rótulo na rota viva. `app/docs/RELATO.md:42`, `:18218`, `app/templates/core/dashboard_colaborador_v2.html:80`
- **ACORDA fatia 2** — **ACORDA-LIGA**, já registrada. A sessão chamou o script e armou quatro planos; falta a primeira linha de lançamento de obra real em `logs/acorda/disparos.tsv`. `app/docs/BACKLOG.md:2273`, `app/docs/RELATO.md:87`, `:89`, `anexo2.txt §3`

As horas estão em UTC−3. Onde o anexo §1 tem cabeçalho de commit, usei sua hora; nas demais linhas, identifiquei a hora documental. A cópia não tem `.git`, `logs/` ou o arquivo da r1 [nao verificado diretamente no host]. A seção 1 perdeu cabeçalhos de vários blocos, e a seção 3 agrega `logs/codex`, `logs/fim` e `logs/vagas`. Por isso, os totais cobrem as linhas acima e os extremos privados marcados ficam em aberto. `anexo2.txt §§1–3`

O pouso do restante de **PISTA3-NA-ESTEIRA**, de **PISTA3-CHROMIUM-SAI**, de **CUSTO F4** e de **CRON-NAO-CABE-SOMBRA-87-MIN** está [nao verificado]; os registros disponíveis ainda mostram rodadas de pouso, verificação, cópia ou lançamento recusado. Os marcos `25e4a4475` e `bd55d2d1f` são rotulados como docs no anexo, e `2bdf699ce` e `93e305860` estão documentados como alterações de selo. Os blocos sem cabeçalho deixam [nao verificado] o vínculo de alterações adicionais em `bin/`, `.claude/` e `app/config/crons.py` com outros pousos. `app/docs/RELATO.md:83`, `:18324`, `:16387`, `:18315`, `:15018`, `:16061`, `anexo2.txt §1`

## 03/12 15:30 · sessao 47a59a51d800 · - · - · origem=Ronald (tmux)

- **CODEX-3-JA** — `f69a1cebf`, 26/11 entre 14:30 e 16:26, hora Git [nao verificado]. O wrapper lê a configuração e chama `codex_admissao.py`. A vaga 3 foi ocupada às 17:48, com registro em `app/docs/RELATO.md:841`. A trilha de vagas é agregada no anexo §3. **COM EFEITO.** `app/docs/PROMPTS.md:3058`, `app/docs/RELATO.md:895`, `bin/codex_pergunta.sh:362-366,542-549,662-664`.

- **AGENTE-NO-MODELO-NA-FONTE v6** — `78cb8aee4`, 26/11 20:29 pelo anexo §1. PreToolUse ativo. A projeção automática registra POLLING de 26/11 21:38:10 a 03/12 15:09:15 e MODELO de 27/11 10:14:28 a 30/11 04:29:10. O último POLLING coincide com o carimbo final de `logs/sessao/disjuntor.log` no anexo §3. Linhas na trilha privada [nao verificado]. **COM EFEITO.** `.claude/settings.json:68`, `bin/disjuntor.py:128,209-215,272-314,3178-3181`, `app/docs/RELATO.md:11733,11893,12321,12359`.

- **PAR-RELAMPAGO-A-LISTA-DO-ADMIN** — `e216b756a`, 26/11 12:49 no RELATO. O cron vivo da sonda conserva `--retratar`, opção retirada do comando na cópia. A saída normal da lavra vai para `logs/par_relampago.log`, mtime 03/12 06:26, 248 linhas e sem carimbos no anexo §3. O conteúdo do log e a existência de outra execução da nova lavra ficam [nao verificado]. **NO AR SEM EFEITO** pelo chamador apresentado. `app/docs/RELATO.md:973`, `app/config/crons.py:605`, `app/ponto/management/commands/detectar_par_relampago.py:214-220,274-277`.

- **CODEX-CONSTROI-MOTOR** — `279aac944`, 28/11 00:25. `bin/codex_pergunta.sh`, `bin/disjuntor.py`. O RELATO documenta a trava de testes da CCM Opção A em uso. A escrita de motor/models continuou bloqueada antes do próximo pouso, segundo o RELATO. Primeira/última linha atribuível à trava de teste particular da CCM [nao verificado]. `app/docs/BACKLOG.md:2330`, `app/docs/RELATO.md:15948,16053,16592-16593,16677-16679`.

- **CUSTO-DE-COORDENACAO F1 v8** — `824500282`, 28/11 após 15:26:20 e até 15:47, hora Git [nao verificado]. PreToolUse, Stop, commit-msg e `codex_pergunta.sh --censo`. A recusa de merge da C7 pelo B3 aparece às 18:03 no RELATO do dia 28. O CENSO do VIGIA-ORFAS foi fechado e a obra relançada às 14:28 de 29/11. Linhas na trilha privada [nao verificado]. **COM EFEITO.** `app/docs/RELATO.md:695,744,16533,17912`, `.claude/settings.json:9,68`, `bin/commit_msg.sh:39`, `bin/codex_pergunta.sh:584`, `bin/disjuntor.py:209-215,2687-2690,3054-3058,3594-3607`. F4 ficou em cópia segundo `app/docs/RELATO.md:16303,16387`.

- **CODEX-FAZ-TUDO-WRAPPER fase 1** — `c833c0c83`, 28/11 23:33. Chamador operacional `lanca.sh` por obra, descrito em `app/docs/MODO-CHAT-CODEX.md:24-30`. Em 29/11, o construtor de E4D c5 abriu às 01:03 e concluiu às 01:10 com 11 testes, tipo de escrita liberado na fase 1. O anexo §3 agrega o log de chamadas. **COM EFEITO.** `app/docs/RELATO.md:16849,16863,16866`, `bin/codex_pergunta.sh:259-263,729-735,976-978,1023-1026`.

- **CODEX-FAZ-TUDO-WRAPPER-2** — `c8fe9d364`, 29/11 14:13. Chamadores `lanca.sh` e `bin/commit_msg.sh:39`. O primeiro efeito identificado foi a recusa APROVA-DIFF às 14:21 de 29/11. A lista fechada barrou o construtor às 14:39 de 29/11 e 00:41 de 30/11, último exemplo localizado. Arquivos/linhas privadas [nao verificado]. **COM EFEITO.** `app/docs/KIT-EMERGENCIA.md:32`, `app/docs/RELATO.md:17903,17919,17227`, `bin/disjuntor.py:2029-2069`, `bin/codex_pergunta.sh:1019,1023-1026,1038`. CODEX-ALIVIA-1 foi absorvida neste pouso. `app/docs/RELATO.md:17283`.

- **N-PELA-MEDIDA** — `4c9321cdc`, 30/11 00:35 pelo KIT, pouso/deploy relatado às 00:36. `bin/codex_pergunta.sh:545,609,636` chama `codex_admissao.py` e `codex_health.sh`. A primeira recusa documentada pelo novo p95 foi às 00:36. A quarta vaga abriu às 00:40 e houve 4/4 ocupadas às 00:41. Trilhas `logs/codex/vagas.log` e `logs/vagas/vaga.k.json`, agregadas no anexo §3. **COM EFEITO.** `app/docs/KIT-EMERGENCIA.md:35`, `app/docs/RELATO.md:17220-17226`, `bin/codex_admissao.py:54,97`, `bin/codex_vagas.conf:1`, `bin/codex_pergunta.sh:362-366,443,500,587,662-664`, `bin/codex_health.sh:11-13`.

- **B3-SOLTA** — `ba5074c67`, 02/12 entre 22:34 e 22:37 no `main`, deploy às 23:46:57, hora Git [nao verificado]. Stop, PreToolUse e commit-msg. O RELATO documenta três rearmes por Ronald em 03/12 00:55. `logs/sessao/disjuntor.log` vai até 15:09:15 e o estado tem mtime 15:22, anexo §3. O evento `LIBERA B3 (erro-bobo)` automático e a atribuição do `orcamento.log` ao PreToolUse ficam [nao verificado]. `app/docs/RELATO.md:53,410,444-446`, `.claude/settings.json:9,68`, `bin/hook_stop_fila1.py:1567,1625`, `bin/commit_msg.sh:39`, `bin/disjuntor.py:386-388,1407-1413,1450-1453,1635-1639,1687-1694,3154,3183`.

## 03/12 15:29 · sessao b8cb20542586 · - · - · origem=Ronald (tmux)

- ACORDA fatia 2 pousou em `01987fb8b`, 03/12 14:56. A primeira chamada operacional documentada foi pela sessão antes da espera única, registrada às 15:20 com rc 0 e sem disparo. `logs/acorda/disparos.tsv` tinha 0 linhas às 15:23, com mtime 15:18. **NO AR SEM EFEITO** se a chamada comprovada pela sessão conta como chamador. A chamada automática em código permanece [nao verificado]. `app/docs/RELATO.md:87`, `app/docs/RELATO.md:91`, `bin/acorda.py:47`, `bin/acorda.py:62`, `bin/disjuntor.py:2772`, anexo §3.
- B3-SOLTA entrou em `ba5074c67` em 02/12, registrada no main às 22:37 e com deploy verde às 23:46. O evento automático exige `LIBERA ... (erro-bobo)` na trilha compartilhada. O anexo dá o último carimbo global, 03/12 15:09:15, e omite a ocorrência específica [nao verificado]. O rearme manual é outro ramo, com evidência documentada às 09:55 do dia 03/12. `app/docs/RELATO.md:444`, `app/docs/RELATO.md:410`, `app/docs/RELATO.md:286`, `bin/disjuntor.py:1412`, `bin/disjuntor.py:1453`, `bin/disjuntor.py:1689`, `.claude/settings.json:68`, `bin/commit_msg.sh:39`, anexo §3.
- CLAUDE-MD-ENXUTO-2 `f10f329c0` em 02/12 21:50. O marco documental `b83e72304` registra o pouso às 21:51. Alterações descritas como redistribuição do texto a skills e selos. Escritor operacional da fatia [nao verificado]. `app/docs/RELATO.md:474`, `app/docs/TICKETS.md:801`, `CLAUDE.md:114`, `bin/tests/test_claude_md_regras_preservadas.sh:26`.
- DASHBOARD-V2-ROTULO-A-MAO `cd4f90648` 03/12 02:33, revertido em `f5381f8e2`. Re-pouso `cf4ddbd76` com deploy verde 02:45. Hora do commit do re-pouso [nao verificado]. A view e o template geram resposta HTTP. Escrita própria em `logs/` e smoke real [nao verificado]. `app/docs/RELATO.md:18193`, `app/docs/RELATO.md:18197`, `app/docs/RELATO.md:18218`, `app/docs/BACKLOG.md:1971`, `app/core/urls.py:17`, `app/core/views.py:253`, `app/core/views.py:275`, `app/templates/core/dashboard_colaborador_v2.html:80`.
- ROTA-PISTA3 `b836e7d63`, aval 28/11 16:25 e mudança registrada 16:29. Hora de git [nao verificado]. Uso operacional documentado em 03/12 14:47. `bin/suite.sh` imprime o recibo no stdout, e `bin/volta_intermediaria.sh` tem redirecionamento para o arquivo do chamador. Primeira e última entradas em arquivo de `logs/` [nao verificado]. As demais fatias PISTA3-NA-ESTEIRA, PISTA3-CHROMIUM-SAI e PISTA3-CACHE-NAO-E-FONTE figuram em cópia, na rodada de pouso ou aguardando pré-requisito. Pouso no main [nao verificado]. `app/docs/PROMPTS.md:3253`, `app/docs/RELATO.md:77`, `app/docs/RELATO.md:16555`, `app/docs/RELATO.md:102`, `app/docs/RELATO.md:11`, `app/docs/RELATO.md:15`, `app/docs/RELATO.md:73`, `bin/suite.sh:471`, `bin/suite.sh:513`, `bin/volta_intermediaria.sh:33`, `bin/volta_intermediaria.sh:48`.
- `clear_auto` rodava conforme o aval de 28/11 21:25, pelo `~/clear_auto.py` e pelo timer do host. O marco do push3 tinha `e619a68f3` publicado às 21:19. Commit do script, `ExecStart` instalado e escritor da trilha do próprio timer [nao verificado]. O RELATO atribui clears ao timer, incluindo 28/11 21:23 e 03/12 04:59. `logs/sessao/ultimo_clear.json` é escrito pelo hook `SessionStart` em `clear` ou `compact`, e o anexo registra 03/12 15:21:22 sem o campo de origem. `app/docs/PROMPTS.md:3275`, `app/docs/RELATO.md:16788`, `app/docs/RELATO.md:687`, `app/docs/RELATO.md:47`, `.claude/settings.json:44`, `.claude/settings.json:57`, `bin/marco_de_clear.py:32`, `bin/marco_de_clear.py:59`, anexo §§2–3.
- Pousos complementares recuperados da documentação. V6-LISTA-ORFAS `123713978` 26/11 21:45, `app/docs/RELATO.md:15095`. CODEX-CONSTROI-MOTOR `279aac944` 28/11 00:25, `app/docs/BACKLOG.md:2330`. CUSTO F1 v8 `824500282` 28/11 entre 15:26:20 e 15:47, hora de git [nao verificado], `app/docs/RELATO.md:744`, `app/docs/RELATO.md:16533`. CODEX-FAZ-TUDO-WRAPPER fase 1 `c833c0c83` 28/11 23:33, `app/docs/RELATO.md:16849`. Fase 2 `c8fe9d364` 29/11 14:13, `app/docs/KIT-EMERGENCIA.md:32`. N-PELA-MEDIDA `4c9321cdc` 30/11 00:35, com primeira rajada de 4 vagas documentada às 00:40 e trilhas individuais [nao verificado], `app/docs/KIT-EMERGENCIA.md:35`, `app/docs/RELATO.md:17224`, `bin/codex_pergunta.sh:709`.
- A execução de `git --no-optional-locks log --merges --since=2026-11-26 main` retornou ausência de `.git`. O anexo §1 perdeu cabeçalhos de vários blocos, então a completude do censo permanece [nao verificado].

## 03/12 15:28 · sessao e7d30fc7daa3 · - · - · origem=Ronald (tmux)

- **VIGIA-DISCO v3 — COM EFEITO.** `c335fc504`, 26/11 18:55 UTC−3. `hasner-relato.timer` aciona o serviço listado no `anexo2.txt §2`, cujo `ExecStart` chega a `bin/relato.sh:44-46` por `bin/hasner-relato.service:15`. `logs/disco/df.tsv` e `logs/disco/retencao.tsv` tiveram mtime 03/12 15:19. A foto `logs/disco/linha.md` teve mtime 03/12 15:19 e `consumidores.tsv`, 14:26. A primeira entrada pós-pouso e as horas das entradas estão [nao verificado]. `anexo2.txt §1, §3`, `app/docs/RELATO.md:15017`, `bin/disco_estado.py:210-217,244-255,345-352`, `bin/retencao_disco.py:486-491`.
- **CLEAR-NAO-PARA-A-NOITE v4b — COM EFEITO.** `b4798cbf4`, 26/11 18:54 UTC−3. O Stop chama `bin/hook_stop_fila1.py`, que consulta `janela_ausente` e grava `CLEAR-NOITE` em `logs/sessao/orcamento.log`. O RELATO confirma aviso em 28/11 às 16:18 e atuação do hook em 02/12 às 18:05. A trilha geral tem 1.816 linhas e último carimbo de 03/12 às 15:21:57. Primeira e última linha do tipo `CLEAR-NOITE` [nao verificado]. `anexo2.txt §1-3`, `.claude/settings.json:9`, `bin/orcamento_contexto.py:95`, `bin/hook_stop_fila1.py:1131-1133,1370-1405,1804`, `app/docs/RELATO.md:68,687,714,15016`.
- **clear_auto — [nao verificado] na métrica de trilha.** `~/clear_auto.py` é declarado no aval de 28/11 21:25. O último acionamento de `clear-auto.timer → clear-auto.service` foi em 03/12 às 15:22:12. O RELATO registra clears automáticos em 28/11 às 21:23, 30/11 às 14:43, 02/12 às 21:41 e 03/12 às 04:59. `logs/sessao/ultimo_clear.json` tem carimbo de 03/12 às 15:21:22, mas `marco_de_clear.py` atende tanto `compact` quanto `clear`. Faltam `ExecStart`, código do escritor externo, origem do último marco e SHA/hora Git. `app/docs/PROMPTS.md:3275`, `app/docs/RELATO.md:47,64,604,687,18268`, `anexo2.txt §2-3`, `.claude/settings.json:44,57`, `bin/marco_de_clear.py:44,55-61`.
- **SUITE-ROTEIA-PARA-PISTA — NO AR SEM EFEITO pelo critério de trilha elegível.** `b0cf0c2cd`, 26/11 19:35 UTC−3. `bin/volta_intermediaria.sh:33` chama `bin/suite.sh --volta`. O mecanismo grava Git refs para a suite, envia o pedido e transmite o recibo e o log via stdout. `anexo2.txt §1`, `app/docs/RELATO.md:15027`, `bin/suite.sh:459-471,513-516,521-525`.
- **SUITE-ROTEIA-F2 — NO AR SEM EFEITO se a sessão conta como chamador.** `a6e4ed534`, 26/11 20:59 UTC−3. O comando de sessão `--motivo "pre-opus"` consta na skill e o RELATO documenta uma rodada pós-pouso. A chamada automática específica da inteira com `--dir` ficou [nao verificado]. A rota tem as mesmas saídas de teste da F1. `anexo2.txt §1`, `app/docs/RELATO.md:15058,17811,17840`, `.claude/skills/suite-e-pistas/SKILL.md:12-16`, `bin/suite.sh:459-471,513-525`.
- **ROTA-PISTA3-2811-1625, fatia de host fixo da PISTA3-NA-ESTEIRA — NO AR SEM EFEITO pelo critério de trilha elegível.** `b836e7d63` está associado ao código vivo. Aval de 28/11 às 16:25 e nota de aplicação às 16:29. Hora Git [nao verificado]. Usa os chamadores e saídas da SUITE-ROTEIA. A rota para a inteira de pouso, a escolha de pista por vaga e PISTA3-CHROMIUM-SAI ainda constam em preparação ou verificação. `app/docs/PROMPTS.md:3253,3426`, `app/docs/RELATO.md:77,80,83,145,16555,18324`, `app/docs/BACKLOG.md:2271-2272,2766`, `bin/suite.sh:360,397,401,478,500,519-525`.
- **V6-LISTA-ORFAS — NO AR SEM EFEITO pelo critério de trilha elegível.** `123713978`, 26/11 21:45 pela documentação, hora Git [nao verificado]. A espera de sessão chama `bin/rc_sem_colher.py` via `bin/disjuntor.py:2772-2774`. O juiz lê arquivos e informa à sessão em stdout. `app/docs/BACKLOG.md:2328`, `app/docs/RELATO.md:15061-15065,15095`, `bin/rc_sem_colher.py:442-465`.
- **Cron.** `CRON-15-PRAZO-0412` (`93e305860`, 28/11 00:56 na documentação) alterou a marca de teste em `app/core/tests/marca_cron15.py:27,60`, fora dos instrumentos operacionais pedidos. `CRON-NAO-CABE-SOMBRA-87-MIN` teve lançamento de pouso recusado no registro disponível. `app/docs/RELATO.md:16060-16063,18315`.

## 03/12 15:28 · sessao ea0aec8201f4 · RAZAO-DA-SOBRA · leitura · origem=Code

RESUMO — causa **c18** | sítio `app/colaboradores/services/calendario.py:188–197` | cura: testar o comportamento do relógio na borda em `app/chamados/tests/test_e3_degrau_dono_e_porta.py:647–663`.

1. **Na base `1702efa66`, o teste passa por leitura.** Ele conta chamadas diretas a `timezone.now()` na AST de `contexto_calendario`. A base tem exatamente uma, no ramo `agora is None`. Quando o teste passa `AGORA`, esse ramo fica sem execução e o prólogo devolve `AGORA.date()`. O hunk `@@ -185,12 +185,16 @@` da c18 extrai a expressão para `_instante_do_calendario`, uma função separada. A contagem dentro de `contexto_calendario` cai de `1` para `0`, o `0 != 1` do anexo, antes de o teste executar o prólogo. `app/colaboradores/services/calendario.py:188–193` (base), `:188–197` (c18) e `app/chamados/tests/test_e3_degrau_dono_e_porta.py:650–663`.

2. **A c18 preserva a regra.** O contrato de *Clock Injection* manda ler o relógio uma vez na borda e repassar o instante. No calendário, `agora` recebido dá `hoje` e segue para a grade. Quando `agora` é `None`, o helper lê o relógio uma vez. O detalhe fixado pelo teste é a posição sintática de `timezone.now()` dentro de `contexto_calendario`. A extração aparece também na adaptação da fixture, que carrega o helper real. `app/docs/PLANO-PADROES.md:98–103`, `app/colaboradores/services/calendario.py:188–197` e `:360` (c18), `app/chamados/tests/test_e3_degrau_dono_e_porta.py:653–655` e `app/chamados/tests/e3_lu3_apoio.py:67–68` (c18).

3. **Cura mínima no teste.** Carregar `_instante_do_calendario` real no mesmo ambiente do prólogo e trocar `len(nows) == 1` por duas verificações: com `agora=AGORA`, `localtime` recebe `AGORA` e `now` tem zero chamadas. Sem `agora`, `now` tem uma chamada e `localtime` recebe o instante devolvido. O teste pode manter a guarda AST contra chamadas diretas a `now` depois da atribuição de `hoje`. Trocar só a contagem para zero deixaria o helper ausente do ambiente de execução. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:653–663` e `app/chamados/tests/e3_lu3_apoio.py:67–68` (c18).

## 03/12 15:25 · sessao 9941d56e0005 · ROTA-PISTA-PRIMEIRO · construtor · origem=Code

RESUMO: A rota escolhe a pista por vaga, certifica o pouso no host do aceite e só repete na pista 2 quando o log completo comprova vermelho exclusivo do smoke Chromium. Os dois selos rodaram na cópia com rc 0. [bin/suite.sh:514](/home/ronald/wt-codex-rota-pista-primeiro-150645/bin/suite.sh:514) · [bin/tests/test_suite_rota_pista.sh:735](/home/ronald/wt-codex-rota-pista-primeiro-150645/bin/tests/test_suite_rota_pista.sh:735) · [bin/tests/test_suite_sh.sh:146](/home/ronald/wt-codex-rota-pista-primeiro-150645/bin/tests/test_suite_sh.sh:146) [nao verificado]

| Item | Sítio | Correção | rc observado |
|---|---|---|---|
| (a) | [bin/suite.sh:557](/home/ronald/wt-codex-rota-pista-primeiro-150645/bin/suite.sh:557) | Prioriza vaga na `pista3`, depois vaga na `pista`. Com filas, usa a menor estimativa válida dentro do limite. Sem opção válida, chama a trava da VM. | `0` nas rotas simuladas | [nao verificado]
| (b) | [bin/suite.sh:783](/home/ronald/wt-codex-rota-pista-primeiro-150645/bin/suite.sh:783) | A inteira de pouso com `--dir` e todas as `LABELS` usa a mesma rota, com certificação. | `0` com certificação | [nao verificado]
| (c) | [bin/suite.sh:118](/home/ronald/wt-codex-rota-pista-primeiro-150645/bin/suite.sh:118) · [bin/suite.sh:534](/home/ronald/wt-codex-rota-pista-primeiro-150645/bin/suite.sh:534) · [bin/suite.sh:852](/home/ronald/wt-codex-rota-pista-primeiro-150645/bin/suite.sh:852) | Rota, foto e remedição excluem resíduos pela fonte do `--montagem` e pelo mesmo filtro. O pouso conserva o HEAD e a foto leva a fonte nova. | `0` no pouso, na remedição e na foto | [nao verificado]
| (d) | [bin/suite.sh:503](/home/ronald/wt-codex-rota-pista-primeiro-150645/bin/suite.sh:503) · [bin/suite.sh:638](/home/ronald/wt-codex-rota-pista-primeiro-150645/bin/suite.sh:638) | O aceite registra `host`, `job` e `sha`, inclusive com ID válido e SSH 255. `espera` e `log` usam esse host. | `0` com coleta válida, `71` na falha de transporte | [nao verificado]
| (e) | [bin/suite.sh:748](/home/ronald/wt-codex-rota-pista-primeiro-150645/bin/suite.sh:748) | O mesmo certificador julga o log e o recibo do job em ambas as pistas. Recusa com espera verde encerra a rota em vermelho. | `0` certificado, `1` recusado | [nao verificado]
| (f) | [bin/suite.sh:596](/home/ronald/wt-codex-rota-pista-primeiro-150645/bin/suite.sh:596) · [bin/suite.sh:606](/home/ronald/wt-codex-rota-pista-primeiro-150645/bin/suite.sh:606) | Confronta os detalhes de `FAIL` e `ERROR` do log completo com o resumo. Só o Chromium exclusivo abre novo pedido na pista 2, com o mesmo SHA e seleção. | `0` após repetição verde, `1` no misto ou com detalhe faltante | [nao verificado]

**RED local.** Os mutantes abaixo foram acusados pelo motivo esperado. Pela ordem, eles fazem a fila da pista3 passar na frente da vaga da pista 2, desviam o pouso inteiro para a VM, tratam resíduo como fonte, coletam no host errado, pulam o juiz na pista 2 e liberam a repetição de um vermelho misto. A certificação da entrega cabe ao Code e ao Opus verificador. [bin/tests/test_suite_rota_pista.sh:620](/home/ronald/wt-codex-rota-pista-primeiro-150645/bin/tests/test_suite_rota_pista.sh:620) · [bin/tests/test_suite_rota_pista.sh:703](/home/ronald/wt-codex-rota-pista-primeiro-150645/bin/tests/test_suite_rota_pista.sh:703) [nao verificado]

```json
{
  "mutantes": [
    {
      "nome": "primeira_estimada",
      "arquivo": "bin/suite.sh", [nao verificado]
      "antes": "    if [ \"$vaga\" = 1 ]; then host=$candidato; break; fi",
      "depois": "    host=$candidato; break"
    },
    {
      "nome": "inteira_pouso_na_vm",
      "arquivo": "bin/suite.sh", [nao verificado]
      "antes": "then _RP_POUSO=1; fi",
      "depois": "then _RP_POUSO=0; fi"
    },
    {
      "nome": "residuos_como_fonte",
      "arquivo": "bin/suite.sh", [nao verificado]
      "antes": "  local caminho=\"$1\" alvo",
      "depois": "  local caminho=\"$1\" alvo\n  return 1"
    },
    {
      "nome": "coleta_host_fixo",
      "arquivo": "bin/suite.sh", [nao verificado]
      "antes": "  local host=\"$1\" sha=\"$2\" id=\"$3\"",
      "depois": "  local host=pista3 sha=\"$2\" id=\"$3\""
    },
    {
      "nome": "certifica_so_pista3",
      "arquivo": "bin/suite.sh", [nao verificado]
      "antes": "    local cert_rc cert_saida",
      "depois": "    local cert_rc cert_saida\n    [ \"$host\" != pista ] || return \"$erc\""
    },
    {
      "nome": "chromium_basta_aparecer",
      "arquivo": "bin/suite.sh", [nao verificado]
      "antes": "_rp_so_chromium \"$ver_l\" <<< \"$lg\"",
      "depois": "/bin/grep -qF \"core.tests.test_smoke_chromium\" <<< \"$lg\""
    }
  ]
}
```

A recusa da porta de montagem encerra antes do pedido com rc 3. Se a pista 2 recusar o novo pedido do Chromium, a rota devolve o vermelho do primeiro job. Os selos adicionais de pouso e C16 ainda contêm expectativas do aceite antigo. SHA-base efetivo, capacidade e paridade reais das pistas, formato do vermelho em produção e recibo da próxima inteira de pouso [nao verificado]. [bin/suite.sh:534](/home/ronald/wt-codex-rota-pista-primeiro-150645/bin/suite.sh:534) · [bin/suite.sh:601](/home/ronald/wt-codex-rota-pista-primeiro-150645/bin/suite.sh:601) · [bin/tests/test_suite_pouso_na_pista.sh:373](/home/ronald/wt-codex-rota-pista-primeiro-150645/bin/tests/test_suite_pouso_na_pista.sh:373) · [bin/tests/test_suite_pista_c16.sh:220](/home/ronald/wt-codex-rota-pista-primeiro-150645/bin/tests/test_suite_pista_c16.sh:220) [nao verificado]

**Substituições para a skill.** O primeiro bloco substitui o parágrafo da rota. O segundo substitui a linha PISTA 2. [.claude/skills/suite-e-pistas/SKILL.md:15](/home/ronald/wt-codex-rota-pista-primeiro-150645/.claude/skills/suite-e-pistas/SKILL.md:15) · [.claude/skills/suite-e-pistas/SKILL.md:45](/home/ronald/wt-codex-rota-pista-primeiro-150645/.claude/skills/suite-e-pistas/SKILL.md:45) [nao verificado]

```text SKILL
A rota de suite com `--dir` atende recortes `--only` e `--volta` e inteiras `--motivo "pre-opus <OBRA>"` e `--motivo "pouso <OBRA>"`. Escolhe `pista3` com vaga, depois a pista 2 (`pista`) com vaga. Com as duas cheias, escolhe a menor estimativa até a vaga dentro do limite. Na decisão por capacidade, a VM entra pela trava quando nenhuma pista oferece vaga ou estimativa válida dentro do limite. A rota lê os resíduos pela mesma fonte do `--na-vez`. No aceite sai `ROTA PISTA: host=<h> job=<id> sha=<40>`. `espera` e `log` usam esse host. Falha de transporte após o aceite sai `ERRO-INFRA PISTA` rc 71. Vermelho só do smoke Chromium na pista3 refaz o mesmo pedido na pista 2 após o encerramento do primeiro job. [nao verificado]
`--parallel N` (1 a 8) e `--espera <segundos>` repassam. `-- <resto>` leva só flags da lista fechada de `bin/suite.sh`.

PISTA 2 (`ssh pista`) e pista3 certificam o pouso inteiro com `bin/pista_certifica.sh <sha> <log> <saida-do-espera>` rc 0. Colha log e recibo do mesmo job, no host do aceite. As provas são camadas da imagem iguais às da VM, `AMBIENTE sha=` igual ao SHA do pouso e execução inteira com todas as `LABELS` uma vez, `Ran = Found − QUARENTENA-PODADO`, `rc=0` e `oom=0` no recibo. A recusa do certificador com espera verde encerra a rota com rc 1.
```

**Mensagem de commit** [nao verificado]

```text
Roteia a suite pela pista com vaga e certifica o pouso no host do aceite [nao verificado]

OBRA: ROTA-PISTA-PRIMEIRO
LEI-AKITA: origem=bin/suite.sh::_rota_pista, testemunha=bin/tests/test_suite_rota_pista.sh:503, RED=bin/tests/test_suite_rota_pista.sh:703 e bin/tests/test_suite_rota_pista.sh:708, quem-mais-le=bin/volta_intermediaria.sh:33 e bin/pista_certifica.sh:20, juizes novos=0, padrao=n/a (instrumento).
```

## 03/12 15:22 · sessao 15f8cdf4e9ab · RAMO2-HERANCA-VAO · leitura · origem=Code

**RESUMO** — Exportada tocada na `sombra_dono4` [nao verificado]. A dobra de **+7,11 h** do 82 e o fechamento do turno do 215 são efeitos esperados da remoção do filtro de borda, autorizada no item (c). `saida.txt:9`, `saida.txt:11`, `app/docs/CORTES.md:655`.

**1. Exportada tocada — [nao verificado].** O anexo raspado termina no registro de 468 em 11/2026, na linha 15. As linhas de empresa × competência com `ExportacaoDominio` e `competencia_entregue` ficaram fora do recorte. O comparador marca `exportada_tocada` quando K6 indica entrega e há pelo menos um ID com delta naquela empresa e competência. O selo `COMPARA_OK` pode sair com esse campo `true` ou `false`. `saida.txt:15`, `compara.py:104–120`, `app/folha/export.py:693–699`.

**2. ID 82, 11/2026 — CADASTRO.** Na fatia de 01–20/11, o filtro anterior retinha o par de 21/11 das 06:57 às 15:50 antes de chamar o `MotorComercial`. Na obra, o filtro fica vazio e esse par aparece no pareamento, recortado em 21/11. O que muda a rubrica é o par de **20/11**, antes aberto às 06:57 e agora com saída às 15:30. Ele continua no ramo `dia_do_juiz` e passa de **0 a 426,5483 min** de `folga_promovida`. O fechamento soma esses mesmos **7,11 h** em HE total, HE 100% e HE 100% feriado. A dobra é correta pela regra e decorre do item (c). `saida.txt:9`, `app/ponto/services/fechamento.py:155–173`, `app/ponto/services/fechamento.py:340–349`, `app/ponto/services/fechamento.py:1076–1089`, `app/docs/CORTES.md:655`.

**3. ID 215, 11/2026 — ESTRUTURA.** Na fatia de 21/10–20/11, o filtro anterior retinha o par de 21/11 das 12:00 às 20:00. Na obra, ele chega ao pareamento e é recortado em 21/11. O par de **20/11** fecha de **11:04 a 18:01**, pelo ramo `dia_do_juiz`. Com o turno fechado, o `MotorComercial` julga a saída contra o marco das 20:00. O teto reduz **118,83 para 63,29 min**, ou **1,05 h**. Saem um turno aberto e uma inconsistência. Os abertos de 07/11 e 11/11 continuam com dono `BATIDA`. É o efeito esperado do item (c) sobre o aberto indevido. `saida.txt:11`, `app/ponto/motor_calculo_v2.py:1250–1253`, `app/ponto/motor_calculo_v2.py:1310–1332`, `app/ponto/motor_calculo_v2.py:3412–3417`, `app/docs/CORTES.md:655`.

**4. Os 13 deltas.** “Esperado” indica se o efeito é explicável pela regra. Os 13 valores são as âncoras que o comparador exige. `compara.py:10–22`, `compara.py:83–95`.

| ID | Comp. | Rubrica | Antes | Obra | Dono L-099 | Esperado | Evidência |
|---:|:---:|---|---:|---:|---|---|---|
| 297 | 10/2026 | `horas_reflexo_dsr` | 0,8367 | 0,6529 | ESTRUTURA | Sim, pelo divisor de dias da jornada documentado na c17b | `compara.py:10`, `app/docs/RELATO.md:17624–17628` |
| 82 | 11/2026 | `horas_extras` | 8,18 | 15,29 | CADASTRO | Sim | `compara.py:11`, `saida.txt:9` |
| 82 | 11/2026 | `horas_extras_100` | 6,96 | 14,07 | CADASTRO | Sim | `compara.py:12`, `saida.txt:9` |
| 82 | 11/2026 | `horas_extras_100_feriado` | 6,96 | 14,07 | CADASTRO | Sim | `compara.py:13`, `saida.txt:9` |
| 82 | 11/2026 | `inconsistencias` | 3 | 2 | CADASTRO | Sim, fecha o par de 20/11 | `compara.py:14`, `saida.txt:9` |
| 114 | 11/2026 | `inconsistencias` | 8 | 7 | ESTRUTURA | Sim, some o aberto de 21/11 | `compara.py:15`, `saida.txt:10` |
| 215 | 11/2026 | `horas_saida_antecipada` | 0 | 1,05 | ESTRUTURA | Sim | `compara.py:16`, `saida.txt:11` |
| 215 | 11/2026 | `inconsistencias` | 3 | 2 | ESTRUTURA | Sim, fecha o par de 20/11 | `compara.py:17`, `saida.txt:11` |
| 215 | 11/2026 | `turnos_abertos` | 3 | 2 | ESTRUTURA | Sim, fecha o par de 20/11 | `compara.py:18`, `saida.txt:11` |
| 278 | 11/2026 | `inconsistencias` | 1 | 0 | ESTRUTURA | Sim, some o aberto de 21/11 | `compara.py:19`, `saida.txt:12` |
| 468 | 11/2026 | `inconsistencias` | 5 | 3 | ESTRUTURA nos dois abertos candidatos de 21/11 | [nao verificado] quais sumiram | `compara.py:20`, `saida.txt:15` |
| 922 | 11/2026 | `horas_reflexo_dsr` | 0 | 5,4463 | ESTRUTURA | Sim, pela transferência de jornada documentada na c17b | `compara.py:21`, `app/docs/RELATO.md:17624–17628` |
| 446 | 12/2026 | `inconsistencias` | 1 | 2 | [nao verificado] | [nao verificado] | `compara.py:22` |

**5. PROXIMO** — Prontos o registro da inteira verde em `848b71c76`, o DIFF 10/11/12 e a lista `82, 114, 215, 278, 297, 446, 468, 922` (`app/docs/RELATO.md:94`, `app/docs/RELATO.md:125`, `compara.py:10–22`). Falta fechar K6. Reversão com SHA, envio da lista só com IDs e aprovação do opus final da árvore de pouso seguem [nao verificado]. `app/docs/RELATO.md:333`, `app/docs/RELATO.md:18312`, `app/docs/CORTES.md:655`.

## 03/12 15:21 · sessao 086fc6ee1abd · INSTRUMENTO-SO-COM-EFEITO · leitura · origem=Code

**RESUMO — COM EFEITO: 0 comprovados · NO AR SEM EFEITO: 0 comprovados · SEM CHAMADOR: 1 comprovado · 20 linhas com veredito [nao verificado].** `instrumento_so_com_efeito_0312_1515.txt:1` (corpo do anexo).

A cópia não contém metadados Git. A completude do censo por `git log` e os horários exatos dos commits ficam **[nao verificado]**. A coluna **pouso** usa os registros da cópia, interpretados como hora local UTC−3. A coluna **chamador** aponta o que está ligado no código disponível. A instalação no host fica **[nao verificado]**. O anexo confirma a ausência de execução da ACORDA fatia 2 e não fornece primeira ou última entrada de produção para as demais obras. `app/docs/RELATO.md:75`, `app/docs/RELATO.md:428`, `app/docs/RELATO.md:458`, `instrumento_so_com_efeito_0312_1515.txt:1`.

| obra | pouso | arquivo | chamador | efeito (arquivo:linha hora) | veredito | [nao verificado]
|---|---|---|---|---|---|
| CLEAR-NAO-PARA-A-NOITE v4b | `b4798cbf4`, 26/11 18:55:05, `app/docs/RELATO.md:14994` | `bin/hook_stop_fila1.py:1370` | `Stop`, `.claude/settings.json:9` | `CLEAR-NOITE` em `logs/sessao/orcamento.log`, escrito por `bin/hook_stop_fila1.py:1132` e emitido em `bin/hook_stop_fila1.py:1396`. Primeira/última **[nao verificado]**. | **[nao verificado]** |
| VIGIA-DISCO v3 | `c335fc504`, 26/11 18:55:38, `app/docs/RELATO.md:14995` | `bin/disco_estado.py:236`, `bin/retencao_disco.py:486` | Timer → serviço → `relato.sh`. `bin/hasner-relato.timer:6`, `bin/hasner-relato.service:15`, `bin/relato.sh:44`, `bin/relato.sh:46`. | `logs/disco/df.tsv` em `bin/disco_estado.py:255` e `logs/disco/retencao.tsv` em `bin/retencao_disco.py:489`. Primeira/última **[nao verificado]**. | **[nao verificado]** |
| SUITE-ROTEIA-PARA-PISTA | `b0cf0c2cd`, 26/11 19:35 no BACKLOG, registro às 19:36 no RELATO. `app/docs/BACKLOG.md:2324`, `app/docs/RELATO.md:15005`. | `bin/suite.sh:320` | `bin/volta_intermediaria.sh:33` → `bin/suite.sh:524`. | `ROTA PISTA` e rc em stdout, que o wrapper grava em `<saida>.log`. `bin/suite.sh:471`, `bin/suite.sh:516`, `bin/volta_intermediaria.sh:48`. Caminho real em `logs/`, primeira/última **[nao verificado]**. | **[nao verificado]** |
| AGENTE-NO-MODELO-NA-FONTE v6 | `78cb8aee4`, 26/11 20:29 no RELATO, 20:30 no BACKLOG. `app/docs/RELATO.md:15015`, `app/docs/BACKLOG.md:2256`. | `bin/disjuntor.py:2739`, `bin/disjuntor.py:2906` | `PreToolUse`, `.claude/settings.json:68` → `bin/disjuntor.py:3125`. | Negativa de papel ou modelo em `logs/sessao/disjuntor.log`. `bin/disjuntor.py:128`, `bin/disjuntor.py:214`, `bin/disjuntor.py:3178`. Primeira/última **[nao verificado]**. | **[nao verificado]** |
| SUITE-ROTEIA-F2 | `a6e4ed534`, 26/11 21:00, `app/docs/RELATO.md:15036` | `bin/suite.sh:519` | A sessão chama a inteira de cópia com `--motivo pre-opus`. `app/docs/RELATO.md:15008`, `bin/suite.sh:522`. | Recibo do job inteiro e rc em stdout. `bin/suite.sh:514`, `bin/suite.sh:516`. Arquivo em `logs/`, primeira/última **[nao verificado]**. | **[nao verificado]** |
| V6-LISTA-ORFAS | `123713978`, 26/11 21:45, `app/docs/RELATO.md:15073` | `bin/rc_sem_colher.py:2`, `bin/disjuntor.py:2772` | A sessão usa a ESPERA ÚNICA. `CLAUDE.md:207`, `bin/disjuntor.py:2772`. | `RC SEM COLHER` em stdout e rc de descoberta. `bin/rc_sem_colher.py:454`, `bin/rc_sem_colher.py:467`. Captura em `logs/`, primeira/última **[nao verificado]**. | **[nao verificado]** |
| CODEX-CONSTROI-MOTOR | `279aac944`, 28/11 00:25, `app/docs/BACKLOG.md:2328`, `app/docs/RELATO.md:16031` | `bin/codex_pergunta.sh:264`, `bin/disjuntor.py:2740` | A sessão chama o wrapper construtor. A guarda de ferramenta está em `.claude/settings.json:68`. `CLAUDE.md:224`. | `logs/codex/chamadas.log` e sidecar `.rc`, escritos em `bin/codex_pergunta.sh:709`, `bin/codex_pergunta.sh:729`, `bin/codex_pergunta.sh:733`. Primeira/última construção real que usou essa permissão **[nao verificado]**. | **[nao verificado]** |
| CUSTO-DE-COORDENACAO F1 v2 | `824500282`, 28/11, já confirmado no relato das 15:47. Hora do merge **[nao verificado]**. `app/docs/RELATO.md:728`, `app/docs/RELATO.md:16511`. | `bin/disjuntor.py:1864`, `bin/hook_stop_fila1.py:1854`, `bin/mao_unica.py:2` | `Stop`, `PreToolUse` e guarda de merge. `.claude/settings.json:9`, `.claude/settings.json:68`, `bin/commit_msg.sh:39`. | Aviso por mudança de estado em `logs/hook_stop_fila1.log`. `bin/hook_stop_fila1.py:33`, `bin/hook_stop_fila1.py:48`, `bin/hook_stop_fila1.py:1875`. Primeira/última **[nao verificado]**. | **[nao verificado]** |
| ROTA-PISTA3 | `b836e7d63`, 28/11 16:2x. Minuto do commit **[nao verificado]**. `app/docs/RELATO.md:72`, `app/docs/RELATO.md:16533`, `app/docs/BACKLOG.md:2271`. | `bin/suite.sh:360`, `bin/suite.sh:397`, `bin/suite.sh:401` | A rota de recortes e inteiras pré-opus chama `_rota_pista`. `bin/suite.sh:521`, `bin/suite.sh:524`. | Aceite e recibo de job da pista3 em stdout. `bin/suite.sh:471`, `bin/suite.sh:514`. Arquivo em `logs/`, primeira/última **[nao verificado]**. | **[nao verificado]** |
| CODEX-FAZ-TUDO-WRAPPER fase 1 | `c833c0c83`, 28/11 23:33, `app/docs/RELATO.md:16827` | `bin/codex_pergunta.sh:264`, `bin/disjuntor.py:2740` | A sessão chama o wrapper. `CLAUDE.md:224`, `.claude/skills/codex-e-agentes/SKILL.md:17`. | Chamada de construção em `logs/codex/chamadas.log` e sidecar `.rc`. `bin/codex_pergunta.sh:709`, `bin/codex_pergunta.sh:729`, `bin/codex_pergunta.sh:733`. Primeira/última que usou a abertura da fase 1 **[nao verificado]**. | **[nao verificado]** |
| CODEX-FAZ-TUDO-WRAPPER-2 | `c8fe9d364`, 29/11 14:13, registrado como pousado às 14:14. `app/docs/RELATO.md:17876`, `app/docs/RELATO.md:17877`. | `bin/codex_pergunta.sh:278`, `bin/disjuntor.py:1949`, `bin/commit_msg.sh:39` | A sessão chama o wrapper e o hook de commit chama a guarda do merge. `CLAUDE.md:224`, `bin/commit_msg.sh:39`. | `logs/codex/chamadas.log` em `bin/codex_pergunta.sh:729`. Recibo de merge em `logs/<OBRA>/final/`, atribuído ao verificador em `bin/disjuntor.py:1955`. Primeira/última de obra real sob a fase 2 **[nao verificado]**. | **[nao verificado]** |
| N-PELA-MEDIDA | `4c9321cdc`, 30/11 00:36, `app/docs/RELATO.md:17199` | `bin/codex_vagas.conf:1`, `bin/codex_pergunta.sh:636`, `bin/codex_health.sh:1` | O wrapper do construtor chama o medidor. `bin/codex_pergunta.sh:636`. | `abriu` e `fechou` em `logs/codex/vagas.log`. `bin/codex_pergunta.sh:587`, `bin/codex_pergunta.sh:664`, `bin/codex_pergunta.sh:500`. Primeira/última janela com quatro vagas reais **[nao verificado]**. | **[nao verificado]** |
| ACORDA c6 — RC SEM PRÓXIMA | `fd34afb9d`, 30/11 00:48, `app/docs/RELATO.md:17211` | `bin/rc_sem_colher.py:198`, `bin/rc_sem_colher.py:355` | A sessão usa a ESPERA ÚNICA. `CLAUDE.md:207`, `bin/disjuntor.py:2772`. | `RC SEM PROXIMA` e `OBRA OCIOSA` em stdout. `bin/rc_sem_colher.py:456`, `bin/rc_sem_colher.py:460`. Captura em `logs/`, primeira/última **[nao verificado]**. | **[nao verificado]** |
| CLAUDE-MD-ENXUTO-2 | `f10f329c0`, 02/12 21:50. `app/docs/RELATO.md:458`, `app/docs/TICKETS.md:801`. | `CLAUDE.md:96`, `.claude/skills/raias-e-pouso/SKILL.md:6`, `app/docs/LAPIDES.md:800` | O `CLAUDE.md` encaminha a sessão às skills por assunto. `CLAUDE.md:96`, `CLAUDE.md:109`. Chamador executável específico **[nao verificado]**. | Escritor de trilha de uso das skills, primeira/última entrada **[nao verificado]**. | **[nao verificado]** |
| B3-SOLTA | `ba5074c67`, 02/12, merge já registrado às 22:37 e deploy às 23:46:57. Hora exata do merge **[nao verificado]**. `app/docs/RELATO.md:428`, `app/docs/RELATO.md:394`. | `bin/disjuntor.py:1398`, `bin/disjuntor.py:1612`, `bin/hook_stop_fila1.py:1567` | `Stop`, `PreToolUse` e guarda do merge. `.claude/settings.json:9`, `.claude/settings.json:68`, `bin/commit_msg.sh:39`. | `LIBERA ... (erro-bobo)` / `REARMA` em `logs/sessao/disjuntor.log`, atualização do `RELATO.md` no rearme e C1 em `logs/sessao/orcamento.log`. `bin/disjuntor.py:214`, `bin/disjuntor.py:1412`, `bin/disjuntor.py:1639`, `bin/disjuntor.py:1691`, `bin/hook_stop_fila1.py:1132`. Primeira/última **[nao verificado]**. | **[nao verificado]** |
| DASHBOARD-V2-ROTULO-A-MAO | `cd4f90648`, 03/12 02:33, revertido. Repouso `cf4ddbd7`, 02:45. `app/docs/RELATO.md:18171`, `app/docs/RELATO.md:18196`. | `app/core/views.py:253`, `app/templates/core/dashboard_colaborador_v2.html:80` | Requisição à rota `core:dashboard`. `app/core/urls.py:17`, `app/core/views.py:275`. | O rótulo sai no HTML em `app/templates/core/dashboard_colaborador_v2.html:80`. O acesso HTTP vai para `logs/access-ui.log`, `app/gunicorn.conf.py:98`. Primeira/última prova de renderização do rótulo **[nao verificado]**. | **[nao verificado]** |
| CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA — fatia 2 | `01987fb8b`, 03/12 14:56, `app/docs/RELATO.md:75` | `bin/acorda.py:94`, `app/docs/BACKLOG.md:2336` | **nenhum**, conforme o anexo. `instrumento_so_com_efeito_0312_1515.txt:1`. | **sem efeito**. A trilha prevista é `logs/acorda/disparos.tsv`, aberta em `bin/acorda.py:62`, escrita em `bin/acorda.py:47`, com `LANCADO` em `bin/acorda.py:90`. O anexo informa que o instrumento nunca rodou. `instrumento_so_com_efeito_0312_1515.txt:1`. | **SEM CHAMADOR** |
| `clear_auto` | Aval de 28/11 21:25. Commit e hora de pouso **[nao verificado]**. `app/docs/PROMPTS.md:3275`. | `~/clear_auto.py`, citado em `app/docs/PROMPTS.md:3275`. Código do executor **[nao verificado]**. | Quem dispara o executor **[nao verificado]**. O `SessionStart` com `clear` chama o registrador **depois** do clear. `.claude/settings.json:49`, `.claude/settings.json:57`. | `RELATO.md` menciona retomadas às 21:23 e 04:59 em dias distintos. `app/docs/RELATO.md:671`, `app/docs/RELATO.md:43`. O hook pós-clear grava `logs/sessao/ultimo_clear.json` em `bin/marco_de_clear.py:61`. Escrita pelo executor, primeira/última em `logs/` **[nao verificado]**. | **[nao verificado]** |
| PISTA3-NA-ESTEIRA — inteira de pouso | `e2dc7b83f` aparece em cópia às 14:00 de 03/12, com a inteira ainda em espera. Pouso em main **[nao verificado]**. `app/docs/RELATO.md:119`, `app/docs/RELATO.md:4`. | `bin/suite.sh`, arquivo da fatia citado em `app/docs/RELATO.md:17063`. | A porta da cópia encaminha recorte ou pré-opus pela rota e deixa a inteira `pouso` na VM. `bin/suite.sh:519`, `bin/suite.sh:523`. Chamador da nova rota de pouso **[nao verificado]**. | Primeira/última entrada posterior ao pouso **[nao verificado]**. `app/docs/RELATO.md:4` registra a execução candidata. | **[nao verificado]** |
| PISTA3-CHROMIUM-SAI | Pouso em main **[nao verificado]**. A cópia registra mutantes da c12 em execução. `app/docs/RELATO.md:8`. | Arquivos de instrumento pousados **[nao verificado]**. `app/docs/BACKLOG.md:2764`. | Chamador operacional **[nao verificado]**. `app/docs/RELATO.md:8` registra o lançador da rodada de mutantes. | Primeira/última entrada real pós-pouso **[nao verificado]**. `app/docs/RELATO.md:8`. | **[nao verificado]** |
| ROTA-PISTA-PRIMEIRO / PISTA3-CACHE-NAO-E-FONTE | O aval de 03/12 14:45 substitui o anterior. Commit e pouso **[nao verificado]**. `app/docs/PROMPTS.md:3425`, `app/docs/RELATO.md:72`. | `bin/suite.sh:397`, `bin/suite.sh:401`, host fixo na cópia. | A porta existente chama `_rota_pista`. `bin/suite.sh:524`. Chamador da seleção por vaga **[nao verificado]**. | Primeiro/último despacho pelo seletor novo **[nao verificado]**. `app/docs/RELATO.md:72`. | **[nao verificado]** |

O prazo `CRON-15-PRAZO-0412` consta como alteração só de teste. `CRON-NAO-CABE-SOMBRA-87-MIN` consta com o lançamento do pouso recusado. `app/docs/RELATO.md:16038`, `app/docs/RELATO.md:16039`, `app/docs/RELATO.md:18293`.

**Sem efeito confirmado — fatia proposta**

- **ACORDA fatia 2** — Ligar o `bin/acorda.py` à espera já existente para uma passagem `--uma-vez` com obra real armada e etapa anterior com `rc=0`, depois registrar no RELATO a primeira linha `LANCADO` de `logs/acorda/disparos.tsv`, sua hora e o rc da etapa disparada. `bin/disjuntor.py:2772`, `bin/acorda.py:29`, `bin/acorda.py:40`, `bin/acorda.py:90`, `bin/acorda.py:97`, `instrumento_so_com_efeito_0312_1515.txt:1`.

## 03/12 15:21 · sessao c0c4f8ae9337 · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

**RESUMO — Opus final aguarda.** O DIFF soma **−8.167,66 min (−136 h 7,66 min)** em 34 mudanças colaborador–competência, todas em `fm.minutos_abonados`. Falta explicar os deltas por dia, em especial o −307 min do ID 42 em 11/2026 com zero dias candidatos e zero relavrados. `comparacao.txt:18,20,39,45` · `sombra.out:7,17` · `app/docs/PROMPTS.md:3411`

### Impacto por competência e empresa

| Competência | Empresa | IDs distintos | Δ `fm.minutos_abonados` | Δ em h + min | Fonte |
|---|---:|---:|---:|---:|---|
| 10/2026 | 2 | 13 | −3.417 min | −56 h 57 min | `comparacao.txt:16` |
| 10/2026 | 3 | 0 | 0 min | 0 h 0 min | `comparacao.txt:1–18` |
| 10/2026 | 4 | 1 | −458 min | −7 h 38 min | `comparacao.txt:17` |
| 10/2026 | Frota | 14 | −3.875 min | −64 h 35 min | `comparacao.txt:18` |
| 11/2026 | 2 | 16 | −3.561 min | −59 h 21 min | `comparacao.txt:37` |
| 11/2026 | 3 | 0 | 0 min | 0 h 0 min | `comparacao.txt:19–39` |
| 11/2026 | 4 | 1 | −307 min | −5 h 7 min | `comparacao.txt:38` |
| 11/2026 | Frota | 17 | −3.868 min | −64 h 28 min | `comparacao.txt:39` |
| 12/2026 | 2 | 3 | −424,66 min | −7 h 4,66 min | `comparacao.txt:44` |
| 12/2026 | 3 | 0 | 0 min | 0 h 0 min | `comparacao.txt:40–45` |
| 12/2026 | 4 | 0 | 0 min | 0 h 0 min | `comparacao.txt:40–45` |
| 12/2026 | Frota | 3 | −424,66 min | −7 h 4,66 min | `comparacao.txt:45` |

### Dono L-099 e efeito por delta

A regra abate da saída antecipada somente os minutos da ponta cobertos pela parcial aprovada. O FM soma o abono da grade por dia e grava a saída antecipada em campo próprio. O anexo traz apenas o abono mensal. A coincidência minuto a minuto entre abono e desconto fica **[nao verificado]**. `app/ponto/motor_calculo_v2.py:1264–1290` · `app/ponto/services/fechamento.py:1123,1181–1183` · `comparacao.txt:1–45`

O juiz L-099 usa os insumos do dia para devolver BATIDA, CADASTRO ou ESTRUTURA. Atribuir um desses donos ou confirmar `CURA` exige o dia que originou o delta. O `volta21/r.md` fica **[nao verificado]**. O registro da cópia descreve a relavra pela grade, com DRY e filtro de exportadas. `app/docs/LEIS.md:122` · `app/ponto/management/commands/e6_oraculo.py:98–110` · `app/docs/RELATO.md:197`

| Competência | Empresa | ID e Δ em minutos | Dono L-099 | Confronto com DRY e APPLY | Fonte |
|---|---:|---|---|---|---|
| 10/2026 | 2 | 205 −71, 258 −360, 259 −218, 266 −242, 274 −60, 349 −83, 354 −480, 368 −66, 369 −420, 655 −114, 885 −329, 892 −314, 905 −660 | Todos [nao verificado] | 13 IDs ante 5 dias candidatos e 5 relavrados. Falta a correspondência por dia e ID. Efeito individual [nao verificado]. | `comparacao.txt:3–16` · `sombra.out:2,12` |
| 10/2026 | 4 | 42 −458 | [nao verificado] | 1 ID ante 2 dias candidatos e 2 relavrados. Efeito [nao verificado]. | `comparacao.txt:2` · `sombra.out:8,18` |
| 11/2026 | 2 | 204 −47, 222 −59, 258 −50, 288 −475, 298 −334, 307 −53, 327 −204, 354 −116, 622 −121, 655 −101, 707 −432, 827 −190, 885 −204, 892 −343, 936 −476, 991 −356 | Todos [nao verificado] | 16 IDs ante 15 dias candidatos e 15 relavrados. Falta a correspondência por dia e ID. Efeito individual [nao verificado]. | `comparacao.txt:21–37` · `sombra.out:3,13` |
| 11/2026 | 4 | **42 −307** | [nao verificado] | **Fora do alcance da relavra reportada.** Zero candidatos e zero relavrados para a empresa e competência. Causa e pertencimento ao escopo da obra [nao verificado]. | `comparacao.txt:20` · `sombra.out:9,19` |
| 12/2026 | 2 | 306 −8,66, 371 −383, 504 −33 | Todos [nao verificado] | 3 IDs ante 6 dias candidatos e 6 relavrados. Efeito individual [nao verificado]. | `comparacao.txt:41–44` · `sombra.out:4,14` |

### Exportadas

**Zero reportado no DRY e no APPLY.** A comparação traz `so_antes=[]` e `so_obra=[]` nas três competências e lista os deltas de FM. O estado de exportação dos pares com delta e a igualdade dos hashes antes/depois ficam **[nao verificado]**. `sombra.out:11,21` · `comparacao.txt:1,19,40` · `app/docs/PROMPTS.md:3411`

## 03/12 15:20 · sessao 57da9cb0bff0 · ESCALA-NAO-DESCREVE · construtor · origem=Code

RESUMO — A correção c1 está na cópia, com DIFF antes da confirmação no Plano individual e no lote. Os sete casos da matriz foram escritos antes da cura, com 5a e 5b em testes separados. A certificação RED-CERTO segue com o Code e o opus. `app/escala/views_plano_folgas.py:135` · `app/escala/views_plano_folgas.py:177` · `app/docs/CORTES.md:658`

A retirada de folga de calendário deixa um registro pontual em `LogAuditoria`, lido na rematerialização. O K6 encaminha a consequência financeira. Na competência guardada, o cálculo do devido roda em leitura e a diferença vai à Pauta DP. Fora da guarda, a L-113 recalcula e substitui o TXT quando ele diverge, preservando o conteúdo e o hash anteriores. `app/escala/folgas.py:83` · `app/escala/folgas.py:189` · `app/escala/folgas.py:399` · `app/escala/folgas.py:767` · `app/folha/models.py:143`

| Caso | Sítio | RED esperado pela regra | rc RED/verde | [nao verificado]
|---|---|---|---|
| 1 | `app/escala/tests/test_folga_alcanca_o_dia.py:158` | Retirada individual antiga sem TXT. Previsto de 0 → 480 min, realizado de 480 min e batidas preservadas. | [nao verificado] |
| 2 | `app/escala/tests/test_folga_alcanca_o_dia.py:170` | Holerite publicado sem TXT. A retirada devolve 480 min previstos e o lançamento válido leva o outro dia a zero. | [nao verificado] |
| 3 | `app/escala/tests/test_folga_alcanca_o_dia.py:192` | Lote antigo re-lavra trabalho como folga. A ata e o `DiaPago` passam de 480 para zero min previstos. | [nao verificado] |
| 4 | `app/escala/tests/test_o261_v_fase_na_lista.py:210` | C10 oferece ação antes do piso. O Plano corrige pelo vínculo do dia e recupera os marcos 07:00–19:00. | [nao verificado] |
| 5a | `app/escala/tests/test_folga_alcanca_o_dia.py:213` | Entregue fora da guarda. A rubrica de folga trabalhada cai de 8 h para zero, com Pauta DP e TXT substituto. | [nao verificado] |
| 5b | `app/escala/tests/test_folga_alcanca_o_dia.py:235` | 09/2026 guardada. A Pauta DP traz pago 8 h e devido zero. Mensal, diário e TXT são comparados integralmente. | [nao verificado] |
| 6 | `app/escala/tests/test_folga_alcanca_o_dia.py:256` | A folga de calendário de 01/11 é retirada pelas duas vias, com e sem TXT. O teste fixa 480 min para a jornada sintética. Minutos de produção [nao verificado]. | [nao verificado] |
| 7 | `app/escala/tests/test_folga_alcanca_o_dia.py:280` | Duas materializações preservam o desmentido e a foto da data vizinha. | [nao verificado] |

**PAREI: caso 8.** O destino da foto quando a célula editada por pessoa contradiz o pedido depende da pergunta de lei da matriz. `app/docs/LEIS.md:71` · `app/ponto/portas/celula.py:297`

`py_compile` em memória passou nos 14 módulos Python alterados. Os 80 testes executáveis sem banco e seis verificações estruturais rodaram com `rc 0`. A suíte Django com banco e os mutantes ficam [nao verificado]. `ruff` retornou `rc 127` por ausência do executável. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:1` · `app/ponto/tests/test_catraca_folga_lancada_um_juiz.py:175` · `app/config/settings_test.py:4` · `app/ruff.toml:1`

```json
[
  {
    "nome": "barreira_anterior_individual",
    "arquivo": "app/escala/views_plano_folgas.py",
    "antes": "    if prox and diff[0]['antes']['tipo'] is None:",
    "depois": "    from ponto.janelas import janela_atual\n    if d < janela_atual(hoje, ec.colaborador.empresa_id)[0] and not prox:\n        return JsonResponse({'ok': False, 'erro': 'competencia_anterior'})\n    if prox and diff[0]['antes']['tipo'] is None:",
    "deve_cair": "test_RED_1_retirada_individual_passada_sem_entrega"
  },
  {
    "nome": "barreira_anterior_lote",
    "arquivo": "app/escala/folgas.py",
    "antes": "        for data, tipo in datas.items():\n            porta = lancar_folga if tipo else alterar_folga",
    "depois": "        from ponto.janelas import janela_atual\n        for data, tipo in datas.items():\n            if data < janela_atual(hoje, ec.colaborador.empresa_id)[0]:\n                return [], [(data, 'competencia')], 0, []\n            porta = lancar_folga if tipo else alterar_folga",
    "deve_cair": "test_RED_3_lote_lanca_so_no_dia_e_relavra_antes_do_dinheiro"
  },
  {
    "nome": "barreira_anterior_c10",
    "arquivo": "app/escala/services/cadastro_realidade.py",
    "antes": "                rot, url = acao('C10', dict(v, dono=a.get('dono_do_dia')), hoje)",
    "depois": "                v_c10 = dict(v, dono=a.get('dono_do_dia'))\n                if a.get('aplicavel'):\n                    rot, url = acao('C10', v_c10, hoje)\n                else:\n                    rot, url = _porta_pelo_dono(v_c10, ('Competencia anterior: so listado', None))",
    "deve_cair": "test_RED_4_antes_do_piso_abre_acao_e_o_plano_corrige_o_vinculo_do_dia"
  },
  {
    "nome": "grava_sem_diff",
    "arquivo": "app/escala/views_plano_folgas.py",
    "antes": "    if not constant_time_compare(recebido, confirmacao):",
    "depois": "    if recebido and not constant_time_compare(recebido, confirmacao):",
    "deve_cair": "test_RED_1_retirada_individual_passada_sem_entrega"
  },
  {
    "nome": "holerite_barra_relavra",
    "arquivo": "app/escala/folgas.py",
    "antes": "'apesar_da_lavra': motivo, 'apos_julgar': dias_relavrados.update",
    "depois": "'apesar_da_lavra': '', 'apos_julgar': dias_relavrados.update",
    "deve_cair": "test_RED_2_holerite_sem_txt_permite_retirar_e_lancar"
  },
  {
    "nome": "suprime_txt_substituto",
    "arquivo": "app/escala/folgas.py",
    "antes": "            if txt and not guardada:\n                substituir[colab.empresa_id, mes, ano] = (colab.empresa, txt)\n",
    "depois": "",
    "deve_cair": "test_RED_5a_entregue_fora_da_guarda_substitui_txt_e_avisa_dp"
  },
  {
    "nome": "suprime_pauta_da_guardada",
    "arquivo": "app/escala/folgas.py",
    "antes": "            if not itens:\n                continue\n            autor_pauta",
    "depois": "            if guardada or not itens:\n                continue\n            autor_pauta",
    "deve_cair": "test_RED_5b_guardada_relavra_e_avisa_dp_com_gravado_intacto"
  },
  {
    "nome": "ignora_retirada_do_calendario",
    "arquivo": "app/escala/folgas.py",
    "antes": "    if calendario_id is not None:\n        evento('desmentir_folga_calendario'",
    "depois": "    if fd.calendario_origem_id is not None:\n        return False\n    if calendario_id is not None:\n        evento('desmentir_folga_calendario'",
    "deve_cair": "test_RED_6_calendario_151_em_01_11_pelas_duas_vias_e_k6"
  },
  {
    "nome": "rematerializa_dia_desmentido",
    "arquivo": "app/escala/folgas.py",
    "antes": "    datas = datas - _dias_desmentidos(ec, cal, ano, mes)\n",
    "depois": "",
    "deve_cair": "test_RED_7_rematerializar_nao_recria_a_folga_desmentida"
  }
]
```

```modulos
escala.tests.test_folga_alcanca_o_dia
escala.tests.test_bug136_plano_em_lote_relavra
escala.tests.test_torneira_folgas
escala.tests.test_o261_v_fase_na_lista
escala.tests.test_folga_segue_a_pessoa
escala.tests.test_f3_beco1_cadastro_entrou
escala.tests.test_foto_folga_continua
escala.tests.test_d3_guarda_da_linha_celula
escala.tests.test_semselo5_ativo_nao_responde_por_dia
folha.tests.test_k6_competencia_entregue
folha.tests.test_k6_fechada_para_celula
folha.tests.test_raiz_disputa_col476
ponto.tests.test_porta_celula_dia
ponto.tests.test_ordem_regen_julga_antes_do_dinheiro
ponto.tests.test_catraca_folga_lancada_um_juiz
ponto.tests.test_cadastro_futuro_c3_folgas
ponto.tests.test_cadastro_futuro_sem_banco
ponto.tests.test_cadastro_futuro_c5e
pautas.tests.test_pauta_pago_x_devido_exportada
```

```text
ESCALA-NAO-DESCREVE folga_c1: corrige o dia pela porta da folga após o DIFF

OBRA: ESCALA-NAO-DESCREVE

LEI-AKITA: origem=app/docs/CORTES.md:658, testemunha=app/templates/escala/plano_folgas.html:101, RED=app/escala/tests/test_folga_alcanca_o_dia.py:158 e app/escala/tests/test_o261_v_fase_na_lista.py:210, quem-mais-le=app/escala/services/leitor_celula.py:350 e app/folha/export.py:661, juizes novos=0, padrao=celula soberana
```

## 03/12 15:16 · sessao 4d6aa6cd1a3f · RAZAO-DA-SOBRA · construtor · origem=Code

RESUMO — c18 aplicada. RED #1 e #2 em memória com rc 0, mutantes com rc 1. O teto de 55 queries e a igualdade HTML==PDF renderizada seguem [nao verificado]. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:178`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:195`, `app/core/tests/test_selo_performance.py:257`, `app/ponto/tests/test_razao_sobra_leitores.py:131`.

| Item | Sítio | Causa | Correção | rc |
|---|---|---|---|---|
| 1 | `app/chamados/tests/test_e3_degrau_dono_e_porta.py:799` | Dublê sem o contrato de sobras. | Expor as funções que o calendário importa. `app/chamados/tests/e3_lu3_apoio.py:96` | 0 |
| 2 | `app/core/tests/test_selo_performance.py:409` | O anexo registrou 68 queries para o teto 55. A grade viva relia a janela. | Repassar a carga de vínculos, células e batidas ao pareador existente, preservando os recortes e as duas atas. Reusar células e vínculos nos leitores do calendário. `app/colaboradores/services/calendario.py:254`, `:360`, `:387`, `:452`, `app/escala/utils.py:1422`, `:1702`, `:2029` | 0 nos dois REDs em memória. SQL [nao verificado] |
| 3 | `app/core/tests/test_contract_esmeril.py:22` | B023 na captura de `lavra`. | Vincular `lavra` no argumento default da lambda. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:543` | Ruff 0. Base 1 |
| 4 | `app/core/tests/test_contract_juiz_tela.py:34` | Três impressões antigas ainda no registro. | Sessão. Textos e linhas abaixo. `app/core/juizes.py:911`, `:959`, `:963` | 1, três impressões ausentes |
| 5 | `app/escala/tests/test_selo_grade_pede_o_instante.py:143` | O repasse usava `_agora`. | Passar `agora=agora` ao leitor. `app/colaboradores/services/calendario.py:360` | 0 |
| 6 | `app/escala/tests/test_selo_grade_pede_o_instante.py:157` | O fallback lia o relógio dentro do chamador examinado pelo selo. | Resolver o instante na borda e usar o mesmo valor na carga. `app/colaboradores/services/calendario.py:188`, `:196` | 0 |
| 7 | `app/core/tests/test_medida_turno_do_par.py:566` | Endereços B1 deslocados. | Registrar calendário em 278, os três sítios do anexo em 1081, 442 e 292 e as seis linhas deslocadas pelo ajuste da grade. `app/core/tests/test_medida_turno_do_par.py:282`, `:288`, `:329`, `:330`, `:349` | 0 |
| 8 | `app/chamados/tests/test_e3_degrau_dono_e_porta.py:763` | O import impedia alcançar o caso sem turno aberto. | Dublê com contrato de sobras e períodos vazios. `app/chamados/tests/e3_lu3_apoio.py:72`, `:96` | 0 |
| 9 | `app/chamados/tests/test_e3_degrau_dono_e_porta.py:763` | O import impedia alcançar o caso com turno aberto. | Dublê com período aberto, batida apurada e vínculo com o dia. `app/chamados/tests/e3_lu3_apoio.py:72`, `:83`, `:120` | 0 |
| 10 | `app/chamados/tests/test_e3_degrau_dono_e_porta.py:784` | O import falhava antes da autoridade da folha. | O dublê volta a alcançar a falha injetada na autoridade e o aviso `dia em aberto falhou`. `app/chamados/tests/e3_lu3_apoio.py:75`, `:120`, `app/colaboradores/services/calendario.py:617` | 0 |
| 11 | `app/core/tests/test_selo_mapa_contrato.py:41` | Dois módulos registrados sem inscrição de bolha. | Inscrever os contratos nas docstrings. `app/escala/orfa_classe.py:3`, `app/ponto/juiz_dia_aberto.py:3` | 0 |
| 12 | `app/core/tests/test_selo_diagrama_do_codigo.py:44` | O anexo aponta divergência entre o diagrama e o registro. | Sessão regenera `ARQUITETURA.mmd` e `MAPA.md`. `app/core/management/commands/gerar_diagrama.py:911` | [nao verificado] |
| 13 | `app/core/tests/test_selo_diagrama_do_codigo.py:85` | Após restaurar o `.mmd`, o teste volta a encontrar a divergência do item 12. | Sessão roda o teste após regenerar os dois arquivos. `app/core/tests/test_selo_diagrama_do_codigo.py:94`, `:98` | [nao verificado] |

**RED-CERTO**

- **Repasse da carga.** c17 rc 1, c18 rc 0. Mutante rc 1 ao retirar `carga=_carga` da chamada à grade viva. `app/colaboradores/services/calendario.py:360`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:49`.
- **Recorte e atas.** c17 rc 1 porque a carga ainda não aceita `dias_anteriores`, c18 rc 0. Três mutantes deram rc 1 separadamente. Retirar o dia adicional encurta a leitura de células, retirar o filtro por instante inclui a batida adicional no calendário e descartar a ata montada repete a ata anterior no segundo pareamento. `app/ponto/turnos.py:3069`, `:3120`, `:3153`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:60`.
- **#1.** c14 e mutante rc 1, c18 rc 0. Tirar da exclusão a hora atual da batida vinculada faz `21:16` reaparecer na grade regular. `app/ponto/services/espelho.py:793`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:178`.
- **#2.** c14 e mutante rc 1, c18 rc 0. Apagar o veto à entrada vinculada faz a data voltar a `datas_turno_aberto`. `app/ponto/juiz_dia_aberto.py:18`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:195`.

O recorte sem banco passou 51 testes, a catraca passou 35, o selo de relógio passou os oito testes de AST e os selos vizinhos de apuração passaram 11. Os dois testes de render em memória pararam no import de `django.template`. Um recorte adicional de `test_e3_pos_suite_sem_banco` teve cinco erros de import de Django. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:407`, `app/core/tests/test_medida_turno_do_par.py:524`, `app/escala/tests/test_selo_grade_pede_o_instante.py:131`, `app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:195`, `app/chamados/tests/test_e3_pos_suite_sem_banco.py:86`, `:176`.

**Para a sessão**

- Reancorar a impressão de períodos em `app/ponto/services/espelho.py:440` com `resultados_por_entrada = {periodo.entrada: periodo for periodo in periodos}`. Registro atual em `app/core/juizes.py:911`.
- Reancorar a célula do calendário em `app/templates/ponto/espelho.html:151` com `{% for d in sem.dias %}{% if d.tem_card %}`. Registro atual em `app/core/juizes.py:959`.
- Dar baixa no trecho **Aberto**, que agora lê `{% if dia.realizado_aberto %}` em `app/templates/ponto/espelho.html:199`. Para o trecho **Alerta/OK/Verificar**, a impressão em `app/templates/ponto/espelho.html:207` é `          {% if t.alertas %}`, com dez espaços iniciais para distinguir o outro uso da condição na linha 314. Registro atual em `app/core/juizes.py:963`.
- Regenerar `ARQUITETURA.mmd` e `MAPA.md` com `PYTHONDONTWRITEBYTECODE=1 python3 manage.py gerar_diagrama` no container da cópia. A checagem local somente leitura parou no import de Django. `app/core/management/commands/gerar_diagrama.py:920`, `:931`, `:953`, `app/ponto/services/cartorio.py:29`.

Recorte `--only` para a sessão, pelo caminho da pista definido em `bin/suite.sh:321`.

```bash
alvos=(
  chamados.tests.test_e3_degrau_dono_e_porta
  colaboradores.tests.test_calendario_le_dia_pago
  colaboradores.tests.test_relogio_riscado_calendario
  core.tests.test_selo_performance.SeloPerformanceTest.test_calendario
  core.tests.test_contract_esmeril.ContratoEsmerilTest.test_ruff_zero
  core.tests.test_medida_turno_do_par
  core.tests.test_selo_mapa_contrato
  escala.tests.test_selo_grade_pede_o_instante
  escala.tests.test_razao_sobra_fonte
  ponto.tests.test_e4_carga_paridade
  ponto.tests.test_razao_sobra_c11_sem_banco
  ponto.tests.test_razao_sobra_leitores
)
PYTHONDONTWRITEBYTECODE=1 bash bin/suite.sh \
  --dir /home/ronald/wt-codex-razao-da-sobra-121013 --only "${alvos[*]}"
```

```text
RAZAO-DA-SOBRA c18: reaproveitar a carga da janela no calendário

OBRA: RAZAO-DA-SOBRA
LEI-AKITA: origem=ORDEM-ACERTO-0303-0850 (6), app/colaboradores/services/calendario.py:360, testemunha=app/ponto/tests/test_razao_sobra_c11_sem_banco.py:49 e app/ponto/tests/test_razao_sobra_leitores.py:131, RED=inteira_c17 13 falhas A, quem-mais-le=drawer em app/colaboradores/services/drawer.py:123 e folha em app/relatorios/cartao_pela_celula.py:302, juizes novos=0, padrao=fonte unica
```

## 03/12 15:05 · sessao e1aff676bf00 · RAMO2-HERANCA-VAO · leitura · origem=Code

RESUMO: pronto | faltam o carimbo e a lavra da foto original, a execução na sombra e a contraprova dos cinco C [nao verificado]

O roteiro usa `a7db5c67a → 848b71c76`, os oito IDs do anexo e o cruzamento completo com 10, 11 e 12/2026. O comparador exige os 13 deltas do anexo, os selos dos dois scripts em cada lado e a mesma lavra nos dois lados. Os resultados da sonda e o K6 da foto original continuam [nao verificado]. [anexo r.md:1–26] [anexo lanca.sh:3–16]

**Execução em leitura.** `lanca.sh --com-a-sombra` toma o mesmo `flock` da casa com o descritor aberto para leitura. A opção `--wrapper-original` reproduz literalmente a chamada a `bin/sombra.sh --com-a-sombra` do anexo. Essa opção lê a lavra de produção, atualiza dois snapshots no banco lateral e escreve arquivos do wrapper. Para a restrição de leitura, use a primeira forma, na sombra já preparada, com o `leitor` já provisionado. Os conteúdos abaixo ficam nesta resposta. A disponibilidade da foto e do `leitor` no host de execução está [nao verificado]. [bin/sombra_trava.sh:15–38] [bin/sombra.sh:136–167,452–461,483–493] [bin/sonda_leitura.sh:7–15,93–105,136–193]

### `logs/RAMO2-HERANCA-VAO/sonda_dono4/lanca.sh`

Passe `FOTO_CARIMBO` como o SHA-256 de `.sombra_stamp` **do diff original**, `FOTO_DIA` como o dia daquele par em São Paulo e `FOTO_LAVRA` no formato `md5=… data_ref_prod=AAAA-MM-DD`. O launcher confere carimbo e dia dentro da trava, antes e depois das duas leituras. O anexo fornece o procedimento de comparação, e os valores originais dessas três entradas estão [nao verificado]. [anexo lanca.sh:8–14] [bin/sombra.sh:81–83,164,452–461]

```bash
#!/usr/bin/env bash
set -euo pipefail
cd /home/ronald/saas-hasner

D="$PWD/logs/RAMO2-HERANCA-VAO/sonda_dono4"
antes=/home/ronald/wt-codex-heranca-antes-123245
obra=/home/ronald/wt-codex-heranca-pouso-123245 [nao verificado]
script=sonda_dono4.py
export SOMBRA_TRAVA_TIMEOUT="${SOMBRA_TRAVA_TIMEOUT:-7200}"

falha() {
    printf 'SONDA_DONO4_FALHA %s\n' "$1" >&2
    exit 1
}

foto() {
    local sha
    sha=$(sha256sum .sombra_stamp) || return
    [[ ${sha%% *} == "$FOTO_CARIMBO" ]] &&
        [[ $(TZ=America/Sao_Paulo date +%F) == "$FOTO_DIA" ]]
}

arvore() {
    local dir=$1 sha=$2 atual extras
    atual=$(git --no-optional-locks -C "$dir" rev-parse HEAD) || return
    [[ $atual == "$sha" ]] || return 1
    git --no-optional-locks -C "$dir" diff --quiet HEAD -- app || return
    extras=$(git --no-optional-locks -C "$dir" ls-files --others \
        --exclude-standard -- app) || return
    [[ -z $extras ]]
}

filtra() {
    grep -E '^(SONDA_(LADO|FOTO|DADO|K6|DADOS_OK|K6_OK) |lavra_de_prod=OK )'
}

leitura() {
    docker run --rm --read-only --log-driver=none --workdir /app \
        --cpuset-cpus "$TESTE_CPUSET" --cpus 1 \
        --network sonda_leitura --env-file "$PWD/logs/.env_leitor" \
        -e DJANGO_SETTINGS_MODULE=config.settings.sombra \
        -e POSTGRES_DB=sombra -e TZ=America/Sao_Paulo \
        -e 'PGOPTIONS=-c default_transaction_read_only=on' \
        -e SONDA_DONO4_LEITOR=1 \
        --mount "type=bind,src=$SOMBRA_ARVORE,dst=/app,readonly" \
        --mount "type=bind,src=$PWD/logs/sombra,dst=/sombra,readonly" \
        saas-hasner-core:latest python -B -c '
import runpy
import django
from django.conf import settings

settings.LOGGING_CONFIG = None
django.setup()
from django_tenants.utils import schema_context

with schema_context("juliani"):
    runpy.run_path("/sombra/sonda_dono4.py")
'
}

par() {
    local modo=$1 lado dir
    foto || falha foto_antes
    arvore "$antes" a7db5c67ac0a0f274417c9dfbe2fd4d4997529d4 ||
        falha arvore_antes
    arvore "$obra" 848b71c763f557cdb0b2801b80a3b81ca4c46556 ||
        falha arvore_obra

    for lado in antes obra; do
        dir=$antes
        if [[ $lado == obra ]]; then dir=$obra; fi
        printf 'SONDA_LADO %s\n' "$lado"
        if [[ $modo == original ]]; then
            SOMBRA_ARVORE="$dir/app" bash bin/sombra.sh \
                --rodar "$script" "sonda_dono4_$lado" 2>&1 | filtra
        else
            SOMBRA_ARVORE="$dir/app" leitura 2>&1 | filtra
        fi
    done

    foto || falha foto_depois
    arvore "$antes" a7db5c67ac0a0f274417c9dfbe2fd4d4997529d4 ||
        falha arvore_antes_depois
    arvore "$obra" 848b71c763f557cdb0b2801b80a3b81ca4c46556 ||
        falha arvore_obra_depois
}

: "${FOTO_CARIMBO:?SHA-256 do carimbo original}"
: "${FOTO_DIA:?dia do diff original em Sao Paulo}"
: "${FOTO_LAVRA:?md5 e data_ref_prod do diff original}"
export FOTO_CARIMBO FOTO_DIA FOTO_LAVRA
[[ $FOTO_CARIMBO =~ ^[0-9a-f]{64}$ ]] || falha formato_carimbo
[[ $FOTO_LAVRA =~ ^md5=[0-9a-f]{32}\ data_ref_prod=[0-9]{4}-[0-9]{2}-[0-9]{2}$ ]] ||
    falha formato_lavra

if [[ ${1:-} == --dentro ]]; then
    [[ ${SOMBRA_TRAVA_HERDADA:-} == 1 ]] || falha trava
    par original
    exit
fi

[[ ${1:-} == --com-a-sombra ]] || falha modo
unset SOMBRA_TRAVA_HERDADA SOMBRA_TRAVA_ID

case "${2:-leitura}" in
    leitura)
        source bin/recursos.sh
        [[ -r logs/.env_leitor ]] || falha leitor_preexistente
        exec 8<logs/sombra.lock
        flock -x -w "$SOMBRA_TRAVA_TIMEOUT" 8 || falha trava
        saida=$(par leitura) || falha par_leitura
        ;;
    --wrapper-original)
        foto || falha foto_antes_do_wrapper
        saida=$(SOMBRA_ARVORE="$antes/app" bash bin/sombra.sh \
            --com-a-sombra RAMO2-HERANCA-VAO-sonda_dono4 -- \
            bash "$D/lanca.sh" --dentro </dev/null) || falha par_original
        mapfile -t lacres < <(grep '^lavra_de_prod=OK ' <<<"$saida")
        [[ ${#lacres[@]} == 3 ]] || falha quantidade_lacres
        for lacre in "${lacres[@]}"; do
            [[ $lacre == "lavra_de_prod=OK $FOTO_LAVRA" ]] || falha lavra_wrapper
        done
        ;;
    *) falha modo ;;
esac

python3 -B "$D/compara.py" "$FOTO_LAVRA" <<<"$saida"
```

### `logs/sombra/sonda_dono4_k6.py`

O total usa todas as linhas de `ExportacaoDominio` da tripla. O booleano vem de `competencia_entregue`, que resolve a vigência e a invalidação. O script lê os dois na mesma transação da geometria. [app/folha/export.py:661–699]

```python
from collections import defaultdict

from folha.export import competencia_entregue
from folha.models import ExportacaoDominio


def coletar_k6(colabs, meses, ano):
    por_empresa = defaultdict(list)
    for cid, colab in sorted(colabs.items()):
        por_empresa[colab.empresa_id].append(cid)

    linhas = []
    for empresa, ids in sorted(por_empresa.items()):
        for mes in meses:
            total = ExportacaoDominio.objects.filter(
                empresa_id=empresa, mes=mes, ano=ano,
            ).count()
            linhas.append({
                "empresa": empresa,
                "competencia": f"{mes:02d}/{ano}",
                "ids": ids,
                "ExportacaoDominio": total,
                "competencia_entregue": competencia_entregue(empresa, mes, ano),
            })
    return linhas
```

### `logs/sombra/sonda_dono4.py`

A sonda chama o fechamento real com `somente_leitura=True` e observa as chamadas em memória. Para o 82 distingue **dia publicado** de **dia usado na dobra**, e identifica separadamente a promoção feita no mensal. Para o 215 lê o marco efetivamente passado à tolerância, inclusive no turno partido, e colhe cada passagem pelo teto, inclusive quando há duas. A saída órfã leva o instante da batida e o motivo do adaptador. Quando o motor não publicou um dia para aquele par, o campo vem `null`. [a7db5c67a:app/ponto/services/fechamento.py:340–349,1069–1088] [848b71c76:app/ponto/services/fechamento.py:389–422,1109–1128,1162,1260–1267] [848b71c76:app/ponto/motor_calculo_v2.py:1150–1158,1918–1939,2350–2409,2590–2654,3277–3284,3390–3394] [app/ponto/adaptador_motor.py:24–45] [app/ponto/services/dia_pago.py:126–157]

```python
import inspect
import json
import logging
import os
import runpy
import sys
from datetime import timedelta, timezone as tz

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador
from inteligencia.models import MetricaSnapshot
from ponto import motor_calculo_v2 as M
from ponto.adaptador_motor import periodos_de_turnos
from ponto.janelas import janela_atual, janela_fechamento
from ponto.management.commands.e6_oraculo import InsumosDoDono
from ponto.services import fechamento as F
from ponto.services.dia_pago import _dia_de, dobra_da_folga_feriado
from ponto.services.esmeril_espelho import (
    CHAVE_LAVRA, CHAVE_LAVRA_DE_PROD, _md5_da_lavra,
)

IDS = (82, 114, 215, 278, 297, 446, 468, 922)
MESES = (10, 11, 12)
ANO = 2026
UTC3 = tz(-timedelta(hours=3))
CAMPOS = (
    "inconsistencias", "horas_reflexo_dsr", "horas_extras",
    "horas_extras_100", "horas_extras_100_feriado",
    "horas_saida_antecipada", "turnos_abertos",
)
MENSAL = F.recalcular_fechamento_mes.__code__
FATIA = F.apurar_por_fatia.__code__
BASE = M.MotorBase.calcular_mes.__code__
MOTORES = {
    BASE, M.MotorTurnoPartido.calcular_mes.__code__,
    M.MotorComercial.calcular_mes.__code__,
}
TETO = M.MotorBase._aplicar_teto_pontualidade.__code__
TOLERANCIA = M.MotorBase.aplicar_tolerancia.__code__
DOBRA_NORMAL = M.MotorBase._escrever_dobra_do_dia.__code__
DOBRA_FOLGA = dobra_da_folga_feriado.__code__
ADAPTADOR = periodos_de_turnos.__code__
VIA_AUTORIDADE = M._periodos_via_autoridade.__code__
FILTRO = getattr(F, "_batidas_na_borda_do_feriado", None)
COD_FILTRO = FILTRO.__code__ if FILTRO else None


def exige(condicao, motivo):
    if not condicao:
        raise RuntimeError(motivo)


def linha(funcao, texto):
    fonte, primeira = inspect.getsourcelines(funcao)
    achadas = [i for i, s in enumerate(fonte, primeira) if s.strip() == texto]
    exige(len(achadas) == 1, "gancho de linha ambiguo ou ausente")
    return achadas[0]


GAP = linha(M.MotorBase.calcular_mes, "if 0 <= _gap_h <= 6:")
RECORTE = linha(M.MotorBase.calcular_mes, "if data_ini and data_jornada < data_ini:")
SEM_MOVIMENTO = linha(F.recalcular_fechamento_mes, "if sem_movimento:")


def instante(dt):
    return M.localizar(dt).astimezone(UTC3).isoformat() if dt is not None else None


def par(e, s):
    return [instante(e), instante(s)]


def par_turno(t):
    return par(t.entrada.timestamp if t.entrada else None,
               t.saida.timestamp if t.saida else None)


def emitir(tag, valor):
    print(tag, json.dumps(valor, ensure_ascii=False, default=str), flush=True)


class Coleta:
    def __init__(self, cid):
        self.cid = cid
        self.fatias = []
        self.atual = None
        self.retidos = []
        self.dobras = {}
        self.tetos = {}
        self.marcos = {}
        self.cxr = []
        self.sem_movimento = None
        self.gap = False

    def trace(self, f, evento, arg):
        if evento != "call":
            return
        c = f.f_code
        pai = f.f_back
        if c in MOTORES and pai.f_code is FATIA and pai.f_back.f_code is MENSAL:
            s = f.f_locals
            exige(s["colaborador_id"] == self.cid, "colaborador fora do escopo")
            exige(self.atual is None, "fatia sobreposta")
            fatia = {
                "intervalo": [s["data_ini"], s["data_fim"]],
                "motor": type(s["self"]).__name__,
                "pares_retidos_no_filtro": self.retidos,
                "pareamento": [], "anomalias": [],
            }
            self.retidos = []
            self.atual = fatia
            self.fatias.append(fatia)
            return self.fim_fatia if c is not BASE else self.base
        if c is MENSAL or (c is COD_FILTRO and pai.f_code is FATIA):
            return self.mensal
        if self.atual is None:
            return
        if c is BASE:
            return self.base
        if c is ADAPTADOR and pai.f_code is VIA_AUTORIDADE:
            if pai.f_back.f_back.f_code is BASE:
                return self.adaptador
        if self.cid == 215 and c is TETO:
            dados = f.f_locals
            mapa = dados["dia_por_periodo"]
            antes = [(p, p.minutos_saida_antecipada, mapa.get(id(p)))
                     for p in dados["resultado"].periodos]

            def fim_teto(frame, evento, arg):
                if evento == "return":
                    for p, valor, dia in antes:
                        self.tetos.setdefault(id(p), []).append({
                            "dia_usado": dia,
                            "antes_min": valor,
                            "depois_min": p.minutos_saida_antecipada,
                        })
                return fim_teto

            f.f_trace_lines = False
            return fim_teto
        if self.cid == 215 and c is TOLERANCIA:
            periodo = pai.f_locals.get("periodo")
            if pai.f_code is M.MotorTurnoPartido.calcular_mes.__code__:
                periodo = pai.f_locals.get("_melhor")
            if periodo is not None:
                self.marcos[id(periodo)] = instante(f.f_locals["prevista_saida"])
        if self.cid == 82 and c is DOBRA_NORMAL:
            dados = pai.f_locals
            dia = dados.get("dia_par", dados.get("dia"))
            for p in f.f_locals["periodos"]:
                self.dobras[id(p)] = ("periodo_normal", dia)
        return

    def fim_fatia(self, f, evento, r):
        if evento == "return":
            exige(r is not None, "motor sem resultado")
            exige(list(r.anomalias) == [a["motivo"] for a in self.atual["anomalias"]],
                   "anomalias do motor e do adaptador divergiram")
            self.atual["_resultado"] = r
            self.atual = None
        return self.fim_fatia

    def base(self, f, evento, arg):
        if evento == "line" and f.f_lineno == GAP:
            self.gap = 0 <= f.f_locals["_gap_h"] <= 6
        if evento == "line" and f.f_lineno == RECORTE:
            s = f.f_locals
            e, saida, dia = s["entrada"], s["saida"], s["data_jornada"]
            entrada_local = M.localizar(e)
            ramo = "dia_do_juiz"
            if self.gap:
                if s.get("dia_da_virada") is not None:
                    ramo = "virada_confirmada"
                elif s.get("cobertura"):
                    ramo = "cobertura"
                elif s.get("turno_distinto_no_feriado"):
                    ramo = "turnos_distintos_no_feriado"
                else:
                    ramo = "heranca_do_anterior"
            self.atual["pareamento"].append({
                "par": par(e, saida),
                "dia_do_juiz": s["_dia_turno_juiz"].get(
                    entrada_local, entrada_local.date()),
                "dia_atribuido_antes_do_recorte": dia,
                "ramo": ramo,
                "recortado": not s["data_ini"] <= dia <= s["data_fim"],
            })
            self.gap = False
        if f.f_back.f_code is FATIA:
            self.fim_fatia(f, evento, arg)
        return self.base

    def adaptador(self, f, evento, arg):
        if evento == "return":
            pontas = []
            for t in f.f_locals["turnos"] or ():
                if t.entrada is None and t.batidas:
                    pontas.append((par(None, t.batidas[0].timestamp), t.data_turno))
                elif t.entrada is not None and t.saida is None:
                    pontas.append((par_turno(t), t.data_turno))
            exige(len(arg[1]) == len(pontas), "anomalia sem ponta identificada")
            self.atual["anomalias"] = [
                {"par": p, "dia_do_turno": d, "motivo": motivo}
                for (p, d), motivo in zip(pontas, arg[1])
            ]
        return self.adaptador

    def mensal(self, f, evento, arg):
        if f.f_code is COD_FILTRO and evento == "return":
            s = f.f_locals
            self.retidos = [
                {"par": par_turno(t), "dia_do_turno": t.data_turno}
                for t in s.get("fechados", ())
                if t.data_turno in s.get("fora", ())
            ]
        if f.f_code is MENSAL and evento == "line" and f.f_lineno == SEM_MOVIMENTO:
            s = f.f_locals
            self.sem_movimento = s["sem_movimento"]
            self.cxr = [
                x["dia"] for x in s["resultado"].dias_cadastro_x_realidade
                if isinstance(x, dict) and x.get("dia") is not None
            ]
            if self.cid == 82:
                mapa = s["resultado"].dia_da_jornada
                for ft, minutos, _ in s.get("_dobra_fer", ()):
                    p = ft.periodo
                    self.dobras[id(p)] = (
                        "folga_promovida", _dia_de(p, mapa), minutos,
                    )
        return self.mensal

    def serializar(self, colab, inicio, fim, agora):
        insumos = {}
        donos = {}

        def dono(dia):
            if dia is None:
                return "[nao verificado]"
            if dia not in donos:
                janela = janela_atual(dia, colab.empresa)
                if janela not in insumos:
                    cxr = self.cxr if janela == (inicio, fim) else None
                    insumos[janela] = InsumosDoDono(
                        colab, *janela, timezone.localdate(agora),
                        agora=agora, cxr=cxr,
                    )
                donos[dia] = insumos[janela].dono(dia) or "[nao verificado]"
            return donos[dia]

        for fatia in self.fatias:
            r = fatia.pop("_resultado")
            publicados = {} [nao verificado]
            fatia["pares"] = []
            for classe, periodos in (("normal", r.periodos), ("folga", r.periodos_ft)):
                for p in periodos:
                    pid = id(p)
                    dia = r.dia_da_jornada.get(pid)
                    pontas = par(p.entrada, p.saida)
                    row = {"par": pontas, "dia_da_jornada": dia, "classe": classe}
                    publicados.setdefault(tuple(pontas), set()).add(dia) [nao verificado]

                    if self.cid == 82:
                        gravada = self.dobras.get(pid)
                        if classe == "normal" and p.minutos_extra_100_feriado > 0:
                            exige(gravada is not None, "dobra normal sem escritor")
                            row["dobra"] = {
                                "origem": gravada[0], "dia": gravada[1],
                                "minutos": p.minutos_extra_100_feriado,
                            }
                        if classe == "folga" and gravada and gravada[0] == "folga_promovida":
                            row["dobra"] = {
                                "origem": gravada[0], "dia": gravada[1],
                                "minutos": gravada[2],
                            }
                        if "dobra" in row:
                            row["dono_L099"] = dono(row["dobra"]["dia"])

                    if self.cid == 215:
                        row.update(
                            aberto=p.turno_aberto,
                            marco_saida=self.marcos.get(pid),
                            teto=self.tetos.get(pid, []),
                            antecipada_final_min=p.minutos_saida_antecipada,
                        )
                        if p.turno_aberto or p.minutos_saida_antecipada or any(
                            t["antes_min"] or t["depois_min"] for t in row["teto"]
                        ):
                            row["dono_L099"] = dono(dia)
                    fatia["pares"].append(row)

            for a in fatia["anomalias"]:
                candidatos = publicados.get(tuple(a["par"]), set()) [nao verificado]
                a["dia_da_jornada"] = next(iter(candidatos)) if len(candidatos) == 1 else None
                a["dono_L099"] = dono(a["dia_da_jornada"] or a["dia_do_turno"])

            if self.cid in (82, 215):
                for p in fatia["pareamento"]:
                    if p["recortado"]:
                        p["dono_L099"] = dono(p["dia_atribuido_antes_do_recorte"])
        return self.fatias


def lavra():
    dados = {}
    for chave in (CH

[truncado em 20000 de 30691 caracteres]

## 03/12 15:05 · sessao d4385737e0b2 · ROTA-PISTA-PRIMEIRO · censo · origem=Code

RESUMO: A inteira de pouso elegível já vai à pista3 nesta cópia. A fatia (2) troca o host fixo pela escolha por vaga, usa a lista de montagem para excluir resíduos e vincula a coleta ao host que aceitou o job. `bin/suite.sh:119–151,445–512,538–548,681–691,714–720`

## ESCRITORES

- **Entrada e pouso inteiro.** `_RP_POUSO=1` quando há `--dir`, motivo `pouso <OBRA>` e o argv efetivo tem exatamente as `LABELS` da régua. A inteira já entra em `_rota_pista`. O ramo `0:pouso*` manda à VM a seleção fora da inteira certificável. Sem `--dir`, a execução segue pelo caminho local. `--seco` termina antes da rota. `bin/suite.sh:302–318,679–692,721–723,758–768`
- **Escolha e estimativa.** `_rota_pista` fixa `pista3` no `ping`, no `estado` e no `espera` dos jobs já terminados usados para estimar a fila. O cálculo atual usa duas vagas, o relógio do `ping` e a maior duração válida entre até cinco jobs `fim`. Considera vaga imediata quando `rodando + fila < 2`. O limite é 1.800 s, reduzido por `--espera` quando menor. `_rota_vm` carimba a decisão e libera o caminho da trava. `bin/suite.sh:354–358,462–512,691,758–762`
- **Pedido e aceite.** O sítio correspondente a `_pede_pista` está dentro de `_rota_pista`. Ele publica `refs/pista/<sha>`, monta `pede <sha> [--parallel N] --only <labels>` e envia à `pista3`. Um ID válido é aceite mesmo com SSH não zero. A linha atual registra `job` e `sha`. Definição separada de `_pede_pista` [nao verificado]. `bin/suite.sh:537–549`
- **Coleta e retorno.** Há dois `espera` pós-aceite, um para pouso e outro para as demais suites, e dois `log`, com `pista3` fixo nos quatro. O pouso entrega os arquivos brutos ao certificador. Hoje, espera verde com certificador rc 1 ou vermelho remoto comprovado leva à VM. Falha de coleta ou do certificador fora do rc 1 segue pela saída de infra. `bin/suite.sh:357–358,550–624,625–649,654–676,820`
- **Bind da VM e lista do `--na-vez`.** Para pouso com SHA fixado, a VM extrai `app/` do commit. Para outra cópia, usa seu `app/`. A porta `bin/arvore_do_push.sh --montagem` escreve os destinos auxiliares, `_alvos_da_montagem` extrai `ALVOS`, e `_run` passa esses alvos ao `--na-vez` sob a trava. O `--na-vez` limpa pontos vazios e remede a cópia. Os destinos emitidos são `staticfiles` quando disponível, `.ruff_cache`, `.hypothesis`, `.mypy_cache`, `logs` e `media`. `__pycache__` e `.py[co]` já são tratados no filtro `_ignorados_app` usado pela remedição. `bin/arvore_do_push.sh:50–55,80–82,94–101` · `bin/suite.sh:49–95,119–151,703–723,752–765`

## LEITORES

- **`bin/pista_certifica.sh`.** Recebe SHA, arquivo de log e arquivo de recibo. Os exemplos usam `ssh pista`, mas a interface não recebe host e a execução atual já entrega provas buscadas na `pista3`. A origem correta é responsabilidade de quem coleta. `bin/pista_certifica.sh:13–29,59–72` · `bin/suite.sh:560,627,656`
- **`bin/volta_intermediaria.sh`.** Chama `suite.sh --dir … --volta …`, captura a saída no `.log` e decide pelo rc. Qualquer rc além de `0`, `3` e `75` entra no vermelho dos testes, inclusive `71`. Não precisa interpretar o novo campo `host=`. `bin/volta_intermediaria.sh:32–53`
- **`bin/acorda.py` e `ACORDA_*`.** Arquivo ausente da cópia. Leitura de `ACORDA_*` em `_pede_pista` e qualquer consumidor ACORDA do novo aceite [nao verificado]. O pedido visível em `suite.sh` usa SHA, paralelismo e labels. `bin/suite.sh:537–548`
- **Selos e outros leitores.** O SSH falso do selo de rota consome apenas `pista3` e descarta o host ao gravar a chamada. O selo de pouso e o C16 também esperam o formato antigo do aceite. O certificador tem selo próprio para a forma do recibo. O disjuntor e o selo de agente tratam comandos manuais `ssh pista espera/estado`. O guia de chat também mostra o aceite antigo. `bin/tests/test_suite_rota_pista.sh:43–49,177,195,274,287,506` · `bin/tests/test_suite_pouso_na_pista.sh:370–376` · `bin/tests/test_suite_pista_c16.sh:64,213,220` · `bin/tests/test_pista_certifica.sh:48–59` · `bin/disjuntor.py:2779–2782,2975–2982,3001–3011` · `bin/tests/test_agente_no_modelo.sh:264–302` · `app/docs/MODO-CHAT-CODEX.md:53–57`

**Censo dos dois greps.** A cópia não tem `.git`, então rodei `git grep --no-index -nw pista3` e `git grep --no-index -n "ssh pista"` em `bin/` e na skill. São **77** e **21** linhas, **97 linhas distintas em 9 arquivos**, com uma interseção em `bin/suite.sh:337`. Em `bin/tests/`, são **73 linhas distintas em 5 selos**. A busca literal com espaço final, `"ssh pista "`, dá **16** linhas. O hash do Git e o arquivo do aval em `logs/AVAIS-0303/rota_pista_primeiro_0312_1445.txt` ficam [nao verificado]. Usei a transcrição fornecida.

| Arquivo | `pista3` como palavra | `ssh pista` como trecho |
|---|---|---|
| `bin/tests/test_suite_rota_pista.sh` | 6 · 45, 47, 309, 315, 506, 526 | 1 · 6 |
| `bin/tests/test_suite_pouso_na_pista.sh` | 54 · 120, 129, 166, 184, 197, 251, 268, 284, 370, 371, 372, 379, 390, 391, 392, 402, 403, 406, 420, 421, 429, 432, 437, 452, 453, 463, 479, 480, 491, 493, 535, 536, 551, 552, 568, 569, 591, 598, 616, 618, 684, 685, 759, 810, 811, 831, 849, 852, 855, 862, 867, 932, 1028, 1130 | 0 |
| `bin/tests/test_suite_pista_c16.sh` | 3 · 64, 68, 213 | 0 |
| `bin/tests/test_pista_certifica.sh` | 0 | 1 · 48 |
| `bin/tests/test_agente_no_modelo.sh` | 0 | 8 · 18, 24, 264, 272, 277, 279, 301, 302 |
| `bin/suite.sh` | 12 · 31, 333, 337, 462, 466, 488, 542, 560, 586, 627, 630, 669 | 2 · 26, 337 |
| `bin/pista_certifica.sh` | 0 | 2 · 14, 15 |
| `bin/disjuntor.py` | 0 | 6 · 2781, 2962, 2981, 3002, 3005, 3010 |
| `.claude/skills/suite-e-pistas/SKILL.md` | 2 · 3, 18 | 1 · 45 |

O `PISTA3` maiúsculo da linha 16 da skill fica fora do primeiro grep. A referência congelada do selo de regras também usa `PISTA3` maiúsculo. `.claude/skills/suite-e-pistas/SKILL.md:16` · `bin/tests/claude_md_regras.ref:150` · `bin/tests/test_claude_md_regras_preservadas.sh:44`

## DECISÕES

**(a) Escolha.** Pela ordem do aval raspado e da instrução de 14:59, escolha `pista3` com vaga, senão `pista` com vaga. Se ambas estiverem cheias, escolha a menor estimativa válida dentro do limite. Na decisão por capacidade, a VM só entra quando ambas estiverem fora ou acima do limite, inclusive uma fora e a outra acima. Use relógio, estado e amostras do próprio host. Uma pista indisponível, sozinha, não encerra a escolha. Capacidade real da pista 2, contrato do lançador remoto e estimativa sem amostra válida em produção [nao verificado]. `bin/suite.sh:462–512` · `bin/tests/test_suite_pouso_na_pista.sh:601–624`

**(b) Pouso inteiro.** Use a entrada que já encaminha `pouso <OBRA>` inteiro com `--dir` à rota. A mudança nessa entrada é fazê-la escolher entre as duas pistas e certificar no host escolhido. Os outros pontos de desvio que o construtor precisa enxergar são incompatibilidade de chamada ou cópia, falha de foto/ref/pedido, recusa da certificação e vermelho remoto. Na regra nova, uma recusa do certificador impede o verde e, por si só, não autoriza VM. `bin/suite.sh:431–461,518–548,654–691`

**(c) Resíduos.** Faça a rota e a remedição consumirem a mesma fonte. Os seis destinos vêm de `--montagem` e já são lidos por `_alvos_da_montagem`. Reuse também a exclusão existente de `__pycache__` e `.py[co]`. Hoje `ALVOS` serve à limpeza de pontos vazios, enquanto `_ignorados_app` ainda usa um filtro mais estreito. Use a fonte compartilhada para que resíduos tanto `!!` quanto `??` não desqualifiquem o pouso nem entrem na foto junto com mudanças de fonte. Preserve a detecção de código alterado e de ignorados fora do conjunto. A classificação depende dos destinos da porta, inclusive quando o bind opcional de `staticfiles` não é emitido. `bin/arvore_do_push.sh:50–55,80–82` · `bin/suite.sh:74–95,119–151,445–456,514–537,717–720` · `.gitignore:2–3,12–13,53–54`

**(d) Aceite.** Imprima `ROTA PISTA: host=<h> job=<id> sha=<40>` assim que houver ID válido, inclusive quando vier com rc 255 do SSH. Passe o host do aceite a todas as releituras de `espera` e `log`. A estimativa pré-aceite usa o host de cada amostra. Falha de transporte pós-aceite segue como infra do mesmo job, rc 71. `bin/suite.sh:358,483–503,542–548,558–586,625–635`

**(e) Certificação nas duas.** O mesmo juiz compara, em **cada** pista, `AMBIENTE imagem_camadas` com o digest das `RootFS.Layers` da imagem da VM. Também confere SHA, ID comum ao log e ao recibo, `rc=0` e `oom=0` únicos, cada label da régua uma vez e `Ran = Found − podados`. O mínimo é coletar do host do aceite o log e o recibo do mesmo ID, com os campos exigidos, e chamar o certificador atual. Se um lançador não publicar a prova, o ajuste é no lançador. Paridade real de camadas e recibos reais dos dois hosts [nao verificado]. `bin/pista_certifica.sh:41–72,79–108` · `bin/recursos.sh:145–175` · `app/core/tests/test_ambiente_do_run.py:50–56` · `bin/suite.sh:656`

**(f) Chromium.** O reconhecimento de “vermelho só do smoke Chromium” **não existe hoje** na rota. O ramo atual reconhece vermelho genérico por `FAILED`, `Ran` positivo e SHA, depois de conferir o job. Nesse ponto, identifique os testes que falharam no log completo do job encerrado e só refaça em `pista` se todas as falhas forem do smoke Chromium. A repetição é um novo pedido do mesmo SHA e seleção, com aceite e provas próprios. A forma do vermelho no log de produção [nao verificado]. `bin/suite.sh:615–649,654–672` · `bin/tests/test_suite_rota_pista.sh:135` · `app/core/tests/test_smoke_chromium.py:124,146`

## CASOS DO SELO

O construtor faz o SSH falso registrar **host, comando e argumentos**, com estado e recibos independentes por host. A infraestrutura atual já registra a trava e usa o certificador real no caso de pouso. `bin/tests/test_suite_rota_pista.sh:31–69,149–161,309–324`

| Caso | Prova esperada e mutante |
|---|---|
| **Pouso → pista** | Com ambas livres, `pouso SELO` pede uma vez a `pista3` com SHA do HEAD e todas as labels, certifica e não chama a trava. **Mutante:** força o pouso inteiro à VM, como `inteira_pouso_na_vm`. `bin/tests/test_suite_rota_pista.sh:309–324,525–526` |
| **Cache → pista** | Com conteúdo nos sete diretórios, exercite resíduos ignorados e não rastreados. O pouso mantém o SHA do HEAD e certifica na pista. Em recorte com fonte alterada junto, a foto leva a fonte e deixa os resíduos de fora. **Mutante:** desliga a exclusão compartilhada e devolve VM, rc 3 ou foto contaminada. `bin/suite.sh:445–456,514–537` · `bin/tests/test_suite_rota_pista.sh:274,468` |
| **Pista3 cheia, pista 2 com vaga → pista 2** | Mesmo com estimativa aceitável na `pista3`, o único `pede` vai a `pista`, sem trava. **Mutante:** escolhe a primeira estimativa aceitável antes de consultar a outra vaga ou fixa o pedido em `pista3`. `bin/suite.sh:462–512,542` · `bin/tests/test_suite_rota_pista.sh:53–64` |
| **Pistas cheias → VM** | Com as duas estimativas acima do limite, sai `ROTA VM`, sem `pede`, e a trava roda uma vez. Na borda, com as duas cheias e estimativas distintas dentro do limite, ganha a menor. **Mutantes:** ignora o limite e pede; escolhe a primeira estimativa válida mesmo quando a segunda é menor. `bin/suite.sh:475–512` · `bin/tests/test_suite_rota_pista.sh:338–340` |
| **Espera/log no host do aceite** | `pista` aceita, inclusive na variante com ID válido e rc 255. A linha traz `host=pista` e toda coleta desse ID permanece em `pista`. **Mutantes:** fixa só `espera` ou só `log` em `pista3`; omite `host=` do aceite. `bin/suite.sh:542–548,560,586,627,630` · `bin/tests/test_suite_rota_pista.sh:60–65,170–177,517–520` |

## SKILL

**Substituir o parágrafo da rota em torno da linha 16**. `.claude/skills/suite-e-pistas/SKILL.md:15–19` · `bin/suite.sh:475–512,542–548,679–691`

> A rota de suite com `--dir` atende recortes `--only` e `--volta` e inteiras `--motivo "pre-opus <OBRA>"` e `--motivo "pouso <OBRA>"`. Escolhe `pista3` com vaga, depois a pista 2 (`pista`) com vaga. Com as duas cheias, escolhe a menor estimativa até a vaga dentro do limite. A VM entra pela trava quando ambas estão fora ou acima do limite. A rota lê os resíduos pela mesma fonte do `--na-vez`. No aceite sai `ROTA PISTA: host=<h> job=<id> sha=<40>`. `espera` e `log` usam esse host. Falha de transporte após o aceite sai `ERRO-INFRA PISTA` rc 71. Vermelho só do smoke Chromium na pista3 refaz na pista 2 depois de encerrado o primeiro job. [nao verificado]

**Substituir a linha PISTA 2.** `.claude/skills/suite-e-pistas/SKILL.md:45` · `bin/pista_certifica.sh:41–72,79–108`

> PISTA 2 (`ssh pista`) e pista3 certificam o pouso inteiro com `bin/pista_certifica.sh <sha> <log> <saida-do-espera>` rc 0. Colha log e recibo do mesmo job, no host do aceite. As três provas são camadas da imagem iguais às da VM, `AMBIENTE sha=` igual ao SHA do pouso e execução inteira com todas as `LABELS` uma vez, `Ran = Found − QUARENTENA-PODADO`, `rc=0` e `oom=0` no recibo.

**Proibido no diff** — `try/except` novo ou qualquer `except`, segunda lista, interruptor por ambiente, mover job em voo e aval por rodada. As proibições adicionais vêm do pedido e do aval transcrito, cujo arquivo original fica [nao verificado]. `bin/suite.sh:352,79–95,542–548`

_9958 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
