# CODEX-ESTADO

> Ultima resposta processada: **26/12/2026 07:04** · publicado em **26/12/2026 07:03** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 26/12 07:04 · sessao f63ef39cb65a · CENTRAL-DE-ACAO-GAVETA · leitura · origem=Code

RESUMO: D | proximo: perguntar ao Ronald o alcance do item (4) | onde: app/docs/CORTES.md:2037,2040,2044,2050

**B7 procede.** Existe uma lacuna de autorização sobre como alcançar o `gps_ausente` mantendo-o como auditoria sem verbo.

| Opção | Veredito |
|---|---|
| A | Insuficiente. O item (4) exige ações utilizáveis. O teste chama diretamente a função de apresentação. `CORTES.md:2040`, `app/chamados/tests/test_resolver_decide.py:489-498` |
| B | O caminho pelo espelho inexiste na cópia. Sua implementação exigiria tratar um caso fora do lado de trabalho estabelecido pelo item (1). `CORTES.md:2037`, `app/chamados/views_resolver.py:184-212` |
| C | Fere a partição aprovada e o Proibido. `CORTES.md:1940,2050` |
| D | Cabe ao Ronald esclarecer o alcance da entrega. `CLAUDE.md:197-207` |

### Produtor e encerramento

**Um produtor automático dedicado**, `verificar_geofence`, com três sítios chamadores (`app/ponto/services/geofence.py:254,344`, `app/api/views.py:782`, `app/api/views_core.py:771`, `app/ponto/services/triagem_batida.py:771`).

- Nasce quando existe posto e pelo menos uma coordenada da batida é ausente ou falsa, inclusive zero. `app/ponto/services/geofence.py:126-146,269-280`
- Havendo chamado vivo da mesma subcategoria, agrega a ocorrência. Caso contrário, cria o chamado, sujeito à guarda de nascimento. `app/ponto/services/geofence.py:357-403`
- Nasce como `registrado`, sem verbo. `app/chamados/models.py:1149-1172`, `app/chamados/catalogo/natureza.py:58-64`
- A abertura manual genérica também aceita o módulo cadastrado recebido no POST. Seu uso efetivo para `gps_ausente` em produção é [nao verificado]. `app/chamados/views.py:171-179`, `app/chamados/services/abertura.py:49-64`

Quem o resolve hoje é o gestor pelo detalhe do chamado, autorizando com ou sem advertência. A porta transiciona `registrado` para `em_analise` e depois para `resolvido`. `app/chamados/views.py:577-578`, `app/chamados/services/acoes_chamado.py:189-244`

### B tem caminho real pelo calendário?

**Não. Há dois impedimentos independentes.**

1. O produtor grava `batida_id`, sem `data_turno`. O catálogo declara a chave de data como `None`. A associação automática à célula consulta somente os degraus fortes do juiz, que excluem `batida_id`. Portanto, o chamado nasce sem célula vinculada. `app/ponto/services/geofence.py:383-401`, `app/chamados/catalogo/modulos.py:162`, `app/chamados/models.py:1325-1342`, `app/chamados/juizes.py:131-136`
2. O calendário indexa chamados por `data_turno` ou célula vinculada. Mesmo que encontre um registro legado por essas vias, na gaveta o botão somente aparece se sua chave pertencer aos casos carregados pela fila. `app/colaboradores/services/calendario.py:638-662`, `app/templates/colaboradores/partials/_calendario_grade.html:121`, `app/chamados/views_resolver.py:212`

O juiz existente consegue procurar o dia pelo `batida_id`. Isso possibilita uma implementação técnica de B, mas permanece a questão do alcance dos registros sem lado de trabalho. `app/chamados/juizes.py:133-136`, `app/docs/CORTES.md:2037`

### Lei viva consultada

| Lei ou corte | Aplicação |
|---|---|
| L-001 e L-002 — `app/docs/LEIS.md:59-60` | Exigem consumir os juízes existentes de dia e verbo. |
| L-003 — `app/docs/LEIS.md:61` | Exige medir na fonte. O total específico de `gps_ausente` em produção é [nao verificado]. |
| L-004 — `app/docs/LEIS.md:62` | Impede ampliar o escopo literal do aval. |
| L-007 — `app/docs/LEIS.md:65` | Determina reutilizar a porta de decisão existente. |
| L-070 — `app/docs/LEIS.md:99` | O teste isolado da apresentação não comprova a chegada ao caso pela tela. |
| L-081 — `app/docs/LEIS.md:110` | A cura mais restritiva pressupõe uma alternativa que cumpra o contrato. A e B ainda não demonstram isso. |
| L-117 — `app/docs/LEIS.md:140` | Veda propor lei nova. |
| CENTRAL-DE-ACAO-LEITURA — `app/docs/LEIS.md:748` | Preserva o universo e a partição da Central. |
| CENTRAL-DE-ACAO-MAPA-DA-TROCA — `app/docs/LEIS.md:749` | Estabelece a divisão entre ação e auditoria. |
| CENTRAL-DE-ACAO-GAVETA-RESOLVE — `app/docs/LEIS.md:750` | Exige decisão dentro da gaveta pelas portas atuais. |
| REGISTRADO-NAO-E-VIVO — `app/docs/BACKLOG.md:925` | Confirma que auditoria registrada permanece viva, sem ação devida. |
| CENTRAL-DE-ACAO-GAVETA e DEPOIS — `app/docs/BACKLOG.md:3048,3050` | Registram o escopo da fatia sem definir a entrada da auditoria na gaveta. |
| LEI-SO-QUANDO-NOVA — `CLAUDE.md:203-207` | Autoriza perguntar diante da lacuna real após conferir as leis candidatas. |

**Pergunta ao Ronald:** o item (4) autoriza abrir o `gps_ausente` pelo espelho como caso avulso, fora da fila e das pílulas, inclusive quando ele é o único chamado da pessoa? `app/docs/CORTES.md:2037,2040,2044`

O dado raspado não informa quantos colaboradores estão nessa condição. [nao verificado]

## 26/12 06:59 · sessao e268cb065ed4 · CENTRAL-DE-ACAO-LISTA · censo · origem=Code

RESUMO: achado | perguntas de lei 1 | proximo: RED da lista e extracao da frase comum, respondida a pergunta 1 para Chegou e viu | onde: app/chamados/services/resolver_caso.py:216

# Dossiê — CENTRAL-DE-ACAO-LISTA

Hash declarado: `7877f8a54a7fca4b11c8ed0682be56004d32871d`. [nao verificado]

O censo considera o código da cópia atual. A gaveta de decisão e o serviço Chegou e viu estão presentes. A situação dos respectivos pousos em produção permanece [nao verificado]. `app/chamados/views_resolver.py:173-226`, `app/chamados/services/pergunta_no_aparelho.py:26-81`.

## 1. MAPA

### Formação da lista

| Função | O que faz hoje | Consultas |
|---|---|---|
| `_exige_acesso` | Exige gestão e `ver_saude_sistema`. | Gestão por `is_staff` ou consulta de grupos. RBAC usa permissões da conta. `app/chamados/views_resolver.py:41-44`, `app/chamados/views.py:41-44`, `app/colaboradores/mixins.py:322-332`. |
| `_leitura` | Normaliza `q`, posto, praça e datas. Confere empresa, lado e motivo. | Uma leitura das empresas visíveis. `app/chamados/views_resolver.py:55-62`. |
| `_pendencia_de_he` | Confere permissão e solicita à Gestão de HE os recortes da Central. | Uma leitura de empresas, mais consultas por empresa e competência. `app/chamados/views.py:858-870`, `app/ponto/services/gestao_he.py:459-527`. |
| `chamados_por_lado` | Usa `qs_vivos` e `particionar_verbos`. Validar e Decidir entram em Resolver. Cobrar entra em Cobrar. | Três leituras principais da partição, em lote. `app/chamados/services/resolver.py:26-40`, `app/chamados/services/raiox.py:65-73,150-175`, `app/chamados/services/verbos.py:30-62`. |
| `casos_de_chamado` | Cria um caso por chamado, trazendo colaborador, empresa, posto, praça e célula. | Uma consulta em lote, quando existem IDs. `app/chamados/services/resolver.py:43-54`. |
| `casos_de_he` | Cria um caso por pessoa e dia pendente acima do limite. Usa os recortes de HE da Central. | Até duas cargas cadastrais, mais `itens_sem_decisao` por recorte. Este último conserva o custo existente por pessoa. `app/chamados/services/resolver.py:57-75`, `app/ponto/services/gestao_he.py:397-434`. |
| `_com_dia` | Pergunta ao juiz `dias_do_fato`. Pedido mostra a abertura. | Custo dependente dos ramos do juiz. Dia forte já carregado custa zero consultas adicionais. `app/chamados/services/resolver.py:78-84`, `app/chamados/juizes.py:90-141,177-238`. |
| `no_recorte` | Filtra empresa e chama o filtro universal sobre casos carregados. | Zero. `app/chamados/services/resolver.py:87-91`, `app/core/filtro.py:159-205`. |
| `fila` | Recorta cadastro antes do juiz do dia, período antes da folha paga, separa entregues e acrescenta HE. Também monta opções de praça e posto. | Soma dos leitores anteriores e da leitura de folha paga. `app/chamados/services/resolver.py:99-120`. |
| `do_quadro` | Recorta pelo lado e, se escolhido, pelo motivo. | Zero. `app/chamados/services/resolver.py:94-96`. |
| `por_pessoa` | Seleciona o caso mais antigo de cada pessoa e conta os demais. Ordena por dia ou abertura e nome. | Zero. `app/chamados/services/resolver.py:123-135`. |
| `Paginator` | Pagina a lista de pessoas já montada, 50 por página. | Zero consultas próprias. `app/chamados/views_resolver.py:148-150`. |
| `com_resposta` | Lê a última pergunta respondida, pela âncora do fio, para os casos principais da página. | Uma consulta de perguntas e outra de decisões, quando existem resultados. `app/chamados/services/resolver.py:143-163`, `app/chamados/models.py:5032-5046`. |
| `_quadros` | Monta pílulas Casos, Motivo e Folha já entregue. | Zero. `app/chamados/views_resolver.py:106-136`. |
| `_busca`, `_contados` | Reconstroem o endereço e assinam a fotografia das chaves contadas para cada pessoa da página. | Zero. `app/chamados/views_resolver.py:65-84,153-160`. |

### O custo que merece atenção

- **Dia do fato.** Célula e contexto declarado já vêm carregados. Batidas identificadas são julgadas em lote. O ramo de disputas usa carga de disputas, perguntas e células. O legado que conserva somente o instante da batida pode chamar o juiz individualmente. `app/chamados/juizes.py:90-174,177-238`.

- **Folha paga.** `chamados_de_folha_paga` lê ausências e perguntas candidatas em lote, consulta o K10 em duas leituras e julga vitalidade apenas quando ela pode mudar a condição de pagamento. A carga de vitalidade varia conforme os blocos do calendário. `app/chamados/juizes.py:2676-2753`, `app/folha/services/competencia_paga.py:30-63`.

- **HE.** A consulta por pessoa está documentada no teste existente. A diferença observada pelo próprio teste entre três e doze pessoas deve ser nove consultas. O aval autoriza manter esse custo até a fatia posterior. `app/chamados/tests/test_resolver.py:567-575`.

- **Casca.** A página completa também avalia o contexto da navegação. Existe leitura do placar lavrado e caminho alternativo pela partição da Central. `app/core/context_processors.py:80-109`.

O total SQL efetivo da página, discriminado por ramo, permanece [nao verificado]. O censo fornece as consultas identificáveis estaticamente e os contratos dos testes existentes. [nao verificado]

### Pílulas

`_quadros` usa `dados['vivos']`, que já passou pelos filtros de empresa, pessoa, data e pela exclusão da folha paga. A pílula do lado conta todos os motivos daquele lado. A pílula de motivo conta os casos daquele motivo dentro do lado escolhido. A escolha de motivo recorta as linhas posteriormente. `app/chamados/views_resolver.py:116-136`, `app/chamados/views_resolver.py:148-150`.

A pílula Folha já entregue usa `dados['entregues']`, que já vem separada por lado. O clique leva à Central. A HE permanece submetida à regra própria da Gestão de HE. `app/chamados/services/resolver.py:115-120`, `app/chamados/views_resolver.py:33-35,131-133`.

### Filtros, período e endereço

- A rota da lista aceita `lado`, `motivo`, `empresa`, `praca`, `posto`, `q`, `de_data`, `ate_data` e `pagina`. O parâmetro antigo `dia` alimenta ambos os limites. `app/chamados/views_resolver.py:55-68,142-150`.
- Hoje, ausência dos dois limites significa ausência de recorte temporal. Com qualquer limite, os casos sem dia saem. O filtro inclui os extremos e corrige limites invertidos. `app/core/filtro.py:68-101,193-199`.
- `_busca` devolve a querystring dos filtros, lado e motivo. Os links de página acrescentam `pagina`. Limpar conserva somente o lado. As pílulas são construídas por outra composição, a função interna `ir`. `app/chamados/views_resolver.py:65-68,106-114,152-166`, `app/templates/chamados/resolver.html:64-69`.
- A lista usa hoje um formulário GET nativo com `requestSubmit()` em qualquer `change`. O parágrafo `data-espera` aparece no `submit`. As pílulas navegam por `location.href`; a paginação usa links normais. `app/templates/chamados/resolver.html:13-36,64-69`, `app/templates/core/_barra_gestao.html:67`.

### O que a gaveta herda

`pessoa` chama `_leitura`, `resolver.da_pessoa` e `_busca`. `da_pessoa` refaz o recorte para uma pessoa, com os mesmos `dias_do_fato`, `no_recorte`, folha paga, lado e motivo. A gaveta recebe a lista de casos do quadro e as chaves dos casos de ambos os lados dentro dos filtros. `app/chamados/views_resolver.py:173-189`, `app/chamados/services/resolver.py:166-187`.

A abertura do caso seleciona `caso`, `proximo` e `dia`. O detalhe consulta o dia escolhido, monta o relógio, batidas, alertas e respostas. Depois chama `resolver_caso.do_caso` ou `resolver_he.do_caso`. `app/chamados/views_resolver.py:184-200`, `app/chamados/services/resolver.py:219-236`.

Após decisão, a gaveta relê a mesma pessoa, calcula os deltas das pílulas e atualiza ou retira a linha. Se a pessoa perdeu os casos, abre a próxima. `app/templates/chamados/partials/_js_resolver.html:58-143`, `app/chamados/services/resolver.py:190-203`.

**Consequência para a fatia:** as colunas novas precisam chegar também nessa releitura. O JS atual só atualiza Outros casos, endereço, Motivo, Resposta e Dia. `app/templates/chamados/partials/_js_resolver.html:105-116`.

## 2. LEITORES

Lista dos leitores diretos das interfaces que esta fatia altera.

| Interface | Leitores e chamadores |
|---|---|
| `fila`, `por_pessoa`, `do_quadro` | `views_resolver.pagina`, chamada por `chamados:resolver`. `app/chamados/views_resolver.py:142-150`, `app/chamados/urls.py:31`. |
| `no_recorte`, `_com_dia`, `chamados_de_folha_paga` | `fila` e `da_pessoa`. `app/chamados/services/resolver.py:99-120,166-177`. |
| `com_resposta` | `pagina` para os casos principais e `da_pessoa` para os casos da gaveta. `app/chamados/views_resolver.py:151`, `app/chamados/services/resolver.py:187`. |
| Frase do caso | `resolver_caso.do_caso`, `resolver_he.do_caso` e o cabeçalho `aberto.frase`. `app/chamados/views_resolver.py:194-200`, `app/templates/chamados/partials/_resolver_pessoa.html:51`. |
| `competencia_do_chamado` | Renascimento do chamado, serviço de competência trancada, testes do juiz e da folha paga em lote. `app/chamados/models.py:1145`, `app/chamados/services/competencia_trancada.py:105`, `app/chamados/tests/test_decidir642.py:40-59`, `app/chamados/tests/test_resolver.py:234-255`. |
| `donos_dos_postos` | Gestão de campo, supervisão, detalhe de posto, furos diários e a própria porta de troca de supervisor. `app/core/views_supervisao_campo.py:25-35,184`, `app/colaboradores/views.py:718`, `app/escala/services/furos_diarios.py:144`, `app/colaboradores/services/estrutura.py:214,286`. |
| Frase Chegou e viu | `anotar_para_o_admin`, chamada pelo fio, detalhe do chamado e view de pergunta. Os moldes leem `perg.no_aparelho`. `app/chamados/services/fio.py:712`, `app/chamados/services/acoes_chamado.py:374`, `app/chamados/views.py:441`, `app/templates/chamados/partials/modal_fio.html:165`, `app/templates/chamados/partials/_pergunta_card.html:34`. |
| Contexto da lista | `resolver.html`, `core/_barra_gestao.html` e `_js_resolver.html`. `app/chamados/views_resolver.py:162-167`, `app/templates/chamados/resolver.html:9-72`. |
| Contexto da gaveta | `_resolver_pessoa.html` e `_js_resolver.html`, inclusive os atributos `data-primeiro-*`, `data-contados`, `data-diferenca`. `app/chamados/views_resolver.py:217-226`, `app/templates/chamados/partials/_resolver_pessoa.html:4-8`, `app/templates/chamados/partials/_js_resolver.html:78-143`. |
| Endereço | Formulário, pílulas, paginação, Limpar, botão da pessoa, links de casos/dias/perguntas, calendário de HE e releitura depois de atos. `app/templates/chamados/resolver.html:13-69`, `app/templates/chamados/partials/_resolver_pessoa.html:4-46,91-95`. |
| Largura | Resolver, Gestão de campo e a regra da casca `.hx-shell:has(.hx-view-full)`. `app/templates/chamados/resolver.html:6`, `app/templates/core/painel_campo.html:6`, `app/static/css/hasner-ponto.css:291-293`. |

A Central, a navegação e o comando de lavra do badge continuam leitores da partição geral. As pílulas da Resolver ganham apenas o recorte temporal local. `app/chamados/services/verbos.py:30-62`, `app/core/context_processors.py:88-93`, `app/chamados/views_resolver.py:116-136`.

## 3. ESCRITORES

A fatia altera escritores de **dados de apresentação**, contexto, HTML e endereço. A abertura da tela tem um teste que recusa INSERT, UPDATE e DELETE. `app/chamados/tests/test_resolver.py:535-541`.

| Escritor atual ou previsto | Responsabilidade |
|---|---|
| `_caso`, `casos_de_chamado`, `casos_de_he` | Produzem o registro em memória do caso, inclusive posto, praça, abertura, motivo e minutos. HE deve passar a carregar a competência do recorte. `app/chamados/services/resolver.py:43-75`. |
| `_com_dia` | Preenche `caso['dia']`. Conserva o retorno original do juiz para folha paga. `app/chamados/services/resolver.py:78-84`. |
| `com_resposta` | Preenche `resposta`. Deve fornecer também a identidade e o instante da pergunta escolhida. `app/chamados/services/resolver.py:148-163`. |
| Leitura comum da frase, a extrair | Produz `o_que_falta` para a linha e `aberto.frase` para a gaveta. Parte das frases existentes nos dois serviços. `app/chamados/services/resolver_caso.py:57-67,104-119,127-144,216-249`, `app/chamados/services/resolver_he.py:62-73`. |
| `_leitura` | Deve ser a fonte do período efetivo e da marca de ver todos. `app/chamados/views_resolver.py:55-62`. |
| `fila` | Normaliza opções de posto e praça, produz vivos, entregues e filtros efetivos. `app/chamados/services/resolver.py:99-120`. |
| `_busca`, `_quadros.ir`, `pagina` | Produzem endereços, pílulas, contexto, Limpar e fotografia assinada. `app/chamados/views_resolver.py:65-84,106-167`. |
| `pessoa` | Publica a releitura e o primeiro caso sobrevivente. Deve incluir os valores das novas colunas desse caso. `app/chamados/views_resolver.py:217-226`. |
| `resolver.html` | Escreve controles, cabeçalho, células, links, estado vazio e paginação. `app/templates/chamados/resolver.html:6-72`. |
| `_js_resolver.html::atualizarLista` | Aplica os deltas e substitui os valores da linha após o ato da gaveta. `app/templates/chamados/partials/_js_resolver.html:78-118`. |
| `_barra_gestao.html` | Renderiza as pílulas comuns, hoje como `span` clicável para o ramo em uso. `app/templates/core/_barra_gestao.html:62-71`. |

Os produtores dos fatos continuam os existentes. Chamado guarda abertura, assunto, módulo e contexto. A pergunta guarda a resposta e seu instante, com leitura vigente pela sequência de decisões. O vínculo de supervisor tem sua porta própria. Chegou e viu tem seu escritor único. `app/chamados/models.py:52-82,3053-3060,5032-5063,5611-5617`, `app/colaboradores/services/estrutura.py:164-185,259-286`, `app/chamados/services/pergunta_no_aparelho.py:26-54`.

As portas `decidir` e `decidir_he` continuam sendo os chamadores das operações de negócio existentes. `app/chamados/views_resolver.py:243-284`.

## 4. ITEM A ITEM DO AVAL

### (1) Largura

- Trocar `hx-view-lg` por `hx-view-full` em `resolver.html` e `core/painel_campo.html`. A Central já usa essa classe. `app/templates/chamados/resolver.html:6`, `app/templates/core/painel_campo.html:6`, `app/templates/chamados/painel_gestao.html:7`.
- A regra existente dá largura máxima de 100%, margem zero e reduz as margens internas da casca. `app/static/css/hasner-ponto.css:275-293`.
- A caixa da tabela Resolver já tem `overflow:auto`. Acrescentar altura limitada em função da viewport e cabeçalho sticky, com fundo opaco. A Central já contém caixa com altura calculada pela viewport. `app/templates/chamados/resolver.html:40-47`, `app/templates/chamados/painel_gestao.html:260-265`.
- Conferir quebra de textos longos, largura da barra de pílulas e `colspan` do estado vazio, atualmente seis. `app/templates/chamados/resolver.html:40-59`, `app/templates/core/_barra_gestao.html:62-67`.

A altura exata é decisão visual delegada pelo aval x_1, item (5). [nao verificado]

### (2) Colunas

A ordem pedida é Colaborador, Posto, Praça, Supervisor, Motivo, O que falta, Resposta, Dia, Esperando há, Folha e Outros casos. Cobrar recebe Chegou e viu. [nao verificado — literal de x_1]

| Coluna | Fonte e alteração |
|---|---|
| Colaborador | `caso.colab.nome`, já carregado. `app/chamados/services/resolver.py:43-54`. |
| Posto | `caso.posto`, já carregado. `app/chamados/services/resolver.py:43-54`. |
| Praça | `caso.praca`, já carregada. `app/chamados/services/resolver.py:43-54,72-75`. |
| Supervisor | Lote único de IDs de postos da página por `donos_dos_postos`. Ausência do dono significa “sem supervisor”. `app/colaboradores/services/estrutura.py:146-161`, `app/templates/core/painel_campo.html:61`. |
| Motivo | `motivo_do_modulo` e HE como motivo próprio. `app/chamados/catalogo/modulos.py:204-221`, `app/chamados/services/resolver.py:28`. |
| O que falta | Função comum extraída das frases da gaveta. Ver abaixo. `app/chamados/services/resolver_caso.py:216-249`, `app/chamados/services/resolver_he.py:69`. |
| Resposta | Última resposta da pergunta escolhida, com `ESCOLHA` para dropdowns. HE e Pedido recebem traço na lista. `app/chamados/services/resolver.py:29,148-163`. |
| Dia | O campo existente, incluindo a dica `Aberto em` quando não existe dia. `app/templates/chamados/resolver.html:55`. |
| Esperando há | Abertura, a pergunta da Resposta ou dia da HE, conforme o lado. `app/chamados/services/resolver.py:53-54,73-74,148-163`. |
| Folha | Competência exata do juiz C14 para chamados e competência do recorte original para HE. `app/chamados/juizes.py:2651-2673`, `app/chamados/services/resolver.py:63-75`. |
| Outros casos | `por_pessoa` já entrega o valor correto. `app/chamados/services/resolver.py:128-135`. |

#### 4.a. A função única de O que falta

A função pública comum pode nascer em `resolver_caso.py`, alimentada com fatos previamente carregados. A montagem dos formulários e avisos permanece em `do_caso`. `app/chamados/services/resolver_caso.py:216-272`.

| Motivo | Frase atual da gaveta | Aproveitamento |
|---|---|---|
| Batida | `_o_que_falta` lê `MARCO_DA_PERGUNTA` e combina os marcos. Produz “Falta o dia inteiro”, “Falta o intervalo”, “Falta a entrada” etc. | Reutilizar integralmente. `app/chamados/services/resolver_caso.py:24-29,57-67`, `app/chamados/juizes.py:996-1001`. |
| HE | `Fez {horas(minutos)} a mais do que a escala`. | Extrair a formatação da frase de `resolver_he.do_caso` e usar na função comum. `app/chamados/services/resolver.py:32-34`, `app/chamados/services/resolver_he.py:62-73`. |
| GPS | `Bateu às HH:MM, a N m do posto`, `Bateu, fora do posto` ou `Bateu, sem localização`. | Extrair a frase de `_do_gps`; deixar os atos nesse serviço. `app/chamados/services/resolver_caso.py:104-119`. |
| Ausência | `Ausência` ou `a.get_tipo_display()`, após identificar a ausência da pessoa e conferir a referência. | Extrair a identificação e o rótulo, sem carregar documento, gate e atos na lista. `app/chamados/services/resolver_caso.py:127-174`. |
| Escala e Pedido | `chamado.assunto or chamado.titulo`. | Aproveitar a expressão e conservar o ramo já existente de perguntas para a gaveta. `app/chamados/services/resolver_caso.py:225-238,250-257`. |
| Outros | Assunto ou título. | Conservar o tratamento residual. `app/chamados/catalogo/modulos.py:219-221`, `app/chamados/services/resolver_caso.py:225-226`. |

**O detalhe determinante da Batida.** A gaveta escolhe perguntas vivas ancoradas no chamado, usa as do dia aberto quando existem e, para dizer “Falta o dia inteiro”, verifica que nenhuma batida não retratada aparece naquele dia. `app/chamados/services/resolver_caso.py:48-67,228-239`.

Para a lista, carregar em lote:

1. Perguntas dos chamados representados na página, incluindo destino ou container da disputa, com decisões e relações necessárias ao C6. Agrupar pela mesma `chamado_que_lista`. `app/chamados/services/resolver_caso.py:48-54`, `app/chamados/services/fio.py:98-118`.
2. Vitalidade por `pergunta_viva` alimentada com a carga existente. O juiz aceita `carga` expressamente. `app/chamados/juizes.py:936-963`, `app/chamados/services/carga_pergunta_viva.py:67-109`.
3. Presença de batida não retratada, consultando o universo de `batidas_apuraveis` e o juiz `dias_das_batidas_identificadas`, ambos com leitura coletiva. Agrupar o resultado por pessoa e dia julgado. `app/ponto/turnos.py:2997-3029,3071-3075`.
4. Batidas GPS de todos os IDs de contexto da página e ausências referenciadas, cada família em uma carga. Conferir que pertencem à pessoa, como faz a gaveta. `app/chamados/services/resolver_caso.py:104-112,132-144`.

A função de frase deve receber esses fatos, sem consulta no seu corpo. A gaveta fornece os fatos que já leu e continua produzindo suas frases literais, inclusive a de exceção de batida fora do horário, a escolha de perguntas e os tratamentos residuais. `app/chamados/services/resolver_caso.py:225-249`, `app/chamados/tests/test_resolver_decide.py:404-456,483-510`.

**Não perder a Resposta da gaveta ao mudar a lista.** Hoje a lista esquerda da gaveta usa `c.resposta` ou título. Separar o valor de apresentação da lista do texto antigo da gaveta. HE e Pedido passam a mostrar traço somente na coluna nova. `app/t

[truncado em 20000 de 59138 caracteres]

## 26/12 06:58 · sessao 0a03537e1649 · CENTRAL-DE-ACAO-GAVETA · verificador · origem=Code

RESUMO: bloqueia 13 | fila 2 | commit 7877f8a54a7fca4b11c8ed0682be56004d32871d | proximo: primeira volta de cura dos bloqueios, seguida de releitura, suite inteira, bateria e selos de host | onde: app/chamados/views_resolver.py:229

## 1. Bloqueios

### B1 — A porta nova de exceção é mais permissiva que a original

**Classe:** bloqueio de permissão.

**Prova:** o detalhe original exige `ticket_id_glpi__isnull=True`. A gaveta procura o chamado somente pelo PK e pelo colaborador, confere o papel e a área, e chama a aprovação de exceção. Pode, portanto, aprovar uma batida usando um chamado vinculado ao GLPI, que a porta original recusaria. Existe produtor de chamados com esse vínculo. `app/chamados/views.py:392`, `app/chamados/views_resolver.py:229`, `app/chamados/services/abertura.py:116`.

A consequência pode ser uma batida criada com dados de um chamado que sequer é pedido de exceção. O serviço usa valores padrão quando faltam o tipo e a hora da tentativa. `app/chamados/services/acoes_chamado.py:30`.

**Destino:** reproduzir a guarda integral da porta original e testar o POST com um chamado GLPI produzido pela abertura da casa.

### B2 — Há recusas que deixam alterações gravadas

**Classe:** bloqueio por gravação parcial.

**Prova:** `corrigir_resposta` grava a nota de contraditório, a nova resposta e a trilha antes de tentar materializá-la. Se a materialização recusar, devolve `erro`, mas conserva a correção. Essa ação não pertence a `DESFAZ_NA_RECUSA`. A gaveta apresenta o erro e mantém o conteúdo anterior, inclusive a hora que já foi substituída. `app/chamados/services/acoes_disputa.py:427`, `app/chamados/services/acoes_disputa.py:456`, `app/chamados/services/acoes_disputa.py:471`, `app/chamados/views_resolver.py:38`, `app/templates/chamados/partials/_js_resolver.html:194`.

Também existe uma modalidade de validação que devolve `aviso` informando que a validação ficou registrada, mas o ponto não foi gravado. A hipótese do dossiê de que as demais portas são tudo ou nada é falsa. `app/chamados/services/acoes_disputa.py:46`, `app/chamados/services/validacao.py:929`.

**Destino:** acertar a fronteira do ato da Resolver, preservando o comportamento dos chamadores antigos e a trilha legítima da recusa. Testar a falha depois da correção efetivamente gravada.

### B3 — O rollback da exceção alcança o banco, mas deixa efeitos externos possíveis

**Classe:** bloqueio por efeito sem volta.

**Prova:** a aprovação pode anexar uma selfie antes de tentar encerrar o chamado. Esse anexo é um `ImageField` e passa por `save()`. A transação externa desfaz a referência no banco, sem desfazer automaticamente o arquivo armazenado. Há produtor real do contexto com a foto. `app/ponto/services/triagem_batida.py:379`, `app/chamados/services/acoes_chamado.py:59`, `app/ponto/registro_batida.py:460`, `app/ponto/registro_batida.py:387`, `app/ponto/models.py:83`.

A mesma aprovação chama `push_colaborador` dentro da transação da gaveta. O envio percorre as assinaturas individualmente, antes do commit. Uma falha posterior não desfaz aviso já entregue. `app/chamados/services/acoes_chamado.py:75`, `app/chamados/push_utils.py:34`, `app/chamados/views_resolver.py:264`.

Há ainda caminho síncrono da escrita da batida até emissão de cobrança pelo cartório, que pode enviar push. A ocorrência concreta desse efeito numa recusa da gaveta permanece [nao verificado]. `app/ponto/signals.py:168`, `app/ponto/services/cartorio.py:2136`, `app/ponto/management/commands/detectar_ausencias.py:790`.

O teste atual de rollback da exceção verifica batida, estado e notas. Não cobre a selfie nem os efeitos externos. `app/chamados/tests/test_resolver_decide.py:358`.

**Destino:** garantir que a recusa desfaça também os efeitos externos sob responsabilidade do ato.

### B4 — Estado primeiro ainda permite decidir sobre uma fotografia vencida do chamado

**Classe:** bloqueio de concorrência.

**Prova:** a resposta livre carrega o chamado antes do atomic. Na transição para estado encerrado, `transicionar()` julga o estado da instância carregada. A releitura sob trava existente nesse método destina-se às transições para estados vivos. A trava de escrita é adquirida mais tarde. `app/chamados/services/fio.py:1084`, `app/chamados/services/fio.py:1118`, `app/chamados/models.py:143`, `app/chamados/models.py:325`.

Sequência possível pelo código: A lê um chamado aberto. B encerra ou cancela o chamado. A prossegue usando o estado aberto que leu, podendo sobrescrever o desfecho e registrar a resposta como sucesso. O catálogo considera `cancelado` e `superado` terminais absolutos. `app/chamados/catalogo/motor.py:98`, `app/chamados/catalogo/motor.py:139`.

A captura de `UniversoMudouSobATrava` funciona quando a exceção é levantada. Ela não detecta por si só essa mudança de estado. `app/chamados/services/fio.py:1130`.

**Destino:** conferir a vigência do estado pela trava da casa antes do encerramento, com teste de duas operações concorrentes. [nao verificado]

### B5 — A ciência da HE alcança dias que o botão já não deveria decidir

**Classe:** bloqueio por alteração de decisão com impacto financeiro.

**Prova:** o formulário de ciência em lote é montado com os dias pendentes dentro do período. O POST, porém, reconstrói um mapa de minutos de **todos** os dias de HE presentes nos calendários, incluindo os decididos. O período apresentado não participa da validação do POST. `app/chamados/services/resolver_he.py:80`, `app/chamados/services/resolver_he.py:93`, `app/chamados/views_resolver.py:280`.

Se outro admin autorizar um dos dias enquanto ainda houver pendência na competência, o lote antigo pode substituí-lo por `nao`. A porta admite a troca entre estados e grava a nova decisão. `app/ponto/portas/he.py:218`, `app/ponto/portas/he.py:228`, `app/ponto/portas/he.py:280`.

Além disso, datas inválidas são descartadas antes de chegarem ao serviço. Um lote contendo uma data válida e outra inválida pode retornar sucesso sem nomear a inválida. `app/chamados/views_resolver.py:47`, `app/chamados/views_resolver.py:280`.

Os minutos vêm efetivamente do retrato. O defeito está na elegibilidade do ato e no silêncio sobre entradas descartadas. `app/chamados/services/resolver_he.py:93`, `app/chamados/services/resolver_he.py:111`.

**Destino:** prender a ciência ao universo apresentado e reconferir os dias sob a autoridade da decisão. Nomear cada entrada recusada.

### B6 — A gaveta ainda mistura conteúdo de casos e omite a fala necessária

**Classe:** bloqueio dos itens 1, 4 e 5 do aval.

**Prova:**

- A seção `Resposta` lê todas as perguntas respondidas daquele colaborador na data, independentemente do chamado aberto. Assim, abrir GPS ou HE pode exibir respostas de outro problema do mesmo dia. `app/chamados/services/resolver.py:235`, `app/templates/chamados/partials/_resolver_pessoa.html:112`.
- O ramo GPS monta frase e atos, sem carregar a conversa do chamado. A fala do colaborador que justifica a localização, prevista no desenho, pode ficar invisível. `app/chamados/services/resolver_caso.py:240`, `app/chamados/services/resolver_caso.py:254`.
- A proposta de escala é a primeira proposta viva da pessoa. O serviço fornece `chamados_resolvidos`, mas a gaveta não verifica se o chamado aberto está entre eles. `app/chamados/services/proposta_no_fio.py:72`, `app/chamados/services/resolver_caso.py:198`.
- No GET com `olhar`, um dia decidido de HE pode ser escolhido mesmo quando o lado ou motivo recebido é outro. A seleção especial verifica somente chave, estado e período. `app/chamados/views_resolver.py:186`, `app/chamados/services/resolver_he.py:45`.
- A distância e a batida principal são mostradas, mas a quantidade de ocorrências agrupadas prometida no dossiê não aparece. O produtor agrega ocorrências no mesmo chamado. `app/ponto/services/geofence.py:367`, `app/chamados/services/resolver_caso.py:104`.

**Destino:** completar a apresentação pelo caso selecionado, usando a identidade e as autoridades já existentes.

### B7 — `gps_ausente` foi desenhado e testado fora da rota que deveria entregá-lo

**Classe:** bloqueio de entrega obrigatória, item 4.

**Prova:** `gps_ausente` permanece módulo de auditoria. Seu verbo é `None`, e a lista da Resolver descarta tudo que não possui lado de trabalho. A gaveta contém a apresentação, mas não consegue chegar a ela pela lista. `app/chamados/catalogo/natureza.py:21`, `app/chamados/catalogo/natureza.py:43`, `app/chamados/catalogo/natureza.py:64`, `app/chamados/services/resolver.py:37`.

O teste reconhece expressamente essa condição e chama `do_caso()` diretamente, tanto sem batida quanto com batida. `app/chamados/tests/test_resolver_decide.py:489`.

**Destino:** resolver a incompatibilidade entre a entrega literal do item 4 e a proibição de mudar a regra de verbo da Central. Se a intenção for manter o registro fora da fila, é necessária a confirmação do alcance do item 4 pelo Ronald.

### B8 — A troca de plantão oferece uma saída pela ficha antiga

**Classe:** bloqueio dos itens 8 e Proibido.

**Prova:** dentro da troca aberta pela Resolver existe o botão **Ver o calendário**. Ele carrega `calendario_ponto` sem `na_gaveta`, mirando o corpo do drawer. O JS redireciona a troca desse conteúdo para `data-troca-lugar`, mas esse lugar fica fora de `[data-espelho]`. `app/templates/ponto/partials/_troca_de_plantao.html:46`, `app/templates/chamados/partials/_js_resolver.html:298`, `app/templates/chamados/partials/_js_resolver.html:304`, `app/templates/chamados/partials/_resolver_pessoa.html:143`.

O calendário resultante conserva os links legados do chamado e da ausência. Seus formulários também ficam fora da interceptação que deveria fazer o retorno à Resolver. `app/colaboradores/views.py:2240`, `app/templates/colaboradores/partials/_calendario_grade.html:110`, `app/templates/colaboradores/partials/_calendario_grade.html:121`, `app/templates/chamados/partials/_js_resolver.html:205`.

**Destino:** o calendário acessado pela troca deve conservar a origem da Resolver e usar o mesmo mecanismo de retorno do espelho.

### B9 — O retrato assinado acerta a diferença individual, mas a lista pode ficar mentindo

**Classe:** bloqueio de contador e universo, LEIS-UI L1.

**Prova:** há três sequências distintas.

1. A lista é montada, outro admin resolve o único caso de uma pessoa, e o primeiro admin abre essa pessoa. `abrirPessoa()` não envia o retrato contado pela lista nem chama `atualizarLista()`. A gaveta abre vazia, e a linha e as pílulas permanecem antigas. `app/templates/chamados/partials/_js_resolver.html:50`, `app/templates/chamados/partials/_js_resolver.html:121`.
2. Uma decisão afeta várias pessoas. Aceitar folga de um template reconcilia chamados de todos os colaboradores daquele template. A diferença da gaveta abrange apenas a pessoa aberta. As outras linhas e pílulas permanecem antigas. `app/chamados/services/limbo_folgas.py:90`, `app/chamados/services/resolver.py:166`, `app/chamados/views_resolver.py:181`.
3. O admin fecha a gaveta durante um POST e abre outra pessoa. Quando a resposta chega, `reler()` abandona a atualização se a seção anterior já saiu do DOM. A escrita pode ter ocorrido sem atualizar a lista. `app/templates/core/_drawer_generico.html:22`, `app/templates/chamados/partials/_js_resolver.html:121`, `app/templates/chamados/partials/_js_resolver.html:188`.

Uma pessoa que saiu também pode ganhar novo caso posteriormente. O cliente removeu sua linha e não possui caminho para reinseri-la mediante a diferença de outra pessoa. `app/templates/chamados/partials/_js_resolver.html:106`.

**Destino:** garantir a atualização do universo atingido pelo ato e reconciliar o primeiro acesso com o retrato contado, sem recarregar a lista a cada decisão.

### B10 — A próxima página pode pular pessoas vivas

**Classe:** bloqueio do item 9.

**Prova:** a paginação usa números de página sobre a lista corrente. Ao resolver pessoas, o navegador retira linhas, mas o link seguinte continua sendo o número calculado antes das decisões. `app/chamados/views_resolver.py:150`, `app/templates/chamados/resolver.html:68`, `app/templates/chamados/partials/_js_resolver.html:65`.

Exemplo derivado desse caminho. Com 101 pessoas, resolver as 50 da primeira página deixa 51. O link antigo para a página 2 abre somente a última das 51, pulando as 50 primeiras remanescentes.

O teste atual confirma apenas que o endereço antigo foi copiado corretamente. `app/core/tests/test_smoke_resolver.py:228`.

**Destino:** testar a passagem real entre páginas depois da retirada de linhas e preservar a próxima pessoa da ordem original.

### B11 — A entrega visual está incompleta, inclusive a espera obrigatória

**Classe:** bloqueio dos itens 1, 3, 8 e 10h.

**Prova:**

- A espera aparece no submit do formulário de filtros. As pílulas navegam diretamente por `location.href` e não acionam essa espera. `app/templates/chamados/resolver.html:13`, `app/templates/core/_barra_gestao.html:70`.
- O desenho aprovado traz quantidade de casos, posto, escala e período no cabeçalho da pessoa. A gaveta não desenha esse quadro. Seu cabeçalho genérico contém apenas o título da pessoa. `app/templates/core/_drawer_generico.html:6`, `app/templates/chamados/partials/_resolver_pessoa.html:4`.
- Nos casos de GPS, Batida, Ausência e Escala, o espelho aprovado está ao lado da decisão. O código coloca o espelho depois dos atos, dentro da mesma coluna. `app/templates/chamados/partials/_resolver_pessoa.html:141`.
- As decisões desabilitam os botões e marcam `aria-busy`, mas não apresentam indicação visual de processamento durante a espera. `app/templates/chamados/partials/_js_resolver.html:179`, `app/docs/LEIS-UI.md:56`.

**Destino:** aderir ao desenho aprovado e completar a indicação de espera, sem redesenhar a ficha existente.

### B12 — Os testes não cumprem integralmente o PRONTO do navegador [nao verificado]

**Classe:** bloqueio de certificação.

**Prova:** o teste de HE executa o POST pelo cliente Django antes de abrir Chromium. No navegador, substitui `window.fetch` e devolve as respostas previamente coletadas. O clique testa o JS e os campos enviados, mas não executa aquele POST no servidor. `app/core/tests/test_smoke_resolver.py:140`, `app/core/tests/test_smoke_resolver.py:299`, `app/core/tests/test_smoke_resolver.py:324`.

Para GPS há três verificações independentes:

- Aceitar pela porta Django. `app/chamados/tests/test_resolver_decide.py:64`.
- Coordenadas e distância no HTML. `app/chamados/tests/test_resolver_decide.py:1126`.
- Desenho do mapa com um objeto Google Maps simulado. `app/chamados/tests/test_resolver_decide.py:1342`.

Falta o percurso completo de aceitar o GPS de 405 m e abrir a próxima pessoa pelo clique real. O percurso de finalização no navegador usa Batida. `app/core/tests/test_smoke_resolver.py:338`.

Também faltam o POST de troca efetivamente executado a partir da gaveta e a decisão pelo espelho real. O teste do espelho monta manualmente os formulários e simula `fetch` e `abrirDrawer`. `app/chamados/tests/test_resolver_decide.py:1029`, `app/chamados/tests/test_resolver_decide.py:1235`.

**Destino:** completar os casos de origem no navegador conectado às portas de teste, incluindo as decisões e recusas obrigatórias. Manter os testes unitários existentes como cobertura complementar. [nao verificado]

### B13 — Restaram campos e um componente sem uso produtivo

**Classe:** bloqueio de limpeza no mesmo commit, pelo PRINCÍPIO 7b e L-111. [nao verificado]

**Prova:**

- O campo `url` dos casos preserva o endereço da Gestão de HE que era consumido pelo antigo `onde_resolver`. O novo caminho gera o endereço de decisão separadamente. `app/chamados/services/resolver.py:43`, `app/chamados/services/resolver.py:74`, `app/chamados/views_resolver.py:224`.
- `casos_contados` é entregue como contexto adicional, embora a gaveta utilize o retrato assinado `contados`. Os consumidores encontrados do campo adicional são testes. `app/chamados/views_resolver.py:220`, `app/chamados/tests/test_resolver_decide.py:244`.
- O ramo de campo `caixa` do formulário existe somente para o teste que fabrica esse formulário. Nenhum dos atos produtivos construídos por `resolver_caso` ou `resolver_he` o utiliza. `app/templates/chamados/partials/_resolver_pessoa.html:124`, `app/chamados/tests/test_resolver_decide.py:1074`.
- A docstring ainda descreve a tela como sombra e só leitura, embora o arquivo possua as duas rotas POST. `app/chamados/views_resolver.py:1`, `app/chamados/views_resolver.py:245`, `app/chamados/views_resolver.py:276`.

**Destino:** retirar os resíduos da implementação substituída e atualizar a documentação local.

---

## 2. Fila — comportamentos anteriores

| Classe | Achado e prova | Destino |
|---|---|---|
| F1 — fila | Perda de permissão de ausência. A porta devolve 302 sem mensagem. A gaveta mostra “Sessão expirada ou página velha. Recarregue (F5)” e conserva o caso. O POST foi recusado pela permissão original. `app/ponto/views.py:2786`, `app/ponto/views.py:2891`, `app/templates/chamados/partials/_js_resolver.html:154`. | Esmero da mensagem da porta antiga. |
| F2 — fila | Corroborar e realocar não exigem que o chamado permaneça no estado em que o botão apareceu. As portas originais decidem pelo vínculo e pelo destino. A gaveta usa essas mesmas portas. `app/chamados/views.py:477`, `app/chamados/views.py:488`, `app/escala/regua_defesa.py:321`, `app/escala/regua_defesa.py:645`. | Esmero das portas antigas, por escopo próprio. |

Os dois comportamentos estavam nas portas existentes, cuja regra o aval manda conservar. O terceiro ponto levantado, `gps_ausente`, é B7 porque há entrega expressa e ainda inalcançável. `app/chamados/catalogo/natureza.py:21`, `app/chamados/tests/test_resolver_decide.py:489`.

---

## 3. Conferência das permissões

| Ato | Verificação na fonte |
|---|---|
| Acesso às duas rotas novas | Exigem POST, login, gestor e `ver_saude_sistema`. `app/chamados/views_resolver.py:41`, `app/chamados/views_resolver.py:245`, `app/chamados/views_resolver.py:276`. |
| GPS, pergunta e resposta livre | O fio confere área e chamado da pessoa do endereço. `app/chamados/services/fio.py:908`, `app/chamados/services/fio.py:934`, `app/chamados/services/fio.py:1084`. |
| Proposta | Permissão original da intenção `editar_escalas`, recálculo da assinatura e vínculo. `app/chamados/services/proposta_no_fio.py:124`, `app/chamados/services/proposta_no_fio.py:158`. |
| HE | A permissão `autorizar_he` é conferida na própria porta, inclusive para ciência. `app/ponto/portas/he.py:194`, `app/ponto/portas/he.py:280`. Ressalva B5. |
| Ausência | As portas conferem `editar_ausencias`. A gaveta procura a ausência e a raiz pelo colaborador do chamado. `app/ponto/views.py:2079`, `app/ponto/views.py:2786`, `app/chamados/services/resolver_caso.py:134`. |
| Detalhe | Gestor e área são conferidos na porta de hoje. `app/chamados/views.py:396`, `app/chamados/views.py:457`. Ressalvas B1 e F2. |
| Cobrar | Guarda `gerir_chamados`, área, competência entregue e throttle diário. `app/chamados/views_cobrar.py:24`. |
| Troca | Exige as ações de escala e ausência, e verifica a visibilidade tanto do colaborador quanto da contraparte. `app/ponto/views_troca_de_plantao.py:38`, `app/ponto/views_troca_de_plantao.py:96`. |
| Resolver dia | A porta confere `regularizar_batida` e o alvo. `app/ponto/views.py:3580`. |

Há ainda botões herdados do espelho cuja visibilidade é mais ampla que a autorização final. `Cobrar este dia` exige a área de supervisão na porta. Algumas opções F1A exigem permissões adicionais. O partial original as exibe pelo contexto do calendário. Integrar a guarda de cada ato na gaveta faz parte da cura de B1. `app/templates/ponto/partials/_veredito_dia.html:15`, `app/templates/ponto/partials/_veredito_dia.html:62`, `app/chamados/views_cobrar.py:349`, `app/ponto/views.py:3603`.

## 4. Dado de saúde

Não encontrei ampliação de acesso ao documento, CID ou texto médico para a mesma conta que já abre o fio e o detalhe.

- O documento é oferecido somente com `

[truncado em 20000 de 35704 caracteres]

## 26/12 06:52 · sessao 7de900d2a3cc · PERGUNTA-CHEGOU-E-VIU · verificador · origem=Code

RESUMO: verde | fila 0 | commit 6830497063cbc0b0ff4a645042cd9598430d1361 | proximo: colher RED, controle com vizinhos, ruff, mutantes, suite inteira e selos de host; depois leitura final por outro opus | onde: app/chamados/services/pergunta_no_aparelho.py:56

**Laudo da volta.** Nenhum bloqueio ou saldo identificado nos três pontos autorizados, pelo critério do PRINCÍPIO 7b (CLAUDE.md:162-173).

1. **Letra b), cumprida.** O `Greatest('chegou_em', agora)` decide no próprio UPDATE, usando a chegada da linha efetivamente gravada. Se outro aparelho inserir a chegada entre a leitura e a escrita, a inserção conflitante é ignorada e o UPDATE considera a chegada vencedora. A partir de linhas válidas, não encontrei caminho que produza `viu_em < chegou_em`. (app/chamados/services/pergunta_no_aparelho.py:45-56)

2. **Primeiras horas preservadas.** A chegada somente entra por inserção, com conflito ignorado e unicidade por pergunta. A exibição somente preenche `viu_em` quando nulo. Isso preserva os dois campos nas sucessivas ordens de acesso e nas chamadas concorrentes. (app/chamados/services/pergunta_no_aparelho.py:46-56; app/chamados/models.py:5607)

3. **Travas e consultas preservadas.** O UPDATE mantém a tabela, os filtros e os campos escritos. A expressão utiliza uma coluna da própria linha. A leitura de `PerguntaDisputa` continua sem `select_for_update`, e a chave continua sem restrição referencial no banco. Nenhuma nova aquisição de trava foi introduzida pelo diff entregue. A ordem física das travas em execução está [nao verificado]. (app/chamados/services/pergunta_no_aparelho.py:47-56; app/chamados/migrations/0062_pergunta_no_aparelho.py:17-18)

4. **RED corretamente formulado.** O teste por Avisos exercita duas perguntas na mesma tela, com chegadas respectivamente anterior e posterior ao acesso. O outro teste intercala uma chamada ao escritor real, gravando chegada às 07:03 durante a exibição das 07:02. (app/chamados/tests/test_pergunta_chegou_e_viu.py:129-143,359-374)

   Pela leitura das asserções, os três mutantes da letra b) são distinguíveis:

   | Cura errada | Asserção que a rejeita |
   |---|---|
   | Hora do acesso crua | Chegada 07:03, acesso 07:02, exibição esperada 07:03 |
   | Menor das duas | Exibição esperada posterior à chegada da pergunta mais cedo |
   | Sempre a chegada | Exibição esperada às 07:03 no caso de origem, cuja chegada foi 07:02 |

   Referências: app/chamados/tests/test_pergunta_chegou_e_viu.py:113-143,359-374. Resultado efetivo dos mutantes [nao verificado].

5. **Casos anteriores preservados.** O caso de origem continua exigindo 07:02/07:03. O teste das cinco portas continua exigindo horas iguais para quem abre diretamente uma porta de exibição. (app/chamados/tests/test_pergunta_chegou_e_viu.py:113-150)

6. **B023 corrigido adequadamente.** `partial` fixa os argumentos em cada iteração, eliminando a captura tardia. A transação principal continua segurando a pergunta enquanto outra conexão executa cada uma das três portas, com `lock_timeout` de um segundo, conferência das horas e dos erros engolidos. (app/chamados/tests/test_pergunta_chegou_e_viu.py:12,417-432,453-473)

7. **Fio de mentira corrigido adequadamente.** O `Mock()` fornece somente a função ausente, cujo retorno é descartado pelo montador. As asserções sobre a testemunha indisponível continuam presentes. O outro montador em memória usa `com_explicacao=False`. O teste do detalhe em memória passa `headers={}`, saindo antes da anotação. Não identifiquei outro consumidor em memória que precise do mesmo nome. (app/folha/tests/test_os6_botao_do_dia_c2.py:176-185,300-328; app/chamados/services/fio.py:711-712; app/folha/tests/test_os6_botao_do_dia_c5.py:130; app/ponto/tests/test_saida_noturna_c48_sem_banco.py:207-210; app/chamados/views.py:426-427)

8. **Escopo respeitado.** Pelo anexo x_1, a volta contém a expressão do UPDATE, os testes correspondentes, a correção do B023 e o nome ausente no módulo de mentira. Nenhuma alteração adicional de tela, resposta, modelo, migration, selo, catraca ou allowlist consta desse diff. A confirmação independente do histórico Git está [nao verificado], pois a cópia não contém o repositório Git. [nao verificado]

9. **Documentação coerente.** O cabeçalho explicita a regra da maior hora. O modelo conserva a descrição das primeiras horas imutáveis, embora seu docstring isolado não detalhe a normalização. A frase do admin apresenta diretamente os valores gravados, em hora local. (app/chamados/services/pergunta_no_aparelho.py:8-10,74-83; app/chamados/models.py:5603-5609)

10. **Intervalo entre merge e recarregamento.** O modelo é acessado pelo módulo dentro da operação protegida. A ausência da classe no módulo antigo resulta em erro registrado, com a resposta preservada. `Greatest` não introduz dependência de atributo novo naquele modelo. O teste existente cobre a ausência da classe durante a importação tardia e os acessos subsequentes. (app/chamados/services/pergunta_no_aparelho.py:19-36,45,62-69; app/core/observ.py:86-91; app/chamados/tests/test_pergunta_chegou_e_viu.py:298-310)

11. **Defeito novo, órfão e ciclo de importação.** Não identifiquei nenhum introduzido pela volta. O import acrescentado é de Django, o retorno ao fio ocorre dentro de função e o `CASCADE` ORM permanece. O escritor continua declarado na porta existente. (app/chamados/services/pergunta_no_aparelho.py:19,64; app/chamados/models.py:5607; app/core/portas.py:246)

**Portões pendentes:** RED executado, vizinhos, ruff, mutantes, suite inteira, selos de host e leitura final [nao verificado]. O verde deste laudo é da leitura estática da volta. [nao verificado]

## 26/12 06:51 · sessao 65c19bb96b83 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 9 | proximo: fechar o portao do candidato | onde: x_1_aval.txt:7 [nao verificado]

## DIVERGENCIA

Nenhuma regra viva contrariada sem dispensa. O aval autoriza uma fatia específica da DIA, preservando as demais restrições da obra. (x_1_aval.txt:1; CLAUDE.md:208-215)

## OBSERVACAO

**1. Item (1) — ORDEM. Conforme.**

- A prioridade cabe no marcador existente `ORDEM-VIVA-1912-1012`. Continua valendo a precedência das obras que essa ordem põe na frente. (app/docs/BACKLOG.md:8-10; app/docs/CORTES.md:938-947)
- A próxima vaga é a próxima vaga elegível. A sombra continua reservada ao pouso que aguarda ensaio, conforme o item (6) expressamente preservado. (app/docs/CORTES.md:2066; x_1_aval.txt:1)

**2. Item (2) — Conta do dia reunido. Conforme.**

- L-031 determina que o suprimido de até 10 minutos não indeniza. Acima disso, indeniza-se o suprimido inteiro. O motor já implementa essa conta. (app/docs/LEIS.md:80; app/ponto/motor_calculo_v2.py:3214-3223)
- L-084 continua julgando as duas pontas externas do turno. A reunião correta do turno pode mudar legitimamente o resultado dessa avaliação. (app/docs/LEIS.md:118; app/ponto/motor_calculo_v2.py:2321-2338)
- O TETO-PAUSA-BATIDA já contempla o dia com turno único e pausa batida descontada. Reunir corretamente o turno permite que a regra existente o alcance. (app/ponto/motor_calculo_v2.py:1155-1180)
- As perguntas pendentes sobre trabalhado e pontualidade recebem dispensa expressa de segurar esta cura. Continua proibido criar regra para respondê-las. (x_1_aval.txt:6,10; app/docs/LEIS.md:140)

**3. Item (3) — Portão. Conforme, mensurável sem gravação.**

O pareador é puro. A porta mensal permite calcular inclusive o devido das competências guardadas em memória, com `somente_leitura=True`, `calcular_devido=True` e `lavrar_dias_pagos=False`. (app/ponto/turnos.py:1177-1201; app/ponto/services/fechamento.py:654-681,755)

Para cumprir integralmente L-110 e L-114, o contrato deve explicitar as propriedades fixas:

- Partes somam o total.
- Idempotência.
- Previsto independente do realizado.
- Todos os leitores concordam.

A certificação final exige também a bateria de casos pela regra em banco de teste. O portão do candidato definido pelo aval permanece válido. (app/docs/LEIS.md:138,159; CLAUDE.md:39-45)

**4. Item (3) — Zona inviolável. Conforme.**

`app/ponto/turnos.py` pode receber a cura. A alteração do motor exige aval explícito do Ronald, exatamente como o texto determina. O universo de batidas apuráveis e a catraca permanecem obrigatórios. (x_1_aval.txt:7; CLAUDE.md:123,137-143,193-196)

**5. Item (4) — Construção. Conforme.**

RED prévio, censo de leitores, verificador Codex, suite inteira, selos, mutantes e opus final atendem ao rito de mão única. O dossiê completo continua exigível antes do construtor. (CLAUDE.md:163-178; .claude/skills/fila-e-dossie/SKILL.md:32-34; .claude/skills/cura-e-selos/SKILL.md:38-56)

O teto de duas voltas está expressamente fixado para esta fatia. (x_1_aval.txt:8; CLAUDE.md:277-281)

**6. Item (4) — Regravação. Conforme.**

O POUSO-REGRAVA exige regravar, no mesmo marco, as competências afetadas que estejam sem TXT vigente, sem tranca, fora da guarda e sem holerite publicado. (app/docs/CORTES.md:1342; .claude/skills/dinheiro-e-exportacao/SKILL.md:32-37)

| Competência | Tratamento | Base |
|---|---|---|
| 09 | Intocada, com hash antes/depois | app/ponto/services/fechamento.py:39-44 |
| 10 | Fora da regravação pelo holerite publicado | app/docs/CORTES.md:1346-1347 |
| 11, 12 e 01/2027 | Regravar as afetadas que satisfaçam todas as condições de elegibilidade | app/docs/CORTES.md:1342 |

Antes de regravar, gerar a foto de reversão por colaborador e conferir as condições de elegibilidade. O DIFF antecipado não é portão adicional para competência aberta pelo ESPELHO-ONLINE. No ato, gerar a lista dos alterados. Depois, provar a frota, medir a porta, registrar os retidos e o resultado de emissão. (​.claude/skills/dinheiro-e-exportacao/SKILL.md:22-37; app/docs/CORTES.md:1343-1348)

**7. Item (5) — Prazo. Conforme.**

O aviso de 29/12 às 18h preserva a continuidade da obra e permite ao Ronald decidir sobre os nove dias antes do TXT. (x_1_aval.txt:9; CLAUDE.md:197-202)

**8. Proibido e cortes anteriores. Conforme.**

Encontrei cortes pertinentes que permanecem aplicáveis:

- **PAUSA-DESLOCADA:** preservar jornadas genuinamente separadas, a exigência de saída posterior e a autoridade da ata. (app/ponto/tests/test_pausa_deslocada.py:28-60; app/docs/BACKLOG.md:1276)
- **TOLERANCIA-INTRA-10:** continua vigente a tolerância de 10 minutos. (app/docs/CORTES.md:1059)
- **TETO-PAUSA-BATIDA:** seus controles continuam válidos. O BACKLOG confirma o pouso da cura anterior. (app/docs/CORTES.md:1071-1074; app/docs/BACKLOG.md:2961)
- **DIA-CAUSAS-F-H-B:** as causas encerradas continuam fora desta autorização. (app/docs/CORTES.md:1531,2061)

Nenhum desses cortes exige impedir a cura específica autorizada pelo novo aval. (x_1_aval.txt:1,6-10)

**9. IMPACTO, CASO-DE-ORIGEM e PRONTO. Conferem, com complemento de contabilização.**

| Número | Conferência |
|---|---|
| 27 dias de pagamento excessivo | Confere |
| 17 pessoas | Confere para esses 27 dias |
| 1.573 min pagos a mais | Confere por arredondamento de 1.572,6 |
| Comp. 12 — 7 pessoas, 9 dias, 540 min | Confere |
| col450, 06/12 — pausa de 66,5 min, paga 60, devido zero | Confere |
| col788, 19/12 — devido 12min27s | Confere com 12,4 min na precisão do aval |

Fonte dos números: x_4_resultado.md:7-36.

Incluindo o caso contrário da col788, o universo do portão soma **28 dias e 18 pessoas**. Convém explicitar esse total no contrato. (x_4_resultado.md:35-36)

O Pronto de produção cabe como confirmação operacional do resultado após pouso. A certificação pela bateria de casos e pelas propriedades fixas continua obrigatória. (app/docs/LEIS.md:138,159; CLAUDE.md:46-49)

## NAO VERIFICADO

- Registro dos avais PAUSA-ANTES-DO-TXT e QUATRO-RESPOSTAS na cópia. Conferência feita pelos anexos fornecidos. [nao verificado]
- Resultado individual dos 23 acertos do candidato, col444, col859 e os demais dias da `ficha_mudadas`. [nao verificado]
- Cadastro integral, batidas e leitura independente dos 12 dias restantes. [nao verificado]
- Situação atual dos TXT, trancas, holerites, portas e disponibilidade da sombra em produção. [nao verificado]

**Conclusão:** todos os itens podem seguir nos limites do aval. A construção fica condicionada ao fechamento integral do portão do item (3). (x_1_aval.txt:7)

## 26/12 06:49 · sessao b0ee430bc011 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | dias pela lei 23 de 28 | motor sim: 3 dias | proximo: decisao Ronald sobre lista ao DP e bateria v3 | onde: app/ponto/motor_calculo_v2.py:3679

# DIA-DA-BATIDA-JUIZ-UNICO — Contrato da etapa 1

**O portão não fecha.** O x_3 cura a pausa paga em 23 dos 28 dias. Em três dos cinco restantes, a jornada já foi reunida corretamente e o erro restante nasce dentro do motor. Nos dois dias da col868, falta a resposta efetiva da ata para localizar completamente a causa. A alteração adicional da col444 é devida pela lei. `x_2_os_28_dias.md:5-34` (anexo), `app/ponto/motor_calculo_v2.py:3663-3690`, `app/docs/LEIS.md:80`.

O impedimento de alterar o motor continua vigente. `CLAUDE.md:122-123`, `app/docs/CORTES.md:2061-2066`.

## 1. Onde mora a causa

### O caminho real até a pausa paga

| Etapa | Autoridade ou leitor | Código |
|---|---|---|
| Batidas que entram na apuração | `batidas_apuraveis`, excluindo retratadas | `app/ponto/turnos.py:2997-3030` |
| Fechamento por vínculo | `apurar_por_fatia` | `app/ponto/services/fechamento.py:254-258,400-424` |
| Alimentação do pareador | `turnos_via_autoridade`, marcos do DNA e papel da ata | `app/ponto/motor_calculo_v2.py:509-563` |
| Geometria da jornada | `parear_turnos` | `app/ponto/turnos.py:1177-1511` |
| Identificação e duração da pausa | `_pares_marcados` e `intervalos_do_turno` | `app/ponto/turnos.py:781-871,485-529` |
| Entrega dos intervalos ao motor | `periodos_de_turnos` | `app/ponto/adaptador_motor.py:36-82` |
| Eventual substituição pela ata | `_periodos_pelo_marco` | `app/ponto/motor_calculo_v2.py:659-778` |
| Valoração da pausa | `Motor12x36.calcular_periodo` ou `MotorComercial.calcular_periodo` | `app/ponto/motor_calculo_v2.py:3192-3230,3663-3690` |
| Soma e rubrica de folha | Agregação dos períodos, fechamento e export | `app/ponto/motor_calculo_v2.py:399`, `app/ponto/services/fechamento.py:1289`, `app/folha/export.py:462` |

### Famílias dos 28 dias

| Família observada no x_2 | Dias | Local da causa |
|---|---:|---|
| Dois pares passam a um e a pausa paga fica certa | 22 | A separação acontece quando a ida fecha o turno em `turnos.py:1498` e a volta abre outro em `:1426`. |
| Dois pares passam a um, mas a pausa paga continua errada | 3 | Mesma separação, seguida de divergência na valoração em `motor_calculo_v2.py:3666-3690`. |
| Um par continua um, passando a reconhecer a pausa | 1 — col502 | A resposta interna da pausa muda. O ramo individual percorrido está [nao verificado]. |
| Um par continua um, sem reconhecer a pausa | 2 — col868 | O defeito remanescente está no papel, na composição ou na entrega do intervalo. O ramo individual está [nao verificado]. |

Fonte das contagens `x_2_os_28_dias.md:5-32` (anexo). Os arquivos `turnos.py` e `motor_calculo_v2.py` acima estão em `app/ponto/`.

No pareador, três condições explicam a separação de uma pausa deslocada.

- A ida à pausa está próxima de uma borda externa. A condição `_ds_pd > 90` impede reconhecer a continuidade. `app/ponto/turnos.py:1474`.
- A volta está próxima de uma borda externa. `_dn > 90` impede reconhecer a continuidade ou absorver a volta. `app/ponto/turnos.py:1416-1420,1480`.
- A última saída seria absorvida como intervalo pela proximidade de um marco. O veto `not _absorvivel(_nx2)` impede usá-la como prova de continuidade. `app/ponto/turnos.py:1234-1239,1482`.

Essas condições são demonstráveis pelo código. A distribuição exata das três causas entre os 22 dias sem batidas detalhadas no anexo está [nao verificado].

## 2. Os cinco dias divergentes e o dia adicional

### col263 — 24/08 — competência 09

Marcas fornecidas: `08:50:54 E — 16:12:34 S — 17:12:22 E — 19:00:39 S`.

- A ida está a 47min26s do fim cadastrado, 17:00. A proximidade da borda vence a do intervalo e impede o ramo de continuidade. `app/ponto/turnos.py:1365-1377,1474`.
- Hoje paga 60 minutos, porque o primeiro período supera seis horas e chega à conta sem intervalo. `app/ponto/motor_calculo_v2.py:3674-3690`.
- Pausa efetivamente tirada: **59min48s**.
- Pela lei: `60 − 59,8 = 0,2`. Dentro da tolerância. **Devido zero.** `app/docs/LEIS.md:80`.

O x_3 reúne a jornada, mas a janela financeira termina às 17:00. A pausa de 16:12:34 a 17:12:22 é recortada para 16:12:34 a 17:00.

`60 − 47,4331667 = 12,5668333 minutos`.

**Depende do motor.** A origem já devolve o par correto. O recorte acontece em `app/ponto/motor_calculo_v2.py:2269-2277,3666-3668`, e a indenização nasce em `:3681-3690`.

### col911 — 08/09 — competência 09

Marcas fornecidas: `09:58:19 E — 12:41:11 S — 13:38:49 E — 22:05:13 S`.

- A ida à pausa está a 8min49s da entrada prevista, 12:50. O ramo de pausa deslocada é vetado pela proximidade dessa borda. `app/ponto/turnos.py:1474`.
- Hoje o segundo período, sem pausa interna, produz os 70 minutos indenizados. `app/ponto/motor_calculo_v2.py:3674-3690`.
- Pausa efetivamente tirada: **57min38s**.
- Pela lei, com o devido de 70 minutos autorizado no x_1: `70 − 57,633 = 12,367`. **Devido 12,4 minutos.** `app/docs/LEIS.md:80`.

A jornada reunida pelo x_3 começa a contar às 12:50. Os primeiros 8min49s da pausa ficam fora da janela financeira.

`70 − 48,8214167 = 21,1785833 minutos`.

**Depende do motor**, pelas mesmas linhas da col263. `app/ponto/motor_calculo_v2.py:2269-2277,3666-3690`.

### col868 — 16/11 — competência 11

Marcas fornecidas: `19:16:15 E — 03:39:16 S — 04:35:52 E — 06:49:36 S`.

| Parcela | Minutos |
|---|---:|
| Jornada bruta | 693min21s |
| Pausa batida | 56min36s |
| Trabalho efetivo pelas quatro marcas | 636min45s |
| Pausa suprimida | 3min24s |
| Indenização pela tolerância | **0** |

`app/docs/LEIS.md:80,119`.

Hoje e no x_3 há um período de 19:16:15 a 06:49:36, com zero de pausa descontada. A conta recebe gozo zero e indeniza `60 − 0 = 60`. `app/ponto/motor_calculo_v2.py:3196-3230`.

Com os marcos fornecidos, a ida está a 99min16s do fim previsto da pausa e a volta está a 84min08s do fim da jornada. A segunda condição é suficiente para vetar a continuidade pelo código anterior ao x_3. `app/ponto/turnos.py:1474-1487`.

O fato de o x_3 continuar devolvendo um período sem pausa exige identificar o papel e o carimbo efetivos das marcas internas. O anexo não contém essas respostas. [nao verificado].

### col868 — 24/11 — competência 12

Marcas fornecidas: `19:06:38 E — 03:30:46 S — 04:33:22 E — 08:04:34 S`.

| Parcela | Minutos |
|---|---:|
| Jornada bruta | 777min56s |
| Pausa batida | 62min36s |
| Trabalho efetivo pelas quatro marcas | 715min20s |
| Pausa suprimida | 0 |
| Indenização pela lei | **0** |

`app/docs/LEIS.md:80,119`.

Hoje e no x_3, o único período termina às **04:33:22**, precisamente na marca gravada como E da volta. São 566min44s de duração e zero de pausa descontada. A saída de 08:04:34 ficou fora desse período. Fonte: diário fornecido no x_2.

A ida está a 90min46s de `hfi`. A volta está a 86min38s de `hf`, o que também veta o reconhecimento ordinário da pausa deslocada. `app/ponto/turnos.py:1234-1239,1480`.

Há dois lugares capazes de explicar o fechamento na marca de volta.

- Papel de saída atribuído pela ata, consumido pelo pareador. `app/ponto/turnos.py:873-895,1389,1498`.
- Substituição das bordas e intervalos do pareamento pela resposta da ata. `app/ponto/motor_calculo_v2.py:693-778`.

Para os dois dias da col868, o mapa efetivo de papéis, os intervalos antes e depois da adaptação e as lâmpadas da ata estão [nao verificado]. Não é possível escolher com segurança entre esses dois mecanismos.

### col788 — 19/12 — competência 12

Marcas fornecidas: `13:11:11 E — 18:52:36 S — 19:40:09 E — 22:17:52 S`.

A ida está a 52min24s da saída prevista, 19:45. A condição de proximidade da borda impede reunir a jornada. `app/ponto/turnos.py:1474`.

A pausa tirada foi de **47min33s**. Pela lei, faltam aproximadamente **12,4 minutos**, acima da tolerância. `app/docs/LEIS.md:80`.

Apesar do rótulo `turno_partido`, a fábrica encaminha os modelos contínuos com vão cadastrado de até duas horas ao `MotorComercial`. `app/ponto/motor_calculo_v2.py:4111-4142`, `app/escala/servico_jornada.py:130-164`.

A conta no x_3 é:

| Parcela | Minutos |
|---|---:|
| Duração efetiva bruta | 398,811933 |
| Pausa descontada | 47,559883 |
| Duração após desconto | 351,252050 |
| Gatilho exigido para indenizar | Mais de 360 |
| Indenização resultante | **0** |

A linha 3676 subtrai a pausa antes do teste de 360 minutos da linha 3679. Assim, a falta da pausa deixa de ser calculada. [nao verificado]

**Depende do motor.** `app/ponto/motor_calculo_v2.py:3674-3690`.

### col444 — 06/12 — competência 12

**A lei pede 11,7 minutos.**

- Primeiro período: 09:15:51 a 15:02:33 = 346min42s.
- Segundo período: 15:50:51 a 19:59:39 = 248min48s.
- Pausa: 48min18s.
- Suprimido: `60 − 48,3 = 11,7`.

Separadamente, nenhum dos períodos alcança o gatilho de 360 minutos. Reunidos pelo x_3, alcançam aproximadamente 595,5 minutos líquidos e a indenização passa a ser calculada. `app/ponto/motor_calculo_v2.py:3676-3690`.

A folga não elimina a intrajornada batida a menor. Quando o previsto é zero, o mínimo considera a duração factual. `app/docs/LEIS.md:80`, `app/ponto/motor_calculo_v2.py:2149-2155`, `app/ponto/tests/test_s5b_regra_pontualidade.py:426-442`.

A alteração de 0 para 11,7 é uma correção exigida pela L-031.

## 3. Contrato e candidato parcial

O juiz registrado para a pergunta **«O vão entre batidas foi intervalo?»** é `intervalos_do_turno`. Ele consome os pares reconhecidos por `_pares_marcados`, provenientes do pareamento. `app/core/juizes.py:225`, `app/docs/JUIZES.md:20-25`, `app/ponto/turnos.py:485-529,781-871`.

A ata responde pelos papéis e pelo intervalo declarado naquele dia, por meio de `periodos_do_dia`. `app/core/juizes.py:1222`, `app/ponto/juiz_batida.py:225-244`.

O contrato da cura geométrica é reunir as quatro marcas no próprio `parear_turnos`, antes da decisão que encerra a jornada na ida à pausa. A duração continua saindo do juiz registrado. `app/ponto/turnos.py:1333,1474-1498,528-529`.

**Entrego o x_3 integral como candidato parcial.** É o diff com resultado de sombra disponível para os 23 dias. A minimalidade de um novo diff, a correção dos dois dias da col868 e a preservação dos demais dias da frota estão [nao verificado].

O diff abaixo passou em `git apply --check` nesta cópia, por entrada padrão. Nenhum patch foi aplicado. [nao verificado]

```diff
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -862,4 +862,6 @@
         _par_misto = _marcado_nx and _ata_abriu_saindo
+        _par_posicional = (getattr(b, '_intra_posicional', False)
+                           and getattr(nx, '_intra_posicional', False))
         if (marcado and id(b) not in _bordas and id(nx) not in _bordas
-                and (_par_da_ata or _par_misto or (_tb == 'S' and _tnx == 'E'))
+                and (_par_da_ata or _par_misto or _par_posicional or (_tb == 'S' and _tnx == 'E'))
                 and nx.timestamp >= b.timestamp):
@@ -1291,3 +1293,4 @@
     _ult_iv_s = None  # S163: ultima S absorvida como intervalo do turno corrente
     papeis = [_papel_da_ata(b, papel_por_minuto) for b in bs]
+    saidas_continuas = set()
     for _i, b in enumerate(bs):
@@ -1331,4 +1334,41 @@
                 b._intra_dur = True
                 volta._intra_dur = True
-        _iv = getattr(b, "is_intervalo", False) or getattr(b, "_intra_dur", False)
+        # Pausa de uma jornada continua, com as quatro marcas presentes.
+        if (len(_ivm) == 2 and intra_max_s > 0 and cur is not None
+                and len(cur["batidas"]) == 1 and _i + 2 < len(bs)
+                and not borda_ata and not papeis[_i + 1][1]):
+            volta, fim = bs[_i + 1], bs[_i + 2]
+            ent = cur["entrada"]
+            bm = _bm_de(ent)
+            tipos = tuple((getattr(x, "tipo", "") or "").upper()[:1]
+                          for x in (b, volta, fim))
+            m = (marcos_por_dia or {}).get(data_local(ent.timestamp)) or bm
+            teto = min(cont_max_s, _teto_da_jornada(m, cont_max_s)[0])
+            gap = (volta.timestamp - b.timestamp).total_seconds()
+            total = (fim.timestamp - ent.timestamp).total_seconds()
+            if (len(bm) == 2 and ent.timestamp < b.timestamp < volta.timestamp < fim.timestamp
+                    and not _par_degenerado((b.timestamp - ent.timestamp).total_seconds())
+                    and not _par_degenerado((fim.timestamp - volta.timestamp).total_seconds())
+                    and 0 < gap <= intra_max_s and total <= teto
+                    and papeis[_i + 2] in ((None, False), ("S", True))
+                    and not _carimbada_como_miolo(fim)
+                    and not any(getattr(x, "_eco_flush", False) for x in (b, volta, fim))):
+                hi, hf = bm
+                noite = hi > hf and data_local(ent.timestamp) != data_local(fim.timestamp)
+                inversa = (noite and tipos == ("S", "S", "E")
+                           and _pa_b is None and papeis[_i + 1][0] is None
+                           and papeis[_i + 2][0] is None and _absorvivel(b)
+                           and gap >= PISO_INTERVALO_SEGUNDOS
+                           and _dist_marco(fim.timestamp, [hf]) <= 90
+                           and _dist_marco(fim.timestamp, [hf]) < _dist_marco(fim.timestamp, [hi]))
+                if ((tipos == ("S", "E", "S") and _pa_b in (None, "S", "X", "Xi")
+                     and papeis[_i + 1][0] in (None, "E", "X", "Xi")
+                     and (not _absorvivel(fim) or noite))
+                        or inversa):
+                    b._intra_dur = volta._intra_dur = True
+                    if inversa:
+                        b._intra_posicional = volta._intra_posicional = True
+                    saidas_continuas.add(_i + 2)
+        saida_continua = _i in saidas_continuas
+        _iv = not saida_continua and (getattr(b, "is_intervalo", False) or getattr(b, "_intra_dur", False))
         _ivm_b = _ivm_de(b)
@@ -1362,3 +1402,3 @@
                 _ult_iv_s = None
-        if not _iv and _ivm_b and cur is not None:
+        if not saida_continua and not _iv and _ivm_b and cur is not None:
             _di = _dist_marco(b.timestamp, _ivm_b)
@@ -1388,3 +1428,4 @@
         # `Xi` nem chega aqui -- o carimbo acima ja poe `_intra_dur` e o `_iv` a consome.)
-        t = ('X' if _pa_b == 'Xi' else _pa_b) or (getattr(b, "tipo", "") or "").upper()[:1]
+        t = ('S' if saida_continua else
+             (('X' if _pa_b == 'Xi' else _pa_b) or (getattr(b, "tipo", "") or "").upper()[:1]))
         if t == "X":
@@ -1473,3 +1514,3 @@
                 _ds_pd = _dist_marco(b.timestamp, _bm_pd) if _bm_pd else None
-                if _ivm and _i + 2 < len(bs) and (_ds_pd is None or _ds_pd > 90):
+                if not saida_continua and _ivm and _i + 2 < len(bs) and (_ds_pd is None or _ds_pd > 90):
                     _nx, _nx2 = bs[_i + 1], bs[_i + 2]
```

## 4. O motor — parada do aval

| Dia | Linha impeditiva | Motivo |
|---|---|---|
| col263 24/08 | `app/ponto/motor_calculo_v2.py:3666-3681` | A janela financeira recorta uma pausa efetivamente tirada. |
| col911 08/09 | `app/ponto/motor_calculo_v2.py:3666-3681` | Mesmo recorte, na ponta da entrada. |
| col788 19/12 | `app/ponto/motor_calculo_v2.py:3676-3679` | A duração líquida fica abaixo do gatilho de indenização. |

Nesses três dias, uma alteração adicional no pareador precisaria modificar artificialmente os instantes, a duração ou as bordas para alcançar o resultado financeiro desejado. A regra escrita preserva os instantes reais das batidas. `app/docs/LEIS.md:121`, `app/ponto/motor_calculo_v2.py:2269-2297`.

Para os dois dias da col868, a necessidade de tocar o motor está [nao verificado].

Portanto, ficam **cinco dias fora da cura entregue**, três com dependência demonstrada do motor e dois com diagnóstico ainda incompleto.

## 5. Quem mais lê

O efeito geométrico conhecido no x_2 é de 25 dias passando de dois períodos para um. A confirmação dos efeitos nas telas, perguntas e contadores da frota está [nao verificado].

| Leitor | Efeito esperado nos dias com jornada reunida | Sítios |
|---|---|---|
| Tela, calendário e presença | Bordas intermediárias tornam-se miolo; total de turnos e estado de presença podem mudar | `app/ponto/status_dia.py:283-284`, `app/colaboradores/services/calendario.py:161,446`, `app/colaboradores/services/drawer.py:50`, `app/core/services/painel_op.py:302,306` |
| Espelho e cartão | Um período com pausa interna, novos minutos e possível mudança do dia da madrugada | `app/ponto/services/espelho.py:284-285,485,634`, `app/relatorios/pdf_espelho.py:252`, `app/relatorios/cartao_pela_celula.py:453` |
| Fechamento e export | Alteração no recálculo da rubrica e das horas derivadas | `app/ponto/services/fechamento.py:410,506,609,1289`, `app/ponto/services/dia_pago.py:197,227`, `app/folha/export.py:462,529` |
| Perguntas ao colaborador | Possível alteração de turno aberto, órfã, falta de marca e dia do fato | `app/chamados/juizes.py:459,2420`, `app/chamados/models.py:1413`, `app/chamados/materializacao.py:416,515`, `app/chamados/services/disputa_emissao.py:803`, `app/chamados/services/fila_por_causa.py:197` |
| Regularização e triagem | Muda o conjunto de entradas e saídas que exigem tratamento | `app/ponto/views.py:1610,3410`, `app/ponto/services/triagem_batida.py:177`, `app/ponto/services/justificativa.py:81`, `app/ponto/utils_turno_orfao.py:31` |
| Escala | Pode mudar o realizado, a mediana, a pausa observada, a completude e o dia considerado trabalhado | `app/escala/servico_jornada.py:249,403`, `app/escala/utils.py:468,1141,1608,1611,2233`, `app/escala/detector_proposta.py:65`, `app/escala/services/escala_auto.py:87`, `app/escala/services/impacto_troca.py:18` |
| Contadores e vigias | Possível redução de pares separados e órfãos, alteração da assinatura de bordas e pausas | `app/ponto/services/piso_intervalo.py:48,56`, `app/ponto/services/esmeril_espelho.py:125`, `app/ponto/services/vigia_pareador_celula.py:99`, `app/ponto/services/teto_na_lista.py:68`, `app/ponto/services/bordas_realizado.py:66` |
| API e registro de batidas | Dia e papel efetivo podem mudar para marcas reapresentadas ou noturnas | `app/api/views.py:595,633,649,1432`, `app/api/views_core.py:579,622,638`, `app/ponto/registro_batida.py:58,214,278,427,447`, `app/ponto/signals.py:24-27,133-136` |

Outros leitores diretos que precisam entrar na conferência:

- `app/ponto/nucleo.py:48`, `app/ponto/turno_leitura.py:89,95`, `app/ponto/services/passivo_s84.py:82`, `app/ponto/services/diagnostico_escala.py:143`, `app/ponto/services/lastro.py:317`.
- `app/escala/regua_defesa.py:153,353`, `app/escala/services/semana_do_posto.py:120`, `app/escala/services/meio_periodo.py:168`, `app/colaboradores/services/feriado_do_posto.py:474`.
- `app/ponto/turnos.py:763,2072,2128,2160,2199,2315,3462`, `app/ponto/adaptador_motor.py:81`, `app/ponto/motor_calculo_v2.py:559,2186,2966,3416`.
- Comandos de administração em `app/ponto/management/commands/censo_fase_12x36.py:180`, `e6_oraculo.py:172`, `verificar_nucleo.py:29`, `vigia_plantio_overnight.py:38`, `emitir_turno_aberto_retroativo.py:88`, `marcar_abandono_provisorio.py:54`, `dna_x_batida_real.py:69`, `detectar_par_relampago.py:56`, `detectar_ausencias.py:339`, `reconciliar_fantasmas.py:98`, `vigiar_motor_autoridade.py:84`.

O x_2 informa que outros 96 dias com alteração de pareamento não mudaram a pausa paga. A correção das demais respostas desses dias, inclusive a preservação da col859 entre os 125 dias da ficha, está [nao verificado].

## 6. O que pode piorar

### Testes que fixam o comportamento [nao verificado]

Os arquivos da tabela estão em `app/ponto/tests/`.

| Teste | O que protege | [nao verificado]
|---|---|
| `test_o280_bateria_da_lei.py:3858` — `test_v3_F7e_GEMEO_MEDIDO_a_pausa_na_borda_vira_DOIS_turnos` | Caracteriza o comportamento errado atual, com dois períodos e 60 minutos indenizados. |
| `test_o280_bateria_da_lei.py:3

[truncado em 20000 de 25746 caracteres]

## 26/12 06:47 · sessao 77ccfba3abd2 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | casos 12 de 12 | proximo: usar a tabela na etapa 1 do aval | onde: app/docs/LEIS.md:80

## Pela lei

Leitura restrita aos documentos autorizados. Batidas, vínculos, escalas e ausências são os fornecidos em `x_1_ficha.md` [nao verificado] independentemente em produção.

Na tabela, `m:ss` significa minutos e segundos. **J** significa jornada líquida contratada. O percentual condicional da HE segue a régua do regime aplicável. (`app/docs/LEIS.md:84`, `app/docs/PROMPTS.md:1360`).

A tolerância de intrajornada é de **10 minutos**, inclusive para pausa batida a menor. A marca `intervalo_indenizavel` decide somente o intervalo sem batida. (`app/docs/LEIS.md:79-81`).

| n | Jornada — quatro batidas | Intervalo batido (min) | Intervalo devido (min) e origem | Intrajornada a indenizar (min) | Trabalhado do dia (min) | HE do dia (min) e percentual | Atraso e saída antecipada (min) | Lei | O que falta |
|---|---|---:|---|---:|---|---|---|---|---|
| 1006 · col1102 | 20/12 18:57:10; 21/12 01:01:51; 21/12 02:01:16; 21/12 06:51:19 | 59:25 | 60, marcos 05:00–06:00 | **0**. Faltaram 0:35 | 714:09 − 59:25 = **654:44** | 0 se J = 660. HE por outra jornada contratada depende do cadastro | 0 / 0. Ambas as pontas distantes mais de 3h | L-031, L-032, L-084, L-085. `app/docs/LEIS.md:80-82,118-119` | Jornada contratada. CxR |
| 1015 · col382 | 19/12 19:25:06; 20/12 01:37:13; 20/12 03:01:50; 20/12 05:01:21 | 84:37 | 60, marcos 03:50–04:50 | **0** | 576:15 − 84:37 = **491:38** reais. Se a janela excluir a entrada anterior ao marco, 226:44 computáveis | Excesso líquido de 71:38 se J = 420. Entrada antecipada de 264:54 sujeita à L-097. 0 sem autorização. Percentual pela régua CCT | 0 / 0. Antecipada bruta 168:39, teto líquido 0 se previsto = 420 | L-031, L-093, L-097. `app/docs/LEIS.md:80,113,117-118`; `app/docs/PROMPTS.md:14` | Jornada contratada, janela, decisão de HE e régua CCT |
| 1018 · col438 | 09/09 07:01:29; 09/09 12:01:45; 09/09 13:00:13; 09/09 19:00:22 | 58:28 | Folga sem marcos. 60 ou 30 conforme cadastro aplicável | **0** em ambos os valores. Com devido de 60, faltaram 1:32 | 718:53 − 58:28 = **660:25** | 660:25 a 100% se folga de escala certa e trabalho autorizado. 0 de HE paga enquanto faltar autorização | 0 / 0. Previsto zero | L-031, L-093, L-086, L-097. `app/docs/LEIS.md:80,113,117-120`; `app/docs/PROMPTS.md:1494,1514` | Cadastro do intervalo devido na folga, escala certa e decisão de HE |
| 1020 · col450 | 08/11 12:55:28; 08/11 17:00:14; 08/11 18:00:16; 09/11 01:01:55 | 60:02 | 60, marcos 22:00–23:00 | **0** | 726:27 − 60:02 = **666:25** | Excesso de 6:25 se J = 660. 0 se coberto pela tolerância. Eventual HE a 50% pela régua aplicável | 0 / 0. L-084 | L-031, L-032, L-084, L-085, L-086. `app/docs/LEIS.md:80-82,118-120`; `app/docs/PROMPTS.md:250,3636` | Jornada contratada, tolerância e critério de HE no CxR |
| 1021 · col450 | 22/11 12:55:50; 22/11 17:00:11; 22/11 18:00:10; 23/11 01:02:11 | 59:59 | 60, marcos 22:00–23:00 | **0**. Faltou 0:01 | 726:21 − 59:59 = **666:22** | Excesso de 6:22 se J = 660. 0 se coberto pela tolerância. Eventual HE a 50% pela régua aplicável | 0 / 0. L-084 | L-031, L-032, L-084, L-085, L-086. `app/docs/LEIS.md:80-82,118-120`; `app/docs/PROMPTS.md:250,3636` | Jornada contratada, tolerância e critério de HE no CxR |
| 1022 · col450 | 06/12 12:55:57; 06/12 17:00:13; 06/12 18:06:42; 07/12 01:02:59 | 66:29 | 60, marcos 22:00–23:00 | **0** | 727:02 − 66:29 = **660:33** | Excesso de 0:33 se J = 660. 0 se coberto pela tolerância | 0 / 0. L-084 | L-031, L-032, L-084, L-085. `app/docs/LEIS.md:80-82,118-119`; `app/docs/PROMPTS.md:250,3636` | Jornada contratada, tolerância e critério de HE no CxR |
| 1023 · col450 | 20/12 12:55:43; 20/12 17:00:29; 20/12 18:00:19; 21/12 01:01:52 | 59:50 | 60, marcos 22:00–23:00 | **0**. Faltaram 0:10 | 726:09 − 59:50 = **666:19** | Excesso de 6:19 se J = 660. 0 se coberto pela tolerância. Eventual HE a 50% pela régua aplicável | 0 / 0. L-084 | L-031, L-032, L-084, L-085, L-086. `app/docs/LEIS.md:80-82,118-120`; `app/docs/PROMPTS.md:250,3636` | Jornada contratada, tolerância e critério de HE no CxR |
| 1060 · col592 | 31/10 05:55:24; 31/10 12:38:54; 31/10 13:35:00; 31/10 14:27:49 | 56:06 | 60, marcos 18:00–19:00 | **0**. Faltaram 3:54 | 512:25 − 56:06 = **456:19** | Excesso de 16:19 se J = 440. Eventual HE a 50%, conforme tolerância e autorização aplicáveis | 0 / 0. L-084 | L-031, L-032, L-084, L-097. `app/docs/LEIS.md:80-82,117-118`; `app/docs/PROMPTS.md:1360,3636` | Jornada contratada, régua CCT e critério de HE no CxR |
| 1075 · col769 | 08/09 06:54:50; 08/09 10:20:18; 08/09 11:16:32; 08/09 18:58:04 | 56:14 | 60, marcos 13:00–14:00, regime CLT | **0**. Faltaram 3:46 | 723:14 − 56:14 = **667:00** | Excesso de 7:00 se J = 660. 0 se coberto pela tolerância. Eventual HE a 50% | 0 / 0. Ambas as pontas distantes mais de 3h | L-031, L-034, L-084. `app/docs/LEIS.md:80,84,118`; `app/docs/PROMPTS.md:1360` | Jornada contratada e critério de HE no CxR |
| 1088 · col841 | 13/11 18:52:54; 14/11 05:02:17; 14/11 06:53:31; 14/11 07:05:54 | 111:14 | 60, marcos 01:00–02:00 | **0** | 733:00 − 111:14 = **621:46** | 0 por excesso de jornada se J = 660. Pontas externas somam 13:00, eventualmente HE a 50% mediante régua e autorização | 0 / 0 nas pontas externas. Se houver desconto pela volta deslocada da pausa, teto de 38:14. Lei não responde o desconto exato desse miolo | L-031, L-093, L-097. `app/docs/LEIS.md:80,113,117`; `app/docs/CORTES.md:629,865` | Tolerância, janela, decisão de HE e regra do desconto no miolo |
| 1109 · col941 | 01/10 07:42:56; 01/10 14:09:02; 01/10 15:11:49; 01/10 17:00:23 | 62:47 | 60, marcos 11:00–12:00 | **0** | 557:27 − 62:47 = **494:40** reais. Se a janela excluir a cauda, 394:17 computáveis | Excesso líquido de 54:40 se J = 440. Cauda de 100:23 sujeita à L-097. 0 sem autorização ou 100:23 a 50% se toda a cauda for autorizada nessa régua | 0 / 0 pelo teto. Atraso bruto de entrada 42:56, mas trabalhou mais que 440 | L-031, L-093, L-097. `app/docs/LEIS.md:80,113,117`; `app/docs/PROMPTS.md:14` | Jornada contratada, janela e decisão de HE |
| 1124 · col990 | 11/12 07:00:16; 11/12 13:19:32; 11/12 14:19:53; 11/12 15:20:06 | 60:21 | 60, marcos 17:00–18:00 | **0** | 499:50 − 60:21 = **439:29** | 0 se J = 440. Se J for menor, depende da régua aplicável | 0 / 0. L-084 | L-031, L-032, L-084, L-085. `app/docs/LEIS.md:80-82,118-119` | Jornada contratada. CxR |

## Consolidação

1. **Intrajornada zero.** 11 dias de 8 pessoas têm o devido de 60 minutos demonstrado pelos marcos. Incluindo o caso 1018, cujo intervalo cobre ambos os valores ordinários de 30 e 60 minutos, são **12 dias de 9 pessoas**. (`app/docs/LEIS.md:80`; dados de x_1).

2. **Indenização devida.** Nenhum dia com indenização positiva demonstrada. **0 minuto confirmado**. No caso 1018, se existir um devido cadastrado superior a 68:28, a indenização será o suprimido inteiro. Esse cadastro está [nao verificado]. (`app/docs/LEIS.md:80`).

3. **Dependência de cadastro.** Um dia depende de confirmar o intervalo devido, caso 1018. Os 12 casos têm alguma dependência de cadastro ou decisão para fechar a HE nas condições indicadas na tabela. A marca `intervalo_indenizavel` não decide nenhum dos 12, porque todos têm pausa batida. (`app/docs/LEIS.md:79-80,117`).

## Perguntas de lei distintas

- **HE em Cadastro x Realidade — casos 1006, 1020, 1021, 1022, 1023, 1060, 1075 e 1124.** A L-084 manda contar o trabalhado real e zera a pontualidade. A janela não reescreve a jornada desses dias. A lei lida não determina expressamente como apurar o excedente e aplicar a tolerância sem os marcos válidos do horário real. (`app/docs/LEIS.md:117-118`; `app/docs/PROMPTS.md:250`).

- **HE por ponta ou excedente líquido — casos 1015, 1088 e 1109.** A L-097 responde pela necessidade de autorização das pontas. A lei lida não fecha a relação entre esses minutos e o excedente líquido da jornada única com pausa deslocada. (`app/docs/LEIS.md:82,117`; `app/docs/CORTES.md:865`).

- **Pontualidade da pausa deslocada — caso 1088.** A pausa efetivamente durou 111:14. O corte da pausa com ambas as pontas distantes manda registrar Cadastro x Realidade. A L-093 limita o desconto, mas a lei lida não determina se há desconto pelo miolo neste caso. (`app/docs/CORTES.md:629`; `app/docs/LEIS.md:113,118`).

**Casos não respondidos: 0 de 12.** As condições de cadastro e perguntas de lei permanecem explícitas nas respectivas linhas.

## 26/12 06:47 · sessao bdda4c87d11e · PERGUNTA-CHEGOU-E-VIU · construtor · origem=Code

RESUMO: verde | proximo: Code executar REDs, mutantes, ruff, suite, selos e revisão opus | onde: app/chamados/services/pergunta_no_aparelho.py:56

- P-1. `Greatest('chegou_em', agora)` no UPDATE existente, preservando a primeira gravação. Invariante em `app/chamados/services/pergunta_no_aparelho.py:10,56`.
- P-2. RED cobre os dois horários solicitados, lote com chegadas distintas e reabertura às 07:05. `app/chamados/tests/test_pergunta_chegou_e_viu.py:129`.
- P-2b. RED simula a chegada concorrente pelo gancho de gravação e exige uma única linha com ambas as horas às 07:03. Mesmo arquivo:359.
- Mutante dos dois REDs: restaurar `update(viu_em=agora)`. Falhas esperadas nas asserções das linhas 141 e 373.
- P-3. As duas chamadas usam `partial`, corrigindo B023. Mesmo arquivo:468,471.
- P-4. Acrescentado `anotar_para_o_admin=Mock()` em `app/folha/tests/test_os6_botao_do_dia_c2.py:180`.
- P-5. Nenhuma outra necessidade encontrada por leitura. C5 usa `com_explicacao=False`, C6 usa montador simulado e C48 usa POST sem HX (`app/folha/tests/test_os6_botao_do_dia_c5.py:130`, `test_os6_botao_do_dia_c6.py:295`, `app/ponto/tests/test_saida_noturna_c48_sem_banco.py:207`).

Somente os três arquivos autorizados foram alterados. Sintaxe conferida. RED, mutantes, ruff e suite [nao verificado]. [nao verificado]

## 26/12 06:46 · sessao 2ea8889331a3 · - · - · origem=Ronald (tmux)

**Três dias exigem alteração do motor:** col263 24/08, col911 08/09 e col788 19/12. O x_3 já reúne as quatro marcas. Os erros restantes decorrem respectivamente do recorte financeiro da pausa e do gatilho que mede a duração líquida. `app/ponto/motor_calculo_v2.py:3663-3690`.

| Dia | Pausa real | Conta atual no x_3 | Pela lei |
|---|---:|---:|---:|
| col263 24/08 | 59m48s | 60 − 47,433 = 12,567 | 0 |
| col911 08/09 | 57m38s | 70 − 48,821 = 21,179 | 12,4 |
| col788 19/12 | 47m33s | 398,812 − 47,560 = 351,252, abaixo do gatilho de 360 | 12,4 |

Nos dois primeiros, o motor recorta a pausa pelas pontas efetivas da janela. Em col788, subtrai a pausa e somente depois exige mais de 360 minutos para indenizar. A fábrica escolhe `MotorComercial` para a escala rotulada como partido cujo vão é de até duas horas. `app/ponto/motor_calculo_v2.py:2269-2277,3674-3690,4111-4142`. `app/escala/servico_jornada.py:130-164`. A L-031 complemento manda pagar a falta inteira quando superior a dez minutos. `app/docs/LEIS.md:80`.

**col868 16/11 e 24/11.** O primeiro par contém toda a jornada, 693m21s, mas nenhuma pausa registrada na conta. A pausa de 56m36s deixa falta de 3m24s, indenização zero. No segundo, o motor termina a jornada erroneamente na volta E das 04:33:22, computando 566m44s. O final real é 08:04:34, pausa 62m36s, indenização zero. O mínimo inteiro sai porque o motor recebe intervalo vazio. `app/ponto/motor_calculo_v2.py:3192-3230`. O ramo exato que resolveu erroneamente o papel ou eliminou a pausa depende das lâmpadas e carimbos ausentes no dado. [nao verificado]. Possíveis origens existentes são `app/ponto/turnos.py:1389,1497-1498` e a substituição do período pela ata em `app/ponto/motor_calculo_v2.py:693-745`.

**col444 06/12.** O resultado legal é 11,7. Os períodos separados de 346m42s e 248m48s não atingem individualmente o gatilho de 360. Unidos, a jornada resulta em 595,5 minutos líquidos, pausa de 48m18s e falta de 11m42s. A folga não elimina o mínimo legal, pois o motor utiliza o fato trabalhado quando o previsto é zero. `app/ponto/motor_calculo_v2.py:2149-2155,3679-3690`. A pontualidade da folga deve ser zero pela L-093. `app/docs/LEIS.md:113`.

**Trilha:** `app/ponto/services/fechamento.py:254-258,400-424` → `app/ponto/motor_calculo_v2.py:523-588` → `app/ponto/adaptador_motor.py:71-82` → `app/ponto/turnos.py:485-529,781-870` → eventual substituição pela ata em `app/ponto/motor_calculo_v2.py:689-778` → cálculo em `app/ponto/motor_calculo_v2.py:2876-2879,3192-3230,3663-3690` → agregação em `app/ponto/motor_calculo_v2.py:399`.

**Proteções do motor.**

- `test_RED_intervalo_nao_vaza_da_janela` e `test_MORDE_intervalo_inteiro_dentro_da_janela_nao_muda` preservam o recorte necessário ao trabalhado e o desconto integral da pausa dentro da janela. `app/ponto/tests/test_o272_intra_fora_da_janela.py:85-122`.
- `test_RED_pausa_dentro_da_cauda_nao_sai_da_base` e `test_RED_pausa_na_cauda_com_declarado_60_HE_0_intra_60_no_motor` fixam a distinção entre pausa da cauda e gozo para a base. `app/ponto/tests/test_ramo2b_c2_base_da_he.py:289-321`.
- O caso genérico de jornada curta com pausa menor apresenta pergunta sobre o mínimo pela duração real ou pelo previsto. A bateria já documenta essa pergunta, e o aval x_1 resolve especificamente col788. `app/ponto/tests/test_o280_bateria_da_lei.py:2068-2070,2101-2103`.

O juiz registrado da pergunta sobre o vão é `intervalos_do_turno`. A ata responde a pergunta distinta sobre períodos e intervalo declarado do dia. `app/core/juizes.py:225,1222`.

## 26/12 06:46 · sessao 122a556e70a2 · - · - · origem=Ronald (tmux)

## Diagnóstico dos dois dias de col868

| Dia | Pausa real | Devido | Pago | Mecanismo demonstrável |
|---|---:|---:|---:|---|
| 16/11 | 56m36s | 0 | 60 | O diário contém o par externo correto, de 19:16:15 a 06:49:36, mas nenhum intervalo descontado. |
| 24/11 | 62m36s | 0 | 60 | O diário fecha o par em 04:33:22, precisamente na marca gravada E da volta da pausa, deixando a saída de 08:04:34 fora do par. |

Dado x_2. A tolerância aplicada pela L-031 dá zero nos dois casos (`app/docs/LEIS.md:80`).

No pareamento apenas pelos horários, ambas as idas da pausa passam dos 90 minutos de distância de `hfi=02:00`, enquanto as voltas ficam a menos de 90 minutos de `hf=06:00`. O veto da volta está em `app/ponto/turnos.py:1480`. Sem outras interferências, a sequência S–E–S seria reconhecida pelo x_3, pois suas quatro marcas cabem no envelope de 14 horas (`app/ponto/turnos.py:1177-1178`, `app/ponto/turnos.py:1234-1239`).

O resultado idêntico do candidato nesses dois dias indica condições adicionais. A ata pode atribuir papel S externo à volta (`app/ponto/turnos.py:873-895,1389`), inclusive impedir a unificação proposta pelo x_3. O motor também pode substituir os períodos e intervalos julgados pela geometria pela interpretação da ata (`app/ponto/motor_calculo_v2.py:673-778`). O mapa efetivo de papéis, as lâmpadas da ata, a assinatura completa dos turnos e o estado de retratação das marcas estão [nao verificado].

Portanto, a necessidade de modificar o motor especificamente para esses dois dias permanece [nao verificado]. O cálculo 12x36 já consome os intervalos fornecidos, recorta-os e aplica a tolerância (`app/ponto/motor_calculo_v2.py:3196-3231`). Uma pausa corretamente reconhecida e transmitida de 56,6 ou 62,6 minutos deve produzir zero nessa conta, se inteiramente inserida na base.

O juiz da pergunta sobre o intervalo é `intervalos_do_turno`, que consume `_pares_marcados` e aplica o piso existente (`app/core/juizes.py:225,418,435`, `app/ponto/turnos.py:528-529,781-871`). `periodos_do_dia` responde pela ata (`app/core/juizes.py:1222`) e recebe suas lâmpadas e DNA, sem as quatro marcas cruas (`app/ponto/juiz_batida.py:225-244`).

A distinção entre duas jornadas reais e uma jornada com pausa permanece aberta. O x_3 não possui informação de vínculo para impedir todas as uniões indevidas. A L-132 exige preservar a troca de vínculo (`app/docs/LEIS.md:155`), e as duas fatias do fechamento consultam a geometria para determinar a virada (`app/ponto/services/fechamento.py:353-402`).

## 26/12 06:46 · sessao 60e32af512e9 · - · - · origem=Ronald (tmux)

Conferência de regras, leitores e regressões encaminhada ao agente principal.

**Achado relevante:** col444 em 06/12 tem pausa efetiva de 48min18s. O mínimo de 60 minutos deixa 11,7 minutos suprimidos, acima da tolerância. A folga não elimina a indenização da pausa batida a menor. `app/docs/LEIS.md:80,113`, `app/ponto/motor_calculo_v2.py:2129-2153`, `app/ponto/calculador/regras.py:845-855`.

O candidato x3 também exige cautela na troca de vínculo. O pareador recebe marcas com margem de dois dias por segmento e filtra posteriormente pelo dia inicial. Essa segmentação, isoladamente, não impede uma junção indevida. `app/ponto/turnos.py:1928-1966`, `app/docs/LEIS.md:155`.

A identificação dos impactos individuais nos leitores externos permanece [nao verificado], pois o x2 fornece resultados financeiros e contagens de pares, sem as respostas desses leitores. Nenhum arquivo alterado e nenhum teste executado. [nao verificado]

## 26/12 06:44 · sessao 89b8b8c87748 · PERGUNTA-CHEGOU-E-VIU · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 10 | proximo: registrar a reconferencia e seguir a fila | onde: CLAUDE.md:177 [nao verificado]

**1. D1 da primeira conferência: fechada.** A correção cobre os quatro casos obrigatórios de opus final previstos no PRINCIPIO 7b, inclusive concorrência, schema e multi-tenant. (CLAUDE.md:177-178; .claude/skills/cura-e-selos/SKILL.md:50-57)

**2. Nenhuma divergência nova.** A correção aplica lei já escrita, preserva o literal do aval e respeita as decisões reservadas ao Ronald. (CLAUDE.md:194-206,238-242; app/docs/LEIS.md:140)

Avisar no topo e na conversa cumpre as duas exigências, com o registro `DECIDIDO PELA LEI 7b: <correcao> | contestavel`. (CLAUDE.md:201-202,234-241; x_1_aval.txt:29)

**3. Nenhuma das dez observações constitui divergência restante.**

- O1–O2: a cura das horas, a exceção do teste em folha e o teto estão autorizados. (x_1_aval.txt:3-6; app/docs/CORTES.md:1997-2002,2072-2081)
- O3: os três pontos da LISTA ficam respondidos. (app/docs/LEIS-UI.md:56-66; app/chamados/services/resolver.py:121-133; CLAUDE.md:177)
- O4–O5: a fatia 1 cabe no escopo, condicionada à igualdade dos resultados e à autoridade do juiz. (app/chamados/juizes.py:177-235; app/ponto/turnos.py:3041-3063)
- O6–O7: a lista nominal na VM e a seleção do candidato respeitam os limites da etapa 1. A construção continua dependente do Ronald. (app/docs/CORTES.md:1557-1559,2061; app/docs/LEIS.md:80-81,159)
- O8: os 1.573 minutos representam o excedente dos 27 dias. O caso contrário acrescenta a 18ª pessoa e o 28º dia. Permanece observação de precisão do impacto. (x_7_pausa_mesmo_dia.md:35-37)
- O9–O10: conservam-se as precedências, os proibidos e os portões herdados. (app/docs/CORTES.md:938-945,1342,2062-2063,2073)

**NAO VERIFICADO:** registro efetivo no topo, aviso na conversa, recibo da reconferência, implementação e execução do RED concorrente, dados originais de produção e resultados das futuras provas. [nao verificado]

**Destino:** (1) segue; (2) liberado após o pré-requisito; (3) espera o pouso do (2); (4) segue nos limites da etapa 1. (x_1_aval.txt:3-25; CLAUDE.md:239-241) [nao verificado]

## 26/12 06:41 · sessao c580112561e8 · PERGUNTA-CHEGOU-E-VIU · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 10 | proximo: acertar D2 no item (2) e liberar os demais | onde: CLAUDE.md:177

## DIVERGENCIA

### D1 — Item (2), alcance da leitura final pelo opus

**Aval:** “opus final so se o diff cair em mao unica”.

**Regra viva:** “revisao do Codex, opus final, mutante e censo obrigatorios em mao unica, concorrencia, schema ou multi-tenant”. (`CLAUDE.md:177-178`, `.claude/skills/cura-e-selos/SKILL.md:53-57`)

O juiz `mao_unica` classifica caminhos, arquivos apagados, autoridades registradas e cláusulas pétreas. Ele não identifica toda mudança de concorrência ou isolamento entre tenants pela semântica do código. (`bin/mao_unica.py:26-39`, `bin/mao_unica.py:233-292`)

**Saída:** escrever “verificação final do Codex sempre; opus final nos casos exigidos pelo PRINCIPIO 7b”.

**Segura somente o item (2).** O item (3) conserva sua dependência do pouso do (2). Os demais seguem nos limites do próprio aval. (`CLAUDE.md:191-192`, `app/docs/CORTES.md:2114`)

## OBSERVACAO

### O1 — Item (1), compatibilidade das duas horas

A emenda cabe nos avais anteriores. O caso em que chegou está vazio já tem resposta expressa: “Se chegou estiver vazio, recebe a mesma hora”. (`app/docs/CORTES.md:1999-2000`)

| Ordem de gravação | Resultado exigido |
|---|---|
| Chegou 07:03, depois acesso de apareceu às 07:02 | 07:03 / 07:03 |
| Primeiro acesso já mostra a pergunta às 07:02 | 07:02 / 07:02 |
| Apareceu é gravado antes de existir chegou | Viola o registro conjunto exigido pelo aval anterior. |

As duas primeiras situações são compatíveis com a imutabilidade das primeiras horas. (`app/docs/CORTES.md:1997-2002`, `app/docs/CORTES.md:2073-2074`)

Há uma corrida que o RED proposto deve cobrir. O acesso de apareceu lê chegou vazio às 07:02, outro aparelho grava chegou 07:03 e o primeiro tenta gravar apareceu 07:02 usando a leitura antiga. A comparação precisa considerar o valor efetivamente gravado no momento da escrita, preservando os campos já preenchidos e a linha única, sem travar `PerguntaDisputa`. (`app/docs/CORTES.md:2073-2074`, `CLAUDE.md:26-28`)

Isso é resolvível dentro do aval. A implementação concorrente permanece [nao verificado].

### O2 — Item (1), teste em folha e teto [nao verificado]

A exceção expressa permite corrigir somente `app/folha/tests/test_os6_botao_do_dia_c2.py`. O arquivo realmente monta um fio de teste por substituição de dependências. (`app/folha/tests/test_os6_botao_do_dia_c2.py:176-182`)

Continua sendo mão única, inclusive por tocar `folha/tests/`. A classificação não dispensa arquivos de teste desse caminho. (`bin/mao_unica.py:26`, `bin/mao_unica.py:233-243`)

O novo teto emenda expressamente o anterior. A volta nova cabe ao Codex, conforme CODEX-VOLTOU. Permanecem RED, mutantes, inteira, selos e opus final. (`app/docs/CORTES.md:2059`, `app/docs/CORTES.md:2077-2081`)

### O3 — Item (2), D1 e D3

- **D1 fecha a pendência.** Carregamento visível e controle travado atendem à L5. O componente exigido é `hx-disabled-elt`, `hx-indicator` e `.rot-parado`/`.rot-correndo`. (`app/docs/LEIS-UI.md:56-66`)
- **D3 fecha a pendência.** A unidade é caso, mesmo quando a lista agrupa por pessoa. Cada linha representa um caso mais seus Outros casos. Com motivo selecionado, o universo correspondente é o daquele motivo. (`app/chamados/services/resolver.py:121-133`, `app/docs/LEIS-UI.md:12-21`)

D2 resolve a ausência da verificação final do Codex, com a ressalva da divergência acima. (`.claude/skills/cura-e-selos/SKILL.md:55-57`)

### O4 — Item (3), alcance da fatia 1

A fatia cabe sem migration e sem modificar `ponto/` ou `folha/`, dentro do seguinte recorte.

| Ganho | Escopo |
|---|---|
| Reutilizar julgamento do histórico por pessoa | Cabe no leitor existente. `app/chamados/juizes.py:177-235` |
| Reaproveitar cargas da vida das perguntas | Cabe. `app/chamados/juizes.py:2718-2753` |
| Reduzir ordenação dispensável | Cabe, preservando a ordem dos consumidores. `app/chamados/services/painel.py:96-117` |
| Encurtar o histórico julgado pelo pareador | Fora. `app/ponto/turnos.py:3154-3247` |
| Eliminar consultas individuais e trabalho dispensável da HE | Fora. `app/ponto/services/gestao_he.py:61-66`, `app/ponto/services/gestao_he.py:397-435`, `app/ponto/services/gestao_he.py:459-493` |

A construção da tabela e do escritor das fatias seguintes continua dependendo de novo aval. O contrato foi registrado como entregue, ainda sem construção. (`app/docs/BACKLOG.md:3049`)

### O5 — Item (3), corte antecipado do GPS

O corte pode funcionar como seleção conservadora das perguntas ao juiz. A decisão definitiva do dia precisa continuar vindo de `dias_do_fato`. (`CLAUDE.md:14-16`, `app/chamados/juizes.py:177-235`)

A ressalva é importante. A própria `janela_com_pad` admite batidas de turnos que ultrapassam sua vizinhança, e o histórico pode carregar efeitos de saídas órfãs por vários dias. Uma folga arbitrária não demonstra equivalência. (`app/ponto/turnos.py:1848-1859`, `app/ponto/turnos.py:3041-3063`)

A prova precisa conservar:

- Dias e chaves dos casos, inclusive os sem dia.
- A competência e a classificação de folha paga.
- Contadores, motivos, ordem e paginação.
- Pedido, batida retratada e os demais degraus do juiz do chamado.

(`app/chamados/juizes.py:89-175`, `app/chamados/services/resolver.py:76-133`)

Como o aval condiciona o ganho à igualdade caso a caso, a tentativa cabe. A existência de uma folga suficiente permanece [nao verificado].

### O6 — Item (4), nomes na VM e regra da pausa

O arquivo nominal restrito à VM é compatível com o corte DIA-LISTA-UNICA-AO-DP-V3-2312-0935, que proíbe mandar a lista para fora da VM com nome de pessoa. (`app/docs/CORTES.md:1549-1559`, `CLAUDE.md:159`)

A tolerância escrita confere literalmente com a L-031, complemento:

> “suprimido de ate 10 min NAO indeniza; acima de 10 min indeniza o suprimido INTEIRO”.

(`app/docs/LEIS.md:80`, `app/docs/CORTES.md:1059`)

O devido deve respeitar o cadastro e o piso aplicável. Os 70 minutos da col911 são coerentes com essa regra. A exceção SDF continua valendo onde houver o cadastro exigido, conforme a L-031. (`app/ponto/motor_calculo_v2.py:2129-2151`, `app/docs/LEIS.md:81`)

### O7 — Item (4), portão da etapa 1

O portão é mensurável em memória, na sombra, conforme já autorizado pelo CODEX-VOLTOU. (`app/docs/CORTES.md:2061`)

São três condições cumulativas, conforme o texto fornecido em `x_1_aval.txt:19-20`:

1. Os 28 dias conhecidos apresentam a pausa devida pela lei.
2. Cada outro dia alterado na frota tem fundamento na lei.
3. As jornadas já corretas dentre os 125 dias permanecem corretas.

É preciso fixar os valores em segundos ou na precisão original, inclusive na fronteira dos dez minutos. A prova deve chamar a função real e aplicar a regra ao cadastro e às batidas. (`CLAUDE.md:29-30`, `app/docs/LEIS.md:80`)

O portão serve à escolha do candidato antes do novo aval. A certificação da futura construção e do contrato de cálculo exige também a bateria pela regra e as propriedades fixas da L-114. (`app/docs/LEIS.md:159`, `CLAUDE.md:39-49`)

### O8 — Conferência dos números de impacto

| Item | Conferência |
|---|---|
| (1) | Herda 0 colabs, 0 min e nenhuma competência afetada pela correção. A obra original alcançava 553 pessoas. `app/docs/CORTES.md:1995,2079` |
| (2) | 581 colabs, 0 min, conforme o aval anterior. `app/docs/CORTES.md:2116` |
| (3) | 581 colabs é a referência da sonda anterior. O contrato fornecido menciona outra medida, de 556 pessoas com casos. Igualdade entre os universos [nao verificado]. |
| (4) | 17 pessoas, 27 dias, 1.585 min pagos e 12,4 devidos. Excedente de 1.572,6 min, arredondado para 1.573. `x_7_pausa_mesmo_dia.md:7-35` |

A distribuição recalculada da tabela fornecida é:

| Competência | Dias | Pessoas | Pago a mais (min) |
|---|---:|---:|---:|
| 09/2026 | 11 | 7 | 612,6 |
| 10/2026 | 1 | 1 | 60 |
| 11/2026 | 5 | 5 | 300 |
| 12/2026 | 9 | 7 | 540 |
| 01/2027 | 1 | 1 | 60 |

Fonte: `x_7_pausa_mesmo_dia.md:7-35`. Pessoas podem repetir entre competências.

A col788 acrescenta uma 18ª pessoa, um 28º dia e 12min27s de indenização faltante. Convém identificar os 1.573 minutos expressamente como excedente dos 27 dias, pois representam somente um sentido da diferença. (`x_7_pausa_mesmo_dia.md:35-37`, `CLAUDE.md:29-30`)

### O9 — ORDEM

Cabe **sem movimentar o marcador**, entendendo a sequência do aval como a ordem das obras que ele responde, subordinada às precedências da ORDEM VIVA. (`app/docs/BACKLOG.md:8-10`, `app/docs/CORTES.md:938-945`)

A cópia registra FOLHA-GESTAO, GESTAO-DE-CAMPO-SUPERVISORES e PISTA-PESO como fechadas. A sequência PERGUNTA → GAVETA → LISTA → velocidade respeita as dependências registradas. (`app/docs/BACKLOG.md:2949,3048-3049,3052,3055-3058`)

A etapa 1 da DIA respeita a reserva da sombra para os pousos e a precedência da medida da PILHA. (`app/docs/CORTES.md:2062-2063`)

### O10 — Proibido, Pronto e demais cortes vivos

Encontrei quatro cortes adicionais pertinentes, sem oposição ao escopo autorizado nesta etapa.

| Corte | Consequência |
|---|---|
| TOLERANCIA-INTRA-10-2112-2345 | Confirma os dez minutos. `app/docs/CORTES.md:1059` |
| DIA-LISTA-UNICA-AO-DP-V3-2312-0935 | Conserva nomes na VM e separa os donos dos casos. `app/docs/CORTES.md:1549-1559` |
| DIA-POR-CAUSA-V3-2212-1300 | A cura do dia deve respeitar as autoridades e os limites do motor. `app/docs/CORTES.md:1265-1288` |
| POUSO-REGRAVA-2212-1900 | O futuro aval de construção e pouso da DIA deverá tratar a regravação das competências elegíveis. `app/docs/CORTES.md:1342` |

O Proibido atual permite a correção da migration existente da PERGUNTA, expressamente autorizada antes, e mantém vedadas migrations novas. (`app/docs/CORTES.md:2073`)

O Pronto herdado conserva os portões de cada obra. A alteração do item (2) precisa da correção de D2. L-010 continua exigindo registro do aval e das obras, L-096 exige cura na fonte quando aplicável e L-117 proíbe lei nova por iniciativa do fabricante. (`app/docs/LEIS.md:68,116,140`)

## NAO VERIFICADO

- Registro do QUATRO-RESPOSTAS-2612-0620 na árvore viva. O literal foi fornecido no anexo. [nao verificado]
- Implementação da PERGUNTA nas cópias p6/p7, resultados das suites, frequência da corrida das horas e medida de acesso Android. [nao verificado]
- Economia efetiva da fatia 1, limite seguro do pré-recorte GPS e desempenho após pouso. [nao verificado] [nao verificado]
- Os cinco casos de dia errado, os 125 dias completos da `ficha_mudadas`, as leituras cegas individuais e os TXT da competência 09. Os anexos descrevem esses resultados, mas os artefatos originais não estão disponíveis. [nao verificado]
- Cadastro e enquadramento SDF de cada pessoa da tabela. [nao verificado]
- Rearme do B3 da V3 executado no terminal do Ronald e a respectiva trilha. [nao verificado]

**Destino:** item (1) segue. Item (2) aguarda a correção de D2. Item (3) espera o pouso do (2). Item (4) segue com a lista ao DP e a seleção do candidato na sombra, até o novo aval de construção. (`app/docs/CORTES.md:2061-2063,2114`, `CLAUDE.md:177`)

## 26/12 06:38 · sessao 42406a0a5f8e · HAIKU-OPERADOR-PERGUNTA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED e mutantes | onde: app/core/tests/test_ia_catalogo.py:691, app/core/tests/test_ia_catalogo_chat.py:198

- c03: as duas frases completas vinculam cada percentual à escala correspondente. Substituir `casa_hoje` por `casaria` viola a asserção da linha 691.
- d09: retirar `pk__in=refs` de app/core/views_ia.py:941 viola `svc.assert_called_once()` em app/core/tests/test_ia_catalogo_chat.py:212.
- Resposta nova e ausência de pendência provadas nas linhas 216–217. Escolha válida pelo nome provada nas linhas 219–224.
- RED, mutantes e suíte aguardam execução pelo Code [nao verificado]. [nao verificado]

## 26/12 05:39 · sessao b4539e602414 · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: verde | proximo: Code verificar RED e suíte | onde: app/chamados/tests/test_resolver_decide.py:493

Acrescentado GPS ausente com batida da própria pessoa, preservando o caso sem batida (linhas 489–497).
Mutante `if batida:` em resolver_caso.py:116 acrescentaria um terceiro botão, contrariando a asserção da linha 497.
RED e suíte [nao verificado], conforme instrução. [nao verificado]

## 26/12 05:36 · sessao e7f352a5fd50 · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e suite | onde: app/core/runner_quarentena.py:75

- **K-1/K-2:** configuração antecipada para o runner. `smoke_processo.py` restaurado byte a byte à versão anterior.
- **K-3:** acrescentado teste de importação tardia, preservando o existente. `app/core/tests/test_smoke_processo_prazo.py:13`
- **RED e mutante:** executar isoladamente `SmokeProcessoCargaTardiaTest`. Apagar a configuração do runner deve deixar o comando ultrapassar o prazo. Resultado [nao verificado].
- **K-4/K-5:** selos conferidos, sem alteração. Nenhum fixa o número de linhas dos arquivos envolvidos.

  - `app/core/tests/test_selo_smoke_processo.py:1678`
  - `app/core/tests/test_quarentena.py:158`
  - `app/core/tests/test_esteira_status_verdade.py:28`
  - `app/chamados/tests/test_e4c_f5_validacao_plantio.py:55`

Suite e mutante não executados nesta máquina, conforme o brief. [nao verificado]

## 26/12 05:32 · sessao 65df614a751b · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: achado | proximo: Code certificar os REDs e sessão decidir os achados | onde: app/ponto/views.py:2786

### Achados D-6

- **Ausência:** sem permissão, as duas portas devolvem 302 sem mensagem de recusa. `app/ponto/views.py:2786`, `:2891`.
- **GPS ausente:** o catálogo exclui esse motivo da fila, embora o aval preveja sua decisão na gaveta. `app/chamados/catalogo/natureza.py:21`, `:44`, `:63`.
- **Régua:** os POSTs de corroborar e realocar não conferem o estado de cobrança do chamado. `app/chamados/views.py:477`, `:488`. Efeito em execução [nao verificado].

### D-0 — Prazo

Cura aplicada em [smoke_processo.py](core/tests/smoke_processo.py:15), preservando `monotonic()`.

RED proposto em `app/core/tests/test_smoke_processo_prazo.py:12`. O mutante remove `freezegun.configure`. O teste exige estouro do prazo antes da escrita da marca de conclusão.

**Imports tardios sob congelamento encontrados:**

- `app/chamados/tests/test_resolver_decide.py:1232`, `:1339`.
- `app/chamados/tests/test_atalho_he_na_central.py:581`.

Se ocorrerem como primeiro import do módulo, a configuração chega depois do início do congelamento. Ordem efetiva na suíte [nao verificado]. [nao verificado]

### Os 16 mutantes

| Mutante | Equivalente? | Teste destinado a matar o mutante ou guarda anterior | [nao verificado]
|---|---|---|
| a02 | Não | `test_resolver_decide.py::HoraExtraTest.test_he_exige_o_acesso_a_resolver_e_a_acao_de_autorizar` — linha 640. |
| a04 | Não | `test_resolver_decide.py::ExcecaoTest.test_aprovar_excecao_exige_a_pessoa_do_endereco_e_o_papel` — linha 366. |
| a06 | Não | Mesmo teste de a04, pela retirada da guarda do papel. | [nao verificado]
| a07 | Não | Mesmo teste de a02, pela exibição indevida do botão ao leitor da folha. | [nao verificado]
| a09 | Sim | `app/chamados/services/painel.py:155` limita a consulta a VIVOS, conforme `app/chamados/catalogo/motor.py:24`. |
| a10 | Não | `test_resolver_decide.py::PortasDaGavetaTest.test_ausencia_exige_editar_ausencias_na_gaveta_e_nas_duas_portas` — linha 825. |
| b01 | Não | `test_resolver_decide.py::TelaDoCasoTest.test_abre_primeiro_a_respondida_e_so_oferece_correcao_para_hora` — linha 440. |
| b03 | Não | `test_resolver_decide.py::TelaDoCasoTest.test_horario_implausivel_pede_motivo_na_gaveta_e_na_porta` — linha 460. |
| b06 | Não | Mesmo teste de b01, pela abertura indevida da pergunta sem resposta. | [nao verificado]
| b90 | Sim | `app/chamados/services/resolver_caso.py:54` e `app/chamados/juizes.py:1601` excluem perguntas validadas. |
| c01 | Sim | `app/chamados/catalogo/natureza.py:21`, `:44`, `:63` excluem GPS ausente da fila. |
| c02 | Não | `test_resolver_decide.py::GpsTest.test_batida_alheia_nao_aparece_nem_pode_ser_retratada` — linha 94. |
| d01 | Não | `test_resolver_decide.py::PortasDaGavetaTest.test_referencia_a_dia_alheio_nao_oferece_decisao_da_ausencia` — linha 855. |
| d07 | Não | `test_resolver_decide.py::PortasDaGavetaTest.test_regua_registrada_nao_oferece_as_acoes_da_regua_em_cobranca` — linha 905. |
| f06 | Não | `test_resolver_decide.py::HoraExtraTest.test_dia_decidido_fora_do_periodo_nao_abre` — linha 671. |
| f07 | Não | `test_resolver_decide.py::HoraExtraTest.test_retrato_de_outra_pessoa_nao_pode_alimentar_a_decisao` — linha 682. |

No d01, a guarda da raiz protege o caso comum. O teste cobre também um dia alheio cujo documento referencia uma raiz da própria pessoa, relação permitida pelo FK. `app/ponto/models.py:806`, `app/chamados/services/resolver_caso.py:134`, `:141`. Existência desse caso em produção [nao verificado].

### Entrega ao Code

- [smoke_processo.py](core/tests/smoke_processo.py:15)
- [test_smoke_processo_prazo.py](core/tests/test_smoke_processo_prazo.py:12)
- [test_resolver_decide.py](chamados/tests/test_resolver_decide.py:94)

Sintaxe AST e `git diff --check` conferidos. Suíte, REDs e execução dos mutantes [nao verificado], conforme o rito solicitado. Nenhuma alteração em código de produção. [nao verificado]

## 26/12 04:56 · sessao d2cf20a9060b · EXAME-NOTURNO-SEM-VEREDITO · leitura · origem=Code

RESUMO: achado | proximo: incorporar o fechamento por prazo à fatia (f) do Haiku | onde: eval/noturno.py:36-49

## 1. A causa

O harness executa três operações em série por pergunta.

| Operação | Onde | Custo |
|---|---|---|
| Oráculo | `eval/harness.py:75`, `eval/oraculo.py:107-124` | Docker exec e shell Django quando há medidor, com teto de 120 s. |
| Tiro | `eval/harness.py:14-29,52-61` | Requisição ao copiloto, com teto HTTP de 90 s. |
| Contexto real | `eval/harness.py:33-51,82` | Outro Docker exec, outro shell Django e nova obtenção do contexto, com teto de 120 s. |

O tempo `seg` mede somente o tiro HTTP. O custo individual do oráculo e do contexto real em produção é [nao verificado]. `eval/harness.py:22-29`.

**Conta pelo x_1:**

| Noite | Gravadas | Tiro médio | Tempo restante por pergunta* | Teto |
|---|---:|---:|---:|---:|
| 13/12 | 27 | 21,9 s | 22,5 s | 1.200 s |
| 23/12 | 23 | 25,4 s | 26,7 s | 1.200 s |
| 24/12 | 30 | 20,4 s | 19,6 s | 1.200 s |
| 25/12 | 50 | 11,4 s | 12,6 s | 1.200 s |

\* Aproximação calculada por `(1200 − soma dos tiros) / gravadas`. Inclui o entorno e eventual pergunta interrompida. `x_1_noites.txt:2-15`.

Hoje, pela última noite medida, cabem **50 de 72 perguntas**. Faltaram 22. Mantido o ritmo global de 24 s por pergunta, as 72 consumiriam aproximadamente 1.728 s, somente no harness. `x_1_noites.txt:14-15`.

O descarte é lógico. O bruto já gravado permanece disponível, mas:

- O harness só imprime `gravado:` depois de percorrer toda a lista. `eval/harness.py:73-87`.
- O `TimeoutExpired` em `noturno.py:36-37` fica sem tratamento. A execução termina antes de chamar o juiz e antes de produzir o relatório. `eval/noturno.py:38-49,113-114`.
- A escrita por linha não tem `flush` explícito. O corte também pode perder linhas ainda no buffer. `eval/harness.py:73-84`.

O juiz existente consegue julgar um arquivo parcial de JSONL válido. `eval/juiz.py:199-204,320-321`.

## 2. Entrada de obra

**(1) Já faz ou é produção?** É defeito do exame automático. O julgamento existe, mas o orquestrador impede sua execução quando vence o prazo. Cadastro e decisão do DP não resolvem a causa. `eval/noturno.py:36-49`.

**(2) Quanto afeta?** Treze noites consecutivas sem veredito no anexo fornecido. Na última, 22 perguntas ficaram sem execução completa. O backlog registra ausência de veredito desde 18/11. Colabs, dias e minutos por competência efetivamente afetados são [nao verificado]. `x_1_noites.txt:2-15`, `x_2_linha_do_backlog.txt:1`.

**(3) Cabe em saída existente?** Sim. O juiz e o relatório atuais podem aproveitar o bruto parcial e declarar sua cobertura. Isso resolve a perda do veredito e torna explícita a incompletude. `eval/juiz.py:199-204`, `eval/noturno.py:60-62,113-117`.

Colocar os quatro casos do Haiku no início também permite priorizá-los, pois hoje o diff os insere perto do fim do golden. Ainda faltaria demonstrar a ausência de regressão nos casos antigos. `eval/golden.py:345-356` (x_4), `eval/harness.py:67-74`.

**(4) Depende de juiz em obra?** Sim. Há cruzamento direto em `eval/harness.py` e `eval/juiz.py`.

O Haiku já acrescenta o descritor, dispensa `contexto_real` nos quatro pedidos e introduz o julgamento determinístico `pedido_confere`. `eval/harness.py:52-113` e `eval/juiz.py:200-243` (x_4).

Deve entrar como extensão da fatia **(f) do Haiku**, na mesma cópia, conforme a ENTRADA-DE-OBRA (4). `CLAUDE.md:273-276`.

**(5) Apetite.** Proponho uma entrega incorporada à fatia (f), com o teto compartilhado de duas voltas depois da primeira leitura do verificador. `CLAUDE.md:277-283`, `x_3_aval_do_haiku.txt:19`.

## 3. A menor cura na origem

| Arquivo e linha atual | Mudança proposta |
|---|---|
| `eval/harness.py:64-87` | Prazo cooperativo, encerramento limpo do arquivo, `flush` por linha e declaração do universo previsto, gravado e faltante. |
| `eval/harness.py:41-56`, `eval/oraculo.py:107-124` | Respeitar o tempo restante nas operações da pergunta. |
| `eval/noturno.py:36-49` | Tratar o limite e encaminhar ao juiz o arquivo exato da rodada, inclusive quando parcial. |
| `eval/noturno.py:60-62,90-114` | Relatar cobertura, ausência de veredito e estouros do juiz e do investigador. Gravar o relatório antes da investigação opcional. |
| `eval/estatisticas.py:14-35` | Explicitar a cobertura quando apresentar resultados parciais. |

O denominador deve ser a lista efetivamente carregada pelo harness, incluindo as exploratórias aceitas. O gerador pede quatro, mas o número aceito pode variar. `eval/gerador.py:15,101-129`, `eval/harness.py:67-72`.

Exemplo de resultado esperado para uma rodada como a de 25/12:

> INCOMPLETO — 50/72 perguntas gravadas. 22 não concluídas.  
> Julgamento das 50 gravadas — resultado a apurar.

O placar continua usando `VEREDITOS_OK`, e a comparação preserva a referência anterior de cada caso, mesmo quando ele falta numa noite parcial. `eval/noturno.py:26-27,51-62`, `eval/juiz.py:29`.

Há ainda um ajuste na mesma fatia do Haiku: o investigador atualmente ignora apenas `ok`. Ele pode investigar um `pedido_certo` e refazer sondas dos quatro casos. Deve respeitar os acertos e o julgamento exclusivamente do pedido. `eval/investigador.py:227-244`, `eval/juiz.py:29` (x_4).

A cura corrige a origem da perda, no próprio fechamento da rodada, consumindo os dados existentes e o juiz existente. É a aplicação da LEI-AKITA 1 e 2. `CLAUDE.md:11-16`.

### Horário

A declaração atual deriva o horário pelo vizinho das 05:35 e pelo piso das 04:06. A duração registrada na cópia é 1.802 s. Arredondando para 31 minutos, com dois minutos de folga, resulta **05:02**, com término orçado às 05:33. `app/config/crons.py:191,291-305,639-640`, `app/config/crons_duracao.json:56`.

Durante a execução rodam também o consumidor de eventos a cada minuto, alertas, detecção de ausências e lavras periódicas. `app/config/crons.py:397-433`.

Depois vêm pre-fechamento às 05:35, health crawl às 05:38 e geração das células às 05:50. Seguem os trabalhos da manhã, incluindo termômetro, reconciliação e cartório. `app/config/crons.py:443-503,671`.

O pico das 06:00 às 07:30 informado pelo Ronald tem intensidade em produção [nao verificado].

Aumentar isoladamente o teto do harness pode invadir esses trabalhos. O limite precisa considerar gerador, harness, juiz e investigador. `eval/noturno.py:29-44,92-94`.

### Quem recebe o aviso

O cron já passa pelo envelope `cron_run.sh`. Ele encaminha falhas à Pauta de sistema da **TI**, no tenant juliani, e encerra a pauta quando o cron se recupera. `app/config/crons.py:1600-1607,2020-2023`, `bin/cron_run.sh:27-38`, `app/core/services/crons_quebrados.py:57-82`.

Quando faltar veredito, o relatório deve registrar a falha e a execução deve terminar com código de erro, preservando essa porta de aviso. O recebimento efetivo dos avisos nas noites anteriores é [nao verificado].

## 4. Quem constrói

- **Sessão:** alterações em `eval/`, RED antes e Codex verificador. `x_3_aval_do_haiku.txt:19`, `CLAUDE.md:325-335`.
- **Opus:** eventual alteração em `app/config/crons.py`. `CLAUDE.md:330-331`.

**A cura inicialmente dispensa edição do cron.** O horário já é derivado da duração medida. Uma eventual mudança de duração deve passar pela derivação existente. `app/config/crons.py:269-305,639-640`.

Nenhum cron declara dependência do noturno na cópia examinada. Ele é classificado como infraestrutura. `app/config/crons.py:639-640,2442`.

## 5. Casos RED, descritos, sem rede

| Caso | Prova esperada |
|---|---|
| Prazo após dois de cinco casos | Fecha o arquivo válido, chama o juiz sobre os dois e relata três faltantes. `eval/harness.py:73-87` |
| Prazo antes do primeiro caso | Relatório com zero gravados, cinco faltantes, sem veredito e saída de erro. `eval/noturno.py:36-49` |
| Prazo durante o contexto | Preserva os casos anteriores e registra a pergunta interrompida como incompleta. `eval/harness.py:75-84` |
| Rodada antiga ao lado da atual | Julga exclusivamente o caminho da rodada atual. `eval/noturno.py:38-43` |
| Juiz demora ou falha | Relatório da cobertura permanece, com falha explícita do julgamento. `eval/noturno.py:43-49` |
| Investigador demora ou falha | O relatório e o veredito já obtido sobrevivem. `eval/noturno.py:92-114` |
| Quatro pedidos do Haiku | Pedido correto recebe `pedido_certo`, errado recebe `pedido_errado`, sem julgamento pelo LLM. `eval/juiz.py:236-243` (x_4) |
| Caso antigo ausente numa parcial | A ausência fica explícita e seu resultado anterior permanece disponível para a comparação seguinte. `eval/noturno.py:54-58` |

Todos executáveis com relógio, subprocessos e arquivos simulados. RED ainda não executado [nao verificado].

## 6. Teto e prova de conclusão

**Duas voltas compartilhadas com a fatia (f)**, conforme o aval do Haiku. `x_3_aval_do_haiku.txt:19`.

Na primeira madrugada após o pouso, a prova é: [nao verificado]

- **72/72 Golden julgadas**, sendo 68 antigas e quatro novas. `eval/golden.py:5-347`, x_4.
- **4/4 `pedido_certo`**. `eval/juiz.py:236-243` (x_4).
- **Zero regressões nos casos antigos**, comparadas por ID com a referência válida anterior. `eval/noturno.py:51-58`.
- **76/76 perguntas julgadas**, caso o gerador aceite as quatro exploratórias, e zero faltantes. `eval/gerador.py:101-129`.
- Relatório emitido dentro do corredor previsto. `app/config/crons.py:639-640`.

A noite-alvo é **26/12 às 05:02**, se o pouso ocorrer antes dela. Caso contrário, a primeira madrugada posterior ao pouso. Resultado dessas noites [nao verificado]. [nao verificado]

A entrada independente deve ser encerrada em favor da fatia (f), com o achado e o teto registrados, conforme `CLAUDE.md:273-283`.

## 26/12 04:50 · sessao e6fd3e7e5dca · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | casos 29 de 29 | proximo: conferir as lacunas de cadastro e de lei | onde: app/docs/LEIS.md:80

## Critérios da leitura

- A pausa batida a menor só indeniza quando a supressão supera 10 minutos. Nesse caso, indeniza-se o déficit inteiro, com adicional de 50%. A flag `intervalo_indenizavel` decide exclusivamente a pausa não batida. Nenhum dos 29 casos exige essa flag para decidir a indenização decorrente da pausa efetivamente batida. L-031, `app/docs/LEIS.md:79`, `app/docs/LEIS.md:80`, `app/docs/CORTES.md:1059`.
- A referência do intervalo é o cadastro. Nos dias com marcos declarados, considerei a diferença entre os dois marcos internos. Nas folgas, indiquei a referência dos dias vizinhos do mesmo vínculo e a condição cadastral. `app/docs/LEIS.md:80`.
- O trabalhado real é a extensão da jornada menos a pausa efetivamente gozada. Quando esta é inferior à cadastrada, mostro também o líquido decorrente da retirada integral do intervalo cadastrado pela redação da L-032. A articulação dessas duas grandezas para a pausa parcialmente suprimida merece confirmação de lei. `app/docs/LEIS.md:82`, `app/docs/PROMPTS.md:215`, `app/docs/PROMPTS.md:14`.
- Para HE, **P** é o previsto líquido pelos marcos do dia. O excedente apresentado é o candidato à HE diária, condicionado ao limite aplicável, à janela, à autorização e à tolerância. A supressão indenizada sai desse excedente. `app/docs/PROMPTS.md:3148`, `app/docs/PROMPTS.md:215`, `app/docs/LEIS.md:117`.
- Na CLT, a referência registrada é HE50. Na CCT, o percentual depende da régua cadastrada. Quando indico divisão em 50% e 100%, ela é condicionada à régua com degrau de 120 minutos exemplificada na lei. `app/docs/PROMPTS.md:1360`, `app/docs/LEIS.md:84`.
- O teto de atraso e saída antecipada usa o trabalhado real antes da janela de HE. Em folga, o teto é zero. `app/docs/LEIS.md:113`, `app/docs/PROMPTS.md:14`.

**Notação:** os valores de duração estão em minutos:segundos. Todas as batidas e marcos provêm do bloco identificado na primeira coluna de `x_1_ficha.md`, fornecido na mensagem. A ficha não tem linhas numeradas disponíveis nesta leitura. As referências `LEIS.md`, `PROMPTS.md` e `CORTES.md` da tabela correspondem aos arquivos em `app/docs/`.

## Os 29 dias

| n | Jornada | Intervalo batido (min) | Intervalo devido (min) e origem | Intrajornada a indenizar (min) | Trabalhado do dia (min) | HE do dia (min) e percentual | Atraso / saída antecipada (min) | Lei, arquivo:linha | O que falta |
|---|---|---:|---|---:|---|---|---|---|---|
| 1 — 1008, col114 | 04/11 12:50:55 · 04/11 17:00:05 · 04/11 18:00:47 · 04/11 21:11:16 | 60:42 | 60 — 14h–15h | 0 | 500:21 − 60:42 = **439:39** | 0 para P=440 | 170:55 / 0 brutos. Teto: **0:21 / 0** | L-031/032/093/097, LEIS.md:80,82,113,117 | Janela, tolerância e autorização [nao verificado] |
| 2 — 1009, col243 | 23/08 09:58:47 · 23/08 14:58:21 · 23/08 15:53:35 · 23/08 18:04:38 | 55:14 | 60 — 11h–12h | 0 | 485:51 − 55:14 = **430:37**. Retirada integral de 60: 425:51 | 0 sem autorização, com janela ativa. Candidato 10:37 ou 5:51, P=420, percentual CCT | 178:47 / 0 brutos. Teto **0 / 0** | L-031/032/084/093/097, LEIS.md:80,82,118,113,117 | CCT, tolerância, janela e autorização [nao verificado] |
| 3 — 1010, col263 | 24/08 08:50:54 · 24/08 16:12:34 · 24/08 17:12:22 · 24/08 19:00:39 | 59:48 | 60 — 14h–15h | 0 | 609:45 − 59:48 = **549:57**. Retirada de 60: 549:45 | 0 sem autorização, com janela ativa. Candidato 129:57 ou 129:45, P=420. Se degrau aplicável: 120 a 50% + 9:57 ou 9:45 a 100% | **0 / 0** | L-031/032/093/097, LEIS.md:80,82,113,117; PROMPTS.md:1360 | CCT, tolerância, janela e autorização [nao verificado] |
| 4 — 1011, col278 | 06/11 07:44:08 · 06/11 14:41:17 · 06/11 15:41:16 · 06/11 15:50:30 | 59:59 | 60 — 12h–13h | 0 | 486:22 − 59:59 = **426:23**. Retirada de 60: 426:22 | 0 se bloqueada ou tolerada. Candidato 6:23 ou 6:22, P=420, percentual CCT | 0 / 9:30 brutos. Teto **0 / 0** | L-031/032/093/097, LEIS.md:80,82,113,117 | CCT, tolerância, janela e autorização [nao verificado] |
| 5 — 1032, col502 | 01/12 06:02:48 · 01/12 16:53:01 · 01/12 17:53:26 · 01/12 18:00:06 | 60:25 | 60 — 14h–15h | 0 | 717:18 − 60:25 = **656:53** | 0 para P=660 | 0 / 59:54 brutos pelas pontas externas. Teto **3:07** para a soma | L-031/032/084/093, LEIS.md:80,82,118,113 | Rateio se a volta da pausa compõe o atraso; limite contratual [nao verificado] |
| 6 — 1072, col592 | 17/12 12:00:09 · 17/12 15:02:02 · 17/12 16:02:27 · 18/12 00:02:12 | 60:25 | 60 — 18h–19h | 0 | 722:03 − 60:25 = **661:38** | 0 sem autorização, com janela ativa. Candidato 221:38, P=440. Se degrau aplicável: 120 a 50% + 101:38 a 100% | **0 / 0** | L-031/032/085/093/097, LEIS.md:80,82,119,113,117 | CCT, tolerância, janela e autorização [nao verificado] |
| 7 — 1073, col592 | 21/12 11:58:30 · 21/12 15:15:50 · 21/12 16:13:50 · 22/12 00:02:43 | 58:00 | 60 — 18h–19h | 0 | 724:13 − 58:00 = **666:13**. Retirada de 60: 664:13 | 0 sem autorização, com janela ativa. Candidato 226:13 ou 224:13, P=440. Se degrau aplicável: 120 a 50% + 106:13 ou 104:13 a 100% | **0 / 0** | L-031/032/085/093/097, LEIS.md:80,82,119,113,117 | CCT, tolerância, janela e autorização [nao verificado] |
| 8 — 1074, col707 | 03/10 10:00:40 · 03/10 12:02:50 · 03/10 13:03:07 · 03/10 22:07:43 | 60:17 | 60 nos dias vizinhos de V1; folga sem marcos próprios | 0 para devido de 30 ou 60 | 727:03 − 60:17 = **666:46** | Folga comum: 0 se bloqueada; 666:46 a 100% se autorizada como folga trabalhada | **0 / 0** | L-031/093/097, LEIS.md:80,113,117; PROMPTS.md:299 | Intervalo cadastrado aplicável à folga e decisão de HE [nao verificado] |
| 9 — 1076, col769 | 10/09 07:10:00 · 10/09 10:14:38 · 10/09 11:13:38 · 10/09 19:03:53 | 59:00 | 60 — 13h–14h | 0 | 713:53 − 59:00 = **654:53**. Retirada de 60: 653:53 | 0 para P=660 | 0 / 176:07 brutos. Teto **0 / 5:07** | L-031/032/084/093, LEIS.md:80,82,118,113 | Limite contratual e janela [nao verificado] |
| 10 — 1077, col769 | 18/09 07:02:55 · 18/09 10:12:21 · 18/09 11:06:27 · 18/09 19:05:22 | 54:06 | 60 — 13h–14h | 0 | 722:27 − 54:06 = **668:21**. Retirada de 60: 662:27 | 0 se bloqueada ou tolerada. Candidato 8:21 ou 2:27 a 50%, P=660 | 0 / 174:38 brutos. Teto **0 / 0** | L-031/032/084/093/097, LEIS.md:80,82,118,113,117 | Jornada contratada, tolerância e autorização [nao verificado] |
| 11 — 1079, col788 | 19/12 13:11:11 · 19/12 18:52:36 · 19/12 19:40:09 · 19/12 22:17:52 | 47:33 | 60 — 16h–17h | **12:27 a 50%** | 546:41 − 47:33 = **499:08**. Retirada de 60: 486:41 | 0 sem autorização, com janela ativa. Candidato 499:08 − 420 − 12:27 = **66:41**, percentual CCT | 86:11 / 0 brutos. Teto **0 / 0** | L-031/032/093/097, LEIS.md:80,82,113,117; PROMPTS.md:215 | CCT, limite do turno partido, tolerância e autorização [nao verificado] |
| 12 — 1081, col789 | 05/09 07:30:58 · 05/09 14:44:55 · 05/09 15:44:16 · 05/09 15:51:26 | 59:21 | 60 — 12h–13h | 0 | 500:28 − 59:21 = **441:07**. Retirada de 60: 440:28 | 0 se bloqueada ou tolerada. Candidato 1:07 ou 0:28, P=440, percentual CCT | 0 / 28:34 brutos. Teto **0 / 0** | L-031/032/093/097, LEIS.md:80,82,113,117 | CCT, tolerância, janela e autorização [nao verificado] |
| 13 — 1082, col789 | 06/09 07:59:17 · 06/09 15:16:28 · 06/09 16:17:11 · 06/09 19:22:02 | 60:43 | 60 — 12h–13h | 0 | 682:45 − 60:43 = **622:02** | 0 sem autorização, com janela ativa. Candidato 182:02, P=440. Se degrau aplicável: 120 a 50% + 62:02 a 100% | **0 / 0** | L-031/032/086/093/097, LEIS.md:80,82,120,113,117 | CCT, tolerância e autorização [nao verificado] |
| 14 — 1083, col789 | 09/09 07:30:20 · 09/09 14:54:40 · 09/09 15:54:25 · 09/09 16:00:31 | 59:45 | 60 — 12h–13h, V1 | 0 | 510:11 − 59:45 = **450:26**. Retirada de 60: 450:11 | 0 sem autorização, com janela ativa. Candidato 10:26 ou 10:11, P=440, percentual CCT | 0 / 19:29 brutos. Teto **0 / 0** | L-031/032/093/097, LEIS.md:80,82,113,117 | CCT, tolerância e autorização desse dia [nao verificado] |
| 15 — 1085, col820 | 01/09 16:19:38 · 01/09 18:38:57 · 01/09 19:39:12 · 02/09 00:19:51 | 60:15 | 60 — 22h–23h, dia declarado V1 | 0 | 480:13 − 60:15 = **419:58** | 0 para P=660 de V1 | 0 / 400:09 brutos. Teto **0 / 240:02** em V1 | L-031/032/084/085/093, LEIS.md:80,82,118,119,113 | Aplicação do vínculo V2 sobreposto, caso altere o dia declarado [nao verificado] |
| 16 — 1086, col820 | 06/09 16:19:33 · 06/09 18:44:44 · 06/09 19:46:04 · 07/09 00:09:03 | 61:20 | 60 nos dias vizinhos de V1; folga materializada | 0 para devido de 30 ou 60 | 469:30 − 61:20 = **408:10** | 0 se bloqueada; 408:10 a 100% se autorizada como folga trabalhada. O feriado de 07/09 pertence à jornada iniciada naquele dia | **0 / 0** considerando V1 | L-031/085/093/097, LEIS.md:80,119,113,117; PROMPTS.md:299 | Intervalo da folga, eventual efeito de V2 e autorização [nao verificado] |
| 17 — 1087, col840 | 19/09 07:02:09 · 19/09 13:34:50 · 19/09 14:34:20 · 19/09 17:00:06 | 59:30 | 15 pelos marcos 15:15–15:30; 60 pelo piso se aferido pela jornada efetiva superior a 6h | 0 em ambos os valores devidos | 597:57 − 59:30 = **538:27**. Retirada de 60: 537:57 | 0 sem autorização, com janela ativa. Candidato 193:27 ou 192:57 para P=345. Se degrau aplicável: 120 a 50% + 73:27 ou 72:57 a 100% | 0 / 119:54 brutos. Teto **0 / 0** | L-031/032/084/093/097, LEIS.md:80,82,118,113,117; PROMPTS.md:3744,3758 | Limite contratual, CCT e incidência do piso no alongamento de jornada curta [nao verificado] |
| 18 — 1091, col868 | 16/11 19:16:15 · 17/11 03:39:16 · 17/11 04:35:52 · 17/11 06:49:36 | 56:36 | 60 — 01h–02h | 0 | 693:21 − 56:36 = **636:45**. Retirada de 60: 633:21 | 0 para P=660 | 76:15 / 0 brutos. Teto **23:15 / 0** | L-031/032/085/093, LEIS.md:80,82,119,113 | Jornada contratada e janela [nao verificado] |
| 19 — 1092, col868 | 24/11 19:06:38 · 25/11 03:30:46 · 25/11 04:33:22 · 25/11 08:04:34 | 62:36 | 60 — 01h–02h | 0 | 777:56 − 62:36 = **715:20** | 0 sem autorização, com janela ativa. Candidato **55:20 a 50%**, P=660 | 66:38 / 0 brutos. Teto **0 / 0** | L-031/032/085/093/097, LEIS.md:80,82,119,113,117 | Jornada contratada, tolerância e autorização [nao verificado] |
| 20 — 1093, col872 | 14/09 09:58:51 · 14/09 13:08:15 · 14/09 14:09:28 · 14/09 18:31:06 | 61:13 | 60 — 16h–17h | 0 | 512:15 − 61:13 = **451:02** | 0 sem autorização, com janela ativa. Candidato 11:02, P=440, percentual CCT | 0 / 108:54 brutos. Teto **0 / 0** | L-031/032/093/097, LEIS.md:80,82,113,117 | CCT, tolerância e autorização [nao verificado] |
| 21 — 1094, col899 | 15/11 10:06:32 · 15/11 13:00:04 · 15/11 14:00:05 · 15/11 20:00:04 | 60:01 | 60 nos dias vizinhos de V2; feriado sem marcos próprios | 0 para devido de 30 ou 60 | 593:32 − 60:01 = **533:31** | **533:31 a 100%**, feriado trabalhado em dia declarado folga de V2, pagamento direto pelo ciclo | **0 / 0** | L-031/086/093/097, LEIS.md:80,120,113,117; PROMPTS.md:1370,3176 | Intervalo cadastrado no feriado [nao verificado] |
| 22 — 1095, col911 | 08/09 09:58:19 · 08/09 12:41:11 · 08/09 13:38:49 · 08/09 22:05:13 | 57:38 | 70 — 14:40–15:50 | **12:22 a 50%**, se os 70 declarados são o devido; 0 se devido de 60 | 726:54 − 57:38 = **669:16**. Retirada de 70: 656:54 | 0 sem autorização, com janela ativa. Candidato **216:54 a 50%**, P=440, considerando indenização de 12:22 | **0 / 0** | L-031/032/034/093/097, LEIS.md:80,82,84,113,117; PROMPTS.md:215 | Confirmação do devido de 70, janela e autorização [nao verificado] |
| 23 — 1096, col915 | 12/10 13:03:53 · 12/10 15:01:10 · 12/10 15:57:49 · 12/10 21:23:53 | 56:39 | 60 — 18h–19h | 0 | 500:00 − 56:39 = **443:21**. Retirada de 60: 440:00 | HE100 por feriado = **0**, pois o plantão é previsto e o vínculo trabalha em feriado. Candidato de HE diária 3:21 ou 0, condicionado à régua CCT | 0 / 96:07 brutos. Teto **0 / 0** | L-031/032/086/093/097, LEIS.md:80,82,120,113,117 | CCT, tolerância e critério da HE diária [nao verificado] |
| 24 — 1103, col923 | 19/12 19:25:23 · 20/12 01:15:44 · 20/12 02:14:08 · 20/12 05:07:26 | 58:24 | 60 — 04h–05h | 0 | 582:03 − 58:24 = **523:39**. Retirada de 60: 522:03 | 0 sem autorização, com janela ativa. Candidato 103:39 ou 102:03, P=420, percentual CCT | 0 / 142:34 brutos. Teto **0 / 0** | L-031/032/084/085/093/097, LEIS.md:80,82,118,119,113,117 | Limite do turno partido, CCT, janela e autorização [nao verificado] |
| 25 — 1104, col923 | 24/12 19:34:08 · 25/12 01:01:14 · 25/12 02:00:46 · 25/12 05:06:58 | 59:32 | 60 — 04h–05h | 0 | 572:50 − 59:32 = **513:18**. Retirada de 60: 512:50 | HE100 do feriado de 25/12 = **0** pela L-085. Candidato 93:18 ou 92:50, P=420, condicionado à autorização e à CCT | 0 / 143:02 brutos. Teto **0 / 0** | L-031/032/085/093/097, LEIS.md:80,82,119,113,117 | Limite do turno partido, CCT, janela e autorização [nao verificado] |
| 26 — 1108, col926 | 05/09 11:01:41 · 05/09 12:06:59 · 05/09 12:59:02 · 05/09 20:01:51 | 52:03 | 60 nos dias vizinhos de V1; folga sem marcos próprios | 0 para devido de 30 ou 60 | 540:10 − 52:03 = **488:07**. Retirada de 60: 480:10 | 0 se bloqueada. 488:07 ou 480:10 a 100% se autorizada e aplicável a regra de folga trabalhada | **0 / 0** | L-031/032/093/097, LEIS.md:80,82,113,117; PROMPTS.md:299 | Intervalo cadastrado da folga, autorização e vigência do percentual na comp. 09 [nao verificado] |
| 27 — 1117, col967 | 01/10 11:59:47 · 01/10 15:29:59 · 01/10 16:28:17 · 01/10 20:36:38 | 58:18 | 60 — 18h–19h | 0 | 516:51 − 58:18 = **458:33**. Retirada de 60: 456:51 | 0 sem autorização, com janela ativa. Candidato 18:33 ou 16:51, P=440, percentual CCT | 0 / 143:22 brutos. Teto **0 / 0** | L-031/032/093/097, LEIS.md:80,82,113,117 | CCT, tolerância e autorização [nao verificado] |
| 28 — 1118, col967 | 07/10 12:00:34 · 07/10 15:44:12 · 07/10 16:48:42 · 07/10 20:30:54 | 64:30 | 60 — 18h–19h | 0 | 510:20 − 64:30 = **445:50** | 0 se bloqueada ou tolerada. Candidato 5:50, P=440, percentual CCT | 0 / 149:06 brutos. Teto **0 / 0** | L-031/032/093/097, LEIS.md:80,82,113,117 | CCT, tolerância e autorização [nao verificado] |
| 29 — 1120, col988 | 17/12 13:31:46 · 17/12 16:00:40 · 17/12 16:59:37 · 17/12 22:47:53 | 58:57 | 60 — 19h–20h | 0 | 556:07 − 58:57 = **497:10**. Retirada de 60: 496:07 | 0 sem autorização, com janela ativa. Candidato 77:10 ou 76:07, P=420, percentual CCT | 0 / 72:07 brutos. Teto **0 / 0** | L-031/032/093/097, LEIS.md:80,82,113,117 | Limite do turno partido, CCT, tolerância e autorização [nao verificado] |

## Consolidação

### 1. Intrajornada igual a zero pela lei

**27 dias de 19 pessoas**, considerando o intervalo devido pelos marcos declarados e, nas quatro folgas sem marcos, o devido de 30 ou 60 minutos. Todos esses casos têm pausa suficiente ou supressão dentro da tolerância de 10 minutos. L-031, `app/docs/LEIS.md:80`, `app/docs/CORTES.md:1059`, aplicada às 29 fichas de x_1.

### 2. Intrajornada indenizável

| Caso | Pessoa | Devido | Batido | Indenização |
|---|---|---:|---:|---:|
| 11 — 1079 | col788 | 60:00 | 47:33 | 12:27 |
| 22 — 1095 | col911 | 70:00, conforme marcos | 57:38 | 12:22, condicionada ao devido de 70 |
| **Total** | **2 pessoas** | | | **24:49** |

Adicional de 50% sobre ambos os déficits. Se o devido cadastral do caso 22 for de 60 minutos, o total passa a **12:27**, em uma pessoa, e os dias com indenização zero passam a 28, de 20 pessoas. `app/docs/LEIS.md:80`.

### 3. Dependência de cadastro

| Informação | Dias |
|---|---:|
| Flag `intervalo_indenizavel` necessária para decidir a pausa batida | **0** |
| Intervalo a confirmar em folga sem marcos próprios, com indenização zero tanto para 30 como para 60 minutos | **4** |
| Confirmação do devido de 70 minutos que pode alterar a indenização | **1** |
| Excedente diário positivo candidato a HE, condicionado à régua, tolerância e decisão aplicáveis | **20** |
| Folga comum trabalhada condicionada à decisão de HE | **3** |

São **29 dias de 21 pessoas** no universo fornecido. A autorização de HE e os cadastros necessários para fechar os valores condicionais estão [nao verificado]. `app/docs/LEIS.md:79`, `app/docs/LEIS.md:80`, `app/docs/LEIS.md:117`, `app/docs/PROMPTS.md:1360`, `app/docs/PROMPTS.md:3636`.

### 4. Perguntas distintas de lei

1. **Pausa parcialmente suprimida.** Qual valor deve constar como trabalhado remunerável do dia, quando o real pela batida e o líquido pela retirada integral do intervalo cadastrado divergem? Casos **2, 3, 4, 7, 9, 10, 11, 12, 14, 17, 18, 22, 23, 24, 25, 26, 27 e 29**. A L-032 manda retirar o cadastrado e o corte BUG-HE-INTRA-DOBRADA prevê trabalhado efetivo com supressão indenizada. A articulação para todos esses casos não está explicitada. `app/docs/LEIS.md:82`, `app/docs/PROMPTS.md:215`.

2. **Intervalo superior a 60 minutos.** No caso **22**, a L-031 enumera 30 ou 60 minutos, mas os marcos declaram 70. A indenização de 12:22 decorre dos 70 minutos. A hipótese de prevalência de 60 precisa de confirmação. `app/docs/LEIS.md:80`.

3. **Jornada curta alongada além de seis horas.** No caso **17**, o dia declarado prevê 15 minutos de pausa e foram efetivamente trabalhadas mais de seis horas. O corte do mínimo legal não explicita se a aferição da duração é pelo contratado ou realizado nesse caso. A resposta não altera a indenização, que é zero em ambas as hipóteses. `app/docs/PROMPTS.md:3744`, `app/docs/PROMPTS.md:3758`.

4. **Rateio da pontualidade com intervalo deslocado.** No caso **5**, o teto da soma é de 3:07. Pelas pontas externas, todo esse valor corresponde à saída antecipada. A lei não responde expressamente como a volta da pausa deslocada participa do rateio. `app/docs/LEIS.md:82`, `app/docs/LEIS.md:113`, `app/docs/PROMPTS.md:3672`.

5. **Folga trabalhada na competência 09.** Casos **16 e 26**. A janela de HE alcança a competência 09, mas o corte específico da folga trabalhada declara vigência a partir da competência 10. A incidência histórica dessa regra de pagamento exige esclarecimento. `app/docs/LEIS.md:117`, `app/docs/PROMPTS.md:299`.

**29 casos respondidos, com as condições e lacunas acima.** Somente leitura dos documentos autorizados e cálculo sobre x_1. Nenhum arquivo criado, editado ou apagado.

## 26/12 04:38 · sessao da9605969e49 · V3-BATERIA-DE-CASOS-PELA-REGRA · verificador · origem=Code

RESUMO: verde | fila 0 | commit a1175d306c687d71f3aa333b23d6c60b5b353f20 | proximo: selos de host, suite inteira da árvore de pouso e opus final | onde: CLAUDE.md:175-178

**O motivo que retirou o col1023 do lote anterior foi corrigido.** O teste reproduz o turno fechado e certifica a resposta da regra nas fronteiras contratadas. `app/ponto/tests/test_v3_col1023_particao_calculador.py:38-114`.

## 1. Fidelidade da montagem

- A entrada de 12/11 está gravada no banco de teste e permanece fora do recorte entregue ao motor. O teste confere explicitamente as batidas desse recorte. `app/ponto/tests/test_v3_col1023_particao_calculador.py:45-53`.
- O provedor `ultima_batida` consulta a mesma autoridade usada pelo fechamento, sem corte temporal. `app/ponto/turnos.py:3032-3038`, `app/ponto/services/fechamento.py:345-348,869-872,1007-1010`.
- O pareador usa o fato posterior para fechar o turno na saída de 06/11. O teto de fechamento é **500 + 240 = 740 minutos**, suficiente para o par de 500,8402 minutos. Isso também corrige a referência a 680 minutos no laudo anterior. `app/ponto/turnos.py:73-89,1141-1173`.
- O teste exige turno fechado, as duas pontas reais e efetivas e exatamente um período pertencente ao dia 06/11. A geometria coincide com a sonda fornecida. `app/ponto/tests/test_v3_col1023_particao_calculador.py:63-75`, `x_2_dia_real_do_motor.txt:6-7`.

Os elementos fictícios e as simplificações da montagem estão declarados no cabeçalho. `app/ponto/tests/test_v3_col1023_particao_calculador.py:7-10`.

## 2. Gabaritos pela regra

| Conta | Resultado |
|---|---:|
| Distância da entrada ao marco | 279,8769167 min |
| Distância da saída ao marco | 279,0367167 min |
| Duração real | 8h20min50,412s |
| 30.050,412 segundos ÷ 60 | **500,8402 min** |
| Previsto (500 − 60) | 440 min |

Fonte das entradas da conta: `app/ponto/tests/test_v3_pausa_l084.py:73-80`, `app/ponto/tests/test_v3_col1023_particao_calculador.py:39-41`.

- **Pausa zero.** As duas pontas excedem 180 minutos de distância dos respectivos marcos. A L-084 recusa o cadastro como descrição desse turno, inclusive para desconto da pausa pré-assinalada. `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:3996`.
- **Pontualidade zero.** A L-084 determina a dispensa. A L-093 também limita o desconto a zero, pois o trabalhado supera o previsto em 60,8402 minutos. `app/docs/LEIS.md:113,118`.
- **Janela HE.** A L-084 precede a janela e preserva as pontas reais. `app/docs/PROMPTS.md:250`.
- **Partição.** Um par fechado, carimbado, crescente, identificado e único exige o censo `(1, 0, 0, 0, 0, 0)`. `app/docs/LEIS.md:119`, `app/ponto/calculador/periodo.py:661-667,751-766,822`.
- **Publicação.** Os mesmos 500,8402 minutos são exigidos no calculador e no `DiaPago` do oráculo, pelas portas usadas pelo fechamento. `app/ponto/tests/test_v3_col1023_particao_calculador.py:78-114`, `app/ponto/services/fechamento.py:1526-1555`.

Os gabaritos atendem à L-110 e ao item 13 da LEI-AKITA. `app/docs/LEIS.md:138`, `CLAUDE.md:40-48`.

## 3. Pino, gêmeo e mutantes

O pino cobra a acusação de Cadastro x Realidade com o dia, as duas pontas reais e os respectivos marcos cadastrados. A resposta decorre da L-084 e do corte que exige a identidade do dia. `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:1482`, `app/ponto/tests/test_v3_col1023_particao_calculador.py:116-124`.

A causa da ausência é demonstrável pelo código. A saída próxima das 18:00 faz o calculador retirar o marco de saída. A comparação das duas pontas deixa de produzir a acusação. `app/ponto/calculador/regras.py:284-289`, `app/ponto/motor_calculo_v2.py:2334-2337,2360-2376`.

O gêmeo primeiro confirma a existência do dia, o trabalhado e os descontos. Somente então exige a ausência da chave CxR. Quando a acusação aparecer, o gêmeo falhará. Quando aparecer integralmente correta, o pino também sinalizará sucesso inesperado. `app/ponto/tests/test_v3_col1023_particao_calculador.py:78-88,116-128`.

| Mutante de x_5 | Guarda que o combate |
|---|---|
| M1 — ignorar fato posterior | Identidade do par e turno fechado, teste:63-69 | [nao verificado]
| M2 — fechado classificado como aberto | Censo da releitura, teste:99-100 | [nao verificado]
| M3 — descartar par fechado | Presença do dia e trabalhado, teste:83-85 | [nao verificado]

As mortes dos três mutantes e o vermelho sem o pino foram informados no pedido. Seus resultados de execução e respectivas linhas de falha estão [nao verificado]. As guardas acima estão no arquivo `app/ponto/tests/test_v3_col1023_particao_calculador.py:63-100`.

## 4. Limites declarados

A intra indenizada e a HE estão expressamente fora do caso. Nenhuma asserção fixa valores para essas rubricas. Os mapas vazios da lavratura também estão declarados como simplificação. `app/ponto/tests/test_v3_col1023_particao_calculador.py:9-10,78-114`.

## 5. Mensagem do commit [nao verificado]

Cada afirmação do anexo x_4 confere com o código e o contrato.

| Afirmação | Prova |
|---|---|
| Turno fechado como no dado real | `turnos.py:1151-1173`, `x_2_dia_real_do_motor.txt:6` |
| Fato posterior pelo provedor do fechamento | `fechamento.py:869-872` |
| 500,8402 minutos e descontos zero | `LEIS.md:113,118`, `PROMPTS.md:3996` |
| Um relido, zero abertos | `test_v3_col1023_particao_calculador.py:99-100` |
| Dia publicado nas duas fronteiras | `test_v3_col1023_particao_calculador.py:83-85,107-114` | [nao verificado]
| CxR pinada com gêmeo | `test_v3_col1023_particao_calculador.py:116-128` |
| Só teste | `x_4_commit.diff`, arquivo de teste novo de 128 linhas | [nao verificado]

A cópia está sem metadados Git. A comparação independente do commit com `07a8a4017` está [nao verificado].

## 6. Triagem pelo PRINCÍPIO 7b

**Bloqueios novos: 0. Achados novos de fila: 0.**

A pendência de CxR já identificada tem dono ESTRUTURA e destino na cura correspondente da v3. As perguntas de intra e HE permanecem registradas para resolução posterior. `app/ponto/tests/test_v3_col1023_particao_calculador.py:10,116-128`.

**Parecer favorável à continuidade do rito de pouso**, condicionado aos portões ainda pendentes. `CLAUDE.md:166-178`, `.claude/skills/cura-e-selos/SKILL.md:50-57`.

Suite inteira, selos de host, opus final e ensaio do dia estão [nao verificado]. [nao verificado]

_7064 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
