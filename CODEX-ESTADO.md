# CODEX-ESTADO

> Ultima resposta processada: **26/12/2026 23:10** · publicado em **26/12/2026 23:11** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 26/12 23:10 · sessao 0efd9f3f9f7e · GESTAO-DE-CAMPO-PAGINA-UNICA · leitura · origem=Code

RESUMO: bloqueia 4 | fila 4 | proximo: incorporar correções e REDs no primeiro lote ainda não aberto | onde: app/colaboradores/services/estrutura.py:439

## BLOQUEIOS

**B1 — Lote 1. Vínculo de supervisão latente escapa da cobrança de conta.**
- Sequência: dar posto vazio a A com conta válida → desativar posto → desligar conta → reativar posto. A volta a ser supervisor sem conta. O mesmo ocorre desligando e reativando o colaborador. `app/colaboradores/services/estrutura.py:148-162,439-447`; `app/colaboradores/views.py:1066-1084`; `app/colaboradores/services/desligamento.py:315-339`.
- Conserto menor: recusar desligamento da conta enquanto houver vínculo latente capaz de voltar e permitir sua retirada explícita pelo Excluir, com confirmação e escritor único.
- RED: reproduzir ambas as sequências pelas rotas existentes, cobrando a recusa sem alteração de vínculo, conta ou trilha até Excluir.

**B2 — Lote 3. Endereço antigo perde a normalização dos filtros.**
- `?aba=postos&praca=todos` mostra zero postos com o seletor indicando Todas as praças. O valor antes significava ausência de filtro. `estado=%20sem%20` também perde seu significado anterior. `app/core/filtro.py:75-85`; `app/core/views_painel_campo.py:98-100`; `app/templates/core/partials/_supervisores_script.html:33-36`.
- Conserto menor: reutilizar a normalização existente e permitir limpar praça inexistente.
- RED: conferir os resultados efetivamente exibidos com `praca=todos`, praça desativada e parâmetros com espaços.

**B3 — Lote 3. Busca altera silenciosamente o lado anterior.**
- Selecionar Com supervisor → buscar → clicar Sem supervisor → limpar. Durante a busca o clique aparentemente nada faz, mas a limpeza retorna ao lado diferente do original. `app/templates/core/partials/_supervisores_script.html:33-50,294`.
- Conserto menor: preservar o lado anterior enquanto a busca força Todos.
- RED: acrescentar o clique intermediário ao teste `app/core/tests/test_smoke_supervisao_campo.py:450`.

**B4 — Lote 3. Corrida herdada de releitura afeta a nova criação de supervisor.**
- Fechar gaveta com gravação pendente → ligar conta pelo + Supervisor → iniciar releitura A → resposta da gaveta dispara releitura B → A chega e é descartada → B fica pendente. A interface anuncia sucesso e libera os comandos com a lista antiga. `app/templates/colaboradores/partials/_gaveta_posto_script.html:146-167,240-244`; `app/templates/core/partials/_supervisores_script.html:164-203,388-389`.
- Conserto menor: aguardar a releitura efetivamente aplicada e tratar ausência de resposta com indicação de estado pendente. [nao verificado]
- RED: controlar as duas respostas, manter B pendente e cobrar que a tela não apresente a operação como concluída com dados antigos.

## FILA

- F1. Cancelar a escolha de conta oculta o botão focado sem devolver o foco ao seletor. `app/templates/core/partials/_supervisores_script.html:289-292`.
- F2. Releitura tardia pode fechar o + Supervisor enquanto o usuário ainda está escolhendo. `app/templates/core/partials/_supervisores_script.html:207-225`.
- F3. Corrida anterior da gaveta genérica permite que a resposta de A sobrescreva o conteúdo de B. Fora do diff. `app/templates/core/_drawer_generico.html:12-39`.
- F4. `totais_pracas` é calculado no servidor e conferido pelo teste, mas a tela usa outra agregação dos mesmos dados. Eliminar a testemunha sem consumidor e medir o total exibido. `app/core/views_painel_campo.py:94`; `app/core/tests/test_painel_campo_postos.py:84`; `app/templates/core/partials/_supervisores_script.html:94`.

## FALTA NOS LOTES 4 E 5

- Histórico na gaveta, compatibilidade do endereço histórico, navegação de dia e retorno à lista. Ainda existe a página separada. `app/templates/core/painel_campo.html:12-46`.
- Limpeza remanescente da L-111 e provas integrais do Pronto a 1920/1366, equivalência dos dias e tempo de abertura. [nao verificado]

## RESPOSTAS DE 1 A 10

1. **Itens (1)-(5).** Página única de campo, barra, empresa, equipe, turno, criação com conta válida, motivo vermelho, Excluir na linha sem Desfazer e confirmação da escolha implementados, com as ressalvas B1-B4. `app/core/views_painel_campo.py:74-105`; `app/templates/core/partials/_supervisores_quadros.html:27-83`; `app/templates/core/partials/_supervisores_linha.html:2-15`.
2. **Concorrência.** Nos cinco gestos sobre postos ativos, nenhuma inversão comprovada. Postos em PK crescente, depois ligações em PK crescente. Excluir reúne origem e destino na mesma transação. B1 permanece. `app/colaboradores/services/estrutura.py:206-240,369-389,431-447`; `app/core/views_supervisao_campo.py:226-264`.
3. **Outros caminhos.** Escritores explícitos convergem na porta existente. Reativações escapam pelo B1. A lista da gaveta passa a usar a mesma elegibilidade e motivo. `app/core/portas.py:462-463`; `app/core/views_supervisao_campo.py:138-147`.
4. **Números.** Postos ativos, equipe ativa pelo FK único, turno oficial e agregação por praça preservam o universo anterior. Com gente filtra ambos os lados e suas somas. `app/colaboradores/services/gaveta_posto.py:28-36`; `app/core/views_supervisao_campo.py:23-59`; `app/templates/core/partials/_supervisores_script.html:34-59`.
5. **Busca e endereços.** Busca sem acento pelos quatro campos, incluindo postos do escolhido, está implementada. B2 e B3 quebram a compatibilidade e o retorno em casos específicos. `app/core/views_supervisao_campo.py:34-49`; `app/templates/core/partials/_supervisores_script.html:17-50`.
6. **Tela.** Trava cliques repetidos e distingue recusa, falha de gravação e falha de releitura. B4 demonstra sucesso anunciado com dados defasados. `app/templates/core/partials/_supervisores_script.html:155-209`.
7. **Permissão e dados.** Rotas cobram `gerir_usuarios`, textos são escapados e CPF é entrada da busca. Os nomes da equipe passam a integrar o HTML inteiro. Aplicabilidade do escopo por empresa à gestão global [nao verificado]. `app/core/views_supervisao_campo.py:129-155,255-264`; `app/colaboradores/mixins.py:238-266`; `app/templates/core/partials/_supervisores_quadros.html:80-83`.
8. **Desempenho.** Teste compara 1 com 23 postos e exige quantidade constante de consultas, com teto de 16 na leitura isolada. Não identifiquei N+1. `app/core/tests/test_supervisao_campo.py:382-419`. Contagem executada [nao verificado].
9. **Segunda regra.** Equipe, turno, atividade e elegibilidade reutilizam os leitores existentes. A agregação redundante de praça está em F4. `app/colaboradores/services/gaveta_posto.py:28-36`; `app/core/atos_de_gestao.py:642-653`; `app/colaboradores/services/estrutura.py:325-352`.
10. **Testes.** Os smokes conferem corpo dos pedidos e resultados exibidos, preservando as principais cobranças anteriores. Faltam os quatro REDs acima e permanece a fragilidade F4. `app/core/tests/test_smoke_supervisao_campo.py:363-410,450-564,643-665`.

## NAO VERIFICADO

- Execução de testes, mutantes, comportamento no navegador real, latência, quantidade de contas livres por perfil e vínculos legados existentes em produção. [nao verificado] [nao verificado]
- Hash por metadados Git, ausentes na cópia fornecida. [nao verificado]

## 26/12 23:08 · sessao 7736d03c4d68 · - · - · origem=Ronald (tmux)

- **Bloqueio, lote 1:** dar um posto vazio a A com conta válida → desativar o posto → desligar a conta → reativar o posto devolve A sem conta. `desligar_conta` usa o leitor que exclui postos inativos e a reativação não cobra conta (`estrutura.py:148-163,431-447,70-91`; `colaboradores/views.py:1036-1053,1066-1084`). RED pelas quatro portas. A cura pode preservar o cadastro recusando desligamento enquanto houver vínculo latente e fazendo Excluir retirar explicitamente esses vínculos pelo escritor existente.
- **Mesmo defeito:** desligar o colaborador A, desligar sua conta e reativá-lo faz reaparecer o posto sem conta (`desligamento.py:230-232,315-339`; `colaboradores/views.py:1669-1685`; `estrutura.py:157-159,439-441`). RED com essas portas. Se houver dois vínculos legados ativos, retirar a conta do dono oculto e posteriormente desligar o dono atual também revela o vínculo sem conta; existência desse legado na produção [não verificado].
- **Concorrência:** nenhum impasse comprovado entre os cinco gestos. Postos são travados em PK crescente seguidos das ligações em PK crescente; Excluir trava origem e destino juntos; desligar/trocar não adquire trava de posto. O desligamento da pessoa usa `NO KEY UPDATE` e não escreve as tabelas de supervisão (`estrutura.py:206-240,369-389,431-447`; `views_supervisao_campo.py:226-264`; `chamados/models.py:3304`; `desligamento.py:230-232`). Os testes exercitam a concorrência real com desligamento (`test_porta_posto_supervisor.py:522-630`).
- `ligar_conta` verifica validade e unicidade; sua escrita é protegida por restrições do banco. Não encontrei retorno de dono sem conta produzido por ligar diretamente (`estrutura.py:392-428`; `colaboradores/models.py:684-690`). As portas de gestão convergem no escritor (`core/portas.py:462-463`; `views_supervisao_campo.py:191-264`).
- Permissão `gerir_usuarios` continua cobrada. A página transmite todos os nomes em `data-busca`; há juiz de visibilidade por empresa/perfil, mas verificar se se aplica à gestão global por `gerir_usuarios` depende da política [não verificado]. (`views_painel_campo.py:74-105`; `views_supervisao_campo.py:23-49,129-155`; `mixins.py:238-265,322-332`).

## 26/12 23:08 · sessao 00b771a8cb86 · - · - · origem=Ronald (tmux)

Lote 3, achados para consolidação:

- **Busca muda silenciosamente o lado guardado.** Escolher Com supervisor, buscar, clicar Sem supervisor enquanto o filtro força Todos, limpar. Retorna ao lado Sem, contrariando a volta prometida. Desabilitar a mudança de lado durante a busca. RED no teste existente, incluindo clique entre busca e limpeza. `app/templates/core/partials/_supervisores_script.html:33–50,294`; `app/core/tests/test_smoke_supervisao_campo.py:450–480`.
- **Praça sem postos ativos produz filtro invisível.** Abrir endereço guardado com essa praça, o select apresenta Todas, enquanto o estado filtra pelo ID ausente. Normalizar ou apresentar explicitamente a praça e permitir limpeza. RED com praça cujo único posto foi desativado. `app/core/views_painel_campo.py:98–100`; `app/templates/core/partials/_supervisores_quadros.html:70–73`; `app/templates/core/partials/_supervisores_script.html:7,33–36`.
- **Corrida de releitura permite sucesso com tela antiga sem aviso.** Fechar gaveta com gravação pendente, dar posto, iniciar GET Q. A gravação da gaveta termina, dispara GET R. Q chega e é descartado pela série, a gravação libera a interface e anuncia sucesso, R permanece pendente. Aguardar releitura efetivamente aplicada e tratar timeout. RED com as duas respostas controladas. `app/templates/colaboradores/partials/_gaveta_posto_script.html:146–167,240–244`; `app/templates/core/partials/_supervisores_script.html:164–203,388–389`.

Fila: Cancelar conta oculta foco sem restaurá-lo (`_supervisores_script.html:289–292`). GET tardio pode apagar criação em curso (`:207–225`). Modal genérico permite resposta antiga sobrescrever abertura mais recente, comportamento anterior (`app/templates/core/_drawer_generico.html:12–39`).

Releitura HTTP 500 depois de gravação tem aviso explícito, conforme aval anterior `app/docs/CORTES.md:1987`, e teste `app/core/tests/test_smoke_supervisao_campo.py:643–665`. Testes efetivos de ambos os lados, acentos e praça permanecem em `:450–514`. Texto de cadastro está escapado no template e empregado por `textContent`/`Option` (`_supervisores_quadros.html:80–83`, `_supervisores_script.html:94–95,122–123,148`). Não executei testes.

## 26/12 23:07 · sessao 5d5efe77c351 · - · - · origem=Ronald (tmux)

- Lote 2 preserva a equipe ativa do cadastro e o turno oficial, inclusive exclusão de postos inativos, pessoas sem posto e deduplicação de vínculos de supervisão. `app/core/views_supervisao_campo.py:23-59`, `app/colaboradores/services/estrutura.py:148-162`, `app/colaboradores/services/gaveta_posto.py:28-36`.
- Não identifiquei segunda regra de equipe, turno, atividade ou elegibilidade. `app/ponto/turnos.py:2359-2456`, `app/core/atos_de_gestao.py:642-653`, `app/colaboradores/services/estrutura.py:325-352`.
- **Regressão de endereço no lote 3.** `?aba=postos&praca=todos` era ausência de filtro e agora esconde todos os postos, enquanto o seletor aparenta estar em Todas as praças. `app/core/filtro.py:75-85`, `app/core/views_painel_campo.py:98-100`, `app/templates/core/partials/_supervisores_script.html:31-36`. Normalizar parâmetros pelo leitor anterior. Teste deve abrir esse endereço e verificar todos os postos, incluindo variantes com espaços.
- Permissão `gerir_usuarios` preservada. Nomes agora são carregados no HTML, mas já eram pesquisáveis pela mesma permissão. Não identifiquei CPF exposto. `app/core/views_painel_campo.py:74-76`, `app/core/views_supervisao_campo.py:129-155`, `app/templates/core/partials/_supervisores_quadros.html:80-83`.
- Consultas em lote sem N+1 aparente. Teste compara um posto com 23 e exige até 16 consultas na leitura isolada. Contagem executada [não verificado]. `app/core/tests/test_supervisao_campo.py:382-419`.
- Testes de praça transferiram a verificação do recorte para o smoke. A normalização dos endereços antigos permanece sem cobertura. `app/core/tests/test_painel_campo.py:641-645`, `app/core/tests/test_smoke_supervisao_campo.py:482-495`.

## 26/12 22:52 · sessao 35e0e0aebc8e · EC141-JORNADA-42H-1012-1110 · leitura · origem=Code

RESUMO: achado | proximo: executar a prova na sombra, conferindo a fotografia entre as partes | onde: bin/sombra.sh:136-166,624

ARQUIVO: prova.py

```python
import sys
sys.dont_write_bytecode = True

from datetime import datetime, date, timedelta
from decimal import Decimal
from zoneinfo import ZoneInfo

# Alterar PARTE entre execucoes. Manter as demais constantes.
PARTE = 0
PARTES = 128
PRAZO = 65
AGORA = datetime(2026, 12, 26, 17, 15, tzinfo=ZoneInfo("America/Sao_Paulo"))
CONTROLE = False

import ast
import hashlib
import inspect
import io
import json
import logging
import re
import signal
import socket
import subprocess
import textwrap
from collections import Counter
from contextlib import ExitStack, redirect_stdout, redirect_stderr
from unittest.mock import patch

from freezegun import freeze_time

from django.conf import settings
from django.db import connection, transaction
from django.db.migrations.executor import MigrationExecutor
from django.db.models.query import QuerySet

from colaboradores.models import Empresa
from core import models as core_models
from core import regua_cct
from folha import export
from inteligencia.models import MetricaSnapshot
from ponto import motor_calculo_v2
from ponto.models import DiaPago
from ponto.janelas import janela_fechamento
from ponto.services import fechamento, dia_pago
from ponto.services.esmeril_espelho import CHAVE_LAVRA_DE_PROD
from ponto.calculador.alimentacao import (
    insumos_do_calculador,
    rubricas_por_dia,
)


COMPETENCIAS = ((12, 2026), (1, 2027))
NIVEIS = (
    "EMPRESA", "UNIVERSO", "REGUA", "DIA_MOTOR", "DIA_ORACULO",
    "MENSAL", "RUBRICA", "CLASSIFICACAO", "ENTRADA", "RETIDO", "TXT",
)

ALVO = ("core", "0018_carga_semanal")
TABELA = "juliani.core_cargasemanal"
CANDIDATA = hasattr(core_models, "CargaSemanal")

fatos = {}
pendentes = set()
falhas = []
universo_pronto = False
tabela_ausente_depois = None
banco_conferido = False
marcador_lavra = None


class FalhaProva(Exception):
    pass


class PrazoExcedido(BaseException):
    pass


class SaidaTentada(BaseException):
    pass


class SQLFalhou(BaseException):
    pass


def exigir(condicao, motivo):
    if not condicao:
        raise FalhaProva(motivo)


def prazo(signum, frame):
    raise PrazoExcedido()


def bloquear(*args, **kwargs):
    raise SaidaTentada()


def json_extra(v):
    if isinstance(v, Decimal):
        return {"decimal": str(v)}
    if isinstance(v, (date, datetime)):
        return v.isoformat()
    raise TypeError(type(v).__name__)


def cru(v):
    return json.dumps(
        v, default=json_extra, ensure_ascii=False,
        sort_keys=True, separators=(",", ":"), allow_nan=False,
    )


def comp(mes, ano):
    return f"{mes:02d}/{ano}"


def dias_entre(ini, fim):
    dia = ini
    while dia <= fim:
        yield dia
        dia += timedelta(days=1)


def adicionar(destino, chave, nivel, campo, valor, dia=None):
    k = (*chave, dia.isoformat() if dia is not None else "-", nivel, campo)
    exigir(k not in destino, "fato_duplicado")
    destino[k] = cru(valor)


def tipo_da_falha(exc):
    if isinstance(exc, FalhaProva):
        return f"{type(exc).__name__}.{exc.args[0]}"
    if isinstance(exc, SQLFalhou):
        return f"{type(exc).__name__}.{exc.args[0]}"
    causa = exc.__cause__
    return (
        f"{type(exc).__name__}.{type(causa).__name__}"
        if causa is not None else type(exc).__name__
    )


def falhar(chave, exc):
    falhas.append((*chave, tipo_da_falha(exc)))


# O modo leitura nao precisa escrever.
# fechamento.py:755-762,1184-1198,1389-1395,1460
# Savepoints internos sao permitidos, inclusive o de dia_pago.lavrar.
def vigiar_sql(execute, sql, params, many, context):
    s = str(sql).strip()
    permitido = re.match(
        r"^(SELECT\b|SHOW\b|SAVEPOINT\b|"
        r"RELEASE\s+SAVEPOINT\b|ROLLBACK\s+TO\s+SAVEPOINT\b)",
        s, re.IGNORECASE,
    )
    perigoso = re.search(
        r"\b(FOR\s+(NO\s+KEY\s+UPDATE|UPDATE|SHARE|KEY\s+SHARE)|"
        r"nextval\s*\(|setval\s*\(|pg_advisory_\w+\s*\()",
        s, re.IGNORECASE,
    )
    if not permitido or perigoso or ";" in s.rstrip(";"):
        raise SaidaTentada()
    try:
        return execute(sql, params, many, context)
    except Exception as exc:
        raise SQLFalhou(type(exc).__name__) from exc


def tabela_existe():
    with connection.cursor() as cur:
        cur.execute("SELECT to_regclass(%s) IS NOT NULL", [TABELA])
        return cur.fetchone()[0]


def migrar():
    # A operacao REAL da migration, inclusive RunPython.
    # core/migrations/0018_carga_semanal.py:11-25,35-91
    #
    # O executor resolve o plano. Aplicamos a migration do plano
    # sem registrar em django_migrations, cujo sequence preexistente
    # poderia avancar mesmo com rollback no PostgreSQL.
    # Compatibilidade desta API do Django: [nao verificado].
    ex = MigrationExecutor(connection)
    plano = ex.migration_plan([ALVO])

    exigir(len(plano) == 1, "plano_migration_inesperado")
    migration, reversa = plano[0]
    exigir(
        (migration.app_label, migration.name) == ALVO and not reversa,
        "migration_inesperada",
    )

    pais = sorted(
        no.key for no in ex.loader.graph.node_map[ALVO].parents
    )
    estado = ex.loader.project_state(nodes=pais)

    with connection.schema_editor(atomic=True) as editor:
        migration.apply(estado, editor)

    exigir(tabela_existe(), "tabela_nao_nasceu")

    with connection.cursor() as cur:
        cur.execute("SET CONSTRAINTS ALL IMMEDIATE")


def montar_expressoes():
    # A chamada do escritor sai da propria arvore em uso.
    # Nenhum argumento financeiro e reconstituido pela prova.
    # fechamento.py:1470-1506,1524-1557
    arvore = ast.parse(textwrap.dedent(inspect.getsource(
        fechamento.recalcular_fechamento_mes
    )))

    chamadas = {}
    preparacao = {}

    for no in ast.walk(arvore):
        if (
            isinstance(no, ast.Call)
            and isinstance(no.func, ast.Name)
            and no.func.id == "_lavrar_dia_pago"
        ):
            for kw in no.keywords:
                if kw.arg == "versao" and isinstance(kw.value, ast.Constant):
                    versao = kw.value.value
                    exigir(versao not in chamadas, "lavra_duplicada_no_codigo")
                    chamadas[versao] = compile(
                        ast.Expression(body=no), "<lavra_real>", "eval"
                    )

        if isinstance(no, ast.Assign):
            for alvo in no.targets:
                if (
                    isinstance(alvo, ast.Name)
                    and alvo.id in ("_ins_o", "_rub_o")
                ):
                    exigir(
                        alvo.id not in preparacao,
                        "preparacao_oraculo_duplicada",
                    )
                    preparacao[alvo.id] = compile(
                        ast.Module(body=[no], type_ignores=[]),
                        "<preparacao_real>", "exec",
                    )

    exigir(set(chamadas) == {"motor", "oraculo"}, "chamadas_da_lavra")
    exigir(set(preparacao) == {"_ins_o", "_rub_o"}, "preparacao_oraculo")
    return chamadas, preparacao


def lavrar_em_memoria(ns, expressao, cid, mes, ano, versao):
    # dia_pago.py:147-194,247-326,327-378
    # Interceptamos somente a fronteira final, dia_pago.py:380-383.
    linhas = []
    exclusoes = 0
    insercoes = 0

    def delete(qs, *args, **kwargs):
        nonlocal exclusoes
        if qs.model is not DiaPago:
            raise SaidaTentada()
        exclusoes += 1
        return 0, {}

    def bulk_create(qs, objs, *args, **kwargs):
        nonlocal insercoes
        if qs.model is not DiaPago:
            raise SaidaTentada()
        insercoes += 1
        novas = list(objs)

        for obj in novas:
            exigir(
                obj.colaborador_id == cid
                and obj.mes == mes and obj.ano == ano
                and obj.versao == versao and obj.pk is None,
                "linha_lavra_fora_do_escopo",
            )

        linhas.extend(novas)
        return novas

    with patch.object(QuerySet, "delete", delete), \
         patch.object(QuerySet, "bulk_create", bulk_create):
        n = eval(expressao, ns, ns)

    exigir(exclusoes == insercoes == 1, "fronteira_da_lavra")
    exigir(n == len(linhas), "quantidade_da_lavra")
    exigir(
        sum(x.tipo == DiaPago.TIPO_AJUSTE for x in linhas) == 1,
        "ajuste_da_lavra",
    )
    return linhas


def calcular(cid, emp, mes, ano, chamadas, preparacao):
    # Mensal devido, inclusive guardadas.
    # fechamento.py:654-683,755-814,1389-1395,2270-2275
    original = fechamento._forma_da_leitura
    capturas = {}
    erros_internos = []

    codigo = fechamento.recalcular_fechamento_mes.__code__

    def forma(fech, retornar_objeto):
        fr = sys._getframe(1)
        exigir(fr.f_code is codigo, "origem_da_leitura")
        exigir(
            fr.f_locals["somente_leitura"]
            and not fr.f_locals["grava"]
            and retornar_objeto,
            "modo_da_leitura",
        )
        exigir(fech.colaborador_id == cid, "pessoa_da_leitura")
        exigir(not capturas, "leitura_duplicada")

        ns = {**fr.f_globals, **fr.f_locals}
        ns.update(
            _lavrar_dia_pago=dia_pago.lavrar,
            insumos_do_calculador=insumos_do_calculador,
            rubricas_por_dia=rubricas_por_dia,
        )

        # Mapas crus da mesma grade, inclusive ausencia de resposta.
        # fechamento.py:1113,1337-1379
        capturas["grade"] = {
            campo: dict(ns[var])
            for campo, var in (
                ("minutos_abonados", "_abono_dia"),
                ("minutos_previstos", "_prev_dia_m"),
                ("minutos_realizados", "_real_dia_m"),
            )
        }

        capturas["motor"] = lavrar_em_memoria(
            ns, chamadas["motor"], cid, mes, ano, "motor"
        )

        # Lavra aditiva real do oraculo, vigente nas duas competencias.
        # fechamento.py:1522-1557
        try:
            exec(preparacao["_ins_o"], ns, ns)
            exec(preparacao["_rub_o"], ns, ns)
            capturas["oraculo"] = lavrar_em_memoria(
                ns, chamadas["oraculo"], cid, mes, ano, "oraculo"
            )
        except dia_pago.RecusaDeProcedencia as exc:
            # A recusa de procedencia e uma resposta prevista pelo
            # escritor do oraculo, que preserva sua lavra anterior.
            # fechamento.py:1556-1569; dia_pago.py:118,339
            capturas["recusa_oraculo"] = str(exc)

        return original(fech, retornar_objeto)

    # A grade e a causa do espelho podem absorver Exception.
    # A excecao declarada de grade sem celula representa ausencia.
    # As outras falhas internas devem reprovar.
    # fechamento.py:1356-1379
    def trace(frame, evento, arg):
        if frame.f_code is not codigo:
            return None
        frame.f_trace_lines = False
        if evento == "exception":
            _, exc, _ = arg
            if isinstance(exc, Exception) and not isinstance(
                exc, (fechamento._GradeSemCelula, StopIteration)
            ):
                erros_internos.append(type(exc).__name__)
        return trace

    trace_anterior = sys.gettrace()

    with patch.object(fechamento, "_forma_da_leitura", forma):
        try:
            sys.settrace(trace)
            resultado = fechamento.recalcular_fechamento_mes(
                mes, ano,
                empresa_id=emp.pk,
                colaborador_ids=[cid],
                somente_leitura=True,
                lavrar_dias_pagos=False,
                calcular_devido=True,
                retornar_objeto=True,
                propagar_falha=True,
                agora=AGORA,
            )
        finally:
            sys.settrace(trace_anterior)

    exigir(not erros_internos, "excecao_interna_do_fechamento")
    exigir(set(resultado) == {cid}, "fechamento_ausente")
    exigir("motor" in capturas, "lavra_motor_ausente")

    fech = resultado[cid]
    exigir(fech.pk is None, "mensal_nao_destacado")
    return fech, capturas


def fotografar_lavra(emitir, nivel, linhas, ini, fim):
    vistos = set()

    for x in linhas:
        exigir(x.data not in vistos, "dia_duplicado_na_lavra")
        vistos.add(x.data)

        emitir(nivel, "linha", True, x.data)
        emitir(nivel, "tipo", x.tipo, x.data)

        # Todos os campos de dinheiro, inclusive ajuste e grade.
        # dia_pago.py:33-46; ponto/models.py:321-389
        for campo in dia_pago.CAMPOS:
            emitir(nivel, campo, getattr(x, campo), x.data)

        for campo in (
            "furo_apurado", "detalhe", "versao_motor",
            "versao_dna", "evento_origem",
        ):
            emitir(nivel, campo, getattr(x, campo), x.data)

    for dia in dias_entre(ini, fim):
        if dia not in vistos:
            emitir(nivel, "linha", False, dia)


def linha_txt_sem_matricula(linha, col):
    # Mascarar exclusivamente a matricula do registro 10.
    # folha/export.py:34-44,215-256
    if linha.startswith("10"):
        mat = (col.codigo_dominio or "").strip().zfill(10)
        exigir(linha.startswith("10" + mat), "matricula_txt_inesperada")
        return "10" + "X" * len(mat) + linha[2 + len(mat):], None

    p = export.partes_da_linha(linha)
    exigir(p is not None and p["reg"] == "11", "registro_txt_desconhecido")
    dia = datetime.strptime(p["data"], "%Y%m%d").date()
    return linha, dia


def medir_pessoa(chave, emp, mes, ano, ini, fim, integrado,
                 chamadas, preparacao):
    cid = chave[2]
    foto = {}

    def emitir(nivel, campo, valor, dia=None):
        adicionar(foto, chave, nivel, campo, valor, dia)

    fech, captura = calcular(cid, emp, mes, ano, chamadas, preparacao)
    col = fech.colaborador

    # (a) Lavra real anterior ao bulk_create.
    fotografar_lavra(emitir, "DIA_MOTOR", captura["motor"], ini, fim)

    for campo, mapa in captura["grade"].items():
        for dia in dias_entre(ini, fim):
            emitir("DIA_MOTOR", "grade." + campo, mapa.get(dia), dia)

    if "oraculo" in captura:
        emitir("DIA_ORACULO", "estado", "lavrado")
        fotografar_lavra(
            emitir, "DIA_ORACULO", captura["oraculo"], ini, fim
        )
    else:
        emitir("DIA_ORACULO", "estado", "recusa_de_procedencia")
        emitir("DIA_ORACULO", "motivo", captura["recusa_oraculo"])

    # (b) Todos os campos concretos do objeto mensal destacado.
    # ponto/models.py:403-495; fechamento.py:2261-2275
    for campo in fech._meta.concrete_fields:
        nome = campo.attname
        if campo.primary_key or nome == "colaborador_id":
            continue
        valor = getattr(fech, nome)

        if nome == "observacao":
            # Texto livre pode conter dado pessoal; comparar sua
            # identidade sem publicar o texto.
            emitir(
                "MENSAL", "observacao.sha256",
                hashlib.sha256((valor or "").encode("utf-8")).hexdigest(),
            )
        else:
            emitir("MENSAL", nome, valor)

    # Rubricas mensais na autoridade que alimenta o TXT.
    # folha/export.py:388-397,419-475,1156-1163
    rub_map = export._rubricas_map(emp)
    eventos = list(export.eventos_do_fechamento_da_competencia(fech))

    emitir("RUBRICA", "quantidade", len(eventos))

    for i, (evento, valor) in enumerate(eventos):
        prefixo = f"{i:04d}.{evento}"
        rub = rub_map.get(evento)
        emitir("RUBRICA", prefixo + ".valor", valor)
        emitir("RUBRICA", prefixo + ".codigo",
               rub.codigo_fopag if rub is not None else None)
        emitir("RUBRICA", prefixo + ".tipo",
               rub.tipo if rub is not None else None)

    # Regua por pessoa e data pela autoridade real.
    # core/regua_cct.py:344-432
    for dia in dias_entre(ini, fim):
        regua = regua_cct.regua_para(col, dia)
        exigir(isinstance(regua, dict) and bool(regua), "regua_ausente")

        for campo, valor in regua.items():
            emitir("REGUA", campo, valor, dia)

    # (c) Classificacao sobre o proprio objeto devido.
    # folha/export.py:881-1153
    itens = export.classificar_export(
        emp, mes, ano, fechamentos=[fech]
    )
    exigir(
        len(itens) == 1 and itens[0]["colaborador_id"] == cid,
        "universo_da_classificacao",
    )
    item = itens[0]

    for campo, valor in item.items():
        if campo not in ("nome", "codigo_dominio", "colaborador_id"):
            emitir("CLASSIFICACAO", campo, valor)

    retido = item["status"] != "entra"
    emitir("ENTRADA", "juiz", not retido)
    emitir("RETIDO", "presente", retido)

    if retido:
        emitir("RETIDO", "motivo", item["motivo"])

        # Valores mensais crus ja estao em MENSAL.
        # A prontidao e a funcao real, sem arredondamento adicional.
        # folha/export.py:1203-1287
        for campo, valor in export.prontidao(fech).items():
            emitir("RETIDO", "prontidao." + campo, valor)

    # (d) Montagem real. Por pessoa para vincular tambem registro 11.
    # folha/export.py:804-856
    if integrado:
        linhas, entradas = export.montar_linhas_export(
            emp, mes, ano, itens=itens, fechamentos=[fech]
        )
        exigir(entradas <= {cid}, "universo_da_entrada")
        emitir("ENTRADA", "txt", cid in entradas)
        emitir("TXT", "estado", "integrado")
        emitir("TXT", "quantidade", len(linhas))

        for i, linha in enumerate(linhas):
            valor, dia = linha_txt_sem_matricula(linha, col)
            emitir("TXT", f"linha.{i:06d}", valor, dia)

    else:
        # Estado real reconhecido pelo simulador.
        # simular_folha.py:133-140
        emitir("ENTRADA", "txt", None)
        emitir("TXT", "estado", "sem_integracao")
        emitir("TXT", "quantidade", 0)

    return foto


def medir():
    global universo_pronto, marcador_lavra

    chamadas, preparacao = montar_expressoes()

    # O proprio --rodar repoe este marcador antes de cada chamada.
    # bin/sombra.sh:136-166
    m = MetricaSnapshot.objects.filter(
        chave=CHAVE_LAVRA_DE_PROD,
        escopo="frota",
        escopo_id=None,
    ).order_by("-data_ref").first()

    exigir(m is not None, "marcador_lavra_ausente")
    marcador_lavra = {
        "data_ref": m.data_ref.isoformat(),
        "md5": (m.detalhe or {}).get("md5"),
        "data_ref_em_prod": (m.detalhe or {}).get("data_ref_em_prod"),
    }
    exigir(all(marcador_lavra.values()), "marcador_lavra_incompleto")

    trabalhos = []

    for mes, ano in COMPETENCIAS:
        competencia = comp(mes, ano)

        for emp in Empresa.objects.order_by("pk"):
            # Universidade real, sem filtro proprio de situacao.
            # fechamento.py:511-574
            ids = list(
                fechamento.universo_da_competencia(mes, ano, emp.pk)
                .order_by("pk").values_list("pk", flat=True)
            )
            ids = [cid for cid in ids if cid % PARTES == PARTE]

            # ponto/janelas.py:66-69
            ini, fim = janela_fechamento(mes, ano, emp)

            # folha/export.py:23-33
            try:
                export.codigo_no_sistema_dominio(emp)
                integrado = True
            except ValueError:
                integrado = False

            kempresa = (competencia, emp.pk, 0)
            prefixo = f"parte.{PARTE}."

            adicionar(
                fatos, kempresa, "EMPRESA", prefixo + "janela",
                [ini, fim],
            )
            adicionar(
                fatos, kempresa, "EMPRESA", prefixo + "universo",
                len(ids),
            )
            adicionar(
                fatos, kempresa, "EMPRESA", prefixo + "integrado",
                integrado,
            )

            for cid in ids:
                chave = (competencia, emp.pk, cid)
                adicionar(fatos, chave, "UNIVERSO", "presente", True)
                pendentes.add(chave)
                trabalhos.a

[truncado em 20000 de 44477 caracteres]

## 26/12 22:49 · sessao 51e4bee1813f · CENTRAL-DE-ACAO-GAVETA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 7 | proximo: executar o rito corrigido | onde: x_8_rito_corrigido.txt:6 [nao verificado]
ITENS: 1 verde | 2 verde | 3 verde | 4 verde | 5 verde [nao verificado]

**DIVERGENCIA**

Nenhuma pendente. D1, D2 e D3 respondidas. x_8:6-10.

**OBSERVACAO**

1. D3 respondida por «sobre o log e o recibo do MESMO job» e «o passo so fica verde com rc 0 dele». A reutilização da inteira certificada está autorizada pelo item 4 de RAIAS. `bin/pista_certifica.sh:54-79`, `.claude/skills/raias-e-pouso/SKILL.md:41-45`.
2. A saída prevista em «Se o seletor recortar ou o certificador recusar um job verde» conduz à porta canônica de pouso da própria cópia. `x_8:6`, `bin/suite.sh:790-819`.
3. Precisão técnica: a igualdade exigida é Ran = Found menos os podados pela quarentena, com rc 0 e oom=0. A exigência do rc 0 do certificador preserva integralmente esse critério. `bin/pista_certifica.sh:73-79,107-115`, x_8:6.
4. D1 e D2 permanecem respondidas pela verificação exclusiva da junção e pela volta intermediária da árvore junta. `x_8:6,8`, `CLAUDE.md:150-154`, `.claude/skills/cura-e-selos/SKILL.md:38-54`.
5. A dispensa da releitura do código guardado permanece respeitada. A leitura final conserva o APROVA-DIFF e a leitura integral de fio.py exigidos pelo aval. `x_8:8-9`, `app/docs/CORTES.md:2434`.
6. «Sem ponto novo» preservado. A largura possui autorização expressa para entrar na junção, em commit próprio, se estiver pronta. `x_8:4`, `app/docs/CORTES.md:2447-2449`.
7. A bateria paralela respeita a vez concedida. Eventuais consertos exigem novamente os portões da árvore definitiva, pela frase «POUSO so com 2 a 6 verdes no mesmo commit». `x_8:7,10-11`, `app/docs/CORTES.md:2434-2436`.

**NAO VERIFICADO**

Junção efetiva, seleção da inteira, precedente citado, recibos, certificação, disponibilidade das pistas, vez real da VM e execução dos portões. [nao verificado]

## 26/12 22:48 · sessao 82b5cabbdec5 · EC141-JORNADA-42H-1012-1110 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO, mutantes e recorte | onde: app/escala/models.py:1040

- Hora ilegível: protegidas as conversões dos horários, intervalo e jornada. `app/escala/models.py:1040`
- A fotografia cadastral conserva o horário ilegível anterior, permitindo sua correção com trilha. `app/escala/services/cadastro_tipo.py:330`
- 24x48: restaurados os três trechos da main. Esse ciclo não exige motivo por excesso de carga. `app/templates/escala/wizard_tipo_escala.html:270,289,297`; `app/escala/models.py:68`
- Fase: acrescentado dublê do cadastro da carga no `setUp`. `app/colaboradores/tests/test_fase_12x36_tela.py:500`
- Fontes executadas sem banco: namespaces completados com os relógios existentes e a preparação cadastral. `app/ponto/tests/test_cadastro_futuro_c3.py:24`; `app/ponto/tests/test_e4b_c5_sem_banco.py:1067`; `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:373`
- Filtro de clique: roteiro aceita `fora_carga` vazio. `app/escala/tests/test_o122_etapa2_clique.py:224`
- Haiku: sessão aberta em outubro, antes do congelamento de dezembro. Renovado o login dentro do método. `app/core/tests/test_haiku_cirurgico.py:54,221,223`. Confirmação HTTP [nao verificado].
- Consultas: a contagem ocorria após novas requisições ao JSON e fragmento. Movida imediatamente após a captura, mantendo a exigência de uma consulta. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:924,926,933,936`. Medição efetiva [nao verificado].
- Corrigida a expectativa para `Folgas`. `app/escala/tests/test_carga_do_tipo.py:147`

**Defeitos a plantar**
- Retirar `OverflowError` do `except` em `app/escala/models.py:1047` → RED existente `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:382` e novo `app/escala/tests/test_carga_do_tipo.py:62`.
- Mover as chamadas de intervalo ou jornada para fora do `try` em `app/escala/models.py:1044,1046` → `app/escala/tests/test_carga_do_tipo.py:74`.
- Trocar `horas[campo] = hora` por `raise` em `app/escala/services/cadastro_tipo.py:358` → `app/escala/tests/test_carga_do_tipo.py:189`.
- Trocar `preenchido=request.POST` por `preenchido=None` em `app/escala/views_wizard.py:135` → `app/escala/tests/test_wizard_views.py:133`, que confere o apelido com espaços anteriores à normalização.
- Trocar `motivo=payload['motivo']` por `motivo=''` em `app/escala/views_wizard.py:135` → `app/escala/tests/test_wizard_views.py:143`, que confere os três espaços na reexibição.

AST dos 11 arquivos Python alterados e `git diff --check` concluídos. RED, mutantes e execução dos testes [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/escala/models.py:1003, testemunha=app/escala/models.py:387, RED=app/escala/tests/test_carga_do_tipo.py:62, quem-mais-le=app/escala/views.py:172 e app/colaboradores/services/vinculo.py:93 e app/escala/services/cadastro_tipo.py:372, juizes novos=0, padrao=Single Source of Truth.

## 26/12 22:46 · sessao d6c74c6e9f34 · CENTRAL-DE-ACAO-GAVETA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 5 | proximo: corrigir a certificacao da inteira | onde: bin/suite.sh:790-819
ITENS: 1 verde | 2 verde | 3 verde | 4 vermelho | 5 verde [nao verificado]

**DIVERGENCIA**

- D3 — x_8:6 considera suficiente a volta que selecionar a inteira. Essa chamada recebe motivo `volta-inteira`, enquanto o certificador só é acionado no modo `pouso`. Mais de 22 mil testes verdes não bastam. A inteira de pouso exige a porta da própria cópia e `pista_certifica.sh` rc 0. `bin/suite.sh:331-337`, `:790-819`, `.claude/skills/suite-e-pistas/SKILL.md:18`. RAIAS item 4 permite aproveitar uma suíte certificada da mesma árvore.

**OBSERVACAO**

1. D1 respondida por x_8:8, «VERIFICADOR DO CODEX SO DA JUNCAO», incluindo os consertos posteriores. Preserva a dispensa da releitura do código guardado. `.claude/skills/cura-e-selos/SKILL.md:38-54`.
2. D2 respondida por x_8:6, «VOLTA DO MEIO da arvore junta», pela porta exigida. A base informada rege ruff e host. O seletor Django compara contra o SHA do mapa de cobertura. `CLAUDE.md:150-154`, `bin/volta_intermediaria.sh:47-72`, `bin/suite_impacto.py:199-240`.
3. Bateria em paralelo na VM compatível com a suíte na pista e com a vez expressamente concedida. `app/docs/CORTES.md:2435-2436`, `:870`, `.claude/skills/suite-e-pistas/SKILL.md:18-24`.
4. Ordem volta, verificador e opus correta. Antes de abrir o opus, exigir a inteira certificada e anexar a resposta e a triagem do verificador. `.claude/skills/cura-e-selos/SKILL.md:42-54`.
5. «Sem ponto novo» preservado: a largura possui corte próprio autorizando expressamente sua inclusão na junção. Consertos posteriores exigem todos os portões verdes na árvore definitiva. `app/docs/CORTES.md:2437`, `:2447-2449`, x_8:10-11.

**NAO VERIFICADO**

- Junção definitiva, seleção efetiva da inteira, recibos, disponibilidade das pistas, estado da VM e execução dos portões. [nao verificado]

## 26/12 22:45 · sessao 027f6b0c5282 · - · - · origem=Ronald (tmux)

App/ponto/services/fechamento.py:1395 e 2270 permitem capturar o mensal devido com `somente_leitura=True`, `calcular_devido=True` e todos os argumentos da lavra real disponíveis no chamador.

A lavra `dia_pago.lavrar` constrói as linhas financeiras diárias e de ajuste antes da única fronteira de persistência, `delete` e `bulk_create`. Interceptar ambas exclusivamente para `DiaPago` permite medir os objetos completos sem escrever. App/ponto/services/dia_pago.py:147-194,355-383.

O controle pode elevar em memória `TOLERANCIA_HE_MIN_DIA` para `10**9`, valor consumido pelo motor. App/ponto/motor_calculo_v2.py:51,3294,3574,3602,3856. Sua efetividade na sombra permanece [nao verificado].

As sugestões de implementação e respectivas referências foram encaminhadas ao agente principal.

## 26/12 22:45 · sessao e3dc80d5098e · - · - · origem=Ronald (tmux)

- A árvore candidata semeia 2640 minutos e 1 repouso até 15/12/2026, 2520 e 2 a partir de 16/12/2026, 2400 e 2 a partir de 16/12/2027. A fábrica do motor pede explicitamente `incluir_carga=False`. `app/core/migrations/0018_carga_semanal.py:11-25` · `app/core/regua_cct.py:510`
- Controle positivo sugerido: interceptar a fábrica real `get_motor`, injetar feriados na janela e `feriado_em_dobra=True`. O motor consome esses parâmetros na apuração de HE. `app/ponto/motor_calculo_v2.py:900-907,1023-1043,1082-1093,3511-3542`
- Há um achado operacional. O próprio `--rodar` importa duas linhas `MetricaSnapshot` antes do programa, fora do atomic. Comparar o marcador da lavra entre as partes. O dinheiro deixou de depender dessa lavra. `bin/sombra.sh:136-166,624` · `app/ponto/services/esmeril_espelho.py:320-328`
- A trava padrão serializa as execuções concorrentes. `bin/sombra_trava.sh:21-40`
- Proponho 64–128 partes pelo custo das consultas diárias da régua e dos fechamentos, com prazo de 60 segundos. Tempo efetivo [nao verificado]. `app/escala/alimentacao.py:301-330` · `app/core/regua_cct.py:303-341`

## 26/12 22:44 · sessao 6fb1d54a32a9 · - · - · origem=Ronald (tmux)

Níveis (c) e (d) podem ser medidos integralmente em memória.

- `classificar_export(empresa, mes, ano, fechamentos=[fech])` fornece classificação e motivos individuais. `app/folha/export.py:881-1153`.
- `montar_linhas_export(empresa, mes, ano, itens=itens, fechamentos=[fech])` retorna as linhas reais e o conjunto de entradas. `app/folha/export.py:804-856`.
- Para retidos, emitir os campos mensais crus e `prontidao(fech)`. O simulador existente arredonda a fotografia dos retidos. `app/folha/export.py:1203-1287`, `app/folha/management/commands/simular_folha.py:64-93`.
- Montar por pessoa permite identificar registros 11 sem usar matrícula na saída. Mascarar somente a matrícula do registro 10, preservando os demais caracteres. `app/folha/export.py:34-44,215-256`.
- Empresa sem integração é estado explícito do simulador real. `app/folha/export.py:23-33`, `app/folha/management/commands/simular_folha.py:133-140`.

Execução e neutralidade efetiva [nao verificado].

## 26/12 22:43 · sessao 32b1e08e3560 · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: verde | proximo: Code rodar RED, mutantes e suite | onde: app/core/tests/test_largura_cheia_campo_resolver.py:65

**Arquivos tocados**

- app/core/tests/test_largura_cheia_campo_resolver.py:48 — teste Chromium com 16 combinações de tela, casca e largura.
- app/templates/core/painel_campo.html:6 — `hx-view-lg` → `hx-view-full`.
- app/templates/chamados/resolver.html:6 — `hx-view-lg` → `hx-view-full`.

**RED e mutantes**

Reverter individualmente cada classe para `hx-view-lg` deve derrubar o teste correspondente pela largura servida, na asserção da linha 65. [nao verificado] [nao verificado]

Nenhum selo conflitante localizado. A ocorrência encontrada em app/holerite/tests/test_selo_barra_drawer.py:414 refere-se ao holerite.

RED, mutantes e suíte aguardam execução pelo Code. [nao verificado] [nao verificado]

## 26/12 22:42 · sessao 41b01a50531e · CENTRAL-DE-ACAO-GAVETA · verificador · origem=Code

RESUMO: vermelho | divergencias 2 | observacoes 9 | proximo: corrigir o rito do item (4) | onde: .claude/skills/cura-e-selos/SKILL.md:38
ITENS: 1 verde | 2 verde | 3 verde | 4 vermelho | 5 verde [nao verificado]

## DIVERGENCIA

- **D1 — Item (4), verificação da junção.** O aval dispensa repetir a leitura do código guardado. Entretanto, x_4 demonstra código acrescentado em `fio.py:1119` após aquela leitura. A regra exige verificação do «diff do hash da copia» e de «todo sitio que o diff cria ou toca». Falta verificar pelo Codex especificamente a junção e eventuais consertos posteriores. O opus final sozinho não satisfaz esse portão. `.claude/skills/cura-e-selos/SKILL.md:38-54`, `CLAUDE.md:177`.
- **D2 — Item (4), volta intermediária.** A sequência salta da junção e do import tardio para a inteira. A regra exige `bin/volta_intermediaria.sh` para «todo recorte de obra», antes do verificador e da inteira. A junção contém alteração de código. A dispensa deste portão concedida ao registro da ESMERIL é exclusiva daquela obra. `CLAUDE.md:150-154`, `app/docs/CORTES.md:2290-2295`.

## OBSERVACAO

1. **Item (1), B1:** aceite literal de Ronald, restrito aos dois atos. A janela dos minutos está expressamente aceita. O cron realmente publica o retrato pela manhã. `app/config/crons.py:1696`, `app/ponto/services/he_pendente_lavrado.py:225-235`, `app/docs/CRONS.md:57`.

2. **Medida do TXT:** confere. O comando mede e atualiza os retratos desatualizados por colaborador, inclusive quando disparado pelo clique. Existe ainda a relavra individual na revogação de recusa do sistema. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:30-61`, `:266-269`, `app/folha/porta_export.py:1475-1491`, `app/ponto/portas/he.py:550`.

3. **Ciência e Gestão de HE:** conferem os motivos. Recusar mantém o padrão da L-097. A Gestão recebe diretamente os minutos do formulário, enquanto a candidata da gaveta os compara com o retrato. `app/docs/LEIS.md:117`, `app/ponto/portas/he.py:267-285`, `app/ponto/views.py:540-542`, x_4 (`resolver_he.py:164`).

4. **`minutos_na_decisao`:** nenhum leitor de pagamento encontrado utilizando esse campo. A Gestão soma a fotografia das decisões. O motor carrega data e estado, e o TXT lê os valores do fechamento. `app/ponto/models.py:1331-1337`, `app/ponto/services/gestao_he.py:110-129`, `app/ponto/motor_calculo_v2.py:1658-1661`, `app/folha/export.py:832-852`.

5. **Exportadas e `!`:** a Central exclui competências entregues na seleção dos calendários. Existe, porém, janela concorrente entre essa seleção e a decisão, pois a porta de HE não recusa exportada. A guarda protege o fechamento gravado, e a L-113 permite recálculo fora dela. O aceite de B1 não autoriza ampliar esse alcance nem tocar gravado protegido. O eventual acesso concorrente a competência trancada ou com holerite merece conferência na leitura final. `app/ponto/services/gestao_he.py:477-480`, `app/ponto/portas/he.py:214-250`, `app/ponto/services/fechamento.py:782-795`, `app/docs/LEIS.md:161`, `CLAUDE.md:193-196`, `app/docs/CORTES.md:1065-1073`.

6. **Item (2):** B2 expressamente aceito. A exigência anterior do número novo foi emendada pelo próprio Ronald. `app/docs/CORTES.md:2325`, x_1:4.

7. **Item (3):** destino exclusivamente documental, autorizado no corte. Compatível com a linha existente da CENTRAL-DE-ACAO-DEPOIS. `app/docs/BACKLOG.md:3054`, `CLAUDE.md:237-239`.

8. **Item (4), demais portões:** import tardio, inteira certificada na pista, bateria, APROVA-DIFF e pouso pela porta própria estão contemplados. Permanecem a prova do caso de origem no final e a certificação da árvore efetivamente juntada, inclusive após consertos de forma. `app/docs/CORTES.md:2345-2348`, `.claude/skills/suite-e-pistas/SKILL.md:18`, `.claude/skills/raias-e-pouso/SKILL.md:41-47`, `CLAUDE.md:46-49`.

9. **Item (5), Proibido e Pronto:** compatíveis. A prioridade da bateria é corte explícito, preservada a janela do registro em 27/12. A espera da LISTA coincide com a ordem registrada. Os requisitos anteriores permanecem, inclusive a dispensa do smoke de Ronald antes do pouso. `app/docs/CORTES.md:2409`, `:2361`, `:2072-2073`, `:2334-2335`, `app/docs/BACKLOG.md:3053`.

## NAO VERIFICADO

- Encerramento às 21:52, estado do comboio, `brief_c4`, PROXIMO e impacto real de 0 colaboradores e 0 minutos. [nao verificado]
- Execução da prévia, defeito plantado, concorrência com exportação e resultados dos testes sobre a junção definitiva. [nao verificado] [nao verificado]
- Commit guardado integral, cuja versão de `resolver_he.py` foi examinada pelo anexo x_4. Correspondência integral com o hash [nao verificado]. [nao verificado]

## 26/12 22:40 · sessao 784278a7ac30 · CENTRAL-DE-ACAO-LISTA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 7 | proximo: construir em copia | onde: CLAUDE.md:33 [nao verificado]
ITENS: 1 verde | 2 verde | 3 verde | 4 verde [nao verificado]

**DIVERGENCIA**

Nenhuma.

**OBSERVACAO**

- (1) As duas classes conferem. `hx-view-full` já existe e ajusta também a moldura. app/templates/core/painel_campo.html:6, app/templates/chamados/resolver.html:6, app/static/css/hasner-ponto.css:291-293.
- (2) O RED nas duas cascas satisfaz a L-071. A L-072 exige smoke prévio para JS, service worker ou template base. Este diff não aciona esse portão. app/docs/LEIS.md:100-101.
- (2) «A unica leitura e a final do comboio» é dispensa expressa do corte. O rito é proporcional. A volta do meio continua exigida. CLAUDE.md:150-154, 175-178.
- (3) A carona é compatível com a certificação da árvore conjunta. A ressalva expressa ao «sem ponto novo» autoriza o commit próprio na junção. x_1_aval.txt:7, .claude/skills/raias-e-pouso/SKILL.md:41-45.
- (4) A transferência da largura está expressamente emendada. app/docs/CORTES.md:2361, x_1_aval.txt:8.
- Proibido e Pronto compatíveis com o escopo literal, suite verde e registro do pouso. CLAUDE.md:31-34, 175-178. [nao verificado]
- Nenhum teste localizado exige `hx-view-lg` nessas telas ou mede sua largura externa. O smoke da Resolver mede as colunas da gaveta. app/core/tests/test_smoke_resolver.py:50-51, app/core/tests/test_smoke_painel_campo.py:79-108. As exigências de `hx-view-full` localizadas são de outras telas. app/chamados/tests/test_ui_fatia0.py:28, app/holerite/tests/test_selo_barra_drawer.py:413-414.

**NAO VERIFICADO**

- Registro dos avais das 22:30 e 22:35 na main, árvore efetivamente juntada e resultado do novo teste. [nao verificado] [nao verificado]

## 26/12 22:40 · sessao 102dc9dc05e3 · GESTAO-DE-CAMPO-PAGINA-UNICA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: leitura adiantada apos volta do meio verde e vaga | onde: CLAUDE.md:150 [nao verificado]
ITENS: 1 verde | 2 verde | 3 verde | 4 verde [nao verificado]

**DIVERGENCIA:** nenhuma identificada.

**OBSERVACAO**
- (1) A «pre-verificacao de diff» está expressamente autorizada pelo CODEX item 2 (CLAUDE.md:329).
- (2) A leitura paralela cabe no rito, respeitados as prioridades e o teto de vagas (CLAUDE.md:340, app/docs/CORTES.md:2361).
- (3) Incorporar o bloqueio confirmado ao próximo lote respeita o RED primeiro e antecede a contagem das duas voltas do verificador (CLAUDE.md:22, app/docs/CORTES.md:2216). O conserto passa pela volta do meio (CLAUDE.md:150).
- (4) B3 recusa triagem de papel `leitura` (bin/disjuntor.py:1705). O LACO compara colheitas de verificadores (CLAUDE.md:216-234). O ESTADO contabiliza a chamada como leitura (bin/codex_limite_estado.py:78).
- Proibido e Pronto são compatíveis. O recibo final tem porta própria (bin/disjuntor.py:2637) e o PRE-VERIFICADOR obrigatório permanece integral (.claude/skills/cura-e-selos/SKILL.md:38-57).

**NAO VERIFICADO:** registro do aval das 22:40 na cópia, commit aa98b377f, resultado da volta do meio e disponibilidade efetiva de vaga.

## 26/12 21:53 · sessao 8b4bf8ab7bb6 · EXAME-NOTURNO-SEM-VEREDITO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 12 | commit 238fa92482fe42aae024994608c9c168db5cb94e | proximo: encerrar pelo aval (3); pendentes suite inteira, bateria do pouso, leitura final e madrugada real [nao verificado] | onde: eval/noturno.py:70-77,144-164

## 1. Abertura e primeira publicação

**Curado para harness, oráculo e golden.** O noturno importa somente o juiz, cujas dependências são da biblioteca padrão. Publica o aviso antes de abrir os subprocessos e antes de consultar as rodadas anteriores. `eval/noturno.py:7-20,56-77`, `eval/juiz.py:14-21`.

O teste provoca falha real de importação nos três módulos e verifica a publicação do relatório e o exit 1. Outro teste mata o noturno depois da publicação e verifica a conservação do aviso. `eval/test_noturno.py:413-426`.

A abertura ainda depende da disponibilidade do próprio juiz e da possibilidade de criar e escrever em `runs/`. Falhas dessas condições podem impedir a primeira publicação. Ocorrência no host [nao verificado]. `eval/noturno.py:15,61-67`, `eval/juiz.py:48-53`.

## 2. Última linha cortada no meio de um caractere

**Curado.** O leitor abre em modo binário e descarta a linha sem `\n` antes de decodificar o JSON. `eval/juiz.py:259-262`.

Todos os leitores operacionais da rodada em `eval/` usam esse leitor.

- Noturno. `eval/noturno.py:80`.
- Juiz. `eval/juiz.py:271`.
- Estatísticas. `eval/estatisticas.py:16-27`.
- Investigador e sonda de motivo. `eval/investigador.py:54,226`.

O teste planta explicitamente um caractere UTF-8 incompleto e verifica a preservação da linha anterior. `eval/test_noturno.py:183-197`.

## 3. Prazo de 32 minutos

**Bloqueio 1 — O prazo integral ainda pode ser ultrapassado.**

O orçamento nominal, quando gerador e harness consomem seus tetos e os demais passos são instantâneos fora dos respectivos timeouts, é o seguinte. `eval/noturno.py:19-20,76-82,142-164`.

| Etapa | Tempo |
|---|---:|
| Gerador | 300 s |
| Harness | 1.200 s |
| Juiz | 330 s |
| Estatísticas | 60 s |
| Investigação | Dispensada |
| Total | 1.890 s |
| Reserva restante | 30 s |

Quando a investigação cabe, seu corte nominal ocorre até 1.910 s, deixando 10 segundos para a publicação final. `eval/noturno.py:148-164`.

Há dois caminhos concretos para ultrapassar o limite.

- A leitura de todo o histórico ocorre dentro do prazo, mas sem limite próprio. Gerador e harness recebem depois seus tempos integrais. Se essa leitura consumir 421 segundos, os dois subprocessos poderão levar a rodada a 1.921 segundos antes mesmo de abrir o juiz. `eval/noturno.py:57-82`.
- A investigação pode consumir até 1.910 segundos acumulados. A espera pelo encerramento do subprocesso e a leitura e publicação subsequentes podem consumir mais de 10 segundos. Nenhum corte adicional limita essas operações. `eval/noturno.py:31-42,149-164`, `eval/juiz.py:48-53`.

O teste de prazo simula publicações instantâneas e acrescenta demora de encerramento exclusivamente ao juiz. `eval/test_noturno.py:290-311,327-330`.

Quanto ao container, o juiz verifica o relógio entre chamadas HTTP. A consulta inicial ao banco e uma chamada que permaneça presa podem sobreviver ao corte do `docker exec`. A investigação tem `timeout` interno, mas sem escalada explícita para encerramento forçado. `eval/juiz.py:113-149`, `eval/investigador.py:27-33`.

A sobrevivência do processo interno, por si só, não obriga o noturno a esperá-lo. O caminho de ultrapassagem está na espera síncrona pelo filho direto e nas operações do próprio noturno sem corte. `eval/noturno.py:36,70-82,142-164`. Duração efetiva em produção [nao verificado].

## 4. Preservação dos julgamentos

**Curado no corte interno do modelo.** Os julgamentos determinísticos são preservados e as respostas completas do modelo saem individualmente, com `flush=True`. O leitor elimina a última mensagem sem quebra de linha. `eval/juiz.py:117-135,151-155,273-310,376-377`.

**Fila nova:** o corte externo do próprio juiz ainda pode perder todos os julgamentos novos. Eles permanecem em memória até a gravação ao final do programa. Os 20 segundos reservados ajudam, mas não asseguram a publicação. `eval/noturno.py:82`, `eval/juiz.py:383-405`.

Quanto à integridade das respostas:

- Uma linha `CASO` cortada pelo transporte é descartada. `eval/juiz.py:154`, `eval/test_juiz.py:76-86`.
- Um texto incompleto já entregue pela API pode virar veredito pelo resgate legado por expressão regular. `eval/juiz.py:317-336`.
- O transporte associa a resposta ao ID da pergunta original. Contudo, a gravação legada permite que um campo `id` produzido dentro do JSON do modelo sobrescreva esse identificador. `eval/juiz.py:135,319,405`.

Os dois últimos riscos já existiam antes da volta 3, conforme x_1 e x_2. Ocorrência efetiva [nao verificado].

## 5. Investigação

**Confere.** O relatório com o placar é publicado primeiro, seguido das estatísticas. A investigação só abre quando restam pelo menos 60 segundos além da reserva final. `eval/noturno.py:142-149`.

Quando dispensada, o relatório registra que ficou de fora. Quando parcial, informa quantos casos ficaram sem investigar. Os casos concluídos são gravados individualmente. `eval/noturno.py:152-164`, `eval/investigador.py:305-310`.

## 6. Novo falso acerto e gravações

**Nenhum novo caminho de falso acerto identificado na volta 3.** Os acertos continuam restritos a `ok` e `pediu_identificacao`, e os casos sem julgamento ficam fora do placar. `eval/juiz.py:25-40`, `eval/noturno.py:23-28,89-103`, `eval/estatisticas.py:16-18`.

A regra semântica de absolvição permanece na fila anterior. `eval/juiz.py:362-375`.

Nenhuma nova gravação operacional fora de `eval/runs` foi identificada no diff fornecido. As publicações e arquivos auxiliares usam os caminhos da rodada. `eval/noturno.py:64-82`, `eval/juiz.py:48-68,404-405`, `eval/investigador.py:227,310`. Efeitos reais em produção [nao verificado].

## 7. Exit 2 e exit 1

**Confere.** Noite incompleta com julgamentos retorna 2. Noite incompleta sem julgamentos retorna 1. Ambas deixam registrado o que faltou. `eval/noturno.py:107-111,168-171`, `eval/test_noturno.py:137-153`.

O medidor aceita 0 e 2, e o envelope registra o exit efetivo no placar, sinalizando as falhas com exit diferente desses dois valores. `bin/crons_duracao.py:36,96-101`, `bin/cron_run.sh:11-13,27-38`.

## 8. Hora de começar

**Confere.** O horário continua derivado da duração medida, com vizinho às 05:35. `app/config/crons.py:284-305,639-640`.

Na cópia, os 1.802 segundos registrados arredondam para 31 minutos. Com os dois minutos de tolerância, resulta em 05:02. `app/config/crons_duracao.json:56`, `app/config/crons.py:191,291-294`.

As datas com `050200` nos testes são identificadores fictícios de rodada. O teste de prazo usa relógio relativo. `eval/test_noturno.py:274-310`.

---

**Fila:** 11 itens herdados do laudo x_4, mantidos conforme solicitado, mais a perda de julgamentos no corte externo do juiz. `eval/juiz.py:383-405`.

O anexo x_3 informa 74 mutantes mortos e 54 testes verdes com a cura. Execução independente, identidade Git do hash, suite inteira, bateria do pouso, leitura final e primeira madrugada real [nao verificado]. [nao verificado]

O único bloqueio desta releitura é o prazo integral. `eval/noturno.py:70-77,144-164`.

## 26/12 21:43 · sessao 5d62befd1fb1 · CENTRAL-DE-ACAO-GAVETA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | commit 1b7696348572e53adf4c3de79c5ca15c2f2ad97b | proximo: encerrar CENTRAL-DE-ACAO-GAVETA pelo teto, guardar o commit e seguir a fatia 2 do CHAMADO-INTERNO-NA-GAVETA-DO-COLAB; suíte inteira e bateria da junção ficam pendentes | onde: app/chamados/services/resolver_he.py:101

## 1. Bloqueios

### B1 — A ciência coletiva ainda admite retrato vencido durante o POST

**Classe:** bloqueio pelo item (i) de x_1, cura incompleta.

Sequência pelas portas de produção:

1. O administrador vê dois dias de 122 e 137 minutos. O formulário transporta corretamente os dois valores. `app/chamados/services/resolver_he.py:82-87`.
2. O POST lê os calendários antes de entrar na transação de cada dia. `app/chamados/views_resolver.py:324-325`.
3. O serviço monta o dicionário de minutos uma única vez, antes do laço e da trava. `app/chamados/services/resolver_he.py:101-109`.
4. Outra transação publica um retrato com 133 minutos no primeiro dia. A publicação tem sua própria trava sobre o retrato. O cron produtivo chama esse escritor. `app/ponto/services/he_pendente_lavrado.py:224-235`, `app/config/crons.py:1696`.
5. O POST toma a trava do colaborador e consulta novamente o estado da decisão. A comparação dos minutos continua usando o dicionário anterior, de 122 minutos. `app/chamados/services/resolver_he.py:119-131`.
6. A porta recebe 122, registra a ciência e grava esse valor em `minutos_na_decisao`. `app/ponto/portas/he.py:67`, `:177-229`, `:283-293`.

A mesma janela existe entre dois dias do próprio lote, pois os minutos são lidos uma única vez e cada dia tem sua transação. `app/chamados/services/resolver_he.py:101-131`.

O teste novo muda o retrato antes do POST. A mudança durante a espera da trava permanece descoberta. `app/chamados/tests/test_resolver_atos.py:498-520`.

**Impacto demonstrado:** ciência dada sobre um dia cujos minutos já mudaram, contrariando o item (i). A execução dessa concorrência e sua ocorrência em produção são [nao verificado].

**Destino:** CENTRAL-DE-ACAO-GAVETA, encerramento pelo teto.

### B2 — Dia que cai abaixo do limite perde o número novo na resposta

**Classe:** bloqueio pelo item (i) de x_1, entrega incompleta da recusa obrigatória.

Considere os dois dias mostrados com 122 e 137 minutos. O primeiro passa a cinco minutos, abaixo de um limite cadastrado de quinze. O segundo permanece em 137.

- O retrato conserva os minutos das pontas de HE. `app/ponto/services/he_pendente_lavrado.py:98-111`.
- A Resolver lê esse retrato com `dono='admin'`. `app/chamados/services/resolver_he.py:33`.
- O enriquecimento retira os dias abaixo do limite desse universo. `app/ponto/services/gestao_he.py:303`, `:354-358`.
- O POST chega à recusa por ausência do dia no dicionário, antes da comparação de minutos. A mensagem informa que o dia não está entre os dias de HE da pessoa. Os cinco minutos novos ficam omitidos. `app/chamados/services/resolver_he.py:115-117`, `:128-130`.

O segundo dia segue e pode receber ciência. A recusa do primeiro preserva o estado, mas deixa de informar o número novo exigido pelo aval. `app/chamados/services/resolver_he.py:131-136`.

Os testes de minutos alterados conservam os dias acima do limite. `app/chamados/tests/test_resolver_atos.py:498-520`.

**Destino:** CENTRAL-DE-ACAO-GAVETA, encerramento pelo teto. Execução independente [nao verificado].

## 2. Veredito das quatro curas

| Item | Veredito | Prova |
|---|---|---|
| (i) Ciência coletiva | **Parcial** | Formulário correto, comparação e recusa implementadas, com os dois bloqueios acima. `app/chamados/services/resolver_he.py:82-136`. |
| (ii) Fim da lista | **Curado** | Examina linhas, página seguinte e anterior. `app/templates/chamados/partials/_js_resolver.html:170-197`. |
| (iv) Resposta atrasada | **Curado na origem** | A abertura aposentada perde conteúdo, tratamento de erro e continuação da promessa. `app/templates/core/_drawer_generico.html:12-53`. |
| (v) Resposta perdida | **Curado no percurso examinado** | Memória por chamado e ato, releitura e confirmação de reenvio. `app/templates/chamados/partials/_js_resolver.html:373-421`. |

## 3. Resposta atrasada e demais consumidores

Cada abertura incrementa o número vigente. Fechar também o incrementa. Há conferência antes de ler a resposta, antes de escrever o HTML, entre os callbacks, no tratamento do erro e na entrega final da promessa. `app/templates/core/_drawer_generico.html:14-53`, `:88-101`.

| Ordem examinada | Resultado pela leitura |
|---|---|
| Abrir A, fechar e abrir B | Resposta de A descartada. `app/templates/core/_drawer_generico.html:28-34`. |
| Trocar A por B diretamente | Mesmo descarte. `app/templates/core/_drawer_generico.html:14-17`. |
| Fechar e permanecer fechado | Resposta aposentada. `app/templates/core/_drawer_generico.html:89`. |
| Rede, HTTP ou redirecionamento atrasado | Erro aposentado descartado. `app/templates/core/_drawer_generico.html:27-31`, `:49-52`. |
| Erro da abertura vigente | Conserva o erro exibido e a resolução vazia da promessa. `app/templates/core/_drawer_generico.html:49-53`. |
| Esc | Passa pelo fechamento existente, preservando a prioridade do lightbox. `app/templates/core/_drawer_generico.html:95-101`. |

A promessa aposentada fica pendente. O consumidor da Resolver deixa de receber a continuação que escrevia aviso no corpo compartilhado. `app/templates/core/_drawer_generico.html:17`, `app/templates/chamados/partials/_js_resolver.html:139-141`.

### Censo dos consumidores

| Tela | Conferência |
|---|---|
| Chamados | A Central, o arquivo e o Raio-X mantêm suas chamadas. O Raio-X fecha a gaveta para abrir o fio. `app/templates/chamados/painel_gestao.html:118`, `:442`, `:653-667`. |
| Colaboradores | A abertura do painel continua aguardando o corpo vigente para restaurar o calendário. `app/templates/core/_drawer_generico.html:129-137`. |
| Core | A troca de dia abre novamente a gaveta com o endereço correspondente. `app/templates/core/partials/_painel_campo_dia.html:6`. |
| Férias | A abertura permanece pelo componente genérico. `app/templates/ferias/lista.html:81`. |
| Folha | Conserva inclusive o callback que prepara o editor. `app/templates/folha/_retrato_o_que_fazer.html:79-85`. |
| Holerite | Conserva a abertura e o processamento HTMX do formulário. `app/templates/holerite/lista_dp.html:12`, `app/templates/holerite/_lote_drawer.html:19`, `app/templates/core/_drawer_generico.html:41`. |
| Ponto | Ausências e troca continuam usando a abertura existente. `app/templates/ponto/ausencias.html:235`, `app/templates/ponto/partials/_troca_de_plantao_botao.html:3`. |

Não encontrei consumidor produtivo que dependa da resolução de uma abertura aposentada. A execução independente de todas essas telas é [nao verificado].

## 4. Fim da lista e pessoa resolvida

A condição de filtro vazio exige simultaneamente zero linhas e ausência dos dois marcadores. Nos demais casos, o texto usa a quantidade de linhas e oferece o endereço do filtro inteiro. `app/templates/chamados/partials/_js_resolver.html:173-197`, `app/templates/chamados/resolver.html:37`, `:67-69`.

A atualização coletiva recalcula o fim quando termina. A busca completa continua ligada à folga coletiva e à troca de plantão. Os atos ordinários fazem releitura individual. `app/templates/chamados/partials/_js_resolver.html:26`, `:56-62`, `:361-365`, `:550-560`.

A lista nova consulta chamados vivos e HE sem decisão. A releitura com zero casos retira a linha. `app/chamados/services/painel.py:155`, `app/chamados/services/resolver.py:57-75`, `app/templates/chamados/partials/_js_resolver.html:235-240`.

Não encontrei caminho novo comprovado que recoloque como aberta uma pessoa já resolvida. A repetição de pessoa com outro caso vivo fica abrangida pela aceitação do item (iii). `app/chamados/services/resolver.py:170-194`.

## 5. Resposta perdida

- Os três atos recebem a marca pelo servidor. `app/chamados/services/resolver_caso.py:125-126`, `:287`.
- O POST tem prazo de 60 segundos. Falha de conexão, 5xx e resposta sem envelope reconhecido produzem resultado incerto. `app/templates/chamados/partials/_js_resolver.html:304-334`.
- A memória distingue chamado, endereço da porta e botão. Ela permanece durante fechamento, reabertura, troca de caso e recomposição automática da lista. `app/templates/chamados/partials/_js_resolver.html:9`, `:53`, `:373-387`, `:466-469`.
- Confirmar passa novamente pela guarda de formulário vigente e de gravação em curso. Cancelar não executa o callback. `app/templates/chamados/partials/_js_resolver.html:390-400`, `app/templates/core/_dialogo.html:223-227`.
- Resposta efetiva da porta apaga a incerteza. Redirecionamento ou 403 sem envelope da porta preservam a memória. `app/templates/chamados/partials/_js_resolver.html:316-334`, `:406-413`.
- Se a releitura falha, oferece nova leitura e mantém as decisões travadas. `app/templates/chamados/partials/_js_resolver.html:282-299`.

A memória dura a vida da página. A navegação completa reinicializa o conjunto, conforme o desenho de memória do script estabelecido em x_8. `app/templates/chamados/partials/_js_resolver.html:9`.

## 6. Fotografia das portas de decisão

| Ato | Caminho produtivo conservado |
|---|---|
| Autorizar HE e ciência avulsa | `app/chamados/services/resolver_he.py:137-168`. |
| Ciência coletiva | `app/ponto/portas/he.py:254-294`. Permanecem B1 e B2. |
| GPS, aceitar, advertir e recusar | `app/chamados/services/fio.py:905-927`, `app/chamados/services/acoes_chamado.py:221`, `:301`. |
| Confirmar batida, corrigir e recusar | `app/chamados/services/fio.py:937-1049`. |
| Aprovar exceção | `app/chamados/views_resolver.py:253-273`. |
| Cobrar | `app/chamados/views_cobrar.py:24-65`. |
| Aprovar e rejeitar ausência | `app/chamados/services/resolver_caso.py:175-190`, `app/ponto/views.py:2777`, `:2885`. |
| Aplicar e recusar proposta | `app/chamados/services/fio.py:881-891`. |
| Aceitar folga, corroborar e realocar | `app/chamados/views.py:470-488`. |
| Troca de plantão | `app/ponto/urls.py:60-63`, `app/templates/chamados/partials/_js_resolver.html:548-575`. |
| Resolver dia pelo espelho | `app/templates/chamados/partials/_js_resolver.html:440-453`, `app/ponto/views.py:3580`. |
| Só responder e Responder e encerrar | `app/chamados/services/fio.py:1105-1168`. |

Não identifiquei botão que tenha perdido seu despacho de gravação em consequência da volta 3. Os resultados de execução independente são [nao verificado].

## 7. Permissão, saúde, dinheiro e Proibido

A entrada continua exigindo gestor e `ver_saude_sistema`. A permissão de HE permanece na porta. O documento de ausência continua condicionado a `ver_ausencias`. `app/chamados/views_resolver.py:38-41`, `app/ponto/portas/he.py:197-202`, `app/chamados/services/resolver_caso.py:157-160`.

A ciência continua chamando a porta de recusa, que registra ciência sem autorizar os minutos. `app/ponto/portas/he.py:267-285`.

O diff x_4 fornecido não apresenta alterações nas portas de ponto, HE, GPS, ausência ou escala, no motor, em folha ou em migrations. A comparação independente de toda a obra contra a main é [nao verificado].

O filtro de sete dias, os casos de origem e o espelho conservam testemunhas pelos testes existentes. `app/chamados/tests/test_resolver.py:391`, `app/core/tests/test_smoke_resolver_portas.py:153`, `:216`, `:275`.

O Pronto funcional permanece incompleto por B1 e B2.

## 8. Testes [nao verificado]

As quatro curas têm defeitos plantados correspondentes.

| Cura | Defeitos plantados | Testemunha examinada |
|---|---:|---|
| (i) | 3 | Transporte dos minutos, divergência e item ilegível. `app/core/tests/test_smoke_resolver_portas.py:197`, `app/chamados/tests/test_resolver_atos.py:498-531`. |
| (ii) | 4 | Linhas, marcadores, retorno ao começo e recomposição de 51 pessoas. `app/core/tests/test_smoke_resolver_portas.py:455`, `:502`. |
| (iv) | 4 | Conteúdo, erro, fechamento, troca e promessa aposentada. `app/core/tests/test_smoke_drawer_resposta_atrasada.py:44-104`, `app/core/tests/test_smoke_resolver_portas.py:896`. |
| (v) | 9 | Memória, confirmação, separação de atos e casos, aviso, sessão e respostas efetivas. `app/core/tests/test_smoke_resolver_portas.py:748-848`. |

O placar x_9 informa 252 testes verdes e os 20 defeitos mortos. A execução e os motivos exatos das falhas registradas são [nao verificado]. [nao verificado]

O teste novo da sessão expirada efetivamente confere a visibilidade do aviso, a necessidade de nova confirmação e a existência das duas mensagens gravadas no percurso. `app/core/tests/test_smoke_resolver_portas.py:754-832`.

As alterações fornecidas em x_5 substituem expectativas de formato e de fim da página pelas exigências do novo aval. Não encontrei supressão de garantia anterior nessas alterações. `app/chamados/tests/test_resolver_atos.py:437-459`, `:574-582`, `app/chamados/tests/test_resolver_decide.py:640-645`, `:1236-1242`.

As provas novas de resposta atrasada seguram a entrega por promessa e usam `MessageChannel` para observar as microtarefas. `app/core/tests/test_smoke_drawer_resposta_atrasada.py:44-82`.

O teste anterior de concorrência da busca conserva uma espera de 50 ms, além da retenção explícita das duas respostas. Essa espera já existia na volta anterior. `app/core/tests/test_smoke_resolver_portas.py:535-583`.

**Lacuna relevante:** faltam as duas condições de HE apontadas em B1 e B2. `app/chamados/tests/test_resolver_atos.py:498-531`.

## 9. Lista para o RELATO

| Classe | Achado e prova | Destino |
|---|---|---|
| Lista 1 | Cobrar conserva a janela entre a consulta da cobrança diária e o envio. O registro específico ainda não aparece na linha da cópia do BACKLOG. `app/chamados/views_cobrar.py:43-65`, `app/docs/BACKLOG.md:3050`. | CENTRAL-DE-ACAO-DEPOIS, conforme x_1. |
| Lista 2 | Escritores antigos que alcançam diretamente o corpo da gaveta, fora de `abrirDrawer`. Arquivos de chamados, mapa da Central, mapa do fio e mapa de colaboradores. `app/templates/chamados/partials/_busca_arquivados.html:70`, `app/templates/chamados/partials/_meus_arquivados.html:50`, `app/templates/chamados/painel_gestao.html:614-619`, `app/templates/chamados/fio_colaborador.html:313-318`, `app/static/js/geo-colab-map.js:35-38`. | CENTRAL-DE-ACAO-DEPOIS e ESMERIL, conforme o consumidor. |
| Lista 3 | A docstring do despachante ainda declara retorno sempre `HttpResponse`, estando também em uso o envelope em tupla da Resolver. Saldo F6 do laudo anterior. `app/chamados/services/fio.py:851-860`, `app/chamados/views_resolver.py:283-295`. | CENTRAL-DE-ACAO-DEPOIS. |

Os demais itens de fila do laudo x_3 conservam aquele destino. Seu tratamento posterior é [nao verificado].

A função antiga `dias_sem_decisao` saiu juntamente com seu uso. Os auxiliares novos possuem chamadores produtivos nas respectivas aberturas e envios. `app/chamados/services/resolver_he.py:36-44`, `app/templates/chamados/partials/_js_resolver.html:373-413`, `app/templates/core/_drawer_generico.html:16-53`.

## 10. Encerramento

As curas (ii), (iv) e (v) apresentam os mecanismos exigidos. A cura (i) permanece incompleta pelos dois caminhos demonstrados acima. Aplica-se o encerramento pelo teto de x_1.

A suíte inteira e a bateria de selos da junção com a fatia 2 do CHAMADO-INTERNO-NA-GAVETA-DO-COLAB permanecem pendentes. O smoke L-072 pertence ao Ronald, conforme x_1. Resultados [nao verificado]. [nao verificado]

Nenhum arquivo foi criado, editado ou apagado. Nenhum teste foi executado. As conclusões limitam-se à cópia e aos anexos fornecidos. Estado de produção [nao verificado]. [nao verificado]

## 26/12 21:42 · sessao 0b386c432e94 · GESTAO-DE-CAMPO-PAGINA-UNICA · construtor · origem=Code

RESUMO: verde 0 | proximo: Code conferir RED-CERTO, suíte e mutantes | onde: app/core/tests/test_smoke_supervisao_campo.py:625

- `m_dar_a_inelegivel` — retirada da exigência de elegibilidade. `QUEM_NAO_ESTA_ATIVO` exige `sem_dar=True`. `app/core/tests/test_smoke_supervisao_campo.py:679`
- `m_arrastar_a_inelegivel` — retirada da recusa do alvo inelegível. Mesmo roteiro exige `arrasto_a_bruno=False`. `app/core/tests/test_smoke_supervisao_campo.py:679`
- `m_destino_inelegivel` — inclusão dos inelegíveis nos destinos. Exige `['sem supervisor']` enquanto Bruno ainda está na tela. `app/core/tests/test_smoke_supervisao_campo.py:284,678`
- `m_dar_inclui_os_dele` — retirada do filtro de dono. `BUSCA_DE_POSTOS` exige «Dar 1 posto a Ana Campo» e pedido contendo somente Norte. `app/core/tests/test_smoke_supervisao_campo.py:628,638,394`
- `m_tirar_de_qualquer_um` — retirada do filtro do escolhido. Mesmo roteiro exige «Tirar 1 posto». `app/core/tests/test_smoke_supervisao_campo.py:638`
- `m_soltar_em_qualquer_lado` — liberação indevida do fundo do quadro. Exige `soltar_no_fundo=False` e ausência de pedido. `app/core/tests/test_smoke_supervisao_campo.py:637`
- `m_pilula_sem_teclado` — desativação do tratamento do Enter. `test_pagina_unica_nas_duas_larguras_e_cascas` exige a ativação de Sem supervisor. `app/core/tests/test_smoke_supervisao_campo.py:448`
- `m_historico_perde_o_dia` — retirada do parâmetro `dia`. `test_os_enderecos_da_barra_conservam_o_dia_e_a_casca` exige sua preservação. `app/core/tests/test_supervisao_campo.py:242-243`
- `m_barra_perde_a_casca` — retirada do parâmetro `app`. Mesmo teste exige sua presença nos três endereços na casca do aplicativo. `app/core/tests/test_supervisao_campo.py:241-248`

LEI-AKITA: origem=app/templates/core/partials/_supervisores_script.html:111, testemunha=app/docs/LEIS-UI.md:12-25, RED=nove mutantes acima [nao verificado], quem-mais-le=app/core/views_painel_campo.py:34, juizes novos=0, padrao=Single Source of Truth.

Ruff — removida somente a atribuição `leste`. `app/core/tests/test_painel_campo_postos.py:106`

Sintaxe Python conferida. Suíte, execução dos mutantes e Ruff [nao verificado]. [nao verificado]

## 26/12 21:41 · sessao 6bce5348e471 · EXAME-NOTURNO-SEM-VEREDITO · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 10 | proximo: despachar os quatro itens na vez autorizada | onde: CLAUDE.md:214 [nao verificado]
ITENS: 1 verde | 2 verde | 3 verde | 4 verde [nao verificado]

### DIVERGENCIA

Nenhuma identificada. As dispensas e emendas são expressas e têm autoridade de corte Ronald. `CLAUDE.md:211-215`.

### OBSERVACAO

**1. Registro — portões que continuam obrigatórios.** RED da guarda, prova dos 20 casos e 25 mutantes, censo, suíte inteira, bateria de host e nova leitura final com `APROVA-DIFF` da árvore que pousará. A dispensa alcança a volta do meio e o verificador Codex. `CLAUDE.md:22-24,175-178`; `app/docs/CORTES.md:2215,2292`; `bin/disjuntor.py:2562-2576`.

**2. Registro — selos que alcançam o texto dos quatro arquivos da obra.** Lista identificada na cópia, em `bin/tests/`:

- `test_rm_com_guarda.sh:44`
- `test_grep_q_sem_sigpipe.sh:26`
- `test_suite_impacto.sh:4` (executa `test_suite_impacto.py`)
- `test_suite_impacto_host_mundo.sh:170`
- `test_segredo_fora_do_argv.sh:24`
- `test_recursos_sourced.sh:31,38`
- `test_cpuset_de_teste.sh:26`
- `test_trava_teste.sh:41`
- `test_montagem_vem_do_arvore_do_push.sh:35`
- `test_ensaio_fora_do_postgres_de_prod.sh:72`
- `test_labels_fonte_unica.sh:39`
- `test_artefato_de_estado.sh:110`
- `test_fonte_unica_antes_do_uso.sh:54,74`
- `test_parei_estaciona_so_a_obra.sh:438-440`
- `test_raia_declarada_no_estado.sh:39`
- `test_vigia_arvore_delega_no_relato.sh:65`

**3. Registro — janela.** Com 9.106 s de ensaio, a abertura poderia ocorrer aproximadamente às 02:45 e alcançar 05:45. Cruza a faixa de backup 03:40–04:45, que restringe a largada da esteira. Respeitar essa trava e a VM exclusiva com carga inferior a 5. A janela tem teto de três horas. `bin/trava.sh:23-35`; `app/docs/PROMPTS.md:4193`; `app/docs/CORTES.md:1477,2289-2290`.

**4. Economia do ensaio.** A tentativa anterior encerrou pelo teto. Nenhuma construção pendente foi identificada. A nova medida espera a geração dos três TXT da competência 12, conforme o item (2). `app/docs/CORTES.md:436,1522`; `app/docs/BACKLOG.md:890`; `x_1_aval.txt:5`.

**5. Exame — prazo.** Cabe aritmeticamente: 300 + 1.200 = 1.500 s, restando 420 s. Reservar desse saldo a abertura, publicação e encerramento. O juiz precisa persistir decisões antes de sofrer o corte e a investigação é dispensável quando faltar tempo. `eval/noturno.py:32-43`; `eval/juiz.py:243,344-347`; `x_1_aval.txt:6`.

**6. Exame — grade.** 1.920 × 1,5 = 2.880 s = 48 min. 05:35 − 2 min − 48 min = **04:45**. O reload às 04:41, medido em 30 s, dá piso 04:42. Sobram três minutos de margem no orçamento. Com os atuais 1.802 s já orçados, o início continua 05:02. `bin/crons_duracao.py:33,101`; `app/config/crons.py:269-305`; grade nova fornecida em `x_6`, `app/config/crons.py:314-320`.

**7. Exame — medição e selos.** O medidor aceita rc 0 ou 2. O rc 1 do relatório incompleto fornecido em x_3 fica fora do orçamento, podendo conservar a medida antiga. Os testes confrontam a documentação com o horário renderizado e verificam sobreposição, sem fixar 05:02. `bin/crons_duracao.py:36,96-118`; `app/core/tests/test_crons_na_documentacao.py:53-80`; `app/chamados/tests/test_contract_crons.py:354-373`.

**8. Exame — autoria.** A sessão pode escrever em `eval/`, com RED anterior, mutantes e releitura Codex. O wrapper exclui esse diretório e o corte anterior já estabelece essa divisão. `bin/codex_pergunta.sh:335`; `app/docs/CORTES.md:2124,2245`.

**9. Escopo por base — contrato.** Nenhuma contrariedade identificada nas seções 4 a 8. Preservam os perfis atuais, reutilizam a autoridade dos postos, exigem trilha na conversão e registram o problema móvel para outra obra. A concessão efetiva fica exclusivamente com Ronald, após ambas as fatias. A migração exige rito de mão única e o template base exige smoke nas duas cascas. `CLAUDE.md:26-28,175-178`; `app/colaboradores/services/estrutura.py:146-161`; `app/core/observ.py:94-110`; `app/docs/LEIS.md:101`; `x_1_aval.txt:9-12`.

**10. A VEZ, Proibido e Pronto.** Compatíveis com a precedência emendada, o pouso próprio do registro e a carona autorizada do exame. Permanecem os casos de origem, a prova das portas administrativas da segunda tabela e o registro do primeiro efeito real do instrumento. `app/docs/CORTES.md:2330`; `CLAUDE.md:46-49`; `.claude/skills/raias-e-pouso/SKILL.md:46-49,67-72`.

### NAO VERIFICADO

- Avais posteriores ao estado documental da cópia, inclusive os literais independentes da grade e das duas fatias de 26/12. [nao verificado]
- `bin/tests/test_tentativa.sh` e `bin/tentativa.py` da candidata ausentes da cópia. Linha 26, resultados e quatro arquivos conhecidos pelo anexo x_6. [nao verificado]
- Execução dos selos, disponibilidade das respectivas dependências, carga da VM, término efetivo do ensaio de 27/12, instalação da grade e primeira madrugada publicada. [nao verificado] [nao verificado]

## 26/12 21:41 · sessao 8f9d9d33076f · CRON-NAO-CABE-SOMBRA-155-MIN · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | commit f5c8b27305910303a579cfebeb1e7bd953186f24 | proximo: suite inteira e bateria de host na carona autorizada | onde: app/config/crons.py:314

## 1. Os cinco horários e o VIZINHO_SOMBRA

**Conforme o aval.**

| Cron | Antes | Depois | Origem |
|---|---|---|---|
| backup_all.sh | 04:00 | 04:25 | `app/config/crons.py:326` |
| crons.sh check --medir | 04:05 | 04:30 | `app/config/crons.py:368` |
| calcular_metricas | 04:07 | 04:32 | `app/config/crons.py:452` |
| calcular_scores | 04:09 | 04:34 | `app/config/crons.py:456` |
| deploy.sh --reload-agendado | 04:16 | 04:41 | `app/config/crons.py:376` |

- Comandos, logs, estágios e dependências preservados conforme o diff fornecido. O `VIZINHO_SOMBRA` acompanha o backup, às 04:25. `app/config/crons.py:248,326,368,376,452,456`.
- A sombra permanece às 00:13, o exame às 05:02 e o pre_fechamento às 05:35. `app/config/crons.py:247,402,657,465`.
- Nenhuma outra alteração de horário aparece em x_2. A comparação integral com a main não pôde ser repetida porque a cópia não contém `.git`. [nao verificado]

A conta da sombra fecha. Os 13.708 s de x_5 arredondam para 229 minutos, contra 250 disponíveis no corredor novo, descontada a tolerância de dois minutos. `app/config/crons.py:190-191,247-248,299-311`.

## 2. O piso do exame

**Cumpre o aval com a medida fornecida.** `app/config/crons.py:314-322,657`.

| Grandeza | Resultado |
|---|---:|
| Fim medido do reload | 04:41:30 |
| Piso derivado | 04:42 |
| Início do exame | 05:02 |
| Fim medido do exame | 05:32:02 |
| Fim com tolerância | 05:34:02 |
| Pre_fechamento | 05:35 |

Cálculo com `x_5_duracoes_medidas_na_vm.txt:1` e `app/config/crons.py:299-322,657`.

A avaliação é segura durante o import. `RAW` armazena o callable e `_SchedDerivado` o executa quando alguém consulta `sched`, depois de `CRONS` ter sido construída. Uma entrada repetida de reload provoca `ValueError` pelo desempacotamento. Um reload que cruza a hora é tratado corretamente por `divmod`. `app/config/crons.py:97-114,320-322`.

**Fila 1 — tratamento e cobertura da medida do reload.**

Antes, a falta de medida do próprio exame levantava `ValueError` com diagnóstico explícito. Agora, a ausência da medida de `deploy.sh` também impede obter o horário do exame, por `KeyError`. Uma duração zero do reload seria aceita pelo helper. A medição normal possui piso de 30 s e conserva valores anteriores na ausência de amostras. `app/config/crons.py:290-298,322`, `bin/crons_duracao.py:32,103-119`.

Consequências:

- Render, check e install falham ao consultar a entrada do exame. `app/config/crons.py:2040,2114-2115`, `bin/crons.sh:18`.
- O `pipeline_placar` falha ao calcular os disparos esperados. `app/core/management/commands/pipeline_placar.py:40-46,114`.
- O orçamento dos disparos também depende do render. `app/config/orcamento_cron.py:60-81`.
- A corrente do cartório, o bloco da sombra e o gerador do desenho preservam suas consultas porque selecionam comandos antes de consultar horários. `app/config/orcamento_cron.py:33-41`, `app/config/crons.py:2081-2085`, `app/core/management/commands/gerar_diagrama.py:164-169`.
- O medidor usa os horários instalados em uma instância privada da grade, evitando consultar essa derivação. `bin/crons_duracao.py:43-65`.

A ausência de medida do reload merece diagnóstico explícito e teste próprio. A medida de hoje existe, portanto o achado não bloqueia. `x_5_duracoes_medidas_na_vm.txt:1`, `app/chamados/tests/test_cron_longo_sai_da_medida.py:176-189`.

## 3. A trava da esteira e os consumidores

Com as durações de x_5:

| Cron | Fim orçado |
|---|---:|
| Backup | 04:25:32 |
| Check | 04:30:30 |
| Métricas | 04:32:30 |
| Scores | 04:40:10 |
| Reload | 04:41:30 |

`x_5_duracoes_medidas_na_vm.txt:1`, `app/config/crons.py:326,368,452,456,376`.

O reload acaba 3 min 30 s antes do marco de 04:45. A trava, os moldes de deploy e o vigia da esteira conservam a janela existente, inclusive o minuto 04:45 fechado. `bin/trava.sh:28-36`, `bin/molde_fatia/cadeia.sh:87`, `bin/molde_autocura/cadeia.sh:84`, `app/core/esteira_vigia.py:382-389`.

- **Deploy agendado:** a hora vem do argumento de agendamento. `bin/deploy_agendado.sh:48-59`.
- **Placar:** consulta a grade renderizada. O `placar_code.sh` já possui uma fragilidade anterior à obra, pois conta as linhas do diff sem distinguir uma falha do render de um diff vazio. `bin/placar_code.sh:33-39`.
- **Fábrica:** coincide com o novo minuto do backup, mas apenas lê arquivos de estado e grava os snapshots da fábrica. `bin/fabrica_estado.py:24-66`, `app/inteligencia/management/commands/lavrar_fabrica.py:49-58`.
- **Mensageria:** os dois crons próprios continuam às 07:54 e 08:27. `app/config/crons.py:754,772`.
- **Reload:** o HUP gracioso preserva os comandos em execução via `docker exec`. `bin/deploy.sh:302-338`.

**Fila 2 — leitor manual do backup.** O `sombra.sh --refazer` sem `--dump-agora` ainda seleciona os dumps mais recentes de `backups/`. Entre o fim esperado do backup antigo e a conclusão do novo, essa chamada pode encontrar o dump de ontem. O cron da sombra utiliza o dump próprio desde 04/12. `bin/sombra.sh:327-343`, `app/config/crons.py:402-404`.

Uma chamada efetiva nesse intervalo e eventual impacto em produção estão [nao verificado]. Nenhuma corrida com perda ou corrupção de dado ficou demonstrada.

## 4. Vigia da árvore

Pode coincidir com o backup quando a passada das 04:05 se prolonga. O teto declarado é de 55 minutos. `app/config/crons.py:145,340`.

O vigia utiliza retrato da árvore, trava própria, trava de testes e banco de teste dedicado. O backup lê os schemas de produção e escreve arquivos próprios, inicialmente com extensão `.part`. `bin/vigia_arvore.sh:24-39,77-88`, `app/config/settings/ci.py:12-17`, `scripts/backup_tenant.sh:7-17`.

Há contenção possível de I/O e recursos do host. O código prevê divisão de CPUs entre produção e teste. `bin/recursos.sh:40-81`.

O tempo efetivo sob essa concorrência está [nao verificado]. A revisão não encontrou nova disputa pelo mesmo arquivo, banco de escrita ou trava.

## 5. Documentos e desenho

Os três documentos principais estão coerentes:

- `app/docs/CRONS.md:34-42`.
- `app/docs/INFRA.md:58-63,94-95`.
- `app/docs/ARQUITETURA.mmd:20-21`.

O desenho já contém a correção pedida pelo construtor. O gerador seleciona comandos e lê seus horários da grade. `app/core/management/commands/gerar_diagrama.py:164-194`.

**Fila 3 — texto vigente em app/ ficou para trás.**

- `app/docs/LEIS.md:112` ainda apresenta o reload das 04:16 na redação vigente da L-083.
- `app/core/tests/test_quarentena.py:84` ainda menciona o backup das 04:00 na mensagem de falha. A asserção mecânica continua correta.

O primeiro merece atualização neste pouso pelo item (2) do aval. A mensagem do teste pode acompanhá-la. Os textos de `bin/` e `.claude/` seguem para o BACKLOG conforme já decidido. [nao verificado]

## 6. Os testes [nao verificado]

**Nenhum enfraquecimento demonstrado nas asserções alteradas.**

O piso fabricado preserva a intenção dos casos artificiais de recusa e reação à duração. A fabricação que substitui o JSON ganhou a medida do reload exigida pela nova derivação. `app/chamados/tests/test_cron_longo_sai_da_medida.py:38,226,238,240,383`.

Os 11 defeitos informados em x_6 atingem as regras correspondentes:

| Defeitos | Regra que os captura |
|---|---|
| Vizinho antigo, backup isolado, piso antigo | Vizinhança e piso — `app/chamados/tests/test_cron_longo_sai_da_medida.py:144-154` |
| Métricas/scores trocados, check tardio, reload dentro dos scores | Ordem e fim do anterior — `:156-160` |
| Reload na hora da trava | Fim antes de 04:45 — `:162-168` |
| Piso antigo, piso literal, arredondamento inferior | Derivação pela duração — `:176-189` |
| Vizinho do exame às 05:45 | Limite do pre_fechamento — `:170-189` |

Os sete valores fixados correspondem exatamente a x_5. São entradas de teste, e as contas continuam passando pelas funções reais. `app/chamados/tests/test_cron_longo_sai_da_medida.py:114-142`.

Os resultados fornecidos registram cura com 442 testes, dez pulados, RED e os 11 defeitos capturados. `x_6_placar_dos_defeitos.txt:1-13`. Execução independente nesta leitura [nao verificado]. [nao verificado]

## 7. O proibido

**Nenhum descumprimento identificado no diff fornecido.**

- Os cinco comandos alterados correspondem aos autorizados. `app/config/crons.py:326,368,376,452,456`.
- A folga 1,5 e a tolerância de 120 s permanecem. `bin/crons_duracao.py:33`, `app/config/crons.py:191`.
- O diff fornecido não contém exclusão de cron nem construção da opção (b). `x_2_o_que_mudou.diff`.

## 8. Sobra — L-111

**Fila 4 — piso padrão sem consumidor de produção.**

`PISO_DEPOIS_DO_DUMP` permanece como argumento padrão de `inicio_derivado`, mas as duas chamadas da grade passam pisos explícitos. O padrão já estava sem consumidor de produção antes da obra e agora ganhou um teste dedicado que o mantém. `app/config/crons.py:190,275,402,657`, `app/chamados/tests/test_cron_longo_sai_da_medida.py:149-154`.

Cabe retirar a sobra e a respectiva sustentação artificial conforme a L-111. `app/docs/LEIS.md:139`.

Há também um comentário anterior à obra dizendo que o medidor escreve somente os nomes encontrados na janela, embora hoje preserve a medida anterior. `app/config/crons.py:285-287`, `bin/crons_duracao.py:111-119`.

---

**Próximo portão:** suite inteira, bateria de host e leitura final. Após o deploy, conferir `install --seco` conforme o aval antes de instalar. `bin/crons.sh:33-40`.

O crontab integral, a instalação e a primeira madrugada efetivamente concluída permanecem [nao verificado]. A falha preexistente do exame noturno continua como questão separada para Ronald. `eval/noturno.py:37-38`.

_7258 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
