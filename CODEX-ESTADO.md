# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 10:19** · publicado em **01/01/2027 10:19** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 10:19 · sessao a866034e9a8b · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: pronto | perguntas 0 | proximo: RED da peça 1 | onde: app/templates/colaboradores/postos.html:25

Aval conferido pelo anexo fornecido. O hash da cópia não pôde ser confirmado por Git [nao verificado]. Nenhuma escrita realizada.

### a) As cinco mudanças do modelo

- **(a)** Colaboradores usa `<h1>` com total em `span` de 12px. Postos deve repetir com `{{ postos|length }}`. `app/templates/colaboradores/lista.html:35`, `app/templates/colaboradores/postos.html:25`.
- **(b)** Empresa, situação e busca ganham `hx-campo-filtro`. Novo posto conserva `hx-btn hx-btn-primary`, com a medida da casa. `app/templates/colaboradores/lista.html:36,47-65`.
- **(c)** Conservar `hx-table`, `data-key="postos"` e as sete colunas. Retirar os tamanhos escritos nas células e marcas. `app/templates/colaboradores/partials/_postos_tabela.html:2-32`.
- Retirar a importação particular de `ui-table.css`, seguindo o molde. As duas cascas já fornecem o redimensionador. `app/templates/colaboradores/postos.html:4-6`, `app/templates/base.html:72-81`, `app/templates/base_app.html:66-75`.
- **(d)** `rev` vira `<span class="badge badge-warn">rev</span>`. GPS conserva `badge badge-ok`, raio em metros e travessão quando ausente. `app/templates/colaboradores/partials/_lista_tabela.html:31`, `app/templates/colaboradores/partials/_postos_tabela.html:17-27`.
- **(e)** Copiar `.col-nome` e seu `:focus-visible` como `.pos-nome`. Usar `<button type="button" class="pos-nome"><strong>{{ p.nome }}</strong></button>`. `app/templates/colaboradores/lista.html:15-16`, `app/templates/colaboradores/partials/_lista_tabela.html:21`.
- O botão recebe o clique do mouse ou teclado e deixa o evento subir até o `onclick` da linha. Assim há uma abertura única. A linha inteira continua clicável e marcada como ativa. `app/templates/colaboradores/partials/_lista_tabela.html:16-21`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:26-32`.

### b) Filtros

- `fpFiltra` mostra as opções. `fpPick` preenche `#fp-pk`, escreve o nome em `#fp-inp` e fecha a lista. Nenhum envio ocorre. `app/templates/core/_filtro_praca.html:18-35`.
- O GET atual envia `empresa`, `status` e `praca`. Praça usa campo oculto; o texto visível e a busca não têm `name`. `app/templates/core/_filtro_praca.html:3-7`, `app/templates/colaboradores/postos.html:31-46`.
- Empresa e situação usam `this.form.submit()`. Se houver praça escolhida e pendente, ela também segue nesse envio. Preservar esse comportamento. `app/templates/colaboradores/postos.html:32,37`.
- Filtrar deve ser `<button type="submit" class="hx-btn">Filtrar</button>`, enviando os três filtros e a palavra `q`. `app/templates/colaboradores/lista.html:47,64`.
- A busca atual permanece no valor do input e no estado das linhas em memória. O motor aplica minúsculas, `includes` e `data-row-text`, após 120ms. `app/static/js/hasner-table.js:19-21,233-246`.
- O recarregamento perde a palavra porque ela não segue no GET. Colaboradores resolve sua persistência com `name="q"` e `value="{{ busca }}"`. `app/templates/colaboradores/postos.html:42-44`, `app/templates/colaboradores/lista.html:47`.
- Em Postos, acrescentar `name="q" data-volta-campo="q"` ao `#hx-search`. A casa já restaura o valor da URL e dispara `input` ao carregar. `app/templates/core/_posicao_volta.html:134-142`.
- Esse mecanismo mantém a busca no navegador. A view desconhece `q`, portanto o banco continua recebendo as consultas atuais. `app/colaboradores/views.py:885-911`.
- Limpar deve ser link para `{% url 'colaboradores:lista_postos' %}`, sem parâmetros. Isso elimina `q`, empresa, praça e situação, retornando aos ativos. `app/colaboradores/views.py:887-897`.
- Antes de seguir o link, excluir `order` de `localStorage['hx.table.v2:postos']`, preservando larguras e demais preferências. `app/static/js/hasner-table.js:46-85,105-111`.
- A página é variável em memória e reinicia em zero na recarga. `hxTable.reset()` apagaria todas as preferências e recarregaria o endereço corrente. `app/static/js/hasner-table.js:276,285-301`.
- Registrar a busca sensível a acentos para outra obra. `app/static/js/hasner-table.js:236-239`.

### c) Prova da retirada dos dois blocos

- `#pos-painel` é escrito somente em `app/templates/colaboradores/postos.html:54-58`. O CSS próprio está nas linhas 11-15. A busca global não encontrou consumidor funcional nem teste específico.
- Há uma divergência factual com o aval: `.pos-right{display:flex}` vem depois de `.hidden{display:none}` e pode tornar o quadro visível. `app/templates/colaboradores/postos.html:11,55`, `app/static/css/hasner-ponto.css:544`. Visibilidade efetiva no navegador [nao verificado].
- O quadro contém apenas a instrução para selecionar um posto. A gaveta real usa `abrirDrawer`. A condição de retirada por ausência de consumidor está atendida. `app/templates/colaboradores/partials/_gaveta_posto_script.html:26-32`.
- O único leitor local de `page_obj` é o rodapé de `app/templates/colaboradores/partials/_postos_tabela.html:42-52`. Seu único fornecedor possível entrega o queryset inteiro, sem `page_obj`. `app/colaboradores/views.py:900-911`.
- Remover ambos os blocos e o CSS morto. A paginação real continua sendo criada pelo navegador. `app/static/js/hasner-table.js:285-329,359-365`.

### d) Quem mais lê

- O partial da tabela é incluído por Postos e servido diretamente no GET HTMX. `app/templates/colaboradores/postos.html:49-50`, `app/colaboradores/views.py:909-911`.
- A outra tela é Gestão de campo, que compartilha o **script** da gaveta. `app/templates/core/painel_campo.html:23`, `app/core/tests/test_painel_campo_postos.py:237-240`.
- Conservar `tr[data-posto]`, `.pos-row`, `tbody[data-tabela-postos]`, `data-row-text`, `td[data-col]` e `data-value` do nome. A gaveta depende deles para atualizar as células após alterações. `app/templates/colaboradores/partials/_postos_tabela.html:12-32`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:251-279`.
- `#pos-tabela` tem como leitores os dois links do rodapé morto. Pode conservar o identificador. `app/templates/colaboradores/partials/_postos_tabela.html:45,49`.
- `SmokeGavetaDoPostoTest` seleciona `data-posto` e clica na célula do nome. `app/core/tests/test_smoke_gaveta_do_posto.py:60-78,256-269`.
- `TrocaDePostoLevaAEscala` também clica na linha. `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:29-45,262-286`.
- Selos gerais a manter verdes incluem `app/core/tests/test_contract_template_bem_formado.py:162-205`, `app/core/tests/test_hx_nao_se_captura_no_load.py:67-89`, `app/core/tests/test_todo_template_compila.py:34-60`.
- A busca pelos seletores e caminhos não encontrou teste que exija o visual antigo de Postos. As provas funcionais acima devem permanecer intactas. [nao verificado]

### e) O que permanece

- Consultas próprias da tela completa: `3 + N`, sendo postos, empresas, praças e uma contagem de colaboradores ativos por posto. Para 60 postos, 63 consultas, por leitura estática. `app/colaboradores/views.py:885-903`, `app/colaboradores/models.py:281-282`, `app/colaboradores/queries.py:83-92`.
- Total HTTP, incluindo autenticação e barra superior [nao verificado]. O selo existente mede a gaveta, com teto 18. Nenhum contador específico da lista foi encontrado. `app/core/tests/test_selo_performance.py:159,432-435`.
- Ordem inicial por nome; páginas de 50; ordenação e larguras pelo motor atual. `app/colaboradores/views.py:885`, `app/static/js/hasner-table.js:67-111,192-219,287`.
- Cuidado com a ordem de GPS: trocar o emoji altera o texto usado na comparação. Preservar a ordem relativa com `data-value="— {{ p.raio_metros }}m"` nos que têm GPS e `—` nos demais. `app/static/js/hasner-table.js:193-212`.
- Endereço `/colaboradores/postos/`, login e `ver_postos`. A gaveta também exige `ver_cadastro`. Novo posto conserva `editar_postos` na porta. `app/config/urls.py:28`, `app/colaboradores/urls.py:47-50`, `app/colaboradores/views.py:714-716,881-884,915-917`.

### f) Leis de tela

- H1 18/600, campos 12px, borda `#cbd5e1`, canto 6px, botões 12,5px, tabela 11px e linhas de 28px. `app/static/css/hasner-ponto.css:298,342-392,432-455`.
- GPS usa SVG `<use href="#icon-pin"/>`, 12px, com título de geolocalização e raio ao lado. `app/templates/includes/icons.html:42-45`, `app/templates/colaboradores/partials/vinculo_row.html:15-17`.
- Contraste dos pares da casa: aviso amarelo 6,38:1, GPS verde 6,49:1, inativo vermelho 5,30:1. `app/static/css/hasner-ponto.css:507-509`.
- Botão para abrir gaveta e enviar Filtrar. Links reais para Novo posto e Limpar. `app/docs/CORTES.md:4570-4574`, `app/templates/colaboradores/lista.html:64-65`.
- Aplicam-se L10, L12 e L13, com autorização expressa, SVG e fotos antes/depois. Provar ambas as cascas. `app/docs/LEIS-UI.md:121-141,203-227`, `.claude/skills/front-ui/SKILL.md:15-17`.

### g) Casos RED para o construtor

Novo arquivo `app/colaboradores/tests/test_postos_no_modelo.py`. Molde `ListaNoModeloTest`, em `app/colaboradores/tests/test_lista_no_modelo.py:60-87`.

| Caso | Prova |
|---|---|
| HTML e consultas | 60 postos, dois recortes de praça, um sem GPS, um `rev` e um inativo. Conferir GET normal, parcial, valores e custo atual. |
| Aparência | H1, quatro campos, três controles, sete colunas, 11px/28px, marcas e SVG, ausência dos blocos mortos. |
| Paginação | Todos: 50 + 10. Ativos: 50 + 9. Conferir identidades e ordem, não apenas contagens. |
| Filtros | Escolher praça sem aplicar; Filtrar aplica. Empresa e situação enviam imediatamente, inclusive praça pendente. |
| Busca e Limpar | Palavra continua filtrando após GET. Limpar recupera ativos, página inicial e ordem inicial. |
| Gaveta | Mouse, Tab/Enter, foco visível, abertura única, clique na célula e atualização após fechar. |

- Executar aparência e gestos nas oito combinações das duas cascas, 1920×950 e 1366×650, mouse e teclado; usar `ExtendsNode` como no molde. `app/colaboradores/tests/test_lista_no_modelo.py:19-58,72-83`.
- A praça hoje tem opções `div` acionadas por mouse. Para cumprir o teclado integralmente, dar foco e ativação Enter/Espaço às opções nesta tela, chamando o mesmo `fpPick`. `app/templates/core/_filtro_praca.html:9-13,27-31`.

### h) Teto e defeitos plantados

- Estimativa de entradas [nao verificado]: `postos.html` 28 linhas; `_postos_tabela.html` 14; produto 42/50. View, gaveta, CSS e JS comuns ficam com zero.
- Testes [nao verificado]: `test_postos_no_modelo.py` 86 linhas; `test_modelo_da_casa.py` 2 para cadastrar a prova futura. Total 88/90. Molde do cadastro em `app/core/tests/test_modelo_da_casa.py:22,37`.
- Oito mutantes e asserções que devem cair, todos no RED proposto: título sem H1 → título; campo sem classe → medidas; letra 12 → tabela; `rev` rosa → marca; emoji GPS → SVG; abertura dupla → contador da gaveta; praça omitida no GET → filtro; busca perdida ou Limpar sem zerar ordem → retorno. Execução dos mutantes [nao verificado].

### i) Perguntas de lei

**0.** A retirada do quadro está condicionada à ausência de consumidor, confirmada pela leitura. A divergência de visibilidade fica registrada para a foto anterior. As demais decisões têm cobertura no aval e no modelo vigente. `app/docs/LEIS-UI.md:216-227`, `app/docs/CORTES.md:4570-4577`, `CLAUDE.md:203-207`.

## 01/01 10:18 · sessao ab7590f218a1 · DESCARTADAS-SEM-LEITOR · leitura · origem=Code

RESUMO: nenhuma serve | proximo: voltar ao dono | onde: app/chamados/services/painel.py:250-259

### 1. Central de Atendimento

O dado fornecido confirma 343 atos de estado de chamados, por oito pessoas, em 27 dias. O uso de cada categoria pelo DP está [nao verificado]. Fonte: x_2_medidas_de_producao.txt, anexo raspado.

A Central tem duas características decisivas:

- **Mensagens:** exige chamado em cobrança com abertura não lida ou mensagem do colaborador. A abertura automática normalmente deixa `abertura_lida_dp` nulo. `app/chamados/models.py:57`, `app/chamados/services/painel.py:250-259`.
- **Registros:** auditorias ficam fora da fila padrão e do contador principal. Exigem consulta explícita. `app/chamados/services/painel.py:238-241,333-347`.

**Categorias candidatas**

- **batida_espuria:** sistema abre pelo julgamento da célula, usando `abrir`. Aparece ao colaborador. Pede conferência com ele e eventual retratação de batidas. Sem pergunta viva, fica em Decidir. `app/ponto/services/cartorio.py:1180-1184`, `app/ponto/services/cluster_espurio.py:198-215`, `app/chamados/services/janela_colab.py:30-53`.
  Não retém diretamente pelo chamado. O sistema reconcilia quando desaparece a premissa. `app/chamados/catalogo/furo_modulos.py:15-16`, `app/ponto/services/cluster_espurio.py:189-193`.

- **sem_previsao_escala:** cron abre com `abrir`, para corrigir folga ou grade. Oculto ao colaborador, sem cobrança direta nem pergunta enquanto falta cadastro. Pode suspender apuração. O sistema fecha após correção. Fica em Decidir. `app/ponto/management/commands/detectar_ausencias.py:146-159,191-231,505-542`, `app/chamados/services/janela_colab.py:30-53`.

- **cadastro:** o exemplo ADESÃO nasce pelo sistema, oculto e sem questionário. Agrupa furos e fecha quando a pessoa começa a bater. Fica em Decidir. O veredito `nunca_bateu` pode reter a folha. `app/chamados/services/adesao.py:14-24,76-88,108-159`, `app/escala/models.py:2066-2067`, `app/folha/export.py:1563-1569`.

- **Ponto:** solicitação aberta pelo colaborador no site ou aplicativo, com push ao setor responsável. Visível ao titular. Sem pergunta, fica em Decidir/Mensagens. Gestor autorizado encerra e pode enviar resposta com push. A categoria isoladamente não determina retenção. `app/chamados/services/abertura.py:47-89`, `app/api/views.py:2133-2163`, `app/chamados/services/acoes_chamado.py:437-462`.

- **auditoria_clt:** desvio leve nasce pelo sistema nas duas APIs, sem pergunta nem push inicial. GPS ausente também gera registro, com push à supervisão. Ambos aparecem ao colaborador e ficam fora da fila principal. `app/api/views.py:723-749`, `app/api/views_core.py:710-733`, `app/ponto/services/geofence.py:329-405`.
  Geofence fora do posto fica em Validar e permite retratar batidas. `app/chamados/catalogo/natureza.py:18-38,42-66`, `app/chamados/services/acoes_chamado.py:380-430`.

- **Outros:** sem posto e tentativa em férias abrem chamados automáticos com push DP, mas são visíveis ao colaborador e exigem regularização. Acesso bloqueado também é visível e pertence ao TI. `app/ponto/utils.py:38-78,120-157`, `app/ponto/services/triagem_batida.py:100-125`, `app/chamados/services/janela_colab.py:30-53`.
  `desligamento_revisao` é interno, porém registrado fora da fila principal. Emissor atual [nao verificado]. `app/chamados/catalogo/natureza.py:18-23`.

**Regras comuns:** cadastro e supervisão pertencem à supervisão. O gestor geral pode agir em ambos. O encerramento humano passa pelas guardas existentes. `app/chamados/utils.py:32-80`, `app/chamados/models.py:144-232,506-512`.

Auditorias podem ser encerradas pelo gestor ou reconciliadas pelo sistema. Notificação inicial e encerramento específicos dos demais módulos, quando não descritos acima, [nao verificado]. `app/chamados/catalogo/motor.py:100-118`.

### 2. Outras saídas

- **Calendário e gaveta:** exigem selecionar a pessoa. Não oferecem aviso global dessa ocorrência. `app/colaboradores/views.py:2249-2264,3294-3302`.
- **Exportação:** aviso aparece após gerar TXT. Uso diário [nao verificado]. `app/folha/views.py:362-393`.
- **Ausências:** lista registros que podem alterar o tratamento do dia. `app/ponto/views.py:2216-2248`, `app/ponto/services/dia_decidido.py:514-533`.
- **Push DP:** exige ficha de colaborador e inscrição ativa. A medida registrada em 29/12 encontrou as 17 contas DP sem ficha. `app/chamados/push_utils.py:12-26,64-86`, `app/docs/BACKLOG.md:3140`.

### 3. Escolha

**Nenhuma serve hoje.** A Central exige trabalho sobre um caso ou deixa o registro fora da fila principal. Não encontrei aviso interno neutro com entrega ao DP demonstrada. `app/chamados/catalogo/natureza.py:6-15`, `app/chamados/services/painel.py:250-259,333-347`.

### 4. Desenho mínimo

A decisão do item (6) fica suspensa. Teto de 30 linhas de produto e 50 de teste [nao verificado]. [nao verificado]

As portas para eventual retomada estão confirmadas:

- Decisão das 48 horas: `app/api/hora_do_aparelho.py:124-153`.
- Deduplicação anterior à gravação: `app/api/views.py:554-570`, `app/api/views_core.py:537-553`.
- Gravação, colisão e reaproveitamento: `app/api/views.py:678-710`, `app/api/views_core.py:662-694`, `app/ponto/registro_batida.py:188-229`.

### 5. Pauta na ficha — achado concreto

- A ficha tem bloco Pautas, mas o contexto não fornece `pautas_do_colab`. O helper existe sem chamada encontrada. `app/templates/colaboradores/detalhe.html:108-125`, `app/colaboradores/services/detalhe.py:119-140`, `app/pautas/services.py:492-497`.
- Fio e Resolver não fornecem as pautas ancoradas. `app/chamados/views.py:1110-1145`, `app/chamados/views_resolver.py:505-527,609-632`.
- O clique na Pauta pelo Copiloto é que registra leitura. `app/templates/core/_copiloto.html:564-578`, `app/pautas/services.py:245-260`.

Religar o bloco da ficha daria visibilidade ao aviso quando a pessoa fosse consultada. Isso é insuficiente para comprovar entrega no dia. O motivo humano das zero leituras permanece [nao verificado].

### 6. Três contraexemplos ao reaproveitamento da Central

1. **Chega ao colaborador:** auditoria leve aparece em suas Pendências. `app/chamados/services/janela_colab.py:30-53`, `app/chamados/views.py:729-737`.
2. **Segura folha:** ADESÃO com célula `nunca_bateu` pode reter exportação. `app/escala/models.py:2066-2067`, `app/folha/export.py:1563-1569`.
3. **Vira cobrança:** chamado com dia identificado provoca rejulgamento. Se a célula acusa e tem motivo, a fábrica emite perguntas. `app/chamados/signals.py:205-240`, `app/chamados/services/fabrica_da_celula.py:180-219`.

**PAROU pelo item (6).** A definição da saída precisa voltar ao dono. Arquivos dos anexos locais [nao verificado]. Foram usados os dados raspados fornecidos.

## 01/01 10:17 · sessao 3fb1a78f401f · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: dossie das duas pecas | onde: app/docs/LEIS-UI.md:203-227

**a) Conferencia por peca**

- PECA 1 — Postos: verde, pode seguir. O aval autoriza expressamente a mudanca de aparencia. LEIS-UI.md:203-227. [nao verificado]
- PECA 2 — Ficha completa: verde, pode seguir. A apresentacao e o direito dos botoes respeitam a L4. LEIS-UI.md:39-49. [nao verificado]

**b) Leis de UI**

- Numeros informativos sem clique sao permitidos. LEIS-UI.md:39-41.
- Letra 11, linha 28, botao de teclado e substituicao de emoji por SVG seguem o modelo. hasner-ponto.css:432-477; LEIS-UI.md:121-123,203-227.
- As cores pedidas sao autorizadas. Inconsistencias e DSR iguais a zero devem continuar visiveis quando houver fechamento. detalhe.html:48-61.

**c) Barra da casa:** sim. Sem `href`, sai um `span`. A ficha precisa neutralizar localmente o cursor e o movimento. _barra_gestao.html:69; hasner-ponto.css:576-578.

**d) Direito:** compativel. A ficha ja consulta `ver_cadastro` pelo mesmo juiz, que le o conjunto de permissoes. Editar e Vincular cobram `editar_cadastro`. views.py:94-96,558-568,1505-1507; mixins.py:348-364.

**e) VEZ, TETO e rito**

- A ordem descrita corresponde a emenda fornecida, inclusive a preferencia condicional da gaveta e a protecao do comboio. CLAUDE.md:209-216; CORTES.md:5037.
- Tetos 50/90 e 130/130, duas voltas cada e uma unica reserva de 20/30. Conforme o TETO do anexo fornecido e a emenda a CLAUDE.md:277-281.
- RED, certificacao, leitura final quando exigivel e deploy no mesmo ato estao coerentes. CLAUDE.md:150-177; .claude/skills/suite-e-pistas/SKILL.md:47; .claude/skills/raias-e-pouso/SKILL.md:18-19.

**Cinco observacoes**

1. Postos: o quadro oculto e a paginacao server-side parecem dispensaveis. A paginacao JavaScript permanece. O dossie deve fechar o censo e preservar a busca. postos.html:55-58; views.py:882-911; hasner-table.js:232-245,361-364.
2. Ficha: a barra exige `quadros` montados em Python. Ajustar o brief que limita a view ao booleano, usando os valores ja calculados. views.py:2855-2857; services/detalhe.py:119-140.
3. A quantidade efetiva de consultas SQL apos acrescentar a verificacao de direito esta [nao verificado].
4. O B3 por desenho depende do Ronald. A regra tambem admite cura de achado aprovada por outro opus. .claude/skills/paradas-e-avais/SKILL.md:20-34.
5. Anexos locais, estado atual do c72, vaga do item (5) e dados de producao [nao verificado]. Conferencia feita pelo texto fornecido e pelo codigo da copia.

## 01/01 10:17 · sessao ad081d3d7313 · - · - · origem=Ronald (tmux)

Nenhum dos módulos examinados satisfaz simultaneamente o destino DP, a invisibilidade ao colaborador e a natureza de mero aviso.

- **batida_espuria:** nasce no julgamento da célula, pede conferência com colaborador e retratação pela supervisão, fecha por reconciliação da premissa. Aparece em Decidir sem pergunta viva. `app/ponto/services/cartorio.py:1180-1184`, `app/ponto/services/cluster_espurio.py:178-218`, `app/chamados/catalogo/natureza.py:41-64`.
- **sem_previsao_escala:** oculto ao colaborador. LIMBO-FOLGAS denuncia cadastro real, afeta cobrança e fecha quando corrigido. DIA SEM GRADE suspende apuração. `app/chamados/services/janela_colab.py:30-53`, `app/ponto/management/commands/detectar_ausencias.py:146-159,191-231,505-542`.
- **cadastro/ADESAO:** oculto, sem questionário, agrupa furos existentes, fecha ao bater ponto. Seu veredito `nunca_bateu` pode reter exportação. `app/chamados/services/adesao.py:14-24,76-88,108-159`, `app/escala/models.py:2061-2067`, `app/folha/export.py:1563-1569`.
- Cadastro e supervisão pertencem à supervisão, mesmo com `area='dp'`. Acesso bloqueado pertence ao TI, aparece ao colaborador e sinaliza revisão. `app/chamados/utils.py:32-52`, `app/ponto/services/triagem_batida.py:100-125`.
- **Ponto:** categoria de solicitação do colaborador no site e aplicativo. Mensagens do gestor podem enviar push ao titular. `app/chamados/classificador.py:20-37`, `app/chamados/views.py:206-232`, `app/api/views.py:2133-2163`, `app/chamados/services/acoes_chamado.py:437-462`.
- **Sem posto:** sistema abre chamado e envia push ao DP, mas módulo é visível ao colaborador e cadastral. `app/ponto/utils.py:38-78`, `app/chamados/catalogo/modulos.py:139-140`, `app/chamados/services/janela_colab.py:30-53`.
- **Desligamento_revisao:** interno e registrado, portanto fora do contador principal e da fila de ação. Emissor atual [nao verificado]. `app/chamados/catalogo/natureza.py:18-23`, `app/chamados/models.py:1150-1154`, `app/chamados/services/painel.py:238-259`.

Pílula Mensagens exige chamado em cobrança com `abertura_lida_dp=False` ou mensagem não lida do colaborador. Abertura genérica não marca esse campo automaticamente. `app/chamados/models.py:57,1034-1081`, `app/chamados/services/painel.py:246-259`. A criação de módulo específico exige novo desenho, fora da seleção de categoria existente.

## 01/01 10:17 · sessao 6c4dcb2bcda6 · - · - · origem=Ronald (tmux)

- `#pos-painel` pode sair, pois não há leitor funcional ou teste específico. Atenção à cascata que pode mantê-lo visível: `.pos-right{display:flex}` vem depois de `.hidden{display:none}`. `postos.html:8-11,55-58`; `hasner-ponto.css:544`. Visibilidade no Chromium [nao verificado]. [nao verificado]
- `page_obj` não é entregue pela view. Retirar `_postos_tabela.html:42-52`; conservar paginação de 50 por navegador, `hasner-table.js:287-304,359-365`.
- Preservar `data-posto`, `.pos-row`, `data-tabela-postos`, `data-col` e `data-row-text`. `_postos_tabela.html:12-32`; `_gaveta_posto_script.html:26-32,251-279`.
- A lista consulta 3 + N para N postos renderizados, 63 quando N=60, fora autenticação/contexto. `views.py:885-903`; `models.py:281-282`; `queries.py:83-92`. Total HTTP [nao verificado]. `test_selo_performance.py:432-435` mede a gaveta, não a lista.
- Provas funcionais existentes a conservar: `test_smoke_gaveta_do_posto.py:256-269`, `test_troca_de_posto_leva_a_escala.py:262-286`, `test_painel_campo_postos.py:237-240`, `test_gate_postos.py:19-29`, `test_j3_chave_acao.py:38-48`. Nenhum teste específico encontrado fixa aparência antiga. [nao verificado]
- Endereço e direito: `/colaboradores/postos/`, login + `ver_postos`, ordem inicial `nome`; `app/config/urls.py:28`, `app/colaboradores/urls.py:47`, `views.py:881-897`.

## 01/01 10:17 · sessao f7c7ece18e02 · - · - · origem=Ronald (tmux)

**Central não tem aviso interno neutro com leitura assegurada pelo DP.**

- Auditorias `batida_fora_escala_leve` e `gps_ausente` nascem registradas, sem ação devida, fora da fila padrão. Aparecem no atendimento do colaborador, inclusive Pendências. `app/api/views.py:723-749,1015-1018,1141-1155`; `app/ponto/services/geofence.py:329-405`; `app/chamados/catalogo/natureza.py:18-38`; `app/chamados/services/painel.py:333-347`; `app/chamados/services/janela_colab.py:30-53`; `app/chamados/views.py:729-737`.
- `gps_fora_geofence` aparece em Validar. O gestor pode autorizar, advertir ou retratar a batida, gerando furo e cobrança. `app/chamados/catalogo/natureza.py:26-31,42-66`; `app/chamados/services/acoes_chamado.py:241-300,380-430`.
- `Ponto`, `Outros` e `Escala` são classificações de solicitações abertas pelo colaborador. O app grava `app_colaborador`, envia push ao DP/supervisão e o chamado vai para Decidir sem perguntas, na gaveta de suporte. `app/chamados/classificador.py:250-275`; `app/api/views.py:2085-2165`; `app/chamados/services/fila_por_causa.py:93-105,214-220`.
- `comunicado` é aberto pelo DP para a pessoa, aparece em Pendências e lhe envia notificação. `app/chamados/services/abertura.py:125-137,182-211`.
- `abertura_lida_dp` nasce falso no formulário do colaborador. O modal marca leitura. A pílula Mensagens considera somente chamados em cobrança, fora dos registrados. `app/chamados/services/abertura.py:53`; `app/chamados/models.py:57,1205-1206`; `app/chamados/views.py:1050-1071`; `app/chamados/services/painel.py:250-259`.
- O contador superior soma Validar e Decidir. Registros exigem consulta explícita. `app/chamados/services/verbos.py:20-28`; `app/templates/base.html:162-169`; `app/chamados/services/painel.py:333-347`.
- O fechamento humano passa pelas guardas de justificativa, pergunta e furo. `app/chamados/models.py:144-232,506-512`. O registrado pode ser fechado pelo gestor ou reconciliado pelo sistema. `app/chamados/catalogo/motor.py:100-118`.
- `AvisoResolver` é uma ocorrência técnica que dispara atualização da lista materializada. Confirmação é automática durante reconstrução. `app/chamados/models.py:5722-5728,5772-5794`; `app/chamados/services/lista_resolver_lavrada.py:367-410,448-481`.

Contraexemplos:

1. Auditoria leve aparece em Pendências do colaborador. `app/chamados/services/janela_colab.py:30-53`; `app/chamados/views.py:729-737`.
2. Recusa de geofence retrata batida e pode produzir furo, retendo a folha pelo veredito acusador. `app/chamados/services/acoes_chamado.py:380-430`; `app/folha/export.py:1553-1571`.
3. Chamado com dia forte dispara rejulgamento da célula. Quando acusa e tem motivo, a fábrica abre perguntas. `app/chamados/signals.py:205-240`; `app/chamados/services/fabrica_da_celula.py:180-219`.

## 01/01 10:17 · sessao 02ff0f4a1cd2 · - · - · origem=Ronald (tmux)

- Molde de RED: `app/colaboradores/tests/test_lista_no_modelo.py:13-22,72-87`, com mouse e teclado reais, ambas as cascas e as duas resoluções exigidas. Simula `base_app.html` por patch de `ExtendsNode` exclusivamente no teste.
- Provas de calendário e geometria: `test_calendario_sete_colunas.py:138-181`, `test_chip_ausencia_duas_linhas.py:171-185,221-254,442-481`. Ambas dependem do markup literal do container. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:278-286` exige pai direto com overflow hidden e avô grid de 420px.
- Consulta: `app/core/tests/test_selo_performance.py:158,353-373,426-430` fixa teto de 29 consultas. O gate `ver_cadastro` já chama a função de permissões antes do contexto (`app/colaboradores/views.py:558-568`, `app/colaboradores/mixins.py:348-365`).
- Leitura final: há prova em `app/ponto/tests/test_o10d_troca_no_navegador.py:232-259`. Rodá-la sem editar seu arquivo preserva a condição do aval.
- Matriz nova: nota × fechamento, zeros × alertas positivos, permissão concedida × negada. Testes de números, filtros e mapa existentes em `app/colaboradores/tests/test_detalhe_caracterizacao.py:37-100`, `test_detalhe_total_apuravel.py:48-58`, `test_detalhe_360_competencia.py:51-62`, `test_detalhe_meia_coordenada.py:35-40`, `test_detalhe_mapa_localtime.py:42-51`.
- Estimativa de teste novo 110–125 linhas, mais duas âncoras caso mudem os atributos do calendário. [nao verificado] [nao verificado]

## 01/01 10:17 · sessao ead240f44c48 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 7 | proximo: dossie curto | onde: .claude/skills/fila-e-dossie/SKILL.md:34

**a) Conferência do aval**

- (1) Conforme. Receita com contrato fechado, RED antes e defeitos plantados. CLAUDE.md:175-178; x_1:5.
- (2) Conforme. O teto escolhido está explícito no aval e respeita a admissão por peso. app/docs/CORTES.md:1092; x_1:6.
- (3) Conforme. A receita executa a prova sem reabrir o orquestrador. A exceção para scripts novos é expressa. app/docs/CORTES.md:3115-3124; x_1:11.
- (4) Conforme. O Codex pode editar a skill, com opus final e APROVA-DIFF. CLAUDE.md:348-356.
- (5) Conforme. Contrato e medida atendem à regra. .claude/skills/fila-e-dossie/SKILL.md:36.
- VEZ: conforme. Preserva a prioridade do produto e emenda expressamente a separação dos pousos. .claude/skills/paradas-e-avais/SKILL.md:55; app/docs/LEIS.md:133; x_1:11-13.

**b)** Os cinco campos estão presentes em x_3:1-5. O desligamento por `git revert` atende ao literal do aval.

**c) Observação 1.** Nenhum cadastro geral obrigatório identificado. Selos novos `test_*.sh` são descobertos automaticamente e, sem entrada no mapa, rodam sempre. O teste do mapa inclusive cobra os 61 registros atuais. bin/suite_impacto_host.sh:21; bin/selos_pouso.py:41-77; bin/tests/test_selos_pouso.sh:102.

**d) Observação 2.** Cumpre ambos se abrir a trava sem truncar, mantendo o mesmo arquivo. O `exec 8>` de x_5:9 trunca. A abertura com `>>` preserva o conteúdo. Estado atual da trava [nao verificado].

**e) Observação 3.** Regravar `bin/tests/claude_md_linhas.ref` no mesmo commit, incluindo o hash da linha nova. Custa uma linha adicional. bin/tests/test_claude_md_regras_preservadas.sh:120-140.

A tabela ONDE MORA CADA BLOCO só precisa mudar quando um bloco muda de arquivo. CLAUDE.md:364-366.

**Demais observações**

4. Na montagem, rodar os selos de import tardio e censos existentes em cada elo antes da inteira. app/docs/CORTES.md:4120.
5. A sessão deve colher o recibo da conferência pelo escritor existente antes do construtor. bin/disjuntor.py:3395-3396.
6. Registrar o primeiro efeito real com arquivo e hora. As três primeiras provas previstas atendem a essa obrigação. .claude/skills/raias-e-pouso/SKILL.md:68-72; x_1:17.
7. Anexos considerados pelo texto fornecido. Hash, medidas de produção, literal dos cortes ausentes e situação atual das vagas [nao verificado].

## 01/01 10:17 · sessao f5edb7642c35 · - · - · origem=Ronald (tmux)

A ficha pode seguir o modelo existente sem alterar CSS compartilhado. Cabeçalho com `h1` e `p` como em `app/templates/core/_gestao_campo_pessoa.html:3-4`, quadros `hx-card` com título `h2.hx-card-title`, tabela `hx-table-modelo`, campos `hx-campo-filtro` e botões `hx-btn hx-btn-primary` / `hx-btn`. As classes antigas de título e quadro não têm regra nas duas cascas atuais (`app/templates/base.html:17`, `app/templates/base_app.html:17`, `app/static/css/hasner-ponto.css:298-301,342-390,413-475`).

A barra admite itens sem endereço, ação ou atributos. A ficha deve neutralizar localmente `cursor`, `transition`, `transform` e `box-shadow` dos estados de interação (`app/templates/core/_barra_gestao.html:64-73`, `app/static/css/hasner-ponto.css:565-578`).

Contagem de estilos confirmada por ocorrências: 110, dos quais 16 nos blocos completos de mapa e calendário e oito nos respectivos miolos. A quantidade efetivamente retirada depende do diff [nao verificado]. (`app/templates/colaboradores/detalhe.html:93-106,202-230`).

Nenhuma lacuna de lei de aparência identificada. A autorização específica consta no anexo fornecido e as medidas estão definidas em `app/docs/CORTES.md:4567-4577`, `app/docs/LEIS-UI.md:203-227`. A prova nas duas cascas é exigida por `.claude/skills/front-ui/SKILL.md:14-17`.

## 01/01 10:17 · sessao 5ec8265d5e01 · - · - · origem=Ronald (tmux)

**Nenhuma saída alternativa demonstrada.**

- Calendário e gaveta exigem escolher o colaborador. App/colaboradores/views.py:2249-2264,3294-3302.
- Ausências consulta registros com efeito sobre o dia. App/ponto/views.py:2216-2248; app/ponto/services/dia_decidido.py:514-533.
- Avisos da exportação aparecem somente após gerar TXT. App/folha/views.py:362-393.
- Push DP exige ficha e inscrição ativa. As 17 contas DP não tinham ficha na sonda de 29/12. App/chamados/push_utils.py:12-26,64-86; app/docs/BACKLOG.md:3140.
- A ficha possui bloco Pautas, mas o contexto não fornece `pautas_do_colab`. O helper está sem chamada. App/templates/colaboradores/detalhe.html:108-125; app/colaboradores/services/detalhe.py:119-140; app/pautas/services.py:492-497.
- Fio e Resolver não fornecem pautas ancoradas aos respectivos templates. App/chamados/views.py:1110-1145; app/chamados/views_resolver.py:505-527,609-632.
- Abrir a ficha não marca Pauta lida. O clique no rótulo no Copiloto envia POST específico, aceito para destinatário. App/templates/core/_copiloto.html:564-578; app/pautas/services.py:245-260. Motivo humano das zero leituras [nao verificado].

## 01/01 10:16 · sessao 69d6119ebfc1 · - · - · origem=Ronald (tmux)

Leis, molde de navegador e casos RED enviados ao agente principal, com referências. Nenhuma pergunta de lei identificada. CLAUDE.md:197-207, app/docs/LEIS-UI.md:203-227.

## 01/01 10:16 · sessao 3bc9036afb86 · - · - · origem=Ronald (tmux)

**e) Editar e Vincular**

- Gaveta usa `/colaboradores/<cid>/editar/` e `/colaboradores/vincular/?q=<nome>`; `irComRetorno` acrescenta `next` com caminho e query da página atual. `app/templates/colaboradores/partials/painel_colaborador.html:154-176`, `app/templates/core/_drawer_generico.html:103-107`, `app/colaboradores/urls.py:19,60`.
- Na ficha, usar links reais com `{% next_para ... %}` e `q=colaborador.nome` no Vincular, preservando a ficha atual, incluindo `de`, `ate` e origem anterior. `app/core/templatetags/nav_extras.py:60-106`.
- Ambos os destinos exigem login e `editar_cadastro`, redirecionando ao dashboard quando negado. `app/colaboradores/views.py:93-97,1503-1508`.
- A ficha já exige `ver_cadastro`. Acrescentar `pode_editar_cadastro=tem_acao(request.user,'editar_cadastro')` ao contexto da própria view. A primeira chamada carrega todas as permissões e a segunda aproveita o cache do mesmo usuário. `app/colaboradores/views.py:557-568`, `app/colaboradores/mixins.py:348-366`, `app/escala/tests/test_horarios_por_dia.py:273`. Expectativa de zero consultas adicionais, contagem executada [nao verificado].
- RED com duas contas comuns, ambas com `ver_cadastro`, somente uma com `editar_cadastro`. Conferir presença dos botões, URLs, volta com filtros e recusa nos destinos. Medir consultas antes e depois com `CaptureQueriesContext`, conforme molde `app/colaboradores/tests/test_e4cal_l1_calendario_le_o_d4.py:230-237`.
- Preservar o único botão Voltar da ficha, cobrado com origem Inteligência, query completa e fallback para origem externa. `app/core/tests/test_setas_voltar_origem.py:262-292`.

## 01/01 10:16 · sessao 7911e14e8b09 · - · - · origem=Ronald (tmux)

- O formulário GET envia `empresa`, `status` e `praca` pelo campo oculto. `fpPick` só atualiza o PK e o nome, fechando a lista. Mudar empresa ou situação já aplica a praça pendente. `app/templates/colaboradores/postos.html:31-46`, `app/templates/core/_filtro_praca.html:3-35`.
- Acrescentar `name="q" data-volta-campo="q"` à busca. Colaboradores conserva a palavra pelo GET. A peça comum de retorno já restaura o valor da URL e dispara `input` nas duas cascas. `app/templates/colaboradores/lista.html:47`, `app/templates/core/_posicao_volta.html:134-142`, `app/templates/base.html:407`, `app/templates/base_app.html:155`.
- Postos continua buscando no navegador, por `data-row-text`, com debounce, minúsculas e acentos preservados. `app/static/js/hasner-table.js:19-21,233-246`, `app/templates/colaboradores/partials/_postos_tabela.html:14`.
- Limpar aponta para `colaboradores:lista_postos`, sem parâmetros e sem `q`, e exclui somente `order` da preferência `hx.table.v2:postos`. A página reinicia em zero por recarga, 50 registros por vez. `app/colaboradores/views.py:885-911`, `app/static/js/hasner-table.js:46-85,105-111,285-301`.
- O teste molde seleciona praça por mouse inclusive quando testa os demais controles por teclado. `app/colaboradores/tests/test_lista_no_modelo.py:19-22,48-50`.

## 01/01 09:26 · sessao c81dcf96f306 · O280 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/ponto/calculador/lavratura_dia.py:95

Construção entregue na cópia da BASE `0e7282e7a5dc07c5609c7ec36750e9a6ed967f2a`, pendente de certificação pela sessão.

## R-1 a R-5

- **R-1.** O resto é calculado uma única vez, após a tolerância. O descoberto, a causa de excedente e o furo passam pela mesma medida. `app/ponto/calculador/lavratura_dia.py:95-103`.
- **R-2.** O corte compara o módulo do resto em segundos, com precisão de nove casas decimais exclusivamente na comparação. Um segundo inteiro é preservado. `app/ponto/calculador/lavratura_dia.py:97-101`.
- **R-3.** B11 voltou à tabela original, incluindo o segundo cadastro e a conferência do crédito do dia seguinte. `app/ponto/tests/test_v3_lavratura_dia.py:126-145`.
- **R-4.** Seis casos com segundos foram acrescentados aos gabaritos. `app/ponto/tests/test_v3_lavratura_dia.py:74-81`.
- **R-5.** Os valores esperados dos gabaritos anteriores foram preservados no diff. Igualdade em execução [nao verificado].

## Contas e RED esperado

Valores em minutos, calculados pela aritmética da BASE em `app/ponto/calculador/lavratura_dia.py:89-94`.

| Caso | Trabalho | Tolerado | Resto na BASE | Esperado |
|---|---:|---:|---:|---:|
| Saída 16:59:57, HE recusada | 479,95 | 0,05 | +1,136590821460004e-14 | 0 |
| Saída 17:00:03, HE recusada | 480,05 | −0,05 | −1,136590821460004e-14 | 0 |
| Saída 16:59:57, sem decisão | 479,95 | 0,05 | +1,136590821460004e-14 | 0 |
| Saída 17:00:03, sem decisão | 480,05 | −0,05 | −1,136590821460004e-14 | 0 |
| Entrada 08:00:03 | 479,95 | 0,05 | +1,136590821460004e-14 | 0 |
| Volta 13:00:01 e saída 16:54 | 473,98333333333335 | 0 | 0,01666666666665151 | Mesmo valor |

Referência dos casos `app/ponto/tests/test_v3_lavratura_dia.py:74-81`.

- **Saída antecipada e entrada atrasada.** `480 − 479,95 − 0,05`. Na BASE, descoberto positivo e furo verdadeiro.
- **Saída posterior.** `480 − 480,05 + 0,05`. Na BASE, descoberto zero, furo falso e causa indevida de `1.13659e-14 min excedentes`.
- **Saída posterior sem decisão.** A janela ativa no cenário permite medir os três segundos fora da janela e reconhecê-los pela tolerância, com HE zero. `app/ponto/calculador/noturno.py:75-82`.
- **Limite.** `480 − (240 + 14039/60) − 6 = 0,01666666666665151`. A antecipação de seis minutos excede a tolerância por marcação. O resto equivale a um segundo, preservado pelo corte. `app/ponto/tests/test_v3_lavratura_dia.py:80-81`.
- **HE recusada de 40 minutos.** `480 − 520 = −40`. A causa de excedente permanece exigida. `app/ponto/tests/test_v3_lavratura_dia.py:82`.

A execução desses casos na BASE e na cura permanece [nao verificado].

## B11

A conta é `235 + 235 = 470`. Com tolerado de 10, a identidade fecha em 480.

Conferências anteriores preservadas e restauradas em `app/ponto/tests/test_v3_lavratura_dia.py:126-145`:

- Previsto 480, realizado e trabalho 470.
- Abono, falta, atraso, antecipada, descoberto, extra e crédito zero.
- Tolerado 10, furo falso e identidade 480.
- Segundo cadastro exercitado e crédito zero no dia seguinte.

## Quatro mutantes para a sessão

| Defeito | Trecho literal → troca | Caso que deve cair |
|---|---|---|
| Furo indevido | `descoberto != 0` → `residuo is None or residuo > tolerado` | `segundos -3`, teste de complementos | [nao verificado]
| Excedente indevido | `and resto < 0:` → `and residuo < tolerado:` e `{-resto:g}` → `{tolerado-residuo:g}` | `segundos +3`, teste de complementos | [nao verificado]
| Corte de um minuto | `round(abs(resto)*60, 9) < 1` → `round(abs(resto)*60, 9) < 60` | `segundos limite`, teste de complementos | [nao verificado]
| Crédito no dia seguinte | `credito = soltos.get(dia, 0)` → `credito = soltos.get(dia, 0) or sum(abs(v) for d, anterior in pontualidade.items() if d < dia and anterior.tolerada for _, v in anterior.variacoes)` | `B11`, crédito esperado zero, mutante entrega 10 |

Sítios dos mutantes `app/ponto/calculador/lavratura_dia.py:63,97,100-102`. Conferências em `app/ponto/tests/test_v3_lavratura_dia.py:105-109,145`. Captura efetiva dos quatro mutantes [nao verificado].

## Teto conferido

| Diff | Adições | Teto |
|---|---:|---:|
| `lavratura_dia.py` | 7 | 8 |
| `test_v3_lavratura_dia.py` | 15 | 15 |

`git diff --numstat HEAD` confirmou os números. Sintaxe AST válida, `git diff --check` limpo e maior linha adicionada com 156 colunas.

LEI-AKITA: origem=app/ponto/calculador/lavratura_dia.py:95, testemunha=dia e pontas julgadas, RED=test_v3_lavratura_dia, quem-mais-le=app/ponto/management/commands/diff_calculador.py:99, juizes novos=0, padrao=Single Source of Truth.

**Pendente de prova:** RED executado, mutantes, lint, suíte, igualdade financeira e leitura final do opus [nao verificado]. [nao verificado]

## 01/01 09:23 · sessao b8b73717ed42 · DESCARTADAS-SEM-LEITOR · leitura · origem=Code

RESUMO: Pauta DP é a saída adequada, mas o agrupamento precisa de ajuste | proximo: conferir o teto antes de construir | onde: app/pautas/services.py:216

**1. Censo das saídas existentes**

- **Pauta DP:** setor DP ativo recebe contador na barra superior e no Copiloto. Qualquer staff pode consultar a aba. Destinatário fecha, autor cancela. Chave por assunto depende do emissor. `app/pautas/services.py:263-339,345-423`
- **Sino:** cobra o colaborador pela Central de Atendimento, com contador e registro de cobrança. Inadequado. `app/chamados/services/cobranca.py:140-198`
- **Painel Gestão:** direito `ver_dashboard_gestao`, listas e contagens derivadas dos fatos existentes. A regularização resolve o fato na origem. `app/core/views.py:184-230`
- **Painel Inteligência:** mesmo direito, contador global, qualquer gestor autorizado marca como lido. Chave por tipo, pessoa e dia, sem trava de concorrência. `app/inteligencia/views.py:148-149,434-455`, `app/inteligencia/management/commands/gerar_alertas.py:22-40`
- **E-mail:** destinatários DP, contador, fechamento, deduplicação e entrega [nao verificado].
- **Push:** setores DP ativos e grupos legados. Exige ficha de colaborador e assinatura ativa. Registro de nenhuma conta de gestão alcançada. `app/chamados/push_utils.py:20-26,64-86`, `app/docs/BACKLOG.md:3140-3141`
- **Chamado:** Central de Atendimento, contador, fechamento pelo gestor e chave por pessoa e ocorrência. Pode gerar cobrança ao colaborador. `app/chamados/models.py:506,930-1038`, `app/templates/base.html:162-174`
- **Cadastro x Realidade:** direito `ver_escala`, empresas visíveis, contagem por ocorrência. Resolvido pela correção na origem. `app/escala/views.py:935-957`, `app/templates/escala/cadastro_x_realidade.html:8-29`
- **Aviso Folha:** aparece na exportação, expira no navegador e informa retenções existentes. A Pauta de pré-fechamento tem chave por empresa, competência e dia. `app/folha/views.py:362-393`, `app/folha/management/commands/pre_fechamento.py:85-113`

**2. Escolha — Pauta DP**

- Remetente TI pelo usuário-sistema, destinatário DP, sem prazo. A porta existente grava texto, trilha e contador. `app/pautas/services.py:72-93,176-212,400-423`
- Serve para informar sem criar cobrança ou retenção de folha. A entrega efetivamente lida em produção permanece [nao verificado].
- Falta complementar com segurança uma pauta sem prazo. O complemento atual exige `prazo.isoformat()`. `app/pautas/services.py:216-230`

**3. Sítio e portas**

- Decisão única em `app/api/hora_do_aparelho.py:124-153`. Acima de 48 horas retorna hora da chegada, hora do aparelho e `antigo_demais`. Exatamente 48 horas é aceito.
- API do aplicativo e fila do site chegam pelas duas cascas. `app/api/views.py:532-534`, `app/api/views_core.py:511-513`, `app/static/pwa.js:150-176`
- Site clássico online usa hora do servidor. A antiga porta offline devolve 410. `app/ponto/services/triagem_batida.py:636-646`, `app/ponto/views.py:432-442`
- Duplicata de mesmo tipo pode sair antes da gravação, pela janela de cinco minutos. A porta única também reutiliza batida existente ou recusa colisão de tipo oposto. `app/api/views.py:554-570`, `app/ponto/registro_batida.py:188-229`
- Nos dois pontos há pessoa, hora do aparelho, hora da chegada e tipo original. Quando existe outra marcação, há também sua hora gravada.
- Chamar o aviso antes do retorno da duplicata e depois de `registrar_batida`, nas duas cascas, mediante `on_commit(robust=True)`. `app/api/views.py:678-710`, `app/api/views_core.py:662-694`, `app/chamados/services/acoes_chamado.py:138-144`

**4. Agrupamento proposto**

- Âncora colaborador, marcador de assunto e dia da chegada. Chave individual pela pessoa, hora completa do aparelho normalizada e tipo original.
- Reenvio consulta todo o histórico, inclusive pautas fechadas. Precedente em `app/chamados/services/fabrica_da_celula.py:251-284`.
- Entrada e saída em processos diferentes usam a trava existente do colaborador antes de procurar ou escrever. Acrescentam uma linha cada, na mesma pauta viva. `app/chamados/services/fabrica_da_celula.py:399-445`
- Se já lida, restabelecer o contador de não lidas. Se fechada, criar outra somente com o fato novo. Atualização condicionada a continuar viva, dentro do service.
- Limite de 500 caracteres. Se exceder, abrir continuação preservando todas as linhas. `app/pautas/models.py:89`, `app/pautas/services.py:208`

**5. Texto proposto**

- `colNNN — Batida recebida após 48 horas. Gravada: DD/MM HH:MM:SS. Aparelho: DD/MM HH:MM:SS.`
- Quando reutilizada: `colNNN — Nova batida não gravada. Já havia: DD/MM HH:MM:SS. Aparelho: DD/MM HH:MM:SS.`
- A âncora abre a ficha e seu calendário. Correção pelo Atendimento → Regularizar batidas → Corrigir batida existente. `app/templates/core/_copiloto.html:564-578`, `app/templates/chamados/regularizacao_editar.html:45-63`
- A regularização exige direito de supervisão ou gestão geral. A permissão efetiva do DP em produção está [nao verificado]. `app/chamados/views_regularizacao.py:19-23`

**6. Leis e selos**

- L-099 entrega problemas de batida ao admin. L-030 protege a batida. L-113 retira Pauta como condição prévia. `app/docs/LEIS.md:124,78,160`
- P13, P2b e L1 preservam escritor único, pauta viva e contador. `app/pautas/tests/test_contract_um_escritor.py:37-84`, `app/pautas/tests/test_selo_p2b_vivas.py:55-157`
- Alterar apenas uma casca derruba paridade. Acrescentar callback dentro da porta de gravação derruba sua contagem exata. `app/api/tests/test_contract_paridade_kernels.py:26-38`, `app/ponto/tests/test_selo_chokepoint_escrita.py:301-346`
- Catálogo de chamados e mapa de rótulos semanais ficam fora deste emissor. `app/chamados/tests/test_f4_catalogo.py:33-49`, `app/pautas/tests/test_contract_rotulo_declarado.py:27-77`. Selo de contagem geral de emissores Pauta [nao verificado].

**7. Conta estimada, sem construção**

- Produto: `api/views.py` 3, `api/views_core.py` 3, `api/hora_do_aparelho.py` 7, `pautas/services.py` 23. **36/30** [nao verificado].
- Testes: `api/tests/test_o204_hora_do_aparelho.py` 32, `pautas/tests/test_atomicidade_contador.py` 18. **50/50** [nao verificado].
- RED propostos: três dias de atraso, limite de 48h, reenvio, concorrência com duplicata, pauta fechada, falha do aviso preservando a batida. Execução [nao verificado].
- Mão dupla pelos arquivos. Concorrência exige verificador, mutantes, censo e opus final. `CLAUDE.md:163-178`

**8. Contraexemplos**

- Pessoa errada: usar o colaborador autenticado e sua âncora. `app/api/views.py:413-445`
- Hora errada: conservar os dois instantes retornados e distinguir batida criada de reutilizada. `app/api/hora_do_aparelho.py:124-153`
- Aviso demais: filtrar exclusivamente `antigo_demais`, deduplicar pelo histórico e serializar por pessoa. `app/chamados/services/fabrica_da_celula.py:399-445`

**Conclusão:** Pauta DP é a escolha. O teto de produto ainda não está demonstrado. As 12 batidas anteriores permanecem na lista fornecida, conforme o aval do item 6, sem reemissão. Anexos locais [nao verificado].

## 01/01 09:22 · sessao d2e3556ae548 · O280 · leitura · origem=Code

RESUMO: falta uma resposta mensal completa e independente do v2 | proximo: concluir 8, 9 e 10 e aprovar os contratos | onde: app/docs/CORTES.md:4994-5010

**O280 — CONTRATO DAS FATIAS 11 E 12**

Referências abreviadas: C = `app/ponto/calculador/`, S = `app/ponto/services/`, B = `app/ponto/tests/test_o280_bateria_da_lei.py`, M = `app/ponto/models.py`, L = `app/docs/LEIS.md`, CT = `app/docs/CORTES.md`.
Os anexos foram considerados conforme fornecidos. Aprovação dos patches guardados, execução dos testes e situação atual da produção [nao verificado]. [nao verificado]

## A. FATIA 11 — FECHAMENTO DO MÊS

**A1. Inventário dos campos.** FM = FechamentoMensal, DP = DiaPago. Campo comum aparece uma vez, identificado pelos dois modelos. F indica a fatia que fornece a resposta.

| Campo | Modelo | Origem e obrigação da 11 |
|---|---|---|
| id | FM/DP | NAO SAI DE NENHUMA. Identidade da persistência. S/fechamento.py:2266 |
| colaborador | FM/DP | Entrada do cálculo e universo da competência. S/fechamento.py:511 |
| mes | FM/DP | Entrada, janela da empresa. M:322,413 |
| ano | FM/DP | Entrada, janela da empresa. M:323,414 |
| horas_trabalhadas | FM/DP | F3/F7 trabalho, F8 destinação das folgas. F11 acrescenta órfãos pela jornada. S/fechamento.py:1022-1098,1262-1272 |
| horas_noturnas | FM/DP | F7 minutos legais, com a régua de cada dia e parcelas da F8. C/noturno.py:145-146 |
| horas_extras | FM | F8 e F9, soma de HE50 e HE100. S/fechamento.py:1235-1254 |
| horas_extras_50 | FM/DP | F8 cotas diárias e F9 excedente semanal devido. CT:4995-5001 |
| horas_extras_50_noturna | FM/DP | F7/F8 e recorte noturno da HE semanal da F9. CT:4995-4996 |
| horas_extras_100 | FM/DP | F8 cotas de 100%, incluindo dobra. CT:4993-4994, S/fechamento.py:1253 |
| horas_extras_100_feriado | FM/DP | F8 dobra, subconjunto da HE100. S/dia_pago.py:236-261 |
| horas_extras_100_noturna | FM/DP | F7/F8 parcela noturna da HE100. S/fechamento.py:1255-1257 |
| horas_folga_trabalhada | FM/DP | F8 classificação da folga com escala certa. C/regras.py:390-396 |
| horas_atraso | FM/DP | F5/F10 atraso líquido do crédito no próprio dia. C/pontualidade.py:139-152 |
| horas_saida_antecipada | FM/DP | F5/F10 antecipada líquida. C/pontualidade.py:139-152 |
| horas_falta | FM/DP | F10 falta decidida pelo previsto do dia. L:122, anexo x_6 |
| horas_intra_indenizada | FM/DP | F6 indenizado, transportado pela F10. C/intrajornada.py:81-89 |
| horas_reflexo_dsr | FM/DP | F9, ajuste da competência. CT:4987,4997 |
| saldo_banco_horas | FM/DP | **NAO SAI DE NENHUMA.** Banco retirado da F9. Falta resposta própria. CT:4998,5003 |
| minutos_abonados | FM/DP | F10 abono limitado ao previsto descoberto. S/dia_pago.py:386-421 |
| minutos_previstos | FM/DP | F4/F10 previsto exigível, respeitando supressões. L:75, S/dia_pago.py:405-418 |
| minutos_realizados | FM/DP | F10 realizado da grade, com limite por dia. S/dia_pago.py:386-421 |
| turnos_abertos | FM | F2 abertos e sobras. F11 aplica o juiz existente. S/fechamento.py:1291-1297 |
| dias_previstos | FM | F4/F10, quantidade de dias do mapa exigível. S/fechamento.py:1363 |
| dias_incertos | FM | F4 causas de cadastro. Falta provar a contagem equivalente de âncoras incertas. S/fechamento.py:1364-1365 |
| motivos_espelho | FM | NAO SAI DE NENHUMA. Compor pelo juiz existente. app/folha/export.py:1574 |
| causa_espelho | FM | NAO SAI DE NENHUMA. Aplicar classificar_causa aos fatos compostos. app/folha/causas.py:40 |
| previsto_em | FM | NAO SAI DE NENHUMA. Carimbo do previsto. S/fechamento.py:1366,1379 |
| derivado_em | FM | NAO SAI DE NENHUMA. Carimbo da persistência. S/fechamento.py:1403 |
| semanas_dsr_ok | FM | F9, semanas com descanso devido. CT:4987 |
| semanas_dsr_perdido | FM | F9, uma perda por semana com falta injustificada. CT:4997 |
| inconsistencias | FM | NAO SAI DE NENHUMA. Falta composição das anomalias e tratamento do mês sem movimento. S/fechamento.py:1380-1388 |
| status | FM | NAO SAI DE NENHUMA. Fato administrativo. M:415 |
| aprovado_por | FM | NAO SAI DE NENHUMA. Ato de aprovação. M:476 |
| aprovado_em | FM | NAO SAI DE NENHUMA. Ato de aprovação. M:480 |
| observacao | FM | NAO SAI DE NENHUMA. Fato administrativo. M:481 |
| criado_em | FM | NAO SAI DE NENHUMA. Carimbo da persistência. M:483 |
| atualizado_em | FM | NAO SAI DE NENHUMA. Carimbo da persistência. M:484 |
| data | DP | F2 dia julgado da jornada, nulo no ajuste. M:324 |
| tipo | DP | F11 distingue dia e ajuste da competência. M:326 |
| versao | DP | NAO SAI DE NENHUMA. Identidade do calculador. M:327 |
| furo_apurado | DP | F10 furo encerrado, preservando os três estados. M:374, S/dia_pago.py:165-167 |
| versao_motor | DP | F4 fornece a régua. F11 deve produzir sua impressão sem instanciar v2. app/core/regua_cct.py:463 |
| versao_dna | DP | NAO SAI DE NENHUMA. Carimbo da célula utilizada. M:380 |
| evento_origem | DP | NAO SAI DE NENHUMA. Identidade da chamada. M:381 |
| detalhe | DP | F5/F8/F10 e F11. Crédito, falta, folga-feriado, folga sem escala, órfãos, causas e procedência. S/dia_pago.py:267-366 |
| lavrado_em | DP | NAO SAI DE NENHUMA. Carimbo da futura lavratura. M:385 |

**A2. Portas únicas e composição**

- Jornada, pares e batidas apuráveis entram por `carga_dia_e_pares` e `dia_e_pares_dos_juizes`. O destino vem de `Turno.data_turno`. C/dia_e_pares.py:17-107.
- Cadastro entra por `cadastro_dos_dias`, com vínculo, célula, marcos, feriado, carga semanal e convenção por vigência. C/cadastro.py:27-90.
- Decisão de HE entra pela carga de decisões vigentes da F2 e pela janela julgada da F3. Recusa, ausência de decisão e consulta indisponível são estados distintos. C/dia_e_pares.py:85-107, C/pausa_janela.py:46-149.
- Ausências e créditos entram por `carga_creditos_v3`, completada pela F10 com justificativas aprovadas, falta descontável e atribuição de parcial à jornada. C/pontualidade.py:20-42, anexo x_6.
- Usar o universo e a janela oficiais. Carregar semanas completas nas bordas, admitidos, desligados e dias sem batidas. S/fechamento.py:511-572, app/ponto/janelas.py:66, CT:4987.
- Hoje o fechamento consulta novamente batidas, ausências, justificativas, vínculo, faltas, créditos e grade. A 11 consome os fatos já carregados, inclusive para os motivos de retenção. S/fechamento.py:869-919,1181-1184,1280-1368.
- Substituir a composição financeira de `apurar_por_fatia`. Órfão entre vínculos conserva trabalho cru, sem adicional presumido. Ausência completa de vínculo fica com causa de cadastro. Eliminar a segunda passagem do v2 e a atribuição pela data civil. S/fechamento.py:167-250,1022-1098.

**A3. Resposta e escrita**

Uma porta em `C/fechamento.py` (proposta) devolve mensal completo, dias, ajuste, pendências e procedência, tudo em memória. Quem chama é a bateria e `diff_calculador`. O modo atual `somente_leitura=True` combinado com `lavrar_dias_pagos=True` grava dias, portanto é inadequado. S/fechamento.py:755,1461, CT:3933.
A resposta precisa representar valores desconhecidos explicitamente. Os modelos numéricos têm default zero e a lavratura atual pode absorver valor ausente como zero. M:331-344,417-433, S/dia_pago.py:350.

**A4. Casos pela regra, a escrever antes do código**

Base dos exemplos: competência civil 02/2027, CLT 5x2 de 42h, sem feriados, 08–12/13–17:24, 20 dias de 504 min. Contas em minutos de folha. CT:4987,5001, L:138.

1. **Comum:** 20 dias completos, previsto e trabalho = 20 × 504 = 10.080, quatro semanas de descanso devido, extras e descontos zero. B:1364 cobre previsto, falta a composição mensal nova.
2. **Extra autorizada, recusada e indecisa:** três saídas às 19:24 na mesma semana. Trabalho = 10.440, HE50 confirmada = 120, recusada = 0, pendente = 120. Reflexo confirmado = 120/6 = 20. Sem duplicação semanal. B:2757,5405 cobre partes, falta mês completo. L:117, CT:4987.
3. **Falta, atestado e parcial:** um dia de falta decidida, um atestado integral aprovado, um dia 10–12/13–17:24 com abono 08–09. Trabalho = 8.952, falta = 504, abono = 564, atraso = 60. Soma = 10.080. Perde um descanso. B:2291,6881,6918 cobre partes. L:89,113,122, CT:4987.
4. **12x36 com feriado:** 14 plantões 07–12/13–19, um feriado previsto. CLT, previsto e trabalho = 9.240, dobra = 0. Convenção com dobra expressamente cadastrada, HE100 feriado = 660, reflexo dessa dobra = 0. B:1464,6322,6442 cobre variantes diárias. Média mensal pendente. CT:4999, L:869.
5. **Noturno prorrogado:** 20 jornadas CLT comum 22–02/03–06, previsto/trabalho = 8.400 relógio, noturno legal = 8.400 × 8/7 = 9.600. Controle sem trabalho na madrugada conserva somente a janela devida. B:1776,4521 cobre prorrogação. L:85-86, CT:4989.
6. **Semana atravessando o mês:** 29/03–04/04, extra autorizada de 120 min em 30/03, dias restantes normais. Março = 23 × 504 + 120 = 11.712 trabalhados. Abril = 22 × 504 = 11.088, reflexo de 20 no domingo 04/04. Extra diária permanece em março. B:1596 cobre reflexo antigo, falta a fronteira. CT:4987,5001.
7. **Admissão e desligamento:** admissão 08/02, saída 21/02, dez dias completos = 5.040 previstos e trabalhados. Zero movimento posterior. B:2491 cobre vigência, falta mês com os dois limites e rescisão. app/folha/export.py:58.
8. **Troca de escala:** 5x2 até 14/02, 12x36 a partir de 15/02. Previsto = 10 × 504 + 7 × 660 = 9.660. Um plantão 07–19 cumprido 08–12/13–17 gera 60 de atraso e 120 de antecipada, trabalho mensal = 9.480. B:2018 cobre troca, falta a composição nova.
9. **Isento de ponto:** art. 62, mês sem batidas, zero falta, furo e HE de ponto, nenhum evento de ponto no TXT. Prontidão não aplicável. Caso específico na bateria [nao verificado]. S/fechamento.py:496, app/folha/export.py:494-496.
10. **Dia em dúvida:** 19 dias completos e um com 08–12 sem retorno. Previsto = 10.080, trabalho conhecido = 9.816, saldo de 264 em dúvida. Nenhum desconto automático. B:2300,6900 cobre abertos, falta o mês com saída no almoço. CT:4990, L:122.
11. **Órfão na virada:** acrescentar um par fechado de 120 min durante buraco entre vínculos, na jornada jul­gada. Trabalho mensal aumenta 120, adicional presumido zero. B:2491 cobre órfão, falta prova na fronteira da competência. S/fechamento.py:1022-1098.

**A5. Propriedades fixas**

Cada rubrica mensal resulta da soma dos dias e do ajuste. HE noturna e feriado são subconjuntos, sem duplicação. Arredondar na apresentação. Semana atribuída ao domingo conserva a origem de cada minuto. L:115,138, CT:4987, S/dia_pago.py:369-381.
Mesmos fatos e mesmo instante dão a mesma resposta, inclusive com batidas embaralhadas. Alterar realizado não altera previsto. B:1364,5674-5745. Provar essas propriedades também na composição da F11.

## B. FATIA 12 — IMPACTO E PAPEIS

**B1. Medida única**

- Completar a rota de `diff_calculador` para chamar a F11. Hoje imprime resultados parciais, exclui pessoas sem mensal, rubricas indeterminadas e competências guardadas. app/ponto/management/commands/diff_calculador.py:69-99,121-154,583-674.
- Medir todas as competências abertas atingidas, incluindo 11 e 12/2026 e 01/2027. Situação atual de cada empresa [nao verificado]. CT:424.
- Publicar por competência, empresa, colNN e rubrica o gravado, candidato e diferença em minutos/horas. Contar pessoas distintas, aumentos, reduções, total líquido, ausentes e indeterminados. Incluir os ajustes e datas de falta. L:124,138.
- Classificar cada diferença pela regra e pelo dono existente, `dono_da_divergencia`. ESTRUTURA vira correção de código. CADASTRO e BATIDA vão à lista do DP. app/ponto/management/commands/e6_oraculo.py:54-116,195-213, L:124.
- A medida semanal fornecida, 54 pessoas, 117 semanas e 10.756 min, tem parcelas que somam 10.757. Dedução da HE diária efetivamente comprovada [nao verificado]. app/docs/RELATO.md:32343.
- O confronto v2 × v3 ocorre uma vez como impacto, nunca como aprovação do calculador. A validação é pela regra. L:138.

**B2. Os papéis e seus leitores**

Na F12, exercitar os leitores reais com a resposta candidata da F11 em testes. A autoridade paga só troca na F13. CT:3924-3933. [nao verificado]

- **Espelho:** lê DiaPago, rubricas e total pago, com tratamento de linha ausente. Passará a ler a mesma resposta diária nova. S/espelho.py:125-142,868-873.
- **TXT Domínio:** monta eventos do mensal, datas de falta e catálogo homologado. Passará a receber o mensal candidato e faltas da mesma composição. app/folha/export.py:449-538,865-959.
- **Holerite:** recebe PDF externo do Domínio. Conferir recibo de teste contra TXT e rubricas, inclusive DSR apurado pelo Domínio. Recibo real fornecido [nao verificado]. app/holerite/motor.py:24-47,85-123, app/folha/tests/test_export_dsr_reflexo.py:1-38.
- **Rescisão:** lê dias da versão motor até o limite da rescisão, faltas e ajuste, pela montagem própria. Passará a receber os dias candidatos para o mesmo recorte. app/folha/services/rescisao_txt.py:100-208.
- **Telas, calendário, cartão e PDF:** leem mensal, DiaPago e total pago. Devem apresentar a mesma fotografia candidata. app/relatorios/cartao_pela_celula.py:59-152, app/relatorios/pdf_espelho.py:540, S/dia_pago.py:917-1010.

**B3. Prova e reprovação**

Repetir os casos A4 pelos leitores. Acrescentar rubrica 8069, HE noturna sem duplicação, dobra com intervalo suprimido, folga-feriado, férias com batida, isento, desligado e HE indecisa que retenha somente sua pessoa. app/folha/export.py:461-538,1078-1086,1186-1230,1455-1475.
Provar layout, códigos homologados, falta datada, rescisão parcial e final, dia sem lavratura e dia duplicado. app/folha/export.py:319-327, app/folha/tests/test_rescisao_txt.py:230-346.
Reprova se algum leitor discordar da resposta provada pela regra, perder ou duplicar rubrica, transformar dúvida em zero, alterar pago ou competência guardada, ou falhar em teste e defeito plantado. CT:3932-3933,5010, L:115,138. [nao verificado]
A prova de conservação do pagamento atual continua nas competências 10, 11 e 12/2026 e 01/2027, com mesmo banco e instante. CT:3933.

**B4. Entre a 12 e a troca**

F13 precisa de bateria verde, propriedades, F2B resolvida, reapontamento I25, esmeril independente publicado e zero aberto da O287. Preparar reversão e preservar fotografias e hashes das entregues. Transferir o juiz e o escritor num ato autorizado por `!`. app/docs/BACKLOG.md:1785,1796, app/core/juizes.py:1225, CLAUDE.md:39-60.

## C. TAMANHOS PROPOSTOS

**F11 — corrigir 240/150 para 350/280, quatro voltas.** Estimativa, [nao verificado]. A composição atual por vigência, órfãos e campos mensais ocupa corpos distintos em S/fechamento.py:167-446,1022-1098,1234-1388.

- 11a, composição financeira: C/fechamento.py (novo) 140, C/dia_e_pares.py 25, C/cadastro.py 20, C/lavratura_dia.py 20. Produto 205. B +155, `test_o280_fechamento.py` (novo) 45. Teste 200. Duas voltas.
- 11b, contrato mensal, diário e procedência: C/fechamento.py +50, S/dia_pago.py 35, S/fechamento.py 25, app/core/regua_cct.py 20, diff_calculador.py 15. Produto 145. `test_o280_fechamento.py` +80. Duas voltas. Banco de horas exige solução própria. CT:5003.

**F12 — corrigir 100/100 para 150/200, duas voltas.** Estimativa, [nao verificado]. Os leitores exigem provas distintas em app/folha/export.py:449-959 e app/folha/services/rescisao_txt.py:100-208.

- 12a, instrumento: diff_calculador.py 75, `test_o280_impacto.py` (novo) 50. Uma volta.
- 12b, papéis: S/espelho.py 20, app/relatorios/cartao_pela_celula.py 15, app/folha/export.py 15, app/folha/services/rescisao_txt.py 25. Produto 75. `test_o280_papeis.py` (novo) 105, `test_rescisao_txt.py` +45. Uma volta. A rodada de impacto fica depois das duas.

## D. DEPENDÊNCIAS

- F8 fornece cotas, dobra, folga e causas de decisão. Precisa fechar a equivalência do dia abonado com trabalho parcial. CT:4989-4993, anexo x_1, item 4a.
- F9 fornece excedente semanal líquido da HE diária, descanso e reflexo. Depende da F8. Banco segue fora. CT:4994-5003.
- F10 fornece dias sem pares, falta, abono, crédito, realizado e furo. Precisa fechar precisão de segundos, B11 e compatibilidade com F8. Anexos x_1, x_5 e x_6, integração [nao verificado].
- Antes dessas aprovações cabem o inventário, os casos pela regra, o desenho da resposta e o censo dos leitores em papel. Construção das duas aguarda aval. CT:5005-5010.

## E. DUAS PERGUNTAS DE LEI

1. **Média mensal da 12x36.** Portaria 2.041 art. 8 manda medir pelo mês. CCT PR000251 cl. 38 exclui o excedente semanal. CLT art. 59-A trata da compensação. Falta determinar base, limite mensal e efeito do excesso. Opção A, controle mensal com aviso jurídico. Opção B, pagar excedente mensal decidido conforme fórmula ainda a fixar. Recomendo A até parecer. CT:4987,4999, L:994.
2. **DSR do horista antes de 16/12/2026.** Lei 605 arts. 6–8 e L-026 não resolvem divisor e arredondamento na semana parcial. A Portaria nova só vale após o corte. Opção A, dividir 240 min de sábado por seis = 40. Opção B, dividir pelo único dia útil no vínculo = 240. Recomendo preservar a dúvida e obter parecer antes de pagar. CT:4997, app/docs/FILA.md:34-36.

## F. TRÊS RISCOS MAIS GRAVES

1. **Contar dinheiro duas vezes:** HE diária mais semanal, dobra mais HE100 ou noturna como rubrica independente. S/dia_pago.py:236-261, CT:5001.
2. **Atribuir à jornada ou vigência errada:** troca de vínculo, órfão ou virada do mês usando data civil, com aplicação da convenção errada. S/fechamento.py:1022-1098.
3. **Transformar falta de resposta em zero:** sumir com trabalho, falta, abono ou HE pendente e publicar um mensal aparentemente completo. S/dia_pago.py:350, S/fechamento.py:1374-1379.

Nenhum arquivo foi alterado, nenhum teste foi executado e nenhum banco foi consultado. [nao verificado]

## 01/01 09:22 · sessao 274944ed55f3 · - · - · origem=Ronald (tmux)

- Decisão única em `app/api/hora_do_aparelho.py:124-153`. Atraso maior que 48 horas retorna `(agora, ts_aparelho, 'antigo_demais')`. Exatamente 48 horas é aceito.
- Dois kernels reais, `app/api/views.py:532-534` e `app/api/views_core.py:511-513`. APK e fila PWA usam a API, site V2 online também. Site clássico online usa a hora do servidor e não chama o juiz do aparelho. `app/static/pwa.js:115,150-176`, `app/templates/ponto/bater_ponto_v2.html:386-418`, `app/templates/ponto/bater_ponto.html:499-543`, `app/ponto/services/triagem_batida.py:636-646,719-731`. Endpoint antigo aposentado com 410 em `app/ponto/views.py:432-442`.
- Gancho após gravar ou achar duplicata, antes dos retornos antecipados de cada kernel, via callback `on_commit(..., robust=True)`. Padrão existente em `app/chamados/services/acoes_chamado.py:138-144`.
- Dedup antecipado por mesmo tipo ±5 minutos (`app/api/views.py:554-570`), dedup por mesmo tipo ±60 s ou instante exato (`app/ponto/registro_batida.py:188-203`) e eventual colisão oposta (`:220-229`). Preservar o tipo original, anterior à reclassificação (`app/api/views.py:594-624`). Duplicata fornece a hora da marcação existente e a hora do aparelho do pedido. Colisão não gravada não deve ser narrada como criação.
- Correção existente em Atendimento → Regularizar batidas → Corrigir batida existente (`app/templates/chamados/fio_colaborador.html:19`, `app/chamados/urls.py:63-69`, `app/templates/chamados/regularizacao_editar.html:45-63`). Exige permissão de supervisão ou gestão geral e confirmação do colaborador (`app/chamados/views_regularizacao.py:19-23,107-132`, `app/chamados/utils.py:54-75`, `app/chamados/services/regularizacao_ext.py:126-167`). Direito efetivo do DP [nao verificado].
- L-030 e L-099 em `app/docs/LEIS.md:78,124`. Paridade dos kernels `app/api/tests/test_contract_paridade_kernels.py:26-38`. Uma chamada ao juiz por kernel e contrato de argumentos `app/api/tests/test_o204_hora_do_aparelho.py:232-290`. Guardas de recusa `app/api/tests/test_l030_selo_porta.py:66-105,159-178`.
- Pauta deve manter escritor e contador únicos (`app/pautas/tests/test_contract_um_escritor.py:19-58,69-84`, `app/core/tests/test_censo_escritas.py:306-307`). Não encontrei contagem global dos chamadores de `escrever` [nao verificado].
- Mão dupla se exclusivamente API e Pautas, mão única se tocar `ponto/`. Concorrência exige rito de revisão, opus, mutantes e censo em qualquer caso (`CLAUDE.md:163-178`). Nenhum teste executado. [nao verificado]

## 01/01 09:21 · sessao 47c240f92ec1 · - · - · origem=Ronald (tmux)

- Pauta DP é visível a todo staff. Badge, leitura e fechamento pertencem ao setor destinatário. Dedup histórico e trava já têm precedentes. `app/pautas/views.py:16-38`, `app/pautas/services.py:263-294,345-416`, `app/chamados/services/fabrica_da_celula.py:254-285,399-445`.
- Sino cobra o colaborador, com prazo e trilha. `app/chamados/services/cobranca.py:140-198`.
- Painel Gestão apresenta fatos derivados, com contador. Inteligência possui alertas persistentes, globais para `ver_dashboard_gestao`, deduplicados por tipo, colaborador e dia, mas sem trava. `app/core/views.py:184-230`, `app/inteligencia/views.py:41-45,148-149,434-455`, `app/inteligencia/management/commands/gerar_alertas.py:22-40`.
- E-mail ao DP [nao verificado]. O endereço existente serve ao solicitante GLPI. `app/chamados/views.py:75-78`.
- Chamado depende do motor, catálogo e premissa, podendo gerar cobrança. `app/chamados/models.py:930-1038`.
- Cadastro x Realidade exige `ver_escala`, apresenta assinaturas calculadas e ações de correção. `app/escala/views.py:935-957`, `app/templates/escala/cadastro_x_realidade.html:8,19-29`.
- Aviso Folha nasce no próprio ato de exportação ou de retenção. `app/folha/views.py:362-393`, `app/folha/portas_retencao.py:372-426`.
- Selos específicos: escritor Pauta e contador `app/pautas/tests/test_contract_um_escritor.py:35-84`, mapa de rótulos `app/pautas/tests/test_contract_rotulo_declarado.py:27-33,69-77`, catálogo de emissores Chamado `app/chamados/tests/test_f4_catalogo.py:33-49`, assinatura push `app/chamados/tests/test_pushdp_assinatura.py:8-28`, contagem exata de callbacks `app/ponto/tests/test_selo_chokepoint_escrita.py:302-310`.

## 01/01 09:21 · sessao 9593f8367cd8 · - · - · origem=Ronald (tmux)

**Pauta DP é a candidata, condicionada ao complemento seguro do texto.**

- Staff de setor DP ativo recebe contador próprio. Qualquer staff pode consultar a aba DP, porém somente destinatário pode marcar lida ou feita. Autor pode cancelar. `app/pautas/services.py:42-48,245-339`, `app/pautas/views.py:16-36`.
- Aparece na barra superior, aba Pautas → DP e ficha do colaborador. Contador soma não lidas, com prazo vencido separado. `app/templates/base.html:278-288`, `app/templates/core/_copiloto.html:64-69`, `app/pautas/services.py:400-423`.
- Escrita cria uma pauta nova, sem chave única por âncora. Há precedente de deduplicação pelo histórico inteiro, inclusive feitas e canceladas. `app/pautas/services.py:176-212`, `app/chamados/services/fabrica_da_celula.py:251-284`.
- Agrupamento exige complementar pela porta existente, que hoje chama `prazo.isoformat()` e portanto precisa aceitar prazo ausente. Limite de 500 caracteres. `app/pautas/services.py:216-230`, `app/pautas/models.py:90`.
- Serializar pedidos pela trava existente do colaborador, consultar histórico por aparelho+tipo original, complementar pauta viva não lida mediante atualização condicional. Se fechada, criar outra somente pelo novo fato. Precedente `app/chamados/services/fabrica_da_celula.py:398-446`.
- Pauta como pré-condição de qualquer ato foi revogada pela L-113. Evitar mecanismo novo de fila conforme `CLAUDE.md:179-183`, `app/docs/LEIS.md:160`.
- Selos P13 escritor único e L1 contador têm referência em `app/pautas/tests/test_contract_um_escritor.py:37-84`, P2b em `test_selo_p2b_vivas.py:55-157`. Selo geral de contagem de chamadores de `escrever` [nao verificado].
- Âncora colaborador abre ficha com calendário, âncora dia não tem rota clicável. `app/templates/core/_copiloto.html:564-578`, `app/templates/colaboradores/detalhe.html:203-215`.
- Regularização externa permite corrigir hora, mas pertence à supervisão/gestor geral e pede confirmação do colaborador. `app/chamados/urls.py:63-69`, `app/chamados/views_regularizacao.py:18-22,158-189`. DP puro pode corrigir hora de pergunta existente conforme `app/chamados/services/acoes_disputa.py:425-460`. Porta universal de correção por DP puro [nao verificado].
- Leitura humana real pelo DP e ajuste dentro do teto de 30/50 linhas [nao verificado].

## 01/01 09:20 · sessao 716ecb27d40f · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: sessão executar RED-CERTO, mutantes e suíte | onde: app/templates/core/_drawer_generico.html:215

Cura entregue na cópia, sobre a BASE indicada, sem commit. [nao verificado]

## P-1 a P-6

- **P-1** — `sincronizarTecladoDrawer` concentra a regra de `inert`, incluindo a foto aberta. `app/templates/core/_drawer_generico.html:92,96,215`
- **P-2** — Foco na foto ao abrir e devolução à origem conectada ao fechar. `app/templates/core/_drawer_generico.html:74,92,96`
- **P-3** — Tab e Shift+Tab ficam no link Abrir em aba. `app/templates/core/_drawer_generico.html:86`
- **P-4** — Abertura da gaveta libera o teclado imediatamente. `app/templates/core/_drawer_generico.html:22`
- **P-5** — Ordem do Esc, PDF, aparência e camadas preservadas. `app/templates/core/_drawer_generico.html:4,70,77,117`
- **P-6** — Prova escrita antes da cura, com teclas e mouse reais, nas duas telas e cascas. Mantidas as conferências de POST e registros. `app/ponto/tests/test_smoke_gaveta_ausencia.py:44-81,166-191`

## Teto conferido

| Arquivo | Adições | Teto |
|---|---:|---:|
| `app/templates/core/_drawer_generico.html` | 6 | 6 |
| `app/ponto/tests/test_smoke_gaveta_ausencia.py` | 20 | 20 |

Maior linha adicionada: 159 colunas. `git diff --check HEAD` passou. [nao verificado]

## Cinco defeitos para plantar

Todos devem derrubar `test_teclado_base` e `test_teclado_app`. `app/ponto/tests/test_smoke_gaveta_ausencia.py:190-191`

| Defeito | Trecho literal a remover | Asserção que deve cair |
|---|---|---|
| Gaveta continua no teclado | `|| document.getElementById('hx-lightbox')?.style.display === 'flex'` (produto:215) | `gaveta fora do teclado com foto` (teste:73) | [nao verificado]
| Foco não vai à foto | `fundo.focus();` (produto:92) | `foco na foto` (teste:73) | [nao verificado]
| Foco não retorna | `if (f.origemFoco?.isConnected) f.origemFoco.focus();` (produto:96) | `foco devolvido` (teste:77) | [nao verificado]
| Tab escapa | Remover integralmente a linha `fundo.addEventListener('keydown', function(e){ if (e.key === 'Tab') { e.preventDefault(); document.getElementById('hx-lightbox-abrir').focus(); } });` (produto:86) | `Tab na foto` (teste:75) | [nao verificado]
| Liberação depende do observador | `sincronizarTecladoDrawer();` exclusivamente dentro de `abrirDrawer` (produto:22) | `foco imediato ao abrir gaveta` (teste:80) | [nao verificado]

Resultado dos cinco mutantes [nao verificado].

## Provas pendentes

- RED-CERTO executado, navegador, zero gravações e suíte [nao verificado]. [nao verificado]
- Retorno de foco com a origem removida da página [nao verificado].
- Sintaxe Python conferida. Sintaxe JavaScript [nao verificado], pois Node não está disponível.

A certificação fica com o Code e o opus verificador.

**Perguntas de lei:** 0.

_2864 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
