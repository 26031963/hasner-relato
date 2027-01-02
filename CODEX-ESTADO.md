# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 21:21** · publicado em **01/01/2027 21:21** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 21:21 · sessao 727a3c331884 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: a Central já tem o recorte necessário; falta compartilhar a escolha e transportar o recorte da própria aba | proximo: RED da sessão e dos três caminhos | onde: app/chamados/views.py:850

# Dossiê — CENTRAL-DE-ACAO-LISTA-F5

Escopo dos itens (1) a (7) de x_1_aval.txt, com as emendas dos dois avais anteriores. Sem escrita nesta leitura. O hash informado não pôde ser confirmado por Git, pois a cópia não contém `.git` [nao verificado].

## 1. Como é hoje

- A Central tem Supervisor entre Praça e Urgência. O campo é `f-supervisor`, parâmetro `supervisor_id`, com Todos (`''`), Sem supervisor (`sem`) e nomes em ordem alfabética. app/templates/core/_filtro_campos.html:33; app/chamados/views.py:877.
- O posto considerado é o da ficha da pessoa. Sem posto, posto inativo ou sem dono entra em Sem supervisor. Valor torto ou supervisor sem postos produz lista vazia. app/chamados/services/painel.py:114; app/colaboradores/services/estrutura.py:242,260.
- Valor ausente das opções aparece como Supervisor fora da lista. A página cheia monta as opções; a resposta parcial devolve a lista. app/chamados/views.py:873,881.
- A Central começa em Todos. Resolver e Uniformes ainda não têm esse campo. app/chamados/views.py:864; app/templates/chamados/resolver.html:38; app/colaboradores/views_uniformes.py:96.

**Funções a reaproveitar**

| Função | Local |
|---|---|
| `donos_dos_postos(postos_ids)` | app/colaboradores/services/estrutura.py:242 |
| `recorte_supervisor(valor)` → postos e subconsulta de pessoas | app/colaboradores/services/estrutura.py:260 |
| `postos_e_donos(postos_ids=None)` | app/core/views_supervisao_campo.py:24 |
| `supervisores(linhas, *, com_equipe=False, com_situacao=True)` | app/core/views_supervisao_campo.py:56 |
| `ler(dados, leitor=None)` e `aplicar(linhas, filtro, leitor=None, estados_do_valor=None)` | app/core/filtro.py:74,171 |
| `montar_qs_filtrado(f_urgencia='', f_q='', f_colab='', f_empresa='', f_praca='', f_supervisor='', *, leve=False, recorte=None)` | app/chamados/services/painel.py:114 |

A lista de opções deve continuar incluindo pessoas com conta Campo ativa, mesmo sem posto, e donos de postos sem essa conta. Usar `supervisores` com `com_situacao=False`. app/core/views_supervisao_campo.py:56,86.

## 2. Sessão

- Proposta de função comum `supervisor_da_tela(request, *, link_externo=False)` em `app/core/filtro.py:74`. Chave única `supervisor_escolhido`. Decisão de implementação [nao verificado].
- Ordem de leitura: casca app mantém comportamento atual; supervisor explícito no pedido prevalece, inclusive vazio; link externo direcionado sem supervisor abre em Todos; abertura comum sem supervisor lê a sessão. x_1_aval.txt:5,8.
- Gravar somente na porta da lista, após verificar a permissão existente, quando receber `X-Supervisor-Escolha: 1` com o valor explícito. O campo e o X são os dois emissores. A casa já usa cabeçalhos próprios em app/chamados/views.py:62 e app/templates/chamados/partials/_js_resolver_gaveta.html:113.
- Todos é `supervisor_id=`. Preservar valor cru, pois `cf.ler` descarta `todos` e espaços. Esses valores tortos devem continuar produzindo recorte vazio. app/core/filtro.py:84; app/colaboradores/services/estrutura.py:262.
- Casca nativa: usar `modo_app(request)`, inclusive na Central, que hoje estende diretamente `base.html`. Resolver e Uniformes usam `base_tpl`. app/core/utils.py:84; app/core/context_processors.py:200; app/templates/chamados/painel_gestao.html:1; app/templates/chamados/resolver.html:1; app/templates/colaboradores/uniformes/lista.html:1.
- O logout chama `django.contrib.auth.logout(request)` e redireciona ao login. A eliminação da chave pelo logout deve ser provada pelo teste, pois a implementação interna do Django não está na cópia. app/core/views.py:6,86.
- Motor de sessão DB, idade configurada de 18 horas em produção. Uma escrita de sessão por gesto efetivamente alterado é o orçamento esperado; SQL exato [nao verificado]. app/config/settings/base.py:144; app/config/settings/prod.py:49.
- Outros escritores da sessão: login e credenciais, entrada WebView, comunicados, IA, holerites e confirmação de batidas. app/core/signals.py:84; app/core/credenciais.py:540; app/core/views.py:1281; app/comunicados/views.py:158; app/core/views_ia.py:247,266; app/holerite/views.py:1267,1707; app/ponto/views.py:340; app/ponto/services/triagem_batida.py:496.
- Duas abas implicam concorrência sobre a mesma sessão. Provar que pedidos comuns não escrevem e que uma resposta demorada não restaura escolha antiga. Revisão final no Opus pelo critério de concorrência. CLAUDE.md:175; .claude/skills/cura-e-selos/SKILL.md:57.

## 3. Endereços dos pedidos

Na tabela, **explícito** significa transportar `supervisor_id=A`, `B`, `sem` ou `supervisor_id=` da própria tela. A marca de gravação fica reservada ao campo e ao X. x_1_aval.txt:7-8.

| Tela / pedido | Local | Leva hoje? | Mudança |
|---|---|---|---|
| Central, lista e troca de filtros | app/chamados/views.py:850; app/templates/chamados/painel_gestao.html:385 | Sim | Explícito; marcar mudança do campo |
| Central, pílulas, Mensagens e Equipe | app/chamados/services/painel.py:249,299 | Sim | Usar recorte efetivo |
| Central, paginação resumo/detalhada | app/templates/chamados/partials/_lista_resumo.html:12; app/templates/chamados/partials/_paginacao_chamados.html:6 | Sim | Manter explícito |
| Central, alternar resumo/detalhada | app/templates/chamados/painel_gestao.html:357 | Parcial | Conservar vazio ao montar URL |
| Central, placar automático e ETag | app/templates/chamados/painel_gestao.html:264; app/chamados/views.py:990 | Sim | Sem gravação de sessão |
| Central, fio e atualização após ato | app/templates/chamados/painel_gestao.html:465,498; app/chamados/views.py:1074 | Resumo sim | Transportar também na detalhada e retorno |
| Central, Cobrar TODOS prévia/envio | app/templates/chamados/painel_gestao.html:63; app/chamados/views_cobrar.py:154 | Sim | Preservar valor explícito e envelope |
| Central, arquivar lote | app/chamados/views_arquivar.py:113 | Sim | Preservar |
| Central, Arquivados e Validar em lote | app/chamados/views_arquivar.py:174; app/chamados/views_cobrar.py:456 | Não | Transportar contexto; universos próprios atuais |
| Central, atos individuais por ID | app/templates/chamados/partials/_lista_chamados.html:115; app/templates/chamados/painel_gestao.html:499 | Parcial | Recorte no retorno à lista |
| Resolver, lista, filtros, busca e atualização | app/templates/chamados/partials/_js_resolver.html:120,228 | Não | FormData e URL explícitos |
| Resolver, lados, motivos e Folha já entregue | app/chamados/views_resolver.py:286 | Não | Explícito nas pílulas e no endereço de destino |
| Resolver, página, período e anteriores | app/chamados/views_resolver.py:176,459 | Não | Incluir no recorte assinado |
| Resolver, gaveta e próxima pessoa | app/templates/chamados/resolver.html:116; app/templates/chamados/partials/_js_resolver.html:283,313 | Não | Reusar `busca` efetiva |
| Resolver, caso/dia/pergunta/HE decidida | app/templates/chamados/partials/_resolver_pessoa.html:9,25,41,54 | Não | Transportar na navegação interna |
| Resolver, conversa, calendário, atos e releitura | app/templates/chamados/partials/_resolver_pessoa.html:29,127,154,228; app/templates/chamados/partials/_js_resolver_gaveta.html:105 | Não | Contexto da gaveta no pedido e releitura |
| Resolver, Validar várias | app/chamados/views_resolver.py:347,384 | Não | Oferta assinada com recorte explícito |
| Resolver, Cobrar todos prévia/envio | app/chamados/views_resolver.py:416; app/chamados/views_cobrar.py:154 | Não | Filtros assinados com supervisor |
| Uniformes, lista/barra | app/colaboradores/views_uniformes.py:45,79 | Não | Mesmo filtro cumulativo |
| Uniformes, página e PDF | app/templates/colaboradores/uniformes/lista.html:40; app/colaboradores/views_uniformes.py:100 | Não | `base` inclui explícito |
| Uniformes, Abertos/Histórico/Pedir/Peças | app/colaboradores/views_uniformes.py:86 | Não | `extra` inclui explícito |
| Uniformes, gaveta e foto | app/templates/colaboradores/uniformes/lista.html:23; app/templates/colaboradores/uniformes/_gaveta.html:5 | Não | Contexto explícito |
| Uniformes, Separar/Entregar/Recusar | app/templates/colaboradores/uniformes/_gaveta.html:16,22; app/colaboradores/views_uniformes.py:140 | Não | Preservar na gravação e volta |
| Uniformes, buscar pessoa, tamanho, Pedir e Peças | app/templates/colaboradores/uniformes/_pedir.html:4,9,15; app/templates/colaboradores/uniformes/_pecas.html:4,6,18 | Não | GET/POST e retorno explícitos |

## 4. Links externos e ida e volta

- Central: `colab_id`, `chamado_id`, `pergunta_id`, `foco`, `pauta`, `q` e `_abrir_volta`. Geradores em app/chamados/services/tarefa_do_dia.py:925; app/folha/views.py:788; app/escala/services/cadastro_realidade.py:15; app/templates/ponto/espelho.html:251; app/templates/core/_painel_card.html:45; app/templates/core/_copiloto.html:566.
- Resolver: `pessoa`, `q`, `dia` legado e endereço direto da pessoa com `caso`, `pergunta`, `olhar`, `escala_admin`, `folha`. app/chamados/views_resolver.py:155,435,531; app/colaboradores/views.py:2289.
- Uniformes: `pedido` abre gaveta e `q` busca. A pílula do Painel gera `estado=pedido` e contexto de volta. app/colaboradores/views_uniformes.py:102,127; app/colaboradores/services/uniformes.py:257.
- Proposta de marca na URL `entre_centrais=1`. No botão Resolver, retirar `f-supervisor` do laço e apagar expressamente `volta.searchParams.delete('supervisor_id')`. Marcar os dois endereços, manter `history.replaceState` e os demais filtros atuais. app/templates/chamados/painel_gestao.html:597.
- Conservar a marca nos caminhos internos da Resolver e utilizá-la no Voltar à Central, inclusive com busca. Preservar o mecanismo existente de contexto externo. app/templates/chamados/resolver.html:26; app/core/templatetags/nav_extras.py:42; app/core/respostas.py:80.
- A seta do navegador recupera o endereço da Central sem supervisor. A casa já recarrega páginas restauradas pelo navegador. app/static/pwa.js:467; app/templates/base.html:20.
- A gaveta aberta pela Folha usa a competência própria, sem consultar escolha da sessão. app/chamados/views_resolver.py:538,550; app/templates/folha/_gestao_lista.html:35; app/templates/folha/_gestao_colunas.html:17.

## 5. Resolver — um único recorte

- Autoridade é o posto do caso, apresentado em `apresentar_linhas(casos, *, agora)`. app/chamados/services/resolver.py:59,292.
- Ponto único `no_recorte(casos, entradas, empresa='')` com leitor opcional de supervisor pelo mapa de donos. O mesmo aplicador da casa cruza os demais filtros. app/chamados/services/resolver.py:105; app/core/filtro.py:171.
- Vivo: aplicar antes do cálculo caro do dia e da classificação dos entregues. Lavrado: aplicar ao posto do caso adaptado, antes de separar entregues e vivos. app/chamados/services/resolver.py:151,182; app/chamados/services/resolver_lavrado.py:59,122,146.
- Repassar o mesmo mapa para apresentação, lista, gaveta e HE decidida. app/chamados/views_resolver.py:200,480,560,572; app/chamados/services/resolver.py:312; app/chamados/services/resolver_lavrado.py:182.
- `Validar várias` recebe a oferta das linhas já recortadas e confirma pelas referências assinadas. Manter a identidade e as permissões existentes. app/chamados/views_resolver.py:347,384.
- Cobrança: carregar os donos uma vez antes de `_ids_no_recorte`, passar esse mapa até `_cobrar_pessoa` e usar novamente na releitura sob trava de cada pessoa. app/chamados/views_cobrar.py:56,67,91,182,227.
- Prévia antiga: falta `supervisor_id` dentro de `entradas` nos dois envelopes assinados. Exigir presença inclusive quando vazio. Responder com o JSON existente, “Abra a prévia novamente.”, antes de selecionar ou enviar. app/chamados/views_resolver.py:416,455; app/chamados/views_cobrar.py:168,237.
- Manter o caminho curto de `_ids_no_recorte` para filtros efetivamente vazios, mesmo que o envelope contenha `supervisor_id=''`. app/chamados/views_cobrar.py:57.
- Parâmetros novos opcionais preservam os consumidores da Gestão de campo e da lavra. app/core/views_gestao_campo.py:81; app/chamados/services/lista_resolver_lavrada.py:145.

## 6. Uniformes

Usar o posto gravado no pedido, independentemente do posto atual da ficha. Aplicar supervisor também ao conjunto que alimenta a barra e ao PDF. app/colaboradores/views_uniformes.py:21,47,65,79; app/colaboradores/services/uniformes.py:231.

- O PDF deve receber o nome pelo mesmo mapa de opções e conservar os números do recorte. app/colaboradores/views_uniformes.py:55,65; app/core/relatorio_pdf.py:64.
- Preservar supervisor em `base` e no `extra` navegável, inclusive vazio. O `extra` do formulário continua sem duplicar o campo select. `_voltar` conserva a escolha ao reabrir pedido ou Peças. app/colaboradores/views_uniformes.py:77,96,127.
- Pílula Uniformes do Painel mantém sua contagem atual. Meus permanece fora. app/colaboradores/services/uniformes.py:255; app/colaboradores/views_uniformes.py:214.

## 7. Aviso e X

- Central, junto ao título, atualizar pelo `dataset` do recorte publicado pela lista após o swap. Uma escolha pendente ainda não deve alterar o aviso. app/templates/chamados/painel_gestao.html:13,311,337; app/chamados/tests/test_central_supervisor.py:63.
- Resolver, junto ao título da resposta reconciliada com a lista. app/templates/chamados/partials/_js_resolver.html:75.
- Uniformes, junto ao título, incluído na troca OOB. app/templates/colaboradores/uniformes/lista.html:7,9.
- O X esvazia o select e dispara sua mudança marcada. Sem supervisor apresenta “Vendo só: sem supervisor”. Todos esconde o aviso. O Limpar comum conserva supervisor. app/core/filtro.py:239,306; app/chamados/views_resolver.py:508; x_1_aval.txt:9.
- Opt-in no componente compartilhado e no aplicador. Usar `supervisor_id` cru. Retirar o chip duplicado do supervisor em Uniformes, mantendo seu nome no PDF. app/templates/core/_filtro_campos.html:33,90; app/templates/core/_filtro_ativos.html:15; app/core/filtro.py:37,252.
- LEIS-UI cobra mesmo universo de lista/contador/ação, filtro cumulativo, PDF padrão e mudança visual autorizada. app/docs/LEIS-UI.md:12,23,69,95,203.
- Contrato cobra opt-in, AND, X isolado, preservação do foco, OOB e zero consultas no aplicador. app/core/tests/test_contract_filtro_universal.py:110,148,216,290,331,350.

## 8. Consultas

Orçamento de SELECTs adicionais, estimado estaticamente [nao verificado]. O mapa é local ao pedido HTTP.

| Caminho | Aumento esperado |
|---|---|
| Central cheia | 0; eliminar a segunda leitura de donos com `recorte` já disponível |
| Central parcial, placar e cobrança | 0; já recortam supervisor |
| Resolver lista cheia | Até +3 (mapa, ligações Campo e contas); em lista não vazia, +2 |
| Resolver gaveta | 0 com casos; até +1 se precisar do mapa para recorte vazio |
| Resolver Cobrar | +1 com supervisor ativo por prévia/envio inteiro; 0 em Todos |
| Uniformes lista, barra e PDF | Até +4 fixos; um mapa atende tudo |
| Uniformes gravações | 0 consultas novas de supervisor; transportar valor no contexto |

Fontes: app/core/views_supervisao_campo.py:24,56; app/colaboradores/services/estrutura.py:242,465; app/chamados/services/painel.py:209; app/chamados/services/resolver.py:294.

Atenção ao perfil legado `supervisor_posto`: Uniformes já pode ler donos duas vezes pela autorização. Para cumprir uma leitura total na lista, repassar o mapa aos leitores existentes de visibilidade, conservando exatamente seus predicados. app/colaboradores/mixins.py:225,263; app/colaboradores/services/uniformes.py:60; app/colaboradores/tests/test_uniformes.py:230.

## 9. Censo de provas

**Seis exigidos pelo aval, mais a volta**

- app/chamados/tests/test_contract_filtros_painel.py:21,43,77 — nove campos, disparadores, placar e recorte efetivo.
- app/chamados/tests/test_central_supervisor.py:33,63,80,93 — combinações, inválido, ETag, custo, arquivar e navegador.
- app/chamados/tests/test_resolver_lista.py:119,187,360,416 — limpar, filtros, somas, autoridade e consultas; atualizar expectativa do mapa único.
- app/chamados/tests/test_resolver_cobrar_massa.py:100,145,317 — prévia, mudança de recorte, releitura sob trava, concorrência e reserva.
- app/colaboradores/tests/test_uniformes.py:230,254,327,371 — permissão, custo, PDF, barra e cascas.
- app/core/tests/test_contract_filtro_universal.py:36,110,148,232,350 — campo opcional e contrato compartilhado.
- app/chamados/tests/test_smoke_central_abre_resolver.py:56,85 — trocar exigência antiga por marca e retorno com escolha atual.
- app/chamados/tests/test_resolver_mais_portas.py:300,337,353 — manter URLs das portas, autoridade, contexto e retorno.

**Demais provas relacionadas localizadas**

- Central: app/chamados/tests/test_central_filtro.py:53,106; test_central_rapida.py:253; test_e5b_cobrar_massa.py:105,129; test_smoke_central_limpa.py:212,383; test_painel_gestao_caracterizacao.py:58,187; test_profile_placar_rodinha.py:81 — filtros, hashes, rede, contadores e custo.
- Selos Central: app/chamados/tests/test_selo_painel_oferece_cobrar.py:237,321; test_fila_validar_lote.py:417; test_contract_juiz_chamado.py:63; test_contract_origem_do_catalogo.py:50; test_badge_topo_coerente.py:61; test_aceite_placar_vivo.py:16; test_ui_fatia0.py:27; test_ui_fatia2_taxonomia.py:66 — portas, JS, rótulos, números e controles.
- Resolver: app/chamados/tests/test_resolver.py:147,196,364,612; test_resolver_lavrado.py:51,390; test_resolver_lavrado_leitura_pagina.py:94,184; test_resolver_gaveta.py:118,224; test_resolver_validacao_lote.py:88,363; test_resolver_atos.py:736; test_resolver_conversa.py:53; test_porta_chamado_e3.py:148 — equivalência, caso, HE, validação, autoridade e ausência de escrita indevida.
- Navegador Resolver: app/core/tests/test_smoke_resolver.py:358; test_smoke_resolver_lista.py:229,622; test_smoke_resolver_espera.py:117,251; test_smoke_resolver_proxima_guardada.py:101; test_smoke_resolver_portas.py:250; test_largura_cheia_campo_resolver.py:71 — navegação, gavetas, cache, rede e largura.
- Uniformes: app/colaboradores/tests/test_smoke_uniformes.py:111,175; test_smoke_uniformes_pessoa.py:29; test_uniformes_pessoa.py:52; test_chokepoint_cadastro_gate.py:92 — gravações, cascas, Meus e escritores.
- Selos compartilhados: app/core/tests/test_contract_busca.py:44; test_tripwire_contagem_de_pendencia.py:87; test_medida_turno_do_par.py:352,382; test_selo_volta_ao_contexto.py:349,689; test_tripwire_modo_app.py:50; test_modelo_da_casa.py:103; test_pilula_uma_medida.py:136; test_contract_template_bem_formado.py:162 — busca, autoridade, relógio, contexto, casca e estrutura.
- A contagem congelada de ligações inclui `montar_qs_filtrado → recorte_supervisor → donos_dos_postos → esta_desligado`, uma ligação em cada trecho. Registrar diferença somente se efetivamente mudar e conferir a guarda. app/core/juizes.py:2424,2434; app/core/tests/test_piramide_dos_juizes.py:59,137.

Exaustividade dos testes que chegam indiretamente a essas funções [nao verificado]. [nao verificado]

## 10. RED, Pronto e defeitos plantados

| Caso / entrada | Resposta e prova | Defeito a plantar |
|---|---|---|
| 1. Escolher A na Central; abrir as outras telas | Ambas em A; navegador, 1920/1366, mouse/teclado. x_1_aval.txt:4,23 | Ignorar sessão em uma tela |
| 2. Trocar para B na Resolver; Voltar e seta | Central em B mesmo com `q`; testar os dois caminhos. app/templates/chamados/painel_gestao.html:597 | Deixar A na URL de volta |
| 3. X; sair e entrar | Três telas em Todos; repetir para Sem supervisor. x_1_aval.txt:6,9 | Manter chave antiga |
| 4. A na Resolver, casos A/B/sem dono | Lista, motivos, entregues, próxima pessoa e Validar várias coerentes; vivo/lavrado/HE decidida. app/chamados/services/resolver.py:105 | Omitir o filtro na lavra |
| 5. Cobrar A, inclusive prévia antiga | Somente A; mudar posto entre prévia/envio; captura de envio e recusa da prévia antiga. app/chamados/views_cobrar.py:56,168 | Retirar recorte da releitura |
| 6. B guard

[truncado em 20000 de 23926 caracteres]

## 01/01 21:20 · sessao efd7522c2a33 · - · - · origem=Ronald (tmux)

- **2863 CRONS** — FECHAR. Marca retirada, borda usa `timezone.localdate()` e não importa testes. Sem medida individual aplicável. `app/core/management/commands/crons.py:41-55`, `app/docs/BACKLOG.md:891`.
- **2866 FUNIL** — FECHAR entrada agregada. Em 05/11 foram conferidos 91 procedentes, nenhum travava fila 1. Cinco itens de motor exigem `!`. Catálogo individual e impacto atual [nao verificado]. `app/docs/RELATO-ARQUIVO.md:55325-55331`.
- **2869 F-346** — Não abriu em 19/12, com zero sobreposições em 109 pessoas. Contador de órfãs e tratamento de `ValidationError` já existem. Corrida entre ciclos, trilha, relógio e lacunas de selo não têm dano atual provado. Confirmação preservada intencionalmente pelo teste existente. `app/docs/RELATO.md:7033-7036`, `app/ferias/services.py:135-165`, `app/ferias/views.py:741-757`, `app/ferias/test_remarcar_limpa_janela_f346.py:107-118`.
- **2873 TOAST** — Produto implementa fronteira de 200 caracteres. Selo ainda incompleto. Ramo `metodo` protegido previamente por `@require_POST`. ESPERA PALAVRA para fatia ESMERIL, conforme corte vigente. `app/templates/core/_dialogo.html:61-74`, `app/core/tests/test_toast_le_o_motivo.py:25-43`, `app/escala/views_wizard.py:168-185`, `app/docs/CORTES.md:3751`.

Consultas, exemplos e cruzamentos foram encaminhados ao agente principal. Nenhum desses itens abre obra independente.

## 01/01 21:20 · sessao 626cfeb86dad · - · - · origem=Ronald (tmux)

- **2857** — projeção futura prevista, rederivação com invalidação já feita e predicados parciais alinhados ao juiz. DIFF ainda omite casos declarados e deve ficar com o motor novo. Medição de dezembro 0, janeiro 69/2.139 em 19/12, sem dano provado. `app/docs/BACKLOG.md:2856`, `app/ponto/services/ausencia.py:223-276,2033-2046`, `app/ponto/management/commands/diff_calculador.py:141-197,602-625`.
- **2888** — ESPERA PALAVRA. O campo continua ausente, o mapa recusa tipo desconhecido, há lista administrativa e a migração exige autorização. O texto vigente do CONGELA-O-20 permite crescer somente por corte, salvo exceções provadas. Você autoriza criar a faixa no cadastro, semeada pelo mapa vigente? `app/docs/CORTES.md:877`, `app/docs/RELATO.md:19562-19568`, `app/ponto/models.py:582-615`, `app/ponto/precedencia.py:50-109`.
- **2889** — fallback condicional ainda existe e o risco é demonstrável pelo código. Casos reais de falha de leitura e dano financeiro [nao medido]. FECHAR entrada independente, aproveitando alerta administrativo. `app/ponto/catalogo/ausencias.py:240-286`, `app/ponto/services/vigia_ausencia.py:174-205`, `CLAUDE.md:260-272`.

Sondas, exemplos hipotéticos, cruzamentos e referências dos modelos foram entregues ao agente principal. Nenhum arquivo foi escrito ou teste executado. [nao verificado]

## 01/01 21:20 · sessao 4da0ec3079a3 · - · - · origem=Ronald (tmux)

- **2852 G2 — FECHAR.** Medida pronta 06/11 09:2x, 46 casos, 12 para admin, 2 obras existentes, 32 sem obra, 7 divergentes. G2: 3 BATIDA, 2 CADASTRO, 3 sem dia. `app/docs/BACKLOG.md:2851`, `app/docs/RELATO-ARQUIVO.md:47703-47718`. 
- **2853 empresa 1 — JA FAZ.** O vigia recorta `Empresa.em_rollout`; medida antiga 1 colab/19 dias, 06/11 09:2x. Corte 16/11 declara empresa 1 fora de operação e libera mudança só pela tela. `app/chamados/services/vigia_fio.py:284-295,560-564`, `app/colaboradores/models.py:45`, `app/docs/CORTES.md:941`, `app/docs/RELATO-ARQUIVO.md:47693`. Consulta `censo_alcance(empresas=[1],agora=agora,competencia=(m,a),limite=10**9)['alcance_dias']`, filtrar `r[4:7]==['sem_porta','e','sem_pergunta_viva']`, contar colabs `r[1]` e pares `(r[1],r[2])`. Assinatura aceita ID ou instância.
- **2856 G1 — FECHAR.** 06/11 09:2x, 5 casos, 12/12 datas retentoras com porta, 0 bug. Exemplo 21/10 retido por 29/10, fila/cobrar CADASTRO. `app/docs/RELATO-ARQUIVO.md:47694-47702`. Sonda `dias_que_seguram(e,m,a,hoje=hoje)['dias']` comparada com `CelulaDia` do mesmo colab na janela e `status_dia` ok/folga, excluídas datas retentoras. Portas pelo `censo_alcance`. `app/folha/fora_da_folha.py:131-187`, `app/escala/models.py:1978-1982,2115`.
- **2860 F3 — JA FAZ** (rejulgamento e reata). Rejulga mês quando defeito True→False em `app/escala/folgas.py:365-388,475-488,570-622,637-660`. Reata só pai na fila, 20 pais/61 dias, 13 silenciados na lista. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:54-91`, `app/docs/RELATO-ARQUIVO.md:47815`. Pouso 05/11 17:5x, 60/463 perguntas mortas no ensaio, sem migration. `app/docs/RELATO-ARQUIVO.md:47816,55289-55296`. F4 e fila 1–8 sem laudo disponível, [nao verificado]. Sonda F4 `dias_folga_nao_definida_sem_porta(e,ini,fim,hoje,agora=agora)` na janela de competência sem entrega e fora de `competencias_a_lavrar(e,hoje)`, contar pares `(cid,a['data'])`. `app/escala/services/cadastro_realidade.py:492-499`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:97-109`. 
- **2867 G3G4 — FECHAR.** 06/11 00:3x, 19 casos, 4 ESTRUTURA, 2 CADASTRO, 5 BATIDA, 8 sem dia. Um caso estrutural coberto pelo FIO, 3 resíduos fechados 11/12. `app/docs/RELATO-ARQUIVO.md:55475-55493`, `app/docs/BACKLOG.md:2857`. G2/G3/G4 sonda atual `e6_oraculo --mes 12 --ano 2026` e `--mes 1 --ano 2027`, sem `--csv`, divergências por dono. Rótulos históricos Gx não identificáveis por campo de modelo [nao verificado]. `app/ponto/management/commands/e6_oraculo.py:294-369,390-393`, `app/ponto/models.py:403-414`.
- **2884 O261 fase 1 FECHAR, fase 2 FATIA DE BACKFILL-UNICO.** Matriz 04/11: 3016, 1332 cutucadas, rollback nulo, 0 erros. `app/docs/RELATO-ARQUIVO.md:47992`. Sonda estoque datado: `PerguntaDisputa.objects.filter(conversa=False,data_evento__range=(ini,fim),colaborador__empresa=e)`; `pergunta_viva(p,agora=agora)`, `chamado_que_lista(p)` em TERMINAIS, `ChamadoColaborador.recusa_da_reabertura()[0]`; agrupar `(p.colaborador_id,p.data_evento)` por motivo. `app/chamados/models.py:3038-3063,1424-1470`, `app/chamados/juizes.py:373-377,963`, `app/chamados/services/fio.py:100-119`. Só registro até último horizonte, depois obra por palavra e `!` se tocar gravado/vínculo. `app/docs/BACKLOG.md:1115,2883`, `app/docs/CORTES.md:869`, `app/docs/LEIS.md:147`. Autoriza abrir BACKFILL-UNICO quando cair o último horizonte?

L-040 lista, L-099 dono, L-113 ato novo e TXT anterior preservado, L-124 horizonte. `app/docs/LEIS.md:90,124,147,160`. Cruzamento livro dos toques em `vigiar_fio_morto.py` para alterações no vigia, registrado no pouso F3. `app/docs/RELATO-ARQUIVO.md:55289-55296`. Teto de todas entradas independentes zero. Medidas de dezembro/janeiro e horários de ocorrências individuais [nao verificado].

## 01/01 21:18 · sessao 00a1824b2a6f · - · - · origem=Ronald (tmux)

Resolver conferida, com os achados enviados ao agente principal.

- Recorte único em `app/chamados/services/resolver.py:105`, usado pela lista viva, lista lavrada, gaveta, HE decidida e releitura do Cobrar.
- A prévia anterior à subida precisa da presença explícita de `supervisor_id`, inclusive vazio, dentro dos filtros assinados. A resposta JSON existente permite pedir nova prévia sem erro de servidor (`app/chamados/views_cobrar.py:168-172,237`).
- Reutilizar o mesmo mapa de donos na seleção e na apresentação, inclusive nas releituras do envio (`app/chamados/services/resolver.py:294`, `app/chamados/views_cobrar.py:91,182,227`).
- Folha e Gestão de campo conservam suas entradas independentes (`app/chamados/views_resolver.py:538-555`, `app/core/views_gestao_campo.py:81-83`).
- Estimativa para Resolver de 49–71 linhas de produto e 77–112 de teste [nao verificado]. [nao verificado]

Nenhum arquivo foi gravado. Duas janelas de leitura ultrapassaram o limite aproximado solicitado, em `app/chamados/services/resolver.py:42-198` e `app/templates/chamados/partials/_js_resolver.html:120-249`.

## 01/01 21:18 · sessao ce052db40dfd · - · - · origem=Ronald (tmux)

Uniformes usa uma única lista para Abertos, Histórico e PDF (`app/colaboradores/views_uniformes.py:45`). O recorte deve usar o posto congelado do pedido, com o leitor opcional de `core/filtro.py:37,171`. Reaproveitar a carga dos donos para o campo, filtro, barra e PDF (`app/core/views_supervisao_campo.py:24,56`).

A propagação precisa alcançar `extra` das gavetas, atalhos e gravações, `base` da paginação e PDF, inclusive `supervisor_id=`. Manter `fu.extra` separado para evitar duplicação com o select (`views_uniformes.py:77-110,119-129,178-208`). O aviso acompanha a lista por troca OOB (`app/templates/colaboradores/uniformes/lista.html:7-14`).

Custo incremental de até quatro consultas fixas para opções e mapa. Há uma ressalva no perfil legado `supervisor_posto`, que já pode repetir a leitura dos donos na autorização (`app/colaboradores/mixins.py:225-233,263-265`).

O menu Uniformes permanece pendente de clique nas duas cascas, portanto o caso de origem pelo menu exige resolver essa divergência (`app/docs/BACKLOG.md:3142`, `app/docs/CORTES.md:3874`, `app/colaboradores/tests/test_uniformes.py:371-385`).

Estimativa de 31–39 linhas de produto específicas de Uniformes e 33–45 de teste, além dos componentes compartilhados [nao verificado]. Censo, pedidos e referências detalhadas enviados ao agente principal. Nenhum arquivo alterado. [nao verificado]

## 01/01 21:17 · sessao 927a0736510e · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: sessao rodar RED, mutantes e suite | onde: app/templates/colaboradores/editar.html:263

Troca aplicada integralmente. Os nove hashes resultantes coincidem com `x_1_troca.patch`. [nao verificado]

**Decisões**

- T-1. Calendário e Espelho leem `cor_dia` do juiz. (`app/templates/colaboradores/partials/_calendario_grade.html:110`, `app/templates/ponto/espelho.html:206`)
- T-4. Os dez comandos receberam `escapejs`. A varredura estática encontrou zero confirmações restantes com interpolação crua de nome. (`app/colaboradores/tests/test_gaveta_da_ficha.py:106-107`)

**Ressalvas ao anexo**

- A linha de disparar onboarding passou de 238 para 247 colunas, ultrapassando o teto. (`app/templates/colaboradores/editar.html:263`)
- O fallback do calendário conserva o texto laranja, mas altera a borda de `#fdba74` para `#c2410c66`. (`app/templates/colaboradores/partials/_calendario_grade.html:110`)

Preservei exatamente o anexo conforme solicitado.

**Mutantes para a sessão**

- Restaurar as cores fixas da falta, separadamente no calendário e no Espelho. (`app/colaboradores/tests/test_chip_ausencia_duas_linhas.py:222-230`)
- Retirar cada um dos dez `escapejs`, individualmente. (`app/colaboradores/tests/test_gaveta_da_ficha.py:96-107`)

**Teto:** produto **12/25**, testes **29/100**, conforme o diff dos nove arquivos. [nao verificado]

RED, mutantes e suíte [nao verificado]. Entrega sem commit. [nao verificado]

## 01/01 21:17 · sessao 8762919c0ae0 · - · - · origem=Ronald (tmux)

Central conferida e referências enviadas ao agente principal. Os pontos decisivos são:

- Reaproveitar `recorte_supervisor`, `donos_dos_postos`, `postos_e_donos` e `supervisores`, compartilhando a leitura dos donos. `app/colaboradores/services/estrutura.py:242-270`, `app/core/views_supervisao_campo.py:24-86`.
- Marcar exclusivamente a mudança do campo e o X, pelo cabeçalho HTMX. Preservar `supervisor_id=` em Todos ao alternar o modo. `app/templates/core/_filtro_campos.html:33-38`, `app/templates/chamados/painel_gestao.html:304-308,357`.
- Retirar o supervisor do endereço da Central na ida para Resolver e marcar ambos os endereços. `app/templates/chamados/painel_gestao.html:595-613`.
- Provar a volta com a escolha atual, inclusive restauração pelo navegador. O teste existente exige o endereço antigo. `app/chamados/tests/test_smoke_central_abre_resolver.py:74-85`.
- Arquivados e Validar em lote da Central são portas avulsas de universo próprio, atualmente sem recorte de supervisor. `app/chamados/views_arquivar.py:174-201`, `app/chamados/views_cobrar.py:456-474`.
- Estimativa da Central de 13 a 24 linhas de produto, além do helper compartilhado, e 32 a 60 de teste [nao verificado]. [nao verificado]

## 01/01 21:16 · sessao 2d674f4cecf4 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: dossie do item (10) | onde: app/colaboradores/views.py:1171

**a) Conferência por assunto**

- **(10) Verde.** A gaveta conta batidas brutas e omite os dados de login e aplicativo. A correção usa fontes existentes. `app/colaboradores/views.py:1171`, `app/colaboradores/views.py:1233`, `app/colaboradores/services/detalhe.py:49`, `app/core/canal.py:19`.
- **(8) Verde.** A página solta está registrada na fila. A própria view contém a gravação, a permissão e o retorno que precisam ser tratados. `app/docs/BACKLOG.md:3598`, `app/colaboradores/views.py:3308`.
- **(1) a (7) Verde.** As emendas expressas autorizam a escolha na sessão e sua extensão às três telas. O contorno azul continua valendo. `app/docs/CORTES.md:4804`, `app/docs/CORTES.md:3890`, `app/docs/CORTES.md:4883`, `CLAUDE.md:214`.

**b) LEIS-UI**

- L1, L2 e L6 exigem recorte coerente entre lista, contadores e ações, com componente e aplicador comuns. Compatível com o aval. `app/docs/LEIS-UI.md:12`, `:23`, `:68`.
- A volta ao contexto deve usar o juiz existente `destino_volta`. `app/docs/CORTES.md:1021`, `app/core/respostas.py:80`.
- O X é permitido. Deve produzir a ação anunciada e, se for ícone, seguir a L10. `app/docs/LEIS-UI.md:39`, `:121`.
- Limpar normalmente apaga todos os filtros. O item (4) autoriza expressamente preservar Supervisor nas duas telas. `app/core/filtro.py:306`, `app/core/tests/test_contract_filtro_universal.py:232`.
- A aparência está autorizada nos limites escritos. L12 e L13 são respeitadas. `app/docs/LEIS-UI.md:203`, `:216`.

**c) Caminhos proibidos**

- **(8) Sim.** As três entradas chegam à mesma porta. É possível corrigir formulário, recusa e retorno em colaboradores, usando o juiz de destino existente. `app/ponto/services/diagnostico_escala.py:222`, `app/escala/services/cadastro_realidade.py:906`, `app/colaboradores/urls.py:97`.
- **(1) a (7) Sim.** Os pontos de intervenção estão em chamados, colaboradores, core e seus templates. `app/chamados/views_resolver.py:144`, `app/chamados/services/resolver_lavrado.py:122`, `app/chamados/views_cobrar.py:56`, `app/colaboradores/views_uniformes.py:45`.

**d) Sessão**

- Sim, é uma gravação na tabela de sessões existente. O aval autoriza expressamente essa única escrita nos itens (1) e (2) e no Proibido. `app/config/settings/base.py:144`, `CLAUDE.md:214`.

**e) VEZ e TETO**

- Corretos conforme o aval fornecido. Primeiro (10), depois (8), depois (1) a (7), respeitando as vagas e o comboio montado. Tetos respectivos de 15/35, 40/70 e 150/260, com 1, 1 e 2 voltas. `CLAUDE.md:214`, `:277`, `.claude/skills/raias-e-pouso/SKILL.md:44`.

**Observações**

1. O aval literal foi lido pelo anexo da mensagem. Sua presença na cópia, o hash Git e o estado do c77 estão [nao verificado].
2. Os números de produção, a contagem de pessoas do Vincular e a marcação RESPONDIDA do item (9) estão [nao verificado].
3. O cumprimento dos tetos depende do diff do construtor. [nao verificado].
4. A regra do B3 também admite liberação por opus independente em caso de ERRO-BOBO. A sessão pode reservar a liberação ao Ronald. `.claude/skills/paradas-e-avais/SKILL.md:23`.
5. Se houver alteração em JavaScript comum ou template base, observar o portão de smoke nas duas cascas. `.claude/skills/front-ui/SKILL.md:15`.

**Os três assuntos seguem.** `CLAUDE.md:214`.

## 01/01 21:16 · sessao 1a664dba36e0 · ENTRADA-LOTE66-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:2838

**Base da entrada.** O anexo foi recebido no pedido. A cópia tem o BACKLOG deslocado uma linha. O hash não pôde ser conferido [nao verificado]. As medidas abaixo são históricas, salvo indicação contrária.

**Régua comum:** menos de dez pessoas e nenhum dinheiro exportado errado levam à lista do DP. Dependência de juiz vivo leva à obra dona. Escala, vínculo, motor v2 e gravado exportado exigem aval. Teto de construção nova nesta entrada: zero voltas. `CLAUDE.md:193-195,255-283; CORTES.md:1094,1149,1208; LEIS.md:124`.

**Sondas propostas:** para cada `(m,a)` em `[(12,2026),(1,2027)]`, `J(c)=janela_fechamento(m,a,c.empresa)` e `N(P)` conta colaboradores distintos e pares distintos `(colaborador_id,dia)`. Resultados atuais [nao medido]. `app/ponto/janelas.py:66; app/colaboradores/models.py:323`.

### Conferência dos itens

- **2804 — RC2.** A acusação original perdeu parte do fundamento. RC2 é alarme negocial, corretamente separado de cron quebrado. O placar recebe o número, mas falta sua entrada na lista A5, já registrada. Em 10/11, três casos históricos foram reabertos. `app/core/services/crons_quebrados.py:16,46; app/core/management/commands/pipeline_placar.py:78,133,145; BACKLOG.md:2810; RELATO-ARQUIVO.md:47050`.
- **2805 — teste ORM.** Já existe prova de RC2 com banco no teste de varredura de cluster, com rajada de 22/10 às 18:56–19:05 e uma pendência. O contador específico de encerrados continua provado em dublê. Sem dano produtivo demonstrado. `app/ponto/tests/test_varredura_cluster_evento.py:65; app/ponto/tests/test_o169_cluster_encerrado_sem_lastro.py:388`.
- **2806 — vocabulário.** Ainda devolve `PONTO` para uma ocorrência estrutural. Certo pela L-099: `ESTRUTURA`. Três casos históricos curados; dano decorrente do rótulo [nao medido]. `app/ponto/services/cluster_espurio.py:150,232; LEIS.md:124`.
- **2809 — concorrência.** A porta relê e confere o universo sob trava, dentro do atomic. A prova específica em duas conexões continua [nao verificado]. Ocorrência produtiva [nao medido]. `app/ponto/services/cluster_espurio.py:273-304`.
- **Sonda 2804–2809:** `ids=contador_cluster_encerrado_sem_lastro()['pks']; N((h.colaborador_id,d) for h in ChamadoColaborador.objects.filter(pk__in=ids).select_related('colaborador__empresa') if (d:=dia_do_fato(h,fortes=True)) and J(h.colaborador)[0]<=d<=J(h.colaborador)[1])`. Mede o universo atual. Histórico de concorrência exige trilha adicional. `app/ponto/services/cluster_espurio.py:90; app/chamados/models.py:52; app/chamados/juizes.py:92`.
- **2815 — selo.** Ainda aceita texto contendo `1` quando o contador deveria ser exatamente 1, inclusive 10. Fixture de 27/10, relógio 28/10 09h. Dano [nao medido]. Cruza o vigia do livro. Sonda por empresa: `N((c.pk,d) for c,d,_ in contador_fio_mudo(hoje=timezone.localdate(),agora=timezone.now(),ini=i,fim=f,empresas=[e.pk])['alvos'])`, com `(i,f)=janela_fechamento(m,a,e)`. `app/chamados/tests/test_selo_emissor_fio_mudo.py:245-274; app/chamados/management/commands/disparar_perguntas_competencia.py:77; app/chamados/management/commands/vigiar_fio_morto.py:77`.
- **2825 — estado do par.** Superada em 09/11 e absorvida pela obra encerrada em 30/11. O estado é derivado pelo mesmo juiz da aplicação. Histórico: 60 respostas, 18 pessoas nas competências 09–11. Sonda: `N((p.colaborador_id,p.data_evento) for p in PerguntaDisputa.objects.filter(motivo__in=['intervalo_saida','intervalo_volta'],data_evento__isnull=False) if J(p.colaborador)[0]<=p.data_evento<=J(p.colaborador)[1] and (estado_aplicacao_pergunta(p.disputa,p) or {}).get('detalhe','').find('falta a outra metade')>=0)`. `BACKLOG.md:2823-2824; app/chamados/models.py:3044-3063; app/chamados/services/materializacao.py:983-1017`.
- **2828 A — transições.** Os números 1.177/4.323/7.716 constam do registro de 09/11; causa individual [nao verificado]. A fila atual já particiona pelo juiz. Sonda: `r=particionar();` para cada gaveta, `N((h.colaborador_id,r['dias'][h.pk]) for h in r['gavetas'][gaveta] if r['dias'][h.pk] and J(h.colaborador)[0]<=r['dias'][h.pk]<=J(h.colaborador)[1])`. Transições históricas exigem `LogAuditoria`, ações `nascimento_chamado`/`estado_chamado`. `BACKLOG.md:2827; app/chamados/services/fila_por_causa.py:139-213; app/chamados/models.py:331,1324; app/core/models.py:349-370`.
- **2828 B — ABONA.** Col39, ausência #4879, 15/10, marcações em dia abonado e retenção: caso documentado como BATIDA. Horário e diferença no TXT [nao verificado]. Sonda: `N((c.colaborador_id,c.data) for c in CelulaDia.objects.filter(veredito='fato_em_ausencia').select_related('colaborador__empresa') if J(c.colaborador)[0]<=c.data<=J(c.colaborador)[1] and (u:=ausencia_cobre(c.colaborador,c.data,para='folha')) and efeito_vigente(u.tipo)==ABONA)`. Separar pela entrega da competência e conferir `DiaPago` nas rubricas. `RELATO-ARQUIVO.md:47594; app/escala/models.py:2069; app/ponto/turnos.py:2760; app/ponto/catalogo/ausencias.py:298; app/ponto/models.py:330-350; app/folha/export.py:731`.
- **2828 C — col94/col50.** Col94, 16/10, 19:01, pergunta #44764, chamado #31873: o fio antigo escondia a resposta em disputa fechada. O fio atual lê pergunta viva; situação de col50 [nao verificado]. Sonda: `N((p.colaborador_id,p.data_evento) for p in PerguntaDisputa.objects.filter(PerguntaDisputa.q_vivas(),disputa__fechada_em__isnull=False,data_evento__isnull=False) if J(p.colaborador)[0]<=p.data_evento<=J(p.colaborador)[1] and pergunta_viva(p))`. `CORTES.md:804,851; app/chamados/services/fio.py:411; app/chamados/services/vigia_fio.py:754-776`.
- **2828 D — resíduos/fantasmas.** Registro de 16+38 em 09/11. Identidade e causa [nao verificado]. Sonda atual das perguntas: `N((p.colaborador_id,p.data_evento) for p in PerguntaDisputa.objects.filter(PerguntaDisputa.q_vivas(),data_evento__isnull=False) if J(p.colaborador)[0]<=p.data_evento<=J(p.colaborador)[1] and fantasma_pela_lampada(p))`. Cruza juiz do fio; equivalência aos 54 originais [nao verificado]. `BACKLOG.md:2827; app/chamados/reconciliador.py:1421-1434`.
- **2828 E — tipo divergente.** Ainda sinaliza divergência e privilegia o marco cobrado. A HJ-092 registrou 617 perguntas distintas, 15 encaminhadas para conferência e 469 inconclusivas. Sonda ORM de candidatos: `PerguntaDisputa.objects.filter(tipo_resposta='hora',data_evento__isnull=False).exclude(resposta_colab='')`, por J e N, julgando pelo retorno de `_tipo_pelo_marco`. O histórico exato dos sinais depende dos logs ausentes, pois esse registro é em memória/log. `BACKLOG.md:815,1157; app/chamados/services/materializacao.py:540-604; app/core/observ.py:60-82`.
- **2837 — plantio sem dia.** A obra-mãe fechou. O emissor ainda descarta sem dia, com `logger.info` em um ramo. API e gêmea retiram a anomalia, triagem evita emissão; para marca retratada isso é correto. Dano por descarte indevido [nao medido]. Sonda de exposição: `N((b.colaborador_id,timezone.localtime(b.timestamp).date()) for b in Batida.objects.filter(tipo='S') if J(b.colaborador)[0]<=timezone.localtime(b.timestamp).date()<=J(b.colaborador)[1] and dia_do_turno_da_batida(b.colaborador,b) is None)`. Ocorrência descartada exata não recuperável pelo modelo. Cruzamento livro/ESMERIL em `app/api/views.py`, `app/api/views_core.py`. `BACKLOG.md:2329,2607; app/chamados/services/disputa_emissao.py:428,457; app/api/views.py:758-766; app/api/views_core.py:741-749; app/ponto/services/triagem_batida.py:747-763; app/ponto/turnos.py:3213`.
- **2839 — HTTP 400.** Curado em 30/12, 17:03. Exemplo de conferência às 08h: uma batida recusada continua guardada, com motivo e aviso ao DP. `app/static/pwa.js:176-184,213-235; BACKLOG.md:2838; RELATO.md:171,189`.
- **2839 — 5xx online.** Ainda existe: uma resposta HTTP 500 provoca aviso de erro, sem guardar a tentativa pelo ramo de resposta HTTP. Cenário de código; pessoa, dia e hora reais [nao verificado]. Saldo 11 registrado, sem construir. `app/templates/ponto/bater_ponto_v2.html:392-412; BACKLOG.md:2839`.
- **2839 — conta da batida guardada.** O saldo permanece guardado pelo corte BATIDA-SEM-REDE-A-3012-0822, 30/12 08:22; teto autorizado era uma volta somente para a recusa. Nova autorização sem prazo definido. Cruzamento aparência `app/static/pwa.js`. **Autoriza tratar os dois saldos, vínculo da conta e retenção do 5xx?** `PROMPTS.md:4668; BACKLOG.md:2838-2839`. Literal desse corte em CORTES.md [nao verificado].
- **Sonda 2839:** `N((b.colaborador_id,d) for b in Batida.objects.filter(canal='pwa',timestamp_dispositivo__isnull=False) if (d:=dia_do_turno_da_batida(b.colaborador,b)) and J(b.colaborador)[0]<=d<=J(b.colaborador)[1])`. Conta batidas sincronizadas. Recusas e perdas locais não têm consulta ORM exata; mínimo: contagem agregada das filas nos aparelhos. `app/ponto/models.py:51-56,79-84; app/static/pwa.js:125-145`.
- **2843 A/B/C — troca simples.** Porta B já faz edição e troca; C virou lista de 16 casos SOLO, sem escrita, em 06/11. Substituto precisa ser informado pelo admin. A sonda atual é `N((u.colaborador_id,u.data) for u in Ausencia.objects.filter(tipo='troca_de_plantao') if J(u.colaborador)[0]<=u.data<=J(u.colaborador)[1])`. Identificação automática dos SOLO [nao verificado]. `app/ponto/portas/celula.py:696-795,869-971; BACKLOG.md:1462,2842; PROMPTS.md:1907`.
- **2843 — dia convocado.** Tela já existe. Ainda erra o leitor: col945, 02/11, feriado sem falta; com convocação deveria cobrar falta. Hora/minutos [nao verificado]. Pagamento por ciclo já existe. Em 19/12, comp11 8 pessoas/13 dias, comp12 2/2: lista ao DP. Sonda: `N((c.colaborador_id,c.data) for c in CelulaDia.objects.filter(origem='editada',trabalha=True) if J(c.colaborador)[0]<=c.data<=J(c.colaborador)[1] and (ec:=vinculo_do_dia_carregado(c.colaborador_id,c.data)) and ec.feriado_vira_folga(c.data) and fatos_do_dia(c.colaborador,c.data)['faixa']=='feriado')`. Posto fechado mantém veto próprio. Cruza aparência `_calendario_grade.html` e livro `ponto/views.py`. `app/ponto/views.py:3733-3788; app/ponto/precedencia.py:429-492; app/ponto/management/commands/detectar_ausencias.py:623-637; BACKLOG.md:2234; RELATO-ARQUIVO.md:44571; LEIS.md:120`. Corte de desenho 19/11, `PROMPTS.md:2621,2624,2627`; literal em CORTES.md [nao verificado].
- **2844 — geradas em feriado.** Fechada 18/12. Comp09 exportada: 19 dias, 18 em 07/09 e um em 08/09. Feriado vence na célula gerada conforme regra. Sonda anterior com `origem='gerada'`. `BACKLOG.md:2843; app/ponto/precedencia.py:429-445; CORTES.md:1094`.
- **2845 — chave sem tela.** Absorvida e arquivada 18/12 pela FERIADO-POR-POSTO. A porta propaga marca aos vínculos elegíveis. Sonda por dia `d` da competência: `N((ec.colaborador_id,d) for ec in vinculos_que_seguem_a_marca(hoje=d) if ec.pk in vinculos_divergentes_da_marca_do_posto(hoje=d)['pks'])`. Toca vínculo se corrigir cadastro, exige !. `BACKLOG.md:2844,2157; app/colaboradores/services/feriado_do_posto.py:208-242,367-371; CORTES.md:981,1094`.
- **2846.1 — guarda concorrente.** A antiga posição permanece no legado. Ato humano já confere sob trava. Nenhum caso dessa corrida [nao medido]. A O121 tem ! delimitado para o ato humano e três voltas. `app/ponto/portas/celula.py:744-781; CORTES.md:1225-1236`.
- **2846.2 — predicado repetido.** Ainda há leitores repetidos; a autoridade existente é `competencia_fechada_para_celula`. Divergência [nao medido]. Sonda 1/2: `N((c.colaborador_id,c.data) for c in CelulaDia.objects.all() if J(c.colaborador)[0]<=c.data<=J(c.colaborador)[1] and any(x<=c.data<=y for x,y,*_ in _competencias_exportadas(c.colaborador.empresa_id,c.colaborador_id)))`, mede exposição à guarda. Cruza O121 e registro de juízes. `app/folha/export.py:772-803; app/ponto/management/commands/gerar_celulas.py:137-190; CORTES.md:1230`.
- **2846.3 — empresa antiga.** A guarda relê empresa, agrupamento anterior conserva risco. Sonda de divergência atual: `N((p.colaborador_id,p.data) for p in DiaPago.objects.filter(mes=m,ano=a,tipo='dia',versao='motor') if competencia_do_fato(p.colaborador,p.data)!=(m,a))`. Causa histórica [nao verificado]. `app/ponto/portas/celula.py:670-674,1629-1640; app/ponto/services/fechamento.py:2015-2021; app/ponto/models.py:319-329`.
- **2846.4 — ausência de vários dias.** Continua usando o dia inicial da carta. Faltam caso e regra de intervalo. Sonda: `N((u.colaborador_id,u.data) for u in Ausencia.objects.filter(tipo='troca_de_plantao',data_fim__gt=F('data')) if J(u.colaborador)[0]<=u.data<=J(u.colaborador)[1])`. `app/ponto/portas/celula.py:871-876,951-966; app/ponto/models.py:757-762`.
- **2846.5/6/9 — leis, rollback, seletor.** L-052/L-113 ainda omitem editar_dia. Marcação e troca estão no atomic, rabo adiado. Prova da marca específica [nao verificado]. Seletor já lê ações distintas do banco. Sonda de atos: `N((c.colaborador_id,c.data) for c in CelulaDia.objects.filter(pk__in=LogAuditoria.objects.filter(acao='editar_dia',modelo='CelulaDia').values('objeto_id')) if J(c.colaborador)[0]<=c.data<=J(c.colaborador)[1])`. Dano documental/teste [nao medido]. `LEIS.md:95,160; app/ponto/portas/celula.py:826-864,927-977; app/core/views.py:754-759; app/core/models.py:349-370`.
- **2846.7 — reversão.** Ainda não marca órfãs; a fila lê o juiz da reescrita. Três reversões/7.549 regenerações em 17/12, sem dano dessa classe demonstrado. Sonda: `fila_de_orfas()` fornece `colaborador_id,data_turno`; aplicar J e N, separar ausência da chave `orfa_regeneracao` no `ChamadoColaborador.contexto_json`. `app/ponto/portas/celula.py:1589-1622; app/escala/services/regeneracao.py:158-195; BACKLOG.md:1144`.
- **2846.8 — renovar contexto.** Continua sem trava própria. Sonda da exposição: `DisputaSupervisao.objects.filter(contexto__has_key='ultimo_alerta_diario')`, N pelo colaborador e data ISO do último alerta, dentro de J. Perda/duplicação passada [nao medido]. `app/chamados/models.py:1987-2005,2627-2641; app/chamados/management/commands/alertar_disputas_pendentes.py:48`.
- **2846.10 — folga trabalhada.** Continua fora dos status da decisão. A dona encerrou em 24/12 após uma volta, 13 pessoas/18 dias ao DP. Sonda: `N((c.pk,d['data']) for c in Colaborador.objects.all() for d in contexto_calendario(c,{'modo':'competencia','mes':str(m),'ano':str(a)},agora=timezone.now())['dias'] if d['status']=='folga_trabalhada')`. Cruza aparência de colaboradores. `app/colaboradores/services/calendario.py:98-109,404-429; BACKLOG.md:1170`.
- **2847 — permuta e desfazer.** No ar em 24/12. Clique real col99/60, 23 e 26/12, [nao verificado]. Fixture: 23/12, 06:55, 11:02, 12:02, 18:57; quatro cartas, duas fotos, FT e HE100 zeradas após troca. Descanso de 10h59 recusa, 11h aceita. Sonda: `N((c.colaborador_id,c.data) for c in CartaPermuta.objects.filter(status='aprovada') if J(c.colaborador)[0]<=c.data<=J(c.colaborador)[1] and permuta_viva_do_dia(c.colaborador_id,c.data))`. `app/ponto/tests/test_o10d_troca_na_tela.py:178-225,265-283; app/ponto/models.py:930-957; app/ponto/portas/celula.py:1247-1487; CORTES.md:1920-1932`.
- **2847 — saldo fatia 3.** F2, nome ausente na carta, ainda visível no template. F3/F4/F11/F12, textos; F5/F6/F13, conexões/travas; foto da carta: detalhes individuais [nao verificado]. Medida por classe [nao medido], usar a sonda das permutas como universo. O corte de 24/12 autorizou duas voltas da fatia 2, exceções até 26/12 18:58, sem motor, migration ou API do app. **Autoriza a fatia 3 após medir seus itens?** `app/templates/ponto/partials/_troca_de_plantao.html:39-44; BACKLOG.md:2846; CORTES.md:1920-1932`.
- **2848 — férias concorrentes.** Fechada 24/12. Ordem comum das travas comprovada nos testes de duas conexões: férias antes, recusa com zero cartas; troca antes, férias seguem depois. Sonda de exposição: pares da permuta viva com `ausencia_cobre(c.colaborador,c.data,para='folha')` de tipo `ferias`. Corrida histórica [nao verificado]. `app/ponto/services/ausencia.py:1641-1668; app/ponto/portas/celula.py:1086-1097; app/ponto/tests/test_o10d_troca_duas_conexoes.py:146-159; CORTES.md:1929`.

### Fecho — decisão por item

| Linha anexo | Item | Saída | Motivo | Prova |
|---:|---|---|---|---|
| 2804 | RC2 | JA FAZ | Alarme distinto de cron quebrado | `app/core/services/crons_quebrados.py:46` |
| 2805 | ORM | FECHAR | Prova parcial existente, dano ausente de medida | `app/ponto/tests/test_varredura_cluster_evento.py:65` |
| 2806 | Dono | FECHAR | Rótulo incorreto sem dano medido | `app/ponto/services/cluster_espurio.py:150` |
| 2809 | Corrida | FECHAR | Guarda existe, ocorrência sem prova | `app/ponto/services/cluster_espurio.py:273` |
| 2815 | Substring | FECHAR | Fragilidade exclusiva da prova | `app/chamados/tests/test_selo_emissor_fio_mudo.py:272` |
| 2825 | Estado | JA FAZ | Derivado pela autoridade existente | `BACKLOG.md:2824` |
| 2828 | A | FECHAR | Universo histórico sem defeito identificado | `BACKLOG.md:2827` |
| 2828 | B | LISTA AO DP | Retenção de batida em ausência | `RELATO-ARQUIVO.md:47594` |
| 2828 | C | JA FAZ | Fio já mostra pergunta viva | `app/chamados/services/fio.py:411` |
| 2828 | D | FECHAR | Causas históricas sem prova atual | `BACKLOG.md:2827` |
| 2828 | E | LISTA AO DP | Precedência decidida, conferência do dado | `BACKLOG.md:815` |
| 2837 | Emissão | FECHAR | Mãe fechada, descarte danoso sem prova | `BACKLOG.md:2329` |
| 2839 | HTTP 400 | JA FAZ | Recusa mantida com aviso | `app/static/pwa.js:182` |
| 2839 | HTTP 5xx | ESPERA PALAVRA | Saldo registrado, sem construção autorizada | `BACKLOG.md:2839` |
| 2839 | Conta | ESPERA PALAVRA | Ronald guardou expressamente | `PROMPTS.md:4668` |
| 2843 | A/B | JA FAZ | Porta única existente | `app/ponto/portas/celula.py:696` |
| 2843 | C | LISTA AO DP | Complementar substituto dos casos SOLO | `PROMPTS.md:1907` |
| 2843 | Convocação | LISTA AO DP | Dois afetados na competência 12 | `BACKLOG.md:2234` |
| 2844 | Geradas | FECHAR | Registro arquivado | `BACKLOG.md:2843` |
| 2845 | Chave | FECHAR | Absorvida pela FERIADO-POR-POSTO | `BACKLOG.md:2844` |
| 2846 | 1 | FECHAR | Ato humano protegido, corrida sem medida | `app/ponto/portas/celula.py:763` |
| 2846 | 2 | FECHAR | Autoridade existente, divergência sem prova | `app/folha/export.py:772` |
| 2846 | 3 | FECHAR | Agrupamento residual sem dano medido | `app/ponto/portas/celula.py:1629` |
| 2846 | 4 | FECHAR | Sem caso de intervalo demonstrado | `app/ponto/portas/celula.py:956` |
| 2846 | 5 | FECHAR | Referência documental incompleta | `LEIS.md:95` |
| 2846 | 6 | JA FAZ | Marca e troca no atomic | `app/ponto/portas/celula.py:826` |
| 2846 | 7 | FECHAR | Fila existente identifica órfãs | `app/escala/services/regeneracao.py:177` |
| 2846 | 8 | FECHAR | Perda de contexto sem prova | `app/chamados/models.py:2627` |
| 2846 | 9 | JA FAZ | Seletor lê ações gravadas | `app/core/views.py:754` |
| 2846 | 10 | LISTA AO DP | Obra dona encerrou pelo teto | `BACKLOG.md:1170` |
| 2847 | Ida/desfazer | JA FAZ | Porta e tela pousadas | `CORTES.md:1920` |
| 2847 | F2 | ESPERA PALAVRA | Nome da contraparte na gaveta | `BACKLOG.md:2846` |
| 2847 | F3/F4/F11/F12 | ESPERA PALAVRA | Textos reservados à fatia 3 | `BACKLOG.md:2846` |
| 2847 | F5/F6/F13 | ESPERA PALAVRA | Provas e travas reservadas | `BACKLOG.md:2846` |
| 2847 | Foto | ESPERA PALAVRA | Saldo da mesma gaveta | `BACKLOG.md:2846` |
| 2848 | Férias | FECHAR | Trava e testes existentes | `app/ponto/tests/test_o10d_troca_duas_conexoes.py:146` |

**Nenhuma obra independente abre.** Restam as decisões do Ronald e as listas já previstas. Nenhum pedido de construtor cabe nesta entrada, pela medida disponível e pelos cortes vigentes. `CLAUDE.md:255-283; BACKLOG.md:2839,2846`.

## 01/01 21:15 · sessao bf952220e727 · O280 · construtor · origem=Code

RESUMO: achado | proximo: sessão conferir RED, mutantes e D-12 | onde: app/ponto/calculador/ajustes_semanais.py:119

## Entrega

Aplicado integralmente o x_4. Os seis hashes de arquivo resultantes coincidem com os identificadores do patch fornecido. HEAD permanece em `31d15ffa114f84235bd050e89ce1f7c9eb7b171d`.

Contagem obtida por `git diff --numstat HEAD`.

| Arquivo | Linhas acrescentadas |
|---|---:|
| ajustes_semanais.py | 63 |
| cadastro.py | 4 |
| diff_calculador.py | 8 |
| **Produto** | **75/75** |
| test_v3_ajustes_semanais.py | 61 |
| test_v3_cadastro_por_dia.py | 3 |
| test_s5b_porta_unica.py | 2 |
| **Teste** | **66/66** | [nao verificado]

`git diff --check HEAD` limpo. Sintaxe dos seis arquivos conferida por AST. Funções novas de teste com 15, 10 e 9 linhas (`test_v3_ajustes_semanais.py:199,214,224`). [nao verificado]

Suíte, execução dos RED e placar dos 28 mutantes [nao verificado]. [nao verificado]

## Conferência das decisões

| Decisão | Leitura |
|---|---|
| D-1 | Cumpre. Nove campos, resposta por semana, competência e ordem herdadas. `ajustes_semanais.py:16,129,161` |
| D-2 | Cumpre. Cadastro do domingo seleciona a conta. Ausência de parâmetro produz dúvida com causa. `ajustes_semanais.py:137,140,145` |
| D-3 | Cumpre. Divisor seis para dois repousos. `ajustes_semanais.py:149,155` |
| D-4 | Cura o bloqueio anterior. Folga reconhecida no feriado permanece repouso. Edição ambígua produz `None`, com causa quando há extras. `cadastro.py:69`, `ajustes_semanais.py:152-155` |
| D-5 | Cumpre nos gabaritos simples. Cotas de folga e feriado excluídas. Composição das pendências tem os limites já destinados à fatia 11. `ajustes_semanais.py:116-144` |
| D-6 | Cumpre. Uma perda semanal por falta decidida, com reflexo zero. `ajustes_semanais.py:135-147` |
| D-7 | Cumpre. A dúvida conserva a base conhecida. Falta decidida tem precedência. `ajustes_semanais.py:141-147` |
| D-8 | Cumpre a exclusão. Ciclo misto tem causa própria. Mistura de SDF com escala semanal permanece com causa genérica. `ajustes_semanais.py:19-24,132-134` |
| D-9 | Cumpre nos gabaritos do horista conservado. `ajustes_semanais.py:156-160` |
| D-10 | Cumpre no gabarito de semana vazia. `test_v3_ajustes_semanais.py:210` |
| D-11 | Cumpre por leitura. Uma linha adicional por semana, identificada pelo ID. Porta incluída no selo. `diff_calculador.py:114-117`, `test_s5b_porta_unica.py:68,98` |
| D-12 | **Parcial.** A troca ainda contém comparações diretas de minutos. `ajustes_semanais.py:119,141,144` |

### Discordância com o x_4

D-12 continua parcialmente descumprida nos trechos literais abaixo.

- `if espera and n.nao_decide.keys()` — teste direto de minuto, em `ajustes_semanais.py:119`. [nao verificado]
- `max(0,(s.autorizada or 0)-propria)` — comparação de saldo com zero, em `ajustes_semanais.py:141`.
- `max(0,(s.autorizada or 0)+(s.pendente or 0)-propria-semanal,espera-semanal)` — comparação de saldos com zero, em `ajustes_semanais.py:144`.

A regra de `sobra` está em `pontualidade.py:73`. A troca foi preservada literalmente, conforme solicitado.

## RED-CERTO

Os motivos abaixo foram conferidos estaticamente. A sessão precisa certificar o vermelho e a morte dos mutantes.

**Vermelho na BASE**

- Os três RED semanais encontram primeiro a ausência do campo `repouso` exigido na preparação do cenário (`test_v3_ajustes_semanais.py:47`). A ausência da resposta semanal também impede `confere` de receber sua única resposta (`:195-197`).
- O teste cadastral encontra a ausência de `a.repouso` (`test_v3_cadastro_por_dia.py:122`). [nao verificado]
- O selo da porta encontra a ausência da chamada esperada no comando (`test_s5b_porta_unica.py:68,85`).
- O teste de apelidos por AST é estrutural e pode passar isoladamente na BASE, pois constrói sua própria expressão sintética (`test_s5b_porta_unica.py:98-100`). [nao verificado]

**Mutantes das regras**

| Caso | Gabarito | Mutante a plantar |
|---|---|---|
| Origem, norma nova | 120/6 = 20 | Trocar divisor 6 por 5. `ajustes_semanais.py:149` |
| Origem, conta antiga | 120×2/5 = 48 | Fixar divisor em 6. `ajustes_semanais.py:153` |
| Feriado editado | Reflexo nulo, causa escrita | Substituir `None` por `False` no ramo da edição. `cadastro.py:69` |
| Falta e suspensão | Perdido, reflexo zero | Retirar a condição `True in faltas.values()`. `ajustes_semanais.py:146` |
| Falta junto de turno aberto | Perdido | Dar precedência à dúvida. `ajustes_semanais.py:146` |
| Abono | Conservado | Incluir dia abonado no divisor. `ajustes_semanais.py:151` |
| Sumiço e turno aberto | Base conhecida, reflexo nulo | Retirar `None in faltas.values()` da dúvida. `ajustes_semanais.py:145` |
| Atraso e folga trabalhada | Conservado, base 120 | Incluir cota de folga na base. `ajustes_semanais.py:118` |
| F12 | 150/5×2 = 60 | Retirar o filtro de origem da cota. `ajustes_semanais.py:118` |
| Extra diária e semanal | 180/6 = 30 | Trocar `base = decidida+semanal` por `base = decidida`. `ajustes_semanais.py:142` |
| Extra pendente | Base zero, pendência 20 | Somar espera à base. `ajustes_semanais.py:142` |
| SDF e 12x36 | Campos nulos, causa própria | Retirar a exclusão de `_fora_da_semana`. `ajustes_semanais.py:132` |
| Horista | 400 e 420 | Trocar a conta por `s.trabalho/6`. `ajustes_semanais.py:158` |
| Ordem dos dias | Resposta idêntica | Formar as faltas pela ordem de inserção de `lavrados`. `ajustes_semanais.py:135` |
| Porta única | Chamada exclusiva do DIFF | Retirar a chamada do comando. `diff_calculador.py:116` |

B13–B15 exercitam as respectivas regras usando 120 minutos conhecidos. Os gabaritos literais com 60 minutos de B14 e B15 não constam desta troca (`test_v3_ajustes_semanais.py:205-211`).

## Casos ainda sem prova específica

Mutantes adicionais sugeridos, sem alteração do x_4.

| Caso | Trecho literal → mutação |
|---|---|
| Mudança de repousos durante a semana | `cs[-1]` → `cs[0]`. `ajustes_semanais.py:137` |
| Ordem de várias semanas | `for s in semanas:` → `for s in reversed(semanas):`. `ajustes_semanais.py:129` |
| Competência de várias semanas | `*s[:3]` → `*s[:2],(1,2027)`. `ajustes_semanais.py:161` |
| Entrega efetiva da lavratura | `descanso_e_reflexo(semanas,cadastro,noturno,lavrados)` → `descanso_e_reflexo(semanas,cadastro,noturno,{})`. O teste recompõe os fatos em `test_v3_ajustes_semanais.py:51-52`. | [nao verificado]
| Feriado editado sem extra | `if None in vezes and sobra(max(base,espera)):` → `if None in vezes:`. `ajustes_semanais.py:154` |
| Perda na fórmula antiga | `if True in faltas.values()` → `if True in faltas.values() and repousos == 2`. `ajustes_semanais.py:146` |
| Desligamento, férias e afastamento | Retirar `d in lavrados` do filtro de repousos. `ajustes_semanais.py:152`. Cobertura específica desses cenários [nao verificado]. |

Permanece também a dúvida sobre o valor publicado para horista com descanso perdido, pois `horista` recebe `None` e sua conta só ocorre quando o descanso é conservado (`ajustes_semanais.py:147-158`). [nao verificado]

## Limites

- **Except novos:** 0.
- **Fallback de erro novo:** 0. Há valores substitutivos aritméticos explícitos em `ajustes_semanais.py:118,141,144,153`.
- Os problemas de composição das extras destinados à fatia 11 permanecem conforme o brief (`ajustes_semanais.py:118-144`).
- Certificação final pelo Code e pelo opus [nao verificado].

**PERGUNTAS DE LEI: 0**

## 01/01 21:13 · sessao a464893ca0f2 · - · - · origem=Ronald (tmux)

O10-B-FILA, anexo 2846, corresponde a `app/docs/BACKLOG.md:2845`.

| Item | Saída | Prova |
|---|---|---|
| Guarda antes do atomic | FECHAR | Legado vulnerável; ato humano já confere sob trava. `app/ponto/portas/celula.py:744-781` |
| Predicado exportada repetido | FECHAR | Autoridade única existente; divergência não demonstrada. `app/folha/export.py:772-803` |
| Empresa da instância | FECHAR | Recálculo serializado relê empresa; agrupamento anterior conserva risco. `app/ponto/portas/celula.py:1629-1640` |
| Carta com data_fim | FECHAR | Usa data inicial; regra de intervalo [nao verificado]. `app/ponto/portas/celula.py:956-966` |
| L-052/L-113 | FECHAR | Referência documental incompleta, sem dano demonstrado. `app/docs/LEIS.md:95,160` |
| Concorrência e rollback | JA FAZ | Atomic, marca e rabo adiado; teste específico da marca [nao verificado]. `app/ponto/portas/celula.py:826-864,927-977` |
| Reversão sem marcar órfãs | FECHAR | Juiz e fila enxergam reescrita; dano [nao verificado]. `app/escala/services/regeneracao.py:177-195` |
| Renovar contexto sem lock | FECHAR | Risco permanece; perda em produção [nao verificado]. `app/chamados/models.py:2627-2641` |
| Seletor de ações | JA FAZ | Usa valores efetivamente gravados. `app/core/views.py:754-759` |
| Folga trabalhada | LISTA AO DP | 18 dias, 13 pessoas, encerrada em 24/12 após uma volta. `app/docs/BACKLOG.md:1170` |

Sondas encaminhadas ao agente principal. Nenhuma obra independente demonstrada. A O121 disciplina atos humanos, com teto de três voltas e autorização individual delimitada, `app/docs/CORTES.md:1225-1236`. Para permuta, a recusa em competência lavrada permanece expressa, `app/docs/CORTES.md:1925,1932`.

## 01/01 21:12 · sessao 78f30c55468e · - · - · origem=Ronald (tmux)

- 2843 C — **LISTA AO DP**. Os 16 lançamentos SOLO exigem o substituto informado pelo admin; nenhuma escrita automática. A porta existe e a tela de convocação também. `app/docs/PROMPTS.md:1907`, `app/ponto/views.py:3778`.
- 2843 convocação — **LISTA AO DP**. O juiz ainda pode suprimir um feriado convocado. Medida de 19/12: competência 11, 8 pessoas/13 dias; competência 12, 2/2. `app/ponto/precedencia.py:444-445`, `app/docs/BACKLOG.md:2234`. O posto fechado também conserva veto. `app/ponto/management/commands/detectar_ausencias.py:623-637`.
- 2844 — **FECHAR**. Registro arquivado, 19 dias gerados na competência 09, nenhum erro demonstrado para essa classe. `app/docs/BACKLOG.md:2843`.
- 2845 — **FECHAR**. Absorvida pela FERIADO-POR-POSTO. A porta propaga a marca aos vínculos pertinentes. `app/docs/BACKLOG.md:2844`, `app/colaboradores/services/feriado_do_posto.py:208-242,367-371`.
- 2847 — **JA FAZ** para ida e desfazer. **ESPERA PALAVRA** para o saldo da fatia 3. O aval da fatia 2 limitou a duas voltas e proibiu motor, migration e API do app. `app/docs/CORTES.md:1920-1932`. Pergunta: Autoriza a fatia 3 da O10-D?
- 2848 — **FECHAR**. A materialização de férias usa a mesma ordem de travas da permuta. Dois testes em conexões distintas registram os resultados esperados. `app/ponto/services/ausencia.py:1650`, `app/ponto/portas/celula.py:1086-1097`, `app/ponto/tests/test_o10d_troca_duas_conexoes.py:146-159`.

Consultas propostas e referências complementares enviadas ao agente principal. Nenhuma nova obra abre por estes itens. `CLAUDE.md:263-283`.

## 01/01 21:12 · sessao afffe512698f · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: mesma classe, foco ainda falha | proximo: B, separar o foco e subir cor e nome | onde: CLAUDE.md:167-168

**1. Mesma classe? SIM.**

- Primeira leitura: “Fechar diretamente a gaveta do posto pelo X [...] perde o foco”. `x_1_primeira_leitura.md:7`.
- Segunda leitura: “O ouvinte do posto não devolve o foco e o genérico ainda não tem painel para devolvê-lo”. `x_2_segunda_leitura.md:5`.
- A contagem caiu de três bloqueios para um, mas a classe permaneceu. Dispara o laço. `CLAUDE.md:222-226`.

**2. Antes e depois**

A cópia veio sem metadados Git. `git show HEAD~1` falhou. A base foi reconstituída pelo patch fornecido, cuja correspondência com HEAD~1 é [nao verificado].

- Antes, fechar diretamente o posto perdia o foco depois de usar um controle interno. O genérico só devolvia o foco quando encontrava uma ficha ou painel de ausência. `app/templates/core/_drawer_generico.html:107-112,215-218`.
- Antes, fechar a ficha ainda carregando também perdia o foco. O conteúdo anterior já tinha sido substituído por “Carregando...”. `app/templates/core/_drawer_generico.html:29,101-112`.
- Com a peça, o fechamento direto funciona. No fechamento da ficha ainda carregando, o contador chega a N+2 e nenhuma das duas rotinas devolve o foco. `app/templates/colaboradores/partials/_gaveta_posto_script.html:36,289`.
- Nos caminhos examinados, a peça melhora o fechamento direto e conserva o defeito anterior no fechamento antecipado da ficha. Outras regressões [nao verificado].

**3. Quanto afeta**

- Quem navega pelo teclado perde a posição na lista. Pode reencontrar o posto pela busca e pelo botão do nome. `app/templates/colaboradores/postos.html:44`, `app/templates/colaboradores/partials/_postos_tabela.html:17`.
- Impacto do foco sobre cálculo e gravação: zero pelo recorte do código. Quantidade de usuários atingidos [nao verificado]. `app/templates/colaboradores/partials/_gaveta_posto_script.html:28-32,269-275,289`.
- A cor tem impacto informado de 7 dias de 6 pessoas em janeiro e 78 dias de 47 pessoas em dezembro. `x_3_contrato.md:9`.
- Consulta proposta, sem executar: `awk '/ GET \/colaboradores\/postos\/[0-9]+\/painel\/ -> 200 /{n[$1]++} END{for(d in n) print d,n[d]}' /app/logs/access-{ui,core}.log*`
- Mede requisições por dia. Aberturas exatas são [nao verificado], pois a rota também atende atualizações internas. `app/gunicorn.conf.py:48-49,98`, `app/gunicorn.core.conf.py:90`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:190`.

**4. DECIDIDO PELA LEI: B | contestável**

- A não cabe. O princípio bloqueia também bug provado no caminho da fatia, e T-5 promete o retorno do foco. A dispensa especial do aval refere-se à gaveta da Ausência. `CLAUDE.md:167-168`, `x_3_contrato.md:46`, `app/docs/CORTES.md:4935-4936`.
- Encerrada a volta, cabe reduzir o escopo. O impacto limitado do foco reforça a redução. `CLAUDE.md:250-253,277-281`.
- C é desnecessária porque as curas são separáveis. O aval manda preservar a parte independente e emitir aviso. `app/docs/CORTES.md:4938`.
- Restaurar as três alterações de foco em `app/templates/colaboradores/partials/_gaveta_posto_script.html:28-32,269-275,289`.
- Retirar as novas verificações de foco em `app/colaboradores/tests/test_gaveta_da_ficha.py:92-100`, preservando a conferência anterior da linha 91.
- A cor e os dez escapes de nome são independentes dessas alterações. `app/templates/colaboradores/partials/_calendario_grade.html:110`, `app/templates/ponto/espelho.html:206`, `app/templates/colaboradores/editar.html:234`, `app/colaboradores/tests/test_gaveta_da_ficha.py:105-116`.

**5. Prova que fica**

- Permanecem t1, t7 a t11 e t13. Saem t2 a t6 e t12, exclusivos da cura retirada. `x_6_placar.txt:8-21`.
- Os oito grupos `cura_*` são prova histórica aproveitável. O resultado na árvore reduzida é [nao verificado]. O aval exige nova prova, leitura e suíte nessa árvore. `app/docs/CORTES.md:4938`.

## 01/01 21:11 · sessao 84f6eac1809d · - · - · origem=Ronald (tmux)

- **2804 — JA FAZ**, exclui corretamente RC2 das mortes. O placar contabiliza RC2 como ALARME, porém ainda não inclui na lista A5, saldo registrado separadamente. `app/core/services/crons_quebrados.py:16,46`, `app/core/management/commands/pipeline_placar.py:78-82,133-149`, `app/docs/BACKLOG.md:2810`.
- **2805 — FECHAR**, há teste ORM que exige RC2 com pendência deixada pelo evento. O teste específico de encerrados permanece em dublê. `app/ponto/tests/test_varredura_cluster_evento.py:65-85`, `app/ponto/tests/test_o169_cluster_encerrado_sem_lastro.py:388-396`.
- **2806 — FECHAR**, rótulo ainda PONTO, deveria ESTRUTURA pela L-099. Dano do rótulo [nao medido]. `app/ponto/services/cluster_espurio.py:150,232`, `app/docs/LEIS.md:124`.
- **2809 — FECHAR**, o serviço relê sob trava, verifica a permanência no universo e grava trilha na mesma transação. Prova concorrente [nao verificado]. `app/ponto/services/cluster_espurio.py:273-304`.
- **2815 — FECHAR**, fragilidade de teste persiste, `assertIn` aceita 10 quando espera 1. Dano produtivo [nao medido]. A alteração de produção cruzaria o leitor do livro `vigiar_fio_morto.py`. `app/chamados/tests/test_selo_emissor_fio_mudo.py:245-274`, `app/chamados/management/commands/vigiar_fio_morto.py:77,209`.

Nenhuma abertura proposta, teto zero voltas pela ausência de dano medido. `CLAUDE.md:263-283`. Consultas e referências adicionais enviadas ao agente principal.

## 01/01 21:09 · sessao 87df84c9a5c8 · AEJ-GERADOR · verificador · origem=Code

RESUMO: verde | onde: app/ponto/models.py:120 e bin/deploy.sh:295

1. **Separação.** O modelo e a migration conferem com x_1. As portas e o escritor ficaram em x_2. Identidade com a árvore aprovada por hash [nao verificado].
2. **Prova a quente.** Sim. O programa executa `django.setup()`, verifica os três módulos ausentes da memória e somente depois troca os arquivos. Os dois passos passam nas duas cascas (x_5:10-17, x_4:2-8).
3. **Convivência por uma semana.**
   - Censo: a classe não contém escritas e migrations ficam fora da varredura (app/ponto/models.py:120-138, app/core/censo_escritas.py:78-85).
   - Mapa: o teste exige que as portas declaradas existam. Modelo sem escritor declarado não o derruba (app/core/tests/test_censo_escritas.py:325-359).
   - Migration: 0084 depende da 0083. A proteção contra TRUNCATE é dispensada na régua (app/ponto/migrations/0084_livro_da_marcacao.py:5-12, app/config/settings/ci.py:41).
   - Sombra: nenhum campo novo casa com o padrão de colunas pessoais (bin/sombra_regras_pessoais.py:194-197, app/ponto/models.py:121-128).
   - Folha: a autoridade de apuração continua lendo `Batida` (app/ponto/turnos.py:3126-3158).
4. **Ordem.** Migração na linha 295, HUP na 338. A tabela é independente, sem chave estrangeira nem alteração de tabela existente (app/ponto/migrations/0084_livro_da_marcacao.py:14-46).
5. **Volta.** A batida continua funcionando mesmo se as portas nunca subirem. Seu escritor permanece independente do livro (app/ponto/registro_batida.py:171-230). Reversão executada [nao verificado].
6. **Processo aquecido.** Sim, desde que recarregado após o primeiro passo. O import tardio encontra `ToqueMarcacao` já carregado (app/ponto/utils_turno_orfao.py:46, app/ponto/models.py:120, x_4:4).
7. **Mensagem x_6.**
   - Dois passos e tabela protegida: verdade (app/ponto/migrations/0084_livro_da_marcacao.py:40-46).
   - Batida igual e risco da junção única: coerentes com a prova (x_4:2-8).
   - Caso de origem: confirmado para os imports (x_5:10-17).
   - LEI-AKITA: padrão cadastrado (app/docs/GLOSSARIO.md:11).

**Fila.**
- O RED `test_livro_da_marcacao.py` anunciado em x_6 não aparece nos dois patches fornecidos. Inclusão no próximo comboio [nao verificado].
- A contagem futura pode acusar falta de toques durante os dias entre os passos, pois usa a data da migration como início (app/ponto/livro_marcacao.py:65-79, anexo x_2).
- O deploy dispensa a confirmação dos workers quando não consegue listar seus PIDs (bin/deploy.sh:341). Recarga integral em produção [nao verificado].

Suíte completa, selos executados e banco de produção [nao verificado]. [nao verificado]

## 01/01 21:09 · sessao 20efb72dbd62 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: corrigir retorno do foco durante carregamento da ficha | onde: app/templates/core/_drawer_generico.html:29

**Bloqueio**

- Abra o posto, abra a ficha e feche pelo X antes de ela carregar. A abertura do posto vale N e o fechamento da ficha vale N+2. O ouvinte do posto não devolve o foco e o genérico ainda não tem painel para devolvê-lo. O mesmo acontece se a ficha falhar ao carregar. `app/templates/colaboradores/partials/_gaveta_posto_script.html:289`, `app/templates/core/_drawer_generico.html:29,62,101,109`.

**Conferência**

- A condição do contador funciona no fechamento direto do posto e na troca entre postos. Uma abertura posterior invalida o contador anterior. `app/templates/colaboradores/partials/_gaveta_posto_script.html:26-36,289`.
- Esc, fundo e X chamam `fecharDrawer()`. Os retornos explícitos usam `preventScroll`. Rolagem efetiva [nao verificado]. `app/templates/core/_drawer_generico.html:3,7,110,120`.
- A cor chega ao calendário do perfil, ficha, diagnóstico, relatório de furos e Espelho. `app/colaboradores/services/calendario.py:997`, `app/colaboradores/services/drawer.py:142`, `app/relatorios/furos.py:184`, `app/ponto/services/espelho.py:336`.
- Todas as cores não vazias do juiz têm seis dígitos hexadecimais. Os sufixos `66` e `1a` são válidos. O fallback laranja existe e o roxo das demais ausências foi preservado. `app/ponto/services/dia_decidido.py:46-59`, `app/templates/colaboradores/partials/_calendario_grade.html:110`, `app/templates/ponto/espelho.html:206`.
- `refazerTabela` preserva o botão, atualiza seu nome e substitui o selo sem duplicá-lo. Células sem botão seguem pela substituição integral. A linha vazia não tem `data-posto`. `app/templates/colaboradores/partials/_gaveta_posto_script.html:266-275`, `app/templates/colaboradores/partials/_postos_tabela.html:37`.
- Na varredura, não encontrei outro nome, razão social ou título cru em comandos examinados. `escapejs` e `textContent` preservam o apóstrofo. Cobertura universal [nao verificado]. `app/templates/colaboradores/editar.html:234`, `app/templates/core/_dialogo.html:190,248`.
- Conferências antigas preservadas pelo patch. Nenhuma alteração de gravação ou consulta ao banco identificada. `x_1_peca.patch` (anexo), `app/colaboradores/tests/test_gaveta_da_ficha.py:91-100`.
- Os oito grupos de cura passaram, com uma prova pulada. Todos os 13 defeitos plantados foram pegos. `x_5_placar.txt:1-21` (anexo).
- Teto cumprido pelo dado fornecido, 25/25 de produto e 39/100 de testes. `x_7_construtor.md:17-18` (anexo). Numstat independente [nao verificado]. [nao verificado]

**Fila**

1. Gestão de campo abre sem linha e perde o retorno direto do foco. Fica na fila conforme o recorte dado. `app/templates/core/partials/_supervisores_script.html:469`.
2. Contraste insuficiente para texto pequeno. Cinza 2,56:1 e amarelo 2,94:1 sobre branco. O vermelho do Espelho fica em 4,12:1 sobre seu fundo. `app/ponto/services/dia_decidido.py:48-58`, `app/templates/ponto/espelho.html:206`.
3. O teste usa `aguardando`, estado que não existe nas escolhas atuais. Falta conferir a pendência real, cujo juiz pode dar amarelo no Espelho. `app/colaboradores/tests/test_chip_ausencia_duas_linhas.py:223`, `app/ponto/models.py:711-714`, `app/ponto/services/dia_decidido.py:475-481`.
4. Se o nome mudar durante a atualização, busca e ordenação podem conservar os atributos antigos. Defeito anterior à troca. `app/templates/colaboradores/partials/_gaveta_posto_script.html:269-275`, `app/static/js/hasner-table.js:194,238`.
5. Ampliar a conferência de apóstrofos para razão social, títulos e scripts. A expressão atual cobre um subconjunto dos comandos. `app/colaboradores/tests/test_gaveta_da_ficha.py:115`.

## 01/01 21:05 · sessao f77b0534648e · AEJ-GERADOR · leitura · origem=Code

RESUMO: livro pronto para receber o fiscal; confirmação do navegador sem decisão de NSR | proximo: fechar essa escolha e abrir P2A com RED | onde: app/ponto/livro_marcacao.py:25-48

## 1. JÁ FAZ?

- **Trava por chave:** existe `pg_advisory_xact_lock`, incluindo o schema na chave e funcionando mesmo sem registro anterior. Reaproveitar o desenho com aquisição sem bloqueio. app/core/services/carga_semanal.py:35-40.
- **Trava com prazo:** existe na exportação da folha, mas é de sessão e tem espera incompatível com a batida. app/folha/porta_export.py:960-1015.
- **Sequencial:** a matrícula calcula o maior número mais um, mas grava fora do `atomic` local. O contador de setores permite saltos. Nenhum serve diretamente ao NSR. app/colaboradores/models.py:429-441, app/colaboradores/services/contas_setores.py:113-149.
- **SHA-256:** existe cálculo isolado para PDF. Precedente de cadeia entre registros [nao verificado]. app/relatorios/pdf_base.py:151-178.
- **Imutabilidade:** copiar a proteção SQL e a ordem de reversão da migration do livro. app/ponto/migrations/0084_livro_da_marcacao.py:39-54.
- **Configuração por empresa:** vigência nula com leitor já existe na janela de HE e na rescisão. app/colaboradores/models.py:47,118-120, app/core/configuracao_efeito.py:225-229, app/folha/services/rescisao_veredito.py:56-57.

## 2. O ENCAIXE

As três portas chamam o livro antes das recusas de cadastro ou apuração. app/api/views_core.py:401, app/api/views.py:423, app/ponto/views.py:273-274.

**Proposta de construção**, fundamentada em x_2(2),(4),(5) [nao verificado].

- Dentro de `registra_toque`, consultar marco e CNPJ da empresa numa única consulta. Se a consulta falhar, preservar a escrita do livro.
- Marco nulo: manter a inserção atual, sem consulta fiscal, trava ou pendência.
- Marco ligado: identificar a linha efetivamente persistida. Executar o fiscal **depois do `atomic` do livro**, entre a inserção da linha 39 e o retorno da linha 40. app/ponto/livro_marcacao.py:25-40.
- Transação fiscal própria, com captura da falha depois do rollback. Sua falha deixa o livro preservado. `atomic` externo envolvendo as portas deve ser conferido na prova de concorrência [nao verificado].
- Incluir toda a duração fiscal no tempo que o livro devolve para compensação da hora da batida. app/api/views_core.py:508, app/api/views.py:530, app/ponto/services/triagem_batida.py:645.

`ignore_conflicts=True` não entrega a identidade necessária. As chaves atuais distinguem três casos. app/ponto/models.py:131-136.

| Entrada | Recuperação proposta |
|---|---|
| Hora interpretável | Buscar por colaborador, tipo e `hora_lida`. |
| Hora ilegível, texto presente | Buscar por colaborador, tipo e `hora_aparelho` limitado a 64 posições. |
| Hora vazia | Com marco ligado, usar inserção que devolva a PK. Cada chegada tem linha própria. |

O fiscal busca o registro pelo ID recuperado e devolve internamente o NSR existente. Conferir empresa e conteúdo persistido antes de considerar reenvio. A identidade definitiva entre tentativas depende da parte 3. app/ponto/tests/test_livro_da_marcacao.py:131-150; x_1, P2-11 e P3-4 [nao verificado].

## 3. PEDIDO E CONFIRMAÇÃO

**Ninguém fecha expressamente a escolha.** P2-4 e P2-11 mandam numerar a marcação antes do julgamento. O aval x_3(3) delega a decisão à parte 2 e proíbe formar pares. x_2(2) não distingue as confirmações [nao verificado].

O navegador grava cada confirmação com `nav_conf` e hora de aparelho vazia. A pergunta de confirmação pode ser devolvida antes da gravação da batida. app/ponto/livro_marcacao.py:43-48, app/ponto/views.py:340-354.

No caso de pedido às 18h50 e confirmações às 18h51 e 18h53, descrito em x_3 [nao verificado].

- Numerar tudo: três registros tipo 7 no AFD.
- Numerar somente o pedido: um registro tipo 7 às 18h50.
- Numerar somente confirmações: dois registros tipo 7 e perda fiscal dos pedidos sem confirmação.

Escolher apenas a primeira confirmação exigiria reconhecer sua relação com o pedido, operação proibida por x_3(3). Minha proposta é numerar todas as linhas, sujeita à resposta da pergunta 1 [nao verificado].

## 4. A TABELA

`RegistroFiscal` em `app/ponto/models.py`, junto de `ToqueMarcacao`, com migration 0085. O arquivo é `models.py` comum, permitido ao construtor Codex. app/ponto/models.py:120-138, CLAUDE.md:329-333.

Campos propostos, conforme P2-7 a P2-9 [nao verificado].

| Campo | Tipo no banco | Representação fiscal |
|---|---|---|
| `id` | BigAutoField | Identidade interna |
| `toque_id` | BigInteger, único | Referência à linha do livro |
| `empresa_id` | BigInteger | Empresa histórica |
| `cnpj` | Char(14) | Estabelecimento |
| `nsr` | PositiveInteger | 9 posições, de 1 a 999999999 |
| `tipo` | Char(1) | `7` nesta fatia |
| `marcacao` | DateTime | 24 posições |
| `cpf` | Char(11) | 12 posições após prefixar zero |
| `gravacao` | DateTime | 24 posições |
| `coletor` | Char(2) | `01` ou `02` |
| `conexao` | Char(1) | `0` provisório |
| `codigo_anterior` | Char(64), admite vazio | Antecessor |
| `codigo` | Char(64) | SHA-256 hexadecimal |

- Unicidade de `(cnpj, nsr)` e de `toque_id`. Preparar a mesma sequência para os outros tipos da P2B. Sem nome nesta fatia. P2-1, P2-2, x_2(6) [nao verificado].
- CNPJ normalizado para 14 dígitos. Duas empresas com o mesmo CNPJ normalizado, no mesmo schema, compartilham sequência. Sem CNPJ válido, registrar falha fiscal e preservar toque e batida. app/core/identifiers.py:46-62, app/colaboradores/models.py:43,173-176.
- O cadastro possui unicidade textual. Ocorrência de duplicidade normalizada, inclusive entre schemas, [nao verificado].
- Gatilhos recusam UPDATE, DELETE e TRUNCATE em produção. Reversão remove gatilhos, função e tabela. app/ponto/migrations/0084_livro_da_marcacao.py:39-54.
- Máscara: admitir UPDATE exclusivamente dos campos pessoais no banco `sombra`, com marcador local à transação da máscara e conferência do destino. A casa já confere banco configurado e conectado. bin/sombra_mascara.py:32-67. Implementação proposta [nao verificado].
- A troca do CPF altera os bytes do SHA. Provar a cadeia com registros sintéticos criados depois da máscara. P2-7 [nao verificado].

## 5. A TRAVA

Proposta baseada na trava existente em app/core/services/carga_semanal.py:35-40 [nao verificado].

1. Abrir transação fiscal e tentar `pg_try_advisory_xact_lock` por schema e CNPJ normalizado.
2. Sob a trava, conferir NSR existente, ler último NSR e último código tipo 7, calcular e inserir.
3. Confirmar a transação. A trava termina junto. Em rollback, nenhum NSR é consumido.
4. Usar tentativas curtas dentro do orçamento restante de 20 ms, incluindo o livro, com limites locais para os comandos SQL. Espera bloqueante pela trava: zero.
5. Prazo esgotado, registrar falha sanitizada e seguir com a batida. Uma tentativa única poderia perder o segundo toque simultâneo.

A trava no PostgreSQL vale entre trabalhadores do gunicorn. CNPJs distintos têm chaves distintas. Tempo efetivo, inclusive confirmação da transação, [nao verificado].

O anexo x_6 informa 566 pessoas, pico de 4 toques/s, 913 toques refeitos, p95 de 2,89 ms e pior de 15,63 ms. Nenhum acima de 20 ms. Medida fiscal adicional [nao verificado]. Repetir essa carga inteira concentrada num CNPJ, conforme x_2(5). Mais de 5% acima de 20 ms gera AVISO.

## 6. O CÓDIGO

`hora_lida` é a hora interpretada da marcação. `chegada` é a hora do servidor imediatamente anterior à escrita do livro. O texto original fica em `hora_aparelho`. app/ponto/livro_marcacao.py:27-36.

Para o fiscal, proponho usar a hora interpretada quando confiável e `chegada` quando ausente, ilegível ou futura. A hora da gravação fiscal é capturada na inserção fiscal. A regra atual das 48 horas da apuração permanece na sua porta. app/api/hora_do_aparelho.py:98-153; x_2(1),(7) [nao verificado].

Função pura proposta em `app/ponto/services/hash_afd.py`, após validação das entradas, conforme P2-7 a P2-9 [nao verificado].

```python
def codigo_afd(nsr, marcacao, cpf, gravacao, coletor, conexao, anterior):
    def hora(dt):
        return dt.astimezone(ZoneInfo("America/Sao_Paulo")).strftime(
            "%Y-%m-%dT%H:%M:00%z"
        )
    texto = (
        f"{nsr:09d}7{hora(marcacao)}0{cpf}"
        f"{hora(gravacao)}{coletor}{conexao}{anterior}"
    )
    return sha256(texto.encode("iso-8859-1")).hexdigest()
```

- São 73 bytes sem antecessor e 137 com antecessor. Hexadecimal minúsculo. Representação provisória autorizada por x_2(7) [nao verificado].
- CPF ausente, inválido ou reservado para sistema: proposta de falha fiscal sem NSR, sem inventar valor. O validador atual aceita um placeholder que o fiscal precisa rejeitar. app/colaboradores/models.py:7-37.
- Nunca imprimir exceção original do fiscal. O normalizador pode incluir CPF no erro e `engolir` imprime causa e traceback. app/core/identifiers.py:24-42, app/core/observ.py:73-92.
- Coletor deriva do canal já gravado. app/ponto/registro_batida.py:83-91. Conexão `0` e fuso de São Paulo são provisórios por x_2(7).

## 7. O MARCO ZERO

Proposta: `Empresa.marco_zero_fiscal = DateField(null=True, blank=True, editable=False)`. Converter o dia para meia-noite em São Paulo e comparar o instante original, antes de arredondar para o leiaute. Toque anterior recebido depois continua sem NSR. P2-18, x_2(1),(4) [nao verificado].

- `editable=False` retira o campo do formulário automático do admin. app/colaboradores/admin.py:20-44, app/core/tests/test_contract_configuracao_nao_mente.py:70-97.
- O formulário próprio recebe campos explicitamente. app/colaboradores/views.py:588-662.
- Proteger também criação e atualização genéricas de empresa, que aceitam `**campos`. app/colaboradores/services/estrutura.py:81-105.
- Comandos conhecidos de normalização e janela de HE recebem campos específicos. app/colaboradores/management/commands/normalizar_identificadores.py:110-112, app/ponto/management/commands/aplicar_janela_he_total.py:41-58. Outros instrumentos genéricos [nao verificado].
- Ativação real, responsável, registro inicial e trava contra retroatividade pertencem à P2B. Nesta fatia, preencher exclusivamente em teste e ensaio. x_2(2),(4), P2-16 a P2-18 [nao verificado]. [nao verificado]

## 8. CENSO

| Local | Efeito da P2A |
|---|---|
| app/ponto/livro_marcacao.py:25,39,64-97 | Escritor único e leitor informativo. Chamador produtivo do leitor [nao verificado]. |
| app/core/portas.py:40-43,109-115 | Declarar entidade fiscal e escritor. |
| app/core/tests/test_selo_mapa_contrato.py:41-49 | Declarar contrato do módulo fiscal. |
| app/docs/MAPA.md:1-4,13-22 | Conferir regeneração pelo selo de diagrama. |
| app/core/tests/test_medida_turno_do_par.py:421,647-653 | CLASSIFICAR: conferir novo uso de hora/data. |
| app/ponto/tests/test_livro_da_marcacao.py:303-315 | Teto atual de três consultas. Ajustar somente pelo adicional autorizado. |
| app/ponto/tests/test_selo_chokepoint_escrita.py:385,400,413 | Testa escritor da batida diretamente. Manter seus tetos. |
| bin/sombra_regras_pessoais.py:190-197 | CPF fiscal entra no inventário obrigatório. |
| bin/sombra_selo_pessoal.py:23-54 | Conferir cobertura e transformação da máscara. |
| bin/sombra.sh:204-207,391-426 | Fluxo de máscara, selo e inventário do banco. |
| bin/sombra_incremental.sh:33-37 | Lista própria de tabelas. Conferir cópia fiscal sem sobrescrever histórico. |
| scripts/drill_restore.sh:48 | TRUNCATE geral já incompatível com o livro. |

Voltas de migrations que exigem conferência: `test_contas_setores_migration.py:14-25`, `test_contas_setores_catalogo.py:398-409`, `test_contas_setores_escritor.py:984-988`, `test_uniformes_pessoa.py:274-284`, todos em `app/colaboradores/tests/`, e `app/chamados/tests/test_origem_mensagem_dp.py:31-52`. O teste de uniformes restaura uma migration fixa anterior ao marco novo.

## 9. OS CASOS ANTES DO CÓDIGO

Casos do contrato renumerados para P2A, começando com NSR 1 conforme o aval. Provas e defeitos propostos [nao verificado].

| Nº | Entrada e resultado esperado | Concorrência real e defeito plantado |
|---|---|---|
| 1 | Dois postos, mesmo CNPJ → 1 e 2 | Duas conexões simultâneas. Retirar trava. |
| 2 | Outro CNPJ → 1 próprio | Bater enquanto o primeiro está travado. Usar chave global. |
| 3 | Reenvio do 2 → permanece 2 | Dois envios idênticos simultâneos. Ignorar toque existente. |
| 4 | Novo E segundos depois → 3 | Enviar instantes distintos em paralelo. Deduplicar pela janela da apuração. |
| 5 | S colado, recusado → 4 | E e S em conexões distintas, ordem controlada. Numerar após julgamento. |
| 6 | Pessoa em férias → 5 | Disputar sequência com toque normal. Pular pessoa em férias. |
| 7 | Falha fiscal → próximo NSR 6 | Falhar depois do INSERT, antes do commit, com outro toque concorrente. Consumir número fora da transação. | [nao verificado]
| 8 | Toque anterior ao marco → sem NSR | Envio atrasado simultâneo a toque posterior. Comparar pela chegada. |
| 9 | Origem do aval: duas pessoas, dois postos, mesmo segundo | Números consecutivos, cadeia verificável e batidas iguais. Trocar campo do hash ou omitir antecessor. |

Usar `TransactionTestCase`, threads, conexões PostgreSQL independentes e barreiras. A casa já prova concorrência distinguindo PIDs das sessões. app/ponto/tests/test_f4e_ordem_batida.py:110-138,332-352.

Acrescentar RED de UPDATE/DELETE/TRUNCATE; CPF inválido e sigilo; marco desligado nas três portas; latência sob contenção; vetores SHA calculados independentemente. Precedentes de falha, imutabilidade e comparação de resposta em app/ponto/tests/test_livro_da_marcacao.py:242-315. Execução [nao verificado].

## 10. O TAMANHO

Estimativa de linhas novas ou alteradas por arquivo [nao verificado].

| Produto | Linhas |
|---|---:|
| ponto/models.py | 35 |
| ponto/migrations/0085_* | 82 |
| colaboradores/models.py | 4 |
| colaboradores/migrations/0068_* | 15 |
| colaboradores/services/estrutura.py | 6 |
| ponto/livro_marcacao.py | 43 |
| ponto/services/livro_fiscal.py | 108 |
| ponto/services/hash_afd.py | 35 |
| core/portas.py | 8 |
| docs/MAPA.md | 8 |
| **Total** | **344/350** |

| Teste | Linhas | [nao verificado]
|---|---:|
| test_livro_fiscal.py | 90 |
| test_hash_afd.py | 56 |
| test_livro_concorrencia.py | 130 |
| test_livro_fiscal_portas.py | 112 |
| test_marco_fiscal.py | 40 |
| test_livro_da_marcacao.py | 6 |
| Cinco testes de migrations antigas, até 3 cada | 15 | [nao verificado]
| test_medida_turno_do_par.py | 6 |
| **Total** | **455/460** |

Duas migrations ordinárias são necessárias porque o marco foi antecipado para a P2A pelo x_2(2). Máscara e selo pessoal ficam fora do teto por x_2(6). Se estourar, consolidar fixtures e parametrizar os casos das portas. Preservar os RED e mutantes obrigatórios [nao verificado].

## 11. PERGUNTAS QUE FALTAM

1. **Confirmação do navegador.** Toda linha recebe NSR, incluído no teto, ou somente o pedido, cerca de mais 3/15 linhas de produto/teste? x_3(3) [nao verificado]. [nao verificado]
2. **CPF de trabalhador inválido.** Falha fiscal sem NSR até saneamento, incluída no teto, ou representação excepcional expressamente autorizada pelo Ministério, estimativa de 15/35 linhas? P2-7, x_2(6) [nao verificado].
3. **Pergunta pronta ao Ministério:** “O SHA-256 deve usar ISO-8859-1, concatenação sem separadores, hexadecimal minúsculo, segundos iguais a 00 e o código da última marcação tipo 7, inclusive quando houver registros de outros tipos entre elas?” Manter a proposta atual custa zero adicional. Adequar à resposta, estimativa de 10/25 linhas. x_2(7), P2-8 e P2-9 [nao verificado].

O rito exige RED, volta intermediária, mutantes, verificador, suíte e opus final com APROVA-DIFF. CLAUDE.md:23-25,151-154,175-178, .claude/skills/codex-e-agentes/SKILL.md:28-32.

**Leitura encerrada.** Nenhum arquivo criado, editado ou apagado. Hash independente da cópia, estado em produção e testes da P2A [nao verificado]. [nao verificado]

## 01/01 21:04 · sessao 6ae1ceca2196 · O280 · verificador · origem=Code

TRIAGEM: bloqueia 1 | onde: app/ponto/calculador/cadastro.py:69

**1. Fato.** Os dois casos são possíveis pelas portas existentes. A folga deliberada perde 24 minutos de reflexo. A restauração do feriado deve continuar fora dos repousos. `app/ponto/portas/celula.py:799-808,1465-1469`, `app/ponto/calculador/ajustes_semanais.py:151-154`.

A célula guarda a mesma origem nos dois casos. A trilha de auditoria guarda motivo, estado anterior e identificador da permuta, permitindo investigar a distinção. `app/ponto/portas/celula.py:816-819,1387,1470-1474`.

**2. Tamanho.** A contagem responde à incidência atual: zero folgas editadas, com controle positivo de 25 células editadas, todas de trabalho. `x_5_contagem.txt:3-24`. Execução independente da sonda [nao verificado].

**3. Lei.** O resultado desta fatia é calculado em memória e publicado pelo comando de comparação, sem gravação de pagamento ou alteração de competência. `app/ponto/calculador/ajustes_semanais.py:160-161`, `app/ponto/management/commands/diff_calculador.py:116-117`.

MENOS-E-MAIS e LACO-MEDE-IMPACTO sustentam a redução de escopo, respeitados os bloqueios vigentes. `CLAUDE.md:179-184,250-253`.

O PRINCIPIO também manda segurar bug provado no caminho da fatia e entrega obrigatória descumprida. D-4 permanece parcialmente descumprido, com produtor pelas portas existentes. `CLAUDE.md:166-171`, `app/ponto/calculador/cadastro.py:69`.

O x_9 registra corretamente os dois casos. Dispensa expressa do cumprimento de D-4 [nao verificado].

**4. Fila.** Os seis primeiros pontos podem permanecer na fila. `app/ponto/tests/test_v3_ajustes_semanais.py:50-54,195-213`, `app/ponto/tests/test_s5b_porta_unica.py:703-706`, `app/ponto/calculador/ajustes_semanais.py:24,137`.

O sétimo envolve D-12. O x_7 fornecido retira as comparações apontadas e encaminha os minutos retidos à exclusão semanal. `app/ponto/calculador/ajustes_semanais.py:31-40,94-105,119,141,144`. Aplicação conjunta e execução dos testes [nao verificado].

## 01/01 21:04 · sessao 4c5e343e507d · ENTRADA-LOTE65-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/ponto/management/commands/aplicar_col900.py:79

**ENTRADA-LOTE65-0101 — 01/01/2027**

O BACKLOG da cópia está em `app/docs/BACKLOG.md`, uma linha antes das referências do anexo. Confirmação independente do hash e dos logs originais [nao verificado].

**Regra comum:** teto de zero novas voltas para os itens abaixo. Exportada, motor v2, alteração de escala, vínculo e migration exigem `!`. Caso sem dano comprovado segue a saída existente. `CLAUDE.md:193-196,255-283`, `app/docs/CORTES.md:1208`.

### Consultas propostas, nenhuma executada

Convenções Django ORM: `P=PerguntaDisputa`, `DP=DecisaoPergunta`, `C=CelulaDia`, `E=EscalaColaborador`, `Co=Colaborador`, `L=LogAuditoria`. Campos conferidos em `app/chamados/models.py:3037-3077,4345,4850`, `app/escala/models.py:1131,1978-1999`, `app/core/models.py:349-370`.
`R(S)` conta, para cada competência 12/2026 e 01/2027, pessoas distintas e pares distintos `(colaborador_id,dia)` de `S`, usando `competencia_de(dia, empresa)` de `app/ponto/services/passivo_s84.py:38`. `agora=timezone.now()`, `hoje=timezone.localdate(agora)`. Janeiro ainda incompleto. Resultados atuais [nao verificado].

**2781 — ABSOLVIDA-PELA-FOLGA**
- (0–1,A) Fechada em 23/12. #51407, turno 28/10, pergunta em 29/10, absolvida indevidamente. Horário [nao verificado]. Hoje o emissor consulta o turno e o rechaveamento preserva a identidade. `app/docs/BACKLOG.md:2780`, `app/chamados/services/disputa_emissao.py:277-299`, `app/chamados/services/fio.py:1663-1736`.
- (2–6) Dezembro 2 pessoas/2 dias na peneira de 19/12. Em 23/12, fonte com zero erro comprovado, passivo de 71 perguntas/54 pessoas já distribuído. FECHAR. Corte de 17/11 destina entregue ao DP e aberta ao admin, vigente sem prazo declarado. Escrita nas exportadas exige `!`. Nenhum arquivo guardado precisa mudar. `app/docs/BACKLOG.md:2780`, `app/docs/CORTES.md:955`, `app/docs/LEIS.md:127`.
- (B) `P.objects.filter(motivo='orfao_14h',via_resolucao='celula_absolveu',conversa=False,respondida_em__isnull=True,resposta_colab='',data_evento__isnull=False)`. Para cada `p`, chamar `_fonte_viva(p,p.colaborador,turnos_do_colab(p.colaborador,p.data_evento-timedelta(days=2),p.data_evento+timedelta(days=1)))`. Se retornar `(batida,t)`, incluir `(p.colaborador_id,t.data_turno)` em `R`. Ambíguas e fatos históricos sem testemunha [nao verificado]. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:95-127`.

**2782 — LOTE-VALIDAR-REGRESSAO-0311**
- (0–1,A) Arquivada em 18/12. Em 11/11 às 09:20, 59/59 recusas repetidas. O clique continua síncrono, mas a investigação encontrou custo unitário estável. Regressão atual [nao verificado]. `app/docs/BACKLOG.md:2781`, `app/docs/RELATO-ARQUIVO.md:46810`, `app/chamados/views_cobrar.py:492-501`.
- (2–6) Histórico de 8 cliques entre 40–123 segundos, sem 5xx. Pessoas/dias [nao medido]. A prévia já classifica referências. FECHAR, sem cruzamento de escrita com obra guardada comprovado, sem `!` necessário. `app/docs/RELATO-ARQUIVO.md:46776`, `app/chamados/services/validacao.py:1583-1613`.
- (B) Para cada período, `Counter(r['ref'] for v in L.objects.filter(acao='validou_lote_tela',modelo='PerguntaDisputa',criado_em__date__range=(inicio,fim)).values_list('valor_depois',flat=True) for r in (v or {}).get('recusados',[]))`. Buscar `P.objects.filter(pk__in=[k for k,n in counter.items() if n>1])`, aplicar `R` aos respectivos dias do fato. Duração e IDs das aceitas não constam dessa auditoria. `app/chamados/views_cobrar.py:476-481`.

**2785 — BO-0611-07-E4B-COBRE**
- (0–1,A) E4b não cobriu o caso col836 de 14/10. No reteste de 06/11, uma pergunta validada/carimbada não aceitava nova validação. Hora [nao verificado]. Hoje existe reparador próprio de pergunta validada sem plantio. Cobertura individual [nao verificado]. `app/docs/RELATO-ARQUIVO.md:46989,47532`, `app/chamados/services/vigia_carimbo.py:65-128`, `app/chamados/services/passivo_validado.py:584-650`.
- (2–6) Incidência atual [nao medido]. Residual pertence à O261 e cruza o juiz consumido pelo livro dos toques em `app/chamados/management/commands/vigiar_fio_morto.py:196`. E4b pousada, exportadas aguardam DIFF e `!`. `app/docs/BACKLOG.md:2645,2784`, `app/docs/LEIS.md:144,147`.
- (B) `R({(p.colaborador_id,p.data_evento) for p,classe,slot in vigia_carimbo.classificar(com_slot=True) if p.materializada_em and p.data_evento and classe in vigia_carimbo.CLASSES_SEM_GRAVACAO})`. Separar por classe e cruzar com `censo_alcance(competencia=(mes,ano),agora=agora)['alcance_dias']`, rota `sem_porta`, sem desconhecimento. Equivalência integral com o BO 07 [nao verificado]. `app/chamados/services/vigia_fio.py:526-550`.

**2793 — MODO-COMUM-PASSADO-SEM-TURNO**
- (0–1,A) Pousada em 09/11. Fixture de 04/08 às 18h UTC: uma pauta fechada, zero novas ao rejulgar 03–04/08, como manda a regra. Dia posterior ao fechamento pode gerar nova pendência. `app/chamados/tests/test_e4a_pauta_cadastro_contador.py:25-26,81-87`, `app/chamados/services/fabrica_da_celula.py:351-371`.
- (2–6) Contador registrado em zero na emp2 em 09/11. Atual [nao medido]. JA FAZ. Cruza PIRAMIDE em `app/core/juizes.py:318` e livro dos toques em `app/chamados/management/commands/vigiar_fio_morto.py:254`. Teto zero, sem `!`. `app/docs/BACKLOG.md:2634,2792`, `app/docs/CORTES.md:872`.
- (B) Definir `T` como células de `C.objects.filter(data__lt=hoje,colaborador__situacao='ativo')` sem `dia_nunca_bateu_sem_adesao(c)`, sem `dia_sem_trabalho(c)` e com `vencidos_no_instante(c.colaborador,c,hoje,agora) is None`. `R({(c.colaborador_id,c.data) for c in T if not pauta_cadastro_existente(c.colaborador_id,c.data)})`. `app/chamados/services/fabrica_da_celula.py:35-49,185-207,351-371`.

**2794 — E4A1-C6-X-PASSADO-SEM-TURNO**
- (0–1,A) Retorno antecipado permanece. Exemplo sintético em 22/12 às 09h: dia 21/12 sem turno, célula `furo`, uma pergunta antiga carimbada, C6 viva e zero descarimbos pela fábrica. A ressalva pede tratar o carimbo pelo CONTRACT. `app/chamados/services/fabrica_da_celula.py:203-211`, `app/chamados/juizes.py:1677-1680`, `app/docs/BACKLOG.md:2793`.
- (2–6) Medida de 09/11 21:53: zero na classe. CONTRACT pousado em 29/11. FECHAR por falta de incidência comprovada. Se voltar, pertence ao juiz do fio, compartilhado pelo livro dos toques. Exportadas seguem DP, abertas admin. `app/docs/BACKLOG.md:850,2793`, `app/docs/CORTES.md:955`.
- (B) Para cada `c` de `T`, selecionar `P.objects.filter(q_carimbo_desfazivel(so_disputa_aberta=True),disputa__colaborador_id=c.colaborador_id,data_evento=c.data,conversa=False)`. Incluir o par em `R` quando `pergunta_viva(p,hoje=hoje,agora=agora)` for verdadeira. Estratificar por `competencia_do_dia_entregue`. `app/chamados/services/relavra_via.py:171-185`, `app/chamados/services/vigia_fio.py:807-855`.

**2800 — REVERTER-VOLTA-TRILHA-NA-PORTA**
- (0–1,A) Fechada sem obra. Defeito permanece: numa VOLTA hipotética em 22/12 às 10h, uma reversão autorizada registra DNA e `revertida=True`, faltando `apesar_da_lavra` e a frase presente na IDA. `app/ponto/portas/celula.py:469-483,1605-1610`.
- (2–6) Zero voltas na sombra de 13/12. FECHAR, reabre no primeiro uso comprovado. Código de trilha pode ser isolado, alteração efetiva de escala/exportada exige `!`. `app/docs/BACKLOG.md:2799`, `app/docs/LEIS.md:65,127`.
- (B) `R({(E.objects.get(pk=l.objeto_id).colaborador_id,date.fromisoformat(l.descricao.split()[1])) for l in L.objects.filter(acao='regenerar_celulas_vinculo',modelo='EscalaColaborador',valor_depois__revertida=True,descricao__startswith='celula ') if 'apesar_da_lavra' not in l.valor_depois})`. Vínculos apagados e override efetivo [nao verificado]. `app/ponto/portas/celula.py:1605-1610`.

**2801 — REVERTER-IDA-TRILHA-FRACA**
- (0–1,A) Aberta e defeito presente. Exemplo hipotético em 22/12 às 10h, ato sobre um dia lavrado: o motivo abre a guarda automaticamente, sem os dois hashes por ato, e ainda imprime ordem de relavrar. O certo é autorização explícita, prova antes/depois e um processamento pela porta. `app/ponto/management/commands/aplicar_col900.py:234-255`, `app/ponto/portas/celula.py:1489-1525`.
- (2–6) [nao medido]. FECHAR por ausência de dano comprovado. A reabertura de lavra ou escrita exportada exige `!`. Possível cruzamento com O280 no domínio da regeneração, alteração de arquivo guardado [nao verificado]. `app/docs/BACKLOG.md:2800,3597`, `app/docs/LEIS.md:127`.
- (B) `R({(E.objects.get(pk=l.objeto_id).colaborador_id,date.fromisoformat(l.valor_depois['desde'])) for l in L.objects.filter(acao='regenerar_celulas_vinculo',modelo='EscalaColaborador',ator='sistema:aplicar_col900',descricao__contains='pela correcao do DIA') if l.valor_depois.get('apesar_da_lavra') and l.valor_depois['desde']==l.valor_depois['ate']})`. `app/ponto/portas/celula.py:477-483,1524`.

**2802 — REVERTER-ANTES-LOG-ANTES-DO-JSON**
- (0–1,A) Aberta. Exemplo hipotético em 22/12 às 10h: falha de gravação do JSON para um dia deixa um registro ANTES apontando arquivo inexistente. Correto: zero referências falsas. O teste existente comprova parada antes da porta. `app/ponto/management/commands/aplicar_col900.py:79-90`, `app/ponto/tests/test_reverter_exportada_sem_banco.py:248-260`.
- (2–6) [nao medido]. FECHAR. Nenhuma escrita em motor, escala, vínculo ou exportada seria necessária para corrigir a ordem da trilha. Corte específico de espera [nao verificado]. `app/docs/BACKLOG.md:2801`, `app/docs/LEIS.md:65`.
- (B) `F=set(L.objects.filter(acao='reverter_col900_exportada',modelo='Colaborador').values_list('valor_depois__reversao',flat=True))`. `R({(l.objeto_id,date.fromisoformat(d)) for l in L.objects.filter(acao='reverter_col900_exportada_antes',modelo='Colaborador') if l.valor_depois['reversao'] not in F for d in l.valor_depois['dias']})`. São suspeitas. A inexistência do JSON exige conferência do arquivo, indisponível [nao verificado].

**2813 — E4A2-JANELA-POR-EMPRESA**
- (0–1,A) Fechada sem obra. Erro potencial permanece. Em 01/01 às 10h, empresa de corte 15: janela global 21/12–20/01, correta 15/12–14/01, diferença de seis dias em cada borda. Ocorrência real [nao verificado]. `app/chamados/management/commands/disparar_perguntas_competencia.py:90-93,148-175`, `app/ponto/janelas.py:22-75`.
- (2–6) Sombra de 13/12: zero omitidos e zero excedentes. FECHAR. Cruzamento com livro dos toques no contador chamado por `app/chamados/management/commands/vigiar_fio_morto.py:209`. Sem alteração de cadastro ou `!`. `app/docs/BACKLOG.md:2812`.
- (B) Por empresa e competência, definir `U(i,f,e)` como união de (a) pares de `C.objects.filter(colaborador__empresa=e,data__range=(i,f),data__lt=hoje)` com `motivos_que_o_evento_deixou(c,hoje,agora)`, excluindo ontem enquanto `_ontem_em_janela` e (b) `{(c.pk,d) for c,d,m in contador_fio_mudo(ini=i,fim=f,hoje=hoje,agora=agora,empresas=[e.pk])['alvos']}`. Contar diferenças nos dois sentidos entre `U(*janela_fechamento(m,a),e)` e `U(*janela_fechamento(m,a,e),e)`. `app/chamados/management/commands/disparar_perguntas_competencia.py:77-126,175-191`.

**2818 — PAUTA-SEM-TURNO-PREFIXO-RESERVADO**
- (0–1,A) Congelada. Exemplo sintético em 02/12 às 09h e 09h01: dois POSTs humanos com prefixo reservado, mesma âncora colab e DP, geram duas cabeças. Correto: uma cabeça ou recusa do prefixo. `app/pautas/views.py:76-88`, `app/pautas/services.py:176-212`, `app/chamados/services/fabrica_da_celula.py:307-345`.
- (2–6) [nao medido]. Cruza PIRAMIDE em `app/core/juizes.py:318`. TRES-ITENS de 10/11 congelou por DESENHO, sem soltura expressa, texto integral em CORTES [nao verificado]. Nova identidade em campo próprio exigiria migration e `!`. **ESPERA PALAVRA: libera um novo desenho da identidade reservada da pauta?** `app/docs/BACKLOG.md:2817`, `app/docs/PROMPTS.md:2039`, `app/docs/RELATO-ARQUIVO.md:47048`.
- (B) `q=list(_pautas_cadastro(vivas=False).filter(texto__startswith=PAUTA_SEM_TURNO,criado_em__lt=agora).values_list('ancora_id','criado_em','feito_em','cancelado_em'))`. Por cada dia civil `[i,f)`, contar pares de cabeças do mesmo colab com `max(criacao1,criacao2,i)<min(f,agora,fechamentos_nao_nulos)`. Conta sobreposição real. Identidade humana inequívoca [nao verificado]. `app/pautas/models.py:57-64,83-104`.

**2822 — E3-ENTRADA-ORFA-SEM-TURNO**
- (0–1,A) Lei dada e porta admin existente. Brecha na emissão: exemplo sintético 02/12 às 08h, uma entrada real, sem turno, célula sem veredito. Em 03/12 às 09h pode nascer uma pergunta de saída; regra manda zero perguntas e decisão pelo admin. `app/chamados/services/disputa_emissao.py:262-307`, `app/ponto/views.py:173-187`, `app/docs/CORTES.md:959`.
- (2–6) [nao medido]. LISTA AO DP conforme triagem. Cura estrutural eventual cruza o livro dos toques em `app/ponto/views.py:178` e PIRAMIDE pelo juiz de dia sem trabalho, `app/core/juizes.py:314`. Lei vigente, sem nova pergunta. `app/docs/BACKLOG.md:2821`, `app/docs/LEIS.md:481`.
- (B) `R({(p.colaborador_id,p.data_evento) for p in P.objects.filter(motivo='orfao_14h',conversa=False,data_evento__lt=hoje) if marcos_vencidos(p.colaborador,p.celula,p.data_evento,agora)==([],[]) and classificar_falta(p.colaborador,p.data_evento,agora=agora)[1]=='orfao_14h'})`. Estratificar por `pergunta_viva(p,hoje=hoje,agora=agora)`. `app/ponto/services/cartorio.py:937-966`, `app/escala/servico_jornada.py:417-468`.

**2824 — BUG-PAR-DO-INTERVALO-EM-DOIS-ATOS**
- (0–1,A) Fechada em 30/11. Fixture #5644: 25/09 E18h30, 26/09 S01h00 e E02h00 propostas, S06h30 existente. Antes zero plantios; hoje dois em ato indivisível. Metade isolada recebe recusa explícita. `app/chamados/tests/test_bug_par_projetado.py:255-311`, `app/chamados/services/validacao.py:663-709`.
- (2–6) Histórico 60 respostas/18 pessoas, competências 09–11. Dez/jan [nao medido]. JA FAZ. Descongelada em 13/11 e encerrada. Exportadas seguem corte próprio; eventual escrita exige `!`. `app/docs/BACKLOG.md:2823`, `app/docs/CORTES.md:939,942`.
- (B) `P.objects.filter(motivo__in=('intervalo_saida','intervalo_volta'),tipo_resposta='hora',conversa=False).select_related('disputa','colaborador__empresa')`. Para respondidas por `pergunta_respondida(DP.composta(p))`, aplicar `R` separadamente aos estados `bloqueada_paridade` e `recusada_paridade` de `estado_aplicacao_pergunta(p.disputa,p,ato_humano=True)`. Separar par válido por `par_do_intervalo(p.disputa,p)[0]`. Validade histórica de pares já encerrados [nao verificado]. `app/chamados/services/materializacao.py:198-265,983-1084`.

### Fecho

| BACKLOG anexo | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| 2781 | Absolvida | FECHAR | Fonte curada, passivo encaminhado | BACKLOG.md:2780 |
| 2782 | Lote | FECHAR | Arquivada; regressão unitária não comprovada | BACKLOG.md:2781 |
| 2785 | E4b | FATIA DE O261 | Reparador existe; conferir residual do caso | BACKLOG.md:2784 |
| 2793 | Modo comum | JA FAZ | Pauta única e contador existentes | fabrica_da_celula.py:351 |
| 2794 | C6 | FECHAR | Retorno permanece, medida histórica zero | BACKLOG.md:2793 |
| 2800 | Volta | FECHAR | Zero usos na medida da sombra | BACKLOG.md:2799 |
| 2801 | Ida | FECHAR | Trilha fraca, impacto sem medida | aplicar_col900.py:234 |
| 2802 | ANTES | FECHAR | Falha possível, dano sem comprovação | aplicar_col900.py:79 |
| 2813 | Janela | FECHAR | Zero omitidos e excedentes medidos | BACKLOG.md:2812 |
| 2818 | Prefixo | ESPERA PALAVRA | Desenho congelado pelo Ronald | BACKLOG.md:2817 |
| 2822 | Entrada órfã | LISTA AO DP | Porta admin existente, emissão residual | CORTES.md:959 |
| 2824 | Par | JA FAZ | Par projetado e unidade atômica | validacao.py:663 |

**Nenhuma obra independente abre.** Não há pedido de construtor elegível pela régua de `CLAUDE.md:255-283`.

_3191 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
