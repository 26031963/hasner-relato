# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 01:47** · publicado em **31/12/2026 01:47** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 31/12 01:47 · sessao 08e91f30ed6f · NUNCA-BATEU-NA-FOLHA · construtor · origem=Code

RESUMO: achado | proximo: certificar suíte, RED e mutantes | onde: app/folha/views_retrato.py:210

Correções entregues na cópia.

- **V-1.** A C5 consulta todas as empresas visíveis. `app/folha/views_retrato.py:210`
- **V-2.** `abrir_gaveta` recebe `rf.marcar_c5`. O C6 reutiliza esse auxiliar. Nenhum outro auxiliar que precise da correção foi encontrado. `app/folha/tests/test_os6_botao_do_dia_c5.py:31`, `app/folha/tests/test_os6_botao_do_dia_c6.py:128`
- **V-3.** O teste cobre transferência de A para B, seleção de A e Todas, responsável Admin e leitura única. `app/folha/tests/test_gestao_folha.py:151`
- **V-4.** O resumo dos avisos cadastrais permanece na fila. `app/folha/retrato_folha.py:1362`

**Teto da obra inteira**, conferido pelo `git diff --numstat` contra a base indicada.

| Categoria | Linhas | Teto |
|---|---:|---:|
| Produto | 41 | 50 |
| Testes | 100 | 100 | [nao verificado]

**Defeitos a plantar**

1. `app/folha/views_retrato.py:210`
   - Trecho: `[e.pk for e in _emps]`
   - Troca: `[r.empresa_id for r in _retratos if r.linhas]`
   - Cai `test_f_leitura_unica_por_carga_e_zero_sem_candidatas`, pelo responsável incorreto após a transferência. `app/folha/tests/test_gestao_folha.py:157`

2. `app/folha/tests/test_os6_botao_do_dia_c5.py:31`
   - Trecho: `marcar_c5=rf.marcar_c5,`
   - Troca: remover o trecho.
   - Cai `test_RED_o_que_destrava_le_o_mesmo_cartao_da_lista_vigente`, por `NameError`. `app/folha/tests/test_os6_botao_do_dia_c5.py:59`

`git diff --check` passou. Suíte, RED e morte dos mutantes [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 01:47 · sessao a8f57de7e6ff · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 5 | fila 3 | proximo: devolver ao construtor os cinco achados | onde: app/static/css/hasner-ponto.css:538

## Achados que bloqueiam

1. **P-1 e P-5 — mudança de forma.** A regra transforma elementos anteriormente inline em flex, inclusive o atalho Limpar de Vínculos e as pílulas de praça da gaveta de Contas e setores, que contêm outro botão. Muda o modelo de disposição dos elementos, contrariando a preservação de forma. `app/static/css/hasner-ponto.css:538`, `app/templates/colaboradores/partials/_vinculo_barra.html:3`, `app/templates/core/config/_contas_setores_conta.html:21`.

2. **P-15 — testemunha em janela diferente da origem.** O teste dos 1.900 px usa a janela de Vínculos, limitada a 1.400 px. O painel aninhado do Dashboard tem outro contêiner. A prova exigida para os 1.826 px disponíveis fica sem testemunha correspondente. `app/core/tests/test_pilula_uma_medida.py:103`, `app/templates/colaboradores/partials/botao_painel_situacional.html:24`, `app/templates/core/dashboard2.html:95`.

3. **P-11 — guarda incompleta.** Há maneiras diretas de escrever novamente medida própria sem que a guarda acuse. Cinco exemplos estão no item 8. `app/core/tests/test_pilula_uma_medida.py:18`, `:29`, `:46`, `:50`, `:54`.

4. **P-12 — falta a prova de letra do próprio Situacional.** O teste de família percorre quinze rotas, mas nenhuma contém o Situacional aberto. O teste específico dele mede altura, fileira e integridade, sem verificar família, tamanho ou peso. `app/core/tests/test_pilula_uma_medida.py:106`, `:135`.

5. **L10 — emoji permanece no título da janela aberta pelas três telas.** O botão recebeu SVG, mas o título continua imprimindo `&#x1F4CA;`. A violação está no próprio caminho visual da obra. `app/templates/colaboradores/partials/botao_painel_situacional.html:26`, `app/docs/LEIS-UI.md:121`.

## 1. A regra e a forma

A especificidade de todos os ramos de `:is()` é **(0,1,1)**. A regra supera seletores simples como `.hx-btn` e empata com `button[type="submit"]`, vencendo pela posição posterior. Ela não declara canto, cor ou borda. As declarações importantes dos submits continuam prevalecendo. `app/static/css/hasner-ponto.css:344`, `:370`, `:538`.

Inventário dos pontos de uso encontrados em `app/templates/`:

| Peças | Efeito sobre a forma | Local |
|---|---|---|
| Barra comum, links, botões e contadores | Conservam inline-flex, alinhamento e canto. Nova quebra e largura máxima. | `core/_barra_gestao.html:68` |
| Central, Mensagens | Passa a inline-flex. | `chamados/painel_gestao.html:46` |
| Central, Validar, Cobrar, Decidir, Arquivados, Cobrar TODOS, Comunicados e HE | Conservam disposição e canto. Nova quebra e largura máxima. | `chamados/painel_gestao.html:48`, `:94`, `:107`, `:122` |
| Painel Situacional | Conserva inline-flex e canto. | `colaboradores/partials/botao_painel_situacional.html:3` |
| Dashboard e TV | Conservam inline-flex e canto. | `core/painel_operacional.html:120`, `:140` |
| Sem supervisor e De outro | Conservam flex e canto de `.hx-btn`. | `core/partials/_supervisores_quadros.html:48` |
| Todos e filtros por estado | Conservam inline-flex e canto. | `core/_filtro_estados.html:17`, `:21` |
| Holerite, Sem dono | Conserva inline-flex e canto. | `holerite/_drawer_celula.html:36` |
| Fechamento, sete contadores e cinco atalhos | Conservam inline-flex e canto. | `ponto/fechamento.html:67`, `:75`, `:86`, `:95`, `:106` |
| Furos, nove contadores | Conservam inline-flex e canto. | `relatorios/ranking_furos.html:35`, `:42` |
| Vínculos, Limpar | Muda de inline para inline-flex. | `colaboradores/partials/_vinculo_barra.html:3` |
| Contas, filtros de atividades e retirada de filtro | Mudam para inline-flex. | `core/config/_contas_setores_atividades.html:5` |
| Contas, estados, praça e acesso integral | Passam a ter disposição interna flex. Praça possui botão interno. | `core/config/_contas_setores_conta.html:21`, `:44`, `_contas_setores_contas.html:19`, `:31`, `_contas_setores_modulo.html:30` |
| Contas, aviso superior | Preserva altura mínima de 30 px, canto e quebra. Ganha alinhamento central. | `core/config/contas_setores.html:45` |

A gaveta de Contas conserva `height:auto` e `line-height:normal` pela maior especificidade. A nova altura mínima e disposição flex continuam aplicáveis. `app/templates/core/config/contas_setores.html:19`, `:20`.

A regra de tela estreita, a ocultação de impressão e as regras de scrollbar examinadas continuam independentes. `app/static/css/hasner-ponto.css:510`, `app/templates/holerite/comprovante.html:19`, `app/templates/ponto/espelho.html:101`.

## 2. CSS retirado e largura

As duas cascas carregam apenas `hasner-ponto.css`. O login carrega `hasner-ui.css`. A retirada da duplicação é coerente com essas cargas. `app/templates/base.html:17`, `app/templates/base_app.html:17`, `app/templates/login.html:8`.

`max-width:100%` limita a largura, enquanto `overflow-wrap:anywhere` reduz a largura mínima intrínseca do texto. Podem, portanto, modificar o refluxo de elementos em caixas flex. O resultado em células estreitas e a existência de cortes visuais permanecem [nao verificado]. `app/static/css/hasner-ponto.css:428`, `:538`.

## 3. Família dos botões e campos

O seletor de tipo tem especificidade baixa. As regras posteriores para texto, email, senha, data, número, busca, select, textarea e submit já declaram `font-family:inherit`. `app/static/css/hasner-ponto.css:307`, `:322`, `:334`, `:381`.

Há campos de hora com largura de 90 px e campos de arquivo com largura definida. São candidatos à comparação visual, porque passam a receber a família explicitamente. `app/templates/colaboradores/partials/_form_regularizar.html:19`, `app/templates/holerite/_drawer_modo_lote.html:30`.

No botão de bater ponto, os 132 px, canto circular, tamanho, cor e clique continuam declarados no mesmo lugar. A igualdade efetiva da caixa permanece [nao verificado]. `app/templates/ponto/bater_ponto_v2.html:26`, `:111`.

Nenhuma quebra efetiva de data, hora, número, teclado de senha, código, calendário ou campo de arquivo foi demonstrada [nao verificado]. A quantidade de exceções de select e textarea também fica [nao verificado].

## 4. Situacional

**Conferência estática favorável.**

- Uniformes permanece com o dicionário do serviço, acrescentando somente o ícone e mudando para o fim dos Atalhos. O serviço conserva número, atraso, destino e tratamento da permissão. `app/colaboradores/views.py:2909`, `app/colaboradores/services/uniformes.py:251`.
- APK legado e PWA-A são os dois únicos produtores de `hx-stat-zero`, condicionados a zero. As demais pílulas continuam presentes. `app/colaboradores/views.py:2874`, `:2890`, `:2893`.
- Barra e legenda recebem os mesmos contadores. A comparação anterior continua exigida. `app/colaboradores/views.py:3067`, `app/colaboradores/tests/test_situacional_um_montador.py:251`.
- O JavaScript utiliza os atributos `data-*`. A legenda pode desligar o filtro mesmo quando a pílula correspondente está oculta. `app/templates/colaboradores/partials/painel_situacional.html:70`, `:209`, `:269`.

A igualdade dos números em produção permanece [nao verificado].

## 5. Botão Painel Situacional

Central e Painel Operacional consomem o mesmo partial. Vínculos produz o botão pelo montador da barra, com o mesmo ícone e `abrirPainelSit()`. A cor, a borda e o canto coincidem. `app/templates/chamados/painel_gestao.html:111`, `app/templates/core/painel_operacional.html:139`, `app/colaboradores/views.py:135`, `app/templates/core/_barra_gestao.html:68`.

O modal e suas funções de abertura e fechamento continuam presentes. O emoji remanescente no título é o bloqueio 5. `app/templates/colaboradores/partials/botao_painel_situacional.html:23`, `:26`, `:39`.

## 6. Fechamento

Os dois formulários preservam ação, método POST, CSRF, competência, empresa, texto e confirmação. A rotina de confirmação continua chamando o envio após aceite. `app/templates/ponto/fechamento.html:89`, `:100`, `app/templates/core/_dialogo.html:237`.

A execução pelo navegador permanece [nao verificado].

## 7. Testes recalibrados [nao verificado]

O122 conserva comparações de bytes, DOM, atributos de filtro e estilo calculado. A comparação continua usando uma origem congelada independente. `app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:79`, `:84`, `:239`, `:262`, `:404`.

O defeito plantado em Tipos passou a alterar a altura mínima e exige que a comparação acuse `height`. `app/escala/tests/test_o122_etapa1_barra_em_tipos.py:203`, `:210`.

**Fila 1.** No Retrato da Folha, a prova de estrangulamento aceita que apenas a altura da barra aumente. Com a altura mínima nova, esse caso pode deixar de demonstrar a sensibilidade de `amassadas`. A asserção continua existente, mas sua mordida isolada permanece [nao verificado]. `app/folha/tests/test_retrato_folha_smoke_chromium.py:361`, `:454`.

## 8. Teste novo [nao verificado]

A guarda percorre os HTML de `templates` e os CSS de `static/css`. As duas exceções declaradas são identificadas nominalmente. `app/core/tests/test_pilula_uma_medida.py:20`, `:21`, `:42`, `:54`.

Cinco defeitos que passariam pela guarda, por leitura do código:

| Defeito plantado | Brecha |
|---|---|
| `FONT-SIZE:12px` numa pílula | Regex sensível a maiúsculas. |
| `/* comentário */ padding:20px` em estilo inline | Regex exige início ou ponto e vírgula seguido de espaços. |
| `font-size:12px` no `span.rot-parado` interno | Leitor verifica a peça e descendentes `b`, mas não esse descendente. |
| `.rot-parado{font-size:12px}` | Seletor sem uma das classes procuradas. |
| `elemento.style.setProperty('padding','20px')` | Busca JavaScript restrita a atribuições `.style.propriedade =`. |

`app/core/tests/test_pilula_uma_medida.py:17`, `:18`, `:29`, `:46`, `:50`.

As cinco telas exigidas estão na lista. A prova exige pelo menos um botão visível em cada uma e informa os botões divergentes. `app/core/tests/test_pilula_uma_medida.py:135`, `:140`, `:143`.

**Fila 2.** O teste do input acrescenta um campo sem tipo explícito, que já recebia a família pela regra anterior de texto. Falta uma testemunha para a ampliação efetiva a tipos como hora e arquivo. `app/core/tests/test_pilula_uma_medida.py:140`, `app/static/css/hasner-ponto.css:307`.

## 9. Subida

- HTML antigo com CSS novo mantém as medidas inline que tinham precedência.
- HTML novo com CSS antigo mantém destinos e manipuladores. APK legado e PWA-A em zero ficam temporariamente visíveis.
- O novo ícone é um ramo de comparação de string em template Django. Nenhuma tag, filtro ou URL nova foi acrescentada por ele.

`app/static/css/hasner-ponto.css:538`, `:543`, `app/templates/core/_barra_gestao.html:68`, `app/templates/core/_icone_barra.html:8`, `app/colaboradores/views.py:2890`.

**Fila 3.** A compatibilidade visual das combinações temporárias, especialmente em largura estreita, ainda precisa da medição prevista. [nao verificado]

## 10. Proibido dos três avais

Transcrição literal das proibições do anexo `x_2`, com conferência do código:

| Proibição | Verificação |
|---|---|
| mudar numero, cor, filtro, destino ou direito | Preservados nos caminhos examinados. `app/colaboradores/views.py:2874`, `:2909`. |
| mexer em botao comum, tabela, menu do alto ou no aplicativo do colab | A herança geral de família é autorizada pelo terceiro aval. Há mudança de forma nas peças apontadas no bloqueio 1. `app/static/css/hasner-ponto.css:56`, `:538`. |
| tamanho proprio por tela | Há as duas exceções autorizadas em Contas. `app/templates/core/config/contas_setores.html:20`, `:45`. |
| migration | Ausente do diff fornecido. |
| voltar botao a span, porque o teclado precisa dele | Botões preservados. `app/templates/chamados/painel_gestao.html:46`, `app/templates/chamados/partials/_lista_resumo.html:62`. |
| mudar cor, numero, filtro ou direito | Preservados nos caminhos examinados. `app/colaboradores/services/uniformes.py:251`, `app/templates/ponto/fechamento.html:67`. |
| trocar botao tela por tela | Família centralizada. `app/static/css/hasner-ponto.css:56`. |
| mudar o botao de bater ponto alem da letra | Declarações próprias preservadas. Medição [nao verificado]. `app/templates/ponto/bater_ponto_v2.html:26`. |
| mexer no app nativo | Ausente do diff fornecido. |

**L12 cumprida.** O texto contém precisamente a regra de preservação de letra, tamanho e cor e a exigência de foto de antes e depois quando a troca obriga mudança de aparência. `app/docs/LEIS-UI.md:203`.

A cópia não possui metadados Git acessíveis. A certificação independente do hash e da contagem de linhas permanece [nao verificado]. Pista, fotografias e suíte inteira permanecem pendências de certificação, sem integrar os cinco bloqueios. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 01:45 · sessao a8d9673b7ba9 · TROCA-DE-POSTO-SEM-VINCULO · leitura · origem=Code

RESUMO: achado | proximo: C — decidir com o dono a preservação da fase além dos 31 dias | onde: app/escala/folgas.py:767

## 1. Mesma classe?

**Não, quanto aos achados que bloquearam as três leituras.**

| Laudo | Trecho |
|---|---|
| x_1 | “O bloqueio é de aderência à borda expressamente aprovada.” `app/escala/folgas.py:767-769` |
| x_2 | “B2 — Manual — Curado pela recusa conservadora autorizada na opção 1.” `app/escala/folgas.py:765-769` |
| x_3 | “B1 [...] classe ESTRUTURA; regressão criada pela volta 2.” Refere-se aos homônimos na gaveta. `app/colaboradores/services/vinculo.py:1252` |

O F1 de x_3 e o bloqueio de x_1 tratam **da mesma condição**. A divergência passou de fila a bloqueio após a emenda do dono. `app/escala/folgas.py:767-769`

## 2. O que protege a segunda condição?

Protege contra a migração de uma referência manual para fora do sucessor recém-criado, inclusive para outro vínculo futuro que tenha sua própria fase. `app/escala/folgas.py:767-777`

Retirada somente essa condição, para uma folga distante e sem outros vetos:

| Cenário | Resultado |
|---|---|
| Futuro existente cobre o dia | Migra o mesmo PK para esse futuro, se o destino estiver livre. `app/escala/folgas.py:725-748` |
| Nenhum vínculo cobre | Recusa com “Folga sem vínculo de destino disponível.” `app/escala/folgas.py:731-742,776-777` |
| `novo` é `None` e futuro cobre | Migra igualmente para o futuro existente. `app/colaboradores/services/vinculo.py:1257-1267`, `app/escala/folgas.py:775-777` |
| Destino já possui folga | Recusa por destino ocupado, desfazendo o ato. `app/escala/folgas.py:729-742,776-777` |

A folga conserva data, tipo e PK. A recusa desfaz inclusive a mudança da ficha. `app/escala/folgas.py:746-755`, `app/colaboradores/views.py:444-457,842-875,1702-1725`

### A sequência de dias pode mudar

**Sim.** Existe um contraexemplo aritmético à retirada isolada da condição.

Considere o início da troca em 29/12, manual em 15/02 e vínculo futuro 12x36 cobrindo fevereiro, com âncora em 27/12 e sem fotografia própria em fevereiro.

| Dia | Futuro antes da migração | Futuro após receber a manual |
|---|---|---|
| 14/02 | Folga | Trabalho |
| 15/02 | Trabalho | Folga |
| 16/02 | Folga | Trabalho |

A derivação decorre da fotografia mensal vencer a âncora. A regeneração utiliza essa resposta para gravar as células geradas. `app/escala/models.py:1553-1568,1624-1637`, `app/ponto/portas/celula.py:362-383`

Isso independe de nascer um sucessor. O futuro pode receber diretamente a folga quando `novo` é `None`. `app/escala/folgas.py:770-777`

O contraexemplo é de leitura estática. Execução do cenário e ocorrência em produção [nao verificado].

## 3. A lei responde?

### Primeiro aval, borda (2) integral

> a) O vinculo novo herda a data de fim do atual, se houver. b) Vinculo que ja comeca amanha ou depois so troca o posto, e o novo termina na vespera dele; duas trocas no mesmo dia dao um vinculo so. c) Dia editado a mao, de amanha em diante, guarda o conteudo e passa a apontar para o vinculo novo; folga lancada a mao tambem segue a pessoa. d) Falhou um lado, nada grava, nem a ficha. e) Sem vinculo, grava so a ficha, como hoje. f) Tirar a pessoa do posto nao mexe no vinculo e mantem o aviso de hoje. g) Um relogio so, o dia local, para a ficha, o vinculo e o historico.

Fonte: `x_4_avais.txt:6`, anexo fornecido. Registro desse aval na cópia [nao verificado].

| Lei | Responde à decisão? |
|---|---|
| Primeiro aval, itens (1) e (2) | **Não.** Exige preservar a fase, transportar a manual e conservar os futuros declarados. O contraexemplo mostra conflito entre essas exigências. `x_4_avais.txt:5-6`, `app/escala/models.py:1553-1637` |
| Emenda — “quando ha folga a mao a 31 dias ou menos” | **Não resolve o conflito de fase.** Autoriza expressamente a recusa dentro dos 31 dias. `x_4_avais.txt:22` |
| LEI-AKITA 9 — “ESCOPO DO AVAL E' LITERAL” | **Sim, quanto ao limite da autorização.** A segunda condição ultrapassa a emenda. `CLAUDE.md:31-32` |
| PRINCÍPIO — “Bloqueiam a regressao criada pela volta [...] Duvida bloqueia.” | **Sim, quanto ao pouso.** Retirar a condição sem preservar a fase pode introduzir outra regressão. `CLAUDE.md:166-171` | [nao verificado]
| PARADA 2 — “regra de negocio fora do pedido” | **Sim, quanto à necessidade de palavra nova.** Estender a recusa ou aceitar mudança de fase exige decidir qual obrigação prevalece. `CLAUDE.md:193-196` |
| PARADA 5 — “Bug PROVADO com mais de uma cura: aplica a mais RESTRITIVA [...] `!` so se cair no item 2.” | **Não.** A autonomia técnica tem o limite expresso da PARADA 2. `.claude/skills/paradas-e-avais/SKILL.md:33-39`, `app/docs/LEIS.md:110` |
| Folga da pessoa-dia — “A folga lancada A MAO [...] vale sempre -- e da pessoa” | **Não.** Determina a titularidade da folga, mas não resolve a preservação da sequência do vínculo que a recebe. `app/ponto/precedencia.py:254-269` |
| L-020, célula soberana | **Não.** Protege o dia e seus marcos gravados. A própria troca regenera células futuras pela fotografia alterada. `app/docs/LEIS.md:71`, `app/ponto/portas/celula.py:362-383` |
| L-022 — “a PARIDADE DA FOTO vence a ancora” | **Não.** Confirma precisamente o risco de mudança de fase. `app/docs/LEIS.md:73` |
| LACO-MEDE-IMPACTO — “Abaixo de 10 colabs e sem dinheiro errado ja exportado [...] respeitados [...] os bloqueios e portoes vigentes” | **Não.** Permite reduzir alcance pelo impacto, subordinado aos bloqueios e ao escopo literal. `CLAUDE.md:250-253` |

## 4. Decisão C

Nenhuma das leis examinadas decide qual das duas obrigações deve prevalecer quando transportar a folga distante altera a fase do futuro. Manter a condição excede o corte literal. Retirá-la isoladamente pode alterar a sequência já declarada. `CLAUDE.md:31-32,166-171`, `app/escala/models.py:1553-1637`

A medida fornecida é de **0 em 561 pessoas** hoje. Impacto financeiro efetivo [nao verificado]. `x_6_medida_de_hoje.txt:3-4`

**Pergunta ao dono**

> Hoje são 0 de 561 pessoas atingidas.  
> Mantemos a recusa distante, ao custo de impedir uma troca que poderia seguir?  
> Ou retiramos a recusa, aceitando que a folga migrada possa mudar a sequência de trabalho do vínculo futuro?  
> A segunda opção exige nova volta e prova da fase. `app/escala/folgas.py:767-777`, `app/escala/models.py:1624-1637`

PERGUNTAS DE LEI: 1

## 31/12 01:41 · sessao 3198dfaf2fcf · NUNCA-BATEU-NA-FOLHA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | proximo: corrigir o recorte empresarial da C5 | onde: app/folha/views_retrato.py:169

## Achados que bloqueiam

**B1 — A lista pode publicar a C5 de empresa excluída do universo visível.**

A empresa escolhida é consultada diretamente por `Empresa.objects.filter(pk=_eid)`, sem passar por `empresas_visiveis()`. Se possuir foto anterior, suas linhas e sua C5 entram no recorte. A gaveta, por sua vez, exige empresa visível. A nova informação pode aparecer na lista sem aparecer na gaveta da mesma pessoa. `app/folha/views_retrato.py:155,169,203,210`; `app/colaboradores/views.py:1127,1221`; `app/colaboradores/queries.py:83`.

Existe produtor para esse estado. Uma empresa pode ser desativada pelo cadastro depois da lavra da foto. Ocorrência em produção [nao verificado]. `app/colaboradores/views.py:600,640`; `app/colaboradores/services/estrutura.py:88-103`.

**B2 — Após transferência, o responsável da mesma linha pode mudar conforme a seleção de empresas.**

A transferência modifica a empresa atual do colaborador. A foto anterior continua pertencendo à empresa de origem até ser refeita. A C5 consulta a empresa atual, e a marca procura cobertura somente pelo identificador da pessoa. `app/colaboradores/views.py:1681-1682`; `app/folha/management/commands/lavrar_retrato_folha.py:85-110`; `app/escala/services/cadastro_realidade.py:166-176`; `app/folha/retrato_folha.py:526`.

Consequência demonstrável pelo caminho de produção, considerando uma transferência de A para B com foto ainda em A:

- Recorte A: Sem ação disponível.
- Recorte Todas, incluindo B com linhas: Admin.
- Gaveta: procura exclusivamente a foto de B.

A responsabilidade da mesma linha passa a depender da presença de outra empresa no recorte. O caso de transferência antes da relavra já é contemplado por teste existente. `app/folha/views_retrato.py:203-210`; `app/colaboradores/views.py:1220-1224`; `app/folha/tests/test_retrato_por_fato.py:243-251`. Ocorrência no dado raspado [nao verificado].

## 1. O predicado

Cumpre literalmente o item (1) para a foto regularmente produzida.

| Caso | Resultado |
|---|---|
| Sem ação disponível, com dias passados integralmente cobertos | Admin. `app/folha/retrato_folha.py:519-528` |
| Um dia passado fora da cobertura | Sem ação disponível. `app/folha/retrato_folha.py:526` |
| Sem datas ou sem dias passados em `dias_sem_porta` | Sem marca. `app/folha/retrato_folha.py:519-522` |
| Parte dos dias com o colaborador | Fica no grupo da ação publicada. `app/folha/fora_da_folha.py:100-117` |
| Sem porta e com dias sem leitura | Grupo E, Sem leitura (sistema), portanto sem marca. `app/folha/fora_da_folha.py:117`; `app/folha/retrato_folha.py:235-236,519` |
| Desligado | Excluído pela C5. `app/escala/services/cadastro_realidade.py:171-176` |

A comparação das datas é textual. Uma data não ISO pode ser ignorada ou impedir indevidamente a cobertura. O produtor usa ISO, inclusive na documentação do formato gravado. Dado antigo fora desse formato [nao verificado]. `app/folha/retrato_folha.py:500-520`; `app/folha/portas_retencao.py:411`; `app/folha/models.py:439`.

## 2. O dono gravado

| Consumidor | Resultado da conferência |
|---|---|
| Lavra da noite | Produz o fio original. `app/folha/retrato_folha.py:1489-1513` |
| Vigia | Lê linha sem marca e continua reconhecendo o encaminhamento pela C5. `app/folha/vigia_retido_calado.py:71-91` |
| Fechamento mensal antigo | Lê o fechamento e seu juiz próprio. `app/ponto/views.py:993-1030` |
| Central | Lê o contexto dos chamados. `app/chamados/views.py:846-875` |
| Resolver | Lê sua fila lavrada ou viva. `app/chamados/views_resolver.py:433-449` |
| Folha | Admin, com frase e endereço autorizado. `app/folha/views_gestao.py:38-44`; `app/templates/folha/_gestao_lista.html:41` |
| Retrato antigo | LED Admin pela carga marcada. `app/folha/views_retrato.py:313-344` |
| PDF do Retrato | Admin na ordenação e na coluna do responsável. `app/folha/views_retrato.py:435-439,479-490` |
| Raio-X | LED Admin e recorte comum. `app/folha/views_retrato.py:559-579` |
| Cartões da Gestão de Campo | Continuam lendo o fio dos chamados e suas exigências. `app/core/views_gestao_campo.py:95-107,203-205` |
| Gaveta | Admin pela marca recalculada, sujeito aos achados B1 e B2. `app/colaboradores/views.py:1224-1229` |

A divergência entre Admin na lista e fio `ninguem` na foto é a emenda expressamente autorizada. O juiz diário conserva sua resposta. `x_2_aval.txt:5-8`; `app/folha/retrato_folha.py:481-495,552-562`.

## 3. O vazamento

A marca é escrita em um novo dicionário e contém lista de dias também nova. As estruturas internas da foto são somente lidas no caminho acrescentado. `app/folha/retrato_folha.py:515,520,528`.

Os rótulos da gaveta modificam o dicionário `dias` recém-montado. `app/folha/retrato_folha.py:1233-1245,1285-1290`.

Os escritores da foto continuam recebendo linhas de `montar_linhas`. A projeção marcada segue para contextos HTML e PDF. O PDF persiste sua trilha de emissão, com filtros e contagens, sem gravar `_c5`. `app/folha/management/commands/lavrar_retrato_folha.py:110,173-190`; `app/folha/views_retrato.py:515-519`; `app/relatorios/pdf_base.py:162-175`.

Não identifiquei reaproveitamento da marca entre pedidos pelos consumidores examinados. `app/folha/views_retrato.py:203-210`; `app/colaboradores/views.py:1220-1224`.

## 4. As empresas

O recorte Todas passa as empresas com fotos contendo linhas. A gaveta passa a empresa atual da pessoa. `app/folha/views_retrato.py:210`; `app/colaboradores/views.py:1224`.

Essa diferença produz os bloqueios B1 e B2. O dado fornecido não informa empresas invisíveis nem transferências [nao verificado].

## 5. A leitura única

- Uma chamada à autoridade C5 quando existe candidata, zero quando não existe. `app/folha/retrato_folha.py:518-524`.
- Zero consultas adicionais por chamada de `dono_da_linha`. Ela lê o fio e consulta mapas em memória. `app/folha/retrato_folha.py:552-562`; `app/chamados/services/tarefa_do_dia.py:1264-1269`.
- Para 750 linhas, há 750 avaliações no máximo, mais o custo de copiar e comparar as datas. A leitura da C5 custa até `1 + 2 × empresas`: empresas, células por empresa e desligados em lote por empresa. `app/folha/retrato_folha.py:515-528`; `app/escala/services/cadastro_realidade.py:166-176`; `app/colaboradores/services/desligamento.py:48-52`.

Com quatro empresas, o limite estrutural é de nove consultas adicionais. Latência e quantidade efetiva de consultas [nao verificado].

## 6. A gaveta

A frase substitui Sem porta nos dois lugares dos dias marcados. Hoje fica fora da marca. O link C5 é publicado uma vez, em O que destrava. `app/folha/retrato_folha.py:520,1285-1290,1362-1363`; `app/templates/folha/_retrato_o_que_fazer.html:37,46,91-95`.

Para linhas sem marca, os ramos anteriores conservam a ordem e os textos. `app/folha/retrato_folha.py:1278-1291`; `app/templates/folha/_retrato_o_que_fazer.html:46`.

Com aviso cadastral no mesmo dia, o texto detalhado do aviso permanece depois da frase C5. Entretanto, o resumo **O que destrava** perde a discriminação anterior dos avisos e das datas. É o item F1 da fila. `app/folha/retrato_folha.py:1282-1290,1346-1363`.

## 7. O direito

A lista condiciona o endereço a `ver_cadastro`. A frase permanece visível com `ver_folha`. `app/folha/views_gestao.py:31-33,342`; `app/templates/folha/_gestao_lista.html:41`.

A gaveta exige `ver_cadastro` para entrar e exige também `ver_folha` para apresentar o Retrato. A ficha cobra a mesma permissão cadastral. Portanto, o caminho normal autorizado não entrega um link proibido ao leitor. `app/colaboradores/views.py:1118-1127,1157-1162,564-568`.

A recusa dessas duas portas é, respectivamente, HTTP 404 e redirecionamento ao painel. `app/colaboradores/views.py:1160,567`.

## 8. O ciclo de import

A cadeia acrescentada termina em `cadastro_realidade.py`, cujo único import de topo é `BytesIO`. As dependências da C5 de modelos e janelas são locais às funções. `app/colaboradores/views.py:30`; `app/folha/retrato_folha.py:26-27`; `app/escala/services/cadastro_realidade.py:9,156-165`.

Não encontrei ciclo novo de importação estática pelos pontos de entrada examinados. Inicialização efetiva de `manage.py`, cron, saas_ui e saas_core [nao verificado].

Os templates verificam a presença de `c5` e `retrato_c5` antes de acessar seus campos. O processo Python anterior é compatível estaticamente com o template novo. HTTP 200 durante a troca [nao verificado]. `app/templates/folha/_gestao_lista.html:41`; `app/templates/folha/_retrato_o_que_fazer.html:37,46`.

## 9. Os contadores

A entrega enumera corretamente os grupos afetados. A precisão necessária é a seguinte:

- Admin ganha pessoas e Sem ação disponível perde as mesmas pessoas. A pílula Sem ação disponível pode desaparecer da Folha se zerar e estiver desligada. `app/folha/retrato_folha.py:1128-1133`.
- Falta resolver, Motivo, Dias, paginação e total filtrado podem mudar quando condicionados ao responsável. O universo total da competência permanece. `app/folha/retrato_folha.py:987-989,1118-1137`; `app/folha/views_gestao.py:103-138`.
- PDF, Raio-X e modo Colunas acompanham a composição do recorte. `app/folha/views_retrato.py:461-474,571-594`; `app/folha/services/gestao_fechamento.py:65-76`.
- A ordenação comum da Folha utiliza balde, saldo e identificador. A ordenação por responsável é a do PDF. `app/folha/retrato_folha.py:914-919`; `app/folha/views_retrato.py:432-439`.
- O vigia continua usando presença da pessoa na C5, com sua regra anterior de encaminhamento. `app/folha/vigia_retido_calado.py:71-91`.

**Medida fornecida:** 18 sairiam de Sem ação disponível, sendo 17 da emp2 e uma da emp3. Ficaria `col304`, com quatro dias fora da cobertura e motivo `furo_espelho`. A referência correta do anexo é `x_5_medida.txt:8-29`. Resultado depois do pouso [nao verificado]. [nao verificado]

## 10. O proibido e os testes [nao verificado]

| Proibido do aval | Conferência |
|---|---|
| Gravar decisão | Marca transitória. `app/folha/retrato_folha.py:515-529` |
| Criar pergunta para quem nunca usou o app | A mudança somente consulta a C5. `app/escala/services/cadastro_realidade.py:166-177` |
| Mexer em `resolver_dia_oferecido` | Função fora do diff. `app/colaboradores/services/calendario.py:101` |
| Motor | A C5 consulta vereditos lavrados. `app/escala/services/cadastro_realidade.py:169-170` |

**Cinco defeitos que escapariam dos testes novos, por inspeção estática:** [nao verificado]

| Defeito | Sítio |
|---|---|
| Admitir linha com dono Colab ou Sem leitura | `app/folha/retrato_folha.py:519` |
| Cruzar cobertura entre empresas após transferência | `app/folha/retrato_folha.py:526` |
| Remover a marca na projeção do Retrato antigo | `app/folha/views_retrato.py:337` |
| Remover a marca na projeção do Raio-X | `app/folha/views_retrato.py:571` |
| Consultar a C5 duas vezes na gaveta | `app/colaboradores/views.py:1224` |

Os testes acrescentados usam candidatas de uma única empresa, com fio `ninguem`, sem cobrir essas situações. `app/folha/tests/test_gestao_folha.py:98-185`. Mordida efetiva [nao verificado].

## Fila — 3 itens

1. Preservar a discriminação de avisos cadastrais no resumo O que destrava quando houver marca C5. `app/folha/retrato_folha.py:1346-1363`.
2. Corrigir a incompatibilidade do auxiliar de testes `abrir_gaveta`. Ele executa somente o bloco da view em um ambiente sem `marcar_c5`, produzindo um `NameError` previsível pela leitura. `app/folha/tests/test_os6_botao_do_dia_c5.py:24-35,64`; `app/folha/tests/test_os6_botao_do_dia_c6.py:128`; `app/colaboradores/views.py:1224`. Execução [nao verificado].
3. Ampliar a cobertura dos testes pelos cinco defeitos identificados acima. `app/folha/tests/test_gestao_folha.py:92-185`.

A pista, as fotos, a medida após o pouso e a suíte inteira continuam pendentes [nao verificado]. A cópia não contém metadados Git acessíveis para confirmar o HEAD [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 01:39 · sessao a4b972b7d248 · TROCA-DE-POSTO-SEM-VINCULO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 9 | proximo: devolver a divergencia da emenda ao chat | onde: app/escala/folgas.py:767

## 1. B1 de x_4 — CURADO

As duas saídas normais de `levar_vinculo_para_posto` devolvem texto. As recusas levantam exceção. `app/colaboradores/services/vinculo.py:1238-1294`, `app/colaboradores/services/aviso_posto.py:27-29`.

| Entrada | Tratamento do texto vazio |
|---|---|
| Ficha/Vínculos | `app/colaboradores/views.py:494-499` |
| Gaveta individual e coletiva | `sorted(avisos)` seguido de `if aviso`, em `app/colaboradores/views.py:876` |
| Admissão inicial | Tem gravação e confirmação próprias, sem consumir esse retorno, em `app/colaboradores/views.py:1464-1510` |
| Transferência | `if aviso`, em `app/colaboradores/views.py:1727-1730` |

Nenhum dos consumidores compara o retorno com `None`. O envelope também só emite aviso quando existe mensagem. `app/core/respostas.py:195-206`.

## 2. O teste novo — MORDE [nao verificado]

Por leitura, cai pelo motivo certo ao restaurar o `None`.

- Dora tem escala no Sul e precisa levá-la ao Norte.
- Elis já tem escala no Norte. Tem vínculo, porém nenhum vínculo a levar.
- O `update(nome=dora.nome)` cria o empate real no banco. `app/colaboradores/tests/test_gaveta_do_posto.py:225-235`.

Sem a cura, a ordenação compara texto com `None` no segundo elemento dos pares e produz `TypeError`. `app/colaboradores/services/vinculo.py:1252`, `app/colaboradores/views.py:876`.

Execução do RED nesta árvore [nao verificado].

## 3. Homônimos com dois avisos — FILA 1

As duas frases aparecem, ambas com o mesmo nome. Mesmo quando os textos são diferentes, falta matrícula ou outro identificador que associe cada aviso à pessoa. A tabela possui matrícula, mas os avisos usam somente o nome. `app/colaboradores/views.py:861,876`, `app/templates/colaboradores/partials/painel_posto.html:57`.

É fila. Incidência em produção [nao verificado].

## 4. Emenda da folga à mão — BLOQUEIO 1

A recusa autorizada funciona para as folgas manuais da fotografia do vínculo atual, inclusive nos limites de 31 dias contados da data de início da troca. A guarda antecede as gravações. `app/escala/folgas.py:764-770`.

A exceção desfaz o ato inteiro nas três portas, inclusive a ficha e as pessoas anteriores do lote. `app/colaboradores/views.py:444-457,842-875,1702-1725`.

A frase orienta corrigir lançamento errado no Plano de folgas e preservar a folga verdadeira, aguardando o prazo. `app/escala/folgas.py:769`.

**Divergência comprovada.** Existe uma segunda condição:

```python
(f.data >= inicio and (not novo or not vinculo_cobre_a_data(novo, f.data)))
```

Ela recusa mesmo além de 31 dias. Pode inclusive recusar quando existe vínculo futuro apto, pois `novo` pode ser `None`. `app/escala/folgas.py:767-769`, `app/colaboradores/services/vinculo.py:1260-1267`.

O próprio teste exige a recusa de uma folga em 15/02/2027, a 48 dias do início da troca. `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:212-227`.

A emenda autorizou somente a recusa a 31 dias ou menos. A segunda condição permanece fora desse corte. Além disso, a guarda examina somente folgas do vínculo atual, deixando de examinar aquelas vinculadas exclusivamente aos futuros. `app/escala/folgas.py:765-768`.

**Impacto:** x_4 informa uma pessoa em 561 para os vetos combinados. Para o veto excedente, entre zero e uma pessoa nesse universo. A incidência individualizada [nao verificado].

O aval manda devolver divergência ao chat. O bloqueio é de aderência à borda expressamente aprovada.

## 5. Escopo da última volta — CONFERIDO

Os oito hashes dos arquivos de x_1 coincidem com a cópia. Reverter em memória exclusivamente as linhas de `vinculo.py:1252` e `test_gaveta_do_posto.py:230` reproduz os dois hashes anteriores informados em x_2.

Alterações adicionais fora dos oito arquivos [nao verificado], pois a cópia não contém metadados Git.

## 6. Proibido de x_5

| Proibição literal | Veredito |
|---|---|
| gravar qualquer um dos 71 sem o meu ! | Nenhum tratamento coletivo dos 71 no diff. Gravação em produção [nao verificado]. |
| mexer em dia anterior a troca pelas tres portas | O corte é amanhã e a seleção de células começa nele. `app/colaboradores/services/vinculo.py:1253,1272,1285-1289` |
| juiz novo | Reutiliza o juiz de vigência e a chave de feriado. `app/colaboradores/services/vinculo.py:1243-1247,1279,1286` |
| lista nova | Ausente nos oito arquivos conferidos de x_1. |
| migration | Ausente nos oito arquivos conferidos de x_1. |
| motor | Ausente nos oito arquivos conferidos de x_1. |
| mensagem a colaborador ou ao DP | As frases são respostas ao administrador que executou o ato. `app/colaboradores/views.py:494,876,1730` |

## 7. Testes — lacunas [nao verificado]

As provas cobrem vigências, fotografia, fase, células, atomicidade, competência entregue e navegador. `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:97-267`.

Cinco defeitos candidatos a passar pelas provas lidas:

1. Deduplicar pares idênticos de homônimos, deixando apenas um aviso. `app/colaboradores/views.py:876`.
2. Exibir também o prefixo de nome quando o aviso é vazio. `app/colaboradores/tests/test_gaveta_do_posto.py:231-235`.
3. Recusar somente até 30 dias no lado passado da janela. A prova cobre ontem e +31, mas não −31. `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:212`.
4. Perder o tipo da folga de calendário durante a cópia. A prova compara datas. `app/escala/folgas.py:771-774`, `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:159-160`.
5. Omitir o identificador do vínculo fechado na trilha. A prova confere autor, vínculo anterior e início. `app/colaboradores/services/vinculo.py:1282-1284`, `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:241`.

Sobrevivência efetiva à suíte inteira [nao verificado]. [nao verificado]

## Saldo

Além dos homônimos, permanecem os oito itens herdados de x_4, F2–F9, sem nova alteração nos arquivos conferidos.

- Cisão desnecessária — `app/colaboradores/services/vinculo.py:1246-1267`.
- Recusas técnicas — `app/colaboradores/services/vinculo.py:1249,1292`.
- Ponto dobrado — `app/colaboradores/views.py:818`.
- Geradora fechada em dia editado — `app/ponto/portas/celula.py:330-358`.
- Ordem de travas — `app/colaboradores/services/vinculo.py:216`.
- Trilha incompleta do fechamento — `app/colaboradores/services/vinculo.py:1272,1282-1284`.
- Custo dos recálculos — `app/ponto/portas/celula.py:383-386`.
- Prova retirada de vínculo sem posto — `app/colaboradores/services/aviso_posto.py:7`.

Pista, suíte do comboio e leitura final do opus [nao verificado], sem bloqueio adicional nesta releitura. [nao verificado]

**Ao dono:** mantém-se a recusa fora dos 31 dias, estendendo expressamente a emenda, ou prevalece seu limite literal? `app/escala/folgas.py:767-769`.

PERGUNTAS DE LEI: 1

## 31/12 01:36 · sessao 5f20f0384bd2 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e medir no Chromium | onde: app/core/tests/test_pilula_uma_medida.py:105

Diff entregue na cópia, sem commit. A execução isolada da guarda encontrou 45 violações na BASE e nenhuma após a cura. Seis mutações em memória provocaram falhas na guarda. A certificação permanece com o Code. `app/core/tests/test_pilula_uma_medida.py:40`

## Decisões

| Decisão | Implementação |
|---|---|
| P-1, P-2 | Medida única de 26 px, altura mínima, letra 11, folga lateral 10 e 30 px com ponteiro principal de toque. `app/static/css/hasner-ponto.css:538` |
| P-3 | Especificidade suficiente para os dois submits do Fechamento. `app/templates/ponto/fechamento.html:95`, `:106` |
| P-4 | Retirada da duplicação. As duas cascas carregam o CSS ponto na linha 17. O login carrega somente o CSS UI e não usa as classes examinadas. `app/templates/login.html:8` |
| P-5 | Medidas locais retiradas. Preservadas as exceções de quebra em Contas e setores. `app/templates/core/config/contas_setores.html:19`, `:20`, `:45` |
| P-6 | Uniformes no fim de Atalhos, com o dicionário do serviço acrescido do ícone. `app/colaboradores/views.py:2909`, `app/templates/core/_icone_barra.html:8` |
| P-7 | APK legado e PWA-A permanecem no HTML, com classe condicional. A igualdade com a legenda continua exigida. `app/colaboradores/views.py:2890`, `:2893`, `app/colaboradores/tests/test_situacional_um_montador.py:251` |
| P-8, P-9 | Quebra exterior permitida e classe de ocultação definida no CSS. Compatibilidade visual no navegador [nao verificado]. `app/templates/colaboradores/partials/painel_situacional.html:228`, `app/static/css/hasner-ponto.css:543` |
| P-10 | Retratos O122 recalibrados nos dois lados. Novo defeito de altura mínima de 27 px. `app/escala/tests/test_o122_etapa1_barra_em_tipos.py:203` |
| P-11, P-12 | Guarda de medida, família e peso. Regra central com peso 600 no rótulo e 700 no número. `app/core/tests/test_pilula_uma_medida.py:40`, `app/static/css/hasner-ponto.css:538` |
| P-13 | A BASE já apresentava 12 px no nome e 10 px na empresa. Retirada a família duplicada do botão de linha. `app/templates/chamados/partials/_lista_resumo.html:31`, `:33`, `:66` |
| P-14, P-18 | Botão situacional com SVG e classe de atalho nas três superfícies. `app/templates/colaboradores/partials/botao_painel_situacional.html:3`, `app/colaboradores/views.py:135` |
| P-15 | Estimativa de 1.802 px para os 1.826 disponíveis, incluindo o acréscimo de aproximadamente 18 px das Últimas batidas. Medição real [nao verificado]. |
| P-16 | Seletor de tipo `button, input`, somente com `font-family: inherit`. As declarações posteriores examinadas também usam `inherit`. `app/static/css/hasner-ponto.css:56`, `:322`, `:334`, `:381` |
| P-17, P-19 | Provas das cinco telas, da precedência da classe e da caixa do botão de bater ponto escritas. Execução [nao verificado]. `app/core/tests/test_pilula_uma_medida.py:133`, `:136` |
| P-20 | Cascas próprias relacionadas abaixo. |
| P-21 | `app/docs/LEIS-UI.md` reservado à sessão. |

## Conta de linhas

|  | Acrescentadas | Teto |
|---|---:|---:|
| Produto | 61 | 95 |
| Testes, bruto | 197 | | [nao verificado]
| Testes, descontando 22 substituições exclusivamente de medida, números do retrato e comentários antigos | **175** | 175 | [nao verificado]

Contagem pelo `git diff --numstat` da BASE e pelas 162 linhas do novo arquivo `app/core/tests/test_pilula_uma_medida.py:1`.

Os testes antigos recalibrados foram os retratos O122, seus números de bytes e os comentários da prova do Retrato da Folha. `app/colaboradores/tests/o122_antes/painel_barra_bloco.html:6`, `app/colaboradores/tests/o122_antes/core/_barra_gestao.html:38`, `app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:242`, `app/folha/tests/test_retrato_folha_smoke_chromium.py:84`

## Nove defeitos a plantar

| Defeito | Caso que deve acusar |
|---|---|
| 1. Repetir padding ou peso correto dentro da peça | Guarda, `app/core/tests/test_pilula_uma_medida.py:40` |
| 2. Escrever `min-height:27px` no atalho | O122, `app/escala/tests/test_o122_etapa1_barra_em_tipos.py:203` |
| 3. Voltar à altura fixa de 30 px | Fileira e texto longo, `app/core/tests/test_pilula_uma_medida.py:105`, `:127` |
| 4. Trocar `pointer` por `any-pointer` | Guarda e toque, `app/core/tests/test_pilula_uma_medida.py:66`, `:127` |
| 5. Retirar a especificidade dos submits | Envios do Fechamento, `app/core/tests/test_pilula_uma_medida.py:157` |
| 6. Recolocar Uniformes em Operação | `app/colaboradores/tests/test_uniformes.py:339` |
| 7. Ocultar APK legado mesmo quando positivo | Ciclo 0→1→0, `app/core/tests/test_pilula_uma_medida.py:119` |
| 8. Apagar a herança geral de família | Cinco telas, `app/core/tests/test_pilula_uma_medida.py:136` |
| 9. Voltar a linha da Central para 13 px | Prova de estilo, `app/chamados/tests/test_smoke_central_limpa.py:197` |

## Cascas próprias

- `app/templates/login.html:2`
- `app/templates/core/painel_tv.html:2`
- `app/templates/core/gate_admin_mobile.html:2`
- `app/templates/core/gate_android.html:2`
- `app/templates/core/gate_apk.html:2`
- `app/templates/core/csrf_failure.html:2`
- `app/templates/core/landing.html:2`
- `app/templates/core/onboarding.html:2`
- `app/templates/core/privacidade.html:2`
- `app/templates/tenants/painel.html:2`
- `app/templates/chamados/verificar_pdf.html:2`
- `app/templates/holerite/verificar.html:7`
- `app/templates/holerite/comprovante.html:9`
- `app/templates/holerite/lista_entrega.html:9`

**Pendência de certificação:** Chromium e `django.template` indisponíveis neste ambiente. Medições, fotografias, RED de navegador e quantidade de eventuais exceções de `select` e `textarea` ficam [nao verificado]. A lista da Central já declarava os tamanhos solicitados na BASE, portanto seu RED dimensional anterior não pode ser afirmado. `app/templates/chamados/partials/_lista_resumo.html:33`, `:66`

A suíte não foi executada. O Fechamento exige a leitura final pelo rito de mão única, conforme o brief. [nao verificado]

## 31/12 01:28 · sessao dcbd191fa989 · NUNCA-BATEU-NA-FOLHA · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/folha/retrato_folha.py:513

**Cura escrita na cópia, sem commit.** Conferência estática concluída. RED, mutantes e suíte [nao verificado], conforme o rito solicitado. [nao verificado]

## Entrega N-1 a N-10

| Decisão | Implementação |
|---|---|
| N-1 | `marcar_c5` anota `_c5` em cópias das linhas. `app/folha/retrato_folha.py:513-529` |
| N-2 | Exige dias passados, dono sem ação disponível e cobertura integral pela C5. `app/folha/retrato_folha.py:519-526` |
| N-3 | Uma leitura por carga quando existem candidatas, com empresas e dia recebidos da borda. `app/folha/retrato_folha.py:523-524` |
| N-4 | Frase e endereço retornados por `acao('C5', ...)`. `app/folha/retrato_folha.py:527-528` |
| N-5 | Marca aplicada antes do filtro. Admin passa pelo leitor comum do responsável, LED, pílulas, PDF e Raio-X. `app/folha/views_retrato.py:210`, `app/folha/retrato_folha.py:552` |
| N-6 | Frase abaixo do responsável, com link condicionado a `ver_cadastro`. `app/templates/folha/_gestao_lista.html:41` |
| N-7 | Gaveta reutiliza a função. Os dois rótulos diários recebem a frase nos dias cobertos, com um link C5 no bloco O que destrava. `app/colaboradores/views.py:1224`, `app/folha/retrato_folha.py:1285-1290,1362`, `app/templates/folha/_retrato_o_que_fazer.html:37,46` |
| N-8 | Lavra, vigia, retenção, TXT, oferta do Resolver dia, juiz diário e legenda preservados. `app/folha/management/commands/lavrar_retrato_folha.py:188`, `app/folha/vigia_retido_calado.py:71-91`, `app/colaboradores/services/calendario.py:101`, `app/chamados/services/tarefa_do_dia.py:1317`, `app/folha/retrato_folha.py:1385` |
| N-9 | Import no topo. A C5 importa somente `BytesIO` no escopo do módulo. As referências de retorno à Folha são locais a uma função, portanto não fecham ciclo durante o import. `app/folha/retrato_folha.py:26`, `app/escala/services/cadastro_realidade.py:9,650-652`. Verificação em execução [nao verificado]. |
| N-10 | Templates condicionam a apresentação à presença da marca. Compatibilidade estática com o processo anterior. `app/templates/folha/_gestao_lista.html:41`, `app/templates/folha/_retrato_o_que_fazer.html:37,46`. HTTP 200 [nao verificado]. |

## Teto

Medido por `git diff --numstat` contra `b3ceaa677c88de6fbe2fd4979fe822ad67e1a34d`.

| Categoria | Linhas acrescentadas | Teto |
|---|---:|---:|
| Produto | 41 | 50 |
| Testes | 100 | 100 | [nao verificado]

`git diff --check` sem apontamentos. HEAD conferido na base solicitada.

## Contadores da N-8

| Contador | Efeito |
|---|---|
| Responsável / Depende de | Admin ganha N. Sem ação disponível perde N. `app/folha/retrato_folha.py:1053-1059,1128-1129` |
| Pílulas condicionadas ao responsável | Números do recorte de Falta resolver, Motivo e Dias podem mudar. `app/folha/retrato_folha.py:1099-1137` |
| Lista, paginação e filtro universal | Quantidade de pessoas do recorte por responsável pode mudar. `app/folha/views_gestao.py:103-138`, `app/folha/views_retrato.py:289` |
| Colunas da Folha | Quantidade de pessoas no recorte por responsável. `app/folha/services/gestao_fechamento.py:65-76`, `app/folha/views_gestao.py:184-195` |
| PDF e Raio-X | Contadores de responsável, quantidade de pessoas e grupos do recorte. `app/folha/views_retrato.py:461-474,571-594` |

**Medida fornecida em produção**

18 pessoas sairiam de Sem ação disponível. Uma permaneceria, `col304`, com quatro de quatro dias fora da C5, motivo `furo_espelho`. `x_3_medida.txt:8-29`.

Resultado após pouso [nao verificado]. [nao verificado]

## Oito defeitos a plantar

Todos os testes estão em `app/folha/tests/test_gestao_folha.py:92-185`, com relógio congelado.

| # | Sítio e trecho literal | Troca | Teste que deve cair | [nao verificado]
|---|---|---|---|
| 1 | `retrato_folha.py:552` — `return 'admin'` na condição da marca | `return 'sem_acao_disponivel'` | `test_a_origem_linha_pilula_filtro_gaveta_pdf` |
| 2 | `retrato_folha.py:526` — `passados <= {d.isoformat() for d in cobertura.get(linha['colab'], ())}` | Trocar `<=` por `&` | `test_b_c_fora_da_lista_e_sem_dias` |
| 3 | `retrato_folha.py:521` — `if passados:` | `if True:` | `test_b_c_fora_da_lista_e_sem_dias` |
| 4 | `retrato_folha.py:520` — `d < hoje_iso` | `d <= hoje_iso` | `test_d_e_passados_mais_hoje_so_hoje_e_desligado` |
| 5 | `retrato_folha.py:526` — `if passados <= ...` | Aceitar também `linha['colab'] not in cobertura` por `or` | `test_d_e_passados_mais_hoje_so_hoje_e_desligado` |
| 6 | `retrato_folha.py:524` — `cobertura = cadastro_realidade.colabs_nunca_bateu(empresas, hoje)` | Mover a chamada para dentro do laço de candidatas | `test_f_leitura_unica_por_carga_e_zero_sem_candidatas` |
| 7 | `retrato_folha.py:515` — `linhas = [dict(linha) for linha in linhas]` | `linhas = list(linhas)` | `test_g_h_vigia_e_foto_intactos` |
| 8 | `templates/folha/_gestao_lista.html:41` — `{% if abre_pessoa %}` dentro do bloco C5 | `{% if l.c5 %}` | `test_i_sem_ver_cadastro_frase_sem_endereco` |

Mordida efetiva dos oito mutantes [nao verificado].

**PERGUNTAS DE LEI: 0**

## 31/12 01:23 · sessao 17ee2626e2fb · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: achado | proximo: construir após as duas fatias antecedentes, com RED primeiro | onde: app/templates/ponto/ausencias.html:13

## 1. JÁ FAZ?

A leitura distingue os valores declarados no CSS dos estilos locais que vencem a cascata. As dimensões efetivamente medidas no navegador estão [nao verificado].

| Medida | Painel Situacional | Ausências | Central |
|---|---|---|---|
| (a) Barra | Peça da casa. Quadros com padding 6×10, canto 8, borda `#e2e8f0`. `app/templates/colaboradores/partials/painel_situacional.html:228`, `app/templates/core/_barra_gestao.html:63-68`. | Barra própria, gap 6, margem inferior 8, sem quadros. `app/templates/ponto/ausencias.html:20-27,49-69`. | Cópia dos quadros da casa, mesmas medidas. `app/templates/chamados/painel_gestao.html:41-53,94-142`. |
| (b) Pílula | 30 px, letra 11, peso 600, lateral 12, gap 6. Atalho com padding próprio 5×10. `app/static/css/hasner-ponto.css:535`, `app/templates/core/_barra_gestao.html:68`. | Letra 11, peso 600, padding 4×12, borda 2, canto 999, altura automática. `app/templates/ponto/ausencias.html:20-27`. | Pílula de 30 px da casa, mas gap local 5 vence o 6. `app/templates/chamados/painel_gestao.html:49-128`, `app/static/css/hasner-ponto.css:535`. |
| (c) Campo | Já atende integralmente. `app/templates/colaboradores/partials/painel_situacional.html:233-251`. | Letra correta, padding menor e borda diferente. `app/templates/ponto/ausencias.html:74-100`. | Letra correta, padding maior, canto e borda diferentes. `app/templates/chamados/painel_gestao.html:147-205`. |
| (d) Tabela | Letra 12, padding vertical 8 no corpo, altura variável. `app/templates/colaboradores/partials/painel_situacional.html:285-297`, `app/templates/colaboradores/partials/_ps_linha.html:5-20`. | `.hx-table`, letra 11, altura declarada 28. Cabeçalho sobrescrito, conforme abaixo. `app/templates/ponto/ausencias.html:13,131`. | Resumo em grid; lista detalhada usa `.hx-table` com medidas locais. `app/templates/chamados/painel_gestao.html:263`, `app/templates/chamados/partials/_lista_resumo.html:30-46`, `app/templates/chamados/partials/_lista_chamados.html:15-27,45-69`. |
| (e) Título | Falta na página inicial da equipe. `app/templates/core/dashboard2.html:94-102`. | `span`, 14 px, peso 700, `#0f172a`. `app/templates/ponto/ausencias.html:39`. | `h1`, efetivamente 18 px, peso 600, margem inferior 4. `app/templates/chamados/painel_gestao.html:13`, `app/static/css/hasner-ponto.css:296`. |
| (f) Azul | Pílulas seguem a barra; abas usam azul próprio e paginação também. `app/templates/core/_barra_gestao.html:68`, `app/templates/colaboradores/partials/painel_situacional.html:255-261`. | Lançar, Aprovar lote e Filtrar recebem `--hp-blue`. `app/templates/ponto/ausencias.html:45,95,120`, `app/static/css/hasner-ponto.css:368-382`. | Nova recebe `--hp-blue`, links genéricos também. `app/templates/chamados/painel_gestao.html:15`, `app/static/css/hasner-ponto.css:302,368-382`. |

O azul canônico é `#0078d4`. O título canônico usa `--hp-text`, que vale `#1a1a2e`. `app/static/css/hasner-ponto.css:18,35,296,302`.

**Cabeçalho de Ausências — achado da observação 1.**

| Propriedade | Regra `.hx-table` | Ausências |
|---|---|---|
| Fundo | `#f4f7fc` | `#fff` |
| Camada | 2 | 5 |
| Sombra inferior | Sem declaração própria | `0 1px 0 #e2e8f0` |
| Letra | 10, peso 700, maiúsculas | Herda da classe |
| Altura declarada | 28 px | Herda da classe |
| Hover | `#eaf0fb` | O seletor global com `:hover` ainda vence |

Fontes: `app/static/css/hasner-ponto.css:418-456`, `app/templates/ponto/ausencias.html:13`.

O Situacional deve receber a aparência declarada pela classe. O aval preserva expressamente a tabela de Ausências, incluindo seu tratamento local (x_1_aval.txt:9,12).

A fatia 1 ainda deverá fornecer a medida de 26 px e a família herdada. Sua implementação nesta cópia está [nao verificado].

## 2. QUEM MAIS LÊ

### CSS

Proponho duas classes novas, `.hx-campo-filtro` e `.hx-table-modelo`, compartilhando nesta última as declarações visuais necessárias de `.hx-table`. Manter os seletores de ordenação e paginação vinculados à classe existente. `app/static/css/hasner-ponto.css:306-339,418-456`, `app/static/js/hasner-table.js:359-366`.

Modificar os seletores globais de `input` e `select` alcançaria formulários fora das três telas. O título e o azul já têm regra central, portanto dispensam alteração de sua declaração. `app/static/css/hasner-ponto.css:296,302,306-339,368-382`.

**Censo de `.hx-table`**, caminhos relativos a `app/templates/`:

| Diretório | Arquivos e linhas |
|---|---|
| `chamados/partials/` | `tabela_chamados.html:5`, `_he_da_central.html:4`, `_lista_chamados.html:15` |
| `core/` | `log_auditoria.html:42`, `dashboard_supervisor.html:37,59,81,107` |
| `core/config/` | `contas_setores.html:8-12,36-39`, `_contas_setores_atividades.html:14`, `parametros.html:26`, `saude.html:25`, `feriados.html:32`, `sindicatos.html:11`, `carga_semanal.html:12`, `aplicacoes.html:75` |
| `ferias/` | `agendar_lote.html:32`, `cancelar_admin_massa.html:35`, `solicitacoes.html:7`, `saldo.html:54`, `_secao_colab.html:112` |
| `relatorios/` | `ferias_vencendo.html:28`, `inconsistencias.html:24`, `horas_mes.html:46`, `atestados_lote.html:58`, `ranking_furos.html:52`, `absenteismo.html:24`, `beneficios_consolidado.html:47`, `extrato_parcial.html:47`, `atestados.html:26`, `afastados.html:22` |
| `ponto/` | `fechamento.html:259`, `ausencias.html:131`, `flip_fila.html:7`, `motivos_retratacao.html:17`, `importar_aej.html:35`, `historico_atestados.html:32`, `batidas_offline_pendentes.html:39`, `gestao_he_periodo_previa.html:42`, `turnos_abertos.html:66`, `tipos_ausencia.html:29`, `fila_justificativas.html:86` |
| `colaboradores/` | `pracas.html:15`, `beneficios_colaborador.html:16`, `linhas_transporte.html:45`, `empresas.html:15`, `conta_bancaria_historico.html:16`, `gestao_usuarios.html:14`, `fila_solicitacoes_beneficio.html:39`, `configuracao_va.html:45`, `editar.html:185`, `vincular.html:52` |
| `colaboradores/partials/` | `_postos_tabela.html:2`, `_lista_tabela.html:2` |
| `colaboradores/uniformes/` | `_gaveta.html:8`, `_pecas.html:16`, `lista.html:15` |
| `folha/` | `_rescisao_lista.html:4`, `historico_exportacoes.html:7`, `_rescisao_emissoes.html:3`, `rubricas_quadro.html:35,68`, `_gestao_lista.html:22`, `_retrato_lista.html:23`, `integracoes_lista.html:15`, `_rescisao_posicao.html:46`, `_gestao_colunas.html:62`, `_gestao_txts.html:4` |
| `holerite/` | `confirmacao.html:20`, `lista_dp.html:46` |

Testes que nomeiam a classe: [nao verificado]

- `app/chamados/tests/test_atalho_he_na_central.py:629`.
- `app/folha/tests/test_smoke_gestao_folha.py:1160-1172`.

Todos esses consumidores podem receber mudanças indevidas se forem alterados os valores da classe existente. As sobrescritas efetivas de cada consumidor estão [nao verificado].

### Peça `_barra_gestao.html`

Includes encontrados, caminhos relativos a `app/templates/`:

- `chamados/resolver.html:34-35`.
- `colaboradores/partials/_vinculo_barra.html:2`.
- `colaboradores/partials/painel_situacional.html:228`.
- `colaboradores/uniformes/lista.html:6`.
- `core/config/_contas_setores_contas.html:37`.
- `core/config/contas_setores.html:47`.
- `core/painel_campo.html:16`.
- `escala/tipos_lista.html:20`.
- `folha/_gestao_barra.html:10`.
- `folha/_retrato_barra.html:121`.
- `holerite/_barra_holerite.html:7`.

Referências diretas à peça nos testes: [nao verificado]

- `app/chamados/tests/test_e3_r3_c6_sem_banco.py:425`.
- `app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:3,85,510-512`.
- `app/colaboradores/tests/test_uniformes.py:319-320`.
- `app/escala/tests/test_o122_etapa1_barra_em_tipos.py:6`.
- `app/folha/tests/test_retrato_folha_duas_cascas.py:9,26`.
- `app/folha/tests/test_retrato_folha_quadros.py:1106`.
- `app/folha/tests/test_smoke_gestao_folha.py:1144`.
- `app/holerite/tests/test_selo_barra_drawer.py:315,374,386,396`.

## 3. A BARRA COM LINK

A peça percorre os quadros e itens recebidos. A pílula comum sai como `span`, com `hx-stat hx-stat-fx`, classe adicional opcional, `active` conforme seleção, atributos do montador, `title` e navegação por `onclick` quando há endereço. O número sai em `<b>`, peso 700. `app/templates/core/_barra_gestao.html:63-68`.

O ramo `resolver_controles` pode emitir `button type="button"` com `data-navegar-lista`, número, texto do número e os estados de espera. Atalhos já admitem link ou botão. `app/templates/core/_barra_gestao.html:12-56,68`.

| Cor | Fundo | Borda | Texto |
|---|---|---|---|
| Cinza | `#f8fafc` | `#e2e8f0` | `#475569` |
| Amarelo | `#fffbeb` | `#fde68a` | `#92400e` |
| Verde | `#f0fdf4` | `#bbf7d0` | `#166534` | [nao verificado]
| Vermelho | `#fef2f2` | `#fecaca` | `#b91c1c` |
| Azul | `#eff6ff` | `#bfdbfe` | `#1e40af` |

Fonte da paleta: `app/templates/core/_barra_gestao.html:68`.

**Menor alteração proposta:** aceitar `it.pilula_link` quando houver `it.href`. Acrescentar um ramo com `<a href="…">` completo, preservando atributos, classes, seleção, ícone, rótulo, número e estilo da pílula. O ramo existente fica literalmente como está quando a opção falta. A própria peça documenta a importância das tags completas. `app/templates/core/_barra_gestao.html:42-49,68`.

### O122

`app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py` tem várias provas distintas:

- Linhas 216-223, presença de 9 pílulas e 5 atalhos na fixture.
- Linhas 225-259, caracterização histórica dos bytes brutos e sem espaços entre tags.
- Linhas 262-289, comparação canônica do DOM.
- Linhas 382-402, presença de 10 pílulas e 6 atalhos na rota real desta base.
- Linhas 152-175,404-441, comparação no Chromium de geometria e 15 propriedades de estilo, além da tag.
- Linhas 444-535, contextos Holerite e exaustivo, com igualdade exata do HTML renderizado.
- Linhas 547-633, ramos adicionais de atributos, ícones e botões.

A opção nova ficará fora dos contextos atuais. O teste precisa exercitar explicitamente o link opt-in. O O122 também não guarda `font-family`, gap, line-height ou valores absolutos de CSS quando ambos os lados recebem a mesma folha modificada. `app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:152-175,509-535`.

## 4. AUSÊNCIAS

A rota é `/ponto/ausencias/`. O universo comum contém mês, ano, datas válidas `de/ate`, registro normalizado, colaborador e tipo quando presentes. `app/ponto/urls.py:54`, `app/ponto/views.py:2222-2265,2379`.

Na tabela abaixo, `Q` representa `q_universo`, `E` o efeito válido escolhido e `S` o status válido escolhido.

| Contador | Endereço relativo | Número | Cor atual | Cor da casa pelo aval | Onde |
|---|---|---|---|---|---|
| Todos | `?Q[&efeito=E]` | `count_total` | Cinza `#f1f5f9` | Cinza | `app/templates/ponto/ausencias.html:50-52` |
| Pendente | `?Q&status=pendente[&efeito=E]` | `count_pendente` | Amarelo `#fef3c7` | Amarelo | `app/templates/ponto/ausencias.html:54-56` |
| Aprovada | `?Q&status=aprovada[&efeito=E]` | `count_aprovada` | Verde `#dcfce7` | Verde | `app/templates/ponto/ausencias.html:58-60` |
| Rejeitada | `?Q&status=rejeitada[&efeito=E]` | `count_rejeitada` | Vermelho `#fee2e2` | Vermelho | `app/templates/ponto/ausencias.html:62-64` |
| Abona | `?Q&efeito=abona[&status=S]` | `cnt.abona` | Verde `#dcfce7` | Verde | `app/templates/ponto/ausencias.html:67` |
| Desconta | `?Q&efeito=desconta[&status=S]` | `cnt.desconta` | Vermelho `#fee2e2` | Vermelho | `app/templates/ponto/ausencias.html:68` |
| Suprime | `?Q&efeito=suprime[&status=S]` | `cnt.suprime` | Cinza `#f1f5f9` | Cinza | `app/templates/ponto/ausencias.html:69` |

Cores atuais e seleção: `app/templates/ponto/ausencias.html:20-27`. Cores de destino: `app/templates/core/_barra_gestao.html:68`, x_1_aval.txt:12.

Os quatro contadores de Status são calculados sobre o recorte por Efeito. Os três de Efeito são calculados sobre o recorte por Status. A lista aplica ambos. Status e efeito desconhecidos são descartados antes dessa composição. `app/ponto/views.py:2271-2330,2375-2379`.

Todos fica ativo quando não existe status escolhido. Os demais ficam ativos pela igualdade da chave correspondente. O clique repetido em Efeito mantém sua seleção. `app/templates/ponto/ausencias.html:50-69`.

Os valores numéricos de produção estão [nao verificado].

### Teclado e navegação

Os sete elementos atuais são âncoras reais, com `href`, sem navegação JavaScript necessária. A mesma semântica permite Tab, Enter, menu de contexto e abertura em outra aba. `app/templates/ponto/ausencias.html:50-69`. Comprovação no navegador [nao verificado].

### Campos e título

| Campo | Letra | Padding | Canto | Borda |
|---|---:|---|---:|---|
| De, Até, Registro | 12 | 3×6 | 6 | `#e2e8f0` |
| Colaborador, Tipo | 12 | 3×6 | 6 | `#e2e8f0` |
| Busca local | 12 | 3×10 | 999 | `#e2e8f0` |

Fontes: `app/templates/ponto/ausencias.html:74-94,97-100`.

O título atual é `span` com texto Ausências. O mês aparece separadamente em `strong`, letra 13 e azul. Proposta de trocar somente o elemento do título por `h1`, preservando o mês. `app/templates/ponto/ausencias.html:39-41`, `app/static/css/hasner-ponto.css:296`.

### Testes que localizam os contadores [nao verificado]

`app/core/tests/test_smoke_clique_ausencia_efeito.py`:

| Linha | Localizador |
|---|---|
| 48 | `.chip-efeito strong`, três números em ordem |
| 49 | `.status-card.aprovada:not(.chip-efeito) strong`, número de Aprovada |
| 50 | `.chip-efeito.ativo`, lê primeira palavra do texto |
| 213-214 | Asserções dos números e efeito ativo |
| 222-224 | Asserções após retirada de linha pelo filtro |
| 251-256 | Formulário preserva Status e Efeito |

Localizadores novos devem ler os links da barra, o `<b>` e `.active`. As asserções existentes permanecem. `app/templates/core/_barra_gestao.html:68`.

`app/ponto/tests/test_ausencia_efeito_pelo_estado.py`:

| Linha | Leitura do contador |
|---|---|
| 57-58 | Parser exige tag `a`, classe `status-card` e captura `href` |
| 70-79 | Captura primeira palavra do texto e último inteiro |
| 114-125 | Faz GET no próprio endereço extraído |
| 150,185-186 | Localiza Abona e demais efeitos pelo rótulo |
| 191-201,208-209 | Confere número, endereço e lista, inclusive zero |
| 339-347 | Sete links e datas preservadas |
| 354-366 | Registro e descarte de data inválida |
| 385-424 | Combinação de Status e Efeito, partições e filtro inválido |
| 432-449 | 24 requisições, cada uma conferindo os sete links |
| 477-483 | Catálogo, chips e coluna |

Basta adaptar a identificação do elemento na linha 57. O parser já acumula texto dos descendentes. `app/ponto/tests/test_ausencia_efeito_pelo_estado.py:57-79`.

Outro resultado encontrado foi o stub `chipAtivo`, sem seletor de contador, em `app/core/tests/test_smoke_chromium_interceptacao.py:29,212`. Outros localizadores específicos dos sete contadores [nao verificado].

## 5. PAINEL SITUACIONAL

A tabela principal sequer tem classe atualmente. Tem `border-collapse:collapse`, largura 100%, letra 12, cabeçalho `#f1f5f9`, texto `#475569`, peso 600 e padding 5×10. Cada célula do corpo escreve padding 8×10. `app/templates/colaboradores/partials/painel_situacional.html:285-299`, `app/templates/colaboradores/partials/_ps_linha.html:5-20`.

Os ícones de GPS chegam a 20 px. A altura da linha atual varia com o conteúdo. `app/templates/colaboradores/partials/_ps_linha.html:15-18`. Altura real [nao verificado].

A classe `.hx-table-modelo` deve entrar na tabela principal e compartilhar letra, altura, padding e aparência do cabeçalho. Retirar as medidas inline correspondentes das dez colunas e das respectivas células. Preservar os seletores `data-key`, alinhamentos, cores dos estados e a classe `ps-row`. `app/templates/colaboradores/partials/painel_situacional.html:285-302`, `app/templates/colaboradores/partials/_ps_linha.html:1-20`.

A classe `.hx-table` acionaria código genérico de inicialização, ordenação e potencial paginação. Os cabeçalhos do Situacional devem ficar sem os seletores de cursor e hover de ordenação. `app/static/js/hasner-table.js:54,199-215,359-366`, `app/static/css/hasner-ponto.css:440-456`.

### Paginação

A função já:

- Mede a primeira `tr.ps-row`, o cabeçalho, a altura disponível e o deslocamento da tabela.
- Divide o espaço disponível pela altura medida da linha, arredondando para baixo e respeitando mínimo de cinco pessoas.

`app/templates/colaboradores/partials/painel_situacional.html:78-92`.

O paginador utiliza essa quantidade para calcular o intervalo `1-N de total`. Durante a carga, distingue ainda o universo do servidor. Ao receber novos lotes, reaplica filtros preservando a página. `app/templates/colaboradores/partials/painel_situacional.html:114-155`.

Portanto, basta a altura nova passar a vencer. O número exato de pessoas que caberá a 1920 e 1366 está [nao verificado].

A carga inicial e os lotes usam `_ps_linha.html`, respectivamente em `app/templates/colaboradores/partials/painel_situacional.html:302` e `app/templates/colaboradores/partials/_ps_lote.html:11`.

### Gavetas

| Hospedeiro | Include |
|---|---|
| Central | `app/templates/chamados/painel_gestao.html:111` |
| Vínculos | `app/templates/colaboradores/vincular.html:25` |
| Painel Operacional | `app/templates/core/painel_operacional.html:139` |

Os três incluem `botao_painel_situacional.html`, cuja janela busca a rota do mesmo fragmento. `app/templates/colaboradores/partials/botao_painel_situacional.html:2,23-32`, `app/colaboradores/urls.py:91`, `app/colaboradores/views.py:3054`.

### Título e rolagem

Inserir `h1` com Painel Situacional dentro de `#painel-aninhado`, imediatamente antes de `#painel-aninhado-corpo`. Esse ponto está dentro do ramo staff. `app/templates/core/dashboard2.html:76,94-102`.

O grid conserva `height:calc(100vh - 66px)`. O cabeçalho ocupa espaço dentro do card flexível e o corpo mantém `flex:1;overflow-y:auto`. Essa estrutura evita adicionar altura externa ao grid. A prova de ausência de nova rolagem está [nao verificado]. `app/templates/core/dashboard2.html:94-102`.

O colaborador tem template próprio e a gaveta recebe diretamente o fragmento. Assim, nenhum deles recebe o novo título. `app/core/views.py:281-282`, `app/colaboradores/views.py:3054`.

## 6. CENTRAL

| Filtro | Hoje | Item (c) |
|---|---|---|
| Busca `q` | 12, 6×12, canto 8, `#e2e8f0` | 12, 5×10, canto 6, `#cbd5e1` |
| Urgência | 12, 6×10, canto 8, `#e2e8f0` | 12, 5×8, canto 6, `#cbd5e1` |
| Empresa | 12, 6×10, canto 8, `#e2e8f0` | Idem |
| Praça | 12, 6×10, canto 8, `#e2e8f0` | Idem |

Fontes: `app/templates/chamados/painel_gestao.html:147-153,176-182,189-205`, `app/templates/colaboradores/partials/painel_situacional.html:233-251`.

Os campos ocultos conservam estado, e os controles de ação e colunas ficam como estão. `app/templates/chamados/painel_gestao.html:154-175,209-255`.

O título já recebe o `h1` canônico. A classe `.hx-title` tem declaração em `hasner-ui.css`, que essa casca não carrega. `app/templates/chamados/painel_gestao.html:13`, `app/templates/base.html:17`, `app/static/css/hasner-ui.css:1386`.

## 7. AS DUAS CASCAS

| Tela | Casca | Prova |
|---|---|---|
| Painel na inicial | `base.html` | `app/templates/core/dashboard2.html:1` |
| Ausências | `base.html` | `app/templates/ponto/ausencias.html:1` |
| Central | `base.html` | `app/templates/chamados/painel_gestao.html:1` |
| Painel em gaveta | Fragmento, na casca do hospedeiro | `app/colaboradores/views.py:3054` |

Vincular e Painel Operacional também estendem `base.html`. `app/templates/colaboradores/vincular.html:1`, `app/templates/core/painel_operacional.html:1`.

As duas cascas carregam `hasner-ponto.css` na linha 17. Ambas carregam o JS de tabela. `app/templates/base.html:84`, `app/templates/base_app.html:78`.

A prova pelo grafo de includes atende ao rito de front, combinada com a ausência de mudanças nos consumidores antigos da peça. Execução da prova [nao verificado]. `.claude/skills/front-ui/SKILL.md:15-17`.

## 8. A TRAVA

A última lei da cópia é **L11**, sobre a medida única dos ícones de estado do espelho. `

[truncado em 20000 de 30502 caracteres]

## 31/12 01:20 · sessao 6652cac8c790 · - · - · origem=Ronald (tmux)

**Item 2.** Censo da barra e dos leitores de `.hx-table` enviado ao agente principal. A proposta é `.hx-campo-filtro` e `.hx-table-modelo`, compartilhando as propriedades visuais da tabela e mantendo as regras interativas no seletor existente. O `h1` e `--hp-blue` já existem, enquanto `.hx-title` tem medidas próprias em `app/static/css/hasner-ui.css:1386`. Referências principais em `app/static/css/hasner-ponto.css:296-335,368-385,418-455`.

**Item 10.** A sobreposição identificada da CENTRAL-DE-ACAO-LISTA-F5 está em `app/templates/chamados/painel_gestao.html`, conforme `app/docs/CORTES.md:3832-3835,3986-3993`. VINCULAR-UI usa a barra e a janela compartilhada, conforme `app/docs/CORTES.md:4105-4114` e `app/templates/colaboradores/vincular.html:24-33`. A fatia 1 lista quatro arquivos de produto em comum, o teste O122 e futura alteração em LEIS-UI.md no anexo x_4. Diffs concorrentes e cortes posteriores ao fim desta cópia [nao verificado].

**Item 11.** Os 23 destinos do menu estão em `app/templates/base.html:129-199,220-223,238-251,268-269`. O registro das outras 20 telas, com as diferenças verificáveis e referências individuais, foi enviado ao agente principal. A rota de Holerites renderiza `app/templates/holerite/matriz_dp.html`, conforme `app/holerite/views.py:96`. Medidas computadas em navegador [nao verificado].

Nenhum arquivo alterado.

## 31/12 01:18 · sessao d95442597147 · - · - · origem=Ronald (tmux)

**Painel Situacional**

- Barra compartilhada incluída em `app/templates/colaboradores/partials/painel_situacional.html:228`. As listas de período, empresa e praça já atendem integralmente ao item (c), assim como a busca com folga lateral de 10 px. `app/templates/colaboradores/partials/painel_situacional.html:233,238,244,250-251`.
- Tabela sem classe, fonte 12 px, bordas colapsadas, cabeçalho cinza `#f1f5f9`, texto `#475569`, peso 600 e padding 5×10. Corpo com padding 8×10, ícones GPS de até 20 px e sem altura fixa. Altura real [nao verificado]. `app/templates/colaboradores/partials/painel_situacional.html:285-299`, `app/templates/colaboradores/partials/_ps_linha.html:5-20`.
- Proposta de classe `.hx-table-situacional` para compartilhar as medidas visuais da `.hx-table`, excluindo os seletores de cursor e realce interativo dos cabeçalhos. Remover medidas inline dos `td` e `th`, mantendo alinhamentos, cores e eventos particulares. `app/static/css/hasner-ponto.css:418-461`.
- `.hx-table` dispararia a inicialização genérica no carregamento. `app/static/js/hasner-table.js:359-367`.
- A paginação existente mede primeira linha, cabeçalho, `clientHeight` e posição da tabela, divide o espaço pela altura da linha e arredonda para baixo, com mínimo de cinco. O rótulo acompanha os índices e informa o total disponível, incluindo o universo do servidor durante a chegada dos lotes. `app/templates/colaboradores/partials/painel_situacional.html:78-92,125-155`.
- A tabela reaparece nos lotes pelo mesmo partial `_ps_linha.html`, com reaplicação do filtro e conservação da página. `app/templates/colaboradores/partials/painel_situacional.html:114-123,302`, `app/templates/colaboradores/partials/_ps_lote.html:11`.
- Central, Vincular e Painel Operacional incluem o mesmo botão/modal, cujo corpo busca a mesma rota do Painel. `app/templates/chamados/painel_gestao.html:111`, `app/templates/colaboradores/vincular.html:25`, `app/templates/core/painel_operacional.html:139`, `app/templates/colaboradores/partials/botao_painel_situacional.html:23-32`, `app/colaboradores/views.py:3054`.
- O `h1` cabe dentro de `#painel-aninhado`, antes de `#painel-aninhado-corpo`, no ramo staff. O grid mantém sua altura e o título consome espaço interno do corpo flexível, medido pelo paginador. A gaveta carrega apenas o partial, e o colaborador tem template próprio. Ausência efetiva de rolagem nova [nao verificado]. `app/templates/core/dashboard2.html:76,94-106`, `app/core/views.py:281-282`.
- Preservar literalmente `class="ps-row"` exigida pelos testes de lote, usando a classe nova na tabela. `app/colaboradores/tests/test_selo_lotes_x_paginador.py:79-103`.

**Central**

- `h1.hx-title` recebe efetivamente a regra geral de 18 px, peso 600 e margem inferior 4 px. A classe `.hx-title` está em outro CSS, que esta casca não carrega. `app/templates/chamados/painel_gestao.html:13`, `app/static/css/hasner-ponto.css:7,35,296`, `app/static/css/hasner-ui.css:1386`, `app/templates/base.html:17`.
- Busca `q` com 12 px, 6×12, canto 8, borda `#e2e8f0`. Urgência, empresa e praça com 12 px, 6×10, canto 8 e mesma borda. Todos requerem correção de folga, canto e borda. `app/templates/chamados/painel_gestao.html:147-153,176-182,189-195,199-205`.
- Os filtros hidden conservam estado e os demais botões da toolbar são controles de ação. `app/templates/chamados/painel_gestao.html:154-175,209-255`.
- Barra com quadros copiados de padding 6×10, canto 8 e gap 5. Pílulas recebem `.hx-stat` de 30 px/11 px/600 e padding horizontal 12, com gap 5 particular. `app/templates/chamados/painel_gestao.html:41-53,94-110,104-105,122-142`, `app/static/css/hasner-ponto.css:535`.
- Resumo por pessoa é grid, com nome 12 e empresa 10 nesta cópia. A lista detalhada é `.hx-table`, porém sobrescreve o cabeçalho com 11 px, peso 600, cor `#64748b` e padding 4×8, salvo Msgs 5×10. Altura real [nao verificado]. Ambas ficam fora dessa intervenção conforme aval (4). `app/templates/chamados/partials/_lista_resumo.html:30-46,66`, `app/templates/chamados/partials/_lista_chamados.html:15-27,45-69`, `app/templates/chamados/painel_gestao.html:263`.
- Azul principal `+ Nova` usa `--hp-blue`, `#0078d4`. Links genéricos seguem a regra `a` da folha. `app/templates/chamados/painel_gestao.html:15`, `app/static/css/hasner-ponto.css:18,302,368-382`.

**Cascas**

As três telas têm `base.html`, pelas declarações explícitas em `app/templates/core/dashboard2.html:1`, `app/templates/ponto/ausencias.html:1` e `app/templates/chamados/painel_gestao.html:1`. Os demais hospedeiros da gaveta também estendem `base.html` nas linhas 1 de `app/templates/core/painel_operacional.html` e `app/templates/colaboradores/vincular.html`. A rota do Painel retorna fragmento independente. `app/colaboradores/views.py:3054`.

Ambas as cascas carregam o CSS comum na linha 17 e o JS de tabela em `app/templates/base.html:84`, `app/templates/base_app.html:78`. A escolha dinâmica pelo `base_tpl` existe em `app/core/context_processors.py:216`, porém essas telas não a usam. Prova de navegador nas duas cascas [nao verificado].

## 31/12 01:18 · sessao b5e2fe1bcf72 · - · - · origem=Ronald (tmux)

**Ausências** — os sete contadores permanecem links reais, com universo e filtros cumulativos já calculados em `app/ponto/views.py:2250–2265,2280–2330`. A alteração proposta usa os mesmos números, destinos e condições de seleção em dois quadros da peça compartilhada. `app/templates/ponto/ausencias.html:50–69`.

**Peça compartilhada** — acrescentar opção booleana `pilula_link` condicionada a `href`, com elemento `<a>` completo, preservando o HTML emitido pelos ramos existentes. `app/templates/core/_barra_gestao.html:42–49,68`.

**Achado de CSS** — o cabeçalho de Ausências tem fundo branco e `z-index:5`, definidos pelo estilo local, que vence o fundo `#f4f7fc` e `z-index:2` da classe comum. O hover global ainda é mais específico. `app/templates/ponto/ausencias.html:13`, `app/static/css/hasner-ponto.css:440–456`.

**Testes afetados** — localizadores dos três números de efeito, número aprovado e efeito ativo em `app/core/tests/test_smoke_clique_ausencia_efeito.py:48–50`; identificação das âncoras pelo parser em `app/ponto/tests/test_ausencia_efeito_pelo_estado.py:57–79`. As asserções de contagem e identidade do universo permanecem pertinentes. `app/ponto/tests/test_ausencia_efeito_pelo_estado.py:432–449`.

**O122** — igualdade exata nos contextos Holerite e exaustivo, mais caracterização histórica dos bytes e comparação de estilo computado no Painel. A opção de link exige caso positivo próprio, pois os contextos existentes não a exercitam. `app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:225–289,404–441,475–535`.

Estimativa de 23–28 linhas de produto em Ausências, 4–8 na opção da peça e cinco alterações de localizador nos testes existentes [nao verificado]. Medidas reais do navegador e dados de produção [nao verificado]. [nao verificado]

Relatório detalhado, incluindo referências individuais dos sete contadores e dos testes, enviado à sessão principal. [nao verificado]

## 31/12 01:17 · sessao e86b8ef7d3bf · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: registrar saldo e seguir os portoes do PRONTO | onde: app/chamados/services/painel.py:235

## 1. MESMA CLASSE? Sim.

- **x_1, B1:** “O resultado combina o verbo anterior, por exemplo Validar, com o estado novo, Resolvido.” A divergência acontecia dentro do cartão. `app/chamados/services/painel.py:506-513` (versão anterior).
- **x_2, B1:** “A resposta entrega a contagem anterior na pílula e a lista posterior.” A divergência acontece entre o placar e os cartões. `app/chamados/services/painel.py:235-236,474-491,530-540`.

A classe é a inconsistência temporal entre leituras. Dispara o LAÇO por classe, mesmo com a redução de três bloqueios para um. `CLAUDE.md:222-225`.

## 2. O ACHADO É VERDADE? Sim.

| Instante | O que acontece | Código |
|---|---|---|
| T1 | A partição contabiliza o chamado em Decidir. | `painel.py:235-237`, `verbos.py:44-62` |
| T2 | Outro gestor encerra o chamado pela conversa, com autorização. | `views.py:1107-1110`, `fio.py:1269-1300` |
| T3 | A consulta dos cartões exclui o chamado encerrado, pois exige estado de cobrança. | `painel.py:332,474-475` |
| T4 | A resposta conserva a contagem de T1 e entrega a lista de T3. | `painel.py:530-540` |

Se era o único chamado, a pílula mostra **Decidir 1** e a lista mostra **Nenhum chamado nos filtros atuais**. `app/templates/chamados/painel_gestao.html:94-96,391-393`, `app/templates/chamados/partials/_lista_resumo.html:7,103`.

No histórico, o mesmo encerramento aparece corretamente como Registro, com estado Resolvido. `app/chamados/services/painel.py:318-319,478,520-525`.

Ocorrência efetiva dessa corrida em produção [nao verificado].

## 3. É REGRESSÃO DESTA PEÇA? Não.

| Comparação | Código no ar, x_5 | Código da peça |
|---|---|---|
| Partição | `painel.py:235` | `painel.py:235` |
| Consulta dos grupos | `painel.py:474`, quatro colunas | `painel.py:474-475`, sete colunas |
| Tratamento de nascimento concorrente | Entrava como Registro | Aguarda a próxima leitura, `painel.py:476-477` |

O intervalo lógico entre partição e agrupamento **foi mantido**. A volta eliminou a terceira leitura que buscava os detalhes separadamente e passou a usar os mesmos dados para contador individual e expandido. `x_3_diff.patch`, trecho de `painel.py:471-526`. [nao verificado]

A duração do intervalo em milissegundos [nao verificado].

A lista detalhada também lê a partição antes de contar e materializar os chamados. Conserva, inclusive, a possibilidade de combinar o verbo anterior com o estado posteriormente lido. `app/chamados/services/painel.py:235,359-380,399-400`.

## 4. O QUE A PESSOA VÊ E POR QUANTO TEMPO?

**A pílula pode se corrigir sozinha.** O navegador consulta o placar a cada 120 segundos, quando a aba está visível, e aceita as contagens de uma leitura mais recente. `app/templates/chamados/painel_gestao.html:332-363,376-382`.

- Com filtro que exige recálculo, a correção pode chegar no próximo ciclo de **120 segundos**. `app/chamados/views.py:993-1016`.
- Sem esses filtros, pode depender também da lavra periódica de **300 segundos**. A espera nominal é de até 420 segundos, desconsiderando atrasos de execução ou comunicação. `app/config/crons.py:436-437`, `app/chamados/views.py:995-1004`.

A lista é refeita por uma solicitação própria. No cenário específico do encerramento, ela já está correta. `app/templates/chamados/painel_gestao.html:430-445`.

Nenhum número errado é gravado pela montagem dessa resposta. A inconsistência fica no contexto renderizado. `app/chamados/services/painel.py:530-545`.

## 5. PELO PRINCÍPIO, SEGURA?

| Critério de `CLAUDE.md:166-170` | Veredito |
|---|---|
| Grava dinheiro errado | **Não.** A alteração monta dados de apresentação. `painel.py:474-545` |
| Mexe em competência exportada | **Não.** O caminho examinado é de consulta. `painel.py:474-545` |
| Corrompe ou mistura dado em silêncio | **Não.** Há uma contagem temporalmente defasada na tela. Contador individual, titular e detalhes provêm da mesma consulta. `painel.py:474-526` |
| Não tem volta | **Não.** Nova leitura atualiza a indicação. `painel_gestao.html:332-363,430-445` |
| Regressão criada pela volta | **Não.** As duas consultas já existiam em x_5. `painel.py:235,474` |
| Bug provado no caminho da fatia | **Prova insuficiente.** Existe escritor em porta de produção (`fio.py:1297-1300`), mas o teste apresentado injeta diretamente um UPDATE e verifica o histórico, sem verificar a divergência da pílula. `test_resumo_so_a_pagina.py:63-75`. Reprodução do achado pela porta ou por dado real [nao verificado]. | [nao verificado]
| Entrega obrigatória não cumprida | **Nenhum descumprimento demonstrado.** Existem provas escritas para o caso dos 47 chamados, gestos, estilos e foco. `test_smoke_central_limpa.py:23-79,176-219,226-258`. Execução, fotos, medidas de desempenho e suíte verde [nao verificado]. | [nao verificado]

O achado é procedente como possibilidade demonstrada pelo código. Sua classificação como bloqueio, feita em x_2, não satisfaz a prova exigida pelo corte. `CLAUDE.md:169-174`.

Colaboradores efetivamente atingidos pela corrida em produção [nao verificado]. O caminho examinado não altera minutos de folha. `app/chamados/services/painel.py:474-545`.

## 6. DESTINO

**DECIDIDO PELA LEI CLAUDE.md:166-174: opção (a), saldo na fila e a peça segue pelos portões obrigatórios | contestável.**

Nenhuma nova volta de produto ou teste é necessária por este achado. `CLAUDE.md:231-235`. [nao verificado]

**Linha de fila:** Unificar temporalmente a partição das pílulas e a leitura da lista, cobrindo encerramento concorrente nos modos resumo e detalhado. `app/chamados/services/painel.py:235,359-380,474`.

Os outros três itens de fila permanecem:

- F1 — Arquivado contado como Registro no cartão. `painel.py:478-491,521`.
- F2 — Resposta obsoleta do fio solicita atualização da lista. `painel_gestao.html:519-520`.
- F3 — Preservação do `scrollTop` numérico pode deslocar o cartão visível. `painel_gestao.html:308-318`.

## 7. ALGUM BLOQUEIO NOVO?

**Nenhum identificado na leitura.** A expansão é local, o juiz é reutilizado e a interceptação dos títulos foi removida. `app/templates/chamados/painel_gestao.html:385-389`, `app/chamados/services/painel.py:520-526`, `app/templates/chamados/partials/_lista_resumo.html:61-98`.

Os portões de desempenho, prova visual e suíte continuam exigíveis antes do pouso. Seu cumprimento efetivo está [nao verificado]. `CLAUDE.md:168,174-176`. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 01:14 · sessao dd159dc0e575 · TROCA-DE-POSTO-SEM-VINCULO · construtor · origem=Code

RESUMO: verde | proximo: Code rodar RED, mutante e suíte | onde: app/colaboradores/services/vinculo.py:1252

- V-1. Substituído `None` por `""` em `app/colaboradores/services/vinculo.py:1252`.
- V-2. Igualados os nomes das duas pessoas no teste, em `app/colaboradores/tests/test_gaveta_do_posto.py:230`.
- Conferidos os três leitores, sem comparação do aviso por `is None` (`views.py:494`, `views.py:497`, `views.py:876`, `views.py:1728`).

**Teto conferido por `git diff --numstat HEAD`**

```text
1  1  app/colaboradores/services/vinculo.py
1  0  app/colaboradores/tests/test_gaveta_do_posto.py
```

**Defeito a plantar**

- Arquivo `app/colaboradores/services/vinculo.py:1252`.
- Trecho literal `else ""`.
- Troca para `else None`.
- Teste que deve cair `test_o_aviso_da_escala_diz_o_nome_de_cada_pessoa` (`test_gaveta_do_posto.py:225`). [nao verificado]
- RED esperado por `TypeError` em `sorted(avisos)` (`views.py:876`).

Diff entregue na cópia, sem commit. RED, mutante e suíte [nao verificado], conforme solicitado. [nao verificado]

## 31/12 01:14 · sessao 2cd11bba3b1b · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: dossie curto | onde: .claude/skills/fila-e-dossie/SKILL.md:33

(1) **Verde.** As seis medidas respeitam os avais anteriores e a emenda expressa. app/docs/CORTES.md:4355,4374,4387.

(2) **Verde.** Os sete links preservam os contadores e filtros cumulativos, conforme L1, L2 e L6. app/templates/ponto/ausencias.html:50,67; app/docs/LEIS-UI.md:12,23,68.

(3) **Verde.** A paginação própria já mede a altura da linha. Evitar hx-table preserva o paginador existente. app/templates/colaboradores/partials/painel_situacional.html:78; app/static/js/hasner-table.js:361.

(4) **Verde.** A Central já tem h1. A emenda autoriza os campos de filtro, preservando os cartões. app/templates/chamados/painel_gestao.html:13; app/docs/CORTES.md:4484.

(5) **Verde.** O corte literal permite a nova lei. O registro junto do código atende L-106 e L-117. app/docs/LEIS.md:134,140.

(6) **Verde.** O registro das demais telas respeita o QUADRO-DAS-TELAS, que exige novo aval por bloco. app/docs/CORTES.md:4144.

**Rito:** compatível com mão única, dependências, certificação e pouso. CLAUDE.md:163,175; .claude/skills/raias-e-pouso/SKILL.md:40,44.

**Observações:**

1. Ausências sobrescreve o cabeçalho da tabela. O dossiê precisa distinguir a medida da classe e o estilo efetivamente aplicado. app/templates/ponto/ausencias.html:12.
2. Coordenar a gaveta compartilhada com VINCULAR-UI. app/docs/CORTES.md:4126,4129.
3. Preservar também CENTRAL-TUDO-DE-ANTES-3012-2300, complemento posterior ao V2. app/docs/CORTES.md:4510.
4. Todo selo de front exige prova das duas cascas, inclusive pelo grafo de includes. .claude/skills/front-ui/SKILL.md:15.
5. Aval de 31/12 no repositório, anexos físicos e medidas no navegador [nao verificado].

**Referências:** nenhum dos três arquivo:linha citados no aval principal está deslocado. app/static/css/hasner-ponto.css:296,418; app/templates/colaboradores/partials/painel_situacional.html:233.

## 31/12 01:12 · sessao 6bb9a3765c03 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: fechar a divergencia entre a pilula e os cartoes na mesma resposta | onde: app/chamados/services/painel.py:235

## Bloqueios da leitura anterior

### B1 — Curado dentro do cartão, mas resta uma inconsistência

A consulta única efetivamente eliminou a divergência entre o contador individual, o titular, o assunto, o estado e os chamados expandidos. `app/chamados/services/painel.py:474-526`.

| Evento entre a partição e o agrupamento | Resultado |
|---|---|
| Nasce chamado vivo | Fica para a próxima leitura. `painel.py:476-477` |
| Reabre chamado ausente do mapa | Também fica para a próxima leitura. `painel.py:476-477` |
| Fecha chamado | Sai da lista ativa. No histórico, recebe Registro e o estado atualizado. `painel.py:318-333,478,520` |
| Troca de titular | O agrupamento e os detalhes usam o titular da mesma leitura. Escritor de produção para essa transferência [nao verificado]. `painel.py:474-489` |

**Bloqueio restante:** a partição dos verbos continua sendo uma consulta anterior à leitura dos cartões. Existe o seguinte caminho pela Central:

1. A partição contabiliza um chamado em Decidir. `app/chamados/services/painel.py:235-237`.
2. Outro gestor encerra esse chamado pela resposta do fio. `app/chamados/views.py:607`, `app/chamados/services/acoes_chamado.py:463-468`.
3. O agrupamento exclui o chamado encerrado pelo filtro de ativos. `app/chamados/services/painel.py:333-339,474`.
4. A resposta entrega a contagem anterior na pílula e a lista posterior. `app/chamados/services/painel.py:532-540`, `app/templates/chamados/partials/_lista_resumo.html:6-8`.

Com um único chamado nesse cenário, a pílula diz Decidir 1 e a lista apresenta zero chamados. A divergência é demonstrável pelo caminho do código. Sua ocorrência em produção [nao verificado].

O novo teste de encerramento verifica somente o cartão histórico. Ele não compara a contagem global com a lista. `app/chamados/tests/test_resumo_so_a_pagina.py:63-75`.

### B2 — Curado

A camada que interceptava os títulos saiu. O cartão externo só aciona a expansão quando o alvo é ele próprio ou o travessão do telefone vazio. O botão interno executa uma única expansão. `app/templates/chamados/partials/_lista_resumo.html:30-34,61-62`.

O novo teste verifica a acessibilidade dos títulos ao ponteiro e a abertura e o fechamento pelo clique nesses elementos. `app/chamados/tests/test_smoke_central_limpa.py:226-239`.

### B3 — Continua curado

O alinhamento usa duas grades com a mesma definição de colunas. Não depende de `subgrid`. `app/templates/chamados/partials/_lista_resumo.html:30-33`.

### B4 — Curado conforme E-6

As verificações de estilo agora incluem posto, mensagem, hora, peso da seta, círculo, dimensões dos chamados e contorno de foco. A segunda casca foi dispensada expressamente em x_4. `app/chamados/tests/test_smoke_central_limpa.py:56-79`.

Resultado da execução [nao verificado].

## 1. O clique

A expansão altera apenas `hidden`, `aria-expanded` e a seta. Não dispara requisição nem marca leitura. Telefone, Abrir fio e chamados são controles irmãos do botão principal, sem aninhamento de controles interativos. `app/templates/chamados/painel_gestao.html:385-389`, `app/templates/chamados/partials/_lista_resumo.html:61-98`.

A propagação do clique também não provoca uma segunda expansão, pois o alvo original não satisfaz a condição do cartão externo. `app/templates/chamados/partials/_lista_resumo.html:61-62`.

## 2. Os chamados de dentro

Os detalhes usam o queryset filtrado e o mapa existente. O rótulo passa pelo juiz, inclusive quando o estado é terminal. `app/chamados/services/painel.py:318-359,474-525`, `app/chamados/services/verbos.py:149-159`.

- **Histórico:** o encerrado aparece como Registro, com o estado no título. `app/chamados/services/painel.py:318-319,478,520`.
- **Registro:** `verbo=registro` seleciona os valores `None` do mapa. `status=registrado` é outro filtro, que permite consultar os registros fora da cobrança. Com estado explícito, o filtro de verbo é ignorado. `app/chamados/services/painel.py:322-339`.
- **F1, herdada:** o cartão da busca por `verbo=arquivado` contabiliza Registro, enquanto a linha diz Arquivado. A pílula Arquivados da interface abre uma busca própria. `app/chamados/services/painel.py:478-490`, `app/templates/chamados/painel_gestao.html:416-419`.
- Assunto vazio usa o título. Aspas e sinais de menor passam pela interpolação normal do template, com escape HTML. `app/chamados/services/painel.py:487`, `app/templates/chamados/partials/_lista_resumo.html:90`.

Lista detalhada e Haiku permanecem nos caminhos já conferidos em x_5. `app/chamados/views.py:867-870`, `app/templates/core/_copiloto.html:347-349`.

## 3. O salto

Sem alteração nesta volta. A conversa administrativa carrega todos os chamados da pessoa, e cada cartão possui seu ID. A abertura procura o destino após receber a resposta, rola até ele e aplica destaque de 3 px por 1,4 segundo. `app/chamados/services/fio.py:583-607,798-801`, `app/templates/chamados/partials/modal_fio.html:69-77`, `app/templates/chamados/painel_gestao.html:518-536`.

Uma nova abertura da mesma pessoa invalida a resposta anterior pelo elemento carregador. Se o destino não existir, aparece o aviso de indisponibilidade no fio. `app/templates/chamados/painel_gestao.html:284,510-529`.

**F2, herdada:** a resposta descartada ainda pode solicitar uma atualização da lista. `app/templates/chamados/painel_gestao.html:519-520`.

## 4. O desenho

Conferência literal contra x_3 e os avais.

| Elemento | Valores encontrados | Arquivo e linha |
|---|---|---|
| Cartão | Branco, borda 1 px `#e2e8f0`, canto 8 px, intervalo 6 px, folga 7 × 10 px | `app/templates/chamados/partials/_lista_resumo.html:30-33` |
| Borda esquerda | 3 px, vermelho `#dc2626`, azul `#0078d4`, neutro `#e2e8f0` | `_lista_resumo.html:30,61` |
| Seta | 12 px, peso 700, azul `#0078d4` | `_lista_resumo.html:64` |
| Círculo | 24 px, 50%, azul, inicial branca 11 px peso 700 | `_lista_resumo.html:65` |
| Nome e empresa | 12 px peso 600 `#0f172a` e 10 px `#94a3b8` | `_lista_resumo.html:66` |
| Telefone | 11 px, azul, coluna 110 px, ausência em `#cbd5e1` | `_lista_resumo.html:30,43,84` |
| Pílulas | 10 px, folga 1 × 8 px, canto 999 px, cores e pesos de x_3 | `_lista_resumo.html:69-75` |
| Proposta | Borda 1 px `#93c5fd` | `_lista_resumo.html:70` |
| Mais antigo | `mais antigo DD/MM/AA`, 10 px `#94a3b8` | `_lista_resumo.html:42,82` |
| Abrir fio | 11 px, peso 600, borda `#bfdbfe`, fundo `#eff6ff`, azul, canto 6 px, folga 2 × 10 px | `_lista_resumo.html:44` |
| Chamados | Recuo 44 px, intervalo 8 px, separador `#f8fafc`, quatro frases, cores e tamanhos de x_3 | `_lista_resumo.html:46,88-97` |

Valores de disposição introduzidos fora da especificação literal de x_2 e x_3:

- Proporções `23fr`, `17fr`, `21fr`, `29fr`, `10fr`, `1fr`, mínimos zero e coluna de 80 px. `_lista_resumo.html:30,48`.
- Margens −10 px, `z-index:1`, contorno de foco 2 px com deslocamento −2 px. `_lista_resumo.html:32-45`.
- Intervalo de 5 px da mensagem, posições das grades, margem inferior móvel de 7 px e recuo móvel de 10 px. `_lista_resumo.html:40-54`.
- `line-height:inherit`, nome e empresa em blocos, `flex-wrap:wrap` e `flex:1 1 min-content`, conforme E-4 e E-5. `_lista_resumo.html:34-37,49-50`.

Nenhuma cor, canto ou tamanho de letra proibido foi identificado nos valores acima. O peso do botão diante do texto integral da LETRA-DA-CASA [nao verificado].

## 5. A lista que se refaz

O estado dos cartões é capturado imediatamente antes da substituição. A reabertura, a recuperação do foco e do `scrollTop` acontecem depois dela. Uma pessoa removida pelo filtro volta fechada. `app/templates/chamados/painel_gestao.html:303-318`, `app/chamados/tests/test_smoke_central_limpa.py:208-219`.

A atualização periódica atualiza o placar. A troca de pílula e `atualizarListaCentral` solicitam a lista. `app/templates/chamados/painel_gestao.html:320-381,430-445`.

**F3, herdada:** preservar o `scrollTop` numérico pode deslocar o cartão visível quando a altura dos cartões anteriores muda. `app/templates/chamados/painel_gestao.html:308-318`.

## 6. O peso

A volta eliminou a consulta adicional dos detalhes. Uma consulta traz as colunas necessárias de todos os chamados filtrados, e somente os chamados das 25 pessoas da página recebem os rótulos destinados ao HTML. `app/chamados/services/painel.py:474-525`.

Não existe limite de chamados por pessoa. Uma página pode conter todos os 6.000 chamados do cenário de medição. `app/chamados/services/painel.py:487-502`.

Há aumento de memória porque assunto, estado e título são lidos também para as pessoas das páginas seguintes. `app/chamados/services/painel.py:474-489`.

Tamanho efetivo da resposta, compressão e tempos [nao verificado].

## 7. Tela estreita

O telefone e Abrir fio ocupam posições distintas na última linha. Os chamados usam três colunas e a explicação passa para baixo. O assunto admite quebra. `app/templates/chamados/partials/_lista_resumo.html:48-54`.

A correção do nome permite que ele desça sob o círculo. Uma palavra isolada maior que a largura disponível ainda pode quebrar por `overflow-wrap:break-word`. `app/templates/chamados/partials/_lista_resumo.html:49-50`.

O funcionamento por toque e a ausência de rolagem lateral no navegador [nao verificado].

## 8. Outros consumidores

Os leitores conhecidos continuam atendidos, inclusive o teste de folha que procura `.hx-grp[data-colab]`, a consulta de propostas e a abertura direta do fio. `app/folha/tests/test_os6_botao_do_dia_c6.py:207-226`, `app/templates/chamados/partials/_lista_resumo.html:108-117`, `app/templates/chamados/painel_gestao.html:458-461`.

Consumidor externo ou aplicativo dependente da estrutura anterior [nao verificado].

## 9. O proibido

| Proibição de x_2 | Resultado |
|---|---|
| Mudar regra de validar, cobrar ou decidir | Juiz existente reutilizado. `painel.py:520` |
| Segunda conta das pílulas ou da palavra | Mapa e juiz reutilizados. Resta a divergência temporal de B1. `painel.py:235-237,474-525` |
| Direito novo | Guarda de gestor preservada. `app/chamados/views.py:846-850,1024-1029` |
| Tirar informação da linha | Títulos recuperados, informações existentes preservadas nos cartões. `_lista_resumo.html:63-85` |
| Cor, canto ou letra proibidos | Valores conferidos no item 4. `_lista_resumo.html:30-103` |
| Mexer em `app/static/js`, ponto, folha ou migration | Ausentes do diff x_1. Identidade integral da cópia [nao verificado]. |
| Mudar aplicativo, Resolver, Gestão de Campo, copiloto ou conversa | Ausentes do diff x_1. Identidade integral da cópia [nao verificado]. |

A remoção dos títulos das colunas e o retorno da data de espera são expressamente autorizados por x_2. `app/templates/chamados/partials/_lista_resumo.html:58-82`.

## 10. Os testes mordem? [nao verificado]

Cinco defeitos que as provas desta fatia ainda deixariam passar, por inspeção:

1. Pílula conservar um chamado encerrado durante a montagem da resposta. `app/chamados/tests/test_resumo_so_a_pagina.py:63-75`.
2. Chamado reaberto aparecer indevidamente sem o verbo atualizado. O teste concorrente insere um chamado novo. `app/chamados/tests/test_resumo_so_a_pagina.py:28-61`.
3. Titular incorreto após transferência concorrente. Nenhuma transferência é exercitada nessa prova. `app/chamados/tests/test_resumo_so_a_pagina.py:28-75`.
4. Impedir o salto para outro chamado quando a conversa da mesma pessoa já está aberta. O cenário dos 47 fecha a gaveta antes da abertura seguinte. `app/chamados/tests/test_smoke_central_limpa.py:46-48`.
5. Perder a rolagem após substituir a lista, conservando expansão e foco. O teste de atualização não compara a posição da rolagem. `app/chamados/tests/test_smoke_central_limpa.py:208-219`.

A execução desses mutantes [nao verificado].

## Veredito

Um bloqueio de consistência permanece, pelo princípio do dado contraditório no caminho da fatia. Os três itens de fila são F1, F2 e F3. A antiga F4, relativa à divergência entre agrupamento e detalhes, foi eliminada pela leitura única. `CLAUDE.md:166-173`, `app/chamados/services/painel.py:474-526`.

Pista, medidas, fotos, suíte e confirmação independente do teto [nao verificado]. Não entram na contagem do bloqueio. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 01:12 · sessao 32f6276cb987 · TROCA-DE-POSTO-SEM-VINCULO · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 3 | proximo: abrir construtor Codex | onde: CLAUDE.md:214 [nao verificado]

1. B1 — A cura na origem respeita a LEI-AKITA. RED dos homônimos antes da correção. CLAUDE.md:11-24.
2. Teto — 15/20 de produto e 40/40 de teste cabem no aval fornecido. CLAUDE.md:277-281. [nao verificado]
3. F1 — A emenda expressa da borda (2)c autoriza a recusa sem gravar, preservando a atomicidade. app/docs/CORTES.md:4421.
4. Frase insuficiente — Registrar na fila está expressamente autorizado. A regra anterior sobre recusas trata de ausências. app/docs/CORTES.md:809.
5. Rito — Cópia própria, mutantes e opus independente estão conformes. CLAUDE.md:175-178.
6. B3 — Se armado, exige liberação pela porta própria. .claude/skills/paradas-e-avais/SKILL.md:20-31.
7. Comboio — Conferência elo a elo, certificação, selos e merge com deploy no mesmo ato estão conformes. app/docs/CORTES.md:4087; .claude/skills/suite-e-pistas/SKILL.md:18-23; .claude/skills/raias-e-pouso/SKILL.md:46-49.
8. Proibido e Pronto — Mantidos integralmente, inclusive o ! dos 71. app/docs/CORTES.md:4431-4432.
9. Observação 1 — Aval de 31/12, teto da noite e árvore reprovada conferidos pelo texto fornecido. Presença deles na cópia [nao verificado].
10. Observação 2 — F1 também menciona folga fora do vínculo novo. Alcance dessa recusa além dos 31 dias [nao verificado]. Vale o limite literal da emenda.
11. Observação 3 — Manter a nova verificação Codex e a suíte inteira verde antes do opus final. .claude/skills/cura-e-selos/SKILL.md:38-51.

## 31/12 00:44 · sessao 81ff2b8774d5 · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/ponto/calculador/cadastro.py:37,79

## Cura entregue

- **F-1:** janela ampliada em 31 dias de cada lado, mantendo uma única carga de folgas. `app/ponto/calculador/cadastro.py:36-37`, `app/escala/alimentacao.py:98-108`.
- **F-2:** intervalo declarado obtido pela diferença entre jornada bruta e previsto julgado, com as quatro guardas solicitadas. Reutiliza `_jornada_bruta_cadastro` e preserva a virada da meia-noite. `app/ponto/calculador/cadastro.py:79-86`, `app/escala/models.py:769-775`.
- **F-3:** folga sem célula e fase indefinida recebem régua `(0,0,170)`. `app/ponto/tests/test_v3_cadastro_por_dia.py:90-102`.

Diff restrito aos dois arquivos autorizados. `git diff --check` passou. [nao verificado]

## Teto medido

Por `git diff --numstat 890db2ce38`:

| Categoria | BASE | Atual | Teto |
|---|---:|---:|---:|
| Produto | 140 | 147 | 165 |
| Testes | 100 | 140 | 140 | [nao verificado]

## Seis RED

Resultados previstos por inspeção da BASE. Execução [nao verificado].

| Caso | BASE → exigido | Motivo do RED | Teste | [nao verificado]
|---|---|---|---|
| 01/03 | `(False,0)` → `(True,720)` | Janeiro excluído da janela | `app/ponto/tests/test_v3_cadastro_por_dia.py:122` |
| Folga sem célula | `(0,170,170)` → `(0,0,170)` | Soma indevida das pausas | `app/ponto/tests/test_v3_cadastro_por_dia.py:93` |
| Fase indefinida | `(0,170,170)` → `(0,0,170)` | Soma indevida das pausas | `app/ponto/tests/test_v3_cadastro_por_dia.py:95` |
| Trabalho sem saída | `(0,170,170)` → `(0,0,170)` | Intervalo declarado com previsto zero | `app/ponto/tests/test_v3_cadastro_por_dia.py:96` |
| Segundo par no DNA | `(635,0,85)` → `(635,85,85)` | Leitura exclusiva do primeiro par | `app/ponto/tests/test_v3_cadastro_por_dia.py:104` |
| Saldo insuficiente | `(30,75,75)` → `(30,30,75)` | Soma ignora a guarda do previsto | `app/ponto/tests/test_v3_cadastro_por_dia.py:105` |

Fundamento dos RED: `app/ponto/calculador/cadastro.py:36-37,79` na BASE e `app/escala/utils.py:2413-2424,2463-2517`.

## Quatro defeitos a plantar

Todos em `app/ponto/calculador/cadastro.py`.

| Linha | Trecho literal | Troca | Teste que deve cair | [nao verificado]
|---|---|---|---|
| 37 | `inicio - timedelta(days=31), fim + timedelta(days=31)` | `inicio.replace(day=1) - timedelta(days=1), fim.replace(day=28) + timedelta(days=4)` | 01/03 |
| 86 | `regua = Regua(previsto, declarado, cad)` | `regua = Regua(previsto, cad if len(pausas) > 1 else declarado, cad)` | Folga, fase indefinida e saída ausente |
| 83 | `declarado = bruto - previsto` | `declarado = cad` | Saldo insuficiente |
| 80 | `and pausas and` | `and len(pausas) > 1 and` | Segundo par no DNA |

Execução dos mutantes, suíte, preservação financeira e desempenho [nao verificado]. [nao verificado]

**PERGUNTAS DE LEI: 0**

## 31/12 00:42 · sessao ea2c05da18ba · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: sessão certificar RED-CERTO, mutantes e suíte | onde: app/chamados/services/painel.py:474

## Entrega

- **E-1:** consulta única para agrupamento e detalhes, com verbo condicionado ao estado vivo. Rótulos produzidos somente para a página. `app/chamados/services/painel.py:474-526`.
- **E-2:** títulos acessíveis ao mouse e clique no espaço livre ou telefone vazio. `app/templates/chamados/partials/_lista_resumo.html:34-62`.
- **E-3:** mantido o acionamento nativo do botão. `_lista_resumo.html:62`.
- **E-4:** altura de linha herdada, nome e empresa em blocos. `_lista_resumo.html:34-37,66`.
- **E-5:** nome desce quando seta e círculo disputam espaço, conforme a composição móvel de x_1. `_lista_resumo.html:48-54`.
- **E-6:** conferência ampliada dos valores visuais e do contorno de foco. `app/chamados/tests/test_smoke_central_limpa.py:56-78`.

## Teto conferido

Contra `6bbaa7a6d9cac655c3d3cc1a542cac205c144e9e`, contando somente linhas que entram:

| | Utilizado | Teto | Saldo |
|---|---:|---:|---:|
| Produto | 86 | 130 | 44 |
| Teste | 220 | 220 | 0 | [nao verificado]

`git diff --numstat` conferido. `git diff --check` sem apontamentos.

## REDs — motivo esperado na BASE

| Caso | Motivo do vermelho | Teste | [nao verificado]
|---|---|---|
| Nascimento concorrente | Cartão conta dois chamados antes de conhecer o verbo do novo. | `test_resumo_so_a_pagina.py:28` |
| Encerramento concorrente | Verbo Decidir permanece associado ao estado Resolvido. | `test_resumo_so_a_pagina.py:63` |
| Títulos | Pseudo-elemento intercepta o mouse. | `test_smoke_central_limpa.py:235` |
| Alturas | Medidas divergem da referência construída com os valores antigos. | `test_smoke_central_limpa.py:243-245` |
| Nome a 375 px | Palavra fragmentada entre linhas. | `test_smoke_central_limpa.py:248-254` |

Execução dos REDs [nao verificado].

## Seis defeitos a plantar

| Arquivo e linha | Trecho literal | Troca | Teste que deve cair | [nao verificado]
|---|---|---|---|
| `painel.py:476` | `if status in VIVOS and c_id not in _part['mapa']:` | `if False:` | `test_MORDE_40_colabs_25_linhas_zero_chamados_materializados` |
| `painel.py:478` | `_part['mapa'].get(c_id) if status in VIVOS else None` | `_part['mapa'].get(c_id)` | `test_fecho_entre_particao_e_resumo_historico` |
| `_lista_resumo.html:34` | `.hx-resumo-grid, .hx-resumo-chamado { line-height:inherit; }` | Acrescentar após essa regra `.hx-resumo-grid::after { content:""; position:absolute; inset:0; }` | `test_titulos_alturas_e_palavras`, títulos |
| `_lista_resumo.html:34` | `line-height:inherit` | `line-height:normal` | `test_titulos_alturas_e_palavras`, alturas |
| `_lista_resumo.html:49` | `flex-wrap:wrap; overflow-wrap:break-word` | `flex-wrap:nowrap; overflow-wrap:anywhere` | `test_titulos_alturas_e_palavras`, palavras |
| `_lista_resumo.html:32` | `outline:2px solid #0078d4` | `outline:none` | `test_estilo_do_cartao_de_antes` |

Diff entregue na cópia, sem commit. Mutantes, suíte, fotos e medição de desempenho ficam para certificação da sessão [nao verificado]. [nao verificado]

**PERGUNTAS DE LEI: 0**

## 31/12 00:40 · sessao 2c59fe798a46 · ACABAMENTO-DO-LAUDO-3012 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO, mutantes e suite | onde: app/ponto/services/espelho.py:813

Diff entregue na cópia.

### Decisões

- **M-1, M-2 e M-3:** `marco_vencido` recebe a régua do vínculo do dia, protegido por `escala_ok` e pela validade da régua. A consulta acontece somente quando há marco faltante. `app/ponto/services/espelho.py:813-821`.
- **M-4:** horário ainda não vencido aparece neutro, sem palavra, interrogação ou link. O calendário conserva o comportamento anterior dos marcos vencidos. `app/templates/ponto/espelho.html:158,250-252`.
- **M-5:** a classificação visual acrescenta apenas `ainda_nao` ao marco. `missing` permanece intacto. `app/ponto/services/espelho.py:799,820-821`.

### Teto medido

| Arquivo | Entram | Saem |
|---|---:|---:|
| `app/ponto/services/espelho.py` | 10 | 0 |
| `app/templates/ponto/espelho.html` | 2 | 2 |
| `app/ponto/tests/test_impar_tela.py` | 14 | 7 |
| `app/ponto/tests/test_razao_sobra_c11_sem_banco.py` | 6 | 5 |

**Produto 12/12. Teste 20/20.** Conforme `git diff --numstat HEAD`. [nao verificado]

### RED-CERTO

Casos incorporados ao teste das duas cascas em `app/ponto/tests/test_impar_tela.py:82-124`.

| Caso | Resultado esperado na BASE, por leitura |
|---|---|
| Origem, 10:00 | VERMELHO. Quatro alertas no cartão e ausência dos horários futuros no calendário. |
| Noturno, 03:00 | VERMELHO. Os marcos das 04:00 e 07:00 aparecem com interrogação. |
| Jornada de 24 horas | Controle de preservação. |
| Escala sem hora de fim | Controle que morde a retirada de `escala_ok`. |
| Ontem | Controle de preservação. |

### Quatro defeitos a plantar

Todos devem derrubar `test_RED_os_dois_desenhos_leem_hora_prevista_e_palavra`, em `app/ponto/tests/test_impar_tela.py:82`.

| Local | Trecho literal | Troca | Caso que cai |
|---|---|---|---|
| `app/ponto/services/espelho.py:816` | `and escala_ok(_ec_marco.tipo_escala)` | Remover | Escala sem fim, linha 98 |
| `app/ponto/services/espelho.py:813` | `if _falta_marcos and not _isento:` | `if _falta_marcos and not _isento and data == hoje:` | Noturno, linha 96 |
| `app/templates/ponto/espelho.html:158` | `c.ainda_nao and not d.isencao` | `c.ainda_nao and d.data < hoje and not d.isencao` | Origem, linha 95 |
| `app/templates/ponto/espelho.html:250` | `c.missing and c.ainda_nao and not dia.isencao` | `c.missing and c.ainda_nao and dia.isencao` | Origem, linha 95 |

LEI-AKITA: origem=app/ponto/services/espelho.py, testemunha=marco_vencido e escala_ok, RED=test_impar_tela, quem-mais-le=calendário e cartão do espelho, juizes novos=0, padrao=Single Source of Truth

RED executado, mutantes, suíte, compilação e produção [nao verificado]. Certificação pendente pelo Code e opus, conforme o rito solicitado. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 00:36 · sessao fa07bfeeb6c1 · O280 · leitura · origem=Code

RESUMO: achado | bloqueia 2 | fila 6 | proximo: cabe em 25 e 40 | onde: app/ponto/calculador/cadastro.py:36,79

A leitura sustenta a volta adicional autorizada em x_5. O conserto cabe no teto informado. Hash, contagem pelo Git e execução dos testes [nao verificado]. [nao verificado]

## 1. Mesma classe?

| Bloqueio | Veredito | x_1 | x_2 |
|---|---|---|---|
| B1 | **Sim** | «A fase do 12x36 pode divergir da consulta diária» | «A propriedade de invariância ao recorte continua violada» |
| B3 | **Sim** | «intervalo descontado incorreto quando existem duas pausas» | «A correção introduziu uma resposta incorreta em dia de folga» |

B1 continua sendo uma alimentação incompleta do mesmo juiz. B3 continua violando a igualdade entre intervalo declarado e intervalo efetivamente descontado do previsto. `app/escala/models.py:1624-1638`, `app/escala/utils.py:2394-2402`.

B2 permanece resolvido nos casos apontados. `app/ponto/calculador/cadastro.py:55-70`.

## 2. B1 — A margem de 31 dias é suficiente

**Sim, com prova pelo código.**

- O juiz verifica primeiro se existe folga no próprio mês da data julgada. `app/escala/models.py:1553-1564`.
- Sem foto mensal, usa a âncora ou a resposta do ciclo. `app/escala/models.py:1565-1571,1639-1641`.
- A busca pela folga mais próxima de todo o histórico acontece dentro do ramo `_tem_foto_mes`. `app/escala/models.py:1572-1638`.
- Havendo uma folga no próprio mês, existe necessariamente uma candidata a distância de até 30 dias. A vencedora global terá distância menor ou igual a essa. O desempate favorece a anterior. `app/escala/models.py:1624-1638`.

Portanto, nenhuma folga escolhida nesse ramo pode estar a mais de 30 dias. Carregar 31 dias de cada lado é suficiente, inclusive para preservar empates e fevereiro. O arredondamento para meses inteiros ainda preserva a existência da foto mensal. `app/escala/alimentacao.py:97-108`.

No RED de 01/03/2026, 31/01 está a 29 dias e 31/03 a 30. O resultado obrigatório é trabalho, previsto 720. A janela atual exclui janeiro. `app/ponto/calculador/cadastro.py:36-37`, `app/escala/models.py:1638`.

## 3. B3 — A condição proposta

`cad if trabalha and len(pausas) > 1 else intervalo_declarado_do_dia(...)` resolve os quatro casos de x_2 por leitura. `app/ponto/calculador/cadastro.py:76-79`, `app/escala/utils.py:2405-2424`.

| Caso | Previsto | Declarado | Cadastrado |
|---|---:|---:|---:|
| Jornada de 720, pausa de 60 | 660 | 60 | 60 |
| Jornada de 720, duas pausas de 85 | 550 | 170 | 170 |
| Jornada de 720, duração livre de 60 | 720 | 0 | 60 |
| Folga sem célula, duas pausas de 85 | 0 | 0 | 170 |
| Fase indefinida, duas pausas de 85 | 0 | 0 | 170 |

Resultados decorrentes de `app/escala/utils.py:2413-2424,2463-2517` e `app/ponto/juiz_batida.py:151-160`.

A folga trabalhada conserva o intervalo cadastrado. Ele participa da indenização, cuja base legal passa a ser a jornada efetiva quando o previsto é zero. O intervalo declarado continua zero, e o excesso diário recebe `sem_previsto=True`. `app/ponto/calculador/regras.py:843-853`, `app/ponto/calculador/periodo.py:196-209,411-419`.

**Existe, porém, outra manifestação de B3 que exige completar a condição.**

## 4. A última varredura

O contrato de B3 ainda escapa em três situações sintéticas demonstráveis pelo código:

- Trabalho com duas pausas e horário de entrada ou saída ausente. O previsto retorna zero, mas a condição proposta ainda entregaria 170 de intervalo declarado. `app/escala/utils.py:2466-2468`, `app/ponto/calculador/cadastro.py:74-79`.
- Duas pausas cuja soma ultrapassa o tempo disponível. O previsto aplica sua guarda a cada pausa contra o saldo restante. `intervalo_cadastrado` soma ambas integralmente. `app/escala/utils.py:2501-2515`, `app/ponto/juiz_batida.py:157-160`.
- DNA com somente o segundo par de pausa completo. `pausas_do_dia` o devolve, o previsto o desconta, mas o intervalo declarado consulta o primeiro par vazio. `app/escala/models.py:1394-1401,1463-1469`, `app/escala/utils.py:2415-2424,2501-2509`.

A ocorrência desses cadastros em produção [nao verificado].

O ajuste mais completo é obter o desconto efetivo pela diferença entre a jornada bruta dos marcos e o previsto já julgado, quando existem pausas em dia de trabalho determinado. Isso aproveita todas as guardas da autoridade existente. `app/escala/utils.py:2466-2517`.

| Propriedade restante | Resultado da leitura |
|---|---|
| Previsto | B1 e B3 abrangem os desvios encontrados. `app/ponto/calculador/cadastro.py:71-79` |
| Marcos em folga | O fallback ao template é parte expressa do contrato. `app/escala/models.py:1365-1371,1414-1426` |
| Feriado | O lugar é resolvido pelo vínculo de cada data. `app/core/feriados.py:161-168` |
| Régua CCT | Vigência inclusiva e mesma autoridade de seleção. `app/core/regua_cct.py:272-294,392-447` |
| Carga semanal | A resposta individual usa o mesmo carregador coletivo. `app/core/regua_cct.py:316-355` |
| Causas | As correções de B2 independem do recorte quando a foto mensal está completa. `app/ponto/calculador/cadastro.py:55-75`, `app/escala/models.py:1508-1521` |

Não encontrei um terceiro bloqueio demonstrável. Os casos adicionais de intervalo são manifestações do próprio B3.

## 5. DIFF proposto

### Produto

A alteração fica em `app/ponto/calculador/cadastro.py:36-79`.

```diff
--- a/app/ponto/calculador/cadastro.py
+++ b/app/ponto/calculador/cadastro.py
@@ -36,2 +36,2 @@
     folgas = folgas_do_periodo([ec.pk for vs in vinculos.values() for ec in vs],
-                             inicio.replace(day=1) - timedelta(days=1), fim.replace(day=28) + timedelta(days=4))
+                             inicio - timedelta(days=31), fim + timedelta(days=31))
@@ -76,5 +76,11 @@
             pausas = ec.pausas_do_dia(dia, celulas=celulas) if te else ()
             livre = (cel.dna or {}).get('intervalo_livre') if cel else getattr(te, 'intervalo_modo', None) == 'duracao'
             cad, _ = intervalo_cadastrado(te, dia, cadastro=True, pausas=None if livre and not pausas else pausas)
-            regua = Regua(minutos_previstos_do_dia(c, dia, **alim), cad if len(pausas) > 1 else intervalo_declarado_do_dia(c, dia, **alim), cad)
+            previsto = minutos_previstos_do_dia(c, dia, **alim)
+            declarado = intervalo_declarado_do_dia(c, dia, **alim)
+            if trabalha is True and pausas and all(marcos[:2]):
+                hi, hf = marcos[:2]
+                bruto = ((hf.hour - hi.hour) * 60 + hf.minute - hi.minute) % 1440 or 1440
+                declarado = bruto - previsto
+            regua = Regua(previsto, declarado, cad)
             fer = frozenset() if intermitente_do_tipo(te) else frozenset({dia} & calendario)
```

A expressão de jornada bruta preserva inclusive a virada da meia-noite e a duração de 1440 minutos quando os marcos coincidem. `app/escala/utils.py:2469-2472`.

### Teste [nao verificado]

Aproveita a fixture existente de duas pausas e a prova de consultas em lote. `app/ponto/tests/test_v3_cadastro_por_dia.py:41,50-63,77-89`.

```diff
--- a/app/ponto/tests/test_v3_cadastro_por_dia.py
+++ b/app/ponto/tests/test_v3_cadastro_por_dia.py
@@ -63,2 +63,22 @@
                     lote = cadastro.cadastro_dos_dias(pessoas, dia, fim)
+                    if nome.startswith('20 '):
+                        f = lote[1, data(1)]
+                        self.assertEqual((f.trabalha, f.regua, intra_indenizada_do_dia(720, 0, f.regua, 720), excesso_do_dia(720, 170, f.regua).sem_previsto), (False, cadastro.Regua(0, 0, 170), 170, True))
+                        ec = vs[1][0]
+                        for alvo, mudanca, esperado in (
+                            (ec, {'data_ancora_colaborador': None}, (None, cadastro.Regua(0, 0, 170), ('escala do dia indeterminada',))),
+                            (ec.tipo_escala, {'hora_fim': None}, (True, cadastro.Regua(0, 0, 170), ('escala do dia indeterminada',))),
+                            (ec.tipo_escala, {'intervalo_modo': 'duracao', 'intervalo_duracao_min': 60}, (True, cadastro.Regua(720, 0, 60), ())),
+                            (ec.tipo_escala, {'hora_fim_intervalo': time(11), 'hora_inicio_intervalo2': None, 'hora_fim_intervalo2': None}, (True, cadastro.Regua(660, 60, 60), ())),
+                        ):
+                            with patch.multiple(alvo, **mudanca):
+                                a = cadastro.cadastro_dos_dias(pessoas[:1], dia, dia)[1, dia]
+                                self.assertEqual((a.trabalha, a.regua, a.causas), esperado)
+                        for marcos, esperado in (
+                            ({'hi': '07:00', 'hf': '19:00', 'hii2': '15:00', 'hfi2': '16:25'}, cadastro.Regua(635, 85, 85)),
+                            ({'hi': '07:00', 'hf': '08:00', 'hii': '07:10', 'hfi': '07:40', 'hii2': '08:00', 'hfi2': '08:45'}, cadastro.Regua(30, 30, 75)),
+                        ):
+                            with patch.dict(cs, {(1, dia): SimpleNamespace(escala_geradora_id=1, trabalha=True, dna={'marcos': marcos})}):
+                                a = cadastro.cadastro_dos_dias(pessoas[:1], dia, dia)[1, dia]
+                                self.assertEqual(a.regua, esperado)
                     for cid, n, _, real, noturno, dobra, previsto, intervalo, vinculo, fonte, causa in obs:
@@ -81,6 +101,11 @@
-        for col, d, folgas in ((pessoas[0],dia,(date(2026,11,30),date(2026,12,3))), (pessoas[1],date(2026,11,30),(date(2026,11,28),dia))):
+        for col, d, folgas in ((pessoas[0],dia,(date(2026,11,30),date(2026,12,3))), (pessoas[1],date(2026,11,30),(date(2026,11,28),dia)), (pessoas[2],date(2026,3,1),(date(2026,1,31),date(2026,3,31)))):
             ec = EscalaColaborador.objects.get(colaborador=col)
+            if col == pessoas[2]:
+                EscalaColaborador.objects.filter(pk=ec.pk).update(data_inicio=date(2026,1,1))
             FolgaDia.objects.bulk_create([FolgaDia(escala_colaborador=ec,data=f) for f in folgas])
             with self.assertNumQueries(6): a = cadastro.cadastro_dos_dias([col],d,d)[col.pk,d]
             self.assertEqual((a.trabalha,a.regua.previsto_min,ec.eh_dia_trabalho(d),cadastro.celulas_do_periodo([col.pk],d,d)),(True,720,True,{}))
+            if col == pessoas[2]:
+                with self.assertNumQueries(6): amplo = cadastro.cadastro_dos_dias([col],folgas[0],folgas[-1])
+                self.assertEqual(a, amplo[col.pk,d])
         for ps, dias in ((pessoas[:1],0),(pessoas,0),(pessoas[:1],27),(pessoas,27),(pessoas[::-1],27)):
```

### RED previstos

| Caso | Resposta atual | Resposta exigida |
|---|---|---|
| 01/03, folgas 31/01 e 31/03 | `False, 0` | `True, 720` |
| Folga sem célula | `0,170,170` | `0,0,170` |
| Fase indefinida | `0,170,170` | `0,0,170` |
| Trabalho sem saída cadastrada | `0,170,170` | `0,0,170` |
| Somente segundo par no DNA | `635,0,85` | `635,85,85` |
| Pausa maior que saldo restante | `30,75,75` | `30,30,75` |

Resultados por inspeção de `app/ponto/calculador/cadastro.py:36-37,72-79` e `app/escala/utils.py:2413-2424,2463-2517`. RED executado [nao verificado].

### Três defeitos a plantar

Todos em `app/ponto/calculador/cadastro.py:36-79`.

| Trecho literal proposto | Troca | Teste que deve cair | [nao verificado]
|---|---|---|
| `inicio - timedelta(days=31), fim + timedelta(days=31)` | `inicio.replace(day=1) - timedelta(days=1), fim.replace(day=28) + timedelta(days=4)` | 01/03, previsto 720 |
| `regua = Regua(previsto, declarado, cad)` | `regua = Regua(previsto, cad if len(pausas) > 1 else declarado, cad)` | Folga sem célula, declarado zero |
| `declarado = bruto - previsto` | `declarado = cad` | Pausa maior que saldo, declarado 30 |

Execução dos três mutantes [nao verificado].

### Teto

Contagem textual, considerando a ocupação de partida informada.

| | Entram | Saem | Total estimado | Teto |
|---|---:|---:|---:|---:|
| Produto | 8 | 2 | 146 | 165 |
| Teste | 26 | 1 | 125 | 140 | [nao verificado]

Ambos os arquivos são novos no diff de x_3. Mesmo pela contagem bruta conservadora, seriam 148 e 126. A contagem independente contra `890db2ce38` [nao verificado].

## 6. Os seis da fila

**Nenhum acrescenta bloqueio demonstrável à volta proposta.**

1. Guarda do resolvedor. A brecha existe, mas os chamadores encontrados continuam encaminhando as aplicações à autoridade única. `app/ponto/calculador/cadastro.py:39,51-52`, `app/core/regua_cct.py:274`, `app/core/tests/test_regua_pela_empresa.py:402-420`.
2. Histórico cadastral. Continua dívida dos parâmetros vivos. `app/core/regua_cct.py:419-432`, `app/ponto/juiz_batida.py:156`.
3. Empate idêntico de vínculos. O modelo possui unicidade de colaborador e data de início, reduzindo o caso ao estado sintético ou à ausência da restrição no banco [nao verificado]. `app/escala/models.py:1271`, `app/escala/migrations/0004_alter_escalacolaborador_unique_together.py:16`.
4. PK numérico em texto. A porta diária usa a praça do vínculo. `app/ponto/calculador/cadastro.py:51-52`, `app/core/regua_cct.py:277,393`.
5. Cobertura adversarial. Parcialmente atendida pelo patch proposto. Restam as propriedades independentes de repetição, ordem e alteração de batida. `app/ponto/tests/test_v3_cadastro_por_dia.py:86-89`.
6. Empresa ausente. A FK persistida é obrigatória. Resta distinguir a causa na entrada sintética. `app/colaboradores/models.py:323`, `app/core/regua_cct.py:419-432`.

**Veredito:** cabe a volta pequena. A aprovação do pouso continua condicionada aos RED, mutantes, suíte, provas financeiras e desempenho exigidos pelo aval x_4, todos [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

_9068 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
