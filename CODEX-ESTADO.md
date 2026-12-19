# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 14:11** · publicado em **19/12/2026 14:11** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 14:11 · sessao 22a69df1f5f6 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: verde 0 | proximo: executar as duas sondas na sombra e comparar [nao verificado] | onde: app/ponto/propositor.py:341

## 1. Universo

O universo é composto pelos pares distintos `(colaborador_id, data_turno)` de `TurnoMaterializado` com entrada presente e saída ausente, incluindo colaboradores inativos, sem limite de competência. A consulta do veto alcança o dia solicitado e sua véspera. Cada dia materializado será julgado individualmente, inclusive quando o `all()` do veto interromperia a avaliação. `app/chamados/reconciliador.py:84-116`.

| Leitor | Alcance incluído |
|---|---|
| Reconciliador | Chamados vivos com premissa de turno e perguntas órfãs reatáveis. `app/chamados/reconciliador.py:246-312`, `1842-1981` |
| Disputa emissão | Candidatos que chegam ao desempate pelo turno. `app/chamados/services/disputa_emissao.py:102-167`, `238-248` |
| Alertas de turno | Chamados encontrados pelo resolvedor de turnos encerrados. `app/ponto/management/commands/processar_alertas_turno.py:75-88`, `153-218` |
| Reconciliar fantasmas | Chamados vivos dos módulos-alvo com dia estruturado. `app/ponto/management/commands/reconciliar_fantasmas.py:154-177`, `227-239` |
| Auditor A4 | Chamados encerrados reabríveis, com furo apurado. Seus dias entram no universo e recebem a indicação do leitor A4. `app/chamados/management/commands/auditar_invariantes_chamados.py:1361-1379`, `1404-1455` |

## 2. Assinaturas conferidas

Encontrei ambas as árvores locais. As assinaturas abaixo coincidem, inclusive os números das linhas, na main `5140f952b` e na cópia `119edc4afd38ce4e281ae28369be6460c437a2ba`.

| Função | Assinatura e localização nas duas árvores |
|---|---|
| Completude | `dia_posicional_completo(colab, dia)` — `app/ponto/propositor.py:341` |
| Veto | `turnos_abertos_de(colab, dia)` — `app/chamados/reconciliador.py:84` |
| Turno específico | `turno_do_chamado_aberto(ch, *, dia=None)` — `app/chamados/reconciliador.py:119` |
| Janela aberta | `_tem_turno_aberto(colab, dia=None)` — `app/chamados/reconciliador.py:160` |
| Premissa | `_premissa_viva(ch)` — `app/chamados/reconciliador.py:307` |
| C1 | `lavrar_sem_turno_aberto(p, colab=None, dia=None)` — `app/chamados/reconciliador.py:343` |
| Órfãs | `perguntas_orfas_reatavies(colab)` — `app/chamados/reconciliador.py:1842` |
| Reatamento | `reatar_pergunta_orfa(p, colab)` — `app/chamados/reconciliador.py:1890` |
| Dia do chamado | `dia_do_fato(chamado, fortes=False, *, so_contexto=False, estruturado=False)` — `app/chamados/juizes.py:90` |
| Vitalidade | `pergunta_viva(p, hoje=None, *, carga=None, agora=None)` — `app/chamados/juizes.py:936` |
| Resposta | `pergunta_respondida(p)` — `app/chamados/juizes.py:1745` |
| Leitura composta | `composta(cls, p, *, agora=None)` — `app/chamados/models.py:5150` |
| Fato da classe | `fato_da_classe(modulo_origem, subcategoria=None)` — `app/chamados/catalogo/premissa.py:138` |
| Competência | `competencia_do_fato(colaborador, quando)` — `app/ponto/services/fechamento.py:1991` |
| Exportação | `empresas_exportadas_no_escopo(mes, ano, empresa_id=None, colaborador_ids=None, *, empresa_ids=None)` — `app/ponto/services/fechamento.py:1867` |
| Guarda | `empresas_com_competencia_guardada(mes, ano, empresa_id=None, colaborador_ids=None, *, empresa_ids=None, exportadas=None)` — `app/ponto/services/fechamento.py:1932` |

A assinatura interna de `dia_das_batidas` mudou. A sonda consulta o coletor comum às duas revisões, `dia_posicional_completo`. `app/ponto/turnos.py:3027`, `app/ponto/propositor.py:341`.

**Intercepção do c1.** A sonda executa também as guardas internas de `carimbar`, inclusive o segundo julgamento do C6, e interrompe o ato na entrada de `DecisaoPergunta.registrar`. Nesse ponto, todas as guardas anteriores à persistência já foram ultrapassadas. `app/chamados/reconciliador.py:343-419`, `app/chamados/models.py:3802-3940`, `5296-5308`.

## 3. Sonda

`resposta` representa a completude para `dia`, a premissa para `chamado` e a vitalidade C6 para `pergunta`. `c1_no_reatar=null` identifica o caso em que o fluxo real escolheu outro ramo antes do c1. `c1` contém o resultado da consulta isolada ao c1. `app/ponto/propositor.py:341`, `app/chamados/reconciliador.py:307-312`, `1890-2000`, `app/chamados/juizes.py:936`.

```python
import io
import json
import logging
import sys
import traceback
from collections import defaultdict
from contextlib import redirect_stdout, redirect_stderr
from datetime import date, datetime, timedelta
from functools import lru_cache
from unittest.mock import patch

AGORA = datetime.fromisoformat("2026-12-19T14:00:00-03:00")
UM_DIA = timedelta(days=1)
TIPOS = ("dia", "chamado", "pergunta", "alerta", "a4")


class C1Escolheu(BaseException):
    pass


class OutroRamo(BaseException):
    pass


class DiaIndeterminado(Exception):
    pass


def erro_seguro(exc):
    quadros = traceback.extract_tb(exc.__traceback__)
    if quadros:
        q = quadros[-1]
        nome = q.filename
        if "/app/" in nome:
            nome = "app/" + nome.rsplit("/app/", 1)[1]
        else:
            nome = nome.rsplit("/", 1)[-1]
        local = f"{nome}:{q.lineno}"
    else:
        local = None

    return {"erro": type(exc).__name__, "linha": local}


def linha_base(tipo, identificador, cid, dia=None):
    return {
        "tipo": tipo,
        "id": identificador,
        "colab_id": cid,
        "dia": dia.isoformat() if dia else None,
        "resposta": None,
        "competencia": None,
        "empresa_id": None,
        "exportada": None,
        "guardada": None,
    }


def totais(linhas):
    resultado = {
        tipo: {"total": 0, "erros": 0}
        for tipo in TIPOS
    }
    for linha in linhas:
        t = resultado[linha["tipo"]]
        t["total"] += 1
        t["erros"] += int("erro" in linha)
    return {"tipo": "totais", "por_tipo": resultado}


def coletar():
    # Infraestrutura do molde x_coleta.py fornecido.
    from django.contrib.auth.models import User
    from django.db import connection, transaction
    from django.utils import timezone
    from django_tenants.utils import schema_context

    from colaboradores.models import Colaborador
    from colaboradores.queries import colaboradores_em_uso
    from core.constants import isento_ponto
    from core import utils as core_utils
    from escala.models import FuroDiario

    from chamados import reconciliador as rec
    from chamados import juizes
    from chamados.catalogo import premissa
    from chamados.catalogo.motor import VIVOS, TERMINAIS, decidir
    from chamados.models import ChamadoColaborador, DecisaoPergunta
    from chamados.services import disputa_emissao, fio

    from ponto.models import TurnoMaterializado
    from ponto.propositor import dia_posicional_completo
    from ponto.services import fechamento
    from ponto.management.commands import processar_alertas_turno

    # Modelos:
    # app/ponto/models.py:1244
    # app/chamados/models.py:41,3005
    # app/colaboradores/models.py:283,321
    # app/escala/models.py:2040

    linhas = []
    bruto = defaultdict(set)
    origens = defaultdict(set)
    extras_chamado = defaultdict(set)
    atual = None

    veto_real = rec.turnos_abertos_de
    c1_real = rec.lavrar_sem_turno_aberto

    codigo_alerta = (
        processar_alertas_turno.Command
        ._resolver_chamado_do_turno.__code__
    )
    codigo_desempate = disputa_emissao._desempatar_pelo_turno.__code__

    @lru_cache(maxsize=None)
    def estado_competencia(empresa_id, mes, ano):
        # app/ponto/services/fechamento.py:1867,1932
        ids = [empresa_id]
        exportadas = set(
            fechamento.empresas_exportadas_no_escopo(
                mes, ano, empresa_ids=ids,
            )
        )
        guardadas = set(
            fechamento.empresas_com_competencia_guardada(
                mes, ano,
                empresa_ids=ids,
                exportadas=exportadas,
            )
        )
        return empresa_id in exportadas, empresa_id in guardadas

    def classificar_competencia(linha, colab):
        linha["empresa_id"] = colab.empresa_id
        if linha["dia"] is None:
            raise DiaIndeterminado()

        # app/ponto/services/fechamento.py:1991
        mes, ano = fechamento.competencia_do_fato(
            colab, date.fromisoformat(linha["dia"]),
        )
        linha["competencia"] = f"{ano:04d}-{mes:02d}"
        (
            linha["exportada"],
            linha["guardada"],
        ) = estado_competencia(colab.empresa_id, mes, ano)

    def janela_bruta(cid, dia):
        return bruto[cid].intersection((dia - UM_DIA, dia))

    def observar_veto(colab, dia):
        # Observa a entrada da funcao REAL.
        # app/chamados/reconciliador.py:84-116
        cid = getattr(colab, "pk", colab)
        dias = janela_bruta(cid, dia)

        if atual is not None and dias:
            fonte = atual["fonte"]
            chamador = sys._getframe(1)

            # As duas funcoes recebem o turno pelo veto, mas nao
            # entregam o chamado ao observador. Capturamos os objetos
            # que o leitor real ja selecionou.
            # app/chamados/services/disputa_emissao.py:138-167
            if chamador.f_code is codigo_desempate:
                fonte = "disputa_emissao"
                for ch, _ in chamador.f_locals["cands"]:
                    extras_chamado[ch.pk].add(
                        (fonte, dia.isoformat())
                    )

            # app/ponto/management/commands/processar_alertas_turno.py:164-207
            elif chamador.f_code is codigo_alerta:
                fonte = "processar_alertas_turno"
                ch = chamador.f_locals["_ch"]
                extras_chamado[ch.pk].add(
                    (fonte, dia.isoformat())
                )
                atual["linha"]["chamado_id"] = ch.pk

            atual["consultas"].add(dia.isoformat())
            atual["leitores"].add(fonte)

            for d in dias:
                origens[(cid, d)].add(fonte)

        return veto_real(colab, dia)

    def observar_log(logger, registro):
        # Captura excecoes registradas pelos leitores sem emitir
        # mensagem, contexto ou texto pessoal.
        # app/core/observ.py:73-85
        if atual is not None and registro.exc_info:
            exc = registro.exc_info[1]
            if exc is not None:
                atual["falhas"].append(erro_seguro(exc))

    def medir(linha, colab, fonte, operacao):
        nonlocal atual
        atual = {
            "linha": linha,
            "fonte": fonte,
            "consultas": set(),
            "leitores": set(),
            "falhas": [],
        }

        manter = False
        try:
            # Savepoint por item. Uma falha SQL nao inutiliza
            # a transacao de leitura da frota inteira.
            try:
                with transaction.atomic():
                    manter = bool(operacao())
            except Exception as exc:
                atual["falhas"].append(erro_seguro(exc))

            if manter or atual["falhas"]:
                try:
                    with transaction.atomic():
                        classificar_competencia(linha, colab)
                except Exception as exc:
                    atual["falhas"].append(erro_seguro(exc))

                linha["dias_consulta_veto"] = sorted(
                    atual["consultas"]
                )
                linha["leitores"] = sorted(atual["leitores"])

                if atual["falhas"]:
                    falhas = atual["falhas"]
                    linha.update(falhas[0])
                    linha["falhas"] = falhas

                linhas.append(linha)
        finally:
            atual = None

    def usuario_sistema_leitura():
        # Intercepta o get_or_create da funcao original.
        # app/core/utils.py:6-17
        return User.objects.get(username="sistema")

    def simular_c1(p, colab=None, dia=None):
        def parar_registro(linhas_ato, *, projecao=None):
            # app/chamados/models.py:3929-3940,5296
            if (
                linhas_ato
                or projecao is None
                or projecao[0] is not p
                or p.via_resolucao != p.VIA_SEM_TURNO_ABERTO
            ):
                raise RuntimeError()

            raise C1Escolheu()

        with (
            patch.object(
                core_utils, "get_user_sistema",
                new=usuario_sistema_leitura,
            ),
            patch.object(
                DecisaoPergunta, "registrar",
                new=parar_registro,
            ),
        ):
            try:
                # app/chamados/reconciliador.py:343
                return c1_real(p, colab=colab, dia=dia)
            except C1Escolheu:
                return True

    def medir_orfa(p, colab, linha):
        # Juiz de resposta composta.
        # app/chamados/models.py:5150
        # app/chamados/juizes.py:1745
        if juizes.pergunta_respondida(DecisaoPergunta.composta(p)):
            return False

        # app/chamados/juizes.py:936
        linha["resposta"] = juizes.pergunta_viva(p)
        linha["c1"] = None
        linha["c1_no_reatar"] = None
        linha["destino_escolhido_id"] = None

        def observar_c1(pergunta, colab=None, dia=None):
            if linha["dia"] is None and dia is not None:
                linha["dia"] = dia.isoformat()

            resultado = simular_c1(
                pergunta, colab=colab, dia=dia,
            )
            linha["c1_no_reatar"] = resultado
            linha["c1"] = resultado
            return resultado

        def parar_costura(pergunta, chamado, *args, **kwargs):
            # app/chamados/services/fio.py:1114
            linha["destino_escolhido_id"] = chamado.pk
            raise OutroRamo()

        def parar_c2(pergunta, colaborador, dia):
            # app/chamados/reconciliador.py:951
            raise OutroRamo()

        # Executa a ordem real derivacao -> historico -> c1 -> c2.
        # app/chamados/reconciliador.py:1890-2033
        with (
            patch.object(
                rec, "lavrar_sem_turno_aberto", new=observar_c1,
            ),
            patch.object(
                fio, "reapontar_resolvedora", new=parar_costura,
            ),
            patch.object(
                rec, "reemitir_chamado_do_dia", new=parar_c2,
            ),
        ):
            try:
                rec.reatar_pergunta_orfa(p, colab)
            except OutroRamo:
                pass

        linha["veto_no_reatar"] = bool(atual["consultas"])

        # A data pode ter chegado pelo contexto da disputa,
        # exatamente pela consulta observada do leitor real.
        if linha["dia"] is None and len(atual["consultas"]) == 1:
            linha["dia"] = next(iter(atual["consultas"]))
            linha["dia_fonte"] = "contexto_do_veto"

        if linha["c1"] is None:
            atual["fonte"] = "c1_isolado"
            dia = (
                date.fromisoformat(linha["dia"])
                if linha["dia"] else None
            )
            linha["c1"] = simular_c1(p, colab=colab, dia=dia)

        return bool(atual["consultas"])

    def medir_chamado(ch, linha):
        # app/chamados/juizes.py:90
        dia = juizes.dia_do_fato(ch)
        linha["dia"] = dia.isoformat() if dia else None

        # Registra os chamados escolhidos por outros leitores,
        # inclusive os candidatos de um desempate.
        for fonte, consulta in extras_chamado.get(ch.pk, ()):
            atual["leitores"].add(fonte)
            atual["consultas"].add(consulta)

        # app/chamados/reconciliador.py:307-312
        linha["resposta"] = rec._premissa_viva(ch)

        # Caminho do reconciliar_fantasmas.
        # app/ponto/management/commands/reconciliar_fantasmas.py:165,227-239
        if ch.modulo_origem in premissa.MODULOS_FANTASMAS:
            estruturado = juizes.dia_do_fato(ch, estruturado=True)
            if estruturado is not None:
                atual["fonte"] = "reconciliar_fantasmas"
                linha["fantasmas_janela_aberta"] = (
                    rec._tem_turno_aberto(
                        ch.colaborador, dia=estruturado,
                    )
                )

        linha["c1"] = None
        return bool(atual["consultas"])

    def medir_alerta(tm):
        # Intercepta a retratacao apos o leitor real decidir.
        # app/chamados/reconciliador.py:673
        # app/ponto/management/commands/processar_alertas_turno.py:153
        def sem_retratar(ch, *args, **kwargs):
            return True

        with patch.object(rec, "retratar", new=sem_retratar):
            processar_alertas_turno.Command()._resolver_chamado_do_turno(tm)

        # Chamado encontrado sera medido no laco de chamados.
        # Esta linha adicional so sai em caso de falha.
        return False

    def medir_a4(ch, linha):
        # Universo anterior ao veto real do A4.
        # app/chamados/management/commands/auditar_invariantes_chamados.py:1361-1455
        dia = juizes.dia_do_fato(ch)
        linha["dia"] = dia.isoformat() if dia else None

        if dia is None or not janela_bruta(ch.colaborador_id, dia):
            return False

        if not FuroDiario.objects.filter(
            colaborador_id=ch.colaborador_id,
            data=dia,
            marcos_furados__gt=0,
        ).exists():
            return False

        linha["resposta"] = rec._premissa_viva(ch)
        if linha["resposta"] is not True:
            if rec.turno_do_chamado_aberto(ch) is None:
                rec._tem_turno_aberto(ch.colaborador, dia=dia)

        # O A4 alimenta as origens dos dias.
        # Uma linha a4 adicional identifica falha de leitura.
        return False

    with (
        schema_context("juliani"),
        transaction.atomic(),
    ):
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
                raise RuntimeError()

            cur.execute("SHOW transaction_read_only")
            if cur.fetchone() != ("on",):
                raise RuntimeError()

            cur.execute("SHOW transaction_isolation")
            if cur.fetchone() != ("repeatable read",):
                raise RuntimeError()

        # Universo INDEPENDENTE da resposta do veto.
        # app/chamados/reconciliador.py:97-104
        pares = list(
            TurnoMaterializado.objects.filter(
                entrada__isnull=False,
                saida__isnull=True,
            ).order_by(
                "colaborador_id", "data_turno",
            ).values_list(
                "colaborador_id", "data_turno",
            ).distinct()
        )

        for cid, dia in pares:
            bruto[cid].add(dia)

        colabs = {
            c.pk: c for c in Colaborador.objects.filter(
                pk__in=bruto,
            ).select_related("empresa")
        }
        cids = sorted(colabs)

        with (
            patch.object(timezone, "now", return_value=AGORA),
            patch.object(
                logging.Logger, "handle", new=observar_log,
            ),
            patch.object(
                rec, "turnos_abertos_de", new=observar_veto,
            ),
        ):
            # Alertas. Reproduz somente a selecao da leitura.
            # app/colaboradores/queries.py:32
            # app/core/constants.py:13
            # app/ponto/management/commands/processar_alertas_turno.py:49-88
            em_uso = set(
                colaboradores_em_uso().values_list(
                    "pk", flat=True,
                )
            )
            desde = (AGORA - timedelta(hours=36)).date()

            alertas = TurnoMaterializado.objects.filter(
                colaborador_id__in=em_uso.interse

[truncado em 20000 de 30243 caracteres]

## 19/12 14:09 · sessao 89f06ba45b66 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 5 | fila 7 | proximo: corrigir leitores financeiros e lacunas da ata escalar | onde: app/ponto/calculador/regras.py:887, app/ponto/services/cartorio.py:1490, app/ponto/services/lastro.py:120

## Bloqueios

### B1 — BLOQUEIA: o oráculo indeniza intervalo que o motor conservou em zero

O próprio RED comercial da f18 fornece o contraexemplo, com dois períodos de 330 e 230 minutos. Ele cobra trabalhad​o, pontualidade, HE e referência financeira, mas deixa de cobrar a intra dos leitores. `app/ponto/tests/test_intervalo_regressoes_f17.py:134-176,198-209`.

| Grandeza | Motor | Oráculo | Releitura |
|---|---:|---:|---:|
| Trabalhado | 560 | 560 | 560 |
| Referência financeira | 540 | 540 | 540 |
| Intra indenizada | 0 | **60** | 0 |
| HE | 20 | 20 | 20 |

O motor aplica o gatilho de 360 minutos por período. Nenhum dos dois períodos o ultrapassa. O oráculo aplica o gatilho sobre o agregado de 560 minutos e indeniza 60. A releitura calcula o déficit por período. `app/ponto/juiz_batida.py:886-915`, `app/ponto/calculador/regras.py:868-898`, `app/ponto/calculador/periodo.py:331,781-797`.

A divergência chega à lavratura de `DiaPago`, versão `oraculo`, pela porta real do fechamento. `app/ponto/services/fechamento.py:1510-1545`, `app/ponto/services/dia_pago.py:354-362`.

### B2 — BLOQUEIA: o limite financeiro continua divergindo em dia com duas pausas

O previsto desconta todas as pausas. O intervalo declarado para recomposição do limite continua devolvendo apenas a primeira. O comercial mantém ainda sua própria construção do limite mensal. `app/escala/utils.py:2399-2403,2482-2496`, `app/ponto/motor_calculo_v2.py:3852-3880`.

Contraexemplo com o cadastro de duas pausas de 85 minutos já reproduzido em teste ORM. Considere duas pausas reconhecidas de 20 minutos cada, com presença das 07h às 19h. O juiz determinado entrega déficit de 130 minutos. `app/escala/tests/test_previsto_desconta_as_duas_pausas.py:44-65`, `app/ponto/juiz_batida.py:372-379,410-425`.

- Previsto = 720 − 170 = 550.
- Trabalhado = 720 − 40 = 680.
- Limite correto pela regra de recomposição = 550 + 130 = 680.
- Limite do oráculo = 550 + min(130, 85) = 635.
- HE afirmada pelo oráculo = **45 minutos**.
- Limite mensal comercial = 720 − 85 + 85 = 720, resultando em HE zero.

`app/ponto/calculador/regras.py:893-898`, `app/ponto/motor_calculo_v2.py:2130-2133,3866-3884`.

A geometria específica registrada em produção permanece [nao verificado]. A divergência aritmética está demonstrada pelo código.

### B3 — BLOQUEIA: leitores da ata ignoram as duas faltas escalares

O cartório publica `marcos_intervalo_faltantes`. A autoridade de leitura `marcos_apagados` continua enumerando apenas lâmpadas nominais e `batida_sem_par`. `app/ponto/services/cartorio.py:1702-1712`, `app/ponto/services/lastro.py:120-147`.

Contraexemplo real de montagem existente na cópia, cadastro 07h–16h, duração 60, E07h/S16h. O cartório produz duas perguntas e `FURO_PARCIAL`, mas os leitores seguintes perdem ambas as faltas. `app/ponto/tests/test_intervalo_regressoes_f17.py:218-243`.

| Leitor | Consequência |
|---|---|
| Contagem de marcos | 2 previstos, 0 furados. `app/relatorios/furos.py:46-59` |
| Preenchimento do espelho | Dia contado como completo. `app/inteligencia/calculadores.py:59-75` |
| Colaboradores sem furo | Dia omitido. `app/folha/services/sem_furo.py:15-32` |
| Prévia da folha | Nenhuma linha para as duas faltas. `app/folha/previa.py:85-95` |
| Reemissão de cobrança C2 | Contexto sem os marcos escalares. `app/chamados/reconciliador.py:895-899` |

Existe também uma lacuna na resposta positiva. Depois de E07/S12/E13/S16, `marcos_acesos` retorna `None` para a cobrança escalar e `fato_do_marco_no_espelho` continua sem horário nominal para provar a concordância. Uma pergunta respondida, ainda sem validação humana, pode continuar viva mesmo com as marcas posteriormente registradas. `app/ponto/services/lastro.py:200-205`, `app/chamados/juizes.py:1062-1075,1545-1546,1624-1634`.

### B4 — BLOQUEIA: estoque de atas completas pode nunca receber o julgamento escalar

A impressão da célula é calculada antes da nova consulta ao juiz. Uma impressão considerada atual provoca `continue` antes da publicação escalar. A segunda guarda compara somente `batida_sem_par`. `app/ponto/services/cartorio.py:1639-1667,1690-1712,1775-1777`.

Contraexemplo. Dia 07h–16h, intervalo por duração de 60 minutos, duas pontas lavradas na base e impressão atual. Depois do pouso, sem batida nova e dentro do horizonte de emissão, o julgamento ordinário conserva a ata anterior sem as duas faltas. O cron chama `processar_cartorio --apply` sem `--forcar`. `app/config/crons.py:671`, `app/ponto/management/commands/processar_cartorio.py:29,70`.

Os testes novos usam rejulgamento forçado. A passagem normal sobre esse estoque permanece [nao verificado]. `app/ponto/tests/test_intervalo_regressoes_f17.py:56-63`, `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:148`.

### B5 — BLOQUEIA: a proteção da ata escalar de competência entregue tem um ramo descoberto

O ramo principal protege `batida_sem_par` e `marcos_intervalo_faltantes`. O ramo sem nenhuma batida apurável na vida protege exclusivamente `batida_sem_par`. `app/ponto/services/cartorio.py:1426-1434,1490,1659-1664`.

Contraexemplo de código. Colaborador com uma única jornada registrada, E07/S16, ata com as duas faltas escalares, competência posteriormente entregue. Remoção das duas batidas pela regularização externa confirmada. A remoção final permite alcançar o ramo sem adesão e relavrar a célula com `_ata_nb`, perdendo a proteção específica da ata escalar. `app/chamados/services/regularizacao_ext.py:106-145`, `app/ponto/registro_batida.py:434-449`, `app/ponto/services/cartorio.py:1490-1526,1550-1556`.

A ocorrência desse cenário em competência efetivamente exportada permanece [nao verificado].

## Fila

1. **FILA — F7c conserva T360 no motor e a releitura pode devolver T300.** Na geometria E21/S22:31/E23:31/S03, o motor conserva desconto zero. A releitura sem cauda recupera os segmentos históricos e subtrai novamente os 60 minutos da pausa. O teste fortalecido da f18 cobra exclusivamente o resultado do motor nesse caso. `app/ponto/tests/test_intervalo_regressoes_f17.py:119-132`, `app/ponto/calculador/periodo.py:772-795`.

2. **FILA — Plantão.** Presença 1410, previsto 1440, atraso devido de 30 minutos. A f18 retirou essa cobrança do RED F17. O B-I27f continua cobrando os 30 minutos na releitura. É a pendência explicitamente deixada fora da volta pelo construtor. `app/ponto/tests/test_intervalo_regressoes_f17.py:108-117`, `app/ponto/tests/test_o280_bateria_da_lei.py:4327-4344`.

3. **FILA — Comercial que cruza meia-noite.** O RED f19 conserva T610/HE130, com limite histórico 480. A conta diária do oráculo usa P660 e produz HE zero quando não há outra contribuição. A divergência precede a extração O73. `app/ponto/tests/test_ramo2b_motor_reds.py:82-113`, `app/ponto/motor_calculo_v2.py:3852-3880`, `app/ponto/calculador/regras.py:893-898`.

4. **FILA — Dobra comercial com crédito noturno em jornada aberta.** A recomposição publica os minutos noturnos do crédito, mas o comercial recalcula a dobra sobre os portadores, e `_aplicar_he_noturna` retorna imediatamente para o portador sem saída. Na geometria do RED F15, 90 minutos noturnos creditados podem ficar com split de HE100 noturna zero quando transportados para a família comercial. A produção dessa geometria específica pelo pareador permanece [nao verificado]. `app/ponto/motor_calculo_v2.py:1148-1151,2063-2070,3144-3150,3823-3829`, `app/ponto/tests/test_intervalo_regressoes_f15.py:21-42`.

5. **FILA — Falta selo específico para O73 com exatamente um marco de pausa.** A condição `hii and hfi` está preservada. Com somente `hii`, a correção de pontas internas entra. Os testes O73 e relâmpago examinados não prendem essa combinação específica. `app/ponto/motor_calculo_v2.py:1170-1183`, `app/ponto/tests/test_o73_volta_do_intervalo.py:93-122`, `app/ponto/tests/test_par_relampago_nao_se_julga.py:61-119`.

6. **FILA — Esmeril ainda condicionado ao vínculo do último dia.** Três dias anteriormente cobertos, seguidos de término de vigência antes de `fim`, podem ficar sem A1/A6. O portão anterior à apuração por fatia continua exigindo vínculo em `fim`. A regressão específica da f19 por troca de vínculo na borda permanece [nao verificado]. `app/ponto/services/esmeril_espelho.py:190-214`.

7. **FILA — Adiamento do cartório amplia a janela de ata velha.** O mecanismo de adiamento já existia para situações especiais de lavra. A publicação escalar introduz uma nova passagem obrigatória pela trava da empresa. O efeito transitório está demonstrado. Um dano financeiro irreversível produzido nesse intervalo permanece [nao verificado]. `app/ponto/services/cartorio.py:1055-1087,1704,2463-2488,2549-2554`.

## Conferência das dez perguntas

### 1. Escritores e leitores da decisão

| Componente | Sítio |
|---|---|
| Juiz que produz decisão determinada ou conservada | `app/ponto/juiz_batida.py:225-230,393-429,1235-1278` |
| Juiz que produz `base_financeira_main` | `app/ponto/juiz_batida.py:847-883,1251-1253,1270-1273` |
| Motor que carrega a decisão no período | `app/ponto/motor_calculo_v2.py:2267-2311,3135` |
| Motor que lê teto, desconto, limite e noturno | `app/ponto/motor_calculo_v2.py:1134-1163,1354,2130,2195,3874` |
| Oráculo | `app/ponto/calculador/alimentacao.py:620-644,685-718`, `app/ponto/calculador/regras.py:868-898` |
| Releitura | `app/ponto/calculador/periodo.py:627-641,772-810,882-885` |

A referência financeira conservada foi efetivamente transportada na f18. O caso P300/T360/base360/HE0 possui cobrança dos três leitores. O multipar 12x36 P660/T650/base720/teto70/atraso30 também possui essa cobrança. `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:209-235`, `app/ponto/tests/test_intervalo_regressoes_f17.py:185-196`.

A equivalência universal falha nos contraexemplos B1, B2 e nas pendências F7c e comercial noturno.

### 2. O73 contra a base

A extração preserva a condição do motor, incluindo o caso de exatamente um marco de pausa. A aplicação exige dois ou mais períodos, as duas bordas externas e ausência do par completo de marcos de pausa. `app/ponto/motor_calculo_v2.py:1170-1183,3291-3308`, x_2.

O efeito próprio da extração no motor é neutro. O calculador passa a retirar atraso de entradas internas e antecipada de saídas internas quando os marcos comuns satisfazem a condição. `app/ponto/calculador/regras.py:269-298`.

Exemplo da f19. Saída interna às 13:01:28, última saída depois das 22h, antecipada anterior limitada a 518,68 minutos. Com O73, antecipada zero. `app/ponto/tests/test_par_relampago_nao_se_julga.py:71-94`.

Quantidade de dias efetivamente modificados em produção [nao verificado].

### 3. Decisão conservada em `do_dia`

Os acessos ao déficit, ao abatimento noturno e à base integral noturna estão protegidos pela condição `determinada`. A referência histórica é deliberadamente lida também na classe conservada. `app/ponto/calculador/regras.py:868-894,964,980`.

Na conservada, a régua noturna continua vindo do CCT anteriormente utilizado pelo oráculo e pela releitura. Contudo, o déficit reservado continua sendo recalculado, dando origem ao B1. `app/ponto/calculador/alimentacao.py:503-505,689-690`, `app/ponto/calculador/periodo.py:804-809`, `app/ponto/calculador/regras.py:887-891`.

### 4. Tupla de seis elementos

As duas chamadas identificadas de produção passam pela projeção de sete elementos. A reconstrução da primeira tupla preserva o sétimo elemento em ambas as portas. `app/ponto/calculador/alimentacao.py:351-352,685-688`, `app/ponto/calculador/periodo.py:475-477`, `app/ponto/calculador/regras.py:988`.

Ainda existe `decisao_intervalo=None` legítimo na produção do turno partido, por ausência de escrita nesse ramo. `app/ponto/motor_calculo_v2.py:263,3395-3396,3492-3498`.

Outro chamador de produção que entregue seis elementos diretamente [nao verificado].

### 5. Recortes do esmeril

A cura da f19 separa corretamente a carga ampliada das contagens interiores.

- A2/A8, A4/A5/A7/A9 e medida de órfãs continuam usando `cels` interior. `app/ponto/services/esmeril_espelho.py:122-181`.
- Turnos continuam solicitados no miolo, pelo juiz que trabalha com a geometria necessária. `app/ponto/services/esmeril_espelho.py:129-131`, `app/ponto/turnos.py:1864-1880`.
- Batidas do motor conservam a margem de um dia e ausências continuam solicitadas no intervalo interior. `app/ponto/services/esmeril_espelho.py:193-214`.
- A ordem dos vínculos é a mesma por `data_inicio`. O esmeril carrega candidatos e geradoras do pad previamente, enquanto fechamento e espelho recuperam os donos da borda por `carregar_bordas_da_geometria=True`. `app/ponto/services/esmeril_espelho.py:201-214`, `app/ponto/services/fechamento.py:266-276,894,991-993`, `app/ponto/services/espelho.py:1113-1116,1224-1226`.

A alimentação ampliada corrige a perda da última madrugada demonstrada pelos REDs A6. A troca integrada de vínculo exatamente na borda permanece [nao verificado].

Os consumidores atingidos são o retrato individual, a lavra da frota, Cadastro x Realidade e a classificação da fila de validação. `app/api/views_mensageria.py:1810,1825`, `app/ponto/services/esmeril_espelho.py:253-292,386-435`, `app/escala/services/cadastro_realidade.py:1127-1156`, `app/chamados/services/validacao.py:1364-1378`.

### 6. Ata adiada e ordem das travas

O adiamento é anterior à obra. A utilização dele para a falta escalar nasce com a nova consulta em `cartorio.py:1704`. `app/ponto/services/cartorio.py:2470-2488,2549-2554`, x_2.

Além da rejeição offline mencionada pelo construtor, a regularização externa confirmada fornece um caminho que remove batidas efetivas sob a trava do colaborador. `app/chamados/services/regularizacao_ext.py:106-145`, `app/ponto/registro_batida.py:434-442`, `app/ponto/signals.py:97-114,175-176`.

Até o callback relavrar, a ata anterior pode absolver o destino. A migração lê o veredito e `pergunta_viva` dentro da sua transação de conferência. O teste f19 passa a garantir a ordem das travas e a precondição acusatória. `app/chamados/juizes.py:1513-1572`, `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:477-501`, `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:50-55,144-164`.

O callback do cartório é registrado antes do recálculo mensal por evento, que também é agendado para depois do commit. Conclusão efetiva dos callbacks em produção [nao verificado]. `app/ponto/services/cartorio.py:2470-2477`, `app/ponto/services/fechamento.py:2292-2296`.

### 7. Asserções antigas, REDs e mutantes

**F18.** A retirada da cobrança de atraso30 do plantão é um afrouxamento identificável. F7c recebeu geometria mais específica e cobrança do par externo, do gozo e da classe reservada. A montagem temporal passou a exigir ausência inicial das perguntas. Os hunks O280 apresentados alteram a fundamentação textual das contas, preservando as asserções numéricas. `app/ponto/tests/test_intervalo_regressoes_f17.py:108-132,248-271`, `app/ponto/tests/test_o280_bateria_da_lei.py:5217-5222,5258,5286`, x_6.

**F19.** As montagens comercial e de migração preservam as antigas cobranças finais, acrescentando identidade, alimentação e precondições. `app/ponto/tests/test_ramo2b_motor_reds.py:82-113`, `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:144-164`.

O novo relâmpago testa corretamente a fronteira temporal. Com 361 segundos, teto aritmético de aproximadamente 512,66 minutos permite cobrar os 20 minutos de antecipada externa. Com 360 segundos, a guarda zera a pontualidade. A geometria original acima do teto fica como controle O73. `app/ponto/tests/test_par_relampago_nao_se_julga.py:85-119`, `app/ponto/motor_calculo_v2.py:1284-1295,1354-1378`.

| Mutante | Avaliação do motivo esperado |
|---|---|
| M1 | Perda da testemunha da fatia. `app/ponto/tests/test_esmeril_espelho.py:143-152` |
| M2 | Contagem indevida de duas órfãs do pad. `app/ponto/tests/test_esmeril_espelho.py:231-244` |
| M3 | Omissão detectada direta e transitivamente. `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:268-285` |
| M4 | Ata escalar indisponível antes da migração. `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:150-158` |
| M5 | 361 segundos indevidamente absolvidos. `app/ponto/tests/test_par_relampago_nao_se_julga.py:104-110` |
| M6 | Perda da guarda temporal. `app/ponto/tests/test_par_relampago_nao_se_julga.py:61-69,96-102,112-119` |
| M7 | Retorno da cobrança interna O73. `app/ponto/tests/test_par_relampago_nao_se_julga.py:85-94` |
| M8 | Falha da montagem sem identidade. `app/ponto/tests/test_ramo2b_motor_reds.py:91-108`, `app/ponto/juiz_batida.py:864-880` |

O x_5 fornecido registra controle verde, RED vermelho e morte dos oito mutantes. As pilhas e as asserções exatas que falharam permanecem [nao verificado]. M8 demonstra uma falha de montagem, enquanto a produção fornece vínculos ORM. A geometria invertida do relâmpago é uma entrada defensiva sintética. `app/ponto/tests/test_par_relampago_nao_se_julga.py:47-51,112-119`.

O x_9 não está presente no trecho fornecido. Certificação dos mutantes da f18 [nao verificado].

### 8. Censo S3

A classificação do esmeril como vigia fora da lavratura monetária segue fundamentada. Ele usa HE e pontualidade como magnitude das anomalias. A leitura financeira de escala certa consulta somente A2/A8 e retorna antes da chamada ao motor. `app/ponto/services/esmeril_espelho.py:132-136,219-241`, `app/escala/services/escala_certa.py:42`.

O censo agora reconhece `apurar_por_fatia` e seus apelidos. `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:147-184,268-276`.

### 9. Quatro invariantes

- **Juiz único.** A decisão financeira das famílias contínuas passa por `periodos_do_dia`. A derivação paralela do turno partido permanece, assim como a revaloração conservada dos leitores. `app/ponto/motor_calculo_v2.py:2267-2311,3492-3498`, `app/ponto/calculador/regras.py:887-898`.
- **Sem default fora do juiz ou data civil.** A degradação histórica por data civil continua presente. O contexto novo distingue `_dia_intervalo` de `dia_pago`, mas a conservação pode valorizar o dia pago mesmo quando falta dia julgado. `app/ponto/motor_calculo_v2.py:2898,2986-3000`, `app/ponto/juiz_batida.py:847-857,1003-1006,1270-1273`.
- **Indenização pela flag.** Na duração B1 e na pausa fixa B1 determinada, o desconto com déficit zero corresponde ao aval posterior de marca sem trilha. Nas classes conservadas a referência histórica calcula déficit independentemente da flag. A indenização por gozo batido insuficiente tem regra própria no complemento L-031. `app/ponto/juiz_batida.py:258-273,315-338,352-390,886-915`, `app/docs/LEIS.md:79-82`.
- **DIFF e opus final.** Continuam obrigatórios pelo aval de 10/12. A guarda financeira examinada protege empresas exportadas na competência cadastrada, atualmente 09/2026. A lacuna da ata entregue está em B5. Movimento efetivo de competência exportada, DIFF integral e opus final [nao verificado]. `app/docs/PROMPTS.md:3700`, `app/ponto/services/fechamento.py:39-55,1932-1944`.

### 10. Órfãos e derivações paralelas remanescentes

Os principais remanescentes comprovados estão em `marcos_apagados`, no cálculo agregado da intra do oráculo, no limite comercial por marcos, na releitura das classes conservadas e no ramo histórico do turno partido. `app/ponto/services/lastro.py:120-147`, `app/ponto/calculador/regras.py:887-898`, `app/ponto/motor_calculo_v2.py:3866-3880,3492-3498`, `app/ponto/calculador/periodo.py:772-797`.

O placar f19 resolve os vermelhos selecionados, mas os cinco bloqueios acima impedem o aval da obra inteira.

**Parecer entregue somente por leitura.** Execução de testes, consulta ao banco, acesso a logs e certificação independente do resultado fornecido [nao verificado]. [nao verificado]

## 19/12 14:07 · sessao 01dc753f6833 · ABONO-LE-O-CATALOGO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code rodar pista e conferir mutante | onde: app/ponto/tests/test_abono_a4_portas.py:423

- D1 aplicada, com as asserções preservadas (`app/ponto/tests/test_abono_a4_portas.py:423-433`).
- D2 conferida. A outra leitura já limpa a foto em `_atividade` (`app/ponto/tests/test_abono_a4_portas.py:502,575`).
- D3 aplicada nos três `setUp`. As contagens permanecem intactas. Resultado dinâmico [nao verificado]. [nao verificado]

**Prova:** os quatro arquivos passaram pelo `py_compile` em memória, com a escrita de bytecode desabilitada. `git diff --check` passou. Suíte e mutantes [nao verificado]. [nao verificado]

**Mutante:** remover a chamada da linha 423 restaura a leitura da foto antiga nos quatro testes de `_corrida` (`app/ponto/tests/test_abono_a4_portas.py:454-465`). RED esperado conforme o brief, pendente de certificação.

**Diff** — quatro arquivos, oito inserções.

```diff
--- a/app/ponto/tests/test_abono_a4_portas.py
+++ b/app/ponto/tests/test_abono_a4_portas.py
@@ -421,2 +421,4 @@
                     while freezegun_api.real_monotonic() < limite:
+                        # A transacao conserva a foto de pg_stat_activity ate o fim.
+                        cursor.execute('SELECT pg_stat_clear_snapshot()')
                         cursor.execute(
--- a/app/chamados/tests/test_atomicidade_portas_c3.py
+++ b/app/chamados/tests/test_atomicidade_portas_c3.py
@@ -20,1 +20,2 @@
 from ponto.services.justificativa import pendentes_do_vinculo
+from ponto.tests.semente_tipos_ausencia import semear_tipos_ausencia
@@ -25,1 +26,2 @@
     def setUp(self):
+        semear_tipos_ausencia()
--- a/app/ferias/tests/test_atomicidade_da_porta.py
+++ b/app/ferias/tests/test_atomicidade_da_porta.py
@@ -18,1 +18,2 @@
 from ferias.test_hj090_um_juiz import D, HOJE, _ag, _periodo, _tem_for_update
+from ponto.tests.semente_tipos_ausencia import semear_tipos_ausencia
@@ -22,1 +23,2 @@
     def setUp(self):
+        semear_tipos_ausencia()
--- a/app/ferias/tests/test_atomicidade_porta.py
+++ b/app/ferias/tests/test_atomicidade_porta.py
@@ -13,1 +13,2 @@
 from ferias.test_hj090_um_juiz import D, HOJE, _periodo
+from ponto.tests.semente_tipos_ausencia import semear_tipos_ausencia
@@ -21,1 +22,2 @@
         from django.contrib.auth.models import User
+        semear_tipos_ausencia()
```

## 19/12 14:02 · sessao b7342cee403f · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: vermelho | bloqueia 0 | fila 4 | proximo: registrar a baixa da catraca e verificar o alcance sobre exportadas | onde: app/core/tests/test_medida_turno_do_par.py:287

A última volta, x_7, elimina consultas redundantes e conserva a regra introduzida pela prop1 nas entradas regulares de cadastro. O controle de 114 testes passou. A volta geral registra seis falhas, todas relacionadas à catraca da medida do turno. [x_4_placar.txt:1; x_5_volta.txt:1; app/ponto/propositor.py:351-382]

## 1. Escritores, leitores e efeitos

| Dado | Escritor ou autoridade | Leitor |
|---|---|---|
| Identidade, colaborador, instante e tipo da batida | `registro_batida.registrar_batida`, app/ponto/registro_batida.py:223 | app/ponto/turnos.py:3163-3193 |
| `retratada_em`, `aprovada` | app/ponto/registro_batida.py:351-374,398 | app/ponto/turnos.py:3017 |
| Papel de intervalo e geometria | app/ponto/services/veredito_celula.py:448,490; app/ponto/turnos.py:1333-1407 | app/ponto/turnos.py:1497-1508 |
| Dia atribuído à PK | app/ponto/turnos.py:3109-3118 | app/ponto/propositor.py:353,371 |
| Vínculo, vigência, tipo de escala | app/colaboradores/services/vinculo.py:304-328 | app/escala/alimentacao.py:150-161,281-298 |
| Célula, geradora, DNA | app/ponto/portas/celula.py:346-355,1468-1471 | app/ponto/turnos.py:3207-3230 |
| Ata | app/ponto/services/cartorio.py:2192; app/ponto/portas/celula.py:1725 | app/ponto/juiz_batida.py:241-284 |
| Marcos do template | app/escala/services/cadastro_tipo.py:312; app/escala/models.py:335-353 | app/ponto/propositor.py:358-364 |
| Turno materializado | app/ponto/nucleo.py:49-63 | app/chamados/reconciliador.py:96-114 |

### Mudanças de resposta contra a main

| Caso | Main → cópia | Fundamento |
|---|---|---|
| Plantão anterior termina às 02h e D tem seu par 09h–13h | False → True | A saída anterior deixa o conjunto de D. app/ponto/tests/test_propositor_dia_do_juiz.py:141-150 |
| D possui entrada 09h e falta a saída | False → False | O controle conserva o furo. app/ponto/tests/test_propositor_dia_do_juiz.py:152-158 |
| Entrada viva e saída retratada | True → False | A saída deixa o universo apurável. app/ponto/tests/test_propositor_dia_do_juiz.py:167-179 |
| Jornada 13h–23h, saída às 00h10 de D+1 reclamada por D | False → True | A saída passa a valer 24h10 no eixo de D. app/ponto/tests/test_propositor_dia_do_juiz.py:191-196 |
| D+1 possui seu par completo, além da saída pertencente a D | False → True | A saída da véspera pertence a D. app/ponto/tests/test_propositor_dia_do_juiz.py:198-205 |

Também existe True → False pela transferência legítima de uma marca viva. Se o dia civil tinha duas marcas suficientes para os slots e uma pertence à jornada anterior, sobra um furo no dia julgado. [app/ponto/propositor.py:313-338,370-382; app/ponto/turnos.py:3109-3118]

### Caminho até o efeito final

O veto é coletivo. `turnos_abertos_de` devolve vazio quando **todos** os turnos consultados têm dia posicionalmente completo. Se um único julgamento retorna False, devolve a lista original inteira. Contraexemplo: dois turnos abertos na janela, um completo e outro incompleto, conservam ambos na resposta. [app/chamados/reconciliador.py:96-116]

- **Premissa do chamado.** O recorte por entrada declarada ou dia passa por `turno_do_chamado_aberto`. False → True pode matar a premissa de `turno_aberto`, `turno_aberto_24h`, `entrada_bloqueada_turno_aberto` e `disputa_supervisao/orfao_14h`. O inverso pode conservar a cobrança. A escrita efetiva passa por `_retratar`, retenção e transição do chamado. [app/chamados/reconciliador.py:142-155,263-305,1794-1809; app/chamados/catalogo/premissa.py:47-50,116-135]
- **Pergunta órfã.** `lavrar_sem_turno_aberto` pode carimbar uma pergunta sem resposta quando desaparece o turno aberto e o C6 também a considera morta. A lavra bem-sucedida evita a tentativa subsequente de reemissão do chamado pelo c2. [app/chamados/reconciliador.py:365-419,1976-1979]
- **Emissão de disputa.** O veto interfere no desempate do destino. Sem entradas abertas, o desempate devolve os candidatos originais. Havendo mais de um, a pergunta pode nascer órfã. [app/chamados/services/disputa_emissao.py:140-167,240-251,454-498]
- **Alertas de turno.** A resposta controla o fechamento do chamado quando existe outro turno materializado no mesmo dia. A emissão do alerta sobre turno aberto segue o ramo próprio do comando. [app/ponto/management/commands/processar_alertas_turno.py:81-143,203-219]

A retratação alcançada por esse caminho grava o chamado, suas perguntas e justificativas pendentes. A porta que retrata uma **Batida** é outra, em `registro_batida.retratar_batida`. Mudança direta da decisão de retratar uma marca por este coletor [nao verificado]. [app/chamados/reconciliador.py:648-671; app/ponto/registro_batida.py:392-400]

## 2. Dia, instante, fuso e marcos

O juiz projeta inicialmente o dia civil local de todas as marcas apuráveis e sobrepõe o dia do turno reclamante. O coletor usa essa resposta por PK e converte o instante para minutos relativos à meia-noite local do dia julgado. Ambos usam o fuso local do Django, configurado como `America/Sao_Paulo`. [app/ponto/turnos.py:52-55,3109-3118,3192; app/ponto/propositor.py:367-377; app/config/settings/base.py:94]

Para marcos diurnos estritamente crescentes, o eixo funciona. No exemplo de x_1, 23h corresponde a 1.380 minutos e 00h10 do dia seguinte a 1.450, diferença de 70 minutos dentro da tolerância de 240. [app/ponto/propositor.py:78,87-91,152]

**FILA 1 — Marcos do template vivo e limitação do intervalo.**

O coletor continua lendo `ec.tipo_escala.marcos_do_dia(dia)`. A autoridade dos marcos congelados é `ec.marcos_do_dia(dia)`, que consulta o DNA da célula. [app/ponto/propositor.py:358; app/escala/models.py:1245-1280]

Contraexemplo: célula histórica com jornada 09h–18h e pausa fixa 12h–13h, seguida de edição do template para 09h–13h. Duas marcas às 09h e 13h podem satisfazer integralmente os slots do coletor, embora os marcos congelados exijam quatro marcas. A produção possui a porta que edita templates e preserva células barradas pela regeneração. [app/escala/services/cadastro_tipo.py:312-355; app/ponto/portas/celula.py:336-355]

Outro limite permanece nos marcos 18h, 23h, 00h, 02h. O coletor constrói quatro horas civis e o juiz posicional recusa a sequência decrescente. A regra canônica de `marcos_turno` encadeia esses marcos no instante correto. [app/ponto/propositor.py:288-292,360-364; app/escala/servico_jornada.py:74-93]

São diferenças preexistentes, preservadas deliberadamente pelo D5 da última volta. Efeito concreto adicional em produção [nao verificado].

## 3. Janela e universo

Para julgar D, o coletor solicita D−1 até D+1. O pad do carregador amplia isso para D−3 até D+2. [app/ponto/propositor.py:350-352; app/ponto/turnos.py:1848-1860]

O julgamento usa o histórico apurável inteiro. Depois inclui no mapa todas as PKs dos turnos apresentados, inclusive as que ultrapassam o pad civil. O coletor percorre a mesma lista histórica, selecionando pelo valor atribuído à PK. Portanto, uma marca reclamada por D que esteja além do dia civil seguinte chega ao coletor. [app/ponto/turnos.py:3163-3168,3192-3195,3233-3242; app/ponto/propositor.py:370-378]

Há inclusive teste preexistente do par de 24h10 que começa às 23h55 e termina dois dias civis depois às 00h05. [app/ponto/tests/test_dia_das_batidas_estavel_na_janela.py:62-65] [nao verificado]

As exclusões da main identificáveis são:

- Marcas retratadas, pela autoridade do universo apurável. [app/ponto/turnos.py:2992-3024]
- Marcas cujo dia reclamante é outro, pela autoridade do dia da batida. [app/ponto/turnos.py:3109-3118]

Marca viva sem turno reclamante conserva o dia civil e continua participando da régua, inclusive pendente de DP. Os controles de marca interna e sobra viva prendem esses dois casos. [app/ponto/tests/test_propositor_dia_do_juiz.py:181-189,207-216]

Desaparecimento adicional de marca que a lei mandaria conservar [nao verificado].

## 4. RED e mutantes

**FILA 2 — Fidelidade das fixtures e alcance das provas.**

O RED usa ORM real e a porta real de leitura. Entretanto, a preparação usa `bulk_create` de batidas, criação direta de vínculos e escrita manual de células. [app/ponto/tests/test_propositor_dia_do_juiz.py:47-74]

Há três diferenças concretas perante os produtores:

- O DNA sintético é v1 e contém somente os marcos. O produtor atual grava DNA v2, incluindo lâmpadas e identificação do vínculo. [app/ponto/tests/test_propositor_dia_do_juiz.py:63-66; app/ponto/management/commands/gerar_celulas.py:16,73-114]
- A saída retratada do RED mantém `aprovada=True` por default. A porta real grava conjuntamente `aprovada=False` e `retratada_em`. O filtro testado continua correto. [app/ponto/tests/test_propositor_dia_do_juiz.py:170; app/ponto/models.py:68-72; app/ponto/registro_batida.py:398]
- O vínculo sobreposto do teste M3 representa um estado histórico admitido pelo leitor. A porta atual fecha vigências anteriores sobrepostas ao salvar a nova. [app/ponto/tests/test_propositor_dia_do_juiz.py:117-124; app/colaboradores/services/vinculo.py:272-307]

### Placar de mutações

| Mutante | Mordida conferida por leitura |
|---|---|
| M1 | Reintroduz consulta de batidas. Falha a contagem por tabela. app/ponto/tests/test_propositor_dia_do_juiz.py:87-92,175-176 |
| M2 | Reintroduz leitura independente de célula e eventualmente vínculo. app/escala/servico_jornada.py:46-66; app/ponto/tests/test_propositor_dia_do_juiz.py:87-92 |
| M3 | Ignora a geradora antiga e seleciona o vínculo de 18h–22h. As marcas 09h–13h ficam incompatíveis com a régua. app/ponto/tests/test_propositor_dia_do_juiz.py:117-127 |
| M4 | Usa célula de amanhã ou deixa de usar a célula correta. A geradora futura é recusada por vigência. app/escala/alimentacao.py:281-298; app/ponto/tests/test_propositor_dia_do_juiz.py:129-138 |
| M5 | A leitura crua viola o filtro SQL de retratação. app/ponto/tests/test_propositor_dia_do_juiz.py:175-179 |

O placar x_4 confirma a reprovação dos cinco mutantes. A identificação da asserção exata que falhou em cada execução permanece [nao verificado], pois o anexo fornece os nomes dos testes, sem traceback. [nao verificado]

D1, D3 e D4 também morreram, conforme x_4. A implementação exata desses três mutantes [nao verificado]. Os testes de seleção por PK, marca sem reclamante e eixo de 24h10 oferecem testemunhas comportamentais correspondentes. [app/ponto/tests/test_propositor_dia_do_juiz.py:141-150,181-216] [nao verificado]

A contagem de consultas mede SQL efetivamente executado. A cláusula `retratada_em IS NULL` prende a forma do carregamento SQL e as asserções de mapa e completude prendem seu resultado. O `assert_called_once_with` prende adicionalmente a forma da chamada pública. [app/ponto/tests/test_propositor_dia_do_juiz.py:84-92,147-150,175-179]

A morte isolada do mutante que apenas acrescenta uma segunda chamada pública, descrito em x_2, [nao verificado].

## 5. Contratos e os seis vermelhos

As duas baixas de `test_contract_no_batida_date.py` correspondem precisamente às expressões removidas em x_1:

- `timestamp__date__in=viz`.
- `_tzp.localdate(b.timestamp)`.

O cálculo restante converte o instante em posição, após receber o dia do juiz. [app/ponto/propositor.py:370-378; app/ponto/tests/test_contract_no_batida_date.py:52-89,427-433]

A catraca conta chamadas `.date()`, `localdate` e `data_local` que derivam datas. A chamada removida configurava B1. O cálculo atual por diferença de datetimes não incrementa esse detector. [app/core/medida_turno_do_par.py:197-229]

A baixa pertence à prop1, já incorporada na base da última volta. O x_7 conserva essa baixa pendente. [app/ponto/propositor.py:348-382; app/core/tests/test_medida_turno_do_par.py:287]

Registro esperado:

| Local | Alteração |
|---|---|
| app/core/tests/test_medida_turno_do_par.py:131 | `derivacoes_de_dia` 47 → 46 |
| app/core/tests/test_medida_turno_do_par.py:132 | B1 44 → 43 |
| app/core/tests/test_medida_turno_do_par.py:229 | Remover o par do propositor de `REGISTRO` |
| app/core/tests/test_medida_turno_do_par.py:287 | Remover a ocorrência B1 do propositor de `CONTAGENS_REGISTRADAS` |

As falhas dos testes MORDE são compatíveis com a mesma baixa pendente, porque eles reutilizam `_catraca`. O selo vizinho também executa `_catraca` com o registro congelado. [app/core/tests/test_medida_turno_do_par.py:480-486,625-633,768-775,899-905; app/chamados/tests/test_e3_c8c_sem_banco.py:153-165]

A remedição integral dos contadores depois dessas baixas [nao verificado]. O x_5 registra zero vermelho fora da catraca e Ruff zero. [x_5_volta.txt:1]

## 6. Custo e equivalência dos vínculos

A conta de x_2 usa como base a **prop1**, já modificada. Contra a main de x_1, a conta é diferente.

| Cadastro, com marca e marcos no dia | Main | Prop1 | Cópia |
|---|---:|---:|---:|
| Célula com geradora candidata | 2 | 5 | 3 |
| Célula sem geradora | 3 | 6 | 3 |
| Sem célula | 3 | 6 | 3 |
| Geradora em D+1 fora dos candidatos | 2 | 6 | 4 |

Conta estática a partir das leituras de `escala_vigente`, do coletor antigo indicado em x_1 e da carga histórica atual. [app/escala/servico_jornada.py:46-66; app/ponto/turnos.py:3163-3168,3207,3222-3224; app/escala/alimentacao.py:150-161]

A segunda consulta de vínculos ocorre pelo `mais`, quando uma célula nomeia uma geradora ausente dos candidatos iniciais. A exceção está preservada. [app/escala/alimentacao.py:157-161; app/ponto/tests/test_propositor_dia_do_juiz.py:129-138]

A equivalência do vínculo segue da janela histórica:

- Dia civil sem reclamante está entre a primeira e a última marca.
- Dia de turno reclamante nasce da referência civil ou sua véspera.
- Logo, existindo marca atribuída a D, a carga abrange D, sua célula e os vínculos que o cobrem. [app/ponto/turnos.py:292-325,3109-3118,3192-3224]

Célula com geradora própria, geradora fora da vigência, célula sem geradora e ausência de célula têm a mesma resposta pelas duas alimentações. O caso de geradora alheia diverge conforme já aceito no D5. [app/escala/servico_jornada.py:46-66; app/escala/alimentacao.py:130-161,281-298]

O possível empate exato em `data_inicio` mencionado pelo construtor é impedido pela unicidade declarada para `(colaborador, data_inicio)`. [app/escala/models.py:1151]

### FILA 3 — Custo fora do cenário favorável

Contraexemplo: chamado de D sem escala vigente, mas com histórico extenso de batidas. A main podia retornar após consultar célula e vínculo. A cópia inicia a leitura e julgamento histórico antes de descobrir a ausência de vínculo. [app/ponto/propositor.py:351-357; app/ponto/turnos.py:3163-3242; app/escala/servico_jornada.py:46-66]

O custo em linhas carregadas e CPU permanece relevante nos laços sobre a frota:

- Reconciliador de chamados e reate de perguntas por colaborador. [app/chamados/reconciliador.py:1794-1809,1878-1886]
- Vigia de chamados vivos. [app/chamados/management/commands/reconciliar_chamados.py:80-85]
- Alertas de turno. [app/ponto/management/commands/processar_alertas_turno.py:81-89,204]
- Reconciliação de fantasmas. [app/ponto/management/commands/reconciliar_fantasmas.py:167,229-267]
- Auditor de invariantes A4. [app/chamados/management/commands/auditar_invariantes_chamados.py:1422-1455]

O controle de 114 testes comprova que os dois tetos registrados passaram. Os números exatos obtidos após a cura e o custo sobre a frota [nao verificado]. [x_4_placar.txt:1; app/ponto/tests/test_selo_chokepoint_escrita.py:277,291,526-534]

### Demais consumidores

Sem `com_carga`, continua saindo o mapa, e o carregador interno continua devolvendo o par `(turnos, dias)`. Permanecem compatíveis o julgamento de evento, reapresentação, carga em lote, espelho cru e os consumidores de exportação. [app/ponto/turnos.py:3055-3058,3132-3135,3239-3242,3264-3268,3355-3393; app/folha/export.py:527]

## 7. Classes de reprovação e exportadas

| Classe | Veredito |
|---|---|
| Segundo juiz do dia da batida | A nova leitura delega à autoridade existente. app/ponto/propositor.py:348-355 |
| Segundo escritor | O diff opera por leitura e projeção em memória. app/ponto/turnos.py:3225-3242 |
| Relógio fora da borda | O coletor usa o dia recebido e os instantes gravados. app/ponto/propositor.py:341-382 |
| Derivação paralela | A seleção civil anterior saiu. Permanece a divergência preexistente entre template e DNA, registrada na fila 1. |
| Selo sem mordida | Há mortes registradas para M1–M5, com as limitações da fila 2. |
| Ordem de trava | Nenhuma aquisição nova no trecho alterado. A retratação conserva sua unidade atômica. app/chamados/reconciliador.py:562-599 |
| Campo com dois significados | O mapa continua usando PK e dia atribuído pelo juiz. app/ponto/turnos.py:3109-3118 |

**FILA 4 — Alcance indireto sobre competências entregues.**

A retratação S128 possui cerca de competência entregue, com rollback da unidade quando alcança pergunta vetada. [app/chamados/reconciliador.py:568-599; app/chamados/services/fio.py:1711-1768]

Entretanto, o c1 (`lavrar_sem_turno_aberto`) possui um caminho conhecido de escrita fora dessa cerca. Existe teste específico que exige a gravação de `materializada_em` numa pergunta de competência entregue pelo c1. [app/chamados/tests/test_e4c_b2b_f0_espinha.py:405-424] [nao verificado]

Contraexemplo a conferir integralmente: dia entregue com saída de plantão anterior às 02h, par próprio às 09h e 13h, turno materializado indevidamente aberto e pergunta órfã morta pelo C6. A mudança False → True pode liberar a lavra que o turno aberto anteriormente impedia. [app/ponto/tests/test_propositor_dia_do_juiz.py:141-150; app/chamados/reconciliador.py:376-419]

A combinação efetivamente produzida desses estados, o alcance na competência entregue e eventual alteração monetária [nao verificado]. O risco pertence à mudança contra a main, pois x_7 conserva o veredito da prop1.

## Conclusão

A carga única está coerente com o contrato D5 nos casos demonstráveis. O vermelho registrado exige a baixa da catraca fora da fatia, e as quatro filas acima têm contraexemplos identificados. Certificação de ausência de alterações em competências exportadas [nao verificado].

Relatório entregue em resposta, em obediência à restrição de somente leitura.

## 19/12 13:59 · sessao 9531752bd851 · ABONO-LE-O-CATALOGO · construtor · origem=Code

RESUMO: achado 3 | proximo: Code certificar os 25 REDs e M13 | onde: app/ponto/tests/semente_tipos_ausencia.py:8.

## Entrega

Cura construída sobre a base `8d69cac61edc3b53260017361591c33188a91268`, em 14 arquivos autorizados.

- Semente única baseada nos dados das migrations 0052, 0062 e 0063, com restauração idempotente e invalidação do cache. `app/ponto/tests/semente_tipos_ausencia.py:8`.
- Admissão preservada pela leitura da linha viva sob `FOR SHARE`. `app/ponto/services/ausencia.py:91`.
- Corrigidas as fixtures de concorrência e retirada de folga. `app/ponto/tests/test_abono_a4_portas.py:267` e `:375`.
- Removido o parâmetro morto `checar_parcial` e seus quatro argumentos. `app/ponto/services/ausencia.py:388`.
- Um teste novo de recomposição após esvaziamento, invalidação do cache e idempotência. `app/ponto/tests/test_abono_a4_portas.py:360`.

**Certificação da suíte, RED e mutante pelo Code e opus [nao verificado].** Executei análise sintática por AST, comparação das asserções anteriores e `git diff --check`, com sucesso. [nao verificado]

## Os 25 vermelhos de x_1

As referências abaixo correspondem à cópia editada. As causas são conclusões por leitura do x_1 e do código. O resultado após a cura está [nao verificado] para todos os casos.

| Nº | Teste | Causa e cura | [nao verificado]
|---:|---|---|
| 1 | `test_plano_aplicar_retirada_de_folga` | O lançamento encontrava a folga previamente gravada e era vetado pela precedência. Invertida a preparação dos fatos. `app/ponto/tests/test_abono_a4_portas.py:267`, `app/ponto/precedencia.py:599`. |
| 2 | `test_plano_toggle_retirada_de_folga` | Mesmo cenário do apply, corrigido pela fixture comum. `app/ponto/tests/test_abono_a4_portas.py:300`. |
| 3 | `test_espelho_de_ferias_desfaz_insert_ao_falhar_no_select_do_insumo` | Férias ausente do cadastro vivo impedia o INSERT. Semente no `setUp`. `app/ponto/tests/test_lost_update_ausencia_c10.py:29`. |
| 4 | `test_falha_no_teto_preserva_anexo_homonimo_de_outra_ausencia` | Atestado ausente impedia alcançar a falha no teto. Mesma semente. `app/ponto/tests/test_lost_update_ausencia_c10.py:96`. |
| 5 | `test_porta_generica_desfaz_insert_e_upload_ao_falhar_no_teto` | Atestado ausente impedia o INSERT e upload. Mesma semente. `app/ponto/tests/test_lost_update_ausencia_c10.py:74`. |
| 6 | `test_abandono_trava_colaboradores_em_pk_com_todos_os_dias_vivos` | O abandono exigia `falta` viva no cadastro. Semente no `setUp`. `app/ponto/tests/test_lost_update_ausencia_c7.py:29`, `app/ponto/management/commands/marcar_abandono_provisorio.py:104`. |
| 7 | `test_commit_recusado_na_reabertura_preserva_so_anexo_antigo` | Atestado ausente impedia a reabertura. Semente c7. `app/ponto/tests/test_lost_update_ausencia_c7.py:99`. |
| 8 | `test_commit_recusado_no_reenvio_preserva_anexo_da_viva` | Atestado ausente impedia a admissão do reenvio. Semente c7. `app/ponto/tests/test_lost_update_ausencia_c7.py:128`. |
| 9 | `test_erro_no_select_do_insumo_desfaz_insert_e_arquivo` | Atestado ausente impedia chegar ao SELECT injetado. Semente c7. `app/ponto/tests/test_lost_update_ausencia_c7.py:148`. |
| 10 | `test_app_responde_falta_livre_invalida_derivado_no_ato` | `FALTA_DIA` materializa `falta`, recusada sem cadastro. Semente no `setUp`. `app/chamados/services/materializacao.py:1265`, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:35`. |
| 11 | `test_abandono_dry_e_falha_no_segundo_colaborador_desfazem_o_comando` | Dry passa pela mesma porta de criação de falta. Semente c5. `app/ponto/tests/test_lost_update_ausencia_c5.py:383`. |
| 12 | `test_abandono_reabre_d1_enquanto_lancamento_disputa_d2` | Os dois produtores dependem de `falta` cadastrada. Semente c5. `app/ponto/tests/test_lost_update_ausencia_c5.py:140`. |
| 13 | `test_nascimento_trava_donos_antes_do_conflito_e_da_escrita` — ERROR | A admissão recusava `falta` antes da consulta de conflito. Semente c5. `app/ponto/services/ausencia.py:563`, `app/ponto/tests/test_lost_update_ausencia_c5.py:120`. |
| 14 | `test_vulture_zero` | Variável `checar_parcial` sem leitor. Removida da assinatura, docstring e chamadores. `app/ponto/services/ausencia.py:392`. |
| 15 | `test_edicao_ganha` | Segundo login do mesmo staff derrubava a primeira sessão. Segundo DP independente. `app/ponto/tests/test_abono_a4_portas.py:380`, `app/core/signals.py:46`. |
| 16 | `test_inativacao_ganha_da_edicao` | Mesma invalidação de sessão, corrigida em `_corrida`. `app/ponto/tests/test_abono_a4_portas.py:461`. |
| 17 | `test_inativacao_ganha_do_lancamento` | Mesma invalidação de sessão, corrigida em `_corrida`. `app/ponto/tests/test_abono_a4_portas.py:455`. |
| 18 | `test_lancamento_ganha` | Mesma invalidação de sessão, corrigida em `_corrida`. `app/ponto/tests/test_abono_a4_portas.py:452`. |
| 19 | `test_apply_falta_pela_grade_e_atestado_sem_numero` | Escritor recusava os dois tipos ausentes. Semente antes de `_cadastro`. `app/ponto/tests/test_atomicidade_rederivar_minutos.py:20`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:171`. |
| 20 | `test_apply_trava_agendamento_e_ausencias_antes_de_vincular` | Espelho recusava os cinco dias de férias e registrava as recusas. Semente antes da fixture. `app/ponto/services/ausencia.py:1636`, `app/ponto/tests/test_hj091_ferias_derivadas.py:87`. |
| 21 | `test_view_inss_desfaz_insert_e_upload_ao_falhar_no_teto` | `afastamento_inss` ausente provocava recusa anterior ao SQL injetado. Semente c10. `app/ponto/tests/test_lost_update_ausencia_c10.py:80`. |
| 22 | `test_decisao_segura_edicao_espera_e_preserva_decisao` | A edição exigia `falta` cadastrada. Semente no `setUp`. `app/ponto/tests/test_lost_update_ausencia_trava.py:22`. |
| 23 | `test_edicao_segura_decisao_espera_e_aprova_range_editado` | Mesma recusa na admissão da edição. Mesma semente. `app/ponto/tests/test_lost_update_ausencia_trava.py:102`. |
| 24 | `test_nascimento_trava_donos_antes_do_conflito_e_da_escrita` — FAIL | A recusa interrompia o SQL após as travas dos donos. Semente c5 restaura a premissa. `app/ponto/tests/test_lost_update_ausencia_c5.py:135`. |
| 25 | `test_primeiro_envio_concorrente_responde_com_o_mesmo_id_e_so_um_upload` | Atestado ausente impedia o primeiro INSERT de sinalizar o evento da corrida. Semente c5. `app/ponto/tests/test_lost_update_ausencia_c5.py:206`, `app/api/views.py:1800`. |

O x_1 contém 25 ocorrências referentes a 24 métodos, pois o teste de nascimento c5 aparece como ERROR e FAIL. [nao verificado]

## Provas por leitura — D3 e D4

- **302:** `_corrida` autenticava duas vezes o mesmo superusuário. O receiver `sessao_unica_staff` chama `invalidar_sessoes_anteriores`, que apaga a sessão anterior. `app/core/signals.py:46`, `app/core/views.py:26`. O destino efetivo dos redirects do x_1 está [nao verificado].
- **DoesNotExist:** o tipo personalizado pertence à faixa de atestado. A precedência recusa lançamento sobre uma `FolgaDia` preexistente e a view traduz a recusa. A fixture então buscava uma ausência que não havia nascido. `app/ponto/precedencia.py:64`, `:581`, `:599`, `app/ponto/views.py:2667`, `app/ponto/tests/test_abono_le_catalogo.py:97`.
- **HJ091:** `espelhar_ferias` captura `AusenciaInvalida` por dia. Assim se explica o `0 != 5` na contagem das ausências vinculadas. `app/ponto/services/ausencia.py:1636`, `:1643`.
- **Atomicidade:** o comando converte `AusenciaInvalida` do escritor em `recusada`. A divergência fornecida mostra exatamente duas recusadas. `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:171`.
- **C10:** o SQL injetado observa a consulta posterior ao INSERT. A recusa do tipo vinha antes desse INSERT, deixando a lista de erros SQL vazia. `app/ponto/tests/test_lost_update_ausencia_c10.py:39`, `:59`, `app/ponto/services/ausencia.py:563`.
- **C5:** o nascimento consulta o cadastro antes do conflito e da escrita. A concorrência do primeiro envio depende de um evento emitido ao alcançar o INSERT. As duas falhas decorrem da interrupção por tipo ausente. `app/ponto/services/ausencia.py:563`, `app/ponto/tests/test_lost_update_ausencia_c5.py:120`, `:206`.

Nenhuma contagem de consultas precisou ser alterada. A nova leitura é `FOR SHARE`, enquanto a observação c5 de travas dos donos seleciona `FOR UPDATE` e `FOR NO KEY UPDATE`. `app/ponto/services/ausencia.py:97`, `app/ponto/tests/test_lost_update_ausencia_c5.py:36`.

## Origem da semente e M13

A função lê `TIPOS` diretamente da migration 0052, complementa o campo `fim` com `FIM` da 0062 e incorpora o ajuste de parcialidade do atestado da 0063. `app/ponto/migrations/0052_seed_tipoausencia.py:9`, `app/ponto/migrations/0062_fim_dos_17_tipos.py:25`, `app/ponto/migrations/0063_atestado_aceita_horas.py:19`.

O selo do catálogo congelado exclui o diretório `tests` de sua varredura. A origem escolhida satisfaz o READ da semente histórica. `app/ponto/tests/test_contract_catalogo_congelado.py:72`, `:140`.

**M13 — remover a invalidação do cache após semear**

```diff
--- a/app/ponto/tests/semente_tipos_ausencia.py
+++ b/app/ponto/tests/semente_tipos_ausencia.py
@@
-from ponto.catalogo.ausencias import invalidar_cache
 from ponto.models import TipoAusencia
@@
     ], ignore_conflicts=True)
-    # bulk_create não emite post_save.
-    invalidar_cache()
```

Teste que deve matar M13: [nao verificado]

`AbonoAdmissaoConcorrenteTest.test_semente_recompoe_catalogo_apos_esvaziamento` — `app/ponto/tests/test_abono_a4_portas.py:360`.

O teste esvazia o cadastro, aquece o cache com a tabela vazia, recompõe os tipos e compara a leitura cacheada com a fotografia viva. Sem a invalidação, permanece a fotografia anterior. O catálogo congelado tem `atestado.parcial=False`, enquanto a semente atual tem `True`. `app/ponto/catalogo/ausencias.py:95`, `:263`, `:269`, `app/ponto/migrations/0063_atestado_aceita_horas.py:20`.

Resultado do RED e morte do mutante [nao verificado].

## Censo adicional de TransactionTestCase

A busca estática localizou 58 classes transacionais, considerando também herança de classes de teste. Entre as que alcançam as portas e ficaram fora dos vermelhos de x_1, identifiquei: [nao verificado]

| Classe ou caso | Motivo pelo qual ficou fora dos vermelhos |
|---|---|
| `LostUpdateAusenciaC4PostgresTest` — `app/ponto/tests/test_lost_update_ausencia_c4.py:17` | A edição de férias é recusada antes da admissão, pela guarda da origem. `app/ponto/services/ausencia.py:170`. |
| `test_lotes_admitem_tipos_em_ordem_oposta` — `app/ponto/tests/test_abono_a4_portas.py:511` | Já possuía semente local de falta e atestado, agora centralizada no `setUp`. |
| `test_abandono_nao_retem_admissao_do_outro_colaborador` — `app/ponto/tests/test_abono_a4_portas.py:537` | Utilizava a mesma semente local. |
| `test_segunda_admissao_passa_com_cadastro_esperando` — `app/ponto/tests/test_abono_a4_portas.py:558` | Cadastra explicitamente seu tipo personalizado. |
| `AtomicidadePortasC3Test` — `app/chamados/tests/test_atomicidade_portas_c3.py:102` | Cria agendamento com espelho, mas a asserção verifica a trava e recusa do agendamento. |
| `FeriasForaDeTransacaoTest` — `app/ferias/tests/test_atomicidade_da_porta.py:21` | Os testes conferem agendamento, saldo, snapshot e reversão. |
| `PortasForaDeTransacao` — `app/ferias/tests/test_atomicidade_porta.py:16` | Os testes conferem aprovação, agendamento e saldo de dias concedidos. |

**Três achados fora de ARQUIVOS:** os últimos três cenários alcançam `espelhar_ferias`, que captura a recusa dos dias de ausência. Podem satisfazer suas asserções mesmo com o espelho incompleto. `app/ferias/models.py:444`, `app/ponto/services/ausencia.py:1643`.

Falta incluir a semente nesses três arquivos para que seus cenários também sejam independentes da ordem transacional. Permanecem fora desta entrega por D7. Execução desses casos [nao verificado].

## Diff integral

```diff
--- a/app/chamados/tests/test_o261_e1_ausencia_rejeitada_devolve.py
+++ b/app/chamados/tests/test_o261_e1_ausencia_rejeitada_devolve.py
@@ -123 +123 @@
-                       registrado_por=self.dp, se_existir='retornar_mesmo_tipo', checar_parcial=False)
+                       registrado_por=self.dp, se_existir='retornar_mesmo_tipo')
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -392 +392 @@
-                   ip=None, se_existir='veto', checar_parcial=True, agendamento_ferias=None):
+                   ip=None, se_existir='veto', agendamento_ferias=None):
@@ -446,2 +445,0 @@
-    \`checar_parcial\` permanece na assinatura para os chamadores legados
-    (todos enviam zero minutos). A admissao valida sempre o cadastro e os minutos.
@@ -1643 +1641 @@
-                checar_parcial=False, agendamento_ferias=agendamento)
+                agendamento_ferias=agendamento)
--- /dev/null
+++ b/app/ponto/tests/semente_tipos_ausencia.py
@@ -0,0 +1,22 @@
+"""Restaura o cadastro semeado depois do flush dos TransactionTestCase."""
+from importlib import import_module
+
+from ponto.catalogo.ausencias import invalidar_cache
+from ponto.models import TipoAusencia
+
+
+def semear_tipos_ausencia():
+    tipos = import_module('ponto.migrations.0052_seed_tipoausencia').TIPOS
+    fins = import_module('ponto.migrations.0062_fim_dos_17_tipos').FIM
+    # A migration 0063 tornou atestado parcial.
+    TipoAusencia.objects.bulk_create([
+        TipoAusencia(
+            codigo=codigo, nome=nome, efeito=efeito, exige_documento=doc,
+            bloqueia_ponto=bloqueia, parcial=parcial or codigo == 'atestado',
+            medico=medico, gerado_por_modulo=modulo, ordem=ordem,
+            fim=fins[codigo], ativo=True,
+        )
+        for codigo, nome, efeito, doc, bloqueia, parcial, medico, modulo, ordem in tipos
+    ], ignore_conflicts=True)
+    # bulk_create não emite post_save.
+    invalidar_cache()
--- a/app/ponto/tests/test_abono_a4_portas.py
+++ b/app/ponto/tests/test_abono_a4_portas.py
@@ -11,0 +12 @@
+from django.contrib.auth import get_user_model
@@ -33,0 +35 @@
+from ponto.tests.semente_tipos_ausencia import semear_tipos_ausencia
@@ -267 +268,0 @@
-        FolgaDia.objects.create(escala_colaborador=self.ec, data=DIA, tipo='FD')
@@ -270,0 +272,2 @@
+        # A ausencia ja existia quando a folga foi gravada. A porta veta o inverso.
+        FolgaDia.objects.create(escala_colaborador=self.ec, data=DIA, tipo='FD')
@@ -350,0 +354,2 @@
+        semear_tipos_ausencia()
+        self.addCleanup(CAT.invalidar_cache)
@@ -354,3 +359,15 @@
-        CAT.invalidar_cache()
-        self.addCleanup(CAT.invalidar_cache)
-        TipoAusencia.objects.get_or_create(codigo='abono', defaults={'nome': 'Abono', 'efeito': 'abona'})
+
+    def test_semente_recompoe_catalogo_apos_esvaziamento(self):
+        # O setUp de cada caso repõe a semente que o flush anterior removeu.
+        antes = CAT.vigente(fresco=True)
+        self.assertTrue(TipoAusencia.objects.get(codigo='atestado').parcial)
+        TipoAusencia.objects.all().delete()
+        self.assertEqual(CAT.vigente(fresco=True), {})
+        # Aquecer o cache com a tabela vazia reproduz a leitura entre o flush e o proximo setUp.
+        self.assertNotEqual(CAT.vigente(), antes)
+        semear_tipos_ausencia()
+        self.assertEqual(CAT.vigente(fresco=True), antes)
+        self.assertEqual(CAT.vigente(), antes)
+        pks = set(TipoAusencia.objects.values_list('pk', flat=True))
+        semear_tipos_ausencia()
+        self.assertEqual(set(TipoAusencia.objects.values_list('pk', flat=True)), pks)
@@ -362 +379,3 @@
-        client2.force_login(self.dp)
+        # Um segundo login do mesmo staff encerra a primeira sessão.
+        outro_dp = get_user_model().objects.create_superuser('abono_catalogo_2', 'teste2@example.com', 'x')
+        client2.force_login(outro_dp)
@@ -452,7 +470,0 @@
-    def _tipos_do_lote(self):
-        # TransactionTestCase pode ter esvaziado o cadastro no flush anterior.
-        TipoAusencia.objects.get_or_create(codigo='falta', defaults={'nome': 'Falta', 'efeito': 'desconta'})
-        TipoAusencia.objects.get_or_create(codigo='atestado', defaults={
-            'nome': 'Atestado', 'efeito': 'abona', 'exige_documento': True, 'parcial': True})
-        CAT.invalidar_cache()
-
@@ -500 +511,0 @@
-        self._tipos_do_lote()
@@ -527 +537,0 @@
-        self._tipos_do_lote()
--- a/app/ponto/tests/test_atomicidade_rederivar_minutos.py
+++ b/app/ponto/tests/test_atomicidade_rederivar_minutos.py
@@ -10,0 +11 @@
+from ponto.catalogo.ausencias import invalidar_cache
@@ -12,0 +14 @@
+from ponto.tests.semente_tipos_ausencia import semear_tipos_ausencia
@@ -17,0 +20,2 @@
+        semear_tipos_ausencia()
+        self.addCleanup(invalidar_cache)
--- a/app/ponto/tests/test_hj091_ferias_derivadas.py
+++ b/app/ponto/tests/test_hj091_ferias_derivadas.py
@@ -23,0 +24 @@
+from ponto.catalogo.ausencias import invalidar_cache
@@ -24,0 +26 @@
+from ponto.tests.semente_tipos_ausencia import semear_tipos_ausencia
@@ -83,0 +86,5 @@
+    def setUp(self):
+        semear_tipos_ausencia()
+        self.addCleanup(invalidar_cache)
+        super().setUp()
+
--- a/app/ponto/tests/test_lost_update_ausencia_c10.py
+++ b/app/ponto/tests/test_lost_update_ausencia_c10.py
@@ -14,0 +15 @@
+from ponto.catalogo.ausencias import invalidar_cache
@@ -16,0 +18 @@
+from ponto.tests.semente_tipos_ausencia import semear_tipos_ausencia
@@ -26,0 +29,2 @@
+        semear_tipos_ausencia()
+        self.addCleanup(invalidar_cache)
@@ -137 +141 @@
-                                 status='aprovada', registrado_por=self.dp, checar_parcial=False,
+                                 status='aprovada', registrado_por=self.dp,
--- a/app/ponto/tests/test_lost_update_ausencia_c16.py
+++ b/app/ponto/tests/test_lost_update_ausencia_c16.py
@@ -14,0 +15 @@
+from ponto.catalogo.ausencias import invalidar_cache
@@ -15,0 +17 @@
+from ponto.tests.semente_tipos_ausencia import semear_tipos_ausencia
@@ -20,0 +23,2 @@
+        semear_tipos_ausencia()
+        self.addCleanup(invalidar_cache)
--- a/app/ponto/tests/test_lost_update_ausencia_c4.py
+++ b/app/ponto/tests/test_lost_update_ausencia_c4.py
@@ -9,0 +10 @@
+from ponto.catalogo.ausencias import invalidar_cache
@@ -11,0 +13 @@
+from ponto.tests.semente_tipos_ausencia import semear_tipos_ausencia
@@ -16,0 +19,2 @@
+        semear_tipos_ausencia()
+        self.addCleanup(invalidar_cache)
--- a/app/ponto/tests/test_lost_update_ausencia_c5.py
+++ b/app/ponto/tests/test_lost_update_ausencia_c5.py
@@ -22,0 +23 @@
+from ponto.catalogo.ausencias import invalidar_cache
@@ -24,0 +26 @@
+from ponto.tests.semente_tipos_ausencia import semear_tipos_ausencia
@@ -62,0 +65,2 @@
+        semear_tipos_ausencia()
+        self.addCleanup(invalidar_cache)
--- a/app/ponto/tests/test_lost_update_ausencia_c7.py
+++ b/app/ponto/tests/test_lost_update_ausencia_c7.py
@@ -13,0 +14 @@
+from ponto.catalogo.ausencias import invalidar_cache
@@ -15,0 +17 @@
+from ponto.tests.semente_tipos_ausencia import semear_tipos_ausencia
@@ -26,0 +29,2 @@
+        semear_tipos_ausencia()
+        self.addCleanup(invalidar_cache)
--- a/app/ponto/tests/test_lost_update_ausencia_trava.py
+++ b/app/ponto/tests/test_lost_update_ausencia_trava.py
@@ -10,0 +11 @@
+from ponto.catalogo.ausencias import invalidar_cache
@@ -12,0 +14 @@
+from ponto.tests.semente_tipos_ausencia import semear_tipos_ausencia
@@ -19,0 +22,2 @@
+        semear_tipos_ausencia()
+        self.addCleanup(invalidar_cache)
--- a/app/ponto/tests/test_previsto_zerado_sem_guarda.py
+++ b/app/ponto/tests/test_previsto_zerado_sem_guarda.py
@@ -16,0 +17 @@
+from ponto.catalogo.ausencias import invalidar_cache
@@ -19,0 +21 @@
+from ponto.tests.semente_tipos_ausencia import semear_tipos_ausencia
@@ -32,0 +35,2 @@
+        semear_tipos_ausencia()
+        self.addCleanup(invalidar_cache)
--- a/app/ponto/tests/test_varredura_classe_b_ausencia.py
+++ b/app/ponto/tests/test_varredura_classe_b_ausencia.py
@@ -104,2 +104 @@
-            criar_ausencia(colaborador=c, tipo='atestado', data=dia, status='aprovada', registrado_por=self.sis,
-                           che

[truncado em 20000 de 20615 caracteres]

## 19/12 13:48 · sessao 8bc54c656d0c · ABONO-LE-O-CATALOGO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: autorizar o chamador adicional | onde: app/chamados/tests/test_o261_e1_ausencia_rejeitada_devolve.py:123

A remoção de `checar_parcial` exigida pela D5 encontrou dois chamadores adicionais:

- `app/ponto/tests/test_lost_update_ausencia_c10.py:137` — autorizado.
- `app/chamados/tests/test_o261_e1_ausencia_rejeitada_devolve.py:123` — fora da lista ARQUIVOS.

O segundo chamador precisa ser corrigido para preservar a compatibilidade com a assinatura de `criar_ausencia` (`app/ponto/services/ausencia.py:392`).

Parei conforme D7. Nenhum arquivo alterado. Diff vazio.

Cura dos 25 vermelhos, varredura complementar e M13 [nao verificado].

## 19/12 13:36 · sessao 768fd067a52f · ABONO-LE-O-CATALOGO · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e opus verificar o diff | onde: app/ponto/services/ausencia.py:91

## 1. Construção entregue

- **D1–D2:** admissão com `FOR SHARE`, consulta parametrizada e tabela obtida de `_meta.db_table`. Cadastro conserva `select_for_update`. `app/ponto/services/ausencia.py:91-103,2025`.
- **D3:** preservadas as recusas de tipo inexistente e inativo. A chamada em autocommit levanta `TransactionManagementError`. `app/ponto/services/ausencia.py:94-103`.
- **D4:** comentário da ordem de aquisição corrigido. `app/ponto/services/ausencia.py:541`.
- **D5:** cada sentido da corrida exige seu próprio modo de trava. `app/ponto/tests/test_abono_a4_portas.py:412`.
- **D6:** dublê alimentado com os sete campos do catálogo, preservando as asserções e o `SimpleTestCase`. `app/ponto/tests/test_cobparc_marco_no_periodo.py:55-65`.

### D3 — Fronteiras da transação

| Entrada | Evidência |
|---|---|
| Criação | `atomic` em `app/ponto/services/ausencia.py:501`, admissão em `:565` |
| Edição | `@transaction.atomic` em `app/ponto/services/ausencia.py:793`, admissão em `:807` |
| Cadastro | `@transaction.atomic` em `app/ponto/services/ausencia.py:2010` |
| Tipo vazio na criação | Recusa pela faixa, `app/ponto/services/ausencia.py:451` |
| Tipo vazio na edição | Recupera o tipo existente, `app/ponto/services/ausencia.py:804` |

A leitura após a espera ocorre na própria consulta bloqueante que alimenta a validação. Comportamento efetivo no PostgreSQL [nao verificado].

## 2. RED-CERTO

| Prova | Motivo esperado do RED | Onde |
|---|---|---|
| R1 | Deadlock `40P01` após as duas primeiras admissões em ordem oposta | `app/ponto/tests/test_abono_a4_portas.py:499` |
| R2 | B deixa de concluir dentro do prazo enquanto A conserva a trava exclusiva do tipo | `app/ponto/tests/test_abono_a4_portas.py:526` |
| R3 | Controle da serialização nos dois sentidos, para criação e edição | `app/ponto/tests/test_abono_a4_portas.py:433-443` |
| R4 | Segunda admissão não termina enquanto a primeira conserva a trava exclusiva e o cadastro espera | `app/ponto/tests/test_abono_a4_portas.py:548` |

R1 e R2 usam duas conexões. R4 usa três para manter simultaneamente a primeira admissão, o cadastro bloqueado e uma segunda admissão independente. `app/ponto/tests/test_abono_a4_portas.py:511,537,557-572`.

Execução dos REDs, controles, mutantes e suíte [nao verificado]. [nao verificado]

### Outros testes que observam a trava [nao verificado]

A busca não encontrou outro teste que exija especificamente o modo de trava de `TipoAusencia`. O selo que menciona sua tabela trata de contagem de consultas. `app/ponto/tests/test_selo_chokepoint_escrita.py:564-568`.

## 3. Contraexemplo adicional

A admite um atestado parcial de 60 minutos enquanto B tenta retirar a flag `parcial` do cadastro.

Sem a trava da admissão, B poderia concluir a alteração antes de encontrar a referência ainda pendente de commit. Com a cura, a ordem vencedora determina a recusa pela autoridade existente: [nao verificado]

- Admissão primeiro: retirada da parcialidade recusada pelo uso efetivamente parcial. `app/ponto/services/ausencia.py:2033-2036`; `app/ponto/turnos.py:2673-2689`.
- Cadastro primeiro: admissão de minutos recusada pela flag atualizada. `app/ponto/services/ausencia.py:85-89,100-103`.

Reprodução [nao verificado].

## 4. Diff integral

```diff
diff --git a/app/ponto/services/ausencia.py b/app/ponto/services/ausencia.py
index bab6a5eb1..bcebc8198 100644
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -93,3 +93,9 @@ def _validar_admissao_do_tipo(tipo, *, minutos=0):

-    cadastro = TipoAusencia.objects.select_for_update().filter(codigo=tipo).first()
+    if transaction.get_autocommit():
+        raise transaction.TransactionManagementError('A admissao do tipo exige transacao aberta.')
+    # Admissoes compartilham a linha ate o commit; o cadastro a trava [nao verificado]
+    # exclusivamente. Rele a versao viva inclusive apos esperar pelo cadastro.
+    tabela = TipoAusencia._meta.db_table
+    cadastro = next(iter(TipoAusencia.objects.raw(
+        f'SELECT * FROM "{tabela}" WHERE codigo = %s FOR SHARE', [tipo])), None)
     if cadastro is None or not cadastro.ativo:
@@ -534,3 +540,3 @@ def _lancar_ausencia(*, colaborador, tipo, data, dias_corridos, minutos, descric
     devolver_mesmo_fato = se_existir == 'devolver_mesmo_fato'
-    # Ordem dos escritores: donos, linha de Ausencia existente, cadastro.
+    # Ordem da admissao: donos, linha de Ausencia existente, cadastro em FOR SHARE.
     # A eventual reabertura já estará sob a trava da própria ausência.
diff --git a/app/ponto/tests/test_abono_a4_portas.py b/app/ponto/tests/test_abono_a4_portas.py
index 8424c71bc..04c28a18b 100644
--- a/app/ponto/tests/test_abono_a4_portas.py
+++ b/app/ponto/tests/test_abono_a4_portas.py
@@ -2,2 +2,4 @@
 import json
+from concurrent.futures import ThreadPoolExecutor
+from contextlib import contextmanager, ExitStack
 from copy import deepcopy
@@ -6,3 +8,3 @@ from io import StringIO
 from queue import Queue
-from threading import Event, Thread
+from threading import Barrier, Event, Thread
 from unittest.mock import patch
@@ -18,3 +20,4 @@ from freezegun import api as freezegun_api
 from chamados.catalogo.motor import VIA_ADMIN
-from chamados.models import ChamadoColaborador
+from chamados.models import ChamadoColaborador, PerguntaDisputa
+from colaboradores.models import Colaborador, Empresa
 from core.models import LogAuditoria
@@ -27,2 +30,3 @@ from ponto.models import Ausencia, DiaPago, FechamentoMensal, TipoAusencia
 from ponto.services import cartorio
+from ponto.services.ausencia import AusenciaInvalida, criar_ausencia, gravar_tipo_ausencia
 from ponto.services.dia_pago import dias_com_abono, por_dia_da_grade, retratar_exportada, soma_da_competencia
@@ -407,3 +411,3 @@ class AbonoAdmissaoConcorrenteTest(AbonoCatalogoFixture, TransactionTestCase):
                 self.assertIn(TipoAusencia._meta.db_table, atividade[1])
-                self.assertIn('FOR UPDATE', atividade[1])
+                self.assertIn('FOR UPDATE' if ausencia_primeiro else 'FOR SHARE', atividade[1])
         finally:
@@ -439 +443,138 @@ class AbonoAdmissaoConcorrenteTest(AbonoCatalogoFixture, TransactionTestCase):
         self._corrida(edicao=True, ausencia_primeiro=False)
+
+    def _outro_colaborador(self, *, outra_empresa):
+        empresa = self.empresa
+        if outra_empresa:
+            empresa = Empresa.objects.create(razao_social='E ABONO 2', cnpj='99999999000199')
+        return Colaborador.objects.create(nome='COLAB ABONO 2', empresa=empresa,
+                                          situacao='ativo', data_admissao=self.colab.data_admissao)
+
+    def _tipos_do_lote(self):
+        # TransactionTestCase pode ter esvaziado o cadastro no flush anterior.
+        TipoAusencia.objects.get_or_create(codigo='falta', defaults={'nome': 'Falta', 'efeito': 'desconta'})
+        TipoAusencia.objects.get_or_create(codigo='atestado', defaults={
+            'nome': 'Atestado', 'efeito': 'abona', 'exige_documento': True, 'parcial': True})
+        CAT.invalidar_cache()
+
+    def _lancar(self, colab, tipo, data=DIA):
+        with cartorio.calado():
+            return criar_ausencia(colaborador=colab, tipo=tipo, data=data, registrado_por=self.dp)
+
+    @contextmanager
+    def _concorrente(self, ato):
+        terminou, pid = Event(), Queue()
+
+        def rodar():
+            try:
+                with connection.cursor() as cursor:
+                    cursor.execute('SET statement_timeout = 15000')
+                    cursor.execute('SELECT pg_backend_pid()')
+                    pid.put(cursor.fetchone()[0])
+                return ato()
+            finally:
+                connection.close()
+
+        executor = ThreadPoolExecutor(max_workers=1)
+        futuro = executor.submit(rodar)
+        futuro.add_done_callback(lambda _: terminou.set())
+        try:
+            yield pid.get(timeout=10), terminou, futuro
+        finally:
+            executor.shutdown(wait=False)
+            self.assertTrue(terminou.wait(20), 'conexao concorrente nao terminou')
+
+    def _atividade(self, pid):
+        with connection.cursor() as cursor:
+            cursor.execute('SELECT pg_stat_clear_snapshot()')
+            cursor.execute('SELECT pg_backend_pid() = ANY(pg_blocking_pids(pid)), query '
+                           'FROM pg_stat_activity WHERE pid = %s', [pid])
+            return cursor.fetchone()
+
+    def _concluiu(self, concorrente):
+        pid, terminou, futuro = concorrente
+        if not terminou.wait(10):
+            self.fail('ato concorrente nao terminou no prazo: %r' % (self._atividade(pid),))
+        return futuro.result(timeout=1)
+
+    def test_lotes_admitem_tipos_em_ordem_oposta(self):
+        self._tipos_do_lote()
+        outro = self._outro_colaborador(outra_empresa=True)
+        segundo_dia = DIA + timedelta(days=2)
+        primeiras_gravadas = Barrier(2, timeout=10)
+
+        def lote_b():
+            with transaction.atomic():
+                self._lancar(outro, 'atestado')
+                primeiras_gravadas.wait()
+                self._lancar(outro, 'falta', segundo_dia)
+
+        # Empresas distintas: a trava da entrega nao esconde a corrida dos tipos.
+        with ExitStack() as fios, transaction.atomic():
+            with connection.cursor() as cursor:
+                cursor.execute('SET LOCAL statement_timeout = 15000')
+            self._lancar(self.colab, 'falta')
+            concorrente = fios.enter_context(self._concorrente(lote_b))
+            primeiras_gravadas.wait()
+            # FOR UPDATE nas admissoes fecha o ciclo aqui (40P01).
+            self._lancar(self.colab, 'atestado', segundo_dia)
+        self._concluiu(concorrente)
+        self.assertCountEqual(Ausencia.objects.values_list('colaborador_id', 'tipo', 'data'), [
+            (self.colab.pk, 'falta', DIA), (self.colab.pk, 'atestado', segundo_dia),
+            (outro.pk, 'atestado', DIA), (outro.pk, 'falta', segundo_dia),
+        ])
+
+    def test_abandono_nao_retem_admissao_do_outro_colaborador(self):
+        self._tipos_do_lote()
+        outro = self._outro_colaborador(outra_empresa=False)
+        dono_travado = Event()
+
+        def resolver_b():
+            with transaction.atomic():
+                PerguntaDisputa.trava_na_ordem(outro.pk)
+                dono_travado.set()
+                self._lancar(outro, 'falta')
+
+        with ExitStack() as fios, transaction.atomic():
+            self._lancar(self.colab, 'falta')
+            concorrente = fios.enter_context(self._concorrente(resolver_b))
+            self.assertTrue(dono_travado.wait(10))
+            # B tem que confirmar enquanto A ainda conserva sua falta sem commit. [nao verificado]
+            self._concluiu(concorrente)
+            self.assertTrue(Ausencia.objects.filter(colaborador=outro, tipo='falta', data=DIA).exists())
+        self.assertCountEqual(Ausencia.objects.values_list('colaborador_id', 'tipo', 'data'), [
+            (self.colab.pk, 'falta', DIA), (outro.pk, 'falta', DIA),
+        ])
+
+    def test_segunda_admissao_passa_com_cadastro_esperando(self):
+        tipo = self._cadastrar_tipo('abona')
+        outro = self._outro_colaborador(outra_empresa=True)
+
+        def inativar():
+            with self.assertRaisesRegex(AusenciaInvalida, 'Tipo de ausencia em uso'):
+                gravar_tipo_ausencia(tipo, campos={'ativo': False})
+
+        with ExitStack() as fios, transaction.atomic():
+            self._lancar(self.colab, tipo.codigo)
+            cadastro = fios.enter_context(self._concorrente(inativar))
+            pid, terminou, _ = cadastro
+            limite = freezegun_api.real_monotonic() + 10
+            atividade = None
+            while freezegun_api.real_monotonic() < limite:
+                atividade = self._atividade(pid)
+                if (atividade and atividade[0]) or terminou.wait(.01):
+                    break
+            self.assertTrue(atividade and atividade[0], 'cadastro precisa esperar a primeira admissao')
+            self.assertIn(TipoAusencia._meta.db_table, atividade[1])
+            self.assertIn('FOR UPDATE', atividade[1])
+
+            # Uma terceira transacao admite o mesmo tipo antes de liberar A.
+            segunda = fios.enter_context(self._concorrente(lambda: self._lancar(outro, tipo.codigo)))
+            self._concluiu(segunda)
+            self.assertTrue(Ausencia.objects.filter(colaborador=outro, tipo=tipo.codigo, data=DIA).exists())
+            self.assertFalse(terminou.is_set(), 'cadastro ainda espera a primeira admissao')
+        self._concluiu(cadastro)
+        tipo.refresh_from_db()
+        self.assertTrue(tipo.ativo)
+        self.assertCountEqual(Ausencia.objects.values_list('colaborador_id', 'tipo', 'data'), [
+            (self.colab.pk, tipo.codigo, DIA), (outro.pk, tipo.codigo, DIA),
+        ])
diff --git a/app/ponto/tests/test_cobparc_marco_no_periodo.py b/app/ponto/tests/test_cobparc_marco_no_periodo.py
index e89ea0805..703e84777 100644
--- a/app/ponto/tests/test_cobparc_marco_no_periodo.py
+++ b/app/ponto/tests/test_cobparc_marco_no_periodo.py
@@ -54,2 +54,3 @@ def _grade_pura(dia, marcos, aus, hi=_HI_NOITE, hf=_HF_NOITE, pausas=()):
     from escala.utils import _marcar_ausencias, cadeia_do_dia, deslocamentos_na_cadeia
+    from ponto.catalogo.ausencias import CATALOGO
     desl = {D: deslocamentos_na_cadeia(D, cadeia_do_dia(D, (hi, hf, None, None), pausas), marcos)}
@@ -58,3 +59,3 @@ def _grade_pura(dia, marcos, aus, hi=_HI_NOITE, hf=_HF_NOITE, pausas=()):
             mock.patch('ponto.turnos.cobre_parte_do_dia', return_value=True), \
-            mock.patch('ponto.catalogo.ausencias.parciais_vigentes', return_value=frozenset()):
+            mock.patch('ponto.catalogo.ausencias.vigente', return_value={aus.tipo: CATALOGO[aus.tipo]}):
         _marcar_ausencias(colab, [dia], D, 1, desl)
```

## 5. Mutantes independentes

**M10 — Admissão volta à trava exclusiva.** `app/ponto/services/ausencia.py:100`.

```diff
-        f'SELECT * FROM "{tabela}" WHERE codigo = %s FOR SHARE', [tipo])), None)
+        f'SELECT * FROM "{tabela}" WHERE codigo = %s FOR UPDATE', [tipo])), None)
```

Testes que devem matá-lo: [nao verificado]

- `test_lotes_admitem_tipos_em_ordem_oposta`, pelo deadlock. `app/ponto/tests/test_abono_a4_portas.py:499`.
- `test_abandono_nao_retem_admissao_do_outro_colaborador`, pela espera indevida. `:526`.
- `test_segunda_admissao_passa_com_cadastro_esperando`, pela segunda admissão bloqueada. `:548`.

**M11 — Admissão sem trava.** `app/ponto/services/ausencia.py:100`.

```diff
-        f'SELECT * FROM "{tabela}" WHERE codigo = %s FOR SHARE', [tipo])), None)
+        f'SELECT * FROM "{tabela}" WHERE codigo = %s', [tipo])), None)
```

Os quatro controles R3 devem acusar ausência da espera obrigatória. R4 também deve acusar que o cadastro deixou de esperar pela primeira admissão. `app/ponto/tests/test_abono_a4_portas.py:410,433-443,566`.

**M12 — Admissão com `FOR KEY SHARE`.** `app/ponto/services/ausencia.py:100`.

```diff
-        f'SELECT * FROM "{tabela}" WHERE codigo = %s FOR SHARE', [tipo])), None)
+        f'SELECT * FROM "{tabela}" WHERE codigo = %s FOR KEY SHARE', [tipo])), None)
```

`test_inativacao_ganha_do_lancamento` e `test_inativacao_ganha_da_edicao` devem matá-lo pela exigência do modo `FOR SHARE` na consulta bloqueada da admissão. `app/ponto/tests/test_abono_a4_portas.py:412,436,442`.

Morte efetiva dos três mutantes [nao verificado].

## 6. Estado da entrega

Conferência estática executada com sucesso, incluindo `git diff --check` e análise AST dos três arquivos autorizados.

```text
HEAD e62b880fcd813250033f89bfc5f2124f93c47883

8     2    app/ponto/services/ausencia.py
144   3    app/ponto/tests/test_abono_a4_portas.py
2     1    app/ponto/tests/test_cobparc_marco_no_periodo.py
```

Suíte, RED-CERTO, efeitos concorrentes reais e comportamento no acervo [nao verificado]. [nao verificado]

**LEI-AKITA** — origem=`app/ponto/services/ausencia.py:91`, testemunha=linha viva de `TipoAusencia` em `:99-103`, RED=`app/ponto/tests/test_abono_a4_portas.py:499,526,548`, quem-mais-le=censo fornecido, juízes novos=0, padrão=juiz único.

## 19/12 13:33 · sessao 58374cbc8778 · LIMPEZA-3-ORIGEM-1212-2010 · verificador · origem=Code

RESUMO: achado | bloqueia 9 | fila 5 | proximo: corrigir e reconferir as guardas antes de aplicar | onde: x_2_ato6.py:19

**O script literal falha antes da primeira remoção.** Os nove bloqueios abaixo consideram os caminhos disponíveis após corrigir o erro de entrada. A ocorrência concreta desses caminhos na máquina é [nao verificado]. [x_2_ato6.py:19,200]

## 1. Perda de dados

**B1 — Corrida entre guarda e remoção.** A última conferência compara a lista de estados e caminhos de `sujeira()`. Um arquivo modificado pode mudar de conteúdo mantendo o mesmo estado `M`. A alteração posterior à gravação do patch desapareceria na remoção forçada. O `flock` somente protege contra processos que respeitem o mesmo lock. [x_2_ato6.py:219,242–249]

**B2 — Guarda incompleta do índice.**

- Uma alteração exclusivamente staged e uma alteração exclusivamente unstaged, com o mesmo conteúdo, podem produzir arquivos de guarda indistinguíveis. Quando `ind==corpo`, o script descarta `ind` e perde a informação de staging. [x_2_ato6.py:151–155]
- Um índice com entradas em conflito pode conter blobs dos estágios 1, 2 e 3 que o diff não preserva individualmente. A conferência procura marcadores de operações Git, mas não veta explicitamente entradas unmerged. [x_2_ato6.py:151–155,184–186]
- O ambiente herdado pode conter `GIT_INDEX_FILE`. Nesse caso, status e diff do índice podem consultar um índice alternativo, deixando alterações do índice real sem guarda. [x_2_ato6.py:7,112,127–128,149–151]

**B3 — Submódulos.** Não existe resgate recursivo das alterações e commits internos de submódulos. O diff do repositório principal pode representar somente o gitlink, enquanto a remoção forçada elimina o conteúdo local. [x_2_ato6.py:112,131,151,249] [nao verificado]

**B4 — Exclusão adicional de arquivos ignorados.** O script exclui também `__pycache__` composto exclusivamente de `.pyc`, embora esse cache não figure na enumeração literal do aval. Esses arquivos podem desaparecer sem sequer constar da lista. A autorização anterior específica para essa exclusão é [nao verificado]. [x_1_aval.txt:1; x_2_ato6.py:118–123]

| Dado | Guarda prevista pelo script |
|---|---|
| Arquivo novo até 5 MiB | Nome, tamanho e tentativa de inclusão no diff. [x_2_ato6.py:5,136–140,150] |
| Arquivo novo acima de 5 MiB | Nome e tamanho. [x_2_ato6.py:136–140] |
| Ignorado comum | Nome e tamanho, inclusive links simbólicos para diretórios. [x_2_ato6.py:141–147] |
| Quatro caches autorizados | Excluídos da guarda. [x_1_aval.txt:1; x_2_ato6.py:6,119,145] |

O aval exige diff e lista dos arquivos novos. A guarda apenas nominal dos novos acima do TETO é compatível com essa redação. A guarda integral dos dados apresenta as lacunas B1–B4. [x_1_aval.txt:1]

## 2. Aplicabilidade do patch

**F1 — Conferência incompleta do artefato.**

- O corpo passa por `git apply --check --cached` sobre um índice temporário carregado com HEAD. [x_2_ato6.py:152–153]
- O arquivo completo, com cabeçalho, e o patch separado do índice não passam pela mesma conferência. [x_2_ato6.py:154–155,242–244]
- A comparação posterior verifica a igualdade dos bytes dos patches gerados. Não compara o estado restaurado com o original. [x_2_ato6.py:244]

O `git apply` normalmente aceita texto introdutório antes do primeiro diff. Um patch contendo exclusivamente linhas `#` pode ser recusado por ausência de diff aplicável. O comportamento da versão instalada é [nao verificado].

## 3. Isolamento do índice

`i1` recebe uma cópia do índice real. `add -N` opera em `i1`, enquanto `read-tree` e `apply --check` operam em `i2`, por meio de `GIT_INDEX_FILE`. [x_2_ato6.py:126–128,148–153]

No caminho normal, não há escrita intencional no índice real ou nos arquivos rastreados da cópia antes da remoção. O script usa `GIT_OPTIONAL_LOCKS=0` e grava refs no repositório compartilhado. Configurações Git, filtros externos e ambiente efetivo são [nao verificado]. [x_2_ato6.py:7,148–153,232–237]

## 4. Refs

**B5 — Cobertura incompleta das pontas recuperáveis.**

- HEAD recebe sempre uma ref própria. Os SHAs antigo e novo das entradas dos reflogs locais são coletados, assim como ORIG_HEAD. [x_2_ato6.py:95–100,228]
- `merge-base --independent` reduz pontas ancestrais redundantes. Os commits ancestrais permanecem alcançáveis pelas pontas preservadas. [x_2_ato6.py:103–109] [nao verificado]
- Refs privadas da worktree, como `refs/worktree/*`, sem entrada de reflog correspondente, não são enumeradas. Um commit alcançável exclusivamente por uma dessas refs pode ficar sem resgate. [x_2_ato6.py:91–109] [nao verificado]
- Toda falha de `cat-file` é tratada como objeto já podado. O código não distingue objeto inexistente de falha na consulta. [x_2_ato6.py:101]

A nomenclatura das refs adicionais evita o conflito direto pasta/arquivo com a ref principal e trata colisões dos prefixos de 12 caracteres entre as pontas coletadas. Entretanto, nomes inválidos e conflitos com refs preexistentes podem interromper o lote, conforme B9. [x_2_ato6.py:195–196,228–237]

A validade dos nomes e do namespace efetivo é [nao verificado].

## 5. Proteções da autorização

**B6 — Processo vivo dentro da cópia pode escapar.**

- Os ancestrais do limpador são excluídos da inspeção, mesmo quando seu diretório corrente está dentro da cópia. [x_2_ato6.py:26–30,38–39]
- Uma falha ao ler `cmdline` descarta toda a inspeção daquele processo. [x_2_ato6.py:40–41]
- Processos com `cmdline` vazio ou abrangidos pela expressão de exceções podem escapar do veto por opacidade. [x_2_ato6.py:19,56–57]
- Um processo pode começar depois da última inspeção, conforme B1. [x_2_ato6.py:247–249]

**B7 — Obra em voo pode escapar.** A identificação depende do ID literal da obra no `cmdline` ou ambiente dos processos. Escapam potencialmente construtor, suite, volta, recorte e verificador que utilizem nome genérico, identificação indireta ou ambiente inacessível. [x_2_ato6.py:71–89] [nao verificado]

A leitura complementar procura apenas caminhos absolutos de scripts `.sh` sob o diretório `logs`. Scripts chamados por caminho relativo, outros formatos e cadeias indiretas podem escapar. O texto encontrado serve para identificar a cópia citada, mas não para identificar obras em voo. [x_2_ato6.py:79–89]

**F2 — Vetos excedentes.** Podem permanecer cópias citadas em comentários de scripts ativos, montadas por contêineres parados ou pertencentes a obras cujo ID apareça em processo sem relação com sua execução. A proteção por citação também pode conservar cópias da MOTOR-LE-O-TURNO. [x_2_ato6.py:59–64,87–89]

Quais cópias concretas se enquadram nesses casos é [nao verificado].

## 6. Erros, parada parcial e retomada

**F3 — Erro impeditivo de entrada.** `[nome]=re.compile(...)` tenta desempacotar um objeto `re.Pattern`, causando `TypeError` antes de qualquer remoção. [x_2_ato6.py:19]

**B9 — Parada parcial e retomada incompleta.** Após corrigir a entrada, continuam possíveis interrupções no meio do lote.

- `[nome].match(cm)` tenta chamar `match` em uma lista. [x_2_ato6.py:57]
- `docker inspect` com saída vazia ou inválida pode provocar `JSONDecodeError`. [x_2_ato6.py:58,223,247]
- A segunda consulta de sujeira durante a conferência do patch pode devolver `None`, provocando `TypeError` dentro de `patch()`. [x_2_ato6.py:113,137,244–245]
- A abertura do diretório ocorre fora do tratamento de falhas da guarda. [x_2_ato6.py:218–221]
- Uma ref inválida, conflitante ou cuja releitura divirja provoca saída imediata, inclusive após gravações e remoções anteriores. [x_2_ato6.py:232–237]
- Uma remoção parcial provoca `sys.exit(5)`. A repetição pula caminhos ausentes, ainda que reste registro residual. A leitura do registro também descarta o código de retorno do Git. [x_2_ato6.py:20–25,203,249–251]

A retomada reaproveita refs corretas e conserva patches divergentes mediante nomes numerados. Essas medidas não reconciliam remoções parciais nem recuperam dados perdidos anteriormente. [x_2_ato6.py:156–163,232–237,249–251]

**F4 — RELATO e medição.** O script imprime resultados individuais e totais, mas não grava a linha exigida no RELATO. O inventário também gera `0 bytes` para todas as cópias. A complementação externa desses dados e a localização efetiva dos patches no diretório autorizado são [nao verificado]. [x_1_aval.txt:1; x_2_ato6.py:5,156–163,213,252–255; x_4_seco.py:51]

**F5 — Abrangência do inventário.** Cópias `wt-*` fora do registro Git ficam apenas relacionadas no resumo, sem entrar no lote. O script ainda aceita que o lote seja um subconjunto do inventário. [x_4_seco.py:27–29,52–55; x_2_ato6.py:18]

## 7. Afrouxamentos em relação ao ato5

| Mudança | Avaliação |
|---|---|
| Proteger somente duas cópias recentes de obra em voo | Expressamente autorizado. [x_1_aval.txt:1; x_3_ato5.py:80–82; x_2_ato6.py:88–89] |
| Retirar proteção coletiva da MOTOR | Expressamente autorizado. [x_1_aval.txt:1; x_2_ato6.py:88] |
| Retirar proteção coletiva de SEM-OBRA | Sem autorização para excluir uma cópia que pertença, de fato, a obra em voo. [x_1_aval.txt:1; x_2_ato6.py:88] |
| Proteger cópia citada em script ativo | Proteção adicional, além das exceções literais do aval. [x_2_ato6.py:79–87] |

As demais guardas centrais de patch, índice temporário, reflog e remoção forçada são equivalentes às do x_3 fornecido. Os afrouxamentos históricos mencionados em x_5 não constituem diferenças novas entre estes dois scripts. [x_3_ato5.py:84–248; x_2_ato6.py:91–255]

## 8. As duas mais novas e as três proteções

**B8 — NOVA2 pode selecionar as cópias erradas.**

- A identificação por prefixo do nome prevalece sobre a identificação pelo commit. Os aliases também podem atribuir obra incorreta. [x_4_seco.py:16–25,34–39] [nao verificado]
- Uma cópia cujo HEAD pertence à main pode ficar SEM-OBRA, mesmo tendo sido criada para obra ainda em voo. [x_4_seco.py:20,25]
- A primeira entrada disponível do reflog pode não representar a criação original, caso entradas anteriores tenham expirado. [x_4_seco.py:30–32]
- Datas desconhecidas recebem prioridade sobre as datas conhecidas. Duas cópias antigas sem data podem ocupar as duas posições, deixando as verdadeiras mais novas desprotegidas. Todas as cópias sem data ainda recebem NOVA2. [x_4_seco.py:43–46]
- Não há desempate explícito por criação, nem atualização de NOVA2 durante o ato. [x_4_seco.py:45–51; x_2_ato6.py:13–15,85–89]

**Uma cópia em uso pode escapar simultaneamente das três proteções.** Basta que o processo não seja identificado por `usos()`, que a cópia não apareça literalmente nos scripts examinados e que a obra ou sua marca NOVA2 esteja incorreta. O script então pode considerá-la elegível e removê-la. [x_2_ato6.py:38–41,79–89,191–194,247–249]

A seleção efetiva das duas mais novas, os processos vivos e as cópias realmente sujeitas aos nove bloqueios são [nao verificado].

## 19/12 13:30 · sessao 95ec631ab46b · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | bloqueia 2 | proximo: Code confirmar HE60 e ata escalar, certificar REDs e mutantes | onde: app/ponto/services/esmeril_espelho.py:214, app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:150.

Cura construída nos seis arquivos autorizados. Os dois pontos de parada, D2 e D5, aguardam execução integrada [nao verificado].

## 1. Diff por decisão

| Decisão | Alteração | Onde |
|---|---|---|
| D1 | Células carregadas com `janela_com_pad` pelo carregador existente. Vínculos incluem as geradoras nomeadas pelas células carregadas. | `app/ponto/services/esmeril_espelho.py:122–126,201–214` |
| D2 | Captura do resultado real de `apurar_por_fatia`, com cobrança dos períodos e da HE por dia do turno. Asserções anteriores preservadas. | `app/ponto/tests/test_esmeril_espelho.py:119–229` |
| D3 | Reconhecimento de `apurar_por_fatia`, inclusive por apelido. Descrição do esmeril atualizada para A1/A6. | `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:114,147,268` |
| D4 | Identidade, DNA, vínculo e alimentação em memória na montagem comercial. | `app/ponto/tests/test_ramo2b_motor_reds.py:82–113` |
| D5 | Trava Empresa antes de criar as perguntas. Cobrança da ata escalar e da vitalidade da pergunta no destino antes da migração. | `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:50–55,144–164` |
| D6 | Controle da geometria original pela O73. Novas geometrias para 8, −8, 360 e 361 segundos. | `app/ponto/tests/test_par_relampago_nao_se_julga.py:47–119` |
| D7 | Única alteração de produção no esmeril. Cinco arquivos de testes completam a entrega. | Seis arquivos acima. | [nao verificado]
| D8 | Plantão fora do escopo. | `app/ponto/motor_calculo_v2.py:4010` |

### D1 — molde das autoridades existentes

O fechamento alimenta o motor e a porta por fatia com o mapa de células do envelope. `app/ponto/services/fechamento.py:840,987–993`.

O espelho carrega a geometria da janela ampliada e entrega explicitamente essa geometria à porta por fatia. `app/ponto/services/espelho.py:1107–1116,1223–1226`.

O esmeril passa a carregar a janela completa de −2/+1 dias, utilizando `celulas_do_periodo`. O recorte interior `cels` conserva a finalidade das contagens. `app/ponto/turnos.py:1848–1861`, `app/escala/alimentacao.py:54–78`, `app/ponto/services/esmeril_espelho.py:122–126`.

Acrescentei um RED para esse recorte. Uma órfã interior e duas no pad devem produzir medida 1 e ausência de A5. Com as três órfãs na contagem, A5 acenderia indevidamente. `app/ponto/tests/test_esmeril_espelho.py:231–244`.

## 2. Conta dos seis vermelhos

### 1. Comercial mensal

- E19:50–S00:00 = 250 min.
- E01:00–S07:00 = 360 min.
- Trabalhado = 610 min.
- HE = 610 − 480 = 130 min.
- Banco = (610 − 130 − 2640) / 60 = **−36 h**.

A montagem segue o modelo em memória do c2l. As cobranças T610, HE130 e banco−36 permanecem. `app/ponto/tests/test_ramo2b_c2l_red_motor.py:17–46`, `app/ponto/tests/test_ramo2b_motor_reds.py:82–113`.

Execução integrada [nao verificado].

### 2. Migração com falta da pausa

Presença de 720 minutos, desconto cadastral de 60, P660/T660/I0. Permanecem duas faltas escalares, ambas sem hora nominal.

O teste exige `intervalo_saida`, `intervalo_volta`, veredito `furo`, protesto `FURO_PARCIAL` e pergunta viva no destino. Depois exige `PAREI`, rollback, foto intacta e nenhum arquivo de reversão. `app/ponto/juiz_batida.py:267–273,315–338`, `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:144–164`.

Publicação efetiva da ata e veto da migração [nao verificado].

### 3. A6 noturno e controle diurno

| Dia do turno | Diurno | Noturno |
|---|---:|---:|
| 03/08 | 300 − 240 = HE60 | 300 − 240 = HE60 |
| 05/08 | 300 − 240 = HE60 | 300 − 240 = HE60 |
| 07/08 | 300 − 240 = HE60 | 300 − 240 = HE60 |

A última madrugada noturna depende da célula de 08/08. A cobrança agora alcança o resultado real da porta por fatia antes da assinatura A6. `app/ponto/tests/test_esmeril_espelho.py:104–114,143–152,179–194`.

HE60 efetivamente retornada pela fatia [nao verificado].

### 4. A6 com período repetido

| Dia do turno | Períodos |
|---|---|
| 03/08 | 420 − 360 = HE60 e 180 − 120 = HE60 |
| 05/08 | 180 − 120 = HE60 |
| 07/08 | 180 − 120 = HE60 |

Quatro períodos, três dias distintos. O controle de dois dias exige três períodos com HE60 e ausência de A6. `app/ponto/tests/test_esmeril_espelho.py:209–229`, `app/ponto/services/esmeril_espelho.py:219–241`.

Execução integrada [nao verificado].

### 5. Par relâmpago

Pela O73, a saída das 13:01:28 é interna na geometria original. A última saída ocorre depois das 22h, logo a antecipada é zero. `app/ponto/motor_calculo_v2.py:1170–1183`, `app/ponto/calculador/regras.py:294–297`.

Executei isoladamente as funções reais extraídas por AST, com instantes no fuso de São Paulo e sem Django. [nao verificado]

| Geometria | Antecipada obtida |
|---|---:|
| Fragmento sozinho | 518,68 min |
| Geometria original, 361 s | 0 |
| Segundo par externo de 8 s | 0 |
| Segundo par externo invertido, −8 s | 0 |
| 21:34:00–21:40:00, 360 s | 0 |
| 21:33:59–21:40:00, 361 s | **20 min** |

`app/ponto/tests/test_par_relampago_nao_se_julga.py:47–119`.

A conta do último caso é `720 − (181,61 + 19,71 + 361/60) = 512,66`. Os 20 minutos de antecipada externa cabem integralmente no teto. `app/ponto/motor_calculo_v2.py:1354–1378`.

### 6. Censo S3

A varredura AST da implementação atual encontrou:

- 11 sítios censados.
- Zero sítio novo.
- Zero sítio mudo.
- Reconhecimento da chamada direta e por apelido.

`app/ponto/tests/test_s3_leitor_nao_chama_motor.py:147–184,216–245`.

As outras chamadas de produção a `apurar_por_fatia` pertencem aos donos declarados, fechamento e espelho. `app/ponto/services/fechamento.py:991`, `app/ponto/services/espelho.py:1224`, `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:31–38`.

## 3. D5 — alcance da ordem das travas

Existe caminho de produção alcançável com a trava do colaborador já tomada.

1. A rejeição de batida offline chama `apagar`. `app/ponto/views.py:489`.
2. A porta trava o colaborador antes do DELETE. `app/ponto/registro_batida.py:434–442`.
3. O signal do DELETE chama o cartório dentro do ato. `app/ponto/signals.py:114,175–176`.
4. Caso a publicação escalar exija a trava da empresa ainda ausente, o cartório desfaz o savepoint e agenda nova lavra após o commit. `app/ponto/services/cartorio.py:1409–1414,1704,2468–2477,2549–2554`.

Nesse intervalo, a ata anterior pode continuar disponível. Ocorrência efetiva em produção e conclusão do callback [nao verificado].

## 4. Contraexemplo adicional para D1

Considere uma troca de vínculo em 08/08, imediatamente após o fim da janela em 07/08.

A célula de 08/08 pode nomear um vínculo cujo início esteja fora da janela interior. A alimentação truncada perde tanto a célula quanto o candidato necessário ao julgamento da virada. Com o pad e as geradoras carregados, `carregar_dono` recebe os insumos para identificar o vínculo de cada lado da transição. `app/escala/alimentacao.py:165–188`, `app/ponto/services/fechamento.py:264–276,339–381`.

A geometria integrada desse contraexemplo permanece [nao verificado].

## 5. Quem mais lê

| Consumidor | Leitura |
|---|---|
| Retrato individual e API | `app/ponto/services/esmeril_espelho.py:253–257`, `app/api/views_mensageria.py:1825` |
| Retrato da frota | `app/ponto/services/esmeril_espelho.py:269–292,390` |
| Pautas administrativas | `app/ponto/services/pautas_do_esmeril.py:57` |
| Escala certa, A2/A8 | `app/escala/services/escala_certa.py:42`, retorno antecipado em `app/ponto/services/esmeril_espelho.py:132–136` |
| Fechamento e espelho | `app/ponto/services/fechamento.py:991`, `app/ponto/services/espelho.py:1224` |
| Falta escalar e competência entregue | `app/ponto/services/cartorio.py:1704–1712,2167,2347`, `app/folha/export.py:1335–1353` |

## 6. Mutantes para o Code

Os blocos descrevem mutantes independentes. Execução e morte de todos os mutantes [nao verificado].

**M1 — restaurar a alimentação interior para o motor e as fatias.**

Os REDs A6 devem acusar a perda da testemunha financeira na última madrugada. `app/ponto/tests/test_esmeril_espelho.py:151,191,227`.

```diff
--- app/ponto/services/esmeril_espelho.py:203
+ _celulas = {(c.pk, d): cel for d, cel in cels.items()}
```

**M2 — contar também as células do pad.**

A medida passaria de 1 para 3 e A5 acenderia. `app/ponto/tests/test_esmeril_espelho.py:231–244`.

```diff
--- app/ponto/services/esmeril_espelho.py:126
- cels = {d: cel for (_, d), cel in _celulas.items() if ini <= d <= fim}
+ cels = {d: cel for (_, d), cel in _celulas.items()}
```

**M3 — retirar a porta por fatia do censo.**

O selo da chamada transitiva e o selo da lista devem acusar a omissão. `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:268–285`.

```diff
--- app/ponto/tests/test_s3_leitor_nao_chama_motor.py:147
- CHAMADAS = ('autoridade_do_periodo', 'espelho_do_colab', 'calcular_mes', 'resumo_abertos_do_periodo',
-             'apurar_por_fatia')
+ CHAMADAS = ('autoridade_do_periodo', 'espelho_do_colab', 'calcular_mes', 'resumo_abertos_do_periodo')
```

**M4 — retirar a trava antecipada da empresa.**

A precondição dos dois marcos escalares deve falhar antes da migração. `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:150–158`.

```diff
--- app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:55
- travar_entrega(self.emp.pk)
```

**M5 — ampliar o teto temporal em um segundo no motor.**

O caso de 361 segundos passaria a produzir antecipada zero. `app/ponto/tests/test_par_relampago_nao_se_julga.py:104–110`.

```diff
--- app/ponto/motor_calculo_v2.py:1291
- if _dur_s <= 0 or _dur_s <= _TETO_REL:
+ if _dur_s <= 0 or _dur_s <= _TETO_REL + 1:
```

**M6 — retirar o veto do par ínfimo ou invertido.**

Os casos de 8, −8 e 360 segundos passariam a permitir a antecipada externa de 20 minutos. `app/ponto/tests/test_par_relampago_nao_se_julga.py:61,96,112`.

```diff
--- app/ponto/motor_calculo_v2.py:1294
- if _aberto or _nulo:
+ if _aberto:
```

**M7 — retirar O73 do calculador.**

O controle da geometria original voltaria a cobrar 518,68 minutos pela saída interna. `app/ponto/tests/test_par_relampago_nao_se_julga.py:85–94`.

```diff
--- app/ponto/calculador/regras.py:296
- if len(_marcos_das_pontas) == 1:
-     MotorBase._corrigir_pontas_sem_marcos_intervalo(_ps, next(iter(_marcos_das_pontas)))
```

**Complementar D4 — retirar a identidade do colaborador.**

A pilha fornecida em x_2 registra a falha por ausência de `colab.pk`. A restauração da montagem insuficiente deve voltar a acusar essa ausência. `app/ponto/juiz_batida.py:864–880`.

```diff
--- app/ponto/tests/test_ramo2b_motor_reds.py:107
  with patch('ponto.turnos._escalas_da_ata', return_value={colab.pk: vinculo}):
+     del colab.pk
      resultado = _mensal(motor, vinculo, ('19:50', '00:00', '01:00', '07:00'))
```

## 7. Entrega e LEI-AKITA

- **Origem:** `app/ponto/services/esmeril_espelho.py:125,210–214`.
- **Testemunha:** célula pelo carregador único. `app/escala/alimentacao.py:54–78`.
- **RED:** `app/ponto/tests/test_esmeril_espelho.py:143–152,179–229`.
- **Juízes novos:** zero. `app/ponto/services/esmeril_espelho.py:201–214`.

Verificações locais concluídas: compilação em memória dos seis arquivos, censo AST, execução isolada da aritmética D6 e `git diff --check`. O diff contém exatamente os seis arquivos autorizados.

Django, banco, Docker, rede, commit e bytecode ficaram fora da execução. [nao verificado]

**Pendências de certificação:** HE60 pela fatia real, ata escalar sob a ordem correta de travas, RED-CERTO, morte dos mutantes, suíte integral e APROVA-DIFF do opus [nao verificado]. [nao verificado]

## 19/12 13:26 · sessao 0e68889bda01 · ABONO-LE-O-CATALOGO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: fechar a ordem dos tipos no materializador de disputas | onde: app/chamados/management/commands/backfill_fio_morto_e4b.py:467

## 1. Achado D2

O backfill do fio morto também pode lançar ausências de vários colaboradores dentro da mesma transação.

- O `atomic` abrange o lote inteiro e seu laço de execução. `app/chamados/management/commands/backfill_fio_morto_e4b.py:467,488,539`.
- Os colaboradores já são travados antecipadamente, por coleção. `app/chamados/management/commands/backfill_fio_morto_e4b.py:322-327,475`.
- O materializador percorre todas as perguntas prontas de cada disputa. Seus blocos atômicos ficam aninhados na transação do lote. `app/chamados/services/materializacao.py:2376-2385,2465-2491`.
- O ramo `declara_falta` admite os códigos `falta` e `atestado`, determinados pela resposta. `app/chamados/services/materializacao.py:1071,1087,1881-1882`; `app/chamados/models.py:4676-4679`.

Portanto, existe alcance transacional de vários colaboradores e dois códigos de tipo, sem ordenação dos códigos. A existência dessas perguntas no acervo atual está [nao verificado].

A condição de parada de D2 impede concluir a construção nesta volta.

## 2. Censo D2 até a parada

| Escritor ou chamador | Colaboradores por transação | Códigos de tipo | Evidência |
|---|---:|---:|---|
| Abandono | N | 1, falta | `app/ponto/management/commands/marcar_abandono_provisorio.py:22,79,104` |
| Regularização de turno | 1 | 1, falta | `app/ponto/services/regularizacao.py:87,109-117` |
| Porta de ausência da IA | 1 | 1 | `app/core/views_ia.py:999-1002` |
| Espelho de férias, por agendamento | 1 | 1, férias | `app/ponto/services/ausencia.py:1582,1632` |
| Rederivação de minutos, por linha | 1 | 1 | `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:136,171` |
| Cadastro de tipo, por chamada | 0 | 1 | `app/ponto/services/ausencia.py:2005-2030` |
| **Backfill do fio morto** | **N** | **Até 2, em ordem variável** | `app/chamados/management/commands/backfill_fio_morto_e4b.py:467,488,539`; `app/chamados/services/materializacao.py:1087,1882` |
| **Validação inline de disputa** | **1** | **Até 2, em ordem variável** | `app/chamados/views_cobrar.py:214-226`; `app/chamados/services/validacao.py:862` |

O restante do censo, incluindo os chamadores indiretos de férias e as transações dos escritores de projeção, ficou [nao verificado] pela parada de D2.

## 3. Contraexemplo adicional

Dois lotes de empresas distintas podem percorrer perguntas em ordens diferentes.

| Transação A | Transação B |
|---|---|
| Trava seus colaboradores | Trava seus colaboradores |
| Trava o tipo `falta` | Trava o tipo `atestado` |
| Espera pelo tipo `atestado` | Espera pelo tipo `falta` |

O cadastro possui código globalmente único, e a admissão usa trava exclusiva da respectiva linha. `app/ponto/models.py:582`; `app/ponto/services/ausencia.py:94`.

Esse ciclo sobreviveria à antecipação das travas de colaboradores prevista em D1. Reprodução e SQLSTATE `40P01` [nao verificado].

## 4. D4 — Dublê sem banco

Confirmada a incompatibilidade em `app/ponto/tests/test_cobparc_marco_no_periodo.py:49-64`.

Outros dois sítios encontrados na busca simulam cobertura vazia:

- `app/ponto/tests/test_feriado_um_juiz.py:382-383`.
- `app/ponto/tests/test_razao_sobra_fechamento.py:121-126`.

Não encontrei outra ocorrência direta com cobertura não vazia e `parciais_vigentes` simulado. Exercícios indiretos [nao verificado].

## 5. Diff, RED e M10

**Diff vazio.** A cópia permanece na base `e62b880fcd813250033f89bfc5f2124f93c47883`, com `git status --short` vazio.

RED e M10 ficaram suspensos pela condição de parada de D2. Nenhum teste novo foi escrito ou executado. [nao verificado]

Mutante M10 previsto pelo contrato, apresentado apenas como remoção conceitual da cura D1:

```diff
-        PerguntaDisputa.trava_na_ordem([colab.pk for colab, _, _, _ in abandonos])
```

O teste que deverá matá-lo é a corrida de dois colaboradores solicitada para `app/ponto/tests/test_abono_a4_portas.py`. Implementação, RED e morte do mutante [nao verificado].

## 6. Contratos existentes

- O rollback integral e o dry-run são exigidos em `app/ponto/tests/test_lost_update_ausencia_c5.py:379-410`.
- A ordem crescente das travas é exigida em `app/ponto/tests/test_lost_update_ausencia_c7.py:72-93`.
- Os recortes de abandono e a guarda de competências entregues são exigidos em `app/ponto/tests/test_abandono_nucleo.py:86-162`.

Execução e compatibilidade dessas provas com a cura futura [nao verificado].

**LEI-AKITA** — origem `app/ponto/management/commands/marcar_abandono_provisorio.py:23`, testemunha `app/chamados/models.py:3239-3287`, RED pendente, quem-mais-le censo D2 parcial, juízes novos 0, padrão juiz único.

## 19/12 13:21 · sessao a67e93a21998 · ABONO-LE-O-CATALOGO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: fechar a ordem global das travas e adequar a fixture sem banco | onde: app/ponto/management/commands/marcar_abandono_provisorio.py:79

## 1. Bloqueios

**B1 — D2: ordem de aquisição entre transações.**

O diff candidato estabelece Empresa → Colaborador → Ausência existente → TipoAusencia nos escritores canônicos. `app/ponto/services/ausencia.py:109,133,497,537,559,801`.

Entretanto, existe um produtor fora de ARQUIVOS que mantém uma transação abrangendo vários colaboradores. O contraexemplo é:

1. O comando de abandono lança uma falta para o colaborador A e conserva a trava do tipo até o commit. [nao verificado]
2. O Resolver Dia trava o colaborador B e tenta lançar uma falta.
3. O comando de abandono tenta adquirir a trava de B enquanto o Resolver espera pela linha do tipo.

Sítios: `app/ponto/management/commands/marcar_abandono_provisorio.py:22,76,79,104` e `app/ponto/services/veredito_celula.py:365,367,501,505`.

A ordem global exige antecipar as travas dos colaboradores desse lote. A construção dependente foi suspensa pela D2. Reprodução concorrente [nao verificado].

**B2 — Fixture sem banco incompatível com D3.**

`GradeNoturnaTest` simula a cobertura e `parciais_vigentes`, mas a fotografia fresca exige outra alimentação. O arquivo está fora de ARQUIVOS. É necessária uma adequação do dublê, preservando suas asserções. `app/ponto/tests/test_cobparc_marco_no_periodo.py:49,57,59,64`.

## 2. Construção deixada na cópia

| Entrega candidata | Sítio |
|---|---|
| Validação compartilhada de efeito, parcialidade e minutos | `app/ponto/services/ausencia.py:75,91` |
| Cadastro transacional e proteção das referências, inclusive rejeitadas | `app/ponto/services/ausencia.py:2005,2019,2024` |
| Admissão e edição sob a trava do cadastro | `app/ponto/services/ausencia.py:559,801` |
| Aviso na porta do cadastro | `app/ponto/views_tipos_ausencia.py:94` |
| Catálogo fresco, propagação de erro e resposta vazia | `app/ponto/catalogo/ausencias.py:240,269,277` |
| Fotografia única de efeito, rótulo e parcialidade | `app/escala/utils.py:1310,1338` |
| Impressão e ata v6 nos dois ramos do cartório | `app/ponto/services/cartorio.py:164,592,814,1485,1496,1630,1657` |
| Projeção do efeito lavrado | `app/escala/services/leitor_celula.py:566` |
| Três mapas comuns e interpretação das atas legadas | `app/ponto/services/dia_pago.py:399` |
| Materialização mensal e diária | `app/ponto/services/fechamento.py:1321,1343,1461,1521` |
| Prova positiva do previsto zero | `app/ponto/services/dia_pago.py:437,481,486` |
| Prontidão e causa afastado | `app/folha/export.py:1244,1268`, `app/folha/causas.py:28,80,162` |
| Categoria e apresentação de afastado | `app/folha/retrato_folha.py:296`, `app/templates/ponto/_fech_linha.html:6,37` |
| Cartão com competência e recorte da prova | `app/relatorios/cartao_pela_celula.py:143,162,339` |

A validade operacional dessas alterações permanece [nao verificado].

## 3. REDs escritos

| RED | Testemunha |
|---|---|
| R1 — Cadastro inválido, inativação, retirada da parcialidade e alteração válida | `app/ponto/tests/test_abono_le_catalogo.py:125,132,143,211` |
| R2 — Quatro ordens concorrentes, cadastro recente e falha da leitura fresca | `app/ponto/tests/test_abono_a4_portas.py:156,344,429`; `app/ponto/tests/test_abono_le_catalogo.py:186,197` |
| R3 — Ambas as entradas do Plano de Folgas | `app/ponto/tests/test_abono_a4_portas.py:293,296` |
| R4 — Cartão, jornada desconhecida, ausência de escala, ata legada e vínculo | `app/relatorios/tests/test_lavratura_parcial.py:142,166,189,198,243,260` |
| R5 — Matriz, fechamento, DiaPago, causa e prontidão | `app/folha/tests/test_abono_le_catalogo.py:55,92,100,113,135`; `app/ponto/tests/test_abono_le_catalogo.py:270,295,346` |
| R6 — Transição INSS, idempotência, horizonte, entrega e cobrança encerrada | `app/ponto/tests/test_abono_a4_portas.py:59,107,118,178,208,239` |
| R7 — Cobrança manual, passivo e vigia | `app/ponto/tests/test_abono_a4_portas.py:299,324` |

Todos os REDs e seus motivos de falha na execução [nao verificado].

As quatro fixtures da D7b foram adequadas, preservando suas asserções. `app/ponto/tests/test_lost_update_ausencia_c12.py:19`, `app/ponto/tests/test_lost_update_ausencia_c13.py:19`, `app/ponto/tests/test_ausencia_tipo_rejulga.py:24`, `app/ponto/tests/test_ausencia_doc_na_tela.py:22`.

## 4. Mutantes para o rito RED-CERTO

Os nove diffs abaixo descrevem mutantes independentes. Nenhum foi executado. O motivo esperado de cada morte está [nao verificado].

**M1 — Cadastro aceita SUPRIME parcial.** `app/ponto/services/ausencia.py:82`

```diff
-    if tipo_ausencia.efeito == SUPRIME and tipo_ausencia.parcial:
-        raise AusenciaInvalida('Tipo que suprime a jornada nao pode ser lancavel por minutos.',
-                               codigo='suprime_parcial')
```

Mata: `test_cadastro_recusa_suprime_parcial_e_efeito_invalido`. O POST criaria o tipo incompatível. `app/ponto/tests/test_abono_le_catalogo.py:125`.

**M2 — Cadastro permite inativação referenciada.** `app/ponto/services/ausencia.py:2025`

```diff
-        if not tipo_ausencia.ativo and referencias.exists():
-            raise AusenciaInvalida('Tipo de ausencia em uso. Corrija as ausencias vinculadas antes de inativar.')
```

Mata: `test_cadastro_recusa_inativar_tipo_com_referencia_em_qualquer_estado`. `app/ponto/tests/test_abono_le_catalogo.py:132`.

**M3 — Admissão sem trava da linha do tipo.** `app/ponto/services/ausencia.py:94`

```diff
-    cadastro = TipoAusencia.objects.select_for_update().filter(codigo=tipo).first()
+    cadastro = TipoAusencia.objects.filter(codigo=tipo).first()
```

Matam: as quatro provas concorrentes, pela ausência de espera comprovada em `pg_blocking_pids`. `app/ponto/tests/test_abono_a4_portas.py:429,432,435,438`.

**M4 — Edição sem validação do cadastro.** `app/ponto/services/ausencia.py:801`

```diff
-    _validar_admissao_do_tipo(tipo, minutos=minutos)
```

Mata: `test_admissao_e_edicao_recusam_cadastro_invalido_e_minutos`. `app/ponto/tests/test_abono_le_catalogo.py:163`.

**M5 — Grade consulta o catálogo em cache.** `app/escala/utils.py:1310`

```diff
-    cadastro = vigente(fresco=True) if _aus_por_dia else {}
+    cadastro = vigente() if _aus_por_dia else {}
```

Matam: a fotografia de efeito, rótulo e parcialidade e o lote com cadastro recente. `app/ponto/tests/test_abono_le_catalogo.py:197`, `app/ponto/tests/test_abono_a4_portas.py:156`.

**M6 — Leitura fresca recorre ao congelado.** `app/ponto/catalogo/ausencias.py:277`

```diff
     if fresco:
-        return _do_banco(fresco=True)
+        return _do_banco() or CATALOGO
```

Mata: `test_leitura_fresca_propaga_erro_e_retorna_vazio`. `app/ponto/tests/test_abono_le_catalogo.py:186`.

**M7 — Prova do zero aceita jornada desconhecida.** `app/ponto/services/dia_pago.py:486`

```diff
-        if esc.eh_dia_trabalho(data, celulas=celulas, folgas=folgas, feriados=feriados) is not False:
+        if esc.eh_dia_trabalho(data, celulas=celulas, folgas=folgas, feriados=feriados) is True:
```

Matam: as provas de célula com `trabalha=None` e 12x36 sem âncora. `app/relatorios/tests/test_lavratura_parcial.py:198,243`.

**M8 — Prova do zero ignora o vínculo.** `app/ponto/services/dia_pago.py:481`

```diff
-        if julgar_vinculo(data, ata).fora_vinculo:
-            continue
```

Mata: `test_dia_fora_do_vinculo_prova_zero_mesmo_com_plantao_na_escala`. `app/relatorios/tests/test_lavratura_parcial.py:260`.

**M9 — Impressão v6 omite o efeito.** `app/ponto/services/cartorio.py:592`

```diff
-    if ausencia_efeito is not None and (regra or 0) >= 6:
-        partes.append('ausencia_efeito:%s' % ausencia_efeito)
```

Matam: as provas de relavra sem forçar e de distinção das impressões v6. `app/ponto/tests/test_abono_le_catalogo.py:264,267,314`.

## 5. Estado da entrega

A conferência estática passou no `git diff --check` e na análise AST dos 25 arquivos Python alterados. O HEAD permaneceu em `64694b79f4ea83abfc120a4386c7eace25f66d86`.

Suíte, catraca 24/1, REDs, mutantes, condição de acervo e O28 [nao verificado]. [nao verificado]

**A cópia contém a construção candidata, bloqueada para pouso pela D2.** [nao verificado]

LEI-AKITA: origem=app/ponto/services/ausencia.py:75,91,2005, testemunha=app/ponto/services/cartorio.py:814 e app/escala/utils.py:1310, RED=R1–R7, quem-mais-le=censo fornecido, juizes novos=0, padrao=juiz unico.

## 19/12 13:18 · sessao b34abc003e97 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code certificar RED, mutantes e tratar a CATRACA preexistente | onde: app/core/tests/test_medida_turno_do_par.py:287

## 1. Cura construída

A carga de `dia_das_batidas` passou a entregar, mediante `com_carga=True`, o mapa por PK, as batidas apuráveis ordenadas, as células e os vínculos candidatos. O coletor utiliza essa alimentação e consulta `vinculo_do_dia` diretamente. [app/ponto/turnos.py:3027,3050-3058,3240; app/ponto/propositor.py:348-355]

- Cinco RED novos escritos antes da cura.
- Juízes novos: zero.
- Arquivos alterados: três.
- `test_contract_no_batida_date.py` dispensou alteração. A projeção existente permaneceu no próprio juiz. [app/ponto/tests/test_contract_no_batida_date.py:365]
- Sintaxe dos três arquivos conferida por AST. `git diff --check` passou. [nao verificado]
- Django, ORM, suíte e mutantes [nao verificado]. [nao verificado]

### Bloqueio preexistente

O anexo x_2 registra a falha da CATRACA. Conferi estaticamente, usando o detector existente, que `dia_posicional_completo` apresenta zero ocorrências B1 tanto na base quanto na cópia. O registro congelado ainda exige uma ocorrência. [app/core/medida_turno_do_par.py:197-229; app/core/tests/test_medida_turno_do_par.py:287,544-550]

O arquivo necessário para tratar essa pendência está expressamente fora do escopo pelo D8. A construção está entregue, com esse bloqueio de certificação identificado.

## 2. Conta das consultas

| Consulta | Origem na base | Destino |
|---|---|---|
| Célula independente | app/escala/servico_jornada.py:46-48 | Eliminada |
| Vínculo independente, quando necessário | app/escala/servico_jornada.py:64-66 | Eliminada |
| Segunda leitura das batidas | app/ponto/propositor.py:368, na base | Eliminada |
| Batidas apuráveis | app/ponto/turnos.py:3163-3168 | Aproveitada |
| Células | app/ponto/turnos.py:3207 | Aproveitada |
| Vínculos | app/ponto/turnos.py:3220-3222 | Aproveitada |

A consulta independente de célula já traz a geradora por JOIN. Por isso, a economia esperada depende do cadastro. [app/escala/servico_jornada.py:46-66]

| Cenário | Base esperada | Cura esperada |
|---|---:|---:|
| Com geradora dentro dos candidatos | 5 | 3 |
| Célula sem geradora | 6 | 3 |
| Sem célula | 6 | 3 |
| Geradora de D+1 fora dos candidatos | 6 | 4 |

Contagens ORM dessa tabela [nao verificado]. A quarta consulta decorre exclusivamente do `mais` existente. [app/escala/alimentacao.py:157-161]

Aplicando a economia esperada de três consultas às chamadas efetivamente medidas em x_3:

- Um chamado: `149 − 3 = 146`, teto 148.
- Três chamados: `239 − 5 × 3 = 224`, teto 224.

Resultado após a cura [nao verificado]. Tetos definidos em app/ponto/tests/test_selo_chokepoint_escrita.py:277,291.

## 3. Janela e equivalência — D5

Conforme a prova aceita de x_4:

- A marca sem reclamante recebe seu dia civil. [app/ponto/turnos.py:3109-3118]
- O turno recebe o dia civil da referência ou sua véspera. [app/ponto/turnos.py:292-325]
- A carga histórica começa na primeira marca civil menos um dia e termina na última. As células recebem ainda o pad existente. [app/ponto/turnos.py:3192-3207; app/ponto/turnos.py:1860]

Assim, quando existe marca atribuída a D, a alimentação contém a janela necessária para selecionar o vínculo de D.

| Entrada | Resposta por leitura |
|---|---|
| Geradora própria vigente | Ambas escolhem a geradora por PK. |
| Geradora fora da vigência | Ambas devolvem `None`. |
| Célula sem geradora | Ambas aplicam a precedência de vigência. |
| Dia sem célula, com marca atribuída | Mesma precedência de vigência. |
| Geradora de outro colaborador | A carga recusa o vínculo alheio. Divergência aceita em D5. |
| Última marca em D−1, vínculo começando em D, sem marca atribuída a D | A alimentação pode divergir. O coletor devolve `False` em ambos os caminhos. |

Fundamentos: app/escala/servico_jornada.py:46-66; app/escala/alimentacao.py:130-161,181-189,213-224,281-298; app/ponto/propositor.py:353-355.

A geradora alheia é tratada pelo balde do proprietário, conforme a carga existente. O comentário registra zero casos em produção na medição histórica. [app/escala/alimentacao.py:130-136] Medição atual [nao verificado].

Empates exatos em `ativa` e `data_inicio` permanecem sujeitos à ordenação da consulta e ao desempate existente da juíza. Uma divergência efetiva entre as duas janelas nessa condição [nao verificado]. [app/escala/alimentacao.py:150-156,297-298]

### Universo e posição

O coletor percorre as marcas da carga, ordenadas por timestamp e PK, selecionando somente as PKs atribuídas a D. Marcas simultâneas produzem o mesmo minuto posicional. A conversão para o eixo de minutos e os marcos do template permanecem os mesmos. [app/ponto/turnos.py:3163-3168; app/ponto/propositor.py:357-382]

### Contraexemplo adicional

Célula de D nomeia um vínculo encerrado em D−1. Outro vínculo cobre D e possui marcos coincidentes com as batidas 09:00–13:00.

A resposta esperada permanece `False`, pois a geradora nomeada está fora da vigência e a juíza devolve `None`. Escolher o outro candidato violaria a decisão da célula. [app/escala/alimentacao.py:281-298; app/ponto/propositor.py:355-357]

Execução desse contraexemplo [nao verificado].

## 4. RED-CERTO

Cada expectativa abaixo é deduzida pela leitura da base. Execução do RED e morte dos mutantes [nao verificado].

| Teste | Motivo esperado do RED na base | Mutante | [nao verificado]
|---|---|---|
| Carga com geradora, linha 94 | Duas leituras de batidas e duas de células | M1, M2 |
| Célula sem geradora, linha 101 | Duas leituras de cada tabela | M1, M2 |
| Dia sem célula, linha 109 | Duas leituras de cada tabela | M1, M2 |
| Geradora mais antiga, linha 117 | O resultado já é `True`, mas excede o teto | M1, M2, M3 |
| Geradora de amanhã, linha 129 | Excede o teto antes e depois da célula adicional | M1, M2, M4 |
| `test_RED_a`, linha 141 | A chamada da base omite `com_carga=True` | Segunda chamada ao juiz |
| `test_RED_d`, linha 167 | Duas leituras de `ponto_batida` | M1, M5 |

Todas as linhas acima pertencem a app/ponto/tests/test_propositor_dia_do_juiz.py.

O caso da geradora antiga usa marcas 09:00–13:00 e o vínculo concorrente 18:00–22:00. O desvio de nove horas excede a tolerância de 240 minutos do juiz posicional. [app/ponto/tests/test_propositor_dia_do_juiz.py:117-127; app/ponto/propositor.py:78,152]

Os controles exigidos em (d) preservam suas asserções:

- Saída 00:10 reclamada pelo dia anterior, `True`. [app/ponto/tests/test_propositor_dia_do_juiz.py:191-196]
- Noturno previsto 18:00–02:00, `False`. [app/ponto/tests/test_propositor_dia_do_juiz.py:218-222]

### D6(a)

A asserção exige exatamente uma chamada com os três argumentos posicionais e `com_carga=True`. Este mutante adicional deve morrer especificamente na contagem de chamadas. [app/ponto/tests/test_propositor_dia_do_juiz.py:147-150]

```diff
--- a/app/ponto/propositor.py
+++ b/app/ponto/propositor.py
@@ -352,0 +353 @@
+    dia_das_batidas(colab, dia - um_dia, dia + um_dia)
```

### D6(d)

O teste verifica primeiro a quantidade de leituras e a cláusula SQL `retratada_em IS NULL`. Depois confere `False` e o mapa `{e.pk: D}`. M5 deve morrer na asserção SQL mesmo que o resultado posicional coincida. [app/ponto/tests/test_propositor_dia_do_juiz.py:172-179] [nao verificado]

## 5. Mutantes solicitados

Aplicação individual sobre a cura.

**M1 — Segunda leitura das batidas.** Mortes esperadas nos RED de carga única e D6(d).

```diff
--- a/app/ponto/propositor.py
+++ b/app/ponto/propositor.py
@@ -370 +370,3 @@
-    for b in batidas:
+    from ponto.turnos import batidas_apuraveis
+    pks = [pk for pk, d in dias.items() if d == dia]
+    for b in batidas_apuraveis(colab).filter(pk__in=pks):
```

**M2 — Retorno de `escala_vigente`.** Mortes esperadas nos RED de contagem de células e vínculos.

```diff
--- a/app/ponto/propositor.py
+++ b/app/ponto/propositor.py
@@ -355 +355,2 @@
-    ec = vinculo_do_dia(getattr(colab, 'pk', colab), dia, escalas, celulas=celulas)
+    from escala.servico_jornada import escala_vigente
+    ec = escala_vigente(colab, dia)
```

**M3 — Escolha sem célula.** O caso da geradora antiga deve devolver `False`.

```diff
--- a/app/ponto/propositor.py
+++ b/app/ponto/propositor.py
@@ -355 +355 @@
-    ec = vinculo_do_dia(getattr(colab, 'pk', colab), dia, escalas, celulas=celulas)
+    ec = vinculo_do_dia(getattr(colab, 'pk', colab), dia, escalas)
```

**M4 — Célula de amanhã entregue como célula de D.** O RED da geradora de amanhã deve devolver `False` depois da criação dessa célula.

```diff
--- a/app/ponto/propositor.py
+++ b/app/ponto/propositor.py
@@ -355 +355,3 @@
-    ec = vinculo_do_dia(getattr(colab, 'pk', colab), dia, escalas, celulas=celulas)
+    cid = getattr(colab, 'pk', colab)
+    ec = vinculo_do_dia(cid, dia, escalas,
+                        celulas={(cid, dia): celulas.get((cid, dia + um_dia))})
```

**M5 — Universo cru entregue pela carga.** O RED D6(d) deve reprovar a ausência do filtro SQL.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -3163 +3163,2 @@
-            apuraveis = batidas_apuraveis(None).filter(colaborador_id__in=ids)
+            from ponto.models import Batida
+            apuraveis = Batida.objects.filter(colaborador_id__in=ids)
```

Todos os mutantes estão descritos para execução pelo Code [nao verificado].

## 6. Quem mais lê

Censo do coletor:

- Reconciliador, pelo veto posicional — app/chamados/reconciliador.py:113-116.
- Emissor de disputa — app/chamados/services/disputa_emissao.py:140.
- Alertas de turno — app/ponto/management/commands/processar_alertas_turno.py:204.

A porta pública também atende leitores de espelho, fechamento, exportação, API, escala e apresentação de marcações. Exemplos conferidos em app/ponto/services/espelho.py:485; app/ponto/services/fechamento.py:603; app/folha/export.py:527; app/api/views.py:1418; app/escala/regua_defesa.py:514; app/ponto/turnos.py:3127.

Esses chamadores recebem o mapa por PK pelo caminho padrão de `dia_das_batidas`. [app/ponto/turnos.py:3055-3058]

## 7. Diff integral

Diff com contexto zero, contra a base solicitada.

```diff
diff --git a/app/ponto/propositor.py b/app/ponto/propositor.py
index 987317806..576afbd93 100644
--- a/app/ponto/propositor.py
+++ b/app/ponto/propositor.py
@@ -348,3 +348,8 @@ def dia_posicional_completo(colab, dia):
-    from ponto.turnos import batidas_apuraveis, dia_das_batidas
-    from escala.servico_jornada import escala_vigente
-    ec = escala_vigente(colab, dia)
+    from ponto.turnos import dia_das_batidas
+    from escala.alimentacao import vinculo_do_dia
+    um_dia = _dtp.timedelta(days=1)
+    dias, batidas, celulas, escalas = dia_das_batidas(
+        colab, dia - um_dia, dia + um_dia, com_carga=True)
+    if dia not in dias.values():
+        return False
+    ec = vinculo_do_dia(getattr(colab, 'pk', colab), dia, escalas, celulas=celulas)
@@ -360,2 +364,0 @@ def dia_posicional_completo(colab, dia):
-    um_dia = _dtp.timedelta(days=1)
-    dias = dia_das_batidas(colab, dia - um_dia, dia + um_dia)
@@ -364 +366,0 @@ def dia_posicional_completo(colab, dia):
-    pks = [pk for pk, dia_da_batida in dias.items() if dia_da_batida == dia]
@@ -367,2 +369,4 @@ def dia_posicional_completo(colab, dia):
-    # L-025: universo apuravel, ja ordenado por timestamp.
-    for b in batidas_apuraveis(colab).filter(pk__in=pks):
+    # L-025: universo apuravel da mesma carga, ja ordenado por timestamp.
+    for b in batidas:
+        if dias.get(b.pk) != dia:
+            continue
diff --git a/app/ponto/tests/test_propositor_dia_do_juiz.py b/app/ponto/tests/test_propositor_dia_do_juiz.py
index 91bbfb350..6d8c69421 100644
--- a/app/ponto/tests/test_propositor_dia_do_juiz.py
+++ b/app/ponto/tests/test_propositor_dia_do_juiz.py
@@ -15,0 +16 @@ from unittest.mock import patch
+from django.db import connection
@@ -16,0 +18 @@ from django.test import TestCase, override_settings
+from django.test.utils import CaptureQueriesContext
@@ -24 +26 @@ from ponto.propositor import dia_posicional_completo
-from ponto.turnos import batidas_apuraveis, batidas_do_dia_turno, dia_das_batidas
+from ponto.turnos import batidas_do_dia_turno, dia_das_batidas
@@ -45 +47 @@ class PropositorDiaDoJuizTest(TestCase):
-    def _cadastro(self, dia, hi='09:00', hf='13:00'):
+    def _cadastro(self, dia, hi='09:00', hf='13:00', *, fim_vigencia=None):
@@ -58 +60 @@ class PropositorDiaDoJuizTest(TestCase):
-            ativa=False, data_inicio=dia, data_fim=dia, data_ancora_colaborador=dia,
+            ativa=False, data_inicio=dia, data_fim=fim_vigencia or dia, data_ancora_colaborador=dia,
@@ -64,0 +67 @@ class PropositorDiaDoJuizTest(TestCase):
+        return vinculo
@@ -79,0 +83,58 @@ class PropositorDiaDoJuizTest(TestCase):
+    @staticmethod
+    def _leituras_de(consultas, tabela):
+        return [q['sql'] for q in consultas if f'FROM "{tabela}"' in q['sql']]
+
+    def _assert_carga_unica(self, consultas, *, vinculos=1):
+        for tabela, quantidade in (
+            ('ponto_batida', 1), ('escala_celuladia', 1), ('escala_escalacolaborador', vinculos),
+        ):
+            self.assertEqual(len(self._leituras_de(consultas, tabela)), quantidade, tabela)
+        self.assertEqual(len(consultas), 2 + vinculos)
+
+    def test_RED_carga_unica_com_geradora(self):
+        self._cadastro(D)
+        self._salvar(self._marca(D, '09:00', 'E'), self._marca(D, '13:00', 'S'))
+        with CaptureQueriesContext(connection) as consultas:
+            self.assertTrue(dia_posicional_completo(self.colab, D))
+        self._assert_carga_unica(consultas)
+
+    def test_RED_carga_unica_celula_sem_geradora(self):
+        self._cadastro(D)
+        CelulaDia.objects.filter(colaborador=self.colab, data=D).update(escala_geradora=None)
+        self._salvar(self._marca(D, '09:00', 'E'), self._marca(D, '13:00', 'S'))
+        with CaptureQueriesContext(connection) as consultas:
+            self.assertTrue(dia_posicional_completo(self.colab, D))
+        self._assert_carga_unica(consultas)
+
+    def test_RED_carga_unica_dia_sem_celula(self):
+        self._cadastro(D)
+        CelulaDia.objects.filter(colaborador=self.colab, data=D).delete()
+        self._salvar(self._marca(D, '09:00', 'E'), self._marca(D, '13:00', 'S'))
+        with CaptureQueriesContext(connection) as consultas:
+            self.assertTrue(dia_posicional_completo(self.colab, D))
+        self._assert_carga_unica(consultas)
+
+    def test_RED_carga_unica_marcos_da_geradora_mais_antiga(self):
+        antiga = self._cadastro(VESPERA, fim_vigencia=D)
+        self._cadastro(D, '18:00', '22:00')
+        dna = CelulaDia.objects.get(colaborador=self.colab, data=VESPERA).dna
+        CelulaDia.objects.filter(colaborador=self.colab, data=D).update(
+            escala_geradora=antiga, dna=dna)
+        self._salvar(self._marca(D, '09:00', 'E'), self._marca(D, '13:00', 'S'))
+        # A vigencia mais recente tem marcos a 9h das marcas (fora da regua).
+        with CaptureQueriesContext(connection) as consultas:
+            self.assertTrue(dia_posicional_completo(self.colab, D))
+        self._assert_carga_unica(consultas)
+
+    def test_RED_carga_unica_geradora_de_amanha_fora_dos_candidatos(self):
+        self._cadastro(D)
+        self._salvar(self._marca(D, '09:00', 'E'), self._marca(D, '13:00', 'S'))
+        with CaptureQueriesContext(connection) as antes:
+            self.assertTrue(dia_posicional_completo(self.colab, D))
+        self._cadastro(AMANHA, '18:00', '22:00')
+        with CaptureQueriesContext(connection) as depois:
+            self.assertTrue(dia_posicional_completo(self.colab, D))
+        # A celula seguinte entra no pad, sua geradora vem pela leitura de mais=.
+        self._assert_carga_unica(antes)
+        self._assert_carga_unica(depois, vinculos=2)
+
@@ -89 +150 @@ class PropositorDiaDoJuizTest(TestCase):
-        juiz.assert_called_once_with(self.colab, VESPERA, AMANHA)
+        juiz.assert_called_once_with(self.colab, VESPERA, AMANHA, com_carga=True)
@@ -110,0 +172,7 @@ class PropositorDiaDoJuizTest(TestCase):
+        # Uma leitura apuravel, mesmo se o mapa sozinho ja excluir a retratada.
+        with CaptureQueriesContext(connection) as consultas:
+            completo = dia_posicional_completo(self.colab, D)
+        leituras = self._leituras_de(consultas, 'ponto_batida')
+        self.assertEqual(len(leituras), 1)
+        self.assertIn('"ponto_batida"."retratada_em" IS NULL', leituras[0])
+        self.assertFalse(completo)
@@ -112,5 +179,0 @@ class PropositorDiaDoJuizTest(TestCase):
-        # O mapa tambem exclui a retratada. Espiar a porta real do universo
-        # prende D2 mesmo se o mutante cru preservar o recorte pelo mapa (D1).
-        with patch('ponto.turnos.batidas_apuraveis', wraps=batidas_apuraveis) as universo:
-            self.assertFalse(dia_posicional_completo(self.colab, D))
-        universo.assert_any_call(self.colab)
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
index 367a9b3d1..589ce8e4f 100644
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -3027 +3027 @@ def batidas_apuraveis(colab, ini=None, fim=None, *, batidas=None):
-def dia_das_batidas(colab, ini, fim, *, batida_reapresentada=None):
+def dia_das_batidas(colab, ini, fim, *, batida_reapresentada=None, com_carga=False):
@@ -3048,0 +3049,4 @@ def dia_das_batidas(colab, ini, fim, *, batida_reapresentada=None):
+
+    `com_carga=True` devolve (dias, batidas, celulas, escalas) da mesma carga:
+    o mapa de PKs, o historico em ordem de timestamp, as celulas da janela
+    historica por (colaborador_id, data) e os candidatos do colaborador.
@@ -3051,4 +3055,4 @@ def dia_das_batidas(colab, ini, fim, *, batida_reapresentada=None):
-    _, dias = _carregar_dias_das_batidas(
-        [cid], ini, fim, batida_reapresentada=batida_reapresentada,
-    ).get(cid, ([], {}))
-    return dias
+    resultado = _carregar_dias_das_batidas(
+        [cid], ini, fim, batida_reapresentada=batida_reapresentada, com_carga=com_carga,
+    ).get(cid, ([], {}, (), {}, ()))
+    return resultado[1:] if com_carga else resultado[1]
@@ -3142 +3146 @@ def _carregar_dias_das_batidas(ids, ini=None, fim=None, escalas_ata=None, *,
-                              batidas_lidas=None, celulas_lidas=None, batidas_exibicao=None):
+                              batidas_lidas=None, celulas_lidas=None, batidas_exibicao=None, com_carga=False):
@@ -3146,0 +3151 @@ def _carregar_dias_das_batidas(ids, ini=None, fim=None, escalas_ata=None, *,
+    Com com_carga, inclui a alimentação de cada julgamento na resposta.
@@ -3223,2 +3228,4 @@ def _carregar_dias_das_batidas(ids, ini=None, fim=None, escalas_ata=None, *,
-        dna = marcos_dna_periodo(cid, min_cel, max_cel, celulas={(cid, d): c for d, c in cels.items()})
-        turnos = _turnos_do_colab_puro(cid, inicio, ultimo, batidas, cels, escalas_ata.get(cid, ()),
+        celulas_por_chave = {(cid, d): c for d, c in cels.items()}
+        dna = marcos_dna_periodo(cid, min_cel, max_cel, celulas=celulas_por_chave)
+        escalas = escalas_ata.get(cid, ())
+        turnos = _turnos_do_colab_puro(cid, inicio, ultimo, batidas, cels, escalas,
@@ -3232 +3239,4 @@ def _carregar_dias_das_batidas(ids, ini=None, fim=None, escalas_ata=None, *,
-        out[(cid, anterior) if evento is not None else cid] = (turnos, dias)
+        resultado = (turnos, dias)
+        if com_carga:
+            resultado += (batidas, celulas_por_chave, escalas)
+        out[(cid, anterior) if evento is not None else cid] = resultado
```

LEI-AKITA: origem=app/ponto/propositor.py::dia_posicional_completo e app/ponto/turnos.py::dia_das_batidas, testemunha=app/ponto/turnos.py::dia_das_batidas, RED=app/ponto/tests/test_selo_chokepoint_escrita.py e test_propositor_dia_do_juiz.py, quem-mais-le=censo acima, juizes novos=0, padrao=juiz unico.

## 19/12 13:16 · sessao 13e23cc9473a · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | bloqueia 2 | fila 0 | proximo: f19 corrigir alimentacao do esmeril e certificar os seis REDs | onde: app/ponto/services/esmeril_espelho.py:206, app/ponto/tests/test_s3_leitor_nao_chama_motor.py:146

## 1. Classificação dos seis vermelhos

Há uma regressão de produção manifestada em dois testes, duas montagens insuficientes, um gabarito envelhecido e uma regressão no instrumento de censo. Os dois bloqueios identificados são a perda do A6 e a cegueira do censo obrigatório. A certificação dos seis continua exigida pelo PRINCÍPIO. `CLAUDE.md:162-174`. [nao verificado]

| Vermelho | Sítio do diff causador | Classificação |
|---|---|---|
| Comercial mensal, limite480 | `app/ponto/juiz_batida.py:1270,864-880` | Montagem |
| Migração com falta da pausa | `app/ponto/services/cartorio.py:1704` | Montagem, com confirmação pendente |
| A6 noturno e controle diurno | `app/ponto/services/esmeril_espelho.py:197,206,210` | Regressão de produção |
| A6 três dias com período repetido | `app/ponto/services/esmeril_espelho.py:197,206,210` | Mesma regressão |
| Par de 361 segundos | `app/ponto/calculador/regras.py:294-297` | Gabarito envelhecido pela aplicação do O73 |
| S3 lista só encolhe | `app/ponto/services/esmeril_espelho.py:210` | Censo desatualizado |

A suíte integral fornecida comprova os seis vermelhos. A comparação independente com a main permanece [nao verificado]. [nao verificado]

## 2. Comercial mensal — montagem insuficiente

`test_comercial_mensal_com_saida_no_marco_mantem_limite_de_480`.

### Caminho da entrada

A fixture fornece:

- Cadastro 19–07, pausa fixa 00–01, previsto660.
- Batidas E19:50/S00/E01/S07.
- Colaborador representado por `SimpleNamespace(empresa=empresa)`, sem `pk`.
- Memos de previsto660 e intervalo descontado60.

`app/ponto/tests/test_ramo2b_motor_reds.py:33-65,82-86`.

O mensal entrega o vínculo ao contexto financeiro do juiz. A decisão conservada agora chama `_base_financeira_main`, que recebe os dois memos positivos, recupera `vinculo.colaborador` e pergunta a `intervalo_declarado_do_dia`. Como falta alimentação de células, a consulta tenta acessar `colab.pk`. A pilha fornecida termina precisamente nesse acesso. `app/ponto/motor_calculo_v2.py:2988-3003`, `app/ponto/juiz_batida.py:857-880,1270`, `app/escala/utils.py:2302,2377`.

### Conta que o RED deve preservar

| Grandeza | Conta | Resultado |
|---|---|---:|
| Trabalho anterior à pausa | 19:50–00:00 | 250 min |
| Trabalho posterior | 01:00–07:00 | 360 min |
| Trabalhado | 250 + 360 | 610 min |
| HE histórica | 610 − 480 | 130 min |
| Banco semanal da fixture | (610 − 130 − 2640) / 60 | −36 h |

O limite480 é uma característica histórica expressamente cobrada pelo teste. O ramo mensal mantém essa referência quando os marcos cruzam a meia-noite. `app/ponto/tests/test_ramo2b_motor_reds.py:88-91`, `app/ponto/motor_calculo_v2.py:3699-3700,3852-3880,3922-3928`.

A alteração de duração sem janela não fundamenta mudança nesse gabarito de pausa fixa. `app/escala/utils.py:2389-2403`, `app/docs/CORTES.md:719`.

**Alcance:** as portas de produção encontradas entregam colaboradores e vínculos ORM, com identificadores. A falta de `pk` desta pilha pertence à montagem sintética. `app/escala/models.py:1007-1013`, `app/ponto/services/fechamento.py:413-418,1065-1067`, `app/ponto/services/espelho.py:1242-1243`.

**Cura:** completar a alimentação cadastral da fixture, seguindo o modelo já utilizado pelo RED RAMO2 c2l, preservando a execução sem banco e as asserções610/130/−36. `app/ponto/tests/test_ramo2b_c2l_red_motor.py:17-46`.

## 3. Migração — o destino continua devendo acusar a pausa

`test_MORDE_destino_com_falta_da_pausa_veta_a_migracao`.

### Regra e conta

A fixture cria turno 19–07 com intervalo por duração de 60 minutos e `intervalo_indenizavel=False`. Inicialmente possui E19/S00/E01/S07. O teste elimina as duas batidas internas e pede rejulgamento forçado do destino. `app/chamados/tests/test_plantio_noturno_mais1.py:48-56`, `app/escala/models.py:107-109,241-259`, `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:52-65,136-150`.

Pela L-031, L-032 e pelo corte INTERVALO-TURNO-CURTO:

- Presença entre as pontas = 720 minutos.
- Desconto cadastrado = 60 minutos.
- Previsto e trabalhado financeiros = 660 minutos.
- Indenização por intervalo = zero.
- Permanecem duas faltas de marcação, `intervalo_saida` e `intervalo_volta`, ambas sem hora nominal.

`app/docs/LEIS.md:79,82`, `app/docs/CORTES.md:719`, `app/ponto/juiz_batida.py:262-273,315-338`.

**A recusa da migração segue devida.** A concordância da resposta19:00 com a luz de entrada exige também que o veredito do destino seja coerente. `app/chamados/juizes.py:1513-1572`, `app/docs/PROMPTS.md:1442,1445`.

### Onde a montagem perde o furo

O ponto causal identificado por leitura é a nova consulta `_competencia_entregue(data)` antes da publicação dos marcos escalares. `app/ponto/services/cartorio.py:1704-1712`.

1. A fixture herda `TestCase` e abre uma `PerguntaDisputa`, adquirindo a trava do colaborador.
2. Essa trava permanece registrada até o commit. [nao verificado]
3. A publicação escalar exige a trava da entrega da empresa.
4. Com a ordem invertida, o cartório desfaz o savepoint e adia o julgamento para depois do atomic.

`app/chamados/tests/test_plantio_noturno_mais1.py:39,62-68`, `app/chamados/models.py:3501`, `app/chamados/services/trava_do_colaborador.py:32-84`, `app/ponto/services/cartorio.py:1409-1414,2463-2477,2518-2519,2549-2554`.

A consequência reconstruída é que a ata completa anterior permanece disponível. O comando lê o destino por `pergunta_viva`, encontra a resposta19:00 concordante e conta zero carimbos derrubáveis. O anexo confirma `migradas=3`, `descarimbaria=0` e `modo=APLICADO`. `app/chamados/juizes.py:1572,1634`, `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:250-275,477-501`.

A ata efetivamente lida e a execução do callback permanecem [nao verificado]. A f19 precisa confirmar essa cadeia antes de considerar o caso fechado.

### Alcance e cura

A ordem Empresa → Colaborador é obrigatória, inclusive nos atos que protegem competências entregues. O adiamento possui selo específico. `app/folha/export.py:583-603`, `app/ponto/tests/test_cartorio_adiamento.py:47-71`.

A montagem deve adquirir a trava da empresa antes de abrir as perguntas. Após excluir S00/E01, deve exigir os dois marcos escalares, o `FURO_PARCIAL` e a vitalidade da pergunta no destino. Em seguida, conservar as cobranças `PAREI`, rollback, foto intacta e ausência de arquivo de reversão. `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:136-150`.

O comando existe como ato de migração de acervo. Ocorrência equivalente em produção e movimento financeiro efetivo [nao verificado]. `app/config/crons.py:895-899`.

## 4. Esmeril — os dois A6 perderam a testemunha financeira

### Primeiro RED

| Controle | Trabalhado | Previsto | HE |
|---|---:|---:|---:|
| Diurno 08–13, cadastro08–12 | 300 | 240 | 60 |
| Noturno E00:30/S05:30, cadastro23–03 | 300 | 240 | 60 |

O teste exige três ocorrências nos dias de turno 03, 05 e 07/08. A testemunha direta do motor recebe HE60 nos três períodos. A falha ocorre somente ao cobrar a assinatura noturna. `app/ponto/tests/test_esmeril_espelho.py:89-90,154-168`.

### Segundo RED

O primeiro dia contém dois períodos. Os demais contêm um cada.

| Dia do turno | Conta histórica testemunhada |
|---|---|
| 03/08 | 420 − 360 = 60 e 180 − 120 = 60 |
| 05/08 | 180 − 120 = 60 |
| 07/08 | 180 − 120 = 60 |

São quatro períodos, porém **três dias distintos**. O detector deve listar exatamente esses três dias. `app/ponto/tests/test_esmeril_espelho.py:184-204`.

### Sítio que perde a ocorrência

O esmeril carrega células apenas de 03 a 07/08 e inclui nas batidas a madrugada de 08/08. A obra entrega esse mapa interior como alimentação completa ao motor da fatia. `app/ponto/services/esmeril_espelho.py:122,188-210`.

A célula de 08/08 existe nas duas fixtures, expressamente para alimentar aquela madrugada. `app/ponto/tests/test_esmeril_espelho.py:104-114`.

O contrato da alimentação determina que chave ausente significa célula inexistente. Assim, a última madrugada pode receber previsto zero, perdendo os 60 minutos de HE que entram na assinatura. `app/escala/models.py:1226-1229,1252-1257`, `app/ponto/motor_calculo_v2.py:1436-1462,2192-2204`.

O A6 agrupa HE em classes de dez minutos, por **dia do turno**, e exige três dias distintos. Perdida a terceira ocorrência, a chave `A6` desaparece. `app/ponto/services/esmeril_espelho.py:215-237`.

A violação do contrato de alimentação é concreta. O valor intermediário efetivamente produzido pela fatia, eventual alteração do pareamento ou exceção absorvida pelo `except` permanecem [nao verificado]. `app/ponto/services/esmeril_espelho.py:211-212`, `app/ponto/motor_calculo_v2.py:666-676`.

### Quem passou a responder [nao verificado]

`apurar_por_fatia` passou a escolher as vigências, chamar o motor de cada fatia e compor os períodos. O esmeril fornece o motor e sua alimentação. `app/ponto/services/esmeril_espelho.py:203-210`, `app/ponto/services/fechamento.py:167-218,413-430`.

A migração para a apuração por vigência corresponde à questão registrada para o esmeril em `app/docs/PROMPTS.md:30`.

### Alcance de produção e bloqueio

As próprias fixtures usam colaboradores, vínculos, células e batidas persistidos, passando pela função real `assinaturas_do_colab`. A classe de entrada é alcançável pela API individual e pelo cron que lavra o retrato da frota. `app/ponto/tests/test_esmeril_espelho.py:91-134`, `app/api/views_mensageria.py:1825`, `app/config/crons.py:694`.

O A6 deixa de detectar uma recorrência de HE. O efeito direto está no retrato e nas listas administrativas. Movimento de rubrica financeira gravada decorrente desse vermelho [nao verificado]. `app/ponto/services/esmeril_espelho.py:386-435`, `app/ponto/services/pautas_do_esmeril.py:57`.

**Bloqueia o pouso** como regressão introduzida pela obra em uma porta de produção. `CLAUDE.md:162-167`. [nao verificado]

## 5. S3 — o censo perdeu uma chamada transitiva

O motor continua sendo chamado por meio de `apurar_por_fatia`. Contudo, a constante `CHAMADAS` reconhece somente quatro nomes e omite essa porta. Por isso o censo encontra `esmeril_espelho.py` na lista de exceções, sem encontrar a chamada correspondente. `app/ponto/services/esmeril_espelho.py:210`, `app/ponto/services/fechamento.py:413`, `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:146,175-182,270-277`.

A linha do censo a atualizar é **`app/ponto/tests/test_s3_leitor_nao_chama_motor.py:113`**. Ela deve registrar a utilização transitiva do motor para A1/A6. O reconhecimento da chamada precisa alcançar `apurar_por_fatia`, na linha146.

O detector A6 mantém sua finalidade escrita. Os dois vermelhos demonstram que a nova alimentação comprometeu sua capacidade de exercê-la. `app/ponto/services/esmeril_espelho.py:20,229-237`.

**Bloqueia a certificação**, pois o censo é obrigatório no rito de mão única. `CLAUDE.md:159-174`.

## 6. Par relâmpago — 361 segundos e antecipada devida

`test_MORDE_par_ACIMA_do_teto_nao_desarma_o_dia`.

A entrada possui dois pares com marcos comuns 10–22 e sem intervalo posicional. `app/ponto/tests/test_par_relampago_nao_se_julga.py:81-88`.

| Par | Saída | Antecipada individual |
|---|---|---:|
| 09:40:17–13:01:28 | 13:01:28 | 538,53 min |
| 22:01:45–22:07:46 | 22:07:46 | 0 min |

O segundo par dura **6 min 1 s = 361 s**. O teto temporal continua permitindo o julgamento, pois 361 supera 360. `app/ponto/motor_calculo_v2.py:1284-1295`.

Pela L-093, o teto aritmético seria:

**720 − (181,61 + 19,71) = 518,68 minutos.**

`app/docs/LEIS.md:113`, `app/ponto/motor_calculo_v2.py:1367-1377`.

Entretanto, o **O73** determina que, sem os quatro marcos posicionais, somente as pontas externas do dia são julgadas. A saída13:01:28 é interna. A última saída22:07:46 ocorre depois do marco22h. A antecipada devida é, portanto, **zero**. `app/docs/RELATO-ARQUIVO.md:7124`, `app/ponto/tests/test_o73_volta_do_intervalo.py:11-17,116-122`.

O ponto exato que elimina os 538,53 minutos é `MotorBase._corrigir_pontas_sem_marcos_intervalo`, agora chamado também pelo calculador. `app/ponto/calculador/regras.py:294-297`, `app/ponto/motor_calculo_v2.py:1170-1183`.

### RED que realmente morde os 360 segundos

Manter a geometria original como controle O73 de antecipada zero. Para testar a fronteira temporal, utilizar como segundo par:

| Entrada | Saída | Duração | Antecipada devida |
|---|---|---:|---:|
| 21:34:00 | 21:40:00 | 360 s | 0 |
| 21:33:59 | 21:40:00 | 361 s | 20 min |

No segundo caso, o teto é aproximadamente `720 − (181,61 + 19,71 + 361/60) = 512,66`. A antecipada externa de20 minutos cabe integralmente nesse teto. `app/ponto/motor_calculo_v2.py:1170-1183,1284-1295,1354-1378`.

A mesma revisão deve recuperar o poder de detecção dos controles de 8 segundos e par invertido, que também podem passar com a antecipada eliminada pelo O73. `app/ponto/tests/test_par_relampago_nao_se_julga.py:49-58,92-98`.

Execução das novas geometrias [nao verificado].

## 7. Censo dos demais consumidores

| Sítio | Outros leitores e escritores pertinentes |
|---|---|
| Referência financeira conservada | Motor escreve a decisão em `app/ponto/motor_calculo_v2.py:2291` e a lê no teto, intra e HE em `:1354,2130,2195,3874`. Oráculo em `app/ponto/calculador/alimentacao.py:620-621`, `app/ponto/calculador/regras.py:868-898`. Releitura em `app/ponto/calculador/periodo.py:637-641,882-885`. |
| Publicação da falta escalar | Juiz em `app/ponto/juiz_batida.py:805-816`. Cartório em `app/ponto/services/cartorio.py:1701-1712,2167,2219,2250-2256,2347`. Emissão em `app/ponto/management/commands/detectar_ausencias.py:562-569,722-724,789,802`. |
| Leitura da falta escalar | `app/chamados/juizes.py:570,1027-1029,2101-2105`, `app/chamados/services/disputa_emissao.py:830-832,980-990`, `app/ponto/services/lastro.py:200-205`, `app/folha/export.py:1335`. |
| Trava da entrega | `app/folha/export.py:583-662`, `app/chamados/services/trava_do_colaborador.py:32-84`, `app/ponto/services/cartorio.py:1055-1087,2463-2477`, `app/ponto/signals.py:97-114,174-176`. |
| Fixture compartilhada da migração | `app/chamados/tests/test_e1_v15c2_descarimbo_efeito.py:24,31`, `app/chamados/tests/test_e1_v13d_exportada_fora.py:37,202`, `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:45,340`, `app/chamados/tests/test_e1_v15g.py:32,99`. |
| Apuração por fatia | Fechamento em `app/ponto/services/fechamento.py:991`, espelho em `app/ponto/services/espelho.py:1224`. |
| Assinaturas do esmeril | Frota e retrato individual em `app/ponto/services/esmeril_espelho.py:253,288,379-435`. Pautas em `app/ponto/services/pautas_do_esmeril.py:57`. Escala certa consulta `so_escala=True` em `app/escala/services/escala_certa.py:42`, ramo que retorna antes da apuração financeira em `app/ponto/services/esmeril_espelho.py:128`. |
| Pontualidade O73 | Escritor compartilhado em `app/ponto/motor_calculo_v2.py:1170,3308`. Oráculo em `app/ponto/calculador/regras.py:297,988-992`. Releitura em `app/ponto/calculador/periodo.py:477,843-848`. Lavratura em `app/ponto/services/fechamento.py:1508-1545`. |

## 8. F19 — lista fechada de seis arquivos

| Arquivo | Mudança autorizável | RED |
|---|---|---|
| `app/ponto/tests/test_ramo2b_motor_reds.py:33-65,82-91` | Completar identidade e alimentação cadastral da fixture comercial. | T610, HE130, banco−36. |
| `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:136-150` | Preparar trava da empresa antes da primeira trava do colaborador. Certificar a ata escalar antes de migrar. | Dois marcos escalares, destino acusatório, `PAREI`, rollback integral. |
| `app/ponto/services/esmeril_espelho.py:122,197-210` | Carregar células pelo carregador existente com `janela_com_pad`, alimentar motor e fatias com vínculos e células completos. Preservar o recorte interior das assinaturas. | Última madrugada mantém sua testemunha financeira. |
| `app/ponto/tests/test_esmeril_espelho.py:119-204` | Capturar o resultado da porta real por fatia e cobrar seus períodos e HE antes de verificar a assinatura. | HE60 nos três dias, duplicata conta uma vez, controle de dois dias sem A6. |
| `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:113,146,246-274` | Atualizar a descrição do esmeril e reconhecer `apurar_por_fatia`, inclusive por apelido. | Censo reconhece a chamada transitiva e conserva sua exceção justificada. |
| `app/ponto/tests/test_par_relampago_nao_se_julga.py:49-98` | Preservar controle O73 e introduzir geometrias que exercitem efetivamente o teto temporal. | 360s → antecipada0. 361s → antecipada20. |

O carregador e a extensão de janela já existem em `app/escala/alimentacao.py:54-78,165-188` e `app/ponto/turnos.py:1848-1861`.

### Mutantes independentes

| Sítio | Mutante que deve morrer |
|---|---|
| Fixture comercial | Restaurar colaborador sem identidade em `app/ponto/tests/test_ramo2b_motor_reds.py:48`. |
| Fixture da migração | Retirar a aquisição antecipada da trava da empresa. A precondição de ata escalar precisa falhar. `app/ponto/services/cartorio.py:1704`. |
| Alimentação do motor do esmeril | Restaurar o mapa truncado ao fim da janela. `app/ponto/services/esmeril_espelho.py:206`. |
| Recorte das assinaturas | Incluir células do pad na contagem interior. `app/ponto/services/esmeril_espelho.py:122`. |
| Censo | Omitir `apurar_por_fatia` de `CHAMADAS`. `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:146`. |
| Limiar relâmpago | Ampliar o teto de 360 para 361 segundos. `app/ponto/motor_calculo_v2.py:1291`. |
| Guarda temporal | Eliminar o veto do par ínfimo. `app/ponto/motor_calculo_v2.py:1294`. |
| O73 | Retirar sua chamada compartilhada do calculador. `app/ponto/calculador/regras.py:297`. |

**Pronto da f19:** seis REDs certificados, mutantes mortos individualmente, censo verde, suíte integral verde e conferência da sombra exigida pelo rito de mão única. `CLAUDE.md:162-174`. [nao verificado]

O plantão permanece na decisão D6 do brief fornecido, fora desta lista de seis arquivos. Sua resolução [nao verificado].

Nenhum arquivo foi criado, editado ou apagado. A análise foi exclusivamente por leitura. Execução das curas, mutantes e certificação do pouso [nao verificado]. [nao verificado]

## 19/12 13:13 · sessao de0fa6e1d126 · - · - · origem=Ronald (tmux)

**Migração — defeito de montagem do teste, com confirmação em execução pendente.** [nao verificado]

- A fixture cadastra turno 19–07 com intervalo por duração de 60 minutos, sem horário nominal. A exclusão de S00/E01 deixa presença de 720 minutos, portanto desconto devido de 60, jornada líquida de 660 e duas perguntas escalares sem hora nominal. A regra L-032 e o corte INTERVALO-TURNO-CURTO preservam essa cobrança. `app/chamados/tests/test_plantio_noturno_mais1.py:48-56`, `app/escala/models.py:109,913-930`, `app/docs/LEIS.md:82`, `app/docs/CORTES.json:2675`, `app/ponto/juiz_batida.py:262-293,805-816`.
- O novo sítio `app/ponto/services/cartorio.py:1704` exige a trava da entrega antes de publicar a ausência escalar. A fixture já travou o colaborador em `PerguntaDisputa.abrir`, dentro de `TestCase`, sem adquirir previamente a empresa. O registro permanece até o commit. A ordem invertida provoca adiamento da lavra e o callback somente julga fora do atomic. `app/chamados/tests/test_plantio_noturno_mais1.py:39,62-68`, `app/chamados/models.py:3501`, `app/chamados/services/trava_do_colaborador.py:32-84`, `app/ponto/services/cartorio.py:1055-1068,1409-1414,2463-2477,2518-2519,2549-2554`.
- Assim, a hipótese causal é que o destino conserva a ata completa anterior, a resposta 19:00 concorda com a luz e C6 retorna morto. A contagem de carimbos fica zero e o comando aplica. O anexo prova o resultado do comando, mas a ata e o callback efetivos permanecem [nao verificado]. `app/chamados/juizes.py:1513-1579,1620-1630`, `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:477-501,250-275`.
- O veto continua devido quando o destino acusa a pausa. A lei PERGUNTA-RESPONDIDA-E-MARCO-ACESO exige concordância da resposta com a luz e coerência do dia. `app/docs/PROMPTS.md:1442,1445`.
- **F19:** editar `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:137-150`. Adquirir a trava da empresa pela porta existente antes de `super().setUp()`, exigir ata escalar e `FURO_PARCIAL` antes de migrar, preservar as assertivas de rollback. Mutante independente retira a aquisição antecipada da trava e deve falhar na precondição do RED. A ordem Empresa → Colaborador está escrita em `app/folha/export.py:583-603`. O selo de adiamento já existe em `app/ponto/tests/test_cartorio_adiamento.py:47-71`.

O comando de produção e o juiz da vitalidade dispensam alterações para essa hipótese causal. O verde independente da main, a reprodução após a correção da montagem e a incidência em produção permanecem [nao verificado]. [nao verificado]

## 19/12 13:11 · sessao 7ed23bb6adeb · - · - · origem=Ronald (tmux)

**Dois vermelhos A6, uma regressão de produção.** O terceiro vermelho é uma lacuna no censo de chamadas do motor. `app/ponto/services/esmeril_espelho.py:197-212`, `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:146,274`.

### A6

- O primeiro controle diurno tem T300 − P240 = HE60 em cada um dos três dias. O controle noturno tem a mesma conta para E00:30/S05:30, pertencentes aos turnos de 03, 05 e 07/08. `app/ponto/tests/test_esmeril_espelho.py:89-90,154-168`.
- O segundo teste tem quatro períodos, com HE60 em cada um, distribuídos em três dias. No primeiro dia, 420−360=60 e 180−120=60. Nos seguintes, 180−120=60. O duplicado não aumenta a quantidade de dias. `app/ponto/tests/test_esmeril_espelho.py:184-204`.
- A célula de 08/08 está gravada pela fixture, mas fica fora do mapa de 03–07/08 entregue ao motor. As batidas de 08/08 entram. `app/ponto/tests/test_esmeril_espelho.py:104-114`, `app/ponto/services/esmeril_espelho.py:122,188-206`.
- O contrato exige células completas. Chave ausente significa célula inexistente. Sem a célula de 08/08, a consulta do previsto pode responder zero, produzindo HE0 pelo limite financeiro igual à duração do trabalho. `app/escala/models.py:1226-1229,1252-1257`, `app/ponto/motor_calculo_v2.py:1436,1460-1462,2192-2204`.
- A mesma carga incompleta afeta o pareamento e a leitura das atas. O resultado efetivo intermediário da fatia, inclusive eventual exceção absorvida em `:211`, permanece [nao verificado]. `app/ponto/motor_calculo_v2.py:666-676,979-994`, `app/ponto/services/fechamento.py:399-418`.

O A6 continua agrupando HE em classes de dez minutos e exige três dias distintos. A assinatura desaparece quando a carga perde a terceira ocorrência. O teste continua válido. `app/ponto/services/esmeril_espelho.py:20,215-237`.

### Produção e censo

A apuração passou à porta `apurar_por_fatia`, que chama o motor real e compõe seus períodos. `app/ponto/services/esmeril_espelho.py:210`, `app/ponto/services/fechamento.py:413-430`.

A migração da escolha da régua por janela para fatias tem autorização escrita em `app/docs/PROMPTS.md:30`. A definição de A6 permanece publicada em `app/ponto/services/esmeril_espelho.py:20`.

O censo busca somente quatro nomes de chamadas. A nova porta fica invisível ao detector AST. A linha `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:113` precisa documentar a chamada transitiva, ampliando o reconhecimento em `:146`. Excluir a entrada esconderia a utilização do motor, cujo caminho continua ativo. `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:175-182,270-277`.

A regressão chega à produção pelo cron e pela API individual, persistindo o falso negativo no retrato da frota. Bloqueia pelo PRINCÍPIO. A rubrica financeira gravada pertence a outra porta. `app/config/crons.py:694`, `app/api/views_mensageria.py:1825`, `app/ponto/services/esmeril_espelho.py:386-413,434-435`, `CLAUDE.md:162-167`.

### F19, arquivos fechados deste grupo

| Arquivo | Cura e prova |
|---|---|
| `app/ponto/services/esmeril_espelho.py:122,197-210` | Carregar pelo `celulas_do_periodo`, com `janela_com_pad`, a geometria completa. Derivar as células interiores para contar assinaturas. Alimentar a fatia e o motor com o mapa completo e as vigências correspondentes. `app/escala/alimentacao.py:54-78,165-188`, `app/ponto/turnos.py:1848-1861`. |
| `app/ponto/tests/test_esmeril_espelho.py:119-168,184-204` | RED com testemunha do resultado real da fatia capturada antes de testar A6. Manter diurno, três dias noturnos e controle de dois dias. Mutante que restaura o mapa truncado e mutante que inclui células do pad na contagem do relatório. |
| `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:113,146,246-274` | Atualizar a prova da chamada transitiva e reconhecer `apurar_por_fatia` inclusive por apelido. Mutante que retira esse nome das chamadas reconhecidas. |

Os REDs e mutantes propostos ainda precisam de execução [nao verificado].

## 19/12 13:09 · sessao 425a7eb5881e · - · - · origem=Ronald (tmux)

**Relâmpago: gabarito envelhecido pela aplicação do O73 ao calculador.** `app/ponto/calculador/regras.py:294–297`.

O teste apresenta dois pares com os mesmos marcos 10h–22h, sem janela posicional de intervalo. `app/ponto/tests/test_par_relampago_nao_se_julga.py:30–39,81–88`.

- Primeiro par: 09:40:17–13:01:28. Antecipada inicial = 538,53 minutos.
- Segundo par: 22:01:45–22:07:46. Duração361 segundos, antecipada0.
- Teto L-093 = 720 − (181,61 + 19,71) = 518,68 minutos.
- O73 elimina a antecipada da saída interna. A última saída ocorreu depois do marco. Antecipada devida = **0**. `app/ponto/motor_calculo_v2.py:1170–1183,1284–1295,1354–1378,2490–2494`.

A regra O73 antecede a obra e está escrita em `app/docs/RELATO-ARQUIVO.md:7124` e `app/ponto/tests/test_o73_volta_do_intervalo.py:11–17,116–122`. A nova chamada compartilhada elimina a divergência entre motor e calculador. A guarda de 360 segundos continua intacta.

**Cura f19:** somente `app/ponto/tests/test_par_relampago_nao_se_julga.py:81–98`.

Preservar a geometria antiga como controle O73, com antecipada0. Acrescentar controle com o segundo par 21:33:59–21:40:00, duração361 segundos, trabalhado361/60. A antecipada externa devida é 20 minutos, inferior ao teto512,66. O gêmeo de 360 segundos e o invertido devem zerar pelo teto temporal.

Mutantes independentes:

- Ampliar o limiar em um segundo: o controle361 deve falhar. `app/ponto/motor_calculo_v2.py:1291`.
- Eliminar a guarda do par ínfimo: o gêmeo360 deve falhar. `app/ponto/motor_calculo_v2.py:1294`.
- Retirar a chamada O73 do calculador: a geometria original volta a cobrar 518,68 minutos e deve falhar. `app/ponto/calculador/regras.py:297`.

Leitores de produção: projeção `app/ponto/calculador/alimentacao.py:367`, oráculo `app/ponto/calculador/regras.py:988–992`, releitura `app/ponto/calculador/periodo.py:843–848,477`, lavratura do oráculo `app/ponto/services/fechamento.py:1508–1545`, DIFF `app/ponto/management/commands/diff_calculador.py:466`. O motor já consumia O73, hoje pelo escritor compartilhado em `app/ponto/motor_calculo_v2.py:3308`.

Este vermelho exige correção do certificado, conforme `CLAUDE.md:162–174`. Execução dos novos controles, morte dos mutantes e incidência efetiva em produção [nao verificado].

## 19/12 13:09 · sessao 3be6dfabf7af · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: bloqueia 3 | proximo: revisar D2, D4/D6 e o RED (d) | onde: app/escala/alimentacao.py:157, app/ponto/tests/test_propositor_dia_do_juiz.py:89 e :159

## 1. Bloqueios

**D2 — A carga existente pode fazer quatro consultas mesmo com cadastro válido.**

Contra-exemplo adicional:

- O colaborador tem batidas em D, sendo D seu último dia com marcação.
- Existe célula em D+1, gerada por um vínculo cuja vigência começa em D+1.
- A carga de células alcança D+1, mas a consulta principal de vínculos termina em D.
- A geradora de D+1 entra em `mais`, provocando uma segunda consulta de vínculos.

Isso decorre de `app/ponto/turnos.py:3189-3217` e `app/escala/alimentacao.py:150-161`.

Garantir o teto absoluto de três consultas pela carga existente exigiria rever `app/escala/alimentacao.py:150-161`, arquivo ausente de ARQUIVOS. Incide a parada de D8. Execução ORM do contra-exemplo [nao verificado].

**D4/D6 — Asserções existentes incompatíveis com a interface solicitada.**

A prop1 contém estas duas asserções:

```python
juiz.assert_called_once_with(self.colab, VESPERA, AMANHA)
universo.assert_any_call(self.colab)
```

A primeira reprova a passagem do novo parâmetro opcional exigido por D4. A segunda prende a chamada cuja consulta redundante se pretende eliminar, enquanto a carga histórica chama `batidas_apuraveis(None)`.

Referências: `app/ponto/tests/test_propositor_dia_do_juiz.py:87-89`, `:114-116` e `app/ponto/turnos.py:3158`.

**RED (d) — Noturno previsto cruzando meia-noite.**

O coletor atual conserva os marcos previstos em HH:MM. O juiz posicional rejeita marcos cujos minutos deixam de ser estritamente crescentes. O teste existente afirma `False` para o plantão 18:00–02:00 completo. Exigir `True` para esse caso conflita com D5 e D6. [nao verificado]

Referências: `app/ponto/propositor.py:288-293`, `:353-359` e `app/ponto/tests/test_propositor_dia_do_juiz.py:155-159`.

## 2. Prova da janela e equivalência

Para uma batida atribuída pelo juiz a D:

- Sem turno reclamante, D é seu dia civil (`app/ponto/turnos.py:3105-3114`).
- Com turno reclamante, D é o dia civil da entrada ou saída de referência, ou sua véspera (`app/ponto/turnos.py:292-325`).
- A carga começa antes da primeira marca civil e termina na última, com margem adicional para as células (`app/ponto/turnos.py:3189-3202`).

Portanto, D pertence à janela carregada de células e candidatos quando existe batida atribuída a D.

| Entrada | Comparação por leitura |
|---|---|
| Célula com geradora própria | Ambas escolhem pela PK da geradora. |
| Geradora fora da vigência | Ambas devolvem `None`. |
| Célula sem geradora | Ambas consultam a precedência por vigência. |
| Dia sem célula | Mesma precedência por vigência. |
| Geradora de outro colaborador | `escala_vigente` entrega a geradora diretamente. A carga agrupa pelo proprietário e a juíza devolve `None`. |

Fundamento da tabela: `app/escala/servico_jornada.py:46-66` e `app/escala/alimentacao.py:150-161,281-298`. O caso de geradora alheia é o conhecido, registrado com zero ocorrências em produção no comentário de `app/escala/alimentacao.py:130-136`. Medição atual [nao verificado].

**Outra divergência de alimentação, fora dos dias com batida atribuída:** se a última batida ocorreu em D−1, D está sem célula e um vínculo começa em D, `escala_vigente` encontra esse vínculo. A carga histórica termina os candidatos em D−1 e `vinculo_do_dia` sobre essa carga devolve `None`. O coletor permanece `False` pela ausência de marcas em D.

Referências: `app/ponto/turnos.py:3190-3217`, `app/escala/servico_jornada.py:64-66`, `app/escala/alimentacao.py:150-153,297-298` e `app/ponto/propositor.py:375-378`. Execução [nao verificado].

## 3. Conta das consultas

Consultas redundantes identificadas para retirada:

| Consulta | Origem |
|---|---|
| Célula independente | `app/ponto/propositor.py:350` → `app/escala/servico_jornada.py:46-48` |
| Vínculos independentes, quando necessários | `app/escala/servico_jornada.py:64-66` → `app/escala/alimentacao.py:150-156` |
| Segunda leitura das batidas | `app/ponto/propositor.py:368` |

Carga a aproveitar:

- Batidas apuráveis — `app/ponto/turnos.py:3158-3163`.
- Células — `app/ponto/turnos.py:3202`.
- Vínculos — `app/ponto/turnos.py:3215-3217`.

A sonda fornecida x_3 mede seis consultas nas chamadas investigadas. A economia pretendida de três consultas por chamada retiraria as quinze excedentes do cenário com cinco chamadas. Os tetos permanecem 148 e 224 (`app/ponto/tests/test_selo_chokepoint_escrita.py:277,291`). Economia após a cura [nao verificado].

## 4. RED previstos

| Caso | Resultado esperado na base por leitura |
|---|---|
| (a) Com geradora | Vermelho pelo teto. |
| (b) Sem geradora | Vermelho pelo teto. |
| (b) Sem célula | Vermelho pelo teto. |
| (c) Geradora mais antiga | A escolha do vínculo já está implementada na base. |
| (d) Noturno previsto 18:00–02:00 | Vermelho se exigido `True`. |

Referências: `app/ponto/propositor.py:350-378`, `app/escala/servico_jornada.py:46-66` e `app/ponto/propositor.py:288-293`. Todos os novos RED [nao verificado].

## 5. Quem mais lê

- Reconciliador, pelo veto posicional — `app/chamados/reconciliador.py:113-116`.
- Emissor de disputa — `app/chamados/services/disputa_emissao.py:138-145`.
- Alertas de turno — `app/ponto/management/commands/processar_alertas_turno.py:203-209`.

## 6. Entrega

Parei a construção pelas incompatibilidades identificadas. Diff vazio. Nenhum arquivo editado.

Mutantes M1, M2, M3 e M4 pendentes, respectivamente nos sítios da releitura das batidas, consulta independente da escala, omissão da célula e entrega da célula vizinha. Sem uma cura construída, os respectivos blocos de diff e sua morte são [nao verificado].

Django, suite, ORM, banco e mutantes não foram executados. [nao verificado]

LEI-AKITA: origem=app/ponto/propositor.py::dia_posicional_completo e app/ponto/turnos.py::dia_das_batidas, testemunha=app/ponto/turnos.py::dia_das_batidas, RED=app/ponto/tests/test_selo_chokepoint_escrita.py e test_propositor_dia_do_juiz.py, quem-mais-le=censo acima, juizes novos=0, padrao=juiz unico.

## 19/12 13:07 · sessao 62ee22293397 · APP-MENSAGENS-MSG-0 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: acertar o contrato do retorno de encerramento e certificar a suite integral | onde: app/ponto/services/justificativa.py:752

## 1. Bloqueio da c19

**B1 de x_5 está curado por leitura.** A guarda exige simultaneamente origem diferente da eleita, origem viva e módulo pertencente a `COBRANCAS_DO_TURNO`. O envelope deixou de provocar `origem_divergente`. A origem histórica é conservada e a cobrança recebe o ponteiro para a mesma J. `app/ponto/services/justificativa.py:139-144,163-183`.

O catálogo contém somente `turno_aberto` e `batida_ausente` naquele conjunto. `app/chamados/catalogo/modulos.py:83`.

### Matriz de envio

Cada célula contém, nesta ordem, **app / web por dia / web por entrada**.

A matriz considera J pendente, entrada válida, vínculo ativo e ponteiro disponível. As demais guardas continuam aplicáveis. `app/ponto/services/justificativa.py:72-104,131-183`.

- **A** = aceita.
- **R** = recusa.
- **E** = aceita mediante abertura ou reuso de envelope.
- **S** = aceita sem criar envelope.
- **D** = aceita se a cobrança tem célula vinculada.
- **M** = aceita se exatamente uma cobrança tem célula e a origem é nula ou coincide com ela.

Fontes das três colunas:

- Main, conforme os trechos anteriores à alteração fornecidos em x_2 e x_7. `app/ponto/services/justificativa.py:16-34`, `app/api/views.py:1947-1997`, `app/ponto/views.py:1657-1730`.
- c19, conforme a guarda anterior fornecida em x_1. `app/ponto/services/justificativa.py:137-141`.
- c22, conferida na cópia. `app/ponto/services/justificativa.py:16-44,89-183`.

| Origem da J | Cobrança eleita | Main | c19 | c22 |
|---|---|---|---|---|
| Nula | Outra única | A/D/A | A/A/A | A/A/A |
| Nula | Nenhuma | E/R/S | E/E/E | E/E/E |
| Nula | Várias | R/M/A | A/A/A | A/A/A |
| Envelope vivo | Outra única | A/R/A | R/R/R | A/A/A |
| Envelope vivo | Nenhuma | E/R/S | E/E/E¹ | E/E/E |
| Envelope vivo | Várias | R/R/A | R/R/R | A/A/A |
| Envelope encerrado | Outra única | A/R/A | A/A/A | A/A/A |
| Envelope encerrado | Nenhuma | E/R/S | E/E/E | E/E/E |
| Envelope encerrado | Várias | R/R/A | A/A/A | A/A/A |
| `turno_aberto` vivo | Mesma única | A/D/A | A/A/A | A/A/A |
| `turno_aberto` vivo | Outra única | A/R/A | R/R/R | R/R/R |
| `turno_aberto` vivo | Nenhuma² | E/R/S | R/R/R | R/R/R |
| `turno_aberto` vivo | Várias, origem eleita | R/M/A | A/A/A | A/A/A |
| `turno_aberto` vivo | Várias, outra eleita | R/M/A | R/R/R | R/R/R |
| `batida_ausente` vivo | Mesma única | A/D/A | A/A/A | A/A/A |
| `batida_ausente` vivo | Outra única | A/R/A | R/R/R | R/R/R |
| `batida_ausente` vivo | Nenhuma² | E/R/S | R/R/R | R/R/R |
| `batida_ausente` vivo | Várias, origem eleita | R/M/A | A/A/A | A/A/A |
| `batida_ausente` vivo | Várias, outra eleita | R/M/A | R/R/R | R/R/R |
| Cobrança encerrada | Outra única | A/R/A | A/A/A | A/A/A |
| Cobrança encerrada | Nenhuma | E/R/S | E/E/E | E/E/E |
| Cobrança encerrada | Várias | R/R/A | A/A/A | A/A/A |
| Outro módulo vivo | Outra única | A/R/A | R/R/R | A/A/A |
| Outro módulo vivo | Nenhuma | E/R/S | R/R/R | E/E/E |
| Outro módulo vivo | Várias | R/R/A | R/R/R | A/A/A |
| Outro módulo encerrado | Outra única | A/R/A | A/A/A | A/A/A |
| Outro módulo encerrado | Nenhuma | E/R/S | E/E/E | E/E/E |
| Outro módulo encerrado | Várias | R/R/A | A/A/A | A/A/A |

¹ Na c19, o envelope encontrado precisa coincidir com a origem viva da J. Guarda anterior de `app/ponto/services/justificativa.py:137-141`, fornecida em x_1.

² Exige que a origem viva esteja fora do universo do dia consultado. A existência desse vínculo histórico em produção está [nao verificado]. `app/ponto/services/justificativa.py:22-32`.

A combinação «mesma cobrança» é impossível para origem nula, envelope, origem encerrada ou outro módulo. Para várias cobranças sem dia forte suficiente para a eleição, c19 e c22 recusam nas três portas. A main web por entrada escolhia por PK crescente. `app/ponto/services/justificativa.py:29-40`, `app/chamados/juizes.py:2467-2483`, main fornecida em x_2.

### Ainda existe envio aceito pela main e recusado pela c22?

**Sim, dentro da diferença expressamente contratada para duas cobranças reais.**

Contraexemplo:

1. O C2 emite `batida_ausente`.
2. O colaborador responde e estabelece essa cobrança como origem da J.
3. O alertador abre posteriormente `turno_aberto`.
4. O C8 elege a cobrança mais nova. A main web por entrada aceita o reenvio. A c22 recusa porque a origem anterior continua sendo uma cobrança viva.

Os dois produtores existem no caminho operacional. O teste do C2 seguido pelo alertador contempla precisamente a coexistência dos dois módulos. `app/chamados/reconciliador.py:1209-1221`, `app/ponto/management/commands/processar_alertas_turno.py:324-354`, `app/chamados/tests/test_emissao_reemite_c2.py:485-489`.

Essa recusa corresponde ao controle exigido por D1 e D5 de x_3, preservado pelo R8/E4. A frequência desse encadeamento em produção está [nao verificado]. `app/ponto/services/justificativa.py:139-144`, `app/ponto/tests/test_envio_justificativa_unico.py:334-348`.

Nenhuma recusa adicional fora da regra contratada ficou demonstrada nos caminhos examinados. A identidade integral das árvores Git permanece [nao verificado].

## 2. Encerramento da origem

A extensão consulta cobranças vivas do colaborador da J, pelo dia canônico, e exige `justificativa_relacionada_id == j.pk`. Cada encerramento passa pela unidade `retratar`. `app/ponto/services/justificativa.py:16-26,215-229`.

| Situação | Resultado da c22 |
|---|---|
| Outro colaborador | Excluído pelo filtro de colaborador. |
| Outro dia | Excluído pela comparação com `j.data_turno`. |
| Duas cobranças do mesmo dia apontando para J | Ambas submetidas à retratação. |
| Envelope já encerrado | As cobranças ainda são examinadas. |
| Cobrança já encerrada | Excluída pelo universo `VIVOS`. |
| Cobrança com outra J | Excluída pela comparação do ponteiro. |

Fonte de todos os casos da tabela: `app/ponto/services/justificativa.py:22-26,222-229`.

**A c22 pode encerrar uma cobrança que a main app deixaria viva.** Exemplo concreto: envelope como origem da J, `turno_aberto` sem célula apontando para ela e aprovação sem geração de saída. A main encerrava diretamente o envelope. A c22 também tenta encerrar a cobrança, cuja premissa regularizada é reconhecida pela J aprovada. É a extensão prevista em D3 de x_3. `app/ponto/services/justificativa.py:222-229`, `app/ponto/services/cartorio.py:2427-2429`, `app/chamados/models.py:1367-1368`.

A retenção continua efetiva para irmã respondida sem consumo, justificativa alheia pendente e pergunta viva sem destino admissível. O ponteiro é relido sob trava antes da retratação. `app/chamados/reconciliador.py:442-468,591-606`, `app/chamados/models.py:462-483`.

Nenhuma cobrança anteriormente encerrada pela chamada direta da main ficou demonstradamente excluída pela extensão. A tentativa de retratar a própria origem viva continua presente. `app/ponto/services/justificativa.py:222`.

### F1 — FILA — retorno booleano e contagem da materialização

O significado do retorno mudou. Antes respondia se a origem havia sido encerrada. Agora responde se houve pelo menos um encerramento entre a origem e as cobranças relacionadas. `app/ponto/services/justificativa.py:189-192,222-229`.

Contraexemplo de contagem: envelope vivo e cobrança viva com célula do dia D, contexto declarando D+1 e ponteiro para J de D. Se ambos chegarem vivos ao fechamento final, a cascata pelo contexto cru pode deixar a cobrança para o novo laço. Os dois encerramentos resultam em um único `True`, e o chamador soma apenas um ao contador auditado e exibido. `app/ponto/services/justificativa.py:237-244,225-229,737-762`.

A docstring também afirma que origem encerrada resulta em `False` sem escrita. Com envelope encerrado e cobrança elegível viva, essa afirmação tornou-se falsa. `app/ponto/services/justificativa.py:204-206,222-229`.

A ocorrência completa do contraexemplo na materialização de produção está [nao verificado]. Falta medir vínculos com divergência entre contexto e célula e comparar a contagem auditada com os encerramentos efetivamente gravados. Classifico em fila pelo defeito demonstrado na representação do resultado, com alcance operacional ainda incerto.

## 3. Ordem das travas

**A trava cobre as cobranças do laço.**

`abertas_do_colaborador=True` trava o colaborador, todas as disputas abertas e todos os chamados vivos daquele colaborador. A chamada inclui explicitamente a origem histórica. Portanto, as cobranças elegíveis para o novo laço já pertencem ao universo travado. `app/ponto/services/justificativa.py:215`, `app/chamados/models.py:3301-3333`.

A aprovação individual, a aprovação em lote e a materialização adquirem a trava de origem antes da trava da J. `app/ponto/services/justificativa.py:278-329,685-688`, `app/ponto/views.py:1781-1783`.

A unidade de retratação reentra pela mesma ordem global. `app/chamados/reconciliador.py:571-580`.

Nenhum ciclo novo foi demonstrado entre colaboradores corretamente vinculados. A integridade histórica de vínculos entre colaboradores diferentes e uma prova concorrente específica do novo laço permanecem [nao verificado].

## 4. Rejeição, expiração e aprovação em lote

| Ato | Verificação |
|---|---|
| Rejeição individual | Grava J rejeitada e cria atendimento informativo. Não chama o novo encerramento. `app/ponto/services/justificativa.py:504-520,612-649`. |
| Rejeição em lote | Usa o mesmo escritor da rejeição. `app/ponto/views.py:1865-1894`. |
| Rejeição automática | Alcança J por origem ou ponteiro, preservando a retenção. `app/ponto/services/justificativa.py:450-480,569-586`. |
| SLA vencido | O comando alerta o DP. O catálogo de J contém pendente, aprovada e rejeitada. `app/ponto/management/commands/alertar_justificativas_sla.py:19-41`, `app/ponto/models.py:135-139`. |
| Aprovação em lote | Invoca o encerramento ampliado dentro do atomic de cada J. `app/ponto/views.py:1781-1826`. |

Para rejeição, com premissa de cobrança ainda viva, a cobrança e o envelope conservam o comportamento da main app. A main web por entrada podia ter J sem envelope, conforme x_7. O R14 exige os dois chamados vivos após a rejeição e confirma a comunicação ao colaborador. `app/ponto/tests/test_envio_justificativa_unico.py:614-620`.

Na aprovação em lote, aplica-se a mesma diferença de alcance autorizada para a aprovação individual. Um teste específico do novo caso pelo lote e seus estados finais está [nao verificado]. [nao verificado]

## 5. Sonda x_11 e R14

### Nascimento da disputa

O chamado adicional corresponde a um produtor efetivo do sistema:

- O save da J aciona o julgamento do dia. `app/ponto/signals.py:197-204`.
- O julgamento chama a fábrica de perguntas para a célula julgada. `app/ponto/services/cartorio.py:1155-1174`.
- A fábrica consulta os marcos faltantes e vencidos. A saída final faltante corresponde a `orfao_14h`. `app/chamados/services/fabrica_da_celula.py:52-74`, `app/chamados/services/declaracao_texto.py:43-48`.
- A fábrica chama a abertura de disputa, cujo escritor cria o chamado `disputa_supervisao` e a respectiva `DisputaSupervisao`. `app/chamados/services/fabrica_da_celula.py:160-176`, `app/chamados/services/disputa_emissao.py:622-648`.

A sequência fornecida em x_11 é coerente com esse caminho. Sua incidência efetiva no banco de produção está [nao verificado].

### Montagem e contagem da c22

O novo cenário web por entrada utiliza escala noturna, entrada às 19h e saída esperada às 07h. Confere a célula gerada e, no controle de recusa, julga o dia antes de verificar as duas cobranças vivas e a eleição. `app/ponto/tests/test_envio_justificativa_unico.py:488-535`.

A situação de saída faltante é compatível com os produtores operacionais de `turno_aberto` e `batida_ausente`. Contudo, a fixture planta os chamados por `bulk_create`, inclusive usando categoria `Ausencia` para os dois módulos. O alerta verdadeiro usa categoria `turno_aberto` e subcategoria `saida_pendente`. A reprodução integral da cronologia dos dois emissores está [nao verificado]. `app/ponto/tests/test_envio_justificativa_unico.py:50-61`, `app/ponto/management/commands/processar_alertas_turno.py:335-350`.

**A nova contagem não mascara uma cobrança duplicada.** Exige exatamente uma disputa adicional, contexto de `orfao_14h`, ausência de ponteiro para J e a coleção completa de PKs. Um quarto chamado provoca falha. A terceira submissão precisa conservar o PK da disputa. `app/ponto/tests/test_envio_justificativa_unico.py:547-564`.

A contagem comprova a identidade do chamado adicional. Seu estado vivo e o vínculo da respectiva pergunta não são asserções desse trecho. A confirmação desses dois fatos no R14 está [nao verificado].

### Os testes mordem? [nao verificado]

| Teste | Prova exigida | [nao verificado]
|---|---|
| R14 envio e reenvio | Sucesso nas três portas, mesma J, texto novo, dois ponteiros, chamados vivos e cardinalidade integral. |
| R14 controle | Recusa específica e igualdade do estado gravado antes e depois. |
| R14 decisão do DP | POST real de aprovação ou rejeição, releitura da J, identidade dos vínculos e estado final de ambos os chamados. |
| R14 aprovação isolada | Monta o vínculo pela porta existente e exige o fechamento de ambos, sem depender da célula. |

Fontes: `app/ponto/tests/test_envio_justificativa_unico.py:69-109,529-564,588-620`.

O cenário isolado permite que o defeito do encerramento seja detectado independentemente da recusa de envio da c19. `app/ponto/tests/test_envio_justificativa_unico.py:588-613`.

O placar fornecido registra controle com 41 testes verdes, RED com 12 falhas nos dois R14 e falhas de N1 a N6 nos testes pertinentes. Os tracebacks individuais, a vinculação exata dos mutantes aos placares e a execução independente permanecem [nao verificado]. [nao verificado]

**Asserções anteriores:** R8/E4 conserva as três portas, a mensagem de recusa e o estado intacto. Os R13 conservam os quatro estados terminais, a origem histórica, o ponteiro novo e a identidade dos chamados. `app/ponto/tests/test_envio_justificativa_unico.py:334-348,369-475`.

A alteração anterior de recusa para sucesso no subteste de origem encerrada corresponde ao contrato c15. Continua exigindo conservação integral da origem e ligação da cobrança. `app/ponto/tests/test_justificativa_sem_pk_c15.py:107-122`.

A igualdade integral dos corpos antigos com a árvore c19 está [nao verificado] sem acesso independente a essa árvore.

## 6. Classes

| Classe | Resultado |
|---|---|
| Segundo juiz de vivo/encerrado | Usa `VIVOS` do catálogo. `app/chamados/catalogo/motor.py:24-32`, `app/ponto/services/justificativa.py:141,222`. |
| Segundo escritor | App e web delegam ao serviço comum. O vínculo passa por `apontar_justificativa` e o encerramento por `retratar`. `app/api/views.py:1938`, `app/ponto/views.py:1639`, `app/ponto/services/justificativa.py:179,222-227`. |
| Derivação paralela | Dia pelo juiz existente e eleição pelo C8. O C2 também consulta `dia_do_fato` e `motivos_atendidos`. `app/ponto/services/justificativa.py:16-40`, `app/chamados/reconciliador.py:1156-1172`. |
| Órfão | A retratação conserva as guardas de perguntas vivas e de J alheia. `app/chamados/models.py:462-483`, `app/chamados/reconciliador.py:442-468`. |
| Comentário falso | Identificado na fila F1 deste laudo. `app/ponto/services/justificativa.py:204-206`. |
| Competência exportada | O novo fechamento utiliza a unidade cercada existente. Escritas vetadas de perguntas desfazem o ato de retratação. `app/chamados/reconciliador.py:572-577,599-606`, `app/chamados/services/fio.py:1739-1765`. |

Nenhum novo escritor direto de dinheiro foi identificado na extensão. A comparação do estado de competências exportadas antes e depois da execução está [nao verificado]. Os tetos declarados de 224 e 32 estão presentes. Sua aferição permanece [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:291,296`.

Nenhuma das filas anteriores de x_5 e x_9 mudou para bloqueio. O caso do envelope vivo anteriormente promovido a B1 foi curado. `app/ponto/services/justificativa.py:139-144`.

## 7. CASO-DE-ORIGEM

**O portão conserva provas pelo estado gravado nas cinco entradas.**

| Porta | Selo existente |
|---|---|
| App | `app/ponto/tests/test_envio_justificativa_unico.py:694-712` |
| Web por dia | `app/ponto/tests/test_envio_justificativa_unico.py:359-361,694-712` |
| Web por entrada | `app/ponto/tests/test_envio_justificativa_unico.py:697-711` |
| Ícone antigo | `app/ponto/tests/test_envio_justificativa_unico.py:714-758` |
| Ícone v2 | `app/ponto/tests/test_envio_justificativa_unico.py:714-758` |

A conferência comum exige cobrança viva preexistente, nenhuma J anterior, texto persistido, vínculo recíproco, exatamente uma J e ausência de novos chamados. Os percursos dos ícones extraem o endereço e os campos do formulário efetivamente renderizado. `app/ponto/tests/test_envio_justificativa_unico.py:90-109,675-692,721-757`.

O aval x_10 também exige a linha de base atual e a medição semanal posterior ao pouso. Essas duas medidas estão [nao verificado]. Falta a mesma consulta da sonda de 11/11 aplicada aos recortes previstos no aval. [nao verificado]

**Parecer final:** B1 eliminado por leitura, contrato de envio preservado e uma fila nova referente ao retorno do encerramento ampliado. `app/ponto/services/justificativa.py:139-144,222-229,752-760`.

Certificação independente da árvore, suíte integral, Ruff e mutantes [nao verificado]. [nao verificado]

## 19/12 13:03 · sessao 20ebb9318141 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: autorizar ajuste do selo C20 | onde: app/chamados/tests/test_c20_juiz3_outbox.py:322

**Parada por D8.** A passagem explícita do cache local por `_veredito_premissa` exige ajustar um teste fora dos cinco arquivos autorizados. [nao verificado]

O teste C20 substitui `_veredito_premissa` por `_quebra_no_pai(x)`, que aceita exclusivamente um argumento. O teste exige que somente o chamado-pai falhe. Acrescentar o argumento do cache provocaria `TypeError` também nos demais chamados. (`app/chamados/tests/test_c20_juiz3_outbox.py:322–332`)

## Achados da leitura

**D3 — invalidação necessária.** A retratação pode alterar a célula indiretamente pelo signal de chamado, que invoca `cartorio.julgar_celula`. O cartório lavra a célula e sua ata. O cache deverá ser invalidado antes de cada tentativa de `_retratar`, nos dois ramos do laço. (`app/chamados/signals.py:241`, `app/ponto/services/cartorio.py:2192`, `app/chamados/reconciliador.py:1802,1808`)

**D4 — consulta redundante localizada.** O juiz carrega as batidas apuráveis e o coletor volta ao ORM para buscar as PKs selecionadas. Há uma consulta eliminável por chamada que chega a essa segunda carga. (`app/ponto/turnos.py:3158–3162`, `app/ponto/propositor.py:361–368`)

**Tetos — divergência no caminho indicado.** Os chamados FICA do selo são `batida_ausente`, cujo fato catalogado é `FATO_FALTA_DESCOBERTA`. O cache proposto incide sobre `FATO_TURNO_ABERTO`. Portanto, a atribuição dos quinze SELECTs excedentes ao laço precisa de confirmação pelo Code. (`app/ponto/tests/test_selo_chokepoint_escrita.py:513`, `app/chamados/catalogo/premissa.py:59`, `app/chamados/reconciliador.py:263–292`)

| Cenário | Anexo x_2 | Teto | Previsão |
|---|---:|---:|---|
| 1 chamado | 149 | 148 | 148, eliminando uma releitura [nao verificado] |
| 3 chamados | 239 | 224 | 224, condicionada à eliminação de duas cargas completas de sete consultas e uma releitura [nao verificado] |

## Contra-exemplo adicional

Dois chamados do mesmo dia com entradas declaradas diferentes podem receber vereditos diferentes. O cache deve guardar a resposta de turnos abertos do dia, preservando o recorte individual pela chave da entrada. (`app/chamados/reconciliador.py:144–156`)

## Entrega

- Diff vazio, confirmado por `git diff --stat`.
- REDs e mutantes M1–M4 pendentes devido à parada D8 [nao verificado].
- Django, contagem de consultas e certificação [nao verificado].

Arquivo adicional que requer autorização de escrita: `app/chamados/tests/test_c20_juiz3_outbox.py:322`.

## 19/12 13:02 · sessao 034566ed0235 · ABONO-LE-O-CATALOGO · sonda · origem=Code

RESUMO: achado | proximo: encerrar sonda | onde: app/ponto/migrations/0052_seed_tipoausencia.py:12-13

As referências `sonda/anexos:N` correspondem às linhas do dado raspado fornecido, contando `sonda_leitura` como linha 1.

### 1. Cadastro vivo

Lista completa dos tipos com `parcial=True`.

| Código | Efeito | Parcial | Ativo | Fonte |
|---|---|---|---|---|
| abon_hr | abona | True | True | sonda/anexos:4 |
| atestado | abona | True | True | sonda/anexos:7 |
| **atraso** | **desconta** | True | True | sonda/anexos:9 |
| declaracao | abona | True | True | sonda/anexos:11 |
| **saida_antecipada** | **desconta** | True | True | sonda/anexos:26 |

Nenhum tipo do cadastro vivo combina `suprime` com `parcial=True`. (`sonda/anexos:4-30`)

### 2. Comparação com a migration 0052

O cadastro vivo tem 27 tipos, enquanto a migration semeia 17. (`sonda/anexos:31`, `app/ponto/migrations/0052_seed_tipoausencia.py:10-26`)

| Código | Seed | Cadastro vivo |
|---|---|---|
| atraso | suprime | desconta |
| saida_antecipada | suprime | desconta |
| suspensao | suprime | desconta |
| atestado | parcial=False | parcial=True |

Fontes: `app/ponto/migrations/0052_seed_tipoausencia.py:11-17`, `sonda/anexos:7-9,26-27`.

Existem ainda dez códigos adicionais no cadastro vivo.

- `abon_hr`
- `declaracao_acompanhante_sem_ab`
- `declaracao_de_acompanhante`
- `desligamento`
- `folga`
- `folga_abonada`
- `reciclagem`
- `reducao_de_7_dias_do_aviso`
- `troca_de_plantao`
- `troca_de_posto` (inativo)

(`sonda/anexos:4-30`, `app/ponto/migrations/0052_seed_tipoausencia.py:10-26`)

A migration utiliza `get_or_create`, com `ativo=True` nos defaults. Registros preexistentes conservam seus valores. (`app/ponto/migrations/0052_seed_tipoausencia.py:30-37`)

Demais campos e histórico das alterações [nao verificado].

### 3. A validação recusaria lançamentos atuais?

**Não.** Ambos os tipos estão cadastrados como `desconta`, portanto nenhum satisfaz a condição hipotética `suprime AND parcial=True`. (`sonda/anexos:9,26`)

### 4. Ausências aprovadas

| Tipo | Competência entregue | Ausências | Soma de colaboradores por competência | Minutos informados | Sem minutos |
|---|---|---:|---:|---:|---:|
| atraso | Não | 0 | 0 | 0 | 0 |
| atraso | Sim | 0 | 0 | 0 | 0 |
| saida_antecipada | Não | 7 | 7 | 1.277 | 2 |
| saida_antecipada | Sim | 15 | 12 | 3.753 | 0 |

Fonte: `sonda/anexos:33-40`. As linhas somam as 22 ausências lidas.

Colaboradores distintos entre competências [nao verificado], pois a saída fornece somente contagens por grupo.

### 5. Efeito no previsto e nos minutos

- **Catálogo vigente.** A propriedade `Ausencia.efeito` consulta o catálogo vivo. (`app/ponto/models.py:855-857`, `app/ponto/catalogo/ausencias.py:248-279,293-295`)
- **Previsto.** Com `desconta`, ambos preservam a jornada prevista e a cobrança da falta. Seus minutos não geram crédito de abono parcial. (`app/ponto/services/efeito_ausencia.py:46-64`)
- **Minutos de falta.** A exportação seleciona os tipos cujo efeito vigente é `desconta`, rateia os minutos declarados pelos dias da ausência e soma por dia. Minutos ausentes entram como zero nessa operação. (`app/ponto/catalogo/ausencias.py:331-333`, `app/folha/export.py:95-142`)
- **Faltas em dias.** Ambos também entram na seleção de datas de falta. O bloco de exportação utiliza a quantidade de datas retornadas. (`app/folha/export.py:159-185,215-221,851-855`)
- **Rubrica 8069.** A exportação soma as horas de atraso e saída antecipada apuradas no fechamento. (`app/folha/export.py:400-416,463-466`)

Os valores efetivamente apurados, exportados ou descontados em folha para essas ausências estão [nao verificado].

_5031 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
