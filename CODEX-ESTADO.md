# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 13:03** · publicado em **17/12/2026 13:06** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 13:03 · sessao d5be07924f18 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | obras 0, saidas simples 3, medir 2 | proximo: medir BUGPAR103 e A4 antes de abrir obra | onde: CLAUDE.md:233

A triagem usa a cópia entregue. A correspondência com o hash `77853afbf8696bc6058370e329d6f2cf1f9e43e3` ficou [nao verificado], pois a cópia não contém metadados Git. Usei dois intervalos de `sed` acima do limite pedido, sem justificar antes. [nao verificado]

### 1. LOTE7-ATOMIC-ENGOLIR-SEM-SAVEPOINT · saída simples

- **Ainda existe na cópia.** `decidir` roda sob `atomic` e chega ao `save` por `mudar_estado`. A rejeição de férias faz `save` linha a linha dentro do próprio `atomic`. O receiver de `Ausencia` chama `_julgar_dias` sem `usando_savepoint`. O helper já sabe abrir o savepoint antes de `engolir` capturar a exceção, mas essa proteção só entra quando o chamador passa o alias. O cartório ainda faz a primeira leitura da célula antes de abrir a transação da lavra. [ausencia.py:1194](/home/ronald/codex_ws/77853afbf8696bc6058370e329d6f2cf1f9e43e3/app/ponto/services/ausencia.py:1194), `app/ponto/services/ausencia.py:1132`, `app/ponto/services/ausencia.py:1669`, `app/ponto/signals.py:97`, `app/ponto/signals.py:179`, `app/ponto/signals.py:198`, `app/ponto/services/cartorio.py:2417`, `app/core/observ.py:85`.
- **Entrada.** O dado fornecido registra zero falhas de cartório vindas de ausência nas duas cascas desde 04/11, ou zero pessoas e zero dias **entre as ocorrências observadas**. A cobertura fora desse recorte e eventual reflexo em exportado ficam [nao verificado]. A sonda usa `_dias_ausencia` sobre os atos retidos para dimensionar exposição. A trilha persistida não recupera atos desfeitos. `app/ponto/signals.py:151`, `app/ponto/services/ausencia.py:1139`, `app/ponto/services/ausencia.py:1684`, `app/core/observ.py:129`.
- **Saída simples.** Registrar o zero observado e manter o aviso existente do cartório como testemunha de recorrência. `CLAUDE.md:233`, `app/core/observ.py:73`.

### 2. LOTE7-RELOGIO-LINHA-SEM-FIM · saída simples

- **O cálculo já faz.** `_acordar_projecao` pula insumo igual e reaproveita o teto durante todo o ato, inclusive entre antes e depois. A primeira linha mudada sem fim ainda lê o relógio e consulta a última competência carimbada. O juiz `dias_da_ausencia` fornece os dias. O teste da competência futura cobre a razão de manter esse teto. `app/ponto/services/ausencia.py:180`, `app/ponto/services/ausencia.py:218`, `app/ponto/turnos.py:2922`, `app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:419`.
- **Entrada.** O anexo informa **734 em 837 na sombra** e fechamento em 17/12. Pessoas, dias e reprodução do custo ficam [nao verificado]. A sonda mede pessoas, dias e chamadas ao teto em um cenário sintético de entrada do estoque aberto em lote por pessoa. `app/docs/BACKLOG.md:907`, `app/ponto/services/ausencia.py:164`, `app/ponto/services/ausencia.py:218`.
- **Saída simples.** Manter a linha fechada conforme o anexo e registrar o custo residual como observação. `CLAUDE.md:233`, `app/ponto/services/ausencia.py:228`.

### 3. BUGPAR103-PAUTA-RELE-A-LINHA · medir

- **Ainda existe na cópia, na Pauta.** A porta relê a pergunta sob trava, consulta K6 e retorna antes de escrever se falta dia ou a competência está entregue. Depois de `nao_caso`, o comando volta à instância de `elegiveis`. K6 consulta a entrega naquele momento, mas usa o dia e a empresa da instância antiga. O `104` do anexo aponta para o arquivo de reversão nesta cópia. O defeito está em `121–125`. `app/chamados/services/validacao.py:364`, `app/chamados/services/materializacao.py:876`, `app/chamados/management/commands/bug_par_103.py:54`, `app/chamados/management/commands/bug_par_103.py:104`, `app/chamados/management/commands/bug_par_103.py:118`.
- **Entrada.** O arquivo do universo congela 103 perguntas. Pessoas, dias com Pauta incorreta e ocorrência histórica da corrida ficam [nao verificado]. A sonda chama o predicado da porta e `competencia_do_fato` sobre duas leituras, sem trava. Um aviso na própria Pauta pode mandar conferir o caso, mas a lista confiável exige reler a linha na origem da saída. `app/chamados/services/universo_bug_par.py:12`, `app/chamados/services/materializacao.py:266`, `app/chamados/management/commands/bug_par_103.py:118`, `CLAUDE.md:233`.
- **Se a medida justificar obra.** Origem `Command.handle`. No trecho afetado, o leitor do K6 é a montagem da Pauta após `nao_caso`, os escritores são a inclusão na lista em memória e a emissão em `stdout`. O arquivo de reversão é escrito antes, e o consumidor externo da saída fica [nao verificado]. O `bin/mao_unica.py` deu **mão dupla** para comando e teste. Padrão **Single Source of Truth / Aggregate Root**, com o mesmo K6 e a pergunta relida. **RED proposto** muda o dia de uma pergunta entre a foto e a porta, faz a porta recusar e exige uma única entrada com a competência nova. **Mutantes** reaproveitar a instância velha e manter a entrada antiga junto da nova. `app/chamados/management/commands/bug_par_103.py:96`, `app/chamados/management/commands/bug_par_103.py:110`, `app/chamados/services/validacao.py:364`, `app/chamados/tests/test_bug_par_103.py:119`, `bin/mao_unica.py:220`, `app/docs/GLOSSARIO.md:11`.

### 4. BO-PILULA-DISSONANTE-FALLBACK · saída simples

- **Ainda existe na cópia.** A lavra e o caminho vivo usam `exige_o_admin` para somar Validar e Decidir. Sem lavra utilizável e com erro no vivo, o badge de staff conta `qs_na_fila`, que atende à cobrança. A navbar e o painel exibem esse mesmo `badge_chamados`. Pessoas e dias que viram a divergência em produção ficam [nao verificado]. A sonda força os dois degraus indisponíveis e mede a diferença entre os universos e seus fatos. `app/core/management/commands/lavrar_badge_navbar.py:73`, `app/core/context_processors.py:68`, `app/core/context_processors.py:87`, `app/core/context_processors.py:154`, `app/chamados/services/painel.py:158`, `app/templates/base.html:173`, `app/templates/chamados/painel_gestao.html:200`.
- **Saída simples.** Na origem do badge, retirar a contagem de cobrança desse ramo e mostrar **“Contagem indisponível”** quando lavra e vivo falharem. `CLAUDE.md:11`, `CLAUDE.md:233`, `app/core/context_processors.py:87`, `app/docs/GLOSSARIO.md:26`.

### 5. A4-PUSH-E-BOTAO-DA-ESPERA · medir [nao verificado]

- **Push ainda dissonante.** `estado_inicial` distingue espera do documento e espera do DP. API e formulário web chamam `abrir_chamado_ausencia_colab`, que envia a mesma frase quando cria o chamado, inclusive na espera do documento. O vocabulário de espera já existe. Cabe corrigir a frase no emissor como aviso. Pessoas, dias e entregas reais ficam [nao verificado]. `app/ponto/services/ausencia.py:1044`, `app/ponto/services/ausencia.py:925`, `app/ponto/services/ausencia.py:944`, `app/api/views.py:1826`, `app/ponto/views.py:2783`, `app/ponto/services/dia_decidido.py:146`.
- **PDF indisponível na cópia.** O lote oferece botões CSV e ZIP. Com filtros válidos, `formato=pdf` cai na prévia HTML, pois a view só despacha CSV e ZIP. O botão PDF descrito no anexo, seus cliques e o volume de pessoas e dias ficam [nao verificado]. A sonda mede o alcance da prévia pelo GET real, com o render interceptado em memória. Um aviso na tela pode informar os formatos disponíveis. A entrega de PDF tem decisão pendente de medida. `app/templates/relatorios/atestados_lote.html:46`, `app/relatorios/views.py:378`, `app/relatorios/views.py:385`, `app/relatorios/views.py:397`, `CLAUDE.md:233`.
- **Se a medida justificar obra.** No push, o leitor do estado é o emissor compartilhado, `ChamadoColaborador.abrir` persiste o chamado e `push_dp` publica para o DP. No lote, a rota GET consome `_LOTE.linhas` e emite o formato, enquanto o template oferece as ações. O classificador deu **mão única** para `ponto/` e **mão dupla** para view e template do lote. Padrão **Single Source of Truth / Aggregate Root**. **RED e mutantes propostos** cobrem espera documental com a frase fixa antiga e uma requisição PDF válida que cai na prévia HTML. `app/ponto/services/ausencia.py:925`, `app/chamados/push_utils.py:64`, `app/relatorios/urls.py:15`, `app/relatorios/views.py:378`, `bin/mao_unica.py:220`, `app/docs/GLOSSARIO.md:11`.

### Script único de leitura

Para execução futura via stdin, a partir de `app/`, com `PGOPTIONS='-c default_transaction_read_only=on' python -B -`. As entradas são `FILA_SONDA_SCHEMA`, `FILA_SONDA_EMPRESA`, `FILA_SONDA_DE`, `FILA_SONDA_ATE` e `FILA_SONDA_STAFF_PK` de uma conta autorizada a ver o lote. O badge usa o universo do tenant e o BUGPAR usa o universo congelado da empresa. As demais sondas usam o intervalo indicado para os atos ou dias, conforme a fonte. Validei a sintaxe. A execução com Django e banco ficou [nao verificado]. `app/config/settings/saas.py:83`, `app/config/settings/saas.py:119`, `app/chamados/management/commands/bug_par_103.py:50`, `app/core/context_processors.py:87`, `app/relatorios/views.py:347`.

```python
import json
import logging
import os
from collections import defaultdict
from datetime import date, timedelta
from types import SimpleNamespace
from unittest.mock import PropertyMock, patch

import django
from django.conf import settings

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings.saas")
settings.LOGGING_CONFIG = None
logging.disable(logging.CRITICAL)
django.setup()

from django.contrib.auth import get_user_model
from django.db import connection
from django.http import HttpResponse
from django.test import RequestFactory
from django.utils import timezone

from chamados.juizes import dia_do_fato
from chamados.management.commands.bug_par_103 import _competencia_falante
from chamados.models import ChamadoColaborador, PerguntaDisputa
from chamados.services import materializacao as mat, painel, verbos
from chamados.services.universo_bug_par import _carregar_universo_bug_par
from core.context_processors import navbar_context
from core.models import LogAuditoria, PlacarNavbar
from ponto.models import Ausencia
from ponto.services import ausencia as aus, fechamento
from ponto.signals import _dias_ausencia
from ponto.turnos import dias_da_ausencia
from relatorios import views as rel

ini = date.fromisoformat(os.environ["FILA_SONDA_DE"])
fim = date.fromisoformat(os.environ["FILA_SONDA_ATE"])
empresa = int(os.environ["FILA_SONDA_EMPRESA"])
if fim < ini or not connection.get_autocommit() or connection.in_atomic_block:
    raise SystemExit("Recorte ou modo de conexão inválido.")
with connection.cursor() as cursor:
    cursor.execute("SHOW transaction_read_only")
    if cursor.fetchone()[0] != "on":
        raise SystemExit("A conexão precisa estar em modo somente leitura.")
connection.set_schema(os.environ["FILA_SONDA_SCHEMA"])


def agregado(pares):
    pares = set(pares)
    return dict(pessoas=len({p for p, _ in pares}),
                dias=len({d for _, d in pares if d is not None}),
                pessoa_dias=sum(d is not None for _, d in pares))


def spans(a):
    return ((a.colaborador_id, d) for d in dias_da_ausencia(
        a.tipo, a.data, a.data_fim, ini, fim))


def janela_de_criacao(qs):
    return qs.filter(criado_em__date__range=(ini, fim))


def atomic():
    decisao = janela_de_criacao(LogAuditoria.objects.filter(
        modelo="Ausencia", acao="editar", descricao__startswith="A4: estado ",
        valor_depois__status__in=("aprovada", "rejeitada")))
    ferias = janela_de_criacao(LogAuditoria.objects.filter(
        modelo="Ausencia", acao="rejeitar",
        valor_depois__agendamento_ferias__isnull=False))
    ids = set((decisao | ferias).values_list("objeto_id", flat=True))
    linhas = Ausencia.objects.filter(pk__in=ids, colaborador__empresa_id=empresa)
    alcance = agregado((a.colaborador_id, d) for a in linhas for d in _dias_ausencia(a))
    return dict(alcance_em_linhas_retidas=alcance, falhas_historicas=None)


def relogio():
    grupos = defaultdict(list)
    qs = Ausencia.objects.filter(colaborador__empresa_id=empresa,
                                data_fim__isnull=True, data__lte=fim).select_related("colaborador__empresa")
    for a in qs:
        grupos[a.colaborador].append(a.pk)
    pares = set()
    consultas = 0

    def capturar(colab, de, *, ate, motivo):
        de, ate = max(de, ini), min(ate, fim)
        pares.update((colab.pk, de + timedelta(days=i))
                     for i in range((ate - de).days + 1))
        return 0

    for colab, ids in grupos.items():
        insumos = aus._insumo_da_folha(ids)
        with patch.object(fechamento, "invalidar_fechamento", side_effect=capturar), \
             patch.object(aus, "_teto_da_linha_aberta", wraps=aus._teto_da_linha_aberta) as teto:
            aus._acordar_projecao(colab, {}, insumos, motivo="sonda")
            consultas += teto.call_count
    return dict(dias_e_pessoas_no_recorte=agregado(pares), consultas_de_teto=consultas)


def bugpar():
    base = PerguntaDisputa.objects.filter(
        pk__in=_carregar_universo_bug_par().U103,
        disputa__colaborador__empresa_id=empresa).select_related("disputa__colaborador__empresa")
    foto = list(base.order_by("pk"))
    relidas = base.in_bulk()

    def pauta(p):
        if p is None:
            return None
        k6 = mat.competencia_do_fato(p, p.disputa.colaborador.empresa)
        return _competencia_falante(k6) if k6 is None or k6[2] else None

    atuais = [p for p in relidas.values() if pauta(p) is not None]
    mudaram = [p for p in foto if pauta(p) != pauta(relidas.get(p.pk))]

    def alcance(linhas):
        return agregado((p.disputa.colaborador_id, p.data_evento) for p in linhas)

    return dict(foto=len(foto), pautaveis=alcance(atuais),
                candidatas_ao_ato=alcance(p for p in relidas.values()
                                         if mat.paridade_absolvida_bug_par_103(p)),
                mudanca_entre_leituras=alcance(mudaram), impacto_historico=None)


def badge():
    agora = timezone.now()
    part = verbos.particionar_verbos(painel.qs_vivos(), agora=agora)
    certo = verbos.exige_o_admin(part["contagens"])
    decidir = {pk for pk, v in part["mapa"].items() if v in verbos.VERBOS_DO_ADMIN}
    fila = set(painel.qs_na_fila(agora=agora).values_list("pk", flat=True))
    staff = SimpleNamespace(is_staff=True, is_authenticated=True)
    with patch.object(PlacarNavbar.objects, "only", return_value=SimpleNamespace(first=lambda: None)), \
         patch.object(verbos, "particionar_verbos", side_effect=RuntimeError("sonda")):
        mostrado = int(str(navbar_context(SimpleNamespace(user=staff))["badge_chamados"]))
    dif = ChamadoColaborador.objects.filter(pk__in=decidir ^ fila).select_related("celula")
    return dict(canonico=certo, exibido_com_falhas_forcadas=mostrado,
                divergencia=agregado((c.colaborador_id, dia_do_fato(c, fortes=True)) for c in dif),
                audiencia_historica=None)


def a4():
    chamados = janela_de_criacao(ChamadoColaborador.objects.filter(
        modulo_origem="ausencia_colab", colaborador__empresa_id=empresa))
    ids = {ctx["ausencia_id"] for ctx in chamados.values_list("contexto_json", flat=True)
           if ctx and ctx.get("ausencia_id") and "tem_documento" in ctx
           and aus.estado_inicial(ctx.get("tipo"), ctx["tem_documento"])[0] == "aguardando_documento"}
    pendentes = Ausencia.objects.filter(pk__in=ids, colaborador__empresa_id=empresa)
    push = agregado(par for a in pendentes for par in spans(a)) [nao verificado]
    req = RequestFactory().get("/relatorios/atestados/lote/", {
        "empresa": empresa, "de": str(ini), "ate": str(fim), "formato": "pdf"})
    req.user = get_user_model().objects.get(pk=int(os.environ["FILA_SONDA_STAFF_PK"]))
    contexto = {}

    def capturar(request, template, ctx):
        contexto.update(ctx)
        return HttpResponse(content_type="text/html")

    with patch.object(rel, "render", side_effect=capturar), \
         patch.object(Ausencia, "tipo_real", new_callable=PropertyMock, return_value=None):
        resp = rel.atestados_lote(req)
    linhas = contexto.get("linhas")
    pdf = None if linhas is None else agregado(par for x in linhas for par in spans(x["ausencia"]))
    return dict(push=push, pdf=pdf, http=resp.status_code, [nao verificado]
                previa_html=linhas is not None, tentativas_e_entregas_historicas=None)


for sonda in (atomic, relogio, bugpar, badge, a4):
    try:
        resultado = sonda()
    except Exception:
        resultado = {"estado": "[nao verificado]"}
    print(json.dumps({sonda.__name__: resultado}))
```

## 17/12 13:00 · sessao a62d0cb4f7b9 · UI-SETAS-CLASSE · leitura · origem=Code

RESUMO: achado | decisao: reduzir | proximo: retirar a pré-seleção do TXT, manter as voltas de página e recusar fragmentos no juiz | onde: app/folha/views.py:87, app/core/respostas.py:95

## 1. O pedido literal

O BACKLOG registra “73 setas de destino fixo […] classificadas Up x Back, Back migra para a tag voltar”. Também pede VI-01, badge com quatro famílias e tamanho único por categoria, e VI-02, decidir no censo se a tela principal tem Up ou nenhuma seta. T06–T09 voltam ao verificador. O registro posterior acrescenta UI-01–08, UI-12 e UI-13 caso a caso, anota 79 setas, 13 migradas, 63 Up e três duvidosas, e ainda cobra RED/GREEN. O aval de ordem mantém o pouso depois da OPEN-REDIRECT e o proibido sobre `base.html`, `nav_extras.py`, `_voltar.html` e os templates da matriz da BO. O literal integral do aval e a conclusão do censo original estão [nao verificado]. `app/docs/BACKLOG.md:3363` `app/docs/PROMPTS.md:2743` `app/docs/PROMPTS.md:2792`

**A pré-seleção entrou nas voltas.** A base do anexo abria Folha e Exportar com empresa em branco e mês/ano civis. A s6 já lia o GET, e a s7 compartilha essa leitura entre as duas telas. Em 25/12/2026, `empresa=E&mes=8` pode preencher E e `08/2026`. Na Folha, os seletores são os campos do POST do TXT. Em Exportar, a prévia pode gerar o mini-formulário com esses valores ocultos. Para o mesmo POST, o diff conserva portão, montagem, nome e registro. O efeito demonstrado é sobre **quais valores chegam ao POST**, sujeito às guardas. Geração em produção [nao verificado]. `app/docs/BACKLOG.md:3363` `app/folha/views.py:87` `app/folha/views.py:117` `app/folha/views.py:129` `app/folha/views.py:153` `app/folha/views.py:254` `app/folha/views.py:269` `app/folha/views.py:283` `app/folha/views.py:435` `app/templates/folha/index.html:107` `app/templates/folha/exportar.html:26` `app/core/tests/test_setas_voltar_origem.py:187`

## 2. O que pode pousar separado

| Trecho | Destino na próxima volta |
|---|---|
| **Histórico e Inteligência** | Ficam o include válido e a volta por perfil no Histórico, e os links do alerta e da tabela para o Detalhe com origem. São independentes dos seletores do TXT. `app/folha/views.py:563` `app/templates/folha/historico_exportacoes.html:4` `app/templates/inteligencia/index.html:62` `app/templates/inteligencia/index.html:253` `app/templates/inteligencia/index.html:315` |
| **Retrato e Fechamento** | Ficam a volta ao Retrato inteiro com o recorte já produzido por `qs_do_recorte`, o link na barra e na troca OOB, e a herança da origem nas setas de competência. Ficam as provas correspondentes de ida e volta, O48 e Chromium. O selo O48 deve contar a rota renderizada também fora da barra, onde hoje procura o rótulo literal. `app/folha/views_retrato.py:321` `app/folha/views_retrato.py:343` `app/templates/folha/_retrato_barra.html:93` `app/templates/folha/_retrato_parcial.html:8` `app/templates/ponto/fechamento.html:35` `app/folha/tests/test_volta_do_fechamento.py:158` `app/folha/tests/test_volta_do_fechamento.py:245` `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:63` `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:344` `app/folha/tests/test_retrato_folha_smoke_chromium.py:198` |
| **Prévia e Raio-X** | Ficam o trio na **ida** ao Fechamento e a origem da página pai pelo mecanismo comum, com Folha como padrão na falta de `Referer` válido. Sai a cópia do trio em `filtros_origem` para repovoar Folha/Exportar. As provas devem seguir a seta até a página pai e conferir os seletores com os valores iniciais da base. `app/folha/views.py:382` `app/folha/views.py:713` `app/core/respostas.py:82` `app/folha/tests/test_volta_do_fechamento.py:191` `app/folha/tests/test_volta_do_fechamento.py:213` |
| **Folha e Exportar** | Voltam os valores iniciais da base nas duas views e nas opções de empresa. Saem `_selecao_competencia`, seu saneamento de GET, a origem derivada pelo `index`, `periodo_escolhido`, o `data-*`, a reescrita JS do envelope e o import de `urlencode` se ficar sem uso. Volta também a âncora K8 da base, que aponta para o `render` de Exportar. O pendente K8 continua aberto. A chave `origem_fechamento` do **Retrato** tem escritor e leitor próprios e fica. `app/folha/views.py:1` `app/folha/views.py:87` `app/folha/views.py:112` `app/folha/views.py:451` `app/templates/folha/index.html:17` `app/templates/folha/index.html:42` `app/templates/folha/index.html:121` `app/templates/folha/exportar.html:29` `app/core/juizes.py:837` `app/folha/views_retrato.py:343` `app/templates/folha/_retrato_barra.html:93` |
| **Holerite** | Ficam busca, célula e visualizador, com o mapa de acesso por perfil, condicionados à cura do fragmento. Eu devolveria `lista_dp.html:67` à base junto com seu `load` e a prova que renderiza a lista legada à mão. A rota DP serve `matriz_dp.html`. Ficam o selo de includes e o leitor do selo de PDF, com prova adicional na célula efetivamente servida. `app/templates/holerite/_busca_resultado.html:7` `app/templates/holerite/_celula_lista.html:148` `app/templates/holerite/ver.html:56` `app/holerite/views.py:95` `app/holerite/views.py:1345` `app/templates/holerite/lista_dp.html:67` `app/core/tests/test_setas_voltar_origem.py:48` `app/core/tests/test_setas_voltar_origem.py:366` `app/holerite/tests/test_selo_ha_download_attachment.py:138` |

Histórico, Inteligência e Retrato/Fechamento são os trechos sem bloqueio apontado que podem seguir com suas próprias provas. A aprovação isolada para pouso está [nao verificado]. Pela L-111, saem no mesmo commit os testes que exigem pré-seleção e os auxiliares que perderem o último leitor. `CLAUDE.md:162` `CLAUDE.md:168` `app/docs/LEIS.md:139` `app/core/tests/test_setas_voltar_origem.py:150` `app/folha/tests/test_volta_do_fechamento.py:97`

## 3. Folha → Fechamento → Folha

Na fatia proposta, o servidor rende um `href` com origem em Folha e **sem recorte de ida**. Sem JS, ou sem empresa escolhida no clique, o Fechamento usa `janela_atual`. Com JS e empresa escolhida na tela, o clique manda empresa e par exibido, como na base, alterando só a query de ida. A seta volta para Folha com empresa em branco e mês/ano civis. **Igual à main do anexo na escolha do recorte de ida e nos valores iniciais dos formulários. Melhor na volta sem JS e sem empresa escolhida**, pois a origem explícita leva à Folha. Na base, o link nu caía no Painel e o clique JS com empresa já levava uma volta para Folha. O mesmo vale ao reabrir depois da seta. `app/templates/folha/index.html:17` `app/templates/folha/index.html:42` `app/templates/ponto/fechamento.html:6` `app/ponto/views.py:1128` `app/core/respostas.py:32` `app/core/tests/test_setas_voltar_origem.py:139`

O corte elimina **dois** bloqueios da s7: empresa vinda do GET que reaparece sem JS e período híbrido inicial para o TXT. O **terceiro** exige a recusa do fragmento. Da s6, o caso “só empresa na URL força mês civil no Fechamento” perde o gatilho, e Exportar continua fora dos destinos do Holerite. O envio do par civil ao escolher empresa **na tela** já existia na base e fica como pendência K8. Para a ida sem recorte, o corte padrão 21 dá `10/2026` em 25/09 e `01/2027` em 25/12. `app/folha/views.py:94` `app/templates/folha/index.html:26` `app/core/tests/test_setas_voltar_origem.py:187` `app/core/juizes.py:837` `app/holerite/views.py:1345` `app/ponto/views.py:1128` `app/ponto/janelas.py:36` `app/ponto/janelas.py:62`

## 4. Holerite em fragmento

**Cabe uma recusa no juiz existente.** O visualizador declara que a volta exige página inteira e continua fornecendo os caminhos permitidos pelo perfil. `destino_volta` deve julgar `partial` **depois** da mesclagem da query da origem com `filtros`, inclusive no caminho que hoje retorna cedo. Use o mesmo valor efetivo da busca: último valor, qualquer texto não vazio. Assim, `partial=0` também pede fragmento na implementação atual. Recusada a origem, Renderizar **Meus** para o titular ou **Matriz** para o gestor de documento alheio, conforme o padrão já usado pelo visualizador. A recusa é opt-in para a volta que exige página inteira. As chamadas comuns conservam seu contrato. `app/core/respostas.py:73` `app/core/respostas.py:80` `app/core/respostas.py:92` `app/core/respostas.py:98` `app/holerite/views.py:1136` `app/holerite/views.py:1340` `app/holerite/views.py:1350` `app/docs/CORTES.md:672`

## 5. ENTRADA-DE-OBRA e MENOS-E-MAIS

1. **Já faz?** A base já oferece a escolha manual do TXT, e o Fechamento já tem juiz para a competência sem recorte. A entrega pendente é a seta para a página de origem. `app/templates/folha/index.html:107` `app/ponto/views.py:1128` `app/docs/BACKLOG.md:3363` `CLAUDE.md:233`
2. **Quanto afeta?** Colaboradores, dias, frequência das rotas e dinheiro já exportado [nao verificado]. Os anexos mostram os caminhos HTTP e as asserções, sem medição de frota que justifique uma obra para preencher o TXT via URL. `app/core/tests/test_setas_voltar_origem.py:171` `app/core/tests/test_setas_voltar_origem.py:187` `CLAUDE.md:235`
3. **Cabe na origem?** Sim. O link publica a origem uma vez, a página de destino recebe o recorte que já consumia, e o juiz recusa uma volta que entregaria fragmento. Isso preserva o pedido com as portas existentes. `app/core/templatetags/nav_extras.py:60` `app/core/templatetags/nav_extras.py:91` `app/core/respostas.py:80` `CLAUDE.md:175` `CLAUDE.md:236`

## 6. Decisão e brief da próxima volta

**DECIDIDO PELA LEI CLAUDE.md:193, LEI-AKITA 1/7/9 e MENOS-E-MAIS: REDUZIR ESCOPO à volta para a página de origem, retirando o preenchimento do TXT por GET e aplicando a recusa de fragmento no juiz existente | contestavel.** Os `onde:` da s6 e da s7 têm `folha/views.py` e `holerite/views.py` em comum, e os bloqueios subiram de dois para três. O laudo anterior à s6, a identidade Git da cópia e a execução independente das suítes estão [nao verificado]. `CLAUDE.md:11` `CLAUDE.md:26` `CLAUDE.md:31` `CLAUDE.md:175` `CLAUDE.md:212` `app/folha/views.py:103` `app/holerite/views.py:1351`

**CENSO FECHADO da fatia proposta**

| Decisão | Escritores → leitores |
|---|---|
| **1. Apagar a seleção inicial por GET nas duas telas.** | As duas views fornecem os valores iniciais da base. Os seletores alimentam o formulário da Folha e os GETs de Prévia/Raio-X. A Prévia escreve os ocultos do mini-formulário. `gerar_dominio_txt` lê o trio do POST. `app/folha/views.py:112` `app/folha/views.py:129` `app/folha/views.py:324` `app/folha/views.py:435` `app/folha/views.py:451` `app/folha/views.py:606` `app/templates/folha/index.html:107` `app/templates/folha/exportar.html:26` |
| **2. Um escritor do envelope da ida.** | `envelope_volta` e `next_para` servem Folha, Retrato, Prévia/Raio-X, Inteligência e busca/célula do Holerite. As setas de competência herdam o envelope. O JS da Folha escreve só o recorte de ida. O componente de posição continua escrevendo nos formulários marcados. `contexto_volta` lê POST/GET e nomes legados. A tag `voltar` e o visualizador consomem o juiz. `app/core/templatetags/nav_extras.py:42` `app/core/templatetags/nav_extras.py:60` `app/core/templatetags/nav_extras.py:91` `app/templates/ponto/fechamento.html:35` `app/templates/core/_posicao_volta.html:80` `app/core/respostas.py:38` `app/holerite/views.py:1350` |
| **3. Um juiz do destino final.** | O Holerite fornece perfil, caminhos e destino padrão. O juiz decide a partir da URL final. `ver.html` imprime o resultado. A proteção da abertura do documento continua em `_holerite_ou_404`. Juízes novos = 0. `app/core/juizes.py:764` `app/core/respostas.py:80` `app/holerite/views.py:1236` `app/holerite/views.py:1340` `app/templates/holerite/ver.html:56` |

**RED e mutantes**

- **Na s7**, seguir o `href` com JS desligado, abrir com `empresa=E`, limpar e provar ida sem E, volta limpa e reabertura pela janela. Em Folha e Exportar, testar mês solto, ano solto e par completo, conferir os campos renderizados e capturar o trio que iria no POST. Mutantes: recolocar E no `href` inicial, repovoar a empresa via GET ou deixar metade do período completar o par civil. **Na base**, a caracterização dos valores iniciais deve passar e a volta sem seleção deve falhar pelo destino. `app/templates/folha/index.html:26` `app/templates/folha/index.html:107` `app/folha/views.py:103` `app/folha/views.py:435` `app/core/tests/test_setas_voltar_origem.py:139` `app/core/tests/test_setas_voltar_origem.py:187`
- **No Holerite**, seguir a seta com `partial=1` na origem e em `filtros`, com valor vazio e com repetidos. Conferir a página inteira e os filtros válidos, incluindo busca, matriz, titular, gestor sem `editar_folha` e a casca app simulada. Mutantes: validar antes da mesclagem, aceitar `partial` efetivo ou readmitir Exportar. Conferir listas de pares nos campos de cardinalidade única para matar duplicata com valor esperado por último. `app/core/respostas.py:95` `app/holerite/views.py:1136` `app/core/tests/test_setas_voltar_origem.py:111` `app/core/tests/test_setas_voltar_origem.py:373` `app/core/tests/test_setas_voltar_origem.py:396` `app/core/tests/test_setas_voltar_origem.py:432`
- **Nos trechos que ficam**, seguir as voltas de Histórico, alerta e tabela da Inteligência, Retrato inteiro e OOB, Prévia e Raio-X. Matar a perda de origem do Retrato inteiro, um segundo atalho fora da barra com outro rótulo e `_blank` só no PDF da célula real. Registrar por teste a falha pelo motivo certo e o verde na mesma candidata identificada antes do pouso. `app/core/tests/test_setas_voltar_origem.py:277` `app/core/tests/test_setas_voltar_origem.py:297` `app/folha/tests/test_volta_do_fechamento.py:158` `app/folha/tests/test_volta_do_fechamento.py:191` `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:210` `app/holerite/tests/test_selo_ha_download_attachment.py:138` `CLAUDE.md:22` `CLAUDE.md:171`

## 17/12 12:54 · sessao 41a8d3323f6d · UI-SETAS-CLASSE · verificador · origem=Code

RESUMO: bloqueia 3 | fila 8 | proximo: fazer o atalho sem JS ler a seleção atual, exigir par completo na pré-seleção do TXT e restringir a volta do holerite a páginas inteiras | onde: app/templates/folha/index.html:26, app/folha/views.py:103, app/holerite/views.py:1351

Os dois casos exatos do x_5 foram corrigidos. Só empresa deixa a competência a cargo de `janela_atual`, inclusive na reabertura. Exportar saiu dos destinos aceitos pelo visualizador, que devolve o gestor sem `editar_folha` à matriz. A identidade Git da cópia, a execução independente dos testes e o comportamento em produção ficam [nao verificado]. `app/templates/folha/index.html:20`, `app/ponto/views.py:1128`, `app/holerite/views.py:1345`, `app/core/tests/test_setas_voltar_origem.py:171`, `app/core/tests/test_setas_voltar_origem.py:396`

## BLOQUEIO

1. **Sem JavaScript, limpar uma empresa pré-selecionada mantém a empresa na ida e na volta.** Abra a Folha com `empresa=E`, limpe o seletor e siga Fechamento. A âncora conserva `empresa=E`, o Fechamento usa o corte de E e a seta restaura E. Com JS, o ramo da linha 64 remove a empresa da ida, dos filtros e da origem. Na main do x_1, a empresa vinha em branco e o `href` inicial era nu. O recorte antigo reaparecendo depois de limpar o seletor é novo. `app/folha/views.py:461`, `app/templates/folha/index.html:20`, `app/templates/folha/index.html:64`, `app/templates/folha/index.html:114`, `app/ponto/views.py:1128`
2. **Um período incompleto pode pré-selecionar um recorte híbrido para o TXT.** Em 25/12/2026, `empresa=E&mes=8` abre a Folha com E e `08/2026`. O teste exige esse contexto. O atalho de Fechamento descarta o mês solto, mas o formulário ativo publica os seletores e o gerador recebe E e `08/2026`, sujeito ao portão existente. Exportar usa a mesma pré-seleção e, quando a prévia é acionada, seus campos ocultos carregam o recorte daquela requisição. Na main do x_1, esse GET deixava a empresa em branco e usava `12/2026`. `app/core/tests/test_setas_voltar_origem.py:187`, `app/folha/views.py:94`, `app/folha/views.py:117`, `app/templates/folha/index.html:107`, `app/templates/folha/exportar.html:26`, `app/folha/views.py:324`, `app/folha/views.py:435`, `app/folha/views.py:129`
3. **A lista do Holerite aceita a busca em modo fragmento como destino da seta.** O visualizador considera apenas o caminho após o juiz mesclar a query do destino e `filtros`. Assim, para quem tem `ver_folha`, uma volta à busca com `partial=1` entrega `_busca_resultado.html` sozinho. A página inteira, com casca e saída para a matriz, é `busca_dp.html`. A checagem de permissão do perfil funciona nesse caso, mas a seta entrega um fragmento. `app/core/respostas.py:95`, `app/holerite/views.py:1345`, `app/holerite/views.py:1136`, `app/templates/holerite/busca_dp.html:1`

## Folha → Fechamento → Folha

`E` é empresa visível e `P` é um par mês/ano aceito pelo seletor. A tabela descreve **ida → volta**. Quando a ida leva só E, a competência é a janela de E. Sem E e sem P, vale a janela padrão. Para corte 21, 25/09/2026 cai em `10/2026` e 25/12/2026 em `01/2027`. `app/folha/views.py:91`, `app/ponto/views.py:1121`, `app/ponto/janelas.py:36`, `app/ponto/janelas.py:72`

| Entrada ou ação | Servidor, sem JS | Com JS |
|---|---|---|
| Sem parâmetros ou só período rejeitado | Sem recorte → Folha sem esses campos | Igual sem tocar nos seletores. `app/folha/views.py:462`, `app/templates/folha/index.html:23`, `app/templates/folha/index.html:54` |
| Só E ou E com mês/ano incompleto ou inválido | E → E. A volta preserva os demais parâmetros da origem | Igual sem tocar no período. Escolher ou trocar só a empresa continua levando só a empresa. `app/folha/views.py:465`, `app/templates/folha/index.html:20`, `app/templates/folha/index.html:47` |
| P com empresa inválida ou ausente | `empresa=` + P → `empresa=` + P. A empresa inválida sai da origem | Igual sem toque. `app/folha/views.py:463`, `app/templates/folha/index.html:17`, `app/templates/folha/index.html:55`, `app/core/respostas.py:98` |
| E + P | E + P → E + P | Igual sem toque. `app/templates/folha/index.html:17`, `app/templates/folha/index.html:55` |
| Escolher E numa Folha vazia, depois limpar | Ambas as ações deixam o link inicial sem recorte | Escolher leva E → E. Limpar leva sem recorte → Folha limpa. `app/templates/folha/index.html:23`, `app/templates/folha/index.html:55`, `app/templates/folha/index.html:64` |
| Limpar E que veio na URL | E → E. Se veio P, E + P → E + P | Sem P, remove E. Com P, leva `empresa=` + P e a volta mantém P. `app/templates/folha/index.html:26`, `app/templates/folha/index.html:55`, `app/templates/folha/index.html:64` |
| Mudar mês ou ano na tela | A ida e a volta conservam a seleção do GET | O `change` marca o período como escolhido e envia o par exibido na ida e na volta. A divergência começa na linha 47. `app/templates/folha/index.html:26`, `app/templates/folha/index.html:47`, `app/templates/folha/index.html:60` |

As setas de competência do Fechamento mantêm o envelope da origem. Para o TXT, o diff preserva os campos e o processamento do **mesmo POST**, incluindo portão, montagem, nome e registro. O que mudou em relação à main são os **valores iniciais** dos seletores quando o GET traz recorte. O GET vazio conserva empresa em branco e mês/ano civis. O link existente Fechamento → Exportar agora consegue pré-selecionar o recorte da query. `app/templates/ponto/fechamento.html:35`, `app/templates/ponto/fechamento.html:86`, `app/folha/views.py:100`, `app/folha/views.py:129`, `app/folha/views.py:153`, `app/folha/views.py:254`, `app/folha/views.py:269`, `app/folha/views.py:283`

## Campos e leitores

| Campo | Escrita e leitura |
|---|---|
| `periodo_escolhido` | `_selecao_competencia` escreve se mês **e** ano são válidos. `index` usa o booleano para limpar a origem. O template decide o ramo e escreve `data-periodo-escolhido`. O JS lê o atributo e amplia o sentido para **par válido no GET ou mudança de mês/ano na tela**. Empresa sozinha saiu dos dois critérios. A busca no código executável da cópia ficou sem leitor de `selecao_escolhida` e das grafias antigas em JS/HTML. `app/folha/views.py:105`, `app/folha/views.py:465`, `app/templates/folha/index.html:17`, `app/templates/folha/index.html:45` |
| `origem_fechamento` | A Folha escreve o caminho do GET após limpar os campos rejeitados. O Retrato escreve a rota inteira mais `qs_do_recorte`, a mesma query do PDF e do Raio-X. O atalho da Folha e a barra do Retrato consomem a chave como destino da volta. `app/folha/views.py:468`, `app/folha/views_retrato.py:321`, `app/folha/views_retrato.py:343`, `app/templates/folha/index.html:18`, `app/templates/folha/_retrato_barra.html:93` |
| `contexto_volta` e `filtros` | `envelope_volta` empacota a origem e os filtros. `next_para` emite o envelope na ida. O JS da Folha lê e regrava ambos. O componente comum também escreve em formulários marcados. `contexto_volta()` lê POST/GET e adapta as chaves legadas. `destino_volta()` mescla os filtros sobre a query da origem. A tag `voltar` e a view do Holerite consomem o destino resolvido. `app/core/templatetags/nav_extras.py:60`, `app/core/templatetags/nav_extras.py:91`, `app/templates/folha/index.html:52`, `app/templates/core/_posicao_volta.html:80`, `app/templates/core/_posicao_volta.html:98`, `app/core/respostas.py:32`, `app/core/respostas.py:80`, `app/core/templatetags/nav_extras.py:42`, `app/holerite/views.py:1350` |
| `destinos_permitidos` | `ver_holerite` monta e consulta o mapa local. O sentido é **caminho autorizado para o perfil**. A forma da resposta, como a busca parcial, fica fora dessa decisão. `app/holerite/views.py:1340`, `app/holerite/views.py:1351`, `app/holerite/views.py:1136` |

## Holerite por origem e perfil

- **Meus** abre o visualizador e recebe a volta padrão do titular. **Busca inteira** recebe a própria URL. **Busca parcial** e **célula** abrem a partir da matriz e pedem a URL da página pai. O template legado `lista_dp.html` também declara o link, mas a rota DP da cópia renderiza `matriz_dp.html`. O teste do legado renderiza o template à mão. Os três caminhos do mapa cobrem as páginas inteiras localizadas, com o excesso de aceitar a variante parcial da busca. `app/templates/holerite/meus.html:22`, `app/templates/holerite/_busca_resultado.html:7`, `app/templates/holerite/_celula_lista.html:11`, `app/templates/holerite/_celula_lista.html:148`, `app/templates/holerite/matriz_dp.html:29`, `app/templates/holerite/lista_dp.html:67`, `app/holerite/views.py:95`, `app/core/tests/test_setas_voltar_origem.py:366`
- **Titular sem `ver_folha`** recebe Meus. **Gestor sem cadastro próprio e com `ver_folha`** pode receber matriz ou busca e cai na matriz quando a origem é recusada. **Usuário vinculado com `ver_folha`** pode abrir as três páginas. Na falta de origem aceita, recebe Meus para documento próprio e matriz para documento alheio. **Usuário sem `ver_folha` e sem titularidade** recebe 404 antes de haver seta. O teste de app usa sessão simulada e injeta manualmente o contexto de volta com `app=1`. Clique em aparelho [nao verificado]. `app/holerite/views.py:51`, `app/holerite/views.py:1110`, `app/holerite/views.py:1218`, `app/holerite/views.py:1236`, `app/holerite/views.py:1338`, `app/core/tests/test_setas_voltar_origem.py:414`, `app/core/tests/test_setas_voltar_origem.py:432`

## Provas e classes de reprovação

| Testes | O que a prova sustenta | [nao verificado]
|---|---|
| GET vazio, retorno/reabertura e entradas inválidas | As asserções distinguem competência efetiva, query da ida e query da volta. O x_9 acusa os grupos `m01`–`m06` nos ramos compatíveis. Só E e E com mês solto aparecem em `s7_01`. A remoção da origem crua também aparece em `s7_03`. Empresa inválida com par válido aparece em `m05` e `m06`. `app/core/tests/test_setas_voltar_origem.py:130`, `app/core/tests/test_setas_voltar_origem.py:150`, `app/core/tests/test_setas_voltar_origem.py:171`, `app/core/tests/test_setas_voltar_origem.py:201` |
| Seletores no Chromium | A sonda executa `change`/`click`, cancela HTMX e captura o endereço. O caso de limpar E vindo da URL segue esse endereço via cliente Django e exige janeiro e origem limpa. O x_9 acusa esse teste em `s7_01` e `s7_02`. A causa exata de `m11_js_null` fica [nao verificado]. `app/core/tests/test_setas_voltar_origem.py:217`, `app/core/tests/test_setas_voltar_origem.py:247`, `app/core/tests/test_setas_voltar_origem.py:266` |
| Holerite por perfil | O teste novo segue a seta, exige matriz e confere `comp`, `modo` e `q`. O x_9 registra falhas desse teste e do titular sem permissão em `s7_04`, compatíveis com retirar a restrição. Os testes de busca e célula conferem o `href` da seta. `app/core/tests/test_setas_voltar_origem.py:350`, `app/core/tests/test_setas_voltar_origem.py:373`, `app/core/tests/test_setas_voltar_origem.py:396`, `app/core/tests/test_setas_voltar_origem.py:414` |
| Histórico, Inteligência, Retrato, Prévia, Raio-X, Exportar e selos | Há asserções de destino, recorte e template. O selo de includes planta um literal ausente e o leitor PDF planta `_blank` num `href` condicional. O x_9 da s7 não demonstra um RED isolado para cada um desses testes. Patches dos mutantes, linha exata de cada falha, RED direto na main e vínculo do verde de 3.445 testes ao hash [nao verificado]. `app/core/tests/test_setas_voltar_origem.py:48`, `app/core/tests/test_setas_voltar_origem.py:277`, `app/core/tests/test_setas_voltar_origem.py:297`, `app/folha/tests/test_volta_do_fechamento.py:158`, `app/folha/tests/test_volta_do_fechamento.py:191`, `app/folha/tests/test_volta_do_fechamento.py:245`, `app/holerite/tests/test_selo_ha_download_attachment.py:76` |

**Mutantes faltantes na prova apresentada.** Manter E depois de limpar o seletor com JS desligado, preencher e submeter um par híbrido no formulário do TXT, aceitar `partial=1` vindo de `filtros`, duplicar uma chave mantendo o valor esperado por último e plantar `_blank` só na célula real. `app/templates/folha/index.html:26`, `app/templates/folha/index.html:107`, `app/holerite/views.py:1136`, `app/core/tests/test_setas_voltar_origem.py:111`, `app/holerite/tests/test_selo_ha_download_attachment.py:144`

**Juiz e leis.** O juiz de URL continua sendo `destino_volta`. `juizes.py` desloca a âncora do pendente, e a lista do Holerite acrescenta a decisão local de tela/perfil. A derivação paralela está no envelope da Folha, com a divergência concreta do bloqueio 1 sob L2. O relógio é lido no helper de contexto HTTP, uma vez por GET. O juiz da janela recebe a data da view do Fechamento. O problema do bloqueio 2 é o consumo do valor civil para completar um recorte de TXT. O Retrato reutiliza a query existente conforme L6, e os links de PDF tocados usam o partial de L9. `app/core/juizes.py:764`, `app/core/juizes.py:837`, `app/templates/folha/index.html:52`, `app/docs/LEIS-UI.md:23`, `app/folha/views.py:92`, `app/ponto/views.py:1121`, `app/docs/PLANO-PADROES.md:101`, `app/folha/views_retrato.py:321`, `app/docs/LEIS-UI.md:68`, `app/templates/core/_btn_pdf.html:35`

## FILA

1. **Pai sem `Referer`.** Prévia e Raio-X caem na Folha com seleção. Busca parcial e célula caem na matriz. O teste da Prévia confirma a queda mesmo com `HX-Current-URL`. Ocorrência em produção [nao verificado]. `app/core/respostas.py:82`, `app/folha/tests/test_volta_do_fechamento.py:180`, `app/folha/tests/test_volta_do_fechamento.py:191`, `app/templates/holerite/_busca_resultado.html:9`
2. **Envelope em dois escritores.** A tag e o JS implementam a mesclagem. O teste converte `parse_qsl` em `dict` e deixa passar duplicatas com o valor esperado por último. `app/core/templatetags/nav_extras.py:73`, `app/templates/folha/index.html:52`, `app/core/tests/test_setas_voltar_origem.py:111`
3. **Filtrar no Fechamento descarta a origem.** O formulário GET envia mês, ano e empresa. As setas de competência preservam o envelope. `app/templates/ponto/fechamento.html:35`, `app/templates/ponto/fechamento.html:48`
4. **Exportação legada.** Uma prévia antiga ainda pode postar seus próprios valores. Gerar TXT na Folha e Exportar no Fechamento aparecem para quem só consulta, embora a ação exija `editar_folha`, caso de L4. Exportar volta para Rubricas e seu link para Histórico fica fora do bloco de conteúdo. `app/folha/views.py:123`, `app/folha/views.py:435`, `app/templates/folha/index.html:151`, `app/templates/ponto/fechamento.html:86`, `app/templates/folha/exportar.html:6`, `app/templates/folha/exportar.html:58`, `app/docs/LEIS-UI.md:39`
5. **Inteligência.** A ida do alerta e da tabela passou a carregar a origem. Seguem a interpolação de células em HTML, o fim de período montado com `hoje` e a permissão separada do Detalhe. `app/templates/inteligencia/index.html:62`, `app/templates/inteligencia/index.html:255`, `app/templates/inteligencia/index.html:315`, `app/inteligencia/views.py:28`, `app/colaboradores/views.py:502`
6. **Estado e apresentação do Holerite.** A matriz restaura parâmetros da URL, mas resultados de busca e drawer dependem do fragmento. Meus ainda abre com link próprio e emoji, e a Folha conserva o emoji do Raio-X, casos legados de L9/L10. `app/templates/holerite/matriz_dp.html:28`, `app/holerite/views.py:428`, `app/templates/holerite/meus.html:22`, `app/templates/folha/index.html:28`, `app/docs/LEIS-UI.md:95`, `app/docs/LEIS-UI.md:120`
7. **Alcance dos selos antigos.** O O48 afrouxou a busca fora da barra ao passar da rota para o rótulo literal. Para o link reconhecido, o teste segue o endereço renderizado e confere a rota. O smoke exige query, presença e medida da barra. O selo `_blank` ganhou leitura do partial compartilhado, mas ainda enumera Meus e a lista legada. `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:63`, `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:218`, `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:344`, `app/folha/tests/test_retrato_folha_smoke_chromium.py:198`, `app/folha/tests/test_retrato_folha_smoke_chromium.py:383`, `app/holerite/tests/test_selo_ha_download_attachment.py:144`
8. **Padrão civil e relógio na borda.** A pré-seleção civil para GET vazio continua como pendente K8. Agora o endereço do pendente aponta para o helper compartilhado por duas views. Esse helper ainda lê `now()` por dentro, embora haja uma única leitura por requisição. `app/core/juizes.py:837`, `app/folha/views.py:87`, `app/folha/views.py:117`, `app/folha/views.py:461`, `app/docs/PLANO-PADROES.md:101`

## 17/12 12:52 · sessao eeb71a83f184 · A4-HISTORICO-UMA-ESPERA · construtor · origem=Code

RESUMO: verde | proximo: Code rodar a suíte e o RED-CERTO, depois verificação Opus | onde: app/ponto/services/dia_decidido.py:264

`PENDENTE` sem espera agora levanta `ValueError('PENDENTE exige a espera do pedido aberto')`. O caso novo substitui a asserção que sustentava a frase padrão. `app/ponto/services/dia_decidido.py:264`, `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:62`

**Censo AST.** Quatro chamadas de produção, todas em `app/ponto/services/dia_decidido.py`.

- `do_dia` passa `PENDENTE` com a espera de `ESPERA[status]`. `app/ponto/services/dia_decidido.py:476`
- A chamada final de `do_dia` pode passar `FOLGA`, `FERIADO`, `SEM_TURNO_PAREADO` ou `EM_ABERTO`. Os ramos anteriores tratam trabalho, cobertura e decisão. `app/ponto/services/dia_decidido.py:398`, `app/ponto/services/dia_decidido.py:481`, `app/ponto/services/dia_decidido.py:494`
- `rotulo_de` pode passar `REJEITADO`, `DESCONTADO`, `SUPRIMIDO` ou `ABONADO`, via `veredito_de`. `app/ponto/services/dia_decidido.py:512`, `app/ponto/services/dia_decidido.py:535`, `app/ponto/services/dia_decidido.py:555`
- `linha_do_tempo` passa `PENDENTE` para pedidos abertos e fornece a espera do mapa ou do status exibido. Para os demais estados, o lançamento e o cartão usam `veredito_de`. `app/ponto/services/dia_decidido.py:498`, `app/ponto/services/dia_decidido.py:571`, `app/ponto/services/dia_decidido.py:669`

**RED e execução local.** Com o serviço da base, o caso novo foi a única falha entre 12 testes. A chamada devolveu `Atestado aguardando decisao` e a asserção acusou `ValueError not raised`. Com a cura, os 12 testes passaram em `unittest`, com dublês em memória porque `django.test` não estava disponível no Python local. Suíte Django e certificação [nao verificado]. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:62`

### Diff da cura

```diff
diff --git a/app/ponto/services/dia_decidido.py b/app/ponto/services/dia_decidido.py
index 54dadc42a..3ec8a66dc 100644
--- a/app/ponto/services/dia_decidido.py
+++ b/app/ponto/services/dia_decidido.py
@@ -261,11 +261,9 @@ def palavra_do_dia(veredito, *, tipo=None, minutos=0, sem_anexo=False,
         # Nao e o efeito que o lancamento TERA se for aprovado: `cobertura_ausencia_periodo(para='folha')`
         # nao ve `aguardando_decisao`, entao o dia ficava MUDO -- medido no col42 em 20/08: declaracao
         # aguardando decisao, `palavra=''`, e a Obs do cartao sem uma letra sobre ela.
-        # `do_dia` e `linha_do_tempo` passam a espera de `ESPERA`. A linha do tempo usa
-        # `get_status_display` para estado aberto fora do mapa. Aqui se junta o nome do tipo à espera.
-        # Uma chamada direta sem `espera` recebe a frase padrão.
+        # PENDENTE exige a espera do estado para dizer de quem e a proxima acao.
         if espera is None:
-            return '%s aguardando decisao' % nome
+            raise ValueError('PENDENTE exige a espera do pedido aberto')
         return '%s %s' % (nome, espera)
     # PARCIAL DIZ QUANTO (O8): o ramo do DESCONTO ja imprimia `(desconta 12h)` e o do ABONO calava os
     # minutos -- "Declaracao (abonado)" num dia de 4h30 abonadas e meia informacao, e a ordem pede
diff --git a/app/ponto/tests/test_a4_palavra_espera_da_ausencia.py b/app/ponto/tests/test_a4_palavra_espera_da_ausencia.py
index 9ccfe8bcb..9382f5ec9 100644
--- a/app/ponto/tests/test_a4_palavra_espera_da_ausencia.py
+++ b/app/ponto/tests/test_a4_palavra_espera_da_ausencia.py
@@ -59,6 +59,10 @@ class PalavraDizDeQuemEAEsperaTest(SimpleTestCase):
         self.assertEqual('Declaração aguardando documento',
                          palavra_do_dia(PENDENTE, tipo='declaracao', espera='aguardando documento'))
 
+    def test_RED_pendente_sem_espera_levanta(self):
+        with self.assertRaisesRegex(ValueError, 'PENDENTE exige a espera'):
+            palavra_do_dia(PENDENTE, tipo='atestado')
+
 
 class LinhaDoTempoDizDeQuemEAEsperaTest(SimpleTestCase):
     NOMES = {
@@ -143,7 +147,6 @@ class LinhaDoTempoDizDeQuemEAEsperaTest(SimpleTestCase):
             linha, = self._linhas(a)
         self.assertEqual('Atestado Espera exibida no cadastro', linha['rotulo'])
         a.get_status_display.assert_called_once_with()
-        self.assertEqual('Atestado aguardando decisao', palavra_do_dia(PENDENTE, tipo='atestado'))
 
     def test_MORDE_historico_espera_so_nos_abertos_da_mesma_consulta(self):
         lancamentos = (
```

### Mutantes sobre a cura

**1. Restaurar a frase padrão.** Devolveu `Atestado aguardando decisao`. O caso novo falhou com `ValueError not raised`. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:63`

```diff
diff --git a/app/ponto/services/dia_decidido.py b/app/ponto/services/dia_decidido.py
--- a/app/ponto/services/dia_decidido.py
+++ b/app/ponto/services/dia_decidido.py
@@ -261,9 +261,9 @@
         # Nao e o efeito que o lancamento TERA se for aprovado: `cobertura_ausencia_periodo(para='folha')`
         # nao ve `aguardando_decisao`, entao o dia ficava MUDO -- medido no col42 em 20/08: declaracao
         # aguardando decisao, `palavra=''`, e a Obs do cartao sem uma letra sobre ela.
-        # PENDENTE exige a espera do estado para dizer de quem e a proxima acao.
+        # Uma chamada direta sem `espera` recebe a frase padrão.
         if espera is None:
-            raise ValueError('PENDENTE exige a espera do pedido aberto')
+            return '%s aguardando decisao' % nome
         return '%s %s' % (nome, espera)
     # PARCIAL DIZ QUANTO (O8): o ramo do DESCONTO ja imprimia `(desconta 12h)` e o do ABONO calava os
     # minutos -- "Declaracao (abonado)" num dia de 4h30 abonadas e meia informacao, e a ordem pede
```

**2. Remover o `ValueError`.** Devolveu `Atestado None`. O caso novo falhou com `ValueError not raised`. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:63`

```diff
diff --git a/app/ponto/services/dia_decidido.py b/app/ponto/services/dia_decidido.py
--- a/app/ponto/services/dia_decidido.py
+++ b/app/ponto/services/dia_decidido.py
@@ -261,9 +261,6 @@
         # Nao e o efeito que o lancamento TERA se for aprovado: `cobertura_ausencia_periodo(para='folha')`
         # nao ve `aguardando_decisao`, entao o dia ficava MUDO -- medido no col42 em 20/08: declaracao
         # aguardando decisao, `palavra=''`, e a Obs do cartao sem uma letra sobre ela.
-        # PENDENTE exige a espera do estado para dizer de quem e a proxima acao.
-        if espera is None:
-            raise ValueError('PENDENTE exige a espera do pedido aberto')
         return '%s %s' % (nome, espera)
     # PARCIAL DIZ QUANTO (O8): o ramo do DESCONTO ja imprimia `(desconta 12h)` e o do ABONO calava os
     # minutos -- "Declaracao (abonado)" num dia de 4h30 abonadas e meia informacao, e a ordem pede
```

**3. Omitir `espera` em `linha_do_tempo`.** O teste do histórico com a espera fora do mapa terminou em `ERROR` pelo `ValueError` do compositor. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:147`, `app/ponto/services/dia_decidido.py:266`

```diff
diff --git a/app/ponto/services/dia_decidido.py b/app/ponto/services/dia_decidido.py
--- a/app/ponto/services/dia_decidido.py
+++ b/app/ponto/services/dia_decidido.py
@@ -670,8 +670,7 @@
         if v != cartao['veredito']:
             # ainda em espera: a palavra diz o TIPO e o estado, nunca o efeito que ele teria
             cartao = dict(cartao, veredito=v, cor=CORES[v],
-                          rotulo=palavra_do_dia(v, tipo=a.tipo,
-                                                espera=ESPERA.get(a.status, a.get_status_display())))
+                          rotulo=palavra_do_dia(v, tipo=a.tipo))
         fim = a.data_fim or a.data
         out.append(dict(
             cartao,
```

## 17/12 12:48 · sessao c52a7f7321e5 · REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e pelo verificador | onde: app/ponto/tests/test_s3_leitor_nao_chama_motor.py:51

Retirei o Esmeril de `FORA_PORQUE_NAO_LEEM_DINHEIRO` e registrei a saída em 17/12. O Esmeril e o fechamento da folha apuram por `apurar_por_fatia`. [test_s3_leitor_nao_chama_motor.py:51](/home/ronald/wt-codex-regua-do-periodo-vem-da-escala-de-hoje-124627/app/ponto/tests/test_s3_leitor_nao_chama_motor.py:51) · [esmeril_espelho.py:213](/home/ronald/wt-codex-regua-do-periodo-vem-da-escala-de-hoje-124627/app/ponto/services/esmeril_espelho.py:213) · [fechamento.py:965](/home/ronald/wt-codex-regua-do-periodo-vem-da-escala-de-hoje-124627/app/ponto/services/fechamento.py:965)

**RED → verde → mutante.** Na base, `test_MORDE_a_lista_SO_ENCOLHE` falhou citando apenas `ponto/services/esmeril_espelho.py`, como no anexo x_2. Com a cura, passaram os quatro casos do selo. O mutante passou em `git apply --check` e, ao recolocar apenas a entrada no censo em memória, reproduziu a mesma falha. Rodei os casos sem banco, usando `unittest.TestCase` no lugar de `django.test.SimpleTestCase`, indisponível no Python local. Suíte Django completa [nao verificado]. [test_s3_leitor_nao_chama_motor.py:270](/home/ronald/wt-codex-regua-do-periodo-vem-da-escala-de-hoje-124627/app/ponto/tests/test_s3_leitor_nao_chama_motor.py:270)

**Outro selo encontrado.** `PEDEM_AO_JUIZ` inclui `assinaturas_do_colab` entre os leitores que entregam a régua ao motor. O Esmeril ainda chama `get_motor_cct` dentro de `montar_motor`. Execução desse selo [nao verificado]. [test_regua_do_periodo_vem_da_janela.py:211](/home/ronald/wt-codex-regua-do-periodo-vem-da-escala-de-hoje-124627/app/ponto/tests/test_regua_do_periodo_vem_da_janela.py:211) · [esmeril_espelho.py:206](/home/ronald/wt-codex-regua-do-periodo-vem-da-escala-de-hoje-124627/app/ponto/services/esmeril_espelho.py:206)

**Diff da cura**

```diff
diff --git a/app/ponto/tests/test_s3_leitor_nao_chama_motor.py b/app/ponto/tests/test_s3_leitor_nao_chama_motor.py
--- a/app/ponto/tests/test_s3_leitor_nao_chama_motor.py
+++ b/app/ponto/tests/test_s3_leitor_nao_chama_motor.py
@@ -48,6 +48,7 @@ DONOS = (
 # 29/09 01:xx (**2**, a troca do `colaboradores/services/calendario.py`). Dois dos sitios
 # (`ponto/selecao_periodo.py` e `ponto/services/esmeril_espelho.py`) o meu `grep` NAO tinha visto e a AST viu,
 # que e por que a varredura e por AST: censo de leitor por texto deixa leitor de fora.
+# Em 17/12, `ponto/services/esmeril_espelho.py` sai do censo porque apura por `apurar_por_fatia`, o mesmo caminho da folha.
 #
 # A COBERTURA DO FALLBACK E MEDIDA, E A MEDICAO TEM DATA: em 30/09 17:2x, **530 de 530** ativos com
 # fechamento nas duas competencias -- o fallback nao alcancava ninguem. Isso NAO esta no nome de proposito:
@@ -106,11 +107,6 @@ FORA_PORQUE_NAO_LEEM_DINHEIRO = {
     # progresso, seria CRIAR o selo vazio -- contador que le o `DiaPago` nos dois lados compara a lavratura
     # consigo mesma. Necessario, nao permitido.
     'folha/porta_export.py': 'porta_export.py:44 -- le o espelho para comparar com o DiaPago',
-    # VIGIA de anomalia: A1 le `p.minutos_saida_antecipada > 180` / `p.minutos_atraso > 180` como MAGNITUDE de
-    # deslocamento, para achar cadastro errado. `DiaPago.horas_atraso` e POS-credito-parcial
-    # (`dia_pago.lavrar`: `max((m or 0) - usa, 0)`), entao ler dali MASCARARIA a anomalia que ele existe para
-    # ver. Vigia que le o numero pago para de ser vigia.
-    'ponto/services/esmeril_espelho.py': 'esmeril_espelho.py:121 -- magnitude de deslocamento, nao pagamento',
     # JA LE O GRAVADO: o dinheiro dele e `resumo['total_trabalhadas']`, que
     # `relatorios/cartao_pela_celula.py:167` SOBRESCREVE com `totais_da_folha` (e rotula "sem apuracao ainda"
     # quando nao ha fechamento). Ele nao recalcula -- le a folha. O espelho entra por geometria e pelo rotulo.
```

**Mutante para aplicar sobre a cura**

```diff
diff --git a/app/ponto/tests/test_s3_leitor_nao_chama_motor.py b/app/ponto/tests/test_s3_leitor_nao_chama_motor.py
--- a/app/ponto/tests/test_s3_leitor_nao_chama_motor.py
+++ b/app/ponto/tests/test_s3_leitor_nao_chama_motor.py
@@ -107,6 +107,7 @@
     # progresso, seria CRIAR o selo vazio -- contador que le o `DiaPago` nos dois lados compara a lavratura
     # consigo mesma. Necessario, nao permitido.
     'folha/porta_export.py': 'porta_export.py:44 -- le o espelho para comparar com o DiaPago',
+    'ponto/services/esmeril_espelho.py': 'esmeril_espelho.py:121 -- magnitude de deslocamento, nao pagamento',
     # JA LE O GRAVADO: o dinheiro dele e `resumo['total_trabalhadas']`, que
     # `relatorios/cartao_pela_celula.py:167` SOBRESCREVE com `totais_da_folha` (e rotula "sem apuracao ainda"
     # quando nao ha fechamento). Ele nao recalcula -- le a folha. O espelho entra por geometria e pelo rotulo.
```

## 17/12 12:40 · sessao 14113901d41d · CAL-RODAPE-E-PDF-SEM-CERTIDAO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte e os cinco mutantes com Django, ReportLab e pypdf | onde: app/relatorios/tests/test_furos_pdf_vocabulario.py:7

A única chamada de produção do gerador está na exportação da Auditoria de espelhos. A view agora passa o estado e o `status_rotulo` do mesmo dia, sem consulta adicional. O PDF imprime os pares distintos na ordem do vocabulário e, dentro de cada estado, na ordem do texto. Cada item usa o rótulo inteiro e as cores do estado. `app/relatorios/views.py:1611` · `app/relatorios/views.py:1628` · `app/relatorios/furos_pdf.py:89` · `app/relatorios/furos_pdf.py:105`

Pelo contrato da porta, cada dia retornado tem rótulo. Os ramos do D4 fornecem a frase do caso ou do vocabulário, inclusive quando a lavra tem rótulo vazio. A grade publica esse valor como `status_rotulo` e a view lê a chave diretamente. Dados fora desse contrato em produção [nao verificado]. `app/ponto/status_dia.py:195` · `app/ponto/status_dia.py:287` · `app/colaboradores/services/calendario.py:842` · `app/relatorios/views.py:1613`

Na execução em memória, com Django e a renderização simulados, a base produziu as três frases genéricas do laudo. A candidata entregou os rótulos esperados e os cinco mutantes falharam nas regras correspondentes. Os três arquivos compilaram e os cinco blocos passaram em `git apply --check`. A suíte real parou na importação de `django.test`. A renderização, as cores no PDF, a paginação e o RED da suíte real na base e nos mutantes ficam [nao verificado]. O teste da view fixa a data e simula o dataset, exercitando o encaminhamento dos rótulos ao gerador. `app/relatorios/tests/test_furos_pdf_vocabulario.py:7` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:92` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:106` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:126`

## Diff da cura e dos testes [nao verificado]

```diff
diff --git a/app/relatorios/furos_pdf.py b/app/relatorios/furos_pdf.py
index 143567539..a2dc0febb 100644
--- a/app/relatorios/furos_pdf.py
+++ b/app/relatorios/furos_pdf.py
@@ -1,2 +1,3 @@
 """PDF do mapa de furos — 4 mini-calendarios por A4 (grid 2x2)."""
+from collections import defaultdict
 from io import BytesIO
@@ -11,3 +12,3 @@ from reportlab.lib.styles import ParagraphStyle
 
-from ponto.status_dia import ROTULO_STATUS
+from ponto.status_dia import STATUS_DO_DIA
 
@@ -58,5 +59,6 @@ def _card_flow(card, data_ini, data_fim):
                 continue
-            d, estado, dom = cel
+            d, estado_rotulo, dom = cel
             row.append(str(d.day))
-            if estado:
+            if estado_rotulo:
+                estado, _ = estado_rotulo
                 estilos.append(('BACKGROUND', (ci, si), (ci, si), _C.get(estado, _FB_BG)))
@@ -86,6 +88,10 @@ def gerar_pdf_furos_bytes(cards, empresa, data_ini, data_fim):
         empresa.razao_social, data_ini.strftime('%d/%m/%Y'), data_fim.strftime('%d/%m/%Y')), st_h)]
-    estados = set()
+    rotulos = defaultdict(set)
     celulas, linha = [], []
     for card in cards:
-        estados.update(cel[1] for semana in card['semanas'] for cel in semana if cel and cel[0])
+        for semana in card['semanas']:
+            for cel in semana:
+                if cel and cel[0] and cel[1]:
+                    estado, rotulo = cel[1]
+                    rotulos[estado].add(rotulo)
         linha.append(_card_flow(card, data_ini, data_fim))
@@ -98,7 +104,6 @@ def gerar_pdf_furos_bytes(cards, empresa, data_ini, data_fim):
     legenda = []
-    for estado, rotulo in ROTULO_STATUS.items():
-        if estado in estados:
-            curto = rotulo.partition(' — ')[0].partition(': ')[0]
+    for estado in STATUS_DO_DIA:
+        for rotulo in sorted(rotulos.get(estado, ())):
             fundo, texto = _C.get(estado, _FB_BG), _T.get(estado, _FB_TX)
-            legenda.append(f'<span backColor="{fundo.hexval()}" color="{texto.hexval()}">{escape(curto)}</span>')
+            legenda.append(f'<span backColor="{fundo.hexval()}" color="{texto.hexval()}">{escape(rotulo)}</span>')
     if legenda:
diff --git a/app/relatorios/tests/test_furos_pdf_vocabulario.py b/app/relatorios/tests/test_furos_pdf_vocabulario.py
index 79aa1aef7..d66add142 100644
--- a/app/relatorios/tests/test_furos_pdf_vocabulario.py
+++ b/app/relatorios/tests/test_furos_pdf_vocabulario.py
@@ -1,2 +1,2 @@
-from datetime import date, timedelta
+from datetime import date, datetime, timedelta, timezone
 from io import BytesIO
@@ -6,2 +6,3 @@ from unittest.mock import patch
 
+from django.test import RequestFactory, SimpleTestCase
 from pypdf import PdfReader
@@ -9,3 +10,5 @@ from reportlab.lib.units import mm
 
-from ponto.status_dia import ROTULO_STATUS, STATUS_DO_DIA
+from ponto.status_dia import (
+    ROTULO_EM_ANDAMENTO, ROTULO_EM_CURSO, ROTULO_ISENTO, ROTULO_STATUS, STATUS_DO_DIA,
+)
 from relatorios.furos_pdf import _C, _T, gerar_pdf_furos_bytes
@@ -15,21 +18,42 @@ _INICIO = date(2026, 9, 7)
 _FIM = _INICIO + timedelta(days=6)
+_EMPRESA = SimpleNamespace(razao_social='Empresa teste') [nao verificado]
 
 
-def _pagina(*cartoes):
+def _cartao(indice):
+    return {
+        'colab': SimpleNamespace(nome=f'col{indice:02}', matricula_hasner=None, posto_id=None),
+        'telefone': None,
+        'nfuro': 0,
+        'furos': [],
+    }
+
+
+def _pdf(*cartoes):
     cards = [
-        {
-            'colab': SimpleNamespace(nome=f'col{indice:02}', matricula_hasner=None, posto_id=None),
-            'telefone': None,
-            'semanas': [[
-                (_INICIO + timedelta(days=dia), estado, dia == 6)
-                for dia, estado in enumerate(estados)
-            ] + [None] * (7 - len(estados))],
-            'nfuro': 0,
-            'furos': [],
-        }
-        for indice, estados in enumerate(cartoes, start=1)
+        dict(_cartao(indice), semanas=[[
+            (_INICIO + timedelta(days=dia), par, dia == 6)
+            for dia, par in enumerate(pares)
+        ] + [None] * (7 - len(pares))])
+        for indice, pares in enumerate(cartoes, start=1)
     ]
-    empresa = SimpleNamespace(razao_social='Empresa teste') [nao verificado]
-    pdf = gerar_pdf_furos_bytes(cards, empresa, _INICIO, _FIM)
-    return PdfReader(BytesIO(pdf)).pages[0]
+    return PdfReader(BytesIO(gerar_pdf_furos_bytes(cards, _EMPRESA, _INICIO, _FIM)))
+
+
+def _itens_da_legenda(pagina):
+    topo = ' '.join(pagina.extract_text().split()).partition('col01')[0]
+    itens = topo.partition('Legenda ·')[2]
+    return [item.strip() for item in itens.split('·')] if itens else []
+
+
+def _operacoes_com_cor(pagina):
+    # rg define a cor de preenchimento usada pelo retângulo (re) e pelo texto (Tj).
+    cores = ['000000']
+    for valores, operador in pagina.get_contents().operations:
+        if operador == b'q':
+            cores.append(cores[-1])
+        elif operador == b'Q':
+            cores.pop()
+        elif operador == b'rg':
+            cores[-1] = ''.join(f'{round(float(canal) * 255):02x}' for canal in valores)
+        yield valores, operador, cores[-1]
 
@@ -43,17 +67,10 @@ class FurosPdfVocabularioTest(TestCase):
     def test_pdf_pinta_fundo_e_numero_dos_dias_com_as_cores_da_grade(self):
-        pagina = _pagina(('ausencia', 'sem_certidao', 'sem_dados', 'escala_suspeita', 'previsto'))
-        # No PDF, rg define a cor de preenchimento usada pelo retângulo (re) e pelo texto (Tj).
+        estados = ('ausencia', 'sem_certidao', 'sem_dados', 'escala_suspeita', 'previsto')
+        pagina = _pdf([(estado, ROTULO_STATUS[estado]) for estado in estados]).pages[0]
         fundos, numeros = [], {}
-        cores = ['000000']
-        for valores, operador in pagina.get_contents().operations:
-            if operador == b'q':
-                cores.append(cores[-1])
-            elif operador == b'Q':
-                cores.pop()
-            elif operador == b'rg':
-                cores[-1] = ''.join(f'{round(float(canal) * 255):02x}' for canal in valores)
-            elif operador == b're' and abs(float(valores[2]) - 11.5 * mm) < 0.001:
-                fundos.append(cores[-1])
+        for valores, operador, cor in _operacoes_com_cor(pagina):
+            if operador == b're' and abs(float(valores[2]) - 11.5 * mm) < 0.001:
+                fundos.append(cor)
             elif operador == b'Tj' and str(valores[0]) in {'7', '8', '9', '10', '11'}:
-                numeros[str(valores[0])] = cores[-1]
+                numeros[str(valores[0])] = cor
 
@@ -64,15 +81,75 @@ class FurosPdfVocabularioTest(TestCase):
 
-    def test_legenda_reune_so_os_estados_presentes_no_topo(self):
-        pagina = _pagina(('ausencia', 'ausencia', 'sem_dados', None), ('sem_certidao',))
-        topo, primeiro_cartao, _ = ' '.join(pagina.extract_text().split()).partition('col01')
-        self.assertTrue(primeiro_cartao)
-        _, legenda, itens = topo.partition('Legenda ·')
-        self.assertTrue(legenda)
-        self.assertCountEqual([item.strip() for item in itens.split('·')], [
-            'Ausencia registrada', 'Situacao do dia nao certificada', 'Sem dados',
+    def test_legenda_reune_so_os_pares_presentes_no_topo_em_ordem(self):
+        ausencia = ('ausencia', 'Revisão & registro — dia: completo')
+        outra_ausencia = ('ausencia', 'Abono parcial')
+        sem_dados = ('sem_dados', ROTULO_STATUS['sem_dados'])
+        pagina = _pdf((sem_dados, ausencia, None), (outra_ausencia, ausencia)).pages[0]
+        self.assertIn('col01', pagina.extract_text())
+        self.assertEqual(_itens_da_legenda(pagina), [
+            outra_ausencia[1], ausencia[1], sem_dados[1],
         ])
 
-    def test_legenda_le_a_versao_atual_do_rotulo_do_dono(self):
-        with patch.dict(ROTULO_STATUS, {'ausencia': 'Rótulo de teste & revisão — explicação'}): [nao verificado]
-            texto = _pagina(('ausencia',)).extract_text()
-        self.assertIn('Rótulo de teste & revisão', texto) [nao verificado]
+    def test_legenda_pinta_fundo_e_texto_dos_dois_rotulos_do_mesmo_estado(self):
+        rotulos = ('Abono integral', 'Abono parcial')
+        pagina = _pdf([('ausencia', rotulo) for rotulo in rotulos]).pages[0]
+        fundos, textos = [], {}
+        for valores, operador, cor in _operacoes_com_cor(pagina):
+            if operador == b'Tj' and str(valores[0]) == 'col01':
+                break
+            if operador == b're':
+                fundos.append(cor)
+            elif operador == b'Tj' and str(valores[0]).strip() in rotulos:
+                textos[str(valores[0]).strip()] = cor
+        self.assertEqual(textos, dict.fromkeys(rotulos, '6d28d9'))
+        self.assertEqual(fundos, ['f3e8ff', 'f3e8ff'])
+
+    def test_pdf_cabe_em_uma_pagina_sem_cartoes_e_com_os_11_estados(self):
+        vazio = _pdf()
+        self.assertEqual(len(vazio.pages), 1)
+        texto = vazio.pages[0].extract_text()
+        self.assertIn('Auditoria de espelhos', texto)
+        self.assertNotIn('Legenda', texto)
+
+        pares = [
+            (estado, ROTULO_ISENTO if estado == 'ok' else rotulo)
+            for estado, rotulo in ROTULO_STATUS.items()
+        ]
+        self.assertEqual(len(pares), 11)
+        completo = _pdf(pares[:7], pares[7:])
+        self.assertEqual(len(completo.pages), 1)
+        pagina = completo.pages[0]
+        self.assertEqual(_itens_da_legenda(pagina), [rotulo for _, rotulo in pares])
+        self.assertIn('col02', pagina.extract_text())
+
+
+class FurosPdfViewTest(SimpleTestCase):
+    def test_view_exporta_os_rotulos_dos_tres_dias_do_calendario(self):
+        from colaboradores.models import Colaborador, Empresa
+        from relatorios.views import furos_espelho
+
+        pares = [('ok', ROTULO_ISENTO), ('aberto', ROTULO_EM_ANDAMENTO), ('previsto', ROTULO_EM_CURSO)]
+        card = dict(_cartao(1), cal={'dias': [
+            {'data': _INICIO + timedelta(days=i), 'status': estado, 'status_rotulo': rotulo}
+            for i, (estado, rotulo) in enumerate(pares)
+        ]})
+        request = RequestFactory().get('/relatorios/furos/', {
+            'empresa_id': '1', 'formato': 'pdf', 'todos': '1',
+            'data_ini': _INICIO.isoformat(), 'data_fim': _FIM.isoformat(),
+        })
+        request.user = SimpleNamespace(is_staff=True, is_authenticated=True)
+        agora = datetime(2026, 9, 9, 9, tzinfo=timezone.utc)
+        with (
+            patch('django.utils.timezone.now', return_value=agora),
+            patch.object(Empresa.objects, 'filter') as empresas,
+            patch.object(Colaborador.objects, 'filter') as colaboradores,
+            patch('colaboradores.queries.empresas_visiveis', return_value=[_EMPRESA]),
+            patch('relatorios.furos.dataset_furos', return_value=[card]),
+            patch('relatorios.furos.escalas_em_limbo', return_value=[]),
+        ):
+            empresas.return_value.first.return_value = _EMPRESA
+            colaboradores.return_value.count.return_value = 1
+            resposta = furos_espelho(request)
+
+        self.assertEqual(resposta['Content-Type'], 'application/pdf')
+        pagina = PdfReader(BytesIO(resposta.content)).pages[0]
+        self.assertEqual(_itens_da_legenda(pagina), [rotulo for _, rotulo in pares])
diff --git a/app/relatorios/views.py b/app/relatorios/views.py
index c7148f9f7..dcb3500d8 100644
--- a/app/relatorios/views.py
+++ b/app/relatorios/views.py
@@ -1611,5 +1611,5 @@ def furos_espelho(request):
     for card in cards:
-        # UI unica: o mapa do PDF usa o MESMO status do calendario de ponto.
-        _st = {d['data']: d['status'] for d in card['cal']['dias']}
-        card['semanas'] = semanas_calendario(data_ini, data_fim, _st)
+        # UI unica: o mapa do PDF usa o status e o rotulo do calendario de ponto.
+        dias = {d['data']: (d['status'], d['status_rotulo']) for d in card['cal']['dias']}
+        card['semanas'] = semanas_calendario(data_ini, data_fim, dias)
     limbo = escalas_em_limbo(empresa, hoje=hoje) if empresa else []
```

## Mutantes sobre a cura

**1. Rótulo genérico.** Substitui o texto do dia pelo texto do estado. A comparação da view acusa as três trocas e a dos 11 estados acusa a troca do rótulo de `ok`. `app/relatorios/tests/test_furos_pdf_vocabulario.py:121` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:155`

```diff
diff --git a/app/relatorios/furos_pdf.py b/app/relatorios/furos_pdf.py
--- a/app/relatorios/furos_pdf.py
+++ b/app/relatorios/furos_pdf.py
@@ -10,7 +10,7 @@
                                 Paragraph, Spacer)
 from reportlab.lib.styles import ParagraphStyle
 
-from ponto.status_dia import STATUS_DO_DIA
+from ponto.status_dia import ROTULO_STATUS, STATUS_DO_DIA
 
 # Cores da grade e do resumo em _calendario_grade.html.
 _C = {'ok': colors.HexColor('#f0fdf4'), 'irregular': colors.HexColor('#fffbeb'),
@@ -105,7 +105,7 @@
     for estado in STATUS_DO_DIA:
         for rotulo in sorted(rotulos.get(estado, ())):
             fundo, texto = _C.get(estado, _FB_BG), _T.get(estado, _FB_TX)
-            legenda.append(f'<span backColor="{fundo.hexval()}" color="{texto.hexval()}">{escape(rotulo)}</span>')
+            legenda.append(f'<span backColor="{fundo.hexval()}" color="{texto.hexval()}">{escape(ROTULO_STATUS[estado])}</span>')
     if legenda:
         st_legenda = ParagraphStyle('legenda', fontSize=7, leading=9)
         flow.append(Paragraph('<b>Legenda</b> · ' + ' · '.join(legenda), st_legenda))
```

**2. Rótulo de outro dia.** Associa cada estado ao rótulo do dia anterior da lista, usando o último rótulo no primeiro dia. A ordem da legenda expõe as associações trocadas. `app/relatorios/tests/test_furos_pdf_vocabulario.py:155`

```diff
diff --git a/app/relatorios/views.py b/app/relatorios/views.py
--- a/app/relatorios/views.py
+++ b/app/relatorios/views.py
@@ -1610,7 +1610,9 @@
     n_limpos = n_universo - n_com_furo
     for card in cards:
         # UI unica: o mapa do PDF usa o status e o rotulo do calendario de ponto.
-        dias = {d['data']: (d['status'], d['status_rotulo']) for d in card['cal']['dias']}
+        dias_cal = card['cal']['dias']
+        dias = {d['data']: (d['status'], dias_cal[i - 1]['status_rotulo'])
+                for i, d in enumerate(dias_cal)}
         card['semanas'] = semanas_calendario(data_ini, data_fim, dias)
     limbo = escalas_em_limbo(empresa, hoje=hoje) if empresa else []
     ctx = {
```

**3. Um rótulo por estado.** Conserva só o primeiro rótulo em ordem alfabética. A comparação acusa a perda do segundo item de `ausencia`. `app/relatorios/tests/test_furos_pdf_vocabulario.py:88`

```diff
diff --git a/app/relatorios/furos_pdf.py b/app/relatorios/furos_pdf.py
--- a/app/relatorios/furos_pdf.py
+++ b/app/relatorios/furos_pdf.py
@@ -103,7 +103,7 @@
         celulas.append(linha)
     legenda = []
     for estado in STATUS_DO_DIA:
-        for rotulo in sorted(rotulos.get(estado, ())):
+        for rotulo in sorted(rotulos.get(estado, ()))[:1]:
             fundo, texto = _C.get(estado, _FB_BG), _T.get(estado, _FB_TX)
             legenda.append(f'<span backColor="{fundo.hexval()}" color="{texto.hexval()}">{escape(rotulo)}</span>')
     if legenda:
```

**4. Legenda sem cor.** Remove a cor do texto e o fundo dos itens. O teste compara as duas cores para os dois rótulos de `ausencia`. `app/relatorios/tests/test_furos_pdf_vocabulario.py:92`

```diff
diff --git a/app/relatorios/furos_pdf.py b/app/relatorios/furos_pdf.py
--- a/app/relatorios/furos_pdf.py
+++ b/app/relatorios/furos_pdf.py
@@ -104,8 +104,7 @@
     legenda = []
     for estado in STATUS_DO_DIA:
         for rotulo in sorted(rotulos.get(estado, ())):
-            fundo, texto = _C.get(estado, _FB_BG), _T.get(estado, _FB_TX)
-            legenda.append(f'<span backColor="{fundo.hexval()}" color="{texto.hexval()}">{escape(rotulo)}</span>')
+            legenda.append(escape(rotulo))
     if legenda:
         st_legenda = ParagraphStyle('legenda', fontSize=7, leading=9)
         flow.append(Paragraph('<b>Legenda</b> · ' + ' · '.join(legenda), st_legenda))
```

**5. Estado ausente dos cartões.** Acrescenta `ok` quando o estado não aparece. A lista esperada acusa o item excedente e o caso vazio exige ausência de legenda. `app/relatorios/tests/test_furos_pdf_vocabulario.py:88` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:111`

```diff
diff --git a/app/relatorios/furos_pdf.py b/app/relatorios/furos_pdf.py
--- a/app/relatorios/furos_pdf.py
+++ b/app/relatorios/furos_pdf.py
@@ -101,6 +101,7 @@
     if linha:
         linha.append('')
         celulas.append(linha)
+    rotulos.setdefault('ok', {'isento de ponto'})
     legenda = []
     for estado in STATUS_DO_DIA:
         for rotulo in sorted(rotulos.get(estado, ())):
```

## 17/12 12:38 · sessao d7714eaa512f · CAL-CUSTO-NO-MAPA-DE-FUROS · leitura · origem=Code

RESUMO: achado | perguntas de lei 0 | proximo: registrar o RED de custo da frota e medir o SQL por origem antes de fechar o teto | onde: app/relatorios/furos.py:146

## 1. Mapa do custo e das portas

A sombra mediu **75,87 consultas por cartão no padrão e 68,78 em Todos**, dividindo o SQL de cada modo pelos cartões retornados. São médias da execução inteira de `dataset_furos` mais a resolução da janela. O D4 examina a frota antes do filtro de cartões, portanto o denominador do padrão deixa de fora pessoas cujo status também custou SQL. A sonda chama o dataset diretamente e encerra a contagem antes da view, do HTML e do PDF. (`x_3_medida.md:2`, `x_4_sonda.py.txt:28`, `x_4_sonda.py.txt:79`, `app/relatorios/furos.py:144`, `app/relatorios/furos.py:165`, `app/relatorios/views.py:1604`)

| Modo | Cartões / pessoas distintas | Dias de cartão | SQL total | Dentro do `__init__` dos cartões | Demais consultas |
|---|---:|---:|---:|---:|---:|
| Padrão | 366 / 366 | 9.882 | 27.767 | 1.104 | 26.663 |
| Todos | 577 / 577 | 15.579 | 39.684 | 1.740 | 37.944 |

Totais de quatro empresas. A montagem ficou em **3,02 consultas por cartão** nos dois modos. A árvore explica três consultas de base e uma quarta condicional para geradoras faltantes. A sonda mede o total do construtor e a atribuição das seis e nove consultas acima da base a esse ramo em particular fica **[nao verificado]**. A linha de fila registra o incremento histórico de uma consulta fixa. (`x_3_medida.md:2`, `x_4_sonda.py.txt:41`, `x_4_sonda.py.txt:49`, `app/ponto/turnos.py:3304`, `app/escala/alimentacao.py:150`, `app/docs/BACKLOG.md:1186`)

| Função ou caminho | Consulta e frequência que o código permite afirmar |
|---|---|
| `dataset_furos` → D4 da frota | **1 por execução** para colaboradores com `posto`. **Uma montagem para a frota**, com 3–4 consultas de construção, e o histórico em lote sob `agora`. O D4 chama A2 **0–1 vez por pessoa** na janela, quando algum dia chega à natureza. Nessa chamada entram `Ausencia`, `FolgaDia` lançada, vínculos, foto mensal se há vínculos, feriados do período e **1** busca de nome por dia em que A2 reconhece feriado. (`app/relatorios/furos.py:140`, `app/ponto/turnos.py:3304`, `app/ponto/turnos.py:3341`, `app/ponto/status_dia.py:296`, `app/ponto/precedencia.py:273`, `app/ponto/precedencia.py:309`, `app/ponto/precedencia.py:411`) |
| `dataset_furos` → `grade_da_celula` para o texto da cobrança | **1 `CelulaDia` por cartão com irregularidade**, mais **0–1** leitura de vínculos para ata de trabalho sem minutos previstos. Vale nos dois modos. A grade do calendário recebe células e vínculos por parâmetro e já evita essas duas leituras. (`app/relatorios/furos.py:153`, `app/escala/services/leitor_celula.py:487`, `app/escala/services/leitor_celula.py:527`, `app/colaboradores/services/calendario.py:465`) |
| `contexto_calendario` → `CargaDaJanela.__init__` | **3 por cartão**, uma para células, uma para candidatos e uma para todos os vínculos. **Até +1** para incluir geradoras ausentes da lista de candidatos. (`app/colaboradores/services/calendario.py:354`, `app/ponto/turnos.py:3312`, `app/escala/alimentacao.py:77`, `app/escala/alimentacao.py:150`) |
| `_carga.turnos(ate=agora)` → `_carregar_dias_das_batidas` | Fora do construtor, **1** leitura de histórico de batidas apuráveis e **0–1** de células do envelope histórico, conforme haja histórico relevante. O mapa de todos os vínculos já chega ao carregador. O D4 do cartão reutiliza esses turnos. (`app/colaboradores/services/calendario.py:355`, `app/colaboradores/services/calendario.py:719`, `app/ponto/turnos.py:3341`, `app/ponto/turnos.py:3156`, `app/ponto/turnos.py:3185`, `app/ponto/turnos.py:3200`) |
| `contexto_calendario` → empresa, escala, dinheiro, feriados | **0–1** `Empresa` por FK fria, lida já no rótulo da competência, **1** vínculo ativo, **1** `DiaPago` e **1** carga de `Feriado` para a janela. A primeira consulta do dataset junta `posto`. (`app/relatorios/furos.py:140`, `app/colaboradores/services/calendario.py:309`, `app/colaboradores/services/calendario.py:379`, `app/colaboradores/services/calendario.py:411`, `app/colaboradores/services/calendario.py:449`, `app/ponto/services/dia_pago.py:900`, `app/core/feriados.py:157`) |
| `contexto_calendario` → ausências e A2 | **1** cobertura para `cobranca`, **1** para `folha`, **1** leitura de decididos, **0–1** foto mensal do ativo. A2 roda **1 vez por cartão**, com **1** `Ausencia` e **1** `FolgaDia` lançada, mais vínculos e foto quando a alimentação do ativo não serve ou precisa completar geradoras, e **1** busca de nome por dia de feriado reconhecido por A2. O D4 do cartão recebe esses fatos. (`app/colaboradores/services/calendario.py:620`, `app/colaboradores/services/calendario.py:631`, `app/colaboradores/services/calendario.py:642`, `app/colaboradores/services/calendario.py:668`, `app/colaboradores/services/calendario.py:719`, `app/ponto/turnos.py:2884`, `app/ponto/services/dia_decidido.py:614`, `app/ponto/precedencia.py:273`, `app/ponto/precedencia.py:309`, `app/ponto/precedencia.py:411`) |
| `contexto_calendario` → chamados, perguntas e veredito | **3** leituras de chamados, pelos três recortes do índice de badges, **+1** por filho cujo pai é consultado. `dia_do_fato` pode abrir batida ou disputa se a célula e a data declarada não responderem. Há **1** leitura de perguntas e **0–1** prefetch de decisões, além das leituras condicionais do C6 por pergunta avulsa, como tranca, classificação de falta e testemunhas. `decisao_do_dia` acrescenta **0–1** consulta à trilha de veredito humano. (`app/colaboradores/services/calendario.py:528`, `app/colaboradores/services/calendario.py:549`, `app/colaboradores/services/calendario.py:589`, `app/chamados/models.py:889`, `app/chamados/juizes.py:132`, `app/chamados/juizes.py:1634`, `app/chamados/juizes.py:1701`, `app/ponto/services/veredito_celula.py:111`) |
| `retratadas_por_dia` → projeção crua | **1** `Batida.exists()` por cartão. Com retratação, **+1** leitura crua de batidas, projeções do histórico apurável e reapresentado com suas cargas de células e vínculos, e **0–1** leitura das trilhas das retratadas exibidas. (`app/ponto/services/marcacao_exibida.py:4`, `app/ponto/turnos.py:3117`, `app/ponto/turnos.py:3200`, `app/ponto/services/retratar_humano.py:52`, `app/colaboradores/services/calendario.py:367`) |
| `flips_de`, `procedencia`, `classificar_presenca_turno` | **1 `LogAuditoria` por dia com PK de batida**, **0–1** consulta de perguntas de origem por dia, **1–4 `PingGeo` por entrada**. São multiplicadores dentro do laço de dias do cartão. (`app/colaboradores/services/calendario.py:722`, `app/colaboradores/services/calendario.py:808`, `app/ponto/services/flip_batida.py:83`, `app/ponto/services/procedencia_batida.py:42`, `app/chamados/models.py:4058`, `app/ponto/presenca.py:64`) |
| `sobras_das_linhas` → grade viva | **0–1 acionamento por cartão**, quando há batida sem foto de sobras. No ramo por turno, há duas leituras de DNA, foto mensal se há vínculos, folgas lançadas, cobertura de folha e justificativas, além do histórico de células para o pareamento da subjanela quando a chave não está no cache. O ramo intermitente abre ainda a reserva de células. A incidência desses ramos e o total por cartão em sombra ficam **[nao verificado]**. (`app/escala/services/leitor_celula.py:314`, `app/colaboradores/services/calendario.py:439`, `app/escala/utils.py:1545`, `app/escala/utils.py:1565`, `app/escala/utils.py:1592`, `app/escala/utils.py:1244`, `app/escala/utils.py:1309`, `app/ponto/turnos.py:3363`) |

O Mapa passa `NAO_PERGUNTADO` e deixa `com_resolver_f1a` no padrão falso. Assim, `resumo_abertos_do_periodo` e `_ligar_resolver_f1a` ficam fora desse custo. A divisão do restante por função, a incidência de cada ramo e qualquer resíduo de SQL indireto em sombra ficam **[nao verificado]**. (`app/relatorios/furos.py:184`, `app/colaboradores/services/calendario.py:290`, `app/colaboradores/services/calendario.py:676`, `app/colaboradores/services/calendario.py:894`, `x_4_sonda.py.txt:28`)

**Quem abre.** A rota `/relatorios/furos/` exige usuário autenticado com `is_staff`. O índice de Relatórios oferece **Auditoria de espelhos** e Fechamento oferece **Quem cobrar**, já com a empresa. O botão PDF envia `formato=pdf` à mesma view, que monta os cartões, lê os estados de `card['cal']['dias']` para as semanas e entrega os dados ao gerador. O uso efetivo por usuário ou frequência fica **[nao verificado]**. A view também chama `escalas_em_limbo`, que consulta por vínculo no laço e ficou fora de x_3. (`app/config/urls.py:30`, `app/relatorios/urls.py:36`, `app/relatorios/views.py:1569`, `app/relatorios/views.py:1611`, `app/relatorios/views.py:1623`, `app/templates/relatorios/index.html:102`, `app/templates/ponto/fechamento.html:81`, `app/templates/relatorios/furos.html:16`, `app/relatorios/furos_pdf.py:47`, `app/relatorios/furos.py:79`)

## 2. Reuso e limites da cura

- **Reusar a `CargaDaJanela` que `dataset_furos` já entrega ao D4.** Criá-la uma vez com `dias_anteriores=1`, janela lógica igual e o mesmo `agora`. Entregar a mesma instância aos cartões e alimentar a grade da cobrança com `celulas_de` e `vinculos_de`. A borda adicional do calendário e o histórico das subjanelas da grade fazem parte do contrato. O cache de células históricas usa a chave do conjunto de pessoas e do envelope, então compartilhar a instância ainda pode deixar leitura por cartão em `turnos_para_grade`. Esse ramo precisa entrar no RED. (`app/relatorios/furos.py:146`, `app/relatorios/furos.py:155`, `app/colaboradores/services/calendario.py:354`, `app/escala/utils.py:2484`, `app/ponto/turnos.py:3195`, `app/ponto/turnos.py:3304`, `app/ponto/turnos.py:3363`)
- **Usar as alimentações existentes.** `CargaDaJanela.cobertura` já faz **1 consulta por finalidade para toda a carga**. A leitura em lote precisa preservar os FKs de quem decidiu, pois o singular já os traz e `quem_quando` os acessa. `decididos_do_periodo(ausencias=...)` aceita linhas carregadas, inclusive rejeitadas, sob o recorte próprio. `pings_por_batida`, `flips_de`, `procedencia`, `folgas_do_periodo` e `feriados_do_colab(carregados=...)` já aceitam os insumos necessários para ler em lote. (`app/ponto/turnos.py:3400`, `app/ponto/turnos.py:2884`, `app/ponto/services/dia_decidido.py:564`, `app/ponto/services/dia_decidido.py:593`, `app/ponto/presenca.py:19`, `app/ponto/services/flip_batida.py:77`, `app/ponto/services/procedencia_batida.py:34`, `app/escala/alimentacao.py:83`, `app/core/feriados.py:135`)
- **D4 e C6 já têm portas alimentadas.** O painel usa `CargaDaJanela` e D4 em lote para linhas encerradas. O próprio calendário usa `carga_da_vida` e `pergunta_viva(carga=...)` na oferta da competência corrente. O Mapa ainda chama C6 no avulso e sua janela pode incluir competência anterior. Reusar a porta do C6 preservando o universo e o instante, e usar `status_dos_dias_lavrados(carga=..., fatos=...)` para entregar a natureza já lida. Hoje o D4 externo usa A2 sob demanda e o cartão fornece sua própria A2 com a via rápida do ativo. A equivalência entre os dois mapas atuais na frota é **[nao verificado]**. Até prová-la, compartilhar as linhas e conservar as duas alimentações. (`app/core/services/painel_op.py:285`, `app/colaboradores/services/calendario.py:185`, `app/colaboradores/services/calendario.py:600`, `app/colaboradores/services/calendario.py:639`, `app/colaboradores/services/calendario.py:719`, `app/chamados/services/carga_pergunta_viva.py:67`, `app/ponto/status_dia.py:230`, `app/ponto/status_dia.py:244`)

**Classificação da cura completa: mão única.** A ligação da carga principal cabe em `relatorios/furos.py` e `colaboradores/services/calendario.py`. Para cumprir o teto com os mesmos cartões, entra pelo menos `ponto/precedencia.py`: a A2 sempre consulta ausências e folgas lançadas por pessoa, inclusive quando recebe células, vínculos, foto e feriados. A forma plural precisa aproveitar o corpo da A2 na origem. A grade HTML também usa marcações cruas, trilhas, chamados e presença geo, então o teto precisa cobrir esses ramos. O rito segue o caminho do diff e o bloqueio de pouso segue o achado. (`app/ponto/precedencia.py:259`, `app/ponto/precedencia.py:273`, `app/ponto/status_dia.py:230`, `app/templates/relatorios/furos.html:44`, `app/templates/colaboradores/partials/_calendario_grade.html:85`, `app/templates/colaboradores/partials/_calendario_grade.html:115`, `app/templates/colaboradores/partials/_calendario_grade.html:131`, `CLAUDE.md:158`)

## 3. Censo fechado das assinaturas propostas

A mudança proposta na assinatura existente é um argumento nomeado opcional em `contexto_calendario` para receber a alimentação preparada. As leituras que carecem de forma plural podem ganhar entradas plurais com as cascas atuais delegando ao mesmo corpo. `dataset_furos`, `CargaDaJanela.__init__`, `grade_da_celula` e `status_dos_dias_lavrados` já têm os parâmetros necessários para a ligação. (`app/colaboradores/services/calendario.py:290`, `app/relatorios/furos.py:122`, `app/ponto/turnos.py:3304`, `app/escala/services/leitor_celula.py:487`, `app/ponto/status_dia.py:221`)

| Os cinco chamadores de produção de `contexto_calendario` na cópia | Sítio |
|---|---|
| `dataset_furos` | `app/relatorios/furos.py:184` |
| `calendario_ponto`, no perfil | `app/colaboradores/views.py:2081` |
| `contexto_drawer` | `app/colaboradores/services/drawer.py:126` |
| `resolver_dia_oferecido_nas_datas`, para janelas que chegam à consulta avulsa | `app/colaboradores/services/calendario.py:255` |
| `feriado_vira_trabalho_view`, que confere o campo da oferta | `app/ponto/views.py:3730` |

A única chamada de produção a `dataset_furos` está em `furos_espelho`, comum ao HTML e ao PDF. No ensaio, a sonda chama o dataset e intercepta o calendário. O selo de transporte do relógio executa a expressão da chamada extraída por AST com variáveis explícitas, então qualquer novo argumento nessa expressão precisa entrar no ambiente do selo. O selo atual do relatório substitui o calendário por um mock e a prova de custo precisa executar o calendário real. (`app/relatorios/views.py:1604`, `app/relatorios/views.py:1623`, `x_4_sonda.py.txt:69`, `x_4_sonda.py.txt:80`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:692`, `app/relatorios/tests/test_e4_8_furos_le_a_lavra.py:97`)

## 4. Matriz RED

| RED | Caso, resultado e o que deve morder |
|---|---|
| **1. Estado por dia** | Congelar `agora` e comparar antes/depois por `(pk, data)` os dois mapas atuais, os rótulos do calendário, os cartões selecionados em cada modo, `nfuro`, os horários da ata e os estados das semanas do PDF. Incluir lavra `ok` com marco apagado, lavra `irregular` com e sem horário, dia aberto com lavra antiga, encerrado com batida sem lavra e noturno na borda. O mutante que cobra pela grade ou perde a borda deve falhar. (`app/relatorios/furos.py:150`, `app/relatorios/views.py:1611`, `app/ponto/status_dia.py:280`, `app/relatorios/tests/test_e4_8_furos_le_a_lavra.py:110`, `app/relatorios/tests/test_e4_8_furos_le_a_lavra.py:166`, `app/core/tests/test_e4_7iii_lote_d4.py:11`) |
| **2. Pessoa sem vínculo** | Pessoa sem vínculo, célula, batida, ausência ou feriado fica `sem_dados`, aparece em Todos e fica fora do padrão. Na mesma janela, dar a outra pessoa sem vínculo um fato de ausência ou um feriado nacional e conferir o estado aplicável. Morde o lote que descarta pessoa sem vínculo ou fabrica `folga` para todo dia vazio. (`app/ponto/precedencia.py:379`, `app/ponto/status_dia.py:311`, `app/core/feriados.py:135`, `app/relatorios/furos.py:165`) |
| **3. Troca de vínculo no meio** | A janela contém vínculo encerrado, vínculo novo e célula que nomeia sua geradora. Usar postos em municípios diferentes, folga de calendário presa ao vínculo antigo e folga manual da pessoa. Conferir estado, rótulo e cobrança nas duas metades. Morde seleção do ativo para a janela inteira, perda da geradora e troca do alcance da folga ou do feriado. (`app/ponto/precedencia.py:222`, `app/ponto/precedencia.py:303`, `app/ponto/precedencia.py:347`, `app/core/feriados.py:124`, `app/ponto/tests/test_e4_carga_paridade.py:148`) |
| **4. Teto independente da frota** | Mesmo instante, empresa, janela e mistura de ramos por pessoa, com **1, 50 e 500 cartões**. Em cada modo, exigir `Q(1) = Q(50) = Q(500)` e **zero SQL no laço de cartões após alimentar o lote**. Exercitar A2 sem lavra, grade viva, ponta noturna, re­tratada, flip, procedência, pings e pergunta viva. Medir `dataset_furos` real e medir HTML/PDF pela view em ensaio, incluindo o diagnóstico de limbo. A implementação atual tem a montagem por cartão, suficiente para morder o RED. O teto absoluto em SQL fica **[nao verificado]** até medir a implementação. (`app/relatorios/furos.py:184`, `app/colaboradores/services/calendario.py:354`, `app/colaboradores/services/calendario.py:725`, `app/relatorios/views.py:1615`, `app/core/tests/test_e4_7iii_lote_d4.py:47`, `app/core/tests/test_selo_performance.py:432`) |

## 5. Entrada de obra, leis e arquivos em voo

- **Já faz?** O D4 já fornece o estado e a ata já fornece os marcos. A reutilização acaba na entrada do cartão, que reconstrói a carga e volta às fontes por pessoa e por dia. A obra é de custo de leitura. (`app/relatorios/furos.py:146`, `app/relatorios/furos.py:155`, `app/relatorios/furos.py:184`, `app/colaboradores/services/calendario.py:354`, `CLAUDE.md:233`)
- **Quanto afeta?** O dado fornecido cobre 366 pessoas e 9.882 dias exibidos no padrão, 577 pessoas e 15.579 dias em Todos, com os custos da tabela. Pessoas e dias que chegaram especificamente aos ramos caros, universo do D4 antes do filtro, latência e custo integral da rota ficam **[nao verificado]**. (`x_3_medida.md:2`, `x_4_sonda.py.txt:80`, `x_4_sonda.py.txt:89`, `app/relatorios/furos.py:146`, `CLAUDE.md:235`)
- **Cabe na origem?** Sim, pela alimentação em lote dos leitores existentes e da A2, preservando o julgamento. O ponto de mudança é estrutural: a criação da carga no laço ocorre para cada cartão selecionado. (`app/relatorios/furos.py:165`, `app/colaboradores/services/calendario.py:354`, `app/ponto/precedencia.py:259`, `app/docs/LEIS.md:59`, `app/docs/LEIS.md:124`, `CLAUDE.md:236`)

**Sonda de leitura exata.** Repetir x_4 com a mesma janela de `janela_atual(hoje, empresa)[0]` até `hoje`, os dois modos e um único `agora`, em `REPEATABLE READ READ ONLY`. Envolver `dataset_furos`, `status_dos_dias_lavrados`, `contexto_calendario`, `CargaDaJanela.__init__`, `_carregar_dias_das_batidas`, `fatos_do_periodo` e os pontos da tabela com wrappers que executam os originais. No `execute_wrapper`, contar cada SQL uma vez pela função e linha mais interna da pilha e pela fase externa, sem imprimir SQL com parâmetros. Em cada modo e empresa, contar **pessoas distintas e pares distintos `(pk, data)`** na entrada do D4 da frota, nas chamadas de A2 por origem e na saída dos cartões. Para a saída, contar também `sum(len(c['dias']) for c in cards)` e registrar os pares em que `card['dias']` difere de `card['cal']['dias']`. Isso mede o trabalho antes do filtro, o que chegou ao cartão e o que mudou de estado na comparação antes/depois. (`x_4_sonda.py.txt:28`, `x_4_sonda.py.txt:64`, `x_4_sonda.py.txt:79`, `app/relatorios/furos.py:146`, `app/colaboradores/services/calendario.py:719`, `app/docs/LEIS.md:61`)

| Arquivos da cura proposta | Cruzamento com x_2 |
|---|---|
| `app/relatorios/furos.py`, `app/colaboradores/services/calendario.py`, `app/ponto/precedencia.py` e o selo de frota em `app/relatorios/tests/` | Sem sobreposição identificada na lista fornecida. São a ligação, a montagem do cartão, a fonte de A2 e a prova do resultado. (`app/relatorios/furos.py:146`, `app/colaboradores/services/calendario.py:354`, `app/ponto/precedencia.py:259`, `app/relatorios/tests/test_e4_8_furos_le_a_lavra.py:148`) |
| `app/ponto/turnos.py` | **ACORDA-NA-PORTA-USO**. É o ponto de ajuste da cobertura e da leitura histórica das subjanelas. (`x_2_arquivos_em_voo.md:4`, `app/ponto/turnos.

[truncado em 20000 de 22962 caracteres]

## 17/12 12:37 · sessao ef285d99ee58 · REVERTER-REGEN-TRIESTADO · leitura · origem=Code

RESUMO: achado | perguntas de lei 0 | proximo: medir pessoas e dias pela porta real em sonda sem escrita | onde: app/ponto/portas/celula.py:925

## 1. Mapa da reversão

**O achado procede.** A ida copia `cel.dna` para `dna_anterior`. A volta grava `trabalha = (alvo or {}).get('marcos') is not None`. Para o mesmo vínculo e dia, o produtor gera o mesmo DNA para `None` e `False`. Assim, uma célula em limbo com esse DNA copiado volta como `False`. O efeito é observável no juiz de cobrança, que trata `False` como folga e `None` como indeterminado. `app/ponto/portas/celula.py:345–353`, `app/ponto/portas/celula.py:917–945`, `app/ponto/management/commands/gerar_celulas.py:73–132`, `app/chamados/juizes.py:507–522`

**A única chamada executável encontrada na cópia** é `aplicar_col900 --reverter --aplicar`, um comando manual registrado fora do pipeline. Recebe uma pessoa em `--colab`, datas ISO e motivo com pelo menos 20 caracteres. Resolve o vínculo em cada dia e pula o dia sem vínculo. A confirmação de uso em produção, por qualquer meio, fica [nao verificado]. `app/config/crons.py:825`, `app/config/crons.py:999–1008`, `app/ponto/management/commands/aplicar_col900.py:129–195`

**O triestado anterior da regeneração fica sem captura explícita.** `dna_anterior` recebe o DNA, `regeneracoes` conta reescritas e `regenerada_em` carimba a última. A trilha da ida registra intervalo e contagens. A da volta registra os dois DNAs. O evento leva IDs e data. A foto do comando em lavrada guarda o DNA corrente antes da volta e os valores mensais. A trilha de edição humana registra `trabalha` explicitamente, em uma operação cuja origem `editada` a reversão recusa. `app/escala/models.py:1843–1868`, `app/ponto/portas/celula.py:427–445`, `app/ponto/portas/celula.py:637–640`, `app/ponto/portas/celula.py:725–744`, `app/ponto/portas/celula.py:917`, `app/ponto/portas/celula.py:954–961`, `app/ponto/portas/celula.py:1085–1087`, `app/ponto/management/commands/aplicar_col900.py:56–89`

## 2. O que o estoque permite recuperar

| Evidência anterior | Resposta |
|---|---|
| DNA conforme de origem comprovada, com objeto `marcos` | Prova `True` para essa versão. O produtor cria o objeto mesmo se as horas internas forem nulas. O acervo de formatos exige essa ressalva: há um contador de folga com marcos. `app/ponto/management/commands/gerar_celulas.py:85–111`, `app/escala/management/commands/celulas_contra_o_template.py:43–49` |
| DNA sem vínculo, comprovadamente vindo do ramo que encerra a cobertura futura | Esse escritor fixa `False`. O JSON sozinho admite a mesma forma para `None`, portanto a prova depende da origem. `app/ponto/portas/celula.py:307–320`, `app/ponto/management/commands/gerar_celulas.py:80–84` |
| DNA com vínculo e `marcos` nulo ou ausente | `False` com folga e `None` colidem. `True` com `marcos:null` também tem representação em fixture legada. Uma foto contemporânea do valor distinguiria os casos. O cadastro atual responde ao dia com os insumos atuais. `app/ponto/management/commands/gerar_celulas.py:85–113`, `app/escala/tests/test_t41_leitor_celula.py:15`, `app/escala/models.py:1391–1456` |

Há ainda uma condição de **imediatidade**. No ramo fora da vigência, passado ou hoje sem cobrança pode mudar `trabalha` e DNA sem renovar `dna_anterior`. Uma foto remanescente pode pertencer a outro ato. **DECIDIDO PELA LEI L-020 e L-081:** quando faltar prova do valor imediatamente anterior, recusar antes da escrita e preservar célula e foto. L-020 protege o dado congelado, L-081 manda escolher a cura mais restritiva e o corte F1C4-3 atribui consequências distintas a limbo e folga. `app/ponto/portas/celula.py:303–323`, `app/docs/LEIS.md:71`, `app/docs/LEIS.md:110`, `app/docs/CORTES.md:519`

## 3. Censo fechado da fronteira tocada

| Campo | Escritores e leitores |
|---|---|
| `trabalha` | A porta concentra as escritas. `gerar_celulas_periodo` cria o valor e o relê ao preencher DNA ausente. `regenerar_celulas_vinculo` compara, cria, reescreve e seleciona folgas. `regenerar_celulas_dia` delega. `editar_dia` lê precondição e repetição, grava e trilha. `trocar_plantao` delega as duas edições. A reversão grava o valor derivado do alvo. `app/escala/tests/test_d3_guarda_da_linha_celula.py:33–50`, `app/ponto/portas/celula.py:303–378`, `app/ponto/portas/celula.py:711–744`, `app/ponto/portas/celula.py:810–828`, `app/ponto/portas/celula.py:872`, `app/ponto/portas/celula.py:923–945`, `app/ponto/portas/celula.py:1038–1054`, `app/ponto/portas/celula.py:1105–1111` |
| `dna_anterior` | A regeneração grava nos dois ramos de captura. A reversão lê, compara no `WHERE` e limpa. Fora da porta, a prévia do comando lê `marcos.hi` e o ensaio do passivo conta presença do campo. `app/ponto/portas/celula.py:309–323`, `app/ponto/portas/celula.py:345–353`, `app/ponto/portas/celula.py:916–945`, `app/ponto/management/commands/aplicar_col900.py:173–195`, `app/chamados/management/commands/materializar_passivo_validado.py:213–225` |

O `trabalha` reposto chega ao leitor de escala, ao cartório e à grade que fornece o insumo do juiz de cobrança. A volta também aciona o consumidor de células, a reavaliação de faltas pela precedência e o recálculo mensal. A prévia e a saída do CLI têm um erro de rótulo relevante para a cura: sem `hi`, imprimem `FOLGA`. `app/escala/models.py:1226–1235`, `app/ponto/services/cartorio.py:1375`, `app/ponto/services/cartorio.py:2451`, `app/escala/services/leitor_celula.py:526–557`, `app/chamados/reconciliador.py:1671–1679`, `app/chamados/reconciliador.py:1710–1712`, `app/chamados/services/feriado_reavaliar.py:69–89`, `app/ponto/precedencia.py:347–387`, `app/ponto/portas/celula.py:968–984`, `app/ponto/management/commands/aplicar_col900.py:173–195`

## 4. Contrato de entrada

- **Unidade e exclusões.** Um `ec` fornece a identidade da pessoa e `dia` identifica uma célula. `hoje` vem da borda e `None` levanta `ValueError`. `autor`, `motivo`, `apesar_da_lavra` e `pautas_dp` são opcionais na assinatura. Célula ausente, origem diferente de `gerada`, alvo vazio ou perda da comparação concorrente devolvem `False`. A comparação verifica origem, DNA corrente, DNA anterior e contador. `app/ponto/portas/celula.py:878`, `app/ponto/portas/celula.py:911–947`
- **Aberta ou apenas aprovada.** Pode reverter se passar pelas guardas da célula. Aprovação isolada fica fora do predicado de lavra, e o recálculo preserva seu carimbo. Hoje e passado passam pelo cartório, ressalvada decisão humana. Futuro limpa o julgamento do DNA substituído. `app/folha/export.py:709–740`, `app/ponto/services/fechamento.py:694–697`, `app/ponto/portas/celula.py:517–536`, `app/ponto/portas/celula.py:948–953`
- **Exportada ou com holerite publicado daquela pessoa.** TXT vigente ou holerite de lote publicado fecha a janela para a célula. Sem `apesar_da_lavra`, a porta recusa. Com a flag manual, o CLI prepara foto e auditoria para a lavrada, e a porta pode repor a célula. A `GUARDA_COMPETENCIA` continua decidindo a escrita financeira. Os selos cobrem recálculo com flag fora da guarda e preservação de `DiaPago` e mensal dentro dela. A L-113 registra como pendente a retirada da trava de regeneração. `app/folha/export.py:692–740`, `app/ponto/management/commands/gerar_celulas.py:170–188`, `app/ponto/portas/celula.py:919–922`, `app/ponto/management/commands/aplicar_col900.py:56–116`, `app/ponto/management/commands/aplicar_col900.py:169–203`, `app/ponto/tests/test_reverter_regen_recalcula_dinheiro.py:125–149`, `app/ponto/tests/test_reverter_regen_recalcula_dinheiro.py:270–288`, `app/docs/LEIS.md:160–161`

## 5. Matriz de REDs pela regra

| Caso | Resposta da regra | Código de hoje |
|---|---|---|
| **RED — `None`** | Gerar dia 12x36 sem fase, regenerá-lo com fase e desfazer. O dia volta a `None` e mantém o tratamento de limbo. `app/docs/LEIS.md:73`, `app/docs/CORTES.md:519` | O DNA anterior fica com `marcos:null`. A volta grava `False`. `app/escala/models.py:944–956`, `app/ponto/portas/celula.py:337–353`, `app/ponto/portas/celula.py:925` |
| **RED — `False` com folga** | Folga anterior comprovada volta a `False`. Uma foto legada ambígua deve ser recusada. `app/docs/LEIS.md:71`, `app/docs/LEIS.md:110` | Grava `False` para o mesmo formato que o limbo usa. O caso isolado passa por coincidência. `app/ponto/management/commands/gerar_celulas.py:85–113`, `app/ponto/portas/celula.py:925` |
| **RED — `True` com marcos** | Repor `True` e o DNA exato da versão anterior comprovada. `app/docs/LEIS.md:71` | A regra atual acerta esse caso. Há selo existente. `app/ponto/portas/celula.py:923–942`, `app/ponto/tests/test_porta_celula_dia.py:181–193` |
| **RED — `True` sem marcos** | Com `True` capturado explicitamente, repor `True` e o DNA tal como estavam. Sem prova explícita para esse legado, recusar. `app/docs/LEIS.md:71`, `app/docs/LEIS.md:110` | Com `marcos` nulo ou ausente, grava `False`. Com um objeto cujas horas são nulas, grava `True`. `app/ponto/portas/celula.py:923–925`, `app/ponto/management/commands/gerar_celulas.py:88–103`, `app/escala/tests/test_t41_leitor_celula.py:15` |
| **RED — reversão repetida** | A primeira volta consome a foto. A segunda devolve `False` e deixa contador, trilha e efeitos iguais. `app/ponto/portas/celula.py:58–59` | Já limpa o alvo e sai na segunda chamada. Há selo existente. `app/ponto/portas/celula.py:917–918`, `app/ponto/portas/celula.py:939–948`, `app/ponto/tests/test_porta_celula_dia.py:195–207` |
| **RED — célula editada à mão** | Preservar a edição humana, inclusive se ela vencer a corrida entre leitura e escrita. `app/ponto/portas/celula.py:53–55` | Filtra `origem='gerada'` tanto na entrada quanto no `UPDATE`. Há selo de concorrência. `app/ponto/portas/celula.py:917–918`, `app/ponto/portas/celula.py:931–944`, `app/ponto/tests/test_kaua_feriado_pela_tela.py:331–350` |

## 6. Entrada de obra, sonda e arquivos

**Já faz?** A porta existe e a reversão erra o limbo. **Cabe na origem?** Sim. A porta que ainda tem o valor em mãos deve capturá-lo junto do DNA, no mesmo ato. Minha proposta técnica é manter o DNA puro e usar um campo na mesma célula com presença explícita, capaz de distinguir captura de `None` de ausência de captura. A volta compara e consome o par no mesmo `UPDATE`. O ramo que reescreve sem capturar precisa invalidar o par anterior. A trilha da volta deve registrar o triestado antes e depois, e o CLI deve ler a decisão da porta para rotular a prévia e a recusa. `CLAUDE.md:11–16`, `CLAUDE.md:26–30`, `CLAUDE.md:233–238`, `app/docs/LEIS.md:65`, `app/ponto/portas/celula.py:309–323`, `app/ponto/portas/celula.py:345–353`, `app/ponto/portas/celula.py:931–961`, `app/ponto/management/commands/aplicar_col900.py:173–195`

**Quanto afeta?** Pessoas, dias e dinheiro errado já exportado ficam [nao verificado]. A entrada quantitativa continua pendente. O critério escrito manda resolver por cadastro ou lista ao DP abaixo de 10 pessoas e sem dinheiro errado já exportado. `CLAUDE.md:233–238`

**Sonda exata, somente leitura.** Por tenant, enumerar `CelulaDia.objects.filter(origem='gerada')`, com pessoa, data, empresa, DNA atual e `dna_anterior`. Para alcance do CLI, chamar `vinculo_do_dia(cid, dia, escalas, cels)` com o mesmo mapa por data do comando. Consultar `_competencias_exportadas(empresa_id, colaborador_id=cid)` e cruzar aprovação pela competência de `competencia_do_fato`. Em cópia instrumentada, chamar `reverter_regeneracao_dia(ec, dia, hoje=hoje)` com o primeiro `QuerySet.update` interceptado para capturar `trabalha` proposto e abortar antes do SQL. Contar **pessoas distintas** e **pares distintos `(pessoa, data)`**, no total e por resultado: sem alvo, barrado por lavra, alvo com marcos, alvo ambíguo ou formato inválido. O grupo ambíguo mede exposição. A quantidade histórica de `None` perdidos continua [nao verificado]. `CLAUDE.md:29–30`, `app/escala/models.py:1972–1979`, `app/ponto/management/commands/aplicar_col900.py:161–188`, `app/escala/alimentacao.py:240–259`, `app/ponto/management/commands/gerar_celulas.py:170–188`, `app/ponto/services/fechamento.py:1926`, `app/ponto/portas/celula.py:911–948`

| Arquivo da cura proposta | Cruzamento com o anexo `x_2` |
|---|---|
| `app/ponto/portas/celula.py` | FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO, O10-D-PERMUTA-RECIPROCA, PAR-PELO-TURNO e PREVISTO-ZERADO-SEM-GUARDA. `x_2_arquivos_em_voo.md:148`, `x_2_arquivos_em_voo.md:176`, `x_2_arquivos_em_voo.md:189`, `x_2_arquivos_em_voo.md:210` |
| `app/escala/models.py` e migração aditiva em `app/escala/migrations/` | O modelo cruza FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO, O122-ETAPA-2 e WIZARD-FASE-ALCANCA-A-NAO-EXPORTADA. A mesma pasta tem `0046_eventocelula_sem_celula.py` em voo. `x_2_arquivos_em_voo.md:130–131`, `x_2_arquivos_em_voo.md:180`, `x_2_arquivos_em_voo.md:232` |
| `app/ponto/management/commands/aplicar_col900.py` e selos da porta, do catálogo D3 e das fixtures de reversão | Sem cruzamento listado no anexo. Pontos de ajuste: `app/ponto/management/commands/aplicar_col900.py:173–195`, `app/ponto/tests/test_porta_celula_dia.py:181–252`, `app/escala/tests/test_d3_guarda_da_linha_celula.py:33–50`, `app/ponto/tests/test_cadastro_futuro_c5.py:221–252`, `app/ponto/tests/test_reverter_exportada_sem_banco.py:495–527`, `x_2_arquivos_em_voo.md:1–237`. |

**Mão única.** O cruzamento se resolve por arquivo. `padrao=celula soberana / fonte unica`, com escritor único e a distinção do Glossário entre estado explícito e “não sei”. L-110 dá a ordem dos REDs. L-123 e o corte PADRAO-NA-CURA exigem nomear o padrão. **Perguntas de lei: zero.** A regra de restauração, a recusa por falta de prova e a proteção da lavra já têm resposta escrita. O que falta é medição e coordenação dos arquivos. `CLAUDE.md:159–167`, `CLAUDE.md:193–203`, `.claude/skills/raias-e-pouso/SKILL.md:35–38`, `app/docs/LEIS.md:71`, `app/docs/LEIS.md:110`, `app/docs/LEIS.md:138`, `app/docs/LEIS.md:146`, `app/docs/CORTES.md:435`, `app/docs/CORTES.md:470`, `app/docs/GLOSSARIO.md:11–12`, `app/docs/GLOSSARIO.md:34`

Uma janela de um explorador excedeu a dieta de leitura: 142 linhas a partir de `app/colaboradores/management/commands/corrigir_escala_retroativa.py:83`. A correspondência da cópia com o hash informado e a execução dos REDs ficam [nao verificado].

## 17/12 12:37 · sessao 59c3396913fe · ANEXO-ORFAO-REABRIR-SOB-ATOMIC · leitura · origem=Code

RESUMO: achado | perguntas de lei 0 | proximo: medir pessoas e dias pela porta real antes de abrir a construcao | onde: app/ponto/signals.py:183

## 1. Mapa do defeito

**Confirmado na cópia.** As duas linhas da fila apontam para a mesma falha. O `post_save` de `Ausencia` chama `_julgar_dias` sem `usando_savepoint`. Nessa entrada, o helper usa `nullcontext()` e `engolir` registra e captura a exceção. Um erro SQL que chega a esse `engolir` pode deixar a transação do ato abortada. A próxima consulta pode expor a falha secundária, ou a saída do `atomic` pode desfazer o ato sem propagar o erro original. O repositório documenta esse segundo efeito no BUG 120. `x_1_linhas_backlog.md:901`, `x_1_linhas_backlog.md:906`, `app/ponto/signals.py:97–114`, `app/ponto/signals.py:179–188`, `app/core/observ.py:73–91`, `app/core/observ.py:128–137`.

| Ato | Onde grava sob `atomic` e o que a pessoa vê hoje |
|---|---|
| **Reabrir rejeitada** | Reenvio pelo lançamento e reversão pelo DP convergem em `_reabrir`. O `atomic` de `_ato_com_anexo` abrange os saves de documento, descrição, estado e eventual prazo. Se a falha aparece na releitura do insumo, as cascas de reversão e reenvio deixam o erro técnico escapar das traduções de negócio. O ramo de sucesso da reversão diz “Rejeicao revertida: a ausencia voltou para …”. Se a falha ocorrer no último save e o rollback só aparecer na saída do bloco, há risco de resposta de sucesso com o estado anterior. `app/ponto/services/ausencia.py:301–317, 538–539, 1132–1139, 1480–1515`; `app/ponto/views.py:2820–2832`; `app/api/views.py:1792–1829`; `app/core/observ.py:128–136`. |
| **Decidir ausência** | `decidir` abre `atomic`. A transição salva em `mudar_estado`. A edição do período de uma ausência já aprovada pode salvar direto em `_decidir_no_ato`. A cauda relê o insumo da folha. Aprovação e rejeição individuais, inclusive seus grupos de dias irmãos, traduzem o erro que escapa como `Erro: {e}`. Os lotes de decisões independentes tratam recusas de negócio por item. `app/ponto/services/ausencia.py:1090–1092, 1132–1142, 1194–1195, 1263–1286`; `app/ponto/views.py:2463–2515, 2857–2908, 2918–2924, 2945–2979`. |
| **Cancelar férias** | Admin individual, massa e correção de concluída passam pela unidade que devolve o saldo, rejeita cada ausência viva pela FK de origem e salva o agendamento. O `post_save` roda no save da rejeição. Se a auditoria seguinte falha por causa da transação abortada, `evento` devolve `None` e a porta desfaz tudo com `TrilhaDaRejeicaoNaoGravada`. A tela aponta a falha no histórico, inclusive por agendamento no lote, embora o primeiro erro tenha sido no cartório. O cancelamento comum do DP salva o agendamento e pode alcançar o **`post_delete`** da ausência pelo espelho, que tem a mesma falta de isolamento. `app/ferias/services.py:661–708`; `app/ferias/models.py:388–394, 439–449`; `app/ponto/services/ausencia.py:1554–1563, 1667–1696`; `app/ferias/views.py:396–408, 452–455, 617–633`; `app/ponto/signals.py:186–188`. |
| **Outros saves** | Nascimento normal e espelho de férias chegam ao INSERT sob `atomic`. Também passam pela borda a anexação, a edição de registro, a mudança de estado por tipo, a escalada de prazo e a rederivação de fim. O lançamento web de INSS ainda reúne a ausência e a alteração de situação sob um `atomic` externo. A mensagem efetivamente exibida em produção por cada uma dessas portas está **[nao verificado]**. `app/ponto/services/ausencia.py:437–448, 665–668, 726–727, 776–816, 1159–1173, 1374–1383, 1573–1579, 1928–1941`; `app/ponto/views.py:2629–2667`. |

O anexo `x_1` identifica os achados da fila. Ocorrências reais, arquivos órfãos atribuíveis a este erro e mensagens recebidas em produção estão **[nao verificado]**. `x_1_linhas_backlog.md:901,906`.

## 2. O isolamento que já existe

**Serve para o SQL que passa pelo bloco.** `_julgar_dias` abre `atomic(using=...)` dentro de `engolir`, quando o alias foi informado e já está em transação. Assim, a exceção sai do `atomic` e desfaz o savepoint antes de ser capturada. O bloco já inclui a descoberta dos dias e o laço do cartório. Em `Ausencia`, `instance.colaborador` é avaliado antes da chamada e pode exigir leitura se a relação estiver sem cache. A proposta inclui essa leitura no mesmo perímetro protegido. `app/ponto/signals.py:97–114, 151–164, 179–188`; `app/ponto/models.py:747–749`.

Hoje, **só a rejeição humana de `Justificativa` pelo DP** pede o savepoint. O receiver identifica `status='rejeitada'` junto de `motivo_rejeicao` em `update_fields`. Individual e lote chegam à porta que grava esses campos sob `atomic`. A rejeição automática grava `status` e `descricao`. Aprovação, demais saves de justificativa, os dois receivers de batida e os dois de ausência ficam com o padrão `None`. O motivo escrito para a seleção é distinguir a rejeição do DP da automática. Uma justificativa para deixar cada um dos demais caminhos sem proteção está **[nao verificado]**. `app/ponto/signals.py:167–204`; `app/ponto/services/justificativa.py:327–360, 422, 461`; `app/ponto/views.py:1979`.

## 3. Censo fechado da borda em `ponto/signals.py`

O módulo é registrado por `PontoConfig.ready`. O censo abaixo cobre os receivers ali registrados e seus consumidores diretos. O `pre_save` de batida é o único fora da coluna de captura: lê a foto anterior, usada no julgamento do salvamento, e deixa a exceção subir. `app/ponto/apps.py:7–8`; `app/ponto/signals.py:36–42`; `app/ponto/turnos.py:3282–3292`.

| Receivers | Quem aciona, saída e quem a usa |
|---|---|
| **Cartório de ausência, save e delete** | A porta declarada é `services/ausencia.py`, com catraca de escrita. Os saves estão no mapa. Os deletes vêm do espelho, da remoção pela origem, da limpeza de ensaio e da relação de férias com `CASCADE`. O backfill nominal usa `update()` e altera apenas a origem, sem `post_save`. O receiver entrega os dias a `julgar_celula`. A saída gravada é a célula com ata, impressão e veredito. A reconciliação de silêncio, a fábrica de perguntas e o espelho têm leituras dessa saída. `app/core/portas.py:485–490`; `app/ponto/tests/test_chokepoint_ausencia_gate.py:23–37, 51–65`; `app/ponto/models.py:795–803`; `app/ponto/services/ausencia.py:1554–1563, 1583–1588, 1636–1649, 1784–1795, 1911–1924`; `app/ponto/signals.py:179–188`; `app/ponto/services/cartorio.py:1631–1642, 2183–2189`; `app/chamados/services/silencio_ausencia.py:29–41`; `app/chamados/services/fabrica_da_celula.py:92–123`; `app/ponto/services/espelho.py:492`. |
| **Cartório de batida, save e delete, e cartório de justificativa, save** | Gravação, anotação e remoção de `Batida` vêm da porta de registro. O cartório de batida entrega os dias do evento e seus anteriores. `Justificativa` entrega `data_turno`, com o opt-in do DP descrito acima. Os três convergem na mesma saída de célula. O reconciliador de batida vem depois do cartório para consumir a lavra do evento. `app/core/portas.py:103`; `app/ponto/registro_batida.py:223, 315–365, 409–430`; `app/ponto/signals.py:129–138, 167–204, 208–230, 245–254`. |
| **Núcleo de batida, save e delete, e núcleo de escala, save** | `Batida` e `EscalaColaborador` acionam `recompute_turnos`. Há `except Exception` nos helpers. A substituição de `TurnoMaterializado` tem `atomic` próprio, mas as leituras preparatórias vêm antes dele. Flip e reconciliação de chamados leem o materializado. `app/core/portas.py:103,473`; `app/ponto/signals.py:19–33, 45–48, 60–86`; `app/ponto/nucleo.py:40–70`; `app/ponto/services/flip_batida.py:56–58`; `app/chamados/reconciliador.py:98,172`. |
| **Tempo real de batida, save** | Só na criação. `publicar_batida` captura falha do SQL `pg_notify` sem savepoint local. O servidor SSE escuta o canal agregado. `app/ponto/signals.py:51–57`; `app/ponto/realtime.py:22–46`; `app/sse_server.py:74–77`. |
| **Reconciliador de batida, save** | Chama a reconciliação de chamados e o fechamento de adesão em dois `try/except` síncronos, sem savepoint nessa borda. A ordem do receiver o faz ler depois do cartório. `app/ponto/signals.py:208–230, 245–276`. |
| **Consumidor de ausência, save e delete** | Os mesmos escritores de ausência agendam `on_commit`. Após o commit, um bloco tenta devolver perguntas absorvidas pela rejeitada e outro reconcilia a cobrança e fecha o chamado de ausência decidida. O leitor de silêncio consulta a lâmpada gravada. O callback fica fora da transação principal. `app/ponto/signals.py:280–323`; `app/chamados/services/materializacao.py:1325–1343`; `app/chamados/services/silencio_ausencia.py:29–41,123–131`; `app/ponto/services/ausencia.py:986–990`. |
| **Geofence de posto, save** | A porta de posto grava o cadastro. O receiver agenda `on_commit` e a reavaliação best-effort lê os chamados vivos `gps_fora_geofence` daquele posto. `app/core/portas.py:456`; `app/colaboradores/services/estrutura.py:43–94`; `app/ponto/signals.py:326–346`. |

## 4. Contrato de entrada e estado após falha

- **O ato principal válido grava.** O savepoint do cartório começa antes de resolver o colaborador e descobrir os dias, na conexão `using` do sinal, quando há transação ativa. Ele abrange o julgamento daquela chamada do receiver. A falha que chega à borda desfaz as escritas desse julgamento e só então é registrada, com `ausencia_id`, operação e causa. O ato continua com as próprias consultas, trilhas e callbacks. A proposta cobre `post_save` e `post_delete` de `Ausencia` porque o cancelamento de férias percorre ambos. `app/ponto/signals.py:97–114, 151–188, 289–323`; `app/core/observ.py:73–91, 128–137`; `app/ferias/services.py:690–706`; `app/ponto/services/ausencia.py:1554–1563`.
- **O estado de negócio segue a porta.** Reabertura com anexo vai para decisão do DP. Sem anexo, quando o tipo exige documento, volta para o colaborador com prazo. Decisão conserva seus carimbos e período. Cancelamento admin devolve saldo uma vez, grava a trilha exigida e remove os espelhos da própria origem. Falha no INSERT/UPDATE principal, no commit ou na trilha obrigatória de férias continua sendo falha do ato, com a limpeza de upload onde a porta já a prevê. `app/ponto/services/ausencia.py:301–317, 665–684, 1044–1062, 1250–1272, 1499–1515, 1683–1696`; `app/ferias/services.py:679–708`.
- **O dia fica a cargo do cartório.** Sem outra lavra bem-sucedida, fica a ata anterior, ou segue sem carimbo. Outro fato pode chamar o mesmo juiz. Para dias passados elegíveis, `processar_cartorio --apply` usa esse juiz em lote e redescobre célula sem carimbo ou com impressão divergente. Há guardas de horizonte, turno e competência entregue. O vigia de ausência sinaliza uma classe de divergência, e `engolir` fornece o rastro técnico. Uma fila durável específica para essa exceção ou prazo garantido de recuperação em produção está **[nao verificado]**. `app/ponto/signals.py:90–114`; `app/ponto/services/cartorio.py:1631–1662, 2397–2456`; `app/ponto/management/commands/processar_cartorio.py:1–13, 46–70`; `app/config/crons.py:668–671`; `app/ponto/management/commands/vigiar_ausencia_x_veredito.py:10–11`; `app/core/observ.py:56–91`.

## 5. Matriz de REDs

**Injeção comum.** Usar a porta real em `TransactionTestCase` com PostgreSQL, com fixture que tenha célula passada elegível. Armar `connection.execute_wrapper` no alias do ato e executar **uma vez** `SELECT 1 / 0` no cursor real, limitado ao ponto do cartório escolhido. Registrar e conferir o SQLSTATE `22012`, que houve erro dentro do `atomic` e que a exceção original chegou ao log. Conferir o estado com queries após a saída do `atomic`, o retorno da porta e a execução dos callbacks efetivamente registrados. O selo de rejeição de justificativa já mostra a técnica. Execução dos REDs desta obra **[nao verificado]**. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:430–465`; `app/ponto/tests/test_lost_update_ausencia_c10.py:35–53`; `CLAUDE.md:22–23`.

| RED | Regra escrita antes do código | Onde provocar o erro e o que observar |
|---|---|---|
| **1. Reenvio com upload** | A mesma ausência reabre, aponta para o upload novo e vai ao DP. | Falhar no primeiro SELECT do cartório após o save de `documento`. Conferir PK, estado, arquivo legível, trilha e resposta da porta. `app/ponto/services/ausencia.py:538–539, 1499–1515`; `app/api/views.py:1820–1829`. |
| **2. Reversão sem anexo** | Quando o tipo exige documento, o estado e o prazo ficam gravados juntos. | Falhar só no julgamento do último save, o de `prazo_documento`. Recarregar a linha e conferir estado e prazo, além do texto da reversão. `app/ponto/services/ausencia.py:1055–1062, 1507–1515`; `app/ponto/views.py:2828–2832`. |
| **3. Decisão e edição de período** | Aprovação, rejeição e correção de período gravam os campos e carimbos exigidos. Um erro apenas do cartório em um irmão permite concluir a decisão válida do grupo. | Falhar no julgamento de um irmão e, em outro cenário, após o save que só grava carimbos/período. Conferir todos os irmãos, trilha, resposta e avisos pós-commit. `app/ponto/services/ausencia.py:1250–1286`; `app/ponto/views.py:2857–2908, 2918–2924, 2945–2979`. |
| **4. Cancelamento admin de férias** | O cancelamento válido devolve saldo uma vez, registra a rejeição, remove os espelhos próprios e contabiliza sucesso. | Falhar no cartório do save de uma ausência antes de `_ev_rej`. Passar pelo individual e pelo lote, com outro agendamento no lote. Conferir saldo, status, trilhas e linhas da outra origem. `app/ferias/services.py:691–708`; `app/ponto/services/ausencia.py:1554–1563, 1673–1696`; `app/ferias/views.py:617–633`. |
| **5. Remoção do espelho** | O cancelamento válido do DP confirma saldo, agendamento e remoção mesmo com falha no julgamento da remoção. | Armar a injeção no `post_delete`, dentro do cartório. Conferir commit do cancelamento e resposta de saldo devolvido. `app/ferias/services.py:661–676`; `app/ferias/models.py:444–449`; `app/ponto/signals.py:186–188`; `app/ferias/views.py:355–368`. |
| **6. Intervalo e recuperação** | Se o segundo dia falha, a chamada do receiver desfaz também sua lavra do primeiro. O ato grava e o cartório existente pode recuperar os dias elegíveis. | Usar intervalo que passe pela consulta de `_dias_ausencia`. Falhar nessa consulta em um cenário. Em outro, deixar uma lavra real ocorrer e falhar no segundo dia. Comparar ata e impressão antes/depois e repetir pelo cartório sem injeção e sem `forcar`. `app/ponto/signals.py:106–114, 151–164`; `app/ponto/services/cartorio.py:1631–1659`; `app/ponto/management/commands/processar_cartorio.py:46–70`. |
| **7. Falha obrigatória e custo da borda** | Ato recusado por SQL próprio dá rollback e limpa apenas o upload novo. Trilha obrigatória recusada desfaz férias. Em autocommit, o receiver faz o julgamento sem abrir savepoint. | Mover a injeção para o INSERT de ausência ou de `LogAuditoria` da rejeição de férias, fora do julgamento. No caso de autocommit, observar os comandos transacionais. São controles contra mutantes que engolem o ato inteiro ou abrem transação incondicionalmente. `app/ponto/services/ausencia.py:278–317, 665–684, 1683–1696`; `app/ponto/signals.py:106–114`; `app/ponto/tests/test_lost_update_ausencia_c7.py:95–123`. |

Para o mutante principal, retirar o savepoint só da borda de `Ausencia` deve fazer os REDs de persistência morderem de novo. A rejeição humana de justificativa tem selo próprio para o mesmo contrato de isolamento. `app/ponto/signals.py:179–204`; `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:430–465`; `CLAUDE.md:171–174`.

## 6. Leis, entrada de obra e arquivos

- **Já faz?** O evento já leva o fato ao juiz correto. A garantia de que a escrita principal sobrevive à falha do cartório está incompleta nas duas entradas de `Ausencia`. O molde transacional está no próprio helper e em `core.observ.evento`. L-001 manda corrigir a origem. L-002, L-060 e L-061 mantêm o julgamento no cartório e a leitura da lâmpada nos consumidores. L-007 mantém a trilha do ato. `CLAUDE.md:11–25, 233–237`; `app/docs/LEIS.md:59–65, 96–97`; `app/ponto/signals.py:90–114, 179–204`; `app/core/observ.py:128–137`.
- **Quanto afeta?** Pessoas, dias e dinheiro já exportado atingidos **[nao verificado]**. **Sonda de leitura exata:** para cada ocorrência comprovada de `ponto.signals.julgar_celula`, usar o `ausencia_id` e a foto do ato que disparou o sinal, inclusive a pré-exclusão. Rodar `_dias_ausencia(foto)` no relógio do evento. Contar `distinct(colaborador_id)` e `distinct(colaborador_id, data)`, por empresa e ato, deduplicando saves repetidos. Para medir o passivo ainda reproduzível, chamar `cartorio.julgar_celula(colaborador, data, agora=agora_da_sonda, apply_=False, forcar=False)` nesses pares e contar à parte os que retornam `julgadas > 0`. Sem as fotos dos atos falhos, o mesmo procedimento sobre as ausências existentes mede **alcance atual**, e o total histórico continua **[nao verificado]**. `CLAUDE.md:28–29, 233–237`; `app/core/observ.py:73–91`; `app/ponto/signals.py:102–114,151–164,179–188`; `app/ponto/services/cartorio.py:1754,2339–2342,2397–2420,2479–2503`.
- **Cabe na origem?** Sim, tecnicamente, no isolamento da borda de `Ausencia`. A abertura segue pendente do número exigido pela entrada de obra, que prevê lista ao DP ou correção de cadastro abaixo de dez colaboradores e sem dinheiro errado já exportado. O corte do LOTE 7 também pede prova pela rota real da batida quando se mede o kernel, com consultas antes/depois, zero invalidação nova nessa rota e nenhuma escrita nova. O delta desta fatia está **[nao verificado]**. A guarda de competência entregue permanece a da L-092 e do cartório. `CLAUDE.md:158–178, 233–238`; `app/docs/CORTES.md:585,587,435`; `app/docs/LEIS.md:127`; `app/ponto/services/cartorio.py:1651–1655`.
- **ARQUIVOS propostos.** `app/ponto/signals.py` e um selo PostgreSQL em `app/ponto/tests/test_cartorio_ausencia_sob_atomic.py`, nome proposto. Ambos estão fora da relação fornecida em `x_2`. Das dependências lidas, `services/ausencia.py` está em **AVISO-ABONO-EM-DIA-TRABALHADO** e **FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO**, que também inclui `services/cartorio.py`. A verificação de integração deve usar as versões desses arquivos presentes na base do construtor. O rito é **mão única** pelo caminho `ponto/`. `app/ponto/signals.py:97–114,179–188`; `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:430–465`; `x_2_arquivos_em_voo.md:1–235` (linhas contadas a partir do primeiro cabeçalho), `x_2_arquivos_em_voo.md:19–24,149–151`; `CLAUDE.md:158–174`.
- **Padrão e perguntas de lei.** `padrao=Event-driven architecture / crons virando evento`, com o **juiz único** já registrado. O savepoint preserva o contrato do evento na origem. A forma está decidida pelo contrato best-effort do receiver e pelo molde do BUG 120. O alcance é uma medição pendente, portanto **0 perguntas de lei**. `app/docs/GLOSSARIO.md:11–17`; `app/docs/LEIS.md:146`; `CLAUDE.md:193–203`; `app/ponto/signals.py:90–114`; `app/core/observ.py:128–137`.

## 17/12 12:35 · sessao 19e23833bcfe · - · - · origem=Ronald (tmux)

**Achado confirmado.** `reverter_regeneracao_dia` deriva `trabalha` de `dna_anterior.marcos is not None`. A regeneração guarda só o DNA, que é idêntico para `False` e `None` no mesmo vínculo e dia. A trilha da ida guarda intervalo e contagens. A da volta guarda os dois DNAs. A edição humana registra o triestado na própria trilha, mas sua origem `editada` impede a reversão. `app/ponto/portas/celula.py:311–352,427–445,637–640,724–744,916–945,954–961` · `app/ponto/management/commands/gerar_celulas.py:73–132`

**Escritores e leitores diretos.** O selo declara ambas as colunas na porta e confirma a presença das escritas. A varredura global desse selo testa somente os campos de edição humana. `gerar_celulas_periodo` cria `trabalha` e o relê ao preencher DNA ausente. `regenerar_celulas_vinculo` lê e escreve `trabalha`, grava `dna_anterior` nos dois ramos de reescrita e filtra folgas. `regenerar_celulas_dia` apenas delega. `editar_dia` lê e escreve `trabalha`, e `trocar_plantao` delega. A reversão lê, compara e limpa `dna_anterior` e escreve `trabalha`. Os outros leitores explícitos de `dna_anterior` são a prévia do comando e o contador de ensaio do passivo. `app/escala/tests/test_d3_guarda_da_linha_celula.py:33–50,187–204` · `app/ponto/portas/celula.py:303–378,711–744,810–828,872,916–945,1038–1054,1105–1111` · `app/ponto/management/commands/aplicar_col900.py:173–195` · `app/chamados/management/commands/materializar_passivo_validado.py:213–225`

**Efeitos leitores de `trabalha`.** A volta emite evento com chaves e data, e o consumidor relê a célula. O cartório relê o triestado e o passa com a ata ao juiz de dia sem trabalho. A grade distingue o triestado. O consumidor seleciona folgas e casos para absolvição. O rabo reavalia falta espúria pela precedência, que lê o campo e considera o lançamento de folga. `app/ponto/portas/celula.py:948–971,517–534,554–566,594–611,1076–1087` · `app/ponto/services/cartorio.py:1375,1469,1609,2451,2510` · `app/chamados/juizes.py:507–522` · `app/escala/services/leitor_celula.py:526–557` · `app/chamados/reconciliador.py:1212–1229,1671–1679,1710–1712` · `app/chamados/services/feriado_reavaliar.py:69–89` · `app/ponto/precedencia.py:347–387`

**Legado.** Marcos não nulos de DNA conforme demonstram `True`. Para DNA sem vínculo comprovadamente gerado pelo ramo especial, o escritor força `False`. Para DNA com vínculo e marcos nulos, o blob sozinho deixa indistinguíveis `False` e `None`. Os testes também mostram a forma legada `True` com `marcos:null`, portanto o estado expresso deve prevalecer sobre seu desenho. Sem prova da versão anterior, recusar decorre da soberania do dado e do corte que distingue indefinição de folga. A mesma porta já recusa por falta de vigência declarada, com motivo. `app/ponto/management/commands/gerar_celulas.py:73–113` · `app/ponto/portas/celula.py:173–188,315–320` · `app/escala/tests/test_t41_leitor_celula.py:15,40,62–63` · `app/docs/LEIS.md:65,71,124` · `app/docs/CORTES.md:519`

**Sonda de leitura.** Iterar `CelulaDia.objects.filter(origem='gerada').values_list('colaborador_id', 'data', 'colaborador__empresa_id', 'dna_anterior').iterator()`, aplicar a guarda de verdade do alvo e separar DNA conforme com marcos, formato canônico sem vínculo, DNA ambíguo e formato inválido. Separar a lavra por `_competencias_exportadas(empresa_id, colaborador_id=cid)` e contar IDs distintos e pares distintos `(colaborador_id, data)` no total e em cada grupo. O número de `None` anteriores no grupo ambíguo e o impacto em produção são [nao verificado]. `app/ponto/portas/celula.py:915–925` · `app/escala/models.py:1972–1979` · `CLAUDE.md:233–237`

**Arquivos da cura.** Captura do triestado e reversão pertencem à porta. A prévia e a saída do comando merecem ajuste se a recusa for exibida ali, pois atualmente ambas imprimem `FOLGA` pela ausência de `hi`. O selo C5 planta alvo de folga diretamente, e a guarda sem banco executa AST isolada e precisará receber eventual helper. `app/ponto/portas/celula.py:311,346,916–945` · `app/ponto/management/commands/aplicar_col900.py:173–195` · `app/ponto/tests/test_cadastro_futuro_c5.py:221–252` · `app/ponto/tests/test_reverter_exportada_sem_banco.py:495–527`

Uma janela de `sed` foi de 142 linhas em `app/colaboradores/management/commands/corrigir_escala_retroativa.py:83`, além do tamanho pedido. Nesse trecho, a saída do comando imprime o estado anterior e a auditoria guarda o vínculo. A disponibilidade dessa saída em produção é [nao verificado]. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:118–136,198–219`

## 17/12 12:34 · sessao 6417172869c5 · - · - · origem=Ronald (tmux)

**Entrada da obra.** O achado persiste na cópia: `montar_dna` produz a mesma representação de marcos para `None` e `False`, e a reversão grava `False` quando `marcos` é nulo ou ausente. A distinção é operacional: o juiz de cobrança considera `False` folga, enquanto `None` permanece indeterminado. A cura cabe na porta existente. A contagem de pessoas, dias e efeito exportado permanece [nao verificado], portanto a entrada quantitativa segue pendente. [app/ponto/management/commands/gerar_celulas.py:73] [app/ponto/portas/celula.py:923] [app/chamados/juizes.py:507] [CLAUDE.md:233]

**Regra e padrão.** DECIDIDO PELA LEI L-020 e L-081: repor o triestado provado e recusar estado anterior indeterminado pela evidência, preservando a célula e a foto para exame. L-022 e o aval literal do juiz sustentam a distinção entre limbo e folga. LEI-AKITA exige origem, escritor único, auditoria com antes/depois e motivo, RED pela regra e medição real. `padrao=celula soberana / fonte unica`, com a distinção tipada entre desconhecido e fato vazio já descrita no Glossário. Zero perguntas de lei para essa fatia. [app/docs/LEIS.md:71] [app/docs/LEIS.md:73] [app/docs/LEIS.md:110] [CLAUDE.md:11] [CLAUDE.md:22] [CLAUDE.md:26] [CLAUDE.md:193] [app/docs/GLOSSARIO.md:11] [app/docs/GLOSSARIO.md:34] [app/docs/CORTES.md:470]

**Sonda.** Por tenant, enumerar células geradas com foto anterior utilizável pelos mesmos limites da porta e obter o vínculo pelo `vinculo_do_dia` do comando real. Aplicar a guarda real `_competencias_exportadas(_empresa_do_colab(...), colaborador_id=...)`. Em fixtures/cópia, invocar `reverter_regeneracao_dia` interceptando o primeiro `UPDATE` antes de escrita e contar pessoas distintas e pares pessoa/data cujo `trabalha` seria `False` com anterior sem triestado provado. Publicar separadamente verdade histórica comprovada, se existir, e teto de estoque ambíguo. O DRY do comando imprime o `hi` ou `FOLGA` e passa adiante, sem consultar a porta. [CLAUDE.md:29] [app/ponto/management/commands/aplicar_col900.py:173] [app/ponto/portas/celula.py:916] [app/ponto/portas/celula.py:939] [app/ponto/management/commands/gerar_celulas.py:135]

**Forma da cura e cruzamentos.** A porta deve capturar DNA e triestado do mesmo ato e consumir ambos atomicamente na reversão. Ausência de captura precisa ser distinguível do `None` capturado. Revisar os dois ramos da regeneração, inclusive a reescrita passada/hoje sem cobrança que hoje pode deixar o `dna_anterior` do ato anterior. Se o modelo ganhar campo, o catálogo do selo deve reconhecer sua autoria. A porta cruza quatro obras no x_2, FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO, O10-D-PERMUTA-RECIPROCA, PAR-PELO-TURNO e PREVISTO-ZERADO-SEM-GUARDA. Se necessário, `app/escala/models.py` cruza FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO, O122-ETAPA-2 e WIZARD-FASE-ALCANCA-A-NAO-EXPORTADA. A regra de coordenação é por arquivo. [app/ponto/portas/celula.py:309] [app/ponto/portas/celula.py:345] [app/ponto/portas/celula.py:939] [app/escala/tests/test_d3_guarda_da_linha_celula.py:38] [.claude/skills/raias-e-pouso/SKILL.md:35] [app/docs/CORTES.md:661] [x_2_arquivos_em_voo.md, anexo fornecido]

## 17/12 12:34 · sessao c814b7e24de0 · - · - · origem=Ronald (tmux)

Único chamador executável identificado na cópia é `aplicar_col900 --reverter` com `--aplicar`. O CLI exige `--colab`, datas ISO e motivo com pelo menos 20 caracteres. Resolve um vínculo por dia, pula dias sem vínculo e usa `timezone.localdate()` uma vez. A configuração registra o comando fora do pipeline, por ato manual. Não apareceu chamada em tela ou cron. Uso efetivo em produção [nao verificado]. `app/ponto/management/commands/aplicar_col900.py:129–195`, `app/config/crons.py:825`, `app/config/crons.py:999–1008`, `app/ponto/tests/test_reverter_exportada_sem_banco.py:31–63`.

A porta exige `hoje` e levanta `ValueError` para `None`. Recebe uma pessoa via `ec`, busca um dia, exige origem gerada e DNA anterior não vazio. Aberta e apenas aprovada seguem as mesmas condições. Para a célula, a lavra decorre de TXT vigente ou lote de holerite publicado daquela pessoa. Sem `apesar_da_lavra` a porta retorna `False` em janela lavrada. Com a flag a célula pode voltar, sujeita às outras guardas. A guarda financeira continua independente e o recálculo de apenas aprovada preserva o carimbo de aprovação. `app/ponto/portas/celula.py:878`, `app/ponto/portas/celula.py:911–944`, `app/folha/export.py:692–740`, `app/ponto/management/commands/gerar_celulas.py:170–188`, `app/ponto/services/fechamento.py:694–697`, `app/ponto/services/fechamento.py:1867–1879`, `app/docs/LEIS.md:160–161`.

O CLI manual com flag exige a foto prévia em janela lavrada. A foto contém DNA atual e valores/hash do gravado, e o fechamento registra resultado, hashes posteriores e pautas. O snapshot da ida copia o DNA, a trilha da ida guarda período/contagens e a trilha da volta guarda dois DNAs. O evento leva pessoa/dia e a trilha de edição humana, que grava `trabalha`, é de outra operação e marca origem editada. `app/ponto/management/commands/aplicar_col900.py:56–116`, `app/ponto/management/commands/aplicar_col900.py:169–203`, `app/ponto/portas/celula.py:303–352`, `app/ponto/portas/celula.py:427–445`, `app/ponto/portas/celula.py:633–640`, `app/ponto/portas/celula.py:725–734`, `app/ponto/portas/celula.py:954–961`, `app/ponto/portas/celula.py:1076–1087`.

`marcos` nulo/ausente é ambíguo. O produtor serializa `None` e `False` igualmente e sempre põe um objeto `marcos` para `True` com vínculo, mesmo se os horários dentro dele forem nulos. A volta atual toma qualquer objeto não nulo como `True` e todo ausente/nulo como `False`. A matriz deve distinguir objeto ausente de horários ausentes dentro de objeto. `app/ponto/management/commands/gerar_celulas.py:73–113`, `app/ponto/portas/celula.py:923–925`.

Selos existentes cobrem `True` com marcos, repetição sem segundo efeito, mão humana e ausência de snapshot, lavra com e sem flag, e preservação financeira em competência guardada. O update condicional reforça essas guardas contra edição, regeneração ou reversão concorrente. `app/ponto/tests/test_porta_celula_dia.py:181–252`, `app/ponto/tests/test_reverter_regen_recalcula_dinheiro.py:249–288`, `app/ponto/portas/celula.py:931–944`.

Na sonda que reproduzir alcance do CLI, carregar o mesmo mapa por data que o comando entrega ao juiz. O juiz pede chave `(colaborador_id, data)`, portanto hoje a chamada do CLI usa o fallback de vigência. A incidência desse detalhe em produção está [nao verificado]. `app/ponto/management/commands/aplicar_col900.py:161–179`, `app/escala/alimentacao.py:252–259`, `app/escala/alimentacao.py:281–298`.

## 17/12 12:32 · sessao c3733189bc48 · CAL-RODAPE-E-PDF-SEM-CERTIDAO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: corrigir os rótulos genéricos da legenda | onde: app/relatorios/furos_pdf.py:101

## BLOQUEIO

**1. A legenda faz afirmações incorretas para três estados que o calendário pode produzir.** O corte preserva o início dos rótulos oficiais, mas o PDF usa esse início para todos os dias da mesma cor. [app/relatorios/furos_pdf.py:99]

| Estado | O que a legenda imprime | Caso que a frase descreve incorretamente |
|---|---|---|
| `ok` | Marco cumprido com batida | A lavra retorna `ok` para isento sem batida. `app/ponto/status_dia.py:31`, `app/ponto/status_dia.py:147` |
| `aberto` | Turno comecou e nao teve saida registrada | O D4 também retorna `aberto` quando as batidas já têm saída e o dia segue em andamento. `app/ponto/status_dia.py:40`, `app/ponto/status_dia.py:53`, `app/ponto/status_dia.py:283` |
| `previsto` | Dia futuro, ainda sem batida | O D4 também retorna `previsto` para o próprio dia antes do encerramento. `app/ponto/status_dia.py:41`, `app/ponto/status_dia.py:57`, `app/ponto/status_dia.py:314` |

Nos outros oito estados, o corte produz os seguintes textos, todos distintos: `irregular` → “Batida faltando, fora do horario previsto ou em ordem inesperada”, `folga_trabalhada` → “Trabalhou em dia sem jornada prevista”, `falta` → “Dia previsto de trabalho sem nenhuma batida”, `escala_suspeita` → “Sem batida, mas a ESCALA esta em duvida no cadastro”, `folga` → “Folga”, `ausencia` → “Ausencia registrada”, `sem_certidao` → “Situacao do dia nao certificada” e `sem_dados` → “Sem dados”. `app/ponto/status_dia.py:30`, `app/relatorios/furos_pdf.py:101`

## FILA

1. **Faltou o mutante que deixa a legenda monocromática.** Remover a cor e o fundo dos `<span>` preserva o texto que os testes da legenda cobram. O teste de cores mede o fundo e o número das células. Também ficaram sem caso dedicado o PDF vazio e a legenda com os 11 estados. `app/relatorios/furos_pdf.py:103`, `app/relatorios/tests/test_furos_pdf_vocabulario.py:43`, `app/relatorios/tests/test_furos_pdf_vocabulario.py:65`
2. **O calendário tem pendências anteriores à c1.** Na célula da tela, `sem_certidao` e `sem_dados` caem no mesmo fundo. O rodapé já distingue e conta os dois. O serviço também conta `ausencias` e `previstos`, que seguem sem card nesse rodapé. O brief c1 delimitou a entrega ao PDF e ao teste, com o contador de `sem_certidao` dado como pronto. `app/templates/colaboradores/partials/_calendario_grade.html:79`, `app/templates/colaboradores/partials/_calendario_grade.html:173`, `app/templates/colaboradores/partials/_calendario_grade.html:208`, `app/colaboradores/services/calendario.py:913`, `x_2_brief.md:5`, `x_2_brief.md:7`, `x_2_brief.md:24`

## Conferência da c1

**Produção e leitura.** A porta de lavra grava o estado calculado pelo núcleo. O D4 lê essa coluna ou responde pelos ramos de relógio e natureza do dia. `contexto_calendario` publica o resultado em `card['cal']['dias']`. A view extrai data e estado, e `semanas_calendario` monta `(data, estado, domingo)`. A tela lê `dia.status`; no PDF, `_card_flow` lê a tupla para pintar, e o gerador reúne os estados para a legenda. As duas paletas cobrem exatamente as 11 chaves de `ROTULO_STATUS` e do modelo. Lacunas de preenchimento da semana são `None`. Valores gravados fora do vocabulário em produção [nao verificado]. `app/ponto/portas/celula.py:1179`, `app/ponto/portas/celula.py:1195`, `app/ponto/status_dia.py:280`, `app/ponto/status_dia.py:308`, `app/colaboradores/services/calendario.py:719`, `app/colaboradores/services/calendario.py:841`, `app/relatorios/views.py:1613`, `app/relatorios/furos.py:194`, `app/templates/colaboradores/partials/_calendario_grade.html:70`, `app/relatorios/furos_pdf.py:53`, `app/relatorios/furos_pdf.py:90`, `app/relatorios/furos_pdf.py:15`, `app/ponto/status_dia.py:30`, `app/escala/models.py:1954`

**Cores novas.** O número do dia na tela usa `#0f172a`. O PDF aplica ao número as cores de estado do chip, do ícone ou do resumo, conforme a referência abaixo. `app/templates/colaboradores/partials/_calendario_grade.html:83`, `app/relatorios/furos_pdf.py:62`

| Estado | Fundo / texto no PDF | Referência na tela |
|---|---|---|
| `ausencia` | `#f3e8ff` / `#6d28d9` | Fundo da célula e texto do chip de abono. `app/templates/colaboradores/partials/_calendario_grade.html:77`, `app/templates/colaboradores/partials/_calendario_grade.html:104` |
| `escala_suspeita` | `#f5f3ff` / `#6d28d9` | Fundo da célula e cor do `?`. `app/templates/colaboradores/partials/_calendario_grade.html:74`, `app/templates/colaboradores/partials/_calendario_grade.html:110` |
| `sem_certidao` | `#f1f5f9` / `#475569` | Fundo e número do card do rodapé. `app/templates/colaboradores/partials/_calendario_grade.html:208`, `app/templates/colaboradores/partials/_calendario_grade.html:209` |

**PDF vazio e paginação.** Com empresa e zero cartões, a rota chama o gerador e o código monta o documento só com título e espaçador. Com cartões, a legenda entra antes da grade como um `Paragraph` que pode ocupar mais de uma linha, sem quebra de página explícita. A renderização de zero cartões e dos 11 estados, inclusive o efeito sobre a paginação, ficou [nao verificado]. `app/relatorios/views.py:1623`, `app/relatorios/furos_pdf.py:85`, `app/relatorios/furos_pdf.py:98`, `app/relatorios/furos_pdf.py:118`, `app/relatorios/tests/test_furos_pdf_vocabulario.py:65`

**Consumidores e selos.** Na busca na cópia, o único chamador de produção do gerador foi a exportação da Auditoria de espelhos. As paletas são lidas pela grade e pela legenda do próprio PDF, além do teste novo. O índice e o atalho “Quem cobrar” levam à tela. Os selos encontrados cobram a rota, o D4, os furos e a legenda HTML. Dependência da forma ou do texto antigo deste PDF fora da árvore [nao verificado]. `app/relatorios/views.py:1623`, `app/templates/relatorios/furos.html:16`, `app/relatorios/furos_pdf.py:62`, `app/relatorios/furos_pdf.py:102`, `app/relatorios/tests/test_furos_pdf_vocabulario.py:38`, `app/relatorios/tests/test_index_enxuto.py:156`, `app/relatorios/tests/test_index_enxuto.py:161`, `app/relatorios/tests/test_e4_8_furos_le_a_lavra.py:148`, `app/colaboradores/tests/test_e4cal_l1_r8_rodape_le_o_nucleo.py:70`

**RED e mutantes.** O anexo registra 256 testes verdes na candidata. As falhas dos mutantes batem com as asserções esperadas. `x_9_red.txt:1` [nao verificado]

| Mutante | Motivo da falha |
|---|---|
| `m02` | Retira `ausencia` de `_C`. Falham a igualdade de chaves e o fundo da célula, que cai no branco. `x_9_red.txt:2`, `app/relatorios/furos_pdf.py:62`, `app/relatorios/tests/test_furos_pdf_vocabulario.py:38`, `app/relatorios/tests/test_furos_pdf_vocabulario.py:60` |
| `m03` | Iguala `sem_certidao` a `sem_dados`. A asserção de fundo falha antes da asserção da cor do número. `x_9_red.txt:5`, `app/relatorios/tests/test_furos_pdf_vocabulario.py:60` |
| `m04` | Acrescenta `ok` ausente dos cartões. A comparação dos itens da legenda acusa a sobra. `x_9_red.txt:7`, `app/relatorios/tests/test_furos_pdf_vocabulario.py:65` |
| `m05` | Fixa o texto de `ausencia`. A sentinela do rótulo oficial deixa de aparecer. `x_9_red.txt:9`, `app/relatorios/tests/test_furos_pdf_vocabulario.py:75` |

O RED executado contra a base inteira [nao verificado]. Pelo diff, a base tinha três chaves a menos e a sobra `sem_marcos`. `ausencia` e `sem_certidao` usavam fundo branco, `sem_dados` já usava `#f8fafc`, e os três usavam texto `#94a3b8`. `x_3_entrega.md:5`, `app/relatorios/tests/test_furos_pdf_vocabulario.py:41`

**Escopo entregue.** A c1 acrescentou as três cores, a legenda dos estados presentes e quatro testes. O diff ficou nos dois arquivos do brief e preservou a seleção e a ordem dos cartões, os números dos dias e a lista de furos. A c1 não incluía mudança no rodapé. A identificação independente do hash Git da cópia [nao verificado]. `x_1_diff.patch:1`, `x_2_brief.md:5`, `x_2_brief.md:18`, `x_2_brief.md:24`, `app/relatorios/furos.py:164`, `app/relatorios/furos_pdf.py:59`, `app/relatorios/furos_pdf.py:72`

## 17/12 12:22 · sessao 4429f50c3442 · REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: decidir a regra de feriado local no vínculo único, medir SQL no Code e passar ao opus | onde: app/ponto/services/esmeril_espelho.py:200

A1 e A6 agora leem os períodos compostos por `apurar_por_fatia`. Cada motor recebe o tipo do vínculo e a data inicial da fatia. Os limiares de 180 minutos em três datas para A1 e de 10 minutos em três ocorrências para A6 são aplicados à janela inteira. O mesmo `except` mantém A1 e A6 ausentes se a apuração falhar. `app/ponto/services/esmeril_espelho.py:79`, `app/ponto/services/esmeril_espelho.py:205`, `app/ponto/services/esmeril_espelho.py:215`

**Conflito entre os itens 2 e 6.** Com um único vínculo 6x1 e um feriado municipal em 11/11, a sonda em memória deu HE de **30, 30 e 30 min** na base, com A6. A cópia, alimentada com o feriado do vínculo, deu **30, 510 e 30 min**, sem A6. Mantive a alimentação por vínculo do item 2. A igualdade exigida pelo item 6 falha nesse cenário. `app/ponto/motor_calculo_v2.py:30`, `app/ponto/motor_calculo_v2.py:3652`, `app/ponto/services/esmeril_espelho.py:200`, `app/ponto/tests/test_esmeril_regua_por_dia.py:189`

Usei a porta diretamente porque `autoridade_do_periodo` também injeta previstos e justificativas, o que pode alterar os sinais. O Esmeril conserva a cobertura de ausência inteira e reaproveita as cargas de células, vínculos, folgas e feriados. `app/ponto/services/espelho.py:1162`, `app/ponto/services/esmeril_espelho.py:188`, `app/ponto/services/esmeril_espelho.py:203`

### REDs pela entrada `assinaturas_do_colab`

Rodada em memória com o motor e a porta reais e cargas simuladas. A base teve seis falhas de asserção e passou no controle de vínculo único. A cópia passou nos sete casos. `app/ponto/tests/test_esmeril_regua_por_dia.py:64`

| Caso | Resposta da regra | Base | Cópia |
|---|---|---|---|
| Tipos diferentes | A6 em 09, 11 e 13/11, com o tipo de cada fatia. | A6 nas mesmas datas, mas os três dias foram julgados pelo comercial final. | Passou. `app/ponto/tests/test_esmeril_regua_por_dia.py:135` |
| Mesmo tipo, fases diferentes | A fase antiga classifica 09/11 como trabalho. A1 reúne 09, 11 e 12/11. | A1 ausente. | Passou. `app/ponto/tests/test_esmeril_regua_por_dia.py:147` |
| CCT no corte | A CCT semanal vigora a partir de 12/11. A6 ausente. | A CCT inicial gerou A6 em 12, 13 e 14/11. | Passou. `app/ponto/tests/test_esmeril_regua_por_dia.py:159` |
| Virada na volta da pausa | 660 min na jornada de 09/11, uma vez, pelo vínculo antigo. | 570 + 90 min em dois períodos pelo vínculo novo. | Passou. `app/ponto/tests/test_esmeril_regua_por_dia.py:170` |
| Buraco entre vínculos | O par de 120 min fica fora da apuração dos sinais. | O par entrou pelo vínculo final. A1 e A6 ficaram ausentes. | Passou. `app/ponto/tests/test_esmeril_regua_por_dia.py:180` |
| Vínculo único sem feriado local | 480 min no turno com pausa e A6 em 10, 11 e 12/11. | Passou. | Passou. `app/ponto/tests/test_esmeril_regua_por_dia.py:189` |
| Fatia intermitente | `MotorIntermitente`, três jornadas de 340 min, sem A1, A6 ou folga trabalhada. | Usou `Motor12x36ComEscala` na fatia antiga. | Passou. `app/ponto/tests/test_esmeril_regua_por_dia.py:200` |

**Consultas.** Na sonda por pessoa, as chamadas simuladas de células caíram de **11 para 2** com um ou dois vínculos. As de feriados caíram de **6 para 1** com um vínculo e de **15 para 1** com dois. A montagem CCT ficou em **1 para 1** e **1 para 2**, respectivamente. `so_escala` teve as mesmas chamadas de células, vínculos e turnos nos dois lados. Teto de SQL antes e depois, suíte Django e certificação [nao verificado]. `app/ponto/tests/test_esmeril_regua_por_dia.py:64`, `app/ponto/services/esmeril_espelho.py:118`, `app/ponto/services/esmeril_espelho.py:188`

### Mutantes

Os cinco diffs passaram em `git apply --check` separadamente. Cada variante foi executada em memória e falhou nas assertivas indicadas. `app/ponto/tests/test_esmeril_regua_por_dia.py:135`

**1. Vínculo do fim em cada fatia.** Falharam tipos diferentes, fases diferentes, virada e intermitente. `app/ponto/services/esmeril_espelho.py:205`

```diff
--- a/app/ponto/services/esmeril_espelho.py
+++ b/app/ponto/services/esmeril_espelho.py
@@ -204,4 +204,5 @@
 
             def montar_motor(esc, fatia_ini, _fatia_fim):
+                esc = vinculo_do_dia_carregado(c.pk, fim) or esc
                 motor = get_motor_cct(c, fatia_ini, tipo_escala=esc.tipo_escala, feriados=feriados)
                 exige_memos(motor)
@@ -209,4 +210,11 @@
                 motor.folgas_alimentadas = folgas
                 motor.dias_com_ausencia_inteira = ausencias_inteiras
+                calcular = motor.calcular_mes
+
+                def calcular_com_vinculo_final(batidas, inicio, fim, **kwargs):
+                    kwargs.update(tipo_escala=esc.tipo_escala, escala_colaborador=esc)
+                    return calcular(batidas, inicio, fim, **kwargs)
+
+                motor.calcular_mes = calcular_com_vinculo_final
                 return motor
 
```

**2. CCT na data inicial da janela.** Reapareceu A6 no caso da virada de CCT. `app/ponto/tests/test_esmeril_regua_por_dia.py:159`

```diff
--- a/app/ponto/services/esmeril_espelho.py
+++ b/app/ponto/services/esmeril_espelho.py
@@ -204,5 +204,5 @@
 
             def montar_motor(esc, fatia_ini, _fatia_fim):
-                motor = get_motor_cct(c, fatia_ini, tipo_escala=esc.tipo_escala, feriados=feriados)
+                motor = get_motor_cct(c, ini, tipo_escala=esc.tipo_escala, feriados=feriados)
                 exige_memos(motor)
                 motor.celulas_alimentadas = celulas_da_geometria
```

**3. Limiar por fatia.** Sumiram A6 no caso de tipos diferentes e A1 no caso de fases diferentes. `app/ponto/tests/test_esmeril_regua_por_dia.py:135`, `app/ponto/tests/test_esmeril_regua_por_dia.py:147`

```diff
--- a/app/ponto/services/esmeril_espelho.py
+++ b/app/ponto/services/esmeril_espelho.py
@@ -211,10 +211,13 @@
                 return motor
 
-            r = apurar_por_fatia(c, ini, fim, bs, escalas, celulas, montar_motor,
-                                celulas_da_geometria=celulas_da_geometria).resultado
+            apuracao = apurar_por_fatia(c, ini, fim, bs, escalas, celulas, montar_motor,
+                                        celulas_da_geometria=celulas_da_geometria)
+            r = apuracao.resultado
         except Exception:   # noqa: BLE001 -- o motor que cai nao derruba o retrato; a assinatura fica sem A1/A6
             r = None
         if r is not None:
-            sig.update(_sinais_do_motor(r.periodos))
+            for inicio, fim_fatia, _, _ in apuracao.regua_por_fatia:
+                periodos = [p for p in r.periodos if inicio <= r.dia_da_jornada[id(p)] <= fim_fatia]
+                sig.update(_sinais_do_motor(periodos))
     rep10 = collections.defaultdict(set)
     for ch in ChamadoColaborador.objects.filter(colaborador=c, status_local__in=VIVOS):
```

**4. Dia do buraco contado.** Os 120 min entraram pelo vínculo anterior, cuja vigência o mutante estendeu. `app/ponto/tests/test_esmeril_regua_por_dia.py:180`

```diff
--- a/app/ponto/services/esmeril_espelho.py
+++ b/app/ponto/services/esmeril_espelho.py
@@ -189,4 +189,8 @@
         c.pk, pad_ini, pad_fim, mais={cel.escala_geradora_id for cel in celulas_da_geometria.values()}),
         key=lambda esc: esc.data_inicio)
+    for anterior, seguinte in zip(escalas, escalas[1:]):
+        vespera = seguinte.data_inicio - datetime.timedelta(days=1)
+        if anterior.data_fim is not None and anterior.data_fim < vespera:
+            anterior.data_fim = vespera
     if escalas:
         primeiro_dia_batidas = ini - datetime.timedelta(days=1)
```

**5. Motor da última fatia para a janela.** Falharam tipos diferentes, fases diferentes, virada, buraco e intermitente. Na virada, o recálculo pelo último motor devolveu dois períodos de 570 e 90 min. `app/ponto/tests/test_esmeril_regua_por_dia.py:170`

```diff
--- a/app/ponto/services/esmeril_espelho.py
+++ b/app/ponto/services/esmeril_espelho.py
@@ -211,6 +211,9 @@
                 return motor
 
-            r = apurar_por_fatia(c, ini, fim, bs, escalas, celulas, montar_motor,
-                                celulas_da_geometria=celulas_da_geometria).resultado
+            apuracao = apurar_por_fatia(c, ini, fim, bs, escalas, celulas, montar_motor,
+                                        celulas_da_geometria=celulas_da_geometria)
+            r = apuracao.motor.calcular_mes(
+                bs, ini, fim, tipo_escala=apuracao.esc.tipo_escala,
+                escala_colaborador=apuracao.esc, colaborador_id=c.id)
         except Exception:   # noqa: BLE001 -- o motor que cai nao derruba o retrato; a assinatura fica sem A1/A6
             r = None
```

## 17/12 12:16 · sessao 26d3436c0f3d · BO-[nome]-DESTRAVA · construtor · origem=Code

RESUMO: verde 1 | proximo: Code conferir o RED e rodar as pendências com Django e Node.js | onde: app/folha/retrato_folha.py:1061

| Defeito | Cura | Teste que cobra | Quem mais lê | [nao verificado]
|---|---|---|---|
| A reabertura das portas importava `DESTRAVA` ao entrar na função e dava `ImportError` com o dublê do caso. `app/chamados/tests/e3_portas_apoio.py:18` | O import passou para `if folgas`, junto do único uso nessa função. `app/folha/retrato_folha.py:1061` | `test_retrato_grava_as_acoes_da_folha_e_reabre_suas_telas`. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:944` | O painel e a sonda chamam a função. A gaveta também lê o mapa `DESTRAVA`. `app/colaboradores/views.py:1076`, `app/folha/management/commands/sondar_botoes_do_retrato.py:69`, `app/folha/retrato_folha.py:1112` |

A mudança ficou em `app/folha/retrato_folha.py:1061`. Na revisão dos demais acessos da obra, `folgas_do_mes_gravadas` calcula a condição do ramo e `datas_de_resposta_gravadas` já é chamada dentro de `if folgas` nos dois leitores. `app/folha/retrato_folha.py:1041`, `:1063`, `:1118`, `:1121`

**RED.** O caso do anexo deu `ImportError` na base, passou na cópia e voltou a dar o mesmo `ImportError` com o mutante em memória. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:973`, `app/folha/retrato_folha.py:1029` na base

**Rodada sem banco**

- **Folha:** 8 módulos, 114 testes contabilizados, zero erros ou falhas. Os 4 registros de pulo por falta de Node.js ou do renderizador Django ficam [nao verificado]. `app/folha/tests/test_os6_botao_do_dia_c6.py:263`, `:346`
- **E3:** 20 módulos, 291 testes contabilizados, 288 passaram. Os 3 erros por falta de `django.db` se repetiram com a fonte da base. Esses casos ficam [nao verificado]. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:287`, `app/chamados/tests/test_e3_r3_c7_sem_banco.py:222`, `app/chamados/tests/test_e3_tarefa_admin_sem_banco.py:215`
- Os módulos `test_e3_mutantes_alvo` e `test_e3_porta_A_escritor_do_par` e as classes sem banco selecionadas de `test_e3_diff_sombra` e `test_e3_portas_tarefa` pararam no import de Django. Esses casos e a suíte completa ficam [nao verificado]. `app/chamados/tests/test_e3_mutantes_alvo.py:9`, `app/chamados/tests/test_e3_porta_A_escritor_do_par.py:28`, `app/chamados/tests/test_e3_diff_sombra.py:7`, `app/chamados/tests/test_e3_portas_tarefa.py:21`

**Mutante.** Este patch devolve o import ao topo da função e restaura o `ImportError` do caso do anexo. `app/folha/retrato_folha.py:1061`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:973`

```diff
--- a/app/folha/retrato_folha.py
+++ b/app/folha/retrato_folha.py
@@ -1026,6 +1026,7 @@
                             somente_com_destino=False, somente_estados=False):
     """Situação de cada data com ação e, quando pedidos, links da gaveta."""
     from chamados.services.tarefa_do_dia import chave_do_endereco, dono_e_acao_do_fio, link_do_endereco
+    from folha.fora_da_folha import DESTRAVA
     from folha.portas_retencao import (SEM_VERBO_POR_DATA, _destinos_publicados, acoes_por_data_gravadas,
                                       datas_de_resposta_gravadas, destinos_vigentes, dias_sem_acao_exigivel_na_foto,
                                       estado_da_data, folgas_do_mes_gravadas, portas_da_retencao)
@@ -1058,8 +1059,6 @@
             else:
                 dias[data] = estado_da_data(data, 'sem_portao', rotulo=f'{DEFINIR_FOLGA_DO_MES}. {ENCAMINHAR_FOLGA}')
         if folgas:
-            from folha.fora_da_folha import DESTRAVA
-
             for data in sorted(datas_de_resposta_gravadas(linha, folgas)):
                 dias[data] = estado_da_data(data, 'sem_acao_exigivel', rotulo=DESTRAVA['colab'])
         if somente_estados:
```

## 17/12 12:16 · sessao eac246320699 · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code rodar o caso com e sem i_14 | onde: app/chamados/tests/test_desligado_porta_do_chamado.py:282

A pergunta nova, pelo caminho do código, é **`orfao_14h`**, do turno de **19/10/2026**, com `origem_marco='nominal'` e `via_resolucao=''`. O anexo `x_1_falha.txt` confirma a presença de uma pergunta na disputa nova. Os valores da linha gravada estão [nao verificado]. (`app/chamados/services/disputa_emissao.py:895`, `app/chamados/services/disputa_emissao.py:948`, `app/chamados/models.py:3171`)

1. Na fixture original, `saida_sem_entrada` correspondia à entrada das 08h. A abertura do chamado disparava o cartório, que remontava a grade a partir das batidas apuráveis. Sem batidas, a nova ata gravava também a saída das 17h como apagada. (`app/chamados/services/declaracao_texto.py:43`, `app/chamados/signals.py:243`, `app/ponto/services/cartorio.py:1367`, `app/ponto/services/cartorio.py:1516`)
2. O repasse lia a ata relavrada e mapeava `('fim', 'S')` para `orfao_14h`. A busca de `PerguntaDisputa.abrir` inclui o motivo na identidade. A entrada encerrada era devolvida intacta, enquanto a saída tinha outra identidade e ganhava uma linha na disputa nova. (`app/chamados/services/disputa_emissao.py:1292`, `app/chamados/services/declaracao_texto.py:45`, `app/chamados/models.py:3401`, `app/chamados/models.py:3582`, `app/chamados/models.py:3685`)

| Causa | Arquivo:linha | O que mudou | Assert que mata o mutante |
|---|---|---|---|
| A saída acesa na fixture não tinha batida. O rejulgamento expunha um segundo marco faltante, sem pergunta antiga encerrada. | `app/chamados/tests/test_desligado_porta_do_chamado.py:291`, `app/chamados/tests/test_desligado_porta_do_chamado.py:300` | A ata começa com as duas pontas apagadas. O teste lê os marcos pelo leitor de produção, tira cada motivo do mesmo mapa e confirma o carimbo `desligamento` em cada pergunta antiga. As datas e os asserts originais foram preservados. | `self.assertEqual(chamado.status_local, 'aberto')`, em `app/chamados/tests/test_desligado_porta_do_chamado.py:349`. |

O i_14 do anexo `x_2` se aplica em `app/chamados/services/disputa_emissao.py:922`. Ele troca `return motivos, not pergunta_gravada.encerrada_no_desligamento()` por `return motivos, True`. A porta ainda devolve a pergunta antiga intacta, então o assert de disputa sem perguntas passa. O `True` chega ao repasse, que chama `ch.analisar()` e grava `em_analise`. A comparação final com `aberto` é o RED esperado. (`app/chamados/models.py:3582`, `app/chamados/services/disputa_emissao.py:957`, `app/chamados/services/disputa_emissao.py:1297`, `app/chamados/catalogo/motor.py:112`, `app/chamados/tests/test_desligado_porta_do_chamado.py:347`)

Sintaxe Python e `git diff --check` conferidos no único arquivo alterado. Execução Django com e sem i_14 [nao verificado]. (`app/chamados/tests/test_desligado_porta_do_chamado.py:282`)

## 17/12 12:15 · sessao b33e840a4740 · COBPARC-FUROS-LEITOR-PARCIAL · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: liberar a entrega | onde: app/folha/tests/test_retrato_folha_quadros.py:259

### 1. O que a varredura colhe

Colhe as **16 causas distintas** produzidas hoje. O diff altera apenas o arquivo de teste. `x_1_diff.txt:1`, `app/folha/causas.py:13–19`, `app/folha/causas.py:33–36`, `app/folha/causas.py:70–115`, `app/folha/causas.py:148–183`, `app/folha/retrato_folha.py:267–291`.

| Forma | Sítios e valores |
|---|---|
| Chave literal `'causa'` | `app/folha/causas.py:33` `indeterminado`, `app/folha/causas.py:36` `sem_furo`. |
| Keyword `causa=` com literal | `app/folha/causas.py:70` `sem_previsao_escala`, `:73` `sem_escala`, `:85` `orfa_isolada`, `:89` `indeterminado`, `:95` `realizado_zero`, `:98` `sem_furo`, `:102` `adesao_zero`, `:105` `escala_fase_nao_declarada`, `:112` `dias_trocados`, `:115` `falta_real`. |
| Valores do mapa literal `DA_REGUA` | `app/folha/causas.py:14` `escala_sem_folga_definida`, `:15` `escala_fase_deslocada`, `:16` `escala_horario_errado`, `:17` `escala_ciclo_errado`, `:18` `escala_intervalo_errado`, `:19` `escala_template_degenerado`. |
| Atribuição local com ternário | `app/folha/causas.py:148` `sem_previsao_escala` e `sem_escala`. |
| Atribuição local com literal | `app/folha/causas.py:152` `escala_fase_nao_declarada`, `:154` `indeterminado`, `:156` `orfa_isolada`, `:160` `sem_furo`, `:162` `indeterminado`. |
| Repasses | Keyword em `app/folha/causas.py:79`, atribuição em `:150` e valor da chave `'causa'` em `:183`. O despacho também repassa os retornos do parcial em `:53` e do legado em `:55`. |

Ficam fora da coleta a docstring, os textos de evidência, a comparação com `indeterminado` e a condição `orfas` do ternário. A atribuição anotada aparece no teste sintético. `app/folha/causas.py:29–37`, `app/folha/causas.py:148`, `app/folha/causas.py:164–183`, `app/folha/tests/test_retrato_folha_quadros.py:327–329`.

### 2. As duas isenções

Nenhuma esconde causa na cópia. O nome `causa` devolvido em `:183` recebe valor em todos os ramos de `:148–162`. Os dois acessos a `DA_REGUA[cls]` têm guarda de pertinência e repassam os seis valores colhidos no mapa literal. `app/folha/causas.py:13–19`, `app/folha/causas.py:77–80`, `app/folha/causas.py:147–162`, `app/folha/causas.py:183`.

### 3. Outras portas

- **Atributo e persistência.** O fechamento atribui `fechamento.causa_espelho` com o retorno do classificador ou `None` em caso de exceção, e persiste por `save()` ou `update()`. A lista repassa o JSON na chave `'causa'` e o template lê `r.causa.causa`. O selo cobra os valores na fonte do classificador. `app/ponto/services/fechamento.py:1323–1328`, `app/ponto/services/fechamento.py:1370`, `app/ponto/services/fechamento.py:1386`, `app/ponto/services/fechamento.py:1413`, `app/ponto/services/fechamento_lista.py:126`, `app/templates/ponto/_fech_linha.html:29–31`, `app/folha/tests/test_retrato_folha_quadros.py:369–379`.
- **Tupla e chave atribuída.** O retrato desempacota `(_cid, _ce)`, lê `_ce.get('causa')`, grava em `_out[_cid]` e entrega o valor a `_tipo_cru`, que consulta `TIPO_POR_CAUSA`. Previsto cego, faltas do dia e o chamado de régua degenerada carregam diagnósticos próprios, fora desse selo. `app/folha/retrato_folha.py:1171–1174`, `app/folha/retrato_folha.py:1254`, `app/folha/retrato_folha.py:425–427`, `app/escala/services/previsto_cego.py:114`, `app/escala/services/previsto_cego.py:236–253`, `app/ponto/services/faltas_de_hoje.py:67–70`, `app/escala/regua_defesa.py:72–76`.
- **Fila 1.** Uma futura escrita de causa no classificador por atributo, desempacotamento ou chave, inclusive mutação de `DA_REGUA`, pode escapar ao filtro de alvos `ast.Name`. O contrato s2 deixa essas formas fora da entrega. `app/folha/tests/test_retrato_folha_quadros.py:259–269`, `x_3_brief_s2.txt:19–20`.

### 4. O que os testes demonstram [nao verificado]

O teste com **texto solto na condição** passa mesmo com a visita indevida à condição. A varredura geral já ignora um literal solto. Seu vermelho em `m6` vem da perda da atribuição simples. O teste com **dicionário e keyword** derruba `m5`, exige as três pontas dos ternários aninhados e exige a coleta das duas formas na condição de um ternário fora de valor de causa. `app/folha/tests/test_retrato_folha_quadros.py:251–269`, `app/folha/tests/test_retrato_folha_quadros.py:335–351`, `x_9_red.txt:16–25`.

A igualdade entre fonte e mapa também passa se a coleta da atribuição local sumir, porque os valores atuais do parcial já aparecem no legado ou em `DA_REGUA`. O teste de `nova_simples` e o mutante que acrescenta uma causa exclusiva do parcial cobrem essa lacuna. Os vermelhos adicionais de `m1` e `m6` acompanham as regras removidas, como detalhado abaixo. `app/folha/causas.py:70–115`, `app/folha/causas.py:148–162`, `app/folha/tests/test_retrato_folha_quadros.py:324–325`, `app/folha/tests/test_retrato_folha_quadros.py:369–379`, `x_9_red.txt:2–5`, `x_9_red.txt:14–15`, `x_9_red.txt:19–25`.

### 5. Laudo anterior e ordem de visita

Os dois bloqueios de `x_4` estão corrigidos. O `continue` poda a subárvore da condição de um ternário que dá valor a causa, e `x_5` entrega os patches. Fora dessas subárvores, a fila visita os filhos em largura na ordem de `ast.iter_child_nodes`, até eventual erro de valor desconhecido previsto no contrato. `_colher` roda no nó que dispara a coleta e marca as condições antes de a fila chegar aos descendentes, inclusive nas duas pontas de ternários aninhados. Assim, a ordem de visita não deixa uma condição escapar antes da marcação. `x_4_laudo_anterior.txt:3–4`, `x_2_brief.txt:18–19`, `x_3_brief_s2.txt:16`, `app/folha/tests/test_retrato_folha_quadros.py:230–269`, `x_5_patches_red.txt:1–71`.

### 6. Patches do RED

Os seis patches têm três linhas de contexto de cada lado e passaram em `git apply --check` contra a cópia. O cabeçalho de `m2` aponta para `:248` e o contexto aplica em `:256`, com deslocamento de oito linhas. Cada alteração explica os vermelhos registrados. `x_5_patches_red.txt:1–71`, `app/folha/tests/test_retrato_folha_quadros.py:256`, `x_9_red.txt:2–25`.

| Mutante | Regra quebrada e teste que cobra | [nao verificado]
|---|---|
| `m1_perde_a_2a_ponta` | Retira a coleta de `orelse`. Falham o teste da segunda ponta e os dois subcasos do ternário aninhado. `x_5_patches_red.txt:4–11`, `app/folha/tests/test_retrato_folha_quadros.py:331–351`, `x_9_red.txt:2–5`. |
| `m2_perde_a_anotada` | Retira `AnnAssign`. Falham a coleta de `nova_anotada` e a exigência de erro para valor anotado desconhecido. `x_5_patches_red.txt:15–23`, `app/folha/tests/test_retrato_folha_quadros.py:327–329`, `app/folha/tests/test_retrato_folha_quadros.py:353–358`, `x_9_red.txt:6–8`. |
| `m3_cala_o_desconhecido` | Retira o `AssertionError`. Falham os quatro subcasos que exigem `linha 2: Call`. `x_5_patches_red.txt:27–35`, `app/folha/tests/test_retrato_folha_quadros.py:353–358`, `x_9_red.txt:9–13`. |
| `m4_causa_nova_na_producao` | Introduz `causa_nova_parcial` só no parcial. O selo fonte → mapa acusa a chave sem tipo. `x_5_patches_red.txt:39–47`, `app/folha/causas.py:160`, `app/folha/tests/test_retrato_folha_quadros.py:369–374`, `x_9_red.txt:14–15`. |
| `m5_le_a_condicao` | Retira a poda e deixa `so_condicao` entrar nos dois subcasos, por dicionário e por keyword. `x_5_patches_red.txt:51–59`, `app/folha/tests/test_retrato_folha_quadros.py:339–351`, `x_9_red.txt:16–18`. |
| `m6_sem_atribuicao_simples` | Restringe a coleta de `causa` à anotada. Falham a coleta simples, quatro casos de ternário dependentes dela e o subcaso de atribuição simples com valor desconhecido. `x_5_patches_red.txt:63–71`, `app/folha/tests/test_retrato_folha_quadros.py:324–358`, `x_9_red.txt:19–25`. |

O bloqueio de entrega de `x_6` está fechado. O recorte registra 118 testes com `rc=0` na candidata. Reexecução local da suíte, identidade Git da cópia pelo hash e comportamento em produção ficam [nao verificado]. `x_6_laudo_s3.txt:1–3`, `x_2_brief.txt:26–32`, `x_3_brief_s2.txt:22–26`, `x_5_patches_red.txt:1–71`, `x_9_red.txt:1`. [nao verificado]

## 17/12 12:05 · sessao 600e5cb5d629 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | sondas 4 | proximo: medir na sombra antes de abrir vaga | onde: app/chamados/management/commands/backfill_fio_morto_e4b.py:94

A cópia está no diretório do hash informado. A identidade do commit, a execução das sondas na sombra e a existência de dinheiro errado já exportado ficam [nao verificado]. A entrada pede colaboradores e dias afetados. Abaixo de 10 colaboradores e sem dinheiro errado já exportado, a saída é cadastro ou lista ao DP. O BACKLOG já registra o mapa de furos como obra, com `~750` consultas adicionais ainda por medir. `CLAUDE.md:233–238` · `app/docs/BACKLOG.md:1186`

### 1. BACKFILL-ATO-DO-DIA-REABRIR

**Confirmado.** `ato_do_dia` lê a tarefa no `agora` da rodada, mas chama a porta de reabertura só com `hoje`. Põe toda resposta diferente de `None` em `reabrir_credor`, inclusive recusa, e monta esse plano sem consultar a oferta de Responder da mesma pergunta. O executor também omite `agora`. A porta usa esse argumento na leitura composta e no juízo de vitalidade. As 911 ofertas de Responder e as 716 recusas registradas no BACKLOG ainda não dão o total de pessoas nem de dias-pessoa [nao verificado]. `app/chamados/management/commands/backfill_fio_morto_e4b.py:85–117,213–226` · `app/chamados/services/disputa_emissao.py:1961–1988,2021–2023` · `app/chamados/services/tarefa_do_dia.py:808–835` · `app/docs/BACKLOG.md:786`

**Em voo.** O x_2 lista o comando em **API-RETIDOS-ROTULO** e **FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO**. Também lista a tarefa na primeira e a porta de reabertura em **FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO** e **DESLIGADO-PORTA-DO-CHAMADO**. O BACKLOG registra API-RETIDOS-ROTULO como fechada, com a parte do backfill sem pouso. A reserva efetiva desse arquivo pela API fica [nao verificado]. `x_2_em_voo.md:17–19,46–60,101–109` · `app/docs/BACKLOG.md:809`

**Universo da sonda.** Alvos do plano de `--aplicar` na competência corrente de cada empresa visível, usando a guarda, o censo e o complemento do comando. Conta dias-pessoa com pelo menos uma pergunta que seria reaberta e que tem Responder no app, recusas do plano e divergências ao passar o instante da rodada. `bloqueados_no_plano` conta dias barrados antes do executor. `app/chamados/management/commands/backfill_fio_morto_e4b.py:79–82,241–285,386–399,407–448` · `app/chamados/services/tarefa_do_dia.py:672–684,814–815`

BACKFILL-ATO-DO-DIA-REABRIR
```python
import logging
import signal
from collections import Counter, defaultdict
from datetime import date
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone
from chamados.management.commands import backfill_fio_morto_e4b as B
from chamados.services import disputa_emissao as D, tarefa_do_dia as T
from chamados.services.vigia_fio import PAPEL_LISTA_SEM_RESPOSTA
from colaboradores.models import Colaborador
from colaboradores.queries import empresas_visiveis
from ponto.janelas import janela_atual
from ponto.services.fechamento import empresas_com_competencia_guardada

class Prazo(BaseException):
    pass

def expirar(*_):
    raise Prazo()

n = Counter(consultas=0, erros_sql=0, erros_caso=0, erros_universo=0, prazo=0)
pares = defaultdict(set)

def contar(execute, sql, params, many, context):
    if sql.lstrip().upper().startswith(("SAVEPOINT ", "RELEASE ", "ROLLBACK TO ")):
        return execute(sql, params, many, context)
    n["consultas"] += 1
    try:
        return execute(sql, params, many, context)
    except Exception:
        n["erros_sql"] += 1
        raise

def medir_dia(colab, dia, papel, agora, hoje):
    julgar_porta = T._portas_da_tarefa
    reabrir = D.reabrir_credor_de_pergunta_viva
    tarefas, respostas = {}, {}

    def ler_porta(saida, alimentacao, *args, **kw):
        julgar_porta(saida, alimentacao, *args, **kw)
        tarefas[saida["colaborador_id"], saida["dia_do_turno"]] = (
            saida, kw["pendentes_app"]
        )

    def ler_reabertura(pergunta, **kw):
        resposta = reabrir(pergunta, **kw)
        respostas[pergunta.pk] = resposta, reabrir(pergunta, **dict(kw, agora=agora))
        return resposta

    with patch.object(T, "_portas_da_tarefa", ler_porta), \
         patch.object(D, "reabrir_credor_de_pergunta_viva", ler_reabertura):
        _, pids, _ = B.ato_do_dia(colab, dia, agora, hoje=hoje, pela_guarda=True)

    tarefa, pendentes = tarefas[colab.pk, dia]
    porta = T.porta_da_tarefa(tarefa) or {}
    planejadas = set(pids.get("reabrir_credor", ()))
    com_responder = {
        i["pergunta_id"] for i in tarefa["instancias"]
        if i["pergunta_id"] in pendentes
        and any(a["acao"] == T.RESPONDER and a["de"] == T.COLABORADOR for a in i["acoes"])
    } if porta.get("rota") == "porta_app" else set()
    bloqueado = bool(pids.get("limbo") or pids.get("bang")
                     or papel == PAPEL_LISTA_SEM_RESPOSTA)
    recusas = sum((respostas[p][0] or "").startswith("recusa:") for p in planejadas)
    reabriria = any(respostas[p][0] == "reabriria" for p in planejadas & com_responder)
    return recusas, {
        "medidos": True,
        "tarefa_nao_sei": tarefa["nao_sei"],
        "bloqueados_no_plano": bloqueado,
        "recusa_no_plano": recusas > 0,
        "reabriria_com_responder": reabriria and not bloqueado,
        "diverge_com_agora": any(a != b for a, b in respostas.values()),
    }

anterior = signal.signal(signal.SIGALRM, expirar)
nivel = logging.root.manager.disable
logging.disable(logging.CRITICAL)
signal.setitimer(signal.ITIMER_REAL, 1100)
try:
    agora = timezone.localtime()
    hoje = agora.date()
    with transaction.atomic(durable=True), connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ READ ONLY")
        cursor.execute("SET LOCAL statement_timeout = '30s'")
        with connection.execute_wrapper(contar):
            for empresa in empresas_visiveis():
                falhas = n["erros_sql"]
                try:
                    with transaction.atomic():
                        _, fim = janela_atual(hoje, empresa)
                        comp = (fim.month, fim.year)
                        if empresas_com_competencia_guardada(*comp, empresa_id=empresa.pk):
                            n["empresas_guardadas"] += 1
                            continue
                        rel, linhas = B._alcance([empresa.pk], hoje, agora, competencia=comp)
                        no_censo = {tuple(x[1:3]) for x in rel["alcance_dias"]}
                        complemento = B._complemento_classe_e([empresa.pk], hoje, competencia=comp)
                        linhas += [x for x in complemento if tuple(x[1:3]) not in no_censo]
                        alvos = {(x[1], date.fromisoformat(x[2])): x[7] for x in linhas}
                        colabs = Colaborador.objects.in_bulk({cid for cid, _ in alvos})
                        if n["erros_sql"] != falhas:
                            raise RuntimeError()
                except Exception:
                    n["erros_universo"] += 1
                    continue
                for (cid, dia), papel in sorted(alvos.items()):
                    pares["universo"].add((cid, dia))
                    falhas = n["erros_sql"]
                    try:
                        with transaction.atomic():
                            recusas, resultado = medir_dia(colabs[cid], dia, papel, agora, hoje)
                            if n["erros_sql"] != falhas:
                                raise RuntimeError()
                    except Exception:
                        n["erros_caso"] += 1
                        continue
                    n["perguntas_recusadas"] += recusas
                    for chave, vale in resultado.items():
                        if vale:
                            pares[chave].add((cid, dia))
except Prazo:
    n["prazo"] = 1
except Exception:
    n["erros_universo"] += 1
finally:
    signal.setitimer(signal.ITIMER_REAL, 0)
    signal.signal(signal.SIGALRM, anterior)
    logging.disable(nivel)

for chave in ("universo", "medidos", "tarefa_nao_sei", "bloqueados_no_plano",
              "recusa_no_plano", "reabriria_com_responder", "diverge_com_agora"):
    n[chave + "_colaboradores"] = len({cid for cid, _ in pares[chave]})
    n[chave + "_dias"] = len(pares[chave])
print(dict(n))
```

### 2. ANEXO-ORFAO-REABRIR-SOB-ATOMIC / LOTE7-ATOMIC-ENGOLIR-SEM-SAVEPOINT

**Confirmado o defeito transacional.** A reabertura salva dentro de `_ato_com_anexo`, a decisão roda sob `atomic` e a rejeição de ausências de férias também salva dentro de `atomic`. Os três caminhos chegam ao `post_save` que chama `_julgar_dias` sem `usando_savepoint`. Assim, uma falha SQL antes do isolamento interno do cartório pode abortar a transação do ato e ser capturada por `engolir`. O nome “anexo órfão” exige prova adicional. `_ato_com_anexo` já tenta apagar o arquivo recém-gravado se uma exceção escapar, e a existência de órfão real fica [nao verificado]. `app/ponto/services/ausencia.py:301–317,1132,1194–1198,1266,1484–1512,1669–1683` · `app/ponto/signals.py:97–114,179–183` · `app/ponto/services/cartorio.py:2397–2416` · `app/core/observ.py:86–91`

**Em voo.** O receiver em `app/ponto/signals.py` está livre na lista fornecida. As portas chamadoras em `app/ponto/services/ausencia.py` cruzam **AVISO-ABONO-EM-DIA-TRABALHADO** e **FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO**, que também lista o cartório. `x_2_em_voo.md:1–250`, especialmente `x_2_em_voo.md:20–25,149–153`

**Menor prova.** Leitura de linhas atuais não recupera o erro SQL de um ato desfeito. Em teste descartável com PostgreSQL, injetar um `SELECT 1/0` antes do primeiro isolamento do julgamento, fazer um ato por cada uma das três portas reais e conferir o estado persistido após sair do `atomic`. Na reabertura, usar um anexo novo e conferir também o storage. A incidência histórica exigiria o registro da falha correlacionado ao ato e aos respectivos dias-pessoa [nao verificado]. `app/ponto/signals.py:102–114,151–164,179–183` · `app/ponto/services/ausencia.py:286–317,1484–1512` · `app/core/observ.py:73–91`

### 3. LOTE7-RELOGIO-LINHA-SEM-FIM

**Confirmado o custo.** `_acordar_projecao` lê o relógio e pergunta pelo último fechamento derivado quando encontra insumo alterado com `data_fim=None`. Só depois chama `dias_da_ausencia`, que devolve um único dia para tipos sem alcance em aberto. O conjunto de dias sai certo nesse caso. `app/ponto/services/ausencia.py:180–189,215–233` · `app/ponto/turnos.py:2922–2935`

**Em voo.** `ausencia.py` cruza **AVISO-ABONO-EM-DIA-TRABALHADO** e **FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO**. O juiz de alcance em `turnos.py` cruza **ACORDA-NA-PORTA-USO**. `x_2_em_voo.md:4–5,20–25,149–153`

**Universo da sonda.** Ausências sem fim explícito iniciadas nos últimos 45 dias, incluindo hoje, em empresas visíveis. A sonda usa o insumo real da folha, testa o alcance pelo juiz real e simula a retirada de uma linha por vez. Executa `_acordar_projecao` e o teto real. Intercepta só a escrita final, registrando o intervalo que receberia a invalidação. As consultas do teto são as dispensáveis nessa simulação de uma linha, e a frequência de atos reais fica [nao verificado]. `app/ponto/services/ausencia.py:164–189,215–233,1283–1286,1693–1695`

LOTE7-RELOGIO-LINHA-SEM-FIM
```python
import logging
import signal
from collections import Counter
from datetime import timedelta
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone
from colaboradores.queries import empresas_visiveis
from ponto.models import Ausencia
from ponto.services import ausencia as A, fechamento as F
from ponto.turnos import dias_da_ausencia

class Prazo(BaseException):
    pass

def expirar(*_):
    raise Prazo()

n = Counter(consultas=0, consultas_teto=0, erros_sql=0, erros_caso=0, erros_universo=0, prazo=0)
medidos, afetados = set(), set()
teto_real = A._teto_da_linha_aberta
em_teto = False

def contar(execute, sql, params, many, context):
    if sql.lstrip().upper().startswith(("SAVEPOINT ", "RELEASE ", "ROLLBACK TO ")):
        return execute(sql, params, many, context)
    n["consultas"] += 1
    n["consultas_teto"] += int(em_teto)
    try:
        return execute(sql, params, many, context)
    except Exception:
        n["erros_sql"] += 1
        raise

def teto(*args, **kw):
    global em_teto
    em_teto = True
    try:
        return teto_real(*args, **kw)
    finally:
        em_teto = False

def medir(a):
    insumo = A._insumo_da_folha([a.pk])
    if a.pk not in insumo:
        return False, False
    tipo, dia, fim, *_ = insumo[a.pk]
    if dias_da_ausencia(tipo, dia, fim, dia, dia + timedelta(days=1)) != [dia]:
        return True, False
    trechos = []

    def observar(_colab, inicio, *, ate, motivo):
        trechos.append((inicio, ate))
        return 0

    antes = n["consultas_teto"]
    with patch.object(A, "_teto_da_linha_aberta", teto), \
         patch.object(F, "invalidar_fechamento", observar):
        A._acordar_projecao(a.colaborador, insumo, {}, motivo="sonda")
    if trechos != [(dia, dia)]:
        raise RuntimeError()
    return True, n["consultas_teto"] > antes

anterior = signal.signal(signal.SIGALRM, expirar)
nivel = logging.root.manager.disable
logging.disable(logging.CRITICAL)
signal.setitimer(signal.ITIMER_REAL, 1100)
try:
    hoje = timezone.localdate()
    with transaction.atomic(durable=True), connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ READ ONLY")
        cursor.execute("SET LOCAL statement_timeout = '20s'")
        with connection.execute_wrapper(contar):
            qs = Ausencia.objects.filter(
                colaborador__empresa__in=empresas_visiveis(), data_fim__isnull=True,
                data__range=(hoje - timedelta(days=44), hoje),
            ).select_related("colaborador__empresa").order_by("pk")
            for a in qs.iterator(chunk_size=200):
                n["linhas_visitadas"] += 1
                falhas = n["erros_sql"]
                try:
                    with transaction.atomic():
                        entra_na_folha, custo = medir(a)
                        if n["erros_sql"] != falhas:
                            raise RuntimeError()
                except Exception:
                    n["erros_caso"] += 1
                    continue
                par = (a.colaborador_id, a.data)
                if entra_na_folha:
                    medidos.add(par)
                if custo:
                    afetados.add(par)
                    n["linhas_afetadas"] += 1
except Prazo:
    n["prazo"] = 1
except Exception:
    n["erros_universo"] += 1
finally:
    signal.setitimer(signal.ITIMER_REAL, 0)
    signal.signal(signal.SIGALRM, anterior)
    logging.disable(nivel)

n.update(colaboradores_medidos=len({c for c, _ in medidos}), dias_medidos=len(medidos),
         colaboradores_afetados=len({c for c, _ in afetados}), dias_afetados=len(afetados))
print(dict(n))
```

### 4. VETO-IMPRESSAO-NUNCA-BATEU

**Confirmada a omissão no hash.** No ramo sem adesão, a impressão é montada sem veto e a igualdade com a impressão gravada bloqueia a lavra. O ramo normal passa o motivo do veto. Uma mudança só nesse insumo passa despercebida pela guarda do primeiro ramo. Mudança efetiva de veredito, cobrança ou valor exportado fica [nao verificado]. `app/ponto/services/cartorio.py:500–518,1417–1429,1474–1488,1498–1521,1549–1557,1631–1637`

**Em voo.** `cartorio.py` cruza **FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO**. A régua consultada pelo juiz de veto está em **DESLIGADO-PORTA-DO-CHAMADO**. `x_2_em_voo.md:46–78,149–153` · `app/ponto/services/furos_vetados.py:30–47`

**Universo da sonda.** Células dos 30 dias anteriores a hoje, em empresas visíveis, com carimbo e veredito gravado `nunca_bateu`, na competência que o juiz de entrega declara não entregue. Mede a exposição atual: a rodada comum pula, o controle forçado entra no ramo e acrescentar o veto atual aos mesmos argumentos muda o hash real. A menor prova histórica é um par de fotos do mesmo dia com mudança isolada de veto e os demais insumos preservados. Se a questão for o efeito no veredito, comparar também duas lavras reais em teste descartável, com competência aberta. `app/chamados/services/vigia_fio.py:839–860` · `app/ponto/services/cartorio.py:1474–1495,1513–1521,2397–2403,2488–2501`

VETO-IMPRESSAO-NUNCA-BATEU
```python
import logging
import signal
from collections import Counter
from datetime import timedelta
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone
from chamados.services.vigia_fio import competencia_do_dia_entregue
from colaboradores.queries import empresas_visiveis
from escala.models import CelulaDia
from ponto.services import cartorio as C
from ponto.services.furos_vetados import motivo_do_veto, vinculo_do_emissor

class Prazo(BaseException):
    pass

def expirar(*_):
    raise Prazo()

n = Counter(consultas=0, erros_sql=0, erros_caso=0, erros_universo=0, prazo=0)
medidos, expostos = set(), set()
imprimir = C.impressao_insumos
entregues = {}

def contar(execute, sql, params, many, context):
    if sql.lstrip().upper().startswith(("SAVEPOINT ", "RELEASE ", "ROLLBACK TO ")):
        return execute(sql, params, many, context)
    n["consultas"] += 1
    try:
        return execute(sql, params, many, context)
    except Exception:
        n["erros_sql"] += 1
        raise

def medir(cel, agora):
    colab, dia = cel.colaborador, cel.data
    if competencia_do_dia_entregue(dia, colab.empresa, memo=entregues) is not False:
        return False, False
    chamadas = []

    def observar(*args, **kw):
        imp = imprimir(*args, **kw)
        chamadas.append((args, kw, imp))
        return imp

    with patch.object(C, "impressao_insumos", observar):
        normal = C.julgar_celula(colab, dia, agora=agora, apply_=False)
    if normal is None:
        raise RuntimeError()
    if not normal["pulados"] or normal["nunca_bateu"]:
        return True, False
    motivo = motivo_do_veto(colab, vinculo_do_emissor(colab, dia), dia)
    if not motivo:
        return True, False
    controle = C.julgar_celula(colab, dia, agora=agora, apply_=False, forcar=True)
    if controle is None:
        raise RuntimeError()
    if not controle["nunca_bateu"]:
        return True, False
    (args, kw, imp), = chamadas
    return True, imprimir(*args, **dict(kw, veto=motivo)) != imp

anterior = signal.signal(signal.SIGALRM, expirar)
nivel = logging.root.manager.disable
logging.disable(logging.CRITICAL)
signal.setitimer(signal.ITIMER_REAL, 1100)
try:
    agora = timezone.now()
    hoje = timezone.localdate(agora)
    with transaction.atomic(durable=True), connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ READ ONLY")
        cursor.execute("SET LOCAL statement_timeout = '20s'")
        with connection.execute_wrapper(contar):
            qs = CelulaDia.objects.filter(
                colaborador__empresa__in=empresas_visiveis(),
                data__gte=hoje - timedelta(days=30), data__lt=hoje,
                julgada_em__isnull=False, veredito="nunca_bateu",
            ).select_related("colaborador__empresa").order_by("pk")
            for cel in qs.iterator(chunk_size=200):
                n["dias_visitados"] += 1
                falhas = n["erros_sql"]
                try:
                    with transaction.atomic():
                        medido, exposto = medir(cel, agora)
                        if n["erros_sql"] != falhas:
                            raise RuntimeError()
                except Exception:
                    n["erros_caso"] += 1
                    continue
                par = (cel.colaborador_id, cel.data)
                if medido:
                    medidos.add(par)
                if exposto:
                    expostos.add(par)
except Prazo:
    n["prazo"] = 1
except Exception:
    n["erros_universo"] += 1
finally:
    

[truncado em 20000 de 27434 caracteres]

## 17/12 12:03 · sessao d7d76912e3e4 · REGUA-DO-PERIODO · leitura · origem=Code

RESUMO: achado | perguntas de lei 0 | proximo: abrir os REDs do Esmeril e preparar o pouso próprio do vigia | onde: app/docs/BACKLOG.md:1809

## 1. Mapa

- **Esmeril. Defeito confirmado.** `assinaturas_do_colab` resolve o vínculo em `fim`, fabrica o motor CCT na data `ini` com o tipo desse vínculo e entrega o mesmo vínculo à janela inteira. A1 sinaliza atraso ou saída antecipada acima de 180 minutos em pelo menos três datas distintas. A6 pega o maior grupo de períodos com HE de pelo menos 10 minutos, agrupados por `round(minutos_extra / 10)`, e exige três ocorrências. A6 pode repetir uma data. Ambos usam a data civil local da entrada para listar a ocorrência. Uma exceção do motor deixa A1 e A6 ausentes do retrato. `app/ponto/services/esmeril_espelho.py:165`, `app/ponto/services/esmeril_espelho.py:172`, `app/ponto/services/esmeril_espelho.py:178`.
- **Quem lê A1 e A6.** O copiloto com pessoa calcula na hora. Para a frota, lê o agregado da lavra. O cron diário das 08:52, depois do cartório, roda `esmeril_espelho --apply` e grava os sinais no `MetricaSnapshot`, com cópia JSON para inspeção. A tela e o PDF **Cadastro x Realidade** leem a lavra, apresentam as assinaturas e suas contagens. A prévia de validação do DP mostra os códigos no bloco **sem marco**, quando há vínculo e a linha chega a esse ramo. O placar de operação lê o agregado pelo comando do Esmeril. `mensageria/nucleo/ferramentas.py:1043`, `app/api/views_mensageria.py:1808`, `app/config/crons.py:694`, `app/ponto/services/esmeril_espelho.py:323`, `app/ponto/services/esmeril_espelho.py:344`, `app/escala/views.py:526`, `app/escala/services/cadastro_realidade.py:1141`, `app/chamados/views_cobrar.py:386`, `app/chamados/services/validacao.py:1356`, `bin/placar_code.sh:381`.
- **Efeitos do Esmeril.** A1 e A6 são sinais de `juiz`, guardados na foto. As duas rotas de pauta da supervisão selecionam assinaturas de cadastro. O cron das 09:05 está em DRY. No caminho de dinheiro da folga trabalhada, `so_escala=True` retorna A2/A8 antes do motor de A1/A6. Há um efeito indireto de tela: qualquer assinatura pode colocar a pessoa na foto e disparar o cálculo de uma proposta de escala. Aplicar a proposta exige um POST de gestor pela porta do vínculo. `app/ponto/services/esmeril_espelho.py:14`, `app/ponto/services/esmeril_espelho.py:107`, `app/ponto/services/esmeril_espelho.py:241`, `app/ponto/services/esmeril_espelho.py:383`, `app/ponto/services/pautas_do_esmeril.py:14`, `app/config/crons.py:695`, `app/escala/services/escala_certa.py:27`, `app/escala/views.py:495`, `app/escala/regua_defesa.py:283`.
- **Vigia. Defeito confirmado nos dois lados da comparação.** Resolve o vínculo em `hoje`, usa `get_motor` com o tipo dele para toda a janela e reaproveita esse motor para parametrizar `turnos_via_autoridade`. Compara a soma dos minutos trabalhados em `periodos` e `periodos_ft` com a união da cobertura dos turnos fechados, descontados os intervalos reconhecidos. O cron de domingo às 08:35, após `reconciliar_vinculo`, encaminha o total e os 15 piores para `vigia_motor.log`. Acima do teto, o comando escreve o alerta e sai com **RC 2**, apesar da docstring antiga dizer 1. O placar lê o RC do envelope e marca `ALARME`. Esse RC não abre pauta de cron quebrado. O corpo do vigia só emite saída e código de retorno. Leitor do **total numérico** em tela, copiloto, lista DP ou no “cron de alertas” citado pela docstring [nao verificado]. `app/ponto/management/commands/vigiar_motor_autoridade.py:1`, `app/ponto/management/commands/vigiar_motor_autoridade.py:46`, `app/ponto/management/commands/vigiar_motor_autoridade.py:75`, `app/ponto/management/commands/vigiar_motor_autoridade.py:98`, `app/config/crons.py:643`, `bin/cron_run.sh:11`, `bin/cron_run.sh:27`, `app/core/management/commands/pipeline_placar.py:78`, `app/core/management/commands/pipeline_placar.py:132`.

## 2. A porta existente

**`apurar_por_fatia(colab, ini, fim, batidas, escalas, celulas, montar_motor, *, competencia=None, celulas_da_geometria=None, batidas_da_geometria=None, carregar_bordas_da_geometria=False)`**. É a extração do escritor que os dois leitores podem consumir em memória. A porta resolve os dias por vínculo, chama `montar_motor(esc, fatia_ini, fatia_fim)` e compõe o resultado. Entrega `dias_cobertos`, `regua_por_dia`, `regua_por_fatia`, `dia_da_jornada` no resultado e contexto por período FT. O `motor` devolvido é o da última fatia executada. `app/ponto/services/fechamento.py:85`, `app/ponto/services/fechamento.py:167`, `app/ponto/services/fechamento.py:201`, `app/ponto/services/fechamento.py:278`, `app/ponto/services/fechamento.py:413`, `app/ponto/services/fechamento.py:440`.

- **Alimentação e custo.** Batidas, células e vínculos chegam carregados. A carga ordinária custa uma consulta de batidas, uma de células e uma de vínculos, com uma segunda se faltar geradora pedida em `mais=`. O mapa de células evita a consulta por dia dentro da fatia. Com `carregar_bordas_da_geometria=True`, a porta pode consultar as duas pontas externas sob demanda e memoriza o dono encontrado. Feriados, ausências e memos pertencem à montagem do chamador. `dias_falta` é **saída somada** e `datas_falta` é **saída concatenada**. Faltas por dia previsto exigem alimentar previsto e justificativas. O total de SQL e a duração dos dois leitores após a troca [nao verificado]. `app/ponto/turnos.py:3014`, `app/escala/alimentacao.py:54`, `app/escala/alimentacao.py:150`, `app/ponto/services/fechamento.py:120`, `app/ponto/services/fechamento.py:266`, `app/ponto/services/fechamento.py:335`, `app/ponto/motor_calculo_v2.py:2886`.
- **Montagem pronta para espelho.** `autoridade_do_periodo(colaborador, ini, fim, *, competencia=None)` já chama a porta e carrega feriados pelo vínculo de cada dia, inclusive no dia de margem de cada lado, folgas, previstos, justificativas, ausências que suprimem previsto e abonos de dia inteiro. Alimenta `_previsto_min` e `_intervalo_desc_min` para a janela toda, com uma consulta de folgas e uma carga adicional de todos os vínculos por pessoa, fora do laço. Feriados e ausências têm cargas próprias, e `get_motor_cct` consulta o switch a cada montagem. O ramo do espelho sem nenhuma vigência também tem comportamento próprio. `app/ponto/services/espelho.py:1021`, `app/ponto/services/espelho.py:1070`, `app/ponto/services/espelho.py:1115`, `app/ponto/services/espelho.py:1140`, `app/ponto/services/espelho.py:1179`, `app/ponto/services/espelho.py:1212`, `app/ponto/services/efeito_ausencia.py:28`, `app/escala/alimentacao.py:83`, `app/core/regua_cct.py:442`.
- **Encaixe proposto.** Os dois chamam `apurar_por_fatia` com a alimentação do próprio leitor. No Esmeril, a data da CCT passa a ser `fatia_ini`, com o vínculo da fatia e a cobertura de ausência inteira já usada pelo sinal. No vigia, fica `get_motor`, e a comparação usa os mesmos vínculos e a mesma geometria de cada lado, com consolidação por colaborador. Passar o motor final devolvido pela porta à janela inteira repetiria o defeito no lado da autoridade do vigia. `app/ponto/services/esmeril_espelho.py:167`, `app/ponto/services/espelho.py:1150`, `app/ponto/services/fechamento.py:201`, `app/ponto/services/fechamento.py:208`, `app/ponto/management/commands/vigiar_motor_autoridade.py:57`, `app/ponto/motor_calculo_v2.py:501`, `app/docs/BACKLOG.md:1809`.

## 3. Censo fechado das chamadas na cópia

| Classe | Resultado do censo |
|---|---|
| Escritor | `recalcular_fechamento_mes` chama a porta por vigência, com vínculo por fatia. O segundo `calcular_mes` do escritor é o ramo O85 sem vínculo, cuja soma fica restrita aos dias órfãos. `app/ponto/services/fechamento.py:413`, `app/ponto/services/fechamento.py:965`, `app/ponto/services/fechamento.py:1039`. |
| Leitor de rotina | Os dois alvos são os chamadores que passam um vínculo para uma janela que pode ter mais de um. O espelho já fatia quando há vigência e só chama direto no ramo sem vigência. O PDF lê o espelho. O `folha/export.py` ainda escolhe um ciclo pelo fim da competência para eventos do TXT e está fora do recorte. Esse sítio lê o ciclo diretamente, sem chamada a `calcular_mes`. `app/ponto/services/esmeril_espelho.py:165`, `app/ponto/management/commands/vigiar_motor_autoridade.py:51`, `app/ponto/services/espelho.py:1212`, `app/relatorios/pdf_espelho.py:240`, `app/folha/export.py:341`, `app/folha/export.py:388`. |
| Comando de obra | `diff_espelho_alimentacao` tem braços A/B com um vínculo, como controle do DIFF. Seu braço C amplia a lista usada na alimentação, mas `_motor` ainda faz uma chamada única com `esc`/`te`. `diff_extrato_parcial` reproduz o lado histórico, com a escala ativa, para comparar com `DiaPago`. São comandos por ato. `diff_reclassificar_partido`, `plano_b_no_dinheiro`, `folga_que_sumiu` e `desvio_o68b` instrumentam as chamadas do escritor. `app/ponto/management/commands/diff_espelho_alimentacao.py:41`, `app/ponto/management/commands/diff_espelho_alimentacao.py:107`, `app/relatorios/management/commands/diff_extrato_parcial.py:68`, `app/config/crons.py:1009`, `app/config/crons.py:1110`, `app/ponto/management/commands/diff_reclassificar_partido.py:139`, `app/ponto/management/commands/plano_b_no_dinheiro.py:80`, `app/ponto/management/commands/folga_que_sumiu.py:55`, `app/ponto/management/commands/desvio_o68b.py:79`. |
| Teste | Há chamadas diretas com vínculo único em fixtures de motor, como a de virada e a de intermitente. O selo atual do Esmeril tem assertivas para A4/A8, e a bateria de herança já tem casos por fatia e de vínculo único. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:213`, `app/ponto/tests/test_intermitente.py:44`, `app/ponto/tests/test_esmeril_espelho.py:48`, `app/ponto/tests/test_ramo2_heranca_vao.py:326`. |

## 4. Contrato de entrada

| | Esmeril | Vigia |
|---|---|---|
| Fonte, janela e unidade | Células e turnos do colaborador. Para A1/A6, batidas apuráveis com um dia de margem de cada lado e motor CCT. Janela da competência mais antiga ainda aberta com lastro de célula até ontem. Saída por **colaborador × assinatura**, em ocorrências e datas. `app/ponto/services/esmeril_espelho.py:38`, `app/ponto/services/esmeril_espelho.py:79`, `app/ponto/services/esmeril_espelho.py:101`, `app/ponto/services/esmeril_espelho.py:165`. | Batidas apuráveis de `hoje - --dias` até hoje, datas inclusivas. O padrão `31` alcança 32 datas civis. Motor de classe escolhida pelo vínculo, sem injeção CCT. Unidade do DIF é **minuto líquido por colaborador**, com classificação por classe do motor e um colaborador por entrada do total. `app/ponto/management/commands/vigiar_motor_autoridade.py:25`, `app/ponto/management/commands/vigiar_motor_autoridade.py:40`, `app/ponto/management/commands/vigiar_motor_autoridade.py:90`. |
| Universo e exclusões atuais | Na frota, ativos em empresa ativa e em rollout, com login no formato exigido e vigência hoje, excluídos os isentos. A consulta individual passa direto ao serviço e não reaplica esse filtro de frota. A1/A6 exigem célula na janela e vínculo com tipo no fim. Não há filtro de intermitente. Um buraco interno não tem guarda de vínculo por dia no cálculo antigo. Quem já está desligado fica fora da varredura de frota. `app/colaboradores/queries.py:24`, `app/colaboradores/queries.py:50`, `app/ponto/services/esmeril_espelho.py:101`, `app/ponto/services/esmeril_espelho.py:165`, `app/ponto/services/esmeril_espelho.py:231`, `app/api/views_mensageria.py:1815`. | `situacao='ativo'` e `isento_ponto=False`, sem o filtro de rollout do Esmeril. Pula se no fim falta vínculo ou tipo, se o `tipo_ciclo` final é intermitente ou se faltam batidas. Quem já está desligado fica fora, mesmo se trabalhou no começo da janela. Buracos internos e intermitência histórica ficam sujeitos à escala final no cálculo atual. `app/ponto/management/commands/vigiar_motor_autoridade.py:40`, `app/ponto/management/commands/vigiar_motor_autoridade.py:46`, `app/ponto/management/commands/vigiar_motor_autoridade.py:58`. |
| Escala da sonda | **538 medidos**, **122 colaboradores / 4.581 dias** com outro vínculo, **84 / 3.278** com outro tipo. `x_medida.txt:3`. | **497 medidos**, **41 colaboradores / 610 dias** com outro vínculo, **26 / 385** com outro tipo. `x_medida.txt:3`. |

A fonte de batidas apuráveis exclui as retratadas e inclui as pendentes de DP. A sonda conta exposição à escolha de vínculo ou tipo. Delta real de A1/A6, novo total DIF e efeito monetário da troca [nao verificado]. `app/ponto/turnos.py:2992`, `x_medida.txt:3`.

## 5. Matriz de REDs

São casos para o construtor escrever pela regra antes da mudança, exercitando a entrada dos dois leitores. Execução e resultado dos novos REDs [nao verificado]. `app/docs/LEIS.md:138`, `app/docs/CORTES.md:52`.

| Caso | Resposta da regra e assertiva do RED |
|---|---|
| **Troca no meio, tipos diferentes** | Cada jornada usa vínculo, tipo e marcos vigentes no seu dia. No Esmeril, apurar as duas fatias e só depois aplicar os limiares de recorrência à janela. No vigia, somar os minutos dos dois lados por colaborador após comparar a mesma cobertura por fatia. O RED precisa pegar o tipo final emprestado aos primeiros dias, inclusive se o contador agregado coincidir. `app/docs/BACKLOG.md:1809`, `app/ponto/services/fechamento.py:278`, `app/ponto/services/fechamento.py:413`, `app/ponto/services/esmeril_espelho.py:181`, `app/ponto/management/commands/vigiar_motor_autoridade.py:60`. |
| **Troca no meio, mesmo tipo** | Dois vínculos com o mesmo tipo e fases diferentes continuam respondendo por seus próprios dias. Monte um dia que é trabalho na fase antiga e folga na nova. O RED confere o vínculo por identidade e preserva a classificação desse dia pela fase antiga, mesmo com a mesma classe de motor. `app/ponto/services/fechamento.py:237`, `app/ponto/services/fechamento.py:330`, `app/ponto/services/fechamento.py:358`, `app/ponto/motor_calculo_v2.py:2613`. |
| **Turno cruza meia-noite na troca** | Pela L-085, `19:00–04:30` e `05:30–07:00`, com uma hora de pausa, dão **660 min na jornada iniciada na véspera**, uma vez. A volta da pausa fica nessa jornada mesmo se coincidir com o início do vínculo novo. O RED confere o dia publicado, a cobertura líquida do vigia e a ausência de duplicação nos períodos que alimentam A1/A6. `app/docs/LEIS.md:119`, `app/ponto/services/fechamento.py:350`, `app/ponto/tests/test_ramo2_heranca_vao.py:559`. |
| **Buraco entre vínculos** | Um par isolado de duas horas dentro do buraco fica fora de A1/A6 e de ambos os lados da comparação do vigia. O dia fica fora de `dias_cobertos` e sem falta prevista criada pelos leitores. As **120 min** continuam no tratamento O85 do escritor, em `horas_trabalhadas`. O RED inclui batida no buraco para distinguir a regra de uma janela simplesmente vazia. `app/ponto/services/fechamento.py:213`, `app/ponto/services/fechamento.py:330`, `app/ponto/services/fechamento.py:979`. |
| **Vínculo único** | Com vigência cobrindo a janela e a mesma alimentação, a composição de uma única fatia conserva A1/A6, minutos, DIF e RC. Um turno `08:00–17:00` com pausa `12:00–13:00` dá **480 min** em ambos os lados do vigia e **DIF 0**. Este é o controle de invariância da matriz. `app/ponto/services/fechamento.py:413`, `app/ponto/services/fechamento.py:421`, `app/ponto/management/commands/vigiar_motor_autoridade.py:65`, `app/ponto/management/commands/vigiar_motor_autoridade.py:75`, `app/ponto/tests/test_ramo2_heranca_vao.py:326`. |
| **Uma fatia intermitente** | No Esmeril, a fatia usa `MotorIntermitente`. Trabalho realizado continua apurável sem virar folga trabalhada pela ausência de previsão. Para o vigia, a decisão técnica proposta preserva o filtro de entrada pelo vínculo final. Se ele for regular, a fatia intermitente anterior fica fora **dos dois lados** da comparação e a regular permanece. Se o vínculo final for intermitente, a pessoa segue fora da rodada. O RED cobre os dois sentidos. `app/ponto/services/esmeril_espelho.py:165`, `app/ponto/motor_calculo_v2.py:2613`, `app/ponto/motor_calculo_v2.py:3949`, `app/ponto/management/commands/vigiar_motor_autoridade.py:46`, `.claude/skills/paradas-e-avais/SKILL.md:40`. |

## 6. Leis herdadas, pouso e teto [nao verificado]

- **Forma da cura.** L-001/L-002 e LEI-AKITA mandam consumir a autoridade existente. L-099 põe a divergência estrutural no Code e o cadastro faltante na lista do admin. L-085/O85 respondem às bordas. L-095 protege a lavra de dinheiro e L-110/L-114 separam RED pela regra da medida de exposição. A obra é mão única pelo caminho `ponto/`, com motor em zona inviolável e `!` para tocar o gravado de exportada. `app/docs/LEIS.md:59`, `app/docs/LEIS.md:115`, `app/docs/LEIS.md:119`, `app/docs/LEIS.md:124`, `app/docs/LEIS.md:138`, `app/docs/LEIS.md:159`, `app/docs/CORTES.md:646`, `CLAUDE.md:118`, `CLAUDE.md:158`, `CLAUDE.md:189`.
- **Vigia tem pouso próprio.** A linha da obra o classifica expressamente como instrumento. L-105 e o corte `RAIA-VERDE-POUSA` põem o produto primeiro e o instrumento em outro pouso. L-107 rege merge e deploy no mesmo ato. `app/docs/BACKLOG.md:1809`, `app/docs/LEIS.md:133`, `app/docs/LEIS.md:135`, `app/docs/CORTES.md:50`.
- **Teto 20.** A cura abre com `--limiar-min=15` e `--max-dif=20`. O limite é **mais de 20 colaboradores** com **`abs(DIF) > 15 min`**. Os 41 da sonda contam vínculos divergentes e não respondem a esse alarme. Manter o limiar e o teto é a decisão técnica proposta. Se a medição pela função real trouxer motivo para recalibrar o instrumento, o Code decide o ajuste técnico com a medida registrada. Regra nova exige corte literal do Ronald. `app/ponto/management/commands/vigiar_motor_autoridade.py:28`, `app/ponto/management/commands/vigiar_motor_autoridade.py:90`, `x_medida.txt:3`, `.claude/skills/paradas-e-avais/SKILL.md:40`, `app/docs/LEIS.md:140`.

## 7. Arquivos e obras em voo

**Duas fatias, dois pousos.** A primeira toca `app/ponto/services/esmeril_espelho.py` e os REDs de A1/A6, aproveitando `app/ponto/tests/test_esmeril_espelho.py`. A segunda toca `app/ponto/management/commands/vigiar_motor_autoridade.py` e os REDs do comando. Os dois alvos diretos estão livres no mapa fornecido. A porta de fechamento é dependência de leitura e consta em **FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO**, **PAR-PELO-TURNO** e **PREVISTO-ZERADO-SEM-GUARDA**. O adaptador do espelho está em **HJ-071**. `folha/export.py` cruza **FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO** e sua pergunta de lei pertence ao recorte do TXT. A decisão de desenho deste dossiê é concentrar o diff nos consumidores e seus REDs. `app/ponto/services/esmeril_espelho.py:79`, `app/ponto/tests/test_esmeril_espelho.py:48`, `app/ponto/management/commands/vigiar_motor_autoridade.py:25`, `app/docs/BACKLOG.md:1809`, `x_arquivos_em_voo.md:1`, `x_arquivos_em_voo.md:137`, `x_arquivos_em_voo.md:157`, `x_arquivos_em_voo.md:164`, `x_arquivos_em_voo.md:206`, `x_arquivos_em_voo.md:224`.

## 8. Perguntas de lei

**0. Abre.** A autoridade da fatia, a jornada na virada, o buraco e o pouso têm resposta escrita. O encaixe do vigia e a manutenção do teto são decisões técnicas no recorte atual. A pergunta do TXT fica na linha que já a registra. `app/docs/LEIS.md:60`, `app/docs/LEIS.md:119`, `app/ponto/services/fechamento.py:979`, `app/docs/LEIS.md:133`, `CLAUDE.md:199`, `.claude/skills/paradas-e-avais/SKILL.md:40`, `app/docs/BACKLOG.md:1809`.

## 9. Padrão

`padrao=single source of truth / um juiz por pergunta`. O mesmo laço de vigências que serve ao escritor responde pela régua do período para os dois consumidores. Cada leitor mantém a finalidade da sua saída. **Zero juízes novos.** `app/docs/PLANO-PADROES.md:53`, `app/docs/LEIS.md:146`, `app/ponto/services/fechamento.py:182`, `app/ponto/services/fechamento.py:201`.

O dossiê é de leitura estática. Hash Git da cópia, execução dos REDs e resultados pós-cura [nao verificado].

## 17/12 12:01 · sessao 163fb964ac0f · COBPARC-FUROS-LEITOR-PARCIAL · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: anexar os patches RED com três linhas de contexto | onde: x_3_brief_s2.txt:22

**O bloqueio de código foi corrigido.** `m5` e `m6` registram os vermelhos pedidos em s2. O bloqueio de entrega continua: o recorte traz as saídas dos testes, e os patches unificados exigidos em s1 e s2 ficam [nao verificado]. `x_4_laudo_anterior.txt:3–4`, `x_2_brief.txt:26–32`, `x_3_brief_s2.txt:22–26`, `x_9_red.txt:16–25`. [nao verificado]

### 1. O que a varredura colhe hoje

Colhe as **16 causas distintas** do classificador. As constantes produzidas no parcial também aparecem no legado, então a igualdade com `TIPO_POR_CAUSA`, sozinha, passa mesmo se a coleta das atribuições locais for retirada. `app/folha/causas.py:13–19`, `app/folha/causas.py:70–115`, `app/folha/causas.py:148–162`, `app/folha/tests/test_retrato_folha_quadros.py:369–379`.

| Forma | Sítios |
|---|---|
| Dicionário literal | `app/folha/causas.py:33` `indeterminado`, `app/folha/causas.py:36` `sem_furo`. |
| Keyword com literal | `app/folha/causas.py:70` `sem_previsao_escala`, `:73` `sem_escala`, `:85` `orfa_isolada`, `:89` `indeterminado`, `:95` `realizado_zero`, `:98` `sem_furo`, `:102` `adesao_zero`, `:105` `escala_fase_nao_declarada`, `:112` `dias_trocados`, `:115` `falta_real`. |
| Valores de `DA_REGUA` | `app/folha/causas.py:14` `escala_sem_folga_definida`, `:15` `escala_fase_deslocada`, `:16` `escala_horario_errado`, `:17` `escala_ciclo_errado`, `:18` `escala_intervalo_errado`, `:19` `escala_template_degenerado`. |
| Atribuição local com ternário | `app/folha/causas.py:148` `sem_previsao_escala` e `sem_escala`. |
| Atribuição local com literal | `app/folha/causas.py:152` `escala_fase_nao_declarada`, `:154` `indeterminado`, `:156` `orfa_isolada`, `:160` `sem_furo`, `:162` `indeterminado`. |
| Repasses | `app/folha/causas.py:79` keyword com `DA_REGUA[cls]`, `:150` atribuição com `DA_REGUA[cls]`, `:183` dicionário com o nome `causa`. |

Ficam fora da coleta a docstring, os textos de evidência, a comparação de `causa` e a condição `orfas` do ternário. A atribuição anotada é coberta com fonte sintética. `app/folha/causas.py:29–37`, `app/folha/causas.py:148`, `app/folha/causas.py:164–183`, `app/folha/tests/test_retrato_folha_quadros.py:327–329`.

### 2. Isenções e outras portas

- **As duas isenções são seguras na cópia.** O nome `causa` devolvido no dicionário vem dos ramos locais já colhidos. Os dois acessos a `DA_REGUA[cls]` têm guarda de pertinência e repassam os seis valores do literal. `app/folha/causas.py:13–19`, `app/folha/causas.py:77–80`, `app/folha/causas.py:147–162`, `app/folha/causas.py:183`.
- **O fechamento persiste e a lista exibe.** O fechamento atribui ao atributo `causa_espelho` o retorno do classificador ou `None` em caso de exceção, com persistência por `save()` ou `update()`. A lista repassa o JSON na chave `'causa'`, e o template lê `r.causa.causa`. O selo deve cobrar os valores no classificador. `app/ponto/services/fechamento.py:1323–1328`, `app/ponto/services/fechamento.py:1370`, `app/ponto/services/fechamento.py:1386`, `app/ponto/services/fechamento.py:1413`, `app/ponto/services/fechamento_lista.py:126`, `app/templates/ponto/_fech_linha.html:29–31`.
- **O retrato lê por tupla e escreve por chave.** Desempacota `(colaborador_id, causa_espelho)`, lê `.get('causa')`, grava por colaborador em `_out[_cid]` e usa o valor em `_tipo_cru`, que consulta `TIPO_POR_CAUSA`. As tuplas de previsto cego e faltas do dia e a chave `'causa'` do chamado de régua degenerada pertencem a outros diagnósticos, fora desse selo. `app/folha/retrato_folha.py:1171–1174`, `app/folha/retrato_folha.py:1254`, `app/folha/retrato_folha.py:425–427`, `app/escala/services/previsto_cego.py:114`, `app/escala/services/previsto_cego.py:236–253`, `app/ponto/services/faltas_de_hoje.py:67–70`, `app/escala/regua_defesa.py:72–76`.
- **Fila 1.** Se o classificador passar a criar valores por atributo, desempacotamento ou escrita em chave, inclusive mutação de `DA_REGUA`, o filtro de alvos `ast.Name` pode deixar essa escrita passar. São formas fora do escopo de s2. `app/folha/tests/test_retrato_folha_quadros.py:259–269`, `x_3_brief_s2.txt:19–20`.

### 3. Testes, ordem de visita e RED [nao verificado]

| Teste ou regra | O que o recorte e o código demonstram | [nao verificado]
|---|---|
| Atribuição simples e anotada | `m6` derruba o teste de `nova_simples`. `m2` derruba o de `nova_anotada` e o caso anotado de valor desconhecido. `app/folha/tests/test_retrato_folha_quadros.py:324–329`, `app/folha/tests/test_retrato_folha_quadros.py:353–358`, `x_9_red.txt:6–8`, `x_9_red.txt:19–25`. |
| Duas pontas e exclusão da condição | `m1` derruba a coleta da segunda ponta e as duas variantes do teste aninhado, que exige as três pontas. `m5` derruba as variantes de dict e keyword. O mesmo teste exige dict e keyword colhidos em ternário fora de valor de causa. `app/folha/tests/test_retrato_folha_quadros.py:331–350`, `x_9_red.txt:2–5`, `x_9_red.txt:16–18`. |
| Texto solto na condição | Esse teste isolado passa com a visita indevida à condição, pois a visita geral já ignora um literal solto. Seu vermelho em `m6` vem da perda da atribuição. O teste com dict e keyword é o que demonstra a correção de s2. `app/folha/tests/test_retrato_folha_quadros.py:253–269`, `app/folha/tests/test_retrato_folha_quadros.py:335–350`, `x_9_red.txt:16–25`. |
| Erro com linha e selo fonte → mapa | `m3` derruba os quatro casos que exigem `linha 2: Call`. `m4` derruba o selo que exige mapear a causa nova do parcial. O recorte registra 118 testes e `rc=0` na candidata. `app/folha/tests/test_retrato_folha_quadros.py:353–358`, `app/folha/tests/test_retrato_folha_quadros.py:369–374`, `x_9_red.txt:1`, `x_9_red.txt:9–15`. |

**A ordem preserva a visita fora das condições excluídas.** A fila começa na raiz e acrescenta todos os filhos na ordem de `ast.iter_child_nodes`. Ao processar a atribuição, o dict ou a keyword, `_colher` marca a raiz da condição e percorre recursivamente as duas pontas antes de a fila avançar. A condição, inclusive a de ternário aninhado, é descendente do nó que dispara a coleta e fica marcada antes de sair da fila. O `continue` impede enfileirar seus filhos. Fora dessas subárvores, a visita segue em largura como antes, até eventual erro de valor desconhecido previsto pelo contrato. `app/folha/tests/test_retrato_folha_quadros.py:230–269`, `x_2_brief.txt:18–19`, `x_3_brief_s2.txt:16`.

Reexecução local, identidade da cópia pelo hash e comportamento em produção [nao verificado].

_3761 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
