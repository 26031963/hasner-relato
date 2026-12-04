# CODEX-ESTADO

> Ultima resposta processada: **04/12/2026 10:23** · publicado em **04/12/2026 10:27** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 04/12 10:23 · sessao 266f4a24f60e · TELA-LINK-CALENDARIO · leitura · origem=Code

RESUMO: achado | proximo: reproduzir o RED da ida e do Voltar | onde: app/templates/colaboradores/partials/_calendario_grade.html:115

## 1. Onde a origem se perde

**A ida e a volta falham em pontos independentes.** A ficha carrega o calendário por HTMX, e o parcial inclui `_calendario_grade.html`. A pílula do dia é um `<a>` renderizado pelo Django com `{% url 'chamados:detalhe_local' dia.ticket_falta.pk %}`. Ela emite `/chamados/local/<pk>/` sem query. A rota curta `/chamados/<id>/` é outra entrada. [app/templates/colaboradores/detalhe.html:213](/home/ronald/codex_ws/2100e10809b92aca21ff8984a64529ae3b81ebb5/app/templates/colaboradores/detalhe.html:213) · [app/templates/colaboradores/calendario_partial.html:68](/home/ronald/codex_ws/2100e10809b92aca21ff8984a64529ae3b81ebb5/app/templates/colaboradores/calendario_partial.html:68) · [app/templates/colaboradores/partials/_calendario_grade.html:115](/home/ronald/codex_ws/2100e10809b92aca21ff8984a64529ae3b81ebb5/app/templates/colaboradores/partials/_calendario_grade.html:115) · `app/chamados/urls.py:12,15`.

**O juiz lê `contexto_volta`.** É um envelope com `destino` e, quando presentes, filtros, colaborador, mês, ano, competência, posição e âncora. A leitura vem de `POST` numa requisição POST e de `GET` nas demais. Sem envelope, a precedência legada é `next_url`, `next`, `volta`, `voltar`. A tag `{% voltar %}` chama `destino_volta`. As tags `envelope_volta` e `next_para` empacotam a origem, e `next_para` hoje a deriva de `request.get_full_path()`. `app/core/respostas.py:32–44,76–106` · `app/core/templatetags/nav_extras.py:38–70` · `app/docs/CORTES.md:663`.

**A Central é escolhida antes de qualquer consulta ao juiz.** O detalhe local chama `url_chamados request.user` e entrega o resultado direto ao `href` do parcial `_voltar.html`. A tag escolhe `/chamados/painel/` para `is_staff` e `/chamados/meu-atendimento/` para os demais. Por isso, mesmo com um `contexto_volta` válido na ida, o botão atual continuaria apontando para a Central no caso staff. O detalhe GLPI repete o desenho. [app/templates/chamados/detalhe_local.html:12](/home/ronald/codex_ws/2100e10809b92aca21ff8984a64529ae3b81ebb5/app/templates/chamados/detalhe_local.html:12) · `app/core/templatetags/url_perfil.py:13–17` · `app/templates/core/_voltar.html:6` · `app/templates/chamados/detalhe.html:9`.

O relato registra o chamado 36424 em 01/11 para `col246` e o repouso `aea235ee5`. A matrícula é um campo distinto do PK que a rota recebe. A associação da matrícula 1219 com esse registro, o clique de 04/12 e o hash efetivo da cópia ficaram [nao verificado]. `app/docs/RELATO.md:597,17000` · `app/colaboradores/models.py:302` · `app/colaboradores/views.py:2013–2014`.

## 2. RED proposto

**Arquivo sugerido** `app/colaboradores/tests/test_volta_calendario_chamado.py`, classe `VoltaCalendarioChamadoTest(TestCase)`. A fixture usa um usuário staff/superuser autenticado, uma colaboradora com empresa, praça e posto e um único chamado local vivo, com `ticket_id_glpi` nulo e `contexto_json.data_turno = '2026-11-01'`. O teste existente de ticket fornece o modelo da fixture. A projeção do calendário encontra o chamado pelo dia e pelo estado vivo, independentemente de batidas ou disputa. `app/colaboradores/tests/test_calendario_ticket_falta.py:11–42` · `app/colaboradores/tests/test_calendario_sete_colunas.py:110–122,134–145` · `app/colaboradores/services/calendario.py:497–511,817` · `app/chamados/views.py:353–366`.

1. **`test_pilula_carrega_a_origem_da_competencia`**. Fazer GET real de `colaboradores:calendario_ponto` com `mes=11&ano=2026&modo=competencia`. Extrair o `href` da pílula de 01/11 e separar caminho e query. O caminho deve resolver para `chamados:detalhe_local` da fixture. A query deve conter `contexto_volta`, cujo destino efetivo deve ser a ficha da mesma colaboradora com `mes=11`, `ano=2026` e `modo=competencia`. O perfil lê esses filtros ao carregar o calendário. Falha prevista hoje na presença do envelope. `app/colaboradores/views.py:2005–2019,2039` · `app/templates/colaboradores/partials/_calendario_grade.html:115` · `app/templates/colaboradores/detalhe.html:215` · `app/templates/core/_drawer_generico.html:144–150`.
2. **`test_detalhe_honra_a_origem_da_competencia`**. Abrir o detalhe com origem conhecida, usando o empacotador existente para preparar a entrada do teste. Extrair o `href` do botão do cabeçalho e comparar rota, PK e filtros com a ficha esperada. O teste independente expõe a falha do botão mesmo quando o teste da ida para no primeiro assert. No percurso integrado, seguir o `href` real da pílula e depois o `href` do “Voltar”. Falha prevista hoje no caminho de retorno, que é a Central para o usuário da fixture. `app/core/templatetags/nav_extras.py:51–56` · `app/chamados/views.py:547–549` · `app/templates/chamados/detalhe_local.html:12` · `app/templates/core/_voltar.html:6`.

RED descrito por leitura, com execução do percurso Django/Chromium [nao verificado].

## 3. Censo dos links e aberturas

Unidade de contagem é o **ponto que emite a URL ou dispara a abertura** nos templates de produção e no JS. Uma linha repetida em cards, um parcial reutilizado e vários botões que chamam o mesmo emissor contam uma vez cada. A coluna “Juiz” indica se `destino_volta` participa do caminho indicado. Parâmetros de seleção como `foco`, `colab_id` e `modo` são mostrados como seleção do destino. `app/templates/chamados/painel_gestao.html:493–498,531–537` · `app/templates/folha/_retrato_o_que_fazer.html:70–79` · `app/core/respostas.py:76–106`.

| Grupo | Pontos | Evidência |
|---|---:|---|
| Detalhe, foco num chamado e painel de chamado individual | 12 | `app/templates/colaboradores/partials/_calendario_grade.html:115` · `app/templates/ponto/espelho.html:236` · `app/templates/ponto/turnos_abertos.html:135` · quadro abaixo |
| Âncoras para seções ou ações GET de `/chamados/` | 35 | `app/templates/base.html:173` · `app/templates/chamados/detalhe_local.html:209` · quadro abaixo |
| Fio, gavetas e navegação interna via JS ou HTMX | 21 | `app/templates/chamados/painel_gestao.html:416,496,531` · quadro abaixo |
| Montagem em JS estático | 0 na leitura | `app/static/sw.js:88–108` · `app/static/js/geo-colab-map.js:48` |
| **Universo de links e aberturas** | **68** | Soma dos três quadros |
| GET auxiliares de dados | 3 | `app/templates/chamados/painel_gestao.html:14,302` · `app/templates/core/_copiloto.html:16,228` |
| **Universo ampliado com GET auxiliares** | **71** | **68 + 3** |

### Detalhe, foco e painel individual — 12 pontos

| Ponto | Página que provoca a abertura e destino | Origem transportada / juiz |
|---|---|---|
| `app/templates/colaboradores/partials/_calendario_grade.html:115` | Ficha/aba Espelho, diagnóstico e relatório de Furos → detalhe local. Includes em `app/templates/colaboradores/calendario_partial.html:68`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:35`, `app/templates/relatorios/furos.html:42`. | Sem origem. Não. |
| `app/templates/colaboradores/partials/_drawer_diagnostico.html:8` | Diagnóstico → detalhe local de `falha_url`, produzido em `app/colaboradores/services/drawer.py:125–130`. | Sem origem. Não. |
| `app/templates/chamados/partials/_busca_arquivados.html:41` | Arquivo da Central → detalhe local. Abertura em `app/templates/chamados/painel_gestao.html:416`. | Sem origem. Não. |
| `app/templates/chamados/partials/_meus_arquivados.html:27` | Meu Atendimento → Meu Arquivo → detalhe local. Abertura em `app/templates/chamados/meu_atendimento.html:45`. | Sem origem. Não. |
| `app/templates/chamados/partials/tabela_chamados.html:43` | Lista parcial GLPI → detalhe GLPI. A rota está registrada em `app/chamados/urls.py:14` e renderiza em `app/chamados/views.py:309–337`. O relato registra a ausência de chamador em template/JS. `app/docs/RELATO.md:10620`. | Sem origem. Não. |
| `app/templates/chamados/fio_colaborador.html:287` | Fio completo → detalhe GLPI. | Sem origem. Não nesse link. |
| `app/templates/chamados/partials/modal_fio.html:723` | Modal do fio → detalhe GLPI em nova aba. | Sem origem. Não. |
| `app/templates/chamados/partials/painel_chamado_turno.html:87` | Painel lateral aberto por Turnos Abertos ou pelo Retrato → “Abrir página completa”, detalhe local. `app/templates/ponto/turnos_abertos.html:135` · `app/folha/portas_retencao.py:54–55`. | Sem origem. Não. |
| `app/templates/ponto/espelho.html:236` | Espelho → Central com colaborador, chamado em foco e âncora. | Só seleção do destino. Não. |
| `app/templates/core/_copiloto.html:403,565,573` | Pauta ancorada em chamado → Central com `foco` e `pauta`. | Só seleção do destino. Não. |
| `app/templates/ponto/turnos_abertos.html:78,135–137` | Clicar no turno → GET e injeção do painel lateral do chamado. Render em `app/chamados/views.py:341–350`. | Sem origem. Não. |
| `app/templates/folha/_retrato_o_que_fazer.html:71–79` | “O que fazer” na gaveta do Retrato → painel do chamado causal ou modal do fio, pelo mesmo handler com `p.href`. Fontes em `app/folha/portas_retencao.py:55,175–181` e `app/folha/retrato_folha.py:999–1002,1021–1050`. | Sem origem. Não. |

### Âncoras para outras rotas do namespace — 35 pontos

As linhas agrupam emissores com o mesmo comportamento. Cada número de linha é um ponto, salvo indicação de ramo na mesma âncora.

| Pontos | Origem da navegação e destino | Juiz |
|---|---|---|
| `app/templates/base.html:173` | Menu da casca de gestão → Central. | Não. |
| `app/templates/chamados/form_abertura.html:7` · `app/templates/chamados/detalhe.html:9` · `app/templates/chamados/detalhe_local.html:12` | Abertura e detalhes → Central ou Meu Atendimento pelo perfil. | Não. |
| `app/templates/chamados/detalhe_local.html:209` | Detalhe local → `ir_para_ausencia`. O GET registra ciência e encaminha para Ausências, ou volta ao detalhe na recusa de acesso. `app/chamados/views.py:1512–1537`. | Não. |
| `app/templates/chamados/disputa_admin.html:6` · `app/templates/chamados/fio_colaborador.html:12,18` | Disputas → fio. Fio → Disputas ou Regularização. | Não nessas idas. |
| `app/templates/chamados/regularizacao_editar.html:74` · `app/templates/chamados/regularizacao_painel.html:38,45` | Lote → painel de regularização. Painel → lote ou fio. | Não. |
| `app/templates/chamados/meu_atendimento.html:48,122,139` · `app/templates/chamados/painel_gestao.html:14` · `app/templates/chamados/partials/tabela_chamados.html:61` | Meu Atendimento, Central e tabela GLPI vazia → abertura. | Não. |
| `app/templates/core/_d2_alertas.html:13` · `app/templates/core/_painel_card.html:45,70` | Alerta de emergência e badges de posto/colaborador → Central, com busca nos badges. | Não. |
| `app/templates/core/dashboard2.html:130,137` · `app/templates/core/dashboard_colaborador.html:81,97,121` · `app/templates/core/dashboard_colaborador_v2.html:66,78,82` | Dashboards → Meu Atendimento, abertura ou regularização. | Não. |
| `app/templates/ponto/bater_ponto.html:167,197` · `app/templates/ponto/partials/painel_justificativa.html:80,102` | Bater ponto → abertura. Painel da justificativa → Central filtrada ou abertura. | Não. |
| `app/templates/escala/cadastro_x_realidade.html:31` | Cadastro × Realidade → Central do colaborador nas assinaturas C10/A10. `app/escala/services/cadastro_realidade.py:15,782–784,808–809`. | Não. |
| `app/templates/chamados/fio_colaborador.html:10` | “Voltar” do fio → origem recebida ou Central. | Sim, na view. `app/chamados/views.py:686–704`. |
| `app/templates/comunicados/console.html:5` | “Voltar” do console → Central quando veio de Chamados. | Sim, na view, inclusive no apelido `chamados`. `app/comunicados/views.py:94–101,123–128`. |
| `app/templates/colaboradores/detalhe.html:9` | “Voltar” da ficha → fio quando entrou pelo histórico de espelhos do fio. O histórico põe `next` à mão na ida. `app/templates/chamados/fio_colaborador.html:42–43`. | Sim, via `{% voltar %}` na ficha. `app/core/templatetags/nav_extras.py:38–42`. |

### Fio, gavetas e navegação interna — 21 pontos

| Pontos | Origem da navegação e destino | Origem transportada / juiz |
|---|---|---|
| `app/templates/chamados/painel_gestao.html:531` | Central → modal do fio. A lista, o resumo e o Raio-X passam o colaborador e, quando disponível, o chamado em foco. `app/templates/chamados/partials/_lista_chamados.html:42` · `app/templates/chamados/partials/_lista_resumo.html:53,60` · `app/templates/chamados/painel_gestao.html:537,625`. | Sem origem no GET. Não. |
| `app/templates/colaboradores/fila_solicitacoes_beneficio.html:119,122` | Fila VA/VT → modal do fio em `modo=beneficio`. | Sem origem no GET. Não. |
| `app/templates/chamados/painel_gestao.html:493–496` | Central → ficha completa do fio. | `next` manual com `pathname+search`. Juiz no destino, em `app/chamados/views.py:689`. |
| `app/templates/chamados/painel_gestao.html:408` | Central → mesma página, trocando lista/resumo. | Query da tela. Não. |
| `app/templates/chamados/painel_gestao.html:14,416,633` · `app/templates/chamados/meu_atendimento.html:45` | Central → prévia em lote, arquivo ou Raio-X. Meu Atendimento → Meu Arquivo. | Sem origem. Não. |
| `app/templates/chamados/partials/_raiox_lente.html:5` · `app/templates/chamados/partials/_busca_arquivados.html:64` · `app/templates/chamados/partials/_meus_arquivados.html:45` | Recarga do Raio-X ou da busca dentro da gaveta. | Filtros da consulta. Não. |
| `app/templates/chamados/painel_gestao.html:128,157,170,180,448,674` | Central → recarga HTMX da lista por busca, urgência, empresa, praça, verbo ou limpeza do colaborador. | Filtros da consulta. Não. |
| `app/templates/chamados/partials/_lista_resumo.html:12,17` · `app/templates/chamados/partials/_paginacao_chamados.html:6,11` | Central → anterior/próxima no resumo e na lista. | Filtros e página. Não. |

Os três GET auxiliares são contagem do lote, placar e proposta do Copiloto, todos sem origem de volta. No modal, os `action` de detalhe local são POST. Quatro deles carregam o campo `contexto_volta` para a captura do formulário. Já a resposta rápida do painel de Turnos faz POST sem esse campo. Esses caminhos de ação explicam ocorrências adicionais na busca textual. `app/templates/chamados/painel_gestao.html:14,302` · `app/templates/core/_copiloto.html:16,208,228` · `app/templates/chamados/partials/modal_fio.html:588–589,604–605,613–614,636–637` · `app/templates/chamados/partials/painel_chamado_turno.html:68–82` · `app/templates/core/_posicao_volta.html:54–56,94–107`.

## 4. A catraca da TELA

- **Templates.** `test_templates_leem_a_volta_pela_tag` percorre `app/templates/**/*.html`, extrai expressões Django e acusa leituras cruas de `request.GET` ou `request.POST` para os cinco nomes de volta. Um `{% url %}` sem envelope, um `_voltar.html` alimentado direto pelo padrão e um `fetch` com URL literal passam por essa verificação. JavaScript dentro de `<script>` só entra no teste se tiver uma expressão Django que case com o padrão. `app/core/tests/test_selo_volta_ao_contexto.py:11–14,172–185`.
- **Portas Python.** `test_catraca_por_identidade_e_ramo` segue por AST os retornos e delegações das 75 identidades cadastradas. Verifica saídas HTTP e a passagem por `resposta_acao` com `volta_padrao` nos ramos migrados. Outro método coteja as 75 identidades com 76 entradas do URLconf de CI. Os dois métodos de leitura estática rodaram e passaram. `app/core/tests/test_selo_volta_ao_contexto.py:86–168,172–212`.
- **Como fazer morder.** Reaproveitar a extração de `.js`, `<script>` e handlers inline de `core/selo_js.py`, preservando os offsets de origem. Ligar cada abertura que exige retorno ao ponto de navegação ou de carregamento do fragmento. Seguir URLs dadas por variável, `dataset` ou HTML, como `p.href` do Retrato. Para a pílula, para `location` e para um painel injetado, o selo deve rejeitar a variante que perde o envelope ou o monta manualmente. O teste de clique deve seguir a URL efetiva e conferir o `href` do “Voltar”, cobrindo tanto a emissão quanto o consumo. Usar o transporte de contexto existente com `destino_volta` como autoridade. `app/core/selo_js.py:26–29,42–46,59–71` · `app/templates/folha/_retrato_o_que_fazer.html:71–79` · `app/core/tests/test_volta_ao_contexto_chromium.py:11` · `app/docs/CORTES.md:663`.

## 5. Contraexemplos e leitores afetados

| Contraexemplo | O que a correção precisa provar e quem lê |
|---|---|
| **A ficha abriu em dezembro e a seta HTMX levou a novembro.** | O retorno usa os filtros da grade efetivamente exibida. As setas trocam o fragmento sem atualizar a URL da janela. O produtor já publica `mes`, `ano`, `modo`, intervalo e `dia`. Exercitar também `competencia`, segunda quinzena, semana e intervalo customizado. `app/templates/colaboradores/calendario_partial.html:42–68` · `app/colaboradores/services/calendario.py:232–279,906–919`. |
| **Mesma pílula na aba Espelho, no diagnóstico ou em Furos.** | A ficha é uma página e `calendario_ponto` é um parcial. A aba Espelho reabre com `_abrir_volta=calendario-<pk>` no hospedeiro, que reaplica a query. O diagnóstico inclui a grade em fita e tem o link independente `falha_url`. Furos usa `include … only`, que hoje entrega só `dias` e `resumo`. Usar `next_para` sozinho nesses três includes pode apontar para o endpoint do fragmento ou emitir a URL sem origem quando o `request` não chega. `app/colaboradores/views.py:2005–2006,2039` · `app/templates/core/_drawer_generico.html:93–115,144–166` · `app/templates/colaboradores/partials/painel_colaborador.html:182` · `app/templates/colaboradores/partials/_drawer_diagnostico.html:8,35` · `app/templates/relatorios/furos.html:42` · `app/core/templatetags/nav_extras.py:51–70`. |
| **Acesso direto, `app=1`, GLPI e alias curto de um chamado local.** | Cobrir o padrão por perfil no acesso direto e a condição que esconde o botão com `app=1`. Mesmo com origem na query, o detalhe GLPI hoje ignora a entrada. O alias curto de um chamado local redireciona por PK e perde a query antes do detalhe. A validação de destino já tem prova para entrada externa e URL do próprio host. `app/core/templatetags/url_perfil.py:13–17` · `app/templates/core/_voltar.html:6` · `app/templates/chamados/detalhe.html:9` · `app/chamados/views.py:213–216` · `app/core/tests/test_destino_volta.py:16–71`. |
| **A pílula passa a ter query e o selo antigo deixa de reconhecê-la.** | O teste atual exige o `href` nu na regex e numa asserção literal. Seu contrato sobre a presença da pílula pode comparar o `path`. O RED novo deve conferir o envelope e o retorno efetivo. `app/colaboradores/tests/test_calendario_mostra_o_carro.py:68–85,186–191`. |
| **Reuso de `volta_url`, do empacotador ou do juiz.** | `volta_url` da view do calendário e do diagnóstico abastece formulários de feriado, inversão/retrato e Resolver dia. O capturador compartilhado atua em formulários e HTMX nas duas cascas. `next_para` já serve Ranking de Furos. O juiz também atende o POST do detalhe, fio, comunicados, ausências e WebView. A mudança proposta liga o `href` da pílula e o botão do detalhe ao contrato existente. `app/colaboradores/views.py:2029–2038` · `app/colaboradores/services/drawer.py:162` · `app/templates/colaboradores/partials/_calendario_grade.html:98,135,140` · `app/templates/base.html:400` · `app/templates/base_app.html:155` · `app/templates/relatorios/ranking_furos.html:69` · `app/chamados/views.py:413–415,689` · `app/comunicados/views.py:98` · `app/ponto/views.py:728` · `app/core/views.py:1273` · `app/api/views.py:3068`. |

`LEI-AKITA: origem=app/templates/colaboradores/partials/_calendario_grade.html:115, testemunha=app/core/respostas.py:76, RED=VoltaCalendarioChamadoTest proposto [nao verificado], quem-mais-le=ficha/aba Espelho, diagnóstico, Furos e leitores da tabela acima, juizes novos=0, padrao=single source of truth` · `CLAUDE.md:57–64` · `app/docs/PLANO-PADROES.md:53–59`.

## 04/12 10:23 · sessao 7b50de3412e7 · E4C-F8-FILA-POS-POUSO · sonda · origem=Code

RESUMO: vermelho | proximo: apurar as divergências de marco e repetir a sonda em leitura | onde: app/chamados/services/materializacao.py:595

A sonda fica **inconclusiva** pela regra do pedido. O recorte contém 17 registros `ERROR`, todos da operação `tipo_marco_divergente`, e imprime os três `TOTAL`. Nesse ramo, o código cria a `Exception` para registrar a divergência e segue até o `return`. O logger usa `exc_info=True`, o que explica `NoneType: None` nessas linhas. O código de saída, o isolamento `REPEATABLE READ` e a confirmação independente em produção ficam [nao verificado]. [materializacao.py:595](app/chamados/services/materializacao.py#L595) · [observ.py:79](app/core/observ.py#L79) · [sonda_leitura.sh:249](bin/sonda_leitura.sh#L249)

## 1. Saída crua por empresa

Transcrição literal das linhas de dados e dos totais do recorte fornecido. O código da `sonda.py` identificada pelo envelope fica [nao verificado]. [sonda_leitura.sh:219](bin/sonda_leitura.sh#L219)

**Empresa 2**

```text
empresa=2 colab=265 dia=2026-10-31 pergunta=52184 tipo_resposta=escolha motivo=batida_fora_escala_grave segura_folha=sim
empresa=2 colab=277 dia=2026-10-28 pergunta=51243 tipo_resposta=hora motivo=intervalo_saida segura_folha=nao
empresa=2 colab=288 dia=2026-10-22 pergunta=48871 tipo_resposta=hora motivo=saida_sem_entrada segura_folha=sim
empresa=2 colab=288 dia=2026-10-30 pergunta=51876 tipo_resposta=hora motivo=saida_sem_entrada segura_folha=sim
empresa=2 colab=300 dia=2026-10-22 pergunta=48877 tipo_resposta=hora motivo=saida_sem_entrada segura_folha=nao
empresa=2 colab=363 dia=2026-10-22 pergunta=48891 tipo_resposta=hora motivo=orfao_14h segura_folha=sim
empresa=2 colab=407 dia=2026-10-21 pergunta=47199 tipo_resposta=hora motivo=orfao_14h segura_folha=sim
empresa=2 colab=407 dia=2026-10-29 pergunta=51727 tipo_resposta=hora motivo=saida_sem_entrada segura_folha=sim
empresa=2 colab=407 dia=2026-11-02 pergunta=53458 tipo_resposta=hora motivo=orfao_14h segura_folha=sim
empresa=2 colab=446 dia=2026-10-24 pergunta=49867 tipo_resposta=hora motivo=orfao_14h segura_folha=nao
empresa=2 colab=451 dia=2026-10-21 pergunta=46703 tipo_resposta=hora motivo=saida_sem_entrada segura_folha=sim
empresa=2 colab=451 dia=2026-10-23 pergunta=49422 tipo_resposta=hora motivo=saida_sem_entrada segura_folha=sim
empresa=2 colab=451 dia=2026-10-25 pergunta=50179 tipo_resposta=hora motivo=saida_sem_entrada segura_folha=sim
empresa=2 colab=451 dia=2026-10-27 pergunta=50883 tipo_resposta=hora motivo=saida_sem_entrada segura_folha=sim
empresa=2 colab=516 dia=2026-10-22 pergunta=49125 tipo_resposta=hora motivo=saida_sem_entrada segura_folha=sim
empresa=2 colab=552 dia=2026-11-14 pergunta=58093 tipo_resposta=hora motivo=orfao_14h segura_folha=sim
empresa=2 colab=583 dia=2026-10-25 pergunta=50223 tipo_resposta=hora motivo=saida_sem_entrada segura_folha=sim
empresa=2 colab=583 dia=2026-10-25 pergunta=50224 tipo_resposta=hora motivo=intervalo_saida segura_folha=sim
empresa=2 colab=583 dia=2026-10-25 pergunta=50225 tipo_resposta=hora motivo=intervalo_volta segura_folha=sim
empresa=2 colab=612 dia=2026-10-28 pergunta=51200 tipo_resposta=hora motivo=saida_sem_entrada segura_folha=sim
empresa=2 colab=622 dia=2026-10-24 pergunta=49931 tipo_resposta=hora motivo=orfao_14h segura_folha=sim
empresa=2 colab=723 dia=2026-10-22 pergunta=49020 tipo_resposta=hora motivo=intervalo_volta segura_folha=nao
empresa=2 colab=723 dia=2026-10-26 pergunta=50389 tipo_resposta=hora motivo=intervalo_volta segura_folha=nao
empresa=2 colab=787 dia=2026-10-23 pergunta=49527 tipo_resposta=hora motivo=orfao_14h segura_folha=sim
empresa=2 colab=789 dia=2026-10-25 pergunta=50273 tipo_resposta=hora motivo=orfao_14h segura_folha=nao
empresa=2 colab=821 dia=2026-10-24 pergunta=49637 tipo_resposta=hora motivo=orfao_14h segura_folha=nao
empresa=2 colab=924 dia=2026-10-22 pergunta=49060 tipo_resposta=hora motivo=orfao_14h segura_folha=sim
empresa=2 colab=961 dia=2026-10-24 pergunta=49628 tipo_resposta=hora motivo=orfao_14h segura_folha=sim
empresa=2 colab=964 dia=2026-10-23 pergunta=49567 tipo_resposta=hora motivo=orfao_14h segura_folha=nao
empresa=2 colab=967 dia=2026-10-21 pergunta=47154 tipo_resposta=hora motivo=orfao_14h segura_folha=nao
empresa=2 colab=967 dia=2026-10-22 pergunta=49092 tipo_resposta=hora motivo=orfao_14h segura_folha=nao
empresa=2 colab=981 dia=2026-10-23 pergunta=49149 tipo_resposta=escolha motivo=batida_fora_escala_grave segura_folha=nao
empresa=2 colab=1014 dia=2026-11-01 pergunta=53012 tipo_resposta=hora motivo=saida_sem_entrada segura_folha=sim
empresa=2 colab=1014 dia=2026-11-03 pergunta=53365 tipo_resposta=hora motivo=saida_sem_entrada segura_folha=sim
TOTAL empresa=2 passivo_sem_linha=34
```

**Empresa 3**

```text
empresa=3 colab=129 dia=2026-10-25 pergunta=50169 tipo_resposta=hora motivo=saida_sem_entrada segura_folha=sim
empresa=3 colab=152 dia=2026-10-25 pergunta=50171 tipo_resposta=hora motivo=saida_sem_entrada segura_folha=nao
empresa=3 colab=152 dia=2026-10-25 pergunta=50172 tipo_resposta=hora motivo=intervalo_saida segura_folha=nao
empresa=3 colab=152 dia=2026-10-25 pergunta=50173 tipo_resposta=hora motivo=intervalo_volta segura_folha=nao
empresa=3 colab=152 dia=2026-10-25 pergunta=50174 tipo_resposta=hora motivo=orfao_14h segura_folha=nao
empresa=3 colab=502 dia=2026-10-28 pergunta=51185 tipo_resposta=hora motivo=orfao_14h segura_folha=sim
empresa=3 colab=752 dia=2026-10-21 pergunta=46724 tipo_resposta=hora motivo=saida_sem_entrada segura_folha=nao
empresa=3 colab=996 dia=2026-10-21 pergunta=46755 tipo_resposta=hora motivo=saida_sem_entrada segura_folha=sim
TOTAL empresa=3 passivo_sem_linha=8
```

**Empresa 4**

```text
TOTAL empresa=4 passivo_sem_linha=0
```

## 2. Contagem por empresa e `segura_folha`

Contagem por linha do recorte transcrito. O universo impresso é **42**, pela soma `34 + 8 + 0`. A completude desse universo em produção fica [nao verificado].

| Empresa | `sim` | `nao` | `TOTAL` |
|---|---:|---:|---:|
| 2 | 23 | 11 | 34 |
| 3 | 3 | 5 | 8 |
| 4 | 0 | 0 | 0 |
| **Universo** | **26** | **16** | **42** |

## 3. col407 em 29/10

**Aparece com `segura_folha=sim`** no recorte da empresa 2, em `2026-10-29`, pergunta `51727`, `tipo_resposta=hora` e `motivo=saida_sem_entrada`. O aval também registra essa pergunta como bloqueio da competência 11. [PROMPTS.md:3483](app/docs/PROMPTS.md#L3483)

## 4. Erros literais

O recorte traz 17 pares `ERROR` / `NoneType: None`, transcritos abaixo. Traceback adicional e erro terminal da sonda ficam [nao verificado]. [materializacao.py:598](app/chamados/services/materializacao.py#L598) · [observ.py:79](app/core/observ.py#L79)

```text
2026-12-04 10:18:24,304 ERROR chamados.materializacao best-effort falhou: operacao=tipo_marco_divergente motivo=intervalo_saida pergunta_id=59773 resposta=21:00 tipo_pelo_motivo=S causa=Exception('marcos_faltantes=S x ata=E')
NoneType: None
2026-12-04 10:18:24,305 ERROR chamados.materializacao best-effort falhou: operacao=tipo_marco_divergente motivo=intervalo_saida pergunta_id=59775 resposta=21:00 tipo_pelo_motivo=S causa=Exception('marcos_faltantes=S x ata=E')
NoneType: None
2026-12-04 10:18:24,306 ERROR chamados.materializacao best-effort falhou: operacao=tipo_marco_divergente motivo=orfao_14h pergunta_id=58591 resposta=18:28 tipo_pelo_motivo=S causa=Exception('marcos_faltantes=S x ata=E')
NoneType: None
2026-12-04 10:18:24,310 ERROR chamados.materializacao best-effort falhou: operacao=tipo_marco_divergente motivo=intervalo_saida pergunta_id=60580 resposta=02:38 tipo_pelo_motivo=S causa=Exception('marcos_faltantes=S x ata=E')
NoneType: None
2026-12-04 10:18:24,327 ERROR chamados.materializacao best-effort falhou: operacao=tipo_marco_divergente motivo=intervalo_saida pergunta_id=57984 resposta=15:00 tipo_pelo_motivo=S causa=Exception('marcos_faltantes=S x ata=E')
NoneType: None
2026-12-04 10:18:24,338 ERROR chamados.materializacao best-effort falhou: operacao=tipo_marco_divergente motivo=intervalo_saida pergunta_id=50176 resposta=17:00 tipo_pelo_motivo=S causa=Exception('marcos_faltantes=S x ata=E')
NoneType: None
2026-12-04 10:18:24,339 ERROR chamados.materializacao best-effort falhou: operacao=tipo_marco_divergente motivo=intervalo_saida pergunta_id=55541 resposta=17:00 tipo_pelo_motivo=S causa=Exception('marcos_faltantes=S x ata=E')
NoneType: None
2026-12-04 10:18:24,339 ERROR chamados.materializacao best-effort falhou: operacao=tipo_marco_divergente motivo=orfao_14h pergunta_id=55584 resposta=01:01 tipo_pelo_motivo=S causa=Exception('marcos_faltantes=S x ata=E')
NoneType: None
2026-12-04 10:18:24,349 ERROR chamados.materializacao best-effort falhou: operacao=tipo_marco_divergente motivo=intervalo_saida pergunta_id=58762 resposta=06:00 tipo_pelo_motivo=S causa=Exception('marcos_faltantes=S x ata=E')
NoneType: None
2026-12-04 10:18:24,357 ERROR chamados.materializacao best-effort falhou: operacao=tipo_marco_divergente motivo=intervalo_volta pergunta_id=58519 resposta=21:00 tipo_pelo_motivo=E causa=Exception('marcos_faltantes=E x ata=S')
NoneType: None
2026-12-04 10:18:24,371 ERROR chamados.materializacao best-effort falhou: operacao=tipo_marco_divergente motivo=intervalo_volta pergunta_id=60538 resposta=18:00 tipo_pelo_motivo=E causa=Exception('marcos_faltantes=E x ata=S')
NoneType: None
2026-12-04 10:18:24,411 ERROR chamados.materializacao best-effort falhou: operacao=tipo_marco_divergente motivo=intervalo_saida pergunta_id=56712 resposta=14:03 tipo_pelo_motivo=S causa=Exception('marcos_faltantes=S x ata=E')
NoneType: None
2026-12-04 10:18:24,412 ERROR chamados.materializacao best-effort falhou: operacao=tipo_marco_divergente motivo=intervalo_volta pergunta_id=60031 resposta=13:02 tipo_pelo_motivo=E causa=Exception('marcos_faltantes=E x ata=S')
NoneType: None
2026-12-04 10:20:57,107 ERROR chamados.materializacao best-effort falhou: operacao=tipo_marco_divergente motivo=orfao_14h pergunta_id=56940 resposta=13:03 tipo_pelo_motivo=S causa=Exception('marcos_faltantes=S x ata=E')
NoneType: None
2026-12-04 10:20:57,115 ERROR chamados.materializacao best-effort falhou: operacao=tipo_marco_divergente motivo=intervalo_volta pergunta_id=59341 resposta=05:07 tipo_pelo_motivo=E causa=Exception('marcos_faltantes=E x ata=S')
NoneType: None
2026-12-04 10:20:57,117 ERROR chamados.materializacao best-effort falhou: operacao=tipo_marco_divergente motivo=intervalo_saida pergunta_id=54251 resposta=15:00 tipo_pelo_motivo=S causa=Exception('marcos_faltantes=S x ata=E')
NoneType: None
2026-12-04 10:20:57,123 ERROR chamados.materializacao best-effort falhou: operacao=tipo_marco_divergente motivo=intervalo_saida pergunta_id=58307 resposta=14:30 tipo_pelo_motivo=S causa=Exception('marcos_faltantes=S x ata=E')
NoneType: None
```

## 04/12 10:22 · sessao c86965c13459 · - · - · origem=Ronald (tmux)

- A pílula do calendário usa `{% url 'chamados:detalhe_local' dia.ticket_falta.pk %}` e abre `/chamados/local/<pk>/` sem origem. O próprio “Voltar” de `detalhe_local.html` recebe a rota fixa da tag `url_chamados`, que retorna Central para staff e Meu Atendimento para os demais. O detalhe GLPI usa a mesma tag. O alias `/chamados/<id>/` ainda redireciona chamados locais sem repassar a query. `app/templates/colaboradores/partials/_calendario_grade.html:115`, `app/chamados/urls.py:12`, `app/chamados/urls.py:15`, `app/templates/chamados/detalhe_local.html:12`, `app/templates/chamados/detalhe.html:9`, `app/core/templatetags/url_perfil.py:13`, `app/chamados/views.py:214`.
- O juiz lê primeiro `contexto_volta`, com `destino` no envelope, e aceita como legado `next_url`, `next`, `volta`, `voltar`. A tag `voltar` consulta o juiz. A tag `next_para` serializa a origem de `request.get_full_path()`, que no calendário HTMX é a rota do fragmento. `app/core/respostas.py:32`, `app/core/respostas.py:37`, `app/core/respostas.py:76`, `app/core/templatetags/nav_extras.py:38`, `app/core/templatetags/nav_extras.py:52`, `app/core/templatetags/nav_extras.py:60`, `app/colaboradores/views.py:2039`.
- RED sugerido em `app/colaboradores/tests/test_volta_chamado_calendario.py`, classe `VoltaChamadoCalendarioTest` [nao verificado]. Fixture com gestor autenticado, empresa/posto/colaborador e um chamado sem GLPI, vivo, associado a `data_turno=2026-11-01`. GET no calendário da pessoa em `mes=11&ano=2026&modo=mes`, extrair o href real do chamado e conferir o envelope, abrir exatamente esse href e conferir o destino do “Voltar”. A ficha completa, com a mesma competência na query, carrega o calendário no lugar habitual. A segunda asserção também pode ser exercitada diretamente com um envelope válido para isolar a falha do detalhe. `app/colaboradores/tests/test_calendario_sete_colunas.py:112`, `app/colaboradores/tests/test_calendario_sete_colunas.py:138`, `app/colaboradores/services/calendario.py:497`, `app/chamados/views.py:357`, `app/templates/colaboradores/detalhe.html:215`, `app/templates/core/_drawer_generico.html:144`. O selo da pílula existente fixa o href puro e deve comparar o path sem apagar a prova nova da query. `app/colaboradores/tests/test_calendario_mostra_o_carro.py:68`, `app/colaboradores/tests/test_calendario_mostra_o_carro.py:186`.

| Universo principal | Pontos | Origem e juiz |
|---|---:|---|
| Detalhe local | 5 | Calendário `app/templates/colaboradores/partials/_calendario_grade.html:115`, diagnóstico `app/templates/colaboradores/partials/_drawer_diagnostico.html:8` com reverse em `app/colaboradores/services/drawer.py:128`, arquivo da Central `app/templates/chamados/partials/_busca_arquivados.html:41`, arquivos pessoais `app/templates/chamados/partials/_meus_arquivados.html:27`, painel de turno `app/templates/chamados/partials/painel_chamado_turno.html:87`. Todos sem origem e sem passagem pelo juiz. |
| Detalhe GLPI | 3 | Fio completo `app/templates/chamados/fio_colaborador.html:287`, modal do fio `app/templates/chamados/partials/modal_fio.html:723`, tabela legada `app/templates/chamados/partials/tabela_chamados.html:43`. Todos sem origem e sem passagem pelo juiz. A tabela é renderizada em `app/chamados/views.py:309` e `app/chamados/views.py:334`, via rota direta `app/chamados/urls.py:14`, registrada como sem chamador template/JS em `app/docs/RELATO.md:10620`. |
| Central com chamado em foco | 2 | Espelho `app/templates/ponto/espelho.html:236`; Pauta no copiloto `app/templates/core/_copiloto.html:565` com navegação `app/templates/core/_copiloto.html:573`. Levam ID/foco, sem origem e sem juiz. |
| Painel de chamado individual | 2 | Turnos Abertos `app/templates/ponto/turnos_abertos.html:135`; Retrato da Folha `app/templates/folha/_retrato_o_que_fazer.html:72`, com URL do painel em `app/folha/portas_retencao.py:55` e `app/folha/portas_retencao.py:175`. O mesmo ponto do Retrato pode abrir modal de fio `app/folha/retrato_folha.py:1000`, `app/folha/retrato_folha.py:1022`. Sem origem e sem juiz. |
| **Subtotal principal** | **12** | Pontos construtores, por evidências das linhas acima. |

| Demais entradas GET de Chamados | Pontos | Referências |
|---|---:|---|
| Âncoras explícitas | 28 | Menu/Central `app/templates/base.html:173`, `app/templates/core/_d2_alertas.html:13`, `app/templates/core/_painel_card.html:45`, `app/templates/core/_painel_card.html:70`; disputa, fio e regularização `app/templates/chamados/disputa_admin.html:6`, `app/templates/chamados/fio_colaborador.html:12`, `app/templates/chamados/fio_colaborador.html:18`, `app/templates/chamados/regularizacao_editar.html:74`, `app/templates/chamados/regularizacao_painel.html:38`, `app/templates/chamados/regularizacao_painel.html:45`; abertura `app/templates/chamados/meu_atendimento.html:48`, `app/templates/chamados/meu_atendimento.html:122`, `app/templates/chamados/meu_atendimento.html:139`, `app/templates/chamados/painel_gestao.html:14`, `app/templates/chamados/partials/tabela_chamados.html:61`; dashboards `app/templates/core/dashboard2.html:130`, `app/templates/core/dashboard2.html:137`, `app/templates/core/dashboard_colaborador.html:81`, `app/templates/core/dashboard_colaborador.html:97`, `app/templates/core/dashboard_colaborador.html:121`, `app/templates/core/dashboard_colaborador_v2.html:66`, `app/templates/core/dashboard_colaborador_v2.html:78`, `app/templates/core/dashboard_colaborador_v2.html:82`; ponto/justificativa `app/templates/ponto/bater_ponto.html:167`, `app/templates/ponto/bater_ponto.html:197`, `app/templates/ponto/partials/painel_justificativa.html:80`, `app/templates/ponto/partials/painel_justificativa.html:102`; ação GET que termina em Ausências `app/templates/chamados/detalhe_local.html:209`, `app/chamados/views.py:1512`. Sem origem e sem juiz. |
| Âncoras indiretas | 7 | Sem juiz na abertura `app/templates/chamados/form_abertura.html:7`, detalhes `app/templates/chamados/detalhe_local.html:12`, `app/templates/chamados/detalhe.html:9` e Cadastro x Realidade `app/templates/escala/cadastro_x_realidade.html:31` com `app/escala/services/cadastro_realidade.py:15`, `app/escala/services/cadastro_realidade.py:784`, `app/escala/services/cadastro_realidade.py:809`. Com juiz nos retornos do fio `app/templates/chamados/fio_colaborador.html:10`, `app/chamados/views.py:689`; Comunicados `app/templates/comunicados/console.html:5`, `app/comunicados/views.py:94`; ficha do colab quando iniciada no fio `app/templates/colaboradores/detalhe.html:9`, `app/templates/chamados/fio_colaborador.html:43`. |
| Navegações JS de página | 2 | Modo da própria Central `app/templates/chamados/painel_gestao.html:408`, sem juiz; Central → fio completo `app/templates/chamados/painel_gestao.html:496`, `next` feito no JS e juiz só na chegada `app/chamados/views.py:689`. |
| Gavetas do fio | 2 | Central `app/templates/chamados/painel_gestao.html:531`, fila de benefícios `app/templates/colaboradores/fila_solicitacoes_beneficio.html:119`. Sem origem e sem juiz. |
| Seções da Central e Meu Atendimento | 7 | Prévia de lote, busca de arquivo e Raio-X `app/templates/chamados/painel_gestao.html:14`, `app/templates/chamados/painel_gestao.html:416`, `app/templates/chamados/painel_gestao.html:633`; arquivos próprios `app/templates/chamados/meu_atendimento.html:45`; filtros dessas seções `app/templates/chamados/partials/_raiox_lente.html:5`, `app/templates/chamados/partials/_busca_arquivados.html:64`, `app/templates/chamados/partials/_meus_arquivados.html:45`. Sem origem e sem juiz. |
| Navegação de lista da Central por GET parcial | 10 | Barra de filtros, pilha de verbos e desfazer filtro `app/templates/chamados/painel_gestao.html:128`, `app/templates/chamados/painel_gestao.html:157`, `app/templates/chamados/painel_gestao.html:170`, `app/templates/chamados/painel_gestao.html:180`, `app/templates/chamados/painel_gestao.html:448`, `app/templates/chamados/painel_gestao.html:674`; paginação relativa `app/templates/chamados/partials/_paginacao_chamados.html:6`, `app/templates/chamados/partials/_paginacao_chamados.html:11`, `app/templates/chamados/partials/_lista_resumo.html:12`, `app/templates/chamados/partials/_lista_resumo.html:17`. Sem origem e sem juiz. |
| **Subtotal complementar** | **56** | Pontos construtores, por evidências das linhas acima. |
| **Total** | **68** | 12 principais e 56 complementares, por evidências das linhas acima. |

O placar JSON e a contagem de lote são consultas de dados. Os POST de `modal_fio` e `painel_chamado_turno` usam rota do detalhe, mas são ações. O Raio-X da exportação tem link gerado em Python direto no `HttpResponse`, fora do universo de construção em `.html` e JS. `app/templates/chamados/painel_gestao.html:14`, `app/templates/chamados/painel_gestao.html:302`, `app/templates/chamados/partials/modal_fio.html:588`, `app/templates/chamados/partials/modal_fio.html:604`, `app/templates/chamados/partials/modal_fio.html:613`, `app/templates/chamados/partials/modal_fio.html:636`, `app/templates/chamados/partials/painel_chamado_turno.html:68`, `app/folha/views.py:694`.

A catraca procura leitura crua de volta dentro de expressões Django e inspeciona saídas HTTP das 75 identidades Python por AST. A captura de contexto em JS atua sobre formulário via FormData/HTMX e os attrs `data-volta-*`, de modo que um href de navegação continua intacto. Para morder, estender o inventário às construções e aos destinos de navegação em scripts, atributos inline e JS estático, seguindo URLs resolvidas de dados. Exercitar no navegador o clique JS e comparar a origem no pedido e o “Voltar” recebido. Usar a remoção do envelope em uma URL da fixture como controle vermelho. `app/core/tests/test_selo_volta_ao_contexto.py:10`, `app/core/tests/test_selo_volta_ao_contexto.py:171`, `app/core/tests/test_selo_volta_ao_contexto.py:187`, `app/templates/core/_posicao_volta.html:54`, `app/templates/core/_posicao_volta.html:94`.

A grade atende ainda diagnóstico em formato fita e relatório de furos, que inclui com `only`. Os leitores de filtros e reabertura da casca estão no drawer genérico e ficha. Os detalhes GLPI e local compartilham a tag de perfil, e o detalhe local usa o juiz pelo caminho POST. `app/templates/colaboradores/partials/_drawer_diagnostico.html:35`, `app/templates/relatorios/furos.html:42`, `app/relatorios/furos.py:166`, `app/templates/core/_drawer_generico.html:94`, `app/templates/core/_drawer_generico.html:144`, `app/templates/colaboradores/detalhe.html:215`, `app/templates/chamados/detalhe.html:9`, `app/templates/chamados/detalhe_local.html:12`, `app/chamados/views.py:413`, `app/core/respostas.py:159`.

## 04/12 10:21 · sessao a0a37e1dc06b · - · - · origem=Ronald (tmux)

**Censo do JavaScript de abertura de chamados**

| Construção | Origem e destino | `destino_volta` |
|---|---|---|
| `app/templates/ponto/turnos_abertos.html:135` | Linha de Turnos Abertos (`:78`) carrega o painel lateral do chamado. O HTML injetado oferece uma segunda navegação em `app/templates/chamados/partials/painel_chamado_turno.html:87`. | Sem origem em ambos. O GET do painel apenas renderiza o fragmento, em `app/chamados/views.py:341–350`. |
| `app/templates/chamados/painel_gestao.html:531` | Central → modal do fio, com foco opcional no chamado (`:537`). Os cliques chegam de `app/templates/chamados/partials/_lista_chamados.html:42`, `app/templates/chamados/partials/_lista_resumo.html:53,60` e do Raio-X, em `painel_gestao.html:623–625`. | Sem origem no GET. Renderização do modal em `app/chamados/views.py:926–936`. |
| `app/templates/colaboradores/fila_solicitacoes_beneficio.html:119` | Fila VA/VT → modal do fio em `modo=beneficio`, via linha `:52` e `fetch`/injeção em `:122–125`. | Sem origem no GET. `app/chamados/views.py:926–936`. |
| `app/templates/folha/_retrato_o_que_fazer.html:72` | Retrato → drawer do colaborador → painel do chamado causal ou modal do fio. O mesmo handler usa `p.href`, e o `href` do elemento fica em `#` nesses casos. | Sem origem. Fontes em `app/folha/portas_retencao.py:5–11,54–55,175–181` e `app/folha/retrato_folha.py:999–1002,1022–1023,1046–1050`. |
| `app/templates/chamados/painel_gestao.html:496` | Central → Ficha completa do fio (`:257`), com `next` composto na mão a partir de pathname e query (`:495`). | Juiz só na chegada. `app/chamados/views.py:686–704`. |
| `app/templates/core/_copiloto.html:565` | Pauta ancorada em chamado → Central com `foco` e `pauta`; clique `:403`, navegação `:573`. | Sem origem. Os parâmetros identificam o objeto e a pauta. |

São seis construções inline acima, incluindo o handler genérico do Retrato uma vez. Nenhuma construção de link para chamado foi localizada em JS estático [nao verificado por execução]. O service worker copia o payload do push em `app/static/sw.js:88–99`, mas o clique foca uma janela ou abre `/` em `:102–108`.

**Outras requisições GET de seção, serviço ou troca de conteúdo**

- Central, 12 pontos sem origem/juiz nessa chamada. `app/templates/chamados/painel_gestao.html:14` contém duas construções, prévia e contagem do lote. `:128,157,170,180` atualizam busca, urgência, empresa e praça. `:302` consulta o placar. `:408` recarrega a mesma rota no modo lista/resumo. `:416` abre a busca de arquivados. `:448` atualiza o filtro por verbo. `:633` abre o Raio-X. `:674` limpa o filtro de colaborador.
- Outros cinco pontos sem origem/juiz nessa chamada. `app/templates/chamados/partials/_raiox_lente.html:5` troca a empresa do Raio-X. `app/templates/chamados/partials/_busca_arquivados.html:64` refaz a busca. `app/templates/chamados/meu_atendimento.html:45` abre Meu Arquivo e `app/templates/chamados/partials/_meus_arquivados.html:45` atualiza o resultado. `app/templates/core/_copiloto.html:16,208,228` busca proposta de validação em lote como JSON.
- POST via JavaScript. Cobrança em massa em `app/templates/chamados/painel_gestao.html:59,65`; desarquivamento e validação em `app/templates/chamados/partials/_lista_chamados.html:85,120,82,145`; cobrança individual por handler compartilhado em `app/templates/chamados/partials/_js_cobranca.html:51`, alimentado por `_lista_chamados.html:84` e `modal_fio.html:387`; marcar lidos e enviar formulários em `app/templates/chamados/meu_atendimento.html:165,217,404,432`; validar lote em `app/templates/core/_copiloto.html:16,208,248`.

**Achados que fecham o diagnóstico**

- O badge do calendário é HTML de `app/templates/colaboradores/partials/_calendario_grade.html:115`. As três cascas incluem esse mesmo sítio em `app/templates/colaboradores/calendario_partial.html:68`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:35` e `app/templates/relatorios/furos.html:42`. A última passa só `dias` e `resumo` com `only`. A tag `next_para` atual usa `request.get_full_path()` e, sem `request`, fica com o `reverse` simples. Em HTMX, o path da requisição é o do fragmento. `app/core/templatetags/nav_extras.py:52–70`, `app/templates/colaboradores/detalhe.html:213–216`.
- Também falta consumo na chegada. Os detalhes local e GLPI passam o fallback do perfil direto ao HTML do botão, em `app/templates/chamados/detalhe_local.html:12`, `app/templates/chamados/detalhe.html:9`, `app/core/templatetags/url_perfil.py:13–17` e `app/templates/core/_voltar.html:6`. O GET `/chamados/<id>/` também pode redirecionar um PK local à rota `/chamados/local/<id>/` sem carregar a query. `app/chamados/views.py:213–216`.
- O diagnóstico tem ainda o href próprio `app/templates/colaboradores/partials/_drawer_diagnostico.html:8`, abastecido pelo `reverse` cru em `app/colaboradores/services/drawer.py:125–130`. O mesmo chamado 36424 também aparece como destino causal do Retrato em `app/docs/RELATO.md:18752`. A matrícula e o clique de 04/12 permanecem [nao verificado].
- O selo hoje verifica leituras Django cruas e a AST de 75 funções Python. Para cobrir JS, uma extensão pode inventariar atributos/eventos que navegam ou carregam fragmentos, incluindo URLs indiretas, e executar o clique em navegador, seguir a URL efetiva e verificar o “Voltar”. O mutante remove a origem da URL entregue ao handler e precisa falhar. `app/core/tests/test_selo_volta_ao_contexto.py:11–14,171–212`, `app/core/tests/test_volta_ao_contexto_chromium.py:11–12`, `app/chamados/tests/test_bo_rotulo_encerrado.py:454`.

## 04/12 10:20 · sessao 8d8e7bc89e0a · - · - · origem=Ronald (tmux)

A catraca tem duas partes. `test_templates_leem_a_volta_pela_tag` lê `app/templates/**/*.html`, extrai expressões Django e acusa somente `request.GET` ou `request.POST` seguido por `contexto_volta`, `next_url`, `next`, `volta` ou `voltar`. `test_catraca_por_identidade_e_ramo` segue por AST os retornos Python de 75 portas cadastradas e verifica os ramos marcados como migrados. Um terceiro método coteja essas identidades com 76 entradas do URLconf. Os dois primeiros métodos rodaram em modo somente leitura e passaram. [app/core/tests/test_selo_volta_ao_contexto.py:11](</home/ronald/codex_ws/2100e10809b92aca21ff8984a64529ae3b81ebb5/app/core/tests/test_selo_volta_ao_contexto.py:11>) [app/core/tests/test_selo_volta_ao_contexto.py:172](</home/ronald/codex_ws/2100e10809b92aca21ff8984a64529ae3b81ebb5/app/core/tests/test_selo_volta_ao_contexto.py:172>) [app/core/tests/test_selo_volta_ao_contexto.py:187](</home/ronald/codex_ws/2100e10809b92aca21ff8984a64529ae3b81ebb5/app/core/tests/test_selo_volta_ao_contexto.py:187>) [app/core/tests/test_selo_volta_ao_contexto.py:205](</home/ronald/codex_ws/2100e10809b92aca21ff8984a64529ae3b81ebb5/app/core/tests/test_selo_volta_ao_contexto.py:205>)

Para ampliar o selo, reaproveitar a extração de `.js`, scripts e handlers inline de `app/core/selo_js.py:26,42,59`, preservando offsets. Detectar atribuições a `href` e `location`, `window.open` e carregadores de fragmentos quando estes encaminham ao chamado, rastreando a URL mesmo via variável ou `dataset`. Exigir transporte canônico da origem até o juiz na chegada. Testar um URL nu em cada forma de navegação, concatenação manual de `next` e um controle positivo com origem validada. Medir o clique e o retorno no DOM por separado. A concatenação já existe na Central em `app/templates/chamados/painel_gestao.html:493-496`, e a busca sem origem existe em `app/templates/ponto/turnos_abertos.html:135-137`, com a âncora final em `app/templates/chamados/partials/painel_chamado_turno.html:87`. A proposta é de leitura. [nao verificado]

O calendário gera o `href` nu no próprio markup, `app/templates/colaboradores/partials/_calendario_grade.html:115`. O outro defeito é o “Voltar” de `app/templates/chamados/detalhe_local.html:12`, que usa `url_chamados` e inclui o parcial diretamente. `url_chamados` decide só por `is_staff`, devolvendo `/chamados/painel/` ou `/chamados/meu-atendimento/`. Mesmo com envelope na ida, esse botão ignora a requisição. O detalhe GLPI repete o padrão em `app/templates/chamados/detalhe.html:9`, e a rota curta legada descarta query ao redirecionar para o detalhe local em `app/chamados/views.py:213-216`. A tag de botão que consulta o juiz está em `app/core/templatetags/nav_extras.py:38-42`, e a tag de ida apenas empacota o caminho do request em `:51-70`. `app/core/respostas.py:32-44,76-106` define a precedência e resolve o retorno.

Contraexemplos e leitores:

- Mês trocado por HTMX, competência, quinzena, semana e intervalo customizado. A grade conhece o recorte do fragmento enquanto a janela do navegador pode conter outros filtros. `app/templates/colaboradores/calendario_partial.html:42-68`, `app/colaboradores/services/calendario.py:235-279,906-919`.
- Ficha inteira versus gaveta. A URL de origem do fragmento é endpoint parcial. A ficha reidrata o período a partir da query e a lista reabre a aba via `_abrir_volta=calendario-<pk>`. `app/colaboradores/views.py:2004-2006,2039`, `app/templates/colaboradores/detalhe.html:213-216`, `app/templates/colaboradores/partials/_lista_tabela.html:16`, `app/templates/core/_drawer_generico.html:93-115,144-166`, `app/templates/core/_posicao_volta.html:140-160`.
- A grade também aparece no diagnóstico e em Furos, cujo `{% include ... only %}` perde o `request` do chamador. O diagnóstico também tem ligação independente a `falha_url`, sem origem. `app/templates/colaboradores/partials/_drawer_diagnostico.html:8,35`, `app/colaboradores/services/drawer.py:125-130,154`, `app/templates/relatorios/furos.html:42`.
- O selo existente da pílula fixa a URL sem query em regex e asserção literal. Passaria a verificar o `path` preservando o contrato dos três layouts. `app/colaboradores/tests/test_calendario_mostra_o_carro.py:53,68-85,186-191`.
- Acesso direto sem origem deve exercitar o fallback atual por perfil. O modo `app` esconde o botão. A validação de destinos já está coberta, incluindo a tag. `app/core/templatetags/url_perfil.py:13-17`, `app/templates/core/_voltar.html:6`, `app/core/tests/test_destino_volta.py:16-71`.
- Ao mudar a tag compartilhada, considerar que `next_para` já é usado em `app/templates/relatorios/ranking_furos.html:69` e o capturador de contexto é carregado nas duas cascas, com captura de formulário e HTMX. `app/templates/base.html:400`, `app/templates/base_app.html:155`, `app/templates/core/_posicao_volta.html:54-56,94-107`.

## 04/12 10:16 · sessao 9aa1f15d75b1 · SUITE-POR-IMPACTO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: cobrir leitores por subprocesso e docs lidos pela suite | onde: bin/suite_impacto_mapa.py:20, bin/suite_impacto.py:221

### 1. Bloqueios da c6 e censo

- **Mapa v2, curado pela classe.** O produtor escreve a versão compartilhada e o leitor exige igualdade com `impacto-v3`. Um v2 íntegro é recusado pelo cabeçalho e o seletor pede `INTEIRA`. `bin/suite_impacto_mapa.py:16` `bin/suite_impacto_mapa.py:167` `bin/suite_impacto.py:18` `bin/suite_impacto.py:34` `bin/suite_impacto.py:262`
- **Leitura indireta, curada para imports locais estáticos e operações reconhecidas.** O gerador segue imports absolutos e relativos, inclusive dentro de funções, inclui os `__init__.py` e propaga `F` até estabilizar em ciclos. O contrato da c6 ganha `F *` pelo `codigo_de`, que abre a fonte no helper importado. Imports montados em execução e leitores externos ao vocabulário do gerador ainda podem escapar. `bin/suite_impacto_mapa.py:19` `bin/suite_impacto_mapa.py:58` `bin/suite_impacto_mapa.py:105` `bin/suite_impacto_mapa.py:117` `app/chamados/tests/test_contract_texto_com_carimbo.py:35` `app/chamados/tests/test_contract_texto_com_carimbo.py:161` `app/core/censo_fonte.py:110`
- **Censo estático da cópia.** Entre **2.509** módulos `test*.py` dos apps da régua, encontrei **102 candidatos** com chamada resolvível a helper importado de leitura de fonte. O gerador deu `F *` a **102/102**, dos quais **17** não tinham sinal direto no próprio módulo. O censo inclui chamadas condicionais, como helpers que só leem fonte ao ativar um mutante. Na varredura ampla, **2.470/2.509** receberam algum `F`, **2.442** receberam `F *` e **39** ficaram sem `F`. Esses totais contam módulos candidatos na árvore. Inventário executado e proporção real de casos selecionados [nao verificado]. `bin/regua.sh:23` `bin/suite_impacto_mapa.py:79` `bin/suite_impacto_mapa.py:131` `bin/suite_impacto_mapa.py:137` `app/chamados/tests/e4c_f5_voltaB_mutantes.py:65`
- **Fora do alcance necessário.** `escala.tests.test_tripwire_fase_declarada` varre Python com `grep`, mas recebe `F` só para `escala/utils.py` e `ponto/management/commands/calibrar_ancoras.py`. `core.tests.test_contract_mypy` e `core.tests.test_contract_esmeril` chamam ferramentas que leem a árvore e ficaram sem `F`. A lista exaustiva de dependências resolvidas em execução [nao verificado]. `app/escala/tests/test_tripwire_fase_declarada.py:9` `app/core/tests/test_contract_mypy.py:19` `app/core/tests/test_contract_esmeril.py:18` `bin/suite_impacto_mapa.py:19`

### 2. REDs e mutantes

Executei em memória os cinco métodos Python novos com os mesmos corpos de teste e entradas simuladas. A c7 passou. Nas regras anteriores reconstruídas do delta, houve **12 falhas por asserção e zero erros**. Na sonda Bash da guarda e do despacho, a regra anterior deu a **13ª falha**, pelo `rc 2` onde o teste exige `0`. `bin/tests/test_suite_impacto.py:237` `bin/tests/test_suite_impacto.py:274` `bin/tests/test_suite_impacto.py:287` `bin/tests/test_suite_impacto.py:363` `bin/tests/test_suite_impacto.py:467`

| Regra retirada na sonda | Asserção que falhou |
|---|---|
| `F` indireto | Faltou `F *` no contrato real e nos quatro subcasos de import. Faltou o caminho exato no subcaso de citação. Um salto só falhou nos casos transitivo e de inicializador. Retirar inicializador, relativo, import local ou citação derrubou o subcaso correspondente. `bin/tests/test_suite_impacto.py:240` `bin/tests/test_suite_impacto.py:261` |
| Memoização por atribuição | Os três subcasos devolveram recorte em vez de `INTEIRA`. `bin/tests/test_suite_impacto.py:133` `bin/tests/test_suite_impacto.py:274` |
| Consulta a `F` depois de dispensar docs | O leitor sumiu tanto com vínculo exato quanto com `*`. `bin/tests/test_suite_impacto.py:287` |
| Aceitação de v2 | A decisão devolveu recorte em vez de `INTEIRA`. `bin/tests/test_suite_impacto.py:133` `bin/tests/test_suite_impacto.py:363` |
| Motivo interno ou entrada na rota da pista | Sem o motivo, o Bash deu `rc 2`. Sem a entrada na pista, deu `rc 0` sem `ROTA VM`, que o selo exige. `bin/suite.sh:284` `bin/suite.sh:818` `bin/tests/test_suite_impacto.py:480` |

**O RED de ciclo tem uma lacuna.** O mutante que descarta arestas para módulos já visitados passou os cinco subcasos do selo. A aresta de retorno é dispensável na fixture atual. Com duas entradas no ciclo e uma fonte distinta em cada lado, a c7 vinculou ambas às duas entradas e o mutante perdeu um vínculo. `bin/tests/test_suite_impacto.py:242` `bin/suite_impacto_mapa.py:112`

A cópia não trouxe `.git` nem os dois `r.md`. A lista nominal de mutantes da c7, o HEAD e o pai pelo Git, e a execução integral de `43 OK` e `failures=13` ficam [nao verificado]. As sondas acima rodaram sem criar arquivos. O selo integral usa diretório temporário. `bin/tests/test_suite_impacto.py:60`

### 3. Consumidores

A leitura dos consumidores da cópia indica compatibilidade com v3. `vizinhos_da_volta.py` delega o mapa ao seletor. `suite.sh` consome labels ou `INTEIRA`. `volta_intermediaria.sh` usa o retorno e o `.porque`. O selo Python usa a versão do seletor na fixture e injeta v2 no RED. `estado` lê recibos e janelas, e `replay` importa só o helper de Git. Selos completos e publicação do mapa na pista [nao verificado]. `bin/vizinhos_da_volta.py:27` `bin/suite.sh:272` `bin/volta_intermediaria.sh:39` `bin/volta_intermediaria.sh:55` `bin/tests/test_suite_impacto.py:14` `bin/tests/test_suite_impacto.py:363` `bin/suite_impacto_estado.py:26` `bin/suite_impacto_replay.py:10`

### 4. Dois falsos verdes de seleção

1. **Fonte Python lida por subprocesso.** Acrescentei em memória, ao `return` de `normalizar_e164`, um comentário com o padrão que o tripwire procura. A asserção real do tripwire falhou. Com os `F` da árvore e cobertura de base simulada para `normalizar_e164`, o seletor escolheu o teste de telefone e os selos globais e omitiu o tripwire. `app/colaboradores/telefone.py:38` `app/colaboradores/tests/test_telefone_e164.py:15` `app/escala/tests/test_tripwire_fase_declarada.py:31` `bin/suite_impacto.py:238`
2. **Markdown lido por teste.** Troquei em memória `lavra C13` por `registra C13` na linha de `MAPA-JUIZES.md`. A asserção real do teste falhou. O seletor dispensa o `.md` mesmo com `F *` para o leitor. O selo de host desse documento cobra referências de juízes e a marca de geração. A asserção sobre `lavra C13` está no teste Django. `app/docs/MAPA-JUIZES.md:27` `app/ponto/tests/test_guardas_par_relampago.py:34` `bin/suite_impacto.py:214` `bin/tests/test_mapa_juizes.sh:42`

### 5. Delta

**Zero `try/except` novos** e zero ocorrências adicionadas de `fallback` ou `por enquanto` nos quatro arquivos do delta. `bin/suite.sh:284` `bin/suite.sh:819` `bin/suite_impacto.py:122` `bin/suite_impacto.py:214` `bin/suite_impacto_mapa.py:58` `bin/tests/test_suite_impacto.py:224`

## 04/12 10:14 · sessao 7428088caf32 · RAZAO-DA-SOBRA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte Django e encaminhar ao opus verificador | onde: app/ponto/tests/test_razao_sobra_leitores.py:131  
LEI-AKITA: origem=app/ponto/services/espelho.py:654,1323 | testemunhas=app/api/views.py:1394 + app/relatorios/pdf_espelho.py:525 | juizes novos=0 | padrao=fonte unica (app/docs/GLOSSARIO.md:11)

A API diária lê as entradas abertas publicadas pelo espelho, inclusive FT. O cabeçalho do PDF e a pauta do DP contam apenas as datas com linha impressa. [API](/home/ronald/wt-codex-razao-da-sobra-181451/app/api/views.py:1394) · [PDF](/home/ronald/wt-codex-razao-da-sobra-181451/app/relatorios/pdf_espelho.py:525) · [Pauta](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/services/dias_em_aberto.py:112) [nao verificado]

Os três FAIL do C15 cobravam zero com `1` gravado. As asserções agora exigem `1` no total mensal e preservam o veto ao aviso diário. FALTA-UM-SIGNIFICADO cobra a regra vigente e conserva suas asserções. A correção recorta os furos publicados pelas linhas do PDF. [Quatro FAIL](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:14) [nao verificado]

**RED-CERTO em memória.** Os três testes falharam no HEAD `af751a211`, passaram com a cura e voltaram a falhar por asserção com seus mutantes:

- **API** — restaurar `turnos_do_colab` e `any(t.aberto)` inverteu o resultado do card nos casos de zero gravado e FT aberta. [RED da API](/home/ronald/wt-codex-razao-da-sobra-181451/app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:13)
- **Cabeçalho** — copiar a lista e a contagem da janela inteira fez o PDF exibir `2 dia(s)` para um único aberto impresso. [RED do cabeçalho](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_razao_sobra_c11_sem_banco.py:250)
- **Furo** — copiar `datas_furo_apurado` sem recorte recolocou hoje na lista do PDF. [RED do furo](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_razao_sobra_c11_sem_banco.py:279)

Passaram 36 testes do recorte sem Django e 35 da catraca estrutural, após atualizar sete referências de linha herdadas da c5/c6. A suíte Django e a certificação ficam **[nao verificado]**. [Verificação](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:31) [nao verificado]

O censo encontrou outra derivação diária no GET de justificativas, que monta sua lista pela paridade das batidas. [Achado](/home/ronald/wt-codex-razao-da-sobra-181451/app/api/views.py:2045) · [Laudo completo](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:1)

## 04/12 10:11 · sessao 0fa2a3bc508f · INVENTARIO-GERADOR · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: corrigir e testar a perda silenciosa de obras após tabela auxiliar | onde: bin/placar_grade.py:95

**1. Alcance da cura e contagem.** A c7 cura a linha de dados que imita cabeçalho dentro de uma auxiliar, desde que a linha seguinte não pareça um delimitador válido. Em memória, confirmei isso com 2, 3, 4, 7, 8, 9, 10, 11 e 20 colunas. A classe inteira ainda tem um contraexemplo. Uma auxiliar cujo próprio cabeçalho é `| id | balde | dado |`, seguido de delimitador válido, continua classificada como obra e gera `colunas=3`. Uma linha do corpo seguida de células só de hífens também pode abrir uma tabela espúria. Os dois casos reproduzem na base e na c7. [bin/placar_grade.py:90–116]

Rodei os parsers das duas cópias sobre os arquivos reais. As listas completas de obras, recusas e complementos coincidiram. [bin/placar_grade.py:70–79] [bin/placar_grade.py:140–143] [nao verificado]

| Fonte | c7, obras / recusas / complementos | Base, obras / recusas / complementos |
|---|---:|---:|
| `app/docs/GRADE-MESTRA.md` | 469 / 0 / 67 | 469 / 0 / 67 [app/docs/GRADE-MESTRA.md:22–26] [bin/placar_grade.py:140–143] |
| `app/docs/BACKLOG.md` | 0 / 0 / 0 | 0 / 0 / 0 [app/docs/BACKLOG.md:728–729] [bin/placar_grade.py:94–116] |
| `app/docs/RELATO.md` | 0 / 0 / 0 | 0 / 0 / 0 [app/docs/RELATO.md:78–79] [bin/placar_grade.py:94–116] |
| `PLACAR.md` derivado em memória e relido | 0 / 0 / 0 | 0 / 0 / 0 [bin/placar_grade.py:266–299] [bin/relato.sh:112] |

**2. Mutantes.** A morte de cada mutante do `r.md` da c7 está [nao verificado]. O relatório disponível na cópia é da c6. O `37 OK` é o resultado informado pela sessão. O selo completo cria e apaga arquivos, então executei em memória as asserções dos três casos de tabela, com o parser e as projeções reais. A c7 passou nos três. A base e a variante sem proteção do corpo auxiliar morreram na asserção da linha 527. A variante sem rejeição do delimitador morreu na linha 560. A variante que aceita delimitador de outra largura passou nos três casos. O teste de delimitador inválido também troca **os dois** delimitadores da fixture, deixando sem prova o cenário de tabela inválida seguida de uma válida. [app/docs/INVENTARIO-GERADOR/r.md:3] [bin/tests/test_inventario_gerador.sh:3–8] [bin/tests/test_inventario_gerador.sh:471–560] [bin/placar_grade.py:92–98] [nao verificado]

**3. Consumidores.** Na grade real, `--conferir` deu rc 0 nos dois lados. O cabeçalho derivado e o corpo do PLACAR coincidiram em memória, com o carimbo excluído e a mesma entrada vazia para o censo. `relato.sh:112` gera o PLACAR e converte falha em rc 1. A linha 161 informa o rc do gerador de inventário, que usa o parser na grade e na foto. BACKLOG e RELATO entram no inventário pela leitura de referências. `gerar_backlog_topo.py` tem leitor próprio e produziu a mesma saída nos dois lados, com 324 obras abertas. Foto histórica e publicação efetiva [nao verificado]. [bin/placar_grade.py:157–168] [bin/placar_grade.py:195–210] [bin/placar_grade.py:237–255] [bin/relato.sh:112] [bin/relato.sh:117–161] [bin/gerar_inventario.py:336–358] [bin/gerar_inventario.py:386–411] [bin/gerar_inventario.py:443–446] [bin/gerar_backlog_topo.py:11–43]

**4. Perda silenciosa que bloqueia.** Cabeçalhos canônicos de 8 e 10 colunas com delimitador válido foram lidos pelos dois parsers, inclusive logo após uma auxiliar. Com delimitador inválido nessa mesma posição, sem linha em branco, a base deu rc 75 e a c7 devolveu **0 obras e 0 recusas**. Repeti com `O1` válida antes da auxiliar e `O2` válida sob o cabeçalho afetado. A base reteve a rodada com rc 75 e `espinha_da_grade` da c7 devolveu só `O1`, sem diagnóstico. A conferência de ESPINHA-E vazia deixa passar essa perda parcial. [bin/placar_grade.py:83–116] [bin/gerar_inventario.py:336–350]

**5. Delta.** Zero `try/except` novos e nenhuma das expressões de remendo listadas na Lei Akita nas linhas adicionadas. A mudança está no parser compartilhado e no selo. [CLAUDE.md:11–13] [bin/placar_grade.py:75–116] [bin/tests/test_inventario_gerador.sh:494–527] [bin/tests/test_inventario_gerador.sh:949]

## 04/12 10:07 · sessao a2b3b194bec1 · E4C-F8-FILA-POS-POUSO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: medir a comp 11 com a sonda | onde: app/chamados/management/commands/backfill_fio_morto_e4b.py:302

O `--aplicar` da E4b recusa a competência 11/2026 em 04/12, antes do censo e da reversão. O dia 29/10 cai na comp 11 para qualquer corte permitido. Em 04/12, a competência corrente é 12/2026 ou 01/2027, conforme o corte da empresa. `--hoje` só altera LISTA e DRY. (`app/ponto/janelas.py:10–33`, `app/ponto/janelas.py:50–63`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:297–316`)

O BACKLOG registra a fatia e o pouso da F8. O RELATO identifica col407 como `passivo_sem_linha` e registra a #51727 como respondida sem validação ou materialização. A cópia de `PROMPTS.md` termina no aval das 09:55. A linha do aval `F8-PASSIVO-0412-1000`, o laudo de 04/12 com os três bloqueios e o estado atual da #51727 no banco ficam [nao verificado]. (`app/docs/BACKLOG.md:1334`, `app/docs/BACKLOG.md:2385`, `app/docs/RELATO.md:4754`, `app/docs/RELATO.md:6169`, `app/docs/PROMPTS.md:3482`)

### 1. Quem classifica e quem diz se o dia segura a folha

- **Passivo.** `tarefa_do_dia()` publica a razão por instância. `_fatos_das_perguntas()` inclui a pergunta no conjunto `passivo` quando `DecisaoPergunta.linhas_da_projecao_sem_linha()` encontra `respondida_em` ou `validada_em` na projeção sem linha correspondente ao mesmo ato e instante, com `ato_em <= agora`. `_pela_decisao()` retorna `('passivo_sem_linha', None)` para esse conjunto, salvo quando a leitura do fio oferece validação administrativa sem validação vigente. Nessa exceção sai `aguarda_validacao`. A sequência vazia é suficiente para faltar a linha de uma resposta carimbada, mas o juiz também reconhece lacunas em sequências que já têm outros atos. (`app/chamados/services/tarefa_do_dia.py:147–166`, `app/chamados/services/tarefa_do_dia.py:443–486`, `app/chamados/services/tarefa_do_dia.py:934–944`, `app/chamados/models.py:4738–4770`)
- **C6.** A autoridade é `chamados.juizes.pergunta_viva()`. Na tarefa, `expor_admin()` exige `viva_c6` para expor a pergunta. O ramo do marco normal chama `_pela_decisao()` diretamente para a pergunta escolhida. Assim, `C6=True` descreve o caso informado e participa da exposição administrativa, enquanto a razão `passivo_sem_linha` vem da lacuna apontada pela E1. (`app/chamados/juizes.py:919–951`, `app/chamados/services/tarefa_do_dia.py:283–298`, `app/chamados/services/tarefa_do_dia.py:336–368`, `app/chamados/services/tarefa_do_dia.py:668–685`)
- **Folha.** `folha.fora_da_folha.dias_que_seguram()` responde pela retenção diária por `furo_espelho`. Ela usa `classificar_export()` para identificar quem ficou fora do TXT por esse motivo e `motivos_retencao_celula(..., com_dias=True)` para identificar os dias. O vigia da E4b consome esse mesmo mapa; o retrato da folha também chega a ele por `fora_da_folha()`. A chamada usada na auditoria de 04/12 fica [nao verificado]. (`app/folha/fora_da_folha.py:115–174`, `app/folha/fora_da_folha.py:200–206`, `app/folha/retrato_folha.py:1270–1275`, `app/chamados/services/vigia_fio.py:569–583`)

### 2. Porta existente, reversão e alcance

- **Porta e modos.** `backfill_fio_morto_e4b` lê `passivo_sem_linha` nas instâncias da tarefa e planeja `registrar_decisao`. Sob a trava, chama `DecisaoPergunta.registrar(linhas_da_projecao_sem_linha(...))`. Sem `--competencia` roda em LISTA. Com `--competencia` e sem `--aplicar`, roda em DRY e desfaz a transação. A flag de escrita é `--aplicar`. (`app/chamados/management/commands/backfill_fio_morto_e4b.py:85–103`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:161–164`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:270–314`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:434–455`)
- **Reversão e trilha.** Com lote executável, grava e relê a fotografia anterior em `logs/FIO-E0-V4-E4B/reversao_e4b_*.json` por padrão, sob a trava e antes do primeiro ato. A reversão da decisão imutável é por ato compensatório. O stdout traz `DIA` e `DIFF` por colaborador, com ato, resultado, campos alterados e valores da apuração antes/depois. A linha `RESPOSTA` guarda o motivo da cópia e tem `ato_por_id=NULL`. O JSON identifica obra, instante e colaboradores, sem campo de operador. O usuário `sistema` é passado ao ramo de materialização. (`app/chamados/management/commands/backfill_fio_morto_e4b.py:59–68`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:161–169`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:352–375`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:464–492`, `app/chamados/services/foto_e4b.py:187–206`, `app/chamados/models.py:4623–4628`, `app/chamados/models.py:4760–4769`)
- **Alcance da #51727.** O escritor cobre a forma do passivo. A execução em 04/12 é barrada pela competência corrente. Para entrar no plano ordinário, o dia ainda precisa aparecer como `sem_porta` no `censo_alcance`, a tarefa precisa devolver a razão para aquele PK, e a competência do dia precisa estar aberta, com entrega revalidada sob a trava. O estado atual desses filtros para a #51727 fica [nao verificado]. O `backfill_decisoes_pergunta` só mede as linhas de resposta/validação faltantes, e `estoque_ato_x_coluna` é de leitura. (`app/chamados/management/commands/backfill_fio_morto_e4b.py:79–103`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:302–343`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:382–404`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:1–13`, `app/chamados/management/commands/estoque_ato_x_coluna.py:1–19`)

### 3. Sonda para a competência 11/2026

A sonda conta a razão publicada por `tarefa_do_dia`, uma vez por pergunta, e cruza o par colaborador/dia com o mapa de retenção. `timezone.localtime()` fornece o relógio e o dia civil da consulta. O dia impresso é `data_evento`, que já é um `DateField` com a data do turno. Sintaxe conferida em memória. Execução Django e totais reais [nao verificado]. O Python usa uma transação `READ ONLY` e imprime em stdout. O próprio `bin/sonda_leitura.sh` atualiza arquivos em `logs/`, razão pela qual o wrapper ficou sem execução nesta leitura. (`app/chamados/services/tarefa_do_dia.py:259–262`, `app/chamados/services/tarefa_do_dia.py:934–944`, `app/chamados/models.py:2910–2915`, `app/folha/fora_da_folha.py:125–174`, `bin/sonda_leitura.sh:121–135`, `bin/sonda_leitura.sh:235–250`)

```python
from django.db import connection, transaction
from django.utils import timezone

from chamados.models import PerguntaDisputa
from chamados.services.tarefa_do_dia import carga_da_tarefa, tarefa_do_dia
from colaboradores.models import Colaborador, Empresa
from folha.fora_da_folha import dias_que_seguram
from ponto.janelas import janela_fechamento

EMPRESAS = (2, 3, 4)
MES, ANO = 11, 2026


def imprimir_empresa(empresa, agora):
    # Janela por empresa: app/ponto/janelas.py:54.
    ini, fim = janela_fechamento(MES, ANO, empresa)
    perguntas = {
        pk: (cid, dia, motivo, tipo)
        for pk, cid, dia, motivo, tipo in PerguntaDisputa.objects.filter(
            colaborador__empresa_id=empresa.pk,
            data_evento__range=(ini, fim),
        ).values_list('pk', 'colaborador_id', 'data_evento', 'motivo', 'tipo_resposta')
    }
    pares = sorted({(cid, dia) for cid, dia, _, _ in perguntas.values()})
    total = 0
    if pares:
        colabs = Colaborador.objects.select_related('empresa').in_bulk(
            {cid for cid, _ in pares}
        )
        carga = carga_da_tarefa(list(colabs.values()), ini, fim, agora)
        # Retenção diária do TXT: app/folha/fora_da_folha.py:125.
        retencoes = dias_que_seguram(empresa, MES, ANO, hoje=agora.date())['dias']
        dias_retidos = {
            (cid, item['data'])
            for cid, (_, dias) in retencoes.items()
            for item in dias
        }
        for cid, dia in pares:
            # Classificação oficial: app/chamados/services/tarefa_do_dia.py:934.
            tarefa = tarefa_do_dia(colabs[cid], dia, agora, carga=carga)
            pks = {
                linha['pergunta_id']
                for linha in tarefa['instancias']
                if linha['razao'] == 'passivo_sem_linha'
            }
            segura = 'sim' if (cid, dia) in dias_retidos else 'nao'
            for pk in sorted(pks):
                _, _, motivo, tipo = perguntas[pk]
                print(
                    f'empresa={empresa.pk} colab={cid} dia={dia.isoformat()} '
                    f'pergunta={pk} tipo_resposta={tipo} motivo={motivo} segura_folha={segura}'
                )
                total += 1
    print(f'TOTAL empresa={empresa.pk} passivo_sem_linha={total}')


with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute('SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY')
    agora = timezone.localtime()
    empresas = Empresa.objects.in_bulk(EMPRESAS)
    for empresa_id in EMPRESAS:
        imprimir_empresa(empresas[empresa_id], agora)
```

### 4. Efeito sobre a #51727

- **Em 04/12, zero alterações pelo comando.** A recusa de `--aplicar` acontece antes de montar o lote. (`app/chamados/management/commands/backfill_fio_morto_e4b.py:297–316`)
- **Se o ramo `registrar_decisao` fosse alcançado com o estado informado**, acrescentaria uma `DecisaoPergunta` com `pergunta_id=51727`, `ato=RESPOSTA`, `ato_em=respondida_em` original, `ato_texto=resposta_colab` já existente, `ato_por_id=NULL`, `resposta_mantem_validacao=True` e o motivo `projecao sem linha na sequencia (anterior a E1 ou carimbo sem ato)`. Com `validada_em` vazio, o ramo geraria só essa decisão. Neste chamador a linha usa `entrada_origem='ato'` e `entrada_em` do banco. Se encontrar a célula, o escritor também insere um `EventoCelula` de outbox. (`app/chamados/management/commands/backfill_fio_morto_e4b.py:161–164`, `app/chamados/models.py:4623–4628`, `app/chamados/models.py:4668–4671`, `app/chamados/models.py:4734–4769`, `app/chamados/models.py:5098–5136`, `app/chamados/models.py:3824–3843`, `app/ponto/portas/celula.py:998–1008`)
- **A resposta original fica preservada.** O ramo chama `registrar()` sem gravar a projeção da `PerguntaDisputa`, preservando texto, instante, validação e materialização. Com texto legível, a razão passa a `aguarda_validacao`, com ação do admin se houver porta alcançável. O teste de âncora terminal registra a decisão e ainda retorna `segue_sem_porta`. Para a #51727, liberação efetiva e delta na apuração ficam [nao verificado]. (`app/chamados/management/commands/backfill_fio_morto_e4b.py:161–164`, `app/chamados/models.py:5066–5072`, `app/chamados/models.py:5098–5121`, `app/chamados/services/tarefa_do_dia.py:174–177`, `app/chamados/services/tarefa_do_dia.py:818–823`, `app/chamados/tests/test_e4_passivo.py:57–72`, `app/docs/BACKLOG.md:1334`)

## 04/12 10:00 · sessao d62f0354459e · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar a bateria com Django e conferir RED e mutantes antes do Opus final | onde: app/ponto/tests/test_juiz_unico_eventos.py:453

### Casos e cura

- **Exclusão.** Competência vira no dia 21. Escala 08h–17h até 20/11 e 19h–07h com pausa 22h–23h a partir de 21/11. Com E às 22h de 20/11 e S às 21h de 21/11, os dois turnos reivindicam a S. A leitura sob trava usa a mesma união da correção e guarda os dois dias antes do delete. Mesmo com falha injetada apenas no julgamento pós-delete, a exclusão relavra novembro e dezembro. [Caso e asserções](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/ponto/tests/test_juiz_unico_eventos.py:416) · `app/ponto/turnos.py:3082`, `app/ponto/registro_batida.py:373`.
- **Painel e D4.** Na escala 19h–07h, com E às 05h e S às 12h de 24/10, o painel consultado às 11h59 mostra **23/10, encerrado, sem certidão**. Na escala 08h–17h, com única E às 18h, o D4 às 16h mostra **previsto, sem batida**. O painel passa a fornecer a mesma carga ao mapa, ao encerramento e ao D4, com corte inclusivo em `agora`. [Casos e asserções](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/ponto/tests/test_juiz_unico_eventos.py:1058) · `app/core/services/painel_op.py:327`, `app/ponto/status_dia.py:273`, `app/ponto/turnos.py:3190`.
- **Retratação.** Na escala 08h–17h, com E às 08h, S às 11h e motivo ativo cadastrado, retratar às 12h tira a S da apuração, desfazer às 13h recompõe o par e retratar às 14h com a cópia antiga tira a S de novo. Repetir às 15h preserva o carimbo das 14h e a trilha. A ação humana e os dois comandos S84 chegam à linha relida sob trava. A resposta humana e o contador do apply leem o resultado da gravação. Se a linha sumiu antes da releitura, a ação humana informa que a marcação não foi encontrada. [Casos e asserções](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/ponto/tests/test_juiz_unico_eventos.py:848) · `app/ponto/registro_batida.py:287`, `app/ponto/services/retratar_humano.py:172`, `app/ponto/management/commands/passivo_disputa_retro.py:161`, `app/ponto/management/commands/diff_passivo_s84.py:79`.

### RED e mutantes

Na base `e28a87753`, os cinco testes novos produziram **6 falhas de asserção e 0 erros**. Na ponta, passaram os cinco. Cada um dos sete mutantes abaixo produziu **1 falha de asserção, 0 erros e rc 1**. [Executor e mutantes](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/ponto/tests/juiz_unico_eventos_mutantes.py:166).

| Mutação aplicada em memória | Asserção que falhou | [nao verificado]
|---|---|
| Voltar a devolver só o dia do mapa para a marca viva | Novembro ficou fora da relavra. `app/ponto/tests/test_juiz_unico_eventos.py:436` |
| Tirar `ate=agora` do mapa do painel | A entrada apareceu em 24/10. `app/ponto/tests/test_juiz_unico_eventos.py:1074` |
| Deixar o painel chamar o D4 sem passar a carga | O histórico foi carregado duas vezes. `app/ponto/tests/test_juiz_unico_eventos.py:1076` |
| Tirar `ate=agora` da leitura de turnos do D4 | O dia apareceu como `aberto` antes da primeira marca. `app/ponto/tests/test_juiz_unico_eventos.py:1089` |
| Repor o retorno pela cópia na ação humana | A S continuou viva depois do terceiro ato. `app/ponto/tests/test_juiz_unico_eventos.py:877` |
| Repor a guarda pela cópia no apply S84 | A marca ficou viva no apply. `app/ponto/tests/test_juiz_unico_eventos.py:928` |
| Repor a guarda pela cópia no diff S84 | A marca ficou viva no ensaio. `app/ponto/tests/test_juiz_unico_eventos.py:928` |

### Vereditos da bateria

| Bateria | Resultado |
|---|---|
| `ponto.tests.test_juiz_unico_eventos` | **45 passaram, 1 erro de ambiente** no teste que importa `django.db` real. O recorte em memória passou **45/45**. `app/ponto/tests/test_juiz_unico_eventos.py:453` |
| `core.tests.test_medida_turno_do_par` e `ponto.tests.test_contract_no_batida_date` | **35/35 e 10/10** com `SimpleTestCase` substituído por `unittest.TestCase` em memória. O registro B1 aponta para a mesma expressão, agora na linha 3104. `app/core/tests/test_medida_turno_do_par.py:343`, `app/ponto/turnos.py:3104`, `app/ponto/tests/test_contract_no_batida_date.py:533` |
| `ponto.tests.test_feriado_um_juiz`, `ponto.tests.test_porta_batida`, suítes Django do painel e da retratação | Execuções tentadas e bloqueadas pelos imports do Django. Os casos reais do painel, D4 e retratação com fronteiras em memória passaram acima. `app/requirements.txt:13`, `app/ponto/tests/test_feriado_um_juiz.py:750`, `app/ponto/tests/test_porta_batida.py:14`, `app/core/tests/test_e4_7iii_lote_d4.py:20`, `app/ponto/tests/test_porta_retratar_batida.py:17` |
| Ruff e diff | **Ruff 0.17.4 verde** em `app/` com o `ruff.toml` da raia. `git diff --check` verde. `app/ruff.toml:1` |

### Quem mais lê

| Função | Chamadores e efeito |
|---|---|
| `julgar_evento_da_batida` | `apagar` usa os dias vivos na relavra. Núcleo e cartório leem o antes/depois pelos sinais e pelo save. A revisão C13 lê a união para proteger a faixa. `app/ponto/registro_batida.py:373`, `app/ponto/signals.py:24`, `app/ponto/signals.py:124`, `app/ponto/turnos.py:3119`, `app/ponto/services/par_relampago_na_lista.py:336` |
| `CargaDaJanela.dia_das_batidas` e `_d4_em_lote` | O painel é o leitor do método com corte. `montar_painel_operacional` usa o resultado nas linhas, consumidas pelas duas views do painel. `app/core/services/painel_op.py:330`, `app/core/services/painel_op.py:236`, `app/core/views.py:611`, `app/core/views.py:636` |
| `status_dos_dias_lavrados` | Leem o D4 singular, o painel, os dois pontos do calendário, o espelho, o relatório de furos e a API. `app/ponto/status_dia.py:218`, `app/core/services/painel_op.py:336`, `app/colaboradores/services/calendario.py:151`, `app/colaboradores/services/calendario.py:684`, `app/ponto/services/espelho.py:170`, `app/relatorios/furos.py:129`, `app/api/views.py:1484` |
| `anotar` | Retratação lê o resultado opcional. Restauração, foto, desfazer, flip, aprovação, justificativas, vínculo de pergunta, regularização externa e medição usam a porta com o retorno padrão. `app/ponto/registro_batida.py:331`, `app/ponto/registro_batida.py:350`, `app/ponto/registro_batida.py:395`, `app/ponto/services/retratar_humano.py:204`, `app/ponto/services/flip_batida.py:47`, `app/ponto/views.py:491`, `app/ponto/views.py:1867`, `app/ponto/services/justificativa.py:202`, `app/ponto/services/justificativa.py:497`, `app/chamados/services/acoes_chamado.py:54`, `app/chamados/services/materializacao.py:1663`, `app/chamados/services/regularizacao_ext.py:157`, `app/ponto/management/commands/medir_p95_juiz_unico.py:96` |
| `retratar_batida`, `retratar` e os dois `Command.handle` S84 | A porta atende ação humana, geofence, apply e diff. A view usa a resposta de `retratar`. No apply, o resumo lê o resultado da porta. No diff, `diff_frota.medir` chama a mutação que usa a mesma porta. `app/ponto/services/retratar_humano.py:172`, `app/chamados/services/acoes_chamado.py:277`, `app/ponto/views.py:3464`, `app/ponto/management/commands/passivo_disputa_retro.py:161`, `app/ponto/management/commands/passivo_disputa_retro.py:175`, `app/ponto/management/commands/diff_passivo_s84.py:82`, `app/ponto/management/commands/diff_passivo_s84.py:87` |

Concorrência com banco real, custo em produção e impacto financeiro efetivo [nao verificado]. A certificação fica com Code e Opus. `../.claude/skills/cura-e-selos/SKILL.md:35`.

LEI-AKITA: origem=`app/ponto/turnos.py:3082`, `app/ponto/status_dia.py:273`, `app/ponto/registro_batida.py:287`, testemunha=`app/ponto/registro_batida.py:373`, `app/core/services/painel_op.py:330`, `app/ponto/services/retratar_humano.py:172`, RED=`app/ponto/tests/juiz_unico_eventos_mutantes.py:166`, quem-mais-le=censo acima, juizes novos=0, padrao=juiz unico / escritor unico (`app/docs/GLOSSARIO.md:12`).

## 04/12 09:55 · sessao f836c2fae861 · RAZAO-DA-SOBRA · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: alinhar o aberto diário da API e o recorte do cabeçalho do PDF com a publicação do espelho | onde: app/api/views.py:1512, app/relatorios/pdf_espelho.py:502

**1. Quem deriva o aberto diário?** O espelho julga os períodos normais e de FT juntos e publica as entradas abertas por dia. O calendário lê `datas_em_aberto` para a palavra do dia. O rodapé **Abertos** conta dias com `status='aberto'` do D4, inclusive dias em andamento com todas as saídas registradas. É outra pergunta. `app/ponto/services/espelho.py:426,573,654,808` · `app/colaboradores/services/calendario.py:583,714,796` · `app/ponto/status_dia.py:280` · `app/templates/colaboradores/partials/_calendario_grade.html:191`

**2. Os quatro RED mordem?** Os quatro passaram na cópia atual e falharam por asserção ao executar, em memória, as funções originais do pai com os testes atuais. Os dez mutantes ensaiados para essas regras também falharam por asserção. `app/chamados/tests/e4_catracas.py:4` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:202,227,249` · `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:14`

| RED | Falha observada no pai |
|---|---|
| FT no espelho e no PDF | A FT já aparecia. O teste acusou duas chamadas ao juiz, com uma esperada. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:219,225` |
| Zero gravado, online indisponível | Com gravado `0`, a linha do espelho, a observação do PDF e o contador de dias ainda acusavam aberto. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:233,246` |
| Calendário lê a FT publicada | O dia já saía aberto pelo caminho antigo. A chamada ao espelho ficou em zero. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:259,270,271` |
| Trava do TXT | A trava seguiu o online nos dois sentidos e também foi atribuída ao colaborador sem registro. `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:17,21,59` |

**3. TXT e zero gravado.** Com gravado `0` × online `1`, a trava de turno aberto sai e o registro pode receber o carimbo. Com gravado `3` × online `0`, a trava barra o carimbo. Sem registro, o online fica fora dessa trava e o ID fica fora da seleção do carimbo. A inclusão no TXT segue o `status` do item. O teste confirma os três vereditos e a seleção do primeiro ID. `app/folha/export.py:934,939,947` · `app/folha/views.py:220,225,250,271` · `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:59`

**4. Quem mais lê?** Na mesma competência, tela, ficha e resumo mensal da API leem `turnos_abertos` do espelho. O zero gravado limpa a lista e os avisos por turno na competência. Furos e saídas órfãs ainda podem compor `datas_em_aberto`. `app/ponto/views.py:162` · `app/templates/ponto/espelho.html:90,199` · `app/colaboradores/services/ficha.py:200,206` · `app/api/views.py:1433,1665` · `app/relatorios/cartao_pela_celula.py:345` · `app/ponto/services/espelho.py:1323` · `app/ponto/services/dia_decidido.py:351`

- **Bloqueio 1 — API diária.** A API calcula `dias[].turno_aberto` pela geometria. A execução isolada das expressões devolveu total mensal `0` e `turno_aberto=True` no dia, enquanto o espelho publica `realizado_aberto=False` para a competência. `app/api/views.py:1443,1512,1561` · `app/ponto/services/espelho.py:1323`
- **Bloqueio 2 — PDF.** A observação lê as entradas publicadas, mas as linhas terminam ontem e o cabeçalho copia a lista da janela pedida. Reproduzi em memória um turno de hoje já fora de curso. A c6 contou **1 dia em aberto** no cabeçalho com a linha de hoje ausente. O pai contou **0** nesse caso. A pauta do DP também lê essa lista do PDF. `app/relatorios/pdf_espelho.py:255,502,522,697,869` · `app/ponto/services/dias_em_aberto.py:112`

**5. Diff c6.** **0** `try` novos, **0** `except` novos e **0** ocorrências adicionadas de termos de remendo como `remendo`, `gambiarra`, `fallback`, `workaround` ou `por enquanto`. Saiu **1** ocorrência de `por enquanto`. O `try/except` do calendário já estava no pai. `app/colaboradores/services/calendario.py:579,584` · `app/folha/export.py:935` no pai.

Incidência em produção, gravação real do carimbo e renderização no app **[nao verificado]**.

## 04/12 09:51 · sessao b7660d68e021 · SUITE-POR-IMPACTO · construtor · origem=Code

RESUMO: verde | proximo: Code certificar o RED-CERTO e opus verificar a volta | onde: bin/tests/test_suite_impacto.py:237, bin/tests/test_suite_impacto.py:467

LEI-AKITA: origem=bin/suite_impacto_mapa.py:79, bin/suite_impacto.py:122, bin/suite.sh:284 | testemunha=app/chamados/tests/test_contract_texto_com_carimbo.py:35, bin/tests/test_suite_impacto.py:467 | RED=bin/tests/test_suite_impacto.py:237, :242, :274, :287, :363, :467 | quem-mais-le=bin/vizinhos_da_volta.py:27, bin/volta_intermediaria.sh:41 | juizes novos=0, regras nos instrumentos existentes | padrao=n/a (instrumento)

- O mapa `impacto-v3` propaga `F` pelo fecho estático de imports locais, incluindo `__init__.py`, imports relativos, imports dentro de funções e ciclos. Os 13 leitores apontados no anexo receberam `F *` na varredura estática da cópia. Mapas v2 devolvem `INTEIRA`. `bin/suite_impacto_mapa.py:58`, `bin/suite_impacto_mapa.py:79`, `bin/suite_impacto.py:18`, `bin/suite_impacto.py:34`
- O seletor devolve `INTEIRA` para memoização por atribuição e consulta `F` exato e `F *` para Python em `app/docs/` antes da dispensa. `bin/suite_impacto.py:122`, `bin/suite_impacto.py:215`
- Escolhi derivar `volta-inteira <base>` no próprio `suite.sh`. Com `--dir`, `--volta` e motivo vazio, o script declara o motivo após o seletor devolver `INTEIRA` e os selos passarem. Assim, a mesma chamada entrega todas as labels ao executor e a guarda segue recusando uma inteira avulsa sem motivo ou com motivo `volta-inteira` fornecido pelo chamador. `bin/suite.sh:256`, `bin/suite.sh:284`, `bin/suite.sh:336`, `bin/tests/test_suite_impacto.py:467`

**RED local.** Na base `6639b41b1`, os seis métodos novos produziram 13 falhas de asserção e zero erros. Na cura, os 33 casos de host executados passaram. Cada mutante abaixo produziu a falha esperada. `bin/tests/test_suite_impacto.py:237`, `bin/tests/test_suite_impacto.py:274`, `bin/tests/test_suite_impacto.py:363`, `bin/tests/test_suite_impacto.py:467`

- **Mapa.** Cortar a propagação perde o `F` do contrato de carimbo e dos helpers. Excluir `__init__.py`, ignorar imports relativos ou olhar só o topo da AST derruba o subcaso correspondente. `bin/tests/test_suite_impacto.py:237`, `bin/tests/test_suite_impacto.py:242`
- **Seletor.** Voltar a reconhecer cache só em decoradores devolve recorte nos três casos de atribuição. Dispensar `docs/` antes de consultar `F` omite o leitor. Apagar só a consulta pelo caminho derruba o caso sem `F *`. Aceitar o mapa v2 devolve recorte. `bin/tests/test_suite_impacto.py:274`, `bin/tests/test_suite_impacto.py:287`, `bin/tests/test_suite_impacto.py:363`
- **Volta.** Apagar o motivo interno restaura o rc 2. Apagar a entrada da inteira da volta na rota derruba a asserção de passagem pela rota simulada. `bin/tests/test_suite_impacto.py:467`

Bateria de host completa, execução real da inteira e certificação por Code e opus **[nao verificado]**.

## 04/12 09:50 · sessao 0bfc4248621b · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: vermelho bloqueia 3 | proximo: curar os três caminhos e repetir RED e mutantes antes do Opus final | onde: app/ponto/turnos.py:3090, app/ponto/status_dia.py:273, app/ponto/services/retratar_humano.py:169

### Bloqueios de comportamento

1. **PK múltipla — cura a classe no julgamento antes/depois, mas a exclusão ainda pode perder uma competência.** A união percorre todos os turnos das duas versões e reúne seus dias, inclusive quando a correção muda só a hora e preserva a assinatura dos turnos. Já a leitura da marca viva feita por `apagar` ainda retorna um único dia. Reproduzi com a fixture de dupla reivindicação de 20–21/11 e uma falha injetada só no julgamento pós-exclusão. A marca foi excluída e o callback chamou a lavra de dezembro, omitindo novembro. O caminho normal dessa fixture lava os dois. A leitura viva precisa guardar todos os dias reivindicantes antes do delete. `app/ponto/turnos.py:3088–3112`, `app/ponto/registro_batida.py:367–374`, `app/ponto/signals.py:19–33`, `app/ponto/tests/test_juiz_unico_eventos.py:379–400`

2. **Corte inclusivo — cura a carga das três portas de encerramento, mas o D4 mistura dois históricos.** O filtro `timestamp__lte=ate` roda antes do pareamento. No painel, o mapa por PK vem da carga inteira e o encerramento vem da carga cortada. Reproduzi com escala 19h–07h, E em 24/10 às 05h e S às 12h. Às 11h59, o juiz com corte atribui a E a 23/10, já encerrado naquele instante, mas o painel grava 24/10 e deixa `dia=None`. No D4 direto, com escala 08h–17h e apenas uma E às 18h, a consulta às 16h devolveu `aberto` com rótulo de batidas com saída, embora a carga cortada estivesse vazia. O golden substitui o leitor D4 real por um dublê. As duas decisões precisam consumir o mesmo histórico cortado. `app/ponto/turnos.py:3002–3004`, `app/ponto/turnos.py:3166–3191`, `app/core/services/painel_op.py:327–338`, `app/ponto/status_dia.py:270–284`, `app/ponto/tests/test_juiz_unico_eventos.py:919–924`

3. **Retratação — cura a classe dentro da porta de escrita, mas a ação humana pode sair antes da trava.** `anotar` decide pela linha relida sob trava, preserva o primeiro carimbo e só agenda a relavra quando grava. Pela ação humana, reproduzi a sequência retratar → desfazer → retratar com a cópia obtida antes de desfazer. O terceiro ato respondeu “já estava retratada”, com a linha viva, zero chamadas à trava e zero trilhas. O retorno antecipado também existe nos dois comandos S84. A decisão de idempotência precisa chegar à porta sob trava. `app/ponto/registro_batida.py:285–319`, `app/ponto/registro_batida.py:323–330`, `app/ponto/services/retratar_humano.py:169–182`, `app/ponto/services/retratar_humano.py:193–206`, `app/ponto/management/commands/passivo_disputa_retro.py:158–173`, `app/ponto/management/commands/diff_passivo_s84.py:78–85`

### Quem mais lê

| Ponto tocado | Leitores e efeito |
|---|---|
| `turnos.py:2058` | O reconciliador usa o motivo para encerrar ou adiar órfãs. Pelo booleano, o corte afeta a cobrança de entrada, a ponta pequena, o flip automático, as faltas afirmáveis e os dois usos históricos do vigia. O vigia consulta explicitamente o instante deslocado pelo teto e o instante do último evento. `app/chamados/reconciliador.py:1235–1249`, `app/ponto/management/commands/detectar_ausencias.py:461–474`, `app/ponto/services/ponta_pequena.py:58–62`, `app/ponto/services/flip_auto.py:282–283`, `app/ponto/services/fechamento.py:427–441`, `app/ponto/services/vigia_de_hora.py:60–67`, `app/ponto/services/vigia_de_hora.py:119–125` |
| `turnos.py:2116` | Cartório, emissor retroativo e supra-juiz passam a julgar os turnos até o instante da consulta. Os chamadores que fornecem turnos, feriado do posto e par completo, já os carregam com o corte. `app/ponto/services/cartorio.py:1183–1187`, `app/ponto/management/commands/emitir_furo_retroativo.py:62–63`, `app/ponto/management/commands/supra_juiz.py:120–121`, `app/colaboradores/services/feriado_do_posto.py:473–480`, `app/ponto/turnos.py:2147–2150`, `app/ponto/turnos.py:2186–2193` |
| `turnos.py:3097` | Núcleo e cartório recebem os dias ampliados pelos sinais. Fechamento por evento e restauração usam esses dias na lavra. A revisão C13 pode ampliar a faixa protegida e oferecer só ratificação. A leitura viva de `apagar` continua no ramo de um dia do bloqueio 1. `app/ponto/signals.py:19–30`, `app/ponto/signals.py:120–129`, `app/ponto/registro_batida.py:211–218`, `app/ponto/registro_batida.py:341–374`, `app/ponto/services/par_relampago_na_lista.py:335–340` |
| `turnos.py:3186` | Painel e leitor D4 passam a julgar o encerramento com corte. O D4 também alimenta calendário, espelho, relatório de furos e API. Painel e D4 passaram a pedir duas cargas históricas quando consultam a mesma janela com e sem corte. Confirmei as duas cargas no painel em memória. `app/core/services/painel_op.py:327–336`, `app/ponto/status_dia.py:270–274`, `app/ponto/turnos.py:3166–3175`, `app/colaboradores/services/calendario.py:684`, `app/ponto/services/espelho.py:170`, `app/relatorios/furos.py:129`, `app/api/views.py:1484` |
| `registro_batida.py:290` | A sentinela é exclusiva de `retratar_batida`. Recusa de geofence, ação humana e os dois comandos S84 recebem a guarda quando chegam à porta. Aprovação, foto, justificativa, vínculo de pergunta, flip, correção e restauração seguem a comparação normal de campos. A correção externa também recebe a união ampliada na lavra. `app/ponto/registro_batida.py:290–319`, `app/ponto/registro_batida.py:328–347`, `app/ponto/registro_batida.py:391`, `app/chamados/services/acoes_chamado.py:277`, `app/ponto/views.py:491`, `app/ponto/services/justificativa.py:202`, `app/chamados/services/materializacao.py:1663`, `app/ponto/services/flip_batida.py:47`, `app/chamados/services/regularizacao_ext.py:157–160` |

### RED, catracas e texto

- **RED e mutantes mordem.** Rodei os testes em memória, lendo a fonte da base pela cópia `a7c1b5b46` no lugar de `git show`. A base deu **6 falhas de asserção e 0 erros**. Perde outubro na correção, encerra cedo nas três portas e no painel, e troca o carimbo de 12h por 13h. Os cinco mutantes morreram pelos respectivos motivos, com **1, 1, 1, 2 e 1** falhas e zero erros. Na ponta, passaram **40 testes** desse módulo. O 41º requer `django.db` real, indisponível na cópia. `app/ponto/tests/juiz_unico_eventos_mutantes.py:91–98`, `app/ponto/tests/juiz_unico_eventos_mutantes.py:151–169`, `app/ponto/tests/test_juiz_unico_eventos.py:328`, `app/ponto/tests/test_juiz_unico_eventos.py:424`, `app/ponto/tests/test_juiz_unico_eventos.py:812`, `app/ponto/tests/test_juiz_unico_eventos.py:906–924`
- **Explicador e catraca corretos.** O explicador é idêntico à base. Repor a entrada E fez o selo acusar exatamente `_tz.localtime(ts).date()` como registro obsoleto. Na catraca, B1 continua no mesmo `data_local(anterior.timestamp)`, agora na linha 3102. Repor 3099 fez falhar o selo de linhas. Passaram **45 testes** das duas catracas em memória, com `SimpleTestCase` substituído por `unittest.TestCase`. Os valores vigentes são **9 pareadores, 77 derivações e 74 B1**. **ERRO-BOBO textual preexistente:** a docstring ainda diz 78 derivações e 75 B1. `app/chamados/services/explicador.py:71–88`, `app/ponto/tests/test_contract_no_batida_date.py:534–540`, `app/ponto/turnos.py:3102`, `app/core/tests/test_medida_turno_do_par.py:18`, `app/core/tests/test_medida_turno_do_par.py:114–115`, `app/core/tests/test_medida_turno_do_par.py:343`, `app/core/tests/test_medida_turno_do_par.py:569–573`
- **Delta de seis arquivos:** `try` novos **0**, `except` novos **0**, palavras de remendo da LEI-AKITA **0**. A entrega foi só leitura. Os dois `r.md` solicitados estavam ausentes na cópia. Concorrência com banco real, custo em produção e impacto financeiro efetivo ficam [nao verificado]. `CLAUDE.md:11–13`, `app/ponto/turnos.py:2058`, `app/ponto/turnos.py:2116`, `app/ponto/turnos.py:3097`, `app/ponto/turnos.py:3186`, `app/ponto/registro_batida.py:290`

## 04/12 09:42 · sessao b671f69cb0d2 · INVENTARIO-GERADOR · construtor · origem=Code

RESUMO: verde | proximo: Code reproduzir o selo e os mutantes e encaminhar ao opus verificador | onde: bin/placar_grade.py:94

O parser compartilhado reconhece o cabeçalho de obra pelas colunas da grade e acompanha o corpo da tabela auxiliar. Um separador inválido após um cabeçalho de obra fora desse corpo encerra a leitura com rc 75. [bin/placar_grade.py:83] [bin/placar_grade.py:94] [bin/gerar_inventario.py:337]

- **RED-CERTO.** Na c6d, `| id | balde | dado |` fez grade, foto e PLACAR saírem 75, apontando a linha seguinte da auxiliar. Na c6c e na c7, os três saíram 0. O teste compara bytes e mtimes da rodada e o conteúdo do PLACAR, exceto o carimbo de medição. Também cobre uma linha auxiliar que repete as dez colunas do cabeçalho de obra. [bin/tests/test_inventario_gerador.sh:494] [nao verificado]
- **Recusa preservada.** Com delimitador inválido no cabeçalho de obra, grade, foto e PLACAR saíram 75, com stdout vazio e `sem fonte: <fonte>:6` no stderr. A rodada ficou intacta mesmo com uma segunda tabela válida. [bin/tests/test_inventario_gerador.sh:530]
- **Mutantes mortos.** Restaurar a decisão pelo prefixo `id | balde` fez o caso de três colunas voltar a 75. Remover apenas a guarda do corpo auxiliar fez o caso de dez colunas voltar a 75. Remover o bloco de recusa fez o caso do delimitador inválido sair 0 e falhar no selo. [bin/placar_grade.py:94] [bin/tests/test_inventario_gerador.sh:527] [bin/tests/test_inventario_gerador.sh:560]
- **Selo inteiro na cópia.** `bash bin/tests/test_inventario_gerador.sh` saiu 0 com **37 casos verdes**. O `--conferir` da GRADE-MESTRA contou 469 obras e zero linhas não lidas. O delta final contém o parser e o selo, com zero `try` ou `except` novos. [bin/tests/test_inventario_gerador.sh:944] [bin/placar_grade.py:239] [bin/placar_grade.py:75]

O RELATO chama o PLACAR e registra a retenção quando o gerador falha. O BACKLOG-TOPO tem leitor próprio. Produção, foto oficial de 17/11 e certificação pelo Code e pelo opus ficam [nao verificado]. [bin/relato.sh:112] [bin/relato.sh:161] [bin/gerar_backlog_topo.py:11]

LEI-AKITA: origem=bin/placar_grade.py:94, testemunha=bin/tests/test_inventario_gerador.sh:494 e bin/tests/test_inventario_gerador.sh:530, RED=linha de dados de tabela auxiliar provoca rc 75 na c6d, quem-mais-le=bin/relato.sh:112 e bin/relato.sh:161, bin/gerar_backlog_topo.py:11 (leitor próprio), juizes novos=0, padrao=Architectural Invariants + Fitness Functions [app/docs/GLOSSARIO.md:14]

## 04/12 09:42 · sessao fbf1fd9724fd · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar a suite com Django e certificar os REDs | onde: app/ponto/tests/test_juiz_unico_eventos.py:424

### Curas e REDs

Os três testes novos passaram na cópia. Na base, produziram seis falhas de asserção e zero erros. Os cinco mutantes F4p também caíram por asserção. A certificação fica com o Code e o opus verificador. `app/ponto/tests/juiz_unico_eventos_mutantes.py:73`, `:151`, `:321`.

| Caso | Cura e mutante |
|---|---|
| A saída de 24/10 passa de 21h para 21h01. A PK continua nos turnos de 23 e 24/10. | O evento reúne os dias de todos os turnos que reivindicam a PK, antes e depois. O teste exige a lavra de outubro e novembro. O mutante remove essa união e sobra apenas novembro. `app/ponto/turnos.py:3095`, `app/ponto/tests/test_juiz_unico_eventos.py:305`, `app/ponto/tests/juiz_unico_eventos_mutantes.py:154`. |
| Previsto 08h–17h, entrada 08h, saída 18h. O dia está aberto às 17h59 e encerra às 18h. | Singular, janela e `CargaDaJanela` passam `ate=agora` à carga histórica, que inclui a marca no instante exato. Três mutantes retiram o corte, um por caminho. O da carga também antecipa a publicação do D4 no painel. `app/ponto/turnos.py:2058`, `:2116`, `:3002`, `:3186`, `app/ponto/tests/test_juiz_unico_eventos.py:901`, `app/ponto/tests/juiz_unico_eventos_mutantes.py:158`. |
| Duas cópias vivas da saída são usadas às 12h e às 13h. | A guarda usa a linha relida sob a trava de `anotar`. A segunda chamada preserva o carimbo das 12h, a trilha única e um único agendamento de lavra. O mutante volta a consultar a cópia do chamador e grava 13h. `app/ponto/registro_batida.py:285`, `:328`, `app/ponto/tests/test_juiz_unico_eventos.py:796`, `app/ponto/tests/juiz_unico_eventos_mutantes.py:167`. |

A entrada `E` obsoleta do explicador saiu do registro. Restaurá-la em memória faz `test_registro_por_sitio` falhar com zero sítios novos e uma entrada obsoleta. A catraca de medidas atualizou apenas a linha congelada de `julgar_evento_da_batida`. `app/chamados/services/explicador.py:76`, `app/ponto/tests/test_contract_no_batida_date.py:534`, `app/core/tests/test_medida_turno_do_par.py:343`.

### Vereditos locais

- **Ruff** passou na árvore `app/` com o `ruff.toml` da raia. `app/ruff.toml:3`.
- **`test_juiz_unico_eventos`** teve 40 de 41 casos aprovados. O caso restante parou ao importar `django.db`. `app/ponto/tests/test_juiz_unico_eventos.py:424`.
- **`test_medida_turno_do_par` e `test_contract_no_batida_date`** passaram, 35 e 10 testes respectivamente, com `SimpleTestCase` substituído por `unittest.TestCase` apenas em memória. A execução com Django fica [nao verificado]. `app/core/tests/test_medida_turno_do_par.py:109`, `app/ponto/tests/test_contract_no_batida_date.py:6`.
- **`test_feriado_um_juiz`, `test_porta_batida` e os testes Django do painel** foram invocados e ficaram bloqueados por dependências Django ausentes. O D4 real foi exercitado em memória no RED de encerramento. `app/ponto/tests/test_feriado_um_juiz.py:15`, `app/ponto/tests/test_porta_batida.py:14`, `app/core/tests/test_painel_op_turno_aberto_ancora.py:11`, `app/core/tests/test_painel_op_turno_pelo_juiz.py:17`, `app/core/tests/test_e4_7iii_lote_d4.py:20`, `app/core/tests/test_e4_7iii_painel_e_presenca.py:27`, `app/ponto/tests/test_juiz_unico_eventos.py:920`.

### Quem mais lê

| Função tocada | Chamadores diretos de produção |
|---|---|
| `julgar_evento_da_batida` | Julgamento do save, signals de exclusão, porta `apagar` e guarda de reapresentação. `app/ponto/turnos.py:3117`, `app/ponto/signals.py:24`, `:124`, `app/ponto/registro_batida.py:369`, `app/ponto/services/par_relampago_na_lista.py:336`. |
| `dia_encerrado_motivo` | `dia_encerrado` e reconciliador de chamados. `app/ponto/turnos.py:2037`, `app/chamados/reconciliador.py:1235`. |
| `dias_encerrados` | Par completo, prévia de feriado, cartório, emissão retroativa e supra-juiz. Os dois chamadores que fornecem turnos já os carregam com `ate=agora`. `app/ponto/turnos.py:2148`, `app/colaboradores/services/feriado_do_posto.py:473`, `:479`, `app/ponto/services/cartorio.py:1186`, `app/ponto/management/commands/emitir_furo_retroativo.py:63`, `app/ponto/management/commands/supra_juiz.py:121`. |
| `CargaDaJanela.dias_encerrados` | D4 do painel e leitor do status lavrado. `app/core/services/painel_op.py:334`, `app/ponto/status_dia.py:274`. |
| `retratar_batida` | Retratação humana, recusa fora do posto e comandos de passivo. `app/ponto/services/retratar_humano.py:175`, `app/chamados/services/acoes_chamado.py:277`, `app/ponto/management/commands/passivo_disputa_retro.py:164`, `app/ponto/management/commands/diff_passivo_s84.py:82`. |
| `anotar` | Retratação, restauração, foto, aprovação, justificativas, flip, ações de chamado, vínculo de pergunta, regularização externa e comando de medição. `app/ponto/registro_batida.py:328`, `:346`, `:391`, `app/ponto/views.py:491`, `:1867`, `app/ponto/services/justificativa.py:202`, `:497`, `app/ponto/services/retratar_humano.py:203`, `app/ponto/services/flip_batida.py:47`, `app/chamados/services/acoes_chamado.py:54`, `app/chamados/services/materializacao.py:1663`, `app/chamados/services/regularizacao_ext.py:157`, `app/ponto/management/commands/medir_p95_juiz_unico.py:96`. |

Impacto e p95 ficam para a sessão [nao verificado].

LEI-AKITA origem=app/ponto/turnos.py:2058,:2116,:3097,:3186 e app/ponto/registro_batida.py:290 | testemunha=app/ponto/tests/test_juiz_unico_eventos.py:305,:796,:901 | RED=app/ponto/tests/juiz_unico_eventos_mutantes.py:151 | quem-mais-le=censo acima | juizes novos=0 | padrao=juiz único

## 04/12 09:40 · sessao aa0ee3232147 · RAMO2-HERANCA-VAO · sonda · origem=Code

RESUMO: achado 1 | proximo: sem vez | onde: app/ponto/motor_calculo_v2.py:2607

### Contagem da sonda

As referências a `q.md` contam as linhas do texto enviado a partir do primeiro `OBRA:`.

| Métrica | Resultado | Fonte |
|---|---:|---|
| Colaboradores | 640 | `q.md:70` |
| Pares | 44.935 | `q.md:71` |
| Vãos não negativos | 44.297 | `q.md:74`, `q.md:50–54` |
| Vãos de 0 a 6 h, inclusive | 18.081 | `q.md:72` |
| Vãos em `[21.540, 21.600)` s | 1 | `q.md:73` |
| Vãos de exatamente 21.600 s | 0, inferido pela ausência da chave | `q.md:55–56`, `q.md:64–75` |
| Vãos em `[21.600, 21.660)` s | 0, inferido pela ausência da chave | `q.md:58–59`, `q.md:64–75` |
| `colab_21600s:<pk>` | Nenhuma linha | `q.md:55–57`, `q.md:64–75` |

Os zeros pressupõem que o bloco raspado preserva todas as linhas de contagem. O script só cria essas chaves quando incrementa o contador e imprime todas as chaves criadas. A integralidade da saída original e o hash Git da cópia ficam [nao verificado]. `q.md:55–65`

### Comparação com o MotorBase

**A subtração coincide quando usa os mesmos dois instantes. A sequência de pares pode divergir.** A sonda subtrai a saída do par anterior da entrada do seguinte em segundos. O motor faz a mesma subtração entre seus períodos, divide por 3.600 e inclui 6 h exatas na herança de `data_jornada`. A RAMO2-LEI-A registra o limite estrito de menos de 6 h. `q.md:50–63`, `app/ponto/motor_calculo_v2.py:2600–2623`, `app/docs/CORTES.md:657`

- **Bordas dos períodos.** A sonda ordena as batidas de cada turno fechado e as toma duas a duas, inclusive dentro do turno. O adaptador gera um período pelas bordas `t.entrada` e `t.saida` e entrega as pausas em separado. O motor também filtra tipos e duplicatas, usa parâmetros próprios no pareamento e pode substituir períodos da geometria por um período definido pela ata. Se a entrada desse período estiver ausente do mapa do juiz de turno, o laço ainda a processa e usa a data civil como ponto de partida. `q.md:42–50`, `app/ponto/adaptador_motor.py:29–45`, `app/ponto/motor_calculo_v2.py:494–533`, `app/ponto/motor_calculo_v2.py:712–718`, `app/ponto/motor_calculo_v2.py:974–989`, `app/ponto/motor_calculo_v2.py:2546–2554`, `app/ponto/motor_calculo_v2.py:2600–2608`
- **Abertos e janela.** A sonda descarta turnos abertos e compara os pares restantes na sequência do colaborador, na janela de 21/08 a 03/12/2026 por `data_turno`. Um período aberto pode receber a herança no motor, mas deixa `_prev_fim = None` para o seguinte. O estado reinicia a cada `calcular_mes`, e a checagem do vão ocorre antes do filtro por competência. `q.md:36–50`, `app/ponto/turnos.py:2005–2009`, `app/ponto/adaptador_motor.py:37–43`, `app/ponto/motor_calculo_v2.py:2581–2582`, `app/ponto/motor_calculo_v2.py:2600–2632`
- **Segundos e fuso.** A sonda subtrai os `timestamp` diretamente. O motor chama `localizar` nas duas pontas, convertendo valores com fuso e interpretando valores sem fuso como hora local. A configuração da cópia usa `America/Sao_Paulo` com `USE_TZ=True`. A busca da batida correspondente à ata usa uma chave por minuto, mas as bordas aceitas recuperam o timestamp da batida com os segundos e microssegundos. `q.md:45–51`, `app/config/settings/base.py:94–96`, `app/ponto/motor_calculo_v2.py:28`, `app/ponto/motor_calculo_v2.py:73–79`, `app/ponto/motor_calculo_v2.py:620–636`, `app/ponto/motor_calculo_v2.py:663–672`, `app/ponto/motor_calculo_v2.py:2606`, `app/ponto/motor_calculo_v2.py:2623`

Quantidade de vãos de 6 h exatas efetivamente avaliados pelo MotorBase em produção, colaboradores envolvidos e efeito na apuração: [nao verificado].

## 04/12 09:39 · sessao db106e200a31 · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

RESUMO: achado 1 | proximo: Code roda RED-CERTO e GREEN dos tres modulos | onde: app/core/tests/smoke_processo.py:10

Os quatro pontos de lançamento usam um helper que abre sessão própria, envia `SIGKILL` ao grupo no prazo e falha com o nome do cenário e o limite. O teste novo usa prazo de 2 s e um alarme independente de 6 s no neto para que o RED também termine. [Helper](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/smoke_processo.py:10) · [Teste do neto](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/test_smoke_feriado_chromium_encerramento.py:19) [nao verificado]

- `MUT_SEM_KILL` troca o callback de `fim` por um callback vazio. O RED exige falha do módulo de encerramento em menos de 900 s. [Caso A](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/r.md:16)
- `MUT_KILL_SO_FILHO` troca `os.killpg(...)` por `processo.kill()`. O RED exige que o teste falhe na asserção de duração, pois o neto mantém o pipe aberto até seu próprio alarme. [Caso B](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/r.md:17) [nao verificado]

A sintaxe dos cinco arquivos Python passou na checagem estática. A causa exata da trava do c8, os dois REDs e o GREEN dos três módulos seguem [nao verificado]. O censo e a LEI-AKITA estão no [r.md](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/r.md:5). [nao verificado]

## 04/12 09:28 · sessao 77b0006eb0c9 · SUITE-POR-IMPACTO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: cobrir leitores indiretos e provar a execução da INTEIRA pela volta | onde: bin/suite_impacto_mapa.py:73, bin/suite.sh:330

**1. A c6 inclui os três exemplos, mas ainda pode omitir contratos.** Rodei o gerador v2 sobre a cópia e confirmei `F *` para `test_pdf_nao_calcula`, B5-j e `test_s5b_porta_unica`. Cada um passa a entrar no recorte quando seu módulo consta no inventário e o Python tocado chega à consulta de fontes. A cura de todos os itens do parecer final c5 fica **[nao verificado]**, pois o parecer integral não veio no dado fornecido. `app/relatorios/tests/test_pdf_nao_calcula.py:82`, `app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:167`, `app/ponto/tests/test_s5b_porta_unica.py:33`, `bin/suite_impacto.py:219`

Reproduzi uma omissão com código da cópia. `test_contract_texto_com_carimbo` varre `.py` por `core.censo_fonte.codigo_de`, que abre o arquivo em outro módulo. O gerador emite **zero `F`** para o contrato. Em memória, uma escrita sem carimbo inserida num ramo inalcançável de `furo_sem_canal.medir` fez o verificador do contrato acusar a linha 106. Com um registro `L` simulado para o teste que chama `medir`, o seletor devolveu o recorte com esse teste e omitiu o contrato. `app/chamados/tests/test_contract_texto_com_carimbo.py:148`, `app/core/censo_fonte.py:110`, `app/chamados/services/furo_sem_canal.py:105`, `app/chamados/tests/test_o66_furo_sem_canal.py:109`, `bin/suite_impacto_mapa.py:66`, `bin/suite_impacto.py:230`

A guarda de memoização reconhece os decoradores importados diretamente e os qualificados por `functools`, inclusive aliases de importação. Em memória, `memo = lru_cache(maxsize=64)` seguido de `@memo` escapou, assim como `f = cache(f)`. A consulta de `F` também vem depois do descarte de `app/docs/`, portanto um `.py` modificado ali passa sem consultar os leitores. `bin/suite_impacto.py:124`, `bin/suite_impacto.py:219`

**2. Censo estático por módulo.** Inventariei **2.583 módulos Python com definições `test*`**, dos quais **2.513** estão sob as `LABELS` da régua. A triagem encontrou **614 módulos com sinais de leitura de fonte**. Ao rodar o gerador v2 sobre esses módulos elegíveis, **585** receberam algum `F`, sendo **544** com `F *` e **41** só com vínculo por caminho. Os outros **29** se dividem em **7 dentro da régua sem `F`** e **22 fora das `LABELS`**. Um vínculo por caminho pode cobrir só parte do que o módulo lê. O total semântico de testes individuais que leem fonte e o total de vínculos do mapa noturno efetivo ficam **[nao verificado]**. O mapa real depende da descoberta do runner após a quarentena. `bin/regua.sh:23`, `bin/suite_impacto_mapa.py:56`, `bin/suite_impacto_mapa.py:145`, `bin/suite_impacto_runner.py:8`, `app/core/runner_quarentena.py:75`

| Sinal estático, com sobreposição | Módulos | Com algum `F` |
|---|---:|---:|
| `ast.parse`, descontados os casos identificados de fonte sintética entre os candidatos sem vínculo | 374 | 370 |
| `getsource`, `getsourcelines` ou `get_source` | 214 | 194 |
| `glob` ou `rglob` de `.py` | 33 | 33 |
| `open`, `read_text` ou `read_bytes` com indício de fonte Python | 357 | 355 |
| Chamadas a `codigo_de` ou `linhas_de_codigo` | 32 | 25 |

O filtro de leitura é uma triagem. Por exemplo, `ast.parse` também recebe strings de teste. Os números da coluna `F` vêm da regra efetiva do gerador. `app/chamados/tests/test_e4c_f5_item1_devolucao_ato_ou_coluna.py:32`, `bin/suite_impacto_mapa.py:56`, `app/core/censo_fonte.py:110`

**Dentro da régua, sem `F`, na triagem:**

- `app/chamados/tests/test_contract_autor_muda.py:40`, `app/chamados/tests/test_contract_pergunta_fato.py:21`, `app/chamados/tests/test_contract_texto_com_carimbo.py:161`
- `app/chamados/tests/test_contract_via_muda.py:22`, `app/chamados/tests/test_contract_via_sem_declaracao.py:67`
- `app/core/tests/test_contract_import_local_resolve.py:72`, `app/core/tests/test_contract_reciclagem.py:46`

**Mais seis leitores indiretos confirmados fora dessa triagem, todos sem `F`:**

- `app/chamados/tests/test_e1_v15g.py:141` e `app/chamados/tests/test_e3_item1b.py:224` leem pelo helper de `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:333`.
- `app/chamados/tests/test_e2_pergunta_so_ao_c6.py:216` chega a `inspect.getsource` por `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:45` e `app/chamados/tests/cortes_f2_f9_apoio.py:109`.
- `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:54` chama a varredura de `app/chamados/tests/e4b_c12_ast.py:32`.
- `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:29` e `app/chamados/tests/test_e4c_f5_voltaC_sitios.py:25` delegam a leitura a `app/chamados/tests/test_e4c_f5_selo_chamada.py:152`.

**Fora das `LABELS`, os 22 da triagem ficam em `mensageria/nucleo/tests/`:**

- `test_contract_host_do_tenant.py:74`, `test_eixo_dia.py:69`, `test_esmeril_haiku.py:36`, `test_estrategia_da_fila.py:195`, `test_fabrica_ligada.py:79`
- `test_ferramenta_certificacao.py:41`, `test_ferramenta_chamados_em_competencia_trancada.py:34`, `test_ferramenta_contratos_estruturais.py:45`, `test_ferramenta_devices_por_plataforma.py:34`, `test_ferramenta_dia_da_frota.py:41`, `test_ferramenta_em_turno_agora.py:42`
- `test_ferramenta_erro.py:7`, `test_ferramenta_ficha.py:39`, `test_ferramenta_legenda.py:27`, `test_ferramenta_pessoa.py:98`, `test_ferramenta_resolver_dia_recusado.py:33`, `test_ferramenta_senhas_provisorias.py:33`, `test_ferramenta_turno_invariante.py:47`
- `test_haiku_argumenta.py:44`, `test_jornada_de_onde.py:77`, `test_pedido_de_lote.py:47`, `test_procedimentos_no_prompt.py:117`

Os selos shell também ficam fora do mapa e têm execução própria na bateria de host. Dois exemplos que leem Python são `bin/tests/test_mapa_juizes.sh:21` e `bin/tests/test_ia_mapa_ferramentas.sh:12`. O censo semântico dos selos shell fica **[nao verificado]**. `bin/suite_impacto_host.sh:5`, `bin/suite_impacto_mapa.py:145`

**3. Os REDs falham pelo motivo certo.** Executei os dois métodos em memória, com Git e E/S simulados. Os blobs dos instrumentos da c5 reconstruídos do delta conferiram com os do anexo. Na **c5**, os três subcasos AST falharam porque faltou `test_estrutura`, e o de memoização falhou porque saiu um recorte em vez de `INTEIRA`. Foram **4 falhas e 0 erros**. Na **c6**, os dois métodos passaram. Remover toda a inclusão `F` matou os três subcasos AST. Remover **só a inclusão por caminho** deixou todos verdes, pois o caso literal usa `read_text`, ganha `F *` também e ainda entra. Falta um caso em que a seleção dependa exclusivamente de `F <caminho>`. `bin/tests/test_suite_impacto.py:183`, `bin/tests/test_suite_impacto.py:217`, `bin/tests/test_suite_impacto.py:230`, `bin/suite_impacto_mapa.py:68`, `bin/suite_impacto.py:230`

**4. A volta intermediária reconhece `INTEIRA`, mas a porta comum recusa sem `--motivo`.** `vizinhos_da_volta.py` delega ao seletor e o par gerador/leitor concorda em v2. Um v1 devolve `cabeçalho do mapa inválido`, que o seletor converte em `INTEIRA`. O mesmo caminho vale para a nova guarda de cache. A chamada intermediária envia `--volta` sem motivo. Executei a guarda real de `suite.sh` em memória com `_decisao=INTEIRA` e confirmei **rc 2** antes de rodar a suíte. O wrapper registra a volta como vermelha. A guarda já existia e o próprio selo de template espera rc 2, embora o contrato da obra diga que a volta sem mapa cai na inteira. A rota final com motivo tem passagem própria. `bin/vizinhos_da_volta.py:27`, `bin/suite_impacto.py:36`, `bin/suite_impacto.py:227`, `bin/suite_impacto.py:264`, `bin/volta_intermediaria.sh:39`, `bin/volta_intermediaria.sh:59`, `bin/suite.sh:266`, `bin/suite.sh:330`, `bin/tests/test_suite_impacto.py:395`, `app/docs/RELATO.md:652`

O **ESTADO** lê recibos, marcos de janela e merges. A mudança de versão do mapa fica fora dessa interface. A medição real de inteiras por pouso fica **[nao verificado]**. `bin/gerar_estado.py:323`, `bin/suite_impacto_estado.py:9`, `bin/suite_impacto_estado.py:26`

**5. Remendos e JUIZ-FECHADA.** No delta, **0 `try`, 0 `except` e 0 ocorrências** de `remendo`, `paliativo`, `contorno`, `fallback`, `gambiarra`, `workaround`, `hack`, `quebra-galho`, `tapa-buraco`, `hotfix` ou `shim`. **0 de 3 arquivos** tocam a JUIZ-FECHADA. Executei a função do wrapper sobre os três caminhos e conferi o texto do selo na base e na c6. `bin/suite_impacto.py:124`, `bin/suite_impacto_mapa.py:56`, `bin/tests/test_suite_impacto.py:133`, `bin/codex_pergunta.sh:278`, `bin/codex_pergunta.sh:332`

## 04/12 09:28 · sessao 1928706d0b66 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 5 | proximo: corrigir os tres caminhos funcionais e comprovar impacto e p95 na arvore recomposta | onde: app/ponto/turnos.py:3095

O diff está **vermelho**. Dos seis bloqueios do `ver_f4m`, três estão curados no recorte original, um está parcialmente curado e dois seguem sem comprovação. A leitura da cópia revelou mais dois defeitos de comportamento. O relato enumera os seis bloqueios originais em `app/docs/RELATO.md:647`.

## Recomposição

Conferi os 18 blobs de destino do `delta.diff`. Todos coincidem com a cópia, inclusive `ponto/turnos.py` (`fd0ee75d2`). No trecho em conflito, a cópia mantém a célula fornecida como autoridade dentro da janela declarada, inclui a escala geradora entre as candidatas, segmenta pelo vínculo do dia e reaproveita o DNA congelado. A carga histórica, o limite inclusivo `ate` e a reapresentação C13 também estão presentes. A preservação **integral** do que entrou entre a base antiga e `34be83b7b`, e do que estava em `a54efa4bb`, fica **[nao verificado]**. A cópia veio sem os objetos Git necessários à comparação. `app/ponto/turnos.py:1850`, `:1915`, `:1942`, `:3002`, `:3041`, `:3059`.

O `ARQUITETURA.mmd` bateu com a renderização em memória. A comparação integral do `MAPA.md` exige o resolvedor de URLs do Django e fica **[nao verificado]**. `app/core/management/commands/gerar_diagrama.py:911`, `:921`, `:799`; `app/core/portas_da_tela.py:130`.

## Os seis bloqueios do `ver_f4m`

| Item | Veredito na cópia |
|---|---|
| 1. Impacto | **Aberto [nao verificado].** O relato registra a colheita de `impacto2`. O DIFF pareado, o resultado por competência e a vinculação ao hash recomposto não vieram no dado. `app/docs/RELATO.md:647`, `:665`, `:18221`. |
| 2. p95 | **Aberto [nao verificado].** O comando existe e tem guarda de ensaio. O p95 comparativo não veio no dado. O tempo de `registrar_batida` é medido dentro de uma transação revertida, portanto exclui a lavra agendada em `on_commit`. Painel e fechamento da frota têm amostras próprias. `app/ponto/management/commands/medir_p95_juiz_unico.py:30`, `:54`, `:60`, `:89`, `:99`; `app/ponto/services/fechamento.py:1992`. |
| 3. `anotar` julga o antes obsoleto | **Parcial.** O cenário original usa a linha relida sob trava e o save seguinte captura seu próprio antes. A guarda de `retratar_batida` ainda consulta a instância do chamador antes da trava. Em memória, duas cópias vivas da mesma marca produziram duas trilhas e a segunda trocou o carimbo de 12h por 13h. O RED existente altera o `tipo` da cópia, e o teste de idempotência relê a linha antes de repetir. `app/ponto/registro_batida.py:284`, `:302`, `:315`; `app/ponto/signals.py:36`; `app/ponto/tests/test_juiz_unico_eventos.py:759`, `:769`; `app/ponto/tests/test_porta_batida.py:66`. |
| 4. Regularização como segundo escritor | **Curado no escopo auditado.** O lote chama `registrar_batida`, `anotar` e `apagar`. A trava dos donos antecede a verificação de disputa aberta. Os mutantes que devolvem o `save` e o `delete` diretos falharam por asserção. `app/chamados/services/regularizacao_ext.py:67`, `:104`, `:139`, `:157`; `app/ponto/tests/juiz_unico_eventos_mutantes.py:114`; `app/ponto/tests/test_juiz_unico_eventos.py:792`, `:805`. |
| 5. C6 em lote sem corte | **Curado no C6.** O singular e o lote passam `ate=agora`. A carga filtra por `timestamp <= ate`, e o C6 recorta o resultado por `data_turno`. O RED distingue um segundo antes da saída do instante exato. `app/chamados/juizes.py:451`; `app/chamados/services/carga_pergunta_viva.py:161`; `app/ponto/turnos.py:3002`, `:3163`; `app/ponto/tests/test_juiz_unico_eventos.py:815`. |
| 6. `par_completo` por recorte civil | **Curado no singular e na janela.** O singular encontra os dias pelos turnos que contêm as duas PKs. Ambos respeitam o instante informado. Os mutantes de recorte civil e de remoção do corte falharam por asserção. `app/ponto/turnos.py:2139`, `:2187`; `app/ponto/tests/juiz_unico_eventos_mutantes.py:129`; `app/ponto/tests/test_juiz_unico_eventos.py:831`, `:841`. |

## Dois defeitos de comportamento na árvore recomposta

- **Uma correção pode deixar uma competência sem lavra.** Reusei em memória o caso de dupla reivindicação do teste e movi a saída de 21h para 21h01. A PK continuou nos turnos de 23 e 24/10, que pertenciam a competências distintas. A porta entregou somente 24/10 e chamou somente a lavra de novembro. O mapa por PK sobrescreve o primeiro dia, e a assinatura empregada para detectar mudanças compara PKs e estado aberto. Mudar só o instante preserva essa assinatura. `app/ponto/tests/test_juiz_unico_eventos.py:282`; `app/ponto/turnos.py:2981`, `:3095`, `:3104`; `app/ponto/registro_batida.py:310`; `app/ponto/services/fechamento.py:1968`.
- **O encerramento direto e em lote leem batida posterior ao corte.** Em memória, com turno previsto 08h–17h, entrada às 08h e saída às 18h, às 17h59 tanto `dia_encerrado` como `dias_encerrados` responderam encerrado. Com a geometria cortada às 17h59, o veredito foi aberto. A variante de `CargaDaJanela` também carrega os turnos sem `ate`, e o painel consome essa resposta. `app/ponto/tests/test_juiz_unico_eventos.py:841`; `app/ponto/turnos.py:2052`, `:2115`, `:3179`; `app/core/services/painel_op.py:327`.

## Escritores, leitores e derivações

| Dado | Escritor → leitores |
|---|---|
| `Batida.colaborador`, `timestamp`, `tipo`, `origem`, `canal` e demais campos de criação | `registrar_batida` cria. `anotar` altera os campos autorizados, incluindo `timestamp`, `tipo`, aprovação, retratação, foto, justificativa e pergunta de origem. `apagar` exclui. A carga histórica lê o universo apurável pelo colaborador, instante e `retratada_em`. O censo AST de `app/` encontrou as escritas atribuídas a `Batida` na porta. `app/ponto/registro_batida.py:119`, `:174`, `:238`, `:304`, `:353`, `:415`, `:425`; `app/ponto/turnos.py:2896`, `:3002`; `app/core/censo_escritas.py:701`. |
| Versão anterior, dias afetados e projeções | `anotar` fornece `_batida_anterior_travada`, e o `pre_save` captura `_batida_anterior` quando necessário. O juiz escreve `_dias_salvamento`; o receiver de exclusão escreve `_dias_exclusao`. Núcleo, cartório e fechamento consomem os dias. O núcleo escreve `TurnoMaterializado`; o fechamento escreve o mensal e delega a lavra a `dia_pago`. `app/ponto/registro_batida.py:284`, `:369`; `app/ponto/signals.py:19`, `:36`, `:120`; `app/ponto/turnos.py:3112`; `app/ponto/nucleo.py:40`, `:61`; `app/ponto/services/fechamento.py:1051`, `:1245`, `:1300`; `app/ponto/services/dia_pago.py:394`. |
| `data_turno`, mapa por PK e estado da regularização | O pareador produz `data_turno`; a mesma carga produz o mapa para espelho, painel e adesão. A regularização lê ação, alvo e horário, chama a porta da batida e grava `batida_alvo`, `aplicada_em`, referências de entrada/saída e o estado do lote. `app/ponto/turnos.py:1951`, `:2981`, `:3060`; `app/ponto/services/espelho.py:471`; `app/core/services/painel_op.py:330`; `app/colaboradores/services/pos_vinculo.py:37`; `app/chamados/services/regularizacao_ext.py:127`, `:166`, `:192`, `:201`. |

O parecer por turno converge no mesmo pareador nesses caminhos. A dívida de juiz paralelo continua registrada em **102 sítios J, 65 escopos**, incluindo o degrau que deriva o dia civil de uma PK em `chamados/juizes.py`, no singular e no lote. O placar conserva a célula vermelha. Há ainda relógio fora da borda no `flip`, quando falta `TurnoMaterializado`, e no cartório acionado pelo signal, que lê o relógio novamente. `app/chamados/juizes.py:52`, `:202`; `app/ponto/tests/test_contract_no_batida_date.py:169`, `:497`, `:516`; `app/core/contratos_estruturais.py:225`; `app/ponto/services/flip_batida.py:54`; `app/ponto/signals.py:97`; `app/ponto/services/cartorio.py:2082`, `:2108`, `:2117`.

## REDs, exceções e catracas

- **`test_feriado_um_juiz.py:130/:138`.** O primeiro verifica a propagação das duas falhas de lavra e o rollback por meio da transação simulada. O segundo verifica que a marca restaura e que o mensal fica sem escrita fora do universo. Ambos substituem a carga histórica por `{}`, então nenhum detecta a perda de um dia julgado no save. O relógio do fechamento está fixado nos dois. Execução desses dois testes com Django **[nao verificado]**. `app/ponto/tests/test_feriado_um_juiz.py:130`, `:138`, `:163`, `:178`, `:221`, `:230`, `:243`, `:336`.
- **`test_porta_batida.py:85/:90`.** O primeiro exige a recusa de `canal`. O segundo exige que `timestamp` mude no banco, mas passa sem pedir ou verificar a lavra prometida no comentário. Os dois usam `_batida()`, que lê `timezone.now()` real. O selo estático passou porque o arquivo já consta da dívida de relógio. `app/ponto/tests/test_porta_batida.py:44`, `:85`, `:90`; `app/ponto/registro_batida.py:310`; `app/core/tests/testes_sem_relogio.txt:411`.
- **`test_contract_crons.py:227`.** O endereço correto é `app/chamados/tests/test_contract_crons.py:227`. Rodei a asserção em memória. Passou com a declaração e falhou citando `medir_p95_juiz_unico` ao retirar só essa chave. O teste cobre a declaração do comando. `app/config/crons.py:770`; `app/chamados/tests/test_contract_crons.py:214`, `:227`.
- **Exceções e mutantes.** O `except Exception` de registro foi movido para `_proteger_fechamento_por_evento`, que agora também protege o agendamento após exclusão. No fechamento, a captura existente passou a operar por dia. O `IntegrityError` da correção externa já existia no trecho antigo do anexo. Os nove mutantes F4n acessíveis em memória falharam por asserção. Os antigos `m2`, `m4` e `m5` pararam no `git show` antes do teste, portanto a mordida deles nesta cópia fica **[nao verificado]**. `app/ponto/registro_batida.py:200`, `:371`; `app/ponto/services/fechamento.py:1971`, `:1986`; `app/chamados/services/regularizacao_ext.py:156`; `app/ponto/tests/juiz_unico_eventos_mutantes.py:61`, `:83`, `:155`, `:162`, `:165`.
- **77/74 bate.** Rodei o censo do próprio teste sobre **788 arquivos**, sem ilegíveis. Deu **9 pareadores, 77 derivações, A1=6 e B1=74**. Os **35 testes** da catraca passaram em memória, incluindo identidades, composição e linhas. **ERRO-BOBO na outra catraca:** `test_registro_por_sitio` falhou por uma entrada `E` obsoleta em `_explicar_validada`. O registro espera `_tz.localtime(ts).date()` e o código atual usa limites por instante. O teste apontou zero sítios novos. `app/core/tests/test_medida_turno_do_par.py:31`, `:114`, `:513`, `:553`, `:569`; `app/ponto/tests/test_contract_no_batida_date.py:199`, `:536`; `app/chamados/services/explicador.py:76`.

## 04/12 09:25 · sessao d11c4d88dd6b · INVENTARIO-GERADOR · verificador · origem=Code

RESUMO: vermelho 1 | proximo: distinguir cabeçalho de obra de dado em tabela auxiliar e ampliar o selo para três colunas | onde: bin/placar_grade.py:93

1. **A c6d cura o vermelho original e introduz uma recusa indevida.** Na grade ou na foto da fixture, o delimitador inválido agora dá rc 75, stdout vazio e `sem fonte: <fonte>:6` no stderr. As saídas da rodada ficam intactas e a segunda tabela válida não encobre o erro. Os casos existentes de tabela interrompida e de auxiliar com duas colunas passaram em memória. A regressão aparece numa tabela auxiliar válida de três colunas com a linha de dados `| id | balde | dado |`. O gerador e o PLACAR saíram 0 na base e 75 na c6d, que apontou a linha seguinte como separador inválido. [bin/placar_grade.py:90](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/placar_grade.py:90) [bin/gerar_inventario.py:577](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/gerar_inventario.py:577) [bin/tests/test_inventario_gerador.sh:471](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/tests/test_inventario_gerador.sh:471) [bin/tests/test_inventario_gerador.sh:527](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/tests/test_inventario_gerador.sh:527)

2. **O caso novo falha pela regra certa na base e mata o mutante.** Executei a função do selo em memória, com armazenamento e trava simulados. A base reconstruída pelo delta, com os três hashes de blob conferidos, e o mutante que só remove o bloco de recusa falharam no mesmo `assert`. Grade e foto saíram 0 e alteraram a rodada. O PLACAR saiu 0 e gerou saída com duas obras lidas. A c6d passou nas três verificações. O selo de ponta a ponta em disco ficou [nao verificado]. [bin/placar_grade.py:93](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/placar_grade.py:93) [bin/tests/test_inventario_gerador.sh:494](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/tests/test_inventario_gerador.sh:494) [bin/tests/test_inventario_gerador.sh:524](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/tests/test_inventario_gerador.sh:524)

3. **Leitores.** Na GRADE-MESTRA da cópia, os sete cabeçalhos de obra têm delimitador válido. O `--conferir` saiu 0 com 469 obras e zero linhas não lidas. Em memória, `--placar` gerou a saída, `--cabecalho` reproduziu os mesmos bytes e a leitura atual da ESPINHA-E retornou 77 obras. O BACKLOG da cópia não tem linha com o prefixo `id | balde`. O gerador o indexa por ID fora do parser da grade, e o leitor próprio do BACKLOG-TOPO saiu 0 em memória. [app/docs/GRADE-MESTRA.md:35](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/app/docs/GRADE-MESTRA.md:35) [bin/placar_grade.py:222](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/placar_grade.py:222) [bin/gerar_inventario.py:336](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/gerar_inventario.py:336) [bin/gerar_inventario.py:386](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/gerar_inventario.py:386) [bin/gerar_backlog_topo.py:11](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/gerar_backlog_topo.py:11)

   No `relato.sh`, o rc 75 do PLACAR sobre a grade atual vira rc 1 e interrompe o fluxo antes do gerador e da publicação. Com grade válida e foto inválida, o rc 75 vem do gerador e cai no ramo que registra `inventário retido` e segue. O selo de RELATO simula sucesso do PLACAR e, portanto, não cobre o primeiro caminho. Produção, a foto oficial de 17/11 e a publicação completa ficaram [nao verificado]. [bin/relato.sh:112](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/relato.sh:112) [bin/relato.sh:161](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/relato.sh:161) [bin/gerar_inventario.py:444](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/gerar_inventario.py:444) [bin/tests/test_inventario_gerador.sh:719](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/tests/test_inventario_gerador.sh:719)

4. **Contagem no delta.** Zero `try` novos e zero `except` novos. Zero palavras de remendo nas adições, na busca por `remendo`, `gambiarra`, `paliativo`, `provisório`, `contorno`, `hack`, `workaround`, `fallback`, `bypass`, `shim`, `TODO` e `FIXME`. [bin/placar_grade.py:70](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/placar_grade.py:70) [bin/gerar_inventario.py:337](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/gerar_inventario.py:337) [bin/tests/test_inventario_gerador.sh:494](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/tests/test_inventario_gerador.sh:494)

5. **JUIZ-FECHADA.** A função `fechada()` devolveu `False` para os três caminhos do delta. O selo tem zero correspondências com os 12 nomes protegidos, tanto na base reconstruída quanto na c6d. [bin/codex_pergunta.sh:278](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/codex_pergunta.sh:278) [bin/codex_pergunta.sh:332](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/codex_pergunta.sh:332)

_10205 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
