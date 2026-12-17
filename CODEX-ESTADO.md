# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 20:38** · publicado em **17/12/2026 20:38** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 20:38 · sessao 221552c12edd · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | proximo: executar a decomposicao na sombra | onde: app/ponto/services/fechamento.py:2185

### Desenho da medida

Há duas particularidades importantes na cópia.

- `registrar_batida` dispensa request, mas devolve uma batida existente antes de alcançar o mensal. Repetir diretamente as batidas gravadas de 16/12 mediria predominantemente a deduplicação. (`app/ponto/registro_batida.py:171-205`)
- O mensal é agendado por `on_commit`. Uma transação desfeita descartaria o callback. O roteiro precisa executar explicitamente o callback real enquanto a transação de ensaio ainda está aberta. (`app/ponto/services/fechamento.py:2178-2219`)

Por isso, o roteiro contém duas medidas por batida gravada.

| Medida | Caminho real |
|---|---|
| `registrar` | Remoção preparatória pela porta autorizada de ensaio, seguida de `registrar_batida`, cronometrado integralmente. (`app/ponto/registro_batida.py:171-230,483-489`) |
| `reapresentar` | Reapresentação do `post_save` da batida existente, seguida da porta original do mensal, conservando os dias lavrados pelos sinais. (`app/ponto/signals.py:45-58,167-171,245-279`, `app/ponto/registro_batida.py:30-52,254-262`) |

A primeira mede inclusive o plantio. A segunda permite conferir os custos dos efeitos sobre a fotografia existente. A equivalência de ambas com a fotografia imediatamente anterior ao POST original permanece [nao verificado].

### Roteiro completo

```python
# PILHA-DA-BATIDA-RECALCULO-INLINE
# Execucao exclusivamente na sombra.
# Roteiro proposto por leitura da copia; executabilidade [nao verificado].
#
# 16/12: medida. 15/12: conferencia sem ajuste.
# app/docs/CORTES.md:710

import io
import os
import sys
import json
import logging

from collections import Counter, defaultdict
from contextlib import contextmanager, ExitStack, redirect_stdout, redirect_stderr
from datetime import date, datetime, time, timedelta
from functools import wraps, lru_cache
from time import perf_counter
from unittest.mock import patch
from zoneinfo import ZoneInfo

from django.conf import settings
from django.db import connection, transaction
from django.db.models.signals import post_save

from colaboradores.models import Colaborador
from ponto.models import Batida, FechamentoMensal
from escala.models import CelulaDia, EventoCelula
from chamados.models import ChamadoColaborador, PerguntaDisputa

from ponto import registro_batida as registro
from ponto.services import fechamento, dia_pago, cartorio
from ponto.services.efeito_mensal import EfeitoMensalDeUmDia
from ponto.portas import celula
from ponto.janelas import janela_fechamento
from ponto.management.commands.detectar_ausencias import Command
from folha import export
from chamados.services import disputa_emissao
from chamados.services.trava_do_colaborador import _TravaDoColaborador
from chamados import push_utils, fcm_utils [nao verificado]


DIAS = [date(2026, 12, 16), date(2026, 12, 15)]
FUSO = ZoneInfo("America/Sao_Paulo")
LIMIAR_S = 5.0
MODOS = ("reapresentar", "registrar")

FASES = (
    "trava_empresa",
    "mensal",
    "dia_pago",
    "cartorio_celula",
    "emissao",
    "push_mock", [nao verificado]
    "resto",
)

NV = "[nao verificado]"
SAIDA = sys.stdout
ATUAL = None


def emitir(tipo, **dados):
    print(json.dumps(
        {"registro": tipo, **dados},
        ensure_ascii=True,
        default=str,
    ), file=SAIDA, flush=True)


def exigir_sombra():
    # bin/sombra.sh:80,183-191
    # app/config/settings/sombra.py:29,47-60
    assert os.environ.get("DJANGO_SETTINGS_MODULE") == "config.settings.sombra"
    assert settings.HASNER_SOMBRA
    assert settings.BANCO_DE_ENSAIO
    assert connection.settings_dict["NAME"] == "sombra"
    assert connection.settings_dict["HOST"] == "sombra_db"
    assert connection.schema_name == "juliani"
    assert not connection.in_atomic_block

    with connection.cursor() as cursor:
        cursor.execute("SELECT current_database(), current_schema()")
        assert cursor.fetchone() == ("sombra", "juliani")


class Descarte(io.TextIOBase):
    def write(self, texto):
        return len(texto)


class Medidor:
    def __init__(self):
        self.segundos = Counter()
        self.queries = Counter()
        self.chamadas = Counter()
        self.pilha = []
        self.competencia = None
        self.competencias = []
        self.eventos = []
        self.travas = []
        self.sql_trava = []
        self.inicio_posse = {}
        self.escopos_mensais = []
        self.push = Counter() [nao verificado]
        self.erros = 0
        self.avisos = 0
        self.callbacks_mensais = 0
        self.callbacks_restantes = 0

    @contextmanager
    def fase(self, nome):
        # Tempo exclusivo: uma fase filha desconta seu tempo da mae.
        inicio = perf_counter()
        quadro = [nome, 0.0]
        competencia = self.competencia

        self.pilha.append(quadro)
        self.chamadas[nome] += 1
        try:
            yield
        finally:
            duracao = perf_counter() - inicio
            exclusivo = duracao - quadro[1]

            self.pilha.pop()
            self.segundos[nome] += exclusivo

            if competencia is not None:
                competencia["segundos_fases"][nome] += exclusivo

            if self.pilha:
                self.pilha[-1][1] += duracao

    def executar_sql(self, execute, sql, params, many, context):
        fase = self.pilha[-1][0] if self.pilha else "resto"
        self.queries[fase] += 1

        if self.competencia is not None:
            self.competencia["queries_fases"][fase] += 1

        # app/folha/export.py:612-613
        # Tempo do SELECT de aquisicao, incluindo a ida ao banco.
        # Espera pura do PostgreSQL: [nao verificado].
        aquisicao = (
            fase == "trava_empresa"
            and "FOR NO KEY UPDATE" in str(sql).upper()
        )

        inicio = perf_counter()
        try:
            resultado = execute(sql, params, many, context)
        except Exception:
            self.erros += 1
            raise
        else:
            if aquisicao:
                fim = perf_counter()
                self.sql_trava.append((fim - inicio, fim))
            return resultado

    def resultado(self):
        return {
            "total_s": sum(self.segundos.values()),
            "segundos_fases": {
                f: self.segundos[f] for f in FASES
            },
            "queries_fases": {
                f: self.queries[f] for f in FASES
            },
            "queries_total": sum(self.queries.values()),
            "chamadas_fases": dict(self.chamadas),
            "competencias": self.competencias,
            "eventos_mensais": self.eventos,
            "travas": self.travas,
            "escopos_mensais": self.escopos_mensais,
            "aquisicao_sql_empresa_s": sum(
                segundos for segundos, _ in self.sql_trava
            ),
            "push_mock": dict(self.push), [nao verificado]
            "erros": self.erros,
            "avisos": self.avisos,
            "callbacks_mensais": self.callbacks_mensais,
            "callbacks_restantes": self.callbacks_restantes,
        }


def cronometrar(funcao, fase):
    @wraps(funcao)
    def executar(*args, **kwargs):
        medidor = ATUAL
        if medidor is None:
            return funcao(*args, **kwargs)

        with medidor.fase(fase):
            return funcao(*args, **kwargs)
    return executar


def instalar_wraps(patches):
    def instalar(objeto, atributo, fase):
        original = getattr(objeto, atributo)
        patches.enter_context(patch.object(
            objeto, atributo, cronometrar(original, fase)
        ))

    # app/folha/export.py:599-618
    trava_original = export.travar_entrega

    @wraps(trava_original)
    def travar_empresa(empresa_id):
        m = ATUAL
        if m is None:
            return trava_original(empresa_id)

        ja_travada = empresa_id in export.entregas_travadas()
        primeira_sql = len(m.sql_trava)
        inicio = perf_counter()

        with m.fase("trava_empresa"):
            resultado = trava_original(empresa_id)

        fim = perf_counter()
        sqls = m.sql_trava[primeira_sql:]

        if not ja_travada:
            m.inicio_posse[empresa_id] = (
                sqls[-1][1] if sqls else fim
            )

        m.travas.append({
            "empresa_id": empresa_id,
            "reentrada": ja_travada,
            "aquisicao_s": fim - inicio,
            "select_for_update_s": sum(s for s, _ in sqls),
            "selects": len(sqls),
        })
        return resultado

    patches.enter_context(patch.object(
        export, "travar_entrega", travar_empresa
    ))

    # app/ponto/services/fechamento.py:2243-2263
    escopo_original = fechamento._colaborador_do_evento_travado

    @contextmanager
    def escopo_mensal(colaborador_id):
        m = ATUAL
        inicio = perf_counter()
        indice_sql = len(m.sql_trava) if m is not None else 0
        aquisicao_fim = None

        try:
            with escopo_original(colaborador_id) as colaborador:
                aquisicao_fim = perf_counter()
                yield colaborador
        finally:
            if m is not None:
                fim = perf_counter()
                sqls = m.sql_trava[indice_sql:]
                m.escopos_mensais.append({
                    "colaborador_id": colaborador_id,
                    "escopo_total_s": fim - inicio,
                    "posse_ate_sair_escopo_s": (
                        fim - sqls[0][1] if sqls else NV
                    ),
                    "depois_entrada_contexto_s": (
                        fim - aquisicao_fim
                        if aquisicao_fim is not None else NV
                    ),
                })

    patches.enter_context(patch.object(
        fechamento, "_colaborador_do_evento_travado", escopo_mensal
    ))

    # app/ponto/services/fechamento.py:627-635,2195-2197
    mensal_original = fechamento.recalcular_fechamento_mes

    @wraps(mensal_original)
    def mensal(mes, ano, *args, **kwargs):
        m = ATUAL
        if m is None:
            return mensal_original(mes, ano, *args, **kwargs)

        anterior = m.competencia
        item = {
            "mes": mes,
            "ano": ano,
            "colaborador_ids": list(kwargs.get("colaborador_ids") or []),
            "processados": NV,
            "segundos_fases": Counter(),
            "queries_fases": Counter(),
        }
        m.competencias.append(item)
        m.competencia = item
        inicio = perf_counter()

        try:
            with m.fase("mensal"):
                resultado = mensal_original(mes, ano, *args, **kwargs)

            if isinstance(resultado, int):
                item["processados"] = resultado
            elif isinstance(resultado, tuple) and isinstance(resultado[0], int):
                item["processados"] = resultado[0]

            return resultado
        finally:
            item["total_inclusivo_s"] = perf_counter() - inicio
            m.competencia = anterior

    patches.enter_context(patch.object(
        fechamento, "recalcular_fechamento_mes", mensal
    ))

    # Captura os argumentos produzidos pela propria porta.
    # app/ponto/registro_batida.py:254-262
    evento_original = fechamento.recalcular_por_evento

    @wraps(evento_original)
    def evento(colaborador, quando, **kwargs):
        if ATUAL is not None:
            dias = kwargs.get("dias_da_jornada")
            ATUAL.eventos.append({
                "colaborador_id": getattr(colaborador, "pk", colaborador),
                "dias": [
                    fechamento._so_a_data(d)
                    for d in ((quando,) if dias is None else dias)
                ],
                "motivo_batida": kwargs.get("motivo") in (
                    "batida", "batida com conflito revisado"
                ),
                "serializar": bool(kwargs.get("serializar")),
            })

        return evento_original(colaborador, quando, **kwargs)

    patches.enter_context(patch.object(
        fechamento, "recalcular_por_evento", evento
    ))

    # As duas lavras, motor e oraculo, usam a mesma funcao.
    # app/ponto/services/fechamento.py:1421-1466,1477-1508
    instalar(dia_pago, "lavrar", "dia_pago")

    # app/ponto/services/cartorio.py:2397-2503
    instalar(cartorio, "julgar_celula", "cartorio_celula")
    instalar(cartorio, "julgar_colab", "cartorio_celula")

    # app/ponto/portas/celula.py:1488-1547,1615,1786-1821
    for nome in (
        "lavrar_veredito", "carimbar", "carimbar_precedencia",
        "salvar_e_emitir", "emitir_evento_celula",
    ):
        instalar(celula, nome, "cartorio_celula")

    # Alias importados anteriormente pelo cartorio.
    # app/ponto/services/cartorio.py:32
    instalar(cartorio, "carimbar", "cartorio_celula")
    instalar(cartorio, "carimbar_precedencia", "cartorio_celula")

    # app/ponto/management/commands/detectar_ausencias.py:574,822
    instalar(Command, "_abrir_chamado", "emissao")
    instalar(Command, "_repassar_sem_par", "emissao")

    # app/chamados/services/disputa_emissao.py:301,649,1046,1347
    for nome in (
        "gerar_perguntas_disputa",
        "criar_ou_atualizar_disputa",
        "criar_disputa_a_partir_de_chamados_orfaos",
        "criar_disputa_ancora_de_chamado",
    ):
        instalar(disputa_emissao, nome, "emissao")

    # Preserva o descritor classmethod.
    # app/chamados/models.py:899-900,1120-1121,3313
    for classe, nome in (
        (ChamadoColaborador, "abrir"),
        (ChamadoColaborador, "criar"),
        (PerguntaDisputa, "abrir"),
    ):
        original = classe.__dict__[nome].__func__
        patches.enter_context(patch.object(
            classe, nome, classmethod(cronometrar(original, "emissao"))
        ))

    # Mock exclusivamente contador.
    # app/chamados/push_utils.py:12-120
    # app/chamados/fcm_utils.py:49-106
    def mock_push(nome, retorno):
        def executar(*args, **kwargs):
            if ATUAL is not None:
                with ATUAL.fase("push_mock"): [nao verificado]
                    ATUAL.push[nome] += 1 [nao verificado]
            return retorno
        return executar

    for nome in ("push_dp", "push_supervisao"): [nao verificado]
        patches.enter_context(patch.object(
            push_utils, nome, mock_push(nome, None) [nao verificado]
        ))

    for nome in ("push_colaborador", "_enviar_push_usuario"): [nao verificado]
        patches.enter_context(patch.object(
            push_utils, nome, mock_push(nome, { [nao verificado]
                "ok": False, "motivo": "sombra",
                "enviadas": 0, "expiradas": 0, "falhas": 0,
            })
        ))

    for nome in ("push_fcm", "push_fcm_colaborador"): [nao verificado]
        patches.enter_context(patch.object(
            fcm_utils, nome, mock_push(nome, {
                "ok": False, "motivo": "sombra",
                "token_invalido": False,
            })
        ))

    # O mensal pode engolir falhas e registrar texto com nome.
    # app/ponto/services/fechamento.py:1534-1540,2206-2219
    # app/core/observ.py:75-92
    def log_numerico(logger, record):
        m = ATUAL
        if m is None:
            return

        if record.levelno >= logging.WARNING:
            m.avisos += 1

        mensagem = str(record.msg)
        if (
            record.levelno >= logging.ERROR
            or record.exc_info
            or mensagem.startswith("fechamento por evento falhou")
            or mensagem.startswith("fechamento por evento: nao consegui agendar")
            or mensagem.startswith("fechamento por evento: porta indisponivel")
        ):
            m.erros += 1

    patches.enter_context(patch.object(
        logging.Logger, "handle", log_numerico
    ))


SENTINELAS = (export._TravaDaEntrega, _TravaDoColaborador)


def callback_mensal(fn):
    # app/ponto/services/fechamento.py:2178-2216
    # app/ponto/services/efeito_mensal.py:6-12
    return (
        isinstance(fn, EfeitoMensalDeUmDia)
        or (
            getattr(fn, "__module__", None) == fechamento.__name__
            and getattr(fn, "__qualname__", "").endswith(
                "recalcular_por_evento.<locals>._rodar"
            )
        )
    )


def executar_mensais(m, fila_anterior):
    # Preserva o registro transacional de Empresa e Colaborador.
    # app/folha/export.py:582-627
    # app/chamados/services/trava_do_colaborador.py:16-68
    executadas = list(fila_anterior)

    def nova(entrada):
        return not any(entrada is antiga for antiga in executadas)

    while True:
        pendentes = [
            e for e in connection.run_on_commit
            if nova(e) and callback_mensal(e[1])
        ]

        if not pendentes:
            break

        entrada = pendentes[0]
        executadas.append(entrada)
        m.callbacks_mensais += 1

        # O limite aborta uma eventual cadeia anormal de callbacks.
        if m.callbacks_mensais > 100:
            raise RuntimeError("limite_callbacks")

        # Funcao real agendada pelo sistema.
        entrada[1]()

    m.callbacks_restantes = sum(
        nova(e) and not isinstance(e[1], SENTINELAS)
        for e in connection.run_on_commit
    )


def reapresentar(b):
    # Os receivers reais reutilizam julgamento_do_salvamento.
    # app/ponto/signals.py:19-58,167-171,245-279
    # app/ponto/turnos.py:3281-3293
    with registro._batida_que_agenda_mensal(
        b.colaborador, b.timestamp
    ) as dias_lavrados:
        post_save.send(
            sender=Batida,
            instance=b,
            created=True,
            raw=False,
            using=connection.alias,
            update_fields=None,
        )

    # A propria porta monta os argumentos de recalcular_por_evento.
    # app/ponto/registro_batida.py:254-262
    registro._fechamento_por_evento(
        b.colaborador,
        b.timestamp,
        "batida",
        batida=b,
        criada=True,
        data_turno=None,
        dias_lavrados=dias_lavrados,
    )


def plantar(b):
    # Argumentos disponiveis na fotografia da batida.
    # app/api/views.py:565-570,660-674
    # app/ponto/models.py:26-96
    return registro.registrar_batida(
        b.colaborador,
        b.timestamp,
        b.tipo,
        "app",
        autoridade_humana=False,
        canal=b.canal,
        sequencia=b.sequencia,
        latitude=b.latitude,
        longitude=b.longitude,
        gps_accuracy=b.gps_accuracy,
        timestamp_dispositivo=b.timestamp_dispositivo,
        ordem_substituicao_id=b.ordem_substituicao_id,
        posto_efetivo_id=b.posto_efetivo_id,
    )


def medir_batida(pk, modo):
    global ATUAL

    m = Medidor()
    preparacao = Medidor()
    estado = "ok"
    posse_final = set()
    pre_travas = []
    pre_callbacks = 0
    rollback_fim = None

    try:
        with transaction.atomic():
            try:
                b = Batida.objects.get(pk=pk)

                # Prepara a variante que entra pela porta completa.
                # A delecao e suas cascatas ficam no mesmo rollback.
                # app/ponto/registro_batida.py:458-489
                if modo == "registrar":
                    if b.retratada_em is not None:
                        estado = "retratada"
                    else:
                        ATUAL = preparacao
                        with connection.execute_wrapper(
                            preparacao.executar_sql
                        ), preparacao.fase("resto"):
                            registro.apagar_em_ensaio(
                                Batida.objects.filter(pk=pk),
                                comando="pilha_batida_sonda",
                            )
                        ATUAL = None

                        if preparacao.erros:
                            estado = "falha_preparacao"

                fila_anterior = list(connection.run_on_commit)
                pre_travas = sorted(export.entregas_travadas())
             

[truncado em 20000 de 36721 caracteres]

## 17/12 20:34 · sessao 9c5b9659ed2d · FOLHA-ESTRATIFICA-1712-1845 · leitura · origem=Code

RESUMO: vermelho | proximo: RODADA 4 na sombra, com contraprova mensal do motor e recuperação da trilha disponível | onde: app/docs/BACKLOG.md:2618

## 1. De onde vêm os FN e FP

A rodada 3 manteve o mesmo predicado nas quatro competências, mas ainda descumpre o aval em três delas. Os quatro resultados constam de `x_4_saida_estrat3_resumo.json:1`, chave `uniao`.

| Comp. | Universo comparável | VP | FN | FP | VN |
|---|---:|---:|---:|---:|---:|
| 09 | 579 | 8 | 413 | 0 | 158 |
| 10 | 653 | 149 | 12 | 11 | 481 |
| 11 | 614 | 0 | 0 | 0 | 614 |
| 12 | 591 | 0 | 4 | 0 | 587 |

### Competência 09

**412 dos 413 FN ficaram sem referência temporal mensal.** O roteiro exige `derivado_em` ou, para as causas de motor, um TXT com bloco conferido. Encontrou zero blocos conferidos. Dos 412, 399 também carregam `dia_pago_sem_elo_com_derivacao_mensal`. `x_2_roteiro_estrat3.py:275`, `:306`, `:1699`; `x_4_saida_estrat3_resumo.json:1`.

| Atributo nos FN | Pessoas | Leitor do roteiro |
|---|---:|---|
| `referencia_ausente_cauda_...` | 143 | x_2_roteiro_estrat3.py:1479 |
| `referencia_ausente_pontualidade_...` | 115 | x_2_roteiro_estrat3.py:1523 |
| `referencia_ausente_folga_...` | 44 | x_2_roteiro_estrat3.py:1446 |
| `referencia_ausente_janela_he_...` | 12 | x_2_roteiro_estrat3.py:1356 |
| `referencia_ausente_dobra_...` | 8 | x_2_roteiro_estrat3.py:1567 |
| `referencia_ausente_feriado_herdado_...` | 2 | x_2_roteiro_estrat3.py:1428 |
| `referencia_ausente_liberacao_l097_...` | 2 | x_2_roteiro_estrat3.py:1415 |
| `referencia_ausente_noturno_...` | 2 | x_2_roteiro_estrat3.py:1500 |
| `referencia_ausente_pausa_...` | 2 | x_2_roteiro_estrat3.py:1607 |

Contagens de `atributos_dos_falsos_negativos`, em `x_4_saida_estrat3_resumo.json:1`.

São 330 incidências, cobrindo entre 143 e 330 pessoas distintas. A quantidade efetivamente explicada por cada mudança do motor permanece **[nao verificado]**, pois falta a referência que permitiria atribuir a mudança à época da lavra.

O FN restante tem derivação mensal e apresenta `vinculo_sem_par_de_fotos`. O leitor de vínculo só chega a produzir esse atributo quando existe referência. Há possibilidade de recuperação da contraprova. `x_2_roteiro_estrat3.py:906`, `:956`; `x_4_saida_estrat3_resumo.json:1`.

### Competências 10 e 12

| Comp. | Erro | Pessoas | Constatação |
|---|---|---:|---|
| 10 | FP | 8 | Predicado da cauda aceitou exposição ao ramo |
| 10 | FP | 3 | Predicado da dobra aceitou exposição ao ramo |
| 10 | FN | 1 | Cauda sem referência histórica mensal |
| 10 | FN | 8 | `vinculo_sem_par_de_fotos`, com referência disponível |
| 10 | FN | 3 | Causa ainda indeterminada |
| 12 | FN | 4 | `vinculo_sem_par_de_fotos`, todos com referência disponível |

Fontes dos números e da decomposição em `x_4_saida_estrat3_resumo.json:1`, atributos dos FP e FN. Os leitores estão em `x_2_roteiro_estrat3.py:306`, `:906`, `:956`, `:1479`, `:1567`.

Os onze FP da 10 estão integralmente distribuídos entre cauda e dobra, sem sobreposição entre eles. A correção do predicado é necessária. Quantos desaparecerão com a contraprova corrigida permanece **[nao verificado]**.

Nos FN da 10 existem ainda oito exposições à pontualidade e três à folga trabalhada. Na 12 existem três exposições à folga, uma à L-097 e uma à pontualidade. Esses ramos foram observados, mas suas referências temporais não satisfizeram a condição de pouso posterior do roteiro. A atribuição causal permanece **[nao verificado]**. `x_2_roteiro_estrat3.py:306`; `x_4_saida_estrat3_resumo.json:1`. [nao verificado]

### A hipótese da jornada curta

| Comp. | Hipótese no universo | Hipótese entre os FN |
|---|---:|---:|
| 09 | 24 | 21 |
| 10 | 19 | 0 |
| 11 | 18 | 0 |
| 12 | 20 | 0 |

A igualdade entre a hipótese e o marcador `desconto_pre_assinalado_do_contrato_historico` decorre da própria construção do roteiro. `x_2_roteiro_estrat3.py:570`, `:583`, `:607`; `x_4_saida_estrat3_resumo.json:1`.

Promover essa hipótese a filtro introduziria necessariamente 18 FP na 11 e 20 na 12. Na 09, sete dos 21 FN possuem `intervalo_indenizavel=False`, campo que o motor explicitamente não consome nesse cálculo. `app/ponto/motor_calculo_v2.py:925`; `x_4_saida_estrat3_resumo.json:1`.

A causa histórica dos 21 continua **[nao verificado]**.

## 2. Predicados que precisam de correção

### CAUDA e DOBRA

O erro está em `Evidencias.pouso`, que transforma exposição temporal a um ramo em seleção da pessoa. A observação local pode não corresponder a uma alteração do resultado mensal após bloqueios, agregações e arredondamentos. `x_2_roteiro_estrat3.py:306`; `app/ponto/services/fechamento.py:1188`.

Há também um caminho da dobra que o observador da rodada 3 deixa de abranger. A promoção mensal da folga-feriado chama a mesma função pura `dobra_sem_o_suprimido`. `app/ponto/services/fechamento.py:1201`; `app/ponto/services/dia_pago.py:147`.

**Predicado corrigido a testar nas quatro competências:**

```python
referencia_comprovada_anterior_ao_pouso and any(
    valor_devido_atual[campo] != valor_devido_com_ato_revertido[campo]
    for campo in fatores
)
```

As duas derivações usam os mesmos insumos atuais e o mesmo corte temporal. A contraprova da cauda desativa `CAUDA_DO_TURNO_QUE_CRUZA_NO_TRABALHADO`. A da dobra devolve a dobra cheia, revertendo isoladamente a supressão da intrajornada. `app/ponto/motor_calculo_v2.py:833`, `:1945`, `:774`.

Trocar a seleção dessas duas causas em `x_2_roteiro_estrat3.py:333` e executar as contraprovas mensais antes da criação do rótulo do juiz, em `x_2_roteiro_estrat3.py:2220`.

A identidade da versão histórica completa executada na produção permanece **[nao verificado]**. A contraprova proposta mede o efeito isolado das duas mudanças no código disponível.

### Vínculo

`contraprova` retorna `None` tanto quando os campos relevantes não mudaram quanto quando a foto posterior não corresponde ao objeto atual. Edições sucessivas podem provocar a segunda condição mesmo com fotos válidas de cada ato. `x_2_roteiro_estrat3.py:352`, `:369`, `:955`.

Corrigir `ler_vinculos` para retroceder os atos em ordem inversa, validando cada foto contra o estado intermediário. A seleção exige alteração comprovada do insumo do dia dentro da vigência. A foto da célula precisa ser compatível com o vínculo reconstruído. `app/colaboradores/services/vinculo.py:29`, `:366`; `app/escala/alimentacao.py:281`.

Na 12, o atributo `vinculo_sem_par_de_fotos` está em quatro FN **e 17 VN**. Usá-lo diretamente como predicado produziria 17 FP. `x_4_saida_estrat3_resumo.json:1`.

### Template

Retirar o descarte integral de dias com `dna.marcos`. O DNA congela os marcos, mas o motor ainda consulta componentes vivos do template, inclusive a duração cadastrada do intervalo. `x_2_roteiro_estrat3.py:1029`; `app/escala/models.py:1237`; `app/ponto/motor_calculo_v2.py:917`.

Quantidade recuperável por essas duas correções de cadastro **[nao verificado]**.

## 3. Fontes inexistentes e cobertura parcial

**Achado importante:** os quatro atributos universais de `fonte_incompleta_pessoas` são adicionados incondicionalmente pelo próprio roteiro. `x_2_roteiro_estrat3.py:199`, `:255`.

| Atributo universal | 09 | 10 | 11 | 12 |
|---|---:|---:|---:|---:|
| `contrato_intervalo_historico_completo_do_template` | 579 | 653 | 614 | 591 |
| `feriado_data_de_importacao_sem_trilha` | 579 | 653 | 614 | 591 |
| `rubrica_data_da_alteracao` | 579 | 653 | 614 | 591 |
| `restauracao_direta_do_mensal_data_da_derivacao_original` | 579 | 653 | 614 | 591 |

Fonte `x_4_saida_estrat3_resumo.json:1`, chave `fonte_incompleta_pessoas`.

As quantidades de pessoas cuja divergência foi realmente causada por cada uma dessas quatro lacunas permanecem **[nao verificado]**.

| Fonte | Trilha necessária | Situação do aval |
|---|---|---|
| Derivação mensal original | `FechamentoMensal.derivado_em` original, versão do motor e elo com a restauração | Impossível atribuir temporalmente pela referência disponível para 412 FN da 09 e 1 da 10 |
| Vínculo | `LogAuditoria.criado_em`, `valor_antes`, `valor_depois`, sequência dos atos e geradora histórica da célula | Cobertura parcial. Investigar 1 FN da 09, 8 da 10 e 4 da 12 |
| Template | Versões datadas de `TipoEscala`, incluindo `intervalo_duracao_min`, modo e demais parâmetros vivos usados na lavra | Cobertura parcial pelo DNA e pelas fotos existentes. Aval impossível para alterações históricas sem foto recuperável |
| Feriado importado | Data do ato de inclusão e alcance anterior/posterior em `Feriado` ou auditoria da importação | Aval impossível para importação sem trilha. Edição manual possui cobertura parcial |
| Rubrica | Histórico datado de `RubricaDominio.evento`, `codigo_fopag`, `empresa`, `ativo` | Aval impossível para alterações de rubrica sem histórico. Seu efeito mensurável está na projeção do TXT |
| Jornada curta | Contrato de intervalo efetivamente consumido na lavra e versão da regra histórica | 21 FN candidatos na 09. Causalidade [nao verificado] |

Fundamentação das fontes:

- `derivado_em` pode ser apagado pela restauração ou invalidação. `atualizado_em` registra toque. `DiaPago.versao_motor` registra a impressão da régua, e `lavrado_em` pode ser de backfill. `app/ponto/models.py:458`, `:379`; `app/ponto/services/fechamento.py:1685`, `:2007`, `:1457`.
- Existem operações de vínculo com fotos parciais e operações sem fotos estruturadas. O histórico legado também contém ambiguidades na identificação do objeto auditado. `app/colaboradores/services/vinculo.py:636`, `:734`, `:982`; `app/escala/services/vigencia_sem_trilha.py:10`.
- O DNA não contém uma versão completa do contrato de intervalo. `app/escala/models.py:102`; `app/ponto/management/commands/gerar_celulas.py:104`.
- A importação de feriados usa `get_or_create`, enquanto a edição manual registra fotos. `app/core/views_config.py:75`, `:126`.
- A rubrica não dispõe de trilha datada completa no modelo e no escritor consultados. `app/folha/models.py:46`; `app/folha/rubricas.py:17`.

**A faixa de 412 FN da 09 é impossível de certificar com as referências efetivamente utilizadas na rodada 3.** Há 565 pessoas sem derivação no universo de 579, três hashes de TXT inválidos e zero blocos conferidos. O acervo de exportações anteriores ainda pode ser consultado com a prova de hash exigida pelo juiz da casa. A existência de uma referência alternativa válida permanece **[nao verificado]**. `x_4_saida_estrat3_resumo.json:1`; `app/folha/services/vigia_txt.py:287`.

## 4. Tabela para o Pronto

A rodada já produz a tabela quantitativa dos grupos selecionados. O fechamento causal ainda depende do aval de FP/FN zero. Os FN calculados individualmente por `comparar_causa` usam o conjunto global de afetados, sem rótulo causal individual independente. `x_2_roteiro_estrat3.py:2322`; `x_1_aval.txt:1`.

**Minutos absolutos observados por campo**, conforme `por_causa` de `x_4_saida_estrat3_resumo.json:1`.

Legenda de campos: T = trabalhadas, N = noturnas, I = intra indenizada, E = extras, E100 = extras 100%, EF = extras 100% feriado, EN = extras 100% noturnas, P = previstos, R = realizados, BH = saldo banco de horas, A = atraso.

| Comp. | Causa selecionada | Colabs afetados | FP | Minutos absolutos |
|---|---|---:|---:|---|
| 09 | Batida criada | 3 | 0 | T 1.339,8; N 420; I 120; E/E100/EF 439,8 cada; P 420; R 1.340; BH 180 |
| 09 | Cauda | 4 | 0 | T 4.087,2; N 12.311,4; I 1.260; E/E100/EF 60 cada; EN 0,6; P 14.580; R 14.572 |
| 09 | Dobra | 3 | 0 | T 545,4; I 60; E/E100/EF 559,8 cada; EN 0,6; R 440 |
| 09 | Vínculo alterado | 1 | 0 | E/E100/EF 60 cada |
| 10 | Cauda | 133 | 8 | T 7.350; N 2.534,4; E/E100/EF 11,4 cada; EN 124,2; A 57,6; P 420; DSR 11,028 |
| 10 | Dobra | 9 | 3 | T 1.699,8; N 102,6; I 120; E/E100/EF 1.296,6 cada; EN 90 |
| 10 | L-097 | 11 | 0 | T 1.639,2; N 102,6; I 60; E/E100/EF 4.375,8 cada; EN 90 |
| 11 | Todos os filtros | 0 | 0 | 0 |
| 12 | Todos os filtros | 0 | 0 | 0 |

Todos os demais filtros têm zero pessoas selecionadas na rodada 3. Os grupos se sobrepõem, pois a soma das capturas por causa é 11 na 09 e 153 na 10, enquanto as uniões são 8 e 149. A sobreposição por par e os minutos exclusivamente atribuíveis a cada causa permanecem **[nao verificado]**. `x_4_saida_estrat3_resumo.json:1`.

A faixa residual também pode ser quantificada pela diferença entre `total` e `minutos_e_txt_da_uniao`.

| Comp. | FN sem causa fechada | Minutos de trabalhadas | Minutos de intra indenizada | Demais minutos relevantes |
|---|---:|---:|---:|---|
| 09 | 413 | 164.184,6 | 4.091,4 | 147.765 N; 111.639,6 folga trabalhada; 108.856 realizados; 56.268 previstos; 56.264 abonados |
| 10 | 12 | 1.134 | 0 | 1.014 abonados; 610,2 BH; 570,6 saída antecipada; 236,4 extras; 60,6 atraso; 0,6 N |
| 11 | 0 | 0 | 0 | 0 |
| 12 | 4 | 3.259,2 | 14,4 | 0 |

Valores derivados dos agregados de `x_4_saida_estrat3_resumo.json:1`. Na 09 há ainda 14 pessoas sem minuto comparável em cada um dos três campos `minutos_abonados`, `minutos_previstos` e `minutos_realizados`.

Um limite adicional do censo é que o universo avaliado possui gravado e recalculado em comum. Há respectivamente 154, 41, 36 e 8 pessoas com somente recálculo. O rótulo comparativo dessas pessoas permanece **[nao verificado]**. `x_2_roteiro_estrat3.py:2212`; `x_4_saida_estrat3_resumo.json:1`.

## 5. Destinos pelo aval

O destino depende da causa comprovada e da entrega efetiva. `x_1_aval.txt:1`; `app/docs/BACKLOG.md:2618`.

| Causa | Destino quando comprovada |
|---|---|
| Batida, ausência, justificativa, decisão HE, vínculo, célula, template, ajuste automático, cadastro de feriado e rubrica | Lista do admin, L-099 |
| Diferença em TXT efetivamente entregue | Lista ao DP, L-113 |
| Cauda | RAMO2-B-EM-TURNO-QUE-CRUZA, `60b7c7c0a`, app/docs/BACKLOG.md:2326 |
| Dobra | FERIADO-SEM-LIMITE-DO-SUPRIMIDO, `03e430f59`, app/docs/BACKLOG.md:2141 |
| Liberação L-097 | FERIADO-L097-MOTOR, `b81fa076e`, app/docs/BACKLOG.md:2333 |
| Âncora HE | NOTURNO-A-JANELA-NO-DIA-DO-TURNO, `0d1e5ddf5`, app/docs/BACKLOG.md:2129 |
| Herança do feriado | RAMO2-HERANCA-VAO, `54f9b267e`, app/docs/BACKLOG.md:2351 |
| Noturno | O263, NOTURNO-NO-SITIO-UNICO, `5d157d1f`, app/docs/BACKLOG.md:1743 |
| Folga trabalhada | O263-FT, `8c851906`, app/docs/RELATO-ARQUIVO.md:42625 |
| Pontualidade | O271, BUG-COMERCIAL-SEM-PONTUALIDADE, `7ea7d4028`, app/docs/BACKLOG.md:1752 |
| Pausa | O272, BUG-INTRA-FORA-DA-JANELA, `aad64415`, app/docs/BACKLOG.md:1753 |
| Hipótese de jornada curta | INTERVALO-PRE-ASSINALADO-CONTRATO, app/docs/BACKLOG.md:2902. Commit causal **[nao verificado]** |

### Faixa da L-113

| Comp. | Afetados que mudariam projeção TXT | Capturados pela união | TXT vigentes |
|---|---:|---:|---:|
| 09 | 133 | 1 | 3 |
| 10 | 12 | 9 | 0 |
| 11 | 0 | 0 | 0 |
| 12 | 0 | 0 | 0 |

`x_4_saida_estrat3_resumo.json:1`, chaves `total`, `minutos_e_txt_da_uniao` e `avisos_txt`.

Na 09, os três hashes inválidos impedem a confirmação do conteúdo efetivamente entregue por essa sonda. A quantidade definitiva da lista da L-113 permanece **[nao verificado]**. A projeção da 10 tem zero TXT vigentes registrados. A eventual entrega histórica deve ser confirmada pelo acervo. `x_2_roteiro_estrat3.py:2041`, `:2092`; `app/folha/services/vigia_txt.py:287`.

## 6. Decisão pela lei do aval

**RODADA 4.**

O fecho agora seria prematuro. Existem duas correções testáveis nos predicados de motor, uma recuperação possível de fotos encadeadas de vínculo e uma fonte alternativa de referência TXT ainda consultável. A extensão da faixa definitivamente impossível continua **[nao verificado]**. `x_1_aval.txt:1`; `x_2_roteiro_estrat3.py:352`, `:1479`, `:1567`, `:2018`.

A rodada 4 deve preservar a guarda temporal, publicar os cruzamentos que vieram cortados, testar os mesmos atributos nas quatro competências e medir quanto da faixa sem trilha continua inacessível.

A leitura foi feita sem criar, editar ou apagar arquivos. Os números da rodada 4 permanecem **[nao verificado]**.

## Roteiro integral de lançamento da RODADA 4

O texto abaixo utiliza o anexo `x_2_roteiro_estrat3.py` existente como entrada, monta a rodada 4 integralmente em memória e executa o envelope original. A dependência do x2 permite conservar os leitores, o juiz real e as proteções da sonda anterior. O código verifica as âncoras das substituições e o hash do predicado-base. Nenhum identificador individual integra a saída. Execução **[nao verificado]**.

```python
# OBRA: FOLHA-ESTRATIFICA-1712-1845
# RODADA 4
# HASH DA COPIA DE LEITURA:
# 8ec7d974db9f62a39f0dad0b8f0ef8c446100ced
# AVAL: x_1_aval.txt:1
# BASE: x_2_roteiro_estrat3.py
# Execucao na sombra: [nao verificado].

import sys

sys.dont_write_bytecode = True

import ast
import hashlib
import json
from pathlib import Path

# Localizacao do anexo original, ja existente no ambiente.
X2 = Path("x_2_roteiro_estrat3.py")

SHA_R3 = (
    "31fb8fb08b33b72b001c039f06d31052429ad535a5ae85a53ddac850b7403b35"
)


def trocar(texto, antes, depois):
    if texto.count(antes) != 1:
        raise RuntimeError("Ancora da rodada 4 divergente")
    return texto.replace(antes, depois, 1)


def substituir_funcao(texto, nome, seguinte, fonte):
    inicio = texto.index("\ndef " + nome + "(")
    fim = texto.index("\ndef " + seguinte + "(", inicio)
    return texto[:inicio] + "\n" + fonte.strip() + "\n\n" + texto[fim:]


# x_2_roteiro_estrat3.py:906
# app/colaboradores/services/vinculo.py:29
# app/escala/alimentacao.py:281

VINCULOS_R4 = r'''
def ler_vinculos(e, vinculos, celulas, feriados, logs, historicos, leituras):
    from escala.services.escala_auto_executor import MARCA, MARCA_DESFEITO

    campos = {
        "tipo_escala", "posto", "ativa", "data_inicio", "data_fim",
        "data_ancora_colaborador", "origem_ancora",
        "folga_calendario", "trabalha_em_feriado",
    }
    campos_foto_criacao = campos - {"trabalha_em_feriado"}

    for chave, lista in vinculos.items():
        ini, fim = e.janelas[chave]
        ref, _ = e.referencia(chave)

        if ref is None:
            continue

        anteriores = []
        instantes = []
        cadeia_incompleta = False

        for ec in lista:
            estado = ec
            atos = sorted(
                (
                    log for log in logs.get(
                        ("EscalaColaborador", ec.pk), ()
                    )
                    if posterior(log.criado_em, ref)
                    and log.acao != "regenerar_celulas_vinculo"
                ),
                key=lambda log: (log.criado_em, log.pk),
                reverse=True,
            )

            def retroceder():
                atual = estado
                carimbos = []

                for pos, log in enumerate(atos):
                    a, z = fotos(log)

                    if (
                        log.acao == "criar"
                        and log.valor_antes is None
                        and isinstance(z, dict)
                        and campos_foto_criacao <= z.keys()
                        and pos == len(atos) - 1
                    ):
                        confere = all(
                            getattr(
                                atual, atual._meta.get_field(c).attname
                            ) == valor_de_campo(atual, c, z[c])
                            for c in campos & z.keys()
                        )
                        if not confere:
                            return Ellipsis, []

                        carimbos.append(log.criado_em)
                        return None, carimbos

                    if not isinstance(a, dict) or not isinstance(z, dict):
                        return Ellipsis, []

                    presentes = (a.keys() | z.keys()) & campos

                    if not presentes:
                        if a and z and a.keys() == z.keys():
                            e.atributos[chave].add(
                                "foto_de_vinculo_fora_dos_campos_comparados"
                            )

                            # A regua LIMBO participa da escala certa.


[truncado em 20000 de 36662 caracteres]

## 17/12 20:34 · sessao a6963f9719ef · NOTURNO-NAO-APURADO · construtor · origem=Code

RESUMO: achado | proximo: Code conferir suíte Django, RED e mutantes | onde: app/ponto/tests/test_o280_bateria_da_lei.py:5053

Corrigi os sete testes vizinhos conforme o aval **ENTRADA-IGUAL-SAIDA-V2-1712-1915**, com as contas escritas a partir das fixtures. [nao verificado]

| Caso | Resposta da regra | Referência |
|---|---|---|
| Noturno comum | 720 + 5 = **725 min** | `test_noturno_v4_janela_dia_do_turno.py:188` |
| Noturno col1010 | 720 + 26 + 2 = **748 min** | `test_noturno_v4_janela_dia_do_turno.py:197` |
| I28 | 733 − 60 + 11 = **684 min** | `test_o280_bateria_da_lei.py:5255` |
| P4c | D12, 05h30–06h30, efetivo invertido 07h00–06h30 | `test_o280_bateria_da_lei.py:5053` |
| RED6 | 710 + 10 = **720 min** | `test_ramo2b_turno_que_cruza.py:266` |
| RED7 | 746 + 2 = **748 min** | `test_ramo2b_turno_que_cruza.py:271` |
| RED7 DiaPago | (748 + 295)/60 = **17,3833 h** | `test_ramo2b_turno_que_cruza.py:299` |

**Quarto campo.** É `minutos_fora_janela`, complemento do trabalhado usado pelo teto da L-093. A cobertura permanece idêntica quando o minuto recuperado passa da sobra ao trabalhado. A base da HE e o desconto da pausa conservam seus limites anteriores. A candidata atende ao V2 nesse recorte, dispensando alteração no motor. `app/ponto/motor_calculo_v2.py:1297`, `:1936`, `:2167`, `app/ponto/calculador/alimentacao.py:109`, `:159`, `:578`, `app/ponto/calculador/periodo.py:810`

**I28.** A entrada 18h51 pertence ao turno 19h–07h. A cauda independente de 07h32–07h43 continua com seus 11 minutos pela regra anterior. Mantive as asserções de HE, pontualidade e CxR. `app/ponto/tests/test_o280_bateria_da_lei.py:5163`, `:5224`, `:5255`

**RED-CERTO em memória.** As sete asserções passaram com as entradas fornecidas em memória, incluindo a releitura e a lavratura simulada do DiaPago. Os dois mutantes produziram falhas de asserção:

- Substituir a atribuição condicional de `e` por `e = e_anterior` derrubou os seis casos de recuperação da entrada. `app/ponto/motor_calculo_v2.py:1917`
- Retirar `turno_cruza_meia_noite(j['hi'], j['hf'])` do predicado derrubou o P4c, pois o par diurno perdeu a inversão. `app/ponto/motor_calculo_v2.py:1913`

A suíte Django integral, a execução pelo ORM e o impacto em competências exportadas ficam [nao verificado]. A certificação cabe ao Code e ao Opus. [nao verificado]

O commit fica pendente em respeito à proibição expressa de executar `git commit` no cabeçalho da tarefa. [nao verificado]

Linha para o corpo do commit: [nao verificado]

`LEI-AKITA: Single Source of Truth — preservar a autoridade da janela do motor e conferir os gabaritos pelo aval V2.`

## 17/12 20:31 · sessao 77115e1ca902 · - · - · origem=Ronald (tmux)

Achados motor enviados ao agente principal, com linhas exatas do x_2 contadas a partir da âncora 1002.

- Comp 10: os 11 FP se dividem em oito da cauda e três da dobra. A correção proposta testa a consequência mensal de cada modificação mediante contraprova em memória, com alimentação idêntica. A eliminação dos FP permanece [nao verificado]. `x_2_roteiro_estrat3.py:1455`, `:1538`, `:2198`.
- A leitura da dobra omite a promoção de folga-feriado no fechamento mensal. O contrafactual da função pura cobre ambos os caminhos. `app/ponto/motor_calculo_v2.py:774`, `app/ponto/services/fechamento.py:1201`, `app/ponto/services/dia_pago.py:147`.
- A contraprova de vínculo pode recuperar fotos encadeadas, porém alterações sem trilha e células cuja geradora histórica não é reconstruível permanecem indeterminadas. `app/colaboradores/services/vinculo.py:29`, `:366`, `:982`, `app/escala/alimentacao.py:281`.
- Jornada curta continua hipótese. O cadastro `intervalo_indenizavel` não é consumido pelo motor atual e a obra correspondente segue registrada. `app/ponto/motor_calculo_v2.py:925`, `app/docs/BACKLOG.md:2902`.

Nenhum arquivo criado, alterado ou removido.

## 17/12 20:29 · sessao eee3b8ca9b0b · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: achado | proximo: cadeia t3 | onde: app/ponto/tests/test_teto_vira_aviso.py:161

### Diagnóstico anterior à alteração

**As 22 falhas informadas têm origem na fixture.**

| Falha | Causa |
|---|---|
| Espelho vazio | A fixture cria a célula com `ata=None` e insere batidas por `bulk_create`. O leitor monta a grade pelas lâmpadas da ata. `app/ponto/tests/test_teto_vira_aviso.py:148-157`, `app/escala/services/leitor_celula.py:170-233` |
| Gestão de HE vazia | A Gestão recebe as pendências do espelho. Sem lâmpadas, nenhuma ponta é publicada. `app/ponto/janela_he.py:272-309`, `app/ponto/services/he_pendente_lavrado.py:96-115` |

Uma sonda isolada das funções reais reproduziu `[]` nas duas listas. Alimentando a grade com as marcas do caso, retornou `['17:30']` e `[('sem_decisao', 288)]`. A execução integrada permanece [nao verificado].

### Diff t3

Alterado exclusivamente [test_teto_vira_aviso.py](ponto/tests/test_teto_vira_aviso.py), com 13 inserções e duas remoções.

- A fixture passa pelo cartório real após inserir as batidas, seguindo o precedente de `app/ponto/tests/test_o214_item2_autorizar_periodo.py:122-134`.
- As expectativas das duas falhas foram preservadas.
- Corrigida a asserção posterior do feriado. A L-086 emendada conserva a dobra prevista do ciclo 6x1. A expectativa passa de zero total para 432 minutos de dobra prevista (492 − 60 de intrajornada suprimida), com zero HE automática pelas pontas excedentes. `app/docs/LEIS.md:120`, `app/docs/PROMPTS.md:2956`, `app/docs/PROMPTS.md:3619`, `app/ponto/tests/test_teto_vira_aviso.py:215-222`.

O motor e os arquivos de produção seguem intocados, conforme o diff t3.

### Mutante 1 — retirar a lavra da fixture

Reintroduz a causa dos 22 REDs fornecidos. Ambos os testes devem falhar nas asserções de grade e Gestão de HE (`app/ponto/tests/test_teto_vira_aviso.py:203,208`).

```diff
--- a/app/ponto/tests/test_teto_vira_aviso.py
+++ b/app/ponto/tests/test_teto_vira_aviso.py
@@ -115,7 +115,6 @@
         from core.models import Feriado
         from escala.models import CelulaDia, EscalaColaborador, TipoEscala
         from ponto.models import Batida
-        from ponto.services.cartorio import julgar_celula
 
         cls.empresa = Empresa.objects.create(
             razao_social='Teto vira aviso', cnpj='11222333000417', em_rollout=True, dia_inicio_competencia=21,
@@ -155,10 +154,6 @@
                     Batida(colaborador=colab, tipo='S', timestamp=_instante(dia + UM_DIA, saida),
                            origem='app', aprovada=True),
                 ])
-            # O espelho lê as lâmpadas da ata. bulk_create não aciona o cartório
-            # e a fixture precisa da lavra real para exercitar as três portas.
-            for dia, _, _ in jornadas:
-                julgar_celula(colab, dia, apply_=True, forcar=True)
 
     def _verificar(self, casos):
         from ponto.janelas import janela_atual
```

### Mutante 2 — restaurar o corte pelo teto do dia

Ambos os testes devem falhar na exigência do par fechado e do C9 (`app/ponto/tests/test_teto_vira_aviso.py:186-195`).

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1069,7 +1069,7 @@
             continue
         # A recusa já decidida na absorção conserva a guarda anterior para essa candidata.
         recusada_na_absorcao = (id(t.entrada), id(_sai)) in separadas_na_absorcao
-        if _excede_envelope_de_fecho(dur_s) or ((not do_dia or recusada_na_absorcao) and dur_s > teto_s):
+        if _excede_envelope_de_fecho(dur_s) or dur_s > teto_s:
             i += 1
             continue
         if do_dia:
@@ -1162,7 +1162,7 @@
             _declara_degenerado(t.entrada, _last)
             out.append(t)
             continue
-        if _excede_envelope_de_fecho(dur_s) or (not do_dia and dur_s > teto_s):
+        if _excede_envelope_de_fecho(dur_s) or dur_s > teto_s:
             out.append(t)
             continue
         if do_dia:
@@ -1431,7 +1431,9 @@
         elif t == "S":
             if cur is not None:
                 dur_s = (b.timestamp - cur["entrada"].timestamp).total_seconds()
-                if _excede_envelope_de_fecho(dur_s):
+                marcos = (marcos_por_dia or {}).get(timezone.localdate(cur["entrada"].timestamp))
+                teto_s, do_dia = _teto_da_jornada(marcos, ENVELOPE_FECHO_SEGUNDOS)
+                if _excede_envelope_de_fecho(dur_s) or dur_s > teto_s:
                     turnos.append(_mk(cur, None, _vespera(cur), cont_max_s))
                     turnos.append(_mk({"entrada": None, "batidas": [b]}, b, _vespera(None, b), cont_max_s))
                     cur = None
```

**Verificação:** sintaxe válida, `git diff --check` limpo e ambos os mutantes aceitos por `git apply --check`. Django indisponível nesta cópia. Suite integrada e execução dos mutantes [nao verificado]. Certificação pendente pelo Code e opus. [nao verificado]

## 17/12 20:28 · sessao ec829c8c71db · - · - · origem=Ronald (tmux)

- **09:** 412 dos 413 FN carecem de `derivado_em`, com 565/579 no universo sem o carimbo. Nenhum bloco TXT foi conferido e os três hashes falharam. O roteiro exige essa referência para qualquer causa posterior (`x_2_roteiro_estrat3.py:275`, `:306`). O campo é nulável e perde-se por restauração ou invalidação (`app/ponto/models.py:459`, `app/ponto/services/fechamento.py:1685`, `:2007`). A impossibilidade de confirmar causalidade nessa faixa pelas referências utilizadas está demonstrada. A inexistência de referências alternativas permanece [nao verificado].
- **10:** 1 FN sem derivação, associado à cauda. Oito FN apresentam `vinculo_sem_par_de_fotos`. **12:** os quatro FN têm derivação e `vinculo_sem_par_de_fotos`. A falta de fotos pode ser efetiva ou decorrente de edições sucessivas que o roteiro recusa ao comparar diretamente com a versão atual (`x_2_roteiro_estrat3.py:352`, `:956`). Existem operações de cadastro sem fotos estruturadas (`app/colaboradores/services/vinculo.py:640`, `:734`).
- As quatro lacunas universais são inseridas indiscriminadamente pelo roteiro (`x_2_roteiro_estrat3.py:199`, `:255`). Seus totais de 579/653/614/591 medem essa marcação, enquanto as quantidades causalmente afetadas permanecem [nao verificado].
- Há ausência estrutural de histórico integral do template (`app/escala/models.py:102`, `app/ponto/management/commands/gerar_celulas.py:104`), data da importação de feriados (`app/core/views_config.py:144`), data e versões anteriores de rubrica (`app/folha/rubricas.py:27`, `:38`) e derivação original restaurada (`app/ponto/services/fechamento.py:1685`). A edição manual de feriado tem fotos de auditoria (`app/core/views_config.py:75`).
- `ler_templates` descarta dias com DNA de marcos (`x_2_roteiro_estrat3.py:1029`), embora o motor leia duração do template vivo (`app/ponto/motor_calculo_v2.py:934`). Existe correção de cobertura a investigar. `AUTO` igualmente nunca marca fato (`x_2_roteiro_estrat3.py:993`), apesar de existir vínculo velho/novo datado no histórico (`app/escala/services/escala_auto_executor.py:110`).
- Na hipótese curta, 21 FN09 apresentam a interseção e sete têm flag falsa. A flag não era lida pelo motor (`app/ponto/motor_calculo_v2.py:925`). `PREVISTO_CURTO` tende a zero pela própria definição de ausência de marcos (`x_2_roteiro_estrat3.py:571`, `:597`, `app/escala/utils.py:2380`). A obra destinatária potencial é INTERVALO-PRE-ASSINALADO-CONTRATO, aberta com corte sobre turno curto (`app/docs/BACKLOG.md:2902`). Commit causal e quantidades confirmadas [nao verificado].

## 17/12 20:28 · sessao cd62ddcc58a8 · - · - · origem=Ronald (tmux)

- 09: 412 dos 413 FN carecem de `derivado_em`. O predicado perde a referência temporal exigida, e os atributos de ramo não provam a causa isoladamente. `x_2_roteiro_estrat3.py:397`.
- 10: 8 dos 12 FN e 3 dos 11 FP possuem `vinculo_sem_par_de_fotos`. A classificação causal desses oito permanece [nao verificado]. `x_2_roteiro_estrat3.py:352`, `:955`.
- 12: os quatro FN têm `vinculo_sem_par_de_fotos`, assim como 17 VN. Usar a lacuna como predicado introduziria 17 FP. `x_4_saida_estrat3_resumo.json:1`.
- O roteiro confunde ausência de fotos com alteração de campos irrelevantes e fotos intermediárias incompatíveis com o estado atual. A correção deve distinguir esses casos e reconstruir os eventos em ordem inversa onde existam fotos aplicáveis. `x_2_roteiro_estrat3.py:352`, `:906`. A trilha legada efetivamente tinha ações incorretas e fotos vazias, conforme `app/docs/BACKLOG.md:915` e a cura em `app/colaboradores/services/vinculo.py:359`.
- A hipótese de jornada curta encontra 21 FN da 09, nenhum da 10/12, mas incluiria 18 FP da 11 e 20 FP da 12. `x_4_saida_estrat3_resumo.json:1`. O corte correspondente pertence à obra INTERVALO-PRE-ASSINALADO-CONTRATO, ainda aberta. `app/docs/BACKLOG.md:2902`.
- Há campos diários persistidos de trabalhadas e intrajornada em `app/ponto/models.py:337`. A ausência no resultado deve-se ao leitor limitado da sonda, que usa `CAMPOS_GRADE` (`app/ponto/services/dia_pago.py:47`). A reprodução diária em memória exige os argumentos da lavra real de `app/ponto/services/fechamento.py:1424`, mantendo a escrita desabilitada.

Rodada 4 é justificável para corrigir os confundidores e medir a cobertura recuperável. O quantitativo causal recuperável permanece [nao verificado].

## 17/12 20:28 · sessao a1d65bc4bacf · LASTRO-PARTE-2-FILA-OPUS · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 6 | proximo: integrar c4 e registrar a fila | onde: app/ponto/services/dia_do_colab.py:156

## BLOQUEIO

**Os dois bloqueios da c3 estão curados na origem.**

- A mesma batida pode acender um marco e constar como sobra na ata. A frase agora declara a sobra lavrada, preservando ambos os fatos. `app/ponto/services/cartorio.py:705`, `app/ponto/services/dia_do_colab.py:158`, `app/api/tests/test_dia_do_colab.py:272`.
- A contagem legada `n_orfas` é recuperada pela autoridade que a grade já utiliza. Ata sem declaração de sobras permanece em silêncio. `app/escala/services/leitor_celula.py:247`, `app/escala/services/leitor_celula.py:546`, `app/api/tests/test_dia_do_colab.py:280`.

## FILA

1. **Indeterminado vira falta.** Lâmpada pendente com `acesa=None` entra em `Faltou`. Marco sem lâmpada entra no total de previstas, mas fica sem parcela na frase. A identificação dos marcos faltantes do DNA somente pela hora pode esconder uma ocorrência repetida. `trabalha=None` também recebe a frase de dia sem trabalho, embora o modelo declare limbo indeterminado. `app/ponto/services/cartorio.py:980`, `app/ponto/services/dia_do_colab.py:39`, `app/ponto/services/dia_do_colab.py:134`, `app/ponto/services/dia_do_colab.py:151`, `app/escala/models.py:1825`.

2. **Lâmpada antiga sem carimbo permanece ambígua.** Acesa sem luz sai como batida de hora desconhecida. Isenção antiga sem carimbo pode sair como batida na hora planejada. O produtor reconhece expressamente essa ambiguidade histórica. `app/ponto/services/cartorio.py:612`, `app/ponto/services/lastro.py:398`, `app/ponto/tests/test_t40_ata_lampadas.py:14`.

3. **Diagnóstico ainda rederiva tipo trocado.** A primeira batida encontrada no minuto decide a divergência. Outra ocorrência no mesmo minuto pode ser a efetivamente casada. A ata já oferece `tipo_real`, e o juiz publica `tipo_divergente`. `app/ponto/services/diagnostico_escala.py:171`, `app/ponto/services/cartorio.py:746`, `app/ponto/juiz_batida.py:121`.

4. **Lista civil e ata da jornada têm universos diferentes.** Uma batida da madrugada pode aparecer na lista civil de um dia e acender a lâmpada da véspera. A borda civil ainda exclui frações posteriores a `23:59:59`. Uma ata ainda não relavrada pode conservar a luz de uma batida retratada. A nova atribuição da sobra à ata elimina a afirmação indevida de casamento. `app/ponto/services/dia_do_colab.py:57`, `app/ponto/services/diagnostico_escala.py:140`, `app/ponto/registro_batida.py:382`, `app/ponto/services/dia_do_colab.py:158`.

5. **Outros leitores conservam interpretações diferentes da lâmpada.** A grade aceita luz sem `acesa` como forma histórica. Conferência de resposta e materialização podem ler luz sintética de isenção como horário. O contador do cartório exclui dispensa, enquanto o do status exclui dispensa e isenção. O Esmeril ainda conta `orfas` diretamente. `app/ponto/marcos.py:29`, `app/chamados/juizes.py:1575`, `app/chamados/services/materializacao.py:471`, `app/ponto/services/cartorio.py:1675`, `app/ponto/status_dia.py:186`, `app/ponto/services/esmeril_espelho.py:132`.

6. **Lacunas nos selos.** O selo de relógio reconhece congelamento por arquivo inteiro. Nas sobras, faltam casos de multiplicidade, `razoes_orfas` e prova de delegação ao leitor canônico equivalente à já existente para lâmpadas. Os mutantes apresentados mordem os dois defeitos da c3. `app/core/tests/test_selo_teste_sem_relogio.py:34`, `app/escala/services/leitor_celula.py:254`, `app/api/tests/test_dia_do_colab.py:279`, `app/api/tests/test_diagnostico_escala.py:220`, `x_9_red.txt:50`.

## 1. Escritores e leitores da lâmpada

| Campo | Escritor | Leitores |
|---|---|---|
| `acesa` | Cartório, a partir da grade. Dispensa acende e teto temporal pode tornar indeterminada. `app/ponto/services/cartorio.py:744`, `:880`, `:980` | `estado_da_lampada`, lastro, grade, juiz de batida, pauta e tarefa. `app/ponto/marcos.py:20`, `app/ponto/services/lastro.py:403`, `app/escala/services/leitor_celula.py:177`, `app/ponto/juiz_batida.py:113`, `app/pautas/services.py:462`, `app/chamados/services/tarefa_do_dia.py:133` |
| `luz` | Hora da coluna casada ou recuperada por proximidade. A dispensa limpa a luz. `app/ponto/services/cartorio.py:705`, `:745`, `:881` | Lastro, grade, conferência de respostas, materialização e juiz de batida. `app/ponto/services/lastro.py:398`, `app/escala/services/leitor_celula.py:180`, `app/chamados/juizes.py:1575`, `app/chamados/services/materializacao.py:471`, `app/ponto/juiz_batida.py:118` |
| `isencao` | Grade cria crédito na hora prevista. Cartório transporta o carimbo. `app/escala/utils.py:914`, `app/ponto/services/cartorio.py:621` | Lastro, grade, status e espelho. `app/ponto/services/lastro.py:396`, `app/escala/services/leitor_celula.py:199`, `app/ponto/status_dia.py:186`, `app/ponto/services/espelho.py:357` |
| `dispensada` | Grade escreve cobertura parcial. Cartório transporta e grava também dispensa integral ou por justificativa. `app/escala/utils.py:1373`, `app/ponto/services/cartorio.py:626`, `:882` | Lastro, grade e contadores do status/cartório. `app/ponto/services/lastro.py:394`, `app/escala/services/leitor_celula.py:201`, `app/ponto/status_dia.py:187`, `app/ponto/services/cartorio.py:1675` |

A gravação da ata passa por `lavrar_veredito`. Os campos distinguem satisfação da cobrança, hora real e crédito sintético, com as divergências de leitura da fila 5. `app/ponto/portas/celula.py:1282`, `app/ponto/services/lastro.py:385`.

### Formas antigas e atuais

A saída abaixo resulta de `app/ponto/services/lastro.py:394` e `app/ponto/marcos.py:20`.

| Lâmpada | `bateu` | `acendeu_por` | `marcou_as` |
|---|---|---|---|
| Acesa com luz `07:02` | true | batida | 07:02 |
| Acesa com luz `00:00` | true | batida | 00:00 |
| Acesa com isenção | false | isencao | null |
| Acesa com dispensa | false | dispensa | null |
| Ambos os carimbos, acesa | false | dispensa | null |
| Acesa sem luz nem carimbo | true | batida | null |
| Isenção antiga sem carimbo, luz planejada | true | batida | hora planejada |
| Apagada, indeterminada ou somente luz sem `acesa` | false | null | null |

Ata agregada com `n_celulas` e `n_missing` preserva contagens na grade. No dia do colaborador, os marcos recuperáveis do DNA saem com `sem_lampada=true` e os três campos nulos. No diagnóstico, a lista de lâmpadas fica vazia. `app/escala/services/leitor_celula.py:206`, `app/ponto/services/dia_do_colab.py:48`, `app/ponto/services/diagnostico_escala.py:155`.

## 2. Consumidores

- As APIs entregam integralmente os resultados dos serviços. A ficha inclui o mesmo dia sob a chave `hoje`. `app/api/views_mensageria.py:1993`, `app/api/views_mensageria.py:2025`, `app/colaboradores/services/ficha.py:282`.
- A mensageria transporta os blocos completos. O prompt usa a frase pronta, os marcos, `tipo_trocado` e as ações. Ainda solicita identificar batidas soltas individualmente, embora o dia publique somente a contagem das sobras. `mensageria/nucleo/core_client.py:352`, `mensageria/nucleo/core_client.py:368`, `mensageria/nucleo/ferramentas.py:1070`, `mensageria/nucleo/ferramentas.py:1082`, `mensageria/nucleo/copiloto.py:223`, `mensageria/nucleo/copiloto.py:243`, `app/ponto/services/dia_do_colab.py:158`.
- A correção elimina **Corrigir tipo** disparado por luz sintética de isenção. Também pode retirar da lista de discordâncias um dia cuja única divergência era essa, salvo quando pedido explicitamente. `app/ponto/services/diagnostico_escala.py:112`, `:173`, `:220`, `:230`.
- Calendário e pauta consomem a grade e as lâmpadas apagadas explícitas, respectivamente. A diferença entre pendência e falta continua sendo a da fila 1. `app/colaboradores/services/calendario.py:499`, `app/pautas/services.py:462`.

Consumo direto desses cinco campos em JavaScript/templates e resposta efetivamente produzida pelo copiloto [nao verificado].

## 3 e 4. `como_acendeu` e derivações restantes

`como_acendeu(lamp, None)` evita usar a hora prevista como substituta de luz ausente. Mantém, entretanto, a classificação `batida` quando a lâmpada está acesa sem carimbo. O motivo específico da dispensa também fica ausente da projeção JSON. `app/ponto/services/lastro.py:394`, `:403`.

O julgamento nominal e a nota passam `hora`, podendo apresentar o horário previsto como marcação. Na ponta sem par, passam `None` e a nota pode dizer apenas que consta acesa na ata. `app/ponto/services/lastro.py:331`, `:350`, `:413`, `:424`.

Os dois serviços delegam `bateu`, `marcou_as` e `acendeu_por` à mesma função. Permanecem a formação própria de faltas na frase e a derivação por minuto de `tipo_trocado`, abrangidas pelas filas 1 e 3. A própria inscrição da frase no registro de pendências aponta a dívida de ler o veredito da célula. `app/ponto/services/dia_do_colab.py:42`, `:151`, `app/ponto/services/diagnostico_escala.py:162`, `:173`, `app/core/juizes.py:1002`.

## 5 e 6. Frase e casos de borda

| Caso | Resultado |
|---|---|
| Cinco previstas do teste | Uma batida + uma dispensa + duas faltas + uma sem lâmpada. A última parcela existe apenas no JSON. `app/api/tests/test_dia_do_colab.py:163` |
| Sem célula | Declara nenhuma marca esperada ou cobrada. `app/ponto/services/dia_do_colab.py:124` |
| Sem trabalho | Declara nenhuma esperada e pode acrescentar isenções e dispensas do DNA histórico. `app/ponto/services/dia_do_colab.py:134`, `app/escala/utils.py:889` |
| Autoridades discordando | Conserva o aviso, conta marcos cobrados e batidas civis, acrescenta dispensas e isenções. O ramo retorna antes da contagem de sobras. `app/ponto/services/dia_do_colab.py:143` |
| Dia futuro | Data explícita é aceita na consulta do dia. Cartório impede lavra futura. A API de diagnóstico limita o fim a hoje. `app/api/views_mensageria.py:1774`, `app/ponto/services/cartorio.py:2415`, `app/api/views_mensageria.py:2023` |
| Dia em curso | Pode publicar pendência como falta. O diagnóstico exclui o último dia do indicador de trabalho sem turno. `app/ponto/services/cartorio.py:980`, `app/ponto/services/dia_do_colab.py:151`, `app/ponto/services/diagnostico_escala.py:237` |
| Meia-noite | `00:00` permanece batida válida, inclusive para detectar tipo trocado. `app/api/tests/test_dia_do_colab.py:202`, `app/api/tests/test_diagnostico_escala.py:181` |
| Turno cruzando o dia | A saída pode pertencer à jornada da véspera e aparecer na lista civil do dia seguinte. A frase consulta somente as sobras lavradas na célula pedida. `app/api/tests/test_dia_do_colab.py:225`, `:236`, `app/ponto/services/dia_do_colab.py:156` |
| Troca de marco | Após relavra bem-sucedida, publica o novo marco e a luz correspondente. `app/ponto/portas/celula.py:534`, `app/ponto/services/cartorio.py:744` |
| Batida retratada | Sai do universo apurável. A porta agenda relavra, mas uma leitura intermediária ainda pode encontrar a ata anterior. `app/ponto/turnos.py:3017`, `app/ponto/registro_batida.py:382` |

## 7. Provas e mutantes

| Teste novo | Mordida conferida | [nao verificado]
|---|---|
| Dispensa no dia | `bateu`, categoria, hora, contagem e exclusão das faltas. `app/api/tests/test_dia_do_colab.py:152` |
| Isenção no dia | Exige zero marcos batidos apesar da batida civil coincidente com a hora sintética. `app/api/tests/test_dia_do_colab.py:180` |
| Meia-noite no dia | Preserva hora real e cobra a categoria nova. `app/api/tests/test_dia_do_colab.py:201` |
| Saída casada na véspera | Cobra silêncio sobre sobra, preservando a saída civil. `app/api/tests/test_dia_do_colab.py:236` |
| Sobra com outro marco batido | Cobra publicação da sobra mesmo havendo marco batido. `app/api/tests/test_dia_do_colab.py:252` |
| Isenção e dispensa no diagnóstico | Cobra ausência da ação indevida, preservando a batida real. `app/api/tests/test_diagnostico_escala.py:157` |
| Tipo trocado à meia-noite | Cobra ação legítima, hora e categoria. `app/api/tests/test_diagnostico_escala.py:181` |
| Delegação compartilhada | Cobra valores e chamadas por lâmpada nos dois serviços. `app/api/tests/test_diagnostico_escala.py:215` |
| Sobra que acendeu marco | Cobra duas marcas batidas e uma sobra lavrada. `app/api/tests/test_dia_do_colab.py:271` |
| Contagem legada e silêncio | Distingue `n_orfas=1`, ata vazia e lista vazia. `app/api/tests/test_dia_do_colab.py:279` |

O anexo registra **1.538 testes verdes e 17 mutantes vermelhos**. Os quatro mutantes da c4 mordem leitura direta de `orfas`, redação antiga, silêncio absoluto e supressão quando existe marco aceso. `x_9_red.txt:1`, `:50`, `:52`, `:56`, `:60`. [nao verificado]

Faltou demonstrar:

- Mutante que reimplementa a contagem com `max(len(orfas), n_orfas)` e ignora `razoes_orfas`. Passaria pelos casos específicos da c4. `app/api/tests/test_dia_do_colab.py:265`, `:279`, `app/escala/services/leitor_celula.py:254`.
- Mutante que perde especificamente a luz `00:00` e mutante que restaura a inferência de sobras pela lista civil. As asserções correspondentes existem. Execução desses mutantes na c4 [nao verificado]. `app/api/tests/test_dia_do_colab.py:202`, `:239`.
- Mutante que descongela somente a segunda classe com acesso ao relógio real. O selo por arquivo aceitaria o congelamento da primeira. `app/core/tests/test_selo_teste_sem_relogio.py:34`.

O congelamento preserva os deslocamentos de três e cinco dias e a janela relativa de diagnóstico. Os métodos existentes continuam presentes. Cobertura anterior específica de virada de relógio [nao verificado]. `app/api/tests/test_dia_do_colab.py:41`, `:58`, `:290`, `:316`, `app/api/tests/test_diagnostico_escala.py:28`, `:80`.

## 8. Conferência de `sobras_da_ata`

| Ata | Contagem resultante |
|---|---:|
| `{'orfas': ['19:10']}` | 1 |
| `{'orfas': ['19:10', '19:10']}` | 2 |
| `{'n_orfas': 1}` | 1, hora desconhecida |
| `{'orfas': [], 'n_orfas': 2}` | 2, horas desconhecidas |
| `{'orfas': []}` | 0 |
| `{}` ou `None` | 0 |

Resultados pela leitura e conservação de multiplicidade em `app/escala/services/leitor_celula.py:247`, `:260`, `:267`.

A frase nova pode contar mais sobras do que batidas presentes na lista civil, pois declara o conteúdo histórico da ata. Isso é compatível com sobras atribuídas à linha da jornada e com o intervalo entre retratação e relavra. `app/escala/utils.py:1899`, `app/ponto/registro_batida.py:382`, `app/ponto/services/dia_do_colab.py:158`.

## 9. Classes de reprovação

| Classe | Juízo |
|---|---|
| Juiz duplicado | Os dois leitores delegam à mesma função e os mutantes de duplicação mordem. `app/api/tests/test_diagnostico_escala.py:220`, `x_9_red.txt:2` |
| Escritor fora da porta | Diff dos serviços altera projeções de leitura. `app/ponto/services/lastro.py:401`, `app/ponto/services/dia_do_colab.py:156` |
| Relógio fora da borda | Classes congeladas. Fragilidade do selo permanece na fila 6. `app/api/tests/test_dia_do_colab.py:290`, `app/core/tests/test_selo_teste_sem_relogio.py:34` |
| Derivação paralela | Sobras e leitura compartilhada curadas. Restam as filas 1, 3 e 5. `app/ponto/services/dia_do_colab.py:156`, `app/ponto/services/diagnostico_escala.py:162` |
| Selo sem mordida | As provas fornecidas discriminam os dois bloqueios da c3. `x_9_red.txt:50` |
| Campo com dois significados | Ambiguidade histórica permanece nas filas 2 e 5. `app/ponto/services/cartorio.py:612` |
| Dinheiro | Nenhuma alteração de cálculo no diff fornecido. Efeito financeiro em produção [nao verificado]. |

**Limite da verificação:** conferência estática da cópia e dos anexos, sem alterações de arquivos. Execução independente da suíte, identidade Git do hash, incidência dos casos em produção e resultados efetivos do copiloto [nao verificado]. [nao verificado]

## 17/12 20:27 · sessao de5db7af9c46 · PILHA-DA-BATIDA-RECALCULO-INLINE · sonda · origem=Code

RESUMO: achado | proximo: nova medida com decomposição temporal por POST | onde: app/ponto/services/fechamento.py:2185

## 1. Resultado por janela

Fonte numérica de todas as tabelas abaixo: DADO RASPADO fornecido em `sonda/anexos`. Arquivo e linha do resultado original [nao verificado].

**16/12 — medida:** 1.143 POSTs 200, dos quais **260 acima de 5 s (22,75%)**.

| Filtro | TP | FP | FN | TN | Segundos TP |
|---|---:|---:|---:|---:|---:|
| mensal_termino | 260 | 678 | 0 | 205 | 4.394,655 |
| mensal_processou | 260 | 678 | 0 | 205 | 4.394,655 |
| mensal_duas_competencias | 0 | 0 | 260 | 883 | 0 |
| mensal_e_diapago | 12 | 20 | 248 | 863 | 197,406 |
| cartorio_carimbo | 129 | 346 | 131 | 537 | 2.094,499 |
| evento_celula | 151 | 410 | 109 | 473 | 2.546,543 |
| emissao | 2 | 22 | 258 | 861 | 49,304 |

**15/12 — conferência sem ajuste:** 1.119 POSTs 200, dos quais **267 acima de 5 s (23,86%)**.

| Filtro | TP | FP | FN | TN | Segundos TP |
|---|---:|---:|---:|---:|---:|
| mensal_termino | 267 | 716 | 0 | 136 | 3.635,082 |
| mensal_processou | 267 | 716 | 0 | 136 | 3.635,082 |
| mensal_duas_competencias | 0 | 0 | 267 | 852 | 0 |
| mensal_e_diapago | 0 | 0 | 267 | 852 | 0 |
| cartorio_carimbo | 124 | 354 | 143 | 498 | 1.401,834 |
| evento_celula | 153 | 447 | 114 | 405 | 2.013,171 |
| emissao | 3 | 16 | 264 | 836 | 41,030 |

## 2. Estratificação causal

**Nenhum filtro zerou FP e FN em ambas as janelas.** `mensal_termino` e `mensal_processou` alcançaram todos os lentos, mas também 76,78% dos rápidos em 16/12 e 84,04% em 15/12. (DADO RASPADO.)

A presença do término mensal é uma correlação temporal. O código emite a mensagem depois do recálculo, sem registrar sua duração. A causa da lentidão permanece [nao verificado]. `app/ponto/services/fechamento.py:2195` e `:2202`.

O requisito de estratificação causal permanece aberto. `app/docs/CORTES.md:710`.

## 3. Mensal inline

| Janela | Lentos | Término mensal compatível | Sem vestígio mensal | Segundos sem atribuição |
|---|---:|---:|---:|---:|
| 16/12 | 260 | 260 (100%) | 0 | 4.394,655 |
| 15/12 | 267 | 267 (100%) | 0 | 3.635,082 |
| Total | 527 | 527 (100%) | 0 | 8.029,737 |

(DADO RASPADO.)

A compatibilidade temporal abrange os 527 POSTs lentos. A associação individual tem ressalvas nos registros com `marcas_multiplos_POSTs`. A atribuição exata de segundos ao mensal permanece [nao verificado].

O código confirma o caminho da batida até `recalcular_por_evento`, com `serializar=True` e execução por `on_commit`. `app/ponto/registro_batida.py:228`, `:261` e `app/ponto/services/fechamento.py:2216`.

## 4. pg_stat_statements

- Instalado: **sim** (`1`).
- `log_lock_waits` habilitado: **não** (`0`).
- Duração das consultas: [nao verificado].

Fonte: DADO RASPADO, bloco final.

## 5. Próximo passo da obra

**Nova medida.**

| Candidata | Sustentação |
|---|---|
| A — FOR SHARE nas lavras | A trava de Empresa usa `select_for_update(no_key=True)`. Economia de espera com A [nao verificado]. `app/folha/export.py:612` |
| B — reusar Empresa relida | Existem releituras sob trava. Economia de tempo com B [nao verificado]. `app/ponto/services/fechamento.py:2258` e `:1106` |
| Mensal no consumidor | Candidata estrutural com maior cobertura observada. Há consumidor com etapa financeira para regenerações. Economia de latência ao deslocar o mensal da batida [nao verificado]. `app/chamados/reconciliador.py:1590`, `:1635` e `app/docs/CORTES.md:524` |

A próxima medida deve registrar, por POST, espera pela trava de Empresa, duração líquida do mensal, cartório/emissão/push e restante. O ponto de separação entre aquisição da trava e execução do mensal está em `app/ponto/services/fechamento.py:2185` e `:2256`.

Os números sustentam priorizar a investigação do mensal inline. A escolha causal da cura ainda depende de decompor os **8.029,737 s** observados, integralmente sem atribuição nesta sonda. [nao verificado]

## 17/12 20:25 · sessao 6a899a9b5317 · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

RESUMO: achado | proximo: conferir o diff | onde: app/chamados/tests/test_contract_crons.py:244

Tratei 32 dos 33 vermelhos. **Resta o comando sem declaração em `FORA_DE_PIPELINE`**, cuja correção exige editar `app/config/crons.py:825`, caminho expressamente proibido.

## Causas e correções

| Vermelhos | Causa e classificação |
|---:|---|
| 24 | Fixtures de passivo usavam a via `cascade`, agora protegida pela porta comum conforme x_1. Corrigidas para `VIA_LEGADO`, mantendo as asserções de visibilidade e precedência. `app/chamados/tests/test_b2d_resposta_visivel.py:22` |
| 1 | Teste terminal→terminal reproduzia a mesma incompatibilidade com a via de cascata. Usa agora `VIA_SISTEMA`. `app/chamados/tests/test_o261e_f1_porta_encerramento.py:269` |
| 1 | Selo do renascimento ainda procurava a guarda no método antigo. Passou a exigir a guarda central e sua consulta pela porta. `app/chamados/tests/test_contract_dedup_status.py:43` |
| 1 | Releitura do dono para o C20 estava condicionada à presença de motivo. Corrigida sob C para ambas as entradas. `app/ponto/services/veredito_celula.py:371` |
| 1 | Dry do passivo violava o contrato de consultas reversas. Usa agora a subconsulta canônica. `app/chamados/management/commands/reparar_passivo_desligamento.py:34` |
| 1 | Dedup consultava diretamente a situação. Passou pelo juiz `esta_desligado`. `app/chamados/services/disputa_emissao.py:1560` |
| 1 | Faltava publicar o novo comando em CLASSIFICAR. `app/core/tests/test_medida_turno_do_par.py:347` |
| 1 | A testemunha F4e recebeu SQL que seu classificador não reconheceu. Passou a identificar o comando efetivamente em execução, mantendo a prova de bloqueio pelo PID. O SQL bruto da corrida original permanece [nao verificado]. `app/ponto/tests/test_f4e_ordem_batida.py:264` |
| 1 | Quatro arquivos saíram do universo detectado pelo selo de relógio. `app/core/tests/test_selo_teste_sem_relogio.py:34` |
| 1 | **Pendente.** Comando sem casa no inventário protegido. `app/chamados/tests/test_contract_crons.py:244` |

### Lista do relógio

Retirei as quatro entradas identificadas pelo traceback. O selo classifica o arquivo inteiro pela presença de congelamento.

- `test_reg_externa_disputa_beco.py` — `app/chamados/tests/test_reg_externa_disputa_beco.py:177`
- `test_desligar_guards.py` — `app/colaboradores/tests/test_desligar_guards.py:13`
- `test_selo_bug95_vinculo_de_desligado.py` — `app/colaboradores/tests/test_selo_bug95_vinculo_de_desligado.py:96`
- `test_selo_bug96_demissao_no_futuro.py` — `app/colaboradores/tests/test_selo_bug96_demissao_no_futuro.py:139`

## Verificação local

- Selo dos leitores de desligamento, dois testes executados com sucesso. O mutante do leitor cru também produziu o RED esperado. `app/core/tests/test_selo_leitores_de_desligamento.py:183`
- As três asserções do selo do relógio e a publicação CLASSIFICAR passaram em execução isolada, sem Django. `app/core/tests/test_selo_teste_sem_relogio.py:66`, `app/core/tests/test_medida_turno_do_par.py:633`
- Ensaio isolado F4e passou com a cura e falhou por `AssertionError` com o mutante. `app/ponto/tests/test_f4e_ordem_batida.py:158`
- AST dos Python alterados e `git diff --check` passaram.
- Runner da obra indisponível dentro das restrições, pois depende de Docker e banco de teste. Suite ORM, corrida PostgreSQL e verde integral [nao verificado]. `bin/suite.sh:890`

## Conferência do recorte

Comparei `git diff --numstat 35ae89c42` antes e depois. Os 101 caminhos que não receberam intervenção nesta volta permanecem idênticos ao HEAD. Os dez arquivos alterados correspondem às correções acima. HEAD permanece em `0e59f5f95d2b5bb7fdfcb5650af80ea031047d4b`.

## Mutantes para o Code

Os blocos abaixo são independentes e passaram por `git apply --check`. Reconstruí os mutantes pertinentes a partir da cópia. A identidade com os mutantes originais da k5 permanece [nao verificado].

**M1 — Apagar o veto central à cascata.** Deve derrubar o RED novo em `app/chamados/tests/test_desligado_porta_do_chamado.py:135` e o contrato em `app/chamados/tests/test_contract_dedup_status.py:43`. Execução ORM [nao verificado].

```diff
--- a/app/chamados/models.py
+++ b/app/chamados/models.py
@@ -1433,11 +1433,9 @@
         # FECHAMENTO DE ADMIN SO SE DESFAZ POR FATO NOVO NA CELULA (aval 25/10 18:0x): a autoridade do "fato novo" e
         # `ponto/services/cartorio.py::houve_fato_novo`, a MESMA que o contador `trocas_de_estado_em_loop` le.
-        from chamados.catalogo.motor import VIA_ADMIN, VIA_CASCADE
+        from chamados.catalogo.motor import VIA_ADMIN
         from colaboradores.services.desligamento import esta_desligado
         if esta_desligado(self.colaborador) and not assinatura:
             return 'desligado', None
         if not humano and self.status_local in ENCERRADOS:
-            if self.via_encerramento == VIA_CASCADE:
-                return 'cascade', None
             _veto = type(self)._veto_da_regua(self)
             if _veto is not None:
```

**M2 — Grupo 1, ignorar a recusa da cascata na execução.** Deve derrubar `test_RED_reabertura_automatica_recusa_via_de_cascata_apos_readmissao` na asserção de `reabrir()`. `app/chamados/tests/test_desligado_porta_do_chamado.py:140` [nao verificado].

```diff
--- a/app/chamados/models.py
+++ b/app/chamados/models.py
@@ -1491,5 +1491,5 @@
         _rec, _irmao = self.recusa_da_reabertura(marcos=marcos, humano=humano or bool(assinatura),
                                                  assinatura=assinatura)
-        if _rec in ('desligado', 'cascade'):
+        if _rec == 'desligado':
             return False
         if _rec == 'veto_do_dia':
```

**M3 — Restaurar a consulta reversa.** Deve derrubar `test_zero_reverso_isnull_true`. `app/chamados/tests/test_contract_left_join.py:22` [nao verificado].

```diff
--- a/app/chamados/management/commands/reparar_passivo_desligamento.py
+++ b/app/chamados/management/commands/reparar_passivo_desligamento.py
@@ -6,5 +6,4 @@
 
 from chamados.catalogo.motor import NAO_FECHADOS
-from chamados.models import DisputaSupervisao
 from chamados.services.disputa_emissao import fecho_do_repasse
 from chamados.services.fio import chamado_que_lista
@@ -31,6 +30,5 @@
         por_chamado = {pk: grupo for grupo, ids in grupos.items() for pk in ids}
         donos = esta_desligado(lote=Colaborador.objects.filter(
-            Q(chamados__status_local__in=NAO_FECHADOS) |
-            Q(pk__in=DisputaSupervisao.objects.filter(fechada_em__isnull=True).values('colaborador_id')),
+            Q(chamados__status_local__in=NAO_FECHADOS) | Q(disputas__isnull=False, disputas__fechada_em__isnull=True),
         )).distinct().order_by('pk')
         for dono in donos.iterator():
```

**M4 — Restaurar o leitor cru.** RED observado por `AssertionError` no selo de leitores. `app/core/tests/test_selo_leitores_de_desligamento.py:183`.

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -1557,6 +1557,6 @@
     if not qs.exists():
         return False
-    from colaboradores.services.desligamento import esta_desligado
-    if esta_desligado(disputa.colaborador):
+    colab = disputa.colaborador
+    if getattr(colab, 'situacao', '') != 'ativo':
         return True
     from chamados.juizes import fio_vivo
```

**M5 — Restringir novamente a releitura do dono ao motivo.** Deve derrubar o selo de entrega ao C20. `app/chamados/tests/test_porta_confere_trava_entrega.py:190` [nao verificado].

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -369,6 +369,6 @@
         _agora_do_ato = timezone.now()
         abertas_antes, trilha = set(), ''
-        empresa_relida_na_instancia(colaborador, 'veredito_celula')
         if motivo is not None:
+            empresa_relida_na_instancia(colaborador, 'veredito_celula')
             if dia_da_pergunta_trancado(colaborador=colaborador, dia=data):
                 return {'ok': False, 'veredito': veredito, 'acoes': [], 'erros': ['competência trancada']}
```

**M6 — Grupo 2, restaurar a leitura da foto SQL do observador.** RED observado no ensaio isolado, retornando `None` em lugar de `('trava', COLABORADOR)`. `app/ponto/tests/test_f4e_ordem_batida.py:158`.

```diff
--- a/app/ponto/tests/test_f4e_ordem_batida.py
+++ b/app/ponto/tests/test_f4e_ordem_batida.py
@@ -280,5 +280,5 @@
                     # comando em curso, mesmo quando pg_stat_activity traz uma
                     # foto anterior ou truncada do texto do SQL.
-                    return _operacao(comando[0])
+                    return _operacao(sql)
                 if segunda.fim.wait(0.01):
                     break
```

**Entrega para conferência, sem commit.** O selo de inventário dos comandos permanece bloqueante pela restrição sobre `app/config/crons.py:825`.

## 17/12 20:24 · sessao b7429ec55cf8 · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | proximo: estratificar os POSTs pelos vestigios existentes e medir a cobertura causal | onde: app/docs/CORTES.md:710

## 1. O que é mensurável hoje

O sintoma está provado. São **1.627 de 7.197 POSTs com resposta 200 acima de 5 segundos (22,6%)**, com p95 de 20,9 s. A participação de cada causa nessa latência permanece [nao verificado]. (`app/docs/RELATO.md:8290,8295`)

| Instrumento existente | Atributo disponível | Onde é escrito |
|---|---|---|
| Access log do core | Rota, método, status, duração total em segundos, colaborador, cliente e horário | `app/gunicorn.core.conf.py:40-41,74-92` |
| Contexto da requisição | Identidade interna do colaborador ou usuário | `app/core/middleware.py:112-162` |
| Mensal por evento | Competência, motivo, quantidade processada, horário de conclusão ou falha | `app/ponto/services/fechamento.py:2202-2209` |
| `core.observ.evento` | Ação, modelo, objeto, autoria, fotografias anterior e posterior e horário de criação da auditoria | `app/core/observ.py:94-152`, `app/core/models.py:295-307` |
| `Batida.criado_em` | Instante da criação registrada | `app/ponto/models.py:84`, `app/ponto/registro_batida.py:222-225` |
| `FechamentoMensal.derivado_em` | Instante da derivação financeira gravada | `app/ponto/services/fechamento.py:1372-1373,1415` |
| `DiaPago.lavrado_em` | Instante da lavra, competência, versão e origem do escritor | `app/ponto/models.py:378-385`, `app/ponto/services/dia_pago.py:367-395` |
| `CelulaDia.julgada_em`, `veredito_em`, `insumos_em` | Carimbos de julgamento e lavra | `app/ponto/portas/celula.py:1699-1704,1795-1806` |
| `EventoCelula` | Nascimento do evento, pedido de recálculo e processamento posterior | `app/escala/models.py:2000-2009`, `app/ponto/portas/celula.py:1499,1532-1536`, `app/chamados/reconciliador.py:1623,1655` |
| Emissão de chamados e disputas | Nascimento, origem e identidade dos objetos emitidos | `app/chamados/models.py:57-81,1920-1930`, `app/chamados/services/disputa_emissao.py:602-615` |
| `pg_locks` | Amostras de espera e posse de transações | Anexo `x_3_janela.py:7-28` |
| `pg_stat_statements` | Contagem e duração acumulada por SQL, se habilitado e acessível | `bin/sombra.sh:408`. Habilitação e conteúdo atuais em produção [nao verificado] |

### Limites da atribuição causal

- **(a) Espera de trava.** Os 247,2 s são uma estimativa agregada das 20 janelas. A sonda identifica transações pelo PID e pela transação virtual, sem uma chave compartilhada com o POST. Espera individual de cada batida [nao verificado]. (Anexos `x_2_resumo_janelas.txt:1-20`, `x_3_janela.py:7-28`)

- **(b) Mensal inline.** O `ponto.log` fornece o término por competência e `processados`. Falta o início cronometrado de `_rodar`. Os carimbos do mensal e do DiaPago permitem reconhecer lavras temporalmente compatíveis. Ambos pertencem à transação financeira, e seus registros podem ser substituídos por lavras posteriores. Duração integral do callback [nao verificado]. (`app/ponto/services/fechamento.py:1077-1078,1372-1428,2180-2209`, `app/ponto/services/dia_pago.py:393-395`)

- **(c) Cartório, emissão e push.** Existem vestígios de julgamento e emissão. O `agora` do cartório pode ser capturado antes da aquisição da trava. Julgamentos idempotentes podem terminar sem escrever. O envio de push ocorre sincronamente, mas os escritores examinados registram resultados e falhas sem duração. Custo individual dessas operações [nao verificado]. (`app/ponto/services/cartorio.py:2404-2435`, `app/ponto/portas/celula.py:1793-1806`, `app/chamados/services/disputa_emissao.py:1913-1945`, `app/chamados/fcm_utils.py:85-97`)

- **(d) Resto.** Seu cálculo depende de conhecer as três parcelas anteriores e eliminar sobreposições, especialmente a espera de trava dentro do próprio mensal. Valor [nao verificado]. (`app/ponto/services/fechamento.py:2185-2197,2254-2263`)

**`core.observ.evento` também não é um cronômetro.** Sua assinatura e seu escritor não contêm duração, identificador de request ou pares início/fim. (`app/core/observ.py:94-152`, `app/core/models.py:295-307`)

## 2. Roteiro único de sonda

Há duas particularidades do envelope desta cópia.

- Ele oculta os logs reais mediante `--tmpfs /app/logs` e aceita somente o caminho de um arquivo Python. A extração dos logs precisa ocorrer no host, seguida da passagem dos números extraídos ao mesmo roteiro. (`bin/sonda_leitura.sh:67-69,203,235-240`)
- O próprio envelope reescreve o arquivo de credenciais, executa alterações de role e grants e acrescenta sua trilha. Portanto, sua execução integral contrariaria a restrição literal de somente leitura desta volta. (`bin/sonda_leitura.sh:121-165,189-191,248-250`)

O roteiro abaixo tem duas fases, parametrizadas no cabeçalho. Os filtros são fixos nas duas janelas. O colaborador serve exclusivamente à junção dos vestígios. A classificação utiliza presença de lavra, quantidade de competências e ocorrência de emissão. As matrizes FP/FN são dos **filtros candidatos** contra o juiz real, conforme `app/docs/CORTES.md:710`.

As parcelas sem cronômetro permanecem `[nao verificado]`. A soma de segundos dos POSTs com determinado sinal é apresentada separadamente do custo causal.

```python
# Roteiro de leitura. Execucao em producao [nao verificado].
#
# Fase 1: PROJECAO = None, no host, python -B roteiro.py.
# Fase 2: inserir a PROJECAO numerica obtida na fase 1.
#         Executar pelo envelope, sujeito ao impedimento descrito acima.
#
# Nenhum nome, CPF, IP, UA, descricao ou JSON livre sai no resultado.

from collections import Counter, defaultdict
from datetime import datetime, timezone
from pathlib import Path
from zoneinfo import ZoneInfo
import re

# Parametros. Primeira janela = medida; segunda = conferencia sem ajuste.
PERIODOS = [
    ("2026-12-16T00:00:00", "2026-12-17T00:00:00"),
    ("2026-12-15T00:00:00", "2026-12-16T00:00:00"),
]
FUSO_LOG = ZoneInfo("America/Sao_Paulo")
LOGDIR = Path("app/logs")
PROJECAO = None
NV = "[nao verificado]"


def epoch(s):
    return datetime.fromisoformat(
        s.replace(",", ".")
    ).replace(tzinfo=FUSO_LOG).timestamp()


def utc(t):
    return datetime.fromtimestamp(t, timezone.utc)


JANELAS = [(epoch(a), epoch(b)) for a, b in PERIODOS]

# app/gunicorn.core.conf.py:40-41,74-92
ACCESS = re.compile(
    r"^(\d{4}-\d\d-\d\d \d\d:\d\d:\d\d) "
    r"\S+ ip=.*? colab=(\S+) cli=.*?"
    r" POST /api/ponto/bater/ -> 200 "
    r"(\d+(?:\.\d+)?)s ua="
)

# app/ponto/services/fechamento.py:2202-2209
# app/config/settings/saas.py:122,161-180
MENSAL = re.compile(
    r"^(\d{4}-\d\d-\d\d \d\d:\d\d:\d\d,\d+) "
    r"INFO ponto\.services\.fechamento "
    r"fechamento por evento: colab=(\d+) "
    r"competencia=(\d+)/(\d+) "
    r"motivo=batida(?: com conflito revisado)? processados=(\d+)$"
)
FALHA = re.compile(
    r"^(\d{4}-\d\d-\d\d \d\d:\d\d:\d\d,\d+) "
    r"WARNING ponto\.services\.fechamento "
    r"fechamento por evento falhou \(o fato esta gravado\): "
    r"colab=(\d+) .*? motivo=batida(?: com conflito revisado)? -- "
)


def linhas(padrao):
    vistos = set()
    for p in sorted(LOGDIR.glob(padrao)):
        if not p.is_file():
            continue
        with p.open("r", encoding="utf-8", errors="replace") as f:
            import os
            st = os.fstat(f.fileno())
            chave = (st.st_dev, st.st_ino)
            if chave in vistos:
                continue
            vistos.add(chave)
            yield from f


def extrair():
    acessos = []
    fins_mensal = []
    invalidas = 0

    for linha in linhas("access-core.log*"):
        m = ACCESS.match(linha)
        if not m:
            if " POST /api/ponto/bater/ -> 200 " in linha.split(" ua=", 1)[0]:
                invalidas += 1
            continue

        fim, dono, segundos = m.groups()
        t = epoch(fim)
        if not any(a <= t < b for a, b in JANELAS):
            continue

        # app/core/middleware.py:153-162
        if re.fullmatch(r"\d+", dono):
            tipo, ident = 1, int(dono)
        elif re.fullmatch(r"u\d+", dono):
            tipo, ident = 2, int(dono[1:])
        else:
            tipo, ident = 0, None

        # Uma linha = um POST. Preserva retries e linhas iguais.
        acessos.append((t, float(segundos), tipo, ident))

    if not acessos:
        print("POSTs", 0, "linhas_invalidas", invalidas)
        return

    inicio = min(t - s for t, s, _, _ in acessos)
    fim = max(t + 1 for t, _, _, _ in acessos)

    for linha in linhas("ponto.log*"):
        m = MENSAL.match(linha.rstrip("\n"))
        if m:
            ts, cid, mes, ano, processados = m.groups()
            t = epoch(ts)
            if inicio <= t < fim:
                fins_mensal.append(
                    (t, int(cid), int(mes), int(ano), int(processados))
                )
            continue

        m = FALHA.match(linha)
        if m:
            ts, cid = m.groups()
            t = epoch(ts)
            if inicio <= t < fim:
                fins_mensal.append((t, int(cid), 0, 0, -1))

    # Passagem exclusivamente numerica para a segunda fase.
    print("PROJECAO =", (
        JANELAS, sorted(acessos), fins_mensal, invalidas
    ))


def catalogo():
    from django.db import connection, DatabaseError

    with connection.cursor() as c:
        c.execute("""
            SELECT count(*)
            FROM pg_catalog.pg_extension
            WHERE extname = 'pg_stat_statements'
        """)
        print("pg_stat_statements_instalado", c.fetchone()[0])

        c.execute("""
            SELECT current_setting('log_lock_waits', true) = 'on'
        """)
        print("log_lock_waits_habilitado", int(bool(c.fetchone()[0])))

        c.execute("""
            SELECT n.nspname
            FROM pg_catalog.pg_extension e
            JOIN pg_catalog.pg_namespace n ON n.oid = e.extnamespace
            WHERE e.extname = 'pg_stat_statements'
        """)
        linha = c.fetchone()

    if linha is None:
        print("pg_stat_statements_duracao", NV)
        return

    tabela = connection.ops.quote_name(linha[0]) + ".pg_stat_statements"
    try:
        with connection.cursor() as c:
            c.execute(f"""
                SELECT count(*), coalesce(sum(calls), 0),
                       coalesce(sum(total_exec_time), 0) / 1000
                FROM {tabela}
                WHERE dbid = (
                    SELECT oid FROM pg_catalog.pg_database
                    WHERE datname = current_database()
                )
            """)
            n, chamadas, segundos = c.fetchone()
            print("pgss_acumulado_banco", n, int(chamadas), float(segundos))
    except DatabaseError:
        print("pg_stat_statements_duracao", NV)


def medir():
    from colaboradores.models import Colaborador
    from ponto.models import Batida, FechamentoMensal, DiaPago
    from escala.models import CelulaDia, EventoCelula
    from chamados.models import ChamadoColaborador, DisputaSupervisao
    from core.models import LogAuditoria

    janelas, acessos, fins_mensal, invalidas = PROJECAO
    if janelas != JANELAS:
        raise SystemExit("Parametros divergentes")

    print("linhas_access_invalidas", invalidas)

    usuarios = {ident for _, _, tipo, ident in acessos if tipo == 2}
    donos = dict(Colaborador.objects.filter(
        usuario_id__in=usuarios
    ).values_list("usuario_id", "pk"))

    posts = []
    for rid, (fim, s, tipo, ident) in enumerate(acessos, 1):
        cid = ident if tipo == 1 else donos.get(ident) if tipo == 2 else None
        posts.append((rid, fim, s, cid))

    for janela, (a, b) in enumerate(JANELAS, 1):
        universo = [p for p in posts if a <= p[1] < b]
        lentas = [p for p in universo if p[2] > 5]
        print("janela", janela, "universo", len(universo),
              "lentas", len(lentas))

        if not universo:
            continue

        # O access log tem resolucao de um segundo.
        # Intervalo de compatibilidade, sujeito a correlacao imperfeita.
        lo = utc(min(t - s for _, t, s, _ in universo))
        hi = utc(max(t + 1 for _, t, _, _ in universo))
        cids = {cid for _, _, _, cid in universo if cid is not None}
        marcas = defaultdict(lambda: defaultdict(list))

        def marcar(nome, cid, pk, t, extra=()):
            marcas[nome][cid].append((pk, t, extra))

        def ler(nome, model, campo, filtros=None, extras=()):
            # SELECT de campos numericos e temporais.
            q = model.objects.filter(
                colaborador_id__in=cids,
                **{campo + "__gte": lo, campo + "__lt": hi},
                **(filtros or {})
            ).order_by()
            for pk, cid, ts, *extra in q.values_list(
                "pk", "colaborador_id", campo, *extras
            ).iterator():
                marcar(nome, cid, pk, ts.timestamp(), tuple(extra))

        # app/ponto/models.py:84
        ler("batida", Batida, "criado_em", {"origem": "app"})

        # app/ponto/services/fechamento.py:1372-1428,1462
        ler("mensal", FechamentoMensal, "derivado_em",
            extras=("mes", "ano"))
        ler("dia_pago", DiaPago, "lavrado_em", {
            "versao": "motor",
            "evento_origem": "recalcular_fechamento_mes",
        }, extras=("mes", "ano"))

        # app/ponto/portas/celula.py:1699-1704,1795-1806
        ler("julgamento", CelulaDia, "julgada_em")
        ler("veredito", CelulaDia, "veredito_em",
            {"veredito_via": "cartorio"})
        ler("evento", EventoCelula, "criado_em",
            {"pedido_recalculo__isnull": True})

        # app/chamados/models.py:57-81,1920-1930
        ler("chamado", ChamadoColaborador, "criado_em", {
            "modulo_origem__in": [
                "batida_ausente", "disputa_supervisao",
                "batida_fora_escala_leve",
            ],
        })
        ler("disputa", DisputaSupervisao, "aberta_em")

        # app/core/observ.py:121-152
        # app/ponto/portas/celula.py:1687-1710
        auditorias = list(LogAuditoria.objects.filter(
            modelo="CelulaDia",
            acao="veredito_celula",
            valor_depois__via="cartorio",
            ator__isnull=True,
            criado_em__gte=lo,
            criado_em__lt=hi,
        ).order_by().values_list("pk", "objeto_id", "criado_em"))

        celulas = dict(CelulaDia.objects.filter(
            pk__in={obj for _, obj, _ in auditorias},
            colaborador_id__in=cids,
        ).values_list("pk", "colaborador_id"))

        for pk, obj, ts in auditorias:
            cid = celulas.get(obj)
            if cid is not None:
                marcar("auditoria", cid, pk, ts.timestamp())

        for n, (t, cid, mes, ano, quantidade) in enumerate(
            fins_mensal, 1
        ):
            if cid in cids and lo.timestamp() <= t < hi.timestamp():
                marcar("fim_mensal", cid, n, t, (mes, ano, quantidade))

        atribuicoes = []
        usos = Counter()

        for rid, fim, duracao, cid in universo:
            inicio = fim - duracao
            m = {
                nome: [
                    x for x in por_colab.get(cid, [])
                    if inicio <= x[1] < fim + 1
                ]
                for nome, por_colab in marcas.items()
            }

            for nome, itens in m.items():
                usos.update((nome, x[0]) for x in itens)

            fm = m.get("fim_mensal", [])
            comps = {
                extra[:2] for _, _, extra in fm
                if extra[2] >= 0
            }
            comps_mensal = {x[2] for x in m.get("mensal", [])}
            comps_diapago = {x[2] for x in m.get("dia_pago", [])}

            # Filtros candidatos. Nenhuma identidade integra o predicado.
            filtros = {
                "mensal_termino": bool(fm),
                "mensal_processou": any(x[2][2] > 0 for x in fm),
                "mensal_duas_competencias": len(comps) >= 2,
                "mensal_e_diapago": bool(comps_mensal & comps_diapago),
                "cartorio_carimbo": bool(
                    m.get("julgamento") or m.get("veredito")
                    or m.get("auditoria")
                ),
                "evento_celula": bool(m.get("evento")),
                "emissao": bool(m.get("chamado") or m.get("disputa")),
            }
            atribuicoes.append((rid, duracao, cid, m, filtros))

        for rid, s, cid, m, filtros in atribuicoes:
            if s <= 5:
                continue

            ambiguos = sum(
                usos[(nome, x[0])] > 1
                for nome, itens in m.items() for x in itens
            )

            print(
                "POST", rid, "colab", cid,
                "batidas_candidatas", [x[0] for x in m.get("batida", [])],
                "total_s", s,
                "trava_s", NV,
                "mensal_liquido_s", NV,
                "cartorio_emissao_push_s", NV,
                "resto_s", NV,
                "segundos_sem_atribuicao", s,
                "marcas_multiplos_POSTs", ambiguos,
                "vestigios", {k: len(v) for k, v in m.items()},
            )

        print("sem_colab_associavel", sum(
            cid is None for _, _, cid, _, _ in atribuicoes
        ))

        # Tabela causal. ND e diferente de zero medido.
        print("causa | batidas | segundos | FP | FN")
        for causa in ("trava", "mensal", "cartorio_emissao_push", "resto"):
            print(causa, NV, NV, NV, NV)

        print("POSTs_lentos_sem_decomposicao", len(lentas),
              "segundos", round(sum(p[2] for p in lentas), 3))

        # CORTES.md:710. Teste no universo inteiro, inclusive rapidas. [nao verificado]
        # Os segundos abaixo sao dos POSTs selecionados.
        print("filtro | TP | FP | FN | TN | segundos_POSTs_lentos")

        for nome in atribuicoes[0][4]:
            tp = fp = fn = tn = 0
            segundos = 0.0
            for _, s, _, _, filtros in atribuicoes:
                afetado = s > 5
                positivo = filtros[nome]
                if afetado and positivo:
                    tp += 1
                    segundos += s
                elif positivo:
                    fp += 1
                elif afetado:
                    fn += 1
                else:
                    tn += 1

            assert tp + fp + fn + tn == len(universo)
            print(nome, tp, fp, fn, tn, round(segundos, 3))

    catalogo()


if PROJECAO is None:
    extrair()
else:
    medir()
```

### Critério para interpretar a saída

A junção temporal pode encontrar vestígios produzidos por outra requisição ou pelo cron. A ausência de vestígio também pode decorrer de deduplicação, relavra posterior ou retenção do log. O access log guarda sete dias e os eventos processados têm retenção de sete dias. (`app/ponto/registro_batida.py:198-205`, `app/ponto/services/dia_pago.py:393-395`, `app/core/management/commands/rotacionar_access_log.py:32`, `app/chamados/reconciliador.py:1434,1631`)

Mesmo um filtro candidato com FP=FN=0 nas duas janelas precisa representar um atributo causal para satisfazer o corte. A duração causal individual e a decomposição completa continuam [nao verificado]. (`app/docs/CORTES.md:710`)

## 3. O título da obra e a lei viva

**Sim. O RECALCULO-INLINE é exatamente o `_rodar` do mensal executado pelo `on_commit` dentro da pilha do POST.** O BACKLOG descreve expressamente esse caminho e registra a medida de outubro de 234–258 queries e aproximadamente 250–320 ms por batida. (`app/docs/BACKLOG.md:819`)

O caminho na cópia é:

1. `registrar_batida` cria a batida e chama `_fechamento_por_evento`. (`app/ponto/registro_batida.py:222-230`)
2. A porta reúne os dias e chama `recalcular_por_evento`. (`app/ponto/registro_batida.py:254-262`)
3. `_rodar` adquire as travas, deduplica competências e chama `recalcular_fechamento_mes`. (`app/ponto/services/fechamento.py:2178-2197`)
4. O adaptador registra `_rodar` em `on_commit`. Em autocommit, sua execução integra a latência do POST. (`app/ponto/services/fechamento.py:2211-2219`, `app/docs/BACKLOG.md:819`)

[truncado em 20000 de 21101 caracteres]

## 17/12 20:22 · sessao 27d57af8b212 · SELOS-LENTOS-CENSO-300 · leitura · origem=Code

RESUMO: vermelho | proximo: corrigir o aval e resolver a dependencia circular de pousos | onde: CLAUDE.md:305

### 1. Construtor e rito

**DECIDIDO PELA LEI CLAUDE.md:293-305:** a fatia é do **Codex**, pois foi aberta depois do corte 0950, conforme `app/docs/BACKLOG.md:1527`. O construtor espera o pouso da PETREA-CODEX-1212-0945. | contestavel

- Os três arquivos principais do A/B pertencem à pétrea, conforme `bin/codex_pergunta.sh:293-303` e `x_4_arquivos_ab.txt:1-8`.
- O rito exige mão única, dossiê, RED, mutantes, volta intermediária, verificador, inteira verde, opus final completo e `APROVA-DIFF` antes do merge. (`CLAUDE.md:301-305`, `.claude/skills/fila-e-dossie/SKILL.md:34`, `.claude/skills/cura-e-selos/SKILL.md:38-57`).
- Os 285,4 s de média ainda não autorizam baixar o teto. Uma execução barateada levou 310,5 s, ficando 10,5 s acima do objetivo. (`app/docs/BACKLOG.md:1527`).

### 2. O censo sozinho resolve a n9?

| Horário | Selo | Teto | Duração da volta |
|---|---|---:|---:|
| 19:31 | Censo | 420 s | 777 s |
| 19:44 | Censo | 420 s | 791 s |
| 20:07 | B3 | 300 s | 425 s |
| 20:15 | B3 | 300 s | 384 s |

Fonte: `x_2_quedas_n9.txt:1-4`.

**DECIDIDO PELA LEI CLAUDE.md:146-150:** o PRONTO exige a bateria verde, inclusive B3. O executor interrompe a bateria no primeiro selo sem rc 0. (`bin/suite_impacto_host.sh:8-39`). | contestavel

O B3 é intermitente e pode passar numa próxima execução. A eficácia do A/B sobre ele permanece [nao verificado]. Sua cura tem dona própria, B3-SOLTA-INSTAVEL, igualmente dependente da PETREA (`x_3_backlog.txt:1`).

### 3. Proibição de relançar a n9

A suspensão temporária da n9 é compatível com a VOLTA DO MEIO e com a exigência de inteira verde antes do pouso. Ambas são portas de avanço no rito. A fatia do censo deverá cumprir suas próprias provas. (`CLAUDE.md:146-150,171-174`). [nao verificado]

**Existe, porém, uma dependência circular de ordem:**

1. SELOS n9 espera CENSO-300 (`x_1_aval.txt:1`).
2. CENSO-300 espera PETREA (`CLAUDE.md:303-305`).
3. PETREA espera o pouso da ESMERIL fatia 1 (`app/docs/CORTES.md:697`, corte Ronald).
4. ESMERIL está registrada como travada pela SELOS (`app/docs/BACKLOG.md:2964`).

DEPENDENCIA-PUXA herda prioridades, mas não resolve esse ciclo (`.claude/skills/fila-e-dossie/SKILL.md:35`).

### 4. DIVERGENCIA AO CHAT

Foram quatro quedas, duas por censo e duas por B3, acumulando **39 min 37 s de duração das voltas** (`x_2_quedas_n9.txt:1-4`).

- **Opção A — preservar os cortes vigentes.** Corrigir a hipótese do aval, retirando a dependência obrigatória do pouso do CENSO-300 para relançar a n9. Retomar quando houver condição técnica favorável demonstrada. Custo observado por tentativa entre 384 e 791 s, com risco de nova infra. (`CLAUDE.md:207-211`, `x_2_quedas_n9.txt:1-4`). [nao verificado]
- **Opção B — corte Ronald específico.** Autorizar excepcionalmente o opus a construir as curas do censo e B3 antes do pouso do wrapper. Preservar mão única, inteira verde e APROVA-DIFF. Custo de dois ritos de cura, duração [nao verificado]. Exige alteração da ordem estabelecida em `CLAUDE.md:297-305`. [nao verificado]

**Agora**, registrar a correção do aval pela LEI-PELO-CODEX, preparar os dossiês e seguir a fila independente enquanto se resolve a ordem circular (`CLAUDE.md:193-225`).

## 17/12 20:21 · sessao 9232cce942ff · O317 · construtor · origem=Code

RESUMO: achado | proximo: Code executar suite, REDs e mutantes | onde: app/ponto/services/fechamento.py:636

**Diff pronto em cinco arquivos autorizados.**

- **B1.** A cobertura pertence ao pedido emitido pelo próprio ato. A baixa exige a mesma chave, janela e calendário lavrado. Pedidos antigos sem essa comprovação seguem para apuração. `app/chamados/services/passivo_validado.py:534` · `app/ponto/portas/celula.py:1533` · `app/ponto/services/fechamento.py:749`
- **B2.** Falha ou recusa do oráculo impede a publicação da chave. O retorno habitual de processados foi preservado. `app/ponto/services/fechamento.py:1546` · `app/ponto/services/fechamento.py:1563` · `app/ponto/portas/regen_exportada.py:296`

Escolhi comparar a janela e os registros de feriado já carregados pelo escritor, incluindo a margem das batidas. O custo adicional é uma consulta ao calendário por conferência de cobertura. Alterações de feriados de outras abrangências também podem provocar reapuração. Tempo de execução [nao verificado]. `app/ponto/services/fechamento.py:627`

### REDs

| Caso | Vermelho esperado na b3 |
|---|---|
| R10 | Pedido anterior recebe baixa sem nova lavra após alteração do calendário. `app/chamados/tests/test_o317_b1_lavra_unica.py:427` |
| R11 | A diária de 20/07 permanece na competência após mudança do corte. `app/chamados/tests/test_o317_b1_lavra_unica.py:452` |
| R12 | A falha do oráculo recebe baixa financeira e impede a recuperação. `app/chamados/tests/test_o317_b1_lavra_unica.py:482` |

Os nove REDs anteriores foram conservados. Análise sintática dos cinco arquivos, `git diff --check` e aplicabilidade dos blocos abaixo conferidas. Execução da suite, motivos efetivos dos REDs e morte dos mutantes [nao verificado]. [nao verificado]

### Chamadores

O consumidor durável permanece em `app/chamados/reconciliador.py:1650`. Os demais chamadores incluem POST de recálculo, comandos de fechamento e lavratura de diárias, eventos de HE e regeneração de cadastro. As opções novas são facultativas. `app/ponto/views.py:1276` · `app/ponto/management/commands/recalcular_fechamento.py:130` · `app/ponto/management/commands/lavrar_dias_pagos.py:108` · `app/ponto/portas/he.py:250` · `app/ponto/services/cadastro_futuro.py:65`

### Mutantes independentes

Cada bloco é aplicável individualmente sobre a entrega, a partir da raiz da cópia. Resultados esperados abaixo [nao verificado].

**a — R1, R2 e R3.** Repete a lavra pela batida. `app/chamados/tests/test_o317_b1_lavra_unica.py:136`

```diff
--- a/app/ponto/registro_batida.py
+++ b/app/ponto/registro_batida.py
@@ -273,5 +273,5 @@
             dias.add(data_turno)
         lavras_regen = getattr(colaborador, '_lavras_regen_do_plantio', None) if criada else None
-        opcoes = {'lavras_regen': lavras_regen} if lavras_regen is not None else {}
+        opcoes = {}
         recalcular_por_evento(colaborador, quando, motivo=motivo,
                               dias_da_jornada=tuple(sorted(dias)), serializar=True, **opcoes)
```

**b — R1 e R2.** Repete a lavra pela célula. `app/chamados/tests/test_o317_b1_lavra_unica.py:143`

```diff
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -268,6 +268,5 @@
         _n = 0
         pedidos_duraveis = []
-        despacho = ({'lavras_regen': lavras_regen, 'pedidos_duraveis': pedidos_duraveis}
-                    if lavras_regen is not None else {})
+        despacho = {}
         for _ec, _de, _ate in _plano:
             # O HORIZONTE (estender a regeneracao ate o fim da competencia atual) e do vinculo ATIVO, como era:
```

**c — R4.** Exige alteração do hash para reconhecer lavra. `app/chamados/tests/test_o317_b1_lavra_unica.py:170`

```diff
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -294,5 +294,5 @@
         chave_lavrada = None
         chave = (colaborador.empresa_id, colaborador.pk, mes, ano)
-        if (lavras_regen is not None and lavrados and chave in lavras_completas and _depois
+        if (lavras_regen is not None and _h_antes != _h_depois and lavrados and chave in lavras_completas and _depois
                 and all(_depois[campo] is not None for campo in (
                     'minutos_previstos', 'minutos_abonados', 'minutos_realizados',
```

**d — R5 direto e durável.** Suprime a competência vizinha. `app/chamados/tests/test_o317_b1_lavra_unica.py:197` · `app/chamados/tests/test_o317_b1_lavra_unica.py:224`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2237,7 +2237,5 @@
                     if chave in competencias:
                         continue
-                    if lavras_regen and _insumos_da_lavra_conferem(
-                            atual, _m, _a, lavras_regen.get((atual.empresa_id, colaborador_id, _m, _a))):
-                        competencias.add(chave)
+                    if lavras_regen:
                         continue
                     opcoes = {'pautas_dp': pautas_do_evento} if serializar or pautas_dp is not None else {}
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1530,4 +1530,6 @@
     for cel in CelulaDia.objects.filter(colaborador_id=colaborador.pk, data__in=chaves_por_dia).order_by('data'):
         chave = chaves_por_dia[cel.data]
+        if lavras_regen and chave not in lavras_regen:
+            continue
         # Só o INSERT deste ato recebe a prova da lavra. O consumidor relê os insumos.
         emitir_evento_celula(cel, pedido_recalculo=(dict(pedido, chave_lavrada=chave,
```

**e — R6.** Conserva cobertura após rollback. `app/chamados/tests/test_o317_b1_lavra_unica.py:258`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2204,4 +2204,8 @@
 
     colaborador_id = getattr(colaborador, 'pk', colaborador)
+    if lavras_regen is not None:
+        recalcular_por_evento.lavras_anteriores = lavras_regen
+    else:
+        lavras_regen = getattr(recalcular_por_evento, 'lavras_anteriores', None)
 
     if no_atomic_do_ato:
```

**f — R7.** Publica chave com grade ausente. `app/chamados/tests/test_o317_b1_lavra_unica.py:295`

```diff
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -294,8 +294,5 @@
         chave_lavrada = None
         chave = (colaborador.empresa_id, colaborador.pk, mes, ano)
-        if (lavras_regen is not None and lavrados and chave in lavras_completas and _depois
-                and all(_depois[campo] is not None for campo in (
-                    'minutos_previstos', 'minutos_abonados', 'minutos_realizados',
-                ))):
+        if lavras_regen is not None and lavrados and chave in lavras_completas and _depois:
             chave_lavrada = chave
             lavras_regen[chave] = lavras_completas[chave]
```

**g — R8.** Suprime a emissão do evento coberto. `app/chamados/tests/test_o317_b1_lavra_unica.py:336`

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1530,4 +1530,6 @@
     for cel in CelulaDia.objects.filter(colaborador_id=colaborador.pk, data__in=chaves_por_dia).order_by('data'):
         chave = chaves_por_dia[cel.data]
+        if lavras_regen and chave in lavras_regen:
+            continue
         # Só o INSERT deste ato recebe a prova da lavra. O consumidor relê os insumos.
         emitir_evento_celula(cel, pedido_recalculo=(dict(pedido, chave_lavrada=chave,
```

**h — R9.** Conserva o atributo na instância após o ato. `app/chamados/tests/test_o317_b1_lavra_unica.py:370`

```diff
--- a/app/ponto/registro_batida.py
+++ b/app/ponto/registro_batida.py
@@ -260,5 +260,5 @@
                 restaurar.callback(setattr, colab, '_lavras_regen_do_plantio', colab._lavras_regen_do_plantio)
             else:
-                restaurar.callback(delattr, colab, '_lavras_regen_do_plantio')
+                pass
             colab._lavras_regen_do_plantio = lavras_regen
         yield
```

**i — R10.** Dá baixa em pedido anterior durante a REGEN seguinte. `app/chamados/tests/test_o317_b1_lavra_unica.py:418`

```diff
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -300,4 +300,10 @@
             chave_lavrada = chave
             lavras_regen[chave] = lavras_completas[chave]
+            from django.utils import timezone
+            from escala.models import EventoCelula
+            EventoCelula.objects.filter(
+                colaborador_id=colaborador.pk, recalculado_em__isnull=True,
+                pedido_recalculo__chave_lavrada=list(chave),
+            ).update(recalculado_em=timezone.now())
         for emitir_pedido in pedidos_duraveis:
             emitir_pedido()
```

**i-feriado — R10.** Aceita cobertura com calendário alterado. `app/chamados/tests/test_o317_b1_lavra_unica.py:427`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -643,5 +643,5 @@
     ini, fim = janela
     feriados = carregar(ini - MARGEM_BATIDAS_APURACAO, fim + MARGEM_BATIDAS_APURACAO)
-    return insumos.get('feriados') == _feriados_da_lavra(janela, feriados)
+    return True
 
 
```

**j — R11.** Aceita cobertura após mudança de corte. `app/chamados/tests/test_o317_b1_lavra_unica.py:452`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -639,5 +639,5 @@
 
     janela = janela_fechamento(mes, ano, colab.empresa)
-    if not insumos or insumos.get('janela') != [d.isoformat() for d in janela]:
+    if not insumos:
         return False
     ini, fim = janela
```

**k — R12.** Publica cobertura com falha do oráculo. `app/chamados/tests/test_o317_b1_lavra_unica.py:482`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1561,5 +1561,5 @@
             if falha_lavra is None:
                 processados += 1
-                if lavras_completas is not None and not somente_leitura and not falhou_oraculo:
+                if lavras_completas is not None and not somente_leitura:
                     janela = (_data_ini, _data_fim)
                     lavras_completas[(colab.empresa_id, colab.pk, mes, ano)] = {
```

**LEI-AKITA padrao=Single Writer Principle | certificação pendente | onde: app/ponto/services/fechamento.py:1563**

## 17/12 20:17 · sessao 4884e30fef83 · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | proximo: provar a trava compartilhada nas lavras e estratificar o alcance | onde: app/folha/export.py:612

## 1. Quem segura a Empresa

A medida aponta dois caminhos dominantes, **o recálculo mensal e o cartório**. Ambos adquirem Empresa antes de Colaborador. `app/ponto/services/fechamento.py:2254–2263` · `app/ponto/services/cartorio.py:1055–1093`

A sonda registra `RowShareLock` na relação, considera qualquer trava pendente da transação e infere a posse pela primeira amostra sem espera. Portanto, a identificação da função é por compatibilidade da sequência de tabelas. A posse exata de cada linha e o SQL executado estão [nao verificado]. `x_6_janela.py:7–28` (anexo)

### Posse por conjunto de tabelas

E = Empresa, C = Colaborador. Os valores são segundos de posse estimada nos anexos.

| Conjunto além de E+C | 18:56 | 08:22 | Função compatível na cópia |
|---|---:|---:|---|
| DiaPago + FechamentoMensal | 71,8 | 39,8 | `recalcular_fechamento_mes`, sob `_colaborador_do_evento_travado`. `app/ponto/services/fechamento.py:2195–2197,2254–2263` |
| Apenas E+C | 33,0 | 14,4 | `julgar_colab`, com julgamento que termina sem lavra, ou `_rodar`, com competência repetida. `app/ponto/services/cartorio.py:1641–1659` · `app/ponto/services/fechamento.py:2185–2193` |
| CelulaDia | 11,1 | 0,5 | `carimbar` → `salvar_e_emitir`, atualização de insumos. `app/ponto/portas/celula.py:1526–1547,1786–1807` |
| CelulaDia + auditoria + EventoCelula | 9,0 | 0,5 | `lavrar_veredito` → `carimbar`. `app/ponto/services/cartorio.py:2181–2212` · `app/ponto/portas/celula.py:1682–1712` |
| Chamado + Disputa + Pergunta + Followup + célula + auditoria + evento, com ou sem Justificativa | 5,3 | 15,0 | `julgar_colab` → emissão e repasse por `_abrir_chamado`. `app/ponto/services/cartorio.py:2110–2241` · `app/ponto/management/commands/detectar_ausencias.py:784–831` |
| Chamado + Disputa + Pergunta + célula + auditoria + evento | — | 19,1 e 0,8 | Mesmo caminho de emissão, atualização e repasse. `app/ponto/services/cartorio.py:1123–1173,2155–2181` |
| Chamado + Disputa + célula + auditoria + evento | — | 0,0 | Compatível com reconciliação do cartório. Ramo exato [nao verificado]. `app/ponto/services/cartorio.py:1123–1173` |
| Chamado + célula | 1,1 | — | Compatível com `_espelhar_marcos`. `app/ponto/management/commands/detectar_ausencias.py:546–573` |
| Auditoria | 0,6 | 0,3 | `core.observ.evento` escreve a tabela. A função que originou o ato está [nao verificado]. `app/core/observ.py:94,152` |
| CelulaDia + EventoCelula | 0,2 | — | Compatível com `carimbar_precedencia`. `app/ponto/portas/celula.py:1810–1821` |
| Somente Empresa | 0,0 | — | Aquisição inicial compatível com qualquer chamador de `travar_entrega`. Função específica [nao verificado]. `app/folha/export.py:599–618` |

Fontes dos valores: `x_3_pior_janela_1856.txt:5–13` · `x_4_janela_0822.txt:5–13` (anexos).

### Maiores posses

- **18:56:** 13 das 15 maiores posses apresentam a sequência do mensal, carregando insumos e apurando antes de escrever FechamentoMensal e DiaPago. O caso de 19:00:32 apresenta 5,5 s de espera e 4,6 s de posse estimada. `x_3_pior_janela_1856.txt:15–29` · `app/ponto/services/fechamento.py:723–844,965,1370,1417–1428`
- **19:00:18, 3,4 s:** cartório, com emissão e repasse. **19:00:06, 2,5 s:** cartório compatível com julgamento sem lavra, após ler célula, batidas, chamados e disputas. `x_3_pior_janela_1856.txt:18,24` · `app/ponto/services/cartorio.py:1641–1659,2181–2241`
- **08:30:36, 08:30:11, 08:31:11 e 08:31:20:** cartório, com posses de 15,0, 9,5, 5,6 e 4,0 s. A leitura de `PushSubscription` é compatível com o envio síncrono de push dentro do julgamento. Tempo exclusivamente gasto na rede [nao verificado]. `x_4_janela_0822.txt:15–19` · `app/ponto/management/commands/detectar_ausencias.py:784–797` · `app/chamados/services/disputa_emissao.py:1913–1945`
- As demais maiores posses da manhã são compatíveis com o mensal, salvo a passada de 08:30:07 de 1,8 s, compatível com cartório sem lavra. `x_4_janela_0822.txt:18–29` · `app/ponto/services/cartorio.py:1641–1659`

**As 90 transações sem escrita de 18:08:** o enunciado informa 12,5 s. O resumo fornece 98 transações, 15,0 s de posse e zero espera na janela. A divisão entre cartório sem lavra e deduplicação mensal está [nao verificado]. `x_5_resumo_17_janelas.txt:8` · `app/ponto/services/fechamento.py:2191–2193` · `app/ponto/services/cartorio.py:1641–1659`

## 2. Por que a trava existe e quanto precisa durar

Existem três obrigações:

1. **Entrega × lavra.** O TXT deve observar uma apuração coerente com os abertos gravados. A lavra deve observar o TXT vigente quando aplicar K6. A exclusão fecha a corrida entre conferir a entrega e publicar a escrita. `app/folha/views.py:135,181–188,266` · `app/ponto/services/fechamento.py:1079–1110`
2. **Cadastro × competência.** O mensal relê Colaborador e Empresa sob trava, calcula a competência da empresa atual e repete a aquisição se houve transferência. `app/ponto/services/fechamento.py:2184–2196,2243–2263`
3. **Atos de frota.** A restauração de previsto usa Empresa para serializar a fotografia e os hashes anterior e posterior da frota. `app/ponto/portas/regen_exportada.py:145–181`

A exclusão com a entrega precisa alcançar o commit do ato protegido. Entretanto, existe uma diferença entre excluir uma entrega e excluir a lavra de outro colaborador. Hoje ambas disputam o mesmo `FOR NO KEY UPDATE`. `app/folha/export.py:582–618`

A batida já atravessa escopos distintos de cartório e mensal. O mensal roda no `on_commit`, que, em autocommit, continua pagando seu custo no request. `app/ponto/registro_batida.py:222–230,254–262` · `app/ponto/services/fechamento.py:2178–2219` · `app/docs/BACKLOG.md:819`

## 3. MENOS-E-MAIS — duas candidatas

### A. Compartilhar a trava de Empresa nas lavras individualizadas

**Candidata preferida para prova.** Usar `FOR SHARE` na mesma linha de Empresa nas lavras por colaborador, conservando `FOR NO KEY UPDATE` no TXT, REGEN e demais atos exclusivos. A compatibilidade deve ser provada no PostgreSQL real [nao verificado]. `app/folha/export.py:599–618` · `app/chamados/models.py:3150–3204`

Com esse desenho, espera-se permitir que dois colaboradores distintos apurem simultaneamente, preservando a exclusão com a entrega e a serialização das operações do mesmo colaborador. Ganho quantitativo [nao verificado].

**Há um impedimento concreto para aplicar a troca indiscriminadamente ao cartório.** O repasse pode alcançar outros colaboradores por relações legadas entre Pergunta, Disputa e Chamado. O cartório já adquiriu seu primeiro Colaborador quando chega ao repasse. Compartilhar Empresa pode expor um impasse entre dois donos cruzados. `app/ponto/services/cartorio.py:1091` · `app/chamados/services/disputa_emissao.py:964–1040`

O mensal individualizado é o primeiro alcance demonstrável. Para incluir cartório, é necessário provar o conjunto de donos e sua aquisição ordenada pela porta existente. O custo é alterar o modo na porta de trava, conferir a reentrada e provar a concorrência. A eliminação integral da fila da batida permanece [nao verificado].

### B. Reusar a Empresa relida e evitar aquisições redundantes

O adaptador já deduplica competências, porém consulta a chave depois de adquirir Empresa e Colaborador. A aquisição repetida e a carga redundante podem ser reduzidas, preservando a reconferência de empresa e corte. `app/ponto/services/fechamento.py:551–566,2184–2197`

Custo menor de construção e de prova. Continua existindo a fila entre colaboradores distintos. Economia produtiva [nao verificado].

**Decisão técnica:** A enfrenta a causa estrutural da fila. B reduz trabalho sob a trava. A segurança da extensão de A ao cartório ainda precisa ser demonstrada. `CLAUDE.md:175–179` · `app/chamados/services/disputa_emissao.py:964–1040`

## 4. Censo de impacto

Os **14 sítios explícitos de aquisição** na cópia são:

| Ato | Sítios |
|---|---|
| Mensal por evento e cartório | `app/ponto/services/fechamento.py:2256` · `app/ponto/services/cartorio.py:1067` |
| TXT web e regeração | `app/folha/views.py:135` · `app/folha/management/commands/regerar_txt_dominio.py:67` |
| Mensal genérico | `app/ponto/services/fechamento.py:765,1100` |
| Regeneração e restauração de previsto | `app/ponto/portas/celula.py:276` · `app/ponto/portas/regen_exportada.py:148` |
| Revisão, HE, ausência e plano de folgas | `app/ponto/services/par_relampago_na_lista.py:184` · `app/ponto/portas/he.py:163` · `app/ponto/services/ausencia.py:83` · `app/escala/views_plano_folgas.py:121` |
| Backfill de fio e diff Partido | `app/chamados/management/commands/backfill_fio_morto_e4b.py:474` · `app/ponto/management/commands/diff_reclassificar_partido.py:244` |

Leitores da sentinela abrangem essas portas e `DecisaoPergunta.registrar`. Qualquer alteração de modo deve preservar a ordem Empresa → Colaborador e a validade do registro transacional. `app/folha/export.py:621–665` · `app/chamados/models.py:5284`

Outros concorrentes e consumidores relevantes:

- Cadastro de Empresa, por `save` e `update`. `app/colaboradores/services/estrutura.py:18–28`
- Escrita e invalidação do TXT, por `ExportacaoDominio.registrar` e `invalidar`. `app/folha/models.py:143–187`
- Cartão e aplicativo, que consomem o mensal gravado. `app/relatorios/cartao_pela_celula.py:48–69` · `app/api/views.py:1633–1642`
- Aprovação concorrente do mensal e recálculo repetido do passivo já possuem obras próprias. `app/docs/BACKLOG.md:3345,1808`

## 5. ENTRADA-DE-OBRA

### (1) JÁ FAZ?

Já mantém o mensal por evento, deduplica competências e protege a batida persistida contra falhas do recálculo. A concorrência entre lavras de colaboradores distintos ainda é restringida pela trava exclusiva de Empresa. `app/ponto/services/fechamento.py:2178–2219` · `app/folha/export.py:612–613`

### (2) QUANTO AFETA?

**1.627 de 7.197 respostas 200 acima de 5 s**, ou 22,6%, com p95 de 20,9 s e máximo de 71 s. O RELATO declarou que o sintoma passou no piso da entrada às 02:23. `app/docs/RELATO.md:8290`

Espera somada por janela, em segundos:

| Hora | Espera | Hora | Espera |
|---|---:|---|---:|
| 08:22 | 9,4 | 18:27 | 8,5 |
| 08:32 | 4,7 | 18:36 | 0 |
| 08:41 | 0 | 18:46 | 19,1 |
| 17:30 | 11,1 | 18:56 | 110,4 |
| 17:39 | 0 | 19:05 | 5,0 |
| 17:49 | 0 | 19:15 | 0 |
| 17:58 | 30,8 | 19:24 | 1,2 |
| 18:08 | 0 | 19:34 | 0 |
| 18:17 | 0 | 19:43 | 2,3 |
| | | 19:53 | 44,7 |
| | | 20:02 | 0 |

**Total: 247,2 s de espera estimada, 878,8 s de posse estimada e 11 de 20 janelas com espera.** Na pior janela, 54,4% da posse corresponde à assinatura mensal e 25,0% à de duas tabelas. `x_5_resumo_17_janelas.txt:1–20` · `x_3_pior_janela_1856.txt:3–6`

Batidas acima de 5 s por janela, colaboradores e dias efetivamente atingidos pela causa [nao verificado].

### (3) CABE NA ORIGEM?

Sim como candidata técnica, na porta existente de trava de entrega e nos chamadores que individualizam as lavras. `app/folha/export.py:599–618` · `app/ponto/services/fechamento.py:2256`

**O portão atual ainda não fecha.** O corte posterior das 18:45 exige estratificação por causa, conferência do universo e falso positivo e falso negativo zerados. Essa demonstração falta no material fornecido. `app/docs/CORTES.md:710`

## 6. Prova necessária antes do brief de construção

Como a entrada ficou pendente, o brief fica condicionado aos seguintes REDs pela porta real:

| RED | Mutante que deve morrer |
|---|---|
| Dois colaboradores da mesma Empresa, lavras simultâneas | Restaurar exclusividade entre lavras independentes |
| Mesmo colaborador, dois fatos concorrentes | Retirar a trava de Colaborador |
| TXT nas duas ordens de aquisição | Permitir TXT simultâneo à publicação protegida |
| Cartórios com donos cruzados no repasse | Adquirir o segundo dono fora da ordem |
| Transferência e virada do corte | Aproveitar Empresa ou competência da leitura antiga |
| Competência guardada e exportada fora da guarda | Suprimir veto, trilha ou preservação da fotografia anterior |

Fundamentos dos REDs: `app/ponto/services/fechamento.py:2184–2197,2243–2263` · `app/chamados/services/disputa_emissao.py:964–1040` · `app/ponto/tests/test_feriado_guarda_c11n.py:84` · `app/docs/LEIS.md:160–161`

**Limites:** preservar a porta, o juiz e o escritor únicos. Sem fila nova, cron, mudança de regra de cálculo ou ampliação do alcance sobre competência exportada. `CLAUDE.md:175–179,194–196`

**Padrão:** Single Writer Principle, conservando uma única autoridade de aquisição da trava e os escritores existentes. `app/docs/GLOSSARIO.md:12` · `app/docs/LEIS.md:146`

**Perguntas de lei: 0.** As pendências são de prova técnica e medição causal. `CLAUDE.md:199–207` · `app/docs/CORTES.md:710`

Nenhum arquivo alterado. Execução dos REDs, confirmação do hash Git e atribuição causal individual em produção [nao verificado].

## 17/12 20:16 · sessao a2af7bba0d93 · - · - · origem=Ronald (tmux)

**Lei viva e admissão**

- MENOS-E-MAIS exige cura na origem sem mecanismo novo. A ENTRADA-DE-OBRA exige aferir alcance em colaboradores e dias. `CLAUDE.md:175–179,233–238`.
- O RELATO já declarou que a latência passou no piso de entrada: 7.197 respostas 200, 1.627 acima de 5 s, p95 de 20,9 s, máximo de 71 s. `app/docs/RELATO.md:8290`.
- O corte posterior exige estratificação causal, com falsos positivos e negativos zerados na competência e conferência na anterior. A associação entre bloqueios e colaboradores, dias ou POSTs está [nao verificado]. `app/docs/CORTES.md:710`.
- FOLHA-ONLINE e PAR foram encerradas sem pouso. As obras atuais O317 e RECALCULO-APAGA-APROVACAO cruzam o adaptador e escritor mensal. `app/docs/BACKLOG.md:1808,2617,3339,3345`.

**Candidata mínima**

Avaliar aquisição compartilhada da mesma linha Empresa nas lavras individualizadas de cartório e mensal serializado, conservando a exclusividade dos outros atos, especialmente TXT e REGEN. `app/ponto/services/cartorio.py:1055–1093`, `app/ponto/services/fechamento.py:2243–2263`, `app/folha/views.py:135`, `app/folha/management/commands/regerar_txt_dominio.py:67`.

A porta já usa `no_key=True`. A alternativa seria `FOR SHARE`, cuja compatibilidade efetiva precisa de prova [nao verificado]. A REGEN exige exclusão das demais lavras para o hash de frota. `app/folha/export.py:599–618`, `app/ponto/portas/regen_exportada.py:147–170`.

Preservar ordem Empresa → Colaborador, conferência de sentinela, exclusividade entre lavras do mesmo dono, reentrada e ausência de promoção silenciosa do modo compartilhado. `app/folha/export.py:582–665`, `app/chamados/models.py:5273–5284`. Escritas cadastrais também concorrem pela Empresa. `app/colaboradores/services/estrutura.py:18–28`.

A alternativa de outbox empregaria o consumidor existente, porém a cobertura durável da batida sem célula e o prazo de atualização estão [nao verificado]. O cartório continuaria sujeito à fila. `app/ponto/portas/celula.py:1488–1514,1526–1547`, `app/chamados/reconciliador.py:1591`, `app/escala/models.py:2000–2009`.

**Limite da medida**

Nas vinte janelas houve 878,8 s de posse estimada e 247,2 s de espera estimada, com espera em onze janelas. `x_5_resumo_17_janelas.txt:1–20` (anexo). A sonda inclui transações com `RowShareLock` concedido na **relação**, considera qualquer lock pendente e registra somente a primeira aparição de cada modo/tabela. Função executada, PK da linha, duração exata da posse, DML efetivo e atribuição ao POST estão [nao verificado]. `x_6_janela.py:9–29` (anexo).

O dossiê deve fechar censo, matriz RED, escopo, concorrência, mutantes e perguntas de lei antes da construção. `.claude/skills/fila-e-dossie/SKILL.md:32–34`, `CLAUDE.md:173–174`. O padrão aplicável à alternativa inline é Single Writer Principle, mantendo o juiz, a porta e o escritor únicos. `app/docs/GLOSSARIO.md:12`, `app/docs/LEIS.md:146`.

## 17/12 20:15 · sessao ec3c6f95f01a · - · - · origem=Ronald (tmux)

### Cartório e emissão

| Assinatura medida | Função compatível na cópia |
|---|---|
| Empresa + Colaborador, sem escrita | `julgar_colab` toma ambas antes da releitura e do cálculo. Impressão igual, turno cedo ou competência protegida permitem sair sem lavra. A precedência também é idempotente. `app/ponto/services/cartorio.py:1055–1093,1613–1664` · `app/ponto/portas/celula.py:1810–1821` |
| + Célula | `carimbar` → `salvar_e_emitir`. Alteração exclusivamente de insumos não emite evento. `app/ponto/portas/celula.py:1485,1526–1547,1786–1807` |
| + Célula, auditoria e evento | `lavrar_veredito` → `carimbar` → `salvar_e_emitir`. `app/ponto/services/cartorio.py:2181–2212` · `app/ponto/portas/celula.py:1682–1712` |
| + Célula e evento, sem auditoria | `carimbar_precedencia` ou alteração da ata sob decisão humana. `app/ponto/portas/celula.py:1646–1660,1810–1821` |
| + Chamado, Disputa, Pergunta, Followup e Justificativa | Emissão, repasse e reconciliação do cartório. `app/ponto/services/cartorio.py:1123–1150,1160–1173,2110,2155–2241` · `app/ponto/management/commands/detectar_ausencias.py:784–821` |
| + Chamado e Célula | Compatível com espelhamento de marcos do chamado. A função exata está [nao verificado]. `app/ponto/management/commands/detectar_ausencias.py:546–573` |
| + Auditoria isolada | Função exata [nao verificado]. |

As maiores posses do cartório às 08:30:36, 08:30:11, 08:31:11 e 08:31:20 incluem `PushSubscription`. Os caminhos compatíveis são `push_supervisao` e `_enviar_push_disputa_colab`, que enviam notificações sincronamente sob o escopo do julgamento. A duração individual da rede está [nao verificado]. `app/ponto/management/commands/detectar_ausencias.py:784–821` · `app/chamados/services/disputa_emissao.py:1334–1336,1913–1945` · `app/chamados/push_utils.py:24–56,89–119`

### Limite da candidata de trava compartilhada

`FOR SHARE` na mesma linha de Empresa permitiria concorrência entre lavras individualizadas, preservando a exclusão com o `NO KEY UPDATE` do TXT. A implementação atual precisaria distinguir os modos e preservar a ordem Empresa → Colaborador, sem promoção concorrente de trava. `app/folha/export.py:599–665` · `app/folha/views.py:135–188`

**O cartório exige prova adicional.** O repasse pode alcançar outros colaboradores por relações legadas entre perguntas, disputas e chamados. O cartório toma inicialmente apenas o seu C. A concorrência antes mascarada pela trava exclusiva de Empresa pode expor impasse de C cruzado. `app/ponto/services/cartorio.py:1091` · `app/chamados/services/disputa_emissao.py:964–1040` · `app/chamados/models.py:3150–3204`

Aplicar compartilhamento apenas ao mensal serializado tem escopo menor. A eliminação integral da fila da batida continua [nao verificado].

A sonda registra `RowShareLock` relacional e qualquer espera pendente do PID. Assim, as assinaturas permitem atribuir caminhos compatíveis e fases aproximadas. A propriedade da linha individual de Empresa, a função executada em cada transação e a causa específica de cada espera estão [nao verificado]. `x_6_janela.py:9–24,27–35` (anexo).

## 17/12 20:15 · sessao 1d4a774429b8 · - · - · origem=Ronald (tmux)

**Mensal inline.** A sequência de leitura do universo, feriados, células, batidas, ausência, decisão HE e apuração, seguida de escrita mensal e diária, corresponde a `recalcular_fechamento_mes`, chamado por `_rodar` dentro de `_colaborador_do_evento_travado`. A apuração inteira ocorre sob Empresa e Colaborador. O chamador produtivo exato de cada transação permanece [nao verificado]. `app/ponto/services/fechamento.py:723–844,965–968,1390–1426,1473–1508,2178–2209,2243–2263`

**Duas tabelas sem escrita.** `_rodar` verifica competências repetidas depois de adquirir ambas as travas. Já `cartorio.julgar_colab` adquire ambas antes de reler e decidir a lavra. Os maiores intervalos sem escrita com leitura de chamados e células são compatíveis com cartório. O detalhamento das 90 transações de 18:08 está [nao verificado]. `app/ponto/services/fechamento.py:2185–2197` · `app/ponto/services/cartorio.py:1055–1097`

**Candidata de concorrência.** Preservar a mesma linha e a ordem Empresa → Colaborador, considerando `FOR SHARE` explicitamente para os atos unitários mensal e cartório. O TXT, os atos coletivos e o hash de frota conservam `FOR NO KEY UPDATE`, já empregado pela porta. A compatibilidade entre duas travas compartilhadas e sua exclusão com o TXT deve ser demonstrada com duas conexões reais. Proibir promoção da trava após adquirir Colaborador. Essa implementação permanece proposta [nao verificado]. `app/folha/export.py:599–618` · `app/folha/views.py:135,176–188` · `app/ponto/services/cartorio.py:1067` · `app/ponto/services/fechamento.py:2256–2257` · `app/ponto/portas/regen_exportada.py:145–182`

Deduplicar antes da aquisição e reutilizar a empresa relida têm menor alcance, porém preservam a fila entre colaboradores distintos. `app/ponto/services/fechamento.py:551–566,2185–2197`

**Impacto.** Anexo x5 fornece 878,8 s de posse estimada e 247,2 s de espera estimada, em 11 de 20 janelas com espera. A assinatura mensal representa 54,4% da posse estimada às 18:56 e 44,1% às 08:22. Colaboradores, dias e POSTs acima de cinco segundos atribuíveis especificamente à trava estão [nao verificado]. A ENTRADA-DE-OBRA exige impacto por colaboradores e dias. `CLAUDE.md:233–238`

**RED.** Utilizar `TransactionTestCase` e duas sessões, conforme precedente em `test_f4e_ordem_batida.py:7,16`. Morder exclusividade residual entre donos diferentes, perda de exclusão com TXT, corrida no mesmo dono e aquisição invertida. O selo existente de ordem declara sua limitação a uma conexão. `app/ponto/tests/test_revisar_par_relampago.py:328–329`

## 17/12 20:11 · sessao 60eeb2b4b580 · WIZARD-FASE-ALCANCA-A-NAO-EXPORTADA · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e opus verificar | onde: app/colaboradores/views_fase.py:108

Construção c10 entregue na cópia, sobre a base `feea1d662834167bb45ed9bcfd777741d3121122`.

## Decisões entregues

| Decisão | Cura | Selo |
|---|---|---|
| 1 | Removida a comparação `mesma_fase`, seu aviso e as promessas dos rádios. `app/escala/services/fase_na_tela.py:213`, `app/colaboradores/views_fase.py:111`, `app/templates/colaboradores/partials/_fase_12x36.html:36` | `app/colaboradores/tests/test_fase_12x36_tela.py:728`, `:807` |
| 2 | Datas propostas completas, legenda cinza factual e aviso de mês anterior. `app/colaboradores/views_fase.py:108`, `:113`, `app/templates/colaboradores/partials/_fase_12x36.html:26`, `app/templates/colaboradores/partials/_calendario_fase.html:24` | `app/colaboradores/tests/test_fase_12x36_tela.py:633`, `:877`, `:883` |
| 3 | D e âncora da opção selecionada, piso compartilhado e Salvar condicionado à recusa. `app/colaboradores/views_fase.py:93`, `:106`, `app/templates/colaboradores/partials/_fase_12x36.html:19`, `:54`, `app/templates/colaboradores/partials/_salvar_vinculo.html:3` | `app/colaboradores/tests/test_fase_12x36_tela.py:556`, `:578`, `:633`, `:892` |
| 4 | Grade e totais apresentados como projeção. `app/escala/services/fase_na_tela.py:204`, `:213`, `app/templates/colaboradores/partials/_fase_12x36.html:21`, `:28`, `:36`, `:40`, `:50` | `app/colaboradores/tests/test_fase_12x36_tela.py:416`, `:793` |

Os outros leitores da projeção são o selo O207 (`app/colaboradores/tests/test_o207_vinculo_inicio_declarado.py:178`) e o componente do wizard de escala (`app/templates/colaboradores/partials/_fase_ciclo.html:4`). O juiz do piso também é consumido pelo POST em `app/colaboradores/services/vinculo.py:86`.

Na opção declarada, o marcador de origem passou a informar **data declarada**, coerentemente com a âncora enviada. `app/colaboradores/views_fase.py:92`.

## Contraexemplos preservados nos selos

- **c8:** geradora vencida e `trabalha=None`. `app/colaboradores/tests/test_fase_12x36_tela.py:168`.
- **c9:** âncora de 1940 com paridade aritmética igual à proposta. `app/colaboradores/tests/test_fase_12x36_tela.py:223`.
- **c9:** fechamento em D−1 ampliando a cobertura e regenerando a célula anterior a D. `app/colaboradores/tests/test_fase_12x36_tela.py:263`.

Os três selos conferem o texto renderizado, enviam os parâmetros obtidos pelo GET e conferem a gravação por releitura. Execução [nao verificado].

## Mutantes para RED-CERTO

Os dez patches abaixo passaram em `git apply --check`, sobre a cura, a partir da raiz da cópia. A morte de cada mutante pela suíte permanece [nao verificado]. [nao verificado]

**M1 — Restaurar a comparação e o aviso de igualdade.** Cobrado pelos três contraexemplos e pela ausência da chave da comparação. `app/colaboradores/tests/test_fase_12x36_tela.py:168`, `:223`, `:263`, `:807`.

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -213,2 +213,7 @@
     novo_mes = _previsto_do_template(te, dias_mes, ancora) or set()
+    mesma_fase = None
+    if (te.tipo_ciclo == '12x36' and ec_atual is not None and ec_atual.ativa
+            and ec_atual.tipo_escala.tipo_ciclo == '12x36' and ec_atual.data_ancora_colaborador is not None):
+        mesma_fase = novo_mes == _previsto_do_template(ec_atual.tipo_escala, dias_mes, ec_atual.data_ancora_colaborador)
+
     if te.tipo_ciclo == '12x36':
@@ -235,2 +240,3 @@
         'janela_dias': JANELA,
+        'mesma_fase': mesma_fase,
         'mes_anterior_ao_inicio': desde is not None and dias_mes[-1] < desde,
--- a/app/colaboradores/views_fase.py
+++ b/app/colaboradores/views_fase.py
@@ -113,2 +113,4 @@
             aviso_mes = 'Este mês é anterior ao início proposto.'
+        elif cal['mesma_fase']:
+            aviso_mes = 'A fase marcada é a mesma da escala atual.'
         ctx.update(mostrar_alcance=True, recusa_piso=recusa,
```

**M2 — Reintroduzir a promessa de preservação anterior a D no resumo.** Cobrado pelo contraexemplo do fechamento em D−1. `app/colaboradores/tests/test_fase_12x36_tela.py:263`.

```diff
--- a/app/colaboradores/views_fase.py
+++ b/app/colaboradores/views_fase.py
@@ -110,2 +110,4 @@
             resumo_inicio = f'{resumo_inicio} {recusa}'
+        else:
+            resumo_inicio += f' Os dias antes de {data_inicio:%d/%m/%Y} seguem na escala que já os cobre.'
         aviso_mes = None
```

**M3 — Reintroduzir a promessa no rádio.** Cobrado pelo grep do HTML das três opções. `app/colaboradores/tests/test_fase_12x36_tela.py:728`.

```diff
--- a/app/templates/colaboradores/partials/_fase_12x36.html
+++ b/app/templates/colaboradores/partials/_fase_12x36.html
@@ -35,3 +35,3 @@
       A partir da mudança — <b data-desde-mudanca>{{ desde_mudanca|date:'d/m' }}</b> <span style="color:#64748b;">(padrão)</span></label>
-    <div style="margin:1px 0 4px 20px;color:#334155;">Projeção: <b>{{ prev_mudanca.furos_antes }} → {{ prev_mudanca.furos_depois }} furos</b></div>
+    <div style="margin:1px 0 4px 20px;color:#334155;">Dias antes de {{ desde_mudanca|date:"d/m" }} ficam como estão (escala anterior). Projeção: <b>{{ prev_mudanca.furos_antes }} → {{ prev_mudanca.furos_depois }} furos</b></div>
     <label style="display:block;cursor:pointer;"><input type="radio" name="modo_inicio" value="vinculo" {% if modo_inicio == 'vinculo' %}checked{% endif %}
```

**M4 — Exibir a âncora como D.** Cobrado pela opção vínculo, cujas datas são distintas. `app/colaboradores/tests/test_fase_12x36_tela.py:633`.

```diff
--- a/app/colaboradores/views_fase.py
+++ b/app/colaboradores/views_fase.py
@@ -107,3 +107,3 @@
         recusa = recusa_do_piso_do_vinculo(data_inicio, piso)
-        resumo_inicio = f'Início proposto: {data_inicio:%d/%m/%Y}.'
+        resumo_inicio = f"Início proposto: {cal['ancora']:%d/%m/%Y}."
         if recusa:
```

**M5 — Exibir D como âncora.** Cobrado pelo mesmo selo das duas datas enviadas. `app/colaboradores/tests/test_fase_12x36_tela.py:633`.

```diff
--- a/app/templates/colaboradores/partials/_fase_12x36.html
+++ b/app/templates/colaboradores/partials/_fase_12x36.html
@@ -25,3 +25,3 @@
   {% include 'colaboradores/partials/_calendario_fase.html' with cal=cal url=url_fase alvo=alvo_fase incluir=incluir_fase swap='outerHTML' com_batidas=True %}
-  <div style="font-size:11px;color:#0f172a;margin-top:4px;">Início do turno proposto: {{ cal.ancora|date:'d/m/Y' }}. {{ marcado_por }} ({{ cal.casa_pct }}% dos dias trabalhados coincidem com a projeção)</div>
+  <div style="font-size:11px;color:#0f172a;margin-top:4px;">Início do turno proposto: {{ data_inicio|date:'d/m/Y' }}. {{ marcado_por }} ({{ cal.casa_pct }}% dos dias trabalhados coincidem com a projeção)</div>
   <div data-furos style="font-size:12px;margin-top:2px;font-weight:700;color:{% if cal.furos_depois < cal.furos_antes %}#15803d{% elif cal.furos_depois > cal.furos_antes %}#b91c1c{% else %}#334155{% endif %};">
```

**M6 — Restaurar a legenda antiga.** Cobrado pelo selo da legenda cinza. `app/colaboradores/tests/test_fase_12x36_tela.py:883`.

```diff
--- a/app/templates/colaboradores/partials/_calendario_fase.html
+++ b/app/templates/colaboradores/partials/_calendario_fase.html
@@ -23,3 +23,3 @@
     <span style="display:inline-block;width:5px;height:5px;background:#dc2626;border-radius:50%;vertical-align:middle;"></span> furo{% endif %}
-    {% if mostrar_alcance %} · <span style="display:inline-block;width:9px;height:9px;background:#e2e8f0;border:1px solid #e2e8f0;border-radius:2px;vertical-align:middle;"></span> Plantão projetado antes do início proposto{% endif %}
+    {% if mostrar_alcance %} · <span style="display:inline-block;width:9px;height:9px;background:#e2e8f0;border:1px solid #e2e8f0;border-radius:2px;vertical-align:middle;"></span> antes do início, não muda{% endif %}
   </div>
```

**M7 — Restaurar o aviso antigo de mês anterior.** Cobrado pelo selo de anterioridade. `app/colaboradores/tests/test_fase_12x36_tela.py:877`.

```diff
--- a/app/colaboradores/views_fase.py
+++ b/app/colaboradores/views_fase.py
@@ -112,3 +112,3 @@
         if cal['mes_anterior_ao_inicio']:
-            aviso_mes = 'Este mês é anterior ao início proposto.'
+            aviso_mes = 'Este mês é anterior ao início da apuração.'
         ctx.update(mostrar_alcance=True, recusa_piso=recusa,
```

**M8 — Retirar os rótulos de projeção.** Cobrado pela apresentação da grade e dos três totais. `app/colaboradores/tests/test_fase_12x36_tela.py:416`.

```diff
--- a/app/templates/colaboradores/partials/_fase_12x36.html
+++ b/app/templates/colaboradores/partials/_fase_12x36.html
@@ -20,3 +20,3 @@
   <div style="display:flex;align-items:center;gap:6px;margin-bottom:4px;font-size:10px;color:#64748b;">
-    <span>Projeção de plantões — {{ nome_mes }}/{{ cal.ano }} (clique num dia para trocar a fase)</span>
+    <span>Dias de plantão — {{ nome_mes }}/{{ cal.ano }} (clique num dia para trocar a fase)</span>
     <button type="button" hx-get="{{ url_fase }}?mes={{ mes_ant }}&ano={{ ano_ant }}&ancora={{ ancora_marcada|date:'Y-m-d' }}&modo_inicio={{ modo_inicio }}&data_declarada={{ declarada|date:'Y-m-d' }}" hx-include="#esc-pk-{{ colab.pk }}, #vinc-inicio-{{ colab.pk }}" hx-target="#fase-{{ colab.pk }}" hx-swap="outerHTML" style="border:1px solid #e2e8f0;background:#fff;border-radius:6px;font-size:11px;padding:0 6px;cursor:pointer;">‹</button>
@@ -27,3 +27,3 @@
   <div data-furos style="font-size:12px;margin-top:2px;font-weight:700;color:{% if cal.furos_depois < cal.furos_antes %}#15803d{% elif cal.furos_depois > cal.furos_antes %}#b91c1c{% else %}#334155{% endif %};">
-    Projeção de furos: {{ cal.furos_antes }} furo{{ cal.furos_antes|pluralize }} antes → {{ cal.furos_depois }} depois <span style="font-weight:400;color:#64748b;">(últimos {{ cal.janela_dias }} dias)</span>
+    {{ cal.furos_antes }} furo{{ cal.furos_antes|pluralize }} antes → {{ cal.furos_depois }} depois <span style="font-weight:400;color:#64748b;">(últimos {{ cal.janela_dias }} dias)</span>
   </div>
@@ -39,3 +39,3 @@
       Desde o início do vínculo — <b data-desde-vinculo>{{ desde_vinculo|date:'d/m/Y' }}</b></label>
-    <div style="margin:1px 0 0 20px;color:#b91c1c;">Projeção: <b>{{ prev_vinculo.furos_antes }} → {{ prev_vinculo.furos_depois }} furos</b></div>
+    <div style="margin:1px 0 0 20px;color:#b91c1c;"><b>{{ prev_vinculo.furos_antes }} → {{ prev_vinculo.furos_depois }} furos</b></div>
     {% comment %}L-112 (lei Ronald 05/10 10:4x): as duas opcoes acima DERIVAM da batida na janela de 28 dias e nao alcancam o trecho que a batida nao descreve. A terceira nao tem regra de data propria -- ela so preenche `data_inicio` e `data_ancora` da porta do vinculo, que segue sendo quem recusa o piso e a competencia trancada.{% endcomment %}
```

**M9 — Retirar a identificação da origem declarada.** Cobrado pelo selo da data enviada por cada opção. `app/colaboradores/tests/test_fase_12x36_tela.py:633`.

```diff
--- a/app/colaboradores/views_fase.py
+++ b/app/colaboradores/views_fase.py
@@ -91,3 +91,2 @@
         ancora = declarada
-        motivo = 'data declarada'
     desdes = {'mudanca': desde_mudanca, 'vinculo': desde_vinculo, 'declarada': declarada}
```

**M10 — Aplicar o piso à âncora.** Cobrado pelo selo da recusa na véspera do piso. `app/colaboradores/tests/test_fase_12x36_tela.py:556`.

```diff
--- a/app/colaboradores/views_fase.py
+++ b/app/colaboradores/views_fase.py
@@ -106,3 +106,3 @@
         piso = piso_do_inicio_do_vinculo(colab, hoje=hoje)
-        recusa = recusa_do_piso_do_vinculo(data_inicio, piso)
+        recusa = recusa_do_piso_do_vinculo(ancoras[modo], piso)
         resumo_inicio = f'Início proposto: {data_inicio:%d/%m/%Y}.'
```

## Estado da entrega

- Cinco arquivos alterados na cópia. `git diff --check` passou. [nao verificado]
- Sintaxe Python dos três arquivos modificados conferida por AST.
- Suíte, execução dos contraexemplos, RED e morte dos mutantes [nao verificado]. [nao verificado]
- Incidência em produção [nao verificado].

A certificação permanece com o Code e o opus verificador.

## 17/12 20:07 · sessao 10b6e6108c60 · O317 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | proximo: corrigir a validade da cobertura financeira e provar a recuperação de lavra incompleta | onde: app/ponto/services/fechamento.py:723

## BLOQUEIO

**1. A chave continua válida quando os insumos do mensal mudaram depois da REGEN.**

Há dois produtores reais desse problema.

- **Mudança de corte.** A tela de empresa permite mudar o corte de 21 para 20. A porta grava a empresa sem pedir o mensal. Um evento de 10/07 continua pertencendo à competência 07, mas a janela muda de 21/06–20/07 para 20/06–19/07. O consumidor dá baixa pela igualdade da chave, deixando de apurar a janela alterada. `app/colaboradores/views.py:539` · `app/colaboradores/services/estrutura.py:18` · `app/ponto/janelas.py:67` · `app/ponto/services/fechamento.py:723`
- **Feriado retroativo.** A tela permite cadastrar ou alterar um feriado passado. O sinal de regeneração recorta somente datas futuras. O outro sinal reavalia cobranças vivas de ausência. Um dia trabalhado sem essa cobrança pode ter sua rubrica de HE alterada pelo calendário sem receber pedido financeiro próprio. A base ainda recalcularia pelo pedido durável pendente. A b3 dá baixa nele. `app/core/views_config.py:70` · `app/ponto/services/cadastro_futuro.py:78` · `app/chamados/services/feriado_reavaliar.py:15` · `app/ponto/services/fechamento.py:868` · `app/ponto/services/fechamento.py:1202`

A regressão está demonstrada pelo caminho do código. Ocorrência e valor em produção [nao verificado].

**2. A chave aceita lavra parcial quando falha a versão oráculo.**

A partir de 10/2026, o escritor tenta lavrar também `DiaPago` oráculo. Uma falha técnica nessa etapa é registrada, mas, com `propagar_falha=False`, o mensal ainda conta como processado. A REGEN usa esse modo e publica a chave se os três campos da grade estiverem preenchidos. `app/ponto/services/fechamento.py:1482` · `app/ponto/services/fechamento.py:1518` · `app/ponto/services/fechamento.py:1534` · `app/ponto/portas/regen_exportada.py:280` · `app/ponto/portas/regen_exportada.py:293`

Na base, o pedido durável ainda passaria pelo escritor com `propagar_falha=True`, oferecendo recuperação ou mantendo o pedido pendente diante de falha técnica. Na b3, recebe baixa antecipada. É regressão na recuperação da lavratura adicional. `app/chamados/reconciliador.py:1650` · `app/ponto/services/fechamento.py:1527` · `app/ponto/services/fechamento.py:726`

Ocorrência efetiva em produção [nao verificado].

## 1. Os três bloqueios da b2

| Bloqueio anterior | Veredito |
|---|---|
| B1 — grade ausente aceita como lavra | **Resolvido para a falha descrita.** Os três campos precisam estar preenchidos. R7 verifica a recuperação no commit. `app/ponto/portas/regen_exportada.py:293` · `app/chamados/tests/test_o317_b1_lavra_unica.py:293` |
| B2 — desaparecimento do evento | **Resolvido quanto à emissão e aos efeitos não financeiros.** A mudança de competência também foi contemplada. Persiste o bloqueio 1 deste laudo para mudanças que conservam a chave. `app/ponto/portas/celula.py:1533` · `app/chamados/reconciliador.py:1608` · `app/chamados/tests/test_o317_b1_lavra_unica.py:334` |
| B3 — motivo dos REDs | **Resolvido.** As pré-condições e as asserções do defeito receberam mensagens distintas. Os resultados fornecidos permitem identificar as falhas relevantes. `app/chamados/tests/test_o317_b1_lavra_unica.py:83` · `app/chamados/tests/test_o317_b1_lavra_unica.py:133` |

## 2. Limites do aceite da lavra

Além da falha do oráculo, três campos preenchidos admitem uma grade parcialmente composta por dias `sem_celula`. O escritor aceita expressamente essa cobertura parcial. É comportamento anterior à obra. `app/ponto/services/fechamento.py:1283` · `app/ponto/services/fechamento.py:1299`

No sentido inverso, uma lavra concluída pelo motor pode gravar legitimamente `None` quando toda a grade dentro do vínculo está sem células. A chave fica ausente, permitindo repetir o mensal. Alcance desse caso pelo plantio real do passivo [nao verificado]. `app/ponto/services/fechamento.py:1300` · `app/ponto/services/fechamento.py:1349`

Hash igual continua permitindo publicar a chave. `app/ponto/portas/regen_exportada.py:293` · `app/chamados/tests/test_o317_b1_lavra_unica.py:169`

## 3–4. JSON, consumo, reentrega e ordem

- **Leitores.** O escritor mensal lê `chave_lavrada`. O consumidor lê o retorno `(lavrados, vetos)` e grava `recalculado_em`. A reconciliação, a fábrica de perguntas e a decisão de HE seguem depois. `app/ponto/services/fechamento.py:717` · `app/chamados/reconciliador.py:1650` · `app/chamados/reconciliador.py:1608`
- **Coalescência.** Cada emissão insere uma linha própria. O agrupamento por colaborador conserva cada evento na lista e executa individualmente seu pedido financeiro. Um pedido com chave não substitui outro sem chave. `app/ponto/portas/celula.py:1513` · `app/escala/models.py:1990` · `app/chamados/reconciliador.py:1584`
- **Reentrega.** A etapa financeira trava a linha do evento e grava a baixa no mesmo atomic. Se a reconciliação posterior falhar, a tentativa seguinte preserva essa baixa e retoma os demais efeitos. O bloqueio 1 permite que essa baixa já nasça indevida. `app/chamados/reconciliador.py:1643` · `app/chamados/reconciliador.py:1615`
- **Fora de ordem.** Um pedido independente sem chave permanece executável. O risco está no pedido coberto cujo insumo envelheceu, conforme o bloqueio 1. `app/chamados/reconciliador.py:1591` · `app/ponto/services/fechamento.py:720`
- **Evento anterior ao deploy.** A ausência de `chave_lavrada` conserva a passagem pelo escritor habitual. `app/ponto/services/fechamento.py:720`

## 5. Contratos do retorno antecipado

O único chamador de produção localizado com `pedido_regen` usa `retornar_barrados=True` e `propagar_falha=True`. O retorno `(1, {})` satisfaz a condição de baixa desse chamador, com as ressalvas dos dois bloqueios. `app/chamados/reconciliador.py:1650`

Uma combinação com `coletar_furos`, `pautas_dp`, `somente_leitura` ou `lavrar_dias_pagos` seria problemática. O retorno antecipado precede a coleta, as Pautas e a seleção do modo de escrita. Chamador de produção que combine essas opções com `pedido_regen` [nao verificado]. `app/ponto/services/fechamento.py:726` · `app/ponto/services/fechamento.py:1127` · `app/ponto/services/fechamento.py:1536` · `app/ponto/services/fechamento.py:1584`

Os comandos existentes de coleta de furos e lavratura avulsa passam sem `pedido_regen`. `app/ponto/management/commands/apurar_furo_da_exportada.py:111` · `app/ponto/management/commands/lavrar_dias_pagos.py:108`

## 6. Chamadores externos ao lote

| Entrada | Conferência contra o diff da base |
|---|---|
| Batida de chão | Conserva o agendamento próprio. `app/api/views_core.py:649` · `app/ponto/registro_batida.py:228` |
| HE | Conserva o recálculo da decisão e o da revogação. `app/ponto/portas/he.py:250` · `app/ponto/portas/he.py:549` |
| Abono e ausência | Conservam o julgamento da célula. O pedido financeiro depende do caminho efetivamente alcançado por esse julgamento. `app/ponto/signals.py:179` · `app/ponto/portas/celula.py:1556` |
| Escala e feriado | Entram com os parâmetros padrão da porta. A cobertura tardia do feriado tem a ressalva do bloqueio 1. `app/escala/signals.py:73` · `app/ponto/services/cadastro_futuro.py:95` |
| Retratação | Passa por `anotar`, com `criada=False`, sem importar o conjunto do plantio. `app/ponto/registro_batida.py:274` · `app/ponto/registro_batida.py:398` |
| POST de recálculo | Chama diretamente o escritor, sem `pedido_regen`. `app/ponto/views.py:1276` |

## 7. Vida do atributo na instância

O `ExitStack` restaura ou remove o atributo, inclusive na saída por exceção. Cada par recebe um conjunto novo. A outra instância do mesmo PK só participa se for explicitamente marcada. `app/ponto/registro_batida.py:257` · `app/chamados/services/passivo_validado.py:534`

Os savepoints dos dias precedem a publicação da chave. Os callbacks revertidos acompanham o rollback. R6 cobra a reversão e a reaplicação, enquanto R9 usa a própria instância que saiu da REGEN. `app/chamados/services/passivo_validado.py:615` · `app/ponto/portas/regen_exportada.py:298` · `app/ponto/services/fechamento.py:2229` · `app/chamados/tests/test_o317_b1_lavra_unica.py:256` · `app/chamados/tests/test_o317_b1_lavra_unica.py:367`

Vazamento remanescente por essa via [nao verificado].

## 8. REDs e mutantes

Pelos resultados fornecidos em `x_9` e `x_10`, as seguintes falhas mordem o defeito indicado.

| RED | Evidência fornecida e asserção |
|---|---|
| R1 | a/b repetem a escrita. `app/chamados/tests/test_o317_b1_lavra_unica.py:133` |
| R2 | a/b substituem `retrato`. `app/chamados/tests/test_o317_b1_lavra_unica.py:141` |
| R3 | a abre Pauta adicional. `app/chamados/tests/test_o317_b1_lavra_unica.py:158` |
| R4 | c repete a lavra com hash igual. `app/chamados/tests/test_o317_b1_lavra_unica.py:168` |
| R5 | d perde a competência vizinha. `app/chamados/tests/test_o317_b1_lavra_unica.py:195` · `app/chamados/tests/test_o317_b1_lavra_unica.py:221` |
| R6 | e cala a batida seguinte ao rollback. `app/chamados/tests/test_o317_b1_lavra_unica.py:256` |
| R7 | f deixa os minutos ausentes. `app/chamados/tests/test_o317_b1_lavra_unica.py:293` |
| R8 | g perde a pergunta e a lavra da competência relida. `app/chamados/tests/test_o317_b1_lavra_unica.py:334` · `app/chamados/tests/test_o317_b1_lavra_unica.py:349` |
| R9 | h cala a próxima batida na própria instância. `app/chamados/tests/test_o317_b1_lavra_unica.py:367` |

Duas ressalvas importantes sobre `m00_sem_a_cura`.

- R7 cai por `KeyError: 'chave_lavrada'`. O vermelho semântico está no mutante f, que efetivamente impede a recuperação dos minutos. `app/chamados/tests/test_o317_b1_lavra_unica.py:293`
- R9 passa na base, resultado coerente com a ausência anterior do atributo. O mutante h prova o defeito introduzido pela eventual falta de limpeza. `app/ponto/registro_batida.py:262` · `app/chamados/tests/test_o317_b1_lavra_unica.py:367`

**Mutante que falta.** Dar por coberto um pedido após mudança do insumo que conserve empresa, colaborador, mês e ano. O R8 atual exige que a mudança de corte altere a competência. Falta o RED pela porta real que altere a janela e preserve a competência, além da recuperação da falha técnica do oráculo. `app/chamados/tests/test_o317_b1_lavra_unica.py:346` · `app/ponto/services/fechamento.py:723` · `app/ponto/services/fechamento.py:1527`

## 9. FILA

1. **Despachos anteriores fora do filtro.** Limpeza de julgamento futuro, cartório adiado e encerramento da disputa ainda podem disparar outra lavra. `app/ponto/portas/celula.py:357` · `app/ponto/portas/celula.py:1566` · `app/ponto/services/cartorio.py:2428`
2. **Travas e relógio preexistentes.** Ordem Colaborador → Empresa no passivo e leituras independentes do relógio pelo cartório e mensal. `app/chamados/services/passivo_validado.py:432` · `app/ponto/portas/celula.py:274` · `app/ponto/services/fechamento.py:833`
3. **Agrupamento preexistente.** A reconferência do par conserva o agrupamento por colaborador e competência, e a competência livre conserva os callbacks individuais. `app/chamados/services/passivo_validado.py:405` · `app/chamados/services/passivo_validado.py:444`
4. **Contrato amplo do retorno antecipado.** Combinações incompatíveis de parâmetros e escopo poderiam receber retorno indevido. Produtor dessas combinações nas portas atuais [nao verificado]. `app/ponto/services/fechamento.py:717`
5. **Grade parcial e ausência legítima de grade.** Conservam a semântica anterior do escritor, com os limites descritos no item 2. `app/ponto/services/fechamento.py:1299` · `app/ponto/services/fechamento.py:1349`

O escritor financeiro e o juiz da competência continuam centralizados. A nova insuficiência está na confirmação do efeito financeiro pela identidade da chave e no aceite incompleto da lavra. `app/ponto/portas/regen_exportada.py:280` · `app/ponto/services/fechamento.py:723` · `app/ponto/services/fechamento.py:1935`

**LEI-AKITA padrao=Single Writer Principle | selo insuficiente | onde: app/ponto/services/fechamento.py:723**

Verificação restrita à leitura da cópia e aos anexos fornecidos. Identidade Git, execução independente dos testes e efeitos em produção [nao verificado]. [nao verificado]

## 17/12 20:03 · sessao e8444878ce81 · BO-[nome]-DESTRAVA · construtor · origem=Code

RESUMO: achado | proximo: conferir o diff | onde: app/folha/retrato_folha.py:1184

A cura foi construída nos pontos de lavra, união e apresentação diária. `app/folha/retrato_folha.py:982` `app/folha/retrato_folha.py:1052` `app/folha/retrato_folha.py:1258`

**Resultado das verificações**

| Verificação | Resultado |
|---|---|
| RED na base | Bloqueado pela ausência de `django.core`. RED causal [nao verificado]. `app/manage.py:11` |
| Testes integrados após a cura | Mesmo bloqueio. [nao verificado]. `app/manage.py:11` |
| Regressão sem banco | 47 testes executados, 43 passaram e 4 foram ignorados pela suíte existente. `app/folha/tests/test_os6_fio_unico_sem_banco.py` `app/folha/tests/test_os6_botao_do_dia.py` `app/folha/tests/test_os6_botao_do_dia_c6.py` |
| Sintaxe | Cinco arquivos compilados em memória. |
| Mutantes | Sintaxe conferida. Execução dos testes integrados contra os mutantes [nao verificado]. | [nao verificado]

Além dos dois arquivos previstos, ajustei três bancadas existentes para alimentar o carregador cadastral introduzido pela lavra. `app/folha/tests/test_os6_botao_do_dia.py:80` `app/folha/tests/test_os6_fio_unico_sem_banco.py:490` `app/folha/tests/test_retrato_porta_pelo_motivo.py:141`

## Patch

```diff
diff --git a/app/folha/retrato_folha.py b/app/folha/retrato_folha.py
--- a/app/folha/retrato_folha.py
+++ b/app/folha/retrato_folha.py
@@ -978,7 +978,8 @@
 
 def _unir_linhas_do_colab(linhas):
     unida = dict(linhas[0], linhas_gravadas=linhas)
-    for campo in ('datas', 'dias_sem_leitura', 'dias_sem_porta', 'motivos_por_dia', 'tarefas_retencao'):
+    for campo in ('datas', 'dias_sem_leitura', 'dias_sem_porta', 'motivos_por_dia', 'tarefas_retencao',
+                  'avisos_cadastrais'):
         if any(campo in linha for linha in linhas):
             unida[campo] = [valor for linha in linhas for valor in linha.get(campo) or ()]
     return unida
@@ -1047,6 +1048,11 @@
             dias[data] = estado_da_data(data, 'sem_acao_exigivel')
         if somente_estados:
             return [], dias
+
+        avisos = {aviso['data']: aviso['texto'] for aviso in linha.get('avisos_cadastrais') or ()}
+        for data, texto in avisos.items():
+            dia = dias.setdefault(data, estado_da_data(data, 'sem_acao_exigivel'))
+            dia['rotulo'] = f"{dia['rotulo']} · {texto}" if dia['rotulo'] else texto
 
         agregadas = portas_da_retencao(linha, somente_agregadas=True) if legado and tem_fio else _destinos_publicados(
             [r for r in publicacoes if not r.get('data')])
@@ -1175,6 +1181,41 @@
     return _out
 
 
+def _avisos_cadastrais(por_colab):
+    """Lê a causa cadastral dos dias indefinidos publicados, na lavra.""" [nao verificado]
+    from datetime import date
+
+    pares = [(cid, date.fromisoformat(par['data']))
+             for cid, linha in por_colab.items() for par in linha.get('motivos_por_dia') or ()
+             if par['motivo'] == 'espelho_indefinida']
+    if not pares:
+        return {}
+
+    from escala.alimentacao import vinculos_dos_dias
+
+    vinculos = vinculos_dos_dias(pares)
+    defeitos = {}
+    avisos = {}
+    for cid, data in pares:
+        vinculo = vinculos[(cid, data)]
+        if vinculo is None:
+            continue
+        chave = (vinculo.pk, data.year, data.month)
+        if chave not in defeitos:
+            defeitos[chave] = vinculo.defeito_folga_nao_definida(data)
+        if not defeitos[chave]:
+            continue
+        from ponto.management.commands.e6_oraculo import dono_da_divergencia
+        dono = dono_da_divergencia((), False, folga_nao_definida=True)
+        if dono == 'CADASTRO':
+            avisos.setdefault(cid, []).append({
+                'data': data.isoformat(), 'dono': dono,
+                'texto': 'Cadastro de folga pendente. Defina a folga do 6x1 no Plano de Folgas, '
+                         'para o vínculo desta data e seu mês civil.',
+            })
+    return avisos
+
+
 def montar_linhas(empresa, mes, ano, *, agora, hoje=None):
     """A UNICA DERIVACAO: o universo da competencia, uma linha por pessoa. -> list[dict]
 
@@ -1214,6 +1255,7 @@
     # o `agora` e o do LAVRADOR (borda): o fio do dia e a porta que a `tarefa_do_dia` publica naquele instante
     _r = fora_da_folha(empresa, mes, ano, com_itens=True, agora=agora, com_motivos_por_dia=True)
     _por_colab = {c['colab']: c for c in _r.get('colabs') or []}
+    _avisos = _avisos_cadastrais(_por_colab)
     _itens = _r.get('itens') or []
     publicacoes_dos_turnos = _r.get('publicacoes_dos_turnos', {})
     _causa = _causas_gravadas([i.get('colaborador_id') for i in _itens], mes, ano)
@@ -1260,6 +1302,8 @@
         }
         if _c.get('motivos_por_dia'):
             _linha['motivos_por_dia'] = _c['motivos_por_dia']
+        if _cid in _avisos:
+            _linha['avisos_cadastrais'] = _avisos[_cid]
         if _mo == 'ferias_com_batida' and 'dias_do_turno_ferias_com_batida' in _i:
             _linha['dias_do_turno_ferias_com_batida'] = [str(dia) for dia in _i['dias_do_turno_ferias_com_batida']]
         _linhas.append(_linha)
diff --git a/app/folha/tests/test_bo_deise_destrava.py b/app/folha/tests/test_bo_deise_destrava.py
new file mode 100644
--- /dev/null
+++ b/app/folha/tests/test_bo_deise_destrava.py
@@ -0,0 +1,191 @@
+from collections import Counter
+from datetime import date, time
+from io import StringIO
+from types import SimpleNamespace
+from unittest.mock import patch
+
+from django.contrib.auth.models import Permission, User
+from django.core.management import call_command
+from django.test import TestCase
+from django.urls import reverse
+from django.utils import timezone
+from freezegun import freeze_time
+
+from chamados.services.limbo_folgas import pai_limbo_vivo
+from colaboradores.models import Colaborador, Empresa, Posto, Praca, Setor
+from colaboradores.views import _pode_abrir_porta_do_retrato
+from escala.alimentacao import vinculos_dos_dias
+from escala.models import CelulaDia, EscalaColaborador, FolgaDia, TipoEscala
+from folha.models import RetratoFolha
+from folha.retrato_folha import linha_do_colab, portas_e_dias_da_linha
+from ponto.management.commands.e6_oraculo import dono_da_divergencia
+from ponto.models import FechamentoMensal
+
+
+AVISO = ('Cadastro de folga pendente. Defina a folga do 6x1 no Plano de Folgas, '
+         'para o vínculo desta data e seu mês civil.')
+DATAS_AVISO = ['2026-10-22', '2026-10-23', '2026-10-24']
+
+
+@freeze_time('2026-11-25 15:00:00')
+class BoDeiseDestravaTest(TestCase):
+    @classmethod
+    def setUpTestData(cls):
+        cls.empresa = Empresa.objects.create(razao_social='BO FOLGA', cnpj='00000000000272',
+                                             ativa=True, dia_inicio_competencia=21)
+        praca = Praca.objects.create(nome='BO PRACA', cidade='Londrina', estado='PR', ativa=True)
+        posto = Posto.objects.create(nome='BO POSTO', empresa=cls.empresa, praca=praca, ativo=True)
+        cls.colab, cls.sem_vinculo = [Colaborador.objects.create(
+            nome=f'col{n}', cpf=f'9000000000{n}', codigo_dominio=str(n), empresa=cls.empresa,
+            posto=posto, situacao='ativo', data_admissao=date(2026, 10, 21)) for n in (1, 2)]
+        for colab in (cls.colab, cls.sem_vinculo):
+            FechamentoMensal.objects.create(colaborador=colab, mes=11, ano=2026, status='aprovado',
+                                           turnos_abertos=0, inconsistencias=0, horas_trabalhadas=8)
+        sem_folga, fixa = [TipoEscala.objects.create(
+            codigo=codigo, descricao=codigo, tipo_ciclo=TipoEscala.CICLO_6x1,
+            hora_inicio=time(8), hora_fim=time(17), folga_dia_semana=folga)
+            for codigo, folga in (('BO-SEM', ''), ('BO-FIXA', '6'))]
+        # Acervo histórico: sem disparar a geração de células da porta de cadastro.
+        cls.antigo, cls.atual = EscalaColaborador.objects.bulk_create([
+            EscalaColaborador(colaborador=cls.colab, posto=posto, tipo_escala=sem_folga,
+                               data_inicio=date(2026, 10, 21), data_fim=date(2026, 11, 5), ativa=False),
+            EscalaColaborador(colaborador=cls.colab, posto=posto, tipo_escala=fixa,
+                               data_inicio=date(2026, 11, 6), ativa=True),
+        ])
+        FolgaDia.objects.create(escala_colaborador=cls.antigo, data=date(2026, 11, 2))
+        casos = [(iso, 'indefinida', cls.antigo, cls.colab) for iso in DATAS_AVISO] + [
+            ('2026-10-25', 'concorde', cls.antigo, cls.colab),
+            ('2026-10-26', 'furo', cls.antigo, cls.colab),
+            ('2026-11-03', 'indefinida', cls.antigo, cls.colab),
+            ('2026-11-07', 'indefinida', cls.atual, cls.colab),
+            ('2026-11-08', 'indefinida', None, cls.sem_vinculo),
+        ]
+        protestos = {'indefinida': ['PREVISTO_COM_DIA_INDEFINIDO'], 'furo': ['FURO_SEM_COBRANCA']}
+        for iso, veredito, vinculo, colab in casos:
+            CelulaDia.objects.create(colaborador=colab, data=date.fromisoformat(iso), trabalha=True,
+                                     escala_geradora=vinculo, veredito=veredito,
+                                     protestos=protestos.get(veredito, []))
+        dp = Setor.objects.create(empresa=cls.empresa, nome='BO DP', competencia='dp')
+        dp.refresh_from_db()
+        cls.dp = User.objects.create_user('bo_dp', is_staff=True)
+        cls.dp.groups.add(dp.group)
+        cls.editor = User.objects.create_user('bo_editor', is_staff=True)
+        cls.editor.user_permissions.add(*Permission.objects.filter(
+            content_type__app_label='colaboradores', codename__in=[
+                'rbac_ver_cadastro', 'rbac_ver_folha', 'rbac_ver_escalas', 'rbac_editar_escalas']))
+
+    def _lavrar(self):
+        call_command('lavrar_retrato_folha', empresa=self.empresa.pk, mes=11, ano=2026,
+                     apply=True, stdout=StringIO())
+        return RetratoFolha.objects.get(empresa=self.empresa, mes=11, ano=2026)
+
+    def _gaveta(self, usuario, colab):
+        self.client.force_login(usuario)
+        resposta = self.client.get(reverse('colaboradores:painel_colaborador', args=[colab.pk]),
+                                   {'mes': 11, 'ano': 2026})
+        self.assertEqual(200, resposta.status_code)
+        self.assertContains(resposta, 'O que fazer')
+        return resposta
+
+    def _aviso_no_dia(self, resposta, iso, rotulo=''):
+        texto = f'{rotulo} · {AVISO}' if rotulo else AVISO
+        self.assertContains(resposta, f'{iso} · {texto}</p>', count=1)
+
+    def test_lavra_e_gaveta_so_avisam_a_causa_no_vinculo_e_mes_do_dia(self):
+        self.assertIsNone(pai_limbo_vivo(self.colab.pk))
+        self.assertEqual('CADASTRO', dono_da_divergencia((), False, sem_vinculo_no_dia=True))
+        # C19 sem porta: o aviso independe do fio. O retentor e os juízes cadastrais são reais.
+        real = EscalaColaborador.defeito_folga_nao_definida
+        with patch('chamados.services.tarefa_do_dia.carga_da_tarefa',
+                   return_value=SimpleNamespace(tarefa=lambda colab, dia: None)), \
+                patch('escala.alimentacao.vinculos_dos_dias', wraps=vinculos_dos_dias) as carga, \
+                patch.object(EscalaColaborador, 'defeito_folga_nao_definida', autospec=True,
+                             side_effect=real) as juiz, \
+                patch('ponto.management.commands.e6_oraculo.dono_da_divergencia',
+                      wraps=dono_da_divergencia) as dono:
+            retrato = self._lavrar()
+            linha = linha_do_colab(retrato, self.colab.pk)
+            pares = {p['data']: p['motivo'] for p in linha['motivos_por_dia']}
+            for iso in DATAS_AVISO + ['2026-11-03', '2026-11-07']:
+                self.assertEqual('espelho_indefinida', pares[iso])
+            self.assertEqual('espelho_furo', pares['2026-10-26'])
+            self.assertNotIn('2026-10-25', pares)
+            sem = linha_do_colab(retrato, self.sem_vinculo.pk)
+            self.assertEqual([{'data': '2026-11-08', 'motivo': 'espelho_indefinida'}], sem['motivos_por_dia'])
+            self.assertEqual([{'data': iso, 'dono': 'CADASTRO', 'texto': AVISO} for iso in DATAS_AVISO],
+                             sorted(linha.get('avisos_cadastrais', []), key=lambda aviso: aviso['data']))
+            self.assertFalse(sem.get('avisos_cadastrais'))
+            carga.assert_called_once()
+            self.assertEqual(len(DATAS_AVISO), dono.call_count)
+            self.assertEqual(Counter({(self.antigo.pk, 2026, 10): 1, (self.antigo.pk, 2026, 11): 1,
+                                      (self.atual.pk, 2026, 11): 1}),
+                             Counter((v.pk, d.year, d.month) for (v, d), _ in juiz.call_args_list))
+            juiz.reset_mock()
+            dono.reset_mock()
+            carga.reset_mock()
+            resposta = self._gaveta(self.dp, self.colab)
+            for iso in DATAS_AVISO:
+                self._aviso_no_dia(resposta, iso)
+            self.assertContains(resposta, AVISO, count=len(DATAS_AVISO))
+            self.assertNotContains(self._gaveta(self.dp, self.sem_vinculo), AVISO)
+            juiz.assert_not_called()
+            dono.assert_not_called()
+            carga.assert_not_called()
+            # Se o juiz do dono mudar de resposta, a lavra deve respeitar a resposta dele.
+            dono.return_value = 'ESTRUTURA'
+            nova = linha_do_colab(self._lavrar(), self.colab.pk)
+            self.assertFalse(nova.get('avisos_cadastrais'))
+            self.assertNotContains(self._gaveta(self.dp, self.colab), AVISO)
+
+    def test_foto_unida_dp_e_editor_preservam_fio_rotulo_e_sonda(self):
+        self.assertFalse(_pode_abrir_porta_do_retrato(self.dp, 'plano_folgas'))
+        self.assertTrue(_pode_abrir_porta_do_retrato(self.editor, 'plano_folgas'))
+
+        def tarefa(colab, dia):
+            # Respostas distintas da autoridade C19 na mesma janela. O leitor dos portões é real.
+            if colab.pk == self.colab.pk and dia.isoformat() == DATAS_AVISO[1]:
+                return {'fio': 'colab', 'rota': 'porta_app', 'acao': None, 'verbos': {}}
+            if colab.pk == self.colab.pk and dia.isoformat() == DATAS_AVISO[2]:
+                return {'fio': 'admin', 'rota': 'porta_acao', 'acao': 'plano_folgas', 'verbos': {}}
+            return None
+
+        with patch('chamados.services.tarefa_do_dia.carga_da_tarefa',
+                   return_value=SimpleNamespace(tarefa=tarefa)):
+            retrato = self._lavrar()
+            linha = linha_do_colab(retrato, self.colab.pk)
+            publicacoes = {p['data']: p for p in linha['tarefas_retencao']}
+            self.assertEqual('colab', publicacoes[DATAS_AVISO[1]]['fio'])
+            self.assertEqual('plano_folgas', publicacoes[DATAS_AVISO[2]]['acao']['acao'])
+            # Primeira linha legada, segunda lavrada: a união precisa ler o aviso da segunda.
+            with patch.object(EscalaColaborador, 'defeito_folga_nao_definida') as juiz, \
+                    patch('ponto.management.commands.e6_oraculo.dono_da_divergencia') as dono:
+                dp_original = self._gaveta(self.dp, self.colab)
+                self._aviso_no_dia(dp_original, DATAS_AVISO[1])
+                self.assertContains(dp_original, 'o colaborador responder a pergunta; depois o admin valida')
+                retrato.linhas.insert(0, {'colab': self.colab.pk, 'status': 'fora', 'motivo': 'ferias_com_batida',
+                                         'dias': 1, 'datas': ['2026-11-10'], 'tarefas_retencao': []})
+                retrato.save(update_fields=['linhas'])
+                dp = self._gaveta(self.dp, self.colab)
+                editor = self._gaveta(self.editor, self.colab)
+                for resposta in (dp, editor):
+                    for iso in DATAS_AVISO[:2]:
+                        self._aviso_no_dia(resposta, iso)
+                    self.assertContains(resposta, AVISO, count=len(DATAS_AVISO))
+                self._aviso_no_dia(dp, DATAS_AVISO[2], 'Sem acesso à tela da ação')
+                self._aviso_no_dia(editor, DATAS_AVISO[2])
+                self.assertNotContains(dp, '/escala/plano-folgas/?empresa=')
+                self.assertContains(editor, '/escala/plano-folgas/?empresa=')
+                argumentos = dict(colab=self.colab, agora=timezone.now(), usuario=self.dp,
+                                  pode_abrir=lambda tela: _pode_abrir_porta_do_retrato(self.dp, tela),
+                                  somente_estados=True)
+                estados = portas_e_dias_da_linha(linha_do_colab(retrato, self.colab.pk), **argumentos)
+                for parte in retrato.linhas:
+                    parte.pop('avisos_cadastrais', None)
+                retrato.save(update_fields=['linhas'])
+                legado = self._gaveta(self.dp, self.colab)
+                self.assertNotContains(legado, AVISO)
+                self.assertContains(legado, f'{DATAS_AVISO[2]} · Sem acesso à tela da ação</p>')
+                self.assertEqual(estados, portas_e_dias_da_linha(linha_do_colab(retrato, self.colab.pk),
+                                                                **argumentos))
+                juiz.assert_not_called()
+                dono.assert_not_called()
diff --git a/app/folha/tests/test_os6_botao_do_dia.py b/app/folha/tests/test_os6_botao_do_dia.py
--- a/app/folha/tests/test_os6_botao_do_dia.py
+++ b/app/folha/tests/test_os6_botao_do_dia.py
@@ -77,6 +77,8 @@
             'django.utils': modulo('django.utils', timezone=N(localdate=lambda a: a.date())),
             'ponto.janelas': modulo('ponto.janelas', janela_fechamento=lambda *a: (min(tarefas), max(tarefas))),
             'folha.fora_da_folha': folha,
+            'escala.alimentacao': modulo('escala.alimentacao',
+                                         vinculos_dos_dias=lambda pares: dict.fromkeys(pares)),
         }
         with leitura(portas={str(d): t for d, t in tarefas.items()}, chamados=chamados,
                      perguntas_por_chamado=perguntas_do_fio) as (rf, _, _, pode), \
diff --git a/app/folha/tests/test_os6_fio_unico_sem_banco.py b/app/folha/tests/test_os6_fio_unico_sem_banco.py
--- a/app/folha/tests/test_os6_fio_unico_sem_banco.py
+++ b/app/folha/tests/test_os6_fio_unico_sem_banco.py
@@ -477,6 +477,7 @@
                            dna={'tipo_ciclo': '6x1'})
                 cel_model = N(VEREDITOS_ACUSAM={veredito})
                 tipo = N(CICLO_6x1='6x1', CICLO_12x36='12x36', CICLO_24x48='24x48')
+                vinculo = N(pk=1, defeito_folga_nao_definida=lambda data: False)
                 def formularios(colab_id, ofertas, *, agora):
                     return {chave: (N(pk=consulta['chamado_id']), True) for chave, consulta, _ in ofertas}
 
@@ -486,6 +487,8 @@
                     'ponto.turnos': modulo('ponto.turnos', CargaDaJanela=object),
                     'ponto.janelas': modulo('ponto.janelas', janela_fechamento=lambda *a, dia=dia: (dia, dia)),
                     'escala.models': modulo('escala.models', CelulaDia=cel_model, TipoEscala=tipo),
+                    'escala.alimentacao': modulo('escala.alimentacao',
+                                                 vinculos_dos_dias=lambda pares: dict.fromkeys(pares, vinculo)),
                     'ponto.supra_juiz': modulo('ponto.supra_juiz', NAO_COBRAVEIS_DO_COLABORADOR=frozenset()),
                     'chamados.juizes': modulo('chamados.juizes', FIO_SEM_PORTA='nada'),
                     'chamados.services.fio': modulo('chamados.services.fio', alvos_disponiveis_no_fio=formularios),
@@ -504,7 +507,7 @@
                     carga._ler_vida = lambda: None
                     carga._cels = {COLAB.pk: {dia: celula}}
                     carga.celula = funcao('ponto/turnos.py', 'celula').__get__(carga)
-                    carga.vinculo = lambda *a: N(pk=1)
+                    carga.vinculo = lambda *a: vinculo
                     carga._resolver_lidos =

[truncado em 20000 de 31602 caracteres]

_3974 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
