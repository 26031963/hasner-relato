# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 05:44** · publicado em **17/12/2026 05:46** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 05:44 · sessao 762ab52ec7a8 · UI-SETAS-CLASSE · verificador · origem=Code

RESUMO: bloqueia 5 | fila 6 | proximo: restaurar o recorte em Exportar, corrigir as voltas por perfil e recuperar a cobertura do selo | onde: app/folha/views.py:88

## BLOQUEIO

1. **Prévia → Fechamento → Exportar perde a seleção.** A volta leva `empresa`, `mes` e `ano` na URL, mas Exportar abre com empresa vazia e mês e ano atuais. O Raio-X aberto por Exportar sofre a mesma perda. O teste segue a seta, mas só confere os seletores quando o pai é a Folha. Sem `Referer` válido, os dois links usam Folha como padrão, inclusive quando a requisição HTMX informa `HX-Current-URL`. `app/folha/views.py:88` `app/folha/views.py:368` `app/folha/views.py:697` `app/templates/folha/exportar.html:26` `app/templates/folha/exportar.html:52` `app/folha/tests/test_volta_do_fechamento.py:169` `app/folha/tests/test_volta_do_fechamento.py:191` `app/core/respostas.py:80`
2. **Histórico oferece uma seta que o perfil de consulta pode usar para cair no Painel.** Histórico aceita `ver_folha` e publica um link fixo para Exportar, que exige `editar_folha`. A fixture tem `ver_folha` e o teste termina na presença do `href`, antes do clique. A seta fere L4 para esse perfil. `app/folha/views.py:526` `app/templates/folha/historico_exportacoes.html:4` `app/folha/views.py:91` `app/core/tests/test_setas_voltar_origem.py:72` `app/core/tests/test_setas_voltar_origem.py:99` `app/docs/LEIS-UI.md:39`
3. **O titular pode receber uma volta para a gestão.** No visualizador do próprio holerite, uma origem interna apontando para a lista do DP prevalece sobre o padrão Meus. A lista recusa o titular sem `ver_folha` e o redireciona ao Painel. A guarda do documento continua valendo. O `href` fixo da base ia para Meus. `app/holerite/views.py:1235` `app/holerite/views.py:1337` `app/core/respostas.py:62` `app/core/respostas.py:87` `app/holerite/views.py:50` `app/templates/holerite/ver.html:56`
4. **Há derivação paralela do envelope.** A Folha começa com `envelope_volta` e `next_para`, depois o JS abre e reescreve `contexto_volta.filtros` por conta própria. A tabela da Inteligência usa `envelope_volta`, mas monta o caminho do Detalhe e a query à mão. As setas de competência do Fechamento também montam o `href` localmente, reaproveitando o envelope herdado. O juiz que aceita ou recusa o destino continua único. `app/templates/folha/index.html:17` `app/templates/folha/index.html:38` `app/templates/inteligencia/index.html:253` `app/templates/inteligencia/index.html:315` `app/templates/ponto/fechamento.html:8` `app/templates/ponto/fechamento.html:36` `app/core/templatetags/nav_extras.py:60` `app/core/templatetags/nav_extras.py:91` `app/core/respostas.py:80` `app/docs/CORTES.md:672`
5. **O selo do holerite perdeu um caso que pegava na base.** Comparei os leitores em memória. Com uma âncora válida ao lado de outra cujo `href` alterna entre Ver e Download via `{% if %}`, o leitor antigo acusa `target="_blank"`. O atual concatena os dois ramos, descarta essa âncora e passa pela válida. `m17` e `m18` mostram que o selo ainda acusa link apagado e janela nova na forma ensaiada. Falta o mutante com os dois ramos no mesmo `href`. `app/holerite/tests/test_selo_ha_download_attachment.py:37` `app/holerite/tests/test_selo_ha_download_attachment.py:104` `app/holerite/tests/test_selo_ha_download_attachment.py:122` `x_5_red.txt:2` `x_5_red.txt:5`

## Percursos e guardas conferidos

| Percurso | Resultado |
|---|---|
| **Folha, com ou sem empresa** | A seta volta à Folha com os três seletores. O JS atualiza o atalho quando a seleção muda. A página restaura empresa apenas se estiver em `empresas_visiveis()`, mês entre 1 e 12 e ano entre 2024 e o próximo ano, dentro do limite do sanitizador. A lista de exportações recentes segue sua própria consulta. `app/templates/folha/index.html:17` `app/templates/folha/index.html:38` `app/folha/views.py:437` `app/core/sanitiza.py:30` `app/colaboradores/queries.py:78` |
| **Retrato inteiro e barra trocada** | Ambos voltam à página inteira, com empresa ou `todas`, competência, filtro universal e pílulas. A origem usa a mesma `qs_do_recorte` do PDF e do Raio-X do Retrato. A barra OOB recebe o recorte da requisição nova. `app/folha/views_retrato.py:234` `app/folha/views_retrato.py:321` `app/folha/retrato_folha.py:815` `app/templates/folha/retrato_folha.html:32` `app/templates/folha/_retrato_parcial.html:8` |
| **Prévia e Raio-X da Folha, setas do Fechamento** | Prévia e Raio-X voltam à Folha com a seleção do fragmento. Anterior e próxima mudam a competência do Fechamento e preservam o recorte da origem. A entrada direta mantém Painel de Gestão. `app/folha/views.py:368` `app/folha/views.py:697` `app/templates/ponto/fechamento.html:6` `app/templates/ponto/fechamento.html:36` `app/folha/tests/test_volta_do_fechamento.py:195` `app/folha/tests/test_volta_do_fechamento.py:206` |
| **Lista DP, busca e célula** | O template legado da lista carrega a própria URL, mas o teste o renderiza à mão. A rota real abre a matriz, que lê `comp` e `modo`. A busca inteira volta à busca com `q`. Busca parcial e célula voltam ao pai indicado por `Referer`, com a query que já estava na URL do pai. `app/core/tests/test_setas_voltar_origem.py:165` `app/holerite/views.py:66` `app/holerite/views.py:94` `app/templates/holerite/_busca_resultado.html:6` `app/templates/holerite/_celula_lista.html:9` |
| **Meus holerites e app** | A ida normal usa o link direto e volta a Meus. A sessão carimbada mantém a casca app, e a âncora do visualizador aparece nessa casca. O teste confere o HTML da seta e um envelope explícito com `app=1`. Clique em aparelho `[nao verificado]`. `app/templates/holerite/meus.html:22` `app/core/utils.py:67` `app/templates/holerite/ver.html:56` `app/core/tests/test_setas_voltar_origem.py:195` |
| **Inteligência e Histórico** | Alerta e tabela devolvem a URL da Inteligência com a query original. O Histórico volta a renderizar com `core/_voltar.html` e aponta para Exportar, sujeito ao bloqueio de perfil acima. `app/templates/inteligencia/index.html:62` `app/templates/inteligencia/index.html:315` `app/templates/colaboradores/detalhe.html:9` `app/core/tests/test_setas_voltar_origem.py:104` `app/templates/folha/historico_exportacoes.html:4` |

`envelope_volta` escreve origem e filtros, e `next_para` põe o envelope na URL da filha. `contexto_volta()` lê POST ou GET e adapta `next_url`, `next`, `volta` e `voltar` legados. `destino_volta()` valida e recompõe o `href`. Fechamento e Detalhe leem pela tag `voltar`, o visualizador chama o juiz na view e o Histórico usa um destino fixo gerado por `{% url %}`. O mês e ano do Fechamento e os da volta ocupam campos distintos. `app/core/templatetags/nav_extras.py:41` `app/core/templatetags/nav_extras.py:60` `app/core/templatetags/nav_extras.py:91` `app/core/respostas.py:32` `app/core/respostas.py:80` `app/templates/ponto/fechamento.html:36` `app/templates/colaboradores/detalhe.html:9` `app/holerite/views.py:1341` `app/templates/folha/historico_exportacoes.html:4`

**Entrada hostil.** O juiz recusa host externo, `//host` e `javascript:`. URLs HTTP(S) absolutas do próprio host passam pela guarda de esquema. Nos trechos novos, Prévia e Raio-X aplicam `escape()` ao `href`, os templates escapam as variáveis de atributo e a tabela aplica `urlencode` seguido de `escapejs`. A prova da Inteligência usa aspas, acento e texto com `</script>` na query. `app/core/respostas.py:51` `app/core/tests/test_destino_volta.py:16` `app/folha/views.py:375` `app/folha/views.py:702` `app/templates/core/_voltar.html:6` `app/templates/core/_btn_pdf.html:35` `app/templates/holerite/ver.html:56` `app/templates/inteligencia/index.html:315` `app/core/tests/test_setas_voltar_origem.py:104`

**Efeito da URL da Folha.** Ela muda a seleção inicial, o recorte aberto no Fechamento e os valores enviados se a pessoa pedir Prévia ou clicar em Gerar TXT. Para o mesmo recorte, a Prévia segue consultando o mesmo universo de classificação. Gerar continua exigindo `editar_folha`, POST e o portão de exportação. `app/templates/folha/index.html:18` `app/templates/folha/index.html:79` `app/ponto/views.py:1123` `app/folha/views.py:303` `app/folha/views.py:321` `app/folha/views.py:108` `app/folha/views.py:136`

## Provas e dependências

- **Include inexistente.** Um método varre a árvore e contém três casos sintéticos. Ignora o include em comentário, ignora o dinâmico e acusa exatamente o literal ausente na linha 3. `m01` atingiu tanto o selo quanto a renderização do Histórico. `app/core/tests/test_setas_voltar_origem.py:24` `app/core/tests/test_setas_voltar_origem.py:45` `x_4_red_s1.txt:3`
- **Dependências do `href` antigo.** O48 passou a resolver a rota do link renderizado na página e no parcial. O smoke procura o prefixo da rota com `?`, exige encontrar a âncora com largura positiva e mede altura e fileiras antes e depois de removê-la em 1920, 1366 e 1024 px. O controle que força uma fileira extra usa o mesmo seletor. Os resultados individuais do smoke s2 ficam `[nao verificado]`. `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:344` `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:362` `app/folha/tests/test_retrato_folha_smoke_chromium.py:198` `app/folha/tests/test_retrato_folha_smoke_chromium.py:215` `app/folha/tests/test_retrato_folha_smoke_chromium.py:376`
- **Mutantes.** Os 16 da s1 apontam para os testes esperados de include, alerta, tabela, holerite, Folha, barra trocada, fragmentos e setas de competência. A s2 registra `rc=0` em 3.440 testes e os dois mutantes vermelhos do selo. As saídas truncadas deixam a asserção exata de cada falha `[nao verificado]`. Além do mutante do `href` condicional, faltaram provas que cobrassem os seletores de Exportar após a volta, clicassem no Histórico com perfil de consulta e seguissem a volta do titular com origem interna de gestão. `x_4_red_s1.txt:3` `x_4_red_s1.txt:24` `x_4_red_s1.txt:36` `x_5_red.txt:1` `app/folha/tests/test_volta_do_fechamento.py:183` `app/core/tests/test_setas_voltar_origem.py:99` `app/core/tests/test_setas_voltar_origem.py:195`

## FILA

1. O formulário **Filtrar** do Fechamento ainda perde o envelope. As duas setas de competência o preservam. `app/templates/ponto/fechamento.html:36` `app/templates/ponto/fechamento.html:42`
2. O retorno à matriz do DP preserva a URL do pai. O `q` digitado na busca parcial e os filtros locais da célula ficam no fragmento. A reabertura do drawer como requisito fica `[nao verificado]`. `app/templates/holerite/matriz_dp.html:28` `app/templates/holerite/_busca_resultado.html:8` `app/holerite/views.py:429`
3. O link de ida para o **Histórico** segue fora do bloco `content` de Exportar. O teste entra pela URL direta. `app/templates/folha/exportar.html:58` `app/templates/base.html:336` `app/core/tests/test_setas_voltar_origem.py:99`
4. Na **Inteligência**, a tabela já inseria valores das células em `innerHTML` sem escape. O campo visual e a consulta JS do modal também já usavam `hoje` como data final, embora a view leia `data_fim`. `app/templates/inteligencia/index.html:33` `app/templates/inteligencia/index.html:255` `app/templates/inteligencia/index.html:313` `app/inteligencia/views.py:45`
5. A Folha já mostrava **Gerar TXT** a quem só tem `ver_folha`. Prévia, Raio-X e geração continuam com suas próprias consultas de empresa, sem usar a lista de visibilidade do seletor como guarda. `app/templates/folha/index.html:120` `app/folha/views.py:109` `app/folha/views.py:126` `app/folha/views.py:316` `app/folha/views.py:585` `app/colaboradores/queries.py:78`
6. **L9 e L10** têm exceções antigas visíveis no recorte. Meus usa um link de documento próprio e o botão Raio-X da Folha usa emoji. Os links PDF alterados da lista, busca e célula seguem usando o partial comum. `app/docs/LEIS-UI.md:95` `app/docs/LEIS-UI.md:120` `app/templates/holerite/meus.html:22` `app/templates/folha/index.html:20` `app/templates/holerite/lista_dp.html:67` `app/templates/holerite/_busca_resultado.html:29` `app/templates/holerite/_celula_lista.html:148`

Identidade Git do hash, volume de uso e efeito em produção `[nao verificado]`.

## 17/12 05:44 · sessao 56ae697cb8b1 · FILA-LIVRE · leitura · origem=Code

RESUMO: A grava `disputa_ancora` fora das opções e B ainda promete alcance antes de validar o piso | proximo: declarar e selar a origem em A, levar D, piso e efeito à prévia em B | onde: app/chamados/services/materializacao.py:1828, app/ponto/models.py:16, app/templates/colaboradores/partials/_fase_12x36.html:40, app/colaboradores/services/vinculo.py:72

## A. Origem da batida de âncora

**Existe nesta cópia.** A validação encaminha a resposta para materialização. O ramo `data_hora` verifica anuência, instante e slot, e chama `registrar_batida` com `tipo='E'` e `origem='disputa_ancora'`. Quando cria a batida, a porta grava a chave recebida. O teste do fio já confere essa chave na linha gravada. `Batida.origem` usa `ORIGEM_CHOICES`, que inclui `disputa_s84_retro` e omite `disputa_ancora`. O F8 injeta `NAO_DECLARADOS={}` num teste que só passa `manual` e verifica autor e instante. O leitor real consulta diretamente as escolhas do modelo. `app/chamados/services/validacao.py:858`, `app/chamados/services/materializacao.py:1812`, `app/chamados/services/materializacao.py:2204`, `app/ponto/registro_batida.py:192`, `app/ponto/registro_batida.py:223`, `app/chamados/tests/test_fio_ancora.py:100`, `app/chamados/tests/test_fio_ancora.py:121`, `app/ponto/models.py:16`, `app/ponto/models.py:49`, `app/chamados/tests/test_e4c_f8_sem_banco.py:116`, `app/ponto/services/procedencia_batida.py:28`

**Já faz em parte.** A chave gravada distingue a entrada de âncora do plantio S84. Para uma origem desconhecida preenchida, a procedência já exibe a chave bruta. Para vazia, exibe `origem nao registrada`. A auditoria da âncora guarda a PK da pergunta, e a criação desse ramo deixa a FK `pergunta_origem` vazia. A frase de procedência reflete essa ausência. A cura de S84 consta no modelo e na migration 0079. O RELATO atribui a mudança a `61e9e79c8`, o ajuste do selo do filtro a `ddbf5e6b1` e o pouso a `23528f0b5`. `app/chamados/services/materializacao.py:1703`, `app/chamados/services/materializacao.py:1827`, `app/chamados/services/materializacao.py:1867`, `app/ponto/services/procedencia_batida.py:28`, `app/ponto/services/procedencia_batida.py:68`, `app/ponto/models.py:23`, `app/ponto/migrations/0079_alter_batida_origem_s84.py:11`, `app/docs/RELATO.md:4435`, `app/docs/RELATO.md:4459`, `app/docs/RELATO.md:5237`

O anexo informa **251 de 139.928** batidas fora das escolhas, em **18 pessoas e 109 pessoas-dias civis**. Quantas são âncora, vazias, de outra origem, apuráveis ou de competência entregue [nao verificado]. Efeito em dinheiro [nao verificado]. `x_1_medidas.txt:31`

### Censo de escritores e leitores

| Sítio | Contrato encontrado |
|---|---|
| **Escritores de produção** | `app` pelas duas APIs e pela triagem web. `manual` pelas justificativas, pelo fluxo da view de ponto e pelo veredito de célula. `reg_externa` na regularização, `excecao_autorizada` no chamado e as duas chaves de disputa no materializador. Todos chegam à porta de criação. `app/api/views.py:660`, `app/api/views_core.py:649`, `app/ponto/services/triagem_batida.py:699`, `app/ponto/services/justificativa.py:215`, `app/ponto/services/justificativa.py:542`, `app/ponto/views.py:1894`, `app/ponto/services/veredito_celula.py:490`, `app/chamados/services/regularizacao_ext.py:67`, `app/chamados/services/acoes_chamado.py:44`, `app/chamados/services/materializacao.py:1703`, `app/chamados/services/materializacao.py:1827`, `app/ponto/registro_batida.py:223` |
| **Atualização, legado e ensaio** | `anotar` aceita origem e a aprovação offline promove `offline_pendente` para `app`. As entradas antigas de offline e AEJ respondem 410. A UI menciona Nexti externo, cuja escrita [nao verificado]. Semeadura, smoke e medição escrevem em ensaio, inclusive `aej`, `teste` e `app`. `app/ponto/registro_batida.py:282`, `app/ponto/registro_batida.py:315`, `app/ponto/views.py:58`, `app/ponto/views.py:430`, `app/ponto/views.py:482`, `app/ponto/registro_batida.py:473`, `app/ponto/management/commands/gerar_batidas_smoke_motor.py:190`, `app/ponto/management/commands/testar_pwa.py:185`, `app/ponto/management/commands/medir_p95_juiz_unico.py:92` |
| **Choices, filtro e relatórios** | Campo, `get_origem_display`, filtro do admin somente leitura e serviço de procedência leem o catálogo. A procedência chega à grade de calendário, ao drawer e ao relatório de furos pelo mesmo parcial. O montador do espelho anexa a anotação usada pelo PDF avulso e em lote. O template habitual do espelho web renderiza as listas de marcações sem consumir essa anotação. `app/ponto/models.py:49`, `app/ponto/admin.py:11`, `app/ponto/tests/test_procedencia_batida.py:44`, `app/ponto/services/procedencia_batida.py:28`, `app/colaboradores/services/calendario.py:730`, `app/templates/colaboradores/partials/_calendario_grade.html:140`, `app/templates/core/_origem_batida.html:14`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:37`, `app/templates/relatorios/furos.html:44`, `app/ponto/services/espelho.py:770`, `app/relatorios/pdf_espelho.py:656`, `app/relatorios/services.py:267`, `app/templates/ponto/espelho.html:244` |
| **Chave crua e app nativo** | O espelho API v2 publica a chave crua. A v1 responde 410. Os dois `/me` consultam a coluna e retornam contagens. Também leem o cru dashboard, ficha e mapa, dia do copiloto, simulação, diagnóstico de slot, ausências e relatório de passivo. Render do cliente nativo [nao verificado]. `app/api/urls.py:81`, `app/api/views.py:819`, `app/api/views.py:1441`, `app/api/views.py:304`, `app/api/views.py:363`, `app/api/views_core.py:290`, `app/api/views_core.py:349`, `app/core/views.py:1005`, `app/templates/core/dashboard2.html:287`, `app/colaboradores/services/detalhe.py:86`, `app/templates/colaboradores/detalhe.html:242`, `app/ponto/services/dia_do_colab.py:61`, `app/api/views_mensageria.py:1993`, `app/ponto/services/simular_dia.py:32`, `app/chamados/management/commands/medir_ramo_slot_celula.py:141`, `app/ponto/management/commands/detectar_ausencias.py:879`, `app/ponto/management/commands/passivo_disputa_retro.py:168` |
| **Filtros de negócio e exportação** | Offline, selfie, senha provisória, passivo, auditoria e vigia S84 usam chaves próprias. Par-relâmpago reconhece o prefixo `disputa`. Retipagem e flip consultam `ORIGENS_INTOCAVEIS` e o aprovador. A apuração seleciona por janela e retratação. O TXT Domínio lê mensal e rubricas, e a réplica incremental copia a coluna crua. `app/ponto/views.py:452`, `app/ponto/registro_batida.py:101`, `app/ponto/management/commands/marcar_foto_ausente_retro.py:68`, `app/colaboradores/services/senha_provisoria.py:24`, `app/ponto/services/passivo_s84.py:53`, `app/chamados/management/commands/auditar_disputas.py:103`, `app/ponto/management/commands/vigia_plantio_overnight.py:16`, `app/ponto/management/commands/detectar_par_relampago.py:113`, `app/ponto/services/veredito_celula.py:20`, `app/ponto/services/veredito_celula.py:420`, `app/ponto/services/flip_auto.py:294`, `app/ponto/turnos.py:3001`, `app/folha/export.py:822`, `bin/sombra_incremental.sh:34` |

### Decisão e arquivos para o construtor

Declarar a chave que já é gravada, com o rótulo **“Entrada de âncora confirmada em disputa”**. Descarto reutilizar a chave S84 porque identifica outro ato. Descarto um mapa no leitor porque deixaria a validação do campo e o filtro do admin com a lacuna. Descarto reescrita, FK retroativa e validação geral no caminho quente porque a correção é do catálogo e a porta também atende batida de chão e ensaio. L-001/L-002, L-030, O7 e a ordem de preservar as batidas já resolvem a decisão. `app/docs/LEIS.md:59`, `app/docs/LEIS.md:78`, `app/docs/BACKLOG.md:1434`, `app/docs/BACKLOG.md:1865`, `app/chamados/services/materializacao.py:1703`, `app/chamados/services/materializacao.py:1827`, `app/ponto/services/procedencia_batida.py:28`, `app/ponto/management/commands/testar_pwa.py:185`

**Cinco arquivos propostos** — `app/ponto/models.py`, a nova `app/ponto/migrations/0081_alter_batida_origem_disputa_ancora.py`, `app/ponto/tests/test_procedencia_batida.py`, `app/chamados/tests/test_fio_ancora.py` e `app/chamados/tests/test_e4c_f8_sem_banco.py`. O `AlterField` depende da ponta 0080 da cópia e altera apenas `choices` no estado do Django. Avança o histórico de migrations, com o mesmo tipo, tamanho e default da coluna e sem DDL físico ou regravação de batidas. A 0079 continua histórica. `app/ponto/models.py:49`, `app/ponto/migrations/0079_alter_batida_origem_s84.py:11`, `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:6`, `app/ponto/tests/test_procedencia_batida.py:95`, `app/chamados/tests/test_fio_ancora.py:121`, `app/chamados/tests/test_e4c_f8_sem_banco.py:125`

| Teste proposto | Vermelho esperado hoje e mutante que derruba | [nao verificado]
|---|---|
| Fio real, chave exata e `field.clean` na batida recarregada | A chave já passa no fio; o campo rejeitaria a escolha. Derruba omissão da choice ou troca da chave por `manual`, `app` ou S84. Os selos de colisão já fixam a chave bruta, e a catraca de escrita cobre a passagem pela porta. `app/chamados/tests/test_fio_ancora.py:100`, `app/ponto/models.py:16`, `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:451`, `app/chamados/tests/test_saida_noturna_c56_ancora.py:108`, `app/ponto/tests/test_chokepoint_batida_gate.py:42` |
| Display, filtro, frase e papel para S84 e âncora; legado e vazio como controles | Hoje falta a opção no filtro e a âncora sai crua. Alterar o rótulo na fixture do catálogo derruba mapa duplicado. Os controles derrubam silêncio, classificação como relógio ou autoria inventada para legado. `app/ponto/tests/test_procedencia_batida.py:44`, `app/ponto/tests/test_procedencia_batida.py:88`, `app/ponto/tests/test_procedencia_batida.py:168`, `app/ponto/services/procedencia_batida.py:68` |
| Migration sucessora e selo histórico separado | Hoje falta a sucessora. Acrescentar a choice também derrubaria o selo atual da 0079, que compara a migration com o modelo vivo inteiro. Fixar a 0079 no seu próprio estado histórico e comparar o estado final com o modelo derruba mudança só no modelo, dependência errada, operação de dados ou alteração de tamanho/default. `app/ponto/tests/test_procedencia_batida.py:95`, `app/ponto/migrations/0079_alter_batida_origem_s84.py:11`, `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:6` |
| F8 preserva carimbo e autor, com a variável morta removida | Controle já exercitado na cópia. Derruba troca do autor ou instante de materialização pelo de validação. O vermelho de declaração fica no teste do fio real. `app/chamados/tests/test_e4c_f8_sem_banco.py:116`, `app/chamados/tests/test_fio_ancora.py:121` |

**Em andamento documentado.** FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO cruza `ponto/models.py` e o grafo de `ponto/migrations`. A colisão da antiga 0079 está registrada. SAIDA-NOTURNA tocou o materializador e consta como pousada. A ponta nas outras cópias [nao verificado]. `app/docs/RELATO.md:4480`, `app/docs/RELATO.md:4827`, `app/docs/RELATO.md:5050`, `app/docs/RELATO.md:5106`, `app/docs/RELATO.md:5999`

## B. Wizard de fase antes de confirmar

**O alcance já existe. A prévia ainda tem a lacuna.** `vigencia_da_fase` devolve o plantão contraditório e a view o passa a `inicio_do_vinculo`, que oferece o início da vigência que cobre aquele dia. O relato atribui essa cura a `80b95f7e`. O207 acrescentou a data declarada, usada também como âncora, com pouso registrado em `353818c5`. O308, `6762eb096`, separou o vínculo gravado da proposta. Na cópia, os rádios já mostram datas e furos, “A partir da mudança” já explica o antes/depois, e os plantões anteriores a D já ficam cinza. Falta a legenda do cinza, o piso, a recusa antecipada e o aviso de zero por opção. “Rejulga todos os dias” pode aparecer para uma data que o POST recusa. `app/escala/services/fase_na_tela.py:98`, `app/escala/services/fase_na_tela.py:125`, `app/colaboradores/views_fase.py:67`, `app/colaboradores/views_fase.py:81`, `app/docs/RELATO-ARQUIVO.md:21410`, `app/docs/RELATO-ARQUIVO.md:21424`, `app/docs/BACKLOG.md:1655`, `app/docs/RELATO.md:4307`, `app/templates/colaboradores/partials/_fase_12x36.html:31`, `app/templates/colaboradores/partials/_calendario_fase.html:13`, `app/colaboradores/services/vinculo.py:72`

**Já faz depois do clique.** O `Salvar` atual envia D e âncora, e `confirm_txt` segue oculto para a trilha. O juiz recusa D abaixo do piso, recusa posto ausente e devolve `no_op` pela identidade da proposta no cadastro. A tranca deixou de vetar o vínculo na O44. A regeneração tem guarda própria para TXT vigente ou holerite publicado, preserva células editadas e informa bloqueios depois do ato. No anexo, **83 de 360** são candidatos com início anterior à janela corrente, **63** abaixo do piso. Dos **20** restantes, os que passam pela porta, mudam fase de dia regenerável e afetam valores [nao verificado]. `app/templates/colaboradores/partials/painel_vinculo.html:163`, `app/templates/colaboradores/partials/painel_vinculo.html:173`, `app/colaboradores/services/vinculo.py:62`, `app/colaboradores/services/vinculo.py:119`, `app/colaboradores/services/vinculo.py:322`, `app/colaboradores/services/vinculo.py:352`, `app/colaboradores/views.py:454`, `app/folha/export.py:709`, `app/ponto/portas/celula.py:332`, `x_1_medidas.txt:3`

### Decisões de tela e leis

- **D e piso.** Mostrar no resumo da opção selecionada a data completa que o formulário enviará. Quando é confirmável, informar que a fase proposta vale de D em diante e que os dias anteriores seguem na escala que já os cobre. Quando D cai abaixo do piso, mostrar D, a primeira data admitida e a recusa antes de confirmar. Reusar o cálculo e a recusa S99 em uma leitura compartilhada entre GET e juiz, preservando o corte da empresa e a data civil que o juiz usa hoje. Descarto ajustar D silenciosamente, usar a janela corrente ou copiar a regra para JS. O POST continua a julgar a proposta recebida. L-026, L-112, o adendo e o selo O207 respondem à decisão. `app/docs/LEIS.md:77`, `app/docs/LEIS.md:162`, `app/docs/PROMPTS.md:273`, `app/ponto/janelas.py:59`, `app/colaboradores/services/vinculo.py:70`, `app/escala/services/propositor.py:597`, `app/colaboradores/tests/test_o207_vinculo_inicio_declarado.py:236`
- **Zero e cinza.** Decisão proposta para fechar a unidade do aviso: comparar os conjuntos de plantão/folga antes e depois, nos dias exibidos do mês a partir de D. Com dias comparáveis e diferença vazia, mostrar **“Esta opção não muda nenhum dia de plantão ou folga neste mês”**. Totais de furos iguais e o `mesma_fase` atual, que olha um dia, são insuficientes. Para a grade proposta, reutilizar `eh_dia_trabalho_calculado` no cenário em memória dentro do calendário de fase. O projetor atual usa `% 2` também no 24x48, enquanto o gerador usa `% 3` nesse ciclo. Conservar a seleção de D no caminho existente. Zero no calendário descreve plantão/folga; `no_op` do cadastro continua com o juiz. A legenda **“Antes do início — não muda com o clique”** acompanha o cinza apenas no calendário do vínculo. `app/colaboradores/views_fase.py:96`, `app/escala/services/fase_na_tela.py:168`, `app/escala/services/fase_na_tela.py:191`, `app/escala/services/propositor.py:211`, `app/escala/models.py:1391`, `app/escala/models.py:1428`, `app/ponto/portas/celula.py:337`, `app/colaboradores/services/vinculo.py:119`, `app/templates/colaboradores/partials/_calendario_fase.html:7`
- **Confirmação e leis de UI.** Usar a prévia inline e um único `Salvar`. Para opção recusada pelo piso, renderizar o motivo e omitir a ação no HTML do parcial. A opção continua selecionável para a pessoa ver o motivo e escolher outra data. Fase igual pode continuar sendo ato de cadastro. L1 exige que zero conte os mesmos dias da grade, L2 exige a fonte comum com o botão, L4 retira ação sem efeito possível, L7 põe os textos de estado no contexto e L8 conserva a confirmação inline. L5 rege ação acima de um segundo; latência [nao verificado]. L-096 delimita a raia de UI, L-020 preserva a porta da célula e L-092/L-113 explicam a distinção entre vínculo, regeneração e TXT. O121 já registra a mudança de guardas como obra de núcleo própria. A tela descreve a porta desta cópia. Nenhuma pergunta de lei nova e nenhuma migration. `app/docs/LEIS-UI.md:12`, `app/docs/LEIS-UI.md:23`, `app/docs/LEIS-UI.md:39`, `app/docs/LEIS-UI.md:56`, `app/docs/LEIS-UI.md:77`, `app/docs/LEIS-UI.md:87`, `app/docs/LEIS.md:71`, `app/docs/LEIS.md:116`, `app/docs/LEIS.md:127`, `app/docs/LEIS.md:160`, `app/docs/BACKLOG.md:1402`, `app/templates/colaboradores/partials/painel_vinculo.html:173`

### Censo do contexto e das duas cascas

| Sítio | Leitura ou escrita |
|---|---|
| **GET, parciais e POST** | `fase_12x36` produz vínculo gravado, modo, D, âncora e três prévias. `_fase_12x36` renderiza, passa a grade ao calendário e alimenta o formulário de `painel_vinculo`. O POST do painel usa `julgar_vinculo` e `executar_vinculo`. As outras chamadas de produção da mesma porta são chat, régua de defesa e comando de cura. `app/colaboradores/urls.py:12`, `app/colaboradores/views_fase.py:36`, `app/colaboradores/views_fase.py:104`, `app/templates/colaboradores/partials/_fase_12x36.html:19`, `app/templates/colaboradores/partials/_fase_12x36.html:52`, `app/templates/colaboradores/partials/painel_vinculo.html:136`, `app/colaboradores/views.py:454`, `app/colaboradores/services/troca_pelo_chat.py:50`, `app/escala/regua_defesa.py:298`, `app/ponto/management/commands/censo_fase_12x36.py:417` |
| **Admin e casca app** | As duas recebem a mesma prévia no drawer compartilhado, aberto por Retrato, Retenção e Tarefa do Dia. O admin também recebe a prévia na lista de vínculos. O assistente de **tipo de escala** consome a mesma grade por `_fase_ciclo`, com `com_batidas=False`, e segue exibindo só o ciclo. `app/templates/base.html:399`, `app/templates/base_app.html:154`, `app/templates/core/_drawer_generico.html:12`, `app/templates/colaboradores/vincular.html:145`, `app/folha/retrato_folha.py:1002`, `app/folha/portas_retencao.py:38`, `app/chamados/services/tarefa_do_dia.py:940`, `app/templates/colaboradores/partials/_fase_ciclo.html:4`, `app/templates/escala/wizard_tipo_escala.html:132` |
| **Filtros, relatórios, exportação, nativo e selos** | O período, a opção e a data declarada trafegam no HTMX do parcial. Relatório/folha consomem efeitos via vínculo e célula. O endpoint de escala do nativo lê vínculo e dias por caminho próprio. Cliente nativo [nao verificado]. Os selos existentes cobrem três modos, início que cobre o dia errado, recusa O207, reabertura O308, leitor de vínculo inativo e lista dos carregadores do painel. `app/templates/colaboradores/partials/_fase_12x36.html:22`, `app/templates/colaboradores/partials/_fase_12x36.html:33`, `app/colaboradores/services/vinculo.py:326`, `app/folha/export.py:709`, `app/folha/export.py:822`, `app/api/views.py:888`, `app/colaboradores/tests/test_fase_12x36_tela.py:213`, `app/escala/tests/test_inicio_do_vinculo_cobre_o_dia.py:68`, `app/colaboradores/tests/test_o207_vinculo_inicio_declarado.py:236`, `app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:79`, `app/escala/tests/test_e4_leitor_fase_ignora_morto_sem_fim.py:30`, `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:393` |

**Lista fechada proposta** — `app/colaboradores/views_fase.py`, `app/colaboradores/services/vinculo.py` pela extração da leitura do piso, `app/escala/services/fase_na_tela.py`, `app/templates/colaboradores/partials/_fase_12x36.html`, `app/templates/colaboradores/partials/_calendario_fase.html`, `app/templates/colaboradores/partials/painel_vinculo.html`, o novo `_salvar_vinculo.html` no mesmo diretório para compartilhar o botão existente entre carregamento e resposta HTMX, e `app/colaboradores/tests/test_fase_12x36_tela.py`. O controle continua no mesmo formulário, com a trilha atual. `app/colaboradores/views_fase.py:93`, `app/colaboradores/services/vinculo.py:70`, `app/escala/services/fase_na_tela.py:168`, `app/templates/colaboradores/partials/_fase_12x36.ht

[truncado em 20000 de 22624 caracteres]

## 17/12 05:42 · sessao 3682f4e9f15c · - · - · origem=Ronald (tmux)

RESUMO: A tem escritor vivo fora das escolhas e selo F8 cego para esse caso | proximo: declarar `disputa_ancora` e selar a origem escrita | onde: app/chamados/services/materializacao.py:1828, app/ponto/models.py:16, app/chamados/tests/test_e4c_f8_sem_banco.py:125

**Defeito e cura parcial.** A entrada confirmada pelo titular percorre a pergunta `data_hora`, a materialização validada, o juízo do slot, a porta e o `create(origem=origem)` quando há fato novo. A porta pode reutilizar fato preexistente e a materialização pode reverter reprovação. O teste de fio já exige `disputa_ancora` no fato gravado, enquanto a lista de escolhas termina em `disputa_s84_retro`. O selo F8 injeta `NAO_DECLARADOS={}` sem consumidor e só exercita `manual`, carimbo e autor. `app/chamados/services/disputa_emissao.py:1420`, `app/chamados/services/validacao.py:858`, `app/chamados/services/materializacao.py:2200`, `app/chamados/services/materializacao.py:1822`, `app/ponto/registro_batida.py:192`, `app/ponto/registro_batida.py:223`, `app/chamados/tests/test_fio_ancora.py:115`, `app/ponto/models.py:16`, `app/chamados/tests/test_e4c_f8_sem_banco.py:116`.

`disputa_s84_retro` já tem escolha e migration 0079. O RELATO atribui a cura a `61e9e79c8`, o ajuste do teste do filtro a `ddbf5e6b1` e o pouso a `23528f0b5`. A sonda fornecida apresenta 251 de 139.928 batidas fora das escolhas, 18 pessoas e 109 pessoas-dias civis. Composição, valor efetivamente entregue e implantação independente da documentação [nao verificado]. `app/ponto/models.py:23`, `app/ponto/migrations/0079_alter_batida_origem_s84.py:11`, `app/docs/RELATO.md:4435`, `app/docs/RELATO.md:4459`, `app/docs/RELATO.md:5237`, `x_1_medidas.txt:31`.

**Censo.** `registrar_batida` recebe `app` da API completa, da API core e da triagem web, `manual` de justificativas e veredito, `excecao_autorizada` do chamado, `reg_externa` da regularização e os dois valores da disputa do materializador. A aprovação offline muda `offline_pendente` para `app` em `anotar`, com os filtros do mesmo valor na tela. A entrada offline antiga e a UI AEJ devolvem 410. A cópia documenta Nexti externo e tem semeadura AEJ/aplicativo/teste em ensaio. `app/api/views.py:660`, `app/api/views_core.py:649`, `app/ponto/services/triagem_batida.py:699`, `app/ponto/views.py:1894`, `app/ponto/services/justificativa.py:215`, `app/ponto/services/justificativa.py:542`, `app/ponto/services/veredito_celula.py:490`, `app/chamados/services/acoes_chamado.py:44`, `app/chamados/services/regularizacao_ext.py:67`, `app/chamados/services/materializacao.py:1703`, `app/chamados/services/materializacao.py:1827`, `app/ponto/views.py:430`, `app/ponto/views.py:452`, `app/ponto/views.py:482`, `app/ponto/views.py:55`, `app/ponto/registro_batida.py:315`, `app/ponto/registro_batida.py:473`, `app/ponto/management/commands/gerar_batidas_smoke_motor.py:190`, `app/ponto/management/commands/testar_pwa.py:185`, `app/ponto/management/commands/medir_p95_juiz_unico.py:92`.

- Choices alimentam a validação, o display e o filtro do admin de leitura. Procedência lê as choices, devolve a chave bruta e o rótulo, usa o bruto no desconhecido não vazio e “origem nao registrada” no vazio, sem inventar autor sem pergunta. Calendário consome a anotação no template e PDF usa a mesma frase nas observações. O montador do espelho entrega a anotação e o template habitual mostra horário/tipo, sem renderizar o rótulo nas listas de batidas lidas. `app/ponto/admin.py:11`, `app/core/admin.py:59`, `app/ponto/services/procedencia_batida.py:28`, `app/ponto/services/procedencia_batida.py:68`, `app/ponto/services/espelho.py:770`, `app/colaboradores/services/calendario.py:730`, `app/templates/colaboradores/partials/_calendario_grade.html:136`, `app/templates/colaboradores/partials/_calendario_grade.html:140`, `app/relatorios/pdf_espelho.py:656`, `app/templates/ponto/espelho.html:77`, `app/templates/ponto/espelho.html:155`, `app/templates/ponto/espelho.html:245`.
- Leituras do valor bruto no dashboard interno, ficha pessoal, diagnóstico do dia e auditorias. `/me` em ambas as APIs consulta a origem e retorna contagem. `/espelho/v2` publica a origem crua. O PWA usa a mesma entrada documentada para Android. Código de renderização do APK [nao verificado]. `app/core/views.py:980`, `app/core/views.py:1005`, `app/templates/core/dashboard2.html:287`, `app/colaboradores/services/detalhe.py:86`, `app/templates/colaboradores/detalhe.html:184`, `app/ponto/services/dia_do_colab.py:61`, `app/api/views_mensageria.py:1993`, `app/chamados/management/commands/medir_ramo_slot_celula.py:141`, `app/ponto/management/commands/detectar_ausencias.py:879`, `app/ponto/management/commands/passivo_disputa_retro.py:168`, `app/ponto/services/simular_dia.py:32`, `app/api/views.py:304`, `app/api/views.py:363`, `app/api/views_core.py:290`, `app/api/views_core.py:349`, `app/api/views.py:1441`, `app/static/pwa.js:141`.
- Filtros próprios de selfie e senha provisória usam `app`. Passivo, auditoria e vigia retroativo usam S84. A guarda de retipagem usa lista própria e `aprovada_por`. Par relâmpago reconhece o prefixo `disputa`. O TXT lê fechamento e rubricas, enquanto filtro da apuração usa retratação e janela. A replicação de sombra inclui a coluna bruta. `app/ponto/registro_batida.py:101`, `app/ponto/management/commands/marcar_foto_ausente_retro.py:68`, `app/colaboradores/services/senha_provisoria.py:24`, `app/ponto/services/passivo_s84.py:53`, `app/chamados/management/commands/auditar_disputas.py:103`, `app/ponto/management/commands/vigia_plantio_overnight.py:16`, `app/ponto/management/commands/vigia_plantio_overnight.py:73`, `app/ponto/services/veredito_celula.py:20`, `app/ponto/services/veredito_celula.py:420`, `app/ponto/services/flip_auto.py:38`, `app/ponto/services/flip_auto.py:238`, `app/ponto/services/flip_auto.py:294`, `app/ponto/services/flip_auto.py:305`, `app/ponto/management/commands/detectar_par_relampago.py:113`, `app/folha/export.py:823`, `app/ponto/turnos.py:3023`, `bin/sombra_incremental.sh:34`.

**Passagem ao construtor.** Preservar a chave do escritor e declarar `disputa_ancora` com rótulo como “Entrada de âncora confirmada em disputa”. Esta escolha faz o admin e a procedência usarem o catálogo. Descartar remapeamento para S84 porque as duas chaves identificam atos diferentes. Descartar mapa de rótulo paralelo porque deixaria campo e filtro omissos. Descartar validação no chokepoint, constraint, reescrita e retropreenchimento. O ramo âncora tem a PK da pergunta na auditoria, enquanto a FK direta está ausente na criação. Ligá-la seria outra mudança. L-002, L-030, o corte de exibição O7 e a ordem de preservar batidas já respondem. `app/chamados/services/materializacao.py:1703`, `app/chamados/services/materializacao.py:1826`, `app/chamados/services/materializacao.py:1867`, `app/ponto/services/procedencia_batida.py:4`, `app/ponto/services/procedencia_batida.py:28`, `app/docs/LEIS.md:60`, `app/docs/LEIS.md:78`, `CLAUDE.md:118`, `CLAUDE.md:133`, `app/docs/BACKLOG.md:1865`.

Arquivos propostos são `app/ponto/models.py`, `app/ponto/migrations/0081_alter_batida_origem_disputa_ancora.py` seguindo a folha 0080 desta cópia, `app/ponto/tests/test_procedencia_batida.py`, `app/chamados/tests/test_fio_ancora.py` e `app/chamados/tests/test_e4c_f8_sem_banco.py`. O novo `AlterField` só muda escolhas no estado e no histórico de migrations, preservando coluna e registros. O teste histórico 0079 compara o campo com o modelo vivo e precisa verificar o seu próprio estado histórico. `app/ponto/models.py:49`, `app/ponto/migrations/0079_alter_batida_origem_s84.py:11`, `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:6`, `app/ponto/tests/test_procedencia_batida.py:95`, `app/chamados/tests/test_fio_ancora.py:100`, `app/chamados/tests/test_e4c_f8_sem_banco.py:125`.

- Fio real com `field.clean`, além do código bruto esperado. Hoje a escolha é inválida. Derruba código trocado por S84/app/manual ou fonte de declaração incompleta. `app/chamados/tests/test_fio_ancora.py:115`, `app/ponto/models.py:16`.
- Campo, display e filtro para S84 e âncora. Hoje o campo rejeita a âncora, o display recai na chave e falta opção. Derruba rótulo só no serviço ou filtro que oculte a origem. `app/ponto/tests/test_procedencia_batida.py:44`, `app/ponto/admin.py:13`.
- Procedência e papel com âncora, variação do rótulo no catálogo e casos legado desconhecido/vazio. Hoje a âncora sai em código bruto. Desconhecido e vazio são controles esperados verdes. Derruba mapa paralelo, descarte de origem, silêncio e imputação de autoria. `app/ponto/tests/test_procedencia_batida.py:88`, `app/ponto/tests/test_procedencia_batida.py:173`, `app/ponto/tests/test_procedencia_batida.py:179`, `app/ponto/services/procedencia_batida.py:28`, `app/ponto/services/procedencia_batida.py:83`.
- Regressão da migration sucessora e contrato histórico separado para 0079. Hoje falta sucessora. Derruba só modelo, alteração de outro campo ou de comprimento/default e operação de dado. F8 mantém o controle de carimbo/autor ao remover `NAO_DECLARADOS`, que não tinha efeito. Colisão C45/C56 já fixa a chave bruta e o gate de escrita já fiscaliza porta única. `app/ponto/tests/test_procedencia_batida.py:95`, `app/ponto/migrations/0079_alter_batida_origem_s84.py:11`, `app/chamados/tests/test_e4c_f8_sem_banco.py:125`, `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:451`, `app/chamados/tests/test_saida_noturna_c56_ancora.py:108`, `app/ponto/tests/test_chokepoint_batida_gate.py:42`.

**Sobreposição.** FOLHA-ONLINE tem concorrência registrada no modelo e no grafo de migration de ponto, com renumeração documentada. SAIDA-NOTURNA toca a vizinhança de materialização/registro, o que reforça manter o escritor fora da lista de alterações. Estado das cópias externas [nao verificado]. `app/docs/RELATO.md:4480`, `app/docs/RELATO.md:5050`, `app/docs/RELATO.md:5106`, `app/docs/RELATO.md:2410`, `app/docs/RELATO.md:4390`, `app/docs/BACKLOG.md:2611`.

## 17/12 05:41 · sessao 09ca39749fa0 · - · - · origem=Ronald (tmux)

RESUMO: âncora grava uma origem fora das escolhas, e o selo F8 só exercita `manual` | proximo: declarar a chave existente e selar a batida gravada pela porta | onde: app/chamados/services/materializacao.py:1827, app/ponto/models.py:16, app/chamados/tests/test_e4c_f8_sem_banco.py:124

- O materializador despacha `data_hora` para o escritor de âncora, que passa `disputa_ancora` à porta. A porta grava a chave recebida e o selo do fio já confirma que a chave ficou na linha. A choice falta, portanto a validação do campo e a opção do filtro do admin ficam de fora. A cura S84 já existe na migration 0079 e no modelo, com pouso `23528f0b5` relatado. `app/chamados/services/materializacao.py:2204`, `app/chamados/services/materializacao.py:1827`, `app/ponto/registro_batida.py:223`, `app/chamados/tests/test_fio_ancora.py:119`, `app/ponto/models.py:16`, `app/ponto/admin.py:13`, `app/ponto/migrations/0079_alter_batida_origem_s84.py:11`, `app/docs/RELATO.md:5237`
- A proposta preserva a chave e acrescenta o rótulo **Entrada de âncora confirmada em disputa** ao catálogo. A migration `AlterField` após 0080 muda o estado do campo Django, com mesmo comprimento e default, e dispensa DDL físico e reescrita de batidas. O teste de 0079 compara a operação histórica com o campo atual inteiro. Deve passar a comparar o estado histórico e testar o estado final em separado. Preservar 0079 e testar a nova ponta pela dependência de 0080. `app/chamados/services/materializacao.py:1828`, `app/chamados/services/materializacao.py:1833`, `app/ponto/models.py:49`, `app/ponto/migrations/0079_alter_batida_origem_s84.py:11`, `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:6`, `app/ponto/tests/test_procedencia_batida.py:95`, `app/docs/BACKLOG.md:1865`
- Catálogo lido pelo admin e pela procedência, que usa a chave crua para desconhecida e uma frase explícita para vazia. Calendário e PDF já leem a procedência. O montador do espelho web também a anexa, mas a apresentação de batidas, órfãs e retratadas no template atual não a imprime. A API v2 nativa publica a chave crua e a v1 responde 410. `api_me` inclui a coluna na consulta e devolve quantidade, não a origem. Cliente nativo [nao verificado]. `app/ponto/admin.py:13`, `app/ponto/services/procedencia_batida.py:28`, `app/colaboradores/services/calendario.py:730`, `app/templates/colaboradores/partials/_calendario_grade.html:136`, `app/templates/core/_origem_batida.html:14`, `app/ponto/services/espelho.py:770`, `app/relatorios/pdf_espelho.py:656`, `app/templates/ponto/espelho.html:244`, `app/templates/ponto/espelho.html:263`, `app/api/views.py:819`, `app/api/views.py:1436`, `app/api/views.py:304`, `app/api/views.py:363`, `app/api/views_core.py:290`
- Demais leitores crus são o drawer do dashboard, o mapa/ficha, o dia do copiloto, a simulação, o relatório de ausências, o diagnóstico de flip e a réplica incremental. Filtros de negócio cobrem offline, senha provisória, selfie, auditoria e passivo S84, vigia noturno, pares de relâmpago e tipos intocáveis. A escolha Django não redefine essas políticas. O TXT Domínio deriva do fechamento e rubricas, e o universo apurável seleciona por retratação. `app/core/views.py:980`, `app/core/views.py:1005`, `app/templates/core/dashboard2.html:287`, `app/colaboradores/services/detalhe.py:86`, `app/templates/colaboradores/detalhe.html:184`, `app/templates/colaboradores/detalhe.html:242`, `app/ponto/services/dia_do_colab.py:61`, `app/ponto/services/simular_dia.py:32`, `app/ponto/management/commands/detectar_ausencias.py:879`, `app/ponto/services/flip_auto.py:38`, `bin/sombra_incremental.sh:34`, `app/ponto/views.py:452`, `app/colaboradores/services/senha_provisoria.py:24`, `app/ponto/registro_batida.py:101`, `app/ponto/management/commands/marcar_foto_ausente_retro.py:68`, `app/chamados/management/commands/auditar_disputas.py:103`, `app/ponto/services/passivo_s84.py:53`, `app/ponto/management/commands/vigia_plantio_overnight.py:16`, `app/ponto/management/commands/detectar_par_relampago.py:114`, `app/ponto/services/veredito_celula.py:20`, `app/ponto/services/veredito_celula.py:420`, `app/ponto/services/flip_auto.py:294`, `app/folha/export.py:822`, `app/ponto/turnos.py:3024`
- Os demais produtores vivos da chave são as duas APIs e a triagem PWA (`app`), justificativa individual, retroativa e em lote e veredito da célula (`manual`), regularização externa, exceção autorizada e S84. `anotar` aceita alteração de origem e a aprovação offline muda `offline_pendente` para `app`. AEJ via interface responde 410 e sua implementação histórica está desativada. Ensaios escrevem `aej` ou `teste` deliberadamente, portanto uma validação geral no caminho quente extrapola a correção. A catraca estrutural existente sela a porta e o admin somente leitura. `app/api/views.py:660`, `app/api/views_core.py:649`, `app/ponto/services/triagem_batida.py:699`, `app/ponto/services/justificativa.py:215`, `app/ponto/services/justificativa.py:542`, `app/ponto/views.py:1894`, `app/ponto/services/veredito_celula.py:490`, `app/chamados/services/regularizacao_ext.py:67`, `app/chamados/services/acoes_chamado.py:44`, `app/chamados/services/materializacao.py:1703`, `app/ponto/registro_batida.py:282`, `app/ponto/registro_batida.py:358`, `app/ponto/views.py:482`, `app/ponto/views.py:58`, `app/ponto/legacy/aej_importer.py.disabled:140`, `app/ponto/management/commands/gerar_batidas_smoke_motor.py:190`, `app/ponto/management/commands/testar_pwa.py:185`, `app/ponto/tests/test_chokepoint_batida_gate.py:43`
- Lista proposta de arquivos: modelo, migration nova, teste de procedência, teste do fio e F8 sem banco. O teste do fio conserva o assert da chave gravada e acrescenta aceitação pelo campo, matando troca de chave no escritor ou falta de choice. O teste de procedência cobre `clean`, `get_origem_display`, filtro e frase pela mesma fonte, matando choice omitida, filtro ausente e rótulo local duplicado. A prova de migration mata ausência, duas pontas e mudança de atributo físico. No F8, retirar a variável morta e preservar o teste de autor/instante. Testar fallback de legado e vazio junto ao teste existente de origem inventada mata tratamento silencioso ou invenção de rótulo. `app/ponto/models.py:16`, `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:6`, `app/ponto/tests/test_procedencia_batida.py:42`, `app/ponto/tests/test_procedencia_batida.py:95`, `app/ponto/tests/test_procedencia_batida.py:173`, `app/chamados/tests/test_fio_ancora.py:99`, `app/chamados/tests/test_e4c_f8_sem_banco.py:116`
- FOLHA-ONLINE tem sobreposição documentada no grafo de migrations de `ponto` e, em versões da obra, no materializador. E4C-F8 compartilha a história do selo e consta como pousada. SAIDA-NOTURNA também tocou o materializador e consta como pousada. Estado da branch de cada obra fora da cópia [nao verificado]. `app/docs/RELATO.md:4480`, `app/docs/RELATO.md:5050`, `app/docs/RELATO.md:5106`, `app/docs/RELATO.md:2323`, `app/docs/RELATO.md:4827`, `app/docs/RELATO.md:820`, `app/docs/RELATO.md:3368`, `app/docs/RELATO.md:2327`, `app/docs/RELATO.md:5999`

## 17/12 05:40 · sessao 72db8a2df7d4 · - · - · origem=Ronald (tmux)

**B existe como lacuna de prévia.** O GET já oferece três escolhas e preenche o `data_inicio` e a âncora do POST com a opção selecionada. “A partir da mudança” já explica o que fica antes e depois. “Desde o início do vínculo” promete rejulgar todos os dias, a declarada promete aplicar daquela data em diante, e nenhuma avisa o piso ou identifica explicitamente zero dias. O cinza já é renderizado nos plantões anteriores a D e falta legenda. `app/colaboradores/views_fase.py:67–100`, `app/templates/colaboradores/partials/_fase_12x36.html:31–52`, `app/templates/colaboradores/partials/_calendario_fase.html:7–23`

**Curas já na cópia.** O alcance inicial foi corrigido em `80b95f7e`, segundo o relato. O helper agora procura a vigência que cobre o plantão contraditório e o fallback documentado quando inexiste cobertura. O207 já oferece a data declarada, usando-a também como âncora. O308, merge `6762eb096` segundo o relato, separa o vínculo ativo gravado mais recente, inclusive futuro, da proposta. O Salvar direto chama o juiz, comunica recusa ou no-op, e só então executa. O texto de confirmação hoje é auditado em `HistoricoVinculo.obs` e a prévia inline é a confirmação visível. `app/docs/RELATO-ARQUIVO.md:21410–21426`, `app/escala/services/fase_na_tela.py:125–165`, `app/colaboradores/views_fase.py:44–49,81–93,104`, `app/docs/RELATO.md:4307`, `app/templates/colaboradores/partials/painel_vinculo.html:173–180`, `app/colaboradores/views.py:454–494`, `app/colaboradores/services/vinculo.py:348–358`

**Forma mínima.** A prévia usa o próprio D de cada opção, mostra o piso S99 e avisa quando D está abaixo dele, sem truncar ou substituir a data. O teste O207 exige que D abaixo do piso chegue intacto ao POST e seja recusado pelo juiz. A fonte do piso é `janela_anterior` com o corte da empresa e a data civil de `datetime.date.today()` que o juiz usa hoje. Se extrair a leitura para o juiz e o GET, preserve esses argumentos. `propositor.piso_de_aplicacao` usa a janela corrente e responde à proposta do detector. A tela exibe zero dias de plantão/folga **no recorte identificado da prévia**, comparando os conjuntos antes/depois por opção. Totais de furos iguais podem esconder dias diferentes. O `mesma_fase` atual lê um único dia, e fase igual ainda pode gravar outro vínculo, âncora ou trilha. O projetor de 24x48 usa `% 2` e o cálculo efetivo `% 3`, portanto esse número deve ficar explicitamente restrito à prévia existente. O aviso de vigência deve respeitar a guarda de regeneração, que pula TXT vigente ou holerite publicado e preserva célula editada. Nenhuma migration. `app/colaboradores/services/vinculo.py:70–76,116–125,250–296`, `app/colaboradores/tests/test_o207_vinculo_inicio_declarado.py:236–250`, `app/ponto/janelas.py:59–84`, `app/escala/services/propositor.py:211–221,597–614`, `app/escala/services/fase_na_tela.py:168–212`, `app/escala/models.py:1428–1434`, `app/folha/export.py:709–732`, `app/ponto/portas/celula.py:332–353`

**Censo do contexto e cascas.** A view é a produtora de `D`, `modo`, âncora, os três calendários e vínculo gravado. `_fase_12x36` é seu render, instancia `_calendario_fase` e alimenta o formulário do painel. O outro consumidor da grade é `_fase_ciclo`, pelo cadastro do tipo de escala, com `com_batidas=False`. As duas cascas usam o drawer compartilhado `abrirDrawer`, que monta e processa o parcial. O admin tem também montagem pela lista de vínculos. As entradas do painel estão seladas nominalmente e incluem o Retrato, a retenção e a Tarefa do Dia. A API de escala nativa lê seu próprio vínculo e dias, sem o contexto da prévia. Cliente nativo fora desta cópia [nao verificado]. `app/colaboradores/views_fase.py:36–130`, `app/templates/colaboradores/partials/_fase_12x36.html:19–52`, `app/templates/colaboradores/partials/painel_vinculo.html:136–176`, `app/templates/colaboradores/partials/_fase_ciclo.html:2–4`, `app/templates/escala/wizard_tipo_escala.html:131–136`, `app/templates/base.html:399`, `app/templates/base_app.html:154`, `app/templates/core/_drawer_generico.html:12–36`, `app/templates/colaboradores/vincular.html:145–163`, `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:393–425`, `app/api/views.py:888–931`

**Arquivos e testes propostos.** `app/colaboradores/views_fase.py`, `app/escala/services/fase_na_tela.py`, `app/templates/colaboradores/partials/_fase_12x36.html`, `app/templates/colaboradores/partials/_calendario_fase.html`, `app/colaboradores/tests/test_fase_12x36_tela.py` e `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py`; acrescente `app/colaboradores/services/vinculo.py` se usar a extração do piso. Casos vermelhos esperados por leitura, sem execução [nao verificado]:

- Exercitar os três modos com D diferentes e validar frase, D no campo e âncora correspondente. Hoje a frase universal não existe. Derruba data do vínculo atual fixa, render usando data declarada para todos, e avanço silencioso ao piso. `app/templates/colaboradores/partials/_fase_12x36.html:31–52`, `app/colaboradores/tests/test_fase_12x36_tela.py:206–225`
- Usar empresa com corte diferente de 21, D na véspera do piso e D no piso. Hoje falta o piso e a recusa antecipada. Derruba corte fixo, janela atual e comparação `<=`. O207 preserva o teste do POST e da ausência de escrita na recusa. `app/ponto/janelas.py:59–84`, `app/colaboradores/tests/test_o207_vinculo_inicio_declarado.py:236–250`
- Em 12x36, testar mesma projeção e outra com os mesmos totais de furos e dias de plantão diferentes. Hoje falta a mensagem por opção. Derruba comparação apenas pelo total ou uso do resultado de outro rádio. `app/escala/services/fase_na_tela.py:181–212`, `app/colaboradores/views_fase.py:96–108`
- Ver a legenda cinza e D no DOM do admin pela lista e pelo drawer, e no drawer da casca app, com alteração HTMX da opção e sem vazamento para o calendário do tipo. Hoje a legenda está ausente. Derruba partial instalado em só uma casca, legenda incondicional ou alvo HTMX herdado da lista. `app/templates/colaboradores/partials/_calendario_fase.html:7–23`, `app/templates/colaboradores/partials/_fase_ciclo.html:4`, `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:247–252,363–386`

**Leis e cruzamentos.** L1 vincula o número ao mesmo universo da prévia, L2 exige a fonte comum do piso, L4 vale se uma opção oferece ação sem alvo, L7 orienta o texto derivado do estado e L8 sustenta a confirmação inline existente. L5 vale se a ação passar de um segundo, tempo desta prévia [nao verificado]. VINCULO-LINHA-DO-TEMPO, aguardando ESMERIL-2, é obra-mãe e alcança o escritor e o leitor `ativa=True`. O308 tocou a view e o parcial exatos e está concluída. RELOGIO-NA-BORDA e CLOCK-INJECTION-RESTO atingem `julgar_vinculo` se o piso for extraído ali. `app/docs/LEIS-UI.md:12–29,39–59,77–93`, `app/docs/BACKLOG.md:1275,1283,1788,2830–2831,3400`

## 17/12 05:34 · sessao 247b258f3626 · PREVISTO-ZERADO-SEM-GUARDA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte e os mutantes, depois verificação Opus | onde: app/ponto/services/fechamento.py:1954

O diff está nos quatro arquivos do brief. A compilação de sintaxe e o `git diff --check` passaram. A regra da obra veda acesso a banco, então a execução dos testes PostgreSQL, dos REDs, dos mutantes e da suíte fica [nao verificado]. `app/folha/export.py:599` · `app/ponto/services/fechamento.py:1954` · `app/ponto/portas/celula.py:115` · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:128`

Os dois invalidadores consultam o mesmo juiz. Se a primeira resposta libera a competência, a escrita tenta travar a Empresa sem espera e só prossegue após uma segunda resposta livre. `somente_leitura` usa a primeira resposta. O previsto abre o savepoint antes da primeira leitura. O derivado relê a empresa, registra a falha de cada competência e soma as escritas concluídas. A frota agrupa pelo corte gravado e delega o veto ao invalidador. `app/ponto/services/fechamento.py:1954` · `app/ponto/services/fechamento.py:1976` · `app/ponto/services/fechamento.py:2024` · `app/ponto/portas/celula.py:125`

### REDs e mutantes-alvo

| Caso | Mutante que a asserção deve derrubar |
|---|---|
| Empresa ocupada e controle livre | Remover a trava, trocar `SKIP LOCKED` pela espera ou aplicar a trava em `somente_leitura`. Sob disputa, os três carimbos devem permanecer intactos e a sonda deve contar uma candidata. Depois da liberação, os dois escritores devem invalidar. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:296` |
| TXT confirmado entre a primeira resposta e a trava | Remover a segunda pergunta em qualquer um dos dois escritores. Cada teste exige os três carimbos e o hash do mensal preservados. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:321` · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:346` · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:350` |
| Erro SQL pelo encerramento real do vínculo | Mover a primeira pergunta ao juiz ou a pré-seleção para fora do savepoint. Cada injeção exige aviso, vínculo e trilha confirmados e carimbos intactos. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:354` · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:368` · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:377` |
| Erro na primeira competência do derivado | Fazer a exceção encerrar o laço. Outubro deve invalidar e o retorno deve ser `1`. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:392` |
| Transferência de A, corte 21, para B, corte 25 | Calcular o recorte pela instância antiga ou restaurar o pré-veto da frota. O fato de 22/09 deve atingir setembro e a frota deve delegar também a competência guardada. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:128` · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:138` |
| Último TXT revogado e anterior sem marca de revogação | Aceitar o último revogado como vigente ou trocar a regra por existência de qualquer TXT sem revogação. Os dois escritores devem invalidar. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:153` |
| Contrato da porta de Empresa | Fazer o modo padrão pular a espera ou omitir o sentinela, ou fazer o modo sem espera registrar o sentinela. O teste usa `lock_timeout` para observar a espera do modo padrão. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:414` |

### Consultas a mais por chamada

Delta de `SELECT`s sobre a base, para uma competência com chave e empresa já carregada na entrada. Na frota, a linha considera uma chamada com um grupo. A contagem é estática. `app/ponto/services/fechamento.py:1827` · `app/ponto/services/fechamento.py:1954` · `app/ponto/services/fechamento.py:1976` · `app/ponto/services/fechamento.py:2024` · `app/folha/export.py:700` · `app/folha/models.py:203` · `app/ponto/portas/celula.py:125`

| Porta | Sem candidata | Guardada | Livre e sem disputa |
|---|---:|---:|---:|
| Previsto | 0 | 0 | +5 sem TXT, +6 com histórico revogado |
| Derivado | +1 | +1 | +6 sem TXT, +7 com histórico revogado |
| Frota, um grupo | −2, ou −3 com histórico revogado | +3 | +3 |

O previsto também acrescenta `SAVEPOINT` e `RELEASE` no caminho normal dentro da transação do ato. A frota faz uma releitura por chamada com dias tocados e delega uma vez por grupo. `app/ponto/services/fechamento.py:1976` · `app/ponto/portas/celula.py:123`

### Leitores e ordem das travas

O registro da ordem é lido por `entregas_travadas` e `exigir_entrega_travada`, inclusive na decisão de perguntas. Os carimbos chegam à prontidão, ao hash dos mensais, à listagem de projeções vencidas e ao frescor do retrato. A regeneração de células continua consultando K9 pela porta existente. `app/folha/export.py:624` · `app/folha/export.py:653` · `app/chamados/models.py:5284` · `app/folha/export.py:1179` · `app/ponto/management/commands/lavrar_dias_pagos.py:54` · `app/ponto/management/commands/projecoes_vencidas.py:64` · `app/folha/retrato_folha.py:1429` · `app/ponto/management/commands/gerar_celulas.py:182`

Recálculo e REGEN tomam Empresa antes de Colaborador. O Plano de Folgas toma Empresa, Colaborador e Vínculo. O ciclo direto com o invalidador fica cortado: se um desses atos já segura a mesma Empresa, a tentativa sem espera pula a escrita. Se o invalidador toma a Empresa, seu trecho protegido consulta o juiz e atualiza o mensal. Ciclos envolvendo outras travas do ato externo ficam [nao verificado]. `app/ponto/services/fechamento.py:1099` · `app/ponto/portas/regen_exportada.py:146` · `app/escala/views_plano_folgas.py:115` · `app/folha/export.py:612` · `app/ponto/services/fechamento.py:1961` · `app/ponto/services/fechamento.py:1986` · `app/ponto/services/fechamento.py:2048`

## 17/12 05:28 · sessao d7facd901ecd · FILA-LIVRE · leitura · origem=Code

RESUMO: as três sondas de disputa convergem nos mesmos 17 casos, mas a 4418 ficou fora | proximo: medir o bloqueio da 4418 e conferir a rubrica de setembro no TXT vigente | onde: app/chamados/models.py:2077, app/folha/export.py:668

| Linha | Contagem da sonda | Destino | Motivo curto |
|---|---:|---|---|
| DISPUTA-4418-ABERTA-COM-TUDO-RESOLVIDO | 17 de 521 | Nova medida → RAIZ-DA-DISPUTA | A 4418 segue aberta e ficou fora do próprio recorte. `x_1_medidas.txt:1`, `app/docs/BACKLOG.md:1294` |
| WIZARD-FASE-ALCANCA-A-NAO-EXPORTADA | 83 de 360 | Fatia de tela do VINCULO-LINHA-DO-TEMPO | A opção já existe. O início sugerido cai abaixo do piso em 63 casos. `x_1_medidas.txt:3`, `app/colaboradores/views_fase.py:67`, `app/colaboradores/services/vinculo.py:68` |
| PREVISTO-EM-DUAS-[nome] | 519 dias de 17 pessoas | Nova medida após classificar as divergências | 514 juiz × grade e 5 grade × foto. Os grupos exigem explicações diferentes. `x_1_medidas.txt:5`, `app/docs/BACKLOG.md:1450` |
| 09-TURNO-ABERTO-EXPOSTA | 1 de 466, com 6 h | Nova medida do TXT vigente | O motor já zera. A linha de `DiaPago` e a rubrica entregue são registros distintos. `x_1_medidas.txt:7`, `app/ponto/motor_calculo_v2.py:1258`, `app/folha/export.py:668` |
| PREVISTO-ZERADO-SEM-GUARDA | 408 de 600 mensais | Fatia da guarda do escritor mensal | A escrita sem guarda existe. Os 408 são linhas com carimbo presente. `x_1_medidas.txt:9`, `app/ponto/services/fechamento.py:1954` |
| BUG-PLANTIO-NOTURNO-MAIS-1 | 5 de 998, 2 saídas +1 | Fatia de passivo da E1 | O vigia mede desacordo de dia de turno. A emissão já usa dia de turno. `x_1_medidas.txt:11`, `app/ponto/management/commands/vigia_plantio_overnight.py:60`, `app/chamados/services/disputa_emissao.py:1241` |
| INTERVALO-SEM-PREVISTO | 89 de 2.061 | Fatia de RAIZ-DA-DISPUTA-REAGE-A-REGEN | Pausa ausente agora admite mais de uma causa. `x_1_medidas.txt:13`, `app/docs/BACKLOG.md:2880` |
| C20-FIO-MUDO | 2 motivos em 1 dia | Nova medida do vigia | A fábrica reage ao evento. O contador pode incluir motivo já encaminhado ao DP. `x_1_medidas.txt:15`, `app/chamados/services/fabrica_da_celula.py:234` |
| BO-DISPUTA-SEM-PERGUNTA | 9 de 521 | Fatia F1/F2 da RAIZ-DA-DISPUTA | Nove abertas sem nenhuma pergunta, contidas nas 17 do C7. `x_1_medidas.txt:17`, `app/docs/CORTES.md:575` |
| BUG-PAR-FROTA-1110 | 156 dias, 0 aceitos pela porta do par | Fatia F3/F4; lista do DP se houver efeito em entregue | Meia validação pode ser espera legítima. K6 já protege os dias entregues nessa porta. `x_1_medidas.txt:19`, `app/chamados/services/materializacao.py:186`, `app/docs/CORTES.md:580` |
| DISPUTA-ZUMBI-1110 | 17 de 521 | Fatia C7 da RAIZ-DA-DISPUTA F3/F4 | São os mesmos 17, elegíveis pelo juiz, zero classificados como beco fechável. `x_1_medidas.txt:21`, `app/docs/BACKLOG.md:2680` |
| LOTE-VALIDAR-REGRESSAO-0311 | 429 de 2.236, até 200 na prévia | Nova medida; O284-A se a regressão reaparecer | Os 14,871 s são leitura da fila. O POST continua síncrono nesta cópia. `x_1_medidas.txt:23`, `app/chamados/services/validacao.py:1364`, `app/chamados/views_cobrar.py:249` |
| BO-0611-07-E4B-COBRE | 1 plano em 806 dias retidos | Fatia residual da O261 | O plano é de outro colaborador-dia. O item 07 ficou fora do DRY registrado. `x_1_medidas.txt:25`, `app/docs/RELATO-ARQUIVO.md:46989` |
| FDS-S1-C4-SEM-PORTA | 9 disputas, 13 perguntas | Fatia de RAIZ-DA-DISPUTA-REAGE-A-REGEN | O filtro mede ausência de resposta nos dois leitores consultados. A trava efetiva requer conferência. `x_1_medidas.txt:27`, `app/docs/BACKLOG.md:2357` |
| LAVRA-DAS-04H-NAO-ALCANCA-TODO-COLAB-DA-COMPETENCIA-ABERTA | 8 mensais ausentes, 1 delta mensal, 13 dias de furo | Fatia de FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO | Às 04h a grade agenda o backup. O mensal é atualizado por evento. `x_1_medidas.txt:29`, `app/config/crons.py:309`, `app/config/crons.py:1234` |
| ORIGEM-DISPUTA-NAO-DECLARADOS-VAZIO | 251 de 139.928 batidas | Fatia de ORIGEM-DISPUTA-S84-RETRO | Há origem fora das escolhas e há um escritor atual de `disputa_ancora`. A composição das 251 ficou por medir. `x_1_medidas.txt:31`, `app/ponto/models.py:16`, `app/chamados/services/materializacao.py:1828` |

Usei as linhas da cópia quando a numeração ou o estado do anexo diverge. Os registros de pouso citados abaixo são os que a documentação relata. O conteúdo atual da branch `main`, a execução em sombra e o estado de importação no Domínio ficam [nao verificado]. A saída raspada do previsto guardado termina no meio da lista de IDs. Usei os totais visíveis, sem atribuir autoria aos nulos. `app/docs/BACKLOG.md:1275`, `app/docs/BACKLOG.md:3296`, `x_2_linhas.txt:3298`, `x_1_medidas.txt:9`

### Leitura das 16 linhas

**1. DISPUTA-4418-ABERTA-COM-TUDO-RESOLVIDO.** A sonda selecionou abertas com zero perguntas vivas pelo C6. A 4418 existir, estar aberta e ficar fora implica ao menos uma pergunta viva pelo C6 naquele recorte, se a saída corresponde ao script. A descrição das 61 resolvidas é o histórico do BACKLOG. O estado atual dessas 61 e do chamado-pai fica [nao verificado]. C7 fecha quando também faltam respostas sem veredito. O evento de beco exige pai terminal e ausência de pergunta sem resposta com destino não terminal. Na origem, a pergunta é qual fato ainda sustenta o fio. Cadastro e aviso só cabem se esse fato apontar para eles. Os 17 são 17 pessoas e 8 pessoas-dias datados; o valor errado já exportado fica [nao verificado]. **Próxima pergunta:** na 4418, quantas perguntas o C6 mantém vivas, quantas têm resposta sem veredito e quantas estão presas à célula, ao destino ou à guarda? Levar o resultado à RAIZ, na fatia de fechamento já registrada. `x_1_medidas.txt:1`, `app/docs/BACKLOG.md:1294`, `app/chamados/juizes.py:1630`, `app/chamados/juizes.py:1742`, `app/chamados/models.py:2077`, `app/chamados/services/becos.py:25`, `app/chamados/signals.py:241`, `app/docs/BACKLOG.md:2680`

**2. WIZARD-FASE-ALCANCA-A-NAO-EXPORTADA.** A sonda contou 83 pessoas-dias em que o início proposto da vigência que cobria o plantão contraditório antecedia a janela corrente. Dos 83, 63 caem abaixo do piso da janela anterior. Os outros 20 ainda passam pelo juiz do vínculo, pelas guardas de célula entregue ou com holerite e pelo efeito real da paridade. A tela já oferece início da vigência e data declarada. Cabe nela mostrar o dia efetivo, o piso e quando a opção muda zero dias. Posto ausente é validação de cadastro já existente. **Próxima pergunta:** entre os 20, quantos passam por `julgar_vinculo`, mudam paridade em dia anterior ainda regenerável e alteram efetivamente um dia? Pessoas e dias após as guardas e dinheiro errado já exportado [nao verificado]. L-096, L-112 e o adendo do VINCULO-LINHA-DO-TEMPO já dão o destino. `x_1_medidas.txt:3`, `app/escala/services/fase_na_tela.py:98`, `app/escala/services/fase_na_tela.py:125`, `app/colaboradores/views_fase.py:67`, `app/colaboradores/services/vinculo.py:53`, `app/folha/export.py:709`, `app/ponto/portas/celula.py:278`, `app/docs/BACKLOG.md:1275`, `app/docs/BACKLOG.md:1283`, `app/docs/LEIS.md:116`, `app/docs/LEIS.md:162`

**3. PREVISTO-EM-DUAS-[nome].** Dos 519 dias, 94 são de setembro entregue e 425 estão em competências sem TXT vigente. Há 338 sem período no motor, 171 de intermitente fechado, 5 abertos e 5 fechados de outros ciclos. Os 171 são juiz × grade com grade igual à foto. A exceção do intermitente convocado permite previsto igual ao realizado, portanto é candidata a explicar parte desse grupo. As 5 diferenças grade × foto são de setembro. Uma foto anterior à ata atual é outra explicação possível. A grade lê a ata e usa o juiz como fallback; `DiaPago` extrai o previsto da grade de trabalho ou ausência. A guarda atual já permite derivar em memória com `calcular_devido=True`, e a pontualidade aberta já zera. **Próxima pergunta:** quanto sobra por pessoa-dia depois de conferir convocação, previsto igual ao realizado na ata, idade da foto e ausência/período? Nos casos restantes, que furo, falta ou piso muda pela regra e qual rubrica aparece diferente no TXT vigente? Efeito e dinheiro errado já exportado [nao verificado]. O menor encaminhamento é medir o escritor da ata e seus leitores pela L-024/S133, na fila de `BACKLOG.md:1450`; validar cadastro só onde a jornada declarada estiver errada. `x_1_medidas.txt:5`, `app/escala/utils.py:2219`, `app/escala/services/leitor_celula.py:525`, `app/ponto/services/cartorio.py:763`, `app/ponto/services/dia_pago.py:421`, `app/ponto/services/fechamento.py:650`, `app/ponto/motor_calculo_v2.py:1258`, `app/docs/LEIS.md:75`, `app/docs/LEIS.md:160`, `app/docs/BACKLOG.md:1450`

**4. 09-TURNO-ABERTO-EXPOSTA.** A sonda cruzou pontualidade positiva em `DiaPago` de setembro com turno aberto pela autoridade reavaliada hoje. Sobrou uma pessoa, um dia e 6 h gravadas. Uma mudança nos fatos entre a lavra da foto e a leitura atual pode explicar o cruzamento. O defeito histórico de desconto exportado e a troca do TXT 26 pelo 27 estão registrados no BACKLOG. As 6 h atuais terem entrado no TXT vigente fica [nao verificado]. O motor já zera atraso e saída antecipada em turno aberto ou par ínfimo. **Próxima pergunta:** a rubrica mensal de pontualidade da matrícula, no TXT que vale para aquela empresa, difere do mensal devido em memória? Se diferir, que parcela se atribui ao dia medido? Cabe lista do DP com os dois valores se houver diferença provada; a correção do entregue segue a porta de retrato e a trilha do TXT. `x_1_medidas.txt:7`, `app/ponto/services/espelho.py:1017`, `app/ponto/motor_calculo_v2.py:1233`, `app/ponto/motor_calculo_v2.py:1258`, `app/folha/export.py:400`, `app/folha/export.py:668`, `app/docs/BACKLOG.md:1451`, `app/docs/LEIS.md:114`, `app/docs/LEIS.md:160`

**5. PREVISTO-ZERADO-SEM-GUARDA.** Os 408 são mensais guardados de pessoas com algum vínculo e `previsto_em` preenchido. São 408 pessoas expostas, zero dias identificados. Os outros 192 têm carimbo nulo pela diferença dos totais; uma derivação sem grade também pode produzir nulo. A falha de escrita é verificável: `post_save` chama `invalidar_previsto`, que atualiza `previsto_em` e `atualizado_em` diretamente, sem consultar a guarda. A prontidão pode então consultar a grade ao vivo. O passivo específico de 612/935 tem restauração registrada; a entrada genérica continua aberta nesta cópia. **Próxima pergunta:** quantos mensais guardados passaram de preenchido a nulo após salvar vínculo, com prova da transição, e quantos mudaram prontidão ou rubrica do TXT? Afetados reais, dias e dinheiro exportado [nao verificado]. A menor fatia é a guarda na origem, entre `escala/signals.py` e o escritor em `ponto/services/fechamento.py`, com `folha/export.py::prontidao` de leitor. A fila condiciona a correção à E4B e a restauração do gravado ao `!`. `x_1_medidas.txt:9`, `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:1332`, `app/ponto/services/fechamento.py:1867`, `app/ponto/services/fechamento.py:1954`, `app/escala/signals.py:137`, `app/folha/export.py:1176`, `app/folha/export.py:1226`, `app/docs/BACKLOG.md:1530`, `app/docs/BACKLOG.md:1531`, `app/docs/CORTES.md:675`

**6. BUG-PLANTIO-NOTURNO-MAIS-1.** Em 46 dias de criação, o vigia contou 5 batidas S84 aprovadas, não retratadas, cujo dia de turno atribuído difere do `data_evento` da pergunta de hora. São 5 pessoas e 5 pares representados. Só duas são saídas com delta de um dia. Uma saída civil em D+1 pode pertencer corretamente ao turno D; a atribuição também pode cair no dia civil por falta de turno que reclame a batida. O contador não exige turno noturno nem verifica timestamp em D+2. A emissão e o ajuste já têm a regra de dia do turno nesta cópia. **Próxima pergunta:** nas duas saídas, qual marco, turno e dia a evidência identifica, houve fallback, o timestamp foi realmente plantado em D+2 e qual rubrica mudou nas duas datas? As duas são candidatas; afetados reais e dinheiro exportado [nao verificado]. A origem já tem a cura da emissão. O legado confirmado cabe no vigia/backfill da E1, ou em cadastro se a divergência for da fase declarada. `x_1_medidas.txt:11`, `app/ponto/management/commands/vigia_plantio_overnight.py:60`, `app/ponto/turnos.py:3036`, `app/chamados/services/disputa_emissao.py:1241`, `app/chamados/services/materializacao.py:783`, `app/chamados/juizes.py:313`, `app/docs/BACKLOG.md:2273`, `app/docs/BACKLOG.md:2715`, `app/docs/LEIS.md:147`

**7. INTERVALO-SEM-PREVISTO.** São 89 perguntas vivas de ida/volta em 45 dias de 8 pessoas, com célula atual sem pausa extraída. Pausa ausente e DNA incompleto podem cair juntos. Os 19 com escala geradora indenizável e os 25 com sinal de reescrita podem se sobrepor. O segundo contador usa o nascimento do **chamado de destino**, seu contexto e o carimbo da célula. Ele não data a emissão da pergunta. Há caminho de retirada do motivo com trilha e proteção para resposta/validação; seu alcance pela regeneração nesses casos fica [nao verificado]. **Próxima pergunta:** quantas perguntas cobravam marco existente no DNA na emissão e perderam o marco do mesmo dia, quantas nasceram com DNA completo sem pausa, quantas aguardam veredito legítimo e quais retêm a folha por essa causa? Dias efetivos e dinheiro exportado [nao verificado]. Cabe correção na origem pela reação à regeneração e retirada de contexto, aviso ao admin quando houver resposta e validação de cadastro nos casos confirmados pelo O49. A fila já aponta RAIA-INTERVALO e RAIZ-DA-DISPUTA-REAGE-A-REGEN. `x_1_medidas.txt:13`, `app/escala/utils.py:112`, `app/escala/services/regeneracao.py:141`, `app/chamados/models.py:2414`, `app/ponto/management/commands/reconciliar_grade.py:430`, `app/docs/BACKLOG.md:1504`, `app/docs/BACKLOG.md:2129`, `app/docs/BACKLOG.md:2880`, `app/docs/BACKLOG.md:2886`

**8. C20-FIO-MUDO.** Os 2 são motivos deduplicados por pessoa/dia/motivo, num dia de uma pessoa. Os 1.996 são chamados vivos na janela global antes das exclusões do contador. A abertura já emite evento, o consumidor já chama a fábrica e a varredura roda como alarme. O segundo contador pode contar motivo com Pauta DP de limbo já registrada; o leitor do primeiro considera essa pauta e reserva hoje e a parte de ontem ainda em janela ao vigia de hora. **Próxima pergunta:** quantos dos dois permanecem na janela da empresa após essas guardas, sem pauta, e qual estado do último evento? A ligação com retenção e dinheiro exportado fica [nao verificado]. Se restar falha de evento, cabe à E4A-2; pauta existente ou caso C5 usa o caminho do DP/cadastro. `x_1_medidas.txt:15`, `app/chamados/management/commands/disparar_perguntas_competencia.py:77`, `app/chamados/management/commands/disparar_perguntas_competencia.py:167`, `app/chamados/services/fabrica_da_celula.py:234`, `app/chamados/models.py:1046`, `app/chamados/reconciliador.py:1598`, `app/config/crons.py:1657`, `app/docs/BACKLOG.md:2253`

**9. BO-DISPUTA-SEM-PERGUNTA.** Aqui o recorte encontra a condição estrutural: 9 abertas com coleção de perguntas vazia, 9 pessoas, sem dia recuperado pelo script. Disputa nascida e já encerrada por `vazia` é estado previsto e ficou fora. O código já tem porta de encerramento e a S127 trava o chamado-pai sem pergunta. O núcleo que abre ou agrega disputa e a fábrica posterior ainda têm fronteiras distintas. As nove terem nascido por esse caminho fica [nao verificado]. **Próxima pergunta:** das nove, quantas têm pai, célula e ata, qual caminho as criou e quantas travam um chamado ou dia que efetivamente retém a folha? Dinheiro exportado [nao verificado]. A origem é o ciclo de abertura e emissão da RAIZ F1/F2, com a matriz dos estados e o contador de abertas vazias; o corte estacionou a obra avulsa. `x_1_medidas.txt:17`, `app/chamados/services/disputa_emissao.py:531`, `app/chamados/services/disputa_emissao.py:677`, `app/chamados/juizes.py:2721`, `app/chamados/models.py:2088`, `app/docs/BACKLOG.md:2592`, `app/docs/CORTES.md:573`, `app/docs/CORTES.md:575`, `app/docs/CORTES.md:629`

**10. BUG-PAR-FROTA-1110.** A sonda agrupou por disputa, data e sufixo da pausa e buscou metade viva com irmã do motivo complementar validada. Contou 156 pessoas-dias de 80 pessoas; as classes por pergunta somaram 27 em setembro entregue e 129 sem TXT vigente. A porta aceitou zero pares nesse teste. Ela exige resposta na metade examinada e irmã elegível única, e protege hora, ordem, data, materialização anterior e caso em que a metade já cabe sozinha. Espera de resposta é um falso positivo previsível. O caminho atômico do par já existe, e K6 protege a competência entregue. **Próxima pergunta:** quantas são espera, metade já no espelho ou legítima sozinha, recusa de dados ou par realmente partido cuja recomposição muda rubrica? Afetados líquidos e dinheiro errado já exportado [nao verificado]. Cabe F3/F4 para o par real, cadastro só se faltar marco e lista do DP para entregue conforme o corte aplicável. `x_1_medidas.txt:19`, `app/chamados/services/materializacao.py:140`, `app/chamados/services/materializacao.py:186`, `app/chamados/services/materializacao.py:876`, `app/chamados/services/validacao.py:656`, `app/docs/BACKLOG.md:2597`, `app/docs/BACKLOG.md:2674`, `app/docs/CORTES.md:580`

**11. DISPUTA-ZUMBI-1110.** A sonda contou `pode_fechar=True` nas abertas. Deu as mesmas 17 pessoas e 8 pessoas-dias da linha 1, incluindo as 9 da linha 9. Zero reconhecido como beco fechável. O reconciliador já consulta C7 ao lavrar sem turno aberto, e o caminho de beco também já existe. Elegibilidade agora não informa se houve ato depois de a última pergunta morrer, se outro escritor deixou de chamar C7 ou se a guarda mudou o resultado desde então. O BACKLOG registra 18 fechadas em 15/11 com zero dinheiro naquela rodada. **Próxima pergunta:** entre as 17 atuais, quantas ficaram elegíveis antes/depois do último carimbo, quantas tiveram um ato posterior responsável por fechar e em quais a trava do pai reteve algum dia? Dinheiro atual já exportado [nao verificado]. Cabe completar os chamadores e o contador no C7 da RAIZ F3/F4. Cadastro ou lista simples não fecha essa lacuna de ciclo de vida. `x_1_medidas.txt:1`, `x_1_medidas.txt:17`, `x_1_medidas.txt:21`, `app/chamados/models.py:2077`, `app/chamados/reconciliador.py:410`, `app/chamados/services/becos.py:25`, `app/ponto/services/fechamento.py:785`, `app/docs/BACKLOG.md:2680`

**12. LOTE-VALIDAR-REGRESSAO-0311.** Os 429 são perguntas classe A da fila atual, de 126 pessoas em 279 dias datados. A prévia limita a 200. As outras 1.807 pertencem às demais classes e saem daquele lote por desenho. O POST já valida pela mesma porta usada pelo chat, reclassifica no ato e separa recusados de não gravados; a chamada é síncrona. **Próxima pergunta:** em requisições reais de mesmo tamanho antes/depois de 03/11, qual etapa mudou o P50/P95 do POST e quantas refs foram recusadas, reoferecidas ou ficaram sem gravação? O script abaixo mede só a fila e suas consultas. Latência histórica do POST, pessoas/dias prejudicados e dinheiro exportado [nao verificado]. Cadastro e aviso podem explicar recusas da classe certa. Se a regressão reaparecer, o mecanismo pertence à O284-A/LOTE-VALIDAR-VIRA-JOB, cuja linha principal foi fechada sem mexida na cópia. `x_1_medidas.txt:23`, `app/chamados/services/validacao.py:1129`, `app/chamados/services/validacao.py:1158`, `app/chamados/services/validacao.py:1364`, `app/chamados/views_cobrar.py:249`, `app/docs/BACKLOG.md:2287`, `app/docs/BACKLOG.md:2717`, `app/docs/BACKLOG.md:2718`

**13. BO-0611-07-E4B-COBRE.** O resultado é um plano para um dia retido de outra pessoa na empresa 2/novembro, escolhido por `sem_porta`, presença de ato em `_PORTA` e ausência de limbo/bang. O item 07 está registrado para 14/10 de col836 e ficou fora dos dois DRYs registrados. O planejador já existe, exclui empresas guardadas do alvo explícito e pode propor `rejulgar`, que o executor só anota. Um plano elegível tampouco garante que a porta crie o efeito. **Próxima pergunta:** o dia específico do item 07 consta da retenção na competência calculada pela empresa, entra no censo explícito, e qual ato con

[truncado em 20000 de 39812 caracteres]

## 17/12 05:26 · sessao 2d09f8dcd5a2 · PREVISTO-ZERADO-SEM-GUARDA · leitura · origem=Code

RESUMO: 2 bloqueios | proximo: redesenhar a guarda na fronteira da transação e provar pelas portas reais | onde: app/ponto/services/fechamento.py:1967

**DECIDIDO PELA LEI 7b, L-113 e K6: redesenhar | contestavel.** Os dois laudos apontam `fechamento.py` e os bloqueios sobem de 1 para 2. O primeiro achado deixa de cumprir o PRONTO da obra. O segundo introduz uma forma de perder o ato da escala. A lei já define quais linhas proteger: chave cadastrada e TXT vigente para a empresa. O Code confere e registra a decisão antes de abrir construtor. Juízes novos = 0. `x_2_laudo_c6.md:1` · `x_1_laudo_c7.md:1` · `CLAUDE.md:162` · `CLAUDE.md:212` · `app/docs/LEIS.md:161` · `app/docs/CORTES.md:434` · `app/docs/BACKLOG.md:1530`

### 1. Os dois bloqueios

- **Entrega entre o aval e a escrita — bloqueia pelo PRONTO.** No previsto, `escala_remove_colab` chama `encerrar_vinculo`. O `atomic` salva a linha de `EscalaColaborador` e dispara o `post_save`. No caminho sem cobrança viva, o invalidador pode ler K6 livre, o TXT confirmar em outra conexão e só então o `UPDATE` adquirir a trava do mensal. No derivado, `aprovar_justificativa_dp` sem batida de saída materializada chega ao invalidador no `atomic` do ato, com Colaborador, disputas/chamados e justificativa já travados. O savepoint da competência consulta K6 e depois atualiza o mensal. Esses dois caminhos admitem a sequência por leitura estática. A corrida reproduzida [nao verificado]. `app/escala/views.py:283` · `app/colaboradores/services/vinculo.py:840` · `app/escala/signals.py:69` · `app/escala/signals.py:137` · `app/ponto/portas/celula.py:263` · `app/ponto/services/justificativa.py:155` · `app/ponto/services/justificativa.py:167` · `app/ponto/services/justificativa.py:242` · `app/ponto/services/fechamento.py:1965` · `app/ponto/services/fechamento.py:2013`
- **Efeito direto da corrida.** Zera `previsto_em` ou `derivado_em` e avança `atualizado_em`. Valor gravado, conteúdo do TXT e `DiaPago` ficam intactos nessa escrita. Os carimbos entram no hash do mensal e afetam prontidão, projeções vencidas e frescor do retrato. A main do diff já fazia a escrita sem guarda. A c7 reduz o universo em estado estável e deixa a janela aberta. A c6 barrava a janela pulando também as empresas que o K6 libera. O anexo informa 604 de 607 protegidas em 09/2026. As três liberadas são da empresa 1, com duas candidatas a previsto e zero a derivado. Efeito concorrente nessas linhas [nao verificado]. `app/ponto/services/fechamento.py:1972` · `app/ponto/services/fechamento.py:2028` · `app/ponto/management/commands/lavrar_dias_pagos.py:68` · `app/folha/export.py:1176` · `app/ponto/services/fechamento.py:2053` · `app/folha/retrato_folha.py:1427` · `x_4_diff.patch:5` · `x_4_diff.patch:41` · `x_2_laudo_c6.md:5` · `x_3_decisao_c6.md:15`
- **Erro SQL novo no juiz — bloqueia por regressão.** No mesmo `encerrar_vinculo`, a pré-seleção ou uma consulta do juiz pode abortar a transação PostgreSQL depois do `save()`. O `except` do sinal registra a falha, com a transação ainda abortada. O vínculo e a trilha daquele ato podem ser desfeitos. Na main, o `UPDATE` já podia falhar. A c7 acrescentou os pontos de falha de leitura. Reprodução na candidata [nao verificado]. `app/config/settings/saas.py:83` · `app/escala/signals.py:144` · `app/colaboradores/services/vinculo.py:840` · `app/ponto/services/fechamento.py:1965` · `x_4_diff.patch:5` · `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:435`

### 2. Onde serializar

`gerar_dominio_txt` abre o `atomic` da view e toma `FOR NO KEY UPDATE` na linha da **Empresa**, antes de consultar o portão e montar o TXT. A trava dura até o commit que torna o registro do TXT visível. O recálculo invocado pelo TXT é de leitura. A aprovação automática pode travar os **mensais selecionados** ao gravar o status. O recálculo de escrita guardado, a REGEN nominal, o comando de regerar TXT com `--aplicar` e a revisão de batidas usam a mesma trava de Empresa. `app/folha/views.py:104` · `app/folha/views.py:135` · `app/folha/views.py:181` · `app/folha/views.py:215` · `app/folha/views.py:266` · `app/folha/export.py:599` · `app/ponto/services/fechamento.py:1590` · `app/ponto/services/fechamento.py:1093` · `app/ponto/portas/regen_exportada.py:146` · `app/folha/management/commands/regerar_txt_dominio.py:65` · `app/ponto/services/par_relampago_na_lista.py:172`

A ordem impede tomar Empresa dentro dos invalidadores. Na justificativa seria **Colaborador → Empresa**, enquanto recálculo e REGEN fazem **Empresa → Colaborador**. No sinal do vínculo há também **Vínculo → Empresa** após o `save()`. O Plano de Folgas fornece a ordem inversa concreta, **Empresa → Colaborador → Vínculo**. A edição comum de ausência, quando entra sem travas prévias, já toma Empresa antes de Colaborador. Ela não é o exemplo da corrida para a mesma empresa. Deadlock reproduzido [nao verificado]. `app/ponto/services/justificativa.py:155` · `app/ponto/services/justificativa.py:167` · `app/ponto/services/fechamento.py:1099` · `app/ponto/portas/regen_exportada.py:148` · `app/colaboradores/services/vinculo.py:843` · `app/escala/views_plano_folgas.py:115` · `app/ponto/services/ausencia.py:75` · `app/ponto/services/ausencia.py:736`

**O predicado dentro do `UPDATE` fecha a janela entre consultas quando o TXT confirma antes de o comando começar.** Só cabe se a própria autoridade de vigência fornecer a seleção: primeiro o último registro por `(gerado_em, pk)` da tripla, depois a revogação desse último. Um `EXISTS` de qualquer TXT não revogado dá outra resposta. Ainda sobra o caso em que o `UPDATE` começa com o TXT sem commit e espera o mensal que a aprovação automática já travou. A confirmação durante a espera não renova a visão do comando sobre `ExportacaoDominio` em `READ COMMITTED`. Por isso o redesenho deve usar a trava existente na entrada dos atos que precisarem dela, antes das demais travas, e consultar K6 sob essa ordem. O ensaio PostgreSQL com duas conexões fica [nao verificado]. `app/folha/export.py:668` · `app/folha/models.py:134` · `app/folha/models.py:203` · `app/folha/views.py:215` · `app/folha/views.py:266` · `app/chamados/models.py:912` · `app/ponto/services/fechamento.py:1093`

### 3. Recorte da próxima volta

- **Previsto.** O menor savepoint fica em `invalidar_previsto`, da primeira avaliação da pré-seleção ao `UPDATE`. O `except` existente fica no sinal, depois da saída do bloco. O RED chama a porta real de encerramento e provoca erro SQL de verdade na seleção ou no K6. Deve comprovar vínculo e trilha confirmados, aviso registrado e carimbos intactos. O mutante põe a primeira leitura fora do savepoint. `app/ponto/services/fechamento.py:1954` · `app/escala/signals.py:144` · `app/colaboradores/services/vinculo.py:840` · `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:439`
- **Derivado e frota.** A transferência entra agora. A empresa relida precisa governar tanto o recorte quanto o veto. Retire o pré-veto mensal da frota ao delegar ao invalidador e preserve o K9 da célula. O RED usa instância antiga de A, corte 21, transferência gravada para B, corte 25, e fato em 22/09. A seleção tem de atingir setembro pela empresa B, inclusive pela frota. O teste atual usa dia 15 e só distingue a empresa do veto. O mutante reutiliza a instância antiga no agrupamento ou no recorte. `x_3_decisao_c6.md:26` · `app/ponto/services/fechamento.py:1923` · `app/ponto/services/fechamento.py:2017` · `app/ponto/portas/celula.py:124` · `app/ponto/portas/celula.py:247` · `app/ponto/janelas.py:36` · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:16` · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:101`
- **Falha parcial.** O derivado já protege o ato externo por savepoint. Hoje o `except` fora do laço encerra o processamento, devolve `0` e pode deixar escritas anteriores confirmarem. Nesta volta entra o isolamento da falha nova do juiz por competência, com RED que exige processar a próxima competência livre. A revisão geral do contrato de retorno parcial vai para linha de BACKLOG. A decisão anterior exigia paridade da seleção de `count()` e `update()`. Aprovação individual e reabertura seguem na fila do laudo. `app/ponto/services/fechamento.py:2004` · `app/ponto/services/fechamento.py:2024` · `app/ponto/services/fechamento.py:2035` · `x_3_decisao_c6.md:26` · `x_1_laudo_c7.md:11`
- **Selo da entrega para os dois escritores.** Coordenar duas conexões pelas portas reais, com o TXT confirmando entre consulta e escrita e com a escrita esperando o mensal que a geração travou. Exigir preservação dos três carimbos e do hash quando a entrega ganha, com empresa livre como controle. Matar os mutantes que usam o aval antigo, tiram a serialização ou aceitam TXT revogado. Para revogação, incluir registro anterior ainda sem marca de revogação e o último revogado. Isso morde o `EXISTS` ingênuo. `app/docs/BACKLOG.md:1530` · `app/folha/views.py:215` · `app/folha/views.py:266` · `app/folha/export.py:676` · `app/folha/models.py:195` · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:115` · `x_3_decisao_c6.md:28`

A revisão foi estática e em somente leitura. Execução dos REDs, mutantes, suíte completa, ocorrência das corridas em produção e correspondência da cópia ao commit inteiro [nao verificado]. [nao verificado]

## 17/12 05:25 · sessao 26490482b17a · - · - · origem=Ronald (tmux)

- **DISPUTA-4418, BO-DISPUTA-SEM-PERGUNTA e DISPUTA-ZUMBI** compartilham os mesmos 17 candidatos C7, de 17 pessoas e 8 dias datados. Os 9 casos sem pergunta são subconjunto, de 9 pessoas e zero dias datados. Nenhum é beco fechável. A 4418 está aberta e fora dos recortes, portanto o C6 da sonda encontrou pelo menos uma pergunta viva, se os resultados forem consistentes. O próximo censo deve caracterizar as vivas, respostas sem veredito, destino, tranca e carimbo por época e escritor. O C7 e o reconciliador já fecham pela porta prevista. A origem do BO segue fora do mesmo atomic entre nascimento e emissão. O S127 continua protegendo o chamado sem pergunta, e o contador existente observa disputas já fechadas como vazias. A lavra mensal roda independentemente de disputa aberta. Dinheiro exportado atribuível [nao verificado]. Fatias RAIZ F1/F2 para o nascimento e F3/F4/C7 para fechamento. `x_1_medidas.txt:1,17,21`, `app/chamados/models.py:2077-2108`, `app/chamados/juizes.py:1742-1755,2721-2737`, `app/chamados/reconciliador.py:410-418`, `app/chamados/services/becos.py:25-35`, `app/chamados/services/disputa_emissao.py:531,602,677-697`, `app/chamados/services/vigia_fio.py:742-749`, `app/ponto/services/fechamento.py:785-788`, `app/docs/BACKLOG.md:1294,2592,2598,2680`, `app/docs/CORTES.md:573,575`.
- **BUG-PAR-FROTA** mede 156 dias de 80 pessoas, com 27 classificados em competência exportada e 129 sem TXT vigente. Zero pares aceitos pelo leitor instanciado na sonda. A porta já materializa o par em savepoint e exige irmã única, respondida, do mesmo sufixo, no fato e sem materialização. A espera por resposta, a satisfação no espelho e a metade que passa sozinha são estados distintos. A próxima medida deve contar esses estados por `estado_aplicacao_pergunta`, lastro da metade validada e bloqueio K6, inclusive U163. O cadastro entra nos dias sem marco, pela F4-PAR-PELA-CELULA. F3/F4 recebe o residual e Pauta DP recebe diferença de exportada demonstrada. Valor já exportado errado [nao verificado]. `x_1_medidas.txt:19`, `app/chamados/services/materializacao.py:140-161,186-252,876-910,968-1037`, `app/chamados/services/validacao.py:656-701`, `app/docs/BACKLOG.md:2597,2674,2758`, `app/docs/CORTES.md:580,590`.
- **INTERVALO-SEM-PREVISTO** mede 89 perguntas vivas, 8 pessoas e 45 dias. As classes 19 com flag indenizável e 25 com destino anterior à reescrita podem se sobrepor. A ausência de chave em `pausas_de_celulas` também abrange DNA ausente ou sem marcos. `cobranca_orfa` na sonda compara a reescrita com o nascimento do chamado, e usa janela vazia. A porta de relavra já trata contexto, preserva resposta viva e encaminha esse caso ao admin. O emissor S128 lê os marcos do contexto. A hipótese de emissão após perda do fundamento depende da trilha `pergunta_emitida`, pois a pergunta não possui instante próprio de nascimento. Medir coincidência de dia forte, identidade da pausa, DNA completo, reescrita e ordem dos atos. Dinheiro exportado [nao verificado]. Fatia RAIZ-DA-DISPUTA-REAGE-A-REGEN com RAIA-INTERVALO e ESCRITOR-UNICO E2. O49 decide cadastro, e a flag sozinha não demonstra que o motor aplicou indenização. `x_1_medidas.txt:13`, `app/escala/utils.py:112-146`, `app/escala/services/regeneracao.py:117-155`, `app/chamados/services/disputa_emissao.py:1173-1198`, `app/chamados/models.py:3566-3579`, `app/chamados/services/tarefa_do_dia.py:552-561`, `app/ponto/management/commands/reconciliar_grade.py:430-474`, `app/ponto/motor_calculo_v2.py:925-930`, `app/docs/BACKLOG.md:846,1504,2129,2880,2886`.
- **FDS-S1-C4** mede 9 disputas, 13 perguntas, 7 pessoas, 12 dias, dos quais 7 também aparecem na retenção. A lista do app só põe perguntas não respondidas de disputa aberta entre pendentes. A publicação de `porta_app` requer pendência no app **e** ação de responder da tarefa. Os 14 excluídos por terem ação bruta sem app precisam ser classificados, inclusive para detectar casos que a sonda deixou passar. Os POSTs API/web testam propriedade e C6, e há outros caminhos por admin/Resolver dia. A sonda não exige disputa aberta nem bloqueio causal. Medir disputa aberta, pergunta de fato, marca exigível ou órfã, rota publicada e causa efetiva de retenção. Dimensão pós-filtro e dinheiro errado já exportado [nao verificado]. Fatia RAIZ-DA-DISPUTA-REAGE-A-REGEN com a classe já registrada de órfãs sem porta. `x_1_medidas.txt:27`, `app/chamados/services/pergunta_no_app.py:70-79,106-118`, `app/chamados/services/tarefa_do_dia.py:814-861,1185-1206`, `app/api/views.py:2588-2608`, `app/chamados/views.py:1238-1247,1275-1279`, `app/folha/fora_da_folha.py:119-169`, `app/docs/BACKLOG.md:2129,2174,2357`.

## 17/12 05:25 · sessao 4a6ab8205816 · - · - · origem=Ronald (tmux)

| Linha | Contagem | Destino | Motivo |
|---|---:|---|---|
| WIZARD-FASE-ALCANCA-A-NAO-EXPORTADA | 83 pessoas e dias contraditórios, 63 propostas abaixo do piso | Fatia de tela de VINCULO-LINHA-DO-TEMPO | A opção retroativa e a guarda já existem. Falta explicitar o alcance gravável. `app/docs/BACKLOG.md:1275`, `app/colaboradores/views_fase.py:67`, `app/colaboradores/services/vinculo.py:72` |
| PREVISTO-EM-DUAS-[nome] | 519 dias, 17 pessoas | Nova medida na linha existente | As comparações misturam ata versus juiz, ata versus foto e exceção do intermitente. `app/docs/BACKLOG.md:1450`, `app/escala/services/leitor_celula.py:527`, `app/escala/utils.py:2219` |
| 09-TURNO-ABERTO-EXPOSTA | 1 pessoa, 1 dia, 6 h na foto | Nova medida sobre o TXT vigente | A guarda já está no motor, e a diferença atual ainda precisa ser ligada ao TXT ou à foto antiga. `app/ponto/motor_calculo_v2.py:1258`, `app/docs/BACKLOG.md:1451`, `app/folha/models.py:86` |
| PREVISTO-ZERADO-SEM-GUARDA | 408 pessoas expostas, 192 mensais nulos, 0 dias datados | Fatia registrada, guarda no escritor após E4B | O `post_save` ainda zera o carimbo sem verificar a competência guardada. `app/docs/BACKLOG.md:1530`, `app/escala/signals.py:137`, `app/ponto/services/fechamento.py:1954` |
| LAVRA-DAS-04H-NAO-ALCANCA-TODO-COLAB-DA-COMPETENCIA-ABERTA | 1 diferença mensal, 8 mensais ausentes, 13 diferenças de furo por dia | Fatia de FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO | Às 04h está agendado o backup. O mensal reage a eventos por colaborador. `app/docs/CRONS.md:35`, `app/config/crons.py:1234`, `app/docs/BACKLOG.md:2611` |

- **Wizard.** Os 83 são pares pessoa e último plantão contraditório, não dias efetivamente alterados [anexo x_3, `wizard`]. A tela lê o início do vínculo que cobre esse dia, mostra data e prévia e aceita data declarada. O escritor recusa antes da janela anterior, sem posto ou para desligados. A célula ainda obedece à guarda por TXT ou holerite, e a paridade pode ser a mesma. Dos 20 dentro do piso, quantos passam por `julgar_vinculo`, quantos são `no_op`, quantos alteram cada dia real da competência anterior sem lavra e quantos chegam ao arquivo? Impacto efetivo e dinheiro [nao verificado]. O aviso pode reutilizar o parecer da porta e a prévia, exibindo piso, D e zero dias. `app/colaboradores/views_fase.py:67`, `app/templates/colaboradores/partials/_fase_12x36.html:35`, `app/colaboradores/services/vinculo.py:72`, `app/colaboradores/services/vinculo.py:119`, `app/folha/export.py:709`, `app/docs/LEIS.md:162`, `app/docs/BACKLOG.md:1283`.

- **Previsto em duas fontes.** São 514 juiz × grade e cinco exclusivamente grade × foto, todos em 09. São 94 em competência com TXT vigente e 425 sem TXT vigente. Dentro dos 519, há 171 intermitentes fechados compatíveis com a exceção da convocação, 338 sem período, cinco abertos e cinco fechados de outros tipos [anexo x_1]. Testar se cada intermitente cumpre a exceção e comparar carimbo de ata e de `DiaPago` antes de chamar qualquer diferença de defeito. A grade lê `ata.minutos_previstos` e só consulta o juiz se a ata estiver sem o campo. O cartório escreve a ata. A regeneração já julga antes de recalcular. O motor já zera a pontualidade do aberto. O `raise CompetenciaExportada` descrito historicamente na linha não representa a cópia. O modo leitura atual tem `calcular_devido=True`, que deriva mesmo sob guarda. Pergunta exata: quantas pessoas e dias fora da exceção e da fotografia anterior têm alteração observável em furo, falta, piso ou rubrica vigente? Impacto financeiro [nao verificado]. Se persistir, corrigir a fonte cartório/grade sob S133, sem regra nova em leitor. A linha cita depois da S5b. O BACKLOG mantém a troca distinta da escrita paralela e registra que E6 deixou de ser critério. `app/escala/utils.py:2219`, `app/escala/services/leitor_celula.py:527`, `app/ponto/services/cartorio.py:763`, `app/ponto/portas/celula.py:510`, `app/ponto/services/fechamento.py:650`, `app/docs/LEIS.md:75`, `app/docs/BACKLOG.md:1297`, `app/docs/BACKLOG.md:1450`, `app/docs/BACKLOG.md:2894`.

- **09 turno aberto.** A sonda usou a fotografia `motor` e a autoridade do período recalculada agora. Um dia aberto agora não prova que a rubrica era indevida no momento da foto. A aplicação histórica em quatro fechamentos e substituição TXT 26 → 27 estão registradas. A linha atual de 6 h ainda não foi ligada ao TXT [nao verificado]. Pergunta exata: pela matrícula, qual valor centesimal da rubrica de pontualidade no TXT vigente, qual no devido atual e a diferença permanece quando a composição do dia é reconstituída com o fato da lavra? Compare `competencia_entregue(..., registro=True).conteudo` à rubrica devida, com `calcular_devido=True`, `agregar_export_dominio`, `rubrica_atraso_parcial` e `_rubricas_map`, e conte separadamente indeterminação ou falta de foto. A rubrica mensal não atribui o delta ao dia sozinha. Diferença comprovada vai ao DP e à porta de exportação sob L-113 e DINHEIRO 2. `app/ponto/motor_calculo_v2.py:1258`, `app/docs/BACKLOG.md:1451`, `app/folha/export.py:310`, `app/folha/export.py:400`, `app/folha/export.py:684`, `app/folha/export.py:841`, `app/folha/export.py:1109`, `app/docs/LEIS.md:102`, `app/docs/LEIS.md:160`.

- **Previsto zerado.** 408 têm `previsto_em` preenchido e seriam atingidos por edição de vínculo. O total 600 menos 408 implica 192 nulos. A guarda só lista 09 e há um mensal por pessoa e competência. A sonda não mostrou quem escreveu os nulos. O recálculo também produz nulo quando a grade não responde. A escrita indevida desta rota está demonstrada no código e os dois casos anteriores foram restaurados por REGEN com prova registrada de zero diferença de dinheiro, hora ou motivo nos 463. O update altera carimbo e `atualizado_em`; a prontidão então passa de previsão gravada à grade atual. Pergunta exata: quantos dos 192 fizeram a transição após edição de vínculo com guarda vigente, quantos estavam nulos por ausência legítima de grade e quantos mudaram prontidão ou rubrica vigente? No lote atual [nao verificado]. Fixar o escritor de origem com a mesma guarda após E4B. HistoricoVinculo sozinho fornece associação temporal, e restauração exige o `!` registrado. `app/ponto/models.py:489`, `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:1333`, `app/ponto/services/fechamento.py:1867`, `app/ponto/services/fechamento.py:1954`, `app/folha/export.py:1176`, `app/folha/export.py:1226`, `app/docs/BACKLOG.md:1530`, `app/docs/BACKLOG.md:1531`, `app/docs/CORTES.md:675`.

- **Lavra.** A sonda recortou 599 pessoas em corrente de empresa ativa sem TXT vigente e sem tranca, achou 591 gravados e devido para 599. Uma diferença no vetor de rubricas e 13 dias de furo só incluem o comparável. A sobreposição, os dias das rubricas, as pessoas dos 13 e dinheiro histórico ou fora do sistema são [nao verificado]. O mensal corrente pode ser derivado em memória. O TXT segue caminho ordinário pelo gravado. O horário de 04h serve ao backup, e o cron de célula dispara mensal por evento para quem for tocado, enquanto `recalcular_fechamento` não tem cron. Carimbo de ontem pode ser legítimo. Pergunta exata da sonda: quantos dos 8+1+13 são as mesmas pessoas e quais dias já encerrados faltam em `DiaPago` ou têm `furo_apurado=NULL`, quais tiveram solicitação durável posterior ao carimbo e qual rubrica do devido mudaria no arquivo? `EventoCelula` oferece `pedido_recalculo`, `criado_em` e `recalculado_em` para essa via. Pela linha de fila, banda sobre base do ato por pessoa. `app/docs/CRONS.md:35`, `app/config/crons.py:1234`, `app/ponto/services/fechamento.py:2104`, `app/folha/export.py:826`, `app/escala/models.py:2000`, `app/ponto/portas/celula.py:1090`, `app/docs/BACKLOG.md:2611`, `app/docs/BACKLOG.md:3296`.

## 17/12 05:24 · sessao a022c3036a8d · - · - · origem=Ronald (tmux)

- **BUG-PLANTIO-NOTURNO-MAIS-1:** 5 divergências em 998 batidas elegíveis, 5 pessoas e 5 colab-dias, com somente 2 saídas atribuídas a `data_evento + 1`. O vigia inclui qualquer motivo `hora` e usa o dia civil quando nenhum turno reclama a batida. O contador também perde reaplicações em linhas antigas. A emissão e o plantio no dia do turno existem na cópia. Destino: vigia e medida de passivo na E1, sem obra de emissão. Para os dois candidatos, separar atribuição por turno de fallback civil, motivo, marco, D devido, D atribuído e entrega nas duas datas. Dano financeiro exportado [nao verificado]. `vigia_plantio_overnight.py:60–94`, `ponto/turnos.py:3036–3041`, `materializacao.py:783–787,1758–1767`, `disputa_emissao.py:1241–1259`, `juizes.py:313–348`, `BACKLOG.md:2273,2275,2549,2715`, `LEIS.md:127,147`.
- **C20-FIO-MUDO:** 2 motivos em 1 colab-dia, entre 1.996 chamados vivos na janela global. O segundo contador não aplica a proteção do primeiro para hoje/ontem do vigia de hora nem verifica se já existe Pauta DP válida para limbo entregue. O evento de nascimento e o consumidor de perguntas existem na cópia, e o cron é vigia. Destino: medir resíduo da E4A-2. Aplicar janela por empresa e guardas de prazo, intersectar `motivos_que_o_evento_deixou`, contar eventos pendentes/processados/com erro e dias retidos. Cadastro sem adesão vai à C5, Pauta de limbo já atendida é estado legítimo. Exportado incorreto [nao verificado]. `disparar_perguntas_competencia.py:77–125,162–192`, `fabrica_da_celula.py:199–219,234–265,288–301`, `chamados/models.py:1038–1047,1160–1166`, `reconciliador.py:1545–1556,1598–1609`, `BACKLOG.md:2586`, `LEIS.md:96`.
- **LOTE-VALIDAR-REGRESSAO-0311:** 429 elegíveis A de 2.236 perguntas, 126 pessoas, 279 dias. Prévia tem teto de 200. Os 14,871 s medem classificação, não POST. O POST segue síncrono e chama o escritor compartilhado com o chat, que reclassifica sob trava e separa validado de não gravado. B/C/D/sem marco e recusa após mudar o estado são legítimos. Destino: nova medida, com eventual fatia LOTE-VALIDAR-VIRA-JOB/O284-A se reaparecer evidência; dona consta morta sem mexida. Pergunta exata: com tamanho de lote controlado antes/depois de 03/11, qual tempo e resultado de GET prévia, POST, espera de trava, reclassificação e materialização, e quantas refs recusadas/reoferecidas? A sombra read-only mede apenas os leitores e universo; latência do POST e dano exportado [nao verificado]. `views_cobrar.py:249–285,375–392`, `validacao.py:1129–1210,1364–1392`, `BACKLOG.md:2287,2675,2717–2718`.
- **BO-0611-07-E4B-COBRE:** 1 dia col407 de 806 retidos, candidato a um ato no planejador, não confirmação do item 07. O registro na cópia identifica o caso 07 como col836 em 14/10, fora do universo do DRY histórico; teste o par exato. O censo tira competências guardadas e `ato_do_dia` prospectivo não executa. `_PORTA` aceita `rejulgar`, mas o executor apenas devolve `rejulgar_janela`; outros atos também podem recusar. Destino: fatia O261. Pergunta: col836 14/10 está retido na competência dada pela janela, em qual rota/causa, com qual guarda e ato disponível? Col407 tem registro de passivo F8 e guarda recusando apply em outro marco; valor exportado [nao verificado]. `RELATO-ARQUIVO.md:46989`, `BACKLOG.md:1348,2587,2719`, `vigia_fio.py:524–539,576–592`, `backfill_fio_morto_e4b.py:35–38,85–126,202–238`. [nao verificado]
- **ORIGEM-DISPUTA-NAO-DECLARADOS-VAZIO:** 251 de 139.928 valores fora das choices, 18 pessoas e 109 dias civis. O item é lacuna de teste, não contagem de erro financeiro. S84 já declarado e seu teste verifica fallback para valor fora da escolha. O selo E4C usa `manual` e `NAO_DECLARADOS={}` que não pertence ao leitor real. A procedência exibe valor cru, ou aviso para vazio, e usa carimbo se houver. `disputa_ancora` sai de escritor vivo fora das choices, sem FK no registro mostrado, mas com `pergunta_pk` na trilha. Destino: fatia da ORIGEM-DISPUTA-S84-RETRO com a vizinha de âncora, declarando valor no modelo e migração só de estado, teste representativo e sem reescrita de batida. Sonda conta âncora/vazias/outros com/sem lastro, aprovada/retratada e competência entregue; contribuição a rubricas erradas [nao verificado]. `test_e4c_f8_sem_banco.py:116–139`, `ponto/models.py:16–24`, `test_procedencia_batida.py:88–100`, `procedencia_batida.py:28–31,68–89`, `materializacao.py:1827–1839,1859–1875`, `registro_batida.py:223–224`, `BACKLOG.md:1865,3441–3442`.

## 17/12 05:22 · sessao bf5c18d2dd8c · FILA-LIVRE · leitura · origem=Code

RESUMO: reabertura preserva o histórico, mas ainda retira respostas vigentes; as outras quatro lacunas seguem no código | proximo: rodar a sonda em sombra antes de abrir as fatias | onde: app/docs/BACKLOG.md:2836,3298,3334,3414,3418

O anexo registra os cinco achados de fila. Ele não traz contagens de execução. Impacto em produção, execução da sonda e resultados da suíte Django ficam **[nao verificado]**. `x_1_linhas.txt:2838,3300,3337,3421,3425` [nao verificado]

## 1. REABRIR-QUESTIONARIO-DESTRUTIVO

- **Existe?** A perda do histórico foi curada. O escritor grava uma foto em `DecisaoPergunta` no mesmo ato que limpa a resposta vigente. O modal exibe essa foto em “Respostas anteriores”. Ainda existe a recobrança indevida pelo POST **Reabrir questionário** quando a disputa é mista: se houver respostas corrigíveis, ele as devolve a pendente antes de considerar as perguntas que já aguardavam resposta. `app/chamados/views.py:1429` · `app/chamados/services/disputa_emissao.py:1696,1730,1748` · `app/templates/chamados/partials/modal_fio.html:207`
- **Já faz? Cabe na origem?** Sim. O modal já oferece **Cobrar resposta**, que envia aviso e registra o envio. O POST de reabertura também já usa `recobrar_questionario` se houver pergunta muda viva e zero corrigíveis. A confirmação já informa que a resposta vigente sai da pergunta. Para simplesmente cobrar, a ação existente resolve. Para o POST lidar corretamente com disputa mista, a decisão precisa estar sob a trava da porta. `app/templates/chamados/partials/modal_fio.html:378,405` · `app/chamados/views_cobrar.py:24` · `app/chamados/views.py:1439` · `app/chamados/services/acoes_disputa.py:105`
- **Quanto afeta?** A sonda conta o estoque misto pelos juízes de corrigibilidade e vitalidade. Conta também respostas arquivadas por reabertura no dia do ato. A foto registra o que saiu da pergunta. A intenção do clique e a existência de outra pendência naquele instante são **[nao verificado]**. `app/chamados/juizes.py:971,1997` · `app/chamados/models.py:4311` · `app/chamados/services/disputa_emissao.py:1730`
- **Lei, fatia e RED esperado.** `REABRIR-NAO-DESTROI` consta como pousada. O complemento segue na porta da família chamado, **depois do export**. L-007 exige escritor e trilha. L-130 manda tirar texto e instante juntos quando a intenção é realmente corrigir. A menor fatia é decidir a recobrança sob a trava em `views.py`/`acoes_disputa.py`, com o mesmo critério no detalhe e no modal. Reusar `recobrar_questionario` para cobrança e `reabrir_para_correcao` para correção explícita. RED esperado no POST misto com uma corrigível e uma pendente viva: a pendente é cobrada e a resposta vigente, seu instante e sua trilha ficam intactos. Usar a bateria de reabertura da UI como base. `app/docs/BACKLOG.md:846,1250,3298` · `app/docs/LEIS.md:65,153` · `app/chamados/services/disputa_emissao.py:1663,1846` · `app/templates/chamados/detalhe_local.html:322` · `app/chamados/tests/test_ui_resposta_diz_o_que_e.py:412`

## 2. ANCORA-GUARDA-E-DIA-FILA

- **Existe? Já faz?** As duas lacunas seguem. A emissão verifica categoria, estado e duplicata antes da trava e segue para `abrir_conversa` sem reler essas condições. A porta de conversa grava o dia civil do pedido e deixa a linha fora do índice de unicidade das perguntas de fato. A validação envia esse dia civil ao fechamento. O plantio já resolve o dia pelo instante declarado e, se criar uma batida nova, a porta da batida também agenda o fechamento pelos dias apurados. O reaproveitamento de uma batida idêntica retorna antes desse agendamento. O segundo caminho pode cobrir a competência certa, com o primeiro ainda recebendo a data errada. `app/chamados/services/disputa_emissao.py:1361,1376,1416` · `app/chamados/models.py:3331,4288` · `app/chamados/services/validacao.py:815` · `app/chamados/services/materializacao.py:643,1819` · `app/ponto/registro_batida.py:199,228,254`
- **Quanto afeta? Cabe na origem?** A sonda conta perguntas não materializadas que coexistem para o mesmo chamado-alvo. Para o dia, compara a validação vigente com o dia que o plantio resolve e conta à parte a troca de competência pela função real do fechamento. O fechamento trabalha por competência. Callback executado, efeito financeiro e duplicatas já desfeitas são **[nao verificado]**. Cadastro ou aviso não fecha a race. Uma declaração retroativa válida continua precisando do dia declarado. `app/chamados/services/disputa_emissao.py:1368` · `app/chamados/services/materializacao.py:643,1795` · `app/ponto/services/fechamento.py:1926,2174,2211`
- **Lei, fatia e REDs esperados.** A fila exige medir duplicata e dia antes da abertura. B2 preserva `data_evento` como dia do pedido na conversa, e L-112 reserva a definição da fase ao cadastro do vínculo. Primeiro, em `disputa_emissao.py`, reler o chamado e repetir a guarda de duplicata sob a trava, na mesma porta usada pelo detalhe e pelo fio. REDs: dois pedidos simultâneos geram uma única pergunta pendente e um chamado encerrado durante a espera não recebe pergunta. Depois, em `validacao.py`, usar o dia já resolvido pelo plantio da âncora para o evento do fechamento. RED: pedido e primeira entrada em competências diferentes, verificando os argumentos enviados ao fechamento. Preservar como controle a nova confirmação legítima após a colisão tratada pelo teste A3. `app/docs/BACKLOG.md:3334` · `app/docs/LEIS.md:162` · `app/chamados/views.py:457` · `app/chamados/services/fio.py:779` · `app/chamados/tests/test_fio_ancora.py:88` · `app/chamados/tests/test_saida_noturna_c56_ancora.py:193`

## 3. HJ-071

- **Existe? Já faz?** Falta mostrar o par `hora_ini–hora_fim` no dia do turno. A aprovação e a edição já gravam o par pela mesma porta de `Ausencia`. O espelho já recebe a ausência eleita para o dia. O cartão mostra o rótulo e o PDF usa a palavra do dia, que pode trazer a duração abonada. A duração e o horário previsto da escala são outros dados. `app/ponto/models.py:769` · `app/ponto/services/ausencia.py:1188,1262` · `app/ponto/services/espelho.py:597,868` · `app/templates/ponto/espelho.html:206` · `app/relatorios/pdf_espelho.py:609,625` · `app/ponto/services/dia_decidido.py:274`
- **Quanto afeta? Cabe na origem?** A sonda conta o tipo `declaracao` com par completo ou incompleto no cadastro e quantos pares completos são eleitos pela mesma cobertura do espelho. Usei `declaracao` como o código de **Declaração de comparecimento**. Para registro sem período, o DP já pode preencher pela porta. Para registro completo, a fatia é de exibição. O estoque e o alcance dos tipos adicionais de declaração são **[nao verificado]**. `app/ponto/models.py:674,772` · `app/ponto/turnos.py:2876,2931` · `app/ponto/views.py:2910`
- **Lei, fatia e RED esperado.** HJ-071 manda medir a gravação primeiro e fica na fila 2 de UI. O corte da cobertura parcial já define a origem do período. Projetar uma vez no dado do dia em `ponto/services/espelho.py` e consumir no cartão e no PDF. O escritor continua sendo `ausencia.decidir`. RED esperado nos dois renders com uma declaração `23:00–07:00`: o mesmo par aparece no dia inicial do turno. Controle de legado: registro sem par não ganha horário inventado. `app/docs/BACKLOG.md:3414` · `app/docs/CORTES.md:478,489` · `app/docs/LEIS.md:60` · `app/ponto/services/ausencia.py:1176,1195` · `app/relatorios/pdf_espelho.py:242`

## 4. HJ-075-EC-FIRST

- **Existe? Já faz?** A API escolhe um `EscalaColaborador` ativo por `.first()` e usa seu tipo de escala nos 14 dias. `eh_dia_trabalho` pode acertar pela célula do dia, enquanto horários e cabeçalho ainda saem do vínculo escolhido no início. O juiz `vinculo_do_dia` já existe e considera a geradora da célula e a vigência. O `SEMSELO5` ainda lista a rota como aberta. A hipótese de cache do HJ-075 fica **[nao verificado]**. `app/api/views.py:898,913,939` · `app/escala/models.py:1228` · `app/escala/alimentacao.py:240,282` · `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:207` · `app/docs/BACKLOG.md:3417`
- **Quanto afeta? Cabe na origem?** A sonda chama a rota real, observa qual vínculo ela usa e compara por dia com `escala_vigente`. Conta divergência de vínculo para contas ativas, inclusive quando apenas um caminho encontra vínculo. Divergência visível em cada payload fica **[nao verificado]**. Validar vigências ajuda a corrigir cadastro impossível. Uma troca válida dentro dos 14 dias ainda exige que a API pergunte pelo vínculo de cada dia. `app/api/views.py:898,911` · `app/escala/servico_jornada.py:15` · `app/docs/LEIS.md:72,124`
- **Lei, fatia e RED esperado.** Fila 1 estrutural, **juiz antes do sítio**, com L-002 e o juiz já registrado. A fatia é a rota em `api/views.py`: carregar a janela, ler `vinculo_do_dia` e os marcos da célula para cada dia, e usar o vínculo de hoje no cabeçalho. Escritores de vínculo e célula ficam fora da fatia. RED esperado pela rota: vínculo atual e sucessor com horários distintos, troca no meio da janela e cada dia com os horários do próprio vínculo. Acrescentar o caso sem vínculo vigente hoje e com um vínculo futuro. Após migrar, a rota sai da lista aberta do selo. `app/docs/BACKLOG.md:3418` · `app/docs/LEIS.md:60` · `app/core/juizes.py:1339` · `app/escala/models.py:1237` · `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:207,367`

## 5. ACESA-ORFA-PROXIMIDADE

- **Existe? Já faz?** Sim. Com parte do DNA presente na régua e um marco ausente dela, `lampadas_do_dia` pode acender esse marco com uma órfã a até 30 minutos. `ata_do_dia` conserva a mesma hora em `orfas`. Rodei a função real isolada com DNA `08:00–17:00`, régua só com a entrada e órfã `17:20`: a interseção foi **1**, contra **0** no controle sem a órfã. A correção O118 já alimenta o pareador com as pausas do DNA. O ramo para marco fora da régua continua aberto. `app/ponto/services/cartorio.py:670,690,731,771,780` · `app/escala/utils.py:28,66`
- **Quanto afeta? Cabe na origem?** A sonda recompõe a grade pela entrada usada no cartório e chama `ata_do_dia` com e sem as órfãs. Conta dias em que uma hora órfã acrescenta uma luz, evitando tratar como prova a mera coincidência de duas batidas no mesmo minuto. É uma reprodução sobre os insumos da sombra. Quantas atas históricas foram gravadas assim é **[nao verificado]**. Cadastro ou aviso não resolve a dupla atribuição. `app/ponto/services/cartorio.py:1352,1370,1378` · `app/ponto/tests/test_o118_orfa_que_acendeu.py:110` · `app/core/juizes.py:222`
- **Lei, fatia e RED esperado.** A fila põe a correção depois do item 3 do TIPO e separa mudança de formato de mudança de leitor. Fechar a atribuição na grade/pareador em `escala/utils.py` e fazer `lampadas_do_dia` consumir essa atribuição, tanto na ata em memória da grade quanto no cartório. A gravação passa por `lavrar_veredito`. Os leitores de lâmpadas e sobras continuam lendo a ata. RED esperado: acrescentar ao selo O118 a régua sem um marco do DNA com sobra a até 30 min. A mesma ocorrência deve ter um destino único. Manter os controles de duas batidas no mesmo minuto e de órfã legítima. `app/docs/BACKLOG.md:2110,2833,2834,2836` · `app/docs/LEIS.md:97` · `app/escala/utils.py:1849,2043` · `app/ponto/services/cartorio.py:2183` · `app/ponto/portas/celula.py:1203` · `app/escala/services/leitor_celula.py:170,247` · `app/ponto/tests/test_o118_orfa_que_acendeu.py:86,110,149`

## Sonda única de leitura

Para `bin/sonda_leitura.sh --sombra /caminho/sonda_fila.py`. A janela é **01/10 a 16/12/2026**, inclusiva. A API usa **hoje a hoje + 13**, conforme a rota. Os dias de plantio correspondentes podem cair fora da janela do pedido. `colab_dias` conta pares distintos e `datas` conta dias de calendário distintos. A sintaxe foi validada. Execução com Django e banco **[nao verificado]**. `bin/sonda_leitura.sh:56,67,216,239` · `app/api/views.py:906`

```python
from collections import Counter, defaultdict
from datetime import date, datetime, time, timedelta
import logging
from unittest.mock import patch

from django.utils import timezone
from django_tenants.utils import schema_context
from rest_framework.test import APIRequestFactory, force_authenticate

from api.views import api_escala_v2
from chamados.juizes import pergunta_viva, perguntas_corrigiveis, q_nao_respondida
from chamados.models import DecisaoPergunta, DisputaSupervisao, PerguntaDisputa
from chamados.services.materializacao import _dia_do_plantio, instante_da_resposta_data_hora
from colaboradores.models import Colaborador
from escala.models import CelulaDia, EscalaColaborador
from escala.servico_jornada import escala_vigente
from escala.utils import montar_grade_prevista_periodo
from ponto.models import Ausencia
from ponto.services.cartorio import ata_do_dia
from ponto.services.fechamento import competencia_do_fato
from ponto.turnos import batidas_apuraveis, cobertura_ausencia_periodo, dias_da_ausencia

INI, FIM = date(2026, 10, 1), date(2026, 12, 16)
AGORA = timezone.now()
HOJE = timezone.localdate(AGORA)
UM_DIA = timedelta(days=1)
logging.disable(logging.CRITICAL)


def imprime(rotulo, pares):
    print(f"{rotulo} colaboradores={len({c for c, _ in pares})} "
          f"colab_dias={len(pares)} datas={len({d for _, d in pares})}", flush=True)


def reabertura():
    respostas, pendencias = set(), set()
    for d in DisputaSupervisao.objects.filter(fechada_em__isnull=True).iterator():
        corrigiveis = list(perguntas_corrigiveis(d).values_list("data_evento", flat=True))
        if not corrigiveis:
            continue
        qs = PerguntaDisputa.objects.filter(q_nao_respondida(), disputa=d).prefetch_related("decisoes")
        pendentes = [p.data_evento for p in qs if pergunta_viva(p, agora=AGORA)]
        if pendentes:
            respostas.update((d.colaborador_id, dia) for dia in corrigiveis if dia and INI <= dia <= FIM)
            pendencias.update((d.colaborador_id, dia) for dia in pendentes if dia and INI <= dia <= FIM)
    imprime("reabertura_mista_respostas_corrigiveis", respostas)
    imprime("reabertura_mista_pendencias_vivas", pendencias)

    reabertura_ato = DecisaoPergunta.REABERTURA
    qs = PerguntaDisputa.objects.filter(
        decisoes__ato=reabertura_ato, decisoes__ato_em__date__range=(INI, FIM)
    ).select_related("disputa").prefetch_related("decisoes").distinct()
    fotos = {(p.disputa.colaborador_id, timezone.localdate(a.ato_em))
             for p in qs.iterator(chunk_size=200) for a in p.respostas_anteriores()
             if a.ato == reabertura_ato and INI <= timezone.localdate(a.ato_em) <= FIM
             and (a.ato_texto or "").strip()}
    imprime("reabertura_resposta_arquivada_dia_do_ato", fotos)


def ancora():
    grupos = defaultdict(list)
    ancoras = PerguntaDisputa.objects.filter(
        motivo="ancora_ausente", chamado_destino__categoria="ancora_limbo")
    for alvo, cid, dia in ancoras.filter(materializada_em__isnull=True).values_list(
            "chamado_destino_id", "disputa__colaborador_id", "data_evento").iterator():
        grupos[alvo].append((cid, dia))
    duplicadas = {(cid, d) for ps in grupos.values() if len(ps) > 1
                  for cid, d in ps if d and INI <= d <= FIM}
    imprime("ancora_duplicatas_sem_materializacao", duplicadas)

    pedidos, fatos, competencias, ilegivel = set(), set(), set(), set()
    qs = PerguntaDisputa.objects.filter(
        motivo="ancora_ausente", conversa=True, tipo_resposta="data_hora",
        data_evento__range=(INI, FIM)).select_related(
            "disputa__colaborador__empresa", "celula").prefetch_related("decisoes")
    for p in qs.iterator(chunk_size=200):
        if DecisaoPergunta.composta(p).validada_em is None:
            continue
        instante = instante_da_resposta_data_hora(p, [])
        dia = _dia_do_plantio(p, instante) if instante is not None else None
        c = p.disputa.colaborador
        chave = (c.pk, p.data_evento)
        if dia is None:
            ilegivel.add(chave)
        elif dia != p.data_evento:
            pedidos.add(chave)
            fatos.add((c.pk, dia))
            if competencia_do_fato(c, p.data_evento) != competencia_do_fato(c, dia):
                competencias.add(chave)
    imprime("ancora_dia_do_pedido_diverge", pedidos)
    imprime("ancora_dia_de_plantio_correspondente", fatos)
    imprime("ancora_competencia_diverge_dia_do_pedido", competencias)
    imprime("ancora_validada_sem_dia_apuravel", ilegivel)


def declaracao():
    gravado, incompleto, espelho = set(), set(), set()
    qs = Ausencia.objects.filter(tipo="declaracao", data__lte=FIM)
    for a in qs.iterator():
        dias = dias_da_ausencia(a.tipo, a.data, a.data_fim, INI, FIM)
        destino = gravado if a.hora_ini is not None and a.hora_fim is not None else incompleto
        destino.update((a.colaborador_id, dia) for dia in dias)
    for cid in {c for c, _ in gravado | incompleto}:
        for dia, a in cobertura_ausencia_periodo(cid, INI, FIM, para="cobranca").items():
            if a.tipo == "declaracao" and a.hora_ini is not None and a.hora_fim is not None:
                espelho.add((cid, dia))
    imprime("hj071_declaracao_periodo_gravado", gravado)
    imprime("hj071_declaracao_periodo_incompleto", incompleto)
    imprime("hj071_declaracao_com_periodo_eleita_no_espelho", espelho)


def escala_app():
    divergencias = set()
    fabrica = APIRequestFactory()
    original = EscalaColaborador.eh_dia_trabalho
    usados = {}

    def observar(ec, dia, *args, **kwargs):
        usados[dia] = ec.pk
        return original(ec, dia, *args, **kwargs)

    contas = Colaborador.objects.filter(usuario__is_active=True).select_related("usuario")
    for c in contas.iterator():
        usados.clear()
        req = fabrica.get("/api/escala/v2/")
        force_authenticate(req, user=c.usuario)
        with patch.object(EscalaColaborador, "eh_dia_trabalho", observar):
            with patch.object(timezone, "now", return_value=AGORA):
                resposta = api_escala_v2(req)
        if resposta.status_code != 200:
            raise RuntimeError("A API de escala recusou a consulta da sonda")
        for i in range(14):
            dia = HOJE + i * UM_DIA
            ec = escala_vigente(c, dia)
            if usados.get(dia) != getattr(ec, "pk", None):
                divergencias.add((c.pk, dia))
    imprime("hj075_vinculo_do_dia_diverge", divergencias)


def orfas():
    def acesas(ata):
        return Counter(l["luz"] for l in ata["lampadas"] if l["acesa"] and l.get("luz"))

    def meia_noite(dia):
        return timezone.make_aware(datetime.combine(dia, time.min))

    atingidos = set()
    janela = CelulaDia.objects.filter(data__range=(INI, FIM))
    for cid in janela.order_by().values_list("colaborador_id", flat=True).distinct().iterator():
        cels = list(janela.filter(colaborador_id=cid).select_related("colaborador").order_by("data"))
        c, d0, d1 = cels[0].colaborador, cels[0].data, cels[-1].data
        bs = list(batidas_apuraveis(c, meia_noite(d0 - UM_DIA),
                  meia_noite(d1 + 3 * UM_DIA) - timedelta(microseconds=1)))
        ref = d1 + UM_DIA
        grade = montar_grade_prevista_periodo(c, bs, dias=(d1 - d0).days + 2, ref=ref, agora=AGORA)
        por_data = {ref - i * UM_DIA: dia for i, dia in enumerate(grade["dias"])}
        for cel in cels:
            dia = por_data.get(cel.data)
            if not dia or not dia.get("orfas"):
                continue
            marcos = grade.get("marcos") or []
            ata = ata_do_dia(dia, marcos, cel.dna, incluir_razoes=False)
            controle = ata_do_dia(dict(dia, orfas=[]), marcos, cel.dna, incluir_razoes=False)
            if (acesas(ata) - acesas(controle)).keys() & set(ata["orfas"]):
                atingidos.add((cid, cel.data))
    imprime("acesa_orfa_reproduzida_na_ata", atingidos)


with schema_context("juliani"):
    reabertura()
    ancora()
    declaracao()
    escala_app()
    orfas()
```

## 17/12 05:20 · sessao 1ca0a0721f3a · PREVISTO-ZERADO-SEM-GUARDA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | proximo: serializar a guarda com a entrega do TXT e isolar falhas do juiz | onde: app/ponto/services/fechamento.py:1967

## BLOQUEIO

1. **O TXT pode ser entregue depois do aval e antes da escrita.** Se o K6 vê a competência livre e outro processo confirma o primeiro TXT vigente antes do `UPDATE`, os dois invalidadores ainda podem zerar o carimbo e avançar o toque. O filtro do `UPDATE` confere a empresa consultada, mas não reconfirma o TXT. O `atomic` do derivado isola falhas, sem adquirir a trava de Empresa que a geração do TXT e o recálculo usam. Na main, os dois já podiam tocar uma entrega, pois escreviam sem perguntar. A c6 pulava a chave inteira e barrava esse cenário. A c7 reabre a janela na decisão que autoriza a escrita e deixa de cumprir a preservação exigida para a edição de vínculo. Corrida observada em produção [nao verificado]. `app/ponto/services/fechamento.py:1965`, `:1972`, `:2013`, `:2020`, `:2028`, `:1099` · `app/folha/views.py:104`, `:135`, `:266` · `app/folha/export.py:599` · `app/docs/BACKLOG.md:1530` · `x_1_diff.patch:5` · `x_2_delta_c7.patch:5`

2. **Uma falha nova de SQL no juiz pode derrubar o ato que salvou a escala.** Em `invalidar_previsto`, exceção na pré-seleção ou no juiz sai antes do único `UPDATE`. O `post_save` captura e registra o erro. Dentro de uma porta como `encerrar_vinculo`, um erro SQL que aborte a transação PostgreSQL deixa o `atomic` do ato comprometido, pois a consulta acrescentada pela c7 não tem savepoint próprio. Na base, o `UPDATE` já podia falhar, mas esse caminho de falha nas leituras do juiz não existia. No derivado, o savepoint protege o ato externo, mas o erro novo do juiz interrompe o laço inteiro, inclusive competências livres posteriores. Reprodução na candidata [nao verificado]. `app/ponto/services/fechamento.py:1965`, `:1972`, `:2012`, `:2020`, `:2035` · `app/escala/signals.py:144` · `app/colaboradores/services/vinculo.py:840` · `app/config/settings/prod.py:9` · `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:435`

## FILA

1. **Aprovação individual.** O `save()` inteiro grava novamente os dois carimbos da instância e avança `atualizado_em` via `auto_now`. A view lê o fechamento e aplica as travas de aprovação, sem usar a guarda como veto à escrita. Já existia na base e ficou fora do delta. `app/ponto/services/fechamento.py:1602` · `app/ponto/models.py:483`, `:496` · `app/ponto/views.py:1504`, `:1529`, `:1539` · `x_3_laudo_c6.md:11`
2. **Reabertura da competência.** `reabrir_periodo` avança `atualizado_em` nos mensais aprovados da empresa sem consultar a guarda. Já existia na base e ficou fora do delta. `app/ponto/services/fechamento.py:1738`, `:1755` · `app/ponto/views.py:1567` · `x_3_laudo_c6.md:12`
3. **Transferência com instância antiga.** O derivado ainda calcula as competências com `colaborador.empresa` da instância recebida. A frota também agrupa e pode vetar antes da chamada usando essa instância. O recorte antigo e o pré-veto já existiam na base. A releitura antes do recorte e a retirada do pré-veto, previstas na decisão da c7, ficaram pendentes. No caminho liberado pela frota, a c7 pode consultar o mesmo juiz de novo. `app/ponto/services/fechamento.py:1923`, `:2011`, `:2017` · `app/ponto/portas/celula.py:124` · `x_4_decisao.md:26`
4. **Retorno parcial do derivado.** Em caso de erro, volta `0` e registra aviso. O savepoint da competência que falhou é desfeito, as competências seguintes ficam sem processar e as escritas anteriores podem persistir se o chamador confirmar a transação. O retorno `0` após progresso parcial já existia na base. Com dados estáveis e sem erro, `count()` e `update()` usam a mesma seleção. Chamadas separadas podem divergir se mudarem o TXT, a empresa ou os candidatos. `app/ponto/services/fechamento.py:2002`, `:2010`, `:2023`, `:2035` · `x_1_diff.patch:43`

## Censo dos carimbos

| Campo | Escritores | Leitores |
|---|---|---|
| `previsto_em` | Recálculo pelos ramos `save()` e `update()`, invalidador do `post_save` da escala, REGEN nominal, restauração se o campo vier nomeado e `save()` inteiro da aprovação. `app/ponto/services/fechamento.py:1332`, `:1345`, `:1370`, `:1414`, `:1607`, `:1642`, `:1672`, `:1972` · `app/escala/signals.py:137` | Prontidão, filtro do invalidador, conferência da REGEN e hash do mensal do lavrador. `app/folha/export.py:1176` · `app/ponto/services/fechamento.py:1959` · `app/ponto/portas/regen_exportada.py:158` · `app/ponto/management/commands/lavrar_dias_pagos.py:68` |
| `derivado_em` | Recálculo nos dois ramos de escrita, invalidador, restauração que zera por padrão e `save()` inteiro da aprovação. `app/ponto/services/fechamento.py:1369`, `:1415`, `:1607`, `:1685`, `:2028` | Filtro do invalidador, contador e listagem de vencidas, teto da ausência sem fim, snapshot da REGEN e hash do lavrador. `app/ponto/services/fechamento.py:2015`, `:2068`, `:2095` · `app/ponto/management/commands/projecoes_vencidas.py:64` · `app/ponto/services/ausencia.py:185` · `app/ponto/portas/regen_exportada.py:173` · `app/ponto/management/commands/lavrar_dias_pagos.py:68` |
| `atualizado_em` | `auto_now` nos saves completos e updates explícitos do recálculo, REGEN, restauração, reabertura da competência e ambos os invalidadores. `app/ponto/models.py:483` · `app/ponto/services/fechamento.py:1387`, `:1642`, `:1696`, `:1758`, `:1972`, `:2028` | Frescor do retrato por `Max(atualizado_em)` contra `lavrado_em`, fuso e snapshot da REGEN. `app/folha/retrato_folha.py:1427` · `app/ponto/portas/regen_exportada.py:166`, `:173` |

A foto E4B lê os três campos. A REGEN nominal exige guarda sob trava, e a restauração genérica veta a chave cadastrada antes de escrever. Aprovação em lote e reabertura individual ou em lote também podem escrever no mensal, mas as operações alteram campos de aprovação e status, sem gravar os três carimbos. `app/chamados/services/foto_e4b.py:258`, `:301` · `app/ponto/portas/regen_exportada.py:146`, `:156` · `app/ponto/services/fechamento.py:1590`, `:1611`, `:1616`, `:1675`

## Empresa, custo e alcance

- **Empresa e competência.** O mensal é único por colaborador, mês e ano. `invalidar_previsto` consulta a empresa atual pelo vínculo do mensal e percorre todos os meses com previsto carimbado. `invalidar_fechamento` consulta a mesma empresa atual para o veto, mas só percorre as competências do fato, calculadas pela instância recebida. O recálculo usa o cadastro carregado do banco, calcula pela janela dessa empresa e, na escrita guardada, relê a empresa sob trava e pula com `empresa_alterada` se mudou. Exemplo dedutível da árvore: em 22/09, uma instância antiga de A com corte 21 aponta outubro, enquanto B com corte 25 aponta setembro. O teste de transferência usa o dia 15 e prova a empresa do veto, sem provar a troca de janela. `app/ponto/models.py:409`, `:489` · `app/ponto/services/fechamento.py:745`, `:833`, `:1105`, `:1923`, `:1965`, `:2017` · `app/ponto/janelas.py:38`, `:72` · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:16`, `:101`
- **Revogação e falta de mensal.** Na mesma tripla, os três delegam ao K6, que libera com o TXT revogado sem substituta. Sem mensal carimbado candidato, os invalidadores pulam o juiz daquela competência e afetam zero linhas ali. O recálculo julga pelo cadastro mesmo sem mensal. Se guardada, a leitura fica sem linha e a escrita é vetada. Se livre e dentro do universo, a escrita pode criar o mensal. Ocorrência em produção desses cenários de transferência, revogação e falta de mensal [nao verificado]. `app/docs/JUIZES.md:45` · `app/folha/export.py:700` · `app/ponto/services/fechamento.py:766`, `:1084`, `:1171`, `:1867`, `:1965`, `:2015`
- **Custo por `post_save`.** Com a única chave atual, sobre o `UPDATE` que já existia, são **+1 `SELECT`** sem candidato, **+5** com candidato e sem registro de TXT, **+6** se houver registro, inclusive revogado. São uma pré-seleção, três `EXISTS`, uma leitura do TXT e mais uma para vigência se houver registros. Com o mapa vazio, **+0**. Em lote de `save()`/`create()`, soma por sinal, inclusive se o mesmo vínculo for salvo de novo. O `QuerySet.update()` do fechamento de vigência não dispara esse sinal. As catracas inspecionadas capturam a batida ou os `SELECT` de `CelulaDia` do gerador, com as escalas criadas fora da captura. Quebra de teto na suíte inteira e custo medido [nao verificado]. `app/ponto/services/fechamento.py:39`, `:1786`, `:1842`, `:1965` · `app/folha/export.py:700` · `app/folha/models.py:203` · `app/escala/signals.py:137` · `app/colaboradores/services/vinculo.py:163`, `:285`, `:639` · `app/ponto/tests/test_selo_chokepoint_escrita.py:338`, `:384` · `app/escala/tests/test_gerador_lote.py:19`
- **09/2026 e classes do diff.** Em estado estável, os dois updates preservam a 09 com TXT vigente para a empresa atual. A sonda anexada relata **604 de 607 protegidas** e **3 liberadas** da empresa 1, com **2** candidatas para previsto e **0** para derivado. Linha da sonda original e efeito efetivo em produção [nao verificado]. Frente à main, o universo de escrita diminui. Frente à c6, reentram as empresas sem TXT vigente na chave. O delta grava apenas carimbos na porta existente, mantém o relógio dos updates, reaproveita o K6 e a janela da folha e conserva os três significados. Não há escrita de valor, TXT ou `DiaPago` no delta. `x_4_decisao.md:15` · `x_1_diff.patch:5` · `x_2_delta_c7.patch:5` · `app/ponto/services/fechamento.py:1867`, `:1923`, `:1972`, `:2028` · `app/ponto/models.py:457`, `:468`, `:483`

## Mordida dos testes [nao verificado]

| Teste | O que a asserção distingue | [nao verificado]
|---|---|
| Sinal com duas empresas | Sem guarda, A perde previsto e toque. Com veto só pela chave, B conserva ambos indevidamente. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:71` |
| Derivado de setembro a outubro | Sem guarda, setembro perde derivado e toque. A contagem passaria de um para dois. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:78` |
| Paridade da leitura e escrita | Pega leitura que inclui a protegida, veto só pela chave que exclui B e escrita indevida durante a sonda. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:85` |
| Transferência e revogação | Mordem o uso da empresa antiga no veto e a aceitação do TXT revogado como entrega. A main pode passar nos dois por invalidar sem guarda. A segunda chamada da revogação prova ausência de candidato carimbado, sem exercitar colaborador sem mensal. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:101`, `:115`, `:128` · `x_1_diff.patch:5`, `:43` |
| TXT fora da chave e chave movida para outubro | O primeiro é controle e passa na main. Os dois com a chave em outubro mordem a remoção da guarda e setembro fixo. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:137`, `:151`, `:160` |
| Falta movida | A troca de datas preserva a prova de que só as pontas vencem. Um intervalo contínuo indevido derruba o carimbo do meio. As mensagens das três asserções descrevem o resultado oposto ao que elas de fato exigem. `app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:403`, `:415` · `app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:94` |

O anexo registra **75 testes verdes e oito mutantes mortos**. Faltou o mutante específico que **aceita TXT revogado**, previsto na decisão. Também faltam provas para entrega entre consulta e escrita, erro SQL do juiz dentro do ato e transferência com cortes diferentes. O anexo traz totais de falhas, sem identificar as asserções que mataram cada mutante. Esta revisão foi estática. Os três blobs conferem com o diff fornecido. Vínculo com o commit inteiro e suíte completa [nao verificado]. `x_4_decisao.md:28` · `x_5_red.txt:1`, `:2`, `:9` · `x_1_diff.patch:2` · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:101`, `:115`

## 17/12 05:05 · sessao 60e9d5a028d0 · O122-ETAPA-2 · construtor · origem=Code

RESUMO: achado | proximo: Code rodar os REDs e os mutantes | onde: app/escala/views.py:151

Diff entregue na cópia, sem commit. `git diff --check` passou. Conferi a sintaxe Python, os pares de tags de bloco dos templates, a expansão textual padrão do filtro compartilhado e a aplicação isolada dos nove patches com `git apply --check`. RED na base, execução dos mutantes, consultas HTTP, tetos medidos e clique em Chromium [nao verificado]. [nao verificado]

Uma busca por dependências enumerou caminhos fora da cópia, inclusive na árvore viva. A busca foi de nomes de arquivos. [nao verificado]

### O que mudou

- `app/escala/views.py:100` carrega os vínculos de hoje em lote pela juíza e recorta pelo posto do vínculo decidido. A lista, o fragmento e o JSON usam os mesmos grupos. A árvore é montada em memória e a lixeira consulta referências de qualquer data. O quadro do DP usa a mesma data da carga. `app/escala/views.py:129`, `app/escala/views.py:151`, `app/escala/views.py:225`, `app/escala/views.py:239`
- `app/templates/escala/tipos_lista.html:69` instala o filtro universal de praça, posto e `q` e o controle **Só em uso**, inicialmente desligado. A barra de gestão e o quadro de intervalos ficam na página completa. `app/templates/escala/tipos_lista.html:20`, `app/templates/escala/tipos_lista.html:30`
- `app/templates/escala/_tipos_resultado.html:7` renderiza grupos expansíveis, escalas zeradas esmaecidas, destaques e contadores que abrem o painel pela própria rota do Plano. Na busca por escala, inclusive sem uso, o grupo abre e a escala fica destacada. Na busca por pessoa, o painel abre agrupado e mostra nome, matrícula, posto e empresa. `app/escala/views.py:164`, `app/templates/escala/_tipos_resultado.html:23`, `app/templates/escala/_tipos_resultado.html:73`
- `app/templates/core/_filtro_campos.html:56` permite ocultar faixa alfabética e seletor de escala e configurar o rótulo de `q`. Os padrões reproduzem textualmente a saída anterior. `app/templates/core/_filtro_campos.html:91`, `app/templates/core/_filtro_campos.html:101`
- `app/escala/tests/test_escala_roster.py:49` cobre vigência e autoridade da célula. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:91` cobre paridade, toggle, buscas, lixeira, orçamento de consultas, autorização e clique.

### Mensagens dos REDs

| Mutante | Teste e mensagem esperada na base | [nao verificado]
|---|---|
| M1 | `test_uso_de_hoje_respeita_vigencia_e_geradora` — “Hoje conta uma pessoa na geradora da célula e zera a concorrente, a futura e a encerrada.” `app/escala/tests/test_escala_roster.py:49` |
| M2 | `test_mesmo_recorte_na_lista_no_fragmento_e_no_json` — “Praça, posto do vínculo decidido e q devem recortar as mesmas pessoas nas três leituras.” `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:91` |
| M3 | `test_so_em_uso_preserva_raiz_com_uso_proprio_ou_de_filha` — “Só em uso retira os zeros e conserva as raízes com uso direto ou de uma filha.” `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:121` |
| M4 | `test_q_de_pessoa_abre_painel_agrupado_e_destaca_na_primeira_carga` — “A primeira carga por nome abre o painel com todas as escalas encontradas.” `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:144` |
| M5 | `test_q_busca_nome_e_codigo_de_escala_mesmo_sem_uso` — “Nome e código da escala conservam o uso e destacam o resultado de q.” `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:163` |
| M6 | `test_lixeira_depende_das_referencias_e_das_filhas` — “A lixeira exige zero vínculos em qualquer data ou posto e zero filhas cadastradas.” `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:179` |
| M7 | `test_consultas_de_dados_constantes_com_frota_maior` — “As consultas de dados não podem crescer com tipos e colaboradores.” `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:196` |
| M8 | `test_rotas_da_ui_e_as_tres_leituras_exigem_ver_escalas` — “A terceira leitura deve entregar o fragmento na rota autorizada.” O mutante deve cair em “Sem ver_escalas, lista, fragmento e JSON precisam recusar a leitura.” `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:245` |
| M9 | `test_contador_entrega_url_resolvida_e_abre_o_painel` — “O contador precisa fornecer um endereço navegável para seu painel.” O mutante deve cair em “O contador deve pedir o fragmento na própria rota do Plano.” `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:263` |

### Mutantes independentes

**M1 · `test_uso_de_hoje_respeita_vigencia_e_geradora`** — volta a exigir `ativa=True` do vínculo decidido. `app/escala/views.py:110`

```diff
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -109,3 +109,3 @@
         vinculo = vinculos[colab.pk]
-        if vinculo is not None:
+        if vinculo is not None and vinculo.ativa:
             posto = postos[vinculo.posto_id]
```

**M2 · `test_mesmo_recorte_na_lista_no_fragmento_e_no_json`** — apaga o recorte no JSON. `app/escala/views.py:241`

```diff
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -240,3 +240,3 @@
     """Retorna as pessoas do dia na escala, com o mesmo filtro aplicado ao Plano.""" [nao verificado]
-    pessoas, _ = _pessoas_por_tipo(_filtro_tipos(request.GET), timezone.localdate())
+    pessoas, _ = _pessoas_por_tipo({}, timezone.localdate())
     colabs = [{
```

**M3 · `test_so_em_uso_preserva_raiz_com_uso_proprio_ou_de_filha`** — retira a exceção da raiz com uso direto. `app/escala/views.py:142`

```diff
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -141,3 +141,3 @@
         filhas = [f for f in descendentes(raiz) if not so_em_uso or uso[f.pk]]
-        if not so_em_uso or uso[raiz.pk] or filhas:
+        if not so_em_uso or filhas:
             arvore.append({'tipo': raiz, 'filhas': filhas,
```

**M4 · `test_q_de_pessoa_abre_painel_agrupado_e_destaca_na_primeira_carga`** — exige seleção explícita para abrir o painel. `app/escala/views.py:168`

```diff
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -167,3 +167,3 @@
         for pk, grupo in pessoas.items()
-        if (str(pk) == painel if painel else pk in dados['tipos_de_pessoas'])
+        if str(pk) == painel
     ]
```

**M5 · `test_q_busca_nome_e_codigo_de_escala_mesmo_sem_uso`** — tira nome e código da escala da busca aplicada às pessoas. `app/escala/views.py:115`

```diff
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -114,5 +114,3 @@
 
-    recorte = cfiltro.aplicar(populacao, filtro, leitor={
-        'nome': lambda p: p['colab'].nome + '\n' + _texto_busca_tipo(p['escala']),
-    })
+    recorte = cfiltro.aplicar(populacao, filtro)
     busca = filtro.get('q')
```

**M6 · `test_lixeira_depende_das_referencias_e_das_filhas`** — deixa o histórico inativo fora da guarda visual. `app/escala/views.py:157`

```diff
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -156,3 +156,3 @@
     tipos = list(TipoEscala.objects.annotate(
-        tem_vinculo=Exists(EscalaColaborador.objects.filter(tipo_escala_id=OuterRef('pk'))),
+        tem_vinculo=Exists(EscalaColaborador.objects.filter(tipo_escala_id=OuterRef('pk'), ativa=True)),
         tem_filha=Exists(TipoEscala.objects.filter(template_pai_id=OuterRef('pk'))),
```

**M7 · `test_consultas_de_dados_constantes_com_frota_maior`** — apaga a carga em lote dos blocos usados pelos rótulos personalizados. `app/escala/views.py:159`

```diff
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -158,3 +158,3 @@
         tem_filha=Exists(TipoEscala.objects.filter(template_pai_id=OuterRef('pk'))),
-    ).prefetch_related('blocos_ciclo').order_by('tipo_ciclo', 'codigo'))
+    ).order_by('tipo_ciclo', 'codigo'))
     por_id = {tipo.pk: tipo for tipo in tipos}
```

**M8 · `test_rotas_da_ui_e_as_tres_leituras_exigem_ver_escalas`** — remove `ver_escalas` da lista e do fragmento servido por ela. `app/escala/views.py:149`

```diff
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -148,3 +148,2 @@
 @login_required
-@acao_required('ver_escalas')  # J3 rbac 20/07: juiz por acao (leitura)
 @vary_on_headers('HX-Request')
```

**M9 · `test_contador_entrega_url_resolvida_e_abre_o_painel`** — restaura o endereço antigo `/painel/` no contador da filha. `app/templates/escala/_tipos_resultado.html:44`

```diff
--- a/app/templates/escala/_tipos_resultado.html
+++ b/app/templates/escala/_tipos_resultado.html
@@ -43,4 +43,4 @@
             {% if n %}
-            <a id="uso-{{ f.pk }}" href="{{ url_tipos }}?{% if recorte %}{{ recorte }}&amp;{% endif %}painel={{ f.pk }}"
-               hx-get="{{ url_tipos }}?{% if recorte %}{{ recorte }}&amp;{% endif %}painel={{ f.pk }}" hx-target="#tipos-resultado" hx-swap="innerHTML"
+            <a id="uso-{{ f.pk }}" href="{{ url_tipos }}{{ f.pk }}/painel/"
+               hx-get="{{ url_tipos }}{{ f.pk }}/painel/" hx-target="#tipos-resultado" hx-swap="innerHTML"
                title="Ver pessoas nesta escala" style="font-size:10px;color:#0078d4;margin-right:8px;font-weight:600;">{{ n }}</a>
```

## 17/12 05:03 · sessao 21deb0b922f1 · UI-SETAS-CLASSE · construtor · origem=Code

RESUMO: selo corrigido para `url` e `next_para` | proximo: certificação pelo Code e pelo opus verificador | onde: app/holerite/tests/test_selo_ha_download_attachment.py:104

O diff na cópia reconhece `holerite:ver` e `holerite:download` nas duas formas. Quando o include recebe a URL resolvida em `pdf_href`, o selo verifica o `target` da âncora correspondente em `_btn_pdf.html`. [Selo](/home/ronald/wt-codex-ui-setas-classe-045930/app/holerite/tests/test_selo_ha_download_attachment.py:104) · [Chamada do include](/home/ronald/wt-codex-ui-setas-classe-045930/app/templates/holerite/lista_dp.html:67) · [Âncora do botão](/home/ronald/wt-codex-ui-setas-classe-045930/app/templates/core/_btn_pdf.html:35)

O ensaio isolado reproduziu `link de abertura sumiu de lista_dp.html` antes da correção, passou depois e falhou com os dois mutantes abaixo. Também falhou com `target="_blank"` na âncora do botão. O ensaio usou `shlex.split` em lugar de `smart_split`. Suite Django [nao verificado]. [Asserções do selo](/home/ronald/wt-codex-ui-setas-classe-045930/app/holerite/tests/test_selo_ha_download_attachment.py:124) [nao verificado]

**Mutante 1 — apaga o link e dispara `link de abertura sumiu de lista_dp.html`.** [Asserção](/home/ronald/wt-codex-ui-setas-classe-045930/app/holerite/tests/test_selo_ha_download_attachment.py:129)

```diff
--- a/app/templates/holerite/lista_dp.html
+++ b/app/templates/holerite/lista_dp.html
@@ -64,7 +64,6 @@
           {% else %}—{% endif %}
         </td>
         <td>
-          {% next_para 'holerite:ver' h.pk as url_ver %}{% include 'core/_btn_pdf.html' with pdf_href=url_ver pdf_title='Abre o holerite desta competência' %}
         </td>
       </tr>
       {% empty %}
```

**Mutante 2 — troca o include por uma âncora que pede janela nova e dispara `lista_dp.html ainda abre o PDF em janela nova`.** [Asserção](/home/ronald/wt-codex-ui-setas-classe-045930/app/holerite/tests/test_selo_ha_download_attachment.py:131)

```diff
--- a/app/templates/holerite/lista_dp.html
+++ b/app/templates/holerite/lista_dp.html
@@ -64,7 +64,7 @@
           {% else %}—{% endif %}
         </td>
         <td>
-          {% next_para 'holerite:ver' h.pk as url_ver %}{% include 'core/_btn_pdf.html' with pdf_href=url_ver pdf_title='Abre o holerite desta competência' %}
+          <a href="{% next_para 'holerite:ver' h.pk %}" target="_blank">PDF</a>
         </td>
       </tr>
       {% empty %}
```

## 17/12 05:01 · sessao d4dd3a07b94e · FILA-LIVRE · leitura · origem=Code

RESUMO: os quatro defeitos estruturais persistem na cópia | proximo: medir o diferencial e o estoque na sombra, e reproduzir o rollback do push em teste | onde: app/ponto/services/teto_na_lista.py:49, app/ponto/management/commands/detectar_ausencias.py:622, app/ponto/services/vinculo_na_lista.py:155, app/chamados/services/disputa_emissao.py:1335

O hash Git `1536c9e51603cfbd9c2122dbba53df58f650044e` ficou [nao verificado], pois `git rev-parse HEAD` encontrou a pasta sem repositório Git. Os três scripts passaram na compilação Python em memória. Execução das sondas, testes, banco e logs de produção [nao verificado]. Entrego os corpos para `bin/sonda_leitura.sh --sombra <arquivo.py>`. O wrapper inicializa o shell Django e escreve sua trilha de execução, por isso ficou fora desta leitura. Duas leituras excederam a dieta solicitada, uma busca trouxe o wrapper inteiro e uma janela do detector teve 139 linhas. `bin/sonda_leitura.sh:67–89,235–250`, `app/ponto/management/commands/detectar_ausencias.py:227–365`.

## TETO-NA-LISTA-DOIS-RELOGIOS

**Existe e já faz em parte.** O comando lê `localdate()` para o dia da lavra. `medir` lê `now()` de novo, mantém o primeiro dia para a janela e envia o segundo instante a `InsumosDoDono`. Na virada, o espelho pode receber D e um instante de D+1. Nesta cópia, o resultado do motor que o dono lê vem da janela baseada em `hoje`. O segundo instante entra na montagem do espelho. Uma mudança de dono ou de item C9 por essa diferença ficou [nao verificado]. C9 já é publicado a partir da lavra. C12 já lê um instante na borda e deriva dele o dia gravado. `app/ponto/management/commands/lavrar_teto_do_dia.py:26–34`, `app/ponto/services/teto_na_lista.py:39–54,68–86`, `app/ponto/management/commands/e6_oraculo.py:162–195`, `app/ponto/services/espelho.py:1281–1314,1377–1380`, `app/escala/services/cadastro_realidade.py:431–444`, `app/ponto/management/commands/lavrar_cxr_do_motor.py:27–40`, `app/ponto/services/cxr_na_lista.py:47–60`.

**Quanto afeta.** A lavra guarda `data_ref` e o instante de gravação. Os dois instantes amostrados ficaram [nao verificado]. O cron está configurado para 08h28. A sonda compara duas medições reais sobre a mesma foto da sombra, simulando a virada de **16 para 17/12/2026** apenas na leitura interna de `medir`. A janela é a competência de 16/12 e as duas anteriores de cada empresa, até 16/12 inclusive. Ela conta o universo C9 retornado e os colaboradores, datas e pares com alteração no resultado. Frequência histórica da corrida [nao verificado]. `app/config/crons.py:556–562`, `app/ponto/services/teto_na_lista.py:25–54,78–99,110–130`.

```python
from collections import Counter, defaultdict
from datetime import date, datetime, time, timedelta
from sys import _getframe
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context

from ponto.services.teto_na_lista import medir

dia = date(2026, 12, 16)
antes = timezone.make_aware(datetime.combine(dia, time(23, 59, 59)))
depois = antes + timedelta(seconds=1)
relogio_real = timezone.now

def medir_com(instante):
    def relogio():
        if _getframe(1).f_code is medir.__code__:
            return instante
        return relogio_real()

    with patch.object(timezone, 'now', new=relogio):
        return medir(hoje=dia, competencias=3)

def por_par(resultado):
    grupos = defaultdict(Counter)
    for item in resultado['itens']:
        grupos[item['colab'], item['data']][tuple(sorted(item.items()))] += 1
    return grupos

with schema_context('juliani'), transaction.atomic(), connection.cursor() as cursor:
    cursor.execute('SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY')
    coerente = medir_com(antes)
    partido = medir_com(depois)

print('erros_coerente', coerente['erros'], flush=True)
print('erros_partido', partido['erros'], flush=True)
if coerente['erros'] or partido['erros']:
    raise SystemExit(2)
a, b = por_par(coerente), por_par(partido)
mudou = {par for par in a.keys() | b.keys() if a.get(par) != b.get(par)}
print('colaboradores_c9', len({c for c, _ in a}), flush=True)
print('dias_c9', len({d for _, d in a}), flush=True)
print('colaboradores_com_diff', len({c for c, _ in mudou}), flush=True)
print('dias_com_diff', len({d for _, d in mudou}), flush=True)
print('pares_com_diff', len(mudou), flush=True)
```

**Origem, ordem e menor fatia.** A correção cabe na borda do comando, com `agora` obrigatório em `medir` e o dia da lavra derivado da mesma amostra. Validação de cadastro ou aviso deixa as duas amostras em uso. L-128 e o ADR já decidem Clock Injection. O backlog põe o item na fila 2, registra `RELOGIO-FORA-DA-BORDA` como instrumento pós-20 e registra `PAR-PELO-TURNO` no entorno do C9. Trava específica sobre a injeção do relógio [nao verificado]. A fatia toca `lavrar_teto_do_dia.py`, `teto_na_lista.py` e o teste C9. `lavrar` é o escritor do snapshot. `ultimo_lavrado` abastece Cadastro × Realidade e, pela lista, tela, PDF e vigia. RED esperado: forçar a virada e exigir que `data_ref` e o instante recebido por `InsumosDoDono` venham da primeira amostra. Um segundo RED exige uma leitura na borda e `agora` obrigatório no serviço. Execução [nao verificado]. `app/docs/LEIS.md:152`, `app/docs/PLANO-PADROES.md:97–103`, `app/docs/BACKLOG.md:946,2160,2628`, `app/ponto/services/teto_na_lista.py:110–130`, `app/escala/services/cadastro_realidade.py:431–444`, `app/escala/views.py:526–546`, `app/chamados/services/vigia_fio.py:185–216`, `app/ponto/tests/test_col129_teto_vira_lista.py:139–165`, `app/ponto/tests/test_cxr_tela_le_o_motor.py:438–486`.

## E2-EMISSORES-FATOS-DO-DIA

**Existe e já faz em parte.** `_abrir_chamado` veta o `feriado` de `fatos_do_dia`, depois consulta o posto do vínculo do dia e a célula. A folga avulsa válida de um vínculo anterior pode vencer no juiz enquanto a célula segue `trabalha=True` e com veredito que deixa passar. O caso está previsto na lei da folga da pessoa e na lacuna registrada do gerador. Quando a célula já reflete a folga, seu veto funciona. A montagem da grade já pergunta ao juiz da folga. Depois do nascimento, o evento E2 pode retratar a falta viva, e o vigia usa a mesma leitura. `app/ponto/management/commands/detectar_ausencias.py:612–639`, `app/ponto/marcos.py:166,202–210`, `app/ponto/precedencia.py:347–363,379–407`, `app/docs/CORTES.md:520`, `app/docs/BACKLOG.md:1124`, `app/escala/utils.py:1228–1252`, `app/ponto/portas/celula.py:608–611`, `app/chamados/services/feriado_reavaliar.py:24–41,69–90`, `app/config/crons.py:2202–2208`.

**Quanto afeta.** Janela de **30 dias civis completos até ontem**, pela data do fato. `passivo` conta faltas vivas que o leitor real de retratação aponta hoje como folga. `exposicao` conta, entre colaboradores hoje em operação, células existentes cujo dia era previsto, cuja faixa vencedora é folga e que passam pelo veto da célula. A exposição mede a divergência antes dos demais portões de emissão. O `--dry-run` do detector sai antes do funil. Saber se a folga já existia no nascimento de cada chamado, inclusive dos já retratados, fica [nao verificado]. `app/ponto/management/commands/detectar_ausencias.py:97–106,435–442,612–639`, `app/chamados/services/feriado_reavaliar.py:15–41`, `app/escala/alimentacao.py:54–79`, `app/ponto/precedencia.py:242–268,347–363`.

```python
from datetime import timedelta

from django.utils import timezone
from django_tenants.utils import schema_context

from chamados.services.feriado_reavaliar import espurios, universo
from colaboradores.queries import colaboradores_em_operacao
from core.constants import isento_ponto
from escala.alimentacao import celulas_do_periodo
from ponto.marcos import celula_veta_cobranca
from ponto.precedencia import fatos_do_dia, fatos_do_periodo

with schema_context('juliani'):
    fim = timezone.localdate() - timedelta(days=1)
    inicio = fim - timedelta(days=29)
    passivo = {
        (ch.colaborador_id, dia)
        for ch, dia in espurios(universo().iterator(chunk_size=500))
        if inicio <= dia <= fim and fatos_do_dia(ch.colaborador, dia)['faixa'] == 'folga'
    }

    exposicao = set()
    colabs = colaboradores_em_operacao().select_related('empresa', 'posto')
    for colab in colabs.iterator(chunk_size=500):
        if isento_ponto(colab):
            continue
        celulas = celulas_do_periodo([colab.pk], inicio, fim)
        if not celulas:
            continue
        fatos = fatos_do_periodo(colab, inicio, fim, celulas_geradoras=celulas)
        for dia, fato in fatos.items():
            if (
                fato['faixa'] == 'folga'
                and (colab.pk, dia) in celulas
                and fato['era_dia_previsto'] is True
                and not celula_veta_cobranca(colab.pk, dia)
            ):
                exposicao.add((colab.pk, dia))

for nome, pares in (('passivo', passivo), ('exposicao', exposicao)):
    print(f'{nome}_colaboradores', len({c for c, _ in pares}), flush=True)
    print(f'{nome}_dias', len({d for _, d in pares}), flush=True)
    print(f'{nome}_pares', len(pares), flush=True)
```

**Origem, ordem e menor fatia.** O cadastro já pode conter a folga válida. A cura da linha nominal é aplicar no funil o veto para folga reconhecida pela precedência, usando o juiz existente e mantendo a avaliação de cobertura parcial, do posto do dia e de limbo. L-001/L-002 orientam a origem e a autoridade única. `BACKLOG:1220` põe a obra na fila 2 depois do contrato 20 e libera o rebaixamento. `GRADE-FOLGA-GERADOR` trata da célula que alimenta o funil. A fatia nominal fecha detector, retroativo e cartório no mesmo `_abrir_chamado`, com `ChamadoColaborador.abrir` como escritor e o evento E2 como leitor de retratação. Para fechar a classe em todos os nascimentos, a mesma leitura precisa alcançar também `reconciliar_grade._emitir_furo` e `reemitir_chamado_do_dia`, que chegam à porta por fora do funil nominal. `app/docs/LEIS.md:59–61,69`, `app/docs/BACKLOG.md:1124,1220`, `app/core/juizes.py:194–199`, `app/ponto/management/commands/detectar_ausencias.py:612–639,703–723`, `app/ponto/tests/test_t31_gate_celula.py:71–76`, `app/ponto/management/commands/reconciliar_grade.py:488–519`, `app/chamados/reconciliador.py:1091–1110`.

**RED esperado.** Folga avulsa do vínculo antigo, célula `trabalha=True` com `veredito='furo'`, régua válida e posto aberto devem vetar antes de `ChamadoColaborador.abrir`. A folga de calendário do vínculo alheio deve permitir chegar à porta. Controles cobrem feriado, folga já lavrada na célula e ausência parcial com marco descoberto. O caso com `nunca_bateu` já sai pelo veto da célula e esconderia o RED. Execução [nao verificado]. `app/ponto/precedencia.py:347–363`, `app/ponto/marcos.py:166,202–210`, `app/ponto/tests/test_t31_gate_celula.py:55–68`, `app/ponto/tests/test_grade_folga_juiz_sitios.py:159–171`, `app/ponto/services/cartorio.py:2099–2112`.

## C2-REVISAO-SO-PELO-POSTO

**Existe e já faz em parte.** `colabs_em_revisao` lê a última lavra, filtra desligados e compara `posto_id`. A correção da coordenada no mesmo posto pode deixar o C8 na lista. O geofence consulta esse filtro e também o chamado legado vivo. No ramo `fora`, a revisão converte a acusação em alerta de cadastro sem push. O cron semanal explica os sete dias do anexo em operação normal. O leitor tem duração determinada pela próxima lavra efetiva. O reconciliador já usa `vinculo_diverge` para retratar chamado vivo por evento da batida, e a próxima lavra pode retirar a linha. `app/ponto/services/vinculo_na_lista.py:66–95,127–155`, `app/escala/services/cadastro_realidade.py:395–404`, `app/ponto/services/geofence.py:64–83,308–334`, `app/config/crons.py:644–646`, `app/ponto/signals.py:245–254`, `app/chamados/reconciliador.py:299–304,1772–1798`.

**Quanto afeta.** A sombra apaga latitude, longitude e precisão das batidas. A régua devolve `None` sem GPS, e a lavra guarda o ID do posto. O impacto causal da correção de coordenada fica [nao verificado]. A sonda conta C8 atual, aplica a régua real e cruza a coorte atual com alertas gravados da última lavra em diante, limitados aos **últimos 7 × 24h**. Os dias são as datas civis de criação dos alertas. O cruzamento mede alcance observável, e `sem_veredito` quantifica a falta de evidência para julgar. `bin/sombra_regras_pessoais.py:70–77`, `bin/sombra_mascara_pessoal.py:16–21`, `app/ponto/services/geofence.py:40–67`, `app/ponto/services/vinculo_na_lista.py:98–109,127–155`, `app/ponto/models.py:231–248`.

```python
from datetime import datetime, timedelta

from django.utils import timezone
from django_tenants.utils import schema_context

from colaboradores.models import Colaborador
from ponto.models import AlertaGeofence
from ponto.services.geofence import vinculo_diverge
from ponto.services.vinculo_na_lista import colabs_em_revisao, ultimo_lavrado

with schema_context('juliani'):
    agora = timezone.now()
    lavra = ultimo_lavrado()
    revisao = colabs_em_revisao()
    regua = {
        c.pk: vinculo_diverge(c)
        for c in Colaborador.objects.filter(pk__in=revisao).select_related('posto').iterator()
    }
    pares = set()
    if lavra.get('medido_em'):
        inicio = max(agora - timedelta(days=7), datetime.fromisoformat(lavra['medido_em']))
        alertas = AlertaGeofence.objects.filter(
            colaborador_id__in=revisao,
            tipo='vinculo_divergente',
            criado_em__gte=inicio,
            criado_em__lt=agora,
        ).values_list('colaborador_id', 'criado_em')
        pares = {(cid, timezone.localdate(em)) for cid, em in alertas.iterator()}

print('lavra_disponivel', int(bool(lavra.get('medido_em'))), flush=True)
print('colaboradores_c8', len(revisao), flush=True)
print('colaboradores_regua_false', sum(v is False for v in regua.values()), flush=True)
print('colaboradores_sem_veredito', sum(v is None for v in regua.values()), flush=True)
print('colaboradores_no_cruzamento', len({c for c, _ in pares}), flush=True)
print('dias_no_cruzamento', len({d for _, d in pares}), flush=True)
print('pares_no_cruzamento', len(pares), flush=True)
```

**Origem, ordem e menor fatia.** A tela já valida e grava coordenada e raio no mesmo posto. O aviso C8 já existe. Para retirar a revisão vencida, a menor fatia usa `vinculo_diverge` no filtro comum, retirando a linha quando a régua retorna `False` e preservando `None`. O escritor da lavra é `detectar_vinculo_divergente` → `lavrar`. Os leitores da mudança são C8, geofence e o fechador por prova nominal. L-001/L-002/L-099 sustentam a decisão comum. O backlog põe C2 na fila 1 para medir, exige prova nominal para o fechamento pela lista e trata os legados vivos em item próprio, com contador e dono. A união do geofence com esses chamados continua aplicável. `app/colaboradores/views.py:803–829,887–917`, `app/ponto/management/commands/detectar_vinculo_divergente.py:32–52`, `app/ponto/services/vinculo_na_lista.py:113–124,140–155`, `app/ponto/services/geofence.py:70–83`, `app/ponto/management/commands/fechar_chamados_vinculo_na_lista.py:31–60`, `app/docs/LEIS.md:59–61,124`, `app/docs/BACKLOG.md:1875,1910,1915`.

**RED esperado.** Depois de lavrar, mudar só a coordenada e usar GPS suficiente para a régua dar `False`. Sem chamado legado, C8 e `_cadastro_em_revisao` devem cair, e uma nova batida precisa efetivamente fora deve produzir `ponto_fora`, com a amostra ainda suficiente para a régua dar `False`. Controles cobrem `None`, troca de posto e legado vivo. Medição de custo no ramo de acusação da batida e execução dos REDs [nao verificado]. `app/ponto/tests/test_c2_vinculo_vira_lista.py:73–85`, `app/ponto/tests/test_c2fix_cadastro_em_revisao_uniao.py:61–82`, `app/ponto/services/geofence.py:33–67,308–334`, `app/api/views_core.py:764`.

## O-OUTBOX-PUSH-ANTES-DO-COMMIT [nao verificado]

**Existe.** O repasse de órfãos chama `_enviar_push_disputa_colab` dentro do próprio `atomic`, e a âncora usa o mesmo emissor dentro de outro `atomic`. O emissor tenta Web Push e FCM ali mesmo. A recobrança também chama FCM diretamente, dentro do `atomic` da view. O aviso à supervisão vem depois de `ChamadoColaborador.abrir`. Na passagem pelo cartório sob a transação da lavra, esse aviso ainda roda antes do commit externo. A existência de uma transação envolvente na chamada direta do cron ficou [nao verificado]. `app/chamados/services/disputa_emissao.py:1072,1334–1336,1367,1424–1427,1882–1894,1913–1945`, `app/chamados/views.py:1425–1447`, `app/ponto/management/commands/detectar_ausencias.py:442,703–723,784–797`, `app/ponto/services/cartorio.py:1064–1086,1113,2109–2112,2206–2220,2479–2494`.

**Já faz em outro caminho.** O O-OUTBOX grava `EventoCelula` como fato de domínio e o consumidor agendado por minuto processa fora do ato original. A fila atual carimba o processamento da célula. A fábrica da célula silencia push. Há ainda um exemplo de Web Push e FCM após commit na aprovação de ausência. Os três fluxos listados acima continuam tentando entregar inline. `app/ponto/portas/celula.py:1076–1087`, `app/escala/models.py:1987–2009`, `app/chamados/reconciliador.py:1545–1556,1594–1623`, `app/config/crons.py:428–429`, `app/chamados/services/fabrica_da_celula.py:179–187,218`, `app/ponto/views.py:2888–2900`.

**Quanto afeta.** Colaboradores e dias com push enviado antes de um rollback em produção [nao verificado]. Uma leitura de chamados e eventos persistidos perde justamente o ato desfeito. `EventoCelula` guarda processamento da célula, Web Push devolve contagens à chamada, e FCM escreve o retorno no logger. A função real que demonstra o efeito passa por escrita transacional e envio externo. A prévia do feriado também grava dentro de um savepoint desfeito. Com a porta de leitura, uma sonda desses caminhos não mede o efeito pedido. A janela de produção ficou [nao verificado]. `app/escala/models.py:2000–2009`, `app/chamados/push_utils.py:38–61`, `app/chamados/fcm_utils.py:85–94`, `app/chamados/services/disputa_emissao.py:1072,1334–1336`, `app/colaboradores/services/feriado_do_posto.py:390–426`, `bin/sonda_leitura.sh:7–16`.

**Origem, ordem e menor fatia.** Cadastro e aviso de tela deixam a ordem entre envio e commit como está. A origem é a fronteira do efeito externo. O corte do O-OUTBOX já decide que o fato entra no mesmo `atomic` e que o consumidor trabalha fora da pilha. A linha do push registra a classe e reserva a prévia de produção para a fatia da tela. A decisão específica de chave e persistência para push ficou [nao verificado]. A menor fatia proposta é um registro de saída de notificação por ato e canal, escrito no `atomic` da disputa, da recobrança ou da emissão de ausência, com um consumidor pós-commit lendo o pedido e chamando os transportes existentes. Arquivos de entrada são `disputa_emissao.py` e `detectar_ausencias.py`; o modelo e a migração guardam intenção e baixa, e `reconciliador.py` é a integração proposta com o consumidor. A view e a trilha da recobrança devem ler o significado correto do retorno, pois hoje dizem que o aviso já foi reenviado. A chave precisa distinguir uma recobrança legítima nova de um retry do mesmo ato. `app/docs/CORTES.md:510`, `app/docs/BACKLOG.md:817,2209,2229`, `app/docs/PLANO-PADROES.md:15–22`, `app/chamados/reconciliador.py:1545–1556`, `app/chamados/views.py:1445–1452`, `app/chamados/services/disputa_emissao.py:1872–1894`.

**REDs esperados.** Cobrir repasse, âncora, recobrança e supervisão pelo cartório, com transportes substituídos por dublês. Antes do commit, exigir zero chamadas ao transporte. Com rollback externo, exigir zero entregas e zero pedidos persistidos. Com commit, exigir um pedido por chave e uma entrega após drenar. Um segundo dreno de pedido já baixado deve produzir zero chamadas adicionais, e uma nova recobrança deve gerar outro pedido. O teste atual da recobrança espera a chamada já no retorno do POST e precisa passar a observar o consumo. Execução [nao verificado]. `app/chamados/services/disputa_emissao.py:1334–1336,1424–1427,1882–1894`, `app/ponto/services/

[truncado em 20000 de 20125 caracteres]

## 17/12 04:59 · sessao 4ab5a793f366 · - · - · origem=Ronald (tmux)

O defeito estrutural de E2 persiste. `_abrir_chamado` consulta `fatos_do_dia` e veta `feriado`. Uma folga que vence na precedência pode escapar se a célula conservar `trabalha=True` e um veredito que permita a cobrança. Essa combinação é compatível com a folga manual registrada no vínculo anterior, pois ela pertence à pessoa, enquanto o gerador ainda consulta a foto do próprio vínculo. [detectar_ausencias.py:612-639](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/ponto/management/commands/detectar_ausencias.py:612) [marcos.py:202](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/ponto/marcos.py:202) [BACKLOG.md:1124](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/docs/BACKLOG.md:1124) [CORTES.md:520](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/docs/CORTES.md:520)

A grade já incorpora a folga vigente pelo juiz em `_aplicar_folgas_foto`. O evento usa `feriado_reavaliar.espurios` para identificar e retratar `batida_ausente` vivo quando a faixa é feriado ou folga e a premissa morreu. O vigia só conta. O veto geral da porta de nascimento cobre a régua e a absolvição lavrada é restrita aos módulos de turno. [escala/utils.py:1228](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/escala/utils.py:1228) [feriado_reavaliar.py:24](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/chamados/services/feriado_reavaliar.py:24) [feriado_reavaliar.py:69](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/chamados/services/feriado_reavaliar.py:69) [reavaliar_ausencias_feriado.py:27](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/ponto/management/commands/reavaliar_ausencias_feriado.py:27) [chamados/models.py:1170](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/chamados/models.py:1170) [reconciliador.py:339](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/chamados/reconciliador.py:339)

A sonda abaixo conta exposição atual pela divergência da célula e passivo vivo que o juiz classifica como folga, nos 30 dias civis completos anteriores à execução. Nascimento causal e histórico já retratado ficam [nao verificado]. O dry-run do detector sai antes de `_abrir_chamado`. [detectar_ausencias.py:435](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/ponto/management/commands/detectar_ausencias.py:435) [precedencia.py:242](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/ponto/precedencia.py:242) [feriado_reavaliar.py:15](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/chamados/services/feriado_reavaliar.py:15)

```python
from datetime import timedelta

from django.utils import timezone
from django_tenants.utils import schema_context

from chamados.services.feriado_reavaliar import espurios, universo
from colaboradores.queries import colaboradores_em_operacao
from core.constants import isento_ponto
from ponto.marcos import celula_veta_cobranca
from ponto.precedencia import fatos_do_dia, fatos_do_periodo


def imprimir(prefixo, pares):
    print(f"{prefixo}_colaboradores={len({c for c, _ in pares})}", flush=True)
    print(f"{prefixo}_dias={len({d for _, d in pares})}", flush=True)
    print(f"{prefixo}_colaborador_dias={len(pares)}", flush=True)


with schema_context("juliani"):
    fim = timezone.localdate() - timedelta(days=1)
    ini = fim - timedelta(days=29)
    candidatos = set()
    for c in colaboradores_em_operacao().iterator(chunk_size=500):
        if isento_ponto(c):
            continue
        for d, fatos in fatos_do_periodo(c, ini, fim).items():
            if (
                fatos["faixa"] == "folga"
                and fatos["era_dia_previsto"] is True
                and not celula_veta_cobranca(c.pk, d)
            ):
                candidatos.add((c.pk, d))

    passivo = {
        (ch.colaborador_id, d)
        for ch, d in espurios(universo().iterator(chunk_size=500))
        if ini <= d <= fim and fatos_do_dia(ch.colaborador, d)["faixa"] == "folga"
    }
    imprimir("e2_divergencia_celula", candidatos)
    imprimir("e2_passivo_vivo", passivo)
```

A menor fatia da linha nominal ajusta o veto do emissor a partir do juiz existente, preservando a cobertura de ausência e o posto pelo vínculo do dia. Cadastro e aviso não corrigem uma folga válida que o código já conhece. Para fechar também as entradas legadas da classe, reutilizar a mesma leitura no nascimento de `batida_ausente` de `reconciliar_grade` e `reemitir_chamado_do_dia`, mantendo o escritor `ChamadoColaborador.abrir` e o consumidor de retratação. A fila 2 depois do contrato 20 e a independência do rebaixamento estão em `BACKLOG.md:1220`. [detectar_ausencias.py:612](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/ponto/management/commands/detectar_ausencias.py:612) [reconciliar_grade.py:488](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/ponto/management/commands/reconciliar_grade.py:488) [reconciliador.py:1076](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/chamados/reconciliador.py:1076) [BACKLOG.md:1220](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/docs/BACKLOG.md:1220)

RED previsto, sem execução [nao verificado]. Folga manual do vínculo antigo, célula com `trabalha=True` e `veredito='furo'`, posto aberto e régua válida devem impedir a chamada à porta. A folga de calendário de outro vínculo deve permitir a chamada. O teste de feriado que carimba `nunca_bateu` pode mascarar esse RED, e as ausências parciais precisam preservar a cobrança dos marcos descobertos. [test_furo_feriado_pelo_juiz.py:60](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/ponto/tests/test_furo_feriado_pelo_juiz.py:60) [test_grade_folga_juiz_sitios.py:159](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/ponto/tests/test_grade_folga_juiz_sitios.py:159) [cartorio.py:2099](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/ponto/services/cartorio.py:2099)

## 17/12 04:58 · sessao 51e7f3c1fc34 · - · - · origem=Ronald (tmux)

**TETO-NA-LISTA-DOIS-RELOGIOS ainda existe na borda do comando.** `handle` determina o dia com `localdate()`, `medir` lê `now()` novamente e repassa o segundo instante ao `InsumosDoDono`. A lavra conserva o primeiro dia em `data_ref`. Na virada, o espelho pode ser chamado com o dia D e um instante de D+1. A autoridade que produz `resultado.dias_cadastro_x_realidade` recebe a janela baseada em `hoje`, e o segundo instante entra na apresentação e na leitura da folha. Mudança nos itens do C9 em consequência da divergência [nao verificado]. [Comando](app/ponto/management/commands/lavrar_teto_do_dia.py:26) · [Medição](app/ponto/services/teto_na_lista.py:49) · [Insumos](app/ponto/management/commands/e6_oraculo.py:162) · [Espelho](app/ponto/services/espelho.py:1281)

O C9 já chega à tela, ao PDF e ao vigia por uma única lavra, e a C12 já injeta um instante único em seu próprio caminho. O cron do C9 está configurado para 08:28. A execução real na virada e os números de produção ficam [nao verificado], pois a lavra não grava os instantes amostrados, e `calculado_em` marca a gravação. A sonda enviada ao agente principal mantém o dia de referência fixo, simula 20→21/11 no relógio de `medir` e compara itens por colaborador e dia numa foto de leitura da sombra. [Lista](app/escala/services/cadastro_realidade.py:431) · [Tela e PDF](app/escala/views.py:526) · [Vigia](app/chamados/services/vigia_fio.py:185) · [C12](app/ponto/management/commands/lavrar_cxr_do_motor.py:27) · [Cron](app/config/crons.py:561) · [Snapshot](app/inteligencia/models.py:90)

A menor fatia é passar `agora` obrigatório do comando ao serviço, derivando ambos os dias dele. É uma correção de Clock Injection na origem, que cadastro e aviso não efetuam. Mantém o escritor `lavrar` da chave e os leitores existentes, ajusta o chamador direto no teste e acrescenta dois REDs, um com virada entre leituras e outro estrutural que cobre a borda e a assinatura. L-128 já decide o padrão. A fila `RELOGIO-FORA-DA-BORDA` trata do instrumento pós-20, e PAR-PELO-TURNO se sobrepõe ao C9 e ao escritor singular. Trava específica dessa fatia [nao verificado]. [L-128](app/docs/LEIS.md:152) · [ADR](app/docs/PLANO-PADROES.md:97) · [Fila própria](app/docs/BACKLOG.md:946) · [Instrumento](app/docs/BACKLOG.md:2628) · [PAR](app/docs/BACKLOG.md:2160) · [Escritor](app/ponto/services/teto_na_lista.py:110) · [Teste direto](app/ponto/tests/test_col129_teto_vira_lista.py:139) · [Modelo dos REDs](app/ponto/tests/test_cxr_tela_le_o_motor.py:438)

## 17/12 04:58 · sessao 928018a92f65 · - · - · origem=Ronald (tmux)

**C2 permanece na cópia.** `colabs_em_revisao` conserva a linha enquanto o colaborador registrado na lavra continuar no mesmo `posto_id` e passar pelo filtro de desligamento. A coordenada atual e `vinculo_diverge` ficam fora desse filtro. A lista usa o resultado para exibir C8. O geofence usa o mesmo resultado e também considera chamado legado vivo. Quando uma batida recebe a classificação `fora`, esse estado pode convertê-la em alerta de cadastro sem push. A programação semanal explica a janela de até sete dias em funcionamento normal. O leitor não tem expiração própria. `app/ponto/services/vinculo_na_lista.py:127-155`, `app/escala/services/cadastro_realidade.py:395-404`, `app/ponto/services/geofence.py:64-83`, `app/ponto/services/geofence.py:292-329`, `app/config/crons.py:646`.

**Já faz em outro caminho.** O catálogo de chamados recebe `vinculo_diverge` no reconciliador, chamado pelo `post_save` de batida. Ele pode retratar o chamado vivo cuja premissa caducou. A nova lavra também pode eliminar a linha C8, porque reprocessa as evidências contra o cadastro atual. Há ainda carimbo de obsolescência por alerta individual. Nenhuma dessas operações atualiza imediatamente o filtro C8 após corrigir a coordenada. `app/ponto/signals.py:245-254`, `app/chamados/reconciliador.py:299-304`, `app/chamados/reconciliador.py:1772-1798`, `app/ponto/services/vinculo_na_lista.py:66-95`, `app/ponto/management/commands/detectar_vinculo_divergente.py:32-52`, `app/ponto/management/commands/reconciliar_alertas_geofence.py:30-52`.

**Quanto afeta.** O impacto causal ficou [nao verificado]. A sombra zera latitude, longitude e precisão das batidas. Sem GPS, a régua retorna `None`. A própria lavra guarda o posto por ID, sem a coordenada que valia quando foi produzida. A sonda abaixo mede o estoque C8 e o cruzamento desse estoque atual com alertas gravados nos últimos sete dias de 24 horas, desde a lavra mais recente. Os dias são os dias civis locais de criação do alerta. Os números do cruzamento indicam alcance para investigar, e o contador `sem_veredito` evidencia a limitação da máscara. `bin/sombra_regras_pessoais.py:70-77`, `bin/sombra_mascara_pessoal.py:16-21`, `bin/sombra.sh:203-206`, `app/ponto/services/geofence.py:40-67`, `app/ponto/services/vinculo_na_lista.py:98-109`, `app/ponto/models.py:231-248`. Corpo para o arquivo aceito por `bin/sonda_leitura.sh --sombra` em `bin/sonda_leitura.sh:5,239-240`. Execução [nao verificado].

```python
from datetime import datetime, timedelta

from django.utils import timezone
from django_tenants.utils import schema_context

from colaboradores.models import Colaborador
from ponto.models import AlertaGeofence
from ponto.services.geofence import vinculo_diverge
from ponto.services.vinculo_na_lista import colabs_em_revisao, ultimo_lavrado

with schema_context('juliani'):
    agora = timezone.now()
    lavra = ultimo_lavrado()
    revisao = colabs_em_revisao()
    regua = {
        c.pk: vinculo_diverge(c)
        for c in Colaborador.objects.filter(pk__in=revisao).select_related('posto').iterator()
    }
    pares = set()
    if lavra.get('medido_em'):
        inicio = max(agora - timedelta(days=7), datetime.fromisoformat(lavra['medido_em']))
        alertas = AlertaGeofence.objects.filter(
            colaborador_id__in=revisao,
            tipo='vinculo_divergente',
            criado_em__gte=inicio,
            criado_em__lt=agora,
        ).values_list('colaborador_id', 'criado_em')
        pares = {(cid, timezone.localdate(em)) for cid, em in alertas.iterator()}
    print('c2_lavras_disponiveis', int(bool(lavra.get('medido_em'))), flush=True)
    print('c2_colabs_hoje', len(revisao), flush=True)
    print('c2_colabs_regua_false', sum(v is False for v in regua.values()), flush=True)
    print('c2_colabs_sem_veredito', sum(v is None for v in regua.values()), flush=True)
    print('c2_colabs_com_alerta_no_cruzamento', len({cid for cid, _ in pares}), flush=True)
    print('c2_dias_com_alerta_no_cruzamento', len({dia for _, dia in pares}), flush=True)
    print('c2_pares_no_cruzamento', len(pares), flush=True)
```

**Origem, lei e menor fatia.** A tela já valida formato da coordenada e raio positivo e grava no mesmo `Posto`. A informação que falta é consumir o veredito de caducidade na fonte comum da revisão, sob L-001, L-002, L-099 e L-123. `BACKLOG` coloca a C2 na fila 1 para medir e abre a questão dos legados em linha própria, com contador e dono. Proposta: em `vinculo_na_lista.colabs_em_revisao`, usar a régua existente e retirar a linha somente com `False`, preservando `None` e a união por chamado vivo. O escritor da lavra permanece `detectar_vinculo_divergente` → `lavrar`. Fechar o comportamento nos leitores C8, geofence e fechador nominal. Medir o custo na via de acusação da batida antes do pouso. `app/colaboradores/views.py:803-829,898-917`, `app/colaboradores/services/estrutura.py:66-79`, `app/docs/LEIS.md:59-61,78,124,146`, `app/docs/CORTES.md:470`, `app/docs/BACKLOG.md:1875,1910,1915`, `app/ponto/management/commands/fechar_chamados_vinculo_na_lista.py:31-60`, `app/api/views_core.py:764`.

**RED esperado.** Partir do teste que hoje cobre a troca de posto. Lavrar uma divergência, ajustar só a coordenada do mesmo posto para que a régua dê `False`, manter o caso sem chamado legado e exigir C8 ausente, `_cadastro_em_revisao` falso e alerta `ponto_fora` em uma batida precisa efetivamente fora. A posição de teste deve manter pelo menos 80% das dez batidas recentes dentro; controles preservam `None` e chamado legado vivo. Falha esperada por leitura, execução [nao verificado]. `app/ponto/tests/test_c2_vinculo_vira_lista.py:73-85`, `app/ponto/tests/test_c2fix_cadastro_em_revisao_uniao.py:61-82`, `app/ponto/services/geofence.py:33-67,308-329`.

## 17/12 04:52 · sessao da342c74af6c · O122-ETAPA-2 · leitura · origem=Code

RESUMO: achado | bloqueia 0 | proximo: construir o recorte de HOJE e ligar o painel ao mesmo resultado | onde: app/templates/escala/tipos_lista.html:237

## 1. Aval e estado da cópia

| O aval pede | O que já existe |
|---|---|
| Filtro universal de praça, posto e `q` em `/escala/tipos/`. O complemento de O148/O152 cita também `escala` no mesmo componente. | A barra de gestão da casa está instalada, com um quadro **Atalhos** e **Nova escala** no wizard. O filtro universal existe no Retrato da Folha. Nesta tela ainda há busca de escala no navegador. `app/docs/PROMPTS.md:1524`, `app/docs/CORTES.md:450`, `app/escala/views.py:107`, `app/templates/escala/tipos_lista.html:21`, `app/templates/escala/tipos_lista.html:70`, `app/templates/folha/retrato_folha.html:50` |
| `uso` sai dos vínculos decididos para HOJE. Escala com zero fica apagada e o toggle **Só em uso** esconde os zeros. | A lista ainda conta linhas com `ativa=True`, inclusive com início futuro ou fim passado. O contador está presente nas filhas. A raiz mostra quantidade de filhas. O toggle está pendente. `app/docs/PROMPTS.md:1524`, `app/escala/views.py:85`, `app/templates/escala/tipos_lista.html:99`, `app/templates/escala/tipos_lista.html:131` |
| `q` destaca a escala da pessoa e abre o painel. | A busca atual encontra texto e horários de **escala** e expande grupos. O clique do contador destaca a filha e abre o espaço do painel, mas pede `/painel/`, rota ausente do URLconf de escalas. `app/docs/PROMPTS.md:1524`, `app/templates/escala/tipos_lista.html:192`, `app/templates/escala/tipos_lista.html:234`, `app/escala/urls.py:23` |
| Badges que filtram e Cadastro × Realidade na etapa 3. | O link atual de Cadastro × Realidade já está no título. O lápis da raiz editável já abre o mesmo wizard da filha, pelo aval posterior `UI-EDITAR-RAIZ`. `app/docs/PROMPTS.md:1524`, `app/templates/escala/tipos_lista.html:25`, `app/templates/escala/tipos_lista.html:97`, `app/docs/BACKLOG.md:2159` |
| Fila 2, `wt-ui`, núcleo intocado, depois do pouso da guarda do FECHAR. Link de avaliação antes, selo nas duas cascas e smoke de clique do Ronald. | O corte `ESPINHA-ANTES-DA-UI` revogou a tomada da pista pela O122. O backlog mantém a espera na linha da etapa 2 e registra a guarda do FECHAR como **NO AR** em `927d8a02`. O aval de 24/10 recolocou a barra na pauta depois da reversão da etapa 1, e o include está na cópia. Link de avaliação e smoke da etapa 2 [nao verificado]. `app/docs/CORTES.md:392`, `app/docs/BACKLOG.md:51`, `app/docs/BACKLOG.md:1393`, `app/docs/BACKLOG.md:1913`, `app/docs/PROMPTS.md:1422`, `app/docs/PROMPTS.md:1524`, `app/templates/escala/tipos_lista.html:21` |

A dispensa de proposta do corte de 03/10 era da **etapa 1**. Para a prova visual, o aval posterior registrou **estilo calculado** como critério da etapa 0. O corte pede comparação em Chromium para cada pílula ou atalho novo. O estado implantado da etapa 2 e a correspondência Git da cópia com o hash informado ficam [nao verificado]. `app/docs/CORTES.md:390`, `app/docs/PROMPTS.md:718`

## 2. Leitores, escritores e alcance

- **Lista.** `lista_tipos_escala` monta e passa `uso`. `get_item` devolve zero para chave ausente. A filha usa o valor no contador clicável e para decidir se mostra a lixeira. A raiz ainda tem um contador de filhas, separado do uso direto do tipo. `app/escala/views.py:85`, `app/escala/views.py:120`, `app/core/templatetags/hasner_filters.py:53`, `app/templates/escala/tipos_lista.html:99`, `app/templates/escala/tipos_lista.html:131`
- **JSON e painel.** `escala:colaboradores_escala` chama `colaboradores_por_escala` e devolve `total` e a lista ordenada por nome, com ID, nome, matrícula e empresa, uma linha por vínculo marcado ativo. O chamador HTTP encontrado na cópia é o teste de roster. O teste RBAC também chama a view diretamente. Na tela, clicar na linha só abre e destaca. Clicar no contador pede o `/painel/` ausente, portanto o único conteúdo inicial comprovado é “Selecione uma escala para editar”. Chamadores externos e comportamento implantado [nao verificado]. `app/escala/urls.py:30`, `app/escala/views.py:134`, `app/escala/tests/test_escala_roster.py:41`, `app/colaboradores/tests/test_j2_politica_dp.py:64`, `app/templates/escala/tipos_lista.html:118`, `app/templates/escala/tipos_lista.html:155`, `app/templates/escala/tipos_lista.html:234`
- **Busca.** O campo global chama `buscaGlobalEscalas`, que percorre raízes e filhas pelo texto e horários do DOM. O campo de cada raiz chama `filtrarFilhos`, que delega a `hxFiltra`. O autocomplete `buscar_escalas` é outra porta, usada na seleção de escala. `escala_buscar_colabs` busca por nome entre pessoas com situação `ativo`, exclui quem já tem vínculo marcado ativo no tipo e limita a 30. `app/templates/escala/tipos_lista.html:70`, `app/templates/escala/tipos_lista.html:107`, `app/templates/escala/tipos_lista.html:192`, `app/templates/escala/tipos_lista.html:230`, `app/escala/views.py:200`, `app/escala/views.py:248`
- **Outros leitores da pergunta.** O caderno de espelhos lista colaboradores por tipo a partir de `ativa=True` e exclui desligados pelo juiz próprio. A sugestão de destino da régua agrega os ativos da mesma empresa. O censo de meio período, o texto de desvio e o chamado de limbo de folgas também contam ou percorrem vínculos ativos do tipo. **Minha Escala** faz a leitura inversa, da pessoa para a escala, pelo flag. O quadro DP do próprio Plano usa cobertura por data em SQL e pode ver dois tipos candidatos para a mesma pessoa. Esses caminhos ficam fora do delta desta entrega, cujo aval nomeia o contador e o painel do Plano. `app/relatorios/views.py:862`, `app/relatorios/views.py:885`, `app/escala/regua_defesa.py:238`, `app/escala/services/meio_periodo.py:67`, `app/chamados/services/desvio_escala.py:100`, `app/chamados/services/limbo_folgas.py:58`, `app/escala/views.py:17`, `app/escala/views.py:121`, `app/docs/PROMPTS.md:1524`
- **Excluir e desativar.** O GET de exclusão exige `editar_escalas`, veta tipo de sistema e raiz, conta vínculos com o flag ligado e desligado e veta filhos antes de chamar `delete()`. A FK do vínculo usa `PROTECT`. **A mudança alcança a condição visual da lixeira**. Ela deve ler existência de referências em qualquer data e filhos cadastrados, pois zero no recorte pode coexistir com histórico, agendamento ou uso em outro posto. A guarda do escritor continua com seu universo de referências. Na cópia, a porta que “desativa” é `escala_remove_colab`: desativa o **vínculo** pela porta `encerrar_vinculo`. Rota que desative `TipoEscala` [nao verificado]. O flag `is_template` controla a oferta para seleção. `app/templates/escala/tipos_lista.html:133`, `app/escala/views.py:170`, `app/escala/views.py:270`, `app/escala/services/cadastro_tipo.py:415`, `app/escala/models.py:125`, `app/escala/models.py:999`, `app/escala/urls.py:30`

## 3. A juíza e o recorte

Use **`vinculos_do_dia_carregado(ids, hoje)`** uma vez. Ela chama `vinculos_dos_dias`, carrega as células, os candidatos e, quando falta, o vínculo que a célula nomeou. Devolve `{id: vínculo ou None}` em 2–3 consultas para um lote não vazio. A singular delega ao mesmo lote e devolve um vínculo ou `None`. `vinculo_do_dia` decide sem SQL. Os helpers `vinculo_cobre_a_data` e `q_vinculo_cobre_a_data` dizem se o vínculo é candidato, em Python e SQL respectivamente. `app/escala/alimentacao.py:213`, `app/escala/alimentacao.py:227`, `app/escala/alimentacao.py:240`, `app/escala/alimentacao.py:328`, `app/escala/alimentacao.py:332`, `app/escala/alimentacao.py:346`

| Caso | Resposta da regra |
|---|---|
| Dois vínculos cobrem HOJE | A geradora da célula vence se encontrada e dentro das datas. Geradora ausente da carga ou fora das datas dá `None`. Sem geradora, vence `ativa=True` e, dentro do mesmo estado, o início mais recente. Em empate exato, `max` pega o primeiro candidato recebido. A unicidade declarada é pessoa + início. `app/escala/alimentacao.py:281`, `app/escala/models.py:1142` |
| Pessoa desligada | As três formas de perguntar pelo vínculo devolvem o mesmo vencedor ou `None`, pois a situação da pessoa não entra na escolha. O desligamento regular encerra os vínculos ativos na data gravada. Se o fim for hoje, a vigência inclui hoje. Se foi ontem, fica fora. O juiz `esta_desligado` responde outra pergunta, pelo estado gravado. Para o Plano, aplicar o universo literal do aval, com vínculo decidido para HOJE. `app/escala/alimentacao.py:223`, `app/escala/alimentacao.py:281`, `app/colaboradores/services/desligamento.py:26`, `app/colaboradores/services/desligamento.py:167`, `app/docs/CORTES.md:533`, `app/docs/PROMPTS.md:1524` |
| Vínculo sem fim | Ativo e já iniciado é candidato. Inativo e sem fim fica fora da cobertura normal. Há uma borda da implementação: com célula que nomeia esse vínculo, o ramo da geradora confere datas e pode devolvê-lo mesmo inativo e sem fim. Reproduzir o resultado da juíza no Plano e na sonda. `app/escala/alimentacao.py:197`, `app/escala/alimentacao.py:223`, `app/escala/alimentacao.py:281`, `app/escala/alimentacao.py:367` |

### Filtro, permissão e encaixe

O **Retrato da Folha** já lê GET com `cfiltro.ler`, aplica em memória com `cfiltro.aplicar` e passa `fu` ao partial da casa. O leitor fornece os PKs de praça e posto e o nome/CPF que `q` busca. Os campos HTMX ficam fora do alvo trocado e o campo de texto tem debounce. No Plano, escolha o vínculo primeiro e aplique o filtro depois, com `vínculo.posto` e `Posto.praca`. O lote já carrega `posto__municipio`, que é outro campo. Tire as opções de praça e posto da população carregada antes de aplicar `q`. `app/folha/views_retrato.py:65`, `app/folha/views_retrato.py:116`, `app/folha/views_retrato.py:216`, `app/folha/views_retrato.py:298`, `app/core/filtro.py:68`, `app/core/filtro.py:159`, `app/templates/core/_filtro_universal.html:20`, `app/templates/core/_filtro_campos.html:75`, `app/escala/alimentacao.py:154`, `app/colaboradores/models.py:230`

Mantenha o include de gestão existente e encaixe o filtro da casa no lugar da busca global avulsa. O seletor `escala` atende a busca pelo tipo dentro do mesmo componente. A configuração dos campos pode ficar no partial compartilhado, com os padrões dos consumidores atuais. Os links do contador podem pedir um fragmento HTML à própria lista, com o mesmo GET e o tipo selecionado. A resposta HTML e o JSON usam as mesmas listas agrupadas por tipo. `app/templates/escala/tipos_lista.html:21`, `app/templates/escala/tipos_lista.html:70`, `app/templates/core/_filtro_campos.html:58`, `app/templates/core/_filtro_campos.html:93`, `app/templates/folha/retrato_folha.html:50`, `app/escala/urls.py:12`, `app/escala/urls.py:30`, `app/docs/CORTES.md:450`, `app/docs/LEIS.md:60`

**Permissão atual:** quem passa `ver_escalas` recebe a leitura global desta tela **dentro do tenant**. A lista e o JSON não aplicam escopo de empresa ou posto, e supervisão recebe essa ação na semeadura. `get_postos_visiveis` e `get_colaboradores_visiveis` têm recortes próprios e não são chamados por essas views. O desenho conserva a autorização atual nas duas leituras e deriva as opções dos vínculos que a leitura usa. Permissões efetivas dos usuários em produção [nao verificado]. `app/escala/views.py:83`, `app/escala/views.py:132`, `app/colaboradores/mixins.py:200`, `app/colaboradores/mixins.py:238`, `app/colaboradores/mixins.py:322`, `app/colaboradores/mixins.py:355`

## 4. Consultas e REDs

**Hoje, por inspeção:** 2 consultas fixas da lista, catálogo e `GROUP BY` dos vínculos ativos. A renderização acrescenta uma leitura da FK por tipo com pai, duas por raiz (`variantes.count` e `variantes.all`) e leituras de `blocos_ciclo` nos rótulos personalizados, inclusive duas chamadas possíveis por filha. O quadro DP acrescenta a consulta de tipos com `IN (subquery de cobertura)`. A view JSON usa 1 consulta com joins. Total HTTP medido [nao verificado]. `app/escala/views.py:88`, `app/escala/views.py:121`, `app/escala/views.py:138`, `app/templates/escala/tipos_lista.html:83`, `app/templates/escala/tipos_lista.html:99`, `app/templates/escala/tipos_lista.html:114`, `app/escala/models.py:450`, `app/escala/models.py:515`

**Teto proposto para o selo:** **7 consultas de dados** por GET da lista ou fragmento, **8 com o quadro DP**, **5 no JSON**. A conta é 1 de pessoas com empresa, até 3 do lote, 1 de postos com praça, 1 de tipos com existência de referências para a lixeira e 1 de prefetch dos blocos. Monte a árvore em memória por `template_pai_id`. O quadro DP mantém sua consulta atual. O teto exclui sessão, RBAC e contexto da casca. Capture inclusive a renderização, com uma frota pequena e outra maior, raízes, filhas personalizadas e uma célula cuja geradora exige a terceira consulta do lote. Valores pós-mudança são orçamento de teste [nao verificado]. `app/escala/alimentacao.py:147`, `app/escala/alimentacao.py:365`, `app/escala/views.py:121`, `app/colaboradores/mixins.py:126`, `app/config/settings/base.py:77`, `app/docs/LEIS.md:99`

| RED | Resultado a fixar |
|---|---|
| Vínculo com início amanhã ou encerrado ontem com `ativa=True` | Zero no tipo por esse vínculo, mesmo se uma célula de hoje ainda o nomear. Se houver outra geradora válida que a célula nomeie, ela responde pelo dia. `app/escala/alimentacao.py:223`, `app/escala/alimentacao.py:281` |
| Posto deixa a raiz sem filha em uso | Com **Só em uso** ligado, a raiz some se também tem zero uso direto. Se a própria raiz tem uso, ela fica e abre o próprio roster. Com o toggle desligado, catálogo visível e zeros esmaecidos. Critério de exibição adotado para concretizar o aval. `app/docs/PROMPTS.md:1524`, `app/templates/escala/tipos_lista.html:83` |
| Lista, painel e JSON com praça/posto/`q` iguais | `uso[tipo] == len(pessoas_do_tipo) == total` para o tipo. Uma pessoa aparece uma vez, no tipo vencedor. `q` com acerto expande e destaca os tipos encontrados e abre o painel. Se casar vários tipos, o painel mostra os resultados agrupados, sem seleção arbitrária. `app/docs/PROMPTS.md:1524`, `app/docs/LEIS.md:60`, `app/escala/alimentacao.py:332` |
| Zero no recorte, com vínculo histórico, futuro ou em outro posto | Uso visível zero e lixeira indisponível. A guarda da porta segue vetando referências. `app/escala/views.py:179`, `app/escala/models.py:1002` |
| `saas_ui` e `saas_core` | UI: resolver lista e JSON, autorizar com `ver_escalas`, testar recorte e clique até abrir o painel. Core: selar que seu URLconf continua restrito a API/health e que `/escala/tipos/` não resolve nele. O Caddy envia a tela à UI. O selo de navegador da casa também distingue `base.html` e `base_app.html`. Esta tela estende a primeira. `Caddyfile:8`, `app/config/urls.py:27`, `app/config/urls_core.py:4`, `app/core/tests/test_smoke_chromium.py:172`, `app/templates/escala/tipos_lista.html:1` |

**Menor fatia que pousa sozinha:** trocar juntos o contador e o roster, instalar o filtro da casa, ligar a busca e o clique ao painel, e desacoplar a lixeira do `uso` recortado. Dá para fazer em view e templates, mais os selos. A rota de lista já oferece a entrada para o fragmento e o JSON tem rota própria. O aval da etapa mantém link de avaliação e smoke de clique mesmo com a fatia restrita a view e templates. Frase de smoke proposta: “No Plano de Escalas, filtre um posto, busque uma pessoa, confira a escala destacada e abra o contador. O número deve bater com a lista do painel.” `app/docs/PROMPTS.md:1524`, `app/docs/LEIS.md:101`, `app/escala/urls.py:12`, `app/escala/urls.py:30`, `app/templates/escala/tipos_lista.html:131`

## 5. Sonda de leitura

Corpo para um arquivo passado a `bin/sonda_leitura.sh --sombra <arquivo.py>`. Compara o universo integral, sem filtros de tela. Uma pessoa conta como alterada se mudar sua contribuição por tipo, inclusive uma troca de tipo que preserve o total individual. Um tipo conta como alterado se mudar seu total. O anexo traz registros de aval, sem linhas de vínculos que permitam calcular esses números. Sintaxe conferida. Execução na sombra e resultados de produção [nao verificado]. `bin/sonda_leitura.sh:54`, `bin/sonda_leitura.sh:239`, `app/escala/views.py:91`, `app/escala/alimentacao.py:332`, `app/docs/PROMPTS.md:1524`

```python
from collections import Counter, defaultdict
import json

from django.db.models import Count
from django.utils import timezone
from django_tenants.utils import schema_context

from colaboradores.models import Colaborador
from escala.alimentacao import vinculos_do_dia_carregado
from escala.models import EscalaColaborador

with schema_context('juliani'):
    hoje = timezone.localdate()
    antes_por_pessoa = defaultdict(Counter)
    antes_por_tipo = Counter()
    linhas = (
        EscalaColaborador.objects.filter(ativa=True)
        .order_by()
        .values_list('colaborador_id', 'tipo_escala_id')
        .annotate(n=Count('id'))
    )
    for pessoa, tipo, quantidade in linhas:
        antes_por_pessoa[pessoa][tipo] = quantidade
        antes_por_tipo[tipo] += quantidade

    ids = list(Colaborador.objects.values_list('pk', flat=True).order_by())
    depois_por_pessoa = {}
    depois_por_tipo = Counter()
    for pessoa, vinculo in vinculos_do_dia_carregado(ids, hoje).items():
        if vinculo is not None:
            tipo = vinculo.tipo_escala_id
            depois_por_pessoa[pessoa] = Counter({tipo: 1})
            depois_por_tipo[tipo] += 1

    print(json.dumps({
        'pessoas_com_contagem_alterada': sum(
            antes_por_pessoa.get(pessoa) != depois_por_pessoa.get(pessoa)
            for pessoa in antes_por_pessoa.keys() | depois_por_pessoa.keys()
        ),
        'tipos_com_contagem_alterada': sum(
            antes_por_tipo[tipo] != depois_por_tipo[tipo]
            for tipo in antes_por_tipo.keys() | depois_por_tipo.keys()
        ),
    }))
```

## CENSO FECHADO

leitores: `lista_tipos_escala`, `tipos_lista.html`, o painel lateral e `colaboradores_por_escala`. O caderno de espelhos, a régua, o censo de meio período, o desvio e o limbo de folgas são leitores vizinhos. `app/escala/views.py:85`, `app/escala/views.py:134`, `app/templates/escala/tipos_lista.html:131`, `app/relatorios/views.py:885`, `app/escala/regua_defesa.py:251`, `app/escala/services/meio_periodo.py:80`, `app/chamados/services/desvio_escala.py:106`, `app/chamados/services/limbo_folgas.py:65`

escritores: `lista_tipos_escala` monta `uso` em memória. A fatia é de leitura. O cadastro tem portas próprias para salvar, copiar e excluir tipo e para executar ou encerrar vínculo. `app/escala/views.py:91`, `app/escala/views_wizard.py:98`, `app/escala/services/cadastro_tipo.py:391`, `app/escala/services/cadastro_tipo.py:415`, `app/colaboradores/services/vinculo.py:171`, `app/colaboradores/services/vinculo.py:824`

DECISOES:

1. Ler `timezone.localdate()` uma vez e chamar o lote oficial antes de recortar praça, posto, escala e `q`. A autoridade da célula, a vigência e o desempate vêm da juíza. **Aval O122-ETAPA-2 e L-002.** `app/docs/PROMPTS.md:1524`, `app/docs/LEIS.md:60`, `app/escala/alimentacao.py:281`, `app/escala/alimentacao.py:332`
2. Derivar contador, destaque, painel e JSON da mesma lista por tipo. Toggle desligado de início, zero esmaecido, raiz retida por uso direto ou por filha em uso quando ligado. Busca com vários acertos abre os grupos encontrados. São escolhas de apresentação para cumprir o **aval da etapa 2**. `app/docs/PROMPTS.md:1524`, `app/templates/escala/tipos_lista.html:83`, `app/templates/escala/tipos_lista.html:131`
3. Reusar o filtro universal ao lado da barra de gestão existente, com `ver_escalas` nas duas leituras. Preservar as guardas de escrita e dar à lixeira o predicado de referências do cadastro. **O148/O152, L-002 e L-096.** `app/docs/CORTES.md:450`, `app/docs/LEIS.md:60`, `app/docs/LEIS.md:116`, `app/escala/views.py:132`, `app/escala/views.py:170`, `app/templates/escala/tipos_lista.html:21`
4. Selar renderização em lote com tetos 7/8/5, igualdade entre contador e painel, rotas nas duas cascas e clique real na UI. Publicar link de avaliação antes, colher smoke

[truncado em 20000 de 20774 caracteres]

_3615 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
