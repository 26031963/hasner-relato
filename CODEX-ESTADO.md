# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 14:51** · publicado em **20/12/2026 14:51** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 14:51 · sessao 47958e3bf9d9 · DIA-FILA-ABANDONO-COMPETENCIA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir REDs, mutantes e suite, seguido do opus verificador | onde: app/ponto/management/commands/marcar_abandono_provisorio.py:44

Construção concluída e sintaxe conferida. A certificação comportamental permanece [nao verificado].

## 1. Decisões executadas

- **D1.** O comando trava a linha de `falta`, invalida o cache e consulta `em_aberto_permitido('falta')` antes da criação do bot e das travas de empresa e colaborador. A recusa vale também no dry-run. `app/ponto/management/commands/marcar_abandono_provisorio.py:37-49,57,98-101`
- **D2.** Quando a linha estiver ausente, a consulta da trava retorna uma lista vazia e o catálogo continua respondendo pela duração. `app/ponto/management/commands/marcar_abandono_provisorio.py:44-47`; `app/ponto/catalogo/ausencias.py:193-205,278`
- **D3.** A recusa pertence ao comando. A edição do tipo continua disponível pela porta existente. `app/ponto/management/commands/marcar_abandono_provisorio.py:44-49`; `app/ponto/views_tipos_ausencia.py:76-94`; `app/ponto/services/ausencia.py:1989-2002`
- **D4.** O censo estático encontrou a porta de edição do tipo sem aquisição anterior de trava de empresa ou colaborador. O signal correspondente apenas invalida o catálogo. Os leitores do catálogo fazem consulta comum. Nenhum caminho inverso foi encontrado no censo. Impasse em execução concorrente [nao verificado]. `app/ponto/views_tipos_ausencia.py:57-94`; `app/ponto/services/ausencia.py:1989-2002`; `app/ponto/models.py:1281-1284`; `app/ponto/catalogo/ausencias.py:247-251`

Mensagem da recusa, em `app/ponto/management/commands/marcar_abandono_provisorio.py:48-49`:

> O tipo falta esta cadastrado com fim indeterminado. O lote nao roda. Corrija no cadastro de tipos de ausencia.

## 2. Testes entregues [nao verificado]

Todos os cinco testes usam `freeze_time`, comentário com a resposta da regra e `addCleanup(invalidar_cache)` pelo ajudante comum. `app/ponto/tests/test_abandono_nucleo.py:340-449`

| Teste | Asserção exigida | Onde | [nao verificado]
|---|---|---|
| T1 | Recusa, zero ausências, zero chamadas à porta, à trava de empresa e à criação do bot | `app/ponto/tests/test_abandono_nucleo.py:355-372` |
| T2 | Recusa, rejeitada com fim nulo, linha e trilha íntegras, zero chamadas à porta | `app/ponto/tests/test_abandono_nucleo.py:375-402` |
| T3 | Recusa no dry-run | `app/ponto/tests/test_abandono_nucleo.py:405-410` |
| T4 | Cache aquecido com `por_lei`, alteração por `QuerySet.update` e recusa pelo cadastro atualizado | `app/ponto/tests/test_abandono_nucleo.py:413-421` |
| T5 | `FOR UPDATE` do tipo antecede a primeira trava de empresa e de colaborador | `app/ponto/tests/test_abandono_nucleo.py:424-449` |
| T6 | Cobertura existente de criação e reabertura com duração definida | `app/ponto/tests/test_abandono_nucleo.py:242-249,323-337` |

T5 captura também `FOR NO KEY UPDATE`, utilizado pelas travas existentes. O nome `ponto_tipoausencia` corresponde à declaração do modelo. `app/folha/export.py:610-611`; `app/chamados/models.py:3304`; `app/ponto/apps.py:5`; `app/ponto/migrations/0051_tipoausencia.py:13-31`

## 3. RED-CERTO e mutantes

Motivo previsto dos REDs na BASE, por leitura do código.

- T1 e T2. A guarda pode autorizar 20/10 e alcançar a porta de criação ou reabertura mesmo com falta indeterminada. `app/ponto/management/commands/marcar_abandono_provisorio.py:25,130-141`; `app/ponto/services/ausencia.py:576`; `app/ponto/turnos.py:2922-2933`
- T3 e T4. A BASE não possui a recusa cadastral exigida pelos testes. `app/ponto/management/commands/marcar_abandono_provisorio.py:38-57`
- T5. A BASE não adquire a trava de `TipoAusencia`. `app/ponto/management/commands/marcar_abandono_provisorio.py:97-101`

Execução dos REDs [nao verificado].

| Mutante | Texto antes | Texto depois | Asserção que deve matá-lo |
|---|---|---|---|
| Sem recusa | `if em_aberto_permitido('falta'):` seguido de `raise CommandError(...)` | Suprimir o bloco inteiro | T1, T2, T3 e T4, `assertRaisesRegex`. Linhas 367, 396, 409 e 420 do teste | [nao verificado]
| Sem invalidação | `invalidar_cache()` | Suprimir a chamada | T4, `assertRaisesRegex`. Linha 420 |
| Sem trava | `TipoAusencia.objects.select_for_update().filter(...)` | `TipoAusencia.objects.filter(...)` | T5, `assertTrue(indices, ...)`. Linha 443 |
| Recusa tardia | Bloco `if em_aberto_permitido(...)` antes do bot | Mover o bloco para depois de `travar_entrega(empresa_id)` | T1, `travar.assert_not_called()` e `buscar_bot.assert_not_called()`. Linhas 371-372 |
| Recusa somente no apply | `if em_aberto_permitido('falta'):` | `if opts['apply'] and em_aberto_permitido('falta'):` | T3, `assertRaisesRegex`. Linha 409 |

Originais dos mutantes em `app/ponto/management/commands/marcar_abandono_provisorio.py:44-49,98`. Asserções em `app/ponto/tests/test_abandono_nucleo.py:367-449`. Execução dos mutantes [nao verificado].

## 4. Conferência

- `python3 -m py_compile` com `PYTHONDONTWRITEBYTECODE=1` terminou com código **0**, usando prefixo temporário de bytecode posteriormente removido.
- `git diff --check` passou. O diff contém exclusivamente os dois arquivos autorizados. [nao verificado]
- Suite, confirmação dos REDs, eficácia dos mutantes, concorrência e comportamento em produção [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=app/ponto/management/commands/marcar_abandono_provisorio.py:44, testemunha=ponto.catalogo.ausencias.em_aberto_permitido (app/ponto/catalogo/ausencias.py:198), RED=T1-T5 (app/ponto/tests/test_abandono_nucleo.py:355-449), quem-mais-le=app/ponto/turnos.py:2922, app/folha/export.py:668, app/ponto/tests/test_lost_update_ausencia_c5.py:392 e test_lost_update_ausencia_c7.py:91, juizes novos=0, padrao=o mesmo da volta 1, conforme brief.

Classificação MAO UNICA. Certificação e APROVA-DIFF pendentes [nao verificado].

## 20/12 14:48 · sessao 79fcd495c4c5 · O38 · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: rodar a sonda de impacto na main antes da nova volta | onde: app/chamados/views_cobrar.py:230

A sonda mede exposição atual ao B1 e ao B2. Para B2, separa as recusas identificadas pelas guardas anteriores à escrita das previstas pelo leitor de aplicação. O resultado posterior à escrita e a repetição efetiva dos avisos permanecem [nao verificado]. `app/chamados/services/materializacao.py:948–1047,2116–2288`

A presença de cada função na main `4c2c73a30` está [nao verificado]. A cópia não disponibiliza o Git. Os imports abaixo estão referenciados na cópia, e a sonda acusa autoridades ausentes sem substituí-las por regras inventadas.

```python
import datetime as dt
import json
import logging
import re
import signal
import time

from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from unittest.mock import patch
from zoneinfo import ZoneInfo

# Python e Django externos a copia: [nao verificado].
from django.db import connection
from django.utils import timezone


ANO = 2026
MESES = (9, 10, 11, 12)
TZ = ZoneInfo("America/Sao_Paulo")
PRAZO = 420
MAX_IDS_ERRO = 3000
MAX_IDS = 50
NV = "[nao verificado]"

AGORA = timezone.now()
HOJE = timezone.localdate(AGORA, TZ)
INICIO = time.monotonic()


class PrazoAtingido(BaseException):
    pass


class LimiteErros(BaseException):
    pass


class AutoridadeAusente(Exception):
    pass


def alarme(*args):
    raise PrazoAtingido()


class Descarte:
    def write(self, texto):
        return len(texto)

    def flush(self):
        return None


erros_colab = Counter()
erros_etapa = Counter()
avisos_internos = Counter()
cobertura = Counter()
contexto = [0, "inicio"]
faltas_main = set()
bloqueios_sql = 0


def erro(cid, etapa):
    erros_colab[int(cid or 0)] += 1
    erros_etapa[etapa] += 1
    if len(erros_colab) >= MAX_IDS_ERRO:
        raise LimiteErros()


class LogSeguro(logging.Handler):
    def emit(self, record):
        cid, etapa = contexto
        if record.levelno >= logging.ERROR or record.exc_info:
            erro(cid, etapa)
        elif record.levelno >= logging.WARNING:
            avisos_internos[etapa] += 1


raiz_logger = logging.getLogger()
raiz_logger.handlers[:] = [LogSeguro()]
raiz_logger.setLevel(logging.WARNING)

for logger in logging.Logger.manager.loggerDict.values():
    if isinstance(logger, logging.Logger):
        logger.handlers.clear()
        logger.propagate = True
        logger.setLevel(logging.WARNING)


def so_select(execute, sql, params, many, ctx):
    global bloqueios_sql

    if time.monotonic() - INICIO >= PRAZO:
        raise PrazoAtingido()

    texto = str(sql).lstrip()
    if many or not re.match(r"SELECT\b", texto, re.IGNORECASE):
        bloqueios_sql += 1
        raise RuntimeError("SQL fora da sonda")

    if re.search(
        r"\bFOR\s+(UPDATE|SHARE|NO\s+KEY\s+UPDATE|KEY\s+SHARE)\b"
        r"|pg_advisory",
        texto,
        re.IGNORECASE,
    ):
        bloqueios_sql += 1
        raise RuntimeError("SQL de trava fora da sonda")

    return execute(sql, params, many, ctx)


def exigir(modulo, *nomes):
    ausentes = {
        modulo.__name__ + "." + nome
        for nome in nomes
        if not hasattr(modulo, nome)
    }
    faltas_main.update(ausentes)
    if ausentes:
        raise AutoridadeAusente()


def etapa(cid, nome, funcao, *args):
    contexto[:] = [cid, nome]
    try:
        retorno = funcao(*args)
        cobertura[nome] += 1
        return retorno
    except Exception:
        erro(cid, nome)
        return None


def nova_metrica():
    return {
        "registros": set(),
        "perguntas": set(),
        "disputas": set(),
        "colabs": set(),
        "dias": set(),
        "avisos_projetados": 0,
        "excedentes_projetados": 0,
    }


metricas = defaultdict(nova_metrica)
colaboradores = {}
minutos = {}
universo = Counter()
pares_por_dia = defaultdict(set)
donas_b2 = {}
auditoria = defaultdict(nova_metrica)
formatos_auditoria = Counter()
lote_civil = defaultdict(Counter)
origem = {"pergunta": 25092, "encontrada": NV}
fim_normal = False
interrupcao = 0


def competencia(c, dia):
    if dia is None:
        return "sem_dia"

    fim = janelas.periodo_apuracao_atual(
        dia, janelas.corte_da_empresa(c.empresa)
    )[1]

    if fim.year == ANO and fim.month in MESES:
        return fim.strftime("%Y-%m")
    return "fora"


def registrar(classe, c, dia, registro, did, pids,
              avisos=0, excedentes=0):
    mes = competencia(c, dia)
    m = metricas[(mes, classe)]
    novo = registro not in m["registros"]

    colaboradores[c.pk] = c
    m["registros"].add(registro)
    m["perguntas"].update(pids)
    m["disputas"].add(did)
    m["colabs"].add(c.pk)

    if dia is not None:
        m["dias"].add((c.pk, dia))

    if novo:
        m["avisos_projetados"] += avisos
        m["excedentes_projetados"] += excedentes


def composta(p):
    return CM.DecisaoPergunta.composta(p)


def dia_da(p):
    return J._dia_de_turno_da_pergunta(p)


def estado_aplicacao(d, p):
    return M.estado_aplicacao_pergunta(d, p) or {}


def principais_admitidas(vivas):
    # Guardas reais anteriores ao carimbo da validacao.
    # app/chamados/services/validacao.py:781-819
    exigir(
        V, "_resposta_de_hora", "_e_aceite_de_folga",
        "entrega_que_barra_a_validacao",
    )
    exigir(M, "espera_declarado_x_gravado")
    exigir(J, "motivo_implausivel_validacao")

    admitidas = []

    for p in vivas:
        if p.encerrada_no_desligamento():
            continue
        if composta(p).validada_em is not None:
            continue
        if V._resposta_de_hora(p):
            if M.espera_declarado_x_gravado(p):
                continue
        if J.motivo_implausivel_validacao(p):
            continue
        if V._e_aceite_de_folga(p):
            universo["aceite_folga_porta_propria"] += 1
            continue
        if V.entrega_que_barra_a_validacao(p):
            continue

        admitidas.append(p)

    return admitidas


def cartao_alcancavel(d, perguntas):
    # Mesmo seletor da porta inline.
    # app/chamados/services/fio.py:161-183
    # app/chamados/views_cobrar.py:169-177
    donos = {}

    if d.chamado_id:
        donos[d.chamado_id] = d.chamado.colaborador_id

    for p in perguntas:
        if p.chamado_destino_id:
            donos[p.chamado_destino_id] = (
                p.chamado_destino.colaborador_id
            )

    eleitas = F.disputas_do_chamado_em_lote(list(donos))

    return any(
        eleita.pk == d.pk
        and donos[chid] == d.colaborador_id
        for chid, eleita in eleitas.items()
    )


def medir_b1(d, vivas, admitidas, estados, cartao):
    # Funcao real, sem fornecer ts/tipo.
    # Assim chama _validar_o_par (validacao.py:674).
    exigir(M, "par_do_intervalo")
    ids_vivas = {p.pk for p in vivas}
    ids_admitidas = {p.pk for p in admitidas}
    pares = set()

    for p in vivas:
        q, slot, impede = M.par_do_intervalo(d, p)

        if q is None or slot is None or q.pk not in ids_vivas:
            continue

        par = tuple(sorted((p.pk, q.pk)))
        pares.add(par)
        dia = dia_da(p)

        registrar(
            "B1_par_admitido", d.colaborador,
            dia, par, d.pk, par,
        )

        pares_por_dia[
            (competencia(d.colaborador, dia),
             d.colaborador_id, dia)
        ].add(par)

        if cartao:
            registrar(
                "B1_par_com_cartao", d.colaborador,
                dia, par, d.pk, par,
            )

        if (
            p.pk in ids_admitidas
            and estados.get(p.pk) == "aplicavel"
        ):
            registrar(
                "B1_par_testemunha_favoravel",
                d.colaborador, dia, par, d.pk, par,
            )

    return pares


def causa_catalogo(detalhe, estado):
    # app/chamados/catalogo/recusa.py:95-106
    codigo = R.traduzir_recusa(detalhe)[0]
    return codigo if codigo != "OUTRO" else estado


def recusa_atual(d, p):
    """
    -> (causa, nivel).

    guarda: recusa identificada antes da escrita.
    previsao: testemunha real de aplicacao.
    terminal_possivel: pode sair da fila no primeiro ato.
    incerta: falta testemunha suficiente em leitura.
    """
    exigir(
        M, "_k6_que_barra", "_data_em_disputa",
        "espera_na_escrita", "estado_aplicacao_pergunta",
    )

    # Ordem da unidade real.
    # app/chamados/services/materializacao.py:2148-2186
    k6 = M._k6_que_barra(d.colaborador, (p,))
    if k6:
        return k6[0], "guarda"

    if M._data_em_disputa(p):
        return "DATA_EM_DISPUTA", "guarda"

    if M.espera_na_escrita(d, p):
        return "espera_declarado_x_gravado", "guarda"

    # Guarda de anuencia comum aos tres ramos.
    # app/chamados/services/materializacao.py:1475-1502
    if p.tipo_resposta in ("hora", "data_hora", "escolha"):
        if not J.pergunta_respondida(composta(p)):
            return "sem_anuencia", "guarda"

    if p.tipo_resposta == "data_hora":
        exigir(
            M, "instante_da_resposta_data_hora",
            "_recusa_ancora_do_slot", "_dia_do_plantio",
        )

        # app/chamados/services/materializacao.py:1804-1813
        ts = M.instante_da_resposta_data_hora(p, [])
        if ts is None:
            return "data_hora_invalida", "guarda"

        recusa = M._recusa_ancora_do_slot(
            p, M._dia_do_plantio(p, ts), ts
        )
        if recusa:
            return "ancora_recusada", "guarda"

        # O reuso do chokepoint antecede F6.
        # app/ponto/registro_batida.py:184-212
        if janelas.competencia_fechada(d.colaborador, ts):
            return "COMPETENCIA_APROVADA", "previsao"

        return "data_hora_desfecho_incerto", "incerta"

    if p.tipo_resposta != "hora":
        # app/chamados/services/materializacao.py:1871-1891
        return "fora_da_testemunha_hora", "incerta"

    # O plantio de uma irma ja validada exige que a outra
    # metade tambem esteja validada.
    # app/chamados/services/materializacao.py:1957-1967
    par_real = M.par_do_intervalo

    def par_validado(*args, **kwargs):
        kwargs["irma_validada"] = True
        return par_real(*args, **kwargs)

    with patch.object(M, "par_do_intervalo", par_validado):
        leitura = estado_aplicacao(d, p)

    estado = leitura.get("estado")
    detalhe = leitura.get("detalhe", "")

    if estado == "bloqueada_paridade":
        # Absolvicao por identidade pode retirar a dona
        # da proxima passagem.
        # app/chamados/services/materializacao.py:1661-1686
        exigir(J, "fato_do_marco_no_espelho")

        if J.fato_do_marco_no_espelho(p) is True:
            return "PARIDADE", "terminal_possivel"

        return causa_catalogo(detalhe, estado), "previsao"

    if estado in (
        "bloqueada_data",
        "bloqueada_competencia",
        "bloqueada_competencia_entregue",
        "bloqueada_sem_dia_do_fato",
        "invalida",
        "espera_declarado_x_gravado",
    ):
        return causa_catalogo(detalhe, estado), "previsao"

    if estado in ("aplicavel", "ja_satisfeita"):
        return estado, "favoravel"

    return "desfecho_incerto", "incerta"


def medir_b2(d, admitidas, estados, pares, cartao):
    if not cartao or len(admitidas) < 2:
        return

    # Universo real do materializador, incluindo legado.
    # app/chamados/services/materializacao.py:2401-2409
    exigir(M, "perguntas_prontas_da_disputa")

    universo["B2_disputas_com_multiplas_admitidas"] += 1

    k = len(admitidas)
    favoraveis = sum(
        estados.get(p.pk) in (
            "aplicavel", "ja_satisfeita", "carimbada"
        )
        for p in admitidas
    )

    participantes_par = {
        pid for par in pares for pid in par
    }
    k_sem_par = sum(
        p.pk not in participantes_par for p in admitidas
    )

    recusadas = []

    for p in M.perguntas_prontas_da_disputa(d):
        # Reconferencia feita pelo laco real.
        # app/chamados/services/materializacao.py:2515-2521
        if p.materializada_em is not None:
            continue
        if composta(p).validada_em is None:
            continue

        causa, nivel = recusa_atual(d, p)
        dia = dia_da(p)

        if nivel in ("incerta", "terminal_possivel"):
            registrar(
                "B2_" + nivel,
                d.colaborador, dia, p.pk, d.pk, (p.pk,),
            )
            continue

        if nivel == "favoravel":
            continue

        recusadas.append((p, causa, nivel))

        # Uma passagem por principal, na mesma foto.
        # app/chamados/services/validacao.py:878-879
        # app/chamados/services/materializacao.py:2493-2521
        registrar(
            "B2_" + nivel,
            d.colaborador, dia, p.pk, d.pk, (p.pk,),
            avisos=k, excedentes=k-1,
        )
        registrar(
            "B2_causa_" + nivel + "_" + causa,
            d.colaborador, dia, p.pk, d.pk, (p.pk,),
            avisos=k, excedentes=k-1,
        )

        donas_b2[p.pk] = (
            p.pk, d.pk, d.colaborador_id,
            dia.isoformat() if dia else None,
            competencia(d.colaborador, dia),
            causa, nivel, k, k-1,
            favoraveis, k_sem_par,
        )

    # Causas diferentes na mesma disputa.
    # Causa OUTRO sem discriminacao adicional nao prova
    # identidade entre motivos tecnicos.
    causas = {causa for _, causa, _ in recusadas}
    causas_guardas = {
        causa for _, causa, nivel in recusadas
        if nivel == "guarda"
    }

    if len(causas) >= 2:
        for p, _, _ in recusadas:
            registrar(
                "B2_disputa_causas_distintas",
                d.colaborador, dia_da(p), d.pk,
                d.pk, (p.pk,),
            )

    if len(causas_guardas) >= 2:
        for p, _, nivel in recusadas:
            if nivel == "guarda":
                registrar(
                    "B2_disputa_guardas_distintas",
                    d.colaborador, dia_da(p), d.pk,
                    d.pk, (p.pk,),
                )


def medir_disputa(d):
    exigir(CM.DecisaoPergunta, "composta")
    exigir(J, "pergunta_viva", "pergunta_respondida")
    exigir(F, "disputas_do_chamado_em_lote")

    perguntas = list(
        d.perguntas.select_related(
            "disputa__colaborador__empresa",
            "celula", "chamado_destino",
        ).prefetch_related("decisoes").order_by("pk")
    )

    universo["perguntas_em_disputas_abertas"] += len(perguntas)

    # C6 e L-130, a selecao atual da porta inline.
    # app/chamados/views_cobrar.py:177-181
    vivas = [
        p for p in perguntas
        if J.pergunta_respondida(composta(p))
        and J.pergunta_viva(p)
    ]

    universo["vivas_respondidas"] += len(vivas)
    if len(vivas) < 2:
        return

    cartao = cartao_alcancavel(d, perguntas)
    if not cartao:
        universo["multiplas_sem_cartao_eleito"] += 1

    admitidas = principais_admitidas(vivas)
    estados = {
        p.pk: estado_aplicacao(d, p).get("estado")
        for p in admitidas
    }

    pares = etapa(
        d.colaborador_id, "B1",
        medir_b1, d, vivas, admitidas, estados, cartao,
    )

    if pares is not None:
        etapa(
            d.colaborador_id, "B2",
            medir_b2, d, admitidas, estados, pares, cartao,
        )


def medir_exposicao():
    # Le todas as irmas, inclusive de competencia anterior
    # ou sem dia forte. A disputa pode abranger varios dias.
    # app/chamados/services/validacao.py:915-920
    qs = CM.DisputaSupervisao.objects.filter(
        fechada_em__isnull=True,
    ).select_related(
        "colaborador__empresa", "chamado"
    ).order_by("pk")

    universo["disputas_abertas"] = qs.count()

    for d in qs.iterator(chunk_size=50):
        etapa(
            d.colaborador_id, "disputa",
            medir_disputa, d,
        )


# Escritores conferidos na copia.
# app/chamados/services/validacao.py:898-913,923-927
# app/chamados/services/validacao.py:573-577,606-611
# app/chamados/views_cobrar.py:419-421
RE_VALIDADA = re.compile(
    r"^Pergunta \S+ validada por .+ \(erros=\d+\)"
    r"(?:; hora implausivel confirmada: .*)?$",
    re.DOTALL,
)
RE_FOLGA = re.compile(
    r"^O199 colab=(\d+) dia=(\d{4}-\d{2}-\d{2}):"
)
RE_NAO_GRAVOU = re.compile(
    r"^HX-LOG-VALIDACAO colab=(\d+) "
    r"dia=(\d{4}-\d{2}-\d{2}|None):"
)
RE_LOTE = re.compile(
    r"^lote por .+: (\d+) perguntas pedidas, "
    r"(\d+) validadas, (\d+) recusadas$",
    re.DOTALL,
)

ACOES = {
    "val_perg_disp": RE_VALIDADA,
    "val_perg_folga": RE_FOLGA,
    "val_perg_folga_ja": RE_FOLGA,
    "val_perg_nao_gravou": RE_NAO_GRAVOU,
    "validou_lote_tela": RE_LOTE,
}


def medir_auditoria():
    atos = Counter()

    # Sem corte temporal do ato para atribuir competencia.
    # Um ato posterior pode decidir um fato anterior.
    qs = LogAuditoria.objects.filter(
        modelo="PerguntaDisputa",
        acao__in=ACOES,
    ).values_list(
        "acao", "objeto_id", "descricao", "criado_em",
    ).order_by("pk")

    for acao, pid, descricao, quando in qs.iterator(
        chunk_size=500
    ):
        match = ACOES[acao].match(descricao or "")

        if match is None:
            formatos_auditoria[acao + "_outro_formato"] += 1
            continue

        formatos_auditoria[acao + "_casou"] += 1

        if acao == "validou_lote_tela":
            # Somente mes civil do ato.
            # Este escritor nao grava as refs.
            mes = timezone.localtime(quando, TZ).strftime(
                "%Y-%m"
            )

            if mes in ("2026-10", "2026-11", "2026-12"):
                pedidas, validadas, recusadas = map(
                    int, match.groups()
                )
                lote_civil[mes]["cliques"] += 1
                lote_civil[mes]["pedidas_recibo"] += pedidas
                lote_civil[mes]["validadas_recibo"] += validadas
                lote_civil[mes]["recusadas_recibo"] += recusadas
            continue

        if not pid:
            formatos_auditoria[acao + "_sem_ref"] += 1
            continue

        cid_log = None
        dia_log = None

        if acao != "val_perg_disp":
            cid_log = int(match.group(1))
            texto_dia = match.group(2)
            if texto_dia != "None":
                dia_log = dt.date.fromisoformat(texto_dia)

        atos[(acao, pid, cid_log, dia_log)] += 1

    por_pid = defaultdict(list)
    for (acao, pid, cid_log, dia_log), n in atos.items():
        por_pid[pid].append((acao, cid_log, dia_log, n))

    ids = sorted(por_pid)

    for inicio in range(0, len(ids), 500):
        lote = ids[inicio:inicio + 500]

        perguntas = CM.PerguntaDisputa.objects.filter(
            pk__in=lote
        ).select_related("disputa__colaborador__empresa")

        encontradas = set()

        for p in perguntas:
            encontradas.add(p.pk)
            c = p.disputa.colaborador

            for acao, cid_log, dia_log, n in por_pid[p.pk]:
                if cid_log is not None and cid_log != c.pk:
                    formatos_auditoria[
                        acao + "_dono_divergente"
                    ] += n
                    continue

                dia = (
                    dia_da(p) if acao == "val_perg_disp"
                    else dia_log
                )
                mes = competencia(c, dia)

                m = auditoria[(mes, acao)]
                m["perguntas"].add(p.pk)
                m["colabs"].add(c.pk)
                m["disputas"].add(p.disputa_id)
                m["avisos_projetados"] += n  # linhas do log

                if dia is not None:
                    m["dias"].add((c.pk, dia))

        for pid in set(lote) - encontradas:
            for acao, _, _, n in por_pid[pid]:
                formatos_auditoria[
                    acao + "_sem_pergunta_atual"
                ] += n


def iso(instante):
    return instante.isoformat() if instante else None


def medir_origem():
    p 

[truncado em 20000 de 33816 caracteres]

## 20/12 14:48 · sessao f01cf65996b8 · - · - · origem=Ronald (tmux)

- A identidade persistida de `orfao_14h` é MARCO, por colaborador, motivo, data e instância. `batida_origem` tem contrato de família BATIDA. A presença de um par fechado no dia não comprova a entrada cobrada. `app/chamados/models.py:3029-3045,3424-3437`.
- O detector deixa os PKs em `entradas_pendentes`, enquanto a API pode deixar `entrada_sem_saida.entrada_id`. As datas individuais de `entradas_pendentes` são civis. Cruze PK, colaborador e `Turno.data_turno` retornado pelo juiz. Contexto agregado sozinho não garante associação original. `app/chamados/detector_anomalias.py:34-53`, `app/api/views.py:640-650`, `app/ponto/utils_turno_orfao.py:31-42`, `app/chamados/services/disputa_emissao.py:261-308`.
- O nascimento efetivo registra `LogAuditoria` com ação `pergunta_emitida`, objeto da pergunta e `valor_depois.destino_no_nascimento`. A ausência de trilha é possível, pois a exceção do log é engolida. `app/chamados/models.py:3685-3699`. Use o instante dessa trilha, preservando casos sem nascimento comprovado como indeterminados.
- Compare `saida.criado_em` ao instante do nascimento, pois `timestamp` representa a hora da marca. A ordem de commits e a geometria conforme os insumos vigentes no nascimento ficam [nao verificado]. `app/ponto/models.py:27,84`, `app/ponto/turnos.py:3140-3164`.
- Com a chamada única exigida, o juiz devolve a geometria atual limitada por `timestamp <= ate`, incluindo o dia, entrada, saída e estado aberto. `app/ponto/turnos.py:43,3140-3164`. Uma saída posterior ao nascimento demonstra a cronologia do par atual. A correção jurídica original da cobrança fica [nao verificado] quando os insumos históricos do julgamento não são reconstruídos.

## 20/12 14:48 · sessao 17f310047692 · - · - · origem=Ronald (tmux)

**Vira fatia k/N da DIA-DA-BATIDA-JUIZ-UNICO.** A dona permanece viva e tem mandato explícito sobre a entrada única do juiz, inclusive antes da migração dos 14 sítios do motor. O novo corte exige absorção quando outra obra consome essa entrada ainda em unificação. `app/docs/BACKLOG.md:1929`, `app/docs/CORTES.md:842-845,854-857`.

| Consumidor | Escopo escrito |
|---|---|
| `utils_turno_orfao.py` | Entrada do pareador, abrangida pelo contrato da dona. `app/ponto/utils_turno_orfao.py:20-31`, `app/docs/BACKLOG.md:1929` |
| `detector_anomalias.py` | Consumidor do helper anterior. Seu sítio registrado na catraca civil é E, de exibição. `app/chamados/detector_anomalias.py:29-53`, `app/ponto/tests/test_contract_no_batida_date.py:157-158` |
| `triagem_batida.py` | Entrada do pareador abrangida pelo contrato da dona. Outros sítios registrados são P e E. `app/ponto/services/triagem_batida.py:129-204`, `app/ponto/tests/test_contract_no_batida_date.py:347-349` |
| `disputa_emissao.py` | Consome o juiz e contém dois sítios explicitamente classificados como juízo paralelo J. `app/chamados/services/disputa_emissao.py:276-287,797-812`, `app/ponto/tests/test_contract_no_batida_date.py:172-174` |

O caso 52340 e a garantia concorrente entram na matriz da fatia, observada a precedência registrada de DESLIGADO-PORTA-DO-CHAMADO. `app/docs/BACKLOG.md:3448`. A numeração exata k/N e o conteúdo das cópias em voo estão [nao verificado].

## 20/12 14:47 · sessao cccb4d3bdcd6 · - · - · origem=Ronald (tmux)

- A batida reavalia sincronamente em `post_save`, com possibilidade de retornar antes de tomar a trava de Colaborador. A reavaliação pós-commit demonstrada é financeira. `app/ponto/signals.py:245-257`, `app/chamados/reconciliador.py:726-738`, `app/ponto/services/fechamento.py:2243-2284`.
- Há uma garantia parcial pelo O-OUTBOX. Quando existe evento de célula, o consumidor adquire a trava de Colaborador antes da reavaliação. O nascimento da pergunta atualmente não acorda esse evento. `app/chamados/reconciliador.py:1699-1706,1773-1798`, `app/chamados/signals.py:272-280`.
- A composição mínima proposta é reavaliar após o commit de ambos os atos pela porta existente, garantindo que o último ato confirmado possa observar ambos. Para perguntas com célula, cabe reaproveitar o O-OUTBOX. Cobertura universal das vivas sem célula permanece [nao verificado]. `app/chamados/reconciliador.py:1372-1418,1848-1880,1975-2061`.
- O resíduo da corrida nova ainda bloqueia o PRONTO preventivo. A lista ao DP atende o passivo. `CLAUDE.md:118-121,163-172`, `app/docs/BACKLOG.md:3448`.

## 20/12 14:46 · sessao a2d9eba4ce6c · FILA-LIVRE · sonda · origem=Code

RESUMO: achado | proximo: incorporar o relogio a RC1-6 e emitir aviso Fix A antes do --executar | onde: app/docs/BACKLOG.md:806,1144,1623

## 1. Cobertura

**Sonda completa**, conforme o envelope fornecido.

- O168 — 512/512 colaboradores.
- RAIOX — 5.226/5.226 ocorrências do universo.
- Zero erros de colaboradores, zero erros de ocorrências, nenhuma falha global. `CONCLUIDA`.

O envelope identifica execução pela porta de leitura. `bin/sonda_leitura.sh:4-11`.

## 2. RAIOX-DIAS-DERIVA-FILA

Valores do envelope em **colaboradores/dias-colaborador**. Todos os contadores de objetos são zero. `—` significa ausência de linha na saída.

| Competência | Universo | Docstring HE | Leitura repetida | Legenda | Relógio amanhã | Gate amanhã |
|---|---:|---:|---:|---:|---:|---:|
| 2024-01 a 2025-07 | 2/mês | — | — | — | — | — |
| 2025-08 a 2026-04 | 1/mês | — | — | — | — | — |
| 2026-05 | 615 | — | 104/3120 | — | — | — |
| 2026-06 | 704 | — | 116/3537 | — | — | — |
| 2026-07 | 629 | — | 119/3322 | — | — | — |
| 2026-08 | 618 | — | 181/868 | 9/19 | — | — |
| 2026-09 | 607 | 23/83 | 200/970 | 9/10 | — | — |
| 2026-10 | 684 | 70/237 | 184/796 | 6/19 | — | — |
| 2026-11 | 625 | 7/17 | 234/953 | 6/13 | — | — |
| 2026-12 | 610 | 50/156 | 384/1992 | 15/19 | 430/430 | 154/154 |
| 2027-01 | 87 | — | — | — | — | — |

### Efeito e veredito por item

| Item | Efeito medido | Veredito |
|---|---|---|
| Docstring | HE efetivamente retida, documentação desatualizada. `app/folha/fora_da_folha.py:199,249` | **Lista** de correções documentais. |
| Relógio próprio | 430 colaboradores sensíveis à mudança do dia; 154 com divergência de gate no cenário de amanhã. O juiz depende de `hoje`. `app/folha/export.py:1433,1474-1493` | **Fatia da RC1-6-EXPORT-FILTRO-NO-JUIZ**, absorvendo F5-RELOGIO-DO-EXPORT. `app/docs/BACKLOG.md:806,1144` |
| Leitura repetida | Universo sujeito à segunda leitura. Custo efetivo em produção [nao verificado]. `app/folha/fora_da_folha.py:151,169` | **Fatia da RC1-6**, reaproveitando os dias julgados na classificação. `app/docs/BACKLOG.md:806` |
| Legenda | Rótulo vermelho inadequado em dias com batida apurável. `app/folha/views.py:708,727` e `app/relatorios/furos.py:235-237` | **Lista** de correção da legenda na origem. |
| Dublê | Teste simula sete dias com duas datas. Impacto em produção [nao verificado]. `app/folha/tests/test_raiox_dias_deriva.py:40-46` | **Lista** de correção do teste. |

O relógio supera o limiar de dez colaboradores na simulação pelo juiz real. A divergência ocorrida durante uma exportação e dinheiro incorretamente exportado permanecem [nao verificado]. O defeito já possui registro próprio e toca a autoridade da RC1-6. `CLAUDE.md:233-238`, `app/docs/BACKLOG.md:806,1144`.

**Veredito da candidata: fatia de obra existente e lista de ajustes pequenos.** `app/docs/CORTES.md:855`.

## 3. O168-FILA-OPUS

Medidas do item 4 no envelope, em colaboradores/dias-colaborador/objetos.

| Indicador | 2026-11 | 2026-12 |
|---|---:|---:|
| CSF elegível | 2/3/3 | 1/1/1 |
| Exposição Fix A | — | 1/1/1 |
| Chamado com justificativa pendente | — | 1/1/1 |
| Justificativas pendentes | — | 1/1/1 |

Há quatro chamados elegíveis reportados e uma justificativa exposta à rejeição. A rejeição efetiva depende das guardas da transação. `app/ponto/supra_juiz.py:777`, `app/chamados/reconciliador.py:562-606,647-665`.

| Item | Resultado | Veredito |
|---|---|---|
| 1. Pai legado pula gate | Nenhuma ocorrência reportada no envelope. A brecha permanece na cópia, sujeita ao BUG31. `app/chamados/models.py:753-773`, `app/chamados/reconciliador.py:442-459` | **Fecha** a entrada de obra pelo resultado disponível. |
| 2. Conversa em dia trancado | Nenhuma ocorrência reportada. Existe porta de encerramento própria. `app/ponto/supra_juiz.py:723-731`, `app/chamados/services/competencia_trancada.py:188-238` | **Lista ao DP**, vazia nesta saída. |
| 3. Texto sem carimbo | Curado na cópia. `app/chamados/juizes.py:1745-1754`, `app/chamados/services/validacao.py:774,987` | **Fecha**. |
| 4. Fix A | Uma exposição sobre um colaborador na competência 12. Rejeição consumada [nao verificado]. `app/ponto/services/justificativa.py:453-482`, `app/chamados/reconciliador.py:647-665` | **Aviso antes do --executar**. |
| 5. Função removida | Remoção registrada. `app/chamados/juizes.py:2813` | **Fecha**. |
| 6. Referência antiga | Resíduo documental. `app/docs/CORTES.md:587`, `app/docs/CORTES.json:1414` | **Lista documental**. |
| 7. Aval sem registro | Pendência registrada. Conteúdo literal [nao verificado]. `app/docs/BACKLOG.md:1623` | **Lista documental**. |
| 8. Juiz sem linha própria | Juiz registrado, documentação indireta. `app/core/juizes.py:317`, `app/docs/JUIZES.md:118` | **Lista documental**. |

Os itens 1 e 2 não possuem contadores explícitos na saída. Zero absoluto por competência [nao verificado]. Os itens 3 e 5 a 8 têm conclusão de código, com impacto quantitativo [nao verificado].

**Veredito da candidata: lista e aviso.** O impacto medido fica abaixo do limiar de abertura. Dinheiro errado exportado [nao verificado]. `CLAUDE.md:233-238`.

## 4. Aviso antes do `--executar`

Única linha `LISTA_O4` fornecida no envelope, referente à exposição do Fix A. `app/chamados/reconciliador.py:655-661`.

| Colaborador | Data | Chamado | Justificativa |
|---|---|---:|---:|
| col566 | 2026-11-29 | 42052 | 3938 |

## 20/12 14:46 · sessao aa82ab3c7d95 · REABRIR-QUESTIONARIO-DESTRUTIVO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: resolver os dois conflitos de testes preexistentes e executar o RED-CERTO pelo Code | onde: app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:257

## 1. Cura entregue

- **D1:** `perguntas_corrigiveis` passou a selecionar pela resposta vigente da composta, com pré-filtro pelo texto, prefetch das decisões e preservação do retorno queryset e dos vetos existentes. `app/chamados/juizes.py:1962-1971`
- **D2:** a contagem residual passou a consultar o mesmo juiz sobre a composta. As frases da tela foram preservadas. `app/chamados/views.py:1492-1499`
- **D4:** congelamento integral de `RecobrarQuestionarioTest`, incluindo a preparação das fixtures. O teste exige o prazo vencido correspondente ao instante fixo e a renovação exata de vinte minutos. `app/chamados/tests/test_recobrar_questionario.py:39-105`

`pergunta_sem_lastro_ou_viva` recebe **p**, a instância ORM. Seu ramo de vitalidade precisa acessar os relacionamentos da pergunta, enquanto a composta contém os atributos de estado. O carimbo de materialização utilizado pelo veto conserva a mesma origem. `app/chamados/juizes.py:1595-1614,1694-1698`, `app/chamados/models.py:5150-5163`

## 2. RED-CERTO

Os REDs foram escritos antes da cura. Resultados de execução e morte dos mutantes [nao verificado].

| Testemunha | RED esperado na base |
|---|---|
| A morta, B vigente | `assertEqual(form.campos['corrigiveis_anunciadas'], '1')` encontra `2` nas duas telas. O POST com uma retirada anunciada recebe aviso. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:302-333` |
| Somente A morta | A igualdade da mensagem esperada encontra a recusa por quantidade alterada. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:335-359` |
| Renovação do prazo | `assertEqual(antes, AGORA_RECOBRAR - datetime.timedelta(days=3))` encontra o prazo relativo ao relógio real. `app/chamados/tests/test_recobrar_questionario.py:99` |
| Controle com duas respostas vigentes | Esperado passar na base e na cura, anunciando e retirando duas respostas. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:361-385` |

O cenário A+B utiliza a sequência T2/T1 existente, a porta `trancar_periodo` e a resposta de B pela API. Compara a fotografia integral de A e verifica a retirada e autoria da fotografia de B. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:87-99,287-333`

O cenário isolado prepara o container com fato de competência aberta para conservar a disputa acessível após a tranca. Confere a fotografia da pergunta, chamado, disputa, notas, auditoria e ausência de push. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:335-359`

### Mutantes para o Code

- **M1:** retirar `pergunta_respondida(DecisaoPergunta.composta(p)) and` do seletor. A volta indevida de A deve derrubar a asserção da linha 318. `app/chamados/juizes.py:1970`
- **M2:** restaurar somente a contagem residual por `q_nao_respondida()`. Com D1 aplicada, a mensagem passa a ser `Nenhuma pergunta cadastrada nesta disputa.`, derrubando a igualdade da linha 353. `app/chamados/views.py:1492-1499`
- **M3:** remover o decorador de congelamento da classe. A fixture volta ao relógio real e deve derrubar a igualdade da linha 99. `app/chamados/tests/test_recobrar_questionario.py:42`

## 3. Censo dos leitores

| Leitor | Efeito e cobertura existente |
|---|---|
| Porta do colaborador | A seleção inicial e a interseção sob trava passam a excluir respostas retiradas pelo ato. O teste de acervo divergente contém uma expectativa conflitante, descrita abaixo. `app/chamados/models.py:2781-2813` |
| HTML do colaborador | Herda a seleção e a recusa de ausência de resposta corrigível. Há teste HTTP de resposta vigente e consumo do contador. `app/chamados/views.py:1375,1410`, `app/chamados/tests/test_b8_smoke_reabertura.py:47-57` |
| API do colaborador | Herda a seleção e devolve HTTP 400 quando o domínio retorna `sem_resposta_para_corrigir`. O smoke cobre a resposta vigente. `app/api/views.py:2649-2661`, `app/chamados/tests/test_b8_smoke_portas.py:34-51` |
| Anúncio e POST da supervisão | Compartilham o seletor corrigido. O escritor recebe o universo selecionado. `app/chamados/services/acoes_disputa.py:126-148`, `app/chamados/templatetags/chamados_tags.py:258-278`, `app/chamados/views.py:1473-1479`, `app/chamados/services/disputa_emissao.py:1821` |

Cobertura específica do caso T2/T1 com competência trancada pelas duas portas HTTP do colaborador [nao verificado].

## 4. Dois conflitos encontrados fora dos quatro arquivos autorizados

**B1 — expectativa incompatível com D1.**

O teste `test_RED_c1_par_persistido_recusa_e_questionario_reabre_o_mesmo_pk` prepara uma resposta anterior ao ato de REABERTURA e exige que o colaborador consiga retirá-la novamente. [nao verificado]

D1 determina sua exclusão. A asserção existente exige precisamente a operação agora vedada. `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:36-38,241-257`

**B2 — dublê C45 incompatível com o novo pré-filtro.**

O ambiente do selo fornece um predicado executável para `q_respondida_com_texto`. A implementação de D1 passa a utilizar `q_texto_da_resposta`, cuja constante regex é calculada e cuja face retorna `Q`. O carregador de constantes do dublê utiliza `ast.literal_eval`, e sua consulta em memória espera predicados chamáveis. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:31,324-336`, `app/chamados/tests/e4_apoio.py:70-77`, `app/chamados/juizes.py:1762-1764,1785-1788`

Ambas as incompatibilidades foram identificadas por leitura. Seus resultados na suíte estão [nao verificado]. Os arquivos desses testes ficam fora do escopo literal desta volta. [nao verificado]

## 5. Prova

- **py_compile:** quatro arquivos aprovados, rc 0, com saída temporária fora da árvore da obra.
- **Ruff:** tentativa retornou rc 127, `ruff: command not found`. Resultado do lint [nao verificado].
- **RED, mutantes e inteira:** [nao verificado]. A execução com banco cabe ao Code.

LEI-AKITA: origem=app/chamados/juizes.py:1962, testemunha=DecisaoPergunta.composta, RED=chamados.tests.test_reabrir_cobra_so_a_pendente e chamados.tests.test_recobrar_questionario, quem-mais-le=app/chamados/models.py:2769, app/chamados/services/acoes_disputa.py:121, app/chamados/templatetags/chamados_tags.py:258, app/chamados/views.py:1375, app/api/views.py:2649, juizes novos=0, padrao=juiz unico.

## 20/12 14:44 · sessao 191e54ca8a78 · BUG-ORFAO-COM-PAR · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: RED concorrente pela porta do emissor e pela reavaliacao existente | onde: app/chamados/services/disputa_emissao.py:743

**DECIDIDO PELA LEI L-001, L-002 e L-123: redesenhar a prevenção na origem.** A primeira fatia deve recuperar a autoridade histórica do pareamento e impedir que a emissão aproveite uma denúncia cuja entrada já foi fechada. O bloqueio restante é a garantia concorrente desse resultado, particularmente para perguntas sem célula. `app/docs/LEIS.md:59-60,146`, `app/docs/BACKLOG.md:3448`, `app/ponto/registro_batida.py:222-229`.

A obra permanece justificada pelos 26 colaboradores e 43 perguntas registrados em 17/12. O impacto atualizado está [nao verificado]. `app/docs/BACKLOG.md:3448`.

## 1. MAPA — por onde nasce a cobrança

| Porta | Pareador ou autoridade que consulta hoje | Achado |
|---|---|---|
| Detector compartilhado | `batidas_apuraveis` seguido de `parear_turnos` sem alimentação histórica dos marcos. | Fonte direta da divergência geométrica. `app/ponto/utils_turno_orfao.py:19-42` |
| Detector de anomalias | Consome o helper anterior, aplica bloqueio e justificativa pendente, escolhe entrada e monta contexto com PKs. | Transforma a divergência em `orfao_14h`. `app/chamados/detector_anomalias.py:29-53` |
| Duas APIs de batida | Consultam o detector antes do registro. Também possuem ramos específicos de S sem E e E precedida de turno aberto, consultando `turno_aberto_de` e o classificador legal. | A premissa pode envelhecer inclusive durante o registro da própria batida da requisição. `app/api/views.py:439-440,608-650,735-760`, `app/api/views_core.py:423-424,597-639,725-749` |
| Emissor principal | Consome motivos e contexto recebidos, agrega a disputa e chama `gerar_perguntas_disputa`. | Deduplica a identidade, mas o caminho não confirma que o PK denunciado continua aberto. `app/chamados/services/disputa_emissao.py:743-783,358-477` |
| Emissão pelos demais dias pendentes | `perguntar_entradas_pendentes` recolhe PKs do contexto persistido, obtém o dia pelo juiz e consulta `classificar_falta`. | Uma segunda via de emissão pode aproveitar denúncia anterior. `app/chamados/services/disputa_emissao.py:261-308` |
| Web de batida | Pareador cru alimentado com os marcos do vínculo de hoje para julgar todo o histórico. | Produz lista de entradas abertas, bloqueio indicativo e chamado `entrada_bloqueada_turno_aberto`. `app/ponto/services/triagem_batida.py:129-204`, `app/ponto/views.py:294-333` |
| Repasse de chamados órfãos | Mapa de categoria para motivo, classificador do dia e guarda específica de par noturno. | Converte chamados de turno aberto, batida ausente e outras categorias em perguntas. `app/chamados/models.py:4624-4640`, `app/chamados/services/disputa_emissao.py:786-812,850-951` |
| Fábrica da célula | Motivos da ata e identidade do fato. | Pode emitir legitimamente `orfao_14h` com contexto contendo somente o dia. `app/chamados/services/fabrica_da_celula.py:139-176` |
| Declaração textual | Instância de marco e motivo, passando pela porta `PerguntaDisputa.abrir`. | Outro produtor legítimo da família MARCO. `app/chamados/services/declaracao_texto.py:45,403,709` |

O ramo web de saída sem entrada já utiliza `turno_aberto_de` e emite o motivo canônico `saida_sem_entrada`. As APIs ainda utilizam também `orfao_14h` como motivo guarda-chuva dessa ocorrência. Essa distinção precisa ser preservada na cura. `app/ponto/services/triagem_batida.py:643-672,739-754`, `app/api/views.py:608-632`.

### Autoridade histórica existente

A porta que responde pela geometria necessária à obra é:

`turnos_do_colab(colaborador, None, None, ate=agora)`

Ela julga o histórico apurável, carregando células, vínculos e DNA históricos. Cada turno traz sua geometria e seu dia. O parâmetro `ate` delimita o instante da consulta. `app/ponto/turnos.py:1864-1880,3140-3246`.

As autoridades complementares já existem.

- Universo de batidas apuráveis, excluindo retratadas — `app/ponto/turnos.py:2992-3021`.
- Dia do turno de determinada batida — `app/ponto/turnos.py:3070-3094`.
- Classificação do marco faltante — `app/escala/servico_jornada.py:280-492`.
- Lâmpada do marco da célula — `app/chamados/juizes.py:996-1043`.
- Identidade da pergunta datada — `app/chamados/models.py:3424-3437`.

## 2. NÚCLEO PREVENTIVO

### Menor conjunto de mudanças

| Sítio | Contrato da mudança |
|---|---|
| `app/ponto/utils_turno_orfao.py:19-42` | Consultar as entradas abertas pela autoridade histórica. Preservar os filtros temporais e de regularização existentes. |
| `app/chamados/detector_anomalias.py:29-53` | Derivar a denúncia e seu dia das entradas efetivamente abertas pelo juiz. |
| `app/chamados/services/disputa_emissao.py:743-757` | Sob a guarda existente da emissão, conferir a premissa particular antes de agregar motivos e criar a disputa. |
| `app/chamados/services/disputa_emissao.py:261-308,769-783` | Alimentar as duas vias de nascimento com a evidência válida do ato corrente. O envelope transitório já existe em `:310-326`. |
| `app/api/views.py:756-760,803-814` e `app/api/views_core.py:745-749,793-803` | Fazer a resposta e os avisos refletirem os motivos efetivamente admitidos pela emissão. |
| `app/ponto/services/triagem_batida.py:129-204` | Migrar a derivação histórica da web à mesma autoridade, abrangendo o chamado produzido em `app/ponto/views.py:294-333`. |

O contexto corrente já fornece os PKs de `entradas_pendentes` e, no ramo de entrada consecutiva, `entrada_id`. Esses elementos permitem verificar a denúncia antes do nascimento. A fábrica da célula e os restantes produtores de marco mantêm suas autoridades próprias. `app/chamados/detector_anomalias.py:34-53`, `app/api/views.py:640-650`, `app/chamados/services/fabrica_da_celula.py:139-176`.

### O contraexemplo concorrente permanece

A intercalação possível na main é:

1. Emissor toma Colaborador e lê a entrada A aberta. `app/chamados/services/disputa_emissao.py:704-715,743-757`.
2. Outra conexão insere e confirma a saída de A. O INSERT da batida pode avançar sem aquela trava de Colaborador. `app/ponto/registro_batida.py:222-229`.
3. Emissor retoma sua execução e cria a pergunta a partir da informação anterior. `app/chamados/services/disputa_emissao.py:769-783`.

Uma releitura imediatamente anterior a `PerguntaDisputa.abrir` reduz essa janela. A confirmação da saída ainda pode ocorrer depois da última leitura. `app/chamados/services/disputa_emissao.py:459-477`, `app/ponto/registro_batida.py:222-229`.

**Não está demonstrado um fechamento estrito dessa corrida na origem que preserve a batida de chão.** A lei exige que a batida siga disponível em runtime. `CLAUDE.md:118-121`.

### Porta existente para a reavaliação

A saída dispara `_reconciliador_post_save_batida`, depois da recomposição do núcleo e do julgamento do cartório. A função chama `reconciliar_chamados_colab`. `app/ponto/signals.py:245-257`.

Esse caminho já utiliza:

- Absolvição de perguntas pela célula. `app/chamados/reconciliador.py:680-788`.
- Reatamento de perguntas órfãs. `app/chamados/reconciliador.py:1975-2091`.
- Retratação de chamados com premissa morta. `app/chamados/reconciliador.py:1848-1923`.
- Encerramento de perguntas órfãs pela lâmpada no evento da célula. `app/chamados/reconciliador.py:1372-1500`.

**A cobertura concorrente integral ainda falta.** A absolvição realiza uma consulta de existência antes de tomar Colaborador. Uma pergunta ainda invisível pode escapar dessa passada. O sinal da batida também pode executar antes de a transação emissora confirmar. `app/chamados/reconciliador.py:726-738`, `app/ponto/signals.py:245-257`.

O menor caminho pós-fato a conferir é a reavaliação pela porta existente após a confirmação dos atos relevantes, aproveitando a forma pós-commit já usada pelo fechamento por evento. A prova precisa demonstrar que o último ato confirmado consegue alcançar a pergunta. `app/ponto/registro_batida.py:230-241,267-277`.

Para perguntas sem célula, permanece a limitação da autoridade descrita no próximo item. A solução concorrente completa por essa composição está [nao verificado].

## 3. PASSIVO — tratamento por grupo

| Grupo | Porta existente e destino |
|---|---|
| Com célula, lâmpada acesa, sem resposta, viva pelo C6 e dia encerrado | `encerrar_orfas_pela_lampada`. Releitura, carimbo, trilha e eventual fechamento da disputa pela porta existente. `app/chamados/reconciliador.py:1372-1500` |
| Com célula, elegível à absolvição | `retratar_perguntas_absolvidas_por_celula`, com suas guardas. `app/chamados/reconciliador.py:680-788` |
| Com célula, dia ainda em curso ou veredito inconclusivo | Aguarda julgamento segundo o teto temporal existente. O vigia permite localizar o saldo. `app/chamados/reconciliador.py:1395-1418,1515-1531` |
| Sem célula, com destino histórico inequivocamente identificável | Porta de reatamento e julgamento do fato. `app/chamados/reconciliador.py:1975-2091` |
| Sem célula, já considerada morta pelo C6 | Pode alcançar a via `lavrar_sem_turno_aberto`, respeitadas as guardas. `app/chamados/reconciliador.py:343-418` |
| Sem célula, viva, sem destino e sem associação individual demonstrada | Lista nominal ao DP. A lâmpada devolve `None` e a via sem turno aberto exige morte pelo C6. `app/chamados/juizes.py:1004-1033,1646-1679`, `app/chamados/reconciliador.py:343-418` |

O caso do pai `gps_mock` sem célula e sem chamado-destino continua especialmente importante. A identidade da pergunta MARCO é por motivo e dia, e o campo `batida_origem` tem contrato da família BATIDA. A existência de associação individual para todo esse passivo está [nao verificado]. `app/chamados/catalogo/motivos.py:34`, `app/chamados/models.py:3038-3045,3424-3437`.

### A retirada automática é necessária?

**A retirada automática geral pode sair do escopo da obra.** O PRONTO registrado é o emissor ler o pareador e o par deixar de gerar pergunta. A ENTRADA-DE-OBRA item 3 e a MENOS-E-MAIS permitem a composição de prevenção na origem, porta existente para os casos elegíveis e lista ao DP para o saldo. `app/docs/BACKLOG.md:3448`, `CLAUDE.md:175-181,233-238`, `app/docs/LEIS.md:124,147`.

A quantidade das 43 perguntas que cada porta efetivamente resolve está [nao verificado]. Também permanece [nao verificado] se o vigia atual sozinho permitiria esgotar todo o passivo com célula.

O passivo anterior e a corrida das **novas emissões** exigem provas distintas. A lista ao DP trata o primeiro. A segunda integra o PRONTO preventivo. `app/docs/BACKLOG.md:3448`, `CLAUDE.md:163-168`.

## 4. ORDEM DE TRAVA NA FOLGA — bloqueio C

**Confirmado por leitura na main.** A inversão existe independentemente da retratação introduzida na or8. `app/chamados/services/validacao.py:756-760`, `app/ponto/services/fechamento.py:2311-2329`, `app/ponto/portas/celula.py:267-279`.

Intercalação completa, para o mesmo colaborador e empresa, com cobrança viva alcançada pela regeneração:

| Passo | A — declaração de folga | B — evento de batida |
|---|---|---|
| 1 | `validar_pergunta` abre o ato e toma Colaborador por `travar_o_ato_do_plantio`. | |
| 2 | Mantém Colaborador. | Registra a batida e agenda fechamento com `serializar=True`. |
| 3 | | `_colaborador_do_evento_travado` toma Empresa e espera Colaborador. |
| 4 | Aceita a folga, escreve sua foto e chama a regeneração. | Mantém Empresa enquanto espera. |
| 5 | A regeneração encontra cobrança viva e solicita Empresa. | Continua esperando Colaborador. |

Referências da sequência:

- Passo 1 — `app/chamados/services/validacao.py:756-760`, `app/chamados/services/materializacao.py:2347-2356`.
- Passo 2 — `app/ponto/registro_batida.py:222-229,267-277`.
- Passo 3 — `app/ponto/services/fechamento.py:2243-2258,2311-2329`.
- Passo 4 — `app/chamados/services/validacao.py:589-597,799-800`, `app/ponto/services/declarar_dia.py:188-209`, `app/escala/folgas.py:353-359`.
- Passo 5 — `app/escala/folgas.py:307-311`, `app/ponto/portas/celula.py:267-279`.

As duas travas são `SELECT FOR NO KEY UPDATE`. Forma-se o ciclo Colaborador → Empresa e Empresa → Colaborador. `app/chamados/models.py:3300-3305`, `app/folha/export.py:599-619`.

A declaração direta também pode tomar Colaborador antes de alcançar a regeneração. `app/ponto/services/declarar_dia.py:188-193`.

### Destino

**Achado estrutural independente do recorte preventivo.** Deve passar pela ENTRADA-DE-OBRA e pela dona da ordem global de travas. Há uma obra registrada `MAPA-TRAVAS`, embora a inclusão desse ciclo específico no seu escopo esteja [nao verificado]. `CLAUDE.md:159-173,233-238`, `app/docs/BACKLOG.md:2215`.

A necessidade de corrigir C dentro da BUG-ORFAO-COM-PAR retornaria caso seu redesenho introduzisse um novo ato participante do ciclo. `CLAUDE.md:163-168`.

Deadlock ocorrido em produção, quantidade de colaboradores e incidência de folgas nessa composição estão [nao verificado].

## 5. CENSO DE ESCRITORES E LEITORES

### Escritores e produtores

A porta de nascimento de pergunta datada é `PerguntaDisputa.abrir`, que passa por `_sob_contrato` e `_nascer`. A identidade e o dedup são responsabilidade dessa porta. `app/chamados/models.py:3424-3488`.

| Família de produtores | Sítios |
|---|---|
| Detector e API | `app/chamados/detector_anomalias.py:29-53`, `app/api/views.py:627-650,757`, `app/api/views_core.py:616-639,746` |
| Emissão principal e multipendentes | `app/chamados/services/disputa_emissao.py:261-308,310-477,720-783,1434` |
| Repasse e âncora | `app/chamados/services/disputa_emissao.py:850-951,1148-1258`, `app/chamados/services/acoes_disputa.py:229`, `app/chamados/services/pergunta_no_app.py:289`, `app/chamados/services/cobrar_dia.py:49` |
| Fábrica, cartório e declaração | `app/chamados/services/fabrica_da_celula.py:139-176`, `app/ponto/services/cartorio.py:850`, `app/chamados/services/declaracao_texto.py:45,403,709` |
| Classificação de motivos | `app/escala/servico_jornada.py:468-492`, `app/ponto/marcos.py:81,97`, `app/chamados/models.py:4624-4640` |
| Varreduras e repasses | `app/ponto/management/commands/processar_alertas_turno.py:375-385`, `app/ponto/management/commands/detectar_ausencias.py:808-830`, `app/ponto/management/commands/processar_alertas_avancados.py:182-192` |
| Emissão retroativa de chamados de turno | `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:68-88,152-180` |

A reabertura administrativa também oferece `orfao_14h` como opção explícita. O encadeamento integral dessa opção até seus escritores está [nao verificado]. `app/templates/chamados/partials/modal_fio.html:431-438`.

### Leitores

| Família | Sítios |
|---|---|
| Catálogo, texto, premissa e identidade | `app/chamados/catalogo/motivos.py:34`, `app/chamados/catalogo/perguntas.py:48`, `app/chamados/catalogo/premissa.py:50-51`, `app/chamados/models.py:4617-4660` |
| Completude, materialização e lâmpada | `app/chamados/juizes.py:438,758,848,998`, `app/chamados/services/materializacao.py:722,2215` |
| Vitalidade, costura e encerramento | `app/chamados/reconciliador.py:335,998-1013,1352-1362,1975-2091`, `app/chamados/signals.py:373` |
| Grade e auditoria | `app/ponto/management/commands/reconciliar_grade.py:375`, `app/chamados/management/commands/auditar_disputas.py:50`, `app/chamados/management/commands/reconciliar_chamados.py:20`, `app/ponto/management/commands/reconciliar_perguntas_orfas.py:21` |
| Migração histórica | `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:54,169-170` |
| Apresentação | `app/chamados/services/verbos.py:69`, `app/colaboradores/services/drawer.py:122`, `app/chamados/templatetags/chamados_extras.py:7-8`, `app/templates/chamados/partials/_card_atendimento.html:274-302`, `app/api/views.py:45`, `app/api/views_core.py:42` |

O inventário textual do motivo e os principais encadeamentos foram conferidos. O fechamento semântico de todos os consumidores indiretos de famílias, mapas e reabertura está [nao verificado].

### Os três escritores de contexto de x_1 A

| Escritor | Chamador real na main |
|---|---|
| `anotar_contexto` — `app/chamados/models.py:2577` | Escalonamento N3 e correção web. `app/ponto/management/commands/escalonar_chamados_supervisao.py:158`, `app/chamados/views.py:1394` |
| `renovar_contexto` — `app/chamados/models.py:2610` | Alerta de disputas pendentes. `app/ponto/management/commands/alertar_disputas_pendentes.py:48` |
| `aparar_motivo_respondido` — `app/chamados/models.py:2422` | Recepção de foto. `app/api/foto_recebida.py:117-129` |

**O bloqueio A perde sua dependência específica nesta obra** quando a prevenção consome somente o envelope corrente e dispensa a evidência agregada para futura retratação. Os escritores continuam pertencendo ao sistema de contexto existente. `app/chamados/services/disputa_emissao.py:310-326,743-783`.

A integridade concorrente geral desse JSON e seu impacto independente permanecem [nao verificado].

## 6. MATRIZ DE CASOS E REDs

Todos os REDs abaixo são especificações para construção. Execução [nao verificado].

| Caso | Resposta pela regra | RED |
|---|---|---|
| Par noturno 19h–07h | Entrada fechada pela geometria histórica. | Reproduzir o caso registrado da pergunta 52340. Detector, emissão e triagem web deixam de cobrar o turno fechado. Mutante com pareador cru volta a cobrar. `app/docs/BACKLOG.md:3448`, `app/ponto/turnos.py:1864-1880` |
| Duas entradas no mesmo dia | A fechada e B aberta conservam suas identidades. B permanece elegível segundo as guardas. | Emitir denúncia de A+B, fechar A e conferir que somente B sustenta a cobrança. `app/chamados/services/disputa_emissao.py:261-308`, `app/ponto/utils_turno_orfao.py:31-64` |
| Saída confirmada antes do nascimento | A premissa deixou de existir. | Duas conexões. Pausar emissor depois da leitura de A, confirmar S e demonstrar sua visibilidade, liberar emissão. Exigir prevenção ou convergência pela porta autorizada. Cobrir com e sem célula. `app/ponto/registro_batida.py:222-229`, `app/chamados/services/disputa_emissao.py:743-783` |
| Saída confirmada depois do nascimento | O evento reavalia a cobrança pela ata, vitalidade e veredito. | Nascer pergunta legítima, registrar S pela porta real, exigir desfecho correspondente à lâmpada e conferir trilha. `app/ponto/signals.py:245-257`, `app/chamados/reconciliador.py:1372-1500` |
| Entrada retratada | Sai do universo de apuração. | Denunciar A, retratá-la antes da emissão e exigir ausência de cobrança sustentada por A. `app/ponto/turnos.py:2992-3021`, `app/docs/LEIS.md:76` |
| Pergunta sem célula | A ausência de célula não demonstra morte do fato. O passivo identificável vai à lista quando a porta existente não resolve. | Pai com outro motivo, pergunta MARCO viva e sem destino. Exigir preservação de perguntas cuja associação individual não foi demonstrada. `app/chamados/juizes.py:1004-1033`, `app/chamados/reconciliador.py:343-418` |
| Competência exportada | A prevenção da cobrança falsa e a leitura do passivo não produzem alteração. | Isolar a denúncia falsa e comparar pergunta, disputa, chamado, célula, decisões e gravado antes/depois. Exigir zero escrita por esse ato. `CLAUDE.md:162-172`, `app/chamados/juizes.py:1599-1613` |

O RED da exportada incide sobre a cura da cobrança indevida. A lei L-113 continua disciplinando os efeitos de fatos novos legítimos e a conservação da fotografia do TXT. `app/docs/LEIS.md:160`.

## 7. CONTRATO DE CONSTRUÇÃO — primeira fatia

**Padrão:** juiz único, conforme o registro da obra e L-123. `app/docs/BACKLOG.md:3448`, `app/docs/LEIS.md:146`.

### ARQUIVOS

| Arquivo | Responsabilidade |
|---|---|
| `app/ponto/utils_turno_orfao.py:9-64` | Detector pela geometria histórica. |
| `app/chamados/detector_anomalias.py:29-53` | Denúncia corrente e dia do turno. |
| `app/chamados/services/disputa_emissao.py:261-326,720-783` | Prevenção no emissor e nas duas vias de geração. |
| `app/api/views.py:756-760,803-814` | Resultado efetivo da emissão. |
| `app/api/views_core.py:745-749,793-803` | Paridade da segunda API. |
| `app/ponto/services/triagem_batida.py:129-204` | Leitor web da mesma autoridade

[truncado em 20000 de 26870 caracteres]

## 20/12 14:44 · sessao bf3c12048185 · - · - · origem=Ronald (tmux)

- B1 pode ser medida pela chamada pura `par_do_intervalo(disputa, p)`, com as duas perguntas vivas e respondidas pela composta, deduplicando o par por PK. O estado `aplicavel` fornece confirmação adicional pelos juízes da tela. `app/chamados/services/materializacao.py:186–252,948–1047`.
- B2 deve partir de `perguntas_prontas_da_disputa` e reconferir o carimbo composto. K6, divergência de data, ausência de anuência e espera são guardas consultáveis antes da escrita. Para `data_hora`, o parser e a guarda da âncora também são consultáveis. `app/chamados/services/materializacao.py:2401–2409,2518–2521,877–895,1475–1502,1782–1813`.
- Recusas de paridade com marco aceso podem encerrar a pergunta. A sonda precisa contabilizá-las separadamente das recusas que permaneceriam pendentes. `app/chamados/services/materializacao.py:1661–1686`.
- A quantidade de avisos efetivamente repetidos e as reprovações posteriores à escrita permanecem [nao verificado]. `app/chamados/services/materializacao.py:2210–2288`.
- A tranca da competência pode ser consultada por `dia_da_pergunta_trancado(colaborador=c,dia=dia)` e a tranca efetiva da pergunta por `dia_da_pergunta_trancado(p)`. `app/chamados/juizes.py:1096–1117`.

## 20/12 14:44 · sessao 9aa8cae09e73 · - · - · origem=Ronald (tmux)

- A trilha `val_perg_disp` associa o ato registrado à pergunta por PK, sem identificar a porta. Inline, lote, detalhe e fio usam a mesma autoridade. Contar por competência atual do fato, com linhas de outros formatos e perguntas sem dia apuradas separadamente. `app/chamados/services/validacao.py:898–913`, `app/chamados/views_cobrar.py:233,291,417`, `app/chamados/views.py:534`, `app/chamados/services/fio.py:891`.
- `validou_lote_tela` registra as contagens declaradas pelo clique da prévia, sem referências das perguntas. Permite contagem por mês civil do ato. Competência e quantidade real de validações distintas [nao verificado]. `app/chamados/views_cobrar.py:419–421`.
- Pergunta 25092: consultar `p.estado`, `DecisaoPergunta.composta(p)`, carimbos persistidos e `Batida.pergunta_origem_id`. Para reaproveitamento, usar `_decisao_materializacao_de_fato` e `RAMOS_COM_BATIDA`. `app/chamados/models.py:3703–3723,5150–5163`, `app/ponto/models.py:45–49`, `app/chamados/juizes.py:752–755,807–889`.
- Consultar tranca K4 pela função `competencia_trancada`, entrega K6 por `competencia_entregue`, veto F6 pela função `janelas.competencia_fechada`, considerando o slot real e dia do turno. `app/ponto/services/fechamento.py:1844–1852`, `app/folha/export.py:668–706`, `app/ponto/janelas.py:87–103`, `app/chamados/juizes.py:346,367`.
- A cópia não dispõe do repositório Git. Disponibilidade dos símbolos na main e resultados produtivos [nao verificado].

## 20/12 14:43 · sessao 38efaf9df979 · P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO · construtor · origem=Code

RESUMO: verde | proximo: Code executar teste e mutante | onde: app/chamados/tests/test_saida_noturna_c45_sem_banco.py:253

- **D1 cumprida.** O teste extrai `avisar_regularizacao` da fonte via `funcao(...)`, fornece `logger` e `motivos` e injeta a função real no ambiente de `acao_regularizar_disputa`. (`app/chamados/tests/test_saida_noturna_c45_sem_banco.py:253`)
- **D2 cumprida.** Os dois dublês existentes passam a ter referências no `setUp`, permitindo conferir exatamente uma chamada de cada push. (`app/chamados/tests/test_saida_noturna_c45_sem_banco.py:84`, `:136`, `:262`)
- **D3 cumprida.** Todos os asserts anteriores foram preservados. O diff contém somente o arquivo autorizado. (`app/chamados/tests/test_saida_noturna_c45_sem_banco.py:258`)

Sintaxe conferida com `python3 -m py_compile`, rc 0. `git diff --check` passou. [nao verificado]

**Mutante RED-CERTO**

```diff
diff --git a/app/chamados/services/acoes_disputa.py b/app/chamados/services/acoes_disputa.py
--- a/app/chamados/services/acoes_disputa.py
+++ b/app/chamados/services/acoes_disputa.py
@@ -212 +211,0 @@
-    avisar_regularizacao(ch, d, resultado)
```

Aplicabilidade conferida com `git apply --check --recount --unidiff-zero`, rc 0.

Falha esperada do mutante no `assert_called_once()` do primeiro push (`app/chamados/tests/test_saida_noturna_c45_sem_banco.py:262`), por ausência da chamada ao aviso.

Suite e morte efetiva do mutante [nao verificado]. Certificação a cargo do Code e do opus verificador. [nao verificado]

## 20/12 14:43 · sessao 16dc464e071e · - · - · origem=Ronald (tmux)

- **N1 — bloqueia enquanto houver dúvida.** A mensagem de reprovação afirma criação e rollback inclusive no reaproveitamento de batida. O motivo pode persistir no registro e no fio. `app/chamados/services/materializacao.py:609–610,1778,1867–1868,2215–2226,2287–2288,1926–1940`. O teste força a reprovação e conserva a batida preexistente. Alcance natural [nao verificado]. `app/chamados/tests/test_validar_diz_o_desfecho.py:383–402`, `CLAUDE.md:162–167`.
- **N3 — bloqueia enquanto houver dúvida.** A página carregada conserva seu handler, e a nova interpreta item sem `desfecho` como falta de gravação. `app/templates/chamados/partials/_lista_chamados.html:149–153,168–177`. O HUP permite workers anteriores drenando. `bin/deploy.sh:331–348`. Formato efetivo do recibo antigo e coexistência em produção [nao verificado]. `CLAUDE.md:162–167`.

## 20/12 14:43 · sessao 284fb777a9f0 · DIA-FILA-ABANDONO-COMPETENCIA · sonda · origem=Code

RESUMO: continuar | proximo: recusar o lote se o tipo falta admitir fim indeterminado | onde: app/ponto/management/commands/marcar_abandono_provisorio.py:36

## 1. O bloqueio procede?

**Sim, no código.** A guarda reduz o fim indeterminado ao próprio dia, tanto na criação quanto na reabertura. O consumidor de cobertura interpreta essa mesma ausência como vigente nos dias posteriores. `app/ponto/management/commands/marcar_abandono_provisorio.py:24,120-139`; `app/ponto/turnos.py:2922-2938`

O dado raspado informa:

| Indicador | Produção |
|---|---:|
| Fim vigente de `falta` | `por_lei` |
| Faltas com `data_fim` nulo | 848 |
| Colaboradores envolvidos | 201 |
| Aguardando decisão | 86 |
| Aprovadas | 560 |
| Rejeitadas | 202 |
| Edições auditadas de efeito de tipo | 3 |

Fonte: dado raspado fornecido. Confirmação independente [nao verificado].

As 848 linhas têm fim nulo gravado. Pelo catálogo vigente fornecido, sua cobertura é de um único dia. Na reabertura, o modelo pode derivar um fim maior quando `dias_corridos > 1`. A distribuição desse campo nas 848 linhas permanece [nao verificado]. `app/ponto/turnos.py:2927-2933`; `app/ponto/models.py:917-923`

Uma edição para `indeterminado` poderia alterar a interpretação desse acervo inteiro. O alcance efetivo sobre competências entregues e dinheiro permanece [nao verificado]. `app/ponto/turnos.py:2619-2623,2929-2930`

## 2. PRINCIPIO (7b) — existe produtor?

**Bug com produtor em porta de produção demonstrado estaticamente.**

- A rota de edição existe e exige autenticação e permissão de edição de ausências. `app/ponto/urls.py:86`; `app/ponto/views_tipos_ausencia.py:19-20,55-60`
- O POST aceita expressamente `indeterminado`, inclusive para o cadastro existente de código `falta`. `app/ponto/views_tipos_ausencia.py:76-86`
- A porta de escrita atribui os campos recebidos e salva o tipo. `app/ponto/services/ausencia.py:1989-2002`
- O catálogo vigente incorpora esse valor e inclui o tipo no conjunto de ausências em aberto. `app/ponto/catalogo/ausencias.py:249-251,430-435`

Uma configuração indeterminada é, portanto, alcançável pela porta real. O PRINCIPIO determina que reprodução por porta de produção constitui prova para o portão e que a dúvida bloqueia. `CLAUDE.md:162-167`

As três edições auditadas são da ação `tipo_ausencia_efeito`. Alteração histórica de `fim`, autoria, datas e execução do abandono sob configuração indeterminada permanecem [nao verificado].

## 3. Mesma classe dos bloqueios da ab2?

| Bloqueio anterior | Comparação com ab3 |
|---|---|
| **ab2, bloqueio 1.** “A porta pode reabrir uma ausência preexistente cujo intervalo é maior que esse dia.” | **Sim.** A ab3 ainda pode autorizar pela competência de um intervalo menor que o efetivamente escrito. Agora o intervalo pode ser indeterminado, inclusive na criação. `app/ponto/services/ausencia.py:576,1547-1557`; `app/ponto/management/commands/marcar_abandono_provisorio.py:24,120` |
| **ab2, bloqueio 2.** “A instância de `Colaborador` é carregada antes das travas de empresa e permanece na lista `abandonos`.” | **Não.** Era autorização pela empresa desatualizada. A ab3 releu a empresa sob trava e excluiu quem mudou para empresa ainda não travada. `app/ponto/management/commands/marcar_abandono_provisorio.py:86-105` |

Trechos dos laudos fornecidos, x_2 seção 1 e x_1 seção 1.

A condição literal de LACO por laudos consecutivos não disparou: o arquivo do `onde:` coincide, porém a contagem caiu de dois para um. Repetição de falhas da suite inteira [nao verificado]. `CLAUDE.md:212-218` [nao verificado]

## 4. Caminho escolhido

**CONTINUAR**, com uma recusa simples na origem do lançamento automático. A proteção de competência entregue permanece obrigatória. `CLAUDE.md:162-167,175-180,233-238`; `app/docs/BACKLOG.md:1931`

**CADASTRO** tem fundamento parcial escrito:

- O corte HX-FIM-SEPARADO declara as categorias de duração e manda classificar os 17 tipos. `app/docs/TICKETS.md:511`
- A migration correspondente declara expressamente `'falta': 'por_lei'`. `app/ponto/migrations/0062_fim_dos_17_tipos.py:26`
- O catálogo congelado repete a declaração. `app/ponto/catalogo/ausencias.py:88`

Pesa contra transformar essa classificação em proibição permanente de edição: o próprio código define o catálogo congelado como semente e a tabela como autoridade vigente. Uma regra escrita que proíba especificamente reclassificar `falta` para `indeterminado` fica [nao verificado]. `app/ponto/catalogo/ausencias.py:234-244`; `app/ponto/models.py:567-575`

**REDUZIR** deixaria uma porta demonstrada capaz de alcançar competência entregue. O destino de saldo previsto no PRINCIPIO exige ausência demonstrada de produtor para essa hipótese. `CLAUDE.md:162-170`

A recusa local atende ao MENOS-E-MAIS preservando a autoridade do cadastro e restringindo o comando ao intervalo finito que consegue proteger. Seu custo é recusar o lote inteiro nessa configuração, inclusive quando as competências atualmente envolvidas estiverem abertas. `CLAUDE.md:175-180`; `app/ponto/services/fechamento.py:1973-1988`

## 5. Menor cura

| Arquivo:linha | Mudança |
|---|---|
| `app/ponto/management/commands/marcar_abandono_provisorio.py:36-45` | Antes da criação do bot, conferir pela autoridade existente `em_aberto_permitido('falta')`. Se verdadeiro, recusar a execução com mensagem indicando o cadastro incompatível com o lote. |
| `app/ponto/catalogo/ausencias.py:198,257-281` | Reutilizar a consulta e a invalidação de cache existentes. Como a edição de tipos pode ocorrer independentemente das travas atuais, proteger a leitura com trava da linha de `TipoAusencia` durante a transação do comando. |
| `app/ponto/tests/test_abandono_nucleo.py:249-333` | Acrescentar os dois REDs abaixo, configurando o tipo pela porta existente. |

A trava da linha e a atualização do cache são necessárias para que uma edição concorrente não desminta a conferência durante o lote. A porta de edição salva essa mesma linha e o catálogo possui TTL de 60 segundos. `app/ponto/services/ausencia.py:1997-2002`; `app/ponto/catalogo/ausencias.py:257-281`. Prova concorrente [nao verificado].

**Leitores afetados:** a criação e reabertura pelo comando, a cobertura de ausência e os consumidores textuais do lote. `app/ponto/management/commands/marcar_abandono_provisorio.py:131-159`; `app/ponto/turnos.py:2611-2623`; `app/ponto/tests/test_lost_update_ausencia_c5.py:392-406`; `app/ponto/tests/test_lost_update_ausencia_c7.py:91-93`

**RED de criação:** tipo alterado pela porta para `indeterminado`, turno aberto em 19/10, competência 10 aberta, 11 entregue, execução em 24/10. Exigir zero ausências criadas, zero chamadas à porta e recusa explícita. Na ab3, a guarda permite a criação de 20/10. `app/ponto/tests/test_abandono_nucleo.py:99-115`; `app/ponto/management/commands/marcar_abandono_provisorio.py:120-139`

**RED de reabertura:** mesma fotografia, com rejeitada de 20/10 e `data_fim=None`. Exigir linha e trilha intactas, status rejeitado e zero chamadas à porta. Na ab3, o fim vira o próprio dia e a reabertura é permitida. `app/ponto/tests/test_abandono_nucleo.py:264-310`; `app/ponto/management/commands/marcar_abandono_provisorio.py:24,120-139`; `app/ponto/services/ausencia.py:1542-1557`

Vermelhos deduzidos pela leitura. Execução [nao verificado].

## 6. As cinco filas

| Fila | Obrigatória antes do pouso? | Motivo | [nao verificado]
|---|---|---|
| 1 — Fotografia temporal | Não | Comportamento preexistente, sem escape da guarda de entrega demonstrado por esse achado. `app/ponto/management/commands/marcar_abandono_provisorio.py:41-82` |
| 2 — Lacunas dos selos | **Somente os selos do bloqueio atual** | Os demais casos têm proteção existente ou constituem saldo de cobertura. `app/ponto/tests/test_abandono_nucleo.py:418-442`; `app/folha/tests/test_k6_competencia_entregue.py:65-78` |
| 3 — Chamado de origem | Não | Associação incorreta possível em comportamento preexistente. Ocorrência e mistura efetiva de dados [nao verificado]. `app/ponto/management/commands/marcar_abandono_provisorio.py:109-113` |
| 4 — Impasse de travas | Não | Segundo x_1, preexistente à ab3. Execução concorrente e regressão causada pela volta [nao verificado]. `app/escala/services/cadastro_tipo.py:342-356`; `app/ponto/portas/celula.py:267-279` |
| 5 — Maior fim conservador | Não | Decisão expressa D1 do brief, selada por T1c. `app/ponto/tests/test_abandono_nucleo.py:313-318` |

O saldo segue o destino previsto no PRINCIPIO. O pouso depende da cura do bloqueio atual e dos demais portões já estabelecidos. `CLAUDE.md:168-174` [nao verificado]

Relatório exclusivamente por leitura. Confirmação independente do hash, execução de testes e alterações efetivas em produção [nao verificado]. [nao verificado]

## 20/12 14:41 · sessao 00273a024d09 · Q-VIVAS-LEITORES-SEM-JUIZ · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code encaminhar a incompatibilidade D5 e certificar os REDs | onde: app/chamados/services/carga_pergunta_viva.py:143

## 1. Entrega

D1, D2, D3 e D8 implementadas nos quatro arquivos autorizados. D4 permanece bloqueada pela incompatibilidade prevista em D5.

A sintaxe Python dos quatro arquivos passou na compilação em memória. O `git diff --check` passou. Suíte, REDs executados e mutantes executados [nao verificado]. [nao verificado]

## 2. Conferência dos bloqueios

| Bloqueio | Constatação | Resultado da construção |
|---|---|---|
| 1 | A seleção inicial excluía conversas sem destino, apesar da âncora existente em `fio.py:117-118`. | Curado em `janela_colab.py:74-94`. |
| 2 | O caminho de correção perdia o parâmetro `hoje`. | Curado em `models.py:2700-2706`, `fio.py:226-237` e `janela_colab.py:103`. |
| 3 | A falta e a materialização ainda recorriam a consultas avulsas. | Confirmado em `juizes.py:1667-1687` e `escala/servico_jornada.py:349-351`. Parada D5. |

## 3. Impedimento de D5

A carga existente representa a tranca por `(colaborador_id, data_evento)`. O juiz avulso distingue dois significados de `data_evento`.

| Pergunta sem resposta e sem carimbo | C6 avulso | C6 com carga, estando o dia trancado |
|---|---|---|
| Pergunta de fato | Morta | Morta |
| Conversa do mesmo colaborador, na mesma data civil | Viva | Morta |

Fundamento:

- `app/chamados/models.py:3443-3452` grava a data civil da conversa.
- `app/chamados/juizes.py:346-350,1111-1114` exclui a conversa da tranca do dia de turno.
- `app/chamados/services/carga_pergunta_viva.py:88,143-144` consulta a mesma chave para ambas.
- `app/chamados/services/competencia_trancada.py:140-143` confirma expressamente a exclusão da conversa pela autoridade existente.

A retirada dessa chave da carga também alteraria o resultado da pergunta de fato. O selo existente `test_RED_tranca_nao_le_o_dia_civil_da_conversa`, em `app/chamados/tests/test_e1_v9.py:421`, já documenta essa distinção.

Há ainda o contrato de instante obrigatório da carga em `app/escala/servico_jornada.py:291-293` e `app/chamados/juizes.py:949-963`.

Conforme D5, a integração integral da carga, a comparação D6 e o novo teste D7(e) ficam pendentes. [nao verificado]

## 4. Decisões e implementação

| Decisão | Arquivo:linha | Estado |
|---|---|---|
| D1 | [janela_colab.py:84](app/chamados/services/janela_colab.py:84) | Perguntas agrupadas pela âncora canônica `chamado_que_lista`. |
| D2 | [janela_colab.py:74](app/chamados/services/janela_colab.py:74) | Exceção delimitada por `q_vivas` com destino explícito. |
| D3 | [models.py:2700](app/chamados/models.py:2700), [fio.py:226](app/chamados/services/fio.py:226) | Propagação de `hoje` até o C6 da correção. |
| D4 | `janela_colab.py:86-103` | Perguntas, decisões e tranca compartilhadas. Carga integral bloqueada. |
| D5 | `carga_pergunta_viva.py:143-144` | Parada aplicada. | [nao verificado]
| D6 | `carga_pergunta_viva.py:143-144` | Pendente pelo impedimento demonstrado. |
| D7 | [test_c1_janela_colab.py:230](app/chamados/tests/test_c1_janela_colab.py:230) | Casos (a) a (d) escritos. Caso (e) pendente. |
| D8 | [janela_colab.py:1](app/chamados/services/janela_colab.py:1) | Docstring corrigido. |

## 5. Testes e motivo do RED [nao verificado]

Todos em `app/chamados/tests/test_c1_janela_colab.py`.

| Linha | Regra provada |
|---|---|
| 49 | Janela conforme configuração da empresa. |
| 58 | Chamado antigo sem candidata fica fora. |
| 67 | Arquivado dentro da janela fica fora. |
| 74 | Isolamento por colaborador. |
| 126 | Encerrado com pergunta morta vai para Arquivados. |
| 139 | Pergunta viva preserva a inclusão e recebe `hoje`. |
| 151 | Chamado antigo aberto permanece. |
| 158 | Correção disponível, limite de reaberturas, eleição e universo da disputa. |
| 188 | Chamado dentro da janela dispensa o C6. |
| 196 | Igualdade de consultas nos lotes existentes de dois e dez chamados. |
| **262** | **D7(a).** Conversa viva do container preserva o chamado fechado. |
| **272** | **D7(b).** Conversa morta, com disputa fechada, deixa o chamado sair. |
| **292** | **D7(c).** Conversa sem destino, sozinha, não cria uma candidata. |
| **306** | **D7(d).** Correção varia com o `hoje` recebido. |

O teste D7(a) percorre `acao_reabrir_disputa_admin`, com a recusa real da reabertura por premissa regularizada, e confere a conversa criada no cartão. Também verifica a inclusão com o limite de correções esgotado. Na base, a primeira inclusão da linha 266 falha porque a conversa não participa da triagem e impede a correção. [nao verificado]

O D7(d) congela o relógio em 20/12/2026 e passa 20/01/2027 ao seletor. A asserção da linha 333 deve falhar na base porque o caminho da correção volta a julgar pela data do relógio.

Esses são os motivos esperados por inspeção. A execução permanece [nao verificado].

## 6. Mutantes propostos

As referências de testes abaixo são de `test_c1_janela_colab.py`. Todas as mordidas são esperadas por inspeção [nao verificado]. [nao verificado]

| Arquivo e linha | Troca literal | Teste que deve matar | [nao verificado]
|---|---|---|
| `janela_colab.py:79` | `if status in ENCERRADOS:` → `if False:` | 126 |
| `janela_colab.py:94` | `if fio_vivo(ps, hoje=hoje)` → `if False` | 139 |
| `janela_colab.py:79` | `if status in ENCERRADOS:` → `if True:` | 151 |
| `janela_colab.py:103` | `d.permite_correcao_no_cartao(por_chamado[pk], hoje=hoje)` → `False` | 158 |
| `janela_colab.py:103` | A mesma chamada → `True` | 172 |
| `janela_colab.py:74` | `chamados.exclude(janela).filter` → `chamados.filter` | 188 |
| `janela_colab.py:90` | Remover `.prefetch_related('decisoes')` | 228 |
| `janela_colab.py:94` | `fio_vivo(ps, hoje=hoje)` → `fio_vivo(ps)` | 149 |
| `janela_colab.py:100` | `disputas_do_chamado_em_lote(sem_acao, abertas_por_container=abertas_por_container)` → `{pk: por_chamado[pk][0].disputa for pk in sem_acao}` | 176 |
| `janela_colab.py:86` | `list(perguntas.filter(` → `list(perguntas.filter(PerguntaDisputa.q_vivas(),` | 186 |
| `janela_colab.py:88` | `Q(chamado_destino__isnull=True, disputa__chamado_id__in=encerrados)` → `Q(pk__in=[])` | 269 |
| `janela_colab.py:94` | `if fio_vivo(ps, hoje=hoje)` → `if fio_vivo(ps, hoje=hoje) or any(p.conversa for p in ps)` | 289 |
| `janela_colab.py:103` | Remover `, hoje=hoje` | 333 |
| `models.py:2706` | Remover `, hoje=hoje` da chamada de `aguarda_o_colaborador` | 333 |
| `fio.py:237` | Remover `, hoje=hoje` da chamada de `fio_vivo` | 333 |

**Mutante da ampliação indevida de candidatas, D2.** Em `janela_colab.py:74-75`, substituir

```python
candidatas = chamados.exclude(janela).filter(pk__in=perguntas.filter(
    PerguntaDisputa.q_vivas()).values('chamado_destino_id'))
```

por

```python
candidatas = chamados.exclude(janela).filter(
    Q(pk__in=perguntas.filter(PerguntaDisputa.q_vivas()).values('chamado_destino_id')) |
    Q(pk__in=perguntas.filter(
        PerguntaDisputa.q_vivas(), chamado_destino__isnull=True
    ).values('disputa__chamado_id')))
```

Deve morrer na asserção da linha 303.

## 7. Contagem de consultas

Estimativa estática, com empresa carregada, competência única sem tranca e uma avaliação do queryset devolvido.

| Caso | Consultas esperadas |
|---|---:|
| Nenhuma candidata | 2 |
| Candidatas somente em chamados não encerrados | 2 |
| Encerrado com pergunta viva, degrau barato | 5 |
| Encerrado morto, disputa fechada | 7 |
| Encerrado corrigível por disputa própria | 6 |
| D7(a), conversa viva | 5 |
| D7(b), conversa morta e disputa fechada | 7 |
| D7(c), sem candidata explícita | 2 |
| D7(d), janeiro | 6 |
| Lote existente de dois chamados | 7 |
| Lote existente de dez chamados | 7 |

Fundamento em `janela_colab.py:74-105`, `juizes.py:1197-1218`, `fio.py:140-182` e `models.py:5038`. Uma FK de empresa fria pode acrescentar uma consulta.

No caso pendente D7(e), permanece o custo avulso da falta. Dois versus dez chamados, todos alcançando esse degrau, implicam pelo menos duas versus dez consultas de ausência, além das consultas de vínculo e turnos. `escala/servico_jornada.py:349-405`.

Contagens executadas e custo das rotas completas [nao verificado].

## 8. Leitores

| Leitor | Efeito |
|---|---|
| `api/views.py:995` | Recebe o seletor com a proteção da conversa ancorada. |
| `fio.py:462` | Preserva na lista do colaborador o chamado do contraexemplo. |
| `views.py:233-240` | Preserva a porta de resposta no detalhe. |
| `views_arquivar.py:207-209` | Arquivados continua sendo o complemento da lista. |
| `auditar_invariantes_chamados.py:527-548` | Conserva a exigência de destino explícito para o I6. |
| `relatorios_disputa.py:28` | Continua usando o parâmetro temporal padrão. |
| `fio.py:602` | Continua usando o parâmetro temporal padrão. |
| `api/views.py:2461` | Lê `consulta_do_app`, conforme a correção do docstring. |

Ocorrência dos contraexemplos na produção e impacto quantitativo [nao verificado].

`LEI-AKITA: origem=app/chamados/services/janela_colab.py:74, testemunha=chamados.juizes.pergunta_viva, RED=app/chamados/tests/test_c1_janela_colab.py:262, quem-mais-le=api/views.py, services/fio.py, views.py, views_arquivar.py, auditar_invariantes_chamados.py e relatorios_disputa.py, juizes novos=0, padrao=juiz unico`

A certificação do Code e do opus permanece pendente.

## 20/12 14:40 · sessao f51cffe932ba · - · - · origem=Ronald (tmux)

**A janela concorrente continua aberta na main.** A emissão toma Colaborador antes de agregar a disputa e gerar perguntas, mas a criação da Batida não toma essa trava antes do INSERT. Uma releitura imediatamente anterior à pergunta apenas reduz a janela. `app/chamados/services/disputa_emissao.py:704-775`, `app/ponto/registro_batida.py:222-229`.

A cura preventiva precisa passar o envelope corrente às duas vias da emissão. `perguntar_entradas_pendentes` atualmente recolhe PKs do contexto agregado, inclusive antigos, converte-os em dias, consulta `classificar_falta` e gera perguntas. `gerar_perguntas_disputa` já aceita envelope transitório. A prevenção deve preservar a distinção entre a entrada denunciada e outros fatos legítimos do mesmo motivo e dia. `app/chamados/services/disputa_emissao.py:261-306`, `:310-326`, `:358-457`.

O registro de chão dispara a reavaliação depois dos receivers do núcleo e cartório. Ela tenta absolvição pela célula, reata órfãs e retrata chamados de premissa morta. Contudo, a absolvição faz uma consulta de existência antes de adquirir Colaborador. Uma pergunta ainda não nascida pode escapar dessa passada. `app/ponto/signals.py:245-257`, `app/chamados/reconciliador.py:726-738`, `:1848-1878`.

O evento da célula também encerra órfãs pelo próprio marco, C6 e teto temporal. Sem célula, o juiz da lâmpada devolve `None`. A via `sem_turno_aberto` exige que a pergunta já esteja morta pelo C6. A cobertura automática universal da corrida e do passivo sem célula permanece [nao verificado]. `app/chamados/reconciliador.py:343-419`, `:1372-1418`, `:1426-1436`, `:1456-1512`, `app/chamados/juizes.py:1004-1033`, `:1650-1679`.

REDs para a construção, ainda sem execução [nao verificado]:

| Caso | Resultado exigido |
|---|---|
| Par noturno | A entrada fechada pela autoridade histórica não gera cobrança de órfão. `CLAUDE.md:133-140` |
| Duas entradas no dia | A fechada não suprime B legitimamente aberta. `app/ponto/utils_turno_orfao.py:31-42` |
| Saída antes do nascimento | Pausar emissão após leitura, confirmar saída em outra conexão, exigir prevenção ou convergência pela porta existente. A garantia integral está [nao verificado]. `app/ponto/registro_batida.py:222-229`, `app/chamados/reconciliador.py:726-738` |
| Saída depois do nascimento | Exigir reavaliação pela ata e decisão correspondente da autoridade. `app/ponto/signals.py:245-257`, `app/chamados/reconciliador.py:1372-1418` |
| Entrada retratada | Excluir do universo de apuração. `CLAUDE.md:133-140` |
| Pergunta sem célula | Preservar pergunta cuja premissa particular segue sem testemunha e encaminhar passivo identificado ao DP. `app/chamados/juizes.py:1004-1033`, `:1678-1679` |
| Competência exportada | Comparar pergunta, disputa, chamado, célula e decisões antes/depois. A tranca retira vitalidade pela leitura, sem absolver ou plantar batida. `app/chamados/juizes.py:1599-1613`, `CLAUDE.md:162-172` |

Leitura integralmente sem escrita, dentro da quota de 19 comandos.

## 20/12 14:40 · sessao e57208d0b439 · O38 · leitura · origem=Code

RESUMO: continuar | proximo: medir o impacto por classe e corrigir o resultado por pergunta relida | onde: app/chamados/views_cobrar.py:211

## 1. B1 e B2 — procedem?

### B1 — CONFIRMADO

O inline conta iterações bem-sucedidas, embora uma iteração possa validar duas perguntas.

- O emissor produz as duas metades do intervalo. `app/chamados/services/disputa_emissao.py:1287–1307`.
- A primeira validação carimba a irmã e exige que ambas sejam materializadas antes de concluir o savepoint. `app/chamados/services/validacao.py:684–689`.
- O inline incrementa a contagem uma vez. Quando chega à segunda metade, o C6 já a considera morta e o inline pula a iteração. `app/chamados/views_cobrar.py:230–235`, `app/chamados/juizes.py:1603–1606`.

Resultado demonstrável pelo código.

| Testemunha | Quantidade |
|---|---:|
| Perguntas validadas | 2 |
| Batidas criadas no contraexemplo | 2 |
| `validadas` no JSON | 1 |
| `pendentes` no JSON | 0 |

`app/chamados/tests/test_bug_par_projetado.py:108–117`, `app/chamados/views_cobrar.py:234–244`.

O defeito demonstrado está na resposta. As duas validações e as duas batidas são sustentadas pelos escritores existentes. `app/chamados/services/validacao.py:684–689`.

Também procede o subcaso concorrente. Uma validação contabilizada pode ser desfeita entre iterações, enquanto `pendentes` é calculado posteriormente. A resposta passa a reunir estados de momentos diferentes. `app/chamados/views_cobrar.py:221–242`, `app/chamados/services/disputa_emissao.py:1801`.

### B2 — CONFIRMADO

O materializador percorre as irmãs validadas e ainda não materializadas a cada chamada. A mesma irmã recusada pode, portanto, retornar nas duas validações principais. `app/chamados/services/materializacao.py:2401–2409`, `app/chamados/services/materializacao.py:2493–2521`.

A casca concatena o aviso das irmãs à mensagem própria de cada principal. O JavaScript deduplica a frase inteira, conservando frases diferentes que contêm o mesmo aviso. `app/chamados/services/acoes_disputa.py:52–54`, `app/templates/chamados/partials/_lista_chamados.html:174–175`.

O erro demonstrado é de apresentação. A repetição do mesmo motivo de recusa não duplica sua gravação nem a ocorrência no fio, pois o escritor verifica se o motivo mudou. `app/chamados/services/materializacao.py:1926–1940`.

Ocorrências concretas de B1 e B2 em produção e eventuais consequências financeiras indiretas [nao verificado].

## 2. Comparação com a base e bloqueio do pouso [nao verificado]

A main e a base `afcf9e23b0fead32de0f988c0e1dfd233012b2e2` não estão disponíveis para comparação Git nesta cópia. A atribuição exata do nascimento de cada defeito à O38 fica [nao verificado].

| Achado | Comparação possível | Decisão pelo PRINCÍPIO |
|---|---|---|
| B1 | A dz2 já contabilizava por resultado de cada ação. A dz4 passou a ler a validação composta, conservando a unidade errada da contagem. | **Bloqueia.** Contagem incorreta no caminho da própria entrega. | [nao verificado]
| B2 | A dz2 omitia o aviso no sucesso. A dz4 passou a mostrá-lo, podendo repeti-lo. O comportamento anterior à obra permanece [nao verificado]. | **Bloqueia.** Apresentação incorreta no caminho da própria entrega. | [nao verificado]

Anexo x_2, seção 6, e `app/chamados/views_cobrar.py:230–244`, `app/templates/chamados/partials/_lista_chamados.html:168–177`.

A O38 é **VALIDACAO-QUE-NAO-GRAVA-DIZ-O-MOTIVO**. Sua entrega inclui motivo verdadeiro e unificação dos toasts com contagem. `app/docs/BACKLOG.md:1499`.

Mesmo que a main tenha os mesmos defeitos, ambos permanecem bloqueantes pelo bug provado no caminho da fatia e pela entrega obrigatória incompleta. Essas são condições expressas do PRINCÍPIO, além da regressão criada pela volta. A dúvida também bloqueia. `CLAUDE.md:162–167`.

## 3. QUANTO AFETA

O impacto depende das situações alcançáveis pelas funções reais. `app/docs/CORTES.md:736,743`.

| Classe | Contagem de leitura necessária |
|---|---|
| B1 — Par | Colaboradores, competências e pares de perguntas vivas respondidas para os quais `par_do_intervalo` admite a validação conjunta. Medir a diferença entre perguntas validadas e perguntas contabilizadas. |
| B1 — Concorrência | Perguntas inicialmente contabilizadas cuja validação vigente mudou antes da resposta final. |
| B2 — Aviso | Disputas com múltiplas validações no mesmo clique e uma mesma irmã validada, não materializada, sujeita à recusa repetida. Contar avisos excedentes por PK dona da recusa. |

Fontes das condições de seleção e pertencimento às classes — `app/chamados/services/materializacao.py:186–252,2401–2409`, `app/chamados/views_cobrar.py:179–244`, `app/chamados/services/validacao.py:126–141`.

A medida deve apresentar colaboradores distintos, dias e minutos por competência e por causa, conferindo os falsos positivos e negativos no universo da competência e na anterior. `app/docs/CORTES.md:736,743`.

O efeito direto demonstrado desses dois erros de apresentação sobre os minutos gravados é zero. O número de colaboradores afetados, a frequência dos cliques, as corridas efetivamente ocorridas e o impacto indireto estão [nao verificado].

O censo histórico de 105 perguntas, das quais 52 eram alvo do materializador e 53 estavam fora do alvo, não mede esses dois contraexemplos. `app/docs/BACKLOG.md:1499`.

**Não há prova de estar abaixo do limite de dez colaboradores.** A aplicação desse limite permanece [nao verificado]. `CLAUDE.md:233–238`, `app/docs/CORTES.md:736`.

## 4. Mesma classe dos bloqueios da dz2?

**Sim, para ambos.**

| Dz4 | Dz2 | Classe comum |
|---|---|---|
| B1 — «O inline deixa de contar uma metade do intervalo validada» | B2 — «O inline conta uma validação efetiva como pendente» | Contagem da resposta divergente da validação efetivamente vigente. |
| B2 — «A mesma irmã recusada pode aparecer duas vezes no aviso» | B3 — «A interface inline perdeu o aviso da irmã recusada» | Perda de fidelidade na apresentação do resultado das irmãs. |

Trechos dos anexos x_1, seção 1, e x_2, seção 6. A correspondência está em `app/chamados/views_cobrar.py:230–244` e `app/templates/chamados/partials/_lista_chamados.html:168–177`.

O subcaso concorrente do novo B1 também pertence à classe do B1 da dz2 — «O fallback pode afirmar uma validação que já foi desfeita». A correção passou a existir dentro do serviço individual, mas a agregação ainda reúne leituras de instantes distintos. Anexo x_2, seção 3, `app/chamados/services/validacao.py:883–892`, `app/chamados/views_cobrar.py:221–244`.

Pela redação de PARADA 3, o arquivo do `onde` se repetiu, mas os bloqueios caíram de três para dois. O critério original de disparo pelo placar não se completou. `CLAUDE.md:212–218`. Repetição dos mesmos vermelhos na suíte inteira [nao verificado]. [nao verificado]

O corte **ENTRADA-E-LACO-POR-CLASSE-1912-1600** não foi localizado nesta cópia do CORTES.md. Sua redação e eventual alteração desse critério estão [nao verificado].

## 5. Caminho — CONTINUAR

**DECIDIDO PELA LEI — PRINCÍPIO 7b e MENOS-E-MAIS: continuar | contestável**, condicionado à medida de impacto e à conferência do caso de origem antes de abrir outra volta. `CLAUDE.md:162–180`, `app/docs/CORTES.md:736,747`.

- **Contra reduzir:** retirar a correção da contagem e dos avisos compromete a entrega expressa da O38. O limite que autorizaria redução a aviso ou lista ao DP permanece sem medida. `app/docs/BACKLOG.md:1499`, `CLAUDE.md:235–238`.
- **Contra redesenhar:** já existem o mapa de desfechos por PK, a leitura composta e o identificador do dono do erro. O defeito está em como essas testemunhas são consumidas. `app/chamados/services/validacao.py:126–141,882–884`, `app/chamados/models.py:5150–5163`.
- **Contra continuar:** a repetição da classe mostra que as correções individuais deixaram aberta a agregação. Outra volta restrita aos dois exemplos do inline deixaria os consumidores irmãos expostos. `app/chamados/views_cobrar.py:211–244`, `app/chamados/services/validacao.py:1232–1283`.

A O38 também exige reconferir o caso original da pergunta 25092, com competência trancada e aberta, examinando a mensagem, o carimbo e a Batida. A execução dessa sonda na dz4 está [nao verificado]. `app/docs/BACKLOG.md:1499`, `app/docs/CORTES.md:747`.

## 6. Menor conjunto de mudanças

### Correção comum na origem

| Sítio | Mudança proposta |
|---|---|
| `app/chamados/services/validacao.py:684–706,882–970` | Preservar, no retorno, o mapa de desfechos por PK já recolhido; incluir a validação indireta do par e distinguir o que ficou por outro ato. |
| `app/chamados/services/validacao.py:126–141,973–988` | Reunir recusas pelo dono identificado por `dono_do_erro`. Apresentar as causas próprias de cada irmã uma vez, conservando erros sem dono. |
| `app/chamados/services/acoes_disputa.py:34–54` | Entregar separadamente mensagem própria e avisos identificados por pergunta. Preservar os retornos HTTP do detalhe e do fio. |
| `app/chamados/views_cobrar.py:144–148,211–244` | Conservar as PKs da seleção inicial e os desfechos recolhidos. Ao fim, reler o conjunto sob a trava existente e calcular a contagem pela validação composta vigente de cada pergunta. Recalcular pendências pela C6 e L-130 na mesma leitura final. |
| `app/chamados/services/validacao.py:1230–1283` | Aplicar a mesma unidade ao lote, respeitando sua seleção por classe A e as reconferências sob trava. |
| `app/templates/chamados/partials/_lista_chamados.html:168–177` | Consumir os avisos já consolidados por pergunta. |

A contagem final precisa distinguir a validação que permaneceu da validação desfeita ou realizada por outro ato. Uma pergunta validada sem plantio pode legitimamente aparecer em `validadas` e `nao_gravados`, mas sua validação vigente a retira de `pendentes`. `app/chamados/models.py:5150–5163`, `app/chamados/juizes.py:1603–1606`, `app/chamados/services/validacao.py:928–934`.

Essa correção cabe nas autoridades existentes, conforme L-130 e MENOS-E-MAIS. `app/docs/LEIS.md:153`, `CLAUDE.md:175–180`.

### Outros casos encontrados da mesma classe

| Porta | Achado |
|---|---|
| Inline | A reabertura entre iterações pode tornar inconsistente a contagem acumulada. `app/chamados/views_cobrar.py:221–242`. |
| Lote | Uma irmã selecionada e validada indiretamente pode aparecer como recusada por «Ja validada», enquanto somente a primeira metade entra na contagem. A execução com as duas referências efetivamente elegíveis à classe A está [nao verificado]. `app/chamados/services/validacao.py:1256–1281,1383–1401`. |
| Lote | A recusa da irmã desaparece do resultado quando a principal cria batida. O teste existente comprova a recusa e espera as duas listas vazias. `app/chamados/tests/test_validar_diz_o_desfecho.py:202–213`. |
| Lote | Quando várias principais recebem mensagens compostas, a mesma irmã pode constar de vários motivos. `app/chamados/services/validacao.py:1275–1281`, `app/chamados/services/acoes_disputa.py:52–54`. |
| Detalhe e fio | Os ramos `nao_gravou` e `ok=False` deixam de apresentar irmãs presentes no retorno. `app/chamados/services/acoes_disputa.py:47–54`, `app/chamados/services/validacao.py:889–891,928–934`. |
| Todas as cascas | `aviso_das_irmas` reúne os IDs de todas as recusadas, mas traduz exclusivamente `irmas[0]`. Irmãs com causas distintas podem receber uma explicação comum incorreta. `app/chamados/services/validacao.py:978–988`. |

### Outros leitores a preservar ou adaptar

- Detalhe e fio/modal. `app/chamados/views.py:534`, `app/chamados/services/fio.py:891`.
- Lote JSON, preview e Copiloto. `app/chamados/views_cobrar.py:291–297,417–421`, `app/templates/chamados/partials/_lote_preview.html:6–9`, `app/templates/core/_copiloto.html:254–256`.
- Resposta e trilha do lote pela IA. `app/core/views_ia.py:181–203`.
- Correção administrativa, declaração de texto, grade, API de foto e comando de classe A, consumidores diretos de `validar_pergunta`. `app/chamados/services/acoes_disputa.py:458`, `app/chamados/services/declaracao_texto.py:747`, `app/ponto/services/veredito_celula.py:310`, `app/api/foto_recebida.py:96`, `app/chamados/management/commands/validar_classe_a.py:132`.

### REDs que devem morder a dz4

1. **Par pelo POST inline:** aproveitar o cenário existente do intervalo, exigindo duas validações, duas batidas, `validadas=2` e `pendentes=0`. A contagem atual devolve um. `app/chamados/tests/test_bug_par_projetado.py:138–153`, `app/chamados/views_cobrar.py:230–235`.
2. **Par pelo lote:** demonstrar as duas referências em classe A antes do POST e exigir duas validações, sem recusa indevida da segunda. `app/chamados/services/validacao.py:1256–1281`.
3. **Aviso repetido:** ampliar o teste existente para duas principais aceitas e uma mesma irmã recusada. Exigir uma ocorrência da PK e da causa no recibo e no toast executado pelo JavaScript real. `app/chamados/tests/test_validar_diz_o_desfecho.py:330–381`.
4. **Reabertura entre itens:** exigir que a pergunta cuja validação foi desfeita saia de `validadas` e de `nao_gravados`, acompanhando sua situação final pelo C6 e L-130. `app/chamados/views_cobrar.py:221–244`.
5. **Recusas com causas diferentes:** exigir a causa correspondente a cada irmã e sua apresentação quando a principal grava ou recusa, também no lote. `app/chamados/services/validacao.py:973–988`, `app/chamados/tests/test_validar_diz_o_desfecho.py:202–213`.

São REDs propostos para os contraexemplos demonstrados. Execução e resultado efetivo [nao verificado].

## 7. Filas N1 a N4

| Fila | Obrigatoriedade antes do pouso | [nao verificado]
|---|---|
| **N1 — Frase da reprovação** | **Resolver a dúvida.** A frase afirma criação desfeita mesmo quando houve reaproveitamento. Além do aviso, pode persistir como `recusa_motivo`. O RED força a reprovação do juiz, e a produção natural desse estado está [nao verificado]. `app/chamados/services/materializacao.py:609–610,2226,2287–2288`, `app/chamados/tests/test_validar_diz_o_desfecho.py:383–402`. |
| **N2 — Selo com lacuna** | O código vigente lê corretamente a composta. O fechamento dessa lacuna de cobertura não é bloqueio autônomo demonstrado. A correção de B1 deve conservar essa leitura. `app/chamados/views_cobrar.py:144–148`, `app/chamados/tests/test_contract_leitores_vitalidade.py:300–301,366–368`, `app/chamados/tests/test_e4c_f5_selo_catraca.py:17–29`. |
| **N3 — Deploy** | **Resolver a dúvida.** A página previamente carregada conserva seu handler, e a página nova pode receber um recibo antigo sem `desfecho`. A coexistência efetiva durante o deploy está [nao verificado]. `app/templates/chamados/partials/_lista_chamados.html:149,168–177`, `app/docs/LEIS.md:135`. |
| **N4 — Dublês** | Limitação de cobertura. Nenhum defeito adicional de produção foi demonstrado por esses dublês. `app/chamados/tests/test_dia_batida_c1.py:317–351`, `app/chamados/tests/test_e4_backfill_porta_c3.py:661–667`. |

N1 e N3 exigem esclarecer a alcançabilidade e a consequência para a entrega antes do pouso. A classificação como fila, por si só, não afasta a regra de bloqueio na dúvida. `CLAUDE.md:162–170`. [nao verificado]

**Conclusão:** os dois bloqueios procedem e repetem classes já encontradas na dz2. A correção deve alcançar a unidade de contagem e apresentação nas portas irmãs, aproveitando as autoridades existentes. A decisão de nova volta depende da medida por classe e da conferência do caso original. `CLAUDE.md:162–180`, `app/docs/CORTES.md:736,743,747`, `app/docs/BACKLOG.md:1499`.

## 20/12 14:40 · sessao f39bd047ad6e · - · - · origem=Ronald (tmux)

**MAPA e censo da main**

- Detector compartilhado, utilizado pelas duas APIs, deriva as entradas abertas com `parear_turnos(batidas_apuraveis(colaborador))`, sem alimentação histórica de marcos. O detector transforma essa lista em `orfao_14h`, levando os PKs e o dia atribuído à entrada. `app/ponto/utils_turno_orfao.py:19-64`, `app/chamados/detector_anomalias.py:29-53`, `app/api/views.py:440`, `app/api/views_core.py:424`.
- A autoridade histórica é `turnos_do_colab(colab, None, None, ate=agora)`, que alimenta o pareamento com papel da ata, vínculos históricos, DNA e marcas apuráveis. `app/ponto/turnos.py:1864-1963`.
- As APIs também emitem `orfao_14h` nas hipóteses de saída sem entrada e entrada consecutiva, utilizando `turno_aberto_de` e `motivo_da_lei`. A última hipótese fornece `entrada_id`. Cada hipótese precisa preservar sua identidade. `app/api/views.py:608-650`, `app/api/views_core.py:597-639`.
- A web deriva a lista histórica pelo pareador cru com marcos do vínculo de hoje, produzindo sinal, chamado e push de entrada bloqueada por turno aberto. O ramo de saída sem entrada utiliza a autoridade `turno_aberto_de` e emite `saida_sem_entrada`. `app/ponto/services/triagem_batida.py:135-204`, `:643-672`, `:739-754`, `app/ponto/views.py:294-333`.
- A emissão agrega a disputa e chama `gerar_perguntas_disputa` com envelope transitório do ato. A emissão adicional `perguntar_entradas_pendentes` consulta o contexto persistido, resolve dia pelos PKs e pergunta a `classificar_falta`. A prevenção precisa alcançar ambas. `app/chamados/services/disputa_emissao.py:261-308`, `:310-327`, `:707-783`.
- A fábrica da célula emite pela ata, com envelope contendo o dia. O repasse de chamados tem sua própria guarda histórica de par noturno e delega ao classificador da jornada. Essas origens também compartilham o motivo. `app/chamados/services/fabrica_da_celula.py:139-176`, `app/chamados/services/disputa_emissao.py:786-812`, `:850-951`.

**Contexto**

Os três métodos do anexo existem na main. `app/chamados/models.py:2422,2577,2610`.

- `renovar_contexto` no alerta diário. `app/ponto/management/commands/alertar_disputas_pendentes.py:48`.
- `anotar_contexto` na escalada e correção web. `app/ponto/management/commands/escalonar_chamados_supervisao.py:158`, `app/chamados/views.py:1394`.
- `aparar_motivo_respondido` na recepção da foto. `app/api/foto_recebida.py:127`.

Retirada da dependência do novo contexto elimina a necessidade desses escritores para a cura específica A. Integridade concorrente geral do contexto e impacto independente [nao verificado].

**Limite da prova**

Censo literal de `orfao_14h` fornecido ao coordenador. Fechamento de todos os usos indiretos pelos mapas e famílias [nao verificado]. Duas janelas de leitura excederam inadvertidamente o limite de 120 linhas. Nenhum arquivo foi escrito.

## 20/12 14:40 · sessao 93e4b7a9ee01 · - · - · origem=Ronald (tmux)

**Passivo.** Perguntas com célula e lâmpada acesa têm a porta `encerrar_orfas_pela_lampada`, condicionada à vitalidade, ausência de resposta e encerramento temporal do dia. Sem célula, o juiz devolve `None`. A porta C1 também exige que o juiz já considere a pergunta morta. A retirada automática das perguntas sem célula vivas permanece [nao verificado]. `app/chamados/reconciliador.py:343-418`, `:1372-1500`, `app/chamados/juizes.py:1004-1023`.

O escopo registrado exige prevenir a emissão falsa. Para o passivo residual, a lista nominal ao DP é compatível com a ENTRADA-DE-OBRA e a MENOS-E-MAIS. `app/docs/BACKLOG.md:3448`, `CLAUDE.md:175-181`, `:233-238`.

**Travas.** A inversão existe na main. A declaração adquire Colaborador, a lavra mensal concorrente adquire Empresa e espera Colaborador, a declaração escreve a folga e alcança a regeneração, que solicita Empresa quando encontra cobrança viva. Forma-se o ciclo. `app/chamados/services/validacao.py:756-760`, `app/ponto/services/declarar_dia.py:188-209`, `app/ponto/services/fechamento.py:2311-2329`, `app/escala/folgas.py:353-359`, `app/ponto/portas/celula.py:267-279`.

No redesenho exclusivamente preventivo, a inversão segue como achado estrutural independente, sujeito à medição e ao critério de entrada de obra. Ocorrência efetiva e impacto em produção [nao verificado]. `CLAUDE.md:159-173`, `:233-238`.

## 20/12 14:39 · sessao bc66d81a1566 · DIA-DA-BATIDA-JUIZ-UNICO · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: corrigir a leitura da auditoria e repetir a sonda | onde: app/docs/CORTES.md:744

## 1. A sonda rodou completa? [nao verificado]

**Não.** A saída fornecida registra:

- `completa=0`, `interrupcao=2`, duração de 11,52 segundos.
- 2.999 erros na etapa `auditoria`.
- `cobertura_colabs_por_etapa={}`, sem comprovação de cobertura dos 1.016 colaboradores.
- Todos os erros agrupados na chave `0`, sem atribuição individual demonstrada.

Fonte: `envelope:3` (linha JSON do DADO RASPADO).

A causa dos erros e o significado específico da interrupção permanecem [nao verificado].

**Nenhum acumulador zerado permite concluir ausência de impacto produtivo.** O corte exige impacto efetivamente medido. `app/docs/CORTES.md:744`.

## 2. Impacto por competência

Cada célula apresenta **colaboradores / dias / minutos previstos / registros sem dia forte**. NV significa [nao verificado].

| Item | 10/2026 | 11/2026 | 12/2026 |
|---|---|---|---|
| D1 | NV/NV/NV/NV | NV/NV/NV/NV | NV/NV/NV/NV |
| D2 | NV/NV/NV/NV | NV/NV/NV/NV | NV/NV/NV/NV |
| D3 | NV/NV/NV/NV | NV/NV/NV/NV | NV/NV/NV/NV |
| D4 | NV/NV/NV/NV | NV/NV/NV/NV | NV/NV/NV/NV |
| D5 | 0 efeito direto | 0 efeito direto | 0 efeito direto |
| D6 | NV/NV/NV/NV | NV/NV/NV/NV | NV/NV/NV/NV |
| D7 | NV/NV/NV/NV | NV/NV/NV/NV | NV/NV/NV/NV |

Fonte: `envelope:3`, campos `medidas`, `completa` e `cobertura_colabs_por_etapa`. D5 corresponde à correção da prova de teste descrita no anexo. [nao verificado]

### Universo potencial efetivamente informado

| Universo | 10/2026 | 11/2026 | 12/2026 |
|---|---:|---:|---:|
| Colaboradores existentes | 1.016 | 1.016 | 1.016 |
| Colaborador-dias calendário | 30.480 | 31.496 | 30.480 |
| D4 — flag incompleta com login | 12 | 12 | 12 |
| D4 — colaborador-dias da coorte | 360 | 372 | 360 |

Fonte: `envelope:3`, campo `universo_limite_superior`.

### Efeito real e exposição

| Item | Efeito a medir | Universo exposto |
|---|---|---|
| D1 | Atos parciais persistidos [nao verificado] | Células, atos auditados e viradas com guarda mista. `app/ponto/services/veredito_celula.py:478-535` |
| D2 | Push enviado para chamado desfeito [nao verificado] | Chamados persistidos. `app/ponto/management/commands/detectar_ausencias.py:749-799` |
| D3 | Avisos indevidos efetivamente enviados [nao verificado] | Disputas, perguntas e órfãos regularizáveis. `app/chamados/services/disputa_emissao.py:1457-1459,2054-2086` |
| D4 | Instância alterada sobrevivendo ao rollback [nao verificado] | Os 12 colaboradores elegíveis ao sinal. `app/colaboradores/signals.py:86-102` |
| D5 | Zero efeito produtivo direto | Prova do produtor real. `app/chamados/services/fabrica_da_celula.py:180-222` |
| D6 | Mudança concreta de veto ou resposta F6 [nao verificado] | Acervo de perguntas de hora, especialmente sem dia forte. `app/chamados/services/materializacao.py:913-934` |
| D7 | Mudança de resposta do reconciliador [nao verificado] | Turnos abertos e dias submetidos ao veto posicional. `app/chamados/reconciliador.py:84-116` |

Exportações comprovadamente erradas e minutos efetivamente corrigidos permanecem [nao verificado] nas três competências. Os minutos previstos representam jornada prevista. `app/escala/utils.py:2395`.

## 3. Decisão por item

| Item | Destino |
|---|---|
| D1 | **Pendente da medida.** Preservar a atomicidade prometida pela jan3 enquanto ela integrar o contrato. `app/ponto/services/veredito_celula.py:490-535` |
| D2 | **Condição da jan3.** Impedir push de ato desfeito pelo rollback ampliado. O passivo preexistente tem obra registrada. `app/docs/BACKLOG.md:2248` |
| D3 | **Condição da jan3.** Mesma proteção para WebPush e FCM. `app/chamados/services/disputa_emissao.py:2054-2086` |
| D4 | **Condição da jan3.** Restaurar a instância nos dois caminhos de rollback. `app/ponto/services/veredito_celula.py:511-522` |
| D5 | **Sai da jan4 como item de impacto.** Permanece como prova obrigatória da jan3. `app/chamados/services/fabrica_da_celula.py:180-222` |
| D6 | **Pendente da medida.** A prova do ramo novo por tentativa é condição da jan3. `app/chamados/services/materializacao.py:926-934` |
| D7 | **Conferência estrutural obrigatória** da baixa introduzida pela jan3. Impacto produtivo independente pendente. `app/docs/CORTES.md:780-784` |

D1 e D6 continuam sem decisão quantitativa. O corte de menos de 10 colaboradores exige também ausência de exportação errada, ainda [nao verificado]. `app/docs/CORTES.md:744`.

## 4. Escopo da jan4

**Nenhum item produtivo independente aprovado pelo corte até esta rodada.** O fechamento do escopo depende da repetição da sonda. `app/docs/CORTES.md:744`.

Condições da jan3, com RED e testes propostos: [nao verificado]

- **D1 —** primeiro marco grava, segundo é recusado. RED se sobreviver qualquer escrita do dia recusado. Testar também independência dos dias do lote, ampliando `app/ponto/tests/test_veredito_view.py:194`.
- **D2 —** chamado criado seguido de rollback externo. RED se a supervisão receber seu endereço. Testar rollback e commit efetivo. `app/ponto/management/commands/detectar_ausencias.py:790-799`.
- **D3 —** repasse seguido de rollback. RED se disparar qualquer transporte. Testar commit e preservação do silenciamento. `app/chamados/services/disputa_emissao.py:2042-2086`.
- **D4 —** materialização altera onboarding, depois sofre rollback. RED se banco e instância divergirem antes do próximo dia do lote. Testar ambos os retornos. `app/colaboradores/signals.py:86-102`, `app/ponto/services/veredito_celula.py:511-522`.
- **D5 —** produtor real em dia julgado. RED se o teste passar sem alcançar a fábrica. `app/chamados/services/fabrica_da_celula.py:180-222`.
- **D6 —** pergunta legada sem dia forte, tentativa noturna na borda da competência. RED se a testemunha divergir da guarda do escritor. Ampliar `app/chamados/tests/test_dia_batida_c1.py:407`.
- **D7 —** turno noturno atravessando meia-noite. RED se o coletor atribuir marca pelo dia civil e alterar indevidamente o veto. `app/ponto/propositor.py:341-369`.

### Catraca D7

A medida estrutural retornou **47 derivações, 9 pareadores e uma ocorrência no coletor alvo**. A baixa esperada é 47 → 46, mantendo os 9 pareadores e a identidade dos sítios restantes. Conferir pelo censo real e pelo selo `app/core/tests/test_medida_turno_do_par.py:518-548`. Resultado pós-jan3 [nao verificado].

### Espera da INTERVALO

Construção antecipada somente nos arquivos sem conflito com a INTERVALO. Os arquivos comuns e o pouso da DIA esperam seu pouso. A relação exata dos arquivos comuns permanece [nao verificado]. `app/docs/CORTES.md:845`.

**Fecho:** a rodada falhou antes de entregar a medida exigida. A decisão da jan4 permanece bloqueada. `app/docs/CORTES.md:744`.

## 20/12 14:37 · sessao 73cbf7ab3e61 · DIA-FILA-ABANDONO-COMPETENCIA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: proteger o intervalo efetivo da falta sem fim | onde: app/ponto/management/commands/marcar_abandono_provisorio.py:120

## 1. Ainda existe caminho que mexe em competência entregue?

**Sim. A falta com duração indeterminada escapa da guarda.** A proteção das faltas com intervalo fechado foi corrigida. `app/ponto/management/commands/marcar_abandono_provisorio.py:17-25,120-139`

### BLOQUEIO 1 — Falta sem fim que alcança competência entregue

O catálogo congelado declara `falta` com duração definida. Entretanto, o catálogo vigente lê o campo `fim` do cadastro, que pode receber `indeterminado` pela porta de edição de tipos de ausência. `app/ponto/catalogo/ausencias.py:88,240-251,430-435`, `app/ponto/views_tipos_ausencia.py:67-86`

**Reprodução estática pela porta real:**

1. Gravar `fim='indeterminado'` no tipo `falta`, utilizando o endpoint de cadastro existente. Esse valor é aceito e persistido. `app/ponto/urls.py:86`, `app/ponto/views_tipos_ausencia.py:76-86`, `app/ponto/services/ausencia.py:1989-2001`
2. Empresa com corte 21, competência 10 aberta e competência 11 entregue. Colaborador com turno aberto desde 19/10. Executar o comando em 24/10. O primeiro dia candidato será 20/10. `app/ponto/janelas.py:36-45`, `app/ponto/management/commands/marcar_abandono_provisorio.py:69-82,116-119`
3. Sem rejeitada anterior, `fim = dia`. K6 responde pela competência 10 e permite chamar `_garantir_ausencia`. `app/ponto/management/commands/marcar_abandono_provisorio.py:120-139`
4. A porta deriva `data_fim=None`, pois o tipo está no conjunto vigente de tipos em aberto. O modelo conserva esse fim nulo. `app/ponto/services/ausencia.py:245-257,428,626-630`, `app/ponto/models.py:917-923`
5. O juiz de cobertura reconhece essa ausência como vigente também em 21/10 e nos dias posteriores. A competência 11 entregue foi alcançada pela criação autorizada exclusivamente pela competência 10. `app/ponto/turnos.py:2599-2623,2922-2938`

**O mesmo escape acontece pela reabertura.** Havendo uma rejeitada sem fim em 20/10, o ajudante transforma o retorno `None` de `derivar_data_fim` em `data`. A porta reabre a linha, cujo intervalo continua indeterminado. `app/ponto/management/commands/marcar_abandono_provisorio.py:23-25`, `app/ponto/services/ausencia.py:576-577,1542-1557`

O sinal de salvamento também alcança os dias cobertos pela ausência e solicita seu julgamento. O efeito imediato comprovável pelo código é a alteração da cobertura da cobrança em competência entregue. Alteração monetária efetiva e presença dessa configuração na produção [nao verificado]. `app/ponto/signals.py:151-164,179-183`, `app/ponto/turnos.py:2599-2607`

O bloqueio é único, com duas manifestações, criação e reabertura. Ele resulta da redução de um intervalo indeterminado a um dia na guarda do comando. `app/ponto/management/commands/marcar_abandono_provisorio.py:24,120`

### Demais fronteiras

| Situação | Resultado |
|---|---|
| Corte personalizado da empresa | Respeitado pela autoridade da janela, inclusive na virada dezembro/janeiro. `app/ponto/janelas.py:22-75` |
| Virada durante a execução | O limite das datas candidatas usa o `hoje` capturado inicialmente. `app/ponto/management/commands/marcar_abandono_provisorio.py:41-43,116-119` |
| Período administrativamente reaberto, TXT vigente | K6 continua verdadeiro. `app/ponto/services/fechamento.py:1803-1823`, `app/folha/export.py:700-706` |
| TXT invalidado sem substituta | K6 responde falso. `app/folha/export.py:700-706` |
| TXT substituído por outro vigente | K6 responde pela versão mais recente. `app/folha/models.py:203-226` |
| Ausência viva sobreposta | A porta devolve a existente sem salvá-la nesse caminho. `app/ponto/services/ausencia.py:589-599` |
| Rejeitada com fim definido atravessando competências | Protegida quando qualquer competência do intervalo estiver entregue. `app/ponto/management/commands/marcar_abandono_provisorio.py:24-25,120-128` |
| Rejeitada sem fim, duração definida superior a um dia | Protegida pela derivação do fim. `app/ponto/services/ausencia.py:245-257`, `app/ponto/models.py:917-922` |
| Ausência indeterminada | Bloqueio 1. `app/ponto/turnos.py:2929-2930` |

## 2. O cache `entregues` pode envelhecer?

**A resposta de K6 está protegida contra os escritores regulares de TXT encontrados.**

- A geração pela tela trava a empresa antes de registrar a exportação. `app/folha/views.py:125-127,156-157,300-303`
- A regeneração trava a empresa antes de registrar a substituta e invalidar a anterior. `app/folha/management/commands/regerar_txt_dominio.py:64-75,123-129`
- A trava permanece durante a transação integral do comando. `app/folha/export.py:599-618`, `app/ponto/management/commands/marcar_abandono_provisorio.py:36-37`
- A edição do corte cadastral escreve a mesma linha de Empresa travada pelo comando. `app/colaboradores/views.py:575-578`, `app/colaboradores/services/estrutura.py:18-22`

A releitura do colaborador resolve o segundo bloqueio de x_8.

| Mudança entre seleção e trava | Resposta |
|---|---|
| Empresa nova fora do conjunto | Adia o colaborador e informa a mudança. `app/ponto/management/commands/marcar_abandono_provisorio.py:100-105` |
| Empresa nova já travada | Usa a empresa relida e seu corte. `app/ponto/management/commands/marcar_abandono_provisorio.py:93-97,121-125` |
| Colaborador deixa de ser elegível | Excluído pela reutilização de `ativos`. `app/ponto/management/commands/marcar_abandono_provisorio.py:52-56,93-99` |
| Transferência após a trava do colaborador | A transferência disputa a mesma linha, pela porta `salvar_inteiro`. `app/colaboradores/views.py:1514-1517`, `app/colaboradores/services/colaborador.py:84-91,152-161` |

Há um insumo diferente que pode envelhecer dentro do comando, o catálogo de tipos de ausência. Seu cache tem TTL de 60 segundos, e a alteração de `TipoAusencia` usa uma porta independente das travas de empresa e colaborador. Isso reforça o bloqueio 1 quando muda o significado do fim nulo. `app/ponto/catalogo/ausencias.py:257-281`, `app/ponto/services/ausencia.py:1989-2002`

Escritores externos às portas encontradas [nao verificado].

## 3. Quem escreve e quem lê

Censo dos campos alterados ou consumidos pelo caminho da obra e pelas autoridades diretamente envolvidas.

| Campo ou valor | Escritor ou derivador | Leitor |
|---|---|---|
| `Batida.timestamp`, `tipo` | `app/ponto/registro_batida.py:223-225` | Juiz do turno e corte de 72h. `app/ponto/turnos.py:292-331`, `app/ponto/management/commands/marcar_abandono_provisorio.py:69-72` |
| `Turno.data_turno`, `aberto`, `entrada` | `app/ponto/turnos.py:319-331` | Seleção e intervalo candidato. `app/ponto/management/commands/marcar_abandono_provisorio.py:65-82` |
| `Colaborador.empresa_id` | Cadastro e transferência. `app/colaboradores/views.py:1432,1516-1517` | Travas, K6, folha. `app/ponto/management/commands/marcar_abandono_provisorio.py:86-105,121`, `app/folha/export.py:904` |
| `situacao` | Porta do desligamento. `app/colaboradores/services/desligamento.py:230` | Seleção e releitura. `app/ponto/management/commands/marcar_abandono_provisorio.py:52-56,93` |
| `usuario`, `onboarding_completo` | Cadastro, conclusão e reset de onboarding. `app/colaboradores/models.py:351,420-426`, `app/core/credenciais.py:150-166` | Elegibilidade. `app/ponto/management/commands/marcar_abandono_provisorio.py:52-56,93` |
| `nome`, `matricula_hasner` | Cadastro e numeração pelo modelo. `app/colaboradores/views.py:1430`, `app/colaboradores/models.py:427-439` | Identificação nas mensagens. `app/ponto/management/commands/marcar_abandono_provisorio.py:102,144` |
| `Empresa.dia_inicio_competencia` | `app/colaboradores/services/estrutura.py:18-22` | Autoridade de janela. `app/ponto/janelas.py:48-75` |
| `TipoAusencia.fim` | `app/ponto/views_tipos_ausencia.py:76-86`, `app/ponto/services/ausencia.py:1989-2002` | Catálogo vigente, derivação, modelo e cobertura. `app/ponto/catalogo/ausencias.py:249-251,430-435`, `app/ponto/services/ausencia.py:249`, `app/ponto/models.py:917`, `app/ponto/turnos.py:2929` |
| `Ausencia.colaborador`, `tipo`, `data`, `data_fim`, `dias_corridos` | Porta de criação, edição e modelo. `app/ponto/services/ausencia.py:627-629,783-811`, `app/ponto/models.py:909-923` | Ajudante novo, seleção da rejeitada, cobertura e sobreposição. `app/ponto/management/commands/marcar_abandono_provisorio.py:20-25`, `app/ponto/services/ausencia.py:516-547`, `app/ponto/turnos.py:2611-2623,2963-2972` |
| `Ausencia.status` | Estado inicial e `mudar_estado`. `app/ponto/services/ausencia.py:618-630,1087-1105,1160-1175` | Seleção das rejeitadas, cobertura da cobrança e folha. `app/ponto/management/commands/marcar_abandono_provisorio.py:21`, `app/ponto/turnos.py:2599-2607` |
| `minutos` | Comando fornece zero, modelo deriva minutos previstos na aprovação. `app/ponto/management/commands/marcar_abandono_provisorio.py:135`, `app/ponto/models.py:892-902` | Insumo da folha. `app/ponto/services/ausencia.py:166-186` |
| `descricao` e marcador `[ABANDONO_PROVISORIO]` | Comando fornece, porta grava ou acrescenta. `app/ponto/management/commands/marcar_abandono_provisorio.py:136`, `app/ponto/services/ausencia.py:629,1547-1549` | Auditoria e identificação das faltas nos testes. `app/ponto/services/ausencia.py:732-740`, `app/ponto/tests/test_abandono_nucleo.py:80-83` |
| `chamado_origem` | Emissores de turno aberto e seleção do comando. `app/ponto/management/commands/processar_alertas_avancados.py:131-136`, `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:152-155`, `app/ponto/management/commands/marcar_abandono_provisorio.py:109-113` | Porta de ausência e trilha. `app/ponto/services/ausencia.py:637-638,738` |
| `registrado_por`, bot | Comando obtém o usuário, porta grava sua autoria. `app/ponto/management/commands/marcar_abandono_provisorio.py:45-50,138`, `app/ponto/services/ausencia.py:630,732-740` | Trilha da criação e reabertura. `app/ponto/services/ausencia.py:1182-1185,1550-1552` |
| `(mes, ano)` | `competencias_do_fato` delega à janela canônica. `app/ponto/services/fechamento.py:1983-1988`, `app/ponto/services/dia_pago.py:748-765` | K6, pela competência do fim da janela. `app/ponto/management/commands/marcar_abandono_provisorio.py:121-125` |
| `ExportacaoDominio.empresa`, `mes`, `ano`, `gerado_em`, `pk` | `app/folha/models.py:174-188` | Vigência e K6. `app/folha/models.py:203-226`, `app/folha/export.py:693-706` |
| `invalidada_em`, `invalidada_motivo`, `substituida_por` | `app/folha/models.py:143-170` | K6 e histórico de exportação. `app/folha/export.py:703-706` |
| Registro de trava de empresa | `app/folha/export.py:599-618` | Porta da ausência e verificação de precedência. `app/ponto/services/ausencia.py:89-94`, `app/folha/export.py:621-642` |
| Registro de trava de colaborador | `app/chamados/models.py:3301-3306` | Portas reentrantes e testes. `app/chamados/services/trava_do_colaborador.py:55-84`, `app/ponto/services/ausencia.py:89-94` |
| `fins_rejeitadas`, `entregues`, `relidos` | Comando. `app/ponto/management/commands/marcar_abandono_provisorio.py:17-26,93-107,120-125` | Guarda imediatamente anterior à porta. `app/ponto/management/commands/marcar_abandono_provisorio.py:126-131` |

### Contratos dos contadores

| Texto | Significado efetivo |
|---|---|
| `Candidatos` | Colaboradores encontrados com entrada suficientemente antiga, inclusive os posteriormente excluídos. `app/ponto/management/commands/marcar_abandono_provisorio.py:69-82,97-105` |
| `Ausencias criadas` / `Ausencias seriam criadas` | Linhas novas. Reabertura devolve `_criada=False`. `app/ponto/services/ausencia.py:745,754-763,1556`, `app/ponto/management/commands/marcar_abandono_provisorio.py:140-159` |
| `Dias em competencia entregue ignorados` | Pedidos por colaborador-dia recusados porque alguma competência do intervalo estimado está entregue. `app/ponto/management/commands/marcar_abandono_provisorio.py:120-128,148` |
| `cadastro mudou; fica para a proxima execucao` | Candidato adiado por falta da trava da empresa relida. `app/ponto/management/commands/marcar_abandono_provisorio.py:100-105` |

Os leitores textuais anteriores de C5 e C7 conservam suas expectativas de criação e candidatura. O contador renomeado é lido pelos testes de abandono. `app/ponto/tests/test_lost_update_ausencia_c5.py:392-406`, `app/ponto/tests/test_lost_update_ausencia_c7.py:91-93`, `app/ponto/tests/test_abandono_nucleo.py:127-128,158-159`

**Campo com dois significados confirmado:** `data_fim=None` pode representar dia único ou intervalo indeterminado. O juiz de cobertura distingue os casos pelo catálogo vigente. O ajudante novo colapsa ambos em um dia, produzindo o bloqueio 1. `app/ponto/turnos.py:2922-2938`, `app/ponto/management/commands/marcar_abandono_provisorio.py:24`

Censo exaustivo de todos os consumidores indiretos desses modelos [nao verificado].

## 4. Retirar `alcancado_antes` muda datas abertas?

Com fotografia estável e todas as competências envolvidas abertas, as datas candidatas e os argumentos da porta permanecem iguais. O diff remove a exceção que dispensava a consulta de entrega. `x_1_diff.patch`, `app/ponto/management/commands/marcar_abandono_provisorio.py:69-82,116-139`

| Caso | Resposta |
|---|---|
| Entrada diurna 19/10 às 07h, execução em 23/10 | 20, 21 e 22/10. `app/ponto/tests/test_abandono_nucleo.py:240-247` |
| Entrada 20/10 às 00h50, pertencente ao turno noturno de 19/10 | Usa 19/10 como dia do turno. `app/ponto/turnos.py:292-331`, `app/ponto/tests/test_abandono_nucleo.py:89-91` |
| Após 71h59 | Nenhuma falta. `app/ponto/tests/test_abandono_nucleo.py:85-93` |
| Exatamente 72h, caso noturno | 20, 21 e 22/10. `app/ponto/tests/test_abandono_nucleo.py:94-97` |
| Exatamente 72h, com diferença civil de apenas três dias | Ainda aguarda o requisito de quatro dias. `app/ponto/management/commands/marcar_abandono_provisorio.py:71-80` |
| Saída para intervalo | O turno pode continuar aberto. `app/ponto/tests/test_abandono_nucleo.py:31-41` |
| Saída definitiva | O comando não cria falta. `app/ponto/tests/test_abandono_nucleo.py:43-53` |

Em intervalos mistos, preservar uma rejeitada que alcança competência entregue pode permitir criações isoladas nos dias abertos seguintes, pois o juiz de sobreposição exclui rejeitadas. Essa consequência decorre da proteção solicitada. `app/ponto/management/commands/marcar_abandono_provisorio.py:120-139`, `app/ponto/turnos.py:2963-2972`

**Fila 1 — Fotografia temporal do candidato.** O comando lê `agora` e `hoje` separadamente, seleciona o turno antes das travas e conserva `data_e` e `dias_ausente` da seleção original. Uma saída registrada nesse intervalo pode tornar o abandono obsoleto. Trata-se de caminho preexistente, com ocorrência em produção [nao verificado]. `app/ponto/management/commands/marcar_abandono_provisorio.py:41-43,65-82,96-97`, `app/ponto/turnos.py:1864-1879`

## 5. Dry-run e `--apply`

**Sim, quanto à decisão e aos contadores dentro da transação, para a mesma fotografia inicial.** Ambos percorrem a mesma guarda e a mesma porta. O dry-run executa rollback ao final. `app/ponto/management/commands/marcar_abandono_provisorio.py:36,120-159`

Os consumidores registrados em `on_commit` executam após a confirmação do apply. O teste C5 verifica preservação do acervo, do bot e das trilhas no dry-run e no apply interrompido. `app/ponto/signals.py:289-318`, `app/ponto/tests/test_lost_update_ausencia_c5.py:379-411`

O bloqueio 1 existe nos dois modos. O apply consolida a alteração proibida. `app/ponto/management/commands/marcar_abandono_provisorio.py:131-159`

## 6. Os testes mordem? [nao verificado]

### Asserções modificadas

| Asserção | Veredicto |
|---|---|
| `_entregar`: competência verdadeira | Preservada, generalizada para empresa e ano. `app/ponto/tests/test_abandono_nucleo.py:99-108` |
| `_rodar_abandono`: igualdade das datas | Preservada. `app/ponto/tests/test_abandono_nucleo.py:110-115` |
| R5, competência 10 entregue em 23/10 | Preservados 21 e 22, um ignorado. Comparação textual mais estrita. `app/ponto/tests/test_abandono_nucleo.py:125-127` |
| Mesmo R5 em 24/10 | Preservados 21, 22 e 23, um ignorado. Comparação textual mais estrita. `app/ponto/tests/test_abandono_nucleo.py:126-128` |
| R5, competências 10 e 11 entregues em 23/10 | Preservados zero faltas e três ignorados. `app/ponto/tests/test_abandono_nucleo.py:149-158` |
| Mesmo R5 em 24/10 | Endureceu para zero faltas e quatro ignorados. `app/ponto/tests/test_abandono_nucleo.py:156-159` |
| Consultas sob trava | Preservadas e acrescidas de cardinalidade exata por competência. `app/ponto/tests/test_abandono_nucleo.py:153-157` |
| Duas empresas | Preservadas as datas, a ordem e a precedência. Acrescentada exigência da chamada coletiva de colaboradores. `app/ponto/tests/test_abandono_nucleo.py:226-237` |

Nenhuma dessas asserções afrouxou. A troca para `splitlines()` impede que a expectativa de `1` aceite `10`. `app/ponto/tests/test_abandono_nucleo.py:127-128,158-159`

### Selos novos

- T1 e T1b exigem igualdade completa das ausências e trilhas, zero chamadas à porta, cardinalidade de consulta e contador exato. Mordem a reabertura proibida de intervalo fechado e de fim derivado. `app/ponto/tests/test_abandono_nucleo.py:264-310`
- T1c exige proteção pelo maior fim entre rejeitadas. `app/ponto/tests/test_abandono_nucleo.py:313-318`
- T2 exige reabertura na linha original e somente duas novas faltas. `app/ponto/tests/test_abandono_nucleo.py:321-333`
- T3, T4 e T5 exigem a resposta correta após mudança cadastral pela porta real. A interposição acontece no mesmo processo e transação de teste, portanto a espera concorrente de duas conexões permanece [nao verificado]. `app/ponto/tests/test_abandono_nucleo.py:342-427`
- T6 protege corte personalizado e ano da competência. `app/ponto/tests/test_abandono_nucleo.py:430-442`

### Mutantes

O placar fornecido informa morte de M1–M8, M10, M12, M13 e M14, totalizando 12 mutantes. Informa também 38 testes verdes no controle e sete falhas no RED2. `x_4_placar.txt:1-15` [nao verificado]

Pela leitura, os três mutantes propostos que ficaram sem resultado no placar encontrariam estas asserções:

| Mutante | Asserção esperada |
|---|---|
| M9, consultar rejeitadas por dia | Uma única consulta. `app/ponto/tests/test_abandono_nucleo.py:293` |
| M11, multiplicar contador por dez | Comparação da linha inteira. `app/ponto/tests/test_abandono_nucleo.py:127-128` |
| M15, fixar corte 21 | Datas da virada com corte 3. `app/ponto/tests/test_abandono_nucleo.py:430-442` |

Execução desses três mutantes [nao verificado].

**Fila 2 — Lacunas do selo.**

- Sobrevive por inspeção o mutante que conserva `situacao='ativo'` na releitura, porém omite somente `usuario__isnull=False` ou `onboarding_completo=True`. A simulação de perda de elegibilidade cobre exclusivamente o desligamento. Execução do mutante [nao verificado]. `app/ponto/management/commands/marcar_abandono_provisorio.py:52-56,93`, `app/ponto/tests/test_abandono_nucleo.py:418-427`
- TXT invalidado e competência reaberta continuam sem teste específico no comando. A autoridade K6 tem selos próprios de vigência, revogação e substituição. `app/ponto/tests/test_abandono_nucleo.py:99-442`, `app/folha/tests/test_k6_competencia_entregue.py:65-78`
- O caso de falta indeterminada permanece descoberto, já contabilizado no bloqueio 1. `app/ponto/tests/test_abandono_nucleo.py:249-333`

O anexo x_5 registra 21.003 testes verdes e ruff zero para o hash informado. Confirmação independente e execução própria [nao verificado]. `x_5_volta.txt:1` [nao verificado]

## 7. Leis e cortes

| Lei | Veredicto |
|---|---|
| L-007 | Cumpre a manutenção da porta de escrita e da autoria da ausência. `app/docs/LEIS.md:65`, `app/ponto/management/commands/marcar_abandono_provisorio.py:131-139`, `app/ponto/services/ausencia.py:732-740,1182-1185` |
| L-026 | Cumpre a janela pelo corte da empresa relida. `app/docs/LEIS.md:77`, `app/ponto/services/fechamento.py:1983-1988` |
| L-090 | Cumpre a competênc

[truncado em 20000 de 28931 caracteres]

_5686 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
