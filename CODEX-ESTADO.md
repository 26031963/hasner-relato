# CODEX-ESTADO

> Ultima resposta processada: **23/12/2026 02:08** · publicado em **23/12/2026 02:08** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 23/12 02:08 · sessao 2f59f7386b0e · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | proximo: Code executar alvo, mutante e suíte inteira | onde: app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:262

### T1 e T2 — Construídos

Causa confirmada pela leitura do código. A aprovação enviava `dia_da_guarda` ao dublê, que o repassava a `Batida`. A exceção interrompia a aprovação antes do `save` que inicia a segunda conexão, explicando o `queue.Empty` do anexo x_2. `app/ponto/services/justificativa.py:427`, `:446`, `:458` e `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:164`, `:208`, `:216`.

- T1. Parâmetro explícito `dia_da_guarda=...`, preservando o repasse dos demais campos. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:162`.
- T2. Nova asserção exige `dia_da_guarda == DIA`. As oito verificações originais foram preservadas, conforme conferência por AST. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:247`.

### T3 — Censo

Varredura textual com `rg` e análise AST dos 2.748 arquivos Python versionados sob `tests`.

| Dublê | Resultado da leitura |
|---|---|
| `app/ponto/tests/test_resolver_f1a.py:216` | Não quebra. Repassa os campos a `SimpleNamespace`. Usa o escritor real nos cenários de `:435` e `:786`. |
| `app/ponto/tests/test_lote_justificativas_honesto.py:40` | Não quebra. Encaminha os argumentos ao escritor real. |
| `app/ponto/tests/test_veredito_view.py:534` | Não quebra. Encaminha os argumentos ao escritor original. |
| `app/ponto/tests/test_resolver_passa_na_frente.py:505` | Não quebra. Aceita `**campos` e não os repassa. |

Demais substituições conferidas:

- `app/ponto/tests/test_justificativa_entrada_c13.py:124` e `app/ponto/tests/test_justificativa_encerra_origem.py:197`, `:337`, `:471`, `:582` — mocks aceitam o argumento adicional.
- `app/chamados/tests/test_bug_par_projetado.py:92`, `app/chamados/tests/test_bug_par_sem_banco.py:234`, `app/chamados/tests/test_dia_batida_c1.py:262`, `:277`, `:334`, `app/chamados/tests/test_e4_backfill_porta_c3.py:541` — mocks ou lambda compatíveis com o argumento.
- `app/chamados/tests/test_a27_recusa_com_dono.py:296`, `app/chamados/tests/test_implausivel_exige_motivo.py:265`, `app/ponto/tests/test_dia_causa_e_guarda.py:272` — encaminham ao escritor real.
- `app/ponto/tests/test_dedup_retratada_c2.py:90` — encaminha ao escritor real no teste das cascas de batida.

A varredura não identificou outra assinatura fechada incompatível nos caminhos solicitados. Comportamento em execução [nao verificado].

### RED-CERTO

Alvo: `ponto.tests.test_dp_lote_rejeita_sob_trava.RejeitarLoteSobTravaTest.test_aprovacao_ganha_do_lote`.

Patch do mutante para execução pela sessão:

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -424,7 +424,6 @@
                 batida_saida, _conflito = registrar_batida(
                     j.colaborador, ts_saida, 'S', 'manual',
                     autoridade_humana=True,
-                    dia_da_guarda=j.data_turno,
                     justificativa=f"Aprovado por {request.user.username} — justificativa #{j.pk}",
                     aprovada=True,
                     aprovada_por=request.user,
```

RED esperado: `AssertionError: None != datetime.date(2026, 10, 7)` em `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:262`. Execução do mutante e suíte inteira [nao verificado].

Diff restrito ao arquivo autorizado, com `git diff --check` limpo. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:162`, `:262`.

except/fallback novos no diff: 0, esperado 0. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:162`, `:262`.

LEI-AKITA: origem=app/ponto/services/justificativa.py:427, testemunha=app/ponto/registro_batida.py:171, RED=app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:262, quem-mais-le=censo T3, juizes novos=0, padrao=Policy Enforcement Point

## 23/12 02:02 · sessao 33d58e1346b3 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | proximo: sessão executar RED-CERTO, mutantes e teto de consultas | onde: app/ponto/services/cartorio.py:1439

### 1. Cura

O cartório passou a consumir `dia_das_batidas(c, None, None)` e selecionar o primeiro valor do mapa ordenado. A leitura ocorre uma vez por passada do corpo, antes dos laços de células. (`app/ponto/services/cartorio.py:1437-1448`)

- Retirado o parâmetro `Batida`, cujo último uso era a consulta civil. (`app/ponto/services/cartorio.py:1113,1288`)
- Retirado somente o J do piso. O P da carga vizinha permanece. O censo estático encontrou 28 J na BASE e 27 na cópia, sem registros novos ou obsoletos. (`app/ponto/tests/test_contract_no_batida_date.py:319,429`)

**LEI-AKITA: juizes novos=0, padrao=Single Source of Truth.** (`app/ponto/services/cartorio.py:1437-1440`)

**except/fallback novos no diff: 0, esperado 0.** (`app/ponto/services/cartorio.py:1437-1440`)

### 2. RED-CERTO

Os casos RED foram escritos antes da troca da fonte. A tentativa de execução encontrou ausência de `django.contrib`. Os resultados abaixo são previsões pela leitura da BASE, com execução **[nao verificado]**.

Todos os casos encontram-se em `app/ponto/tests/test_pisos_adesao_f5.py`.

| Caso | Asserção esperada na BASE | Linha |
|---|---|---:|
| G2 | `(D1, 2)` contra `(D, 2)` | 142 |
| G2, igualdade com irmãos | Piso D1 contra D nos dois comandos | 151 |
| G3 | Piso D1 contra D, entrada aberta | 156 |
| G4 | Piso D1 contra D, saída isolada | 166 |
| G8 | 21/12 contra 20/12 | 200 |
| G12 | `assertRaisesRegex` falha pela ausência da leitura histórica | 237 |

**Controles esperados verdes na BASE [nao verificado]**

| Caso | Prova | Linha |
|---|---|---:|
| G1 | Primeira jornada diurna | 137 |
| G5 | Primeira retratada excluída | 172 |
| G6 | Histórico vazio, trabalho, folga, cobertura e ausência de emissão | 179 |
| G7 | Primeira PK tem dia maior que o mínimo | 443 |
| G10 | Separação dos turnos na troca de vínculo | 210 |
| G11 | Marca sem turno reclamante | 230 |
| G13 | Piso anterior à janela | 248 |
| G14 | Dia previsto anterior à adesão | 254 |

### 3. Mutantes para a sessão

Patches propostos sobre a cura, execução **[nao verificado]**.

| Mutante | Patch | Asserção que deve matá-lo |
|---|---|---|
| M1 | Substituir a leitura histórica pela consulta `Batida.objects.filter(colaborador=c, retratada_em__isnull=True).order_by('timestamp').first()` e `_tz.localdate(_p.timestamp)` | G2, G3, G4, G8 |
| M2 | `adesao = min(dias_por_batida.values(), default=None)` | G7 |
| M3 | `dia_das_batidas(c, d0, d1)` | G13, igualdade do piso capturado |
| M4 | Em `turnos.py:3172`, substituir a carga apurável por `Batida.objects.filter(colaborador_id__in=ids)` | G5, piso da primeira viva |
| M5 | Envolver a leitura histórica em `try/except RuntimeError`, atribuindo `{}` na exceção | G12, propagação da exceção |
| M6 | Acrescentar a leitura histórica e seleção do piso dentro do laço normal em `cartorio.py:1608` | G2, `ler.assert_called_once_with` |

Referências das asserções na tabela anterior. M1–M3 e M5 incidem em `cartorio.py:1438-1440`.

### 4. Custo e portão G-4

| Passadas efetivas do corpo | Consultas adicionais previstas |
|---|---:|
| Uma, histórico vazio | 0 |
| Uma, histórico vivo | +2 a +3 |
| Duas, histórico vivo | +4 a +6 |
| Três, histórico vivo | +6 a +9 |

A contagem vem da carga de batidas, células, vínculos e complemento eventual de geradoras. (`app/ponto/turnos.py:3172-3247`, `app/escala/alimentacao.py:75-80,150-162`)

O evento já produz o mapa histórico integral, mas sua resposta entrega dias afetados e turnos. O mapa por PK não chega ao cartório. A grade possui uma leitura de janela. (`app/ponto/turnos.py:3260-3305`, `app/escala/utils.py:1604-1611`)

O teto permanece em 254/318 para os furos que fecham e 148/224 para os que ficam. (`app/ponto/tests/test_selo_chokepoint_escrita.py:218,254,277,291`)

**Enquadramento no teto [nao verificado].** Com a BASE exatamente no teto e uma passada adicional de duas consultas, os números seriam 256/320 e 150/226. Se confirmado pela sessão, incide o PARE de G-4.

### 5. Quem-mais-lê e relavratura

- `pre_adocao` controla o furo anterior à adesão e o ramo de cadastro sem vínculo, previsto zero. Neste segundo ramo, antecipar o piso de D1 para D pode tornar cabível `PREVISTO_COM_DIA_INDEFINIDO`. Acrescentei o controle específico desse segundo leitor. (`app/ponto/supra_juiz.py:344,415,535-537`, `app/ponto/tests/test_pisos_adesao_f5.py:263`)
- A retenção lê os protestos lavrados e suas isenções. (`app/folha/export.py:1416-1423`)
- Uma célula julgada com piso antigo pode conservar classificação velha quando a impressão coincide. A função de impressão tem AST idêntica à BASE. A relavratura usa a porta existente com `forcar=True`, inclusive pelo comando de relavratura da janela, respeitada a proibição sobre TXT vigente. (`app/ponto/services/cartorio.py:504,1682,1769`, `app/ponto/management/commands/celula_veredito_velho.py:59-67,172-173`)

Existência de estoque divergente e efeito efetivo nas competências 11 e 12 **[nao verificado]**.

### 6. Censo de dublês

Adequados os sete dublês do corpo real autorizados.

| Arquivo | Adequação |
|---|---|
| `app/chamados/tests/test_o66_classe_c_memoria.py:110` | Mapa vivo ordenado |
| `app/chamados/tests/test_e3_pos_suite_sem_banco.py:165` | Mapa vazio |
| `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:124` | Mapa da marca da foto |
| `app/ponto/tests/test_ausencia_ata_dispensa.py:149` | Mapa conforme adesão |
| `app/ponto/tests/test_e3_nb_impressao_memoria.py:162` | Mapa vazio |
| `app/ponto/tests/test_e4b_c5_sem_banco.py:1247` | Piso histórico da fixture |
| `app/ponto/tests/test_os6_turno_aberto_saida.py:529` | Mapa das marcas do turno |

A varredura encontrou também substitutos do corpo que aceitam `**kw` e dispensam alteração.

- `app/chamados/tests/test_fabrica_por_evento.py:63`
- `app/chamados/tests/test_o261e_f1_codex_v5.py:173`
- `app/chamados/tests/test_e4b_c4_tranca_memoria.py:139`
- `app/folha/tests/test_celulas_acumulador_sem_banco.py:24`
- `app/ponto/tests/test_cods_do_ato.py:46`
- `app/ponto/tests/test_out_do_lote.py:279`
- `app/ponto/tests/test_a_tela_v18_protestos_gravado.py:272`

Os observadores com `wraps` continuam encaminhando a chamada real. (`app/ponto/tests/test_fechar3_troca_escala_gate.py:515`, `app/ponto/tests/test_a_tela_v18_protestos_gravado.py:245`)

A extração parcial da lavra dispensa o novo insumo. (`app/ponto/tests/test_os6_lastro_sem_banco.py:28`)

Nenhum outro dublê identificado por esse censo estático exigiu edição. Compatibilidade integral **[nao verificado]**.

### 7. Pendências da volta

- RED efetivo na BASE.
- M1–M6 mortos por asserção.
- Suíte dos dublês e controles. A tentativa local registrou 45 testes, com 33 erros de importação por ausência de Django. [nao verificado]
- Medição do teto por ato e homologação pelo Code e opus.

Sintaxe dos dez arquivos alterados e `git diff --check` conferidos. Certificação comportamental **[nao verificado]**.

## 23/12 02:02 · sessao 3fbd2a2f70d1 · BECO-FATIA-3-EXPORT-FORA · censo · origem=Code

RESUMO: achado | proximo: rodar as oito combinacoes na sombra | onde: app/folha/export.py:1436

# r.md — BECO-FATIA-3-EXPORT-FORA

## 1. Conferência das âncoras

As expressões recortadas por `x_1` continuam presentes. Mudaram as posições indicadas no anexo.

| Âncora | Linha anterior | Linha atual |
|---|---:|---|
| Recorte por admissão | 1434 | `app/folha/export.py:1436` |
| Recorte por demissão | 1436 | `app/folha/export.py:1438` |
| Dispensa na borda | 1472 | `app/folha/export.py:1474` |
| Recorte da prontidão | 1263 | `app/folha/export.py:1265` |

A montagem continua usando o classificador real, incluindo a retenção de HE e o tratamento do feriado pela competência. A view continua entregando os mesmos objetos lidos à classificação e à montagem. `app/folha/export.py:1111`, `:1192`, `:831`, `app/folha/views.py:204`, `:210`, `:260`.

## 2. ENTRADA-DE-OBRA — pergunta 1

| Sítio | Resposta na cópia atual |
|---|---|
| Pós-demissão | Já classifica cura e DP pela existência de batida apurável. `app/escala/services/leitor_celula.py:49` |
| Retenção do desligado | Já dispensa integralmente o desligado. O informativo continua disponível. `app/folha/export.py:1382`, `:1403` |
| Raio-X | Já consome a mesma retenção publicada pelo export. Herda os problemas do recorte da fonte. `app/folha/fora_da_folha.py:119`, `:169`, `app/folha/views.py:630` |
| Borda da demissão | Continua dispensando pela igualdade cadastral da data. `app/folha/export.py:1474` |
| Prontidão | A grade já usa T4.2 e os mapas de minutos da autoridade diária. O portão antecipado de rescisão continua cadastral, inclusive no ramo materializado. `app/folha/export.py:338`, `:1245`, `:1265`, `:1273`, `app/escala/services/leitor_celula.py:524` |
| Informativo de rescisão | Continua sujeito ao recorte cadastral compartilhado com a retenção. `app/folha/export.py:1403`, `:1436` |

## 3. Sonda

Conserva os contadores de `x_1`, incluindo `recorte_inclui_fora` e `recorte_perde_dentro`, que medem o recorte da retenção. Os marcadores exclusivamente por colaborador conservam os campos diários zerados. Documento de origem fornecido, conferência em produção [nao verificado].

O hash integral conserva a comparação do gravado. `txt_entregue_mudaria` conta a empresa-competência com TXT vigente cujo hash muda entre os cenários. `txt_entregue_nova_divergencia` identifica o caso em que o cenário anterior coincidia com a entrega e o posterior diverge. `app/folha/export.py:745`, `:787`.

A classificação e o fechamento recebem lotes. A montagem individual permite atribuir exatamente a alteração de linha ao colaborador, pois existem registros de data sem matrícula e o código Domínio pode se repetir. `app/folha/export.py:224`, `:839`, `app/colaboradores/models.py:311`.

Execução e duração na sombra [nao verificado].

```python
COMP = '@@COMP@@'
EMPRESA = '@@EMPRESA@@'

import ast
import inspect
import logging
import signal
import textwrap
import time

from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from copy import copy
from datetime import timedelta
from unittest.mock import patch

from django.db import connection

ANO = 2026
LIMITE = 180
INICIO = time.monotonic()

CAUSAS = {
    "retencao_retira",
    "retencao_acrescenta",
    "raiox_retira",
    "raiox_acrescenta",
    "informativo_rescisao_retira",
    "informativo_rescisao_acrescenta",
    "recorte_inclui_fora",
    "recorte_perde_dentro",
    "borda_dispensa_indevida",
    "borda_falta_dispensa",
    "prontidao_portao_vivo_perde_dia",
    "prontidao_atual",
    "prontidao_vivo_sondado",
    "pos_demissao_cura",
    "pos_demissao_dp",
    "sem_fechamento_gravado",
    "sem_objeto_lido",
    "grupo_hash_integral_muda",
    "gravado_classificar_ids_reteste",
    "lido_classificar_ids_reteste",
    "fechamento_lido_ids_reteste",
}

for prefixo in ("gravado", "lido"):
    for sufixo in (
        "comparado",
        "classificacao_muda",
        "passa_a_entrar",
        "passa_a_ficar_fora",
        "h12",
        "txt_muda",
    ):
        CAUSAS.add(prefixo + "_" + sufixo)

CONTAGENS = {
    "prontidao_atual_delta_minutos_previstos",
    "prontidao_vivo_sondado_delta_minutos_previstos",
    "gravado_linhas_retiradas",
    "gravado_linhas_acrescentadas",
    "lido_linhas_retiradas",
    "lido_linhas_acrescentadas",
    "gravado_classificar_falhas_lote",
    "lido_classificar_falhas_lote",
    "fechamento_lido_falhas_lote",
    "hash_integral_gravado_comparado",
    "hash_integral_gravado_muda",
    "gravado_diverge_do_entregue_antes",
    "gravado_diverge_do_entregue_depois",
    "txt_vigente",
    "txt_entregue_mudaria",
    "txt_entregue_nova_divergencia",
    "txt_entregue_divergencia_curada",
}


class Prazo(BaseException):
    pass


class AncoraAlterada(Exception):
    pass


class Silencio:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


def interromper(signum, frame):
    raise Prazo()


def somente_select(execute, sql, params, many, context):
    partes = sql.lstrip().split(None, 1)
    if not partes or partes[0].upper() != "SELECT":
        r.erro("sql_vedado")
        raise RuntimeError("SQL vedado")
    return execute(sql, params, many, context)


def datas(ini, fim):
    for n in range((fim - ini).days + 1):
        yield ini + timedelta(days=n)


def minutos(ata):
    ata = ata or {}
    return (
        int(ata.get("minutos_previstos") or 0),
        int(ata.get("minutos_realizados") or 0),
    )


def ids_compactos(ids):
    return ",".join(f"col{cid:03d}" for cid in sorted(ids)) or "-"


class Relatorio:
    def __init__(self):
        self.mes = 0
        self.empresa = 0
        self.universo = set()
        self.vistos = set()
        self.pendentes = set()
        self.total = Counter()
        self.causas = defaultdict(set)
        self.dias = defaultdict(dict)
        self.erros = Counter()
        self.erro_ids = defaultdict(set)
        self.contagens = Counter()

    def id(self, causa, cid):
        self.causas[causa].add(cid)

    def dia(self, causa, cid, data, medida):
        self.id(causa, cid)
        self.dias[causa][(cid, data)] = medida

    def erro(self, etapa, cid=None):
        self.erros[etapa] += 1
        if cid is not None:
            self.erro_ids[etapa].add(cid)

    def saida(self):
        nao_varridos = self.universo - self.vistos
        fora_universo = self.vistos - self.universo

        if nao_varridos:
            self.erros["nao_varridos"] += len(nao_varridos)
        if fora_universo:
            self.erros["fora_universo"] += len(fora_universo)
        if self.pendentes:
            self.erros["dinheiro_pendente"] += len(self.pendentes)

        print(
            f"COMP={ANO}-{self.mes:02d} EMPRESA={self.empresa} "
            f"universo={len(self.universo)} "
            f"varridos={len(self.vistos)} "
            f"pendentes={len(self.pendentes)} "
            f"d={self.total['dias']} "
            f"p={self.total['previstos']} "
            f"r={self.total['realizados']} "
            f"segundos={time.monotonic() - INICIO:.2f}"
        )

        gravado = self.causas["gravado_txt_muda"]
        lido = self.causas["lido_txt_muda"]

        for causa in sorted(CAUSAS | set(self.causas)):
            ids = self.causas[causa]
            linhas = self.dias.get(causa, {})

            g = len(ids & gravado)
            l = len(ids & lido)
            vigente = int(
                bool(g and self.contagens["txt_entregue_mudaria"])
            )

            print(
                f"{causa} c={len(ids)} d={len(linhas)} "
                f"p={sum(v[0] for v in linhas.values())} "
                f"r={sum(v[1] for v in linhas.values())} "
                f"txt_g={g} txt_l={l} vigente_delta={vigente}"
            )

        for causa in sorted(CONTAGENS | set(self.contagens)):
            print(f"{causa} n={self.contagens[causa]}")

        grupos = dict(self.causas)
        grupos["nao_varridos"] = nao_varridos
        grupos["fora_universo"] = fora_universo
        grupos["dinheiro_pendente"] = self.pendentes

        for etapa, ids in self.erro_ids.items():
            grupos["erro_" + etapa] = ids

        print(
            "IDS " + " ".join(
                f"{causa}={ids_compactos(ids)}"
                for causa, ids in sorted(grupos.items())
                if ids
            )
        )

        if self.universo == self.vistos and not self.erros:
            print("FIM rc=0")
            return 0

        erros = ",".join(
            f"{etapa}:{n}"
            for etapa, n in sorted(self.erros.items())
        )
        print(f"FIM rc=1 erros={erros}")
        return 1


# app/folha/export.py:1436,1438,1265.
# Confere teste, corpo, ordem, unicidade e ausencia de else. [nao verificado]
def arvore(funcao):
    no = ast.parse(
        textwrap.dedent(inspect.getsource(funcao))
    ).body[0]
    if not isinstance(no, ast.FunctionDef):
        raise ValueError("fonte")
    return no


def extrair_recorte(funcao, etapa, esperados):
    try:
        testes = {teste for teste, _ in esperados} [nao verificado]

        nos = [
            no for no in arvore(funcao).body
            if isinstance(no, ast.If)
            and ast.unparse(no.test) in testes [nao verificado]
        ]

        encontrados = [
            (
                ast.unparse(no.test),
                tuple(ast.unparse(instrucao) for instrucao in no.body),
            )
            for no in nos
        ]

        if encontrados != esperados or any(no.orelse for no in nos):
            raise ValueError("recorte")

        return compile(
            ast.fix_missing_locations(
                ast.Module(body=nos, type_ignores=[])
            ),
            "<recorte-real>",
            "exec",
        )

    except Exception:
        raise AncoraAlterada(etapa) from None


# app/folha/export.py:1474.
def extrair_borda():
    try:
        nos = [
            no for no in ast.walk(arvore(ex._dias_sem_decisao))
            if isinstance(no, ast.Assign)
            and any(
                isinstance(alvo, ast.Name) and alvo.id == "_dia_dem"
                for alvo in no.targets
            )
        ]

        if len(nos) != 1:
            raise ValueError("borda")

        if ast.unparse(nos[0]) != "_dia_dem = d == colab.data_demissao":
            raise ValueError("borda")

        return compile(
            ast.fix_missing_locations(ast.Expression(nos[0].value)),
            "<borda-real>",
            "eval",
        )

    except Exception:
        raise AncoraAlterada("ancora_borda") from None


def recortar(codigo, colab, ini, fim):
    ambiente = {"colab": colab, "ini": ini, "fim": fim}
    exec(codigo, {}, ambiente)
    return ambiente["ini"], ambiente["fim"]


def assinatura(dias):
    return {(item["data"], item["motivo"]) for item in dias}


def comparar_dias(r, prefixo, cid, antes, depois, medidas):
    a = assinatura(antes)
    b = assinatura(depois)

    for data, _ in a - b:
        r.dia(prefixo + "_retira", cid, data, medidas[data])

    for data, _ in b - a:
        r.dia(prefixo + "_acrescenta", cid, data, medidas[data])


# app/folha/export.py:1352,1391,1428.
def comparar_retencao(colab, ini, fim, classes):
    atual = RETENTOR(
        colab, ini, fim, hoje=HOJE, com_dias=True
    )
    info_atual = ex.informativo_rescisao(
        colab, ini, fim, hoje=HOJE
    )

    neutro = copy(colab)
    neutro.data_admissao = None
    neutro.data_demissao = None

    _, dias = RETENTOR(
        neutro, ini, fim, hoje=HOJE, com_dias=True
    )
    info = ex.informativo_rescisao(
        neutro, ini, fim, hoje=HOJE
    )

    dias = [
        item for item in dias
        if not classes[item["data"]].fora_vinculo
    ]
    info = [
        item for item in info
        if not classes[item["data"]].fora_vinculo
    ]

    proposto = sorted({item["motivo"] for item in dias}), dias
    return atual, proposto, info_atual, info


# app/folha/export.py:1203,1223,1245,1265,1272.
def comparar_prontidao(r, fech, colab, classe_inicio):
    if classe_inicio.apos_demissao or isento_ponto(colab):
        return

    original = copy(fech)
    original.colaborador = colab
    casos = [("prontidao_atual", original)]

    if original.previsto_em and original.minutos_previstos is not None:
        vivo = copy(original)
        vivo.previsto_em = None
        casos.append(("prontidao_vivo_sondado", vivo))

    for causa, entrada in casos:
        antes = ex.prontidao(entrada)

        if antes.get("motivo") != "rescisao":
            continue

        neutro = copy(colab)
        neutro.data_demissao = None

        alternativo = copy(entrada)
        alternativo.colaborador = neutro

        with patch.object(
            ex, "grade_do_fechamento",
            new=lambda _: GRADE(entrada),
        ):
            depois = ex.prontidao(alternativo)

        if antes != depois:
            r.id(causa, colab.pk)
            r.contagens[causa + "_delta_minutos_previstos"] += (
                round(depois["previsto"] * 60)
                - round(antes["previsto"] * 60)
            )


# app/folha/export.py:1098,1495.
# app/folha/fora_da_folha.py:151,169.
def fonte_retencao(mapa, lado, ini, fim):
    def ler(colab, inicio, final, hoje=None, com_dias=False):
        if colab.pk in mapa and (inicio, final) == (ini, fim):
            motivos, dias = mapa[colab.pk][lado]
            return (motivos, dias) if com_dias else motivos

        return RETENTOR(
            colab, inicio, final,
            hoje=hoje, com_dias=com_dias,
        )

    return ler


def classificar(
    empresa, mes, fechamentos, mapa, lado,
    abertos=None, raiox=False,
):
    ini, fim = ex.janela_competencia(empresa, mes, ANO)

    with patch.object(
        ex, "motivos_retencao_celula",
        new=fonte_retencao(mapa, lado, ini, fim),
    ):
        itens = ex.classificar_export(
            empresa, mes, ANO,
            fechamentos=fechamentos,
            abertos_gravados=abertos,
        )

        pintura = {}

        if raiox:
            with patch.object(
                ex, "classificar_export", return_value=itens
            ):
                pintura = dias_que_seguram(
                    empresa, mes, ANO, hoje=HOJE
                )["dias"]

    return {i["colaborador_id"]: i for i in itens}, pintura


def lotes(r, ids, etapa, executar_lote):
    ids = list(ids)

    if not ids:
        return []

    try:
        return [executar_lote(ids)]

    except Exception:
        r.contagens[etapa + "_falhas_lote"] += 1
        r.erro(etapa + "_falha_lote")

        if len(ids) == 1:
            r.erro(etapa, ids[0])
            return []

        r.causas[etapa + "_ids_reteste"].update(ids)
        meio = len(ids) // 2

        return (
            lotes(r, ids[:meio], etapa, executar_lote)
            + lotes(r, ids[meio:], etapa, executar_lote)
        )


# app/folha/export.py:553,570,804.
def comparar_txt(r, prefixo, empresa, fech, a, b):
    cid = fech.colaborador_id

    linhas_a, _ = ex.montar_linhas_export(
        empresa, r.mes, ANO,
        itens=[a], fechamentos=[fech],
    )
    linhas_b, _ = ex.montar_linhas_export(
        empresa, r.mes, ANO,
        itens=[b], fechamentos=[fech],
    )

    r.id(prefixo + "_comparado", cid)

    if (a["status"], a["motivo"]) != (b["status"], b["motivo"]):
        r.id(prefixo + "_classificacao_muda", cid)

    if a["status"] != "entra" and b["status"] == "entra":
        r.id(prefixo + "_passa_a_entrar", cid)

    if a["status"] == "entra" and b["status"] != "entra":
        r.id(prefixo + "_passa_a_ficar_fora", cid)

    if a["motivo"] == b["motivo"] == "rescisao_modulo_proprio":
        r.id(prefixo + "_h12", cid)

    hash_a = ex.hash_do_txt(ex.conteudo_do_txt(linhas_a))
    hash_b = ex.hash_do_txt(ex.conteudo_do_txt(linhas_b))

    if hash_a != hash_b:
        r.id(prefixo + "_txt_muda", cid)

        ca = Counter(linhas_a)
        cb = Counter(linhas_b)

        r.contagens[prefixo + "_linhas_retiradas"] += sum(
            (ca - cb).values()
        )
        r.contagens[prefixo + "_linhas_acrescentadas"] += sum(
            (cb - ca).values()
        )


def medir_fechamentos(
    r, prefixo, empresa, fechamentos, mapa,
    medidas, abertos=None, raiox=False,
):
    propostos = {}

    def executar_lote(ids):
        fs = [fechamentos[cid] for cid in ids]

        a, ra = classificar(
            empresa, r.mes, fs, mapa, 0, abertos, raiox
        )
        b, rb = classificar(
            empresa, r.mes, fs, mapa, 1, abertos, raiox
        )

        return ids, a, b, ra, rb

    for ids, a, b, ra, rb in lotes(
        r, fechamentos, prefixo + "_classificar", executar_lote
    ):
        for cid in ids:
            try:
                if cid not in a or cid not in b:
                    r.erro(prefixo + "_item_ausente", cid)
                    continue

                propostos[cid] = b[cid]

                if raiox:
                    if (
                        a[cid]["motivo"] == "furo_espelho"
                        and cid not in ra
                    ) or (
                        b[cid]["motivo"] == "furo_espelho"
                        and cid not in rb
                    ):
                        r.erro("raiox_ausente", cid)
                        continue

                    dias_a = {
                        item["data"]
                        for item in ra.get(cid, ([], []))[1]
                    }
                    dias_b = {
                        item["data"]
                        for item in rb.get(cid, ([], []))[1]
                    }

                    for data in dias_a - dias_b:
                        r.dia(
                            "raiox_retira", cid, data,
                            medidas[cid][data],
                        )

                    for data in dias_b - dias_a:
                        r.dia(
                            "raiox_acrescenta", cid, data,
                            medidas[cid][data],
                        )

                comparar_txt(
                    r, prefixo, empresa,
                    fechamentos[cid], a[cid], b[cid],
                )

            except Exception:
                r.erro(prefixo + "_montagem", cid)

    return propostos


# app/folha/export.py:670,745,804.
def medir_hash_gravado(
    r, empresa, todos, mapa, propostos, candidatos,
):
    if not ExportacaoDominio.objects.filter(
        empresa=empresa, mes=r.mes, ano=ANO
    ).exists():
        return

    esperados = set(todos) & set(candidatos)

    if not esperados.issubset(propostos):
        for cid in esperados - set(propostos):
            r.erro("hash_sem_classificacao", cid)
        return

    fs = list(todos.values())
    antes, _ = classificar(empresa, r.mes, fs, mapa, 0)

    if set(antes) != set(todos):
        r.erro("hash_universo_classificado")
        return

    depois = dict(antes)
    depois.update(propostos)

    linhas_a, _ = ex.montar_linhas_export(
        empresa, r.mes, ANO,
        itens=list(antes.values()), fechamentos=fs,
    )
    linhas_b, _ = ex.montar_linhas_export(
        empresa, r.mes, ANO,
        itens=list(depois.values()), fechamentos=fs,
    )

    a = ex.txt_vigente_x_gravado(
        empresa, r.mes, ANO, linhas=linhas_a
    )
    b = ex.txt_vigente_x_gravado(
        empresa, r.mes, ANO, linhas=linhas_b
    )

    if (
        a["export_id"], a["hash_vigente"]
    ) != (
        b["export_id"], b["hash_vigente"]
    ):
        r.erro("vigente_trocou")
        return

    r.contagens["hash_integral_gravado_comparado"] += 1
    r.contagens["gravado_diverge_do_entregue_antes"] += int(
        a["divergente"]
    )
    r.contagens["gravado_diverge_do_entregue_depois"] += int(
        b["divergente"]
    )

    if a["hash_hoje"] != b["hash_hoje"]:
        r.contagens["hash_integral_gravado_muda"] += 1
        r.causas["grupo_hash_integral_muda"].update(candidatos)

        if a

[truncado em 20000 de 29925 caracteres]

## 23/12 01:59 · sessao 9821056e4020 · DIA-DA-BATIDA-JUIZ-UNICO · censo · origem=Code

RESUMO: achado | proximo: sessao roda a sonda na sombra | onde: app/ponto/motor_calculo_v2.py:635

### O que a sonda responde

| Item | Medida | Código real |
|---|---|---|
| 1 | Dias julgados ausentes do conjunto civil da pessoa e do conjunto civil de cada chamada, incluindo as guardas anteriores ao laço | `app/ponto/motor_calculo_v2.py:617-636,993-1004,2734-2744` |
| 2 | Célula existente, resposta do juiz, guarda efetivamente percorrida e diferença financeira em memória | `app/ponto/motor_calculo_v2.py:668-777`, `app/ponto/services/fechamento.py:1229-1391` |
| 3 | Reservas efetivamente utilizadas, deduplicadas por pessoa, instante de entrada e lugar | `app/ponto/motor_calculo_v2.py:743-744,2798` |
| 4 | Decomposição das divergências M01 pela presença do dia julgado no conjunto original | `app/ponto/motor_calculo_v2.py:635` |

A intervenção adiciona exclusivamente os dias fornecidos por `_dia_juiz_para_marco` que estão dentro da janela da competência. Assim, uma pessoa sem nenhum dia ausente do conjunto da chamada conserva exatamente o mesmo conjunto percorrido pelo laço. Os turnos julgados cujo dia não chegou ao mapa também são explicitados, pois o mapa guarda somente batidas gravadas como E. `app/ponto/motor_calculo_v2.py:635,668,993-1004`

O número antigo de 4.713 dias da competência 11 veio da união dos dias civis e julgados de 4.969 passagens divergentes, com deduplicação por pessoa e data e corte pela janela. Cada passagem podia contribuir com dois dias, um dia ou nenhum. A distribuição efetiva ainda é [nao verificado] (anexos `x_2_sonda_2212.py.txt`, expressão `ds = {d for d in (usado, julgado) ...}`, e `x_3_medida_2212.md`).

Para o col382, hoje `calcular_mes` já recebe o dia do turno e o utiliza na atribuição da jornada e no DSR. A intervenção examinada pode mudar a leitura da ata de 20/09, a substituição dos períodos e os respectivos intervalos. O efeito em minutos permanece [nao verificado]. `app/ponto/motor_calculo_v2.py:2734-2744,2798,3010-3016,668-777`

A competência 09 permite derivação em memória com `calcular_devido=True`. A guarda da leitura do gravado está condicionada a `not calcular_devido`. `app/ponto/services/fechamento.py:39-53,798-814`

**Tempo estimado.** Usando os 338 segundos informados para a empresa 2, a estimativa é `338 × (1 + 2f)` segundos, onde `f` é a fração do custo da apuração correspondente às pessoas selecionadas pelo item 1. Com 5% do custo, aproximadamente 372 segundos. Com todas as pessoas, aproximadamente 1.014 segundos. Há ainda o custo da instrumentação, da carga histórica e do caso de origem. Tempos reais e proporção de pessoas afetadas [nao verificado].

**Limites da verificação.** A sonda foi escrita pela leitura da cópia. Execução, resultados da sombra, identidade do retrato atual com o de 22/12 e cobertura de exceções silenciosas fora das funções instrumentadas e do contador `observ.engolidos` [nao verificado]. O controle sintético percorre o `calcular_mes` real com insumos em memória. O caso real percorre também o fechamento completo.

Comando da sessão [nao verificado em execução]:

`bin/sonda_leitura.sh --sombra <arquivo.py>`

### Sonda única

```python
import sys
sys.dont_write_bytecode = True

import ast
import inspect
import io
import json
import logging
import os
import textwrap
import time

from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from copy import copy, deepcopy
from dataclasses import fields, asdict
from datetime import date, datetime, time as hora, timedelta
from decimal import Decimal
from types import SimpleNamespace
from unittest.mock import patch

ANO = 2026
MESES = (11, 12)
LUGARES = ("M02", "M03", "M13")
UM = timedelta(days=1)
SAIDA = sys.stdout

os.environ.setdefault("SONDA_EMPRESAS", "")


class Falha(BaseException):
    pass


class Silencio(io.TextIOBase):
    def write(self, s):
        return len(s)


def exigir(condicao, operacao):
    if not condicao:
        raise Falha(operacao)


def col(cid):
    if cid == -382:
        return "col382"
    return "col%03d" % cid


def json_valor(v):
    if isinstance(v, datetime):
        from ponto.motor_calculo_v2 import localizar
        return localizar(v).isoformat()
    if isinstance(v, (date, hora)):
        return v.isoformat()
    if isinstance(v, Decimal):
        return float(v)
    raise Falha("serializacao " + type(v).__name__)


def emitir(**dados):
    print(
        json.dumps(
            dados, ensure_ascii=False, allow_nan=False,
            default=json_valor
        ),
        file=SAIDA, flush=True
    )


def forma(n):
    return ast.dump(n, include_attributes=False)


def analisar(s):
    n = ast.parse(s).body[0]
    return n.value if isinstance(n, ast.Expr) else n


def unico(arvore, expr, lugar):
    encontrados = [
        n for n in ast.walk(arvore)
        if forma(n) == forma(analisar(expr))
    ]
    exigir(
        len(encontrados) == 1,
        "ancora %s ocorrencias=%d" % (lugar, len(encontrados))
    )
    return encontrados[0]


def instalar(fn, especificacoes, observar, *,
             antes=(), contagens=(), vigiar_excecoes=False):
    linhas, inicio = inspect.getsourcelines(fn)
    arquivo = inspect.getsourcefile(fn)
    arvore = ast.parse(textwrap.dedent("".join(linhas)))
    raiz = arvore.body[0]
    trocas = {}
    insercoes = {}

    for expr, esperado in contagens:
        n = sum(
            forma(x) == forma(analisar(expr))
            for x in ast.walk(raiz)
        )
        exigir(
            n == esperado,
            "ancora %s %s ocorrencias=%d"
            % (fn.__qualname__, expr, n)
        )

    for lugar, ancora, alvo, identidade in especificacoes:
        contexto = unico(raiz, ancora, lugar)
        no = unico(contexto, alvo, lugar)

        exigir(id(no) not in trocas, "ancora sobreposta " + lugar)
        trocas[id(no)] = (lugar, identidade)

        emitir(
            tipo="ANCORA", lugar=lugar,
            arquivo=arquivo.split("/app/")[-1],
            funcao=fn.__qualname__,
            linha=inicio + no.lineno - 1
        )

    for lugar, ancora, instrucao in antes:
        no = unico(raiz, ancora, lugar)
        exigir(isinstance(no, ast.stmt), "ancora instrucao " + lugar)
        exigir(id(no) not in insercoes, "ancora sobreposta " + lugar)

        insercoes[id(no)] = [
            ast.copy_location(n, no)
            for n in ast.parse(instrucao).body
        ]

        emitir(
            tipo="ANCORA", lugar=lugar,
            arquivo=arquivo.split("/app/")[-1],
            funcao=fn.__qualname__,
            linha=inicio + no.lineno - 1
        )

    class Instrumentar(ast.NodeTransformer):
        def visit(self, n):
            chave = id(n)
            # Visita primeiro os filhos, pois M01 está dentro
            # da expressão usada pela âncora DIAS.
            n = super().visit(n)

            if chave in trocas:
                lugar, identidade = trocas[chave]
                n = ast.copy_location(
                    ast.Call(
                        func=ast.Name(
                            id="_sonda_evento", ctx=ast.Load()
                        ),
                        args=[
                            ast.Constant(lugar),
                            n,
                            ast.parse(identidade, mode="eval").body,
                        ],
                        keywords=[]
                    ),
                    n
                )

            if chave in insercoes:
                return insercoes[chave] + [n]

            return n

        def visit_ExceptHandler(self, n):
            n = self.generic_visit(n)

            if (
                vigiar_excecoes
                and isinstance(n.type, ast.Name)
                and n.type.id == "Exception"
            ):
                chamada = ast.Expr(
                    value=ast.Call(
                        func=ast.Name(
                            id="_sonda_excecao", ctx=ast.Load()
                        ),
                        args=[
                            ast.Constant(
                                arquivo.split("/app/")[-1]
                                + ":" + str(inicio + n.lineno - 1)
                                + ":" + fn.__qualname__
                            )
                        ],
                        keywords=[]
                    )
                )
                n.body.insert(0, ast.copy_location(chamada, n))

            return n

    arvore = Instrumentar().visit(arvore)

    # Preserva o objeto função, defaults e anotações originais.
    raiz.decorator_list = []
    raiz.returns = None
    raiz.args.defaults = []
    raiz.args.kw_defaults = [None] * len(raiz.args.kwonlyargs)

    for arg in ast.walk(raiz.args):
        if isinstance(arg, ast.arg):
            arg.annotation = None

    ast.fix_missing_locations(arvore)
    ast.increment_lineno(arvore, inicio - 1)

    ns = {}
    gs = fn.__globals__
    gs["_sonda_evento"] = observar
    gs["_sonda_excecao"] = observar_excecao

    exec(compile(arvore, arquivo, "exec"), gs, ns)

    codigo = ns[fn.__name__].__code__
    exigir(
        codigo.co_freevars == fn.__code__.co_freevars,
        "closure " + fn.__qualname__
    )
    fn.__code__ = codigo


def log_seguro(logger, registro):
    if registro.levelno < logging.ERROR:
        return

    if (
        registro.msg == "best-effort falhou: operacao=%s %s causa=%r"
        and registro.args
        and registro.args[0] == "tipo_marco_divergente"
    ):
        return

    raise Falha("log " + registro.name + "." + registro.funcName)


ATIVO = None


def observar_excecao(operacao):
    exc = sys.exc_info()[1]

    # Sentinela explícita do fechamento para ausência de grade.
    # O resultado dessa guarda é None e será preservado no DIFF.
    if type(exc).__name__ == "_GradeSemCelula":
        if ATIVO is not None:
            ATIVO.grade_sem_celula += 1
        return

    raise Falha(
        "excecao capturada " + operacao + " "
        + type(exc).__name__
    )


def executar():
    global ATIVO

    from django.db import connection, transaction
    from django.utils import timezone

    from core import observ
    from colaboradores.models import Colaborador
    from escala.models import TipoEscala, CelulaDia

    from ponto import motor_calculo_v2 as motor
    from ponto import turnos, juiz_batida
    from ponto.janelas import janela_fechamento
    from ponto.services import fechamento as fech

    localizar = motor.localizar
    M = motor.MotorBase

    agora = timezone.now()
    if os.environ.get("SONDA_AGORA"):
        agora = datetime.fromisoformat(os.environ["SONDA_AGORA"])

    exigir(timezone.is_aware(agora), "SONDA_AGORA sem fuso")

    tempos = Counter()
    antigos = Counter()
    filtros = []
    totais = defaultdict(list)
    diffs = defaultdict(list)

    def chamar(op, func):
        antes = observ.engolidos()["por_operacao"]
        t0 = time.monotonic()

        try:
            return func()
        except Falha:
            raise
        except Exception as exc:
            raise Falha(op + " " + type(exc).__name__) from None
        finally:
            tempos[op] += time.monotonic() - t0
            depois = observ.engolidos()["por_operacao"]

            for chave, total in depois.items():
                delta = total - antes.get(chave, 0)
                if not delta:
                    continue
                if chave.endswith(".tipo_marco_divergente"):
                    antigos[op] += delta
                else:
                    raise Falha(op + " engolido " + chave)

    def novo_lote(ids):
        historicos = defaultdict(list)
        instantes = defaultdict(set)

        qs = turnos.batidas_apuraveis(None).filter(
            colaborador_id__in=ids
        ).order_by("colaborador_id", "timestamp", "pk")

        for b in qs.iterator(chunk_size=5000):
            historicos[b.colaborador_id].append(b)
            instantes[
                (b.colaborador_id, localizar(b.timestamp))
            ].add(b.pk)

        julgados = turnos._carregar_dias_das_batidas(
            sorted(ids), batidas_lidas={None: historicos}
        )

        # A projeção por PK reproduz a referência de x_2.
        # A pertença efetiva a um turno é conservada à parte.
        mapas = {}
        reclamados = defaultdict(set)

        for cid, (ts, mapa) in julgados.items():
            mapas[cid] = mapa
            for t in ts:
                if t.data_turno is not None:
                    for b in t.batidas:
                        reclamados[(cid, b.pk)].add(t.data_turno)

        return SimpleNamespace(
            historicos=historicos,
            instantes=instantes,
            mapas=mapas,
            reclamados=reclamados
        )

    class Passada:
        def __init__(self, mes, emp, ids, ini, fim, lote,
                     modo, rotulo="FROTA"):
            self.mes = mes
            self.emp = emp
            self.ids = set(ids)
            self.ini = ini
            self.fim = fim
            self.lote = lote
            self.modo = modo
            self.rotulo = rotulo

            self.civis = {
                cid: {
                    localizar(b.timestamp).date()
                    for b in lote.historicos.get(cid, ())
                    if ini <= localizar(b.timestamp).date() <= fim
                }
                for cid in ids
            }

            self.resultados = {}
            self.nchamadas = Counter()
            self.chamadas_externas = Counter()
            self.pessoas_motor = set()
            self.turnos = set()
            self.turnos_julgados = set()
            self.turnos_julgados_na_janela = set()
            self.turnos_sem_dia = set()
            self.turnos_sem_entrada = set()
            self.turnos_sem_chave = set()

            self.cont = Counter()
            self.a = set()
            self.b = set()
            self.fora_a = set()
            self.fora_b = set()
            self.a_sem_mapa = set()
            self.b_sem_mapa = set()

            self.com_celula = set()
            self.guardas = Counter()
            self.dias_por_guarda = defaultdict(set)

            self.adicionados = set()
            self.visitados_adicionados = set()

            self.m01 = Counter()
            self.m01_dias = set()

            self.reservas = defaultdict(dict)
            self.consultadas = defaultdict(set)
            self.grade_sem_celula = 0

        def dentro(self, dia):
            return dia is not None and self.ini <= dia <= self.fim

        def linha(self, tipo, **dados):
            emitir(
                tipo=tipo, rotulo=self.rotulo,
                comp=self.mes, empresa=self.emp,
                modo=self.modo, **dados
            )

    def frame_fechamento():
        f = sys._getframe(1)
        while f:
            if f.f_code is fech.recalcular_fechamento_mes.__code__:
                return f
            f = f.f_back
        return None

    def pessoa_atual():
        if ATIVO.rotulo == "CONTROLE-SINTETICO":
            return -382

        f = frame_fechamento()
        exigir(
            f is not None and "colab" in f.f_locals,
            "identidade colaborador motor"
        )
        cid = f.f_locals["colab"].pk
        exigir(cid in ATIVO.ids, "colaborador fora do escopo")
        return cid

    def por_instante(bs):
        out = defaultdict(list)
        for b in bs:
            if getattr(b, "timestamp", None) is not None:
                out[localizar(b.timestamp)].append(b)
        return out

    def instante(b):
        return localizar(b.timestamp) if b is not None else None

    def ficha_turno(t):
        return {
            "dia": t.data_turno,
            "entrada": instante(t.entrada),
            "saida": instante(t.saida),
            "aberto": bool(t.aberto),
            "batidas": [
                {
                    "instante": instante(b),
                    "tipo_gravado": b.tipo
                }
                for b in t.batidas
            ],
        }

    def assinatura_turno(cid, t):
        return (
            cid, t.data_turno, instante(t.entrada), instante(t.saida),
            tuple((instante(b), b.tipo) for b in t.batidas)
        )

    def origem_do_motor(obj):
        f = sys._getframe(1)

        while f:
            if f.f_code is fech.apurar_por_fatia.__code__:
                return "fatia"

            if (
                f.f_code is fech.recalcular_fechamento_mes.__code__
                and f.f_locals.get("_motor_orfa") is obj
            ):
                return "orfa"

            f = f.f_back

        if ATIVO.rotulo == "CONTROLE-SINTETICO":
            return "sintetico"

        return "outro_chamador"

    def nova_chamada(obj, brutas, limpas, ts, mapa, externa=False):
        p = ATIVO
        cid = pessoa_atual()
        p.nchamadas[cid] += 1
        p.pessoas_motor.add(cid)

        origem = origem_do_motor(obj)
        if externa:
            origem = "fora_de_calcular_mes"
            p.chamadas_externas[
                (type(obj).__name__, bool(mapa))
            ] += 1

        membros = defaultdict(list)
        entradas_turnos = set()
        por_dia = defaultdict(list)
        turnos_validos = []

        # Conserva a resposta efetivamente utilizada nesta chamada.
        for t in ts:
            chave = assinatura_turno(cid, t)
            p.turnos.add(chave)

            if t.data_turno is None:
                p.turnos_sem_dia.add(chave)

            if t.entrada is None:
                p.turnos_sem_entrada.add(chave)

            for b in t.batidas:
                membros[instante(b)].append((t, b))

            if t.data_turno is None or t.entrada is None:
                if p.modo == "hoje":
                    p.linha(
                        "ITEM1_TURNO_INVALIDO",
                        pessoa=col(cid),
                        chamada=p.nchamadas[cid],
                        motor=type(obj).__name__,
                        origem=origem,
                        sem_dia=t.data_turno is None,
                        sem_entrada=t.entrada is None,
                        turno=ficha_turno(t)
                    )
                continue

            turnos_validos.append(t)
            entradas_turnos.add(instante(t.entrada))
            por_dia[t.data_turno].append(t)
            p.turnos_julgados.add(chave)

            if p.dentro(t.data_turno):
                p.turnos_julgados_na_janela.add(chave)

        entregues = {
            d for d in mapa.values() if d is not None
        }

        if not externa:
            exigir(
                entregues.issubset(por_dia),
                "mapa de turno sem turno correspondente " + col(cid)
            )

        civis_chamada = {
            localizar(b.timestamp).date()
            for b in limpas
            if getattr(b, "timestamp", None) is not None
        }

        # Turnos que responderam dia, mas cuja resposta
        # não chegou ao mapa consumido pelo filtro.
        for t in turnos_validos:
            tem_chave = any(
                mapa.get(instante(b)) == t.data_turno
                and b.tipo.upper()[:1] == "E"
                for b in t.batidas
            )

            if tem_chave:
                continue

            p.turnos_sem_chave.add(assinatura_turno(cid, t))
            d = t.data_turno

            if p.dentro(d):
                if d not in p.civis[cid]:
                    p.a_sem_mapa.add((cid, d))
                if d not in civis_chamada:
                    p.b_sem_mapa.add((cid, d))

            if p.modo == "hoje":
                p.linha(
                    "ITEM1_TURNO_SEM_CHAVE",
                    pessoa=col(cid),
                    chamada=p.nchamadas[cid],
                    motor=type(obj).__name__,
                    origem=origem,
                    turno=ficha_turno(t),
                    dia_entregue_por_outra_chave=d in entregues,
           

[truncado em 20000 de 74250 caracteres]

## 23/12 01:58 · sessao b8a56ede170e · CRON-NAO-CABE-SOMBRA-155-MIN · censo · origem=Code

RESUMO: achado | proximo: rodar a sonda na sombra | onde: app/ponto/services/espelho.py:1307

### O que a sonda mede

- **A** conserva a chamada atual. **B1** fixa o início em `apur_ini`. **B2** também limita o fim a `min(hoje, apur_fim)`, conservando a avaliação de `piso_visual`, as alimentações e os demais argumentos. `app/ponto/services/espelho.py:1307-1335`.
- No HE, `hoje` já é o fim da competência. B1 e B2 têm, portanto, os mesmos limites. No CXR, `hoje` é a data civil do ato. `app/ponto/services/he_pendente_lavrado.py:86`, `app/ponto/services/cxr_na_lista.py:60-78`.
- `periodo_exato=True` introduziria outras alterações, inclusive o corte em ontem e mudanças nos argumentos de `montar_dias` e `folha_manda`. `app/ponto/services/espelho.py:1302-1335,1344-1379`, `app/relatorios/cartao_pela_celula.py:37-39`.
- O carregamento histórico será cronometrado separadamente, incluindo a materialização das batidas. Os tempos das funções instrumentadas são inclusivos e as consultas têm contagem própria. A CPU medida é a do processo Python. A CPU do PostgreSQL fica [nao verificado]. `app/ponto/turnos.py:3154-3245`.
- O HE mede a linha construída com as decisões vigentes, pela mesma função utilizada na publicação final. Ficam de fora a revisão dos candidatos, a revogação, os recálculos decorrentes, as reapurações após revogação, a conferência final das decisões e a gravação do snapshot. A igualdade da lavra após esses atos fica [nao verificado]. `app/ponto/services/he_pendente_lavrado.py:164-183,186-257`, `app/ponto/portas/he.py:511-550`.
- O CXR executa o laço real de `medir`, inclusive a atribuição do dono e a eliminação de repetidos. `app/ponto/services/cxr_na_lista.py:71-138`.
- A projeção usa a economia medida sobre o tempo A integral, incluindo a preparação comum. O ganho das pessoas iguais usa esse mesmo denominador. A projeção de uma fatia por empresa precisa ser consolidada pelas somas de tempo antes de aplicar as medianas da frota. O ganho efetivo permanece [nao verificado].

**Duração de referência:** aproximadamente 124 minutos para três passagens ao custo das medianas fornecidas, mais o controle e a instrumentação. Se B1 e B2 economizarem cada um 15 minutos, a referência cai para 94 minutos mais o controle. Duração efetiva [nao verificado].

O wrapper utiliza Python 3.13 e monta a árvore de código em leitura. A sonda admite `SONDA_EMPRESAS` e `SONDA_AGORA` no ambiente interno. Como o wrapper não encaminha expressamente essas duas variáveis, a sessão também pode preencher os respectivos `setdefault` na cópia da sonda de cada processo. `app/Dockerfile:1`, `bin/sonda_leitura.sh:232-240`.

Script entregue para execução pela sessão. Execução, tempos, equivalência e cobertura de exceções tratadas por manipuladores específicos ainda [nao verificado].

```python
import sys
sys.dont_write_bytecode = True

import ast
import copy
import inspect
import io
import json
import logging
import os
import textwrap
import time
import tokenize

from collections import Counter
from contextlib import contextmanager, redirect_stdout, redirect_stderr
from datetime import datetime
from functools import cache
from unittest.mock import patch

os.environ.setdefault("SONDA_EMPRESAS", "")
os.environ.setdefault("SONDA_AGORA", "")

HE = "lavrar_he_pendente"
CXR = "lavrar_cxr_do_motor"

MEDIANAS = {HE: 1588, CXR: 896}
VARIANTES = ("A", "B1", "B2")
ORDENS = (
    ("A", "B1", "B2"),
    ("B1", "A", "B2"),
    ("B2", "B1", "A"),
    ("A", "B2", "B1"),
    ("B2", "A", "B1"),
    ("B1", "B2", "A"),
)

SAIDA = sys.stdout
AUSENTE = object()
CTX = {"medida": None, "grupo": None}
GRUPOS = {HE: [], CXR: []}
CONTROLES = {HE: set(), CXR: set()}
ORDINAL = Counter()
REPETICAO = {HE: {}, CXR: {}}


class Falha(BaseException):
    pass


class Silencio(io.TextIOBase):
    def write(self, s):
        return len(s)


def emitir(**dados):
    print(json.dumps(dados, ensure_ascii=False, allow_nan=False),
          file=SAIDA, flush=True)


def col(cid):
    return "col%03d" % cid


def relogios():
    return time.perf_counter(), time.process_time()


def adicionar_tempo(c, prefixo, antes):
    parede, cpu = relogios()
    c[prefixo + "relogio_s"] += parede - antes[0]
    c[prefixo + "cpu_s"] += cpu - antes[1]


class Medida:
    def __init__(self):
        self.d = Counter(relogio_s=0.0, cpu_s=0.0,
                         consultas=0, sql_relogio_s=0.0,
                         sql_cpu_s=0.0)
        self.pilha = []
        self.inicio = None
        self.janela = None
        self.espelhos = 0

    def retomar(self):
        self.inicio = relogios()

    def pausar(self):
        adicionar_tempo(self.d, "", self.inicio)
        self.inicio = None


@contextmanager
def usar(m):
    anterior = CTX["medida"]
    if anterior is not None:
        anterior.pausar()

    CTX["medida"] = m
    if m is not None:
        m.retomar()

    try:
        yield
    finally:
        if m is not None:
            m.pausar()
        CTX["medida"] = anterior
        if anterior is not None:
            anterior.retomar()


@contextmanager
def fase(nome):
    m = CTX["medida"]
    if m is None:
        yield
        return

    antes = relogios()
    m.pilha.append(nome)
    m.d[nome + ".chamadas"] += 1
    try:
        yield
    finally:
        m.pilha.pop()
        adicionar_tempo(m.d, nome + ".", antes)


def consulta(execute, sql, params, many, context):
    m = CTX["medida"]
    if m is None:
        return execute(sql, params, many, context)

    antes = relogios()
    try:
        return execute(sql, params, many, context)
    finally:
        parede, cpu = relogios()
        for prefixo in ("", *(x + "." for x in m.pilha)):
            m.d[prefixo + "consultas"] += 1
            m.d[prefixo + "sql_relogio_s"] += parede - antes[0]
            m.d[prefixo + "sql_cpu_s"] += cpu - antes[1]


def log_seguro(logger, registro):
    # Molde x_3. Nesta volta todo ERROR ou WARNING com excecao
    # invalida a medida. Nunca emitir mensagem ou argumentos brutos.
    if (registro.levelno >= logging.ERROR
            or (registro.levelno >= logging.WARNING
                and registro.exc_info)):
        raise Falha("log " + registro.name + "." + registro.funcName)


@contextmanager
def vigiar_except_amplo(raiz_app):
    # Complementa app/core/observ.py:60-91 nos except amplos
    # silenciosos, inclusive app/ponto/services/espelho.py:469
    # e app/ponto/motor_calculo_v2.py:1928.
    # Python 3.13, app/Dockerfile:1.
    mon = sys.monitoring
    ev = mon.events
    ferramenta = next((n for n in (4, 3, 5, 2, 1, 0)
                       if mon.get_tool(n) is None), None)
    if ferramenta is None:
        raise Falha("monitoramento de excecoes indisponivel")

    @cache
    def mapa(arquivo):
        caminho = os.path.realpath(arquivo)
        if not caminho.startswith(raiz_app + os.sep):
            return {}

        try:
            with tokenize.open(caminho) as f:
                arvore = ast.parse(f.read(), filename=caminho)
        except Exception:
            raise Falha("monitoramento fonte da aplicacao") from None

        linhas = {}
        for no in ast.walk(arvore):
            if not isinstance(no, ast.ExceptHandler):
                continue
            tipos = (no.type.elts if isinstance(no.type, ast.Tuple)
                     else [no.type])
            amplo = any(
                t is None
                or (isinstance(t, ast.Name)
                    and t.id in ("Exception", "BaseException"))
                or (isinstance(t, ast.Attribute)
                    and t.attr in ("Exception", "BaseException"))
                for t in tipos
            )
            if amplo:
                linhas[no.body[0].lineno] = no.lineno
        return linhas

    def iniciar(code, offset):
        linhas = mapa(code.co_filename)
        if linhas and any(n in linhas for _, _, n in code.co_lines()):
            mon.set_local_events(ferramenta, code, ev.LINE)
        return mon.DISABLE

    def linha(code, numero):
        linhas = mapa(code.co_filename)
        if numero not in linhas:
            return mon.DISABLE
        arquivo = os.path.relpath(code.co_filename, raiz_app)
        raise Falha("except amplo app/%s:%s %s" %
                    (arquivo, linhas[numero], code.co_qualname))

    mon.use_tool_id(ferramenta, "sonda_leitura")
    try:
        mon.register_callback(ferramenta, ev.PY_START, iniciar)
        mon.register_callback(ferramenta, ev.LINE, linha)
        mon.set_events(ferramenta, ev.PY_START)
        yield
    finally:
        mon.set_events(ferramenta, 0)
        mon.register_callback(ferramenta, ev.PY_START, None)
        mon.register_callback(ferramenta, ev.LINE, None)
        mon.free_tool_id(ferramenta)


# Instrumentacao por expressoes, no molde x_3.
# Toda troca de corpo permanece no processo Python.

def forma(no):
    return ast.dump(no, include_attributes=False)


def stmt(s):
    return ast.parse(s).body[0]


def expr(s):
    return ast.parse(s, mode="eval").body


def unico(candidatos, lugar):
    if len(candidatos) != 1:
        raise Falha("ancora %s ocorrencias=%d" %
                    (lugar, len(candidatos)))
    return candidatos[0]


def achar_stmt(raiz, s):
    return unico([n for n in ast.walk(raiz)
                  if forma(n) == forma(stmt(s))], s)


def achar_laco(raiz, s):
    return unico([n for n in ast.walk(raiz)
                  if isinstance(n, ast.For)
                  and forma(n.iter) == forma(expr(s))], s)


def novo_stmt(s, ref):
    no = stmt(s)
    ast.increment_lineno(no, ref.lineno - 1)
    return no


def chamada(nome, args, ref):
    return ast.copy_location(
        ast.Call(func=ast.Name(id=nome, ctx=ast.Load()),
                 args=args, keywords=[]), ref)


def com_contexto(s, corpo):
    no = novo_stmt("with " + s + ":\n    pass", corpo[0])
    no.body = corpo
    return no


def fase_inteira(raiz, nome):
    i = 1 if ast.get_docstring(raiz) is not None else 0
    raiz.body[i:] = [
        com_contexto("_sonda_fase(%r)" % nome, raiz.body[i:])
    ]


def editar(fn, alterar, simbolos):
    linhas, inicio = inspect.getsourcelines(fn)
    arvore = ast.parse(textwrap.dedent("".join(linhas)))
    raiz = arvore.body[0]
    arquivo = inspect.getsourcefile(fn)

    def ancora(no, lugar):
        emitir(tipo="ANCORA", lugar=lugar,
               arquivo="app/" + arquivo.split("/app/")[-1],
               linha=inicio + no.lineno - 1,
               funcao=fn.__qualname__)

    alterar(raiz, ancora)

    # Preserva o objeto funcao, defaults e anotacoes originais.
    raiz.decorator_list = []
    raiz.returns = None
    raiz.args.defaults = []
    raiz.args.kw_defaults = [None] * len(raiz.args.kwonlyargs)

    for arg in ast.walk(raiz.args):
        if isinstance(arg, ast.arg):
            arg.annotation = None

    ast.fix_missing_locations(arvore)
    ast.increment_lineno(arvore, inicio - 1)
    gs = fn.__globals__
    gs.update(simbolos)
    ns = {}
    exec(compile(arvore, arquivo, "exec"), gs, ns)

    codigo = ns[fn.__name__].__code__
    if codigo.co_freevars != fn.__code__.co_freevars:
        raise Falha("closure " + fn.__qualname__)
    fn.__code__ = codigo


def limitar(original, colaborador, hoje, ini, fim, agora, periodo_exato):
    g = CTX["grupo"]
    m = CTX["medida"]
    v = CTX["variante"]

    esperado_hoje = g["fim"] if g["comando"] == HE else CTX["hoje"]

    if (m is None or m.janela is not None or periodo_exato
            or colaborador.pk != CTX["cid"]
            or (ini, fim) != (g["ini"], g["fim"])
            or hoje != esperado_hoje or agora != CTX["agora"]):
        raise Falha("espelho_do_colab argumentos ou ocorrencias")

    if v in ("A", "A2"):
        limites = original
    elif v == "B1":
        limites = (ini, original[1])
    elif v == "B2":
        limites = (ini, min(original[1], fim))
    else:
        raise Falha("variante desconhecida")

    m.janela = (limites[0], limites[1], hoje)
    return limites


def verificar_espelho(esp):
    m = CTX["medida"]
    if m is None or m.janela is None:
        raise Falha("espelho_do_colab sem ancora de janela")

    if (not isinstance(esp, dict)
            or esp.get("resultado") is None
            or not isinstance(esp.get("dias"), list)
            or (esp.get("data_ini"), esp.get("data_fim"))
                != m.janela[:2]):
        raise Falha("espelho_do_colab sem resultado")

    if not hasattr(esp["resultado"], "dias_cadastro_x_realidade"):
        raise Falha("resultado.dias_cadastro_x_realidade ausente")

    m.espelhos += 1
    return esp


def alterar_espelho(raiz, ancora):
    # app/ponto/services/espelho.py:1307
    no = achar_stmt(
        raiz,
        "vis_ini, vis_fim = min(piso_visual(colaborador, hoje), apur_ini), hoje"
    )
    ancora(no, "limites_visuais")

    argumentos = [no.value]
    for s in ("colaborador", "hoje", "apur_ini", "apur_fim",
              "agora", "periodo_exato"):
        arg = expr(s)
        ast.increment_lineno(arg, no.lineno - 1)
        argumentos.append(arg)

    # Avalia a expressao A inclusive em B.
    no.value = chamada("_sonda_limitar", argumentos, no.value)

    retorno = unico([n for n in raiz.body
                     if isinstance(n, ast.Return)], "retorno espelho")
    ancora(retorno, "resultado_espelho")
    retorno.value = chamada("_sonda_verificar_espelho",
                            [retorno.value], retorno.value)

    # app/ponto/services/espelho.py:1376-1379
    folha = achar_stmt(raiz, """
_folha_manda(
    colaborador, apur_ini, apur_fim, resumo, agora=agora,
    hoje=hoje if periodo_exato or lavratura_parcial else None,
    lavratura_parcial=lavratura_parcial,
    totais_aplicados=totais_da_folha)
""")
    ancora(folha, "folha_manda")
    raiz.body[raiz.body.index(folha)] = com_contexto(
        "_sonda_fase('folha_manda')", [folha])
    fase_inteira(raiz, "espelho")


def alterar_autoridade(raiz, ancora):
    # app/ponto/services/espelho.py:1081-1082
    no = achar_stmt(
        raiz, "batidas = list(batidas_apuraveis(colaborador, _lo, _hi))")
    ancora(no, "carga_batidas_janela")
    raiz.body[raiz.body.index(no)] = com_contexto(
        "_sonda_fase('carga_batidas_janela')", [no])
    fase_inteira(raiz, "autoridade")


def alterar_juiz(raiz, ancora):
    # app/ponto/turnos.py:3171-3179
    no = unico([n for n in ast.walk(raiz)
                if isinstance(n, ast.If)
                and forma(n.test) == forma(expr("historicos is None"))],
               "carga do historico")
    laco = achar_laco(
        no, "apuraveis.order_by('colaborador_id', 'timestamp', 'pk')")
    ancora(laco, "carga_batidas_historico")
    no.body = [com_contexto(
        "_sonda_fase('carga_batidas_historico')", no.body)]
    fase_inteira(raiz, "juiz_historico")


def identificar(pessoa):
    return pessoa if isinstance(pessoa, int) else pessoa.pk


def universo_real(pessoas):
    g = CTX["grupo"]
    if g is None or g["universo"] is not None:
        raise Falha("universo real ocorrencias")

    ids = [identificar(p) for p in pessoas]
    if len(ids) != len(set(ids)):
        raise Falha("universo real duplicado")

    g["universo"] = ids
    with usar(None):
        emitir(tipo="PROGRESSO", comando=g["comando"],
               empresa=g["empresa"], inicio=str(g["ini"]),
               fim=str(g["fim"]), universo=len(ids))

    return pessoas


def entregar(resultado):
    if CTX["resultado"] is not AUSENTE:
        raise Falha("resultado duplicado")
    CTX["resultado"] = resultado


def recuperar_A():
    r = CTX.pop("A_pronto", AUSENTE)
    if r is AUSENTE:
        raise Falha("resultado A ausente")
    return r


def comparavel(comando, r, controle=False):
    if comando == HE:
        # None e a resposta legitima de _linha_do_colaborador
        # quando nao existem pontas, HE:111-117.
        return {"linha": AUSENTE if r is None else r}

    itens, rep, fora = r
    # Contador de cxr_na_lista.py:127, sobre os itens reais.
    d = {"itens": itens,
         "sem_dia": sum(1 for x in itens if x["data"] is None),
         "repetidos_do_motor": rep}

    if controle:
        d["fora_da_competencia"] = fora
    return d


CAMPOS_TEXTO = {
    "data", "competencia", "estado", "hora", "marco", "sentido",
    "causa", "real", "cadastrado", "entrada_real",
    "entrada_cadastrada", "saida_real", "saida_cadastrada", "dono",
    "minutos", "minutos_fora", "delta_entrada_min", "delta_saida_min",
}


def valor_seguro(campo, valor):
    if valor is AUSENTE:
        return {"ausente": True}
    if campo in ("nome", "cpf"):
        return "[suprimido]"
    if campo == "colab" and isinstance(valor, int):
        return col(valor)
    if valor is None or isinstance(valor, (int, float, bool)):
        return valor
    if isinstance(valor, str) and campo in CAMPOS_TEXTO:
        return valor
    if isinstance(valor, (dict, list)) and not valor:
        return valor
    return {"tipo": type(valor).__name__, "valor": "[suprimido]"}


def diferencas(a, b, caminho=(), dia_a=None, dia_b=None):
    # Preserva ordem e multiplicidade das listas reais.
    if isinstance(a, dict):
        dia_a = a.get("data", dia_a)
    if isinstance(b, dict):
        dia_b = b.get("data", dia_b)

    if (a is AUSENTE or isinstance(a, dict)) and (
            b is AUSENTE or isinstance(b, dict)):
        da = {} if a is AUSENTE else a
        db = {} if b is AUSENTE else b
        chaves = sorted(set(da) | set(db))
        if chaves:
            for k in chaves:
                yield from diferencas(
                    da.get(k, AUSENTE), db.get(k, AUSENTE),
                    caminho + (k,), dia_a, dia_b)
            return

    if (a is AUSENTE or isinstance(a, list)) and (
            b is AUSENTE or isinstance(b, list)):
        la = [] if a is AUSENTE else a
        lb = [] if b is AUSENTE else b
        if la or lb:
            for i in range(max(len(la), len(lb))):
                yield from diferencas(
                    la[i] if i < len(la) else AUSENTE,
                    lb[i] if i < len(lb) else AUSENTE,
                    caminho + (str(i),), dia_a, dia_b)
            return

    if a is b or (type(a) is type(b) and a == b):
        return

    campo = caminho[-1] if caminho else ""
    yield dict(campo=".".join(caminho),
               dia_A=dia_a, dia_B=dia_b,
               A=valor_seguro(campo, a),
               B=valor_seguro(campo, b))


def comparar(g, cid, variante, a, b):
    controle = variante == "A2"
    iguais = True
    for diff in diferencas(
            comparavel(g["comando"], a, controle),
            comparavel(g["comando"], b, controle)):
        iguais = False
        emitir(tipo="DIFERENCA", comando=g["comando"],
               empresa=g["empresa"], inicio=str(g["ini"]),
               fim=str(g["fim"]), pessoa=col(cid),
               variante=variante, **diff)
    return iguais


def variantes(pessoa):
    from core import observ

    g = CTX["grupo"]
    comando = g["comando"]
    cid = identificar(pessoa)
    resultados, medidas = {}, {}

    # Suspende a preparacao comum durante a instrumentacao,
    # comparacoes, copias e saida da sonda.
    with usar(None):
        if cid in g["vistos"]:
            raise Falha(comando + " pessoa repetida")

        ordem = list(ORDENS[ORDINAL[comando] % len(ORDENS)])
        ORDINAL[comando] += 1

        controle = (cid not in CONTROLES[comando]
                    and len(CONTROLES[comando]) < 40)
        if controle:
            ordem.append("A2")

        for v in ordem:
            # HE recebe um objeto novo a cada variante, com o mesmo
            # estado inicial entregue pela consulta real.
            objeto = (copy.deepcopy(pessoa)
                      if comando == HE else pessoa)

            m = Medida()
            CTX.update(variante=v, cid=cid, resultado=AUSENTE)
            antes = observ.engolidos()["por_operacao"]

            try:
                with usar(m):
                    yield objeto
            except Falha

[truncado em 20000 de 38151 caracteres]

## 23/12 01:50 · sessao fdda6c56c2bb · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: vermelho | bloqueia 4 | fila 5 | proximo: encerrar a causa D com a divida e devolver ao Ronald os recortes separaveis | onde: app/ponto/services/fechamento.py:327

## 1. Diagnóstico dos 300 minutos

**A leitura da sessão está parcialmente certa.** Há uma perda criada pela volta, causada pela combinação da seleção exclusiva da fatia (U1) com a alimentação indiscriminada do DNA da véspera (U2). `app/ponto/services/fechamento.py:327-333` · `app/ponto/services/espelho.py:1204`

Na troca de 19–07 para 06–11:

1. O teste atribui as quatro PKs aos dois vínculos, duas para cada dia. A fatia nova recebe apenas E06:00 e S11:00. `app/ponto/tests/test_ramo2_heranca_vao.py:483-496`
2. O motor recebe o DNA dos dois vínculos. A leitura dos marcos seleciona células por colaborador e data, sem distinguir o vínculo que está sendo apurado. `app/ponto/tests/test_ramo2_heranca_vao.py:411-431` · `app/escala/utils.py:85-109`
3. O juiz interno encontra a véspera com DNA 19–07. A entrada das 06h cabe antes das 07h e a saída das 11h cabe exatamente no envelope de 12 horas previstas mais quatro horas. `app/ponto/turnos.py:83-88,244-246,307-317,1284-1290`
4. O motor atribui o período ao dia anterior. **O descarte acontece em `app/ponto/motor_calculo_v2.py:2848-2849`**, antes de calcular e publicar o período.
5. O O85 deixa de recuperá-lo porque a fatia já declarou aquele dia coberto. `app/ponto/services/fechamento.py:304,994-997`

| Situação do caso injetado | Comp. 11 | Comp. 12 | Total |
|---|---:|---:|---:|
| Expectativa anterior, conforme x_2 | 540 | 0 | 540 |
| Resultado diagnosticado na volta | 240 | 0 | 240 |
| Resposta exigida pelo teste atual | 240 | 300 | 540 | [nao verificado]

Referências. `app/ponto/tests/test_ramo2_heranca_vao.py:483-496` · `app/docs/LEIS.md:155`. Valores efetivamente executados além do diagnóstico fornecido em x_8 [nao verificado].

**Retirar o DNA da véspera resolve essa direção da troca, mas não resolve todas.** Na direção diurno → noturno, se o mapa de DNA ficar vazio, o pareador volta ao template noturno e pode descartar novamente os 300 minutos. Há um teste explícito que exige esse resultado de perda. `app/ponto/motor_calculo_v2.py:989-991` · `app/ponto/turnos.py:1287-1290` · `app/ponto/tests/test_ramo2_heranca_vao.py:946-961`

## 2. Produtor real e contagem na sombra

### Caso da direção noturno → diurno

O teste vermelho injeta o mapa histórico. Portanto, suas quatro batidas, isoladamente, não demonstram que o juiz histórico real atribuiria o segundo par ao vínculo novo. `app/ponto/tests/test_ramo2_heranca_vao.py:490-496`

Existe, entretanto, uma forma alcançável pelas portas reais.

- Vínculo A termina em D, com célula de trabalho e DNA 19–07. B começa em D+1, com DNA 06–11. As portas de vínculo e de geração de células produzem esses fatos. `app/colaboradores/services/vinculo.py:317-330` · `app/ponto/portas/celula.py:1519-1522`
- A registra E19:00/S23:00 em D. B registra E06:00/S11:00 em D+1. O juiz histórico vê o primeiro turno encerrado dentro de D e, por isso, recusa a atribuição do segundo à véspera. `app/ponto/registro_batida.py:223-229` · `app/ponto/turnos.py:1954-1968,1284-1286`
- A fatia de B perde aquele contexto anterior ao selecionar somente as suas PKs. O motor de B continua recebendo o DNA noturno de A e pode descartar o par de 300 minutos. `app/ponto/services/fechamento.py:327-333,955-957` · `app/ponto/services/espelho.py:1204,1245-1248` · `app/ponto/motor_calculo_v2.py:2848-2849`

Trata-se de contraprova estática pela alimentação das portas de produção. Execução dessa combinação específica e existência de colaboradores reais nela [nao verificado].

Há também produtor real de célula sem marcos, pois o DNA de uma folga é criado com `marcos=None`. Isso torna alcançável a condição contrária de U3, na qual a fatia noturna não recebe DNA diurno suficiente para conservar a jornada nova. `app/ponto/management/commands/gerar_celulas.py:85-109`

### Contagem no DIFF já armado

Para as competências 10, 11 e 12, nas quatro empresas, contar por competência e por colaborador distinto.

- Identificar mudança de vínculo, DNA efetivo da véspera, dia julgado das PKs e pares fechados que pertencem à fatia nova. Comparar o período publicado antes/depois, incluindo `periodos_ft`. `app/ponto/services/fechamento.py:225-233,327-376`
- Medir quantas pessoas perdem minutos de pares fechados, quantos dias e quantos minutos. Registrar separadamente deslocamentos entre competências e perdas na soma conjunta. O mensal incorpora trabalhadas, FT e O85 em caminhos próprios. `app/ponto/services/fechamento.py:1031-1042,1209-1211,1370-1385`
- Usar **NOVO − HOJE** como efeito da obra, por pessoa e rubrica. O próprio DIFF distingue essa coluna da deriva do gravado. Listar também os colaboradores sem resposta nas duas leituras. `app/ponto/services/diff_frota.py:101-130`
- Para competência guardada, o devido pode ser calculado em memória com `somente_leitura=True`, `calcular_devido=True`, sem lavratura. `app/ponto/services/fechamento.py:602-606,700,746-763`

O número de pessoas afetadas permanece [nao verificado]. Os 63,07 minutos do dossiê são exposição anterior do O85, segundo o dado fornecido, e servem a outra medição.

### O aviso cobre a perda?

**Apenas parcialmente.** O aviso `etapa=motor` exige que o início cadastral do vínculo esteja na fatia, existam pelo menos duas marcas julgadas naquele dia e nenhum período seja publicado nesse dia. `app/ponto/services/fechamento.py:368-375`

Se o colaborador também tiver um par próprio publicado no dia, por exemplo 18–20, a condição de ausência total do dia deixa de valer. Os 300 minutos anteriores podem desaparecer sem aviso. O mesmo vale para perda numa retomada de vínculo que não coincida com `esc.data_inicio`. `app/ponto/services/fechamento.py:368-375`

## 3. Os 660 minutos com `saida=None`

**A fixture com DNA cruzado expõe um comportamento preexistente do motor.** A ocorrência nas duas árvores foi informada pelo usuário. A saída detalhada dessa execução está truncada em x_8 [nao verificado].

O teste cria: [nao verificado]

- A com 19–07 e pausa 04:30–05:30;
- B com 05:30–13:30;
- DNA de ambos os dias, inclusive os marcos de B, dentro da apuração de A. `app/ponto/tests/test_ramo2_heranca_vao.py:411-431,615-626`

Às 07h, a saída está a 90 minutos do fim da pausa do template antigo e a 90 minutos da entrada declarada no DNA novo. O predicado de absorção admite a igualdade de distâncias e pode consumir a saída final como intervalo. `app/ponto/turnos.py:1217-1232,1364-1377`

O motor possui um caminho deliberado para creditar minutos fechados de um turno ainda aberto, mantendo `saida=None`. Isso explica a coexistência dos 660 minutos e do rótulo aberto. `app/ponto/motor_calculo_v2.py:2920-2944,2960-2992` · `app/ponto/turnos.py:592-605`

O controle sem essa alimentação cruzada cobra os mesmos 660 minutos e a saída correta do turno. `app/ponto/tests/test_ramo2_heranca_vao.py:362-375`

Classificação: saldo de alimentação/pareamento exposto pela fixture. O produtor real dessa divergência específica de saída continua [nao verificado]. A asserção do teste deve permanecer exigindo a saída das 07h. [nao verificado]

## 4. Os três bloqueios anteriores

| Bloqueio x_4 | Julgamento | Asserção relevante |
|---|---|---|
| 1 — mesma jornada admitida em dois vínculos | **Curado na seleção da borda para os casos escritos.** Persiste o novo defeito de reapuração com DNA cruzado. | 468 minutos na antiga, zero na seguinte, também no corte 2. `app/ponto/tests/test_o85_buraco_de_vinculo.py:540-580` |
| 2 — duas fotografias no calendário e O85 | **Curado quanto à inserção entre as leituras originalmente denunciadas.** A consistência integral do ato continua incompleta. | Calendário entrega somente a PK original, preserva as instâncias, e o próximo ato vê a nova saída. `app/colaboradores/tests/test_calendario_le_dia_pago.py:389-413`. O85 conserva 240 minutos no ato e 480 no seguinte. `app/ponto/tests/test_o85_buraco_de_vinculo.py:666-671` |
| 3 — asserções contrárias à L-132 | **Gabarito corrigido, cura reprovada.** | `comp_11=[primeiro], comp_12=[segundo], conjunta=[primeiro, segundo]`. `app/ponto/tests/test_ramo2_heranca_vao.py:490-492`. O teste noturno → diurno está vermelho no x_8. |

Os mutantes M2, M3, M4 e M6 acrescentam falhas específicas aos controles, segundo x_8. A certificação completa dos mutantes depende de controle verde. `CLAUDE.md:172-177` [nao verificado]

## 5. Bloqueios desta volta

### BLOQUEIA 1 — Perda de 300 minutos na fatia nova

É a regressão descrita nos itens 1 e 2. O vínculo novo recebe as PKs corretas, mas o motor pode devolver sua entrada à véspera e descartá-la. O aviso cobre apenas a ausência integral de publicação no primeiro dia. `app/ponto/services/fechamento.py:327-375` · `app/ponto/motor_calculo_v2.py:2848-2849`

### BLOQUEIA 2 — Coerência temporal incompleta nas portas

A folha e o espelho singular ainda carregam as marcas e depois consultam o juiz histórico separadamente. Uma anotação de tipo da mesma PK entre essas leituras pode mudar a atribuição histórica sem produzir PK ausente. A porta real permite alterar esse tipo. `app/ponto/services/fechamento.py:831-835` · `app/ponto/services/espelho.py:1086-1088,1243-1248` · `app/ponto/registro_batida.py:343-380`

Sob a mesma preocupação, o calendário passa a conservar a fotografia das marcas, mas o provedor de `ultima_batida` continua consultando o fato atual. Esse fato é capaz de alterar o fechamento de uma saída absorvida como pausa. `app/ponto/services/espelho.py:1239-1248` · `app/ponto/turnos.py:1141-1159`

O RED de inserção comprova a identidade das PKs entregues ao motor e dos objetos apresentados, sem cobrar essa decisão posterior de fechamento. `app/colaboradores/tests/test_calendario_le_dia_pago.py:389-400`. Impacto efetivo [nao verificado].

### BLOQUEIA 3 — Cópias do O85 encolhem a janela disponível

O relato afirma que a passada conserva o pad anterior. Há diferença concreta entre os limites.

- A carga inicial termina em `fim+1`, às 23:59:59. `app/ponto/janelas.py:12-19`
- A passada órfã admite até `ultimo_orfao+2`, à meia-noite, inclusive. `app/ponto/services/fechamento.py:1002-1008`
- A consulta fresca anterior, apresentada em x_2, alcançava esse instante. A cópia proveniente da primeira janela não o contém.

Se o último dia da competência for órfão, uma entrada naquele dia às 23:30 e uma saída às 00:00 de D+2 cabem no envelope de 26 horas do pareador. A marca de saída pode estar na resposta histórica, mas faltar na lista que alimenta o O85. `app/ponto/turnos.py:390,1440-1463,3238-3245` · `app/ponto/services/fechamento.py:1006-1021`

A porta de registro produz essas marcações, inclusive para jornadas longas. `app/ponto/registro_batida.py:223-229` · `app/escala/models.py:27,38`. A reprodução do minuto final desse caso [nao verificado]. A diferença de universo impede certificar o recorte como equivalente.

### BLOQUEIA 4 — Entrega obrigatória incompleta

O dado x_8 informa recorte com oito falhas/erros e suíte com 17 vermelhos. O DIFF por pessoa das três competências não consta do dado fornecido. O portão exige suíte verde e cumprimento do pronto da fatia. `CLAUDE.md:166-177` · `app/docs/CORTES.md:1200-1202`

Conferência dos erros:

- **`timezone`** pertence ao teste. O ajudante usa `timezone.override` sem importação disponível nesse escopo. `app/ponto/tests/test_premarcacao_sem_marcos.py:1-12,386-407`
- **`copy`** pertence ao arnês sem banco. A produção importa `copy`, enquanto o ambiente que extrai a função mensal não o fornece. `app/ponto/services/fechamento.py:12,834` · `app/ponto/tests/test_razao_sobra_fechamento.py:139-159`
- **`celulas`** pertence ao dublê de `eh_dia_trabalho` que não aceita argumentos nomeados. `app/ponto/tests/test_ramo2_heranca_vao.py:895-901` · `app/ponto/motor_calculo_v2.py:2755`
- **Catraca de vigência:** as novas comparações com `esc.data_inicio` acionam literalmente o detector existente. `app/ponto/services/fechamento.py:368-369` · `app/folha/tests/test_e4_parte5_dinheiro.py:127-141`

A competência guardada conserva sua proteção. A competência exportada sem guarda possui caminho de escrita do mensal, inclusive por `save()` e `update()`. Alteração efetiva de gravado exportado pela volta [nao verificado]. `app/ponto/services/fechamento.py:811-813,1339-1385`

**Except/fallback novos no diff: 0.** O ramo novo de vigência usa a autoridade existente, e a ausência de mapa ou marca não autoriza derivar um novo dia civil. `app/ponto/services/fechamento.py:247-251,327-333` · `app/ponto/services/espelho.py:1084-1093`

## 6. O que pode ser separado sobre a main

| Pedaço | Decisão | Dívida J que baixa |
|---|---|---:|
| `turnos.py::CargaDaJanela.batidas_de` + `calendario.py::contexto_calendario` + `espelho.py::resumo_abertos_do_periodo/autoridade_do_periodo` | Separável da seleção da fatia. Cura a divergência de PKs e protege os objetos da grade e Flip. A ressalva de `ultima_batida` impede certificação integral imediata. `app/ponto/turnos.py:3348,3411-3415` · `app/ponto/services/espelho.py:393-400,1084-1093,1239-1248` | 0 |
| `fechamento.py::recalcular_fechamento_mes`, cópias O85 | Separável da virada. Cura a segunda consulta de marcas, porém permanece bloqueado pela diferença de envelope. `app/ponto/services/fechamento.py:831-835,1002-1008` | 0 |
| Descoberta e apropriação O85 pelo dia julgado | Dois lugares J efetivamente substituídos. A descoberta depende da cobertura produzida pela fatia. A segurança de pousá-los sobre a seleção antiga permanece [nao verificado]. `app/ponto/services/fechamento.py:304,994-997,1031-1042` | 2, se certificados |
| `fechamento.py::apurar_por_fatia`, seleção pelo dono da borda | Cura a duplicação demonstrada no x_4, mas provoca perda quando a reapuração interna devolve outro dia. `app/ponto/services/fechamento.py:225-233,327-333` | 1, se certificado |
| DNA da véspera na folha e espelho | Recupera os 300 minutos no sentido diurno → noturno e abre a perda no sentido contrário. Bloqueado. `app/ponto/services/fechamento.py:795,951` · `app/ponto/services/espelho.py:1204` · `app/ponto/tests/test_o85_buraco_de_vinculo.py:628-638` | 0 |
| Retirada dos dois juízos da virada | Dependente da seleção substituta conservar todos os pares. A retirada isolada não está provada. O motor ainda possui a leitura dos dois juízos. `app/ponto/motor_calculo_v2.py:2774,2813-2828` | 0 |

**Nenhum pedaço está certificado para entrar imediatamente.** O reaproveitamento mais próximo de um recorte autônomo é o calendário. Sua certificação sobre a main permanece [nao verificado].

A catraca textual da cópia contém 25 lugares J, pela contagem das ocorrências registradas. A baixa da causa D é de três lugares, condicionada à cura no ar. Portanto, na decisão de encerrar sem pousar D, a dívida de referência continua **28**. `app/ponto/tests/test_contract_no_batida_date.py:173-341` · `app/docs/CORTES.md:1189-1202`

## 7. Existe cura pequena fora do motor?

Existe uma alteração pequena capaz de curar o exemplo noturno → diurno, restringindo o DNA da véspera ao vínculo dono da fatia. Com o DNA diurno do dia novo presente, o mapa fica sem marcos da véspera e o par recebe seu próprio dia. `app/ponto/turnos.py:1287-1290` · `app/escala/utils.py:85-109`

Entretanto, ela derrubaria precisamente:

- `test_RED_L132_espelho_le_dna_diurno_da_vespera_para_conservar_300_minutos`;
- `test_RED_L132_folha_le_dna_da_vespera_fora_do_envelope_no_corte_2`.

Nesses dois testes, o vínculo novo é noturno e suas células de folga não possuem marcos. Remover o DNA diurno anterior deixa o template noturno decidir novamente pela véspera. `app/ponto/tests/test_o85_buraco_de_vinculo.py:597-638`

O efeito esperado é recuperar 300 minutos numa direção e perder 300 na outra. A execução dessa alteração [nao verificado]. **A cura geral de poucas linhas fora do motor permanece [nao verificado].**

## 8. Opções para Ronald

| Opção | Efeito em minutos | Dívida |
|---|---|---:|
| **A — Encerrar D e seguir para E. Recomendada.** | Preserva os números da main, inclusive suas divergências anteriores. Evita introduzir a perda demonstrada de 300 minutos. `app/ponto/services/fechamento.py:327-333` | **28 J**, três de D pendentes. |
| B — Aproveitar somente o calendário, após certificação do recorte separado | Corrige a identidade das marcações apresentadas e apuradas. Efeito monetário na sombra [nao verificado]. `app/colaboradores/tests/test_calendario_le_dia_pago.py:389-400` | **28 J** |
| C — Devolver ao chat a correção da alimentação da fatia, para decisão futura | Exigiria preservar simultaneamente os 468 minutos da véspera e os 300 minutos da jornada nova, nos dois sentidos da troca. `app/ponto/tests/test_o85_buraco_de_vinculo.py:540-638` | **28 J agora**, podendo chegar a 25 com cura certificada. |

O aval fornecido em x_3 encerra a última volta em caso de novo bloqueio. A opção C fica registrada como dívida para decisão de Ronald.

### Fila — 5

1. Pad físico e sobreposição de vigências sem célula. `app/ponto/services/fechamento.py:264-304,327-333`
2. Igualdade final da lavra do oráculo com o mensal. `app/ponto/services/fechamento.py:1414,1477` [nao verificado].
3. Segunda consulta histórica na montagem do espelho. `app/ponto/services/espelho.py:485,1243`
4. Alerta de interjornada de quatro horas, cuja emissão o RED de geometria ainda precisa comprovar. `app/ponto/tests/test_premarcacao_sem_marcos.py:320-324`
5. Plantão de 660 minutos com saída aberta exposto pela fixture de DNA. `app/ponto/tests/test_ramo2_heranca_vao.py:615-626`

**Veredito final:** causa D inteira reprovada. Dívida de referência **28 lugares J**, dos quais três permanecem pendentes da causa D. `app/docs/CORTES.md:1193,1200-1202`

Nenhum arquivo foi criado, editado ou apagado.

## 23/12 01:50 · sessao 66a6be8bd71d · CRON-NAO-CABE-SOMBRA-155-MIN · verificador · origem=Code

RESUMO: verde | proximo: volta 1, medir a economia de HE e CXR | onde: app/docs/CORTES.md:604

**Verde para abrir e medir.** A construção permanece condicionada ao resultado da primeira volta e à ENTRADA-DE-OBRA item (4). `app/docs/CORTES.md:604`, `CLAUDE.md:273-282`, anexo x_2.

## 1. Cortes e leis vivas

- **SOMBRA-NAO-CABE-ENCURTAR-O-BLOCO:** compatível. O corte manda identificar o crescimento e fazer a *“cura na origem, nao na agenda”*. A ordem (2), referente ao incremental e ao portão do deploy, continua pendente conforme `bin/deploy.sh:144`. `app/docs/CORTES.md:604`.
- **ENSAIO-MEDE-ANTES-2312-0145:** a tabela fornecida responde às cinco perguntas e declara a economia recuperável ainda desconhecida. O texto integral desse corte na cópia permanece [nao verificado]. Anexo x_2, linhas 1244-1252.
- **Moratória de ferramenta:** respeitada pelo recorte nos dois serviços existentes. *“Instrumento novo so por bug provado travando a fila.”* `app/docs/PROMPTS.md:3502`. A moratória segue vigente em `.claude/skills/fila-e-dossie/SKILL.md:29`.
- **Moratória de lei:** a cura de desempenho cabe no corte existente. *“Lei nova so nasce de corte LITERAL do Ronald.”* `app/docs/LEIS.md:140`.

## 2. ENTRADA-DE-OBRA

| Pergunta | Resposta e trecho decisivo |
|---|---|
| **1. Já faz?** | Já lavra os resultados pedidos, mas calcula trabalho excedente. HE comenta *“89 dias para uma competencia de 31”*. CXR registra e descarta itens fora da competência. `app/ponto/services/he_pendente_lavrado.py:76-87`, `app/ponto/services/cxr_na_lista.py:85-97`. |
| **2. Quanto afeta?** | 41,4 min/noite de custo dos comandos, economia recuperável [nao verificado]. O anexo x_2:1252 declara *“0 colab e 0 minuto de folha”*. FOLHA-ESTRATIFICA diz *“Vale para toda abertura, LACO e BO”*, mas sua estratificação por competência não mede duração de cron. A abertura excepcional deste recorte decorre do aval literal de Ronald em x_1. `app/docs/CORTES.md:798`, `CLAUDE.md:263-269`. |
| **3. Cabe em saída existente?** | A medição cabe na sonda e no histórico existentes. *“medir QUEM cresce exige a duracao POR COMANDO”*. O defeito de desempenho permanece nas lavras. `bin/sombra.sh:504-524`. |
| **4. Depende de juiz em obra?** | Existe dependência concreta, tratada abaixo. *“A obra muda ou consome juiz, celula ou entrada de juiz que outra obra viva ainda esta unificando? Se sim, nao abre: vira fatia k/N da dona.”* `CLAUDE.md:273-276`. |
| **5. Teto escrito?** | Sim. Duas voltas, primeira somente de medida, encerra abaixo de 15 min/noite. Anexo x_2:1252. *“toda obra nasce com o teto escrito no contrato”*. `CLAUDE.md:278-282`. |

**Colisão com a DIA:** as duas lavras chamam `espelho_do_colab`, que chama `autoridade_do_periodo`, que por sua vez consome `apurar_por_fatia` do fechamento. `app/ponto/services/he_pendente_lavrado.py:85-87`, `app/ponto/services/cxr_na_lista.py:76-77`, `app/ponto/services/espelho.py:1307-1309,1224-1233`.

A medida pode observar esse caminho existente. Uma volta 2 que altere a autoridade compartilhada ou sua entrada colide com a DIA e cai no item (4). A causa D da DIA já está em construção conforme `app/docs/BACKLOG.md:1943`. A existência de uma cura disjunta e equivalente permanece [nao verificado].

## 3. Volta 2 e invariantes

**Mão única. Construtor Codex.** O classificador contém `_PASTAS = ('ponto', 'folha', 'migrations')` e retorna mão única pelo segmento do caminho. `bin/mao_unica.py:26,233-241,280-284`. A atribuição ao Codex decorre de `CLAUDE.md:329-335` e `bin/codex_pergunta.sh:317-338`.

O rito exige dossiê, censo, mutantes, revisão e opus final. `CLAUDE.md:177-178`, `.claude/skills/fila-e-dossie/SKILL.md:34-35`.

Atos a preservar:

| Ato | Trecho literal decisivo |
|---|---|
| Revogação da recusa HE | `dry_run=not aplicar` e nova medição após revogação. `app/ponto/services/he_pendente_lavrado.py:164-177,195-209`. |
| Recálculo e atomicidade | *“As três escritas têm o mesmo commit”*, seguido de `recalcular_por_evento(... apos_lavra=relavrar_colaborador, no_atomic_do_ato=True)`. `app/ponto/portas/he.py:542-550`. |
| MetricaSnapshot HE | *“A atualização parcial conserva o carimbo do lote.”* `app/ponto/services/he_pendente_lavrado.py:238-257`. |
| MetricaSnapshot CXR | *“UM MetricaSnapshot por dia, idempotente”*, escopo frota, numerador, denominador e detalhe integral. `app/ponto/services/cxr_na_lista.py:142-148`. |
| Contadores CXR | *“fora_da_competencia, nunca some sem numero”*. `app/ponto/services/cxr_na_lista.py:85-118,125-135`. |
| Frescor HE | *“o cron lavra a de hoje PRIMEIRO e a anterior logo depois”*. A foto anterior ausente ou mais antiga é contada pelo vigia. `app/ponto/services/he_pendente_lavrado.py:349-373`, `bin/placar_code.sh:187-193`. |

O recorte existente `periodo_exato` também limita a apuração ao último dia encerrado. Sua equivalência para essas duas lavras permanece [nao verificado]. `app/ponto/services/espelho.py:1277-1278,1302-1307`.

## 4. `fora_da_competencia`

- **O que conta:** itens publicados pelo motor fora da competência solicitada. Chegada e saída do mesmo dia podem contar separadamente. Os itens são descartados da lista daquela competência. `app/ponto/services/cxr_na_lista.py:11-15,85-97`.
- **Quem lê diretamente:** o comando imprime `d['fora_da_competencia']`, o snapshot guarda o detalhe integral e o teste exige `self.assertEqual(lav['fora_da_competencia'], 4)`. `app/ponto/management/commands/lavrar_cxr_do_motor.py:35-36`, `app/ponto/services/cxr_na_lista.py:145-148`, `app/ponto/tests/test_cxr_tela_le_o_motor.py:227-237`.
- **Leitores funcionais:** a lista C12 lê `itens`. O leitor do dono usa `cobertos` e `itens`, devolvendo `None` quando a competência não está coberta. `app/escala/services/cadastro_realidade.py:446-465`, `app/ponto/services/cxr_na_lista.py:165-184`.
- **Se cair a zero:** muda a saída do comando, o detalhe lavrado e a resposta do teste citado. Se `itens` e `cobertos` permanecerem iguais, os leitores funcionais identificados mantêm suas respostas. Outros consumidores indiretos permanecem [nao verificado]. `app/ponto/management/commands/lavrar_cxr_do_motor.py:35-36`, `app/ponto/services/cxr_na_lista.py:145-184`, `app/ponto/tests/test_cxr_tela_le_o_motor.py:237`.

**Fila para eventual volta 2:** provar ausência de colisão com a DIA, igualdade integral das duas lavras e dos atos de HE, incluindo o contador de itens descartados e a prova de frescor. `CLAUDE.md:273-282`, `app/ponto/services/cxr_na_lista.py:85-135`, `app/ponto/services/he_pendente_lavrado.py:164-257,349-373`.

Ganho efetivamente recuperável e equivalência da futura cura [nao verificado].

## 23/12 01:49 · sessao ae27dd06aa3b · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: verde | proximo: despachar a sonda na sombra apos o ensaio, preservando a vez de D e E | onde: app/docs/CORTES.md:1203

## 1. Conformidade com a lei viva

- **DIA-POR-CAUSA-V3:** compatível. O item (1) determina: “A sessao roda na sombra, so leitura, comps 11 e 12” (`app/docs/CORTES.md:1203`). O novo aval autoriza expressamente a medida complementar de impacto em memória.
- **Proibido do V3:** respeitado. “construtor de A ou de B antes do item (1) voltar ao chat; juiz novo; mudar regra de calculo junto com a troca de leitura” (`app/docs/CORTES.md:1215`).
- **Causa D:** preservada. O corte fornecido determina “A causa E vem logo depois” e mantém a B “sem !”. (`x_2_registros_citados.txt:31-35`). Registro atualizado na cópia local: [nao verificado].
- **ENTRADA-DE-OBRA e FOLHA-ESTRATIFICA:** a medida atende à pergunta “Colabs e dias medidos pela funcao real, e minutos por comp”. O limite de 10 colaboradores permanece aplicável à decisão posterior (`CLAUDE.md:263-269`).
- **CODEX item 2:** o despacho cabe ao Codex. “Sessao principal nao faz sonda, DIFF de leitura nem contagem inline” (`CLAUDE.md:338`).
- **BANCO SOMBRA e ZONAS INVIOLÁVEIS:** observar `config.settings.sombra`, universo de `batidas_apuraveis`, UTC-3 e saída sem dados pessoais (`CLAUDE.md:127-139,159`).

## 2. Conferência das premissas

| Premissa | Veredito e trecho literal |
|---|---|
| 188 pessoas e 4.713 dias na comp 11 | CONFERE. “diverge em 188 pessoas e 4.713 dias na 11” (`app/docs/RELATO.md:1057`). |
| Origem inferida | CONFERE. “inferido, nao medido” (`app/docs/RELATO.md:1057`). |
| Quatro lugares da causa B | CONFERE. “os 3 lugares de _periodos_pelo_marco e o do fallback de calcular_mes [...] 4 lugares” (`app/docs/CORTES.md:1206`). |
| Caso col382 | CONFERE como caso registrado. “`21/09 00:00`, marco `23:50` de 20/09, saida `07:50`” (`app/ponto/tests/test_o93_dia_da_jornada.py:19`). Reprodução atual no banco: [nao verificado]. |

O mecanismo também confere. O motor forma a lista com `dias = {localizar(b.timestamp).date() for b in batidas` e depois procura `cel = cels.get((cid, dia))` (`app/ponto/motor_calculo_v2.py:635-671`). Um dia atribuído pelo juiz que esteja ausente dessa lista pode deixar de ser consultado.

**Ressalva:** a hipótese de que os 4.713 dias sejam exclusivamente batidas após a meia-noite continua [nao verificado]. O RELATO registra exposição, e o código original da sonda de 22/12 não foi fornecido (`app/docs/RELATO.md:1055-1057`).

## 3. Simulação em memória

**Permitida.** A lei exige que a “Sonda chama a FUNCAO REAL (interceptando a escrita), nunca reconstroi a chamada” (`.claude/skills/cura-e-selos/SKILL.md:18`).

A porta existente monta a árvore como somente leitura, com `-v "$ARVORE:/app:ro"` (`bin/sonda_leitura.sh:238`). A substituição temporária da função dentro do processo da sonda é compatível com esse limite.

Duas precisões para a medida:

- O resultado do item (2) será impacto da simulação. O DIFF da eventual construção e sua certificação continuam sujeitos ao V3 e à L-110 (`app/docs/CORTES.md:1201-1203`, `app/docs/LEIS.md:138`).
- Nos três lugares de reserva, distinguir chave ausente no mapa de ausência de resposta do juiz. O mapa guarda somente batidas cujo tipo gravado começa com `E` (`app/ponto/motor_calculo_v2.py:993-1003`). As três reservas estão nas linhas 743, 744 e 2798 do mesmo arquivo.

## 4. Cortes omitidos

Nenhum bloqueio identificado na medida pedida.

**Fila de citações e redação:**

- Citar MOTOR-14-VOLTA, item (2), que mantém os 15 pares como RED pela regra, e MOTOR-VIRA-FATIA-V4, item (1), cujo portão rege a futura construção (`app/docs/CORTES.md:962,890`).
- Registrar a correção dos 4.713 dias mediante nova linha explicativa no RELATO, preservando a história. A regra determina “secao escrita nao se reescreve” (`.claude/skills/relato-e-pendentes/SKILL.md:17`).

Os números novos, o motivo de cada reserva e a dimensão efetiva da cura B permanecem [nao verificado] até a execução da sonda.

## 23/12 01:49 · sessao d12019d231cf · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: Code rodar suite e certificar mutantes, seguido do opus | onde: app/ponto/tests/test_dia_batida_c1.py:41

## Cura entregue

- **T1.** A guarda consulta T1 exatamente uma vez, com `tentativa=(ts, 'E')`, e recebe o dia julgado. A gravação continua exigida e a janela de colisão continua dispensada. `app/ponto/tests/test_dia_batida_c1.py:48-59`
- **T2.** O dublê responde à consulta conjunta das competências 11 e 12, somente com novembro exportado. Permanecem as asserções de recusa, tipo preservado, mensagem e ausência de atualização dos turnos. `app/ponto/tests/test_dia_batida_leitores_c10.py:23-49`
- **T3.** A expectativa de consultas passou de `[11]` para `[{11, 12}]`, conforme autorização expressa de T2. Nenhuma asserção de negócio foi afrouxada. `app/ponto/tests/test_dia_batida_leitores_c10.py:47`

**LEI-AKITA** — juizes novos=0, padrao=Policy Enforcement Point. `app/ponto/registro_batida.py:215`

**except/fallback novos no diff: 0, esperado 0.** `app/ponto/tests/test_dia_batida_c1.py:48`, `app/ponto/tests/test_dia_batida_leitores_c10.py:23`

## RED-CERTO

Ensaio local em memória com C1, C10, C4 e causa E teve **62 testes passando**. Os quatro mutantes abaixo produziram uma falha de asserção cada, com zero erros. [nao verificado]

| Mutante | Alteração na regra | Asserção que o mata |
|---|---|---|
| M1 | Substituir a consulta a T1 por `dia_da_guarda = data_turno`. `app/ponto/registro_batida.py:214` | T1 chamado zero vezes. `app/ponto/tests/test_dia_batida_c1.py:58` |
| M2 | Consultar `_janela_oposto` mesmo sem opostas. `app/ponto/registro_batida.py:148` | Janela consultada indevidamente. `app/ponto/tests/test_dia_batida_c1.py:57` |
| M3 | Trocar `(data_turno, _dloc)` por `(data_turno,)`. `app/ponto/janelas.py:102` | Somente novembro consultado. `app/ponto/tests/test_dia_batida_leitores_c10.py:47` |
| M4 | Trocar `(data_turno, _dloc)` por `(_dloc,)`. `app/ponto/janelas.py:102` | Flip indevidamente autorizado. `app/ponto/tests/test_dia_batida_leitores_c10.py:47` |

## T4 — Censo

Varredura textual e por AST de 2.748 arquivos Python sob `tests/`. Nenhum outro dublê incompatível identificado. Os seguintes candidatos já atendem ao contrato vigente.

| Local | Motivo |
|---|---|
| `app/ponto/tests/test_dia_batida_leitores_c4.py:34` | Conserva `.first()` para ensaio anterior e implementa `values_list()` para a consulta conjunta. |
| `app/ponto/tests/test_dia_causa_e_guarda.py:27` | Representa ambos os contratos de consulta e fornece T1. |
| `app/ponto/tests/test_dedup_retratada_c2.py:74` | Fornece T1 inclusive no cenário institucional. |
| `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:104` | Informa `data_turno` na escrita manual. |
| `app/ponto/tests/test_juiz_unico_eventos.py:805` | Informa `data_turno` na escrita sob guarda. |

Diff restrito aos dois ARQUIVOS autorizados. Suite inteira com banco e certificação pelo Code e pelo Opus [nao verificado]. [nao verificado]

## 23/12 01:41 · sessao 18b66e75a792 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: vermelho | proximo: conferir a cura e resolver dois dublês fora dos ARQUIVOS autorizados | onde: app/ponto/tests/test_dia_batida_c1.py:41

## Cura entregue

- F6 consulta as competências física e julgada em uma única consulta de mensais, preservando o motivo da recusa. `app/ponto/janelas.py:87`
- O escritor consulta T1 após a deduplicação, quando exige guarda e ainda precisa do dia. `dia_da_guarda` fica separado dos dias da relavra. `app/ponto/registro_batida.py:207`
- Lote, aprovação individual, materialização retroativa e Resolver transportam o dia conhecido. `app/ponto/views.py:1817`, `app/ponto/services/justificativa.py:427`, `app/ponto/services/justificativa.py:767`, `app/ponto/services/veredito_celula.py:593`
- A materialização transporta a âncora validada das respostas de hora e data-hora. `app/chamados/services/materializacao.py:1759`, `app/chamados/services/materializacao.py:1884`
- A exceção de chamado devolve a recusa do escritor. `app/chamados/services/acoes_chamado.py:52`
- O evento exige dias julgados quando recebe um instante de batida. A justificativa avulsa normaliza seu representante administrativo. `app/ponto/services/fechamento.py:2267`, `app/ponto/services/justificativa.py:354`
- Retiradas as duas funções mortas de adesão e suas dependências de fixture. `app/ponto/services/adesao.py:31`, `app/ponto/tests/test_dia_causa_e_guarda.py:462`

**LEI-AKITA** — juizes novos=0, padrao=Policy Enforcement Point. `app/ponto/janelas.py:87`, `app/ponto/registro_batida.py:215`, `app/core/juizes.py:324`

**except/fallback novos no diff: 0, esperado 0.** A consulta a T1 e o transporte da âncora declarada seguem o contrato do brief. `app/ponto/registro_batida.py:210`, `app/chamados/services/materializacao.py:782`

## RED-CERTO

Ensaio local da base com os testes novos e o selo C4 ampliado deu 20 falhas de asserção, incluindo subcasos, e zero erros. Na cópia construída, os 30 testes da causa E passam em memória. A certificação pelo Code permanece [nao verificado]. [nao verificado]

### Matriz da guarda

| Caso | Resultado na BASE | Asserção |
|---|---|---|
| E1 | RED, cria saída indevida | `assertIsNone(batida)` — `test_dia_causa_e_guarda.py:58` |
| E2/E3 | Controle verde | Recusa por qualquer competência aprovada ou exportada — `test_dia_causa_e_guarda.py:63` | [nao verificado]
| E4 | RED, omite T1 | Consulta ao juiz e conservação dos dias da relavra — `test_dia_causa_e_guarda.py:71` |
| E5 | Controle verde | F6 de dezembro preservada apesar do TXT de novembro — `test_dia_causa_e_guarda.py:97` | [nao verificado]
| E6 | Controle verde | Vetos separados de tranca, holerite e guarda — `test_dia_causa_e_guarda.py:105` | [nao verificado]
| E7 | Controle verde | Marca de chão gravada — `test_dia_causa_e_guarda.py:118` | [nao verificado]
| E8 | RED na guarda | Recusa da saída do vínculo anterior — `test_dia_causa_e_guarda.py:129` |
| E8, T1 real | Controle verde | 420 e 170 minutos brutos nos respectivos dias — `test_dia_causa_e_guarda.py:139` | [nao verificado]
| E9 | Controle verde | Marca sem reclamante autorizada pelo dia físico — `test_dia_causa_e_guarda.py:156` | [nao verificado]
| E10 | RED, cria desconhecida | Recusa antes de consultar mensais — `test_dia_causa_e_guarda.py:163` |
| E11 | Controle verde | Identidade preservada no reenvio — `test_dia_causa_e_guarda.py:170` | [nao verificado]
| E12 | Controle verde | Competências distintas das datas administrativas — `test_dia_causa_e_guarda.py:178` | [nao verificado]

### RED por porta

| Porta | Falha na BASE | Teste | [nao verificado]
|---|---|---|
| Lote | Anuncia aprovação | `test_dia_causa_e_guarda.py:184` |
| Aprovação individual | Cria marca indevida | `test_dia_causa_e_guarda.py:220` |
| Materialização retroativa | Cria marca indevida | `test_dia_causa_e_guarda.py:220` |
| Resolver legado | Cria marca indevida | `test_dia_causa_e_guarda.py:248` |
| Resposta de hora | Omite dia validado da guarda | `test_dia_causa_e_guarda.py:266` |
| Primeira entrada data-hora | Omite dia validado da guarda | `test_dia_causa_e_guarda.py:290` |
| Exceção de chamado | Anuncia sucesso ou perde motivo da recusa | `test_dia_causa_e_guarda.py:306`, `test_dia_causa_e_guarda.py:329` |
| Flip sem dia | Chega à anotação | `test_dia_causa_e_guarda.py:344` |
| L-111 | Símbolo morto presente | `test_dia_causa_e_guarda.py:462` |

### Eventos

| Caso | Resultado na BASE | Teste | [nao verificado]
|---|---|---|
| F1 | Controle verde, novembro | `test_dia_causa_e_guarda.py:381` | [nao verificado]
| F2 | Controle verde, união física e julgada C13 | `test_dia_causa_e_guarda.py:406` | [nao verificado]
| F3 | Controle verde, aware seleciona novembro | `test_dia_causa_e_guarda.py:413` | [nao verificado]
| F4 | Controle verde, naive seleciona dezembro | `test_dia_causa_e_guarda.py:420` | [nao verificado]
| F5 | RED, falta `ValueError` nos quatro subcasos | `test_dia_causa_e_guarda.py:427` |
| F6 | Controle verde, nenhuma competência | `test_dia_causa_e_guarda.py:437` | [nao verificado]
| F7/F8 | Controles verdes, intervalo nas duas ordens | `test_dia_causa_e_guarda.py:442` |
| F9 | Controle verde, registra falha e continua | `test_dia_causa_e_guarda.py:447` | [nao verificado]
| F10 | Controle verde, C13 propaga falha | `test_dia_causa_e_guarda.py:455` | [nao verificado]

## Mutantes para a sessão

Os oito mutantes foram ensaiados localmente em memória e produziram falhas de asserção. Patches reproduzíveis:

| Mutante | Patch | Asserção que o mata |
|---|---|---|
| M1 | Remover `dia_da_guarda=j.data_turno,` em `app/ponto/views.py:1817` | Lote deve recusar — `test_dia_causa_e_guarda.py:214` |
| M2 | Trocar `else (data_turno, _dloc)` por `else (data_turno,)` em `app/ponto/janelas.py:102` | E2 recusa pela competência física — `test_dia_causa_e_guarda.py:63` |
| M3 | Trocar a recusa de dia desconhecido por `data_turno = ...` em `app/ponto/janelas.py:98` | E10 exige ausência da marca — `test_dia_causa_e_guarda.py:163` |
| M4 | Trocar `if not fato_de_chao:` por `if True:` em `app/ponto/registro_batida.py:207` | E7 exige marca gravada — `test_dia_causa_e_guarda.py:118` |
| M5 | Passar `data_turno=dia_da_guarda` à `_fechamento_por_evento` em `app/ponto/registro_batida.py:236` | E4 exige somente os dias anteriores à cura — `test_dia_causa_e_guarda.py:76` |
| M6 | Substituir a expressão aware por `quando.date()` em `app/ponto/services/fechamento.py:1907` | F3 exige 20/11 — `test_dia_causa_e_guarda.py:413` |
| M7 | Trocar a seleção por `dias_da_jornada or (quando,)` em `app/ponto/services/fechamento.py:2312` | F6 exige nenhuma relavra — `test_dia_causa_e_guarda.py:437` |
| M8 | Restaurar as duas funções de adesão da BASE em `app/ponto/services/adesao.py:31` | Selo L-111 exige ausência dos símbolos — `test_dia_causa_e_guarda.py:462` |

## Catraca e custo

- Dívida J medida na cópia **25 → 22**, com as três transições autorizadas. `app/ponto/tests/test_contract_no_batida_date.py:257`, `app/ponto/tests/test_contract_no_batida_date.py:340`, `app/ponto/tests/test_contract_no_batida_date.py:341`
- Medida lexical conservada em B1=44 e derivacações=47. `app/core/tests/test_medida_turno_do_par.py:280`
- O selo C4 cobra uma consulta conjunta aos mensais. `app/ponto/tests/test_dia_batida_leitores_c4.py:19`
- O selo das entradas F6 cobra a presença do dia nas três portas de marca. `app/ponto/tests/test_contract_no_batida_date.py:435`

## Quem mais lê

| Leitor | Efeito |
|---|---|
| `app/api/views.py:659` | Escrita de chão dispensada da F6. |
| `app/api/views_core.py:648` | Escrita de chão dispensada da F6. |
| `app/ponto/services/triagem_batida.py:715` | Conserva a passagem pelo escritor de chão. |
| `app/chamados/services/regularizacao_ext.py:67` | Conserva a dispensa da guarda pelo contrato da porta. |
| `app/colaboradores/services/calendario.py:155` | Conserva carga histórica compartilhada e memo dos fechos. |
| `app/escala/management/commands/lavrar_foto_folgas.py:92` | Usa a entrada administrativa pelas datas declaradas. |
| `app/ponto/services/flip_batida.py:72` | F6 recusa dia desconhecido. |
| `app/ponto/services/flip_batida.py:102` | Representante físico já normalizado. |
| `app/ponto/services/veredito_celula.py:660` | Representantes físicos já normalizados. |
| `app/ponto/services/par_relampago_na_lista.py:110`, `:361`, `:536` | Conservam projeções físicas para vínculo, oferta e revisão. |
| `app/ponto/registro_batida.py:48` | Conserva a distância física usada na coalescência. |
| `app/ponto/services/fechamento.py:1929`, `:1946`, `:2422` | Conservam normalização administrativa, seleção de competência e união C13. |

O censo nominal confirmou zero chamador produtivo externo das duas funções mortas de adesão. `ids_com_adesao` segue consumido nas listas. `app/ponto/services/adesao.py:32`, `app/api/views_mensageria.py:1254`, `app/escala/services/furos_diarios.py:231`, `app/colaboradores/services/situacional.py:115`

## Pendências ao encerrar a volta

Os ensaios selecionados em memória passaram em 105 testes. A inteira permanece vermelha por dois dublês fora da lista de arquivos autorizados: [nao verificado]

1. `app/ponto/tests/test_dia_batida_c1.py:41` — o dublê precisa fornecer T1 para a escrita sob F6, conforme a regra E2.
2. `app/ponto/tests/test_dia_batida_leitores_c10.py:23` — o dublê aceita somente a consulta mensal individual anterior. Precisa representar a consulta conjunta.

Suite com Django/banco, tetos efetivos de consultas, DIFF das competências 10, 11 e 12, impacto monetário e homologação pelo Opus [nao verificado]. [nao verificado]

A volta retorna ao chat para decisão sobre os dois arquivos fora do escopo.

## 23/12 01:32 · sessao 77b05bcbd1f8 · CRON-NAO-CABE-SOMBRA-155-MIN · leitura · origem=Code

RESUMO: achado | proximo: leitura e decisao do Ronald | onde: app/docs/BACKLOG.md:890

**OBRA CRON-NAO-CABE-SOMBRA-155-MIN — ENSAIO-MEDE-ANTES-2312-0145**

O crescimento persiste. Entre 05 e 22/12, o ensaio cresceu **127,4 s/dia**, dos quais **116,8 s/dia** vieram dos comandos do bloco. Há nove pousos com espera mensurável, somando **781 minutos e 8 segundos**, além dos casos incompletos e das recusas de deploy. Fontes `app/logs/placar.jsonl`, `logs/sombra/resultado_hist` e `logs/deploy/historico.log` (x_1, x_2, x_4).

Leitura compatível com o escopo do aval e com `CLAUDE.md:31-32,159,326-332` e `app/docs/CORTES.md:604`. Os números de linha originais dos logs de produção e a conferência do hash por Git estão [nao verificado]. As referências aos logs abaixo usam os arquivos de origem identificados pelos anexos.

## (1) Onde está o tempo

### Tempo por etapa

A série cobre 27/11 a 22/12. Há 23 noites com decomposição coerente da corrida inteira. A corrida de 23/12 fornece horários intermediários por `mtime` (x_1 e x_3).

| Parte | Noites com registro | Menor / mediana / maior (s) | Fonte e alcance |
|---|---:|---:|---|
| Espera da trava | 26 | 0 / 0 / 1800 | `logs/sombra_espera.jsonl`. Somente corridas inteiras coerentes 0 / 0 / 635. `bin/sombra_trava.sh:27-35` |
| Dump | 1 | 11 / 11 / 11 | Intervalo da largada ao fim dos dois dumps, incluindo inicialização. `logs/sombra/dumps/{juliani,public}_agora.dump`, x_3. `bin/sombra.sh:327-336` |
| Restauração | 1, parcial | sem registro isolado | `logs/sombra/restore_public.log` e `restore_juliani.log`. Este último está vazio. Falta horário de conclusão efetiva do restore. `bin/sombra.sh:347-379` |
| Máscara 1 | 1, parcial | sem registro isolado | `logs/sombra/mascara.log`. Restauração, captura e máscara 1 juntas ocuparam 28 s em 23/12. Falta a fronteira entre as etapas. `bin/sombra.sh:350-393` |
| Máscara 2 | 24 | 261 / 305 / 384 | `logs/sombra.log`, linha `MASCARA2`. Nas 23 corridas coerentes, 261 / 308 / 384. `bin/sombra_mascara_pessoal.py:14,66` |
| Selo pessoal | 1 | 83 / 83 / 83 | Intervalo entre os arquivos de máscara 2 e selo de 23/12. `logs/sombra/selo_pessoal.log`. `bin/sombra.sh:397-402` |
| Divergência e lavra | 1, conjunta | 7 / 7 / 7 | Intervalo entre selo e `bloco.txt`, incluindo carimbo intermediário e preparação do bloco. `bin/sombra.sh:417-431,465-473` |
| Reposição da lavra antes de cada comando | 0 | sem registro | Falta tempo de início e fim de cada reposição. `_repor_lavra.log` é sobrescrito e o cronômetro começa depois da reposição. `bin/sombra.sh:504-511` |
| Bloco, soma dos comandos | 26 | 5095 / 6983 / 9113 | `logs/sombra/resultado_hist`. Nas 23 corridas coerentes, 5095 / 7098 / 8286. `bin/sombra.sh:506-524` |
| Resto conjunto | 23 | 186 / 223 / 324 | Diferença entre duração, trava, máscara 2 e soma dos comandos, conforme x_1. |

Embora a máscara 2 tenha registro regular, x_1 traz a lista vazia em 04 e 07/12. A duração individual dessas duas noites está [nao verificado].

### A corrida de 23/12

| Fronteira registrada | Hora | Intervalo desde a anterior |
|---|---:|---:|
| Largada | 00:13:01 | |
| Dumps concluídos | 00:13:12 | 11 s |
| Restore + captura + máscara 1 concluídos | 00:13:40 | 28 s |
| Máscara 2 concluída | 00:18:59 | 319 s |
| Selo pessoal concluído | 00:20:22 | 83 s |
| Arquivo `lavra_prod.json` | 00:20:26 | 4 s |
| Arquivo `bloco.txt` | 00:20:29 | 3 s |

Fonte de todas as fronteiras `logs/sombra/`, arquivos de x_3. Ordem efetiva em `bin/sombra.sh:327-431,465-473`. Os intervalos por `mtime` incluem trabalho entre as respectivas etapas.

A corrida ainda estava em andamento no momento do raspado. Seu tempo completo e a duração isolada das reposições estão [nao verificado].

O bloco contém 82 linhas, das quais `pipeline_placar` é pulado. O código executa a reposição para os demais comandos antes de medir sua duração (`bin/sombra.sh:125,481-485,504-511`).

### Os 12 comandos mais pesados

Agrupamento por nome do comando, somando todas as execuções, empresas e opções da mesma noite. Medianas de 13 a 22/12. Participação calculada sobre a mediana do bloco, 7677 s.

| Comando | Mediana (s) | Parte do bloco |
|---|---:|---:|
| `lavrar_he_pendente` | 1588 | 20,69% |
| `processar_cartorio` | 941 | 12,26% |
| `lavrar_cxr_do_motor` | 896 | 11,67% |
| `selo_leitores_no_mesmo_numero` | 624 | 8,13% |
| `esmeril_espelho` | 500 | 6,51% |
| `auditar_invariantes_chamados` | 487,5 | 6,35% |
| `vigiar_fio_morto` | 338,5 | 4,41% |
| `supra_juiz` | 269,5 | 3,51% |
| `calcular_scores` | 215 | 2,80% |
| `reconciliar_grade` | 200,5 | 2,61% |
| `mapa_divergencia` | 188 | 2,45% |
| `pre_fechamento` | 111,5 | 1,45% |
| **Soma das medianas** | **6359,5** | **82,84%** |

Fonte de toda a tabela `logs/sombra/resultado_hist` (x_1 e x_2).

## (2) Cresce ou não

### Série noite a noite

Valores em segundos. Resto = duração − trava − máscara 2 − bloco.

| Noite | Duração | Trava | Máscara 2 | Bloco | Resto | Situação |
|---|---:|---:|---:|---:|---:|---|
| 04/12 00:40 | 3570 | 0 | — | 6161* | −2591* | Excluída |
| 04/12 01:47 | 6716 | 0 | — | 6161* | 555* | Excluída da decomposição |
| 04/12 04:11 | 1800 | 1800 | — | 6161* | −6161* | Trava negada |
| 05/12 | 6043 | 0 | 293 | 5527 | 223 | Completa |
| 06/12 | 6809 | 0 | 286 | 6312 | 211 | Completa |
| 07/12 | 1800 | 1800 | — | 9113* | −9113* | Trava negada |
| 08/12 | 7197 | 0 | 294 | 6703 | 200 | Completa |
| 09/12 | 7167 | 0 | 301 | 6668 | 198 | Completa |
| 10/12 | 7613 | 0 | 300 | 7098 | 215 | Completa |
| 11/12 | 7991 | 0 | 310 | 7439 | 242 | Completa |
| 12/12 | 7369 | 0 | 302 | 6868 | 199 | Completa |
| 13/12 | 7938 | 0 | 327 | 7336 | 275 | Completa |
| 14/12 | 7732 | 0 | 308 | 7194 | 230 | Completa |
| 15/12 | 7748 | 0 | 313 | 7209 | 226 | Completa |
| 16/12 | 7740 | 0 | 312 | 7214 | 214 | Completa |
| 17/12 | 9289 | 635 | 384 | 7964 | 306 | Completa |
| 18/12 | 8171 | 0 | 314 | 7648 | 209 | Completa |
| 19/12 | 8330 | 0 | 316 | 7791 | 223 | Completa |
| 20/12 | 8320 | 44 | 322 | 7706 | 248 | Completa |
| 21/12 | 8906 | 0 | 350 | 8286 | 270 | Completa |
| 22/12 | 8461 | 0 | 329 | 7899 | 233 | Completa |
| 23/12 | [nao verificado] | [nao verificado] | 319¹ | [nao verificado] | [nao verificado] | Em curso |

Fontes de todas as linhas `app/logs/placar.jsonl`, `logs/sombra_espera.jsonl`, `logs/sombra.log`, `logs/sombra/resultado_hist` (x_1); ¹ intervalo por `mtime`, x_3.

**Exclusões da série de crescimento**

- **03/12:** duração 6071 s, máscara 288 s e bloco diário 6410 s. Resto impossível de −627 s. A associação entre o bloco diário e aquele envelope está [nao verificado].
- **04/12:** três envelopes, uma única cópia diária de 6161 s do bloco. O envelope de 6716 s é compatível com uma execução inteira, mas a decomposição individual está [nao verificado].
- **07/12:** o cron termina com exit 1 após 1800 s de trava negada. Os 9113 s do histórico pertencem a outra execução cuja duração inteira está [nao verificado].

O histórico é gravado por dia, no mesmo nome de arquivo a cada corrida (`bin/sombra.sh:521-524`). Fontes das exclusões `app/logs/placar.jsonl` e `logs/sombra/resultado_hist` (x_1).

### Crescimento diário

Regressão linear por dia civil nas 17 noites completas de 05 a 22/12, excluindo 07/12.

| Parte | Crescimento (s/dia) |
|---|---:|
| Duração inteira | **+127,40** |
| Duração descontada a trava | **+122,29** |
| Bloco | **+116,84** |
| Máscara 2 | +2,99 |
| Resto | +2,46 |
| Trava | +5,11 |

Mesmo excluindo os picos de 17 e 21/12, a duração cresce **112,50 s/dia** e o bloco **108,28 s/dia**. Entre os extremos 05 e 22/12, o aumento do bloco é de 2372 s, equivalente a 139,53 s/dia. Fonte `app/logs/placar.jsonl` e `logs/sombra/resultado_hist` (x_1).

| Medianas | 05–12/12 | 15–22/12 | Diferença |
|---|---:|---:|---:|
| Duração | 7197 | 8325 | +1128 s |
| Duração sem trava | 7197 | 8303 | +1106 s |
| Bloco | 6703 | 7748,5 | +1045,5 s |
| Máscara 2 | 300 | 319 | +19 s |
| Resto | 211 | 229,5 | +18,5 s |

Fonte `app/logs/placar.jsonl`, `logs/sombra.log`, `logs/sombra/resultado_hist` (x_1).

### Comparação por comando e dos dois picos

Todos os números das próximas tabelas vêm de `logs/sombra/resultado_hist` (x_2). A identificação usa o comando, independentemente da mudança de horário de 13/12. A comparação das medianas usa sete noites no primeiro período e oito no segundo.

| Comando | Mediana 05–12 → 15–22 | 16 / **17** / 18 | 20 / **21** / 22 |
|---|---:|---:|---:|
| lavrar_he_pendente | 1496 → 1605 | 1554 / 1688 / 1656 | 1648 / 1471 / 1384 |
| processar_cartorio | 846 → 959,5 | 927 / 1020 / 924 | 973 / 2217 / 964 |
| lavrar_cxr_do_motor | 835 → 905,5 | 875 / 970 / 957 | 936 / 505 / 813 |
| selo_leitores_no_mesmo_numero | 671 → 612 | 619 / 639 / 605 | 549 / 579 / 1395 |
| esmeril_espelho | 414 → 506 | 460 / 511 / 512 | 517 / 531 / 499 |
| auditar_invariantes_chamados | 416 → 506 | 453 / 529 / 525 | 499 / 513 / 469 |
| vigiar_fio_morto | 319 → 342,5 | 332 / 377 / 349 | 373 / 271 / 293 |
| supra_juiz | 219 → 272 | 266 / 295 / 278 | 278 / 258 / 250 |
| calcular_scores | 203 → 215 | 224 / 236 / 213 | 207 / 57 / 235 |
| reconciliar_grade | 177 → 204,5 | 188 / 204 / 197 | 228 / 238 / 239 |
| mapa_divergencia | 114 → 191,5 | 163 / 187 / 189 | 213 / 248 / 207 |
| pre_fechamento | 85 → 117 | 108 / 115 / 107 | 120 / 120 / 119 |
| termometro_regua | 92 → 105 | 102 / 116 / 103 | 104 / 107 / 106 |
| lavrar_retrato_folha | 88 → 94 | 91 / 109 / 97 | 99 / 67 / 68 |
| recusar_ponta_pequena | 48 → 77 | 64 / 76 / 76 | 82 / 78 / 86 |
| tripwire_tipo_batida | 48 → 63,5 | 61 / 65 / 64 | 63 / 64 / 60 |
| flip_automatico | 40 → 65 | 56 / 68 / 78 | 63 / 6 / 37 |
| vigia_plantio_overnight | 62 → 52 | 54 / 62 / 55 | 49 / 46 / 44 |
| vigiar_carimbo_sem_registro | 49 → 53 | 51 / 56 / 54 | 56 / 52 / 49 |
| disparar_perguntas_competencia | 41 → 54,5 | 52 / 63 / 57 | 66 / 21 / 18 |
| censo_fase_12x36 | 35 → 50,5 | 49 / 38 / 52 | 39 / 59 / 62 |
| reavaliar_ausencias_feriado | 37 → 45,5 | 41 / 45 / 43 | 49 / 50 / 46 |
| detectar_par_relampago | 40 → 43 | 41 / 46 / 43 | 43 / 47 / 47 |
| apurar_furos_diarios | 29 → 36,5 | 31 / 42 / 36 | 39 / 31 / 31 |
| gerar_celulas | 33 → 30,5 | 31 / 34 / 28 | 29 / 260 / 42 |
| marcar_foto_ausente_retro | 12 → 36 | 18 / 31 / 29 | 64 / 56 / 41 |
| lavrar_previsto_cego | 5 → 29 | 27 / 29 / 29 | 30 / 33 / 28 |
| lavrar_teto_do_dia | 25 → 28 | 26 / 28 / 28 | 29 / 28 / 26 |
| lavrar_furo_sem_canal | 38 → 28,5 | 27 / 30 / 32 | 34 / 2 / 6 |
| fechar_becos_disputa | 23 → 26 | 23 / 26 / 29 | 26 / 29 / 26 |
| verificar_nucleo | 22 → 24,5 | 24 / 30 / 25 | 25 / 29 / 23 |
| calcular_metricas | 19 → 20,5 | 21 / 25 / 19 | 23 / 22 / 20 |
| vigia_b5_ausencia | 18 → 20 | 19 / 20 / 21 | 19 / 21 / 21 |
| vigiar_txt_dominio | 18 → 18 | 18 / 22 / 18 | 17 / 17 / 18 |
| vigiar_pausa_export | 13 → 14,5 | 15 / 15 / 14 | 15 / 14 / 13 |
| vigia_pareador_celula | 8 → 11 | 10 / 11 / 11 | 12 / 13 / 5 |
| tripwire_celulas | 13 → 9,5 | 10 / 11 / 9 | 8 / 23 / 21 |
| vigiar_ausencia_x_veredito | 8 → 9,5 | 9 / 10 / 9 | 10 / 11 / 10 |
| lavrar_deslogados | 6 → 6 | 5 / 7 / 6 | 6 / 8 / 6 |
| reconciliar_geofence | 4 → 6 | 5 / 7 / 3 | 6 / 6 / 6 |
| detectar_intervalo_ausente | 4 → 5 | 4 / 5 / 5 | 4 / 6 / 5 |
| detectar_cluster_espurio | 4 → 4,5 | 5 / 4 / 5 | 4 / 4 / 5 |
| reconciliar_perguntas_orfas | 4 → 4,5 | 4 / 5 / 5 | 4 / 6 / 4 |
| alertar_disputas_pendentes | 3 → 3,5 | 3 / 3 / 4 | 3 / 4 / 4 |
| lavrar_jornada_lixo | 3 → 3 | 3 / 3 / 3 | 3 / 5 / 4 |
| lavrar_foto_folgas | 3 → 3 | 3 / 4 / 3 | 3 / 3 / 3 |
| alertar_ferias_vencendo | 3 → 3 | 2 / 3 / 3 | 3 / 4 / 3 |
| alertar_retornos | 3 → 3 | 2 / 3 / 3 | 3 / 3 / 2 |
| escalonar_documentos_ausencia | 2 → 3 | 3 / 4 / 5 | 3 / 4 / 3 |
| health_crawl | 2 → 2 | 2 / 3 / 2 | 2 / 2 / 3 |
| vigia_entrada_faltante | 2 → 2 | 2 / 2 / 2 | 2 / 3 / 2 |
| lavrar_fase_conflitante | 2 → 2 | 2 / 3 / 2 | 3 / 2 / 2 |
| lavrar_vigencia_impossivel | 2 → 2 | 2 / 2 / 2 | 3 / 3 / 2 |
| tripwire_status_ferias | 2 → 2 | 2 / 2 / 1 | 2 / 2 / 2 |
| lavrar_vigencia_sem_trilha | 2 → 2 | 2 / 2 / 2 | 1 / 2 / 2 |
| vigiar_retido_calado | 2 → 2 | 2 / 2 / 2 | 1 / 2 / 2 |
| alertar_justificativas_sla | 2 → 2 | 2 / 2 / 2 | 2 / 3 / 2 |
| tripwire_situacao_afastado | 2 → 2 | 1 / 3 / 2 | 1 / 2 / 2 |
| pautas_de_ferias | 2 → 2 | 2 / 2 / 2 | 2 / 2 / 2 |
| sincronizar_status_ferias | 2 → 2 | 2 / 2 / 1 | 1 / 2 / 2 |
| reverter_situacao_afastado | 1 → 2 | 2 / 2 / 2 | 2 / 2 / 2 |
| silenciar_chamados_isentos | 2 → 2 | 2 / 2 / 2 | 1 / 2 / 2 |
| suporte_hasner | 2 → 2 | 2 / 2 / 2 | 2 / 2 / 1 |
| pautas_do_esmeril | 2 → 1,5 | 2 / 1 / 2 | 1 / 2 / 2 |
| reconciliar_vinculo | 2 → 2 | 2 / 2 / 1 | 1 / 3 / 1 |
| tripwire_vinculo_orfao | 2 → 1 | 2 / 2 / 2 | 1 / 1 / 1 |
| efetivar_desligamentos_agendados | 1 → 1,5 | 1 / 2 / 1 | 2 / 2 / 1 |
| pipeline_placar | 0 → 0 | 0 / 0 / 0 | 0 / 0 / 0 |

Desdobramento dos comandos repetidos, preservando seus argumentos (mesma fonte).

| Variante | Medianas | 16 / 17 / 18 | 20 / 21 / 22 |
|---|---:|---:|---:|
| processar_cartorio emp. 2 | 688 → 775 | 746 / 801 / 744 | 778 / 1733 / 784 |
| processar_cartorio emp. 3 | 135 → 152 | 150 / 180 / 150 | 163 / 405 / 151 |
| processar_cartorio emp. 4 | 27 → 30,5 | 31 / 39 / 30 | 32 / 79 / 29 |
| supra_juiz emp. 2 encerrada | 53 → 66 | 63 / 70 / 66 | 66 / 75 / 68 |
| supra_juiz emp. 2 alarme | 57 → 68,5 | 68 / 75 / 73 | 69 / 58 / 57 |
| supra_juiz emp. 2 executar | 52 → 67,5 | 67 / 75 / 68 | 71 / 57 / 60 |
| supra_juiz emp. 3 encerrada | 14 → 18 | 18 / 19 / 18 | 18 / 20 / 18 |
| supra_juiz emp. 3 alarme | 14 → 18 | 17 / 21 / 18 | 18 / 16 / 16 |
| supra_juiz emp. 3 executar | 13 → 18,5 | 18 / 19 / 20 | 20 / 18 / 17 |
| supra_juiz emp. 4 encerrada | 4 → 5 | 5 / 5 / 5 | 5 / 5 / 4 |
| supra_juiz emp. 4 alarme | 5 → 5 | 5 / 6 / 5 | 5 / 4 / 5 |
| supra_juiz emp. 4 executar | 4 → 5 | 5 / 5 / 5 | 6 / 5 / 5 |
| reavaliar_ausencias_feriado emp. 2 | 28 → 34 | 31 / 33 / 33 | 38 / 37 / 35 |
| reavaliar_ausencias_feriado emp. 3 | 7 → 8 | 7 / 9 / 8 | 8 / 9 / 8 |
| reavaliar_ausencias_feriado emp. 4 | 2 → 3 | 3 / 3 / 2 | 3 / 4 / 3 |
| reconciliar_geofence emp. 2 | 2 → 2 | 2 / 3 / 1 | 2 / 2 / 2 |
| reconciliar_geofence emp. 3 | 1 → 2 | 1 / 2 / 1 | 2 / 2 / 2 |
| reconciliar_geofence emp. 4 | 1 → 2 | 2 / 2 / 1 | 2 / 2 / 2 |

### 17/12 — ponto fora sobre tendência de crescimento

| Parte | 16/12 | 17/12 | 18/12 |
|---|---:|---:|---:|
| Duração | 7740 | 9289 | 8171 |
| Trava | 0 | **635** | 0 |
| Duração sem trava | 7740 | **8654** | 8171 |
| Bloco | 7214 | 7964 | 7648 |
| Máscara 2 | 312 | 384 | 314 |
| Resto | 214 | 306 | 209 |

A trava explica 635 s dos 1333,5 s de excesso em relação à média das duas noites vizinhas, aproximadamente 48%. Descontada a trava, ainda há 698,5 s de excesso, dos quais 533 s no bloco. A elevação aparece em vários comandos, especialmente HE, CXR, cartório, auditoria e vigiar fio morto. A causa operacional dessa lentidão simultânea está [nao verificado]. Fonte `app/logs/placar.jsonl`, `logs/sombra_espera.jsonl` e `logs/sombra/resultado_hist` (x_1 e x_2).

### 21/12 — segundo ponto fora, de composição diferente

| Parte | 20/12 | 21/12 | 22/12 |
|---|---:|---:|---:|
| Duração | 8320 | 8906 | 8461 |
| Trava | 44 | **0** | 0 |
| Duração sem trava | 8276 | **8906** | 8461 |
| Bloco | 7706 | 8286 | 7899 |
| Máscara 2 | 322 | 350 | 329 |
| Resto | 248 | 270 | 233 |

O cartório somado passa de 973 para 2217 s e volta a 964 s. `gerar_celulas` passa de 29 para 260 s e volta a 42 s. Parte do pico é compensada pela redução de CXR e scores. Também há um pico próprio de `selo_leitores_no_mesmo_numero` em 22/12, com 1395 s. A causa concreta de cada oscilação está [nao verificado]. Fonte `logs/sombra/resultado_hist` (x_2).

Portanto, **17 e 21/12 são picos locais dentro de uma série crescente**. O crescimento de 108,28 s/dia do bloco persiste quando ambos são retirados do cálculo (x_1).

### O que os comandos crescentes percorrem na cópia

Há 40 executáveis cuja mediana aumentou. As diferenças de 0,5 a 3 s devem ser lidas na resolução inteira do cronômetro (`bin/sombra.sh:506-511`, x_2).

Um caminho comum merece atenção. `turnos_do_colab` e `dia_das_batidas` apresentam resultados por janela, mas o carregador consulta o histórico apurável dos colaboradores, sem limite inferior de data. Quando recebe `ate`, aplica limite superior. Isso está explícito em `app/ponto/turnos.py:1864-1885,3041-3067,3154-3199`.

| Comando crescente | Alcance observado no código |
|---|---|
| `lavrar_he_pendente` | Competência atual e anterior ainda não entregue. O espelho pode ampliar a leitura até o piso visual, além de usar o juiz histórico. `app/ponto/services/he_pendente_lavrado.py:76-86,330-346`, `app/ponto/services/espelho.py:1303-1312,484-485` |
| `processar_cartorio` | Histórico de células anterior a hoje, para a empresa, sem piso de data. `app/ponto/management/commands/processar_cartorio.py:51-69` |
| `lavrar_cxr_do_motor` | Duas competências como alvo. O espelho percorre o período ampliado e usa o juiz histórico. `app/ponto/services/cxr_na_lista.py:27,62-79`, `app/ponto/services/espelho.py:1303-1312,484-485` |
| `esmeril_espelho` | Janela desde a competência mais antiga não entregue, mais leitura histórica dos turnos. `app/ponto/services/esmeril_espelho.py:55-79,122-125,227-232,270-277` |
| `auditar_invariantes_chamados` | Acervo de chamados, perguntas e células. Há verificações sem recorte temporal e outras com piso fixo ou amostragem. `app/chamados/management/commands/auditar_invariantes_chamados.py:1079-1088,1186-1194,1625-1629` |
| `vigiar_fio_morto` | Misto. Censo de chamados vivos e de competências abertas, acompanhado de contadores sobre perguntas de todo o acervo. `app/chamados/management/commands/vigiar_fio_morto.py:191-206`, `app/chamados/services/vigia_fio.py:319-329,579-585` |
| `supra_juiz` | Competência corrente ou anterior como resultado. Carrega explicitamente todo o mapa histórico de batidas dos colaboradores selecionados. `app/ponto/management/commands/supra_juiz.py:81-91,107-118` |
| `calcular_scores` | Mês civil e competência corrente, com fila geral de incidentes e leitura do fechamento que pode recorrer ao histórico das batidas. `app/inteligencia/management/commands/calcular_scores.py:53-96`, `app/ponto/services/fechamento.py:609,1289,2259-2267` |
| `reconciliar_grade` | Janela de 31 dias, mas carrega histórico para o piso e passa `c.batidas.all()` à grade. `app/ponto/management/commands/reconciliar_grade.py:69,83-117` |
| `mapa_divergencia` | Competência solicitada. Percorre todos os chamados do colaborador e depois descarta os dias de fora da janela. `app/ponto/management/commands/mapa_divergencia.py:61-65,93-105,237-260` |
| `pre_fechamento` | Competências corrente e anterior. Particiona a fila geral de chamados antes de recortar pela competência. `app/folha/management/commands/pre_fechamento.py:41-76`, `app/chamados/services/fila_por_causa.py:139-160,349-387` |
| `recusar_ponta_pequena` | Retratos da competência atual e anterior ainda não entregue. `app/ponto/management/commands/recusar_ponta_pequena.py:48-80` |
| `flip_automatico` | Candidatos da competência corrente. A identificação do dia das batidas usa o histórico. `app/ponto/management/commands/flip_automatico.py:21-33`, `app/ponto/services/flip_auto.py:31-59`, `app/ponto/turnos.py:3071-3075` |
| `marcar_foto_ausente_retro` | Consulta principal dos últimos três dias. `app/ponto/management/commands/marcar_foto_ausente_retro.py:44-73` |
| `lavrar_previsto_cego` | Competências abertas dentre as últimas três. A `CargaDaJanela` carrega o histórico para atribuir o dia. `app/escala/services/previsto_cego.py:139-159`, `app/ponto/turnos.py:3371-3409` |
| `tripwire_tipo_batida` | Candidatos de 60 dias nesta execução, com classificação pelo mapa histórico. `app/ponto/management/commands/tripwire_tipo_batida.py:39-51`, `app/ponto/services/flip_auto.py:31-59`, `app/ponto/turnos.py:3071-3075` |
| `censo_fase_12x36` | Competências corrente, anterior e reabertas. Lê os turnos pelo juiz histórico. `app/ponto/management/commands/censo_fase

[truncado em 20000 de 36156 caracteres]

## 23/12 01:29 · sessao c81427160fef · CRON-NAO-CABE-SOMBRA-155-MIN · leitura · origem=Code

RESUMO: achado | proximo: medir a cura de escala na origem de HE e CXR | onde: app/ponto/services/espelho.py:1302-1335

# CRON-NAO-CABE-SOMBRA-155-MIN — resposta (3)

A melhor oportunidade encontrada está **dentro dos comandos**, especialmente no cálculo de espelho consumido por `lavrar_he_pendente` e `lavrar_cxr_do_motor`. Juntos, eles consomem 41,4 minutos por noite pela mediana. Ambos calculam dados de fora da competência solicitada e depois filtram o resultado. A parcela recuperável permanece [nao verificado]. `app/ponto/services/he_pendente_lavrado.py:76-87`, `app/ponto/services/cxr_na_lista.py:71-99`, x_2.

A execução simultânea de comandos inteiros esbarra na reposição da lavra global e na obrigação expressa de ensaiar a mesma ordem do cron. `bin/sombra.sh:490-512`, `app/config/crons.py:2077-2092`.

## A. Etapas anteriores ao bloco

Tempos observados em 23/12 conforme x_3. Onde uma diferença de horários compreende várias operações, o tempo individual permanece [nao verificado].

| Etapa | Tempo observado | Dependência | O que poderia andar junto e risco |
|---|---:|---|---|
| Dump | 11 s, incluindo preparação | Servidor de produção disponível | As extrações de `juliani` e `public` têm arquivos distintos. Paralelismo candidato, condicionado à consistência do momento da extração entre schemas. Risco de dados pessoais nos dois dumps. Ganho [nao verificado]. `bin/sombra.sh:327-336` |
| Restauração | 28 s junto com captura pré-máscara e máscara 1 | Dumps completos, banco criado | O SHA já é calculado simultaneamente ao restore. Restauração paralela dos schemas depende de verificar referências entre eles. Banco ainda contém dados pessoais. `bin/sombra.sh:348-391` |
| Máscara 1 | Individual [nao verificado] | Restore e captura de classificação de teste pelo nome original | A captura precisa terminar antes da troca dos nomes. Máscara 1 e máscara 2 escrevem modelos em comum, incluindo Colaborador e RegistroPDFAuditavel. **DEPENDE DE ORDEM.** `bin/sombra.sh:236-272,375-398`, `bin/sombra_mascara.py:51-98`, `bin/sombra_regras_pessoais.py:50-92` |
| Máscara 2 | 319 s | Máscara 1 concluída | Candidata à divisão interna por tabelas disjuntas. Hoje uma transação percorre todas as regras, inclusive texto, JSON e campos cifrados. Exige barreira de conclusão de todas as fatias. Risco alto se houver cobertura parcial ou publicação prematura. `bin/sombra_mascara_pessoal.py:16-65` |
| Selo pessoal | 83 s | Todas as máscaras concluídas | Verificações independentes por tabela/coluna podem ser divididas, reunindo integralmente os resultados antes de aceitar o selo. Consultas de divergência podem concorrer com ele. `bin/sombra_selo_pessoal.py:23-90`, `bin/sombra.sh:400-432` |
| Divergência | 4 s junto com captura da lavra | Restore íntegro, catálogos dos dois bancos disponíveis | As quatro consultas de colunas/migrations e as duas contagens de completude podem ser sobrepostas. Equivalência diante de alteração simultânea em prod [nao verificado]. `bin/sombra.sh:411-450` |
| Lavra de prod | Individual [nao verificado], importação inicial e render juntos em 3 s | Sombra refeita e captura da lavra disponível | Preservar o instante da captura e concluir a importação antes do primeiro comando. A lavra vem de prod após o selo. Ausência de informações pessoais no conteúdo efetivamente importado [nao verificado]. `bin/sombra.sh:136-168,455-474` |

A máscara 2 tem mediana de 319 s, ou 5,32 min, entre 13 e 22/12. Em 23/12, máscara 2 e selo somaram 402 s. Dois trabalhadores perfeitamente equilibrados economizariam, em cenário ideal, `(319 + 83) / 2 / 60 = 3,35 min`. Ganho real [nao verificado], requer medição por regra, tabela, trabalho em CPU e espera do banco. x_1, x_3, `bin/sombra_mascara_pessoal.py:16-65`, `bin/sombra_selo_pessoal.py:23-90`.

## B. Dependências do bloco

### Seleção dos comandos

Usei a mediana dos segundos de cada comando entre 13 e 22/12 e, como denominador, a mediana do total diário do bloco.

| Medida | Segundos | Minutos |
|---|---:|---:|
| Bloco completo, mediana diária | 7.677 | 127,95 |
| 90% do bloco | 6.909,3 | 115,16 |
| Seis maiores, soma das medianas | 4.854,5 | 80,91 |
| Doze maiores, soma das medianas | 6.060 | 101,00 |
| 26 maiores, soma das medianas | 6.938,5 | 115,64 |

Fonte e cálculo: x_1, x_2, noites de 13 a 22/12. O recorte de 26 comandos cobre 90,38% usando esse denominador.

### Restrição comum

Antes de cada comando, `repor_lavra.py`, gerado pelo próprio `sombra.sh`, restaura duas chaves de MetricaSnapshot com escopo de frota. Existe uma única lavra para o banco inteiro. A concorrência entre essa reposição e um comando que a lê ou escreve pode alterar seu resultado. `bin/sombra.sh:151-163,490-511`.

Além disso, o bloco é derivado da agenda, expandido por empresa e ordenado pelo minuto e pelos encadeamentos. A ordem constitui parte expressa do ensaio. `app/config/crons.py:2050-2092`.

Na tabela, L indica leitura e G indica gravação. Os produtores identificados são os anteriores relevantes encontrados na cópia. A exaustividade das dependências transitivas permanece [nao verificado].

### Os 12 maiores

| Comando, mediana em segundos (x_2) | Lê e grava | Produtores anteriores e veredito |
|---|---|---|
| `lavrar_he_pendente` **1.588** | L Empresa, Colaborador, DecisaoHE, Batida, CelulaDia, escala, folha e exportação. G MetricaSnapshot, revogação de DecisaoHE e eventual recálculo de FechamentoMensal/DiaPago. `app/ponto/services/he_pendente_lavrado.py:125-257`, `app/ponto/portas/he.py:511-550`, `app/ponto/services/fechamento.py:1419-1464` | **DEPENDE DE ORDEM** de `gerar_celulas`, cartório, `apurar_furos_diarios` e `lavrar_deslogados`. O cron declara essa espera. `app/config/crons.py:1684-1698` |
| `lavrar_cxr_do_motor` **896** | L Empresa, Batida, Colaborador, espelho, vínculo e insumos do dono da divergência. G MetricaSnapshot da frota. `app/ponto/services/cxr_na_lista.py:53-148` | **DEPENDE DE ORDEM** de cartório e do vigia do fio, que deve ler a lavra anterior. Concorre também na tabela de snapshots com HE. `app/config/crons.py:1916-1925` |
| `processar_cartorio`, empresa 2 **759** | L Colaborador, CelulaDia, EscalaColaborador, Batida, ausência e chamados. G CelulaDia, ChamadoColaborador, Justificativa e perguntas pela fábrica. `app/ponto/management/commands/processar_cartorio.py:51-71`, `app/ponto/services/cartorio.py:1028-1049,1138-1189,1301-1397` | **DEPENDE DE ORDEM** de `gerar_celulas`, alterações cadastrais e `reconciliar_grade`. Este último é vigia anterior ao julgamento. `app/config/crons.py:503,671` |
| `selo_leitores_no_mesmo_numero` **624** | L Colaborador, CelulaDia, DiaPago, FechamentoMensal, decisões HE, exportação. G MetricaSnapshot e eventualmente nova lavra HE. `app/folha/porta_export.py:385-405,532-548,673-712,795-806`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:30-61,265-269` | **DEPENDE DE ORDEM** de cartório e HE. O encadeamento exige CXR antes do selo. Leitura direta da lavra CXR pelo selo [nao verificado]. `app/config/crons.py:1933-1935` |
| `esmeril_espelho` **500** | L células, atas, Batida, turnos, vínculos, ausências, ChamadoColaborador e exportação. G MetricaSnapshot da frota e JSON. `app/ponto/services/esmeril_espelho.py:38-78,109-233,269-301,367-401` | **DEPENDE DE ORDEM** de cartório, `supra_juiz --executar`, `flip_automatico` e escritores de cadastro/célula. A própria lavra global é substituída. `app/config/crons.py:694`, `app/ponto/services/esmeril_espelho.py:143-164,227-233` |
| `auditar_invariantes_chamados` **487,5** | L chamados, disputas, perguntas, decisões, turnos, células, folgas, FuroDiario, LogAuditoria e placares. G relatório HTML. `app/chamados/management/commands/auditar_invariantes_chamados.py:124,266,560-612,1234,1276,1337-1338,1557,1880-1892` | **DEPENDE DE ORDEM** dos produtores anteriores dessas linhas, especialmente cartório, apuração de furos, supra e flip. É uma auditoria do estado resultante. `app/chamados/management/commands/auditar_invariantes_chamados.py:560-635,1661-1685` |
| `vigiar_fio_morto` **338,5** | L ChamadoColaborador, CelulaDia, PerguntaDisputa, decisões, Pauta, lista administrativa, ausências e alcance da folha. G carimbo em arquivo. `app/chamados/services/vigia_fio.py:322-452,599-622,763-879`, `app/chamados/management/commands/vigiar_fio_morto.py:121-155,199-206,267-309` | **DEPENDE DE ORDEM** de cartório, apuração de furos, HE, retrato e supra empresa 2. O encadeamento exige os vigias anteriores. `app/config/crons.py:1861-1863` |
| `calcular_scores` **215** | L Ausencia, FechamentoMensal, Colaborador, fila de chamados e perguntas. G ScoreColaborador. `app/inteligencia/management/commands/calcular_scores.py:12,61-104`, `app/chamados/services/na_fila.py:10-22` | Candidato lógico a andar junto com `pre_fechamento`, cujas escritas principais são Pauta. Independência transitiva [nao verificado]. **DEPENDE DE ORDEM** pelo ensaio e pela reposição compartilhada. |
| `reconciliar_grade` **200,5** | L Batida, Colaborador, Chamado, CelulaDia, escala, ausência e PerguntaDisputa. G zero no modo utilizado, sem `--apply`. `app/ponto/management/commands/reconciliar_grade.py:73-100,309-345,390-460` | **DEPENDE DE ORDEM** de `gerar_celulas`, termômetro e atualizações cadastrais. Tem de observar o estado anterior ao cartório. `app/config/crons.py:503,671` |
| `mapa_divergencia` **188** | L Batida, Colaborador, CelulaDia, escala, folha, Chamado e PerguntaDisputa. G stdout. `app/ponto/management/commands/mapa_divergencia.py:62-108,237-304,321-383` | **DEPENDE DE ORDEM** da apuração dos furos, cartório e supra executores. `app/config/crons.py:699` |
| `processar_cartorio`, empresa 3 **152** | Mesmos modelos do cartório empresa 2, recortados pela empresa. `app/ponto/management/commands/processar_cartorio.py:51-71` | **DEPENDE DE ORDEM** pelo critério de escrita nas mesmas tabelas. Recorte de linhas distinto é candidato a paralelismo, mas a equivalência integral permanece [nao verificado]. |
| `pre_fechamento` **111,5** | L chamados, perguntas, Batida, CelulaDia, vínculo, feriados, censo de fase e fechamento/exportação. G Pauta, ContadorPauta e trilha. `app/folha/management/commands/pre_fechamento.py:41-113`, `app/chamados/services/fila_por_causa.py:139-212,349-388`, `app/pautas/services.py:203-211,400-433` | Dependência direta de `calcular_scores` [nao verificado]. **DEPENDE DE ORDEM** pela execução ensaiada. A escrita do contador global exige coordenação entre fatias. |

### Demais comandos até o limiar de 90%

| Comando, mediana em segundos (x_2) | Lê e grava | Produtores anteriores e veredito |
|---|---|---|
| `termometro_regua` **103,5** | L EscalaColaborador, TipoEscala, Colaborador e Batida. G EscalaColaborador, trilha e MetricaSnapshot. `app/escala/management/commands/termometro_regua.py:22-74`, `app/escala/regua_defesa.py:728-773`, `app/escala/services/regua_na_lista.py:42-55` | **DEPENDE DE ORDEM** de `gerar_celulas` e da sequência de lavras. `app/config/crons.py:469,503` |
| `lavrar_retrato_folha` **94** | L folha, escala, ausência, Batida, CelulaDia, HE e chamados. G RetratoFolha. `app/folha/management/commands/lavrar_retrato_folha.py:43-79`, `app/folha/export.py:1111-1140` | **DEPENDE DE ORDEM** de HE, cartório e `vigiar_txt_dominio`. `app/config/crons.py:1774-1776` |
| `recusar_ponta_pequena --alarme` **76** | L retrato HE, Colaborador, DecisaoHE, CelulaDia e exportação. G zero, usa `dry_run=True`, inclusive com travas de leitura. `app/ponto/management/commands/recusar_ponta_pequena.py:59-108`, `app/ponto/portas/he.py:371-402` | **DEPENDE DE ORDEM** diretamente de `lavrar_he_pendente`. `app/config/crons.py:1706-1711` |
| `supra_juiz`, empresa 2, `--alarme` **68,5** | L Batida, Colaborador, células, escala, ausência, chamados, perguntas e decisões. G zero no modo alarme, stdout/rc2. `app/ponto/management/commands/supra_juiz.py:67-202,239-258` | **DEPENDE DE ORDEM** de cartório, apuração de furos, execução anterior do supra e flip. `app/config/crons.py:651-655` |
| `supra_juiz`, empresa 2, `--executar` **67** | Mesmas leituras. G chamados, perguntas/disputas, justificativa, trilha e possíveis retratações. `app/ponto/management/commands/supra_juiz.py:209-226`, `app/chamados/reconciliador.py:562-672` | **DEPENDE DE ORDEM** de cartório. `app/config/crons.py:648` |
| `supra_juiz`, empresa 2, `--encerrada --alarme` **66** | Mesmos modelos, recorte de competências encerradas. G stdout/rc2. `app/ponto/management/commands/supra_juiz.py:67-202,239-258` | **DEPENDE DE ORDEM** do estado posterior aos escritores e à apuração de furos. `app/config/crons.py:649-655` |
| `tripwire_tipo_batida` **62,5** | L Batida, vínculo, tipo de escala e dias de turno. G stdout e tentativa de alerta. `app/ponto/services/flip_auto.py:31-74`, `app/ponto/management/commands/tripwire_tipo_batida.py:39-85` | **DEPENDE DE ORDEM** expressamente de `flip_automatico`, que altera o tipo das batidas. `app/config/crons.py:723` |
| `flip_automatico` **59,5** | L Batida, Empresa, PerguntaDisputa e CelulaDia. G Batida, LogAuditoria, TurnoMaterializado e notas em chamados. `app/ponto/services/flip_auto.py:122-142,221-298`, `app/ponto/services/flip_batida.py:73-120`, `app/ponto/management/commands/flip_automatico.py:64-89` | **DEPENDE DE ORDEM** de cartório e detector de par-relâmpago. `app/config/crons.py:756` |
| `vigia_plantio_overnight` **54,5** | L Batida, Colaborador, escala, turno e PerguntaDisputa de origem. G stdout. `app/ponto/management/commands/vigia_plantio_overnight.py:19-94` | **DEPENDE DE ORDEM** de `flip_automatico`. `app/config/crons.py:701` |
| `vigiar_carimbo_sem_registro` **53** | L PerguntaDisputa, decisões, células e chamados de destino. G stdout/rc2. `app/chamados/services/vigia_carimbo.py:82-146`, `app/chamados/management/commands/vigiar_carimbo_sem_registro.py:56-78` | **DEPENDE DE ORDEM** de cartório, vigia do fio e reconciliação de perguntas órfãs. `app/config/crons.py:1899-1901` |
| `disparar_perguntas_competencia` **53** | L CelulaDia, Colaborador, ChamadoColaborador, PerguntaDisputa, decisões e Pauta. G stdout/rc2. `app/chamados/management/commands/disparar_perguntas_competencia.py:77-128,179-226`, `app/chamados/services/fabrica_da_celula.py:148-155,236-269` | **DEPENDE DE ORDEM** de cartório e apuração dos furos. `app/config/crons.py:1662-1664` |
| `censo_fase_12x36` **44** | L Colaborador, escala, células, folgas, turnos e histórico de lavras. G MetricaSnapshot de frota. `app/ponto/management/commands/censo_fase_12x36.py:109-180,273-318`, `app/escala/services/fase_12x36.py:85-105` | **DEPENDE DE ORDEM** das alterações anteriores de escala, célula e batida, inclusive flip. `--lavrar` exige universo integral. `app/ponto/management/commands/censo_fase_12x36.py:80-85` |
| `detectar_par_relampago` **42,5** | L EscalaColaborador, Batida, turno e snapshots de sinais. G MetricaSnapshot. `app/ponto/management/commands/detectar_par_relampago.py:220-275`, `app/ponto/services/par_relampago_na_lista.py:121-190` | **DEPENDE DE ORDEM** de cadastro e geração das células anteriores. Escreve tabela compartilhada por outros lavradores. |
| `apurar_furos_diarios` **34,5** | L Empresa, Colaborador, célula, previsto e Batida. G FuroDiario e alterações nos chamados de adesão/limbo. `app/escala/services/furos_diarios.py:18-107`, `app/ponto/portas/celula.py:1928-1953`, `app/escala/management/commands/apurar_furos_diarios.py:6-19` | **DEPENDE DE ORDEM** dos três cartórios. `app/config/crons.py:1650-1664` |

### Travas que impedem considerar os escritores independentes

- O cartório trava Empresa antes de Colaborador. Dois trabalhadores da mesma empresa podem ficar serializados nessa trava. `app/ponto/services/cartorio.py:1064-1102`, `app/folha/export.py:601-614`.
- HE usa `pg_advisory_xact_lock` por empresa e competência. A porta de decisão também usa `select_for_update`. `app/ponto/services/he_pendente_lavrado.py:268-282`, `app/ponto/portas/he.py:371-372`.
- O selo usa trava consultiva por alvo e trava para relavar HE. `app/folha/porta_export.py:950-1002`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:43-61`.
- Cartório, supra e flip compartilham a ordem de travamento envolvendo colaborador, disputa, chamado, pergunta e batida. `app/chamados/models.py:3239-3340`, `app/ponto/services/flip_batida.py:10-37`.

**Veredito B:** nenhum par de comandos inteiros teve independência comprovada sob todas as condições do ensaio atual. A divisão interna de trabalho é a oportunidade compatível com a ordem externa. `bin/sombra.sh:490-512`, `app/config/crons.py:2077-2092`.

## C. Paralelismo dentro dos seis maiores

| Comando | Laço serial | Independência entre fatias |
|---|---|---|
| HE | Empresa × competência e colaboradores. `app/ponto/management/commands/lavrar_he_pendente.py:31-38`, `app/ponto/services/he_pendente_lavrado.py:156-183` | Candidato por empresa. A corrente deve preceder a anterior da mesma empresa, inclusive pela prova de frescor. Revogações e recálculo exigem preservar os atos. `app/ponto/services/he_pendente_lavrado.py:186-235,362-371` |
| CXR | Empresa × competência × colaborador. `app/ponto/services/cxr_na_lista.py:53-118` | **Melhor candidato à divisão interna.** As contas por colaborador podem ser reunidas antes de publicar uma única lavra, preservando erros, totais e itens fora da competência. Equivalência [nao verificado]. `app/ponto/services/cxr_na_lista.py:119-148` |
| Cartório empresa 2 | Colaborador e suas células. `app/ponto/management/commands/processar_cartorio.py:51-71` | A trava da Empresa limita a concorrência dos atos dentro da empresa. Possível estudar preparação de insumos, preservando revalidação na seção travada. Ganho [nao verificado]. `app/ponto/services/cartorio.py:1064-1102` |
| Selo dos leitores | Empresa × competência × leitores. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:91-95,187-213` | Parcial. Competências anteriores precedem correntes e há contador global por competência. Publicações e medições em instantes distintos fazem parte da prova. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:298-303` |
| Esmeril | Colaborador, seguido da consolidação da frota. `app/ponto/services/esmeril_espelho.py:269-302` | Bom candidato a calcular por colaborador e reunir resultados. Precisa preservar ordenação dos empates do top 5 e a única lavra final. `app/ponto/services/esmeril_espelho.py:292-302,388-401` |
| Auditoria HTML | Sequência de invariantes. `app/chamados/management/commands/auditar_invariantes_chamados.py:566-575,1871-1897` | Candidata a dividir invariantes de leitura. Junção deve preservar universo, amostras, HTML e código de saída. Independência integral [nao verificado]. |

Com dois trabalhadores igualmente ocupados, sem contenção e com divisão perfeita do trabalho, o teto aritmético dos seis seria `4.854,5 / 2 / 60 = 40,45 min`. Essas hipóteses permanecem [nao verificado]. O teto de uma CPU e as travas tornam esse valor inadequado como previsão.

## D. Duas sombras

Um corte aproximadamente equilibrado seria depois de `vigiar_retido_calado`, às 07:32 na lista do cron, imediatamente antes de `vigiar_fio_morto`. A soma aproximada das medianas de x_2 nesse corte fica em 3.690 s de um lado e 3.770 s do outro. x_2, x_5.

Em bancos clonados da sombra mascarada inicial, o segundo trecho perderia os seguintes efeitos do primeiro.

| Comando do segundo trecho | Estado produzido no primeiro trecho que perderia |
|---|---|
| `vigiar_fio_morto` e `vigiar_carimbo_sem_registro` | Células, perguntas, chamados e apuração resultantes do cartório e do supra. `app/chamados/services/vigia_fio.py:322-452`, `app/chamados/services/vigia_carimbo.py:114-146` |
| `lavrar_cxr_do_motor` | Células e decisões resultantes do julgamento anterior. `app/ponto/services/cxr_na_lista.py:71-118` |
| `selo_leitores_no_mesmo_numero` | Revogações HE, FechamentoMensal e DiaPago recalculados no primeiro trecho. `app/ponto/portas/he.py:542-550`, `app/folha/porta_export.py:385-405,673-712` |
| 

[truncado em 20000 de 31164 caracteres]

## 23/12 01:27 · sessao 53cee844f079 · - · - · origem=Ronald (tmux)

Dados das perguntas (1) e (2) calculados e encaminhados ao agente principal, incluindo os 68 executáveis, suas variantes, medianas, comparação das noites críticas, participação no bloco e crescimento diário.

O bloco cresce 116,84 s/dia por regressão linear, considerando 17 noites completas de 05 a 22/12. Excluindo as noites de 17 e 21/12, cresce 108,28 s/dia. Fonte `app/logs/placar.jsonl` e `logs/sombra/resultado_hist`, anexos x₁ e x₂.

Nenhum arquivo criado, alterado ou apagado.

## 23/12 01:26 · sessao a9207f708167 · LIMPEZA-3-ORIGEM-1212-2010 · leitura · origem=Code

RESUMO: verde | proximo: registrar LACO e recompor s6 | onde: CLAUDE.md:228 [nao verificado]

## 1. LAÇO — QUANTO AFETA?

Medida de 23/12, 01:25:

| Impacto | Medida | Fonte |
|---|---:|---|
| Colaboradores | 0 | x_4_medida.txt:5 |
| Dias de folha | 0 | x_4_medida.txt:5 |
| Minutos afetados | 0 | x_4_medida.txt:5 |
| Cópias de trabalho | 403 | x_4_medida.txt:2 |
| Ocupação do disco | 67% | x_4_medida.txt:3 |

Os cinco atos registrados liberaram, somados, 159,85 GiB. A recorrência demonstra a dimensão operacional do problema de disco. `x_4_medida.txt:4`, `app/docs/BACKLOG.md:3021`

A exigência de medir alcança todo LAÇO. Com zero colaboradores afetados, a lista ao DP é vazia. A saída simples aplicável é o aviso operacional no RELATO, pela máquina existente. A obra pertence expressamente à raia INSTRUMENTO e conserva a entrega obrigatória do aval. `CLAUDE.md:228-233,250-272`, `app/docs/CORTES.md:842,876`, `x_3_aval.txt:1`

Estratificação independente por competência e situação das exportadas [nao verificado].

**DECIDIDO PELA LEI CLAUDE.md:179-184,231-235: REDUZIR ESCOPO | contestavel**

Mantém-se a redução da promessa do selo à sua garantia textual efetiva. A medição responde à condição que bloqueava o LAÇO, e o aval continua integralmente atendido pela linha normativa com selo. `app/docs/CORTES.md:791`, `x_3_aval.txt:1`, `bin/tests/test_copias_por_obra.sh:4-7,41-61` (anexo x_1).

## 2. Cabe em saída que já existe?

| Saída | Decisão |
|---|---|
| Linha na skill com selo reduzido | Atende ao aval e aproveita o rito existente de criação e pouso. `.claude/skills/raias-e-pouso/SKILL.md:36-50`, `x_3_aval.txt:1` |
| Linha sem selo | Descumpre o PRONTO literal do aval. `x_3_aval.txt:1`, `CLAUDE.md:166-171` |
| Retenção existente | Limpa cópias `codex_ws` por hash e idade superior a 48 horas, protegendo worktrees registradas. Seu alcance difere da limpeza por obra na criação e no pouso. `bin/retencao_disco.py:6-17,193-231,529-532` |

**MENOS-E-MAIS:** a linha com o selo textual já construído é a menor entrega que satisfaz o aval. A alteração da retenção está expressamente proibida. `CLAUDE.md:179-184`, `x_3_aval.txt:1`

## 3. O que falta para a s6 seguir

A main incorporou três commits desde a base `8ee507697`, alterando o universo textual protegido pelos `.ref`. `x_4_medida.txt:6-9`

| Arquivo | Recomposição | Conflito informado |
|---|---|---|
| `.claude/skills/raias-e-pouso/SKILL.md` | Reaplicar a seção da s6 sobre a main atual. | Nenhum relatado. |
| `bin/tests/claude_md_linhas.ref` | Regenerar sobre o texto composto atualizado. | **Sim, conflito de conteúdo.** |
| `bin/tests/claude_md_regras.ref` | Recompor os nomes preservando as regras incorporadas pela main. | Merge automático. |

Fontes: `x_4_medida.txt:10-15`, `bin/tests/test_claude_md_regras_preservadas.sh:93-96,118-150`.

O BACKLOG atual já atribui a construção ao Codex, corrigindo a divergência de autoria registrada em x_1. `app/docs/BACKLOG.md:3021`, `CLAUDE.md:348-353`

Portões restantes:

- Registro da decisão do LAÇO pelo Code. `CLAUDE.md:219-220`
- Recomposição e reconferência dos 20 MORDE, selos de host e suite integral. `bin/regua.sh:138-145`, anexo x_1. Execução [nao verificado].
- Opus final com `APROVA-DIFF`. `CLAUDE.md:352-358`
- Primeiro efeito real e teto efetivo de duas cópias por obra viva [nao verificado]. `.claude/skills/raias-e-pouso/SKILL.md:67-72`, `app/docs/BACKLOG.md:3021`

**Construção e verificação somente em vaga ociosa. Pouso somente a partir de 23/12 às 18:00.** `app/docs/CORTES.md:878`

## 23/12 01:26 · sessao d670345314d7 · - · - · origem=Ronald (tmux)

Leitura concluída. Enviei ao agente principal os oito grupos de comandos, respectivas leituras, escritas, dependências, travas e candidatos à redução de trabalho.

Os candidatos mais concretos são o compartilhamento das passadas sobre perguntas no `vigiar_fio_morto`, o reaproveitamento da alimentação histórica no `reconciliar_grade` e a eliminação de consultas redundantes no `mapa_divergencia`. O ganho de cada alteração permanece [nao verificado], pois os anexos medem comandos inteiros, sem decompor suas operações internas.

## 23/12 01:26 · sessao 1fb9ab50e846 · - · - · origem=Ronald (tmux)

**Recomposição da s6**

- Reaplicar a seção da s6 em `.claude/skills/raias-e-pouso/SKILL.md`, preservando a regra e o selo do aval. A cópia atual contém a regra de primeiro efeito real nas linhas 67–72. As linhas 74–76 da s6 constam de x_1.
- Regenerar `bin/tests/claude_md_linhas.ref` sobre o texto composto atualizado. O conflito está confirmado em `x_4_medida.txt:10-14`. O mecanismo existente exige a regeneração no mesmo commit. `bin/tests/test_claude_md_regras_preservadas.sh:93-96,118-138`
- Recompor `bin/tests/claude_md_regras.ref`, apesar do merge automático registrado em `x_4_medida.txt:15`. Preservar todos os nomes anteriores e acrescentar os novos, inclusive os das alterações paralelas. `bin/tests/test_claude_md_regras_preservadas.sh:28-35,54-55,149-150`, `bin/tests/claude_md_regras.ref:62,64,163-164`

A recomposição efetiva e os novos verdes estão [nao verificado]. Exigem certificação da árvore recomposta, selos host, inteira e opus final com `APROVA-DIFF`. `.claude/skills/raias-e-pouso/SKILL.md:41-50`, `bin/regua.sh:138-145`, `CLAUDE.md:348-358`

O BACKLOG atual já atribui construção ao Codex e conferência final ao opus. Construção e verificação em vaga ociosa, pouso somente a partir de 23/12 às 18:00. `app/docs/BACKLOG.md:3021`, `app/docs/CORTES.md:878`

## 23/12 01:25 · sessao 9a021816fc37 · - · - · origem=Ronald (tmux)

### B, C e F — comandos pesados

| Comando | Mediana x_2 (13–22/12) | Leitura e gravação | Dependência e possibilidade interna |
|---|---:|---|---|
| `lavrar_he_pendente` | 1.588 s | Lê Empresa, Colaborador, DecisaoHE e espelho. Grava MetricaSnapshot e pode revogar DecisaoHE, com recálculo da folha. `app/ponto/services/he_pendente_lavrado.py:125-257`, `app/ponto/portas/he.py:511-550` | **DEPENDE DE ORDEM** após cartório/células e apuração dos furos. `app/config/crons.py:1684-1698`. Itera empresa, competência e colaborador. A corrente precede a anterior, inclusive pelo contrato de frescor. Empresas distintas são candidatas à divisão interna, com ganho [nao verificado]. `app/ponto/management/commands/lavrar_he_pendente.py:31-38`, `app/ponto/services/he_pendente_lavrado.py:156-183`, `:268-282`, `:362-371`. |
| `lavrar_cxr_do_motor` | 896 s | Lê Empresa, Batida, Colaborador, espelho e insumos do dono; grava MetricaSnapshot. `app/ponto/services/cxr_na_lista.py:53-118`, `:142-148` | **DEPENDE DE ORDEM**, especialmente cartório e vigia do fio, que deve ler a lavra anterior. `app/config/crons.py:1916-1925`. Medição por empresa/competência/colaborador é candidata forte à divisão interna, agregando os resultados antes da única gravação. `app/ponto/services/cxr_na_lista.py:62-139`. |
| `processar_cartorio` emp2,3,4 | 759 + 152 + 30,5 s | Lê Colaborador, CelulaDia, EscalaColaborador, Batida, ausência e chamados. Grava CelulaDia, chamados, justificativas e produz perguntas por evento. `app/ponto/management/commands/processar_cartorio.py:51-71`, `app/ponto/services/cartorio.py:1028-1049`, `:1138-1189`, `:1301-1397` | **DEPENDE DE ORDEM** por tabelas comuns e cron. Os três recortes de empresa são distintos. Dentro de cada empresa há trava da Empresa antes da do colaborador, limitando ganho concorrente. `app/ponto/services/cartorio.py:1064-1102`, `app/folha/export.py:601-614`, `app/config/crons.py:671`. Teto teórico de sobrepor emp3 e emp4 à emp2 é `(152+30,5)/60 = 3,04 min`, desconsiderando contenção. Ganho real [nao verificado]. |
| `selo_leitores_no_mesmo_numero` | 624 s | Lê Colaborador, CelulaDia, DiaPago, FechamentoMensal, exportação e DecisaoHE. Grava MetricaSnapshot, tentativas e retrato HE. `app/folha/porta_export.py:385-405`, `:532-548`, `:673-712`, `:795-806`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:30-61`, `:265-269` | **DEPENDE DE ORDEM**, por cartório, HE e corrente CXR→selo. Itera alvos, anteriores antes de correntes, com trava por schema/empresa/competência. O contador de TXT abrange toda competência, logo as fatias não são integralmente independentes. `app/config/crons.py:1933-1935`, `app/folha/porta_export.py:950-1002`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:91-95`, `:187-213`, `:298-303`. |
| `esmeril_espelho` | 500 s | Lê vínculos, células, atas, batidas, turnos, ausências, chamados e exportação. Grava MetricaSnapshot e JSON. `app/ponto/services/esmeril_espelho.py:38-78`, `:109-127`, `:143-198`, `:227-233`, `:269-301`, `:367-401` | **DEPENDE DE ORDEM** após cartório e escritores de chamados. Medição por colaborador é candidata à divisão interna, preservando ordenação dos empates do top 5 e agregação global. `app/config/crons.py:694`, `app/ponto/services/esmeril_espelho.py:269-302`. |
| `auditar_invariantes_chamados` | 487,5 s | Lê ChamadoColaborador, PerguntaDisputa, DisputaSupervisao, DecisaoPergunta, TurnoMaterializado, CelulaDia, FolgaDia, FuroDiario, LogAuditoria e placares. Grava HTML. `app/chamados/management/commands/auditar_invariantes_chamados.py:124`, `:266`, `:560-612`, `:1234`, `:1276`, `:1337-1338`, `:1557`, `:1880-1892` | **DEPENDE DE ORDEM** das escritas anteriores de chamados, disputas, perguntas e células. Divisão possível por invariantes de leitura, com fusão determinística dos resultados, amostras e código de saída. Independência integral e ganho [nao verificado]. `app/chamados/management/commands/auditar_invariantes_chamados.py:566-575`, `:1871-1897`. |

### Excesso de trabalho

- **HE e CXR** chamam repetidamente o espelho visual, que calcula do menor entre o piso cadastral e início pedido até hoje. Os consumidores filtram posteriormente os dias da competência. O próprio código registra 89 dias para uma competência de 31 na HE e a mesma lista ampla produzida para duas competências no CXR. Há trabalho fora do recorte comprovado. Reduzir a janela exige demonstrar igualdade dos resultados e contadores, inclusive de dias fora da competência. Ganho [nao verificado]. `app/ponto/services/espelho.py:1302-1335`, `app/ponto/services/he_pendente_lavrado.py:76-87`, `app/ponto/services/cxr_na_lista.py:71-99`.
- **Selo** repete `cartao_x_txt_divergentes`, contador de toda a competência, para cada empresa. A lógica atual conserva o maior valor entre medições em instantes diferentes. Reutilizar uma medição mudaria essa testemunha. Ganho [nao verificado], requer tempos por contador e prova de equivalência temporal. `app/folha/porta_export.py:690-701`, `app/relatorios/management/commands/cartao_x_txt_divergentes.py:51-63`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:298-303`.
- **Cartório** percorre todo histórico das células passadas para detectar alterações de insumos, inclusive retroativas. Os três comandos têm universos distintos por empresa. A segunda leitura dentro do mesmo ato atende à ordem lavra→ata→fio→releitura quando há emissão. Cortar a janela ou retirar essa releitura muda a prova. `app/ponto/management/commands/processar_cartorio.py:3-13`, `:47-71`, `app/ponto/services/cartorio.py:1193-1228`.
- **Vigia do fio** repete `contador_fio_mudo` usado antes por `disparar_perguntas_competencia`. A identidade da função é comprovada. As duas medições ocorrem em pontos diferentes da sequência x_5, com comandos intermediários. `app/chamados/management/commands/disparar_perguntas_competencia.py:77-101`, `:192`, `app/chamados/management/commands/vigiar_fio_morto.py:191-207`, `:253-255`.
- O F1 da auditoria também mede fio mudo, mas percorre todos os chamados vivos, enquanto o mencionado contador usa intervalo de datas. F2 e o vigia de viva em disputa fechada também têm universos e consequências próprias. `app/chamados/management/commands/auditar_invariantes_chamados.py:1661-1685`, `:1799-1804`, `:1894-1897`, `app/chamados/management/commands/vigiar_fio_morto.py:195`, `:224-227`.

A otimização mais promissora para investigar é reduzir o custo de obtenção dos insumos do espelho para HE/CXR preservando todas as saídas. Os dois comandos representam `(1588+896)/60 = 41,4 min` de trabalho mediano por noite, conforme x_2. A fração recuperável é [nao verificado].

## 23/12 01:25 · sessao ec2ebbe39511 · - · - · origem=Ronald (tmux)

**A saída de origem já existe na skill raias-e-pouso.** Ela disciplina a criação de cópias e o pouso. A linha com selo exigida pelo aval completa essa conduta com a limpeza no mesmo ato. `.claude/skills/raias-e-pouso/SKILL.md:36-50`, `app/docs/BACKLOG.md:3021`, `x_3_aval.txt:1`

- **Com selo textual reduzido:** atende ao PRONTO avalizado e ao MENOS-E-MAIS. O alcance efetivo do comparador está demonstrado no anexo s6. `CLAUDE.md:179-184`, `bin/tests/test_copias_por_obra.sh:4-7,41-61` (conforme x_1).
- **Sem selo:** economiza esforço, mas descumpre entrega obrigatória. `app/docs/BACKLOG.md:3021`, `CLAUDE.md:166-171`
- **Retenção existente:** opera sobre cópias `codex_ws` de hashes sem uso há mais de 48 horas, protege worktrees registradas e seus HEADs. Seu produtor não implementa teto por obra nem limpeza integral no pouso. `bin/retencao_disco.py:6-17,193-231,529-532`. A alteração desse arquivo está expressamente vedada pelo aval. `x_3_aval.txt:1`

A máquina e a lista no RELATO atendem ao ato pontual condicionado ao `!`. A linha com selo atende à prevenção na origem. `app/docs/CORTES.md:842`, `app/docs/BACKLOG.md:3021`

## 23/12 01:25 · sessao d06ea175a0c0 · CRON-NAO-CABE-SOMBRA-155-MIN · verificador · origem=Code

RESUMO: verde | proximo: executar a leitura das cinco perguntas pela fila vigente | onde: CLAUDE.md:208-214 [nao verificado]

## 1. Conferência contra a lei viva

**Nenhum bloqueio à leitura solicitado pelo aval.**

| Lei ou corte | Conferência | Trecho decisivo |
|---|---|---|
| ENTRADA-DE-OBRA | Verde. O aval pede medida anterior à decisão de abertura. | `CLAUDE.md:258-259` — “nenhuma obra nova abre [...] sem o Codex responder, com arquivo:linha”. | [nao verificado]
| LEI-PELO-CODEX | Verde. O aval contém expressamente `corte Ronald`. | `CLAUDE.md:214` — “valem como ordem nos seus limites”. | [nao verificado]
| CODEX item 2 | Verde. A conferência e a investigação pertencem ao escopo autorizado. | `CLAUDE.md:327-329` — “leitura de codigo [...] leitura de LOG”. | [nao verificado]
| SOMBRA-NAO-CABE-ENCURTAR-O-BLOCO | Verde. A medida deve preservar a cobertura e investigar a origem do crescimento. | `app/docs/CORTES.md:604` — “medir por comando” e “cura na origem, nao na agenda”. |
| BANCO SOMBRA | Verde. A leitura dos registros é compatível com a conduta. | `CLAUDE.md:159` — “so `bin/sombra.sh --refazer`, nunca scripts/restore_tenant.sh”. |

O item (3) pode identificar quem construiria futuramente. `bin/sombra.sh` pertence ao Codex construtor, enquanto `bin/deploy.sh` e `app/config/crons.py` pertencem ao opus. A lista vigente está em `bin/codex_pergunta.sh:338-359` e `CLAUDE.md:330-335`.

A alteração do selo v12.2 e a dispensa efetiva do leitor independente estão [nao verificado].

## 2. Registros citados

Todos os registros nomeados no aval existem na cópia.

| Registro | Linha atual na cópia | Trecho literal |
|---|---|---|
| CRON-NAO-CABE-SOMBRA-155-MIN | `app/docs/BACKLOG.md:890` | “NAO ABRE AGORA (entrada do Codex 22/12, entrada/r.md)” |
| SOMBRA-NAO-CABE-ENCURTAR-O-BLOCO | `app/docs/CORTES.md:604` | “(c) com medida antes” |
| SOMBRA-NAO-CABE-ANTES-DO-VIZINHO | `app/docs/BACKLOG.md:885` | “instrumento POUSADO 28/10” |
| CRON-NAO-CABE-SOMBRA-87-MIN | `app/docs/BACKLOG.md:886` | “NO AR SEM EFEITO 12/12 17:53” |
| SOMBRA-DA-VIRADA-0412-0610 | `app/docs/BACKLOG.md:889` | “ensaio do dia logo apos 00:00” |
| SOMBRA-PORTAO-POR-COMANDO | `app/docs/BACKLOG.md:920` | “registrada -- instrumento” |
| PAR-RELAMPAGO-RETROATIVO-27-11-A-10-12 | `app/docs/BACKLOG.md:891` | “registrada, NAO roda” |

No anexo x_2, o corte de outubro aparece na linha viva 609. Na cópia, permanece na 604, como citado pelo aval.

O instrumento de medição por comando está implementado. `bin/sombra.sh:511` grava a duração e `bin/sombra.sh:524` conserva o histórico diário em `resultado_hist`. A existência dos resultados de cada noite está [nao verificado].

## 3. Omissões — fila

| Registro omitido | Relevância para a leitura |
|---|---|
| `app/docs/BACKLOG.md:885` | A SOMBRA-NAO-CABE-ANTES-DO-VIZINHO consta expressamente como “ACONTECE -> VIVA”. Continua pertinente. |
| `app/docs/BACKLOG.md:2114` | SOMBRA-NAO-CABE-2 registra “motor NO AR [...] (~139 s/dia)” e etapas restantes da cura de outubro. |
| `app/docs/BACKLOG.md:2483` | CUSTO-DE-COORDENACAO-SOMBRA-PORTAO-X-MEDIDA registra que “refazer a sombra de medida” pode apagar o verde do portão. Importa para contar esperas de pouso. |
| `app/docs/BACKLOG.md:2892` | SOMBRA-LEITURA-V3 trata de “sondas de leitura concorrentes na sombra”, com pendências de isolamento. Importa para examinar paralelismo. |
| `app/docs/BACKLOG.md:3016` | CRON-FILA-DO-LAUDO-C26 registra “carimbo da sombra que falha ao gravar devolve 0” e “trava da sombra presa as 00:13”. |
| `app/docs/CORTES.md:1094-1096` | CODEX-SO-CONSTROI-V2 atribui a leitura comum ao opus até 26/12. A conferência de aval permanece com o Codex. A ordem específica do novo corte autoriza esta leitura pelo Codex, conforme `CLAUDE.md:214`. |

Há ainda uma divergência de data entre `app/docs/BACKLOG.md:3529`, que menciona 24/12, e a linha 890, que menciona 25/12. O código inclui o próprio dia do limite na janela de sete dias (`bin/crons_duracao.py:78-91`). Portanto, a amostra de 17/12 sai em 25/12. O resultado efetivo do check está [nao verificado].

Essas omissões complementam a investigação sem impedir sua execução.

## 4. O ensaio segura pouso e bateria de host? [nao verificado]

**Pouso — confirmado pelo código.** [nao verificado]

- `bin/deploy.sh:144-145` — `elif ! bash "$RAIZ/bin/sombra.sh" --conferir; then` seguido de `falhou "sem ensaio verde de hoje"`.
- `bin/sombra.sh:546` — recusa se faltar carimbo.
- `bin/sombra.sh:563-567` — verifica a existência do banco de ensaio pelas migrations e exige `[ "$dia" = "$HOJE" ] && [ "$st" = "OK" ]`.
- `bin/deploy.sh:230-238` — prevê as exceções `--reload-agendado` e `--sem-sombra "motivo"`.

O portão por comando previsto em outubro permanece registrado, enquanto o deploy examinado exige o carimbo geral do dia. `app/docs/BACKLOG.md:920` e `bin/deploy.sh:144`.

**Bateria de host — existe regra escrita específica.**

- `app/docs/CORTES.md:1002` — “a host_cb1c so larga perto de 02:45, depois do ensaio da sombra”.
- `app/docs/CORTES.md:1044-1046` — corte TEMPO-NAO-PARA-O-CB1-V2, vigente até o pouso do cb1: “Cada rodada so larga com a VM sem Codex, sem sombra e carga abaixo de 5”.

A espera dessa bateria tem fundamento em corte registrado. Uma guarda mecânica universal que obrigue toda bateria de host a esperar o ensaio está [nao verificado]. A função de execução dos selos, em `bin/suite_impacto_host.sh:16-55`, aplica os tetos individuais.

**Limite da evidência:** a espera específica do `pouso_dois`, as durações noturnas desde 04/12, a frequência das esperas e os respectivos minutos estão [nao verificado]. Esses números dependem dos registros de produção ausentes do anexo.

**Verde para a leitura, observada a vez da VM estabelecida em `app/docs/CORTES.md:1046-1049`.**

## 23/12 01:24 · sessao 14cd3fd21489 · - · - · origem=Ronald (tmux)

(5) Foram mensuráveis **9 pousos, 781min08s de espera acumulada, mediana de 95min21s**. Há outros dois casos com espera registrada, mas duração completa indisponível. Fontes: `app/logs/placar.jsonl` (x_1) e lançadores e provas de x_4.

| Noite | Obra | Pronto | Fim do ensaio | Espera |
|---|---|---|---|---:|
| 10 | VERMELHO-DE-BASE | 06:03:43 | 06:17:54 | 14min11s |
| 14 | ESPURIA-TELA-RETRATADA-UM-JEITO | [nao verificado] | 02:21:53 | [nao verificado] |
| 14 | O143, via fila | 01:46:15 | 02:21:53 | 35min38s |
| 17 | TESTE-RETRATADA-INTERMITENTE | 00:45:23 | 02:47:50 | 122min27s | [nao verificado]
| 17 | ORFAOS-DOS-CENSOS-DE-HOST | 00:45:23 | 02:47:50 | 122min27s |
| 18 | BO-[nome]-DESTRAVA | 00:55:10 | 02:29:12 | 94min02s |
| 19 | PREVISTO-ZERADO-SEM-GUARDA | 00:23:52 | 02:31:51 | 127min59s |
| 19 | AVISO-ABONO-EM-DIA-TRABALHADO, via fila | 00:37:21 | 02:31:51 | 114min30s |
| 19 | ORFAS-VOLTOU, via fila | 01:37:18 | 02:31:51 | 54min33s |
| 21 | P14 mi7a2c | 01:06:06 | 02:41:27 | 95min21s |
| 23 | SELOS-LENTOS-CENSO-300 | 00:40:03 | [nao verificado] | Em curso, ≥41min44s |

Subtotal até 12/12 de 14min11s. Subtotal de 13 a 22/12 de 766min57s. As recusas estão separadas conforme abaixo.

| Noite | Recusa | Hora | Re-pouso | Intervalo | [nao verificado]
|---|---|---|---|---:|
| 04 | FIM-DE-SEMANA-JA-OS-6-DO-RETRATO c17 | 00:39:56 | 03:42:17 | 182min21s |
| 06 | RAZAO-DA-SOBRA c39, revert | 00:15:12 | [nao verificado] | [nao verificado] |
| 06 | RAZAO-DA-SOBRA c40 | 01:23:40 | [nao verificado] | [nao verificado] |
| 07 | BECO-FIO-FECHADO-CELULA-ABERTA | 00:39:33 | 05:31:14 | 291min41s |
| 10 | VERMELHO-DE-BASE c8 | 06:02:22 | 06:18:59 | 16min37s |
| 14 | ESPURIA-TELA-RETRATADA-UM-JEITO j1 | 00:06:11 | 02:23:10 | 136min59s |

São seis tentativas recusadas, quatro intervalos até re-pouso mensuráveis, totalizando 627min38s. Fontes: `logs/deploy/historico.log` e os `deploy.log`/`deploy_revert.log` de x_4.

Em dez das vinte noites não consta espera ou recusa (05, 08, 09, 11, 12, 13, 15, 16, 20 e 22/12). Ausência absoluta de espera nessas noites [nao verificado].

_6608 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
