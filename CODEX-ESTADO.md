# CODEX-ESTADO

> Ultima resposta processada: **13/12/2026 22:32** · publicado em **13/12/2026 22:34** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 13/12 22:32 · sessao a3e0d2f6cbbd · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: medir na sombra e conferir a trilha de rejeição por FK | onde: app/ponto/services/ausencia.py:1398

```python
import sys

sys.dont_write_bytecode = True

import logging
import re
from collections import defaultdict
from contextlib import contextmanager, redirect_stderr, redirect_stdout
from datetime import date, timedelta
from functools import lru_cache
from types import SimpleNamespace
from unittest.mock import patch

from django.conf import settings
from django.db import DatabaseError, connection, connections, transaction
from django.db.models import F
from django.utils import timezone

NV = "[nao verificado]"
COMPETENCIAS = ((10, 2026), (11, 2026), (12, 2026))
DIA = timedelta(days=1)
VAZIO = "universo vazio"


class FalhaDeLeitura(BaseException):
    def __init__(self, mensagem):
        self.mensagem = mensagem


class Descarte:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


def sql_de_leitura(executar, sql, params, many, contexto):
    if not re.match(r"^\s*(SELECT|WITH|SHOW|SAVEPOINT|RELEASE|ROLLBACK)\b", sql, re.I):
        raise FalhaDeLeitura("Comando SQL fora do modo de leitura.")
    if re.search(r"\bFOR\s+(?:(?:NO\s+KEY\s+)?UPDATE|(?:KEY\s+)?SHARE)\b", sql, re.I):
        raise FalhaDeLeitura("A consulta pediu bloqueio de linha.")
    try:
        return executar(sql, params, many, contexto)
    except DatabaseError as exc:
        # O erro precisa atravessar os leitores que capturam Exception.
        raise FalhaDeLeitura("Falha no comando SQL.") from exc


def falha_engolida(_logger, _operacao, exc, **_contexto):
    # app/core/observ.py:73
    raise FalhaDeLeitura("O leitor registrou uma falha interna.") from exc


@lru_cache(maxsize=1)
def usuario_sistema_lido():
    # app/core/utils.py:6
    from django.contrib.auth.models import User

    return User.objects.only("pk").get(username="sistema")


def erro_sem_dados(exc):
    causa = exc
    while causa.__cause__ is not None:
        causa = causa.__cause__
    quadros = []
    for erro in (causa, exc):
        tb = erro.__traceback__
        while tb is not None:
            quadros.append((tb.tb_frame.f_code.co_filename, tb.tb_lineno))
            tb = tb.tb_next

    origem = NV
    for arquivo, linha in reversed(quadros):
        if "/app/" in arquivo and "/site-packages/" not in arquivo:
            origem = f"app/{arquivo.rsplit('/app/', 1)[-1]}:{linha}"
            break
    if origem == NV and quadros:
        arquivo, linha = quadros[-1]
        origem = f"{arquivo.rsplit('/', 1)[-1]}:{linha}"

    estado = getattr(causa, "sqlstate", None) or getattr(causa, "pgcode", None)
    if estado == "57014":
        mensagem = "O PostgreSQL cancelou o comando."
    elif isinstance(exc, FalhaDeLeitura):
        mensagem = exc.mensagem
    else:
        mensagem = "A leitura falhou. A mensagem original foi suprimida."
    return {
        "tipo": type(causa).__name__,
        "onde": origem,
        "mensagem": mensagem,
    }


@contextmanager
def observar_retornos(funcoes):
    """Colhe as saídas internas já calculadas pelos leitores indicados."""
    anterior = sys.getprofile()

    def observar(frame, evento, valor):
        if evento == "return" and frame.f_code in funcoes:
            funcoes[frame.f_code](frame.f_locals, valor)

    sys.setprofile(observar)
    try:
        yield
    finally:
        sys.setprofile(anterior)


def dias(ini, fim):
    for n in range((fim - ini).days + 1):
        yield ini + n * DIA


def tamanho(linhas):
    return {
        "unidades": len(linhas),
        "colaboradores_distintos": len({c for c, _, _, _ in linhas}),
        "colab_dias_turno_distintos": len({(c, d) for c, d, _, _ in linhas if d is not None}),
        "unidades_sem_dia_do_turno": sum(d is None for _, d, _, _ in linhas),
    }


def resultado(linhas):
    combinacoes = defaultdict(list)
    por_colab = defaultdict(set)
    por_resposta = defaultdict(list)
    for linha in linhas:
        cid, _, respostas, estado = linha
        rotulo = "+".join((estado, *sorted(respostas)))
        combinacoes[rotulo].append(linha)
        por_colab[cid].add(rotulo)
        for resposta in respostas:
            por_resposta[resposta].append(linha)
    perfis = defaultdict(int)
    for rotulos in por_colab.values():
        perfis[tuple(sorted(rotulos))] += 1
    return {
        "combinacoes": {k: tamanho(v) for k, v in sorted(combinacoes.items())},
        "demais_combinacoes": 0,
        "por_resposta": {k: tamanho(v) for k, v in sorted(por_resposta.items())},
        "perfis_de_colaboradores": dict(sorted(perfis.items())),
        "uniao_de_colaboradores_confirmados": len({
            c for c, _, _, estado in linhas if estado == "caso"
        }),
        "colaboradores_com_resposta_pendente": len({
            c for c, _, respostas, estado in linhas
            if estado == NV or "leitura_parcial" in respostas
        }),
    }


class Sonda:
    def __init__(self, agora, recorte):
        from colaboradores.models import Empresa
        from ponto.janelas import janela_fechamento

        self.agora = agora
        self.hoje = timezone.localdate(agora)
        self.recorte = recorte
        self.empresas = Empresa.objects.in_bulk()
        self.janelas = {
            (eid, mes, ano): janela_fechamento(mes, ano, empresa)
            for eid, empresa in self.empresas.items()
            for mes, ano in COMPETENCIAS
        }
        self.linhas = defaultdict(dict)
        self.notas = defaultdict(dict)
        self.incompleto = False

    def chave(self, eid, dia):
        from ponto.janelas import janela_atual

        if dia is None or eid not in self.empresas:
            return None
        _, fim = janela_atual(dia, self.empresas[eid])
        chave = eid, fim.month, fim.year
        return chave if chave in self.janelas else None

    def marcar(self, chave, cid, dia, respostas=(), caso=False, *, unidade=None, parcial=False):
        if chave not in self.janelas:
            return
        unidade = (cid, dia) if unidade is None else unidade
        if unidade in self.linhas[chave]:
            raise FalhaDeLeitura("A mesma unidade recebeu duas respostas.")
        respostas = set(respostas)
        if parcial:
            respostas.add("leitura_parcial")
        estado = "caso" if caso is True else NV if caso is None else "sem_diferenca"
        self.linhas[chave][unidade] = cid, dia, frozenset(respostas), estado

    def publicar(self, item):
        if not self.janelas:
            print({"item": item, "recorte": self.recorte, "universo": VAZIO}, flush=True)
        for chave in sorted(self.janelas):
            eid, mes, ano = chave
            base = {
                "item": item,
                "empresa_id": eid,
                "competencia": f"{mes:02d}/{ano}",
                "recorte": self.recorte,
            }
            linhas = list(self.linhas[chave].values())
            print({**base, "universo": tamanho(linhas) if linhas else VAZIO}, flush=True)
            resposta = resultado(linhas) if linhas else {}
            resposta.update(self.notas[chave])
            if resposta:
                print({**base, "resultado": resposta}, flush=True)

    def consolidar(self):
        universo, casos, pendentes = set(), set(), set()
        for conjunto in self.linhas.values():
            for cid, _, respostas, estado in conjunto.values():
                universo.add(cid)
                if estado == "caso":
                    casos.add(cid)
                if estado == NV or "leitura_parcial" in respostas:
                    pendentes.add(cid)
        return universo, casos, pendentes


def lote_de_colabs(ids):
    from colaboradores.models import Colaborador

    return Colaborador.objects.select_related("empresa").in_bulk(ids)


def perguntas_da_janela(eid, ini, fim):
    from chamados.models import PerguntaDisputa

    return PerguntaDisputa.objects.filter(
        disputa__colaborador__empresa_id=eid, data_evento__range=(ini, fim),
    ).select_related(
        "disputa__colaborador__empresa", "disputa__chamado__celula",
        "chamado_destino__celula", "celula",
    )


def hj093(s):
    from escala.services.leitor_celula import _justificado_lavrado, grade_da_celula
    from ponto.models import Justificativa
    from ponto.motor_calculo_v2 import MotorBase, MotorComercial
    from ponto.services.dia_pago import por_dia_da_grade
    from ponto.services.fechamento import recalcular_fechamento_mes
    from ponto.services.he_pendente_lavrado import dias_na_janela, minutos_fora_do_dia
    from ponto.turnos import CargaDaJanela

    for chave, (ini, fim) in s.janelas.items():
        eid, mes, ano = chave
        aprovados = defaultdict(set)
        qs = Justificativa.objects.filter(
            colaborador__empresa_id=eid, status="aprovada", data_turno__range=(ini, fim),
        ).order_by().values_list("colaborador_id", "data_turno").distinct()
        for cid, dia in qs:
            aprovados[cid].add(dia)
        if not aprovados:
            continue

        colabs = lote_de_colabs(aprovados)
        carga = CargaDaJanela(colabs.values(), ini, fim)
        faltas, descontos, dsr = {}, {}, defaultdict(dict)
        fechamento_codigo = recalcular_fechamento_mes.__code__
        pontos_dsr = {
            MotorBase.calcular_mes.__code__: (2922, "faltas_injustificadas", "dias_sem_trabalho"),
            MotorComercial.calcular_mes.__code__: (3779, "faltas", "dias_sem_trab"),
        }

        def observar_linha(frame, evento, _valor):
            if evento != "line":
                return observar_linha
            codigo = frame.f_code
            if codigo == fechamento_codigo and frame.f_lineno == 1347:
                v = frame.f_locals
                cid = v["colab"].pk
                faltas[cid] = frozenset(v["resultado"].datas_falta)
                descontos[cid] = dict(v["_faltas_por_dia"])
            elif codigo in pontos_dsr:
                linha, previstas, legado = pontos_dsr[codigo]
                if frame.f_lineno == linha:
                    v = frame.f_locals
                    origens = previstas if v["self"]._previstas_fornecidas else legado
                    semana = v["data_ini"], v["data_fim"], v["cursor"]
                    dsr[v["colaborador_id"]][semana] = (
                        v["dsr_ok"], frozenset(v["dias_periodo"]), frozenset(v[origens]),
                        v["self"]._previstas_fornecidas,
                    )
            return observar_linha

        def entrar(frame, evento, _valor):
            if evento == "call" and (
                frame.f_code == fechamento_codigo or frame.f_code in pontos_dsr
            ):
                return observar_linha
            return None

        anterior = sys.gettrace()
        try:
            sys.settrace(entrar)
            fechados = recalcular_fechamento_mes(
                mes, ano, empresa_id=eid, colaborador_ids=list(colabs),
                somente_leitura=True, retornar_objeto=True, propagar_falha=True,
                agora=s.agora,
            )
        finally:
            sys.settrace(anterior)

        for cid, colab in colabs.items():
            cels = {d: c for (_, d), c in carga.celulas_de(cid, ini, fim).items()}
            grade = grade_da_celula(
                colab, ini, fim, celulas=cels, escalas=carga.vinculos_de(cid),
            )
            por_dia = {ln["data"]: ln for ln in grade["dias"]}
            abonos, _, _ = por_dia_da_grade(grade)
            fechado = fechados.get(cid)
            abono_disponivel = (
                fechado is not None and fechado.minutos_abonados is not None
                and sum(abonos.values()) == fechado.minutos_abonados
            )
            he = {
                d: minutos_fora_do_dia(ln)
                for d, ln in dias_na_janela(colab, ini, fim, ano, s.agora)
            }
            for dia in aprovados[cid]:
                cel = cels.get(dia)
                ata = (cel.ata or {}) if cel is not None else {}
                ln = por_dia.get(dia)
                respostas = {"ata_justificada" if _justificado_lavrado(ata) else "ata_sem_dispensa_por_justificativa"}
                if (
                    ln is None or ln.get("celula_id") is None
                    or ata.get("minutos_realizados") is None
                ):
                    s.marcar(chave, cid, dia, respostas | {"realizado_indeterminado"}, None)
                    continue

                real, prev = ln["minutos_realizados"], ln["minutos_previstos"]
                respostas.add("realizado_positivo" if real > 0 else "realizado_zero")
                # Fórmulas do corte, app/docs/CORTES.md:574.
                saldo = max(0, prev - real)
                excedente = max(0, real - prev)
                semanas = [sem for sem in dsr[cid].values() if dia in sem[1]]
                dsr_indeterminado = not semanas or any(
                    not ok and not tem_previstas
                    for ok, _, _, tem_previstas in semanas
                )
                perde_dsr = any(
                    not ok and tem_previstas and dia in fs and fs <= aprovados[cid]
                    for ok, _, fs, tem_previstas in semanas
                )
                diferencas = {
                    "abono_diverge": abono_disponivel and abonos.get(dia, 0) != saldo,
                    "falta_motor_no_dia": cid in faltas and dia in faltas[cid],
                    "perda_dsr_atribuivel": perde_dsr,
                    "porta_he_diverge": dia in he and he[dia] != excedente,
                }
                faltou = {
                    nome for nome, disponivel in (
                        ("abono_indeterminado", abono_disponivel),
                        ("falta_indeterminada", cid in faltas),
                        ("dsr_indeterminado", not dsr_indeterminado),
                        ("he_indeterminada", dia in he),
                    ) if not disponivel
                }
                if descontos.get(cid, {}).get(dia, 0) > 0:
                    respostas.add("desconto_de_falta_coexistente")
                positivas = {nome for nome, mudou in diferencas.items() if mudou}
                s.marcar(
                    chave, cid, dia, respostas | positivas | faltou,
                    True if positivas else None if faltou else False,
                    parcial=bool(faltou),
                )


def api_retidos(s):
    from folha.export import classificar_export
    from folha.retrato_folha import FORA_DA_CONTA, _balde
    from inteligencia.models import MetricaSnapshot

    for mes, ano in COMPETENCIAS:
        snapshots = {
            sn.escopo_id: sn
            for sn in MetricaSnapshot.objects.filter(
                chave="prontidao_folha", escopo="empresa",
                detalhe__mes=mes, detalhe__ano=ano,
            ).order_by("escopo_id", "-data_ref", "-calculado_em").distinct("escopo_id")
        }
        for eid, empresa in s.empresas.items():
            chave = eid, mes, ano
            itens = classificar_export(empresa, mes, ano)
            fora = ress = 0
            for item in itens:
                retido_api = item["status"] == "fora"
                ressalva = _balde(item) == "modulo_proprio"
                fora += retido_api
                ress += retido_api and ressalva
                classe = (
                    "ressalva_rotulada_retida" if retido_api and ressalva
                    else "retido_folha" if retido_api else "entra"
                )
                s.marcar(chave, item["colaborador_id"], None, {classe}, retido_api and ressalva)

            sn = snapshots.get(eid)
            bloqueios = (sn.detalhe or {}).get("bloqueios") if sn is not None else None
            notas = s.notas[chave]
            if bloqueios is None:
                notas["ressalvas_snapshot"] = NV
                continue
            soma = sum(bloqueios.get(motivo, 0) for motivo in FORA_DA_CONTA)
            rotuladas = int(sn.denominador or 0) - int(sn.numerador or 0)
            notas.update({
                "ressalvas_snapshot": soma,
                "diferenca_snapshot_ressalvas_menos_ao_vivo": soma - ress,
                "diferenca_snapshot_retidos_menos_ao_vivo": rotuladas - fora,
                "diferenca_snapshot_retidos_menos_bloqueios": rotuladas - sum(bloqueios.values()),
            })


def classe_previa(resposta):
    if resposta is None:
        return "sem_ato"
    if resposta == "reabriria":
        return "reabriria"
    if not resposta.startswith("recusa:"):
        raise FalhaDeLeitura("A prévia devolveu um estado fora do contrato.")
    limbo = resposta.startswith("recusa:credor_carrega_limbo:")
    guarda = "credor_toca_exportada" in resposta
    if limbo and guarda:
        return "limbo_e_guarda"
    if limbo:
        return "limbo"
    if guarda:
        return "guarda"
    return "outra_recusa"


def backfill(s):
    from chamados.management.commands.backfill_fio_morto_e4b import ato_do_dia
    from chamados.services import disputa_emissao as E
    from chamados.services import tarefa_do_dia as T
    from ponto.turnos import dia_do_turno_da_celula

    previa_real = E.reabrir_credor_de_pergunta_viva
    tarefa_real = T.tarefa_do_dia

    for chave, (ini, fim) in s.janelas.items():
        grupos = defaultdict(list)
        for p in perguntas_da_janela(chave[0], ini, fim):
            grupos[p.disputa.colaborador_id, p.data_evento].append(p.pk)
        if not grupos:
            continue
        cadastro = lote_de_colabs({cid for cid, _ in grupos})
        carga = T.carga_da_tarefa(cadastro.values(), ini, fim, s.agora)

        def tarefa_em_lote(colab, dia, agora, *, pela_guarda=False):
            return tarefa_real(colab, dia, agora, carga=carga, pela_guarda=pela_guarda)

        def ler_ato(colab, dia, fixar):
            previas = {}

            def previa(p, *, hoje, executar, pela_guarda):
                if executar:
                    raise FalhaDeLeitura("O leitor de ato solicitou execução.")
                instante = {"agora": s.agora} if fixar else {}
                resposta = previa_real(
                    p, hoje=hoje, executar=False, pela_guarda=pela_guarda, **instante,
                )
                previas[p.pk] = (classe_previa(resposta), resposta)
                return resposta

            with patch.object(E, "reabrir_credor_de_pergunta_viva", previa):
                _, pids, _ = ato_do_dia(colab, dia, s.agora, hoje=s.hoje)
            return set(pids.get("reabrir_credor", ())), previas

        with patch.object(T, "tarefa_do_dia", tarefa_em_lote):
            for (cid, data), pks in grupos.items():
                colab = cadastro[cid]
                dia = dia_do_turno_da_celula(data)
                tarefa = tarefa_em_lote(colab, dia, s.agora)
                porta = T.porta_da_tarefa(tarefa) or {}
                acionaveis = {
                    inst["pergunta_id"] for inst in tarefa["instancias"]
                    if inst["pergunta_id"] in carga._pendentes_app
                    and any(a["acao"] == T.RESPONDER and a["de"] == T.COLABORADOR
                            for a in inst["acoes"])
                }
                ato_nativo, nativas = ler_ato(colab, dia, False)
                ato_fixo, fixas = ler_ato(colab, dia, True)
                for pk in pks:
                    classe, resposta = fixas[pk]
                    app = porta.get("rota") == "porta_app" and pk in acionaveis
                    mudou = nativas[pk][1] != resposta
                    recusado_no_plano = pk in ato_fixo and classe not in ("sem_ato", "reabriria")
                    conflito = app and classe == "reabriria"
                    flags = {"previa_" + classe, "nativa_" + nativas[pk][0]}
                    flags.update(nome for nome, sim in (
                        ("ato_nativo_lista", pk in ato_nativo),
                        ("ato_com_relogio_fixo_lista

[truncado em 20000 de 49758 caracteres]

## 13/12 22:28 · sessao ecea92656f45 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: vermelho | proximo: restaurar o contrato legado e selar a volta 3 pela porta real | onde: app/ponto/motor_calculo_v2.py:1682

## Parte A — triagem

A candidata registrou **5 falhas em 43 testes**. Os vizinhos registraram **18 falhas e 48 erros em 925 testes**, com 17 falhas esperadas. `x_resumo.txt:1,6` [nao verificado]

Nas referências abaixo, `main/` identifica a cópia `9dc391ff329f2d0ae228e97cea00acc407095b78`. Comparei os fontes das duas cópias e executei o censo AST em memória. A ancestralidade Git e uma nova execução Django ficam [nao verificado]. `app/core/medida_turno_do_par.py:447`

### Candidata

| Quantos | Causa | Classe |
|---:|---|---|
| 2 | **C38 comum, 359:59 e 360:00.** O controle da volta 1 usa **20/11**, ainda na competência 11 com corte 21. A fábrica agora ativa a v6 e os dois pares de 240 herdam o mesmo dia. Na main, o limite de 240 é consumido em cada par, resultado HE **0/0**. Na v6, o limite é consumido uma vez, resultado **120/120 no segundo par**. Preserve o teste da volta 1 como controle legado e faça a figura v6 em teste separado, com os mesmos IDs e limites do vão. `app/ponto/tests/test_par_pelo_turno_fronteira.py:63,473–490` · `app/ponto/janelas.py:22–43` · `main/app/ponto/motor_calculo_v2.py:3146–3165` · `app/ponto/motor_calculo_v2.py:2143–2160,3075–3082` · `x_leis.txt:12` | **TESTE-DA-OBRA** |
| 1 | **LavraAberta C9, 9/0/9 × 9/0/8.** A fixture usa 540 min de trabalho e nenhuma pausa batida. A dobra exclui o suprimido pago na própria rubrica. Com 60 min de intra indenizada, a regra escrita dá **T540, N420 de relógio, HE100 0 antes do sim e 480 depois**. O sim libera a dobra existente. A main já aplica essa exclusão. A asserção conjunta parou no primeiro leitor divergente. A concordância de mensal, `DiaPago` motor, `DiaPago` oráculo e snapshot após essa asserção fica [nao verificado]. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:323–361` · `app/docs/PROMPTS.md:2956` · `main/app/ponto/motor_calculo_v2.py:774,1994–2013` · `app/ponto/motor_calculo_v2.py:3330–3349,2162–2187` | **TESTE-DA-OBRA** |
| 1 | **LavraAberta O85, dia 12 × 13/11.** Com o DNA 19h–07h da véspera entregue ao juiz, a chamada geométrica em memória devolveu o par 02h–06h em **12/11** nas duas árvores. O fechamento da candidata publicou 4 h em **13/11**. A main soma O85 pela entrada civil dos períodos órfãos. A volta 2 acrescenta a exclusão pelos PKs julgados na fatia. O rastro não mostra se os PKs chegaram à fatia, se saíram com dia 12 ou se o O85 produziu a linha do dia 13. Local exato da perda e regressão contra a main pela porta real [nao verificado]. `app/ponto/turnos.py:336–358,1584–1610` · `main/app/ponto/services/fechamento.py:1039–1055` · `app/ponto/services/fechamento.py:442–446,1036–1089` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:363–376` | **OBRA** [nao verificado] |
| 1 | **LavraAberta P12, 2 × 1.** A falha ocorre em `len(r.periodos)`, antes de conferir foto, IDs, dia e rubricas. Com os marcos 08h–12h entregues, o juiz em memória fechou os dois pares nas duas árvores. A apuração tem `periodos` e `periodos_ft`, e a composição concatena ambos. Falta identificar se a porta real perdeu um fechado, o pôs em `periodos_ft` ou recortou a fatia. A falha da renovação da foto em si fica [nao verificado]. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:276–321` · `app/ponto/services/fechamento.py:121,333–347,432–470` · `app/ponto/motor_calculo_v2.py:2991–2993` · `main/app/ponto/turnos.py:1526–1544` | **OBRA** [nao verificado] |

### Vizinhos

| Quantos | Causa | Classe |
|---:|---|---|
| 37 | **`ImportError` de `pendencias_publicadas_por_dia`.** A main importa `recortes_da_janela_por_dia`. A candidata acrescenta outro símbolo no mesmo import e o chama incondicionalmente. Os substitutos de `ponto.janela_he` dos dois módulos de teste fornecem o símbolo antigo. A função nova existe no módulo real. `main/app/ponto/services/espelho.py:419–429` · `app/ponto/services/espelho.py:419–430` · `app/ponto/janela_he.py:203` · `app/ponto/tests/test_feriado_l097_c11.py:254–257` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:251–252` | **OBRA** |
| 7 | **`int` sem `.get`.** Na main o carregador era chamado sem argumento. A volta 2 passa o ID posicionalmente pela foto. O substituto `lambda motor, decisoes=decisoes` recebe o ID no lugar do mapa e o grava em `_he_decisoes`. O consumidor recebe o inteiro. `main/app/ponto/motor_calculo_v2.py:1569,1627,1825` · `app/ponto/motor_calculo_v2.py:1677–1684,3291` · `app/ponto/tests/test_feriado_um_juiz_porta.py:582–592` | **OBRA** |
| 2 | **`_PeriodoFalso` sem `particao_do_par`.** A casca da main recebe a forma legada e delega o split. A candidata lê o atributo novo diretamente antes de chegar ao split. Campo ausente deve continuar representando período legado. `main/app/ponto/motor_calculo_v2.py:1127–1148` · `app/ponto/motor_calculo_v2.py:1212–1255` · `app/ponto/tests/test_s5b_split_noturno_tem_um_dono.py:39,153,173` | **OBRA** |
| 1 | **`NoneType` indexado**, recusa envelhecida do sistema. A main consulta `vigentes()` e as recusas do sistema. A volta 2 avalia `self.he_por_jornada` dentro do `try` do carregador, em um objeto legado que não fornece o atributo. O `except` grava `None` antes de consultar. `main/app/ponto/motor_calculo_v2.py:1569–1590` · `app/ponto/motor_calculo_v2.py:1682–1709` · `app/ponto/tests/test_feriado_l097_c11.py:104–126,198` | **OBRA** |
| 1 | **`NoneType` em atribuição**, segunda ponta do espelho. O mesmo carregador deixa o mapa em `None`; a preparação da segunda ponta tenta escrever a decisão nesse mapa. `main/app/ponto/motor_calculo_v2.py:1569–1590` · `app/ponto/motor_calculo_v2.py:1700–1709` · `app/ponto/tests/test_feriado_l097_c11.py:295–306` | **OBRA** |
| 2 | **`vigentes()` chamado zero vezes.** A leitura de `he_por_jornada` ocorre antes de `vigentes()`. Os dois subtestes ficam sem exercitar a consulta vazia e a consulta que lança erro. `main/app/ponto/motor_calculo_v2.py:1577–1590` · `app/ponto/motor_calculo_v2.py:1694–1709` · `app/ponto/tests/test_feriado_l097_c11.py:166–180` | **OBRA** |
| 1 | **`({}, (240, 0))` virou `(None, (240, 0))`.** Mesmo desvio no carregador. O caso sem escala certa ainda conserva o trabalho, mas perde a distinção entre consulta vazia e indisponível. `main/app/ponto/motor_calculo_v2.py:1573–1590,1641–1655` · `app/ponto/motor_calculo_v2.py:1694–1709,1756–1769` · `app/ponto/tests/test_feriado_l097_c11.py:181` | **OBRA** |
| 1 | **Recusa revogada do admin, `({}, (240, 0))` virou `(None, (0, 240))`.** A consulta vazia deveria liberar a folga-feriado elegível. Com `None`, o ramo de proteção mantém o bloqueio. `main/app/ponto/motor_calculo_v2.py:1577–1590,1651–1655` · `app/ponto/motor_calculo_v2.py:1700–1709,1768–1769` · `app/ponto/tests/test_feriado_l097_c11.py:217–221` · `app/docs/LEIS.md:117` | **OBRA** |
| 1 | **Ato do admin conserva `(0, 240)` na terceira leitura.** Mesmo carregador interrompido antes da consulta que deveria ler o ato; o teste espera a transição para `(240, 0)`. `main/app/ponto/motor_calculo_v2.py:1577–1590,1651–1655` · `app/ponto/motor_calculo_v2.py:1700–1709,1768–1769` · `app/ponto/tests/test_feriado_l097_c11.py:200–215` | **OBRA** |
| 1 | **Ruff.** F821 em `_prev_identidade`, lida em `:2880` e só atribuída em `:2910`. B023 em `inicio`, capturado pelo `_montar_motor` em `:979`. A main não tem essa variável de identidade nem essa captura. `main/app/ponto/motor_calculo_v2.py:2660–2707` · `main/app/ponto/services/fechamento.py:947` · `app/ponto/motor_calculo_v2.py:2880,2910` · `app/ponto/services/fechamento.py:969–979` · `app/core/tests/test_contract_esmeril.py:22–24` | **OBRA** |
| 1 | **Mypy.** `_veredito_em_calculo` recebe uma tupla e é limpo com `None`. `grupos` nasce `{}` sem tipo de chave e valor. Ambos os blocos são novos. Os apontamentos `annotation-unchecked` aparecem como notas no rastro. `main/app/ponto/motor_calculo_v2.py:2742–2745,2858–2859` · `app/ponto/motor_calculo_v2.py:2947–2955,3075–3082` · `app/core/tests/test_contract_mypy.py:19–25` | **OBRA** |
| 1 | **O219, declaração congelada.** A tupla ganha **`(6, '2026-11')`** por ordem escrita. A impressão continua usando o assunto `cartorio`; a fábrica usa `he`. `app/ponto/tests/test_o219_versao_da_regra.py:79–96` · `app/ponto/services/cartorio.py:162–165,286–306,1398` · `app/core/regua_cct.py:442–444` · `x_leis.txt:12` | **SELO** |
| 1 | **O219, assinatura congelada.** A lista passa a **`['data', 'empresa', 'assunto']`**, com `assunto` keyword-only e padrão `cartorio`. O leitor continua puro e a assinatura continua sem relógio. `main/app/ponto/services/cartorio.py:284` · `app/ponto/services/cartorio.py:286–306` · `app/ponto/tests/test_o219_versao_da_regra.py:188–200` | **SELO** |
| 1 | **Composição congelada.** **54 → 55** com `_sinalizar_teto_do_par`, transitivo do próprio juiz. Registrar a composição final no mesmo commit se a cura conservar esse auxiliar do C9. `app/ponto/turnos.py:61–74,1511–1515` · `app/core/medida_turno_do_par.py:375–385` · `app/core/tests/test_medida_turno_do_par.py:503–507` | **SELO** |
| 1 | **Ocorrências congeladas.** A leitura AST deu **9 → 10** ocorrências de pareamento e **109 → 118** de dia. Retirar a segunda chamada ao juiz e as derivações descritas abaixo. Medir e registrar o resultado final por função e critério. `app/core/tests/test_medida_turno_do_par.py:548–564` · `app/ponto/motor_calculo_v2.py:1063–1065` | **SELO** |
| 3 | **Pareadores 10 × 9.** A main chama `turnos_de_batidas` uma vez no método. A candidata tem duas chamadas estáticas ao mesmo juiz, uma por ramo. Unificar a chamada e passar os insumos decididos acima dela. A ocorrência adicional deve sair dos dois contadores. `main/app/ponto/motor_calculo_v2.py:985` · `app/ponto/motor_calculo_v2.py:1035–1065` · `app/core/medida_turno_do_par.py:397–405` · `app/core/tests/test_medida_turno_do_par.py:495–501` | **SELO** |
| 1 | **Mutante de baixa de pareadores esbarra em dia 62 × 55.** Além da segunda chamada, o AST aponta seis funções: noturno `:114,116`, montagem `:633`, saída `:2058` duas vezes, fecho `:979`, vigia `:64` e juiz `:1606`. Competência vem da janela do ato, dia da jornada vem do veredito, e as fronteiras civis da janela noturna pertencem à régua noturna. Refazer esses fios e medir antes de registrar qualquer alta. `app/ponto/motor_calculo_v2.py:114–116,633,2058` · `app/ponto/services/fechamento.py:979` · `app/ponto/management/commands/vigiar_motor_autoridade.py:64` · `app/ponto/turnos.py:1606` · `app/docs/LEIS.md:60,119` · `app/core/tests/test_medida_turno_do_par.py:911–927` | **SELO** |
| 1 | **Mutante de baixa de dia esbarra em pareadores 10 × 9.** A alta da segunda chamada impede o mutante de comprovar a mensagem de registro no mesmo commit. Curar o código-base antes de rodar o mutante. `app/ponto/motor_calculo_v2.py:1063–1065` · `app/core/tests/test_medida_turno_do_par.py:495–501,911–927` | **SELO** |
| 1 | **`CLASSIFICAR` mudou.** A leitura AST confirmou a saída de `periodos_de_turnos` de `A2_menos_A1`. Atualizar o inventário informativo após a medição final. `app/ponto/adaptador_motor.py:37–85` · `app/core/medida_turno_do_par.py:385–395,431–443` · `app/core/tests/test_medida_turno_do_par.py:631–632` | **SELO** |
| 1 | **Portas e gap ganharam um sítio nomeado repetido.** `_turnos_do_juiz` aparece duas vezes pela chamada duplicada. Voltar à sequência de três sítios da main com a unificação do despacho. `main/app/ponto/motor_calculo_v2.py:551,985,2690` · `app/ponto/motor_calculo_v2.py:1063–1065` · `app/core/tests/test_medida_turno_do_par.py:950–958` | **SELO** |

## Parte B — brief PAR-PELO-TURNO v6 volta 3

PAPEL: construir  
OBRA: PAR-PELO-TURNO  
BASE: c3261cf4133907f6d0919c2a3f76e18b0e0ddb98  
ARQUIVOS: app/core/regua_cct.py, app/core/tests/test_medida_turno_do_par.py, app/ponto/adaptador_motor.py, app/ponto/turnos.py, app/ponto/motor_calculo_v2.py, app/ponto/services/cartorio.py, app/ponto/services/fechamento.py, app/ponto/services/espelho.py, app/ponto/services/dia_pago.py, app/ponto/services/teto_na_lista.py, app/ponto/management/commands/vigiar_motor_autoridade.py, app/ponto/management/commands/plano_b_no_dinheiro.py, app/folha/management/commands/lavrar_retrato_folha.py, app/folha/porta_export.py, app/folha/views.py, app/ponto/tests/test_feriado_l097_c11.py, app/ponto/tests/test_razao_sobra_c11_sem_banco.py, app/ponto/tests/test_feriado_um_juiz_porta.py, app/ponto/tests/test_o219_versao_da_regra.py, app/ponto/tests/test_par_pelo_turno_fronteira.py, app/ponto/tests/test_par_pelo_turno_v6_volta2.py, app/ponto/tests/test_par_pelo_turno_acervo.py, app/ponto/tests/test_ata_com_par_disjunto.py

Aplique o aval B no recorte **classe exata `Motor12x36ComEscala`, ciclo `12x36`, versão HE 6 e competência empresarial a partir de 2026-11**. As competências 08–10, o a6 e os demais motores são controles da main. Partido e Comercial ficam na fatia 2. Use `regra_vigente` e `compatibilidade_temporaria` nos testes correspondentes. `x_aval_b_2005.txt:1` · `x_aval.txt:2–4` · `x_leis.txt:12` · `app/ponto/motor_calculo_v2.py:900–906` · `app/docs/LEIS.md:138,147,159`

### CENSO FECHADO

| Fluxo | Escritores da árvore base | Leitores da árvore base |
|---|---|---|
| Versão, competência e foto | Declaração `app/ponto/services/cartorio.py:162–165`; foto `app/ponto/motor_calculo_v2.py:1677–1709`; passagem e borda `app/ponto/services/fechamento.py:232,346–347,374–396,432–449` | `app/ponto/services/cartorio.py:286,1231,1398`; `app/ponto/janelas.py:72`; `app/core/regua_cct.py:428–444`; `app/ponto/services/fechamento.py:979,997`; `app/ponto/services/espelho.py:1158,1211`; `app/ponto/services/teto_na_lista.py:73–88`; `app/ponto/management/commands/vigiar_motor_autoridade.py:57–65` |
| Par, dia, pausa, C9 e O85 | Juiz e fechos `app/ponto/turnos.py:61,1071,1162,1227,1340–1362,1511–1530`; adaptador `app/ponto/adaptador_motor.py:37–85`; veredito financeiro `app/ponto/motor_calculo_v2.py:2820–2824,2853–2912,2947–2957`; composição e PKs de borda `app/ponto/services/fechamento.py:442–476` | `app/ponto/turnos.py:529–573,825`; `app/ponto/motor_calculo_v2.py:630–638,1035–1065,3033–3054,3284–3359`; `app/ponto/selecao_periodo.py:37–39`; `app/ponto/services/fechamento.py:1036–1089`; `app/ponto/management/commands/plano_b_no_dinheiro.py:65,119–128,157–161` |
| Rubricas e pendência | `app/ponto/motor_calculo_v2.py:1183,1212–1255,2117–2188,3075–3090`; `app/ponto/services/fechamento.py:1218–1250,1405`; `app/ponto/services/dia_pago.py:164,394–399`; `app/ponto/services/he_pendente_lavrado.py:242`; `app/ponto/services/teto_na_lista.py:141` | `app/ponto/calculador/nucleo.py:367`; `app/ponto/calculador/alimentacao.py:42`; `app/ponto/calculador/regras.py:398–455`; `app/ponto/services/dia_pago.py:109,139–161,195–206,267`; `app/ponto/janela_he.py:203`; `app/ponto/services/espelho.py:421–430,729,803,946–951`; `app/ponto/services/he_pendente_lavrado.py:95–110,170`; `app/ponto/services/ponta_pequena.py:65,83,105`; `app/ponto/services/teto_na_lista.py:68–120`; `app/escala/services/cadastro_realidade.py:430–443` |
| Acervo, Pauta e TXT | Mensal `app/ponto/services/fechamento.py:1194–1206,1405–1437`; `DiaPago` e ajuste `app/ponto/services/dia_pago.py:394–399,444,575–582`; ata `app/ponto/services/cartorio.py:2195,2409`; retrato `app/folha/management/commands/lavrar_retrato_folha.py:77`; Pauta `app/chamados/services/passivo_validado.py:168`; TXT `app/folha/views.py:258–266` | `app/ponto/services/fechamento.py:645–655,1862–1885`; `app/ponto/services/cartorio.py:1290–1306`; `app/folha/export.py:599,668–740,743`; `app/folha/porta_export.py:155,556,894–901,1456`; `app/folha/views.py:133–140` |

### DECISOES

1. **Restaurar os leitores legados e a porta da consulta.** Conserve a chamada sem argumento do carregador. Alimente a foto com o ID do colaborador no contexto da passagem e limite o savepoint à passagem elegível. Faça o split aceitar período sem partição. Nas duas fixtures que substituem `ponto.janela_he`, exponha o leitor real da publicação junto aos demais símbolos requeridos pelo espelho. **RED:** os 48 erros e as cinco falhas L-097 da tabela. Preserve consulta `{}`, falha `None`, recusa do sistema envelhecida e autorização do admin. **Mutantes:** passar o ID como mapa, sondar o atributo novo no motor legado antes de `vigentes()`, exigir partição no período legado e omitir o leitor no módulo substituto. `app/ponto/motor_calculo_v2.py:1223,1677–1709` · `app/ponto/services/espelho.py:421–430` · `app/docs/LEIS.md:117`

2. **Fixar a porta, o juiz e a catraca.** Passe a competência empresarial já resolvida para todas as fatias e para os dois vínculos da virada. Faça uma chamada estática ao juiz com os insumos da modalidade. Retire as derivações novas de dia apontadas na tabela e meça a catraca final na fonte. Registre composição, ocorrências e `CLASSIFICAR` no mesmo commit. A referência é **9/55**; a alta fica como última opção, com prova de que o sítio lê a autoridade, delta nominal e mutante. Atualize O219 para a declaração da versão 6 e o parâmetro `assunto`, incluindo 20/10 × 21/10 e impressão de cartório na versão 5. **RED:** classe simples, ciclo 6x1, versão ausente, CCT desligada, virada e os nove resultados da catraca. **Mutantes:** chamar de novo o juiz, usar mês civil, promover os outros motores ou imprimir `regra:6` na ata. `app/core/regua_cct.py:428–444` · `app/ponto/services/cartorio.py:162–165,286–306` · `app/ponto/services/fechamento.py:374–396,969–997` · `app/core/tests/test_medida_turno_do_par.py:130,495–564` · `CLAUDE.md:15–17`

3. **Fechar C38, P12 e O85 pela porta que publica.** C38 mantém a expectativa original numa passagem legada. Na v6, cobre as três bordas em dia comum e feriado, o vão de 345 min medido da saída julgada, a troca confirmada e HE **120/120** no segundo par comum quando ele herda o dia. P12 primeiro confere ambos os IDs fechados, os dias publicados e a classificação regular/FT. Localize entre juízo, publicação e composição onde aparece o único período. Depois exija **T240/HE0/G30** e **T270/HE30/G0** por par, uma consulta por ato, renovação e controle Comercial. O85 primeiro confere o par e seu dia em cada passagem. Com veredito de 12/11, os mesmos PKs entram uma vez no mensal e no `DiaPago` desse dia. Conserve o O85 simples e o caso sem veredito elegível. **RED:** os três cenários pela fábrica, fechamento e, para P12, também pela testemunha. **Mutantes:** borda de feriado inclusiva, saída financeira no vão, foto tardia ou por fatia, reuso de marca julgada no O85. `app/docs/CORTES.md:666` · `app/docs/LEIS.md:119,155` · `app/ponto/tests/test_par_pelo_turno_fronteira.py:473–490` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:101–114,276–321,363–376` · `app/ponto/services/fechamento.py:442–470,1036–1089`

4. **Transportar par disjunto e pausa declarada.** Adicione `test_ata_com_par_disjunto.py` de `x_red_par_some.md` pela fábrica e `recalcular_fechamento_mes`, observando o retorno real da fatia. Em 11/v6, publique os pares exatos 08–10 e 14–18, com **T120/HE0 e T240/HE50 120**, respectivamente. Em 10 e no Comercial de 11, publique só 14–18, **T240/HE0**. No adaptador, conserve os instantes e a origem da pausa declarada até a valoração. O intervalo **batido** de 10 min do vetor 19h–07h conta na geometria e fica abaixo do piso de 15 min para intrajornada gozada e desconto pelo leitor de pausas batidas. A preassinalação cadastrada tem a regra própria da L-032. **RED:** provar os 10 min no transporte, o valor zero como gozo no vetor curto e o desconto único de uma pausa declarada válida no trabalhado e no noturno. **Mutantes:** recolocar `_periodos_pelo_marco` depois do adaptador elegível, descartar o carimbo antes de valorar ou remover o piso. `app/ponto/adaptador_motor.py:72–85` · `app/ponto/turnos.py:522–573,825–843` · `app/ponto/motor_calculo_v2.py:630–638,767–795` · `app/ponto/services/fechamento.py:967–1000` · `app/docs/LEIS.md:80,82` · `app/docs/PROMPTS.md:1110,3715,3718`

5. **Fechar dinheiro, Gestão, lista e cobertura.** No C9 da fixture at

[truncado em 20000 de 25186 caracteres]

## 13/12 22:26 · sessao 0223adebedaf · - · - · origem=Ronald (tmux)

**Backfill.** `ato_do_dia` fornece o plano nativo e omite `agora` na prévia interna. A comparação usa `carga_da_tarefa`, `tarefa_do_dia`, `porta_da_tarefa` e `reabrir_credor_de_pergunta_viva(executar=False, agora=AGORA)`. Limbo e guarda são classes separadas, pois o comando retira ambas da execução. O resultado depois da reabertura fica [nao verificado]. `app/chamados/management/commands/backfill_fio_morto_e4b.py:85`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:438`, `app/chamados/services/tarefa_do_dia.py:1185`, `app/chamados/services/tarefa_do_dia.py:1235`, `app/chamados/services/tarefa_do_dia.py:1240`, `app/chamados/services/disputa_emissao.py:1961`.

**RAIZ K9.** `_recusa_do_dia` com o relógio fixo e `competencia_fechada_para_celula(fontes=True)` medem a interseção de declaração aceita e dia protegido, com TXT, holerite ou ambos. O bloqueio até hoje ocorre antes da leitura da célula existente. A persistência da folga e os efeitos nos demais dias ficam [nao verificado]. `app/ponto/services/declarar_dia.py:98`, `app/folha/export.py:709`, `app/ponto/portas/celula.py:334`, `app/escala/folgas.py:318`.

**RAIZ b/e.** `_dia_do_fato`, `_viva_em_competencia_aberta` e `fato_do_marco_no_espelho` sobre a célula exata medem as elegíveis com FK nula. A prova ausente é o discriminante de b. A prova presente dá a elegibilidade estrita de e. Custódia do destino e gravação efetiva ficam [nao verificado]. `app/chamados/services/fio.py:1971`, `app/chamados/reconciliador.py:942`, `app/chamados/juizes.py:1039`, `app/chamados/rejuncao.py:142`, `app/chamados/services/fio.py:1236`.

**RAIZ d.** `_fatos_das_perguntas(com_fio=True)` carrega em lote `validavel_no_fio`. `entrega_que_barra_a_validacao` dá a recusa K6 onde a porta a aplica. O aceite de folga segue antes por outra porta. A paridade integral do POST e a releitura sob trava ficam [nao verificado]. `app/chamados/services/tarefa_do_dia.py:387`, `app/chamados/services/tarefa_do_dia.py:482`, `app/chamados/services/validacao.py:219`, `app/chamados/services/validacao.py:758`, `app/chamados/services/validacao.py:801`.

## 13/12 22:26 · sessao 9ec32736407c · - · - · origem=Ronald (tmux)

**HJ-093.** O fechamento em lote usa `recalcular_fechamento_mes(..., somente_leitura=True, retornar_objeto=True, propagar_falha=True, agora=agora)`, a mesma porta de `fechamento_lido`. O universo vem de `Justificativa` aprovada pelo dia do turno. `CargaDaJanela` alimenta `grade_da_celula` e `_justificado_lavrado` separa a comprovação pela ata. A grade fornece o realizado bruto de todos os turnos, e `por_dia_da_grade` fornece o abono que o fechamento soma. O comparador usa `max(0, previsto − realizado)` e `max(0, realizado − previsto)` do corte referido. `minutos_de_falta_por_dia` comprova desconto decidido. `coletar_furos` comprova falta do motor com o teto. `dias_na_janela` mais `minutos_fora_do_dia` fornecem a pendência de HE. `acima_do_limite` decide a responsabilidade do admin quando essa é a comparação. `app/ponto/services/fechamento.py:627`, `:871`, `:1114`, `:1136`, `:1303`, `:2104`, `app/ponto/turnos.py:690`, `:3304`, `app/escala/services/leitor_celula.py:127`, `:487`, `app/ponto/services/dia_pago.py:399`, `app/docs/CORTES.md:574`, `app/folha/export.py:125`, `app/ponto/services/he_pendente_lavrado.py:56`, `:74`, `app/ponto/portas/he.py:297`.

Atribuição de DSR exige observar a execução do motor por semana em `if dsr_ok`, após o juiz formar `dias_obrigatorios` e `faltas_injustificadas`. Os campos públicos do fechamento são somas mensais e a falta decidida pode ter origem independente da justificativa. O recorte de outubro a dezembro não entra na guarda temporária, que contém setembro. Dinheiro já exportado fica [nao verificado]. `app/ponto/motor_calculo_v2.py:2893`, `:2922`, `:2946`, `app/ponto/services/fechamento.py:39`, `:1347`.

**API-RETIDOS-ROTULO.** O universo é `classificar_export(empresa, mes, ano)` com os fechamentos gravados. O resultado é a interseção entre `status == 'fora'`, que a API contabiliza, e `_balde(item) == 'modulo_proprio'`, a ressalva da Folha. Reconciliar a contagem com `detalhe['bloqueios']` do snapshot mais recente pelos motivos de `FORA_DA_CONTA`. O snapshot contém contagens agregadas e exemplos, de modo que a identidade histórica do conjunto fica [nao verificado]. A unidade é colaborador-competência, sem data de retenção para rescisão. `app/folha/export.py:876`, `app/api/views_mensageria.py:211`, `:258`, `:283`, `app/folha/retrato_folha.py:35`, `:124`, `app/inteligencia/calculadores.py:208`, `app/inteligencia/models.py:103`.

## 13/12 22:25 · sessao e53fd34e57b4 · - · - · origem=Ronald (tmux)

- **HJ-091.** `vincular_ausencias_ferias(aplicar=False)` devolve pares candidatos e recusas por ausência. `ferias_espelho_x_agendamento()` devolve ausências sem origem válida e dias sem ausência aprovada. Os dois leem a foto atual. A sequência histórica exige identidade da ausência, FK, dia e trilha de saída e volta. A criação registra esses campos e a correção administrativa registra as datas antes e depois. A remarcação comum e a exclusão deixam lacunas nessa prova. Sem a sequência completa, o total histórico fica [nao verificado]. `app/ponto/services/ausencia.py:584`, `app/ponto/services/ausencia.py:1398`, `app/ponto/services/ausencia.py:1451`, `app/ponto/services/ausencia.py:1640`, `app/ferias/services.py:135`, `app/ferias/views.py:538`, `app/ferias/views.py:741`.
- **FRAC5.** `_fracoes_do_periodo` entrega todas as frações vivas do período aquisitivo, incluindo irmãs fora da competência. `violacoes_de_fracionamento` devolve `caput` e `par1` independentemente. `ferias_na_janela` fornece as frações que tocam o recorte. `AgendamentoFerias.clean` testa a duração depois de caput e par1. Quando uma dessas guardas encerra o julgamento, a duração daquele agendamento fica [nao verificado]. Mínimo de 5 é uma comparação com o corte, cuja implementação ficou reservada. `app/ferias/situacao.py:115`, `app/ferias/models.py:264`, `app/ferias/models.py:357`, `app/ferias/services.py:49`, `app/docs/CORTES.md:544`.

## 13/12 22:21 · sessao 6b654438b195 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: medir colabs distintos e conferir o TXT vigente; corrigir o rótulo da API | onde: app/api/views_mensageria.py:301

Li a cópia no diretório `bfe07657d53808609569a4aaada135407871299a`. A identidade Git do conteúdo e o estado das obras nas outras cópias ficam [nao verificado]. Os números de produção abaixo vêm do anexo. **Dinheiro errado já exportado fica [nao verificado] nos oito itens.** Para os casos de dinheiro, a prova é o valor por matrícula e rubrica no `conteudo` do TXT vigente, confrontado com a regra aplicada aos fatos do período. O hash identifica o arquivo e o TXT registra o que saiu. O pagamento no Domínio é outra evidência. `app/folha/models.py:75`, `app/folha/export.py:668`, `app/folha/export.py:838`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:40`

A régua de decisão é **10 colaboradores distintos efetivamente afetados**, deduplicados entre empresas e competências. Abaixo disso, se a conferência do exportado der zero, o encaminhamento é cadastro, aviso ou lista. A L-113 e os cortes posteriores distinguem exportada de guardada. Neste laudo, os dois tipos de competência entram só para conferência e eventual pauta do DP, conforme o recorte solicitado. `CLAUDE.md:29`, `app/docs/LEIS.md:127`, `app/docs/LEIS.md:160`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:25`

## 1. HJ-093 — TEXTO/AVISO hoje. A classe de cálculo aguarda medida

- **Já faz.** O168 está implementada. Resposta com texto e instante, sem veredito, fica com o admin. O cartão oferece recusa com motivo obrigatório e a porta devolve a pergunta para correção do colaborador. `isento_ponto` é ato de cadastro do DP. A aprovação de `esqueci_saida` sem saída informada pode gravar a justificativa sem gerar uma saída. A grade marca a justificativa, o cartório dispensa os marcos na ata e o espelho lê o realizado da jornada. No anexo, col1004 tem 0 realizado, três marcos dispensados e JUST 3331 sem saída informada nem batida gerada. A menção a 18:59, por si, deixa a origem desse horário [nao verificado]. `app/docs/RELATO-ARQUIVO.md:46327`, `x1_linhas_backlog.md:4`, `app/chamados/models.py:2022`, `app/chamados/models.py:2048`, `app/templates/chamados/partials/_pergunta_card.html:127`, `app/chamados/services/validacao.py:955`, `app/colaboradores/views.py:171`, `app/ponto/services/justificativa.py:200`, `app/ponto/services/justificativa.py:226`, `app/ponto/services/cartorio.py:851`, `app/ponto/services/espelho.py:804`
- **Corte e lei.** A triagem pediu registro e medida. Para a pergunta, O168-JUIZ-DO-VEREDITO substituiu o critério cru de `respondida_em`, e L-130 exige instante **e** texto. Para dinheiro, o corte posterior manda pagar `max(0, previsto − todo o trabalho do dia)`, encaminhar o excedente à porta de HE e preservar falta e DSR. Esse corte de cálculo **ainda diverge do código**. O fechamento injeta um conjunto de datas justificadas. No ramo com previsto, o motor abona o previsto inteiro dos dias justificados sem trabalho e deixa de abonar por essa via os dias com trabalho. `por_dia_da_grade` tem a conta do saldo para `tipo_dia='ausencia'`. O corte pede um número comum para justificativa, inclusive quando houve trabalho parcial. `app/docs/PROMPTS.md:2238`, `app/docs/CORTES.md:532`, `app/docs/LEIS.md:153`, `app/docs/CORTES.md:574`, `app/ponto/services/fechamento.py:871`, `app/ponto/motor_calculo_v2.py:2888`, `app/ponto/services/dia_pago.py:399`
- **Quanto.** A sonda anexada dá **45 células candidatas** de 08 a 11/2026. Em ordem decrescente, **9 células/9 colabs, 23/21, 3/2 e 10/5**. É um teto de triagem, com um caso nominal confirmado. A sonda que decide deve cruzar `CelulaDia.ata`, `_justificado_lavrado` e a `Justificativa` aprovada do turno, incluir também dias com realizado positivo, obter a grade por `grade_da_celula` e o cálculo por `fechamento_lido`, e comparar saldo, falta, DSR e porta de HE. Deduplicar `(colab,dia)` e depois `colab` só nas diferenças confirmadas. Esse total e o delta no TXT entregue ficam [nao verificado]. `app/docs/RELATO-ARQUIVO.md:46327`, `app/escala/models.py:1975`, `app/escala/services/leitor_celula.py:127`, `app/escala/services/leitor_celula.py:487`, `app/ponto/services/fechamento.py:2104`, `app/docs/CORTES.md:574`
- **Menor diff e prova.** Para o caso nominal, usar o cartão existente e a lista do DP para a justificativa e eventual isenção. Para um aviso na Central, o recorte é a aprovação individual e em lote como escritoras e a Central como leitora. Exibir “justificativa aprovada” e “saída registrada” conforme as duas gravações. **RED:** aprovada sem `saida_informada` → aviso de saída sem registro, com aprovação visível. **Mutante:** usar `status='aprovada'` para afirmar que existe saída. Arquivos desse aviso: `app/ponto/services/justificativa.py` e `app/ponto/views.py`. Se a medida justificar obra de cálculo, os pontos apurados são alimentação do fechamento e espelho, `MotorBase.calcular_mes`, `por_dia_da_grade`, `DiaPago` e gerador do TXT. **REDs do corte:** previsto 480 e realizado 0/180/510 → abono 480/300/0, com 30 na porta de HE no terceiro caso e zero falta ou DSR perdido a mais nos três. **Mutantes:** exigir saída informada, zerar abono ao primeiro par, transformar excedente em abono e remover a proteção de falta/DSR, respectivamente. Um diff completo dessa obra permanece [nao verificado]. Ela cruza `motor_calculo_v2.py` da PAR-PELO-TURNO, e editar o lote de justificativas cruza `ponto/views.py`, que também contém o lote de ausências do DP. `app/ponto/views.py:1815`, `app/ponto/views.py:1842`, `app/ponto/views.py:2439`, `app/ponto/services/justificativa.py:153`, `app/ponto/services/espelho.py:1148`, `app/ponto/motor_calculo_v2.py:2893`, `app/ponto/services/fechamento.py:1425`, `app/folha/export.py:843`, `app/docs/CORTES.md:574`, `app/docs/CORTES.md:675`

## 2. API-RETIDOS-ROTULO — TEXTO/AVISO

- **Já faz e onde falha.** O juiz do TXT classifica rescisão como `fora` e a encaminha ao módulo próprio. A API conta todos os `fora` em `retidos` no caminho ao vivo, usa `denominador − numerador` no snapshot individual e repete a mesma semântica no panorama de frota. O operador da API vê o rótulo errado. O copiloto já separa rescisões em ressalvas e informa `travam_de_fato`. A Folha também exclui a rescisão do balde de bloqueados. O corte do rótulo segue pendente nos três retornos da API. `app/folha/export.py:970`, `app/api/views_mensageria.py:219`, `app/api/views_mensageria.py:265`, `app/api/views_mensageria.py:283`, `mensageria/nucleo/ferramentas.py:1243`, `mensageria/nucleo/ferramentas.py:1286`, `app/folha/retrato_folha.py:35`, `app/docs/RELATO-ARQUIVO.md:46349`
- **Quanto e lei.** Por empresa e competência, contar IDs distintos de `classificar_export` cujo motivo cai em `FORA_DA_CONTA`. Esse é o número de pessoas que o rótulo chama indevidamente de retidas. Reconciliar com `detalhe.bloqueios` nos snapshots. Dias de retenção efetiva vêm de `dias_que_seguram`; rescisão é uma ocorrência por colab-competência para esta sonda. O número de pessoas do desvio fica [nao verificado]. L-002 e a LEI-AKITA 8 mandam consumir a mesma autoridade e dar à conta o seu rótulo. A mudança pode ficar toda na resposta HTTP, fora da classificação e dos valores do TXT. `app/folha/export.py:981`, `app/inteligencia/calculadores.py:208`, `app/folha/fora_da_folha.py:129`, `app/docs/LEIS.md:60`, `CLAUDE.md:29`, `app/folha/export.py:826`
- **Menor diff, censo e RED.** Alterar `app/api/views_mensageria.py` nos três retornos para publicar `fora_do_txt` e `retidos_de_fato`, usando os motivos que a Folha já reconhece como ressalva. A proposta mantém `retidos` como campo legado durante a transição, pois consumidores externos ficam [nao verificado]. No repositório, os escritores/fonte são `classificar_export`, o calculador de prontidão e a gravação de `MetricaSnapshot`. Os leitores diretos são a rota, seus dois métodos no cliente de mensageria e o agregador do copiloto, que lê os motivos. **RED:** 1 entra, 1 rescisão, 1 furo → 2 fora, 1 retido, nas três respostas, inclusive no total da frota. **Mutante:** usar `denominador − numerador` para `retidos_de_fato`. O diff fica na API e no teste de contrato da rota. `app/api/urls.py:21`, `app/api/views_mensageria.py:225`, `app/api/views_mensageria.py:272`, `app/api/views_mensageria.py:301`, `app/folha/export.py:981`, `app/folha/retrato_folha.py:35`, `app/inteligencia/calculadores.py:224`, `app/inteligencia/metricas.py:47`, `mensageria/nucleo/core_client.py:123`, `mensageria/nucleo/core_client.py:137`, `mensageria/nucleo/ferramentas.py:1239`, `app/api/tests/test_contract_mensageria_le_o_juiz.py:30`

## 3. FERIADO-RUBRICA-DO-FLAG-CORRENTE — FECHA SEM OBRA para o flag no recorte medido

- **Já faz.** No endereço antigo do backlog, `fechamento.py:949` hoje entrega o calendário ao motor. A escolha da rubrica aparece em `particionar_ft` e na alimentação das rubricas por dia. O predicado `feriado_vira_folga` ainda lê o flag vigente **do vínculo que responde pelo dia**. O DNA congela vínculo, tipo, marcos e jornada, sem gravar esse flag ou o motivo daquele `trabalha=False`. O espelho pode, portanto, ler o `trabalha` gravado enquanto o fechamento consulta a razão da folga no vínculo. O DP recebe a classificação em horas de feriado ou folga trabalhada. O registro antigo descrevia uma dependência real e apontava para um sítio que mudou. `app/ponto/services/fechamento.py:935`, `app/ponto/services/fechamento.py:1195`, `app/ponto/calculador/regras.py:398`, `app/ponto/calculador/alimentacao.py:611`, `app/escala/models.py:1233`, `app/escala/models.py:1512`, `app/ponto/management/commands/gerar_celulas.py:104`
- **Quanto e lei.** O x1 traz **0 de 31 colab-competências** movidas pelo flag e **1 colab-competência**, col940 em 09/2026, pelo fallback de previsto. Número de dias, valor e presença no TXT ficam [nao verificado]. Para atualizar, isolar dois deltas com os mesmos pares e calendário: variar a leitura do flag em `particionar_ft` e `rubricas_por_dia` mantendo o previsto fixo, depois comparar o caminho sem célula de `eh_dia_trabalho` mantendo a classificação do feriado fixa. Contar dias e IDs distintos cujo evento produzido por `eventos_do_fechamento_da_competencia` muda, e conferir o TXT vigente. L-020 e L-086 respondem pela soberania do dia e pela dobra fora da escala. O corte de 21/11 mudou o **nascimento** do flag, com prioridade ao cargo administrativo; ele não resolve qual evidência histórica distingue uma folga comum de uma por feriado. O corte específico dessa lacuna fica [nao verificado] em x2. `x1_linhas_backlog.md:5`, `app/escala/models.py:1235`, `app/escala/models.py:1391`, `app/ponto/calculador/regras.py:424`, `app/ponto/calculador/alimentacao.py:611`, `app/folha/export.py:388`, `app/docs/LEIS.md:71`, `app/docs/LEIS.md:120`, `app/docs/PROMPTS.md:2734`, `app/escala/models.py:1033`
- **Origem e cruzamento.** Cadastro pela porta do DP atende o flag corrente. Para col940, o menor encaminhamento é lista da decisão G com os dois resultados. Uma eventual mudança na rubrica cruza `ponto/calculador/` da PAR-PELO-TURNO. A escolha do município usa o posto do vínculo do dia, ponto de contato com TROCA-DE-POSTO-SEM-VINCULO. O tratamento de horas órfãs no mesmo fechamento é vizinho da O143 e fica fora desse diff. `app/colaboradores/services/vinculo.py:867`, `app/escala/models.py:1524`, `app/ponto/services/fechamento.py:979`, `app/ponto/calculador/regras.py:424`

## 4. BACKFILL-ATO-DO-DIA-REABRIR — TEXTO/AVISO até medir a divergência

- **Já faz.** `ato_do_dia` lê `tarefa_do_dia` com `agora`, mas inclui `reabrir_credor` por uma consulta paralela à porta de reabertura. A seleção suplementar, o plano e a execução omitem `agora` nessa porta. A tarefa usa C6 no relógio da carga e só publica `porta_app` quando a pergunta está em `pendentes_app` e tem ação de responder. O operador pode ver um ato proposto sob um critério diferente da tarefa que o colaborador vê. Se a porta executa, reabre a âncora ou anexa a recusa; limbo e competência protegida têm tratamento explícito. O achado segue presente, e o corte específico de quando a porta do app dispensa reabrir fica [nao verificado] em x2. `x1_linhas_backlog.md:3`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:85`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:219`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:281`, `app/chamados/services/tarefa_do_dia.py:667`, `app/chamados/services/tarefa_do_dia.py:814`, `app/chamados/services/disputa_emissao.py:1980`, `app/chamados/services/disputa_emissao.py:2011`
- **Quanto, origem e prova.** Fixar um `agora` na borda. Para cada `(empresa,comp,colab,dia,pergunta)`, comparar `ato_do_dia`, `porta_da_tarefa(tarefa_do_dia(...))` e `reabrir_credor_de_pergunta_viva(executar=False, agora=agora)`. Contar separadamente troca de decisão por relógio, pergunta com resposta acionável no app e recusas por limbo/guarda. O número que decide é o de colabs distintos com decisão divergente. Usar as portas de consulta diretamente: o `DRY` completo do comando pode executar atos e depois fazer rollback. O menor diff agora é explicitar a origem do plano no relatório do próprio comando. Se a divergência pedir cura, a primeira mudança é propagar o mesmo `agora` nos três pontos, preservando o corte de guarda. L-128, L-130 e L-002 sustentam relógio de borda, resposta composta e leitura da autoridade. `app/chamados/management/commands/backfill_fio_morto_e4b.py:380`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:438`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:539`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:606`, `app/docs/LEIS.md:60`, `app/docs/LEIS.md:152`, `app/docs/LEIS.md:153`
- **Censo e RED.** Para o aviso, alterar só `app/chamados/management/commands/backfill_fio_morto_e4b.py`. Os leitores do ato são a seleção suplementar, o plano, a releitura sob trava e o despacho. O escritor é `disputa_emissao`, chamado também no S143; a API de pendências lê `consulta_do_app`. **REDs:** um evento posterior a `agora` não altera o plano daquele instante; uma pergunta que oferece resposta no app e tem credor terminal aparece com as duas informações no relatório; limbo ou competência protegida sai com o motivo da recusa. **Mutantes:** omitir `agora` na reconsulta, ocultar `porta_app` e converter recusa em ato executável. O aviso não precisa editar os arquivos das obras em curso listadas no pedido. `app/chamados/management/commands/backfill_fio_morto_e4b.py:281`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:438`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:523`, `app/chamados/services/disputa_emissao.py:2021`, `app/chamados/services/disputa_emissao.py:2175`, `app/api/views.py:2485`

## 5. RAIZ-DA-DISPUTA-FILA — TEXTO/AVISO com seis classes medidas à parte

O anexo confirma o registro ao pouso da RAIZ. O laudo literal dos seis subcortes fica [nao verificado]. Na cópia, há diferenças entre as referências antigas e as portas atuais. `x1_linhas_backlog.md:6`, `app/docs/RELATO-ARQUIVO.md:58993`, `app/escala/folgas.py:318`, `app/chamados/reconciliador.py:1669`

| Ponto | O que a cópia faz e o que chega à pessoa | Origem, RED e mutante |
|---|---|---|
| **K9** | `respeitar_k9` saiu da assinatura. A declaração faz a checagem de precedência, grava `FolgaDia` e tenta relavrar. O admin pode receber a ação “folga” junto ao aviso de que a célula foi barrada. O Plano usa o ramo próprio de edição confirmada. `app/ponto/services/declarar_dia.py:98`, `app/ponto/services/declarar_dia.py:188`, `app/escala/folgas.py:318`, `app/escala/folgas.py:353`, `app/escala/views_plano_folgas.py:172` | Para o aviso, espelhar o resultado da guarda na declaração. Se o corte for recusar o ato inteiro, pôr a guarda antes do primeiro escritor, lendo a autoridade K9, que cobre TXT ou holerite publicado. **RED:** dia fechado por apenas uma das duas vias → recusa explícita e zero foto criada, sob esse corte. **Mutante:** verificar só TXT. A recusa integral como corte deste item fica [nao verificado]. `app/docs/CORTES.md:435`, `app/folha/export.py:705`, `app/ponto/services/declarar_dia.py:191` |
| **(a) Reversão antiga** | O operador recebe `arquivo sem comprovacao de escrita na ida` quando falta `gravada=True`. Mesmo com o carimbo, a data gravada precisa coincidir com `novo`. A reversão válida passa pela porta de rechavear. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:442`, `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:532`, `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:559` | Manter a recusa e esclarecer o requisito no help do comando. **RED:** arquivo legado com `novo` coincidente, sem evidência de execução → recusa. **Mutante:** aceitar pela coincidência de data. A regra para converter um legado que tenha prova independente fica [nao verificado]. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:185`, `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:532` |
| **(b) Religação** | A rejunção exige dia exato, marco comprovado, alcance e vida. O reaponte com religação exige dia exato, alcance e vida, sem a mesma prova explícita do marco nesse passo. Ambos persistem pela mesma costura com lavra e trilha. `app/chamados/rejuncao.py:142`, `app/chamados/services/fio.py:1236`, `app/chamados/services/fio.py:1088` | Medir primeiro o caso discriminante: pergunta viva, dia exato, célula presente e marco sem prova. **RED proposto, se prevalecer a guarda estrita:** ambas as portas deixam a FK vazia. **Mutante:** suprimir `fato_do_marco_no_espelho`. O predicado comum escolhido pelo aval fica [nao verificado]. `app/chamados/rejuncao.py:146`, `app/chamados/services/fio.py:1241` |
| **(c) Contador** | O consumidor soma a rejunção de **chamados** em `rejuntados`. Chama logo depois a rejunção de **perguntas**, que grava a costura mas não devolve contagem. O operador pode ter religação com trilha e zero no contador de chamados. `app/chamados/reconciliador.py:1671`, `app/chamados/rejuncao.py:119`, `app/chamados/rejuncao.py:151`, `app/chamados/services/fio.py:1101` | O menor texto explicita a unidade atual. Para contar perguntas, devolver o número de gravações da própria porta. **RED:** 0 chamados e 1 pergunta religada → 0 chamados e 1 pergunta, com zero novas religações na repetição. **Mutante:** contar candidatas em vez de costuras persistidas. `CLAUDE.md:29`, `app/chamados/reconciliador.py:1671`, `app/chamados/rejuncao.py:142` |
| **(d) Validável** | `validavel_no_fio` é um sinal de oferta obtido com âncora, passivo, resposta e disputa listada. A porta de valide/recuse relê estado sob trava e pode devolver, por exemplo, “mudou de cartão”, “aguardando resposta” ou uma recusa pela entrega da competência. A oferta e a autorização final são perguntas observáveis separadamente. `app/chamados/services/tarefa_do_dia.py:457`, `app/chamados/services/validacao.py:762`, `app/chamados/services/validacao.py:804` | LU-22 remete à mesma autoridade do fio. Medir ofertas cujo POST já seria recusado **no mesmo estado**, e manter a releitura sob trava para corridas. **RED:** resposta e âncora estáveis, competência já entregue → nenhuma oferta executável e recusa na porta, se essa for a paridade cortada. **Mutante:** omitir a guarda de entrega na oferta. A paridade exata exigida pelo subcorte fica [nao verificado]. `app/docs/CORTES.md:572`, `app/chamados/services/validacao.py:804` |
| **(e) FK nula** | O nascimento tenta a célula do dia do fato. A FK admite `NULL`. Se a célula falta, a pergunta pode aguardar o evento para religação. O produtor do evento usa FK ou o par colab-dia quando consegue resolver a célula. O trecho antigo de `models.py:3302` hoje trata da trava de identidade. `app/chamados/models.py:2931`, `app/chamados/models.py:3295`, `app/chamados/models.py:3438`, `app/chamados/models.py:3905`, `app/chamados/rejuncao.py:133` | Medir apenas FK nula **com célula já disponível e elegível**. **RED:*

[truncado em 20000 de 28628 caracteres]

## 13/12 22:19 · sessao 92705e47765c · O143 · construtor · origem=Code

RESUMO: achado | proximo: Code rodar RED-CERTO e a suíte, depois Opus verificar | onde: app/escala/management/commands/lavrar_previsto_cego.py:52

- **K1.** A segunda escrita grava a C14 e `calculado_em=timezone.now()` no mesmo `update`. O filtro usa o carimbo da primeira escrita desta lavra, e o encaminhamento ao DP só ocorre se o `update` atingir a linha. `ultimo_lavrado()` usa o carimbo para ordenar snapshots e publicar `medido_em`, lido pela lista e pela mensageria. `app/escala/management/commands/lavrar_previsto_cego.py:51` · `app/escala/services/previsto_cego.py:286` · `app/escala/services/previsto_cego.py:292` · `app/escala/services/cadastro_realidade.py:719` · `app/api/views_mensageria.py:647`
- **K2.** As asserções de um dia e nenhuma pauta voltaram ao teste da falha da porta, junto da asserção da lista nominal acrescentada na c3. O anexo registra o `KeyError` quando o teste do autor chegava à asserção deslocada. A comparação por AST com a base anterior à c3 confirmou a origem das duas linhas. Entre a c3 e a c4, os outros 32 métodos existentes ficaram idênticos por AST. `app/escala/tests/test_o143_batida_sem_vinculo.py:359` · `app/escala/tests/test_o143_batida_sem_vinculo.py:469`

**RED local com dublês em memória**

- **Carimbo.** O teste passou na c4. Na base c3 e no mutante K1, o snapshot ficou em `16:00:00` e o teste esperava `16:00:01`. O detector do selo também encontrou o campo na c4 e acusou sua ausência na base, ao inspecionar o `update` do comando. `app/escala/tests/test_o143_batida_sem_vinculo.py:388` · `app/ponto/tests/test_carimbo_acompanha_a_escrita.py:160`
- **Guarda.** O teste passou na base c3, que já tem a guarda, e na c4. Sem o filtro pelo carimbo, a primeira lavra sobrescreveu o detalhe da outra e criou uma pauta. `app/escala/tests/test_o143_batida_sem_vinculo.py:412`
- Os dois arquivos compilaram em memória, `git diff --check` passou e o teste da falha da porta passou com dublês. Execução com ORM e banco, selo integral e suíte Django **[nao verificado]**. `app/escala/management/commands/lavrar_previsto_cego.py:34` · `app/escala/tests/test_o143_batida_sem_vinculo.py:359` · `app/ponto/tests/test_carimbo_acompanha_a_escrita.py:142`

Os patches G1, G2, G3 e G4 da c3 e os dois abaixo passaram em `git apply --check` na raiz da cópia. `app/escala/management/commands/lavrar_previsto_cego.py:49` · `app/escala/services/cadastro_realidade.py:1232` · `app/chamados/services/fabrica_da_celula.py:319` · `app/escala/services/previsto_cego.py:290`

**Mutante K1 — remove o carimbo da segunda escrita**

```diff
--- a/app/escala/management/commands/lavrar_previsto_cego.py
+++ b/app/escala/management/commands/lavrar_previsto_cego.py
@@ -49,6 +49,6 @@
         nominal = medir_batida_sem_vinculo(hoje, agora=agora)
         # Outra lavra pode ter atualizado a C3 enquanto esta media a C14.
         completou = MetricaSnapshot.objects.filter(pk=snapshot.pk, calculado_em=snapshot.calculado_em).update(
-            detalhe=dict(d, batida_sem_vinculo=nominal), calculado_em=timezone.now())
+            detalhe=dict(d, batida_sem_vinculo=nominal))
         pautas = _encaminhar_ao_dp(nominal['lista'], hoje, aplicar=True) if completou else 0
         self.stdout.write(self.style.SUCCESS(
```

**Mutante da guarda — remove o filtro pelo carimbo da primeira escrita**

```diff
--- a/app/escala/management/commands/lavrar_previsto_cego.py
+++ b/app/escala/management/commands/lavrar_previsto_cego.py
@@ -48,7 +48,7 @@
                       'valor': None, 'detalhe': d})
         nominal = medir_batida_sem_vinculo(hoje, agora=agora)
         # Outra lavra pode ter atualizado a C3 enquanto esta media a C14.
-        completou = MetricaSnapshot.objects.filter(pk=snapshot.pk, calculado_em=snapshot.calculado_em).update(
+        completou = MetricaSnapshot.objects.filter(pk=snapshot.pk).update(
             detalhe=dict(d, batida_sem_vinculo=nominal), calculado_em=timezone.now())
         pautas = _encaminhar_ao_dp(nominal['lista'], hoje, aplicar=True) if completou else 0
         self.stdout.write(self.style.SUCCESS(
```

## 13/12 22:19 · sessao d7737d90ee5c · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: medir colaboradores e dias afetados e conferir o TXT entregue | onde: app/ponto/services/fechamento.py:1954

## FILA-LIVRE

Leitura da cópia identificada pelo diretório `bfe07657d53808609569a4aaada135407871299a`. A confirmação independente do commit fica [nao verificado]. Os casos RED e os mutantes abaixo são especificações de teste. A execução fica [nao verificado].

O número de entrada é **colaboradores distintos com efeito demonstrado**, acompanhado dos pares **colaborador e dia**. Abaixo de 10, com ausência de dinheiro errado já exportado confirmada, a saída é cadastro, aviso ou lista ao DP. Onde a contagem falta, o veredito indica a saída disponível hoje. Para verificar dinheiro, a sonda deve obter o TXT entregue por `competencia_entregue(registro=True)` e comparar as rubricas do colaborador com o devido pela regra. `txt_vigente_x_gravado` detecta divergência entre o TXT e o gravado atual. Um delta ainda precisa de atribuição ao item. `CLAUDE.md:233–238`, `app/docs/LEIS.md:138`, `app/folha/export.py:668–706`, `app/folha/export.py:743–787`.

### 1. COPIAR-TIPO-PERDE-HORARIO — FECHA SEM OBRA própria

- **Hoje.** O operador com `editar_escalas` confirma a cópia da variante e recebe “copiada. Edite-a.”. `copiar_tipo` cria um tipo editável com o mesmo pai por uma lista manual que omite `horarios_por_dia` e os blocos. `derivar_tipo` clona o registro e os blocos. Se a cópia vier a ser usada em um vínculo, o colaborador vê os marcos da célula quando existem e, na falta deles, os do tipo associado. O defeito da duplicação persiste. O x2 deixa o corte literal próprio [nao verificado]. `app/templates/escala/tipos_lista.html:125–132`, `app/escala/views.py:153–165`, `app/escala/services/cadastro_tipo.py:391–412`, `app/escala/services/cadastro_tipo.py:425–449`, `app/escala/models.py:1237–1272`, `app/escala/views.py:43–66`.
- **Medida.** O dado traz **11 cópias e 0 colaboradores com perda provada**. Dias afetados e dinheiro errado já exportado [nao verificado]. A sonda que falta é parear origem e cópia com lastro do ato, selecionar o vínculo efetivo em cada data e comparar `eh_dia_trabalho`, `marcos_do_dia` e `pausas_do_dia` com o DNA gravado. Contar os colaboradores e dias com perda, distinguindo cópias sem uso e divergências introduzidas depois. **10 colaboradores com perda ou dinheiro errado exportado provado** mudam a decisão de entrada. `app/docs/BACKLOG.md:827`, `app/escala/alimentacao.py:227–240`, `app/escala/models.py:305–320`, `app/escala/models.py:335–351`, `app/escala/models.py:944–995`, `app/ponto/management/commands/gerar_celulas.py:73–103`.
- **Origem, censo e selo se o complemento voltar.** Um aviso na duplicação é a saída imediata. A cura do escritor é `copiar_tipo` usar `derivar_tipo` em transação, preservando nome, código automático, pai e atributos de catálogo. Escritores do recorte em `app/escala/services/cadastro_tipo.py:267–309`, `:376–412`, `:425–449` e `app/escala/models.py:891–927`. Entradas e leitores diretos em `app/escala/views.py:153–165`, `app/escala/services/escala_auto_executor.py:61–84`, `app/escala/admin.py:19–28`, `app/escala/views_wizard.py:65–92` e `app/escala/models.py:436–468`, `:495–517`. Diff de negócio em `cadastro_tipo.py`, com selo junto a `app/escala/tests/test_intervalo_piso_art71_cadastro.py:344`. RED pela rota com domingo `07:00–11:00` e dois blocos deve gerar mapa igual e blocos com PKs novas, mantendo a origem. Mutantes omitem o mapa, omitem os blocos ou deixam a cópia persistir após falha de um bloco. A fonte única e o escritor canônico respondem ao defeito. O motor e `ponto/calculador/` são consumidores dos marcos. O diff proposto fica na porta de cópia. `CLAUDE.md:11–27`, `app/docs/LEIS.md:65`, `app/docs/BACKLOG.md:827`, `app/ponto/motor_calculo_v2.py:3681–3686`, `app/ponto/calculador/alimentacao.py:180–218`.

### 2. TELA-6X1-NAO-MOSTRA-HORARIOS-POR-DIA — FECHA SEM OBRA para a chave canônica

- **Hoje.** O lápis da raiz editável e o da variante abrem o mesmo wizard. No 6x1 a etapa de horários exibe o padrão e a grade, inclusive **Dom**. Um registro sob a chave `"6"` preenche o domingo. O POST normal e o HTMX serializam a grade, e `salvar_tipo` grava o mapa. O DP recebe aviso se a edição encontrou dias já lavrados barrados. Para o colaborador, o horário aparece em dia de trabalho pela leitura dos marcos do vínculo. O comportamento descrito no backlog já está coberto no hash para `"6"`. Qual tela ou valor col89 tinha no incidente [nao verificado]. `app/docs/BACKLOG.md:826`, `app/templates/escala/tipos_lista.html:97–98`, `app/templates/escala/tipos_lista.html:125`, `app/escala/views_wizard.py:53–92`, `app/escala/views_wizard.py:98–125`, `app/templates/escala/wizard_tipo_escala.html:225–234`, `:264–280`, `:305–326`, `:438–486`, `app/escala/services/cadastro_tipo.py:267–269`, `app/escala/views.py:43–66`.
- **Origem, lei e medida.** Há um caso de cadastro reproduzível pela leitura: `"06"` passa pela conversão numérica da validação, enquanto a grade e `_override_do_dia` procuram `"6"`. Um teste do hash documenta o comportamento equivalente para `"01"`. A sonda deve abrir o tipo exato de col89, conferir ciclo, editabilidade e chaves, e comparar a grade com `marcos_do_dia` nos tipos 6x1, nos dias de trabalho de seus vínculos efetivos. Contar colaboradores e dias em que a declaração fica invisível. Ocorrência em produção, total e dinheiro errado exportado [nao verificado]. Se houver chave legada, a menor saída é lista de cadastro ao DP para confirmar a declaração. Normalizar automaticamente mudaria o horário que o juiz lê. L-001, L-002 e L-099 dão o caminho. O corte próprio da camada A em x2 [nao verificado]. `app/escala/models.py:231–238`, `:335–354`, `:676–711`, `app/escala/tests/test_hpd_art71.py:203–223`, `app/escala/alimentacao.py:240`, `app/docs/LEIS.md:59–60`, `:124`.
- **Verificação da tela.** O censo da ida e volta é lista → GET/preview/POST do wizard → `salvar_tipo` → `TipoEscala.save`; a leitura operacional segue `EscalaColaborador.marcos_do_dia`. Sem arquivo a alterar para `"6"`. Caso de confirmação: 6x1 editável com domingo `"6": {"hi":"07:00","hf":"11:00"}` abre preenchido e preserva o mapa ao salvar outro campo. Mutantes tiram `6x1` de `COM_GRADE_POR_DIA` ou descartam o mapa no POST. Há selo de ida e volta para sábado e selo de presença de `6x1` na lista. Um aviso eventual cabe no wizard. A edição existente alcança a regeneração e os consumidores do PAR, cujo código fica fora desse aviso. `app/escala/urls.py:25–29`, `app/escala/views_wizard.py:108`, `:231–266`, `app/escala/services/cadastro_tipo.py:309–330`, `app/escala/models.py:891–927`, `:1237–1272`, `app/escala/tests/test_smoke_clique_wizard_preview.py:201–224`, `app/escala/tests/test_w12x36_hpd.py:87–90`, `app/ponto/calculador/alimentacao.py:218`.

### 3. LISTA-DE-QUARENTENA — TEXTO/AVISO, lista bloqueada pelo núcleo

- **Hoje e corte.** O gestor arquiva e desarquiva **chamados** por prazo. O colaborador consulta seus arquivados. A fila e os badges leem o véu do chamado. Passe Livre ainda é uma flag e seu sinal pode silenciar chamados. A cópia carece da janela, da porta por período e de `colab_em_quarentena`; consequentemente, a lista do aval ainda carece de sua fonte. O corte das 10:3x substituiu o das 10:2x e exige lista de vigentes, contagem por janela e ação de levantar. A sobrevivência do contador **global** do placar no corte substituto [nao verificado]. A vaga de UI veda `ponto/`, onde ainda há um alerta que lê o véu diretamente. `app/chamados/urls.py:29–33`, `app/chamados/views_arquivar.py:24–89`, `:153–208`, `app/chamados/services/arquivo.py:141–205`, `app/chamados/services/painel.py:158–190`, `app/colaboradores/views.py:152–216`, `app/chamados/signals.py:286–324`, `app/docs/CORTES.md:506–508`, `app/docs/PROMPTS.md:1582–1583`, `:3289`, `app/ponto/management/commands/escalonar_chamados_supervisao.py:42–47`.
- **Medida e menor saída.** O ensaio raspado era de outra árvore, reprovada: **15 isentos, 15 janelas, 8 itens de 6 colaboradores, 7 perguntas retiradas da cobrança, TXT idêntico em 6 pares empresa e competência**. O total deste hash e dinheiro errado já exportado [nao verificado]. Com o núcleo disponível, fixar `agora`, confrontar IDs de `qs_na_fila` e `perguntas_do_app` com o juiz real e contar colaboradores distintos, dias pelo `dia_do_fato` e itens sem dia em coluna própria. O número que decide a lista é o de colaboradores cuja cobrança muda. Um aviso provisório pode apontar Passe Livre e Arquivo usando as funções existentes. A lista com contagem depende do juiz. `app/docs/RELATO-ARQUIVO.md:49220`, `:58554`, `app/chamados/services/painel.py:158`, `app/chamados/services/pergunta_no_app.py:45–67`, `app/chamados/juizes.py:90–103`, `app/docs/LEIS.md:59–65`, `:124`.
- **Censo e RED da UI após o núcleo.** As quatro bordas são rotas, `views_arquivar`, fragmento de arquivados e painel. Os escritores hoje são `silenciar` e `levantar` por chamado. A UI por período consumirá a porta única do núcleo. Se o total de placar for confirmado, entram os leitores do contexto e do refresh, o cache do painel e o escritor do cache de badges. No núcleo ainda há leitores de pílula, C19, alerta e disparo a migrar. A UI proposta cabe em `app/chamados/urls.py:29–33`, `app/chamados/views_arquivar.py:153–208`, `app/templates/chamados/partials/_busca_arquivados.html:1`, `app/templates/chamados/painel_gestao.html:85–99`, `:308–316`, `:422` e no selo de janela. Pontos do contador e do núcleo em `app/chamados/services/painel.py:50–93`, `:198–216`, `:291–299`, `app/core/context_processors.py:93`, `:150`, `:187`, `app/core/management/commands/lavrar_badge_navbar.py:88–93`, `app/chamados/services/verbos.py:30–51`, `app/chamados/services/tarefa_do_dia.py:233–237`, `app/chamados/services/disputa_emissao.py:685–702`, `app/ponto/management/commands/escalonar_chamados_supervisao.py:42–47`.
- **Casos do corte.** Janela fechada `[D,D+2]` inclui os dois limites e deixa item sem dia na fila, mutantes `<` e inclusão de sem-dia. Janela aberta inclui sem-dia, mutante exige data. Levantar devolve os itens pela porta, mutante limpa o silêncio gravado. Toque administrativo em D libera só D, mutante libera a janela. Isento sem trilha mostra “desde a admissão — flag sem trilha”, mutante omite o rótulo. Outro escopo recebe recusa, mutante remove o filtro de autorização. A data para religação ainda aparece como questão do núcleo, com solução no hash [nao verificado]. A fatia de UI fica em `chamados/`. `app/docs/CORTES.md:507–511`, `app/docs/RELATO-ARQUIVO.md:58554`, `app/chamados/views_arquivar.py:24–34`, `:52–62`, `:133–139`.

### 4. HJ-091-REJEITADA-SOBREVIVE-A-JANELA — TEXTO/AVISO ao DP

- **Hoje.** Uma ausência rejeitada vinculada à mesma FK impede a recriação enquanto D permanece na janela. A reedição remove os dias que saíram por FK, sem filtro de status. Se D volta, o espelhamento pode criar uma aprovada quando passam os demais vetos. A tela genérica atual recusa cancelar férias derivadas e remete o DP à gestão de férias. O painel identifica a origem e a janela. A sequência começa com uma rejeitada preexistente. O x2 registra o achado como preexistente e deixa a lei de sobrevivência em aberto. `app/ferias/services.py:711–746`, `app/ferias/models.py:444–449`, `app/ponto/services/ausencia.py:1364–1403`, `:1451–1461`, `:1058–1068`, `app/ponto/views.py:2957–2985`, `app/templates/ponto/partials/painel_ausencia.html:131–145`, `app/docs/RELATO-ARQUIVO.md:46090`.
- **Medida e origem.** Rodar em leitura `vincular_ausencias_ferias(aplicar=False)` para candidatas sem FK e `ferias_espelho_x_agendamento` para o estado atual. Para provar a perda, juntar trilha ou snapshots que mostrem **rejeição → saída de D → volta de D → aprovada**, pela mesma FK. A linha apagada pode faltar na foto atual. Contar colaboradores e dias com a sequência provada. Total, reflexo efetivo e dinheiro errado já exportado [nao verificado]. O número de entrada continua 10, ou prova de dinheiro exportado errado, e a decisão sobre a rejeição ainda requer corte pela L-117. O menor aviso ao DP lista as rejeitadas da própria FK que sairiam da janela proposta. `app/ponto/services/ausencia.py:1523–1530`, `:1599–1610`, `:1640–1669`, `app/ferias/services.py:135–165`, `app/ferias/views.py:544–550`, `app/folha/export.py:478–509`, `app/docs/LEIS.md:140`.
- **Censo e RED.** Para o aviso, as duas entradas são correção e remarcação em `app/ferias/views.py:471`, `:708`, com os formulários em `app/templates/ferias/_secao_colab.html:135`, `:152`. Leitores de estado do recorte em `app/ferias/models.py:431`, `app/ferias/services.py:135`, `app/ponto/services/ausencia.py:79`, `:1384`, `:1456`, `:1553` e no painel citado. Escritores atuais de criação, exclusão e vinculação em `app/ponto/services/ausencia.py:1389`, `:1398`, `:1451`, `:1498`, `:1599`, `:1694`, `:1721`. RED do aviso: FK A rejeitada em D, janela proposta exclui D, aviso identifica D antes da confirmação. Mutante filtra só aprovadas. Se o corte mandar preservar, mesmo caso com volta de D deve manter PK e rejeição, e FK B deve seguir sua própria decisão. Mutantes apagam a rejeitada ou a carregam entre FKs por colaborador e dia. Essa cura tocaria **LOST-UPDATE-AUSENCIA** nas duas limpezas por recorte. O aviso cabe em férias. `app/ponto/services/ausencia.py:1398–1403`, `:1451–1461`, `app/docs/BACKLOG.md:2665`.

### 5. FRAC5-FILA — TEXTO/AVISO e lista ao DP

- **Hoje e corte.** O texto aprovado já está em `agendar.html`. O juiz exige até três frações e, havendo frações, uma de pelo menos 14 dias. `[14,4]` passa. Agendamento individual, lote e intake passam pelo `clean`. Na aprovação da solicitação, a materialização pode devolver aviso ao DP. Remarcação checa saldo e precedência e pode deixar `[10,5]`. Cancelar 14 de `[14,5]` pode deixar `[5]`. Histórico registra gozo com as checagens da sua porta. Na correção administrativa o formulário calcula o fim e mostra aviso, mas a chamada direta aceita dias divergentes do intervalo. `save()` sincroniza o espelho sem chamar `clean` universalmente. O colaborador vê datas, dias e confirmação. O corte posterior reservou o mínimo de 5 e as curas de porta. A CCT está registrada em LEIS, e sua aplicação adicional à obra depende de corte. `app/docs/CORTES.md:544`, `app/docs/LEIS.md:730`, `app/templates/ferias/agendar.html:10`, `app/templates/ferias/_meu_atendimento_ferias.html:6`, `app/ferias/models.py:264–273`, `:357–385`, `:444–449`, `app/ferias/services.py:273–306`, `:321–331`, `:511–554`, `:563–588`, `:661–706`, `:711–758`, `:765–802`, `app/ferias/views.py:518–542`, `:818–820`.
- **Medida.** O recorte histórico de **5 agendados e 0 frações abaixo de 5** mede uma pergunta menor que a fila. A sonda deve percorrer cada período aquisitivo, chamar `_fracoes_do_periodo` e `violacoes_de_fracionamento`, conferir `dias` contra o intervalo pelo `clean` e cruzar `ferias_na_janela` para obter os dias. Medir separadamente mínimo de 5, caput, fração de 14 e incoerência de duração, com a união de colaboradores distintos para o limiar de 10. Férias e abono ficam fora dos eventos variáveis diretos do TXT. Efeito indireto por falta ou retenção e dinheiro errado exportado [nao verificado]. `app/docs/CORTES.md:544`, `app/ferias/situacao.py:115–138`, `:224–227`, `app/ferias/models.py:264–273`, `:357–385`, `app/ferias/services.py:49`, `app/folha/export.py:207–214`, `:478–509`, `:876`.
- **Origem, censo e RED.** A lista pode usar o juiz atual. Para um aviso de intervalo ou agregado, o menor diff compartilha a coleta de irmãos entre `app/ferias/models.py:357–385` e `app/ferias/situacao.py:115–138`, `:224–227`, `:309–341`, e passa o período e a fração substituída nos consumidores `app/ferias/views.py:527–530` e `app/api/views_mensageria.py:815–827`. Os escritores de negócio estão nas portas de `services.py` acima, no `save`/delete de `models.py:444–451` e nas transições em `services.py:897–912`, `:957–973`. A inscrição do admin em `app/ferias/admin.py:5` é de Afastamento. Incidência em fixtures [nao verificado]. A materialização toca a porta em **LOST-UPDATE-AUSENCIA**. O aviso pode ficar em férias, sem entrar no lote do DP. `app/core/portas.py:492`, `app/ferias/views.py:639–690`, `app/ponto/services/ausencia.py:1339`, `app/docs/BACKLOG.md:2488`, `:2665`.
- **Casos e mutantes.** `[13]` dá `par1`, mutante aceita 13. `[14,5,5,5]` dá `caput`, mutante permite quatro. `[14,4]` passa pelo corte atual, mutante impõe cinco. Remarcar `[14,5]` para `[10,5]` ou cancelar 14 e deixar `[5]` deve aparecer na lista, mutantes retiram cada caminho da medição. Gozo histórico único de quatro dias entra como fato e aparece na lista, mutante exclui o histórico do levantamento. Irmã de 14 cancelada e irmã viva de 5 dão `par1` em ambos os leitores, mutante inclui cancelada. Intervalo de seis dias com `dias=5` é incoerente, mutante omite a igualdade na guarda de integridade. Situação e proposta recebem o mesmo `hoje` ao cruzar meia-noite, mutante lê `date.today()` numa delas. O texto literal de agendar já tem selo. `app/ferias/models.py:264–273`, `:357–385`, `app/ferias/services.py:511–554`, `:661–758`, `app/ferias/situacao.py:115–138`, `:309–341`, `app/ferias/views.py:519–524`, `app/docs/LEIS.md:152`, `app/ferias/test_frac5_texto_agendar.py:35`, `:41`, `:49`.

### 6. UI-VALIDADO-POR — TEXTO/AVISO, sem vaga no aval

- **Hoje e medida.** Cartão e modal do gestor mostram a data da validação vigente. O modal já mostra autoria no histórico. A procedência de certas batidas fora do relógio já lê a autoria vigente por `com_validacao_vigente`. O Meu Atendimento do colaborador mostra a situação da resposta. O smoke de `40754/P61878` confirma uma validação por `JSP01`, às `15:05Z`, com contraprova `40102`. O aval substituto deixou o rótulo no backlog sem vaga. A sonda deve intersectar os cartões realmente renderizados com `com_validacao_vigente`, contar autores presentes e deduplicar por colaborador e `data_evento`, com sem-dia à parte. Total de pessoas e dias e dinheiro errado exportado [nao verificado]. O diff proposto só apresenta um ato existente, independentemente de o total chegar a 10. `app/templates/chamados/partials/_pergunta_card.html:24–30`, `app/templates/chamados/partials/modal_fio.html:207–231`, `app/templates/chamados/partials/_card_atendimento.html:100–107`, `app/ponto/services/procedencia_batida.py:42–66`, `app/chamados/models.py:4058–4077`, `app/docs/PROMPTS.md:2882–2883`.
- **Menor diff, censo e RED.** Renderizar o autor da **validação vigente** onde já aparece a data, usando a consulta em lote existente e o adaptador. Arquivos do recorte em `app/chamados/services/apresentacao_resposta.py:8–28`, `app/chamados/services/fio.py:284–295`, `app/chamados/services/acoes_chamado.py:353–372`, `app/chamados/views.py:391–411`, o cartão e o modal acima, mais selo de renderização. Escritores existentes em `app/chamados/services/validacao.py:164–179`, `:311`, `:389`, `:490`, `app/chamados/models.py:1731`, `:3762` e `app/chamados/services/disputa_emissao.py:1576`, `:1696`. RED ato de Ana com FK crua de Bob mostra Ana, mutante usa a FK. Legado válido mostra o autor gravado, mutante exige ato novo. Devolução tira o autor atual e nova validação por Bob mostra Bob, mutante mantém o primeiro. Autor nulo fica sem nome, mutante usa a sessão. Cobrir GET, HTMX e modal, com a casca do colaborador fora do rótulo, mutantes omitem uma entrada ou expõem ao colaborador. L-002, L-004 e L-071 respondem. A procedência da batida é testemunha existente; a fatia fica fora dos arquivos de **ESPURIA-TELA-RETRATADA-UM-JEITO**. `app/chamados/models.py:4035–4077`, `:4877–4908`, `:5003–5016`, `app/chamados/views.py:869–890`, `:1401–1408`, `app/docs/LEIS.md:60–62`, `:100`, `app/docs/BACKLOG.md:2268`.

### 7. FERIADO-1609-FILA — CADASTRO/AVISO e lista, com a guarda na obra própria

**Hoje, menor diff, censo e RED por achado**

| Achado | O que o hash faz e o que cabe na origem |
|---|---|
| **Carimbo do fechamento** | O `post_save` do vínculo chama `invalidar_previsto`,

[truncado em 20000 de 26021 caracteres]

## 13/12 22:17 · sessao 9aa0572872c5 · - · - · origem=Ronald (tmux)

**LISTA-DE-QUARENTENA — TEXTO/AVISO como lista dependente, bloqueada pelo núcleo.** O arquivo atual opera por chamado e por prazo. O DP vê a busca e o total de arquivados, o colaborador consulta os próprios chamados fora da lista de trabalho e o operador recebe a contagem da fila pelo filtro do véu. O Passe Livre grava a flag e a trilha, e os receivers silenciam chamados individualmente. A porta e o juiz por período do corte ainda faltam na cópia. `app/chamados/views_arquivar.py:24–89,153–208`, `app/core/services/painel_op.py:98–103`, `app/colaboradores/views.py:152–216`, `app/chamados/signals.py:286–324`, `app/chamados/services/silencio_isentos.py:20–58`, `app/docs/CORTES.md:507`, `app/docs/RELATO-ARQUIVO.md:44870,58554`.

A rodada antiga reprovada contou 15 isentos, 8 itens de 6 colaboradores e 7 perguntas, com TXT idêntico em seis combinações empresa–competência. Frota atual, dias e dinheiro errado já exportado [nao verificado]. A sonda compara IDs por colaborador e dia usando `qs_na_fila(agora=...)`, `perguntas_do_app(..., agora=...)` e, quando existir, o juiz por período. Usa `dia_do_fato` ou `data_do_fato_de` e registra sem-dia à parte. Menos de 10 colaboradores distintos afetados com zero financeiro demonstrado mantém a lista. `app/docs/RELATO-ARQUIVO.md:49220`, `app/chamados/services/painel.py:158–190`, `app/chamados/services/pergunta_no_app.py:45–67`, `app/chamados/juizes.py:90,351–355`, `app/chamados/services/fio.py:40–63`.

O menor diff após o núcleo fica em `views_arquivar.py:153–181`, `urls.py:29–33`, `_busca_arquivados.html` e `painel_gestao.html:99,422`, lendo a mesma seleção para linhas e totais, com a porta única para abrir e levantar. O total geral do placar consta do aval substituído; sua permanência no sucessor [nao verificado]. Se confirmado, precisa cobrir o ramo filtrado, o payload lavrado e o ETag. RED/mutante por regra: intervalo fechado inclui os limites e exclui sem-dia/`<` no limite; intervalo aberto inclui sem-dia/excluir incondicionalmente; contador = IDs isolados/contar arquivo; levantar restabelece fila sem editar chamados/limpar véu; O44 toca só o dia daquele colaborador/liberar toda a janela; isenção sem trilha exibe admissão com rótulo/omitir rótulo; outro escopo não levanta/remover guarda. O núcleo alcança o alerta em `ponto/`, proibido ao pacote UI pelo aval da vaga. `app/docs/CORTES.md:506–508,511`, `app/docs/PROMPTS.md:3289`, `app/chamados/views.py:811–865`, `app/chamados/services/painel.py:50–93`, `app/core/management/commands/lavrar_badge_navbar.py:39–41,88–93`, `app/ponto/management/commands/escalonar_chamados_supervisao.py:42–47`.

**UI-VALIDADO-POR — TEXTO/AVISO, sem vaga no aval.** O DP e gestor veem o instante no selo vigente do cartão e do modal. O modal exibe autores em respostas anteriores, e a procedência do espelho já exibe o autor vigente para marcações elegíveis. Meu Atendimento do colaborador mostra “Resposta enviada” e a espera pela supervisão. O smoke prova P61878, validada por JSP01 às 15:05Z, com contraprova 40102. Alcance atual e dinheiro errado exportado [nao verificado]. O ajuste de apresentação pode reaproveitar `com_validacao_vigente`, que lê o ato ou a projeção legada válida. `app/docs/PROMPTS.md:2882–2883`, `app/templates/chamados/partials/_pergunta_card.html:24–30`, `app/templates/chamados/partials/modal_fio.html:207–231`, `app/templates/chamados/partials/_card_atendimento.html:100–107`, `app/ponto/services/procedencia_batida.py:42–66`, `app/chamados/models.py:4035–4077`.

Os pontos de carga são detalhe GET `app/chamados/services/acoes_chamado.py:353–372`, detalhe HTMX `app/chamados/views.py:391–411`, modal inicial `app/chamados/views.py:869–890,928` e seus rerenders `app/chamados/views.py:1401–1408`, `app/chamados/services/fio.py:695–704,752–756`. O modal carrega a lista por lote em `app/chamados/services/fio.py:284–295,448–473,578–580`. Formatar uma vez em `app/chamados/services/apresentacao_resposta.py:8–28`, usar nos dois templates e ajustar as consultas de carga. O escritor principal recebe `request.user` e grava ato e projeção juntos. As portas de validação e compensação ficam fora do diff. `app/chamados/services/acoes_disputa.py:13–24`, `app/chamados/services/validacao.py:164–179,311,389`, `app/chamados/services/disputa_emissao.py:1576,1696`.

Sonda de leitura pelos carregadores, sem GET do modal que marca leitura, cruza perguntas renderizadas e autor vigente. Conta IDs, colaboradores e dias do fato distintos, com sem-dia em coluna própria. RED/mutante: ato Ana com projeção Bob → Ana/ler FK crua; legado somente → autor legado/ignorar legado; devolução → selo vigente sem autor/Tomar último V sem compensação; nova validação Bob → Bob/usar primeiro V; autor removido → selo com data sem nome/usar usuário atual; render completo e parcial coincidem e app mantém escopo/omitir um dos leitores ou expor no app. As leis aplicáveis são fonte única, medida na fonte, escopo literal, as duas cascas e a leitura composta do ato. `app/chamados/views.py:878–881`, `app/chamados/services/fio.py:40–63`, `app/chamados/models.py:4148,4877–4908,5003–5016`, `app/docs/LEIS.md:59–62,100`, `.claude/skills/front-ui/SKILL.md:14–17`.

## 13/12 22:17 · sessao 612670738e11 · - · - · origem=Ronald (tmux)

**FERIADO-1609-FILA — CADASTRO/lista e aviso, sem abrir obra agregada.** O código confirma quatro pontos de entrada. O dado raspado não mede quantos colaboradores distintos foram afetados por eles, quantos dias mudaram ou se saiu dinheiro errado [nao verificado]. O único entregue fora do lote no anexo é col945/EC1255, condição de parada da obra mãe. Esse caso não mede esta fila. `app/docs/BACKLOG.md:738`, `app/docs/RELATO-ARQUIVO.md:45646`.

- **Carimbo.** Qualquer save de vínculo chama `invalidar_previsto`, que zera `previsto_em` e avança `atualizado_em` em todos os fechamentos com carimbo daquele colaborador. O DP passa do snapshot à grade na prontidão, exibida na lista integral e paginada quando há empresa selecionada. Os dois campos ficam fora do hash usual do gravado. O corte posterior já manda pôr a guarda na própria porta, sob o item `PREVISTO-ZERADO-SEM-GUARDA`. Menor diff em `fechamento.py::invalidar_previsto`, usando `empresas_com_competencia_guardada`. RED com save de vínculo, FM guardado e entregue com carimbo e FM aberto com carimbo. Guardado conserva os dois campos, aberto invalida. Mutante retira a guarda. Contraprova para mês cadastrado na guarda sem entrega vigente. Censo do carimbo no signal `app/escala/signals.py:137`, lavra e reposição `app/ponto/services/fechamento.py:1332`, `:1345`, `:1642`, `:1954`, REGEN `app/ponto/portas/regen_exportada.py:111`, `:158`, `:177`, hash `:35`, `:62`, prontidão `app/folha/export.py:1176`, `:1212`, lista `app/ponto/services/fechamento_lista.py:89`, `app/ponto/views.py:1107`, `:1175`, CLI `app/folha/management/commands/simular_folha.py:87`. Sonda conta colabs e dias de evento sobre FM entregue/guardado com carimbo anterior, compara os dois campos diretamente e consulta o verdadeiro juiz em `app/ponto/services/fechamento.py:1827`, `:1867`. `app/docs/PROMPTS.md:3554`, `app/docs/BACKLOG.md:1530`, `app/docs/LEIS.md:160`, `:161`, `app/docs/CORTES.md:671`.
- **Sync por cargo.** Cargos administrativos agora são o primeiro degrau do próprio juiz, depois posto declarado, depois tipo. No sync, o ramo que segue marca declarada é pulado, o ramo administrativo chama o juiz e o restante propõe sempre `True`. Um 5x2 comercial sem marca e flag `False` é contraexemplo. Operador vê lista no dry-run, e o apply chama a porta que grava flag/trilha, regenera dias e pode recalcular dinheiro. Menor diff de cadastro usa o juiz na proposta da lista sem gravar flags existentes. RED para esse 5x2 mostra nenhuma proposta de `True`, mutante repõe `else True`. Sonda chama o dry-run real e compara cada par EC/valor ao juiz de nascimento, conta pessoas distintas e mede os feriados em que a flag realmente muda `feriado_vira_folga`. O classificador pertence ao comando e é chamado pelo model e por dois auxiliares do posto, portanto apagar o comando também exige tratar esses leitores e o `!` do backlog. `app/escala/models.py:1033`, `:1047`, `:1512`, `app/colaboradores/management/commands/sincronizar_feriado_admin.py:5`, `:20`, `:45`, `:62`, `:71`, `app/colaboradores/services/feriado_do_posto.py:188`, `:201`, `:371`, `app/colaboradores/services/vinculo.py:299`, `:867`, `:898`, `app/docs/BACKLOG.md:738`.
- **Trecho.** O operador vê o DRY que projeta o novo tipo sobre o EC velho com a flag velha e compara cada dia. O apply do ramo `--novo-trecho` cria inativo copiando a flag e pode regenerar/reconciliar. O ramo de correção no lugar preserva a flag também, fora da correção proposta. Menor diff como validação no nascimento, compartilha prévia e ato. RED ao mudar de operacional `True` para 5x2 comercial sem marca, juiz sugere `False`, emissão da prévia exige declaração, criação sem declaração recusa. Mutante deixa o copy herdar silenciosamente. A decisão literal de herdar ou recalcular automaticamente no trecho com outro tipo sem marca não consta de x2 [nao verificado]. Sonda cruza trilhas de criação de trecho com EC de origem, compara em memória a `eh_dia_trabalho_calculado`/`feriado_vira_folga` nos feriados reais do posto do vínculo do dia e conta pares colab-dia e colabs. Censo `app/colaboradores/management/commands/corrigir_escala_retroativa.py:105`, `:120`, `:194`, `:227`, `app/colaboradores/services/vinculo.py:972`, `:982`, `app/escala/models.py:1508`, `:1512`, `app/ponto/precedencia.py:349`, `:363`, `app/core/feriados.py:101`, `:124`, `:135`. `app/docs/LEIS.md:67`, `:124`.
- **Veto por posto.** O funil veta faixa `feriado` dada por `fatos_do_dia`, depois consulta `cobra_no_dia` no posto do vínculo do dia e só então a célula. Com veto, operação tem contador/motivo, e o chamado de supervisão e push deixam de nascer. O calendário já oferece “Tornar dia de trabalho” e grava célula editada pela porta humana, mas os dois vetos ignoram essa origem. Há registro posterior de célula editada `True` prevalecer sobre a marca de posto fechado naquele colab-dia e de gerada seguir vetada, com aviso na tela. O literal do aval e esse detalhe em x2 [nao verificado]. RED 6x1 flag `False`, posto fechado, seu feriado, célula editada `True`, sem batida ou ausência, passa aos demais gates. Gêmea gerada segue vetada. Mutante ignora origem ou solta as geradas. Sonda usa vínculo e feriado oficiais, `fatos_do_dia`, `cobra_no_dia`, `celula_veta_cobranca` e confirma o funil real em ensaio com escrita/push interceptados. `--dry-run` pula o funil. Censo `app/ponto/management/commands/detectar_ausencias.py:435`, `:442`, `:574`, `:621`, `:633`, `:703`, `:788`, `app/colaboradores/services/feriado_do_posto.py:47`, `:60`, `app/ponto/management/commands/emitir_furo_retroativo.py:150`, `app/ponto/services/cartorio.py:2110`, `:2154`, `:2218`, `:2359`, `app/ponto/marcos.py:169`, `app/colaboradores/services/calendario.py:876`, `app/ponto/views.py:3714`, `app/ponto/portas/celula.py:643`, `app/templates/colaboradores/partials/_calendario_grade.html:97`, `app/templates/ponto/partials/_feriado_vira_trabalho.html:11`, `app/docs/PROMPTS.md:2628`, `app/docs/RELATO-ARQUIVO.md:44568`.

Para dinheiro, classificar as entregas com `competencia_entregue`, separar TXT vigente do gravado e do devido da regra em leitura. `fechamento_lido` lê o gravado na guardada. A sonda para devido deve invocar `recalcular_fechamento_mes(somente_leitura=True, calcular_devido=True)` e comparar rubricas entregues por colab; hash divergente sozinho não dá atribuição. A decisão usa união de **10 ou mais colabs distintos efetivamente atingidos** ou **um caso de valor errado comprovadamente entregue**. O número e esse caso permanecem [nao verificado]. `app/folha/export.py:668`, `:743`, `app/ponto/services/fechamento.py:631`, `:650`, `:766`, `:2104`.

O aviso na partial dedicada evita editar a grade compartilhada com ESPURIA. O veto usa o posto do vínculo do dia, fronteira da TROCA-DE-POSTO, sem mudar a view de troca. A apuração tem cruzamento indireto com motor/calculador e `folha/causas.py`, sem edição no menor diff, e `detectar_ausencias` nesse trecho é emissor de chamado, sem mudança em porta `Ausencia`, lote de justificativas do DP ou batida sem vínculo. `app/templates/colaboradores/partials/_calendario_grade.html:97`, `app/docs/BACKLOG.md:2268`, `app/colaboradores/views.py:329`, `app/ponto/management/commands/detectar_ausencias.py:628`, `:703`, `app/ponto/services/fechamento.py:225`, `:959`, `:1323`.

## 13/12 22:16 · sessao 386943d0db07 · - · - · origem=Ronald (tmux)

**HJ-091-REJEITADA-SOBREVIVE-A-JANELA — TEXTO/AVISO, com lista para o DP.** A edição remove ausências da própria FK fora da janela pelo `apagar_ausencias_de_ferias`, sem filtro de status. Se D volta sem a rejeitada, o espelho tenta criar uma aprovada pelo veto normal. A rejeitada permanece efetiva enquanto existe em D pela mesma FK. A tela genérica hoje recusa operações sobre férias derivadas e encaminha à Gestão de Férias, portanto a sequência começa com uma rejeitada preexistente. [app/ferias/services.py:711](/home/ronald/codex_ws/bfe07657d53808609569a4aaada135407871299a/app/ferias/services.py:711), [app/ponto/services/ausencia.py:1384](/home/ronald/codex_ws/bfe07657d53808609569a4aaada135407871299a/app/ponto/services/ausencia.py:1384), [app/ponto/services/ausencia.py:1451](/home/ronald/codex_ws/bfe07657d53808609569a4aaada135407871299a/app/ponto/services/ausencia.py:1451), [app/ponto/services/ausencia.py:1068](/home/ronald/codex_ws/bfe07657d53808609569a4aaada135407871299a/app/ponto/services/ausencia.py:1068)

O corte da sobrevivência continua aberto. A sonda usa `vincular_ausencias_ferias(aplicar=False)` para as rejeitadas ainda sem FK e `ferias_espelho_x_agendamento` para o estado atual. A perda histórica exige trilha que demonstre rejeição, saída de D, retorno e renascimento. O contador atual, isolado, deixa escapar uma rejeitada já apagada. Colaboradores/dias atingidos e dinheiro errado exportado ficam [nao verificado]. Para decidir pela obra, o número é o de colaboradores distintos com a sequência provada, limiar de 10 ou prova de dinheiro exportado errado, ainda sujeito ao corte pendente. Se o aval disser que a decisão sobrevive, o diff de negócio é nas duas limpezas por recorte da ausência, em arquivo de LOST-UPDATE-AUSENCIA. RED de mesma FK deve manter a mesma PK rejeitada no retorno de D. RED de outra FK deve impedir contágio da decisão. Mutantes correspondentes apagam sem filtro ou procuram a rejeição só por colaborador e dia. [app/docs/RELATO-ARQUIVO.md:46090](/home/ronald/codex_ws/bfe07657d53808609569a4aaada135407871299a/app/docs/RELATO-ARQUIVO.md:46090), [app/docs/LEIS.md:140](/home/ronald/codex_ws/bfe07657d53808609569a4aaada135407871299a/app/docs/LEIS.md:140), [app/ponto/services/ausencia.py:1640](/home/ronald/codex_ws/bfe07657d53808609569a4aaada135407871299a/app/ponto/services/ausencia.py:1640), [app/ferias/services.py:135](/home/ronald/codex_ws/bfe07657d53808609569a4aaada135407871299a/app/ferias/services.py:135)

**FRAC5-FILA — TEXTO/AVISO, com lista para o DP.** O texto aprovado já está no agendamento. O juiz aceita até três frações com pelo menos uma de 14 dias e ainda aceita `[14,4]`. O individual, lote e intake passam pelo `clean`, assim como a materialização da solicitação. Remarcar passa por saldo e precedência, sem `par1`, `caput` ou `par1_demais`. Cancelar pode deixar apenas `[5]`. Histórico grava fato consumado com coerência de data e saldo. Correção admin calcula o intervalo no formulário e mostra aviso, enquanto a porta direta aceita `novos_dias` divergente e o `save` não roda `clean`. [app/docs/CORTES.md:544](/home/ronald/codex_ws/bfe07657d53808609569a4aaada135407871299a/app/docs/CORTES.md:544), [app/templates/ferias/agendar.html:10](/home/ronald/codex_ws/bfe07657d53808609569a4aaada135407871299a/app/templates/ferias/agendar.html:10), [app/ferias/models.py:264](/home/ronald/codex_ws/bfe07657d53808609569a4aaada135407871299a/app/ferias/models.py:264), [app/ferias/models.py:444](/home/ronald/codex_ws/bfe07657d53808609569a4aaada135407871299a/app/ferias/models.py:444), [app/ferias/services.py:511](/home/ronald/codex_ws/bfe07657d53808609569a4aaada135407871299a/app/ferias/services.py:511), [app/ferias/services.py:661](/home/ronald/codex_ws/bfe07657d53808609569a4aaada135407871299a/app/ferias/services.py:661), [app/ferias/services.py:711](/home/ronald/codex_ws/bfe07657d53808609569a4aaada135407871299a/app/ferias/services.py:711), [app/ferias/views.py:519](/home/ronald/codex_ws/bfe07657d53808609569a4aaada135407871299a/app/ferias/views.py:519)

A sonda falta rodar por PA a coleta de irmãos usada pela situação e o juiz de fracionamento, cruzar `clean` com os intervalos e medir a união de colaboradores distintos e dos seus dias. Medir `<5` à parte. O `5 agendados, 0 <5` do recorte histórico não mede a fila. Férias e abono não são enviados como eventos variáveis no TXT. Para provar reflexo exportado por falta ou retenção, ler `competencia_entregue(registro=True)`, `txt_vigente_x_gravado` e as linhas do TXT arquivado. Dinheiro errado exportado ou número de atingidos [nao verificado]. O menor aviso usa a mesma coleta em `models.py` e `situacao.py`, com o PA e a substituição que o admin está avaliando. O caminho de escrita materializa ausência por `ponto/services/ausencia.py:1339`, na obra LOST-UPDATE-AUSENCIA. A lista e o aviso não exigem mudar essa porta. [app/ferias/situacao.py:115](/home/ronald/codex_ws/bfe07657d53808609569a4aaada135407871299a/app/ferias/situacao.py:115), [app/ferias/situacao.py:224](/home/ronald/codex_ws/bfe07657d53808609569a4aaada135407871299a/app/ferias/situacao.py:224), [app/folha/export.py:207](/home/ronald/codex_ws/bfe07657d53808609569a4aaada135407871299a/app/folha/export.py:207), [app/folha/export.py:668](/home/ronald/codex_ws/bfe07657d53808609569a4aaada135407871299a/app/folha/export.py:668), [app/folha/export.py:743](/home/ronald/codex_ws/bfe07657d53808609569a4aaada135407871299a/app/folha/export.py:743)

## 13/12 22:11 · sessao 5299d516b987 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: rodar o RED pela porta real e conferir o transporte da pausa declarada no 12x36 elegível | onde: app/ponto/adaptador_motor.py:80–85

## 1. O primeiro par chega à publicação?

**Se o juiz elegível devolver os fechados mostrados nos anexos, os três primeiros pares passam pela montagem e chegam à lista de períodos da apuração.** O adaptador conserva as pontas e o veredito de cada turno com entrada que não esteja recusada. O motor lê esse veredito, resolve o dia financeiro e publica cada período em `periodos` ou `periodos_ft`. A composição das fatias concatena as duas listas. Nos anexos, os três primeiros pares estão em dias interiores das respectivas janelas e nenhum dos três juízos apresentados tem ata recusada. A execução ponta a ponta na candidata é **[nao verificado]**. `app/ponto/motor_calculo_v2.py:630–638,2781–2793,2850–2921,2946–2991` · `app/ponto/adaptador_motor.py:55–85` · `app/ponto/services/fechamento.py:121,450–470` · `x_caso_442.txt:14–23` · `x_caso_820.txt:19–34` · `x_caso_992.txt:13–22`

| Transposto | O que o anexo permite afirmar |
|---|---|
| **col442 · comp. 11** | O juiz mostra `77139/77279`, com **130,318 min brutos**, e a publicação observada só mostra o segundo par. Na candidata, se a janela de entrada aplicar o marco `17:30` sem autorização ou extra declarada que altere o recorte, o primeiro par termina antes desse marco. Pode sair publicado com as duas pontas e **zero trabalhado**. O crédito efetivo na candidata é [nao verificado]. `x_caso_442.txt:17–23` · `app/ponto/motor_calculo_v2.py:1836–1875,1992–2015,3294–3303,2117–2141` |
| **col820 · comp. 11** | O juiz do vínculo 949 mostra `90818/90946`, com **151,441 min brutos**. Os dois fechados contados no dia financeiro observado são o segundo par e `91597/91718`, julgado no dia seguinte. A presença desse terceiro par explica por que contar simplesmente **dois fechados** deixaria o defeito passar. Os juízos de comparação dos vínculos e a publicação candidata são observações distintas. `x_caso_820.txt:24–34` · `app/ponto/services/fechamento.py:354–403,432–445` |
| **col992 · comp. 12** | O juiz mostra `128616/129119`, com **485,156 min brutos**. A publicação observada tem só o segundo par, com sua pausa. Se ambos chegarem fechados ao adaptador elegível, passam como dois períodos. Crédito e rubricas da candidata [nao verificado]. `x_caso_992.txt:13–22` · `app/ponto/adaptador_motor.py:72–85` · `app/ponto/motor_calculo_v2.py:2946–2991` |

**Onde ainda pode cair.** Antes da montagem, o juiz elegível já recebe os papéis da ata. Por isso, o juízo do anexo, com `papel_ata: null`, é insuficiente para afirmar que o novo juiz devolverá as mesmas pontas. Na montagem, uma data em `atas_recusadas` ainda suprime as entradas daquele turno. Depois da montagem, a herança de até seis horas ou a virada confirmada pode mudar o dia financeiro, e a guarda de início/fim pode excluir o par antes de `calcular_periodo`. Na leitura financeira, o par também pode ficar sem segmento útil por recorte, bloqueio de dia sem previsto, falta de dia no mapa ou efetivos colapsados. A lavra recebe os períodos e agrega suas rubricas por dia. `app/ponto/motor_calculo_v2.py:1050–1065,2853–2921,1729–1787,3294–3303` · `app/ponto/adaptador_motor.py:55–85` · `app/ponto/calculador/alimentacao.py:87–106,127–154` · `app/ponto/services/fechamento.py:1452–1465` · `app/ponto/services/dia_pago.py:195–206`

A porta da cópia exige classe **exata** `Motor12x36ComEscala`, ciclo `12x36` e versão HE a partir de 6. A fábrica obtém a versão pela competência empresarial, com horizonte `2026-11`. O ramo legado permanece na montagem das comps. 08–10 e dos demais motores. A paridade executada com a main fica [nao verificado]. `app/ponto/services/fechamento.py:967–984` · `app/core/regua_cct.py:428–444` · `app/ponto/services/cartorio.py:162–165,286–306` · `app/ponto/motor_calculo_v2.py:630–638,900–906`

## 2. O que deixou de vir de `_periodos_pelo_marco`

**O juiz já recebe o papel por minuto.** `apurar_por_fatia` monta `papel_por_minuto_da_ata` com as células e o lote antes do corte de batidas da fatia e entra em `atas_no_ato`. `_turnos_do_juiz` reutiliza o mapa do ato ou o obtém das células alimentadas, depois o encaminha para `parear_turnos`. O minuto local identifica o papel. A aritmética conserva o instante da `Batida`. `app/ponto/services/fechamento.py:412–436` · `app/ponto/motor_calculo_v2.py:1050–1065` · `app/ponto/turnos.py:917–938,1584–1610`

| Entrega do legado | Quem responde agora e qual é o delta |
|---|---|
| **Tipo invertido, 23/09** | Com as quatro luzes admitidas, o mapa fornece `E`, duas internas `Xi` e `S`. O juiz pode fechar `07:01–14:59`, com pausa de 59 min e **419 min líquidos** nessa geometria. A figura elegível executada é [nao verificado]. Há diferença de cobertura: o mapa pode se abster por minuto ambíguo, L-084 ou sobra interna. O legado usava o primeiro registro por minuto e sua própria guarda `_dentro <= _acesas`. Uma ata que o legado aceitava pode perder os papéis nessa passagem. `app/ponto/motor_calculo_v2.py:644–650,700–716,767–795` · `app/ponto/turnos.py:1735–1781,1812–1848,1884–1911,1434–1439` · `app/ponto/tests/test_selo_motor_nao_pareia_pelo_tipo_gravado.py:104–118` |
| **Intervalo da ata** | As duas pernas declaradas chegam como `Xi` e escapam do **teto máximo** de pausa. O adaptador, porém, pega `intervalos_do_turno`, que aplica **piso de 15 min** inclusive à pausa declarada. O legado transportava a janela da ata com instantes reais, sem esse filtro. Vetor que expõe o delta pelo código: `19:00 E, 01:00 S, 01:10 E, 07:00 S`, quatro luzes exatas, sem outras marcas. O legado entrega a pausa de **10 min**, e o trio elegível a omite. Em par integral dentro da janela, isso pode acrescentar **10 min ao trabalhado** e mudar a intra. Execução e incidência ficam [nao verificado]. `app/ponto/juiz_batida.py:374–399` · `app/ponto/motor_calculo_v2.py:776–828,3314–3361` · `app/ponto/turnos.py:526,569–573,825–843,1887–1911` · `app/ponto/adaptador_motor.py:80–85` |
| **Dia desalinhado ou em aberto** | O legado já conservava o trio nesses casos. O leitor de papéis também se abstém. O juiz de turno responde pela geometria nas marcas sem papel, produzindo aberto ou órfã quando cabível. A abstinência foi preservada. A igualdade integral da geometria fica [nao verificado], pois a montagem elegível passou a usar o próprio juízo, com o teto diário sinalizado. `app/ponto/motor_calculo_v2.py:718–745,1050–1065` · `app/ponto/juiz_batida.py:290–299,321–329,351–360` · `app/ponto/turnos.py:1735–1738,1763–1768,1434–1439` · `app/ponto/adaptador_motor.py:62–79` |
| **`_dias_pelo_marco` e `_dias_tipo_divergente`** | Ambos nascem em zero e só são incrementados depois que `_periodos_pelo_marco` aceita a substituição. No elegível, zero descreve a ausência daquela substituição. O diagnóstico `plano_b_no_dinheiro` apresenta o primeiro contador como dias que **a ata explica**, e passa a subcontar a cobertura. É regressão de observabilidade. Efeito financeiro desses contadores [nao verificado]. `app/ponto/motor_calculo_v2.py:630–638,783–785,1020–1021` · `app/ponto/management/commands/plano_b_no_dinheiro.py:65,119–128,157–161` |
| **Célula sem ata ou sem célula alimentada** | O legado deixava o trio seguir. Hoje a geometria continua respondendo, com DNA para os marcos onde disponível. Uma ata vazia fica sem lâmpadas legíveis. Não há perda específica de uma resposta da ata nesse caso. Paridade numérica da geometria elegível [nao verificado]. `app/ponto/motor_calculo_v2.py:678–683,718–742,1042–1065` · `app/ponto/juiz_batida.py:290–299` · `app/ponto/turnos.py:1709–1716,1434–1439` |

## 3. O que a sonda da main contou

Os **39 dias-pessoa** são dias com pelo menos um par julgado cujas duas pontas exatas não aparecem juntas na publicação. Os **4 pares** são ausências que o instrumento também observou entrar no trio de `_periodos_pelo_marco` e sair da seleção. Subtrair os contadores não dá uma terceira contagem. A distribuição do restante na frota é [nao verificado]. `x_sonda_frota.txt:7` · `x_laudo_par_que_some.md` (§ 6) · `app/ponto/motor_calculo_v2.py:767–829`

- **Só pontas:** um par pode sair dividido, fundido ou com uma borda diferente. Se a união dos pares publicados cobre todo o trecho julgado, faltou a chave exata e faltaram **zero minutos de cobertura**. O legado compara duas receitas de pareamento, com alimentação e limites próprios, e ainda pode substituir as pontas pela ata. Uma mudança apenas de dia financeiro já era tolerada pela busca global das pontas. `app/ponto/motor_calculo_v2.py:553–607,637–638,791–829,1035–1065` · `x_laudo_par_que_some.md` (§ 6)
- **Lacuna real na publicação de pares:** sobra duração julgada fora da união publicada. Pode nascer no segundo pareamento, na substituição da ata ou no corte por dia de jornada. O crédito parcial em um aberto pode levar dinheiro sem publicar um novo par de pontas fechadas. O85 pode somar trabalhadas fora da lista de períodos da fatia. A lacuna geométrica sozinha não identifica perda líquida de folha nem sua causa. `app/ponto/motor_calculo_v2.py:2853–2921,2992–3073` · `app/ponto/services/fechamento.py:1019–1024,1074–1090`
- **Crédito efetivo:** a janela ou uma pausa pode retirar minutos com as pontas brutas intactas. Tanto a igualdade de pontas quanto a união de envelopes podem deixar esse delta passar. O leitor de segmentos efetivos usa os carimbos e, quando presente, a partição de base e cauda. `app/ponto/motor_calculo_v2.py:3294–3361` · `app/ponto/calculador/alimentacao.py:87–106,127–157`

A sonda abaixo mede a união dos fechados do juiz do **12x36 exato e ciclo 12x36**, descontadas as pausas que esse juiz reconheceu. Subtrai a união dos envelopes brutos publicados por qualquer fatia da mesma pessoa, incluindo folga e outro dia financeiro. A coluna suplementar do O85 mede cobertura pelo envelope interno que entrou na sua seleção, com o mesmo corte pela data local da entrada. A unidade é minuto fracionário calculado pelos instantes. `app/ponto/turnos.py:529–573` · `app/ponto/calculador/nucleo.py:367–405` · `app/ponto/services/fechamento.py:330–335,432–471,1074–1090`

Invocação em ensaio, a partir da árvore da **main**, `bin/sonda_leitura.sh --sombra sonda.py`. `--sombra` escolhe o banco. A árvore vem do `app/` da raiz ou de `SONDA_ARVORE`. O Python abre uma transação somente leitura. O wrapper usa arquivo temporário e grava trilha operacional, por isso a entrega aqui é em texto. Execução [nao verificado]. `bin/sonda_leitura.sh:63–86,93–104,216–251`

```python
import json
import logging
import sys
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from io import StringIO

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Empresa
from ponto.calculador.nucleo import periodos_do_resultado
from ponto.motor_calculo_v2 import Motor12x36ComEscala, localizar
from ponto.services.fechamento import (
    apurar_por_fatia, recalcular_fechamento_mes, universo_da_competencia,
)
from ponto.turnos import intervalos_do_turno

ANO = 2026
CAMPOS = (
    "pessoas_com_julgamento",
    "pessoas_com_minutos_sem_par",
    "dias_pessoa_com_minutos_sem_par",
    "dias_pessoa_so_pontas",
    "minutos_julgados_sem_par_publicado",
    "minutos_sem_envelope_inclusive_o85",
)


def uniao(trechos):
    unidos = []
    for inicio, fim in sorted((e, s) for e, s in trechos if e < s):
        if unidos and inicio <= unidos[-1][1]:
            unidos[-1] = (unidos[-1][0], max(fim, unidos[-1][1]))
        else:
            unidos.append((inicio, fim))
    return unidos


def menos(trechos, cobertura):
    for inicio, fim in uniao(trechos):
        for esquerda, direita in cobertura:
            if direita <= inicio:
                continue
            if esquerda >= fim:
                break
            if inicio < esquerda:
                yield inicio, esquerda
            inicio = max(inicio, direita)
            if inicio >= fim:
                break
        if inicio < fim:
            yield inicio, fim


def minutos(trechos):
    return sum((s - e).total_seconds() for e, s in uniao(trechos)) / 60


def publicados(resultado): [nao verificado]
    for periodo in periodos_do_resultado(resultado):
        if periodo.turno_aberto or periodo.entrada is None or periodo.saida is None:
            continue
        entrada, saida = localizar(periodo.entrada), localizar(periodo.saida)
        if entrada < saida:
            yield entrada, saida


def medir(empresa, mes, pessoa, agora):
    julgados = defaultdict(list)
    pontas_julgadas = defaultdict(set)
    fatias, orfaos = set(), set()
    composto = False
    codigo_fechamento = recalcular_fechamento_mes.__code__
    codigo_fatia = apurar_por_fatia.__code__

    def observar(frame, evento, retorno):
        nonlocal composto
        pai = frame.f_back
        if evento != "return" or retorno is None or pai is None:
            return
        if frame.f_code is codigo_fatia and pai.f_code is codigo_fechamento:
            fatias.update(publicados(retorno.resultado)) [nao verificado]
            composto = True
            return
        if frame.f_code.co_name != "calcular_mes":
            return
        motor = frame.f_locals.get("self")
        if (pai.f_code is codigo_fechamento and motor is not None
                and pai.f_locals.get("_motor_orfa") is motor):
            alvo = pai.f_locals["_alvo"]
            orfaos.update((e, s) for e, s in publicados(retorno) if e.date() in alvo) [nao verificado]
            return
        if pai.f_code is not codigo_fatia or type(motor) is not Motor12x36ComEscala:
            return
        if getattr(frame.f_locals["tipo_escala"], "tipo_ciclo", None) != "12x36":
            return
        dias = pai.f_locals["_dias_da_fatia"]
        for turno in motor._turnos_juiz_calc:
            dia = turno.data_turno
            if dia not in dias or turno.aberto or turno.entrada is None or turno.saida is None:
                continue
            entrada = localizar(turno.entrada.timestamp)
            saida = localizar(turno.saida.timestamp)
            if entrada >= saida:
                continue
            pontas_julgadas[dia].add((entrada, saida))
            pausas = uniao(
                (localizar(e), localizar(s)) for e, s in intervalos_do_turno(turno)
            )
            julgados[dia].extend(menos([(entrada, saida)], pausas))

    perfil_anterior = sys.getprofile()
    try:
        sys.setprofile(observar)
        leitura = recalcular_fechamento_mes(
            mes, ANO, empresa_id=empresa, colaborador_ids=[pessoa],
            somente_leitura=True, lavrar_dias_pagos=False, calcular_devido=True,
            propagar_falha=True, agora=agora,
        )
    finally:
        sys.setprofile(perfil_anterior)
    if pessoa not in leitura or not composto:
        raise LookupError("apuracao_sem_resposta")

    cobertura = uniao(fatias)
    por_dia = {dia: list(menos(ts, cobertura)) for dia, ts in julgados.items()}
    lacunas = [trecho for sobras in por_dia.values() for trecho in sobras]
    dias_com_lacuna = sum(bool(sobras) for sobras in por_dia.values())
    return {
        "pessoas_com_julgamento": int(bool(pontas_julgadas)),
        "pessoas_com_minutos_sem_par": int(bool(dias_com_lacuna)),
        "dias_pessoa_com_minutos_sem_par": dias_com_lacuna,
        "dias_pessoa_so_pontas": sum(
            not por_dia[dia] and bool(pontas - fatias)
            for dia, pontas in pontas_julgadas.items()
        ),
        "minutos_julgados_sem_par_publicado": minutos(lacunas),
        "minutos_sem_envelope_inclusive_o85": minutos(menos(lacunas, uniao(orfaos))),
    }


nivel = logging.root.manager.disable
logging.disable(sys.maxsize)
try:
    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SELECT current_database(), current_schema()")
            if cursor.fetchone() != ("sombra", "juliani"):
                raise RuntimeError("fora_da_sombra")
        agora = timezone.now()
        for empresa in Empresa.objects.order_by("pk").values_list("pk", flat=True):
            for mes in (10, 11, 12):
                pessoas = list(
                    universo_da_competencia(mes, ANO, empresa)
                    .order_by("pk").values_list("pk", flat=True)
                )
                totais = Counter(dict.fromkeys(CAMPOS, 0))
                erros = Counter()
                for pessoa in pessoas:
                    try:
                        with transaction.atomic(), redirect_stdout(StringIO()), redirect_stderr(StringIO()):
                            medidas = medir(empresa, mes, pessoa, agora)
                    except Exception as erro:
                        erros[type(erro).__name__] += 1
                    else:
                        totais.update(medidas)
                print(json.dumps({
                    "empresa": empresa,
                    "competencia": f"{ANO}-{mes:02d}",
                    "motor": "Motor12x36ComEscala",
                    "pessoas_no_universo": len(pessoas),
                    "erros": sum(erros.values()),
                    "classes_erro": erros,
                    **{chave: round(valor, 3) for chave, valor in totais.items()},
                }, sort_keys=True))
        transaction.set_rollback(True)
finally:
    logging.disable(nivel)
print("SONDA_COMPLETA")
```

## 4. RED pela porta real

**Gabarito antes do código.** No dia de teste, a ata reconhece `14:00–18:00`. O juiz fecha também `08:00–10:00`. O vão de quatro horas ultrapassa o separador de três horas, os pares são disjuntos e o previsto é **240 min**. Com janela HE desligada, na comp. 11 elegível a apuração deve publicar **2 pares**, **360 min trabalhados**, **120 min HE50** e **0 min HE100**. Os primeiros 120 min consomem parte do previsto e as 2 h de HE50 saem no segundo par. Na comp. 10 e no Comercial da comp. 11, a expectativa legada é **1 par**, **240 min trabalhados**, **0/0 de HE**. `app/docs/PROMPTS.md:2852,3840–3841` · `app/ponto/motor_calculo_v2.py:885,767–795,2143–2160,3075–3082,3758–3760`

**Falha esperada na main e no mutante:** `AssertionError` na igualdade de `publicado` da comp. 11, com o primeiro par ausente. O teste usa os modelos e leitores existentes e observa o retorno da apuração chamada pelo fechamento, sem substituir o juiz ou a fábrica. A sintaxe foi conferida em memória. O resultado da execução Django nas duas árvores é [nao verificado]. `app/ponto/services/fechamento.py:659–687,967–1000` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:220–247` · `app/ponto/calculador/nucleo.py:367–405` · `app/ponto/motor_calculo_v2.py:767–795`

```diff
diff --git a/app/ponto/tests/test_ata_com_par_disjunto.py b/app/ponto/tests/test_ata_com_par_disjunto.py
new file mode 100644
--- /dev/null
+++ b/app/ponto/tests/test_ata_com_par_disjunto.py
@@ -0,0 +1,104 @@
+from datetime import date, datetime, time
+from unittest.mock import patch
+
+from django.test import TestCase
+from django.utils import timezone
+
+from colaboradores.models import Colaborador, Empresa, Posto, Praca
+from escala.models import CelulaDia, EscalaColaborador, TipoEscala
+from ponto.calculador.nucleo import periodos_do_resultado
+from ponto.juiz_batida import periodos_do_dia
+from ponto.management.commands.gerar_celulas import montar_dna
+from ponto.models import Batida
+from ponto.motor_calculo_v2 import Motor12x36ComEscala, MotorComercial
+from ponto.services import fechamento
+
+
+class AtaComParDisjuntoTest(TestCase):
+    @classmethod
+    def setUpTestData(cls):
+        cls.empresa = Empresa.objects.create(
+            razao_social='PAR disjunto', cnpj='11222333000900',
+            ativa=True, dia_inicio_competencia=21, regime_trabalhista='clt',
+            janela_he_ativa=False, janela_he_saida_ativa=Fal

[truncado em 20000 de 27050 caracteres]

## 13/12 22:09 · sessao 8b2176b78f20 · - · - · origem=Ronald (tmux)

Entreguei o RED de 104 linhas e o mutante isolado ao agente principal. O teste observa `apurar_por_fatia` dentro de `recalcular_fechamento_mes`, confere a ata real e os IDs julgados e exige a publicação dos dois pares. A sintaxe do RED foi validada por AST. Execução Django e paridade com a main ficam [nao verificado]. `app/ponto/services/fechamento.py:659–687,967–1000` · `app/ponto/calculador/nucleo.py:367–405`

O gabarito elegível é **2 pares, 360 min trabalhados, HE50/HE100 de 120/0**. Nos controles, espera-se apenas o segundo par, **240 min trabalhados e HE50/HE100 de 0/0**. A main e o mutante devem falhar na asserção da lista publicada da competência 11. O seletor legado aceita as duas luzes do segundo par, remove todos os pares do dia e repõe o da ata. `app/ponto/motor_calculo_v2.py:767–795,2143–2160,3758–3760`

## 13/12 22:09 · sessao 5c379b4513ad · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: verde | proximo: Code rodar a suíte com Postgres e conferir os RED com o Opus | onde: app/folha/tests/test_causas.py:412

**J1.** Corrigi a evidência esperada e acrescentei a conferência da ata antes e depois da batida na folga. No caso irmão, a batida das 12:02 ainda ocupa a saída para a pausa, e a parcial dispensa o marco das 17h. No caso com folga, a batida posterior encerra o turno do dia 14 às 12:02 e aciona sua relavra. A batida passa a ocupar a saída das 17h, e os marcos das 12h e 13h ficam apagados. A ata relavrada já vem sem dispensa, e a grade reproduz esse estado. O diagnóstico segue `indeterminado`, com **2 previstos e 1 furo**. `app/folha/tests/test_causas.py:561–599` · `app/ponto/turnos.py:1153–1173,3286` · `app/ponto/signals.py:101–105,159–162` · `app/escala/utils.py:581–582,1372–1378` · `app/escala/services/leitor_celula.py:193–205,543`

**J2.** O teto real de 14/10/2026 é **08:30 para E** e **17:30 para S**, no horário local. O código soma 30 minutos a cada marco e compara com `<= agora`. A fixture anterior caía em `nunca_bateu`, que gravava a ata e retornava antes do recorte do vigia. Acrescentei um turno fechado em 09/10 para alcançar esse recorte. Às **17:29:59.999999**, E está apagada e S está pendente, com a mesma contagem de `lastro.marcos_pendentes`. Às **17:30:00**, as duas estão apagadas e o diagnóstico continua contando **1 previsto e 1 furo**. `app/folha/tests/test_causas.py:412–460` · `app/escala/servico_jornada.py:69–89` · `app/ponto/services/cartorio.py:925–956,970–983,1420–1425,1466,1546,1596–1608` · `app/ponto/services/lastro.py:150–162`

**J3.** Conferi os 11 casos da classe com insumos em memória. No caso da órfã no próprio dia, a ata e a grade registram E apagada, S dispensada e a órfã das 04h. A parcial isolada dá `indeterminado`, com **1/1**. Na janela mista, só o dia comum sustenta “sem batida”, com **2/2**. Reforcei a asserção da dispensa publicada e congelei o relógio também durante a criação dos dados da classe. A correção ficou em `test_causas.py`. `app/folha/tests/test_causas.py:334–355,462–489,490–634` · `app/folha/causas.py:53–74,96–112,153–163`

**RED e mutantes.** Em memória, reproduzi as duas falhas do anexo com a fixture e a expectativa anteriores. Passaram 31 testes do recorte sem banco e as 11 rotinas da classe com persistência e chamada externa do cartório simuladas. Os oito mutantes `c3a` a `c3h` falharam por asserção nesse recorte. Nenhum patch de `x_entrega_c3.md` perdeu o contexto de aplicação nesta volta. Postgres e certificação pelo Code e pelo Opus estão **[nao verificado]**. `x_falhas.txt:1–7` · `app/folha/tests/test_causas.py:28–330,334–634` · `app/escala/tests/test_t41_leitor_celula.py:279` · `app/folha/causas.py:53–163`

- Suprimir o fechamento da pausa sem volta conserva a dispensa e derruba a asserção que exige 12:02 na saída das 17h. Usar todos os furos como “sem batida” faz o mesmo caso sair `dias_trocados` em vez de `indeterminado`. `app/ponto/turnos.py:1153–1173` · `app/folha/causas.py:74,153–161` · `app/folha/tests/test_causas.py:585–599`
- Suprimir `_ata_ate_o_teto` deixa S apagada antes da hora. Trocar `<=` por `<` deixa S pendente no instante inclusivo. Cada mutante derrubou a asserção correspondente. `app/ponto/services/cartorio.py:955,970–983` · `app/folha/tests/test_causas.py:431,450–456`
- Publicar a contagem só quando há pendências suprime a evidência de **1 dispensada e 0 pendentes** no caso da órfã e derruba a asserção acrescentada. `app/folha/causas.py:105–106` · `app/folha/tests/test_causas.py:483`

## 13/12 22:09 · sessao cf40cac1709a · - · - · origem=Ronald (tmux)

A sonda anterior mediu a ausência das duas pontas exatas. Os 39 dias-pessoa e os 4 pares retirados pela ata têm denominadores distintos. Os outros desencontros podem nascer no segundo pareamento, no corte da jornada após montagem ou na publicação agregada de trechos de turno aberto. O recorte financeiro pode reduzir trabalhad​o com as pontas brutas intactas. A contribuição de cada mecanismo para o total da frota fica [nao verificado]. `x_sonda_frota.txt:7` · `app/ponto/motor_calculo_v2.py:553–607,1035–1065,2856–2921,2992–3071,3269–3322`

Enviei ao agente principal a sonda em texto. Ela observa o fechamento em leitura, subtrai da união de trechos julgados a união de pares fechados publicados, descontando apenas as pausas reconhecidas pelo juiz do lado julgado. O numerador usa a classe exata e o ciclo 12x36. A cobertura inclui todos os pares normais e de folga publicados para a pessoa, mesmo com outro dia financeiro ou motor. O85 tem medida própria porque contribui ao fechamento fora da lista publicada de períodos. `app/ponto/services/fechamento.py:415–471,997–1025,1076–1091` · `app/ponto/calculador/nucleo.py:367–405` · `app/ponto/turnos.py:529–578`

A sonda imprime agregados por empresa e competência, contabiliza uma exceção por pessoa por classe e termina com `SONDA_COMPLETA`. A execução fica [nao verificado]. O wrapper usa o `app/` da raiz ou `SONDA_ARVORE`, monta a árvore para leitura e escreve arquivos operacionais e trilha. `bin/sonda_leitura.sh:111–174,216–245`

## 13/12 22:08 · sessao 20d917d6ae68 · - · - · origem=Ronald (tmux)

- O juiz elegível já recebe os papéis da ata. O fechamento prepara o mapa com o lote e entra no contexto da ata. `_turnos_do_juiz` reutiliza esse mapa ou o calcula com as células alimentadas. `parear_turnos` usa o papel por minuto e conserva o instante da batida. O caso de 23/09 continua representável como `07:01–14:59`, com pausa de 59 min e 419 min líquidos. A execução dessa figura pela porta elegível fica [nao verificado]. `app/ponto/services/fechamento.py:416–436` · `app/ponto/motor_calculo_v2.py:1050–1065` · `app/ponto/turnos.py:917–938,1342–1364,1434–1439,1584–1610` · `app/ponto/tests/test_selo_motor_nao_pareia_pelo_tipo_gravado.py:104–118`
- O mapa por minuto tem guardas próprias. Ele se abstém quando uma luz corresponde a mais de uma batida, quando as duas pontas ultrapassam a distância da L-084 ou quando sobras internas tornam a leitura ambígua. O legado recuperava a primeira batida por minuto e usava a guarda `_dentro <= _acesas`. Há diferença de cobertura possível mesmo com ata alinhada. Incidência e impacto [nao verificado]. `app/ponto/turnos.py:1682–1695,1735–1781,1812–1848` · `app/ponto/motor_calculo_v2.py:703–716,739–752,776–795`
- A pausa declarada viaja como `Xi` sem teto máximo e é pareada primeiro. O adaptador elegível aplica o piso de 15 min de `intervalos_do_turno`. O leitor legado copiava a pausa da ata com os instantes das batidas sem esse piso. Uma pausa lavrada de 10 min num 12x36 de 19h a 07h, com todas as quatro luzes e sem outras marcas, expõe o delta de transporte. O cálculo desconta os intervalos recebidos em par integral de mais de 360 min. A execução e a incidência ficam [nao verificado]. `app/ponto/turnos.py:522–529,569–573,825–843,1899–1911` · `app/ponto/adaptador_motor.py:80–85` · `app/ponto/juiz_batida.py:375–399` · `app/ponto/motor_calculo_v2.py:796–832,3314–3351`
- Ata desalinhada, aberta ou vazia já deixava a geometria responder. O mapa segue se abstendo quando não há papel admissível. O DNA pode continuar alimentando os marcos de geometria mesmo sem ata. A igualdade das geometrias integralmente fica [nao verificado], pois o ramo elegível usa a receita do juiz com sinalização do teto do dia. `app/ponto/motor_calculo_v2.py:678–683,718–745,1042–1065` · `app/ponto/juiz_batida.py:240–246,290–299,321–329,351–360` · `app/ponto/turnos.py:1735–1738,1763–1768,1434–1439`
- `_dias_pelo_marco` e `_dias_tipo_divergente` inicializam em zero e o bypass suprime os incrementos. O comando de diagnóstico imprime `_dias_pelo_marco` como dias que a ata explica, então perde visibilidade de cobertura no elegível. Efeito financeiro desses contadores [nao verificado]. `app/ponto/motor_calculo_v2.py:630–638,783–785,1020–1021` · `app/ponto/management/commands/plano_b_no_dinheiro.py:104–124,157–161`
- A preservação do par, papel e pausa já julgados cabe no v6 §§ 0, 1a e 2, P9 e item 17. Curas no transporte e no diagnóstico cabem nesse recorte. O piso monetário de pausa curta tem regra escrita própria, inclusive a confirmação do caso `01:00–01:02`. Uma preferência nova para vereditos realmente incompatíveis exige corte próprio. Para o primeiro fechado disjunto, conservar o veredito do juiz com os papéis da ata atende o transporte contratado sem impor que um par do dia apague o outro. Li L-031/L-032, L-084, L-085, L-087, L-095, L-097, L-132, L-115, R1-A-i, R2b, regra de 23/11, QUATRO item 3, DOIS-BANG-V3 e a versão de HE desde 2026-11. `x_contrato_v6.md:9–12,48–52,78,130,259` · `app/docs/LEIS.md:79–82,115,117–121,155,158,184` · `app/docs/PROMPTS.md:193,1491,2852,3659,3668,3675,3718,3840–3841`

## 13/12 21:58 · sessao 7a62b575dea0 · DP-LOTE-SEM-TRAVA · construtor · origem=Code

RESUMO: achado 1 | proximo: Code verificar as corridas e os três mutantes no PostgreSQL | onde: app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:522

- **D1.** O import de `PerguntaDisputa` foi movido para `_travar_justificativas`. Executei a asserção do A16 sem banco. Ela passou com o import local e falhou ao recolocar o import no topo em memória. `app/ponto/admin.py:28` · `app/core/tests/test_contract_direcao_a16.py:123`
- **D2.** O segundo colaborador do admin recebeu CPF próprio. A mesma fixture é usada nos testes de troca de dono e exclusão em massa. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:591` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:603` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:617`
- **D3.** Mantive a fixture com a lavra real para cobrir a auto-rejeição vista no anexo. As corridas exigem duas gravações da mesma justificativa pelo vencedor, em ordem. A primeira é do admin ou do POST. A segunda é do cartório e grava `status` e `descricao`. A espera é observada só na primeira gravação. Os demais usos continuam exigindo exatamente uma. `x_falhas.txt:7585` · `app/ponto/services/cartorio.py:1858` · `app/ponto/services/justificativa.py:317` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:247` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:522`
- **D4.** Pela leitura do código, a ordem muda o resultado. Com o admin primeiro, a original fica `rejeitada` e o POST devolve o ID de uma nova `pendente`. Com o POST primeiro, ele devolve o ID da original e a edição do admin a deixa `pendente`. Os testes conferem esses estados, o carimbo da célula e a ausência de erros engolidos. Os estados finais no PostgreSQL estão **[nao verificado]**. `app/api/views.py:1952` · `app/ponto/admin.py:47` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:540`

**D5. Mutantes e asserções esperadas**

| Mutante | Teste e asserção que devem derrubá-lo | [nao verificado]
|---|---|
| `01-sem-trava-admin.patch` remove a chamada à trava do admin. `app/mutantes_c9/01-sem-trava-admin.patch:16` | As duas corridas exigem espera no `FOR NO KEY UPDATE` do Colaborador. Os testes de inclusão, troca de dono e exclusão exigem a trava antes da primeira escrita. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:300` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:558` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:578` |
| `02-trava-admin-depois-da-escrita.patch` move a trava para depois de `save_model`. `app/mutantes_c9/02-trava-admin-depois-da-escrita.patch:8` | As duas corridas exigem espera no Colaborador. Inclusão e troca de dono exigem `travou` já na primeira escrita. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:300` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:578` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:596` |
| `03-lavra-falha-na-corrida.patch` injeta `RuntimeError` no registro da ocorrência, depois do save real da auto-rejeição. O sinal absorve a exceção. `app/mutantes_c9/03-lavra-falha-na-corrida.patch:9` · `app/ponto/signals.py:104` | Nas duas corridas, `engolido.assert_not_called()` deve falhar mesmo com as duas chamadas de `save` observadas. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:538` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:540` |

Os três patches passaram em `git apply --check` na raiz da cópia. A verificação sem banco do auxiliar cobriu a espera única, a contagem e a ordem dos saves. A execução das corridas, os testes de troca e exclusão com o CPF corrigido e a morte dos mutantes no PostgreSQL estão **[nao verificado]**. `app/mutantes_c9/01-sem-trava-admin.patch:1` · `app/mutantes_c9/02-trava-admin-depois-da-escrita.patch:1` · `app/mutantes_c9/03-lavra-falha-na-corrida.patch:1` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:247`

## 13/12 21:55 · sessao 38d00861fbe2 · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: verde | proximo: Code rodar a suíte com banco e conferir a raia a73c61dd4 | onde: app/folha/causas.py:51

- **H1.** Mantive os dias previstos, a contagem de um furo por dia com `missing`, a exceção de CADASTRO para `sem_periodo`, a isenção e `_preve`. A régua reconhecida continua prioritária e a fase lavrada da parcial continua alcançável com zero furos. `app/folha/causas.py:32–73` · `app/folha/causas.py:89–135`
- **H2.** `resultado` acrescenta os fatos da parcial à evidência da causa escolhida. A saída registra **0 dispensadas / 1 pendente** quando só há pendência, distingue batida casada de órfã e conserva CADASTRO e zero realizado quando aplicáveis. A lâmpada antiga sem carimbo continua com zero pendências. `app/folha/causas.py:55–62` · `app/folha/causas.py:92–112` · `app/folha/tests/test_causas.py:215–234`
- **H3.** `adesao_zero`, `dias_trocados` e `falta_real` usam a mesma conta. Pendência, batida casada ou órfã no próprio dia retiram o furo parcial da inferência de “sem batida”. Na janela mista, a saída conserva **2 previstos / 2 furos** e atribui “sem batida” ao único dia que sustenta a frase. `app/folha/causas.py:64–74` · `app/folha/causas.py:125–163` · `app/folha/tests/test_causas.py:274–310`

### RED e verificação

- **Pendência.** Na base, a asserção de **0 dispensadas / 1 pendente** falhou tanto no diagnóstico heurístico quanto no retorno da régua. A asserção de fase com **1 previsto / 0 furos** encontrou a causa correta e falhou pela evidência ausente. Em memória, a releitura no teto inclusivo passou de E apagada e S pendente para E e S apagadas, com **1 previsto / 1 furo** nos dois instantes. `app/folha/tests/test_causas.py:254–272` · `app/folha/tests/test_causas.py:312–330` · `app/folha/tests/test_causas.py:416–457` · `app/ponto/services/cartorio.py:945–983`
- **Órfã.** Na base, a parcial isolada saiu `falta_real` com **1/1**. Com órfã também na folga, saiu `dias_trocados` com **1/1**. Nas duas janelas com outro furo, a frase contou dois dias sem batida. O caso com sinais coexistentes falhou pela ausência da evidência do marco apagado. `app/folha/tests/test_causas.py:274–310`
- **Recorte sem banco.** O RED deu **8 falhas de asserção em 4 testes**, sem erros. Com a cura, **31 testes passaram em memória**, incluindo projeção de chave única, lâmpada antiga, CADASTRO, batida casada, zero realizado e igualdade integral sem parcial. Comparei também **50 mil janelas sem parcial** com a base, com igualdade do resultado inteiro. O recorte executou as funções de lavra, projeção e classificação com os insumos de ORM substituídos em memória. `app/folha/tests/test_causas.py:109–194` · `app/folha/tests/test_causas.py:215–330` · `app/escala/tests/test_t41_leitor_celula.py:279`
- **Pendências de verificação.** Os dois testes de persistência pela porta do vigia e a suíte com banco estão **[nao verificado]**. O trecho que recebe a guarda `sem_ata` coincide com a base. O merge efetivo com `a73c61dd4` está **[nao verificado]**. `app/folha/tests/test_causas.py:409–485` · `app/folha/causas.py:145–151` · `app/docs/RELATO-ARQUIVO.md:45894`

### Mutantes

Cada bloco é um patch independente, aplicável com `git apply` na raiz da cópia. Os **8 mutantes c3** e os **20 herdados**, com os ajustes abaixo, falharam por asserção no recorte em memória. `app/folha/tests/test_causas.py:109–194` · `app/folha/tests/test_causas.py:215–330` · `app/escala/tests/test_t41_leitor_celula.py:279`

| Mutante c3 | Regra retirada e asserção que falha |
|---|---|
| `c3a` | Exige dispensa para publicar pendência. Falha a evidência de **0/1**. `app/folha/tests/test_causas.py:268` |
| `c3b` | Publica pendência apenas com zero furos. Falha a evidência de **0/1** com um furo. `app/folha/tests/test_causas.py:268` |
| `c3c` | Retorna a palavra e o texto da régua sem passar por `resultado`. Falha a evidência de pendência. `app/folha/tests/test_causas.py:268` |
| `c3d` | Ignora a órfã na conta residual. Falham `indeterminado` no caso isolado e a frase de um dia sem batida nos casos mistos. `app/folha/tests/test_causas.py:293–295` |
| `c3e` | Ignora a pendência na conta residual. Sai `adesao_zero` onde se espera `indeterminado`. `app/folha/tests/test_causas.py:270` |
| `c3f` | Soma pontas apagadas em vez de dias. Falha a contagem **2/2** com duas pontas apagadas na mesma parcial. `app/folha/tests/test_causas.py:305` |
| `c3g` | Suprime a evidência da órfã. Falha a asserção que a distingue da batida casada. `app/folha/tests/test_causas.py:299` |
| `c3h` | Suprime a evidência do marco apagado. Falha a asserção do furo na saída com pendência. `app/folha/tests/test_causas.py:269` |

**`c3a`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -102,3 +102,3 @@
         fatos.append('%d dia(s) de parcial com batida orfa.' % com_batida_orfa)
-    if dispensadas or pendentes:
+    if dispensadas:
         fatos.append('Nas parciais, %d ponta(s) dispensada(s) e %d pendente(s).' % (dispensadas, pendentes))
```

**`c3b`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -102,2 +102,3 @@
         fatos.append('%d dia(s) de parcial com batida orfa.' % com_batida_orfa)
+    pendentes = pendentes if not n_furo else 0
     if dispensadas or pendentes:
```

**`c3c`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -122,3 +122,3 @@
     if cls in DA_REGUA:
-        return resultado(causa=DA_REGUA[cls], evidencia=(regua or {}).get('evidencia') or cls)
+        return dict(base, causa=DA_REGUA[cls], evidencia=(regua or {}).get('evidencia') or cls)
 
```

**`c3d`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -67,3 +67,3 @@
             furos_parciais += 1
-            if not (pendentes_no_dia or casada or orfa):
+            if not (pendentes_no_dia or casada):
                 furos_parciais_sem_batida += 1
```

**`c3e`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -67,3 +67,3 @@
             furos_parciais += 1
-            if not (pendentes_no_dia or casada or orfa):
+            if not (casada or orfa):
                 furos_parciais_sem_batida += 1
```

**`c3f`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -66,3 +66,3 @@
         elif _miss(d):
-            furos_parciais += 1
+            furos_parciais += _miss(d)
             if not (pendentes_no_dia or casada or orfa):
```

**`c3g`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -100,4 +100,2 @@
         fatos.append('%d dia(s) de parcial com batida casada.' % com_batida_casada)
-    if com_batida_orfa:
-        fatos.append('%d dia(s) de parcial com batida orfa.' % com_batida_orfa)
     if dispensadas or pendentes:
```

**`c3h`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -96,4 +96,2 @@
         fatos.append('%d dia(s) previsto(s), %d com cobertura parcial e zero minuto realizado.' % (n_prev, len(parciais)))
-    if furos_parciais:
-        fatos.append('%d dia(s) de parcial com marco apagado.' % furos_parciais)
     if com_batida_casada:
```

### Patches c2 refeitos

Continuam aplicáveis `m01`, `m04`, `m05`, `m11`, `m14`, `m15` e `n1` do anexo. Entre eles, `m11` retira a prioridade da régua, `m15` altera `realizado_zero` no legado e `n1` suprime a chave projetada. `app/folha/causas.py:35–49` · `app/folha/causas.py:121–123` · `app/folha/causas.py:145–150` · `app/escala/services/leitor_celula.py:203–204`

Os 13 abaixo deixaram de aplicar e foram refeitos. `m02` a `m08` exercitam previsão, `missing`, CADASTRO e zero realizado. `m09` e `m10` exercitam o juiz de batida casada. `m12`, `m13` e `n3` exercitam a fase, inclusive com zero furos. `n2`, `n4` e `n5` exercitam respectivamente a lâmpada antiga, o retorno com todos os furos sustentados por fatos da parcial e a contagem de pendência. `app/folha/tests/test_causas.py:109–179` · `app/folha/tests/test_causas.py:215–249` · `app/folha/tests/test_causas.py:312–330`

**`m02`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -89,3 +89,3 @@
     _preve = any((d.get('minutos_previstos') or 0) or (d.get('celulas') or [])
-                 for d in prev)
+                 for d in trabalho)
 
```

**`m03`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -65,3 +65,3 @@
             cadastro.append(d)
-        elif _miss(d):
+        elif any(not c.get('hora') for c in celulas):
             furos_parciais += 1
```

**`m06`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -65,3 +65,3 @@
             cadastro.append(d)
-        elif _miss(d):
+        if _miss(d):
             furos_parciais += 1
```

**`m07`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -133,3 +133,3 @@
 
-    if zero_realizado_parcial or (not n_furo and furos_cadastro):
+    if zero_realizado_parcial:
         return resultado(causa='indeterminado')
```

**`m08`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -133,3 +133,3 @@
 
-    if zero_realizado_parcial or (not n_furo and furos_cadastro):
+    if not n_furo and furos_cadastro:
         return resultado(causa='indeterminado')
```

**`m09`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -59,3 +59,3 @@
         dispensadas += sum(bool(c.get('dispensada')) for c in celulas)
-        casada = bool(_celulas_com_hora(celulas))
+        casada = False
         orfa = bool(d.get('orfas'))
```

**`m10`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -59,3 +59,3 @@
         dispensadas += sum(bool(c.get('dispensada')) for c in celulas)
-        casada = bool(_celulas_com_hora(celulas))
+        casada = any(c.get('hora') for c in celulas)
         orfa = bool(d.get('orfas'))
```

**`m12`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -124,3 +124,3 @@
 
-    fase_parcial = any(d.get('sem_ancora') for d in parciais)
+    fase_parcial = False
     if furos_para_causa == n_prev and not com_orfa and not fase_parcial:
```

**`m13`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -128,3 +128,3 @@
     if n_furo or fase_parcial:
-        n_sem_ancora = sum(1 for d in prev if d.get('sem_ancora'))
+        n_sem_ancora = sum(1 for d in trabalho if d.get('sem_ancora'))
         if n_sem_ancora:
```

**`n2`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -56,3 +56,3 @@
         celulas = [c for c in d.get('celulas') or [] if isinstance(c, dict)]
-        pendentes_no_dia = sum(bool(c.get('pendente')) for c in celulas)
+        pendentes_no_dia = sum(1 for c in celulas if c.get('hora_prevista') and c.get('acesa_lavrada', False) is None)
         pendentes += pendentes_no_dia
```

**`n3`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -127,3 +127,3 @@
         return resultado(causa='adesao_zero', evidencia='nenhuma batida em %d dia(s) previsto(s)' % n_prev)
-    if n_furo or fase_parcial:
+    if n_furo:
         n_sem_ancora = sum(1 for d in prev if d.get('sem_ancora'))
```

**`n4`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -153,4 +153,2 @@
     # 4. furo real, sem veredito de escala
-    if not furos_para_causa:
-        return resultado(causa='indeterminado')
     _folga_bat = [d for d in uteis if d.get('tipo_dia') == 'folga' and d.get('orfas')]
```

**`n5`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -57,3 +57,3 @@
         pendentes_no_dia = sum(bool(c.get('pendente')) for c in celulas)
-        pendentes += pendentes_no_dia
+        pendentes += 0
         dispensadas += sum(bool(c.get('dispensada')) for c in celulas)
```

## 13/12 21:49 · sessao 59dc101ae478 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 3 | proximo: conferir os REDs e a lavra em base de teste | onde: app/ponto/tests/test_par_pelo_turno_v6_volta2.py:32

Escrevi a candidata na cópia a partir de `f07a836191c62838bf8cea66199bc2f39836bcb2`. A versão HE 6 entra na competência empresarial 11/2026. A fábrica exige classe exata `Motor12x36ComEscala` e ciclo `12x36`. A impressão do cartório continua lendo a versão pelo assunto `cartorio`. Os dois testes da volta 1 conservam suas expectativas. [Fábrica](/home/ronald/wt-codex-par-pelo-turno-212600/app/core/regua_cct.py:428) · [Cartório](/home/ronald/wt-codex-par-pelo-turno-212600/app/ponto/services/cartorio.py:162) · [Fronteira](/home/ronald/wt-codex-par-pelo-turno-212600/app/ponto/tests/test_par_pelo_turno_fronteira.py:473) · [Acervo](/home/ronald/wt-codex-par-pelo-turno-212600/app/ponto/tests/test_par_pelo_turno_acervo.py:123)

A sonda em memória observou **C37 HE 120/240**, **C28 N 1.500 com prorrogação e 480 sem**, **C9 fechado em 540**, corte em **26 h + 1 s** e base de banco de **244 min** na figura sem C9. Executou também a pausa declarada da ata e os dois fechos auxiliares. Os 17 arquivos passaram na análise sintática e o `git diff --check` passou. As execuções Django ficaram **[nao verificado]**. `manage.py:11` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:60,81,117,161,172,184`

### Casos e resultados

| Caso | Caminho | Etiqueta | Esperado na raia | Esperado na main | Candidata |
|---|---|---|---|---|---|
| D1 · porta e corte 21–20 | Régua → fábrica → juiz. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:32` | `regra_vigente` | A versão é fornecida como consulta por dia. Ordem e virada [nao verificado]. `raia/app/core/regua_cct.py:437,462` | Outubro em v4. Os dois caminhos elegíveis ainda sem v6. `app/ponto/services/cartorio.py:162` | Asserções escritas para as duas entradas da fábrica, simples, 6x1, versão ausente e corte. Execução [nao verificado]. |
| D2 · P12 e falha | Espelho → duas fatias com a mesma instância → Gestão. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:201,275` | `regra_vigente` | Foto tardia descrita no anexo. `x_casos_e_itens.md:54` | O carregador é acionado pela janela do par. `app/ponto/motor_calculo_v2.py:1828` no hash-base | Teste cobra `240/0/30 → 270/30/0` nas duas fatias e recusa automática somente com consulta respondida. Execução [nao verificado]. |
| D3 · C9, 26 h e pausa da ata | Juiz e adaptador. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:81,172,184` | `regra_vigente` | Fechado com C9 em 540. `raia/app/ponto/turnos.py:1613` | Em memória, 540 separado pelo teto diário. `app/ponto/turnos.py:1453` no hash-base | Em memória, 540 fechado com C9, 26 h fecha e 26 h + 1 s separa. Pausa declarada e fechos auxiliares observados. |
| D4 · C04, C05, C38 e vão de 345 | Juiz → dia financeiro. `app/ponto/tests/test_par_pelo_turno_fronteira.py:426` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:101,148` | `regra_vigente` | Borda exata de feriado [nao verificado]. | Borda legada inclusiva. `app/ponto/motor_calculo_v2.py:2667` no hash-base | Teste cobra feriado em `359:59`, `360:00` e `360:01`, além de `23:30 → 05:15` com saída financeira às 23h. Execução [nao verificado]. |
| D5 · C28 e fragmentação | Partição → noturno → Gestão. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:117,130` | `regra_vigente` | União prevista pela implementação da raia. `raia/app/ponto/motor_calculo_v2.py:105,117` | Em memória, a soma com prorrogação dá N1.560. `app/ponto/motor_calculo_v2.py:82` no hash-base | Em memória, N1.500 ou N480, com fatores 1 e 8/7. Teste da ponta cobra 70 s consolidados em 1 min. Execução Django [nao verificado]. |
| D6 · C37 e banco 244 | Fábrica → pares → HE → mensal e `DiaPago`. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:60,161,249` | `regra_vigente` | HE120/240 se a raia conservar os dois pares e alimentar a versão. `raia/app/ponto/motor_calculo_v2.py:3315,3331` | Em memória, HE240/0 por par. `app/ponto/motor_calculo_v2.py:3147` no hash-base | Em memória, HE120/240, N360 e T244 na figura sem C9. Lavra e idempotência [nao verificado]. |
| D7 · C9 com dobra | CCT → mensal, calculador, `DiaPago`, lista e snapshot. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:323` | `regra_vigente` | A lista ainda apresenta o fechado como separado. `x_casos_e_itens.md:66` | Separação legada pelo teto. `app/ponto/turnos.py:1453` no hash-base | Fixture cobra T540, HE100 zero antes do `sim`, HE100 540 após a decisão e os mesmos IDs no snapshot. Execução [nao verificado]. |
| D8 · 4d, O85 e acervo | Fronteira, lavra e portas de leitura. `app/ponto/tests/test_par_pelo_turno_fronteira.py:179` · `app/ponto/tests/test_par_pelo_turno_acervo.py:123` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:362` | `compatibilidade_temporaria` | REDs e controles comparativos [nao verificado]. | Expectativas existentes da volta 1. | Teste novo cobra crédito único do par atribuído à véspera elegível. Execução comparativa [nao verificado]. |

### Bloqueios para a conferência

1. **Django indisponível na cópia.** O comando parou ao importar `django.core`, antes de alcançar as fixtures. Ficam pendentes a sequência raia → main → candidata, o RED-CERTO pela porta real e a persistência de mensal, `DiaPago` e snapshot. O caso de dobra em folga precisa de prova própria pelo caminho de `particionar_ft`. `manage.py:11` · `app/ponto/calculador/regras.py:398` · `app/ponto/services/dia_pago.py:139,394` · [nao verificado]
2. **Selo anterior fora da lista de escrita.** `test_o219_versao_da_regra.py` exige que `REGRA_VERSOES` seja exatamente a tupla de cinco versões. A declaração exigida pelo brief acrescenta a sexta e preserva a seleção da versão 5 para o cartório. O selo precisa conferir o conteúdo por assunto. `app/ponto/tests/test_o219_versao_da_regra.py:79` · `app/ponto/services/cartorio.py:162,305`
3. **Gabaritos combinados e pontos do motor pendentes.** Para col278 falta confirmar o grupo, a partição e a decisão aplicada. Para col442 falta o destino financeiro do primeiro fechado. Para col570 faltam envelope, C9 e split noturno. Para col820 faltam o crédito do primeiro par e a composição por vínculo. Para col876 falta confirmar a foto e o grupo da candidata. Para col599, col788 e col992 faltam as publicações completas de destino, incluindo o terceiro fechado de col788 e a partição de col992. No motor, a linha **3073 do hash-base** ainda precisa de conferência para o caso de pausa na entrada autorizada com fim da base igual ao fim creditado. A extensão posicional de dois abertos e a publicação completa do trecho fechado em turno aberto também ficam pendentes. `x_gabarito_e_limites_do_motor.md: seção 1` · `x_saida_casos.txt:161` · `app/ponto/motor_calculo_v2.py:3073,2783–2857` no hash-base · [nao verificado]

### Mutantes

Os trechos abaixo estão em formato `git apply --unidiff-zero`, a partir da raiz da cópia. Cada hunk é uma mutação independente e foi conferido com `git apply --check`. A sonda em memória observou os efeitos dos mutantes de **26 h + 1 s**, **união noturna** e **faixa de 120**. A execução dos outros mutantes pelos testes Django está [nao verificado]. `app/ponto/turnos.py:1504` · `app/ponto/motor_calculo_v2.py:123,2157`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -123 +123 @@
-    return _uniao_de_trechos(janelas)
+    return tuple(janelas)
@@ -903 +903 @@
-        if type(self) is Motor12x36ComEscala and getattr(tipo_escala, 'tipo_ciclo', None) == '12x36':
+        if isinstance(self, Motor12x36):
@@ -906 +906 @@
-            self.he_por_jornada = versao_he is not None and versao_he >= VERSAO_HE_POR_JORNADA
+            self.he_por_jornada = True
@@ -2157 +2157 @@
-            saldo_50 -= p.minutos_extra_50
+            saldo_50 = 120.0
@@ -2697 +2697 @@
-            foto = getattr(self, '_foto_he_da_passagem', Ellipsis)
+            foto = Ellipsis
@@ -2891 +2891 @@
-                        data_jornada = dia_da_virada
+                        data_jornada = _prev_dj
@@ -2892,2 +2892 @@
-                    elif not cobertura and not (
-                            self.he_por_jornada and _gap_h == 6 and self.eh_feriado(_prev_dj)):
+                    elif not cobertura:
@@ -2912 +2912,2 @@
-            _prev_fim = localizar(saida_julgada) if saida_julgada else None
+            _prev_fim = (self._janela_do_par(entrada_local, localizar(saida))[1]
+                         if self.he_por_jornada and saida else localizar(saida_julgada))
@@ -3082 +3082 @@
-                self._apurar_he_por_jornada(dia, pares)
+                pass
@@ -3086 +3086 @@
-                    saldo = p.minutos_trabalhados - p.minutos_extra
+                    saldo = _trabalhado_da_base_da_he(p) - p.minutos_extra
@@ -3293 +3293 @@
-            periodo.he_retida_c9 = periodo.c9 is not None and estado != 'autorizado'
+            periodo.he_retida_c9 = False
--- a/app/core/regua_cct.py
+++ b/app/core/regua_cct.py
@@ -443 +443 @@
-    kwargs['versao_he'] = versao_para(competencia_he or competencia,
+    kwargs['versao_he'] = versao_para((competencia_he or competencia).replace(day=1),
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1116 +1116 @@
-        teto_s = ENVELOPE_FECHO_SEGUNDOS if teto_do_dia_sinaliza else _teto_s_da_jornada(marcos, cont_max_s)
+        teto_s = _teto_s_da_jornada(marcos, cont_max_s)
@@ -1210 +1210 @@
-        teto_s = ENVELOPE_FECHO_SEGUNDOS if teto_do_dia_sinaliza else _teto_s_da_jornada(marcos, cont_max_s)
+        teto_s = _teto_s_da_jornada(marcos, cont_max_s)
@@ -1503 +1503 @@
-                if teto_do_dia_sinaliza:
+                if False:
@@ -1504 +1504 @@
-                    _teto_fecho, _do_dia_fecho = ENVELOPE_FECHO_SEGUNDOS, False
+                    _teto_fecho, _do_dia_fecho = ENVELOPE_FECHO_SEGUNDOS + 1, False
@@ -1610 +1610 @@
-                         papel_por_minuto=papel_por_minuto, teto_do_dia_sinaliza=teto_do_dia_sinaliza)
+                         papel_por_minuto=None, teto_do_dia_sinaliza=teto_do_dia_sinaliza)
--- a/app/ponto/janela_he.py
+++ b/app/ponto/janela_he.py
@@ -219 +219 @@
-            ponta['segundos'] += segundos
+            ponta['segundos'] += round(segundos / 60) * 60
--- a/app/ponto/services/ponta_pequena.py
+++ b/app/ponto/services/ponta_pequena.py
@@ -100,2 +100 @@
-            tot['consulta de HE indisponível'] += 1
-            continue
+            _m = 25
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -637 +637 @@
-            rubricas_motor=rubricas_motor.get(k),
+            rubricas_motor=None,
--- a/app/ponto/services/teto_na_lista.py
+++ b/app/ponto/services/teto_na_lista.py
@@ -114 +114 @@
-                        **({'estado': p['estado'], 'entrada_id': p['entrada'].pk, 'saida_id': p['saida'].pk}
+                        **({'estado': 'separado', 'entrada_id': p['entrada'].pk, 'saida_id': p['saida'].pk}
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -460,0 +461,2 @@
+            if _campo == 'periodos':
+                _ja.extend(_valores)
@@ -1062 +1062 @@
-            if marcas_he:
+            if False:
```

Pauta, quatro vetos de escrita, portão TXT, registros do pouso e impacto das competências 11 e 12 seguem para a volta 3. A guarda existente continua restrita e a leitura do acervo é a prova prevista nesta volta. `x_contrato_v6.md: seção Voltas` · `app/ponto/services/fechamento.py:39` · `app/ponto/tests/test_par_pelo_turno_acervo.py:123`

## 13/12 21:49 · sessao 395a34b11b02 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado 1 | proximo: medir os rastros na sombra | onde: app/chamados/reconciliador.py:1976

**1. Estoque vazio.** Não prova que ninguém foi atingido. O seletor só vê pergunta sem destino, sem carimbo e com disputa aberta. A emissão e o caminho da batida chamam a mesma porta. Uma costura bem-sucedida ou um carimbo c1 já tira a pergunta desse estoque. O anexo mostrou vazio para as empresas 2, 3 e 4 de 10 a 12/2026. Setembro e o total de escritas passadas ficam [nao verificado]. (`app/chamados/reconciliador.py:1755`, `app/chamados/reconciliador.py:1857`, `app/chamados/services/disputa_emissao.py:469`, `app/ponto/signals.py:242`, `x_saida_5.txt:3`)

**2. Rastros gravados.**

| Ramo | O que fica |
|---|---|
| Destino vivo | FK `chamado_destino`, `data_evento` se a pergunta estava sem dia, e `veredito_lavrado`, `julgado_em`, `janela_expira_em`. A mudança acorda o outbox da célula. A auditoria `religar_celula_da_pergunta` aparece quando a FK da **célula** passa de nula a preenchida. O save comum do destino fica sem auditoria própria. (`app/chamados/services/fio.py:1088`, `app/chamados/services/fio.py:1172`, `app/chamados/services/fio.py:1252`, `app/chamados/signals.py:267`) |
| HIST | A mesma costura, seguida do S128. O laço do destino pula a pergunta que o C7 dá por trancada. Quando carimba, grava a via do fato, o instante e o autor, relavra o veredito e, se houver texto e couber, grava resposta/validação e seus atos em `DecisaoPergunta`. O S128 também pode fechar disputa ou carimbar pergunta sem credor em outro laço, com trilha própria. A cerca da entregue pode desfazer a costura junto com o fecho. (`app/chamados/reconciliador.py:2002`, `app/chamados/services/disputa_emissao.py:2196`, `app/chamados/services/disputa_emissao.py:2265`, `app/chamados/services/disputa_emissao.py:2312`, `app/chamados/models.py:3740`, `app/chamados/models.py:3783`) |
| c1 | `via_resolucao='sem_turno_aberto'`, `materializada_em` e `materializada_por`. Essa chamada só grava o carimbo. Se a disputa fechar, ficam `fechada_em`, autor, resolução e auditoria `disputa_fechada`. O C6 dá a pergunta por morta quando lê a tranca, e o c1 usa essa resposta para seguir até o carimbo. (`app/chamados/reconciliador.py:402`, `app/chamados/juizes.py:1634`, `app/chamados/models.py:3665`, `app/chamados/models.py:3753`, `app/chamados/models.py:2333`) |
| c2 | No nascimento ficam `criado_em`, `contexto_json.data_turno`, `origem='reconciliador_c2'` e a trilha `nascimento_chamado`. No renascimento, a transição e a nota datada são da porta genérica, compartilhada com outros emissores. Se a costura passar, grava os campos do primeiro ramo e pode religar a célula. O chamado pode já ter sido gravado quando a costura retorna recusa. (`app/chamados/reconciliador.py:879`, `app/chamados/reconciliador.py:1100`, `app/chamados/reconciliador.py:1144`, `app/chamados/models.py:80`, `app/chamados/models.py:306`, `app/chamados/models.py:1038`, `app/chamados/models.py:1088`, `app/chamados/models.py:1840`) |

**Tranca no instante.** Dá para confirmar casos com assinatura do ramo, dia identificável e carimbo dentro do último intervalo de tranca preservado. Para a costura simples, a FK pode vir do nascimento da pergunta e `julgado_em` pode ser sobrescrito por outra lavra. Retrancar também sobrescreve `fechado_em` e limpa `reaberto_em`. O melhor teto **do acervo rastreável** é a união dos pares pessoa–dia compatíveis com os rastros e com uma competência que conserva registro de tranca, incluindo as reabertas. Pessoas com dia indeterminado entram à parte. O teto histórico de toda a produção fica [nao verificado]. (`app/chamados/services/disputa_emissao.py:454`, `app/chamados/veredito_lavrado.py:283`, `app/ponto/services/fechamento.py:1714`, `app/ponto/services/fechamento.py:1743`, `app/ponto/views.py:1567`)

**3. Entrada de obra.**

- **Já faz?** Parcialmente. O S128 protege o carimbo no laço do destino. O C7 limita o alcance novo, mas o HIST em dia trancado volta ao casamento antigo por igualdade, e o c1 ainda pode carimbar. A guarda de alcance novo do c2 só é exigida para os motivos fora de `MOTIVOS_C1`. (`CLAUDE.md:233`, `app/chamados/reconciliador.py:1000`, `app/chamados/reconciliador.py:1098`, `app/chamados/reconciliador.py:1950`, `app/chamados/reconciliador.py:1964`, `app/chamados/services/disputa_emissao.py:2198`)
- **Quanto afeta?** Pessoas, dias e efeito em dinheiro exportado [nao verificado]. O número de pessoas e dias fica para a sonda. (`CLAUDE.md:235`, `app/docs/BACKLOG.md:954`)
- **Cabe na origem?** Sim. A emissão e a batida convergem em `reatar_pergunta_orfa`. O encaixe é reaproveitar o juiz de tranca antes da primeira escrita de cada ramo, com o dia do fato daquele ramo. No HIST isso precisa ocorrer antes da costura, pois o S128 vem depois. (`CLAUDE.md:236`, `app/chamados/services/disputa_emissao.py:469`, `app/chamados/reconciliador.py:1883`, `app/chamados/reconciliador.py:2002`, `app/chamados/juizes.py:1161`)

**4. Sonda.** O bloco emite só agregados. `certo` exige assinatura direta de c1 ou nascimento c2, instante dentro do último intervalo gravado e ausência de toque reconhecido pelo juiz. `incerto` inclui o restante do teto rastreável. A competência usa o corte e a empresa do cadastro da foto. A atribuição histórica em caso de transferência ou mudança de corte fica [nao verificado]. O executável `bin/sonda_leitura.sh --sombra <arquivo.py>` cria temporário e registra a execução em log local. A sonda ficou no chat e sua execução está [nao verificado]. (`app/ponto/janelas.py:72`, `app/colaboradores/views.py:1467`, `app/chamados/juizes.py:1243`, `app/chamados/juizes.py:1413`, `bin/sonda_leitura.sh:56`, `bin/sonda_leitura.sh:216`, `bin/sonda_leitura.sh:248`)

```python
import logging
from collections import Counter, defaultdict
from datetime import date

from django.db import connection, transaction
from django.db.models import Case, CharField, Exists, OuterRef, Q, When
from django.db.models.fields.json import KeyTextTransform, KeyTransform

from chamados.catalogo.modulos import MOTIVOS, MOTIVOS_APOSENTADOS
from chamados.juizes import _admin_tocou_os_dias_depois, dias_trancados
from chamados.models import ChamadoColaborador, FollowupChamado, PerguntaDisputa
from chamados.reconciliador import _MOTIVOS_REATAVEIS
from chamados.services.fio import ACAO_RECHAVEAR
from colaboradores.models import Colaborador, Empresa
from core.models import LogAuditoria
from escala.models import CelulaDia
from ponto.janelas import janela_atual
from ponto.models import PeriodoFechado

ANO, MESES = 2026, (9, 10, 11, 12)
C1 = PerguntaDisputa.VIA_SEM_TURNO_ABERTO
C2 = "reconciliador_c2"
RELIGAR = "religar_celula_da_pergunta"
erros = Counter()


def data(raw):
    if raw in (None, "", "None"):
        return None
    try:
        return raw if isinstance(raw, date) else date.fromisoformat(str(raw)[:10])
    except (TypeError, ValueError) as exc:
        erros[type(exc).__name__] += 1
        return None


def consultar(juiz, itens):
    respostas = []
    for inicio in range(0, len(itens), 500):
        lote = itens[inicio:inicio + 500]
        try:
            with transaction.atomic():
                resultado = juiz(lote)
        except Exception as exc:
            erros[type(exc).__name__] += 1
            resultado = [None] * len(lote)
        respostas.extend(resultado)
    return respostas


def medir():
    empresas = Empresa.objects.only("pk", "dia_inicio_competencia").in_bulk()
    colabs = Colaborador.objects.only("pk", "empresa").in_bulk()
    for c in colabs.values():
        if c.empresa_id in empresas:
            c.empresa = empresas[c.empresa_id]

    periodos = {
        (p.empresa_id, p.mes): p
        for p in PeriodoFechado.objects.filter(ano=ANO, mes__in=MESES).only(
            "empresa", "mes", "fechado_em", "reaberto_em"
        )
    }
    pares, provas, sem_dia = defaultdict(set), defaultdict(set), defaultdict(set)

    def registrar(cid, datas, dia_forte=None, instante=None):
        c = colabs[cid]
        dias = {d for raw in datas if (d := data(raw)) is not None}
        if not dias:
            for mes in MESES:
                chave = (c.empresa_id, mes)
                if chave in periodos:
                    sem_dia[chave].add(cid)
        for dia in dias:
            fim = janela_atual(dia, c.empresa)[1]
            chave = (c.empresa_id, fim.month)
            if fim.year != ANO or chave not in periodos:
                continue
            par = (cid, dia)
            pares[chave].add(par)
            pf = periodos[chave]
            if (dia == dia_forte and instante and pf.fechado_em < instante
                    and (pf.reaberto_em is None or instante < pf.reaberto_em)):
                provas[chave].add(par)

    # fio.py:1103 e :1374. A auditoria da célula é compartilhada.
    mudancas, religacoes = defaultdict(set), defaultdict(set)
    trilha = LogAuditoria.objects.filter(
        modelo="PerguntaDisputa", objeto_id__isnull=False,
        acao__in=(ACAO_RECHAVEAR, RELIGAR),
    ).order_by()
    for pid, acao, antes, depois in trilha.values_list(
        "objeto_id", "acao", "valor_antes", "valor_depois"
    ).iterator(chunk_size=2000):
        if acao == ACAO_RECHAVEAR:
            mudancas[pid].update(((antes or {}).get("data_evento"),
                                  (depois or {}).get("data_evento")))
        elif isinstance((depois or {}).get("celula_id"), int):
            religacoes[pid].add(depois["celula_id"])
    celulas = dict(CelulaDia.objects.filter(
        pk__in={pk for ids in religacoes.values() for pk in ids}
    ).values_list("pk", "data"))

    ref = Case(*(When(motivo=m, then=KeyTextTransform(
        "data", KeyTransform(m, "disputa__contexto")
    )) for m in _MOTIVOS_REATAVEIS), output_field=CharField())
    prefixo = "chamado_destino__"
    data_catalogo = Case(*(When(
        **{prefixo + "modulo_origem": modulo},
        then=KeyTextTransform(spec["chave_data"], prefixo + "contexto_json"),
    ) for modulo, spec in {**MOTIVOS_APOSENTADOS, **MOTIVOS}.items()
        if spec.get("chave_data")), output_field=CharField())
    perguntas = PerguntaDisputa.objects.filter(
        motivo__in=_MOTIVOS_REATAVEIS, conversa=False,
    ).filter(
        Q(chamado_destino__isnull=False)
        | Q(via_resolucao__in=(C1, "completude_turno", "adesao", "chamado_encerrado",
                               PerguntaDisputa.VIA_CADASTRO_FOLGA,
                               PerguntaDisputa.VIA_AUSENCIA_DIA))
        | Q(disputa__resolucao__startswith="Reconciliador: sem turno aberto no dia;")
        | Q(pk__in=trilha.values("objeto_id"))
    ).annotate(ref_sonda=ref, data_catalogo_sonda=data_catalogo).order_by()
    for pid, cid, dia, cel, destino, via, em, ref_dia, cel_dest, cat, ctx in (
        perguntas.values_list(
            "pk", "disputa__colaborador_id", "data_evento", "celula__data",
            "chamado_destino_id", "via_resolucao", "materializada_em", "ref_sonda",
            "chamado_destino__celula__data", "data_catalogo_sonda",
            "chamado_destino__contexto_json__data_turno",
        ).iterator(chunk_size=2000)
    ):
        dias_auditados = [celulas.get(pk) for pk in religacoes.get(pid, ())]
        dia_c1 = dia if via == C1 and not destino and pid not in mudancas else None
        registrar(cid, [dia, cel, ref_dia, cel_dest, cat, ctx,
                       *mudancas.get(pid, ()), *dias_auditados], dia_c1, em)

    # reconciliador.py:880 e models.py:1088. A nota de renascimento é genérica.
    nota = FollowupChamado.objects.filter(
        chamado_id=OuterRef("pk"), autor_tipo="sistema",
        conteudo__startswith="Reaberto: a premissa que originou este chamado voltou a ser",
    )
    chamados = ChamadoColaborador.objects.filter(modulo_origem="batida_ausente").filter(
        Q(contexto_json__origem=C2) | Q(Exists(nota))
    ).order_by()
    for cid, origem, ctx, cel, em in chamados.values_list(
        "colaborador_id", "contexto_json__origem", "contexto_json__data_turno",
        "celula__data", "criado_em",
    ).iterator(chunk_size=2000):
        dia_ctx = data(ctx)
        dia_c2 = dia_ctx if origem == C2 and (cel is None or cel == dia_ctx) else None
        registrar(cid, [dia_ctx, cel], dia_c2, em)

    def totais(conjunto, pessoas_sem_dia=()):
        return {
            "pessoas": len({cid for cid, _ in conjunto} | set(pessoas_sem_dia)),
            "dias": len({dia for _, dia in conjunto}),
            "pessoa_dia": len(conjunto),
            "pessoas_sem_dia": len(pessoas_sem_dia),
        }

    for empresa_id in sorted(empresas):
        for mes in MESES:
            chave = (empresa_id, mes)
            universo = sorted(pares[chave])
            hoje = {
                par for par, sim in zip(universo, consultar(
                    dias_trancados, [(colabs[cid], dia) for cid, dia in universo]
                )) if sim is True
            }
            pf = periodos.get(chave)
            certos = provas[chave] & hoje
            if pf is not None and pf.reaberto_em is not None:
                historicos = sorted(provas[chave])
                tocados = consultar(_admin_tocou_os_dias_depois, [
                    (colabs[cid], dia, pf.fechado_em) for cid, dia in historicos
                ])
                certos = {par for par, tocou in zip(historicos, tocados) if tocou is False}
            print({
                "empresa_id": empresa_id, "competencia": f"{mes:02d}/{ANO}",
                "certo": totais(certos),
                "incerto": totais(pares[chave] - certos, sem_dia[chave]),
                "teto_rastreavel": totais(pares[chave], sem_dia[chave]),
                "trancado_hoje_C7": totais(hoje),
            })


nivel = logging.root.manager.disable
try:
    logging.disable(logging.CRITICAL)
    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        medir()
except Exception as exc:
    erros[type(exc).__name__] += 1
    print({"medicao_interrompida": True})
finally:
    logging.disable(nivel)
    print({"erros_por_classe": dict(sorted(erros.items()))})
    print("SONDA_COMPLETA")
```

_3192 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
