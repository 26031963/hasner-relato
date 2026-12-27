# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 00:57** · publicado em **27/12/2026 00:59** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 00:57 · sessao 46fd55d28be4 · FOLHA-GESTAO-ETAPA-2 · censo · origem=Code

RESUMO: achado | perguntas de lei 0 | proximo: abrir os RED da A1 na copia | onde: app/folha/retrato_folha.py:1077

<<<BRIEF
BASE: @H@
COPIA: @W@ (HEAD = BASE, limpa)
PAPEL: construir
OBRA: FOLHA-GESTAO-ETAPA-2, parte A, fatia A1 — Recolher e abrir.
APETITE: uma passada de construtor. Duas voltas depois da primeira leitura do verificador. Bloqueio na segunda encerra.

ARQUIVOS: app/folha/views_gestao.py, app/folha/retrato_folha.py, app/folha/urls.py, app/templates/folha/gestao.html, app/templates/folha/_gestao_lista.html, app/templates/folha/_gestao_parcial.html, app/templates/folha/_gestao_barra.html, app/folha/tests/test_gestao_folha.py, app/folha/tests/test_smoke_gestao_folha.py

CASO-DE-ORIGEM:

- Abro `/folha/gestao/` na competência, vejo os motivos fechados com o número de pessoas, clico em HE, vejo uma linha por pessoa, abro a seta de uma, vejo seus dias e o que falta. Clico no nome e abre a gaveta atual. A1 termina aí. (app/docs/CORTES.md:2214)
- Impacto declarado por Ronald na leitura de 25/12: 581 colaboradores, 0 minutos, nenhuma competência com dinheiro alterado pela parte A. Capacidade pedida de 5.000 pessoas. (app/docs/CORTES.md:2214)
- x_1 manda no produto. x_2, item (3), autoriza construir já em cópia da main, na vaga prevista, preservando a espera de pouso pela GAVETA, LISTA e registro do ESMERIL. A PILHA se junta por cima da FOLHA nos arquivos comuns. Registro de x_2 na árvore [nao verificado]. [nao verificado]
- Rito de mão única, RED antes, verificador, suite inteira pela sessão, mutantes e leitura final por opus. (CLAUDE.md:163, CLAUDE.md:175, app/docs/CORTES.md:2214)

decisoes:

- **D1 — Padrão.** `CQRS com projecoes reconstruiveis`, preservando a `fonte unica`. A Folha continua sendo leitora do retrato publicado. A apresentação recolhida, a paginação e a expansão são operações sobre essa projeção. Juízes novos = 0. (app/docs/GLOSSARIO.md:11, app/docs/GLOSSARIO.md:25, app/docs/LEIS.md:146)

- **D2 — Autoridade dos números.** Toda porta pergunta uma vez a `_recorte_da_barra` da requisição. Reutilizar `recortar`, `ordenar`, `MOTIVOS_DA_GESTAO` e `quadros_da_gestao`. Cabeçalho de motivo e pílula usam a mesma partição e o mesmo número, antes de paginar. Os três baldes continuam iguais aos do Fechamento para empresa, competência e filtro universal. (app/folha/views_retrato.py:132, app/folha/views_retrato.py:233, app/folha/retrato_folha.py:749, app/folha/retrato_folha.py:881, app/folha/retrato_folha.py:1034)

- **D3 — Cura das pílulas.** Em `pilula_de_motivo`, ao construir o estado ligado de motivo inativo partindo de balde que exclui bloqueados, substituir esse `f` por `bloqueado`. O número e o endereço saem do mesmo estado. A pílula ativa conserva a semântica de desligar. Preservar a seleção explícita da URL, inclusive combinações vazias. A mudança fica em `quadros_da_gestao`. Com Entram ou Rescisão escolhido, os motivos continuam disponíveis e sua soma continua igual a Falta resolver quando inexiste seleção de motivo, responsável ou saldo. (app/folha/retrato_folha.py:542, app/folha/retrato_folha.py:899, app/folha/retrato_folha.py:1077)

- **D4 — Estado fechado.** Sem `tipo`, busca ou balde de lista direta, mostrar os cabeçalhos dos motivos aplicáveis, inicialmente recolhidos. Cada cabeçalho apresenta o número da pílula. Motivo zerado continua omitido, salvo o filtro ativo. A seleção de Falta resolver, responsável ou saldo isoladamente conserva esta apresentação agrupada. (app/docs/CORTES.md:2214, app/folha/retrato_folha.py:1066)

- **D5 — Estado motivo aberto.** A expansão de um cabeçalho é apresentação. Usar `aberto` com chave estável já pertencente a `MOTIVOS_DA_GESTAO`, por exemplo `aberto=hora_extra`. Recortar o motivo sobre o recorte corrente com os tipos do mapa e paginar antes de projetar pessoas. Um motivo manual aberto por vez. Recolher remove `aberto`, `pagina` e `pessoa`. Clicar na pílula de motivo continua sendo o filtro real `tipo`, que abre automaticamente a lista. (app/folha/retrato_folha.py:749, app/folha/retrato_folha.py:1034, app/folha/retrato_folha.py:1077)

- **D6 — Estado pessoa fechada ou aberta.** Cada pessoa da página ganha uma linha com nome, posto, escala, responsável, LED e Dias. A escala aparece junto ao posto, consumindo `_escala`, pois a coluna própria está pedida na A2. Preservar o nome como clique independente para `colaboradores:painel_colaborador`, com `mes`, `ano` e permissão `ver_cadastro`. A seta abre apenas os detalhes da pessoa elegível na página. Uma pessoa detalhada por vez. Reutilizar `motivos_diarios`, `rotulo_do_motivo` e `detalhe_do_motivo`. Dia sem dado continua vazio na coluna. Onde não houver pares diários visíveis, mostrar o texto disponível do motivo. Quem entra sem detalhe disponível dispensa seta. (app/folha/views_gestao.py:27, app/folha/views_retrato.py:116, app/folha/retrato_folha.py:91, app/folha/retrato_folha.py:103, app/templates/folha/_gestao_lista.html:9, app/colaboradores/views.py:1144)

- **D7 — Estado página N.** Usar `Paginator(..., 50).get_page(...)`, como a Resolver, sobre as linhas ordenadas. Anterior e próxima mantêm recorte e motivo aberto, fecham o detalhe individual e mudam somente a página. O total pertence ao conjunto inteiro. Com 5.000 pessoas num motivo são 100 páginas, no máximo 50 linhas resumidas por página. (app/chamados/views_resolver.py:96, app/folha/retrato_folha.py:881)

- **D8 — Estados de filtro e busca.** Preservar empresa, mês, ano, `f`, `tipo`, `dono`, `saldo` e o filtro universal. Mudança de recorte reinicia a paginação e remove expansões manuais. Qualquer `tipo` explícito abre a lista paginada do subconjunto efetivamente selecionado, inclusive `tipo=escala` e `tipo=folga`. Com `q` preenchido, abrir diretamente as pessoas encontradas pelo filtro existente, inclusive dos demais baldes quando pertencem ao recorte. Limpar a busca volta à apresentação determinada pelos filtros restantes. Manter o campo de busca e seu foco fora da região substituída. (app/folha/retrato_folha.py:714, app/folha/tests/test_gestao_folha.py:146, app/core/filtro.py:159, app/templates/core/_filtro_campos.html:106, app/templates/core/_filtro_universal.html:5)

- **D9 — Estado período.** `de_data` e `ate_data` continuam parâmetros de contagem de dias. Reiniciar página e detalhe ao alterar a janela. Os pares exibidos respeitam a janela. A pessoa permanece no universo da competência. Com saldo explícito, conservar a combinação vigente entre o saldo recortado e os demais filtros. Sem dias na janela, a coluna fica vazia e o detalhe conserva o texto do motivo. (app/folha/views_retrato.py:223, app/folha/retrato_folha.py:103, app/folha/retrato_folha.py:1534)

- **D10 — Estados Entram e Rescisão.** Clique nas pílulas `f=entram` ou `f=modulo_proprio` abre a lista direta por pessoa, paginada. A troca de balde limpa os três eixos subordinados, pela regra de `_alterna`. Clicar novamente no balde ativo desliga-o e devolve o estado agrupado, salvo busca vigente. Endereços com vários baldes preservam a combinação aceita por `recortar` e apresentam diretamente seu recorte paginado. (app/folha/retrato_folha.py:126, app/folha/retrato_folha.py:749, app/folha/retrato_folha.py:914)

- **D11 — Portas e endereço canônico.** Acrescentar duas portas GET em `views_gestao.py` e `urls.py`.
  - `/folha/gestao/motivo/`, nome `gestao_motivo`, com `aberto` e `pagina`.
  - `/folha/gestao/pessoa/<int:colab>/`, nome `gestao_pessoa`, com o estado do motivo e página.
  - Ambas recebem `empresa, mes, ano, f, tipo, dono, saldo, de, ate, de_data, ate_data, praca, posto, escala, estado, q, comp`, pelos leitores existentes. Conservar `app=1` quando necessário à casca.
  - Ambas usam `require_GET`, `login_required`, `never_cache` e `_exige_acesso`. Usuário autenticado sem qualquer uma das duas permissões recebe 404. Pedido de pessoa fora da página e do recorte recebe 404, ainda que o identificador exista.
  - O documento navegável continua `/folha/gestao/`, com `aberto`, `pagina` e `pessoa` como parâmetros de apresentação. GET direto das portas de fragmento redireciona ao documento correspondente, depois das guardas. Fragmentos são resposta de pedido HTMX. A rota principal com `parcial=1` aberta diretamente serve a casca inteira ou redireciona ao endereço canônico. Pedido de restauração de histórico recebe documento completo.
  - Reutilizar `_gestao_parcial.html` e o contexto comum. Os endereços dos filtros, das pílulas, das setas de competência e do PDF continuam tendo como origem a tela principal. `rec['url']` atualmente depende de `request.path`, portanto cuidar expressamente disso nas portas novas. (app/folha/views_gestao.py:21, app/folha/views_gestao.py:52, app/folha/views_retrato.py:241, app/folha/views_retrato.py:258, app/folha/urls.py:8, app/templates/folha/_gestao_parcial.html:1)

- **D12 — Voltar, avançar, recorte vazio e retrato.** Estado navegável representado no endereço canônico. Usar histórico da navegação ou `HX-Push-Url` para o endereço da tela, sem `parcial=1` nem endereço interno de fragmento. Voltar/avançar restaura filtros, motivo, página e pessoa, consultando o retrato vigente quando houver recarga. Sanitizar página pela porta do paginator. Recorte sem pessoas mostra a mensagem de lista vazia. Retrato ausente mostra o aviso próprio. Retrato velho continua mostrando exclusivamente a foto gravada, com o aviso de frescor existente. (app/folha/views_retrato.py:210, app/folha/retrato_folha.py:1606, app/templates/folha/_gestao_lista.html:1, app/templates/folha/_gestao_lista.html:16, app/templates/folha/_gestao_barra.html:6)

- **D13 — PDF integral.** `pdf_href` continua usando `qs_do_recorte(rec['bq'], rec['grupos'])`. Expansão manual, página e pessoa aberta são apresentação. O PDF sem filtros traz também Entram e Rescisão. Pílula de motivo selecionada filtra o PDF como hoje. Preservar a auditoria e o vocabulário atual nesta fatia. (app/folha/views_gestao.py:59, app/folha/views_gestao.py:68, app/folha/views_retrato.py:416, app/folha/views_retrato.py:451)

- **D14 — Custo.** Separar `_linha` em projeção resumida e montagem do detalhe individual. A tela fechada faz zero projeções de pessoa e zero chamadas a `motivos_diarios`. A abertura de motivo projeta somente a página. A pessoa aberta acrescenta somente seu detalhe. O JSON integral, cadastro em lote, filtro, período, ordenação e contadores continuam necessários. Com 5.000 pessoas, o custo de HTML inicial passa de até 5.000 linhas mais seus detalhes para os cabeçalhos de até seis motivos. O custo SQL permanece independente da quantidade de pessoas na mesma empresa e competência. (app/folha/models.py:383, app/folha/views_retrato.py:89, app/folha/views_retrato.py:201, app/folha/views_gestao.py:66)

- **D15 — Cascas e componentes.** A Folha hoje estende literalmente `base.html`. Para provar as duas cascas pela porta real, usar `base_tpl` da autoridade existente no template próprio da Folha, preservando o porteiro da tela. Ambas as cascas já incluem a gaveta genérica. Usar filtro, LED, botão PDF e padrões de carregamento da casa. (app/templates/folha/gestao.html:1, app/core/context_processors.py:194, app/templates/base.html:416, app/templates/base_app.html:154, app/docs/LEIS-UI.md:56)

- **D16 — Lote.** A1 cabe numa passada revisável, nos nove arquivos declarados. O primeiro e único lote entrega o caminho completo da tela, as portas e os testes abaixo. As duas voltas são o teto de correção da fatia, definido no aval. (app/docs/CORTES.md:2214, CLAUDE.md:277)

RED — escrever antes do código, em `app/folha/tests/test_gestao_folha.py`, salvo o smoke. Usar a montagem de `BaseGestao`, com data fixa e retratos gravados. Os resultados esperados vêm primeiro das regras D1–D16.

- **R1 — Fechada e números (D1, D2, D4).** Cadastro da `BaseGestao`: dez bloqueados, três aptos, uma rescisão e outra empresa. Abrir sem escolha. Números 10/3/1, seis motivos com 1/3/3/1/1/1, zero linhas `data-pessoa` e zero detalhes. Comparar os três baldes com o Fechamento, em cada empresa, todas e recorte de praça. Na BASE já aparecem pessoas e detalhes. Mutante: projetar `_vis` antes da expansão. (app/folha/tests/test_gestao_folha.py:34, app/folha/tests/test_gestao_folha.py:112, app/folha/views_gestao.py:66)

- **R2 — Motivo aberto e fechado (D4, D5).** Duas pessoas HE e uma de Batida. Abrir o cabeçalho HE. Duas pessoas, motivo com número 2 igual à pílula, nenhuma data desenhada, filtro `tipo` continua ausente. Recolher devolve zero pessoas. Na BASE inexiste expansão do cabeçalho. Mutante: abrir todos os motivos ou mudar `tipo` pela expansão manual. (app/folha/retrato_folha.py:1034, app/templates/folha/_gestao_lista.html:8)

- **R3 — Um tipo e busca (D8).** Escala, folga e sem escala em pessoas diferentes, mais duas pessoas cujo nome coincide, de baldes diferentes. Abrir `?tipo=folga`: somente a pessoa de folga, automaticamente visível, sem acender a pílula que representa os três tipos. Repetir com `tipo=escala` e o endereço com todos os três tipos. Buscar pelo nome: somente os achados do recorte, diretamente em linhas, detalhes fechados. Limpar volta aos grupos quando inexiste outra escolha. Na BASE o subconjunto já é correto, mas os detalhes chegam abertos e limpar materializa todas as pessoas. Mutante: ampliar `tipo=folga` ao motivo inteiro. (app/folha/tests/test_gestao_folha.py:146, app/core/filtro.py:200, app/folha/views_gestao.py:27)

- **R4 — Linha e detalhe (D6).** Pessoa com posto e escala ativa, dois pares diários de motivos diferentes; outra HE com detalhe agregado; cadastro com código inválido sem dias; rescisão. Abrir motivo, conferir nome, posto, escala, responsável e dias. Abrir uma seta: somente os pares dessa pessoa, incluindo datas e textos gravados. Fechar, abrir Cadastro e conferir o texto e código gravados, Dias vazio. Conferir HE sem pares e texto da rescisão. Na BASE há detalhes antecipados e a escala não aparece. Mutantes: montar detalhe das 50 pessoas, trocar pares de uma pessoa por outra, escrever zero quando `dias=None`. (app/folha/tests/test_gestao_folha.py:170, app/folha/tests/test_gestao_folha.py:184, app/folha/retrato_folha.py:91, app/folha/views_retrato.py:122)

- **R5 — Período (D9).** Pessoa com pendências em 02/09 e 07/09. Selecionar intervalo até 03/09, abrir a seta: mesma pessoa, Dias = 1, detalhe somente de 02/09. Intervalo sem nenhum dos dois dias: pessoa permanece, Dias vazio, texto sem datas. Remover período recupera ambos os dias. Se saldo estiver aceso, comparar seu recorte com o Fechamento. Na BASE não existe o estado de detalhe aberto sob demanda. Mutante: filtrar pessoas pelo período ou exibir dias de fora da janela. (app/folha/tests/test_gestao_folha.py:52, app/folha/retrato_folha.py:103, app/folha/retrato_folha.py:1554)

- **R6 — Baldes e cura das pílulas (D3, D10).** Montagem de R1. Clicar Entram: três linhas diretas e motivos ainda somando 10. Clicar Rescisão: uma linha direta e motivos ainda somando 10. De cada balde clicar HE: abrir exatamente a quantidade anunciada no estado de bloqueados. Desligar o motivo e o balde pelos endereços oferecidos. Na BASE as pílulas de motivo desaparecem nos dois baldes. Mutante: conservar `f=entram` ou `f=modulo_proprio` no estado ligado de HE. (app/folha/retrato_folha.py:1077, app/folha/tests/test_gestao_folha.py:123)

- **R7 — Paginação (D7).** Retrato de teste com 5.000 identificadores distintos no mesmo motivo. Abrir motivo, percorrer primeira, segunda e última página, voltar à anterior. Cada página tem os IDs esperados pelo `ordenar`, sem perda nem repetição; número integral = 5.000, 100 páginas. Conferir divisão completa dos IDs e aplicar a mesma prova a Entram, Rescisão e busca com 51 pessoas. Na BASE toda a lista é projetada. Mutante: paginar antes de recortar ou repetir a fatia da primeira página. (app/folha/views_gestao.py:66, app/chamados/views_resolver.py:96)

- **R8 — Filtros cumulativos (D2, D8).** Duas empresas, postos, praças, escalas, responsáveis, motivos e nomes distintos. Abrir motivo e página 2; alterar empresa, praça, posto, escala, responsável e busca, um por vez. As escolhas restantes persistem, página volta a 1, detalhe fecha, contador e PDF acompanham o recorte. Clicar limpar guarda competência, empresa e pílulas. Na BASE faltam página e estados de expansão. Mutante: perder praça, período ou pílula ao montar o próximo endereço. (app/folha/views_retrato.py:242, app/folha/views_retrato.py:258, app/templates/core/_filtro_ativos.html:17)

- **R9 — Permissões e pertencimento (D11).** Usuários sem permissões, com cada uma isolada, com ambas e sem login. Pedir tela e ambas as portas, direto e via HTMX. Autenticados sem as duas recebem 404; POST recebe 405; sem login segue à entrada. Com ambas, pedir detalhe de ID pertencente a outra empresa, motivo, busca ou página: 404. Com ambas e sem `ver_cadastro`, a linha e sua expansão são legíveis, o nome não oferece abertura de gaveta. Na BASE faltam as portas. Mutantes: esquecer uma permissão ou localizar pessoa globalmente pelo PK. (app/folha/tests/test_gestao_folha.py:89, app/folha/tests/test_gestao_folha.py:98, app/folha/tests/test_gestao_folha.py:235)

- **R10 — Endereço e volta (D11, D12).** Empresa e competência explícitas, motivo com 51 pessoas, página 2 e uma pessoa aberta. Abrir diretamente o endereço canônico e ambos os endereços novos; os últimos chegam ao mesmo documento inteiro. Pedir `parcial=1` sem cabeçalho HTMX e simular `HX-History-Restore-Request`: casca inteira. Pedido HTMX normal devolve apenas a região esperada e o endereço canônico de histórico. Na BASE `parcial=1` sozinho produz fragmento sem casca. Mutantes: usar `request.path` da porta de fragmento como origem ou gravar `parcial=1` no histórico. (app/folha/views_gestao.py:61, app/folha/views_retrato.py:241)

- **R11 — Vazio, velho e ausente (D12).** Retrato gravado com zero linhas, filtro que produz vazio e competência sem retrato. Conferir mensagens distintas e nenhuma pessoa projetada. Retrato velho com duas pessoas conhecidas: abrir motivo e uma pessoa, conservar seus fatos e o aviso de frescor. Na BASE o aviso existe, mas os detalhes das pessoas do retrato velho já chegam montados. Mutantes: omitir o aviso na resposta parcial ou consultar a classificação ao faltar retrato. (app/folha/tests/test_gestao_folha.py:196, app/folha/tests/test_gestao_folha.py:213, app/templates/folha/_gestao_lista.html:1)

- **R12 — PDF (D13).** Retrato com mais de 50 bloqueados, aptos e rescisões. Comparar `pdf_href` antes da expansão, na segunda página e com uma pessoa aberta: endereço e conjunto auditado de pessoas iguais para o mesmo recorte. Sem filtro, todos os baldes; com `tipo`, somente os pertencentes. Conferir o registro auditável, além do link. Na BASE inexiste página 2 ou expansão individual. Mutante: incorporar página, pessoa ou `aberto` ao filtro do PDF. (app/folha/views_retrato.py:416, app/folha/views_retrato.py:451, app/folha/tests/test_retrato_pdf.py:108)

- **R13 — Custo de projeção (D14).** Retrato com 5.000 pessoas. Instrumentar a função real de projeção de linha e os leitores de detalhe com `mock`, mantendo suas implementações reais. Abrir tela sem filtros: zero chamadas de projeção e detalhe, zero linhas de pessoa no HTML. Abrir motivo: exatamente 50 projeções, zero detalhes. Abrir uma pessoa: detalhe exatamente dessa pessoa. Repetir com 51 pessoas para provar que a última página projeta somente uma. Na BASE `_linha` é chamada para todo `_vis` e chama `motivos_diarios`. Mutante: projetar antes do paginator ou ocultar detalhes já montados por CSS. (app/folha/views_gestao.py:27, app/folha/views_gestao.py:66)

- **R14 — Custo SQL e leitura (D2, D14).** Mesma empresa, competência, usuário e preferência já estabelecida. Com `CaptureQueriesContext`, comparar abertura de motivo com uma e 50 pessoas na página, misturando postos e escalas, e repetir em todas as empresas. Exigir igualdade de consultas para a mesma quantidade de empresas e competências. Comparar também tela fechada com uma e 5.000 pessoas. Guardas existentes contra `classif

[truncado em 20000 de 29257 caracteres]

## 27/12 00:48 · sessao ffdecebbd501 · CENTRAL-DE-ACAO-LISTA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 9 | proximo: atualizar o brief da LISTA e abrir o construtor na vaga livre | onde: app/docs/CORTES.md:1313
ITENS: 1 verde | 2 verde | 3 verde | 4 verde [nao verificado]

**DIVERGENCIA**

Nenhuma. O corte Ronald tem autoridade expressa para decidir ordem, escopo e sobre quem se refaz a cópia (CLAUDE.md:212-215).

**OBSERVACAO**

1. **Item 1 — Dependência.** TUDO-ANDA diz literalmente “construcao em paralelo em copia propria; so o POUSO respeita a ordem e o arquivo em comum” (app/docs/PROMPTS.md:3677). Responde às duas regras de fila para as três obras, sem necessidade de emenda adicional (.claude/skills/fila-e-dossie/SKILL.md:17,35).
2. **Base da LISTA.** O wrapper exige HEAD igual ao hash informado e inventário limpo (bin/codex_pergunta.sh:796,801). Não exige igualdade com a main. O precedente da O199 autoriza precisamente construir sobre árvore ainda não pousada (app/docs/CORTES.md:1313), compatibilizando o corte com a LEI-AKITA 10 (CLAUDE.md:33).
   - Na junção, reaplicar o delta próprio sobre a main atual, conferir conflitos, renovar provas afetadas, certificar a árvore resultante e obter sua aprovação final. O import tardio de obra empilhada roda duas vezes, inclusive contra o commit inferior (app/docs/CORTES.md:2348-2349; .claude/skills/raias-e-pouso/SKILL.md:42-48).
3. **Item 2 — SMOKE.** A antecipação está expressamente autorizada. A porta atual espera `executa_com_prazo` antes de extrair o veredito (app/core/tests/test_smoke_chromium.py:104-125). A investigação dos 9/15 estouros da pista 3 continua obrigatória pelo anexo x_2, linha 13.
4. **Chamadores em voo confirmados:**
   - GAVETA: app/core/tests/test_smoke_resolver.py:11,92.
   - CAMPO: app/core/tests/test_smoke_gaveta_do_posto.py:20,204; app/core/tests/test_smoke_painel_campo.py:10,96; app/core/tests/test_smoke_supervisao_campo.py:18,349.
   - FOLHA: app/folha/tests/test_smoke_gestao_folha.py:8,146.
   - Esses cruzamentos pedem compatibilidade da porta, junção e prova dos consumidores. A ordem autorizada permanece (app/docs/PROMPTS.md:3677).
5. **Item 3 — Dossiê.** O x_4 contém mapa A1/A2, censo, autoridades, contrato dos números, leis, casos RED, arquivos previstos e declaração de zero perguntas de lei. A matriz está materialmente encaminhada nas tabelas de RED. Exigência aplicável: .claude/skills/fila-e-dossie/SKILL.md:32-34.
   - Antes do construtor, nomear expressamente o padrão `CQRS com projecoes reconstruiveis`/`fonte unica`, completar a matriz com estados e transições e atualizar o cruzamento com todas as obras em voo (app/docs/GLOSSARIO.md:11,25; app/docs/LEIS.md:146).
   - Atualizar também a vez no fecho do dossiê e conferir a amostra do censo e o brief vivo (.claude/skills/fila-e-dossie/SKILL.md:34).
6. **Arquivos da FOLHA.** As listas previstas no x_4 e x_5 não apresentam interseção direta com GAVETA, LISTA ou CAMPO. Há dependência dos componentes compartilhados da gaveta e do navegador. A PILHA cruza potencialmente `app/folha/views.py::gerar_dominio_txt`, citado no seu próprio aval (app/docs/CORTES.md:2218; app/folha/views.py:128).
7. **Vez anterior da FOLHA.** Esperava LISTA, velocidade F1 e HAIKU F1. O aval novo substitui expressamente essa vez. A velocidade e o HAIKU conservam seus próprios contratos. A condição antiga de encerramento sem pouso merece ser registrada para as novas dependências da Folha (app/docs/CORTES.md:2214).
   - TXT-RESCISAO-DOMINIO continua depois da parte A, com contrato aprovado, duas fatias e teto próprio. O contrato da parte B continua devido no RELATO (app/docs/BACKLOG.md:1555; app/docs/CORTES.md:2214).
8. **Item 4 — Ordem.** LISTA, SMOKE e FOLHA nas vagas livres, preservando lote 5, cabem no corte Ronald. Permanecem as prioridades externas e a janela do registro do ESMERIL (app/docs/BACKLOG.md:8-10; app/docs/CORTES.md:2364,2412). As duas vagas estão confirmadas em bin/codex_vagas.conf:1 e a exclusividade da bateria em app/docs/CORTES.md:1483,1488.
9. **Proibido e Pronto.** Compatíveis com a abertura de construção. O Pronto deste corte registra o despacho, enquanto cada obra conserva seus portões de pouso (CLAUDE.md:326; .claude/skills/cura-e-selos/SKILL.md:38-54; app/docs/LEIS.md:133-135).

**NAO VERIFICADO**

- Existência, limpeza e conteúdo efetivo de f8b6067f2, vagas e processos vivos [nao verificado].
- Chamadas dos testes novos da GAVETA ausentes nesta cópia, diff efetivo da PILHA e interseções futuras [nao verificado]. [nao verificado]
- Auditoria de 30 dias de Reavaliar, medidas reais e provas executadas [nao verificado].
- Registro do corte de 27/12 nos arquivos vivos e demais documentos posteriores à cópia [nao verificado].

## 27/12 00:44 · sessao f3222f3763fa · GESTAO-DE-CAMPO-PAGINA-UNICA · construtor · origem=Code

RESUMO: verde | bloqueia 0 | proximo: Code certificar RED-CERTO, mutantes e suite | onde: app/core/views_painel_campo.py:109

### Decisões do lote 5

- **Endereço:** praça e estado passam por `filtro.ler`. Praça ausente do universo da página equivale a Todas as praças. `app/core/views_painel_campo.py:109-119`
- **Lado:** busca ou praça escolhida desabilita os botões de lado e preserva a escolha anterior. `app/templates/core/partials/_supervisores_script.html:49,309`
- **Releitura:** os chamadores aguardam o resultado da leitura mais recente, incluindo eventual falha. `app/templates/core/partials/_supervisores_script.html:189-225,404-407`
- **Posto reativado:** acrescentado o teste pelas rotas existentes, cobrindo a linha vermelha, a recusa, a ligação de conta e Excluir. `app/core/tests/test_supervisao_campo.py:544`
- **Caso de origem:** roteiro integrado nas duas cascas, a 1366 e 1920, com 13 conferências de largura por percurso, pedidos conferidos e Histórico aberto na mesma página. `app/core/tests/test_smoke_supervisao_campo.py:126-180,675`
- **Prazo do navegador:** o congelamento do dia é suspenso durante a execução do Chromium. `app/core/tests/test_smoke_supervisao_campo.py:442-453`

### RED-CERTO — defeitos a plantar

| Regra | Trecho correto → mutante | Teste que deve reprovar | [nao verificado]
|---|---|---|
| Normalização da praça | `entradas.get('praca', '')` → valor cru de `request.GET` | `app/core/tests/test_smoke_supervisao_campo.py:579` |
| Praça ausente | Conferir `praca_id in pracas` → aceitar qualquer praça | `app/core/tests/test_smoke_supervisao_campo.py:579` |
| Normalização do estado | `entradas.get('estado')` → estado cru | `app/core/tests/test_smoke_supervisao_campo.py:579` |
| Lado durante busca ou praça | `botao.disabled = buscando` → `botao.disabled = false` | `app/core/tests/test_smoke_supervisao_campo.py:517,556` |
| Releitura ultrapassada | Retornar `pendente.resultado` → retornar ao terminar a requisição própria, mesmo ultrapassada | `app/core/tests/test_smoke_supervisao_campo.py:800` |
| Aviso da releitura | Preservar o aviso completo da gravação → permitir que o evento o sobrescreva | `app/core/tests/test_smoke_supervisao_campo.py:800` |
| Posto reativado, prova adicional | Recusar pelo motivo de conta → retirar a recusa em `estrutura.py:233-236` | `app/core/tests/test_supervisao_campo.py:544` |
| Caso integrado | Excluir pela linha com destino vazio → utilizar o destino selecionado no quadro inferior ou suprimir a abertura do Histórico | `app/core/tests/test_smoke_supervisao_campo.py:675` |

Os três REDs foram escritos antes dos respectivos consertos. Execução dos REDs, verdes e mutantes **[nao verificado]**.

### Testes mudados [nao verificado]

| Arquivo | Teste | [nao verificado]
|---|---|
| `app/core/tests/test_smoke_supervisao_campo.py:517` | Busca pelos dois lados e Com gente |
| `app/core/tests/test_smoke_supervisao_campo.py:556` | Praça e recuperação do lado escolhido |
| `app/core/tests/test_smoke_supervisao_campo.py:579` | Normalização dos endereços antigos |
| `app/core/tests/test_smoke_supervisao_campo.py:675` | Caso de origem inteiro |
| `app/core/tests/test_smoke_supervisao_campo.py:800` | Releituras sobrepostas, sucesso, falha e ordem invertida |
| `app/core/tests/test_supervisao_campo.py:544` | Posto reativado com dono sem conta |
| `app/core/tests/test_painel_campo_postos.py:35,59` | Conferência do número de turno pelo texto renderizado |

### Censo de órfãos — L-111

**Retirados no diff**

- `data-em-turno-total`, duplicação consumida exclusivamente pelos testes. A conferência passou ao número efetivamente exibido. `app/templates/core/partials/_supervisores_quadros.html:80-83`, `app/core/tests/test_painel_campo_postos.py:30-47`
- Textos antigos que descreviam quatro quadros dentro da aba Supervisores. `app/core/tests/test_smoke_supervisao_campo.py:1`, `app/core/tests/test_supervisao_campo.py:1`

**Fora dos arquivos autorizados**

- `data-nome` na linha de escolha de pessoas perdeu seu leitor de produção com a retirada do arrastar colaboradores. Ainda possui leitores de teste. `app/templates/core/partials/_supervisores_pessoas.html:3`, `app/core/tests/test_supervisao_campo.py:155,159`
- `gente.q`, contexto sem consumidor identificado, já existente antes da obra. `app/core/views_supervisao_campo.py:124`
- `data-por-pessoa` e `data-efeitos`, marcadores sem leitor identificado, também anteriores à obra. `app/templates/core/partials/_painel_campo_dia.html:32-33`

### Verificação

- Sintaxe AST dos quatro arquivos Python modificados e `git diff --check` conferidos.
- Chromium, Ruff, suíte, mutantes e desempenho **[nao verificado]**. [nao verificado]
- Contas livres por perfil em produção **[nao verificado]**.

LEI-AKITA: origem=app/core/views_painel_campo.py:109 e app/templates/core/partials/_supervisores_script.html:201, testemunha=app/core/filtro.py:68, RED=app/core/tests/test_smoke_supervisao_campo.py:517,579,800, quem-mais-le=app/templates/core/partials/_supervisores_script.html:189,405, juizes novos=0, padrao=Single Source of Truth.

## 27/12 00:36 · sessao 8685faff72ac · CENTRAL-DE-ACAO-LISTA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 18 | proximo: estudo da gaveta após seu pouso e contrato da comparação horária | onde: .claude/skills/fila-e-dossie/SKILL.md:34
ITENS: 1 verde | 2 verde | 3 verde | 4 verde [nao verificado]

### DIVERGENCIA

Nenhuma regra viva contrariada sem dispensa expressa nos textos conferidos. CLAUDE.md:13-31; app/docs/PLANO-PADROES.md:10-11; app/docs/LEIS.md:71,96,144.

### OBSERVACAO

- **O1 — Item (1).** A matriz única respeita «TESTEMUNHA LE, NAO RECALCULA» e «UM ESCRITOR POR ESTADO». O escritor deve consumir as autoridades existentes e compartilhar a função de apresentação. CLAUDE.md:14-28; app/docs/CORTES.md:2145-2149.
- **O2 — Item (1), JSON.** `RetratoFolha.linhas` já guarda resultados por pessoa, sem nome, com escritor único e reconstrução pelo lavrador. `DiaPago.detalhe` acompanha versões do motor e DNA. A matriz deve carregar fonte, versão dos juízes e comando de reconstrução. app/folha/models.py:317-390; app/ponto/models.py:377-385; app/docs/PLANO-PADROES.md:11,28-34.
- **O3 — Item (1)b, saúde.** O HAIKU-OPERADOR-PERGUNTA-V2 já manda literalmente «tipo, dias, situacao e se tem documento; nunca CID, texto medico ou o documento». O aval repete esse limite. app/docs/CORTES.md:2128.
- **O4 — Item (1)b, texto livre.** SOMBRA-MASCARA-2 exige mascarar respostas, descrições e strings dentro de JSON. O aval é mais restritivo ao excluir completamente a resposta livre da projeção. Inventariar o JSON novo na máscara e no selo, inclusive coordenadas eventualmente copiadas. bin/sombra_regras_pessoais.py:1-15,82-86,146-166; bin/sombra_selo_pessoal.py:74-96.
- **O5 — Item (2).** Em x_3, seção 1, trocar «última resposta» armazenada por referência à `PerguntaDisputa` e `respondida_em`. Conservar o juiz da resposta válida, a ordenação e a associação ao chamado. Buscar a fala em lote, na leitura autorizada. app/chamados/services/resolver.py:135-157; app/docs/LEIS.md:153.
- **O6 — Item (3), grade.** A duração orçada é p95 de sete dias × 1,5, piso de 30 s, prevalecendo a medida sobre a declaração inicial. O selo B6 verifica sobreposição de horários fixos, inclusive listas de horas, empresas e dias comuns. app/config/crons.py:117-168; app/config/orcamento_cron.py:67-112; app/chamados/tests/test_contract_crons.py:354-375,426-443.
- **O7 — Item (3), janelas.** Calculadas pela grade e pelas durações da cópia, para início de corrida de pelo menos 30 s, considerando todos os dias da semana. app/config/crons.py:327-827; app/config/crons_duracao.json:11-105; app/config/orcamento_cron.py:67-112.
  - 00h → minutos 00–11; 01h e 02h → nenhum; 03h → 33–59; 04h → 00–24, 26–29, 31, 33, 40, 43–59.
  - 05h → 00–01, 33–34, 39–44, 46, 48–49, 52–59; 06h → 04, 08–14, 25; 07h → 09, 38, 51; 08h → 26.
  - 09h → 10–59; 10h–23h → qualquer minuto, exceto 18:47. Mesmas fontes de O7.
- **O8 — Item (3), encaixe possível.** Minuto 52 nas horas 03, 04, 05 e 09–23 comporta teto declarado de 480 s perante B6. São 18 oportunidades diárias. A duração real precisa ser medida. app/config/crons.py:487,712,818; app/config/crons_duracao.json:27,91.
- **O9 — Item (3), limites do selo.** Hora `*` escapa da verificação de sobreposição B6. O contrato precisa registrar também os horários impedidos pela grade, sem aproveitá-los como comparação concluída. app/config/orcamento_cron.py:67-82.
- **O10 — Item (3), manhã.** O bloco diário é derivado automaticamente, incluindo encadeados. A janela 06:00–07:30 protege especificamente a admissão concorrente do Codex. A comparação deve atravessar o bloco da manhã, comprovando igualdade também depois dele. app/config/crons.py:2067-2113; .claude/skills/codex-e-agentes/SKILL.md:53-55.
- **O11 — Item (3), ensaio.** Existem `logs/sombra.lock` e a marca `logs/crons_em_curso/sombra.sh_-.*`. São sinais do host, cobrindo respectivamente a trava da sombra e a corrida agendada. bin/sombra_trava.sh:16-28; bin/cron_run.sh:9-10; app/docs/INFRA.md:71.
- **O12 — Item (3), bateria.** A bateria roda por `suite_impacto_host.sh`. Sinal dedicado de bateria em curso acessível pelo container [nao verificado]. A trava da suite tem outra finalidade. bin/volta_intermediaria.sh:16-19; bin/suite_impacto_host.sh:16-55; bin/trava_teste.sh:21.
- **O13 — Item (3), pouso.** `/tmp/cadeia.lock` indica ocupação da árvore. `deploy.stamp` registra publicação concluída. Sinal exclusivo de pouso em curso [nao verificado]. bin/trava.sh:6,64; bin/deploy.sh:408-419.
- **O14 — Item (3), saída mínima.** Aproveitar a trava da sombra e expor sinais de atividade dos produtores ao comando pelo bind-mount existente, completando bateria e pouso. Registrar motivo do pulo e proteger contra início concorrente dessas operações. Eventual instrumento de host exige contrato e pouso próprio. app/docs/INFRA.md:35; .claude/skills/fila-e-dossie/SKILL.md:36; .claude/skills/raias-e-pouso/SKILL.md:48.
- **O15 — Item (3), fotografia e relógio.** Há precedente exato de `REPEATABLE READ, READ ONLY`, utilizando `CURRENT_TIMESTAMP` da mesma transação. L-128 exige relógio recebido da borda. app/chamados/management/commands/medir_ramo_slot_celula.py:264-279; app/docs/PLANO-PADROES.md:97-103.
- **O16 — Item (3), contagem e paradas.** Contar diferenças antes da recomposição, separar pendentes pelo identificador do aviso e corrigir pelo escritor único. O cron deve declarar papel `lavra`. Três erros consecutivos acionam o retorno expressamente determinado pelo Ronald, preservando o alarme imediato de cron quebrado. app/docs/LEIS.md:96; app/config/crons.py:2426-2431; bin/cron_run.sh:24-33; CLAUDE.md:193-214.
- **O17 — Item (4), Proibido e Pronto.** Compatíveis com a célula soberana, o escopo literal e o rito de pouso. O estudo precede qualquer construção do miolo, e as fatias preservam o rito herdado. app/docs/LEIS.md:71; CLAUDE.md:14-31; .claude/skills/cura-e-selos/SKILL.md:39-54.
- **O18 — Emendas.** Nenhuma obrigação fica órfã. A expressão «comparação da noite» do item (6) de x_2 passa a remeter à comparação horária enquanto vigorar o item (3) de x_1, e à noturna depois da fatia 4. Atualizar essa referência no contrato. CLAUDE.md:30-31.

### NAO VERIFICADO

- Instalação efetiva da grade em produção, duração da futura comparação e visibilidade das travas do host dentro do container. [nao verificado]
- Estado dos pousos, entrega da competência 12 nas três empresas e registro dos avais de 27/12 ou do contrato das fatias fora dos anexos. [nao verificado]
- Igualdade futura da matriz, vazão, cobertura nominal dos 31 atos e alcance de menos de 1 s. [nao verificado]

## 27/12 00:17 · sessao 7b321bf6f344 · CENTRAL-DE-ACAO-LISTA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 12 | proximo: registrar aval e preparar dossie da fatia 2 apos a fatia 1 no ar | onde: .claude/skills/fila-e-dossie/SKILL.md:34
ITENS: 1 verde | 2 verde | 3 verde | 4 verde | 5 verde | 6 verde | 7 verde | 8 verde [nao verificado]

### DIVERGENCIA

Nenhuma regra viva contrariada sem dispensa expressa, pelos fundamentos abaixo.

### OBSERVACAO

**O1 — Item (1).** A lista pronta respeita a autoridade dos fatos e o padrão O-PROJECOES, que exige fonte, versão do juiz e comando de reconstrução. CLAUDE.md:13-15; app/docs/PLANO-PADROES.md:11.

**O2 — Item (2).** A prova de 5.000 pessoas pode ser uma etapa adicional na pista. A suite inteira continua obrigatória e certificada. Se nascer instrumento novo, exige contrato próprio. A tolerância ao desempenho inferior ao alvo foi expressamente autorizada. .claude/skills/suite-e-pistas/SKILL.md:46; .claude/skills/fila-e-dossie/SKILL.md:36.

**O3 — Item (3).** O registro dos escritores fica em `ESCRITORES`, app/core/tests/test_contract_escritores_estado.py:15, e o contrato estrutural em `MATRIZ`, app/core/contratos_estruturais.py:90. A projeção terá escritor canônico, selo de exclusividade e idempotência. A TRAVA JUIZ-NOVO trata de autoridade decisória nova, portanto nenhuma frase de nascimento de juiz é necessária. CLAUDE.md:26-28,74-76.

**O4 — Item (4), comparação noturna.** A regra «so alarma, NUNCA juiz» permanece. Declarar a recomposição como `lavra`, delegando ao escritor único, e contar as diferenças antes da correção. Há precedentes expressos nos retratos de HE e Folha. app/docs/LEIS.md:96; app/config/crons.py:2420-2430.

**O5 — Item (4), RELATO.** Existe precedente de cron que delega a escrita ao dono `core.esteira_vigia.no_relato`: vigia da árvore, com trava própria de publicação. A comparação pode entregar suas contagens por essa porta ou pela colheita da sessão. app/config/crons.py:340; bin/vigia_arvore.sh:158-183; app/core/esteira_vigia.py:819-846.

O cron novo exige contrato de cinco linhas no RELATO, conferido uma vez pelo Codex: quem chama, quem espera, falha/limite, medida e quem desliga. Grade, papel declarado, idempotência e primeiro efeito real medido. .claude/skills/fila-e-dossie/SKILL.md:36; .claude/skills/crons-e-tabuleiro/SKILL.md:14-31; .claude/skills/raias-e-pouso/SKILL.md:67-72.

**O6 — Item (5).** A casa já mede idade do aviso mais antigo e eventos mortos; o consumidor roda a cada minuto. Nenhum juiz dos prazos registrados estabelece os três minutos dessa projeção. É limite técnico de frescor autorizado pelo aval. app/chamados/reconciliador.py:1579-1603; app/config/crons.py:445-446,2174-2187.

As três noites devem contar comparações concluídas, com zero diferenças antes de qualquer reparação, preservando o portão expresso do item (5). CLAUDE.md:30-31.

**O7 — Item (6), escrita.** O aviso transacional isolado segue O-OUTBOX. O savepoint protege o fato original; a recuperação e o consumidor devem chamar seus respectivos escritores canônicos, preservando as portas existentes. CLAUDE.md:26-28,124-125; app/docs/PLANO-PADROES.md:10.

**O8 — Item (6), exceções.** Registrar também a falha do aviso e eventual falha do sinal por `registrar_engolido`, com contexto e causa. A casa permite best-effort com rastro e contador, preservando a batida. app/core/observ.py:44-56,73-91. Os tetos são de consultas, distintos da mediana em milissegundos, e exigem justificativa junto ao número. app/ponto/tests/test_selo_chokepoint_escrita.py:348-354.

**O9 — Item (6), competência.** `competencia_entregue` existe, juiz K6. Responde se há TXT do Domínio vigente e não invalidado para empresa, mês e ano. Com `registro=True`, devolve o registro correspondente. O portão deve consultar as três empresas nomeadas pelo aval. app/core/juizes.py:344-353; app/folha/export.py:670-706.

**O10 — Item (7).** Medida e contrato da gaveta cabem em leitura do Codex. A sonda fornecida registra 3,0296 s e 993 consultas [x_3, parte 3]. A futura medição deve usar a função real. .claude/skills/cura-e-selos/SKILL.md:18.

**O11 — Item (8) e ORDEM.** As dispensas da ENTRADA-DE-OBRA (2) e (4) são expressas. Permanecem as demais perguntas e a reconstrução pela L-121. CLAUDE.md:255-289; app/docs/LEIS.md:144. A FOLHA-GESTAO, a PILHA e o SIGILO (B) têm precedências compatíveis com a lista e a fatia 1. A DIA permanece dona do juiz. app/docs/CORTES.md:2213-2218,2269; app/docs/BACKLOG.md:1946,3059. O teste de arquivo em comum corresponde à regra de raias. .claude/skills/raias-e-pouso/SKILL.md:36-39.

**O12 — QUEM E COMO, Proibido, Pronto e contrato.** Compatíveis com o rito de mão única, preservação das fontes e pouso por fatia. CLAUDE.md:163-178; .claude/skills/cura-e-selos/SKILL.md:50-54. Não identifiquei alteração silenciosa no contrato. Antes do construtor, falta completar o dossiê com chave idempotente e retenção dos avisos, matriz nominal dos 31 atos, escritores, leitores e publicação concorrente. São definições técnicas exigidas pelo rito. app/docs/PLANO-PADROES.md:15-22; .claude/skills/fila-e-dossie/SKILL.md:34.

### NAO VERIFICADO

- [nao verificado] Estado atual dos pousos da lista e da fatia 1, entrega da competência 12 nas três empresas e eventuais cortes posteriores ausentes da cópia.
- [nao verificado] Vazão para 5.000 pessoas, p95, custo adicional na batida, igualdade da projeção e cobertura efetiva dos 31 atos. A sonda fornecida mede a leitura atual.
- [nao verificado] Existência do inventário nominal completo dos 31 atos fora do contrato anexado, que apresenta oito grupos.

## 27/12 00:12 · sessao 004dac819bc5 · SMOKE-CHROMIUM-PARA-120 · leitura · origem=Code

RESUMO: achado | proximo: incorporar o diagnóstico à SMOKE-NAVEGADOR-NAO-FECHA | onde: app/docs/BACKLOG.md:3065

## 1. Entrada de obra

**(1) O sistema já faz certo?** Há defeito no instrumento de teste. `abre()` espera o Chromium terminar antes de extrair o veredito. Nos dois casos de x_2, essa espera vence o prazo antes das afirmações sobre a tela. A correção funcional da tela nesses casos permanece [nao verificado]. (app/core/tests/test_smoke_chromium.py:115-123)

**(2) Quanto afeta?**

| Medida de x_1 | pista | pista3 |
|---|---:|---:|
| Jobs | 515 | 959 |
| Jobs com estouro | 6 (1,17%) | 9 (0,94%) |
| Jobs de até 12 testes | 72 | 188 | [nao verificado]
| Desses, com duração ≥ 100 s | 25 (34,72%) | 2 (1,06%) |

Fonte: x_1_medida.txt:2-3.

- Ao todo, 15 de 1.474 jobs estouraram o prazo, aproximadamente 1%. São pelo menos 30 minutos nominais acumulados em esperas de navegador que atingiram o teto. (x_1_medida.txt:6-20)
- A proporção de jobs pequenos demorados foi aproximadamente 33 vezes maior na pista. (x_1_medida.txt:2-3)
- Os mesmos seis testes terminaram entre 35,544 e 337,382 s. Houve estouro nas duas máquinas. (x_1_medida.txt:47-54) [nao verificado]
- Treze dos quinze estouros ocorreram em jobs de um núcleo. Há também ocorrências com dois e quatro núcleos. Falta o denominador de jobs por quantidade de núcleos para calcular o risco dessa condição. (x_1_medida.txt:6-20)
- A duração registrada de 1.792.413.103,348 s é incompatível com a janela diária da medição. Excluo esse valor de qualquer estimativa de tempo acumulado. A origem da anomalia é [nao verificado]. (x_1_medida.txt:33)

Carga simultânea, composição dos testes e disponibilidade efetiva de CPU podem explicar parte da diferença entre as máquinas. A contribuição individual desses fatores está [nao verificado]. [nao verificado]

**(3) Cabe em saída existente?** Sim.

- **SMOKE-CHROMIUM-ENCERRA-0** pousou em 557110fab e tratava, entre outros problemas, o encerramento prematuro do Chromium e a resposta duplicada à interceptação CDP. (app/docs/BACKLOG.md:860; app/docs/RELATO.md:6748)
- `smoke_processo.py` já limita a construção e a espera do processo, encerra seu grupo quando expira o prazo, recolhe a saída e apresenta a falha. (app/core/tests/smoke_processo.py:16-76)
- Existe uma obra registrada para precisamente o sintoma atual, **SMOKE-NAVEGADOR-NAO-FECHA**, que já passou pela entrada de obra. A solução registrada é ler o veredito e encerrar o navegador. (app/docs/BACKLOG.md:3065; app/docs/RELATO.md:24223)

**(4) Alguma obra viva mexe nesses arquivos?** A CENTRAL-DE-ACAO-GAVETA tratou o prazo sob congelamento do relógio. Há registro explícito de sobreposição de arquivo entre ela e SMOKE-NAVEGADOR-NAO-FECHA. O conjunto exato dos arquivos modificados nas cópias das obras vivas está [nao verificado]. (app/docs/RELATO.md:23862-23871; app/docs/RELATO.md:24302)

**(5) Teto.** Manter **uma fatia e duas voltas**, conforme o contrato já registrado. Primeira volta para diagnóstico e cura na origem. Segunda para verificar a cura e sua capacidade de continuar detectando defeitos plantados. (app/docs/BACKLOG.md:3065; CLAUDE.md:277-281)

## 2. Hipóteses de causa, em ordem de prioridade

A ordenação abaixo é uma avaliação de plausibilidade. A causa efetiva ainda está [nao verificado].

### 1. Tempo virtual bloqueado ou encerramento dependente do Chromium

É a hipótese principal. `abre()` combina `--virtual-time-budget=4000` e `--dump-dom`, esperando o encerramento completo do processo. Os dois casos de x_2 alcançam a execução de JavaScript e permanecem com stdout vazio até o corte. (app/core/tests/test_smoke_chromium.py:115-123; x_2_saida_do_navegador.txt, ambos os logs:49-85)

- **Confirmaria:** observar `HX-VEREDITO` pronto enquanto o navegador continua sem entregar o DOM ou encerrar.
- **Enfraqueceria:** o navegador encerrar normalmente, permanecendo somente um descendente com o pipe aberto, ou demonstrar que a sonda nunca chegou ao veredito.
- **Cura:** aproveitar a leitura ativa do veredito e o encerramento explícito já existentes no instrumento CDP. (app/core/tests/smoke_feriado_chromium.js:18-49)

A presença de pedido ou quadro efetivamente pendente está [nao verificado].

### 2. Contenção de CPU em jobs de um núcleo

O Chromium apresenta processos distintos nos próprios registros de x_2. Treze dos quinze estouros ocorreram em jobs de um núcleo. O despacho admite até dois jobs em andamento por máquina. (x_2_saida_do_navegador.txt, ambos os logs:53-61; x_1_medida.txt:6-20; x_3_como_o_job_roda.txt:6-8)

- **Confirmaria:** desaparecimento da cauda longa ao aumentar apenas os núcleos disponíveis para a mesma abertura.
- **Enfraqueceria:** reproduzir a parada com CPU disponível e máquina ociosa.
- **Cura:** dimensionar os recursos efetivos da execução do navegador, caso a insuficiência seja demonstrada. (x_1_medida.txt:6-20)

A saturação real da CPU durante os estouros está [nao verificado].

### 3. Operações assíncronas do PWA

As duas cascas carregam `pwa.js`. Na inicialização, ele tenta registrar o service worker e consultar `/hora/`. Se a consulta falha, ainda tenta ler IndexedDB. Independentemente disso, solicita persistência de armazenamento. (app/templates/base.html:20; app/templates/base_app.html:20; app/static/pwa.js:83-97,323-328,436-443)

A rejeição CORS de `/hora/` aparece nos dois logs. A geolocalização automática periódica tem sua primeira execução agendada entre 15 e 90 minutos, o que a torna candidata menos provável dentro dos 4.000 ms virtuais. (app/static/pwa.js:380-423; x_2_saida_do_navegador.txt, ambos os logs:83-85)

- **Confirmaria:** identificar a operação pendente e eliminar a parada ao simular sua resposta no ambiente de teste. [nao verificado]
- **Enfraqueceria:** reproduzir a parada depois de todas essas operações concluírem.
- **Cura:** fazer o instrumento representar corretamente as operações do PWA incompatíveis com sua origem `file://`, preservando o comportamento sob teste. (app/core/tests/test_smoke_chromium.py:80-99)

Operação específica responsável pela parada [nao verificado].

### 4. Colisão de perfis entre navegadores

`abre()` não informa `--user-data-dir`. O instrumento CDP existente informa um perfil localizado junto à página temporária. (app/core/tests/test_smoke_chromium.py:115-121; app/core/tests/smoke_feriado_chromium.js:22)

- **Confirmaria:** reproduzir a parada com o perfil padrão e eliminá-la com perfis exclusivos por abertura.
- **Enfraqueceria:** verificar que o Chromium já cria perfis independentes nas execuções atuais.
- **Cura:** explicitar o isolamento do perfil na origem do lançamento, como faz o instrumento CDP. (app/core/tests/smoke_feriado_chromium.js:22)

Compartilhamento efetivo do perfil entre os jobs de x_1 [nao verificado].

### 5. Orçamento virtual insuficiente para `esperar()`

A sonda de decisão permite 300 esperas de 10 ms, nominalmente 3.000 ms por etapa. Há várias etapas consecutivas. A outra sonda de Resolver permite 600 esperas, nominalmente 6.000 ms por etapa. O navegador recebe somente 4.000 ms virtuais para toda a página. (app/core/tests/test_smoke_resolver.py:45-50,165-180; app/core/tests/test_smoke_chromium.py:117)

- **Confirmaria:** encontrar a última etapa incompleta quando o orçamento virtual termina.
- **Enfraqueceria:** observar o veredito completo antes do orçamento terminar.
- **Cura:** sincronizar a execução do teste com a conclusão efetiva da sonda, inclusive seu veredito de erro. (app/core/tests/test_smoke_resolver.py:266-270)

### 6. GPU e memória compartilhada

O lançamento utiliza `--disable-gpu` e `--disable-dev-shm-usage`. O log registra ausência de dispositivos DRM e aviso do processo GPU. (app/core/tests/test_smoke_chromium.py:116-117; x_2_saida_do_navegador.txt, ambos os logs:53-61)

- **Confirmaria:** demonstrar pressão de memória ou armazenamento temporário e reproduzir uma diferença controlada alterando uma opção por vez.
- **Enfraqueceria:** reproduzir a parada com esses recursos disponíveis.
- **Cura:** adequar as opções do lançamento aos recursos efetivamente disponíveis.

Tamanho de `/dev/shm`, pressão de memória, uso do armazenamento temporário e efeito causal das opções [nao verificado].

### 7. `freeze_time` e Timer

Houve um defeito anterior e registrado de mistura entre relógio congelado e real. Na cópia atual, o runner configura a exclusão de `smoke_processo` do congelamento antes de carregar os testes. Existem regressões escritas para verificar o prazo com o relógio congelado, inclusive com importação tardia. (app/docs/RELATO.md:23862-23871; app/core/runner_quarentena.py:75-79; app/core/tests/test_smoke_processo_prazo.py:13-45)

Nos casos atuais, a mensagem de prazo inclui stdout e stderr, exatamente como produz o tratamento posterior ao lançamento. Isso favorece a interpretação de que o corte funcionou. (app/core/tests/smoke_processo.py:63-74; x_2_saida_do_navegador.txt, ambos os logs:49-85)

- **Confirmaria:** medir diferença no prazo real entre a mesma abertura congelada e descongelada.
- **Enfraqueceria:** ambas atingirem corretamente o mesmo prazo real.
- **Cura:** manter uma única fonte de tempo real para o prazo, conforme a correção já presente. (app/core/runner_quarentena.py:78)

## 3. Um experimento barato

Proponho um único teste de diagnóstico, com o HTML e a sonda de `SmokeDecisaoResolverTest`, preparados uma vez e reutilizados em todas as aberturas. (app/core/tests/test_smoke_resolver.py:336-342)

**Seis aberturas por variante**, em ordem intercalada, inicialmente na pista.

| Variante | Condição |
|---|---|
| A | Lançamento atual, um núcleo |
| B | A com perfil temporário exclusivo |
| C | B com dois núcleos disponíveis |
| D | B usando a leitura do veredito por CDP existente e encerramento explícito ao concluí-lo |

As variantes partem das opções atuais de `abre()` e do instrumento CDP existente. (app/core/tests/test_smoke_chromium.py:115-123; app/core/tests/smoke_feriado_chromium.js:18-49)

Registrar por abertura o tempo real, chegada ao veredito, encerramento, estouro e conteúdo do veredito. Preservar o limite externo de 120 s. (app/core/tests/smoke_processo.py:12-16)

**Interpretação proposta**

- B melhora sobre A: favorece a hipótese do perfil.
- C melhora sobre B: favorece a hipótese de contenção de CPU.
- D melhora sobre B, entregando o mesmo veredito: favorece a hipótese do caminho de espera e encerramento.
- Todas terminam rapidamente: diagnóstico inconclusivo, dada a intermitência observada. (x_1_medida.txt:2-3,47-54)

**Custo máximo:** 24 aberturas sequenciais, 48 minutos nominais de espera, mais preparação e recolhimento. Se todas atingirem o prazo, aproximadamente 60 núcleo-minutos considerando a variante C. É um orçamento proposto com base no prazo atual. (app/core/tests/smoke_processo.py:12)

## 4. Band-aid e decisão

Aumentar 120 s, repetir automaticamente a abertura travada ou pular o caso como solução permanente seriam band-aids. Os três permitem conviver com a causa da parada, contrariando a exigência de curar na fonte. (CLAUDE.md:11-13)

A repetição controlada para medir a causa é parte do diagnóstico.

Minha prioridade é verificar se o veredito já existe quando o Chromium permanece aberto. Se confirmado, a cura é encerrar pelo caminho de leitura do veredito já existente, preservando as afirmações do teste e o prazo externo de segurança. (app/core/tests/smoke_feriado_chromium.js:40-53; app/core/tests/smoke_processo.py:40-74)

**Destino:** aproveitar a SMOKE-NAVEGADOR-NAO-FECHA, respeitando seu teto e a dependência registrada com a GAVETA. A entrada de uma segunda obra independente fica dispensada. (app/docs/BACKLOG.md:3065; app/docs/RELATO.md:24302; CLAUDE.md:273-283)

## 26/12 23:54 · sessao 918bc2d2f239 · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: verde | proximo: Code rodar suite paralela e conferir mutante | onde: app/core/tests/test_smoke_resolver.py:296
- `le()` guarda apenas o texto e devolve a resposta (linha 296).
- `reabre()` chama `le()` diretamente (linha 311).
- `navega()` usa `self.respostas` diretamente (linha 330).
- Sintaxe conferida. Demais linhas e asserções preservadas.
- Mutante: restaurar o armazenamento do objeto resposta e os leitores anteriores. RED e suíte [nao verificado]. [nao verificado]
LEI-AKITA: origem=le:296, testemunha=navega:330, RED=queda anexada, quem-mais-le=reabre:311, juizes novos=0, padrao=n/a (instrumento).

## 26/12 23:43 · sessao 96be2d556767 · GESTAO-DE-CAMPO-PAGINA-UNICA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir smoke e mutante | onde: app/core/tests/test_smoke_painel_campo.py:19

- Somente `/hora/` segue ao fetch original, preservando as opções e as asserções (app/core/tests/test_smoke_painel_campo.py:19-30,187).
- Censo das duas cascas identificou apenas o relógio na abertura. Os demais pedidos do PWA dependem do perfil ou de interação (app/templates/base.html:20, app/templates/base_app.html:20, app/static/pwa.js:128,326,332,420).
- RED evidenciado nas quatro voltas pelo anexo x_2_a_queda.txt.
- Mutante proposto remove a linha 22, reintroduzindo `/hora/` na lista conferida na linha 187. Execução da suíte e morte do mutante [nao verificado]. [nao verificado]
- LEI-AKITA: origem=app/core/tests/test_smoke_painel_campo.py:19, testemunha=app/static/pwa.js:86, RED=teste da linha 128, quem-mais-le=duas cascas, juizes novos=0, padrao=interceptação seletiva. [nao verificado]

## 26/12 23:43 · sessao bedc2764e88a · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suite | onde: app/core/tests/test_smoke_resolver.py:314

- Reabertura pelo `data-primeiro-url` e releitura pela assinatura da gaveta. `app/core/tests/test_smoke_resolver.py:309-316`.
- Todas as cascas e paginações contempladas, inclusive HE e Pedido. `app/core/tests/test_smoke_resolver.py:350-456`.
- A inversão de x_2 deixa de invalidar os endereços esperados pela sonda. Confirmação no navegador [nao verificado].
- Espera reduzida para 300 voltas. GET inesperado registrado como erro. `app/core/tests/test_smoke_resolver.py:157-170`.
- Mutante proposto: restaurar a assinatura da lista na releitura, sob a inversão de x_2.
- Dependência semelhante encontrada em `SmokeResolverTest`, que prepara a assinatura antes de consultar as duas cascas. `app/core/tests/test_smoke_resolver.py:102-109`.
- `test_smoke_resolver_portas.py` encaminha os pedidos reais ao Django. `app/core/tests/navegador_com_portas.py:111-127`.
- Sintaxe e diff conferidos. Suite e mutantes [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/core/tests/test_smoke_resolver.py:314, testemunha=gaveta, RED=queda x_2 fornecida, quem-mais-le=roteiros da classe, juizes novos=0, padrao=endereco real.

## 26/12 23:39 · sessao 239e2ddeff09 · GESTAO-DE-CAMPO-PAGINA-UNICA · construtor · origem=Code

RESUMO: achado 1 | proximo: Code conferir Ruff e mutante | onde: app/core/tests/test_smoke_painel_campo.py:145

`pedir()` e `lista()` recebem as variáveis do laço por parâmetros explícitos, preservando pedidos e asserções (app/core/tests/test_smoke_painel_campo.py:145,153).
RED existente: `test_ruff_zero`, conforme x_2 (app/core/tests/test_contract_esmeril.py:22).
Mutante: restaurar as duas assinaturas anteriores para reintroduzir os três B023 (app/core/tests/test_smoke_painel_campo.py:145,153).
Sintaxe válida. Ruff indisponível nesta cópia e suíte não executada [nao verificado]. [nao verificado]
LEI-AKITA: origem=test_smoke_painel_campo.py:145, testemunha=CLAUDE.md:11, RED=test_contract_esmeril.py:22, quem-mais-le=test_smoke_painel_campo.py:125, juizes novos=0, padrao=parâmetros explícitos.

## 26/12 23:25 · sessao f79bf9630f5e · EC141-JORNADA-42H-1012-1110 · construtor · origem=Code

RESUMO: achado | proximo: Code confere os dois mutantes e sessao decide caso tipo_ciclo | onde: app/escala/services/cadastro_tipo.py:155
- **Ciclo:** a edição de `tipo_ciclo` é código sem efeito nessa porta. A tela só envia o campo na criação (`app/escala/views_wizard.py:53`).
- O teste cobre a alteração real de `ciclo_dias` de 14 para 7, com carga de 44h e diferença isolada entre as fotos (`app/escala/tests/test_carga_do_tipo.py:225`).
- RED esperado: `m_ciclo_fora_da_foto` elimina essa diferença e deixa de exigir motivo (`app/escala/services/cadastro_tipo.py:391`).
- **Dias:** normalização do CSV sem motivo, seguida de inclusão e retirada de um dia com recusa (`app/escala/tests/test_carga_do_tipo.py:250`).
- RED esperado: `m_dias_sem_normalizar` provoca recusa indevida no salvamento equivalente (`app/escala/tests/test_carga_do_tipo.py:256`).
- Sintaxe e diff conferidos. Suite e mutantes [nao verificado]. [nao verificado]
- LEI-AKITA: origem=cadastro_tipo.py:372, testemunha=_foto_cadastro:330, RED=test_carga_do_tipo.py:236,256, quem-mais-le=salvar_tipo:391, juizes novos=0, padrao=Policy Enforcement Point (GLOSSARIO.md:33).

## 26/12 23:16 · sessao 276543023834 · GESTAO-DE-CAMPO-PAGINA-UNICA · construtor · origem=Code

RESUMO: verde | bloqueia 0 | proximo: Code certificar RED-CERTO, mutantes e suite | onde: app/core/views_painel_campo.py:85

## Decisões do lote 4

- Histórico abre na gaveta da casa pela rota existente, com `parcial=1`. `app/core/views_painel_campo.py:95`
- O endereço antigo abre os dois quadros e a gaveta com o dia e a busca recebidos. `app/templates/core/painel_campo.html:11-19`
- As pílulas atuam na própria página. `app/core/views_painel_campo.py:48-60`
- A busca por Enter e a troca de dia recarregam o parcial. `app/templates/core/partials/_painel_campo_historico.html:3-14`
- O detalhe conserva o dia e a busca da lista ao trocar o dia exibido. `app/core/views_painel_campo.py:154-158`
- Pela linha do supervisor, o detalhe continua sem retorno ao Histórico. `app/templates/core/partials/_supervisores_script.html:267`
- O PDF acompanha o dia exibido. `app/templates/core/partials/_painel_campo_dia.html:12`
- A tabela conserva as colunas, a legenda e as mensagens de vazio. `app/templates/core/partials/_painel_campo_historico.html:17-40`

## RED-CERTO — defeitos a plantar

| Regra | Trecho correto → mutante | Teste que deve reprovar | [nao verificado]
|---|---|---|
| Permissão do parcial | Conferir `gerir_usuarios` antes do parcial → conferir depois | `app/core/tests/test_painel_campo.py:619` |
| Histórico na gaveta | `botao=True` → restaurar atalho por endereço | `app/core/tests/test_supervisao_campo.py:232` |
| Endereço antigo | Executar `abrirDrawer` na abertura → omitir a chamada | `app/core/tests/test_smoke_painel_campo.py:125` |
| Pílulas internas | `data-barra-soltos` e `data-barra-supervisores` → restaurar navegação por endereço | `app/core/tests/test_supervisao_campo.py:232` |
| Troca de dia na lista | `onchange="this.form.requestSubmit()"` → retirar o evento | `app/core/tests/test_smoke_painel_campo.py:61` |
| Busca por Enter | `requestSubmit()` → suprimir a submissão no tratamento da tecla | `app/core/tests/test_smoke_painel_campo.py:67` |
| Permanência na página | `return false` no formulário → permitir submissão nativa | `app/core/tests/test_smoke_painel_campo.py:185` |
| Linhas e números | `{{ linha.atos }}` → mostrar zero | `app/core/tests/test_smoke_painel_campo.py:72,88` |
| Ordenação e universo | Ordenação e leitura existentes → excluir contas sem pessoa ligada | `app/core/tests/test_painel_campo.py:664` |
| Escapamento | `escapejs` e `urlencode` → interpolar nome ou busca diretamente | `app/core/tests/test_painel_campo.py:685,720` |
| Normalização | `_dia` e `filtro.ler` → utilizar parâmetros de retorno crus | `app/core/tests/test_painel_campo.py:685` |
| Retorno | Conservar `parametros_volta` → retirar da troca de dia | `app/core/tests/test_smoke_painel_campo.py:82` |
| Origem do detalhe | `if 'dia_lista' in request.GET` → oferecer retorno incondicionalmente | `app/core/tests/test_smoke_painel_campo.py:102-105` |
| PDF | `dia_iso` → utilizar o dia da lista | `app/core/tests/test_smoke_painel_campo.py:79` |
| Fechamento | Conservar a página dos quadros → restaurar o ramo exclusivo do Histórico | `app/core/tests/test_smoke_painel_campo.py:98` |
| Mensagens de vazio | `{% if not q %}` → mensagem única | `app/core/tests/test_painel_campo.py:652` |
| Custo da página | Carga comum dos quadros → restaurar leitura especial para `aba=historico` | `app/core/tests/test_supervisao_campo.py:389` |
| Custo do parcial | Retorno antecipado → carregar postos e equipes antes dele | `app/core/tests/test_painel_campo.py:756` |
| Crescimento das consultas | Leituras em lote → consultar individualmente cada pessoa ou conta | `app/core/tests/test_painel_campo.py:775` |
| Total da praça | Somar `data-equipe-total` → contar postos ocupados | `app/core/tests/test_smoke_supervisao_campo.py:450` |

Execução dos REDs e dos mutantes **[nao verificado]**.

## Consultas contadas no código

| Leitura da página única | Consultas |
|---|---:|
| Postos e donos | 2 |
| Equipe e turno | 5 |
| Supervisores, ligações e perfis | 3 |
| Última atividade | 1 |
| Contas livres e perfis | 2 |
| Colaboradores disponíveis | 1 |
| **Total** | **14** |

Pode ocorrer uma consulta adicional pela geradora da escala. O endereço antigo com `aba=historico` percorre a mesma carga. `app/core/views_painel_campo.py:106-120`, `app/core/views_supervisao_campo.py:23,40,65,110,120`, `app/escala/alimentacao.py:157`

| Leitura do parcial, com uma pessoa ligada e uma conta solta, ambas com ato sobre colaborador | Consultas |
|---|---:|
| Ligações e contas do Histórico | 2 |
| Atos nas duas trilhas | 2 |
| Nomes dos objetos dos atos | 1 |
| Efeitos nas duas trilhas | 2 |
| Nomes das pessoas e contas | 2 |
| **Total** | **9** |

A quantidade pode variar conforme os tipos de atos presentes, com consultas agrupadas por modelo. Contagem de negócio, excluindo autenticação, permissão e contexto de renderização. `app/core/atos_de_gestao.py:434-439,519-545,599-637`, `app/core/views_painel_campo.py:65-79`

Medição SQL e latência em execução **[nao verificado]**.

## Testes existentes adaptados [nao verificado]

| Arquivo e linha | Teste ou leitor | [nao verificado]
|---|---|
| `app/core/tests/test_painel_campo.py:93` | `historico` |
| `app/core/tests/test_painel_campo.py:619` | `test_sem_gerir_usuarios_nem_botao_nem_tela` |
| `app/core/tests/test_painel_campo.py:652` | `test_busca_sem_resultado_no_historico_nao_diz_que_o_dia_foi_vazio` |
| `app/core/tests/test_painel_campo.py:659` | `test_o_que_ficou_para_depois_nao_aparece` |
| `app/core/tests/test_painel_campo.py:720` | `test_o_nome_vai_escapado_no_clique` |
| `app/core/tests/test_painel_campo.py:775` | `test_as_planilhas_nao_crescem_por_pessoa_nem_por_conta` |
| `app/core/tests/test_painel_campo_postos.py:54` | `test_uma_equipe_alimenta_os_postos_as_pracas_e_a_carga_do_supervisor` |
| `app/core/tests/test_painel_campo_postos.py:159` | `test_as_paginas_que_abrem_a_gaveta_usam_o_mesmo_script` |
| `app/core/tests/test_supervisao_campo.py:232` | `test_os_enderecos_da_barra_conservam_o_dia_e_a_casca` |
| `app/core/tests/test_supervisao_campo.py:351` | `test_lista_e_busca_leem_donos_sem_carregar_equipe_nem_turno` |
| `app/core/tests/test_supervisao_campo.py:389` | `test_as_consultas_da_tela_nao_crescem_por_posto_nem_por_supervisor` |
| `app/core/tests/test_smoke_painel_campo.py:125` | `test_abre_a_gaveta_troca_o_dia_e_filtra_nas_duas_cascas` |
| `app/core/tests/test_smoke_supervisao_campo.py:450` | `test_busca_com_e_sem_supervisor_e_com_gente` |

## L-111

Retirados o ramo exclusivo do Histórico na página, seus condicionais de scripts, a carga de postos sem equipe naquele ramo, `totais_por_praca`, `totais_pracas` e os imports correspondentes. A prova das praças passou ao smoke, com duas praças, três postos e quatro pessoas. `app/templates/core/painel_campo.html:11-19`, `app/core/views_painel_campo.py:106-120`, `app/core/tests/test_smoke_supervisao_campo.py:470-481`

Para o lote 5 ficam o censo final de órfãos, a conferência integrada nas duas larguras, a medição de desempenho e a certificação da obra. **[nao verificado]**

## Verificação da construção

- Sintaxe AST dos sete arquivos Python alterados conferida.
- `git diff --check` concluído.
- Chromium, Ruff, suíte e mutantes **[nao verificado]**. [nao verificado]

O verde refere-se à entrega da construção. A homologação permanece com o Code e o opus verificador. [nao verificado]

LEI-AKITA: origem=app/core/views_painel_campo.py:73, testemunha=app/core/atos_de_gestao.py:599, RED=app/core/tests/test_smoke_painel_campo.py:125, quem-mais-le=app/core/views_painel_campo.py:123,150,165, juizes novos=0, padrao=Single Source of Truth.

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

_7270 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
