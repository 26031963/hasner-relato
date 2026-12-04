# CODEX-ESTADO

> Ultima resposta processada: **04/12/2026 11:41** · publicado em **04/12/2026 11:41** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 04/12 11:41 · sessao fc90fb5db9a2 · RAZAO-DA-SOBRA · construtor · origem=Code

RESUMO: verde | proximo: rodar a suite no container pelo Code e verificar com o opus | onde: app/core/juizes.py:911

Reancorei `PENDENTES['tela']` na primeira linha do laço de `somar_periodos`. O motivo registra que os totais de horas ainda são somados a partir dos períodos apurados. `app/core/juizes.py:911` `app/core/juizes.py:912` `app/ponto/services/espelho.py:483`

- `test_contract_juiz_tela.py` passou **7/7 em memória**. Na base, falhou porque a impressão antiga já havia sumido do espelho. `app/core/tests/test_contract_juiz_tela.py:38`
- `test_selo_diagrama_do_codigo.py` passou **21/21 em memória**, incluindo a rejeição da aresta plantada e a aceitação após restaurar o desenho. Na base, a comparação e a conferência após a restauração falharam pela divergência do MAPA. Usei os totais publicados de 172 portas e 150 sem trilha. O censo real de rotas e a suíte oficial ficam [nao verificado]. `app/core/tests/test_selo_diagrama_do_codigo.py:46` `app/core/tests/test_selo_diagrama_do_codigo.py:85` `app/core/tests/test_selo_diagrama_do_codigo.py:302` `app/docs/MAPA.md:237`

A saída do gerador mudou nas linhas **91, 217 e 225** do MAPA em relação à saída da base. Com a reancoragem, essas linhas já coincidem com a cópia. O gerador aceitou os dois artefatos sem exigir alterações nos arquivos. `app/docs/MAPA.md:91` `app/docs/MAPA.md:217` `app/docs/MAPA.md:225` `app/core/management/commands/gerar_diagrama.py:921`

**Mutante.** Recoloquei em memória a impressão antiga de `resultados_por_entrada`. O contrato de tela acusou a impressão ausente e o selo do diagrama acusou a divergência do MAPA. A comparação voltou a passar ao restaurar a impressão nova. `app/core/juizes.py:911` `app/core/tests/test_contract_juiz_tela.py:38` `app/core/tests/test_selo_diagrama_do_codigo.py:46`

`LEI-AKITA: origem=app/ponto/services/espelho.py:483, testemunha=app/core/juizes.py:911, RED=app/core/tests/test_contract_juiz_tela.py:38 e app/core/tests/test_selo_diagrama_do_codigo.py:46, quem-mais-le=app/core/management/commands/gerar_diagrama.py:754, juizes novos=0, padrao=Architecture Conformance Test` (`app/docs/GLOSSARIO.md:15`)

## 04/12 11:37 · sessao 09c91e00cbce · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e verificação pelo opus | onde: app/chamados/tests/e3_lu3_apoio.py:83

**Cura.** O dublê de `calendario_inteiro` agora expõe `turnos(colab, *, ate=None)` e só devolve o turno sintético quando a entrada já ocorreu, inclusive no instante exato do corte. Foi o único dublê alinhado. O de C8b já aceitava `ate` como argumento nomeado. O diff ficou restrito ao apoio LU3 e ao teste novo. `app/chamados/tests/e3_lu3_apoio.py:36,81–94` · `app/ponto/turnos.py:3002–3004,3179–3182` · `app/chamados/tests/e3_c8b_apoio.py:75` · `app/chamados/tests/test_e3_degrau_dono_e_porta.py:773–786`

**RED e mutantes.** Na f7, o teste novo recebeu `TypeError` ao passar `ate`. Com apenas a assinatura corrigida, falhou por receber o turno um segundo antes da entrada. Depois da cura, passou. Em memória, remover a guarda do corte reproduziu a inclusão antecipada. Trocar `<` por `<=` fez o teste falhar no instante exato da entrada. `app/chamados/tests/e3_lu3_apoio.py:83–87` · `app/chamados/tests/test_e3_degrau_dono_e_porta.py:784–786`

**Veredito local.** Os dois módulos completos passaram em memória, com **91 testes**, incluindo os 11 métodos do anexo e o teste novo. Usei dublês de dependências e pré-carreguei o módulo real `chamados.services.fio` para executar os asserts de histórico. Produção [nao verificado]. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:760` · `app/ponto/tests/test_resolver_passa_na_frente.py:374,511` · `app/chamados/services/fio.py:217–220`

LEI-AKITA: origem=app/chamados/tests/e3_lu3_apoio.py:83, testemunha=app/ponto/turnos.py:3004 e 3179, RED=app/chamados/tests/test_e3_degrau_dono_e_porta.py:773, quem-mais-le=app/chamados/tests/test_e3_degrau_dono_e_porta.py:760 e app/ponto/tests/test_resolver_passa_na_frente.py:374, juizes novos=0, padrao=Clock Injection (app/docs/GLOSSARIO.md:20)

## 04/12 11:36 · sessao a1de02ab9c73 · ORDEM-PONTEIRO-0312-2200 · construtor · origem=Code

RESUMO: verde 0 | proximo: Code e opus verificam RED, mutantes e suite | onde: bin/tests/test_topo_veredito_leitores.sh:68

**Arquivos tocados**

- `bin/interrompidas_estado.py` só reconhece retorno ao topo, direto ou por fusão, com veredito `ok`. O alvo do marcador continua disponível no diagnóstico. `bin/interrompidas_estado.py:93`, `:122`, `:139`, `:162`.
- `bin/gerar_estado.py` exibe `topo da ORDEM VIVA: superado (`​`ORDEM-ANTIGA`​`)` no caso do selo. O diagnóstico aparece também quando a lista de interrompidas está vazia. `bin/gerar_estado.py:236`, `:259`.
- `bin/tests/test_topo_veredito_leitores.sh` cobre `superado`, `parado`, `ausente`, `sem-marcador` e `ok` com BACKLOG sintético e os leitores reais. O selo passou pelo predicado da lista fechada. `bin/tests/test_topo_veredito_leitores.sh:19`, `:68`, `:84`, `bin/codex_pergunta.sh:285`.

**RED e mutantes.** Na base `cd16a8efc`, `PYTHONDONTWRITEBYTECODE=1 bash ../bin/tests/test_topo_veredito_leitores.sh` saiu com `rc=1` e oito falhas de asserção. O medidor marcou a ordem superada como retornada e o ESTADO publicou o alvo sem `superado`. Na cura, o mesmo comando passou com `rc=0`. `bin/tests/test_topo_veredito_leitores.sh:82`, `:95`, `:98`.

- **M1** atribui o alvo bruto a `topo`, ignorando `ok`. Três falhas. `bin/interrompidas_estado.py:94`, `bin/tests/test_topo_veredito_leitores.sh:82`.
- **M2** volta a publicar só o alvo no ESTADO. Cinco falhas. `bin/gerar_estado.py:238`, `bin/tests/test_topo_veredito_leitores.sh:95`.
- **M3** apaga o diagnóstico quando a lista de interrompidas está vazia. Uma falha. `bin/gerar_estado.py:259`, `bin/tests/test_topo_veredito_leitores.sh:98`.

**Vizinhos e Ruff.** Passaram `test_ordem_ponteiro.sh:88`, `test_interrompidas_estado.sh:95`, `test_codex_papel_estado.sh:39`, `test_fio_estado.sh:26`, `test_leitor_dia_estado.sh:22`, `test_painel_e_do_code.sh:24`, `test_turno_do_par_estado.sh:22` e `test_recusa_estado.sh:230`. No último, limitei os links da fixture a `bin` e `core` e usei um `tmux` falso. `ruff check --no-cache --config ruff.toml` passou nos dois `.py` com Ruff 0.17.4 do cache local. `bin/tests/test_recusa_estado.sh:219`, `app/ruff.toml:1`.

As checagens de integração de `test_raia_declarada_no_estado.sh:28` e `test_codex_limite.sh:50` passaram. As etapas que criam commits ou escrevem em `logs` fora da área autorizada ficaram **[nao verificado]**. `bin/tests/test_raia_declarada_no_estado.sh:48`, `bin/tests/test_codex_limite.sh:9`.

**Leis lidas.** Nesta base, “testemunha lê, não recalcula” está em `CLAUDE.md:14-16` e “RED primeiro” em `CLAUDE.md:22-23`. A linha da obra está em `app/docs/BACKLOG.md:2781`.

## 04/12 11:35 · sessao 7e73ec757142 · TELA-LINK-CALENDARIO · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: fazer a catraca reprovar a perda do envelope com next_para presente | onde: app/core/tests/test_selo_volta_ao_contexto.py:243

## 1. Bloqueios da c1

- **Alias fechado.** `detalhe_chamado` passa `dict(request.GET.lists())` a `destino_volta(None, detalhe, parametros=...)`. O juiz serializa a query com `doseq=True`, preservando valores repetidos e encaminhando `contexto_volta` e `app` ao detalhe. `app/chamados/views.py:215`, `app/core/respostas.py:76`, `app/core/respostas.py:106`.
- **Retrato fechado para o alias cru, com uma perda de origem ainda sem cobertura.** Troquei `next_para` por `firstof p.href as porta_href` em memória. A catraca geral reprovou o `href` e o `abrirDrawer`. Depois alterei somente `origem=request.headers.Referer|default:origem_retrato` para `origem=''`, mantendo `herdar=True`. Sem origem herdada, `next_para` devolveu o caminho cru, e os dois testes do Retrato passaram. O selo ignora aliases de `next_para` e apaga a tag antes de examinar a URL. Esse é o bloqueio. `app/templates/folha/_retrato_o_que_fazer.html:74`, `app/templates/folha/_retrato_o_que_fazer.html:78`, `app/templates/folha/_retrato_o_que_fazer.html:79`, `app/core/templatetags/nav_extras.py:58`, `app/core/templatetags/nav_extras.py:86`, `app/core/tests/test_selo_volta_ao_contexto.py:243`, `app/core/tests/test_selo_volta_ao_contexto.py:256`.
- **Copiloto e aba Espelho centralizados nas portas alteradas.** O link de chamado entrega `modo`, `foco` e `pauta` a `next_para`. A aba entrega `_abrir_volta` a `envelope_volta` e passa o envelope a `next_para`. A recomposição em memória dos trechos da c1 reproduziu os três `AssertionError` informados. Na cópia c2, os três testes e os quatro autotestes pedidos passaram. `app/templates/core/_copiloto.html:565`, `app/templates/colaboradores/partials/painel_colaborador.html:185`, `app/core/tests/test_selo_volta_ao_contexto.py:379`, `app/core/tests/test_selo_volta_ao_contexto.py:388`, `app/core/tests/test_selo_volta_ao_contexto.py:396`.

## 2. Os quatro mutantes

Em cada caso, desativei a linha indicada em memória, usando `pass` para preservar a sintaxe. Todos falharam por `AssertionError`.

| `test_selo_recusa_*` | Linha mordida e mutante | Falha observada |
|---|---|---|
| `alias_cru_no_retrato` | Apagar o registro de argumentos variáveis em `valores`, que liga `porta_href` a `p.href`. `app/core/tests/test_selo_volta_ao_contexto.py:250` | Sumiu o desvio de `abrirDrawer`. Também falhou ao retirar `(?<=%})` do extrator de handlers. `app/core/tests/test_selo_volta_ao_contexto.py:353`, `app/core/selo_js.py:31` |
| `hx_get_com_aspas_duplas_na_tag` | Apagar o `yield` da checagem de `href` e `hx-get`. `app/core/tests/test_selo_volta_ao_contexto.py:287` | Sumiu `tela.html:1: hx-get precisa de next_para`. A troca do regex por aspas simples de HTML, sem reconhecer tags Django dentro do valor, também derrubou o teste. `app/core/tests/test_selo_volta_ao_contexto.py:32`, `app/core/tests/test_selo_volta_ao_contexto.py:357` |
| `dataset_com_aspas_duplas_na_tag` | Apagar o registro do valor de `data-ticket-url` em `valores_html`. `app/core/tests/test_selo_volta_ao_contexto.py:282` | Sumiu `tela.html:2: fetch( precisa de next_para`. O mesmo mutante do regex também derrubou este teste. `app/core/tests/test_selo_volta_ao_contexto.py:32`, `app/core/tests/test_selo_volta_ao_contexto.py:365` |
| `alias_cru_ao_lado_de_empacotado` | Apagar o registro do argumento literal que associa `atalho` à rota de detalhe. `app/core/tests/test_selo_volta_ao_contexto.py:248` | Sumiu `tela.html:4: href precisa de next_para`. `app/core/tests/test_selo_volta_ao_contexto.py:375` |

## 3. Quem mais lê `core.selo_js`

- O outro selo é `test_selo_js_por_posicao.py`. O placar também importa `total()`. Esses são os dois consumidores adicionais encontrados. `app/core/tests/test_selo_js_por_posicao.py:8`, `app/core/tests/test_selo_js_por_posicao.py:16`, `bin/placar_code.sh:530`.
- Aplicando os dois regex à mesma cópia, a extração passou de **457 para 459 handlers**. Entraram o `onclick` de confirmação no detalhe local e o `onclick` do drawer do Retrato, ambos colados a `%}`. O mapa que o outro selo usa ficou em **10 ocorrências nos mesmos seis arquivos**. `app/core/selo_js.py:31`, `app/core/selo_js.py:37`, `app/core/selo_js.py:59`, `app/core/selo_js.py:83`, `app/templates/chamados/detalhe_local.html:328`, `app/templates/folha/_retrato_o_que_fazer.html:79`.

## 4. Censo das portas sem envelope

| Porta | O que a cópia mostra |
|---|---|
| **Chamado individual, saídas de views** | A criação redireciona ao detalhe local sem anexar origem. Os retornos de follow-up GLPI, reabertura nativa e recusa de acesso ao registro de ausência também chegam ao detalhe sem transportar o envelope. `app/chamados/views.py:137`, `app/chamados/views.py:204`, `app/chamados/views.py:273`, `app/chamados/views.py:292`, `app/chamados/views.py:307`, `app/chamados/views.py:1402`, `app/chamados/views.py:1408`, `app/chamados/views.py:1534` |
| **Chamado individual, formulários** | A resposta rápida no painel do turno e o follow-up GLPI enviam POST sem envelope. “Anexar espelho” também envia sem envelope e redireciona ao detalhe nos cinco ramos. `app/templates/chamados/partials/painel_chamado_turno.html:69`, `app/templates/chamados/detalhe.html:124`, `app/templates/chamados/detalhe_local.html:344`, `app/relatorios/views.py:1055`, `app/relatorios/views.py:1063`, `app/relatorios/views.py:1067`, `app/relatorios/views.py:1076`, `app/relatorios/views.py:1083` |
| **URLs publicadas em notificações** | Há URLs diretas para o detalhe e para o painel de chamado individual. O percurso de clique em produção está `[nao verificado]`. `app/api/views.py:2196`, `app/api/views.py:2203`, `app/chamados/views.py:1362`, `app/colaboradores/views.py:2464`, `app/colaboradores/services/desligamento.py:242`, `app/colaboradores/services/vinculo.py:437`, `app/ponto/utils.py:63`, `app/ponto/utils.py:132`, `app/ponto/management/commands/detectar_ausencias.py:783`, `app/ponto/management/commands/escalonar_chamados_supervisao.py:102`, `app/ponto/management/commands/escalonar_chamados_supervisao.py:118`, `app/ponto/management/commands/escalonar_chamados_supervisao.py:176`, `app/ponto/management/commands/escalonar_chamados_supervisao.py:192` |
| **JS do fio e telas vizinhas** | Benefícios faz `fetch` do modal sem envelope. A rota recebe o ID do colaborador, e o selo exclui `modo=beneficio`. Ficha completa do fio, histórico de espelhos e drawer genérico usam `next` legado. Calendário → Ausência, Folha → Fechamento e Central → Comunicados usam `voltar` legado. `app/templates/colaboradores/fila_solicitacoes_beneficio.html:119`, `app/chamados/urls.py:42`, `app/core/tests/test_selo_volta_ao_contexto.py:36`, `app/templates/chamados/painel_gestao.html:502`, `app/templates/chamados/fio_colaborador.html:44`, `app/templates/core/_drawer_generico.html:92`, `app/templates/colaboradores/partials/_calendario_grade.html:104`, `app/templates/folha/index.html:35`, `app/templates/chamados/painel_gestao.html:97` |
| **Voltar em Chamados** | Regularização → Atendimento, edição → Lotes, Disputas → Ficha e formulário de abertura usam destinos fixos. O Voltar dos detalhes local e GLPI usa a tag que chama o juiz. O Voltar do fio recebe o resultado do juiz pela view. `app/templates/chamados/regularizacao_painel.html:45`, `app/templates/chamados/regularizacao_editar.html:74`, `app/templates/chamados/disputa_admin.html:6`, `app/templates/chamados/form_abertura.html:7`, `app/templates/chamados/detalhe_local.html:13`, `app/templates/chamados/detalhe.html:11`, `app/core/templatetags/nav_extras.py:39`, `app/chamados/views.py:691` |

O censo HTTP do selo registra **12 migradas, 47 pendentes e 16 sem redirect**, em 75 identidades. A checagem separada dessas identidades contra o URLconf com Django está `[nao verificado]`. `app/core/tests/test_selo_volta_ao_contexto.py:45`, `app/core/tests/test_selo_volta_ao_contexto.py:54`, `app/core/tests/test_selo_volta_ao_contexto.py:77`, `app/core/tests/test_selo_volta_ao_contexto.py:420`.

## 5. Lei e limites da verificação

- **No delta, zero `try/except` novo, juiz novo, regra concorrente de escolha de destino ou mudança de redirect externo.** O alias usa a rota local como padrão e entrega a query ao juiz existente. As tags empacotam rota, origem e filtros. As rotas de colaborador e posto do Copiloto ainda têm query literal, já presente na c1. `app/docs/CORTES.md:663`, `app/chamados/views.py:217`, `app/core/respostas.py:47`, `app/core/respostas.py:76`, `app/core/templatetags/nav_extras.py:52`, `app/core/templatetags/nav_extras.py:79`, `app/templates/core/_copiloto.html:565`.
- **Palavra de remendo no diff.** `cicatriz de move` aparece na linha de import alterada. O comentário é idêntico nos lados c1 e c2 do anexo. `app/chamados/views.py:21`.
- Os seis blobs da cópia batem com o lado c2 do anexo. A identidade Git de HEAD e dos pais, os logs originais da sessão, a execução integral dos 20 testes e o percurso em produção ficam `[nao verificado]`. Os testes de integração escritos para o percurso constam em `app/colaboradores/tests/test_volta_calendario_chamado.py:89`, `app/colaboradores/tests/test_volta_calendario_chamado.py:118` e `app/colaboradores/tests/test_volta_calendario_chamado.py:169`.

## 04/12 11:32 · sessao c9c32bdc9c09 · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

O L3 da Escala reproduziu o `NameError` antes da cura e passou depois. O carregador por AST extraía `editar_dia` sem incluir o helper de emissão no mesmo namespace. Corrigi o carregador compartilhado de `ponto` para carregar a cadeia real até `EventoCelula`. A mudança de código ficou restrita ao apoio de testes. [RED e causa](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/r.md:5) [Correção](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/ponto/tests/test_cadastro_futuro_sem_banco.py:27) [nao verificado]

- **Mutantes em memória.** Remover a inclusão dos helpers reproduziu o `NameError` nos dois testes. Apagar só a chamada de emissão fez o teste novo falhar porque `EventoCelula.objects.create` recebeu zero chamadas. [Mutantes](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/r.md:9) [nao verificado]
- **169 testes passaram.** A rodada incluiu os oito módulos `test_cadastro_futuro_*` sem banco, `test_os6_turno_aberto_saida` e o módulo inteiro da Escala. O Ruff 0.17.4 passou no app com o `ruff.toml` da raia. A versão fixada, 0.16.4, segue [nao verificado]. [Testes](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/r.md:11) [Ruff](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/r.md:15) [nao verificado]
- **Dois módulos pendentes.** A importação de `django.contrib` bloqueou a execução integral de `test_cobranca_orfa_regeneracao` e `test_cadastro_futuro_c5d_banco`. Nove casos de cobrança órfã passaram em memória. [Resultado parcial](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/r.md:13)

O [r.md](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/r.md:1) registra as duas pendências para o Code.

## 04/12 11:31 · sessao c5b3146526a9 · SUITE-POR-IMPACTO · construtor · origem=Code

RESUMO: verde | proximo: Code confere o RED e roda a suite, opus verifica | onde: bin/suite_impacto_mapa.py:251

### Medição pela função `decidir`

A sonda usou os 2.509 candidatos `test*.py` das `LABELS`, cinco diffs isolados em memória, respostas Git simuladas e 20 vínculos de cobertura rastreados em dois testes da cópia. `bin/regua.sh:23`, `bin/suite_impacto.py:194`, `bin/suite_impacto_mapa.py:283`, `app/pautas/tests/test_pauta_dia_em_aberto_classe.py:39`, `app/core/tests/test_int_ou_invariantes.py:20`

| Diff isolado | Base `2b030de3a` | Cura |
|---|---:|---:|
| `app/templates/base.html:7` | `INTEIRA`, 0 labels | `INTEIRA`, 0 labels |
| `app/core/tests/test_int_ou_invariantes.py:20` | 2.509 / 2.509 | **25 / 2.509** |
| `bin/acorda.py:104` | `INTEIRA`, 0 labels | `INTEIRA`, 0 labels |
| `app/ponto/services/dias_em_aberto.py:58` | 2.508 / 2.509 | **867 / 2.509** |
| `app/core/sanitiza.py:15` | 2.509 / 2.509 | **844 / 2.509** |

O teste tocado trouxe ele próprio e 24 globais do inventário. Os três recortes também incluíram `chamados.tests.e4_catracas`, fora dos 2.509. O total de candidatos com `F *` caiu de 2.508 para 834. `bin/suite_impacto.py:218`, `bin/suite_impacto.py:251`, `bin/selos_globais_da_volta.txt:2`, `bin/suite_impacto_mapa.py:401`

### RED-CERTO

Os três testes novos falharam na base antes da cura e passaram juntos na cópia. Os oito mutantes abaixo produziram o RED esperado. `bin/tests/test_suite_impacto.py:312`, `bin/tests/test_suite_impacto.py:557`, `bin/tests/test_suite_impacto.py:662`

| Caso | RED na base | Mutante executado |
|---|---|---|
| Precisão do recorte | Chamada comum, submódulo sombreado, função vizinha e anexo ganhavam `F *`. A leitura exata ganhava um curinga adicional e o teste tocado puxava um leitor alheio. `bin/tests/test_suite_impacto.py:312` | Em cópias independentes, voltei a emitir `*` para chamadas comuns, segui o submódulo sombreado, troquei o símbolo importado pelo módulo inteiro, tratei o anexo como fonte, descartei o caminho resolvido e reapliquei o curinga ao teste tocado. Cada mutante fez o caso falhar. `bin/suite_impacto_mapa.py:251`, `bin/suite_impacto_mapa.py:325`, `bin/suite_impacto_mapa.py:342`, `bin/suite_impacto.py:218` |
| Recorte completo | O seletor devolvia os dois módulos e a guarda saía com `rc 2`. `bin/tests/test_suite_impacto.py:662` | Restringi o motivo interno ao token `INTEIRA`. A lista completa voltou a sair com `rc 2`. `bin/suite.sh:331` |
| Mapa antigo | O v4 fresco sem registros `F` devolvia um recorte. `bin/tests/test_suite_impacto.py:557` | Restaurei `VERSAO = 'impacto-v4'`. O leitor voltou a aceitar o mapa e emitir o recorte. `bin/suite_impacto.py:18`, `bin/suite_impacto.py:39` |

Os 48 selos locais executados passaram, incluindo os casos c9 de `fileinput`, chamada dinâmica, helper transitivo e alias puro. Os 11 casos com fixtures em caminhos de log ignorados, a suíte integral, o inventário pós-quarentena e o mapa noturno estão [nao verificado]. `bin/tests/test_suite_impacto.py:420`, `bin/tests/test_suite_impacto.py:553`, `bin/tests/test_suite_impacto.py:746`, `.gitignore:10`, `.gitignore:53`

### Arquivos tocados

- `bin/suite_impacto_mapa.py` classifica E/S e processos, resolve caminhos e propaga os vínculos pelo símbolo importado. `bin/suite_impacto_mapa.py:184`, `bin/suite_impacto_mapa.py:251`, `bin/suite_impacto_mapa.py:349`
- `bin/suite_impacto.py` exige v5 e mantém os leitores exatos de um teste tocado. O gerador usa a mesma constante e `vizinhos_da_volta.py` delega ao leitor. `bin/suite_impacto.py:18`, `bin/suite_impacto.py:218`, `bin/suite_impacto_mapa.py:439`, `bin/vizinhos_da_volta.py:27`
- `bin/suite.sh` usa a mesma rota para o token `INTEIRA` e para labels que cobrem a descoberta da cópia. `bin/suite.sh:313`, `bin/suite.sh:331`
- `bin/tests/test_suite_impacto.py` contém os três casos novos. `bin/tests/test_suite_impacto.py:312`, `bin/tests/test_suite_impacto.py:557`, `bin/tests/test_suite_impacto.py:662`

O commit ficou pendente pela proibição expressa do papel construtor e pela permissão de somente leitura em `.git`. `bin/codex_pergunta.sh:809`

```text
OBRA: SUITE-POR-IMPACTO [nao verificado]
LEI-AKITA: origem=bin/suite_impacto_mapa.py:251 + bin/suite_impacto.py:18 + bin/suite.sh:331, testemunha=decidir e guarda efetiva de suite.sh, RED=bin/tests/test_suite_impacto.py:312 + :557 + :662, quem-mais-le=CLI suite_impacto e vizinhos_da_volta.py:27 via suite.sh:272, juizes novos=0, padrao=n/a (instrumento)
```

## 04/12 11:28 · sessao 8f5ea2855cfd · RAZAO-DA-SOBRA · construtor · origem=Code

RESUMO: bloqueia 6 | proximo: resolver o veto ao cadastro de tela e rodar app e Ruff na pista do Code | onde: app/core/juizes.py:911

A tabela dos 12 itens, os arquivos tocados e as linhas `LEI-AKITA` e `OBRA` estão no [r.md](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:1).

- **1–3, 6, 8 e 12 tiveram resultado positivo local.** Os nove testes do módulo de feriado passaram diretamente. Os selos do endpoint, da fronteira e do censo passaram em sondas estáticas. [Vereditos](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:3) [nao verificado]
- **4, 5 e 7 seguem [nao verificado] na suíte pedida.** A fixture força a divergência na apuração, vincula a sobra pela batida e usa 03/09 para o caso elegível. O ambiente local carece de Django e do executável Ruff. [Fixture](/home/ronald/wt-codex-razao-da-sobra-181451/app/api/tests/test_espelho_app_fonte_e_geometria.py:292) · [Limites da execução](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:27) [nao verificado]
- **9–11 seguem vermelhos na cópia.** Reancorar o cadastro em `somar_periodos` só em memória fez passar os sete testes do cadastro e os dois selos do diagrama. A gravação do cadastro e dos artefatos, assim como o commit, ficou bloqueada pelas proibições expressas do brief. [Reancoragem](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:24) · [Commit](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:38) [nao verificado]

Os mutantes do feriado trocaram os 240 minutos por `1` e suprimiram a leitura das duas pontas. Nos selos AST, retirei um elo por vez. No censo, omiti `resumo_abertos_do_periodo`. As sondas do card rejeitaram a leitura pela geometria, pelo período bruto e o `False` fixo. A sonda do veto falhou quando retirei a exclusão por sobra vinculada. Os mutantes dos testes ORM reescritos e do Ruff ficam [nao verificado]. [RED e contraprovas](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:18) [nao verificado]

## 04/12 11:28 · sessao 7bafc70452c4 · - · - · origem=Ronald (tmux)

Medição por `decidir` com 2.509 candidatos, 20 vínculos de cobertura amostrada e Git simulado. `bin/regua.sh:23`, `bin/suite_impacto.py:194`, `bin/suite_impacto_mapa.py:273`

| Diff | Base `2b030de3a` | Cura |
|---|---:|---:|
| `app/templates/base.html:7` | INTEIRA, 0 labels | INTEIRA, 0 labels |
| `app/core/tests/test_int_ou_invariantes.py:20` | 2.509 | 25 |
| `bin/acorda.py:104` | INTEIRA, 0 labels | INTEIRA, 0 labels |
| `app/ponto/services/dias_em_aberto.py:58` | 2.508 | 867 |
| `app/core/sanitiza.py:15` | 2.509 | 844 |

Os 25 candidatos do teste tocado são o próprio teste e 24 selos globais. Os três recortes também acrescentam `chamados.tests.e4_catracas`, fora dos 2.509. O curinga caiu de 2.508 para 834 candidatos. `bin/suite_impacto.py:218`, `bin/suite_impacto.py:251`, `bin/selos_globais_da_volta.txt:2`, `bin/suite_impacto_mapa.py:377`

Inventário pós-quarentena e cobertura do mapa noturno [nao verificado].

## 04/12 11:27 · sessao ce8b640c8b7e · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: bloqueia 13 | proximo: corrigir a assinatura do dublê e rerodar a inteira | onde: app/chamados/tests/e3_lu3_apoio.py:86

**B nos 13 blocos do anexo, em 11 métodos.** A f6 (`6904a8968`) passou `ate=_agora` para `CargaDaJanela.turnos`. A carga real aceita `*, ate=None`, mas o dublê compartilhado por esses testes só aceita argumentos posicionais. A chamada direta expõe o `TypeError`. Pela porta plural, o `except` existente registra `calendario: oferta de Resolver dia falhou` e devolve `None`. A tarefa publica `nao_sei` quando recebe esse valor. `app/colaboradores/services/calendario.py:194–203,290` · `app/ponto/turnos.py:3179–3182` · `app/chamados/tests/e3_lu3_apoio.py:86` · `app/chamados/services/tarefa_do_dia.py:799–800,833–841`

**Origem no diff.** A comparação `34be83b7b..dd92391cb` localiza a chamada nova na f6. O diff `6904a8968..dd92391cb` altera só a docstring e o gabarito do caso X, o que exclui A para estes blocos. No main do envelope (`c81ffe959`), a chamada ainda é `turnos(colaborador)`, como na base `34be83b7b`. O diff entre a base e esse main não contém um commit de cura para este caminho, então C não se aplica. A reprodução em memória deu os mesmos 12 FAIL e 1 ERROR na f6 e na f7, com o mesmo `TypeError` e instantes fixos, o que exclui D para os blocos do anexo. `app/colaboradores/services/calendario.py:290` · `app/ponto/tests/test_e4_carga_paridade.py:19–22,129–134` · `app/chamados/tests/test_e3_tarefa_admin_sem_banco.py:29` · `app/ponto/tests/test_resolver_passa_na_frente.py:19`

| Classe | Teste ou subteste | Assert e valor observado no anexo | [nao verificado]
|---|---|---|
| B | `test_nao_perguntado_intencional_preserva_o_juiz_da_oferta` | `cal.contexto(...)` levanta `TypeError` por `ate`. Os asserts de oferta `True` e `em_aberto_perguntado is False` ficam por alcançar. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:846–851` |
| B | `test_M8_carga_inteira_nao_engole_relogio`, `turno_aberto=False` | `assertEqual((fio, rota, acao), ...)` recebeu `('nao_sei', None, None)`, esperava `('admin', 'porta_acao', 'resolver_dia')`. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:762–765` |
| B | `test_M8_carga_inteira_nao_engole_relogio`, `turno_aberto=True` | Mesmo assert e mesmos valores. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:762–765` |
| B | `test_RED_resolver_dia_recorta_devolucao_antes_de_reduzir` | `warning.assert_not_called()` recebeu 3 avisos da oferta, esperava 0. O assert seguinte, de `[False, True, False]`, fica por alcançar. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:839–841` |
| B | `test_falha_c6_capturada_nao_publica_oferta_certa` | `cal.pv.assert_called_once()` contou 0 chamadas, esperava 1. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:791–795` |
| B | `test_falha_capturada_da_folha_nao_vira_negativa_certa` | `assertTrue(any(... 'dia em aberto falhou' ...))` recebeu `False`, esperava `True`. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:783–787` |
| B | `test_resolver_dia_so_e_bloqueado_por_c6_com_resposta_ate_agora`, `segundos=0` | `assertEqual` recebeu `{2026-11-07: None}`, esperava `{2026-11-07: False}`. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:799–804` |
| B | `test_resolver_dia_so_e_bloqueado_por_c6_com_resposta_ate_agora`, `segundos=1` | `assertEqual` recebeu `{2026-11-07: None}`, esperava `{2026-11-07: True}`. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:799–804` |
| B | `test_c3_viva_com_resposta_segue_sem_oferta` | `_oferta` falha em `warning.assert_not_called()`, com 1 aviso da oferta em vez de 0. O `assertFalse` externo fica por alcançar. `app/ponto/tests/test_resolver_passa_na_frente.py:384–392` |
| B | `test_c6_competencia_corrente_segue_sem_oferta` | Mesmo assert interno, 1 aviso em vez de 0. O `assertFalse` externo fica por alcançar. `app/ponto/tests/test_resolver_passa_na_frente.py:385,472–476` |
| B | `test_r2_pergunta_aberta_na_competencia_corrente_oferece_e_resolve` | Mesmo assert interno, 1 aviso em vez de 0. O `assertIs(..., True)` fica por alcançar. `app/ponto/tests/test_resolver_passa_na_frente.py:385,503–506` |
| B | `test_r3_historico_do_dia_passado_ate_o_fim_da_competencia_da_decisao` | Mesmo assert interno, 1 aviso em vez de 0. O `assertIs(..., True)` fica por alcançar. `app/ponto/tests/test_resolver_passa_na_frente.py:385,511–514` |
| B | `test_r4_competencia_corrente_sem_pergunta_segue_sem_oferta` | Mesmo assert interno, 1 aviso em vez de 0. O `assertIs(..., False)` fica por alcançar. `app/ponto/tests/test_resolver_passa_na_frente.py:385,523–525` |

**Cura mínima.** Em `calendario_inteiro`, trocar `turnos=lambda *a: turnos` por `turnos=lambda _colab, *, ate=None: turnos`. A correção fica no dublê comum, preserva a lista sintética e os asserts e dispensa `try/except` novo. A grade e o D4 continuam lendo a mesma carga e o mesmo instante. Pela L-073, no caso X às 03h a saída das 07h está fora do corte inclusivo e o turno ainda está vivo até as 11h. O gabarito da f7 fica `turno_aberto_relogio` às 03h e `None` às 08h e às 12h. `app/chamados/tests/e3_lu3_apoio.py:80–87` · `app/colaboradores/services/calendario.py:288–290,684–685` · `app/ponto/status_dia.py:270–274` · `app/docs/LEIS.md:100` · `app/ponto/turnos.py:2075–2084,3002–3004` · `app/ponto/tests/test_e4_carga_paridade.py:19–22,129–134`

**Verificação em leitura.** Com a troca só em memória, passaram os 11 métodos e os dois controles de desconhecimento. O R3 isolado precisou do módulo real `chamados.services.fio` pré-carregado em memória para chegar aos asserts de histórico, pois o dublê de `chamados.models` omite `ChamadoColaborador`. Passou assim na f5, no main do envelope e na f7 com o dublê ajustado. Inteira pós-cura e efeito em produção [nao verificado]. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:773–779,853–861` · `app/ponto/tests/test_resolver_passa_na_frente.py:168–169,511–521` · `app/api/views.py:2533` · `app/chamados/services/fio.py:219`

## 04/12 11:27 · sessao 5c9ddbaca156 · - · - · origem=Ronald (tmux)

A inspeção do grafo real encontrou 833 vínculos `F *` entre os 2.509 candidatos após o recorte por escopo e o reconhecimento de anexos. Antes do ajuste de anexos, a abertura do `FileField` de `Ausencia` alcançava 2.104 candidatos. Na suíte, esse campo usa mídia em diretório temporário. `bin/suite_impacto_mapa.py:205`, `bin/suite_impacto_mapa.py:258`, `app/ponto/models.py:780`, `app/ponto/models.py:864`, `app/config/settings/ci.py:22`

O maior alcance restante na sonda foi de 65 candidatos pelo helper `fonte_real`, que lê o caminho recebido pelo chamador. A seleção final dos cinco diffs cabe à medição por `decidir`. `app/chamados/tests/e4_catracas.py:8`, `bin/suite_impacto.py:194`

## 04/12 11:22 · sessao ce5010d1a238 · RAMO2-HERANCA-VAO · sonda · origem=Code

RESUMO: verde | proximo: comparar com a medição após o pouso | onde: app/docs/RELATO.md:421

O registro da execução original indica `rc=0` e confirma os totais. [app/docs/RELATO.md:421]  
A sonda não foi localizada na cópia. A saída abaixo reproduz os hashes do dado raspado, sem reexecução. [nao verificado]

```text
1 eb1f07c6f69e
2 074370a06688
3 bf7a22509bc7
4 e396fbee4b26
20 d41d8cd98f00
21 d41d8cd98f00
29 d41d8cd98f00
PROVA09-ANTES: empresas=7 hashes_vazios=3
```

## 04/12 11:20 · sessao 3d5ff6f13451 · - · - · origem=Ronald (tmux)

A rota de `--volta --dir` agora reutiliza `_suite_inteira` e converte token e seleção completa pelos mesmos passos. O selo existente ainda pode mutar a linha original da guarda. O RED distingue a decisão com dois módulos do argv final da suíte inteira. `bin/suite.sh:329`, `bin/tests/test_suite_motivo.sh:283`, `bin/tests/test_suite_impacto.py:640`.

O leitor exige a versão vigente, o gerador importa a mesma constante e `vizinhos_da_volta.py` delega ao leitor. O RED usa um v4 fresco sem `F`. `bin/suite_impacto.py:18`, `bin/suite_impacto.py:39`, `bin/suite_impacto_mapa.py:16`, `bin/vizinhos_da_volta.py:27`, `bin/tests/test_suite_impacto.py:535`.

`bin/r.md` está dentro da área permitida e fora dos padrões de exclusão. Os destinos sob `logs/` casam com `.gitignore:53`. Execução de testes por esta revisão [nao verificado].

## 04/12 11:20 · sessao de5a92115f4e · INVENTARIO-GERADOR · construtor · origem=Code

A c9 está na cópia. O parser compartilhado classifica as tabelas pelo cabeçalho e contabiliza cada linha de dados das tabelas de obras delimitadas. A GRADE-MESTRA manteve **469 obras, 0 recusas e 67 complementos**, com os mesmos registros linha a linha. [Parser](/home/ronald/wt-codex-inventario-gerador-005059/bin/placar_grade.py:92) · [Censo](/home/ronald/wt-codex-inventario-gerador-005059/app/docs/INVENTARIO-GERADOR/r.md:26)

Os **40 casos anteriores e os seis novos** passaram. Os seis novos falharam na c8 antes da cura. O mutante que restaurou a heurística de continuidade da c8 voltou a falhar nos seis, incluindo a primeira obra inválida, a auxiliar `obsoleta` e a auxiliar de três colunas. [Asserção da primeira obra](/home/ronald/wt-codex-inventario-gerador-005059/bin/tests/test_inventario_gerador.sh:692) · [Antes/depois e mutantes](/home/ronald/wt-codex-inventario-gerador-005059/app/docs/INVENTARIO-GERADOR/r.md:11)

Para preservar o selo anterior, uma cópia literal do cabeçalho canônico no primeiro dado de uma auxiliar genérica de mesma largura é tratada como dado quando falta um delimitador válido. Essa posição permanece ambígua após uma auxiliar vazia. [Decisão de compatibilidade](/home/ronald/wt-codex-inventario-gerador-005059/app/docs/INVENTARIO-GERADOR/r.md:9)

O RED e a cura estão registrados em etapas no `r.md`. A cópia segue sem commits novos, conforme a proibição do brief. Certificação pelo Code e pelo opus [nao verificado]. [Entrega](/home/ronald/wt-codex-inventario-gerador-005059/app/docs/INVENTARIO-GERADOR/r.md:1) [nao verificado]

## 04/12 11:19 · sessao 0cdc1008ef61 · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: rodar os mutantes CDP em Node e resolver o conflito de instruções sobre o commit | onde: app/core/tests/test_smoke_feriado_chromium_encerramento.py:182, app/core/tests/smoke_feriado_chromium_mutantes.py:77

A c11 ficou na cópia sobre `7f33a367c`. O selo AST acusa referências a lançadores por atributo, `getattr` com string constante, import ou apelido, mesmo quando o comando chega por parâmetro. O censo encontrou 35 chamadas ao helper e zero referências proibidas nos arquivos de smoke, portanto não houve uso legítimo a listar. Os asserts de tela ficaram intactos. (`app/core/tests/test_selo_smoke_processo.py:51`, `app/core/tests/test_selo_smoke_processo.py:88`, `app/core/tests/test_selo_smoke_processo.py:136`, `app/core/tests/test_smoke_retratar_1366.py:97`)

### RED por regra

| Regra | Mutante e alteração | Teste e assert que falha | [nao verificado]
|---|---|---|
| Referência a lançador | `MUT_SELO_SEM_REFERENCIAS` faz o classificador devolver `False` para toda API. (`app/core/tests/smoke_feriado_chromium_mutantes.py:24`) | `test_acusa_getattr_sobre_apelido_de_subprocess` esperava `[2]` e recebeu `[]`. `test_acusa_lancador_importado_em_funcao_que_recebe_o_comando` esperava `[1, 4]` e recebeu `[]`. Os seis casos positivos de `test_acusa_referencias_sem_chamada_ou_comando` também falharam. O selo original da c10 produziu os mesmos REDs antes da cura. (`app/core/tests/test_selo_smoke_processo.py:97`, `app/core/tests/test_selo_smoke_processo.py:105`, `app/core/tests/test_selo_smoke_processo.py:119`) |
| Varredura dos smokes | `MUT_LANCAMENTO_FORA` injeta `getattr(sp, 'Popen')` na fonte de `test_smoke_retratar_1366.py` em memória. (`app/core/tests/smoke_feriado_chromium_mutantes.py:28`) | `test_todo_lancamento_de_navegador_ou_node_passa_pelo_helper` recebeu `['core/tests/test_smoke_retratar_1366.py:185']` no lugar de `[]`. (`app/core/tests/test_selo_smoke_processo.py:136`) |
| `errorText` de `Page.navigate` | `MUT_SEM_ERRORTEXT` substitui a leitura de `errorText` por `undefined`. (`app/core/tests/smoke_feriado_chromium.js:65`, `app/core/tests/smoke_feriado_chromium_mutantes.py:51`) | Na sonda V8 com quadros do dublê, o mutante publicou `pronto: true` e `motivo: null`. `test_erro_da_navegacao_vira_veredito_e_encerra_filho` exige `DevTools: net::ERR_ABORTED` no JSON. RED em Node **[nao verificado]**. (`app/core/tests/chromium_cdp_de_teste.py:68`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:238`) |
| Descarte de Fetch após `fim` | `MUT_LE_FETCH_APOS_FIM` apaga `if (encerrando) return` do leitor CDP. (`app/core/tests/smoke_feriado_chromium.js:57`, `app/core/tests/smoke_feriado_chromium_mutantes.py:55`) | Na sonda V8, o mutante acrescentou `fetch-lido` depois de `fetch-entregue`. `test_descarta_erro_fetch_entregue_apos_fim_de_sucesso` exige somente `fim`, `fetch-entregue` e `exit`. RED em Node **[nao verificado]**. (`app/core/tests/test_smoke_feriado_chromium_encerramento.py:172`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:248`) |
| Morte por grupo | `MUT_SEM_KILLPG` troca `os.killpg(...)` por `processo.kill()`. (`app/core/tests/smoke_processo.py:23`, `app/core/tests/smoke_feriado_chromium_mutantes.py:59`) | `test_prazo_mata_neto_que_mantem_stdout_aberto` recolhe o PID emitido pelo dublê e verifica a saída via `pidfd`. O mutante falhou no assert `Neto PID … ainda vivo após o prazo de 2 s`, antes do assert de tempo. (`app/core/tests/chromium_cdp_de_teste.py:41`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:28`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:40`) |

Os cinco testes Python focados passaram com o código intacto. Os dois mutantes CDP tiveram `rc=2` por `FileNotFoundError: 'node'`. Suite inteira, Chromium, Ruff e homologação pelo Code e pelo Opus **[nao verificado]**. (`app/core/tests/test_selo_smoke_processo.py:94`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:21`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:182`, `app/core/tests/smoke_feriado_chromium_mutantes.py:83`)

### Mão única e commit [nao verificado]

O classificador marcou a obra acumulada como **mão única** exclusivamente por `app/ponto/tests/test_smoke_clique_tipo_ausencia.py`. Os quatro arquivos da c11 isolada deram mão dupla. (`app/ponto/tests/test_smoke_clique_tipo_ausencia.py:97`, `bin/mao_unica.py:23`, `bin/mao_unica.py:205`)

O commit ficou pendente. O brief pede o commit na cópia e também proíbe `git commit` e escrita em `.git`. O título preparado lista os quatro arquivos do delta. (`app/core/tests/chromium_cdp_de_teste.py:35`, `app/core/tests/smoke_feriado_chromium_mutantes.py:1`, `app/core/tests/test_selo_smoke_processo.py:51`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:21`)

`SMOKE-CHROMIUM-ENCERRA-0 c11 — app/core/tests/chromium_cdp_de_teste.py, app/core/tests/smoke_feriado_chromium_mutantes.py, app/core/tests/test_selo_smoke_processo.py, app/core/tests/test_smoke_feriado_chromium_encerramento.py`

LEI-AKITA: origem=app/core/tests/smoke_processo.py:13, testemunha=app/core/tests/test_selo_smoke_processo.py:51, RED=app/core/tests/smoke_feriado_chromium_mutantes.py:70, quem-mais-le=35 chamadas ao helper no censo de app/core/tests/test_selo_smoke_processo.py:121, juizes novos=0 no delta de testes, glossario=app/docs/GLOSSARIO.md:15, padrao=Architecture Conformance Test

## 04/12 11:13 · sessao f525e9559554 · TELA-LINK-CALENDARIO · construtor · origem=Code

Corrigi os dois bloqueios na cópia. O alias, o Copiloto e a aba Espelho agora usam os empacotadores existentes. A catraca detecta o alias cru no Retrato e as aberturas por `hx-get` e `dataset` com aspas duplas. [Relato da c2](/home/ronald/wt-codex-tela-link-calendario-103109/app/r.md:1)

**RED primeiro.** Os sete testes novos falharam na c1 pelos motivos esperados. Na c2, passaram os dez testes executáveis sem Django. A varredura de 276 templates e 12 arquivos JS retornou zero desvios. [Resultados](/home/ronald/wt-codex-tela-link-calendario-103109/app/r.md:48) [nao verificado]

**Mutantes em memória.** Removi o rastreamento de aliases, fiz o atributo fechar na primeira aspa, voltei a exigir espaço antes do handler e desativei a guarda de prefixo. Também repus, um por vez, os três trechos de montagem da c1. Cada mutante fez falhar os testes correspondentes. [Mutantes](/home/ronald/wt-codex-tela-link-calendario-103109/app/r.md:33) [nao verificado]

A proibição do brief impediu os commits. A importação de `django.conf` bloqueou o censo por URLconf. Suíte integral e produção seguem como [nao verificado]. [Sequência RED/cura](/home/ronald/wt-codex-tela-link-calendario-103109/app/r.md:5) · [Ponto de importação](/home/ronald/wt-codex-tela-link-calendario-103109/app/core/portas_da_tela.py:135) [nao verificado]

## 04/12 11:13 · sessao cebfcd6f5934 · SUITE-POR-IMPACTO · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: corrigir a origem do F *, invalidar o mapa v4 anterior e selar a rota da inteira | onde: bin/suite_impacto_mapa.py:270

### 1. O recorte perdeu a capacidade de reduzir a volta

Chamei `decidir` com cinco diffs `M` em memória. Usei os 2.509 arquivos `test*.py` candidatos das `LABELS`, gerei os vínculos `F` pela função real e tracei um teste existente para cada alteração de produção, com `unittest.TestCase` no lugar da base Django. Os IDs e as respostas Git foram simulados. O inventário pós-quarentena e a cobertura do mapa noturno estão [nao verificado]. `bin/regua.sh:23`, `bin/suite_impacto_mapa.py:231`, `bin/suite_impacto_runner.py:9`, `bin/suite_impacto.py:194`

| Diff isolado | Seleção dentro dos 2.509 candidatos |
|---|---:|
| Template `app/templates/base.html:7` | **`INTEIRA`**, 0 labels de recorte. `bin/suite_impacto.py:101`, `bin/suite_impacto.py:209` |
| Só o teste `app/core/tests/test_int_ou_invariantes.py:20` | **2.509 / 2.509**. O teste tocado soma-se aos leitores `*`. `bin/suite_impacto.py:218`, `bin/suite_impacto.py:232` |
| `bin/` comum `bin/acorda.py:104` | **`INTEIRA`**, 0 labels de recorte. `bin/suite_impacto.py:99`, `bin/suite_impacto.py:209` |
| Serviço `app/ponto/services/dias_em_aberto.py:58` | **2.508 / 2.509**. O teste que cobre `classificar` já tem `*`. `app/pautas/tests/test_pauta_dia_em_aberto_classe.py:39`, `bin/suite_impacto.py:239` |
| Core `app/core/sanitiza.py:15` | **2.509 / 2.509**. A cobertura de `int_ou` traz o único candidato sem `*`. `app/core/tests/test_int_ou_invariantes.py:20`, `bin/suite_impacto.py:239` |

Nos três recortes, `decidir` também devolveu o selo global `chamados.tests.e4_catracas`, um módulo auxiliar fora desse universo. Retirar a cobertura amostrada de cada função de produção fez a decisão devolver `INTEIRA` por falta de cobertura. `bin/selos_globais_da_volta.txt:2`, `app/chamados/tests/e4_catracas.py:8`, `bin/suite_impacto.py:241`, `bin/suite_impacto.py:247`

**A origem do excesso é a aresta arquivo → qualquer fonte.** Reproduzi **2.445 → 2.508** com o classificador anterior reconstituído do delta e o mesmo grafo. Na c9, **2.502** candidatos ganham `*` diretamente e só **6** exclusivamente por herança. O salto vem de `alvos is None` ou chamada sem resolução virar `*`, que `decidir` soma a toda alteração em `app/`. O curinga é justificável para um contrato que roda `ruff check .`. Já o teste de `classificar_cobertura` ganha `*` de todo `ponto/selecao_periodo.py`, embora a função que chama só compare seus argumentos. `bin/suite_impacto_mapa.py:185`, `bin/suite_impacto_mapa.py:270`, `bin/suite_impacto.py:218`, `app/core/tests/test_contract_esmeril.py:19`, `app/ponto/tests/test_cobertura_classif.py:2`, `app/ponto/selecao_periodo.py:237`

### 2. Um recorte completo pode virar recusa

A volta só arma o motivo interno quando recebe o token `INTEIRA`. Se recebe todos os módulos como labels, preenche `ONLY` e a guarda recusa com **rc 2**. Confirmei com a função e a guarda da cópia em subprocesso, usando pipes para a entrada. Todos os candidatos deram rc 2, os 2.508 sem `test_int_ou_invariantes` passaram pela guarda e `INTEIRA` com o motivo interno também passou. `bin/suite.sh:278`, `bin/suite.sh:284`, `bin/suite.sh:318`, `bin/suite.sh:336`

### 3. O fecho é geral para imports estáticos, mas o mapa anterior mantém o escape

Em memória, um import **dentro da função** de `.srv` atravessou `srv/__init__.py`, seguiu `from ...aux import valor` e herdou o vínculo exato para `app/docs/manual.md`. O contraexemplo de precisão também reproduziu: `from .sombra import calcula` usou a função definida no `__init__.py`, e o Python deixou `sombra/calcula.py` sem carregar. O gerador seguiu esse submódulo mesmo assim e herdou seu `*`. A aresta supérflua nasce ao emitir `origem + alias` incondicionalmente. `bin/suite_impacto_mapa.py:68`, `bin/suite_impacto_mapa.py:83`, `bin/suite_impacto_mapa.py:259`, `bin/suite_impacto_mapa.py:278`

**O terceiro bloqueio é a aceitação do v4 anterior.** Com `decidir`, um v4 fresco sem o `F` do leitor `fileinput` aceitou o diff do manual e omitiu esse leitor. O mesmo v4 com o `F` gerado pela c9 o selecionou. A versão continua `impacto-v4` e o parser aceita um mapa sem registros `F`. Os selos de versão exercitam v2 e v3. `bin/suite_impacto.py:18`, `bin/suite_impacto.py:34`, `bin/suite_impacto.py:59`, `bin/suite_impacto.py:218`, `bin/tests/test_suite_impacto.py:383`, `bin/tests/test_suite_impacto.py:501`

### Leitores e demais checagens

- **Quem mais lê.** O leitor do TSV na cópia é `ler_mapa`, pela CLI e por `vizinhos_da_volta.py` no caminho de `suite.sh --volta`. A seleção muda com os novos `F`. O painel de estado lê `suites.log` e `janelas.tsv`. Replay importa o auxiliar Git. Outros leitores fora da cópia [nao verificado]. `bin/suite_impacto.py:194`, `bin/suite_impacto.py:284`, `bin/vizinhos_da_volta.py:27`, `bin/suite.sh:272`, `bin/suite_impacto_estado.py:28`, `bin/suite_impacto_replay.py:10`
- **Try/except, juiz e relógio.** Zero `try/except` executável novo no delta. `ast.Try` e `ast.ExceptHandler` são tratados pelo classificador. Zero juiz de domínio registrado no delta. A decisão técnica nova é a classificação de chamadas no gerador. Zero leitura nova de relógio no delta. A idade continua sendo calculada com `agora` recebido na borda. `bin/suite_impacto_mapa.py:24`, `bin/suite_impacto_mapa.py:131`, `bin/suite_impacto_mapa.py:182`, `CLAUDE.md:69`, `bin/suite_impacto.py:43`, `bin/vizinhos_da_volta.py:33`
- **RED.** O anexo registra cura `OK`, base com 4 falhas e mutante com 6. A ordem temporal, os nomes das falhas e a contagem `Ran 56` estão [nao verificado]. `red_placar.txt:1`, `red_placar.txt:2`, `red_placar.txt:3`, `red_placar.txt:4`

## 04/12 11:13 · sessao f0f5fd50ec41 · RAZAO-DA-SOBRA · leitura · origem=Code

RESUMO: bloqueia 12 | proximo: carregar os auxiliares reais no RED de feriado | onde: app/ponto/tests/test_feriado_l097_c11.py:228

**RAZAO-DA-SOBRA · inteira_c8.** Os 12 registros foram triados contra o diff de `0d867ae71` a `3b06880a0`. As classes abaixo indicam a origem do vermelho, inclusive quando a mudança deixou um teste ou cadastro desatualizado. O contraprograma ORM dos dois cards, a inteira da base exata e o estado de produção ficam **[nao verificado]**.

### Feriado L-097 — 3 erros, mesma causa

| Nº | Registro | Classe e ponto da falha |
|---|---|---|
| 1 | `test_RED_12x36_mantem_os_240_minutos_e_a_pendencia_com_ou_sem_recusa_revogada`, `False` | **c8.** O subteste passa pelo assert de `(0, 240)` e para no montador. `app/ponto/tests/test_feriado_l097_c11.py:273`, `app/ponto/services/espelho.py:496`. |
| 2 | Mesmo teste, `True` | **c8.** A recusa revogada chega à mesma chamada e produz o mesmo `NameError`. `app/ponto/tests/test_feriado_l097_c11.py:268`, `app/ponto/services/espelho.py:496`. |
| 3 | `test_RED_o_espelho_le_cada_ponta_publicada_sem_rejulgar_o_dia` | **c8.** O erro interrompe o teste antes da conferência das duas pontas e da ausência de rejulgamento. `app/ponto/tests/test_feriado_l097_c11.py:298`, `app/ponto/tests/test_feriado_l097_c11.py:301`, `app/ponto/services/espelho.py:496`. |

**Cura na origem:** as asserções estão certas. O carregador AST do teste compila só as funções que recebe por nome. O diff extraiu `_periodos_por_data` e `_publicar_abertos_apurados`, e a lista do carregador ficou sem ambas. Inclua os dois corpos reais na lista. Em memória, os dois métodos passaram na base, produziram os três erros no HEAD e passaram no HEAD com essa única mudança no carregador. `app/ponto/tests/test_feriado_l097_c11.py:19`, `app/ponto/tests/test_feriado_l097_c11.py:228`, `app/ponto/services/espelho.py:366`, `app/ponto/services/espelho.py:381`, `app/ponto/services/espelho.py:647`.

### App e fronteira do espelho

4. **`test_MORDE_o_card_exibe_o_aberto_publicado_no_dia_com_geometria_divergente` — c8, na fixture reescrita.** A base buscava o último período bruto por um mapa de setembro montado no teste. A c8 passou a olhar `linha['turnos'][-1]`, agrupado pelo espelho na janela visual. O traceback prova que esse último elemento deu `False` e que a comparação com o app ficou sem executar. Qual entrada foi escolhida nesse run e o resultado da premissa antiga sob o mesmo relógio ficam **[nao verificado]**. Cura no teste: identifique o período pela entrada e construa a divergência de propósito. No caso de aberto elegível com geometria fechada, substitua o antigo `assertFalse(card['turno_aberto'])` por `assertIs(linha['realizado_aberto'], True)` e `assertIs(card['turno_aberto'], True)`. O caso complementar deve publicar fechado com período bruto aberto e sobra vinculada. Há cobertura em memória dos dois valores no leitor, com geometria oposta. `app/api/tests/test_espelho_app_fonte_e_geometria.py:285` (base), `app/api/tests/test_espelho_app_fonte_e_geometria.py:325` (base), `app/api/tests/test_espelho_app_fonte_e_geometria.py:293` (HEAD), `app/ponto/services/espelho.py:366`, `app/ponto/services/espelho.py:494`, `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:49`.

5. **`test_MORDE_o_outro_valor_a_entrada_sem_saida_APARECE` — c8, pela troca da fonte do card.** A base usava `any(t.aberto)` da geometria. O HEAD lê `entradas_turno_aberto`, publicado a partir dos períodos normais e FT, com veto por sobra vinculada e pelo zero gravado onde se aplica. A entrada de 02/09 cai na folga pela âncora da fixture. O `False` é observado, mas o anexo não mostra se a entrada chegou como período apurado, qual sobra foi vinculada ou qual foi o valor gravado. O veto específico fica **[nao verificado]**. Cura na fixture: mantenha o `assertTrue` de `turno_aberto` e `inconsistente` para uma entrada comprovadamente elegível, por exemplo no próximo dia previsto, 03/09, com o relógio já congelado no teste. Mantenha a véspera fechada como controle. Se 02/09 for usado para caracterizar o veto, confira primeiro a sobra vinculada à entrada e então inverta só o `assertTrue` do aberto de **02/09** para `assertFalse`. Uma entrada elegível que desapareça deve ser corrigida na publicação do espelho. `app/api/views.py:1512` (base), `app/api/views.py:1399` (HEAD), `app/api/views.py:1508` (HEAD), `app/ponto/services/espelho.py:381`, `app/ponto/services/espelho.py:1336`, `app/ponto/juiz_dia_aberto.py:12`, `app/api/tests/test_espelho_app_fonte_e_geometria.py:65`, `app/api/tests/test_espelho_app_fonte_e_geometria.py:276`, `app/api/tests/test_espelho_app_fonte_e_geometria.py:309`, `app/escala/models.py:1300`.

6. **`test_MORDE_o_endpoint_LE_o_espelho` — c8, no selo estrutural.** A chamada direta da base virou `api_espelho_v2 → _espelho_do_mes → espelho_do_colab`. O contrato de leitura está certo. Troque o `assertIn('espelho_do_colab', chamadas(endpoint))` por dois asserts AST, um para cada elo da cadeia, e mantenha o selo contra remontar a palavra do dia. `app/api/views.py:1361` (base), `app/api/views.py:1325` (HEAD), `app/api/views.py:1366` (HEAD), `app/api/tests/test_r4_par6_app_le_a_tela.py:55`, `app/api/tests/test_r4_par6_app_le_a_tela.py:67`.

7. **`test_ruff_zero` — c8, import órfão.** O diff tirou o único uso de `DEPOIS_DE_TUDO` ao reescrever a fixture. O selo está certo. Remova o import na origem e use o relógio congelado da classe. `app/api/tests/test_espelho_app_fonte_e_geometria.py:295` (base), `app/api/tests/test_espelho_app_fonte_e_geometria.py:36` (HEAD), `app/api/tests/test_espelho_app_fonte_e_geometria.py:276` (HEAD), `app/core/tests/test_contract_esmeril.py:22`.

8. **`test_a_FRONTEIRA_do_espelho_carrega_o_estado_e_o_que_falta` — c8, no selo estrutural.** A asserção procura o juiz no corpo de `montar_dias`. O diff moveu a chamada para `_publicar_abertos_apurados`, cujo retorno alimenta o estado da linha. Troque o `assertIn('dia_aberto_descontada_a_sobra(', src)` pela verificação dos dois elos `montar_dias → _publicar_abertos_apurados → dia_aberto_descontada_a_sobra`. Preserve as asserções do estado publicado, do realizado longo e dos marcos faltantes vindos da grade. `app/ponto/tests/test_impar_em_aberto.py:86`, `app/ponto/services/espelho.py:381`, `app/ponto/services/espelho.py:647`, `app/ponto/services/espelho.py:688`, `app/ponto/services/espelho.py:838`, `app/ponto/services/espelho.py:871`.

### Cadastro de pendentes, MAPA e censo

9. **`test_MORDE_pendente_curado_sai_da_lista` — c8, na âncora do registro.** Na base, a impressão batia. O diff substituiu o mapa por `_periodos_por_data`, mas `PENDENTES['tela']` ficou com uma compreensão que não existe no arquivo. O selo está certo. Reancore o pendente dos **totais ainda derivados** no laço `somar_periodos(...)` e ajuste a descrição ao que o laço ainda faz. A nova âncora foi conferida em memória e o gerador a classificou como `sem_chamar`. A condição para baixar o pendente inteiro pela L-118 fica **[nao verificado]**. `app/ponto/services/espelho.py:442` (base), `app/ponto/services/espelho.py:366` (HEAD), `app/ponto/services/espelho.py:483` (HEAD), `app/core/juizes.py:911`, `app/core/tests/test_contract_juiz_tela.py:34`, `app/docs/LEIS.md:139`.

10. **`test_MORDE_o_mmd_commitado_bate_com_o_codigo` — c8, efeito do nº 9 no `MAPA.md`.** A comparação estática em memória bate na base. No HEAD, a âncora ausente move um sítio de `sem chamar` para `não sei` na família `tela`: o gerador dá `66/5/38` e o mapa registra `67/5/37`, com universo 109. O selo está certo. Corrija primeiro o registro e regenere os dois artefatos pelo gerador na cópia de construção. `app/core/management/commands/gerar_diagrama.py:603`, `app/core/management/commands/gerar_diagrama.py:758`, `app/core/management/commands/gerar_diagrama.py:911`, `app/docs/MAPA.md:91`, `app/docs/MAPA.md:217`, `app/core/tests/test_selo_diagrama_do_codigo.py:44`.

11. **`test_MORDE_uma_aresta_a_mais_no_mmd_derruba_o_selo` — c8, mesmo efeito do nº 9.** A falha registrada é o `rc == 0` após restaurar o `.mmd`. A verificação também compara o `MAPA.md`, que continua divergente. A cura é a do nº 10. As duas asserções do teste, rejeitar a aresta extra e aceitar a restauração, estão certas. `app/core/tests/test_selo_diagrama_do_codigo.py:85`, `app/core/tests/test_selo_diagrama_do_codigo.py:98`, `app/core/management/commands/gerar_diagrama.py:921`.

12. **`test_MORDE_a_lista_SO_ENCOLHE` — c8, no detector do censo.** A base chamava `autoridade_do_periodo` diretamente. O HEAD chama `resumo_abertos_do_periodo`, que ainda chama `autoridade_do_periodo` para apurar. A regra do selo está certa e o detector ficou incompleto. Faça `CHAMADAS` reconhecer a nova porta, mantenha o calendário no censo e registre a chamada indireta no comentário. Em memória, a alteração fez passar `SO_ENCOLHE`, o selo contra novos leitores e a contagem publicada de quatro sítios. `app/colaboradores/services/calendario.py:607` (base), `app/colaboradores/services/calendario.py:580` (HEAD), `app/ponto/services/espelho.py:400`, `app/ponto/services/espelho.py:407`, `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:144`, `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:264`, `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:318`.

## 04/12 11:08 · sessao 5dbfff0481e5 · SMOKE-CHROMIUM-ENCERRA-0 · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: fechar o selo, provar os REDs por regra e aplicar o rito de mao unica | onde: app/core/tests/test_selo_smoke_processo.py:78, app/core/tests/test_smoke_feriado_chromium_encerramento.py:212, bin/mao_unica.py:205

### 1. Censo dos lançamentos

O sítio apontado na c9 agora passa por `executa_com_prazo`. Contei **34 chamadas Python** ao helper na cópia, das quais **30 foram migradas no delta**. São 31 chamadas com o prazo de Chromium, duas com o prazo de Node e uma com prazo parametrizado, de 60 s por padrão e 2 s no caso do neto. No censo independente por nome e apelido em `app/`, não encontrei lançamento Python de smoke fora do helper. O `spawn` do driver JS e o `fork` do dublê ficam dentro das cadeias iniciadas pelo helper. `app/core/tests/test_smoke_retratar_1366.py:97`, `app/core/tests/smoke_processo.py:9`, `app/core/tests/test_ia_perguntar_rbac.py:210`, `app/core/tests/test_sw_offline_fallback.py:73`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:164`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:571`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:161`, `app/core/tests/smoke_feriado_chromium.js:18`, `app/core/tests/chromium_cdp_de_teste.py:35`.

### 2. Bloqueio do selo AST

O selo passou na cópia e acusou a linha 97 quando restaurei em memória o lançamento direto da c9. Também acusou apelidos simples de módulo e de símbolo, inclusive para `os.system` e `asyncio.create_subprocess_exec`. Os dois trechos abaixo devolveram `[]` quando testados separadamente. O primeiro fica fora da resolução do lançador. No segundo, o selo encontra `Popen`, mas não liga o parâmetro `cmd` ao argumento passado para `chama`. `app/core/tests/test_smoke_retratar_1366.py:97`, `app/core/tests/test_selo_smoke_processo.py:26`, `app/core/tests/test_selo_smoke_processo.py:40`, `app/core/tests/test_selo_smoke_processo.py:69`, `app/core/tests/test_selo_smoke_processo.py:78`.

```python
import subprocess as sp

getattr(sp, 'Popen')(['node', '--version'])
```

```python
from subprocess import Popen as roda

def chama(cmd):
    return roda(cmd)

chama(['node', '--version'])
```

### 3. Prazo e erros

O helper abre uma sessão nova e envia `SIGKILL` a todo o grupo no vencimento. Numa sonda local, o descendente que segurava o stdout morreu por `SIGKILL` em 0,40 s. Com `killpg` removido em memória, o pipe ficou aberto até o `SIGALRM` do dublê, em 2,02 s. O `AssertionError` do helper traz cenário, stdout e stderr. O observador do driver acusa cenário e PID do **filho direto** que fica vivo após `fim`. O teste do neto exige a marca no stdout e o limite de tempo, sem conferir o PID do neto. `app/core/tests/smoke_processo.py:15`, `app/core/tests/smoke_processo.py:33`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:16`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:111`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:172`.

**Zero `try/except` novos no delta fornecido.** O `try/finally` do helper já existia. O callback suprime `ProcessLookupError` quando o grupo já saiu. Se `killpg` levantar outro erro, ele ocorre na thread do `Timer` e o helper não o propaga ao chamador. `delta.diff`, hunk de `smoke_processo.py`, `app/core/tests/smoke_processo.py:19`.

### 4. Bloqueio da evidência por regra

- **Selo de lançamento.** Restaurei `subprocess.run` em memória no sítio da c9 e o selo acusou a linha 97. Os contraexemplos acima ainda passam. `app/core/tests/test_smoke_retratar_1366.py:97`, `app/core/tests/test_selo_smoke_processo.py:78`.
- **Erro de navegação.** Com o driver e o observador executados em memória e CDP simulado, remover a leitura de `errorText` produziu sucesso onde o teste exige `DevTools: net::ERR_ABORTED`. `app/core/tests/smoke_feriado_chromium.js:64`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:212`.
- **Fetch após `fim`.** Na mesma simulação, remover a guarda do leitor produziu o evento extra `fetch-lido`, que quebra a sequência exigida pelo teste. `app/core/tests/smoke_feriado_chromium.js:56`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:152`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:224`.

O anexo registra **4 falhas no RED**, **9 testes verdes** e **18 falhas em `mut_kill`**. Faltam nomes e asserts das falhas para atribuir cada RED à sua regra. As duas guardas JS já estão no driver da cópia e o delta fornecido não traz alteração desse driver entre c9 e c10. A composição exata do RED, os resultados individuais em Node e a suite inteira ficam **[nao verificado]**. `red_placar.txt:2`, `red_placar.txt:3`, `red_placar.txt:4`, `app/core/tests/smoke_feriado_chromium.js:56`, `app/core/tests/smoke_feriado_chromium.js:64`.

Os dois testes CDP novos dependem da janela real de **1.000 ms** do observador comum. A medição por `monotonic()` e o teto de 4 s pertencem ao teste do neto, que já existia. A verificação estática encontrou uso para todos os imports novos. Execução do Ruff **[nao verificado]**. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:12`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:16`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:116`, `app/core/tests/test_selo_smoke_processo.py:3`, `app/core/tests/chromium_cdp_de_teste.py:6`, `app/core/tests/test_contract_esmeril.py:22`.

### 5. Leitores e rito

Os **34 leitores diretos** se dividem em 24 de `core`, três de `chamados`, dois de `escala`, quatro de `pautas` e um de `ponto`. Os quatro leitores anteriores eram `test_smoke_chromium`, `test_smoke_clique_ausencia_efeito`, `test_smoke_clique_feriado_vira_trabalho` e `test_smoke_feriado_chromium_encerramento`. Todos os nomes importados resolvem e são usados. O selo também referencia o helper pelo caminho para excluí-lo da varredura. Compatibilidade na suite inteira **[nao verificado]**. `app/core/tests/test_smoke_chromium.py:49`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:16`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:20`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:9`, `app/chamados/tests/test_smoke_clique_regularizacao_add_item.py:32`, `app/escala/tests/test_smoke_clique_wizard_preview.py:38`, `app/pautas/tests/test_smoke_clique_pauta_feita.py:36`, `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:32`, `app/core/tests/test_selo_smoke_processo.py:105`.

**Terceiro bloqueio.** O delta fornecido toca dez arquivos fora de `app/core/tests`. Rodei o classificador com o caminho alterado de `ponto/tests` e ele retornou **mão única**, com código 1. Isso muda o rito de homologação indicado no enunciado. `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:97`, `bin/mao_unica.py:23`, `bin/mao_unica.py:205`, `.claude/skills/cura-e-selos/SKILL.md:49`.

## 04/12 11:04 · sessao 268108650cc2 · INVENTARIO-GERADOR · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: corrigir a distinção entre tabela auxiliar e tabela de obras e selar os dois contraexemplos | onde: bin/placar_grade.py:105

1. **O bloqueio da c7 segue aberto para a classe.** Reproduzi o caso original em memória. Com cabeçalho canônico, delimitador todo em `x` e primeira obra reconhecível após uma auxiliar, a c7 deixa a obra sumir e a c8 retorna 75. Se a primeira obra tiver tanto a grade quanto o estado inválidos, a c8 volta a engolir o cabeçalho e o delimitador. Com uma auxiliar no formato real de `obsoleta`, até uma segunda obra válida some. Na sonda, PLACAR e Inventário terminaram com rc 0, só a obra anterior e zero recusas. `bin/placar_grade.py:77` `bin/placar_grade.py:105` `bin/placar_grade.py:129` `bin/gerar_inventario.py:336` `app/docs/GRADE-MESTRA.md:1611`

2. **A c8 passa a recusar uma auxiliar válida.** Uma auxiliar de três colunas cuja última linha de dados é `| id | balde | dado |` passa na c7 e retorna 75 na c8, tanto no PLACAR quanto no leitor do Inventário. Acrescentar mais uma linha comum da mesma largura faz a c8 aceitar a tabela. A reprodução é sintética. Nos arquivos reais medidos abaixo, nenhuma auxiliar provocou rc 75. `bin/placar_grade.py:104` `bin/placar_grade.py:113` `bin/tests/test_inventario_gerador.sh:509`

**Medição em memória.** O parser c8 da cópia e o c7 reconstruído pelo reverso do anexo conferem com os hashes de blob do delta. A identidade Git dos commits da cópia está [nao verificado]. `bin/placar_grade.py:81`

| Entrada | c7 obras / recusas | c8 obras / recusas | Referência |
|---|---:|---:|---|
| GRADE-MESTRA | 469 / 0 | 469 / 0 | `app/docs/GRADE-MESTRA.md:22` `bin/placar_grade.py:165` |
| BACKLOG | 0 / 0 | 0 / 0 | `app/docs/BACKLOG.md:714` `bin/placar_grade.py:102` |
| RELATO | 0 / 0 | 0 / 0 | `app/docs/RELATO.md:78` `bin/placar_grade.py:102` |
| PLACAR gerado em memória | 0 / 0 | 0 / 0 | `bin/placar_grade.py:288` `bin/placar_grade.py:318` |
| Foto oficial de 17/11 | [nao verificado] | [nao verificado] | `bin/gerar_inventario.py:73` `bin/gerar_inventario.py:353` |

Na GRADE-MESTRA, as 469 linhas das sete tabelas canônicas coincidiram com o conjunto lido nas duas versões, além de 67 complementos processados à parte. A lista de obras paradas e em voo está explicitamente fora do PLACAR. Uma tabela canônica recuada um espaço sumiu em ambas as versões na sonda. Ocorrência real desse caso [nao verificado]. `app/docs/GRADE-MESTRA.md:35` `app/docs/GRADE-MESTRA.md:539` `app/docs/GRADE-MESTRA.md:575` `app/docs/GRADE-MESTRA.md:1805` `bin/placar_grade.py:90` `bin/placar_grade.py:164`

**Consumidores.** `relato.sh` usa a GRADE-MESTRA para gerar o PLACAR e converte falha desse comando em rc 1. Uma falha do Inventário retém só a publicação do Inventário. Com data, hash e quadro de resolução fixados na sonda, as duas versões produziram o mesmo PLACAR e o mesmo cabeçalho da grade, com `--conferir` em rc 0. Usando a grade atual também como foto de controle, a ESPINHA-E saiu idêntica nas duas versões, com 77 obras lidas e 56 emitidas. BACKLOG e RELATO fornecem referências ao Inventário por outro leitor. `gerar_backlog_topo.py` tem leitura própria e emitiu 324 obras abertas. `bin/relato.sh:112` `bin/relato.sh:161` `bin/placar_grade.py:259` `bin/gerar_inventario.py:386` `bin/gerar_inventario.py:443` `bin/gerar_inventario.py:471` `bin/gerar_backlog_topo.py:11`

**RED e mutantes.** O dado fornecido relata 40 OK na c8 e três `AssertionError` na base. Na sonda local, executei as asserções do selo sobre os resultados em memória. Restaurar a guarda da c7 ou tirar a inspeção da linha seguinte falhou na linha 607. Suprimir o registro da órfã ou aceitá-la como cabeçalho falhou na 633. Retirar a exceção de continuidade da auxiliar falhou na 527. A lista e os resultados dos mutantes do `r.md` da c8 estão [nao verificado]. `bin/tests/test_inventario_gerador.sh:527` `bin/tests/test_inventario_gerador.sh:607` `bin/tests/test_inventario_gerador.sh:633` `bin/tests/test_inventario_gerador.sh:1024`

**Delta.** Zero `try/except` novos e zero ocorrências das expressões de remendo listadas na LEI-AKITA. A mudança está no parser compartilhado. A heurística de continuidade nele explica os dois bloqueios. `CLAUDE.md:11` `bin/placar_grade.py:77` `bin/placar_grade.py:105` `bin/placar_grade.py:183` `bin/placar_grade.py:281` `bin/tests/test_inventario_gerador.sh:563`

## 04/12 11:01 · sessao e039178ae4eb · TELA-LINK-CALENDARIO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: centralizar a montagem dos parâmetros e fazer a catraca reprovar a retirada da origem no Retrato da Folha | onde: app/chamados/views.py:218, app/core/tests/test_selo_volta_ao_contexto.py:241

**1. Portas de ida e volta**

- **Bloqueio 1 — montagem manual.** O alias serializa `request.GET` e interpola `?` na view. O Copiloto passa `foco` e `pauta` já escritos na URL literal entregue a `next_para`. O painel do colaborador concatena `_abrir_volta=calendario-` com o ID antes de entregar o filtro à tag. Há também `next=` manual preexistente no drawer, na abertura da ficha completa da Central e na abertura do espelho a partir do fio. `app/chamados/views.py:217–219`, `app/templates/core/_copiloto.html:565–576`, `app/templates/colaboradores/partials/painel_colaborador.html:183–185`, `app/templates/core/_drawer_generico.html:89–92`, `app/templates/chamados/painel_gestao.html:499–502`, `app/templates/chamados/fio_colaborador.html:44`.
- Os três botões de Voltar alterados, no detalhe local, no GLPI e na Central com foco, chamam `voltar` → `destino_volta`. `next_para` empacota a ida e a validação ocorre quando o destino resolve o Voltar. O fio já usa o juiz na view. O botão preexistente de Furos ainda aponta direto para `relatorios:index` e ignora a origem. `app/templates/chamados/detalhe_local.html:12–13`, `app/templates/chamados/detalhe.html:10–11`, `app/templates/chamados/painel_gestao.html:12–14`, `app/core/templatetags/nav_extras.py:39–42`, `app/core/templatetags/nav_extras.py:74–88`, `app/chamados/views.py:689–707`, `app/templates/relatorios/furos.html:4`.

**Censo estático de chamados individuais**

| Onde | Resultado |
|---|---|
| Templates e JS | **12 pontos de abertura com `next_para` e zero pontos de abertura direta sem a tag identificados.** Grade `app/templates/colaboradores/partials/_calendario_grade.html:115`, banner `app/templates/colaboradores/partials/_drawer_diagnostico.html:10`, fio `app/templates/chamados/fio_colaborador.html:288`, arquivos `app/templates/chamados/partials/_busca_arquivados.html:43` e `app/templates/chamados/partials/_meus_arquivados.html:29`, tabela GLPI `app/templates/chamados/partials/tabela_chamados.html:46`, modal `app/templates/chamados/partials/modal_fio.html:725`, página completa de Turnos `app/templates/chamados/partials/painel_chamado_turno.html:89`, Retrato `app/templates/folha/_retrato_o_que_fazer.html:73–79`, Espelho `app/templates/ponto/espelho.html:237`, painel de Turnos `app/templates/ponto/turnos_abertos.html:79,138` e Copiloto `app/templates/core/_copiloto.html:565–576`. |
| Views | **13 saídas para detalhe sem empacotar a origem**, mais **1 destino padrão condicional**. Contagem por ponto de saída, incluindo respostas pós-ação quando emitem redirect. `app/chamados/views.py:137,204,273,292,307,1403,1409,1535`, `app/relatorios/views.py:1055,1063,1067,1076,1083`, `app/chamados/views.py:416–418`, `app/core/respostas.py:153–164`. O alias é um ponto adicional que conserva a origem recebida e sai sem envelope quando a entrada vem sem ele. `app/chamados/views.py:213–219`. |
| Fios por colaborador | A Central carrega o fio com envelope. A fila de benefícios carrega o fio sem envelope. Ambos usam uma rota por colaborador. `app/templates/chamados/painel_gestao.html:537–539`, `app/templates/colaboradores/fila_solicitacoes_beneficio.html:118–122`, `app/chamados/urls.py:42`. |
| URLs emitidas em push | **13 pontos sem envelope.** `app/chamados/views.py:1363`, `app/api/views.py:2196,2203`, `app/colaboradores/views.py:2464`, `app/colaboradores/services/desligamento.py:242`, `app/colaboradores/services/vinculo.py:437`, `app/ponto/utils.py:63,132`, `app/ponto/management/commands/detectar_ausencias.py:783`, `app/ponto/management/commands/escalonar_chamados_supervisao.py:102,118,176,192`. A abertura dessas URLs no cliente de produção é [nao verificado]. O service worker desta cópia foca uma janela existente ou abre `/`. `app/static/sw.js:102–109`. |

**2. Alias e destino externo**

O `Location` do alias começa pelo caminho interno obtido com `reverse`. A query é reserializada pelo Django. No detalhe, `contexto_volta` tem precedência sobre `next`, e `destino_volta` filtra o destino antes de gerar o `href`. Contraexemplos concretos à hipótese de saída externa, para um chamado local fictício `3` e usuário staff no host `interno.invalid`: `next=https://externo.invalid/` segue como query para `/chamados/local/3/` e o Voltar resolve `/chamados/painel/`. O mesmo acontece com um envelope cujo `destino` decodificado é `//externo.invalid/`. O primeiro caso passa pela checagem de host e o segundo é recusado pelo prefixo `//`. `app/chamados/views.py:213–219`, `app/core/respostas.py:37–65`, `app/core/respostas.py:76–87`, `app/templates/chamados/detalhe_local.html:12–13`. Execução HTTP completa com Django nesta cópia: [nao verificado].

**3. Catraca**

- A varredura passou em **276 templates e 12 arquivos JS elegíveis**, com zero falsos positivos observados. Passaram também o teste de variantes e o teste de identidade e ramo. Em memória o selo detectou a retirada da tag na pílula, no `fetch` dos Turnos via `data-chamado-url`, no `fetch` do fio e no `location.href` do Copiloto. As variantes do teste cobrem ainda `htmx.ajax` e `abrirDrawer` direto. Desativar `_desvios_de_abertura` em memória produziu sete falhas de asserção. `app/core/tests/test_selo_volta_ao_contexto.py:241–325`, `app/templates/colaboradores/partials/_calendario_grade.html:115`, `app/templates/ponto/turnos_abertos.html:79,138`, `app/templates/chamados/painel_gestao.html:537–539`, `app/templates/core/_copiloto.html:565–576`.
- **Bloqueio 2 — falso negativo em template real.** Troquei em memória o `next_para … as porta_href` do Retrato por `{% firstof p.href as porta_href %}`. O `href` ficou sem origem e o `abrirDrawer` continuou a consumi-lo via `this.getAttribute('href')`. A catraca devolveu `[]`. Ela reconhece aliases de `next_para`, mas não rastreia a atribuição por `firstof`. Também devolveu `[]` para `hx-get` e para `data-ticket-url` consumido por `dataset` quando o atributo e o `{% url %}` usam aspas duplas. O extrator de handlers trata aspas internas de tags, mas o extrator de atributos encerra o valor na primeira aspa. `app/templates/folha/_retrato_o_que_fazer.html:73–79`, `app/core/tests/test_selo_volta_ao_contexto.py:29–42,221–262`, `app/core/selo_js.py:26–30`.

**4. Lei e leitores compartilhados**

- No delta fornecido, zero `try/except` novos, zero juízes novos e zero funções novas que decidam o destino do Voltar. `next_para`, `envelope_volta` e `_filtros_de_volta` já existiam. O `except NoReverseMatch` já fazia parte de `next_para`, e `anti-gambiarra` está no cabeçalho preexistente. `app/docs/CORTES.md:663`, `app/core/respostas.py:76`, `app/core/templatetags/nav_extras.py:2,52–88`, `app/colaboradores/services/calendario.py:906–921`.
- Os detalhes preservam o padrão por perfil de `url_chamados`, Central para `is_staff` e Meu Atendimento para os demais. A tabela GLPI usa esse mesmo padrão na ausência de Referer. `voltar` agora repassa `request` ao partial, que oculta o botão com `app`. A diferença entre a tag, que usa `is_staff`, e a view, que também aceita grupos gestores, já existia. `app/core/templatetags/url_perfil.py:12–17`, `app/chamados/views.py:37–40`, `app/templates/chamados/partials/tabela_chamados.html:3,46`, `app/core/templatetags/nav_extras.py:39–42`, `app/templates/core/_voltar.html:6–11`, `app/colaboradores/tests/test_volta_calendario_chamado.py:169–181`.
- O calendário passa a serializar a data de referência efetiva no modo semana. A grade e os formulários de ação leem esses filtros, o Diagnóstico os usa no banner e na grade, e Furos passa seu próprio envelope pelo `include only`. O drawer compartilhado nas duas bases usa `data-painel-colab-url`, e a aba Espelho fornece `data-calendario-url`. A lista de colaboradores tem o marcador de reabertura. O Retrato da Folha abre o mesmo painel por outra entrada, com `mes` e `ano` e sem envelope para a aba. Nesse caminho a pílula do calendário volta à ficha do colaborador. `app/colaboradores/services/calendario.py:248–256,906–921`, `app/templates/colaboradores/calendario_partial.html:3,71–73`, `app/templates/core/_posicao_volta.html:61–64,140–157`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:3,10,37`, `app/templates/relatorios/furos.html:38–44`, `app/templates/base.html:399`, `app/templates/base_app.html:154`, `app/templates/core/_drawer_generico.html:94–120,150–172`, `app/templates/colaboradores/partials/painel_colaborador.html:183–185`, `app/templates/colaboradores/partials/_lista_tabela.html:16–17`, `app/templates/folha/_retrato_lista.html:60–62`.

**PRONTO.** A fixture cria um chamado em 01/11 e cobre a seta HTMX de dezembro para novembro, a pílula e o retorno à ficha com os filtros de novembro. A seleção do chamado real depende dos registros vivos indexados para o dia. O percurso **1219 → 36424 → novembro** em produção é [nao verificado]. O HEAD e o pai também são [nao verificado], pois a cópia não tem metadados Git. O RED com 18 falhas e o verde com 13 testes são os resultados informados pela sessão, [nao verificado] nesta execução. `app/colaboradores/tests/test_volta_calendario_chamado.py:19–38,89–103`, `app/colaboradores/services/calendario.py:494–518,817`.

_10241 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
