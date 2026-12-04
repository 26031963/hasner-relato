# CODEX-ESTADO

> Ultima resposta processada: **04/12/2026 20:11** · publicado em **04/12/2026 20:11** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 04/12 20:11 · sessao bb81ccab6084 · - · - · origem=Ronald (tmux)

- O RED de captura falhou na c9 com `RuntimeError not raised`. A gaveta executa a testemunha sem captura genérica e o modal conserva a captura que converte a falha em estado indisponível. `folha/tests/test_os6_botao_do_dia_c2.py:251` `chamados/services/fio.py:361,434,592`
- O caso da pergunta 81 viva em 11/11 para o botão de 10/11 passou na base. O mutante que dispensa a igualdade de turno quando há `pergunta_id` explícito falhou com `com_botao` onde o teste exigia `alvo_inexistente`. Cada execução teve `Ran 1`. `folha/tests/test_os6_botao_do_dia_c2.py:244` `chamados/services/fio.py:422`
- C8b em memória teve `Ran 28`, `OK`, com o módulo real de trava e um dublê que representa a conexão fora de transação. A execução sem esse dublê encontrou a ausência de `django.db.transaction`. `chamados/services/trava_do_colaborador.py:9,49` `chamados/tests/test_e3_c8b_sem_banco.py:75`

## 04/12 20:10 · sessao e00158be1a93 · - · - · origem=Ronald (tmux)

- Cobrança indevida tem porta existente para **Conferir chamado**. O selo anterior à obra exige somente o chamado acusador 41, nenhum link quando apenas 42 é decidível e nenhum link com `chamados_acusadores=()`. O C19 já publica a fila, e o export fornece os acusadores. `app/chamados/urls.py:16` `app/chamados/services/tarefa_do_dia.py:863` `app/folha/export.py:1404` `d157bc6ba^:app/folha/tests/test_e4c_f5_instante_destinos_da_retencao.py:29`
- O selo anterior ao c8 exige Calendário e Ausências juntos, com o Calendário recortado no turno de 09/11 e a lista de Ausências no dia civil de 10/11. O C19 preserva o turno da oferta de Calendário ao promover a ação de Ausências. As duas rotas já existem. `app/chamados/services/tarefa_do_dia.py:776` `app/chamados/services/tarefa_do_dia.py:910` `app/chamados/services/tarefa_do_dia.py:1012` `dcb29f68e^:app/folha/tests/test_retrato_porta_pelo_motivo.py:499`
- O recorte puro OS6 na c9 deu `Ran 95`, `OK (skipped=2)`. A bancada com dublês de Django executou as duas asserções históricas sobre a c9 e deu `Ran 2`, `FAILED (failures=2)`. A nova borda de férias obteve quatro botões quando esperava três. A catraca de contagem dos nove módulos passou. `app/folha/tests/test_os6_botao_do_dia_c6.py:247` `app/folha/tests/test_os6_botao_do_dia_c6.py:323` `app/folha/tests/test_retrato_portas_ferias_com_batida.py:86` `app/chamados/tests/test_e4c_f5_duble_conforme.py:78`
- Os selos canônicos dependentes de Django estão bloqueados neste ambiente. `django.core.management` não importa e não há Django no cache offline consultado. `app/manage.py:11` `app/requirements.txt:13`

## 04/12 20:08 · sessao 3ccdeef6a312 · - · - · origem=Ronald (tmux)

Reproduzi em memória os três casos do laudo. O legado `cadastro_zero` com fio `colab` e Validar em 10/11 ofereceu **Vínculo da escala** mesmo com `sem_destino`. A foto legada com apenas a data contou `1 fora do leitor` e `sem_destino=1`. Com a mesma pendência na pergunta 81, DP contou `sem_destino=1` e Supervisão contou `sem_destino=0`. `folha/portas_retencao.py:66,173,425` `folha/retrato_folha.py:1037` `folha/management/commands/sondar_botoes_do_retrato.py:68` `chamados/services/tarefa_do_dia.py:973`

Também reproduzi dois links de Calendário para datas civis distintas, ambos com o mesmo URL do turno. A deduplicação atual inclui a data civil na chave. A origem do export já publica turnos únicos. `folha/portas_retencao.py:419` `folha/export.py:528`

## 04/12 20:08 · sessao a7480a99b173 · TELA-LINK-CALENDARIO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: retirar o modo forçado do Espelho e fechar a cobertura de origem antes de colher a inteira c5 | onde: app/templates/ponto/espelho.html:237, app/core/tests/test_selo_volta_ao_contexto.py:317
leis lidas: TELA-JUIZ-DESTINO-0312-2200 (`app/docs/CORTES.md:663`), TELA-LINK-CALENDARIO-0412-1015 (`app/docs/PROMPTS.md:3484`), LEI-AKITA 2, 4, 5 e 9 (`CLAUDE.md:14`, `CLAUDE.md:19`, `CLAUDE.md:22`, `CLAUDE.md:31`). CINCO-RESPOSTAS-0412-1815 item (4) aplicado conforme o enunciado. Registro na cópia [nao verificado].

**1. Referer.** Os seis sítios deixaram de ler o cabeçalho diretamente. Cinco passam `da_pagina_pai=True` a `next_para` e preservam a precedência do envelope herdado ou do `next` legado. O diagnóstico chama `envelope_volta` diretamente e acrescenta os filtros do calendário. Sem herança, o empacotador chama `destino_volta`, que lê o cabeçalho e valida o candidato e o padrão. No censo de código próprio da cópia, houve **1 leitor de produção e 0 leitores em templates, views ou JS** para essa origem. `app/templates/chamados/partials/_busca_arquivados.html:43`, `app/templates/chamados/partials/_meus_arquivados.html:29`, `app/templates/chamados/partials/modal_fio.html:725`, `app/templates/chamados/partials/tabela_chamados.html:46`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:3`, `app/templates/folha/_retrato_o_que_fazer.html:74`, `app/core/templatetags/nav_extras.py:52`, `app/core/templatetags/nav_extras.py:90`, `app/core/respostas.py:79`.

**2. Foco.** Saiu o filtro implícito. A view só recebe filtro de colaborador de `colab_id` explícito. O Copiloto envia `foco` e `pauta` e cai no resumo padrão, sem filtro de colaborador. **Bloqueio de escopo:** na obra inteira, o link do Espelho passou a enviar `modo='lista'`. Isso muda a apresentação da Central em relação à base, cujo link já enviava `colab_id`, `foco` e âncora. O aval autoriza levar a origem e selar o trajeto. `app/chamados/views.py:728`, `app/templates/core/_copiloto.html:565`, `app/templates/ponto/espelho.html:237`, `app/docs/PROMPTS.md:3484`.

**3. Retrato.** O template lê `p.tela`. A porta causal publica `tela.tela` e a porta de tarefa publica a categoria da rota já selecionada. A catraca reconhece a guarda pela tela publicada. Recolocar o prefixo derrubou a catraca no `href` e em `abrirDrawer`, tanto com `p` quanto com `botao`. `app/templates/folha/_retrato_o_que_fazer.html:72`, `app/folha/portas_retencao.py:55`, `app/folha/portas_retencao.py:178`, `app/folha/retrato_folha.py:1050`, `app/core/tests/test_selo_volta_ao_contexto.py:47`, `app/core/tests/test_selo_volta_ao_contexto.py:378`.

**4. Mutantes.** Rodei 13 testes do selo sem Django, com mutações em memória. A c5 passou. Restaurar a leitura direta do `Referer` em cada um dos seis templates derrubou o teste de origem. Restaurar o filtro c4 derrubou `f_colab == ''`. Restaurar `modo='lista'` no Copiloto derrubou a guarda de modo. **Bloqueio de cobertura:** nos selos consultados, sobreviveram a retirada de `da_pagina_pai=True` da busca de arquivados, a leitura de `document.referrer` no JS do Copiloto e a inclusão de `colab_id` no link do Copiloto. A primeira perde a origem válida da página pai quando não há envelope. O `mut=1` veio do resumo da sessão. A identidade do mutante desse recibo [nao verificado]. `app/core/tests/test_selo_volta_ao_contexto.py:317`, `app/core/tests/test_selo_volta_ao_contexto.py:334`, `app/core/tests/test_selo_volta_ao_contexto.py:390`, `app/core/tests/test_selo_volta_ao_contexto.py:506`, `app/templates/chamados/partials/_busca_arquivados.html:43`, `app/core/templatetags/nav_extras.py:55`.

**5. Proibições.** Nos diffs fornecidos, zero juiz novo de destino, `try/except` novo, relógio solto novo, redirect externo novo, `expectedFailure` ou `skip` novo. A validação de host e esquema continua no juiz registrado. Nas asserções alteradas, os testes preservam a comparação byte a byte do drawer e passam a exigir o destino exato no caso da pílula. O teste novo congela o relógio. O `padrao=` do commit c5 [nao verificado]. `app/core/juizes.py:762`, `app/core/respostas.py:50`, `app/core/templatetags/nav_extras.py:86`, `app/colaboradores/tests/test_retrato_no_drawer.py:187`, `app/colaboradores/tests/test_calendario_mostra_o_carro.py:203`, `app/colaboradores/tests/test_volta_calendario_chamado.py:19`.

**6. Quem mais lê.** As chamadas de Comunicados, WebView/API, prévia de HE e fio mantêm os mesmos argumentos e seguem com `da_pagina_pai=False` por padrão. `resposta_acao` delega a leitura do cabeçalho ao juiz. O alias local e os detalhes local/GLPI têm casos de destino. Entre os seis partials, o Retrato tem casos de cabeçalho válido, ausente, externo e `next` herdado. O diagnóstico só exercita ausência de cabeçalho. Para os dois arquivos de arquivados, o modal e a tabela, a c5 muda o tratamento do `Referer` rejeitado para usar o padrão do partial, e a cobertura funcional por porta [nao verificado]. `app/comunicados/views.py:43`, `app/comunicados/views.py:62`, `app/comunicados/views.py:98`, `app/core/views.py:1273`, `app/api/views.py:3068`, `app/ponto/views.py:728`, `app/chamados/views.py:691`, `app/core/respostas.py:166`, `app/core/tests/test_selo_volta_ao_contexto.py:451`, `app/colaboradores/tests/test_volta_calendario_chamado.py:137`, `app/colaboradores/tests/test_volta_calendario_chamado.py:169`.

A obra é **Mão Única** pelo caminho de Folha. Verde da inteira c5, identidade Git da cópia e percurso em produção [nao verificado]. `CLAUDE.md:155`, `bin/mao_unica.py:23`, `app/folha/portas_retencao.py:178`.

## 04/12 20:05 · sessao 49aa137cad45 · RESOLVER-F1 · censo · origem=Code

RESUMO: bloqueia 1 | proximo: obter o diff exato da main e cruzar o ramo e a testemunha dos 271 IDs | onde: app/chamados/management/commands/medir_passivo_slot_celula.py:34  
leis lidas: L-099 (`app/docs/LEIS.md:122`), L-110 (`app/docs/LEIS.md:136`), L-130 (`app/docs/LEIS.md:151`), L-114 (`app/docs/LEIS.md:154`), aval DECLARADO-X-GRAVADO (`app/docs/PROMPTS.md:2175`).

| Dono | Censo e efeito |
|---|---|
| `obra` | **271** mudanças do juiz, todas `hora`, com **271** inversões da guarda S143. Em **244**, a obra diverge da lavra que concordava com a main. Em **27**, a obra volta a concordar com a lavra. A classificação de cada pergunta como cura ou regressão fica **[nao verificado]**. `muda_juiz.tsv:2-272` · `app/chamados/management/commands/medir_passivo_slot_celula.py:34-52` |
| `main` | **10489** divergências comuns é o total que fecha, e corrige o **10462** informado. O passivo é herdado no veredito medido. A causa original de cada divergência e a eventual mudança de tela por outros caminhos da F1 ficam **[nao verificado]**. `muda_juiz.tsv:2-272` · `app/chamados/management/commands/medir_passivo_slot_celula.py:46-55` |
| `cadastro` | Atribuição causal **[nao verificado]**. O TSV não traz cadastro, escala ou batidas do dia. `app/docs/LEIS.md:122` · `app/ponto/management/commands/e6_oraculo.py:53-88` · `muda_juiz.tsv:1` |
| `lei` | Atribuição causal **[nao verificado]**. Há regra escrita para o plantio futuro. Faltam os fatos de cada pergunta para demonstrar um caso que a regra deixa sem resposta. `app/docs/PROMPTS.md:2175` · `app/docs/LEIS.md:136` · `muda_juiz.tsv:1` |

**Fechamento do contador.** Os subtotais informados dão `1661 escolha + 8821 hora + 7 posto_dropdown = 10489`. O cruzamento exige o mesmo número pelos dois lados: `10516 − 27 = 10489` e `10733 − 244 = 10489`. No universo informado de **41403**, ficam **10489** divergentes nas duas, **27** só na main, **244** só na obra e **30643** em nenhuma. A conferência dos IDs comuns fica **[nao verificado]** porque o anexo lista os IDs que mudaram. `muda_juiz.tsv:2-272` · `app/chamados/management/commands/medir_passivo_slot_celula.py:46-55`

### As 271 por pilha, S143 e mês

O ramo causal por linha está **[nao verificado]** nos cinco grupos. O cruzamento abaixo usa todas as linhas do TSV. Os meses são da `data` emitida pela sonda. `muda_juiz.tsv:1-272` · `app/chamados/management/commands/medir_passivo_slot_celula.py:34-49`

| Lavrado | Juiz main → obra | S143 main → obra | `pilha_obra` | Jul/26 | Ago/26 | Set/26 | Out/26 | Nov/26 | Dez/26 | Total |
|---|---|---|---|---:|---:|---:|---:|---:|---:|---:|
| `nao` | `nao → sim` | `nao → sim` | `sem_pergunta` | 17 | 39 | 47 | 31 | 2 | 1 | 137 |
| `nao` | `nao → sim` | `nao → sim` | `colab` | 0 | 0 | 1 | 1 | 0 | 0 | 2 |
| `nao` | `nao → sim` | `nao → sim` | `admin_validar` | 0 | 1 | 0 | 2 | 0 | 0 | 3 |
| `sim` | `sim → nao` | `sim → nao` | `sem_pergunta` | 9 | 27 | 24 | 26 | 16 | 0 | 102 |
| `sim` | `nao → sim` | `nao → sim` | `sem_pergunta` | 0 | 8 | 10 | 5 | 4 | 0 | 27 |
| **Total** | | | | **26** | **75** | **82** | **65** | **22** | **1** | **271** |

O lado com S143 `nao` reconheceu resposta composta com instante e texto e julgou que faltava lastro. A guarda isolada muda de negativa para positiva em **169** e no sentido inverso em **102**. O fechamento efetivo ainda passa por vitalidade, tranca e carimbo. A pilha muda em duas linhas, `46753` e `65287`, ambas `colab → sem_pergunta`. A pilha é do chamado e a sonda da obra confirma vitalidade no cálculo dos créditos. Atribuir as duas trocas ao juiz da própria pergunta, ou contar botões **Validar** que mudam, fica **[nao verificado]**. `muda_juiz.tsv:2-272` · `app/chamados/management/commands/medir_passivo_slot_celula.py:26-49` · `app/chamados/services/disputa_emissao.py:2100-2134` · `app/colaboradores/services/calendario.py:107-163`

### Por que o juiz pode mudar

A cópia mostra a condição em `_ts_tipo_do_plantio`, que `_slot_esperado` chama com a célula e a resposta vigente. Em `intervalo_saida` ou `intervalo_volta`, a combinação **célula vinculada + resposta vigente** usa a hora declarada. A S139 ainda fornece o marco fixo sem vínculo ou na consulta sem resposta vigente. Se os tipos de marco divergem ou o tipo encontrado é oposto, o derivador retorna sem timestamp. Com `SLOT`, o juiz procura batida vinculada viva na hora do slot ou batida viva na janela do tipo, além da retratação com trilha. Com `PLANTIO_SEM_TS`, aceita uma batida vinculada viva sem comparar a hora e ainda pode recorrer ao destino encerrado fora da janela viva ou à retratação com trilha. O diff exato contra `719b74cfe` e o ramo executado por ID ficam **[nao verificado]**. `app/chamados/services/materializacao.py:702-713` · `app/chamados/juizes.py:240-284,408-427,817-878`

- **Cura pretendida.** Nos casos em memória, com marco `E 13:00`, declaração admissível `14:00` e a única batida viva em `14:00`, o juiz passou de `nao` pela regra S139 reconstruída para `sim` pela obra. O aval manda respeitar a hora declarada no plantio futuro. `app/docs/PROMPTS.md:2175` · `app/chamados/tests/test_s139.py:36-66` · `app/chamados/services/materializacao.py:702-713`
- **Contraexemplo no acervo.** Com os mesmos horários e a única batida válida em `13:00`, gravada pelo marco da regra antiga, o juiz passou de `sim` para `nao`. Isso perde lastro histórico se a batida continua válida. A fixture do censo documenta essa forma com declaração `02:00` e batida gravada `03:00`. Também reproduzi `nao → sim` com marco oposto: `PLANTIO_SEM_TS` aceitou a batida vinculada pelo ramo sem comparação de hora. Assim, o sentido da troca sozinho não distingue cura de regressão. `app/chamados/tests/test_medir_passivo_slot_celula.py:28-55,79-84` · `app/chamados/juizes.py:421-427,821-828`

### Dinheiro e pouso [nao verificado]

**Efeito direto das 271 no pouso ou na re-lavra do cache: 0 horas e R$ 0.** O juiz consulta testemunhas e a re-lavra da pergunta grava `veredito_lavrado`, `julgado_em` e `janela_expira_em`. Um ato posterior que plante batida pode mudar a apuração: o escritor passa `data_turno` a `registrar_batida`, que pode disparar o recálculo da competência do fato. A folha lê o `FechamentoMensal` gravado. Horas e valores de atos posteriores ficam **[nao verificado]**. `app/chamados/veredito_lavrado.py:237-250` · `app/chamados/services/materializacao.py:702-713,1627-1636` · `app/ponto/registro_batida.py:158-184,198-201` · `app/folha/export.py:823-843`

**Para o juiz ao vivo, basta o pouso do código.** Para alinhar imediatamente a lavra ao resultado medido na obra, **244** das 271 precisariam de re-lavra. As outras **27** já coincidem. O Raio-X filtra pela lavra antes de confirmar vitalidade, e a tarefa do dia lê a lavra vigente. A mudança de código por si só não torna o cache *stale*. O backfill disponível varre todas as perguntas e seu `--apply` alcança também divergências herdadas. `muda_juiz.tsv:2-272` · `app/chamados/juizes.py:1602-1615` · `app/chamados/services/raiox.py:150-155` · `app/chamados/services/tarefa_do_dia.py:487-491` · `app/chamados/veredito_lavrado.py:213-234` · `app/chamados/management/commands/backfill_veredito_lavrado.py:77-79,100-146`

Passaram **25 testes sem banco**. A execução dos **5 testes da grade** parou no `setUp` por falta de `django.template`. `app/ponto/tests/test_resolver_f1a.py:1` · `app/chamados/tests/test_sentinela_volta5_sem_banco.py:1` · `app/ponto/tests/test_resolver_f1a_grade.py:23,64`

## 04/12 20:04 · sessao c056408cefc9 · OS6-BOTAO-DO-DIA · verificador · origem=Code

RESUMO: bloqueia 6 | proximo: PAREI OS6-BOTAO-DO-DIA-0412-1355. Corrigir os bloqueios, repetir os REDs e medir as três empresas antes do opus final | onde: app/folha/portas_retencao.py:267
leis lidas: LEI-AKITA 1/2/5/8/9 e MÃO ÚNICA `CLAUDE.md:11,14,22,29,31,156`; L-001–004 e L-126 `app/docs/LEIS.md:59,60,61,62,147`; C19 `app/docs/JUIZES.md:81`; UI L1/L2/L4 `app/docs/LEIS-UI.md:12,23,39`; LU-01/03/07 `app/docs/CORTES.md:542,544,548`; rito `​.claude/skills/cura-e-selos/SKILL.md:31,38,44`.

### Bloqueios

1. **O diff adiciona `try/except`.** `estado_aplicacao_no_fio` extrai a captura genérica que já existia no modal e passa a executá-la também no caminho novo de disponibilidade da gaveta. O bloco adicionado cai no veto explícito do aval. `app/chamados/services/fio.py:361,372,439,597`

2. **A URL e a data ainda são derivadas fora do C19.** O C19 fornece rota e parâmetros. A Folha faz `reverse()` e `urlencode()`, escolhe o rótulo de Validar/Decidir e usa `dia_do_turno` como data para certas fotos legadas. A lavra também preenche `dia_do_turno` a partir da data classificada quando o C19 omite esse campo. O template da gaveta consome `p.href`, `p.data` e `p.rotulo`, mas a Central monta a URL do modal em JavaScript. As rotas da Central e do modal já existem. `app/chamados/services/tarefa_do_dia.py:902,906` `app/folha/portas_retencao.py:95,154,224,267,306,332` `app/templates/folha/_retrato_o_que_fazer.html:70,80` `app/templates/chamados/painel_gestao.html:535` `app/chamados/urls.py:25,42`

3. **O legado ainda pode exibir um botão inferido.** Em memória, uma linha legada `cadastro_zero`, fio `colab`, com Validar em 10/11 e sem oferta vigente recebeu o aviso `sem_destino` para 10/11 e, na mesma gaveta, o botão sem data **Vínculo da escala**, inferido do motivo. O filtro exclui essa combinação apenas quando o fio é `admin`. `app/folha/portas_retencao.py:66,425,431` `app/folha/retrato_folha.py:1037,1042,1046`

4. **O portão vale no caminho diário da gaveta, mas há leitores de link sem a dupla guarda.** A view passa `request.user`, verifica gestor e o C19 exige `pode_agir_chamado`. Já no leitor da foto, reproduzi um registro com `acao.alvo` que devolve o link de Validar para um não gestor mesmo com o callback real de permissões. O registro chega ao callback como tela `validar`, que cai na lista vazia de permissões. `o_que_segura` também devolve links da Central sem receber usuário. Uso externo desses links em uma tela [nao verificado]. `app/colaboradores/views.py:953,976,1047` `app/chamados/services/tarefa_do_dia.py:964,976,982` `app/folha/portas_retencao.py:393` `app/folha/retrato_folha.py:1015,1059` `app/folha/fora_da_folha.py:284,305,312`

5. **Os quatro REDs existem, mas a prova do verbo visível e a preservação de asserções falham.** J.A 995 em 03/11, 941 em 10/11, 1039 em 19/11 e SP 876 em 31/10 conferem o verbo do C19, a data e o `href` da gaveta. Os quatro passaram em memória mesmo com os rótulos **Validar** e **Decidir** trocados. O selo da cobrança indevida também passou a aceitar o chamado 42 quando só o 41 acusa, e passou a aceitar link com `chamados_acusadores=()`. O selo de fato em ausência trocou a exigência de Calendário e Ausências juntos por casos separados. Aval específico para essas duas mudanças [nao verificado]. `app/folha/tests/test_os6_botao_do_dia.py:63,96,109,113,119,123` `app/folha/portas_retencao.py:95` `app/folha/tests/test_e4c_f5_instante_destinos_da_retencao.py:19,36,40,45` `app/folha/tests/test_retrato_porta_pelo_motivo.py:514,524,531`

6. **A sonda chama o leitor real, mas o subtotal aceita falso zero.** Em memória, com Validar gravado em 10/11 e a pergunta 81 bloqueada por pendência, DP obteve `acao_indisponivel` e `sem_destino=1`. Para Supervisão, o mesmo cartão ficou em `sem_acao` com `sem_destino=0`, porque a recusa de permissão encobre a ausência do formulário. No sentido inverso, uma foto legada com fio `colab` e apenas a data de 10/11 entrou como `fora_do_leitor` e somou uma falta sem ação administrativa gravada. A sonda usa a função real da gaveta, faz consultas de leitura no caminho inspecionado e tem registro apenas em `FORA_DE_PIPELINE`. O zero nas três empresas, os quatro cliques reais e o smoke [nao verificado]. `app/chamados/services/fio.py:378,439` `app/chamados/services/tarefa_do_dia.py:973,991` `app/folha/portas_retencao.py:142,235` `app/folha/management/commands/sondar_botoes_do_retrato.py:30,52,68,73,91` `app/config/crons.py:769,771`

### Mutante, catracas e consumidores

- **Mutante novo vivo.** Em `alvos_disponiveis_no_fio`, dispensei a comparação de turno somente quando havia `pergunta_id` explícito. Controle e mutante deram **93 aprovados e 2 suspensos** no recorte OS6. Com botão pedido para 10/11 e pergunta 81 viva de 11/11, o controle deu `alvo_inexistente`. O mutante deu `com_botao` em 10/11 apontando para a pergunta de 11/11. As suspensões foram JavaScript da Central e renderização Django de Ausências. Suíte canônica e RED histórico contra a base [nao verificado]. `app/chamados/services/fio.py:427,430` `app/folha/tests/test_os6_botao_do_dia_c2.py:42,255` `app/folha/tests/test_os6_botao_do_dia_c6.py:248,323` `app/manage.py:11`
- **Demais selos alterados.** Drawer e fio único ganharam provas de publicação por data e da retirada do botão genérico. Férias preserva o caso da virada da meia-noite, mas a deduplicação testada repete a mesma data civil e o mesmo turno, deixando aberta a borda de duas datas civis para o mesmo turno. Haiku conserva a comparação exata de **Decidir no fio**. `medida_turno_do_par` aponta para a mesma expressão na linha 3424. A catraca bateu nos nove módulos, com **87** no c8b pelo assert do alvo exato. `app/folha/tests/test_retrato_folha_drawer.py:137,159` `app/folha/tests/test_os6_fio_unico_sem_banco.py:307,340,530` `app/folha/tests/test_retrato_portas_ferias_com_batida.py:76,86` `app/folha/tests/test_haiku_fora_da_folha.py:614,617` `app/core/tests/test_medida_turno_do_par.py:344` `app/ponto/views.py:3424` `app/chamados/tests/test_e4c_f5_duble_conforme.py:18,78` `app/chamados/tests/test_e3_c8b_sem_banco.py:97,102`
- **Leitores fora do diff.** O lavrador chama `montar_linhas` e persiste a nova publicação em `RetratoFolha.linhas`. A tabela e o PDF leem as linhas e os motivos, o vigia lê linhas e dono, e relatórios lê o rótulo do motivo. Pautas, vigia do Fio e `diff_e3_sombra` usam as faces de carga, fio ou universo. Nesses consumidores, o censo estático encontrou as interfaces usadas preservadas. Execução integrada [nao verificado]. `app/folha/management/commands/lavrar_retrato_folha.py:65,77` `app/folha/views_retrato.py:200,293,447` `app/folha/vigia_retido_calado.py:53,77` `app/relatorios/views.py:1726` `app/ponto/services/pautas_dos_discordantes.py:70` `app/chamados/services/vigia_fio.py:547` `app/chamados/management/commands/diff_e3_sombra.py:53`
- **Dinheiro.** No diff fornecido, as mudanças de `ponto/views.py` são de acesso e exibição dos formulários de ausência. O fechamento e o TXT continuam lendo `classificar_export` diretamente. A Folha usa a classificação como entrada da publicação do Retrato. Paridade de valores em cálculo, fechamento e exportação [nao verificado]. `app/ponto/views.py:1321,1328,2098,2127,2787,2871` `app/folha/export.py:819,821` `app/folha/fora_da_folha.py:147,233` `app/folha/retrato_folha.py:1216,1259`

## 04/12 19:53 · sessao ffbfd4ea48ed · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

Entreguei a cura da c28, o [msg_c28.txt](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/msg_c28.txt:3) com a linha LEI-AKITA e o [r.md](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:1) com o resultado e os limites da verificação.

- **Vigia.** `relancar_preso` registra recusa, falha ou sucesso pelo escritor canônico `no_relato`, dentro do trecho que o selo existente examina. Apagar essa chamada fez o selo falhar novamente. [Código](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/esteira_vigia.py:1606) · [Selo](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/test_vigia_por_fatia.py:93)
- **Chromium.** A classe está no escopo. O smoke de ausência usa o runner corrigido, que exige confirmação de cancelamento do mesmo pedido e da mesma sessão antes de publicar sucesso após `Invalid InterceptionId.`. No dublê, os cinco subcasos falharam na base e passaram com a cura. Desativar a confirmação derrubou os dois casos de recarga. Remover a guarda de pendências liberou sucesso indevido nos três controles. [Chamador](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/test_smoke_clique_ausencia_efeito.py:161) · [Runner](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/smoke_feriado_chromium.js:91) · [REDs e mutantes](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:13)

O primeiro recorte do vigia tentou ler caminhos da árvore viva. Descartei esse resultado e repeti com as leituras isoladas. O sucesso das leituras iniciais é [nao verificado]. Chromium real e a inteira da c28 seguem [nao verificado]. A certificação fica com o Code e a revisão com o opus. [Limites da verificação](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:16)

## 04/12 19:51 · sessao a70fe3bdca10 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

**f23 entregue.** O controle positivo exige exatamente 2 ocorrências na fixture em memória. O censo mediu 0 em `turnos.py`, cujo teto caiu de 2 para 0. Os demais módulos ficaram dentro dos tetos. [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/r.md:4)

Na f22, o `MORDE` falhou porque encontrou 0 e exigia pelo menos 1. Na f23, os três testes do censo passaram em memória. Trocar `'ativa'` por `'ativo'` na comparação de `order_by` reduziu a contagem da fixture para 1 e fez o `MORDE` falhar com `1 != 2`. A troca isolada no ramo `key=` produziu a mesma falha. [r.md:16, :18] [nao verificado]

A anotação do `ContextVar` e seu reset foram conferidos em memória. O Python local não tem mypy. Mypy, suíte Django completa e certificação pelo Code e pelo opus [nao verificado]. [r.md:20, :22] [nao verificado]

[Mensagem com a linha LEI-AKITA](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/msg_f23.txt:4)

## 04/12 19:51 · sessao abc056235090 · RESOLVER-F1 · censo · origem=Code

RESUMO: bloqueia 1 | proximo: comparar main e obra por pergunta na mesma sombra | onde: app/chamados/management/commands/medir_passivo_slot_celula.py:52
leis lidas: L-099 (app/docs/LEIS.md:122), L-110 (:136), L-130 (:151), L-114 (:154)

| Dono pedido | Censo e efeito para o usuário |
|---|---|
| `obra` | **Quantidade [nao verificado].** A cópia demonstra o caso de intervalo em que o acervo lavrado `sim` passa a dar `nao` no juiz. No Resolver, uma pergunta de hora precisa estar viva e passar pelas guardas de oferta e aplicação para que o supervisor veja **Validar**. O TSV omite motivo, resposta, batida e estado do dia, então fica [nao verificado] quantas ofertas mudam. Dinheiro no pouso por leitura ou re-lavra: **não**. Um plantio posterior pode mexer na apuração. `test_medir_passivo_slot_celula.py:28-55,79-84`; `calendario.py:107-163,603-622`; `materializacao.py:702-713,1627-1636`. | [nao verificado]
| `main` | **Quantidade [nao verificado].** Há **1668** divergências fora do ramo de slot de hora: **1661** `escolha` e **7** `posto_dropdown`. O ajuste desse slot tem **zero efeito direto** sobre o veredito desses tipos. A condição de passivo herdado e o efeito das demais opções da F1 na tela ficam [nao verificado]. Dinheiro por mudança desse slot para esses tipos: **não**. `juizes.py:744-773,875-881`; `app/docs/BACKLOG.md:2451`; `passivo_c7_reduzido.tsv:2-145`. |
| `cadastro` | **Quantidade e efeito para o usuário [nao verificado].** Nenhuma divergência veio com a *pilha* `cadastro`. A pilha do chamado e o dono causal da L-099 respondem a perguntas diferentes. O código da L-099 usa insumos de cadastro e batidas que o TSV não traz. Dinheiro de eventual correção cadastral [nao verificado]. `natureza.py:41-54`; `e6_oraculo.py:53-88`; `app/docs/LEIS.md:122`; `passivo_c7_reduzido.tsv:2-145`. |
| `lei` | **Quantidade, efeito para o usuário e dinheiro [nao verificado].** Para atribuir `lei`, é preciso identificar o caso concreto que a regra vigente deixa sem resposta. O TSV traz o resultado do juiz e perde os fatos necessários para essa atribuição. `app/docs/LEIS.md:136`; `medir_passivo_slot_celula.py:34-52`. |

**O achado que resta é a atribuição por dono.** A sonda compara o juiz da cópia com o valor gravado, linha a linha. Para atestar `obra` ou `main`, falta o resultado de `main` sobre os mesmos insumos, pela mesma pergunta e no mesmo corte. A identidade Git da cópia e o efeito de ponta a ponta em produção ficam [nao verificado]. `medir_passivo_slot_celula.py:34-52`; `handback.md:3`.

### Colunas e condição do contador

| Coluna | Significado |
|---|---|
| `N` | Multiplicidade de cada linha reduzida. `passivo_c7_reduzido.tsv:1`. |
| `col1` / `tenant` | Schema PostgreSQL corrente, `juliani` no anexo. `medir_passivo_slot_celula.py:21-24,46-47`; `passivo_c7_reduzido.tsv:2`. |
| `col2`, `col3`, `col4` | PK da pergunta, ID do chamado que a lista e ID do colaborador. O chamado é o destino ou, na falta dele, o pai da disputa. `medir_passivo_slot_celula.py:39-47`; `fio.py:97-117`. |
| `col5` / mês | `p.data_evento` ou, na falta dele, `p.celula.data`, reduzida a `AAAA-MM`. `medir_passivo_slot_celula.py:48`; `passivo_c7_reduzido.tsv:1`. |
| `col6` | `p.tipo_resposta`. `medir_passivo_slot_celula.py:48`. |
| `col7` | `p.veredito_lavrado`, o cache gravado. O vazio significa nunca lavrado. `medir_passivo_slot_celula.py:48`; `models.py:3066-3078`. |
| `col8` | Juiz `_pergunta_materializada_de_fato(p)`, emitido como `sim` ou `nao`. `medir_passivo_slot_celula.py:34-36,48`. |
| `col9` | Passa pela guarda de lastro S143. Dá `nao` quando a decisão composta tem resposta com instante e texto e o juiz dá `nao`. Dá `sim` nos outros casos. É a guarda isolada, enquanto o fechamento efetivo tem outras condições. `medir_passivo_slot_celula.py:37-38,49`; `juizes.py:1669-1678`; `disputa_emissao.py:2100-2134`. |
| `col10` | Pilha do **chamado** calculada com os créditos de resposta e vitalidade. `admin_validar` é fila do admin, `colab` é espera pelo colaborador e `sem_pergunta` é a pilha acionável residual. A função também prevê `cadastro` e `registro`. Sem chamado, a coluna sai vazia. `medir_passivo_slot_celula.py:26-27,39-49`; `natureza.py:9-15,41-54`; `raiox.py:150-164`. |

O universo é `materializada_em` preenchido e `celula_id` preenchido. O contador exato é **`sum(N onde col7 != col8)`**, inclusive com `col7` vazio. A comparação usa as duas colunas já emitidas e independe dos três IDs removidos. A soma das 144 linhas agregadas reproduziu **41403** no universo, **10733** divergências e **40755** com S143 `sim`. `medir_passivo_slot_celula.py:26-38,46-55`; `juizes.py:720-724`; `passivo_c7_reduzido.tsv:1-146`.

### Censo das 10733 divergências

Em cada célula, a ordem é **`sem_pergunta / colab / admin_validar`**. As combinações seguem **lavrado / juiz / S143**, `∅` é lavra vazia e `—` vale zero. Cada linha soma `N` pela condição de `medir_passivo_slot_celula.py:52`, sobre `passivo_c7_reduzido.tsv:2-145`.

| Mês | Tipo | ∅/nao/nao | ∅/nao/sim | ∅/sim/sim | nao/sim/sim | sim/nao/nao | sim/nao/sim | Total |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-06 | hora | — | — | — | — | — | 1/0/0 | 1 |
| 2026-07 | hora | — | 31/0/9 | 18/62/15 | 18/0/0 | 9/0/0 | 643/0/0 | 805 |
| 2026-08 | hora | — | 41/0/33 | 35/94/31 | 446/28/13 | 35/0/0 | 1611/0/0 | 2367 |
| 2026-08 | escolha | — | — | — | 3/0/0 | — | — | 3 |
| 2026-09 | hora | — | — | 6/2/0 | 904/18/52 | 29/0/0 | 923/0/0 | 1934 |
| 2026-09 | escolha | — | — | 1/0/0 | 6/2/1 | — | — | 10 |
| 2026-09 | posto_dropdown | — | — | — | 1/0/0 | — | — | 1 |
| 2026-10 | hora | — | 32/1/29 | 151/50/77 | 1322/24/67 | 49/0/1 | 780/0/0 | 2583 |
| 2026-10 | escolha | — | — | 86/9/8 | 5/0/0 | — | — | 108 |
| 2026-11 | hora | 1/0/1 | 41/30/74 | 304/185/146 | 487/0/0 | 32/0/0 | 22/0/0 | 1323 |
| 2026-11 | escolha | 0/1/0 | 11/5/6 | 753/367/269 | — | — | — | 1412 |
| 2026-11 | posto_dropdown | — | — | 1/0/5 | — | — | — | 6 |
| 2026-12 | hora | — | 1/1/0 | 6/9/10 | 20/0/0 | 1/0/0 | 4/0/0 | 52 |
| 2026-12 | escolha | — | 2/1/0 | 56/33/36 | — | — | — | 128 |
| **Total** | | **1/1/1** | **159/38/151** | **1417/811/597** | **3212/72/133** | **155/0/1** | **3984/0/0** | **10733** |

- **Por tipo:** `hora` 9065, `escolha` 1661, `posto_dropdown` 7, `escala_dropdown` 0. `passivo_c7_reduzido.tsv:2-145`; `medir_passivo_slot_celula.py:52`.
- **Por mês, de junho a dezembro:** 1, 805, 2370, 1945, 2691, 2741, 180. **Por pilha:** `sem_pergunta` 8928, `colab` 922, `admin_validar` 883, demais 0. `passivo_c7_reduzido.tsv:2-145`; `medir_passivo_slot_celula.py:46-52`.
- **Por combinação**, na ordem das seis colunas da tabela: 3, 348, 2825, 3417, 156, 3984. Entre as divergentes, **159** falham na guarda S143 e **10574** passam. `passivo_c7_reduzido.tsv:2-145`; `medir_passivo_slot_celula.py:34-53`.

### Pouso, apply e folha [nao verificado]

**Leitura direta: sem apply. Cache com veredito alterado pela obra: exige re-lavra para refletir a mudança no pouso.** O calendário chama `pergunta_viva`, que consulta o juiz de lastro quando chega a esse degrau. Já a fila do Raio-X exclui candidatas com lavra `sim` antes até da confirmação de vitalidade. A tarefa do dia lê a lavra vigente, e `esta_stale` detecta relógio e mudança de insumo, sem detectar mudança de código. Assim, `sim → nao` pode devolver uma candidata à fila e `nao` ou vazio `→ sim` pode retirá-la, conforme as demais guardas. A sonda não delimita o apply da obra: o backfill disponível percorre todas as perguntas e grava as divergentes do próprio recorte. Quantas das **10733** precisam de re-lavra por causa da F1 fica [nao verificado]. `calendario.py:603-622`; `juizes.py:1602-1615`; `raiox.py:150-155`; `tarefa_do_dia.py:487-491`; `veredito_lavrado.py:213-250`; `backfill_veredito_lavrado.py:100-146`. [nao verificado]

**Dinheiro no pouso por leitura ou re-lavra do passivo: não. Em novo plantio: pode mover.** A sonda roda em transação somente leitura e a re-lavra atualiza os três campos da lavra da pergunta. No escritor, `materializacao.py:702-713` usa a hora declarada no intervalo com célula, sob as guardas de marco, e usa o marco S139 sem vínculo ou na consulta sem resposta vigente. Na criação da batida, `:1627-1636` passa `data_turno` a `registrar_batida`, que pode gravar a marca e disparar o recálculo da competência do fato. A folha lê o `FechamentoMensal` gravado. Quantas batidas seriam alteradas, minutos, valor e situação de exportação por competência ficam [nao verificado]. `medir_passivo_slot_celula.py:18-24`; `veredito_lavrado.py:237-250`; `registro_batida.py:158-184,198-201`; `fechamento.py:1941-1963`; `folha/export.py:823-843`.

## 04/12 19:46 · sessao db18dd1eaaab · GRADE-FONTE-EM-DADOS · construtor · origem=Code

A c15 está na cópia, sem commit. O [relatório](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:1) e a [mensagem da obra](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/msg_c15.txt:1) foram gravados. [nao verificado]

- A seção da Grade, os diagnósticos e o denominador de `resolve preenchido` leem `Grade.contagem_por_balde`, diretamente ou pela soma da Grade. Com duas obras e a contagem injetada em 13, as saídas exibem 13. [Teste](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/tests/test_grade_publicada.py:670) · [Censo completo dos `len(...)`](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:11) [nao verificado]
- O RELATO vincula o Inventário à rodada e ao SHA integral da Grade. Com o mesmo carimbo de deploy e outra emissão, o gerador refaz o par. O comparador confere a emissão e a contagem, reconstrói todo o Markdown a partir do JSON raspado e compara os bytes. Os casos `O|X` e ` OB-ESPACO ` passam. A CLI avulsa conserva a lista JSON e o critério de carimbo de deploy. [Gerador](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/gerar_inventario.py:578) · [Comparador](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/gerar_inventario.py:484) · [Teste dos IDs](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/tests/test_grade_publicada.py:795) [nao verificado]

**RED-CERTO.** A c14b produziu 11 falhas de asserção e zero erros nos nove testes novos. Na c15, os 14 mutantes falharam por `AssertionError`, com zero erros. Entre eles, truncar `emissao_sha256` em 64 caracteres aceita o sufixo indevido, repor `len(grade.obras)` no produtor imprime 2 e comparar só o número de linhas aceita `OB-UM` no Markdown com `OB-OUTRA` no JSON. A tabela descreve as demais mutações e suas asserções. [REDs e mutantes](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:29) [nao verificado]

**Recorte local.** Publicação **49/49**, fonte **41/41**, Placar **37/37** e Inventário **4/4**. `bash -n` passou no `relato.sh` e nos dois selos shell executados. A Grade da cópia conferiu com **469 obras e zero recusas**. [Resultados](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:45) [nao verificado]

Suíte integral, certificação do Code, verificação do Opus e efeito em produção [nao verificado]. [nao verificado]

## 04/12 19:46 · sessao 57fd93e80317 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

**F22 bloqueia 1.** A obra retirou o último desempate por `ativa` de `turnos.py`. O censo contou 1 na base e 0 na cópia, mas o controle positivo ainda exige encontrar esse desempate no código de produção. A asserção permanece intacta. [Carregador](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/ponto/turnos.py:1536) · [Controle positivo](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/ponto/tests/test_vinculo_do_dia_pela_celula.py:253)

- **Censo da escala.** A ata entrega a geradora à juíza e verifica o colaborador do vínculo devolvido. O censo passou de dois sítios fora da autoridade para zero. Repor o bloco f21 de leitura e pré-filtro fez o censo falhar de novo. O teste novo falhou no HEAD e com o mutante que restaura `and candidata.colaborador_id == cid` antes da consulta à juíza. Passou na cópia, em leitura direta e em lote, com dublê de modelo. [Cura](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/ponto/juiz_batida.py:202) · [Teste novo](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/ponto/tests/test_geradora_da_ata_pela_juiza.py:11) [nao verificado]
- **Mypy.** A origem agora declara `ContextVar[frozenset[int]]`. O mutante remove somente essa anotação. Mypy, suíte inteira e certificação [nao verificado]. [Declaração](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/ponto/juiz_batida.py:155) [nao verificado]
- **Chromium.** Os seis erros de rótulo e os casos de barra, chip, calendário e atalho expiraram antes da medição. A causa interna dos timeouts está [nao verificado]. [Triagem por ocorrência](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/r.md:14)

Entregues [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/r.md:1) e [msg_f22.txt](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/msg_f22.txt:3).

## 04/12 19:43 · sessao 2af4d2a33350 · TELA-LINK-CALENDARIO · construtor · origem=Code

A c5 está implementada. `destino_volta` é o único leitor de `Referer`, e os seis partials obtêm a origem pelas tags de navegação. O Copiloto volta a abrir a Central no resumo, sem filtro implícito por `foco`. O Retrato lê a tela publicada pela porta. [core/respostas.py:79](/home/ronald/wt-codex-tela-link-calendario-103109/app/core/respostas.py:79) [r.md:6](/home/ronald/wt-codex-tela-link-calendario-103109/app/r.md:6) [nao verificado]

**RED-CERTO.** Os três testes falharam na c4 pelo motivo esperado. Na c5 passaram 37 testes locais, e os seis mutantes abaixo falharam por asserção. [r.md:15](/home/ronald/wt-codex-tela-link-calendario-103109/app/r.md:15) [nao verificado]

- **Origem.** Reintroduzir `request.headers.Referer` em um partial ou substituir a leitura no juiz por `''`. [test_selo_volta_ao_contexto.py:317](/home/ronald/wt-codex-tela-link-calendario-103109/app/core/tests/test_selo_volta_ao_contexto.py:317)
- **Painel.** Restaurar a consulta que transforma `foco` em filtro de colaborador ou repor `modo='lista'` no Copiloto. [test_selo_volta_ao_contexto.py:334](/home/ronald/wt-codex-tela-link-calendario-103109/app/core/tests/test_selo_volta_ao_contexto.py:334)
- **Retrato.** Restaurar o teste por prefixo de `href` ou prender a catraca a `p.href`, deixando escapar a variável renomeada. [test_selo_volta_ao_contexto.py:362](/home/ronald/wt-codex-tela-link-calendario-103109/app/core/tests/test_selo_volta_ao_contexto.py:362) [nao verificado]

Entregues a [mensagem de commit com `padrao=juiz unico`](/home/ronald/wt-codex-tela-link-calendario-103109/app/msg_c5.txt:4) e o [relatório com o censo de `Referer` por arquivo e linha](/home/ronald/wt-codex-tela-link-calendario-103109/app/r.md:21). [nao verificado]

Renderização Django, suíte completa e produção [nao verificado]. A certificação fica com o Code e o opus verificador. [r.md:33](/home/ronald/wt-codex-tela-link-calendario-103109/app/r.md:33) [nao verificado]

## 04/12 19:33 · sessao e394beca7a35 · GRADE-FONTE-EM-DADOS · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: vincular o Inventário à rodada da Grade, eliminar as recontagens e corrigir o comparador da ESPINHA-E | onde: bin/gerar_inventario.py:546  
leis lidas: LEI-AKITA 1, 2, 5, 6, 8, 9 e 10, selo de conduta e cláusula pétrea (`CLAUDE.md:11`, `CLAUDE.md:14`, `CLAUDE.md:22`, `CLAUDE.md:24`, `CLAUDE.md:29`, `CLAUDE.md:31`, `CLAUDE.md:33`, `CLAUDE.md:57`, `CLAUDE.md:243`), L-106, L-123, L-126, RED-CERTO e aval da obra (`app/docs/LEIS.md:132`, `app/docs/LEIS.md:144`, `app/docs/LEIS.md:147`, `app/docs/PROMPTS.md:3225`, `app/docs/PROMPTS.md:3495`).

### Bloqueios do ver_c13

1. **Troca conjunta curada na emissão.** O produtor sela rodada, HEAD completo, SHA dos bytes brutos da Grade, recibo e `sem_obra`. O RELATO captura o SHA pelo stdout e o entrega à raspagem. Repeti a troca para o recibo das 10h e `007`, com comprovante privado coerente e a emissão das 11h preservada. A c14b deu `rc 1` e zero projeções. Ao retirar só a comparação com o SHA emitido, deu `rc 0` e gravou as duas projeções com os valores trocados. A recusa também interrompe o RELATO antes das escritas em `DEST`. (`bin/placar_grade.py:265`, `bin/placar_grade.py:342`, `bin/placar_grade.py:375`, `bin/placar_grade.py:619`, `bin/placar_grade.py:714`, `bin/relato.sh:107`, `bin/relato.sh:127`, `bin/tests/test_grade_publicada.py:490`, `bin/tests/test_grade_publicada.py:553`)
2. **As duas recontagens apontadas foram curadas.** Injetei `ESPINHA-E = 13` na mesma `Grade` de duas obras. O cabeçalho, a tabela e o rodapé do Placar e `obras lidas` do Inventário exibiram 13. O Inventário emitiu os dois IDs. As quatro exibições leem `Grade.contagem_por_balde`. (`bin/placar_grade.py:78`, `bin/placar_grade.py:400`, `bin/placar_grade.py:659`, `bin/placar_grade.py:690`, `bin/gerar_inventario.py:455`, `bin/tests/test_grade_publicada.py:628`)

### Três bloqueios da c14b

1. **A Grade ainda reconta as obras em outras saídas.** Na mesma sonda, o cabeçalho mostrou total 13, mas o título da seção saiu `## ESPINHA-E (2)` e as mensagens de `--cabecalho` e `--conferir` registraram 2. O título usa `len(registros)` e as duas mensagens usam `len(grade.obras)`. (`bin/placar_grade.py:406`, `bin/placar_grade.py:463`, `bin/placar_grade.py:507`, `bin/placar_grade.py:528`)
2. **O RELATO pode publicar duas contagens para a mesma ESPINHA-E.** Gere uma rodada com uma obra, acrescente a segunda à Grade e mantenha o carimbo de deploy. Na sonda, a Grade e o Placar mostraram **2**, o gerador retornou `0` deixando o Inventário anterior com **1**, e o comparador aceitou esse par antigo. Com carimbo novo, o Inventário passou a **2**. O gerador calcula a nova ESPINHA-E antes de decidir reaproveitar os arquivos, e o RELATO compara apenas o Markdown e o JSON dessa rodada reaproveitada. (`bin/gerar_inventario.py:544`, `bin/gerar_inventario.py:546`, `bin/tests/test_grade_fonte_em_dados.py:809`, `bin/relato.sh:173`, `bin/relato.sh:193`, `bin/relato.sh:208`, `bin/relato.sh:232`)
3. **Uma barra escapada que chega por outro caminho retém o Inventário.** Passei uma rodada anterior sintética com `O\|X` no Markdown e `O|X` no JSON pelo reaproveitamento com o mesmo carimbo. O gerador deu `rc 0` e preservou o par. A raspagem com nomes vazios deu `rc 0`. O Markdown renderizou `O|X` em uma célula, mas o `split('|')` do RELATO separou o ID em duas e deu `rc 1`, com `ESPINHA-E divergente após raspagem`. O ramo deixou zero caminhos do Inventário para publicar e seguiu para o restante do RELATO. Também reproduzi a retenção pela fonte atual com o ID válido `' OB-ESPACO '`. O comparador tira os espaços da célula e o JSON os preserva. (`bin/gerar_inventario.py:455`, `bin/gerar_inventario.py:463`, `bin/gerar_inventario.py:546`, `bin/raspar_publico.py:31`, `bin/relato.sh:191`, `bin/relato.sh:213`, `bin/relato.sh:232`, `bin/placar_grade.py:109`)

### Mutantes executados em memória

O controle passou nos **81 testes** dos dois módulos. Cada uma das **11 variantes** declaradas na c14b rodou isoladamente nos 40 testes de publicação e morreu por `AssertionError`, com **zero erros** em todas as execuções. (`bin/tests/test_grade_publicada.py:42`, `bin/tests/test_grade_fonte_em_dados.py:87`, `bin/tests/test_grade_fonte_em_dados.py:731`)

| Mutação | Falhas de asserção |
|---|---|
| Retirar o SHA da emissão da comparação | **1**, troca conjunta aceita. (`bin/placar_grade.py:375`, `bin/tests/test_grade_publicada.py:502`) |
| Comparar só nove caracteres do HEAD | **1**, aceitou outro HEAD com o mesmo prefixo. (`bin/placar_grade.py:368`, `bin/tests/test_grade_publicada.py:508`) |
| Tirar espaço e tabulação finais antes do SHA | **1**, aceitou JSON alterado. (`bin/placar_grade.py:265`, `bin/tests/test_grade_publicada.py:475`) |
| Retirar o cache da contagem | **1**, contou três vezes na raspagem. (`bin/placar_grade.py:78`, `bin/tests/test_grade_publicada.py:666`) |
| Repor `len(lidas)` no rodapé ou `len(atual)` no Inventário | **1 por variante**, saiu 2 em vez de 13. (`bin/tests/test_grade_publicada.py:646`, `bin/tests/test_grade_publicada.py:650`) |
| Selar o Markdown ou o texto JSON com quebras normalizadas | **3** e **1**, respectivamente. (`bin/tests/test_grade_publicada.py:448`, `bin/tests/test_grade_publicada.py:475`) |
| Omitir `recibo`, `sem_obra` ou ambos | **1**, **1** e **3**, respectivamente. (`bin/placar_grade.py:346`, `bin/tests/test_grade_publicada.py:477`) |

**Três mutantes novos passaram nos 81 testes, com zero falhas e zero erros.** (`bin/tests/test_grade_publicada.py:42`, `bin/tests/test_grade_fonte_em_dados.py:87`, `bin/tests/test_grade_fonte_em_dados.py:731`)

- Comparar só `emissao_sha256[:64]` aceita o SHA correto seguido de ` linha adicional`. O controle deu `rc 1` e zero projeções. O mutante deu `rc 0` e duas projeções. (`bin/relato.sh:127`, `bin/placar_grade.py:375`, `bin/placar_grade.py:638`)
- Repor `len(grade.obras)` no diagnóstico do produtor imprime `lidas 2` com a contagem injetada em 13. O controle imprime `lidas 13`. (`bin/placar_grade.py:719`, `bin/tests/test_grade_publicada.py:637`)
- Comparar só o número de linhas no RELATO aceita `OB-UM` no Markdown e `OB-OUTRA` no JSON. O controle recusa o par. (`bin/relato.sh:193`, `bin/relato.sh:195`)

**Asserções anteriores.** Reverti em memória os dois arquivos de teste e conferi os blobs com os índices do delta. Os 81 métodos de teste foram preservados. A comparação por AST encontrou **175 → 175** chamadas de asserção no selo da fonte e **139 → 153** no de publicação. Dois `assertTrue` da extração do produtor foram substituídos pela checagem dos marcos e pela execução do trecho. A expectativa de recusa do HEAD foi reforçada com uma emissão coerente e um controle positivo. A fixture da troca do Markdown mudou o momento da simulação para a entrada da raspagem. Ela cobre qual caminho é entregue ao raspador, e uma segunda cópia entre o produtor e a raspagem fica [nao verificado] por esse selo. (`bin/tests/test_grade_publicada.py:43`, `bin/tests/test_grade_publicada.py:63`, `bin/tests/test_grade_publicada.py:504`, `bin/tests/test_grade_fonte_em_dados.py:197`, `bin/tests/test_grade_fonte_em_dados.py:219`, `bin/tests/test_grade_fonte_em_dados.py:371`)

### Cinco contraexemplos do Inventário

Nas quatro adulterações Markdown, incluindo cerca e comentário como variantes separadas, a cópia manteve **469 obras, zero recusas e 77 da ESPINHA-E**. O `--conferir` deu `rc 1` em cada variante. O controle com o Markdown original deu `rc 0`. (`app/docs/GRADE-MESTRA.json:1`, `bin/placar_grade.py:239`, `bin/placar_grade.py:511`, `bin/placar_grade.py:522`, `bin/gerar_inventario.py:402`)

| Caso | Veredito |
|---|---|
| 1. Tabela em citação ignorada | **Morre.** A citação adulterou a projeção e foi recusada. A obra registrada no JSON entrou na leitura. (`bin/placar_grade.py:269`, `bin/placar_grade.py:516`) |
| 2. Exemplo em cerca ou comentário contado como obra | **Morre nas duas variantes.** Nenhuma acrescentou obra à Grade ou ao Inventário. (`bin/placar_grade.py:75`, `bin/placar_grade.py:516`, `bin/gerar_inventario.py:455`) |
| 3. Obra oculta em auxiliar de mesma largura | **Morre.** A auxiliar anexada foi recusada na conferência. `SONDA-C13` como registro `tipo=obra` entrou na Grade e no Inventário. (`bin/placar_grade.py:100`, `bin/placar_grade.py:269`, `bin/placar_grade.py:516`, `bin/gerar_inventario.py:327`) |
| 4. Delimitador inválido esconde a obra | **Morre.** O delimitador adulterado gerou divergência de bytes. O reconhecimento da obra depende do registro JSON. (`bin/placar_grade.py:100`, `bin/placar_grade.py:269`, `bin/placar_grade.py:516`) |
| 5. Barra escapada quebra a publicação | **Morre pela Grade e sobrevive pelo par reaproveitado.** `O\|X` e `O|X` na Grade deram zero obras, uma recusa e `rc 75` no Inventário. A entrada pelo par reaproveitado reteve o Inventário no RELATO. (`bin/placar_grade.py:53`, `bin/placar_grade.py:93`, `bin/gerar_inventario.py:318`, `bin/gerar_inventario.py:546`, `bin/relato.sh:193`) |

**LEI-AKITA.** O padrão realizado é **projeção reconstruível / CQRS**. A Grade gera o Markdown dos dados, confere seus bytes e reconstrói Grade e Placar públicos a partir da fonte e da tomada vinculada à emissão. A linha literal da mensagem em `app/msg_c14b.txt:1` e o efeito em produção ficam [nao verificado]. (`app/docs/PLANO-PADROES.md:57`, `app/docs/PROMPTS.md:3495`, `CLAUDE.md:57`, `bin/placar_grade.py:502`, `bin/placar_grade.py:511`, `bin/placar_grade.py:638`)

## 04/12 19:31 · sessao 68cc27fc9f2f · RAZAO-DA-SOBRA · construtor · origem=Code

**c16 entregue na cópia, com validação ORM bloqueada.** A batida e as lavras de célula cobertas por ela compartilham o disparo mensal. A lavra isolada agenda pelo ID do colaborador, e a frota usa o callback E2 existente. Os três caminhos convergem no mesmo escritor mensal. [Relatório e triagem](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:5) · [Mensagem de commit](/home/ronald/wt-codex-razao-da-sobra-181451/app/msg_c16.txt:1) [nao verificado]

No recorte local, o `unittest` passou de **118 entradas, 22 erros** para **121 entradas, 19 erros**, com zero falhas de asserção nas duas rodadas. Dos 19 erros restantes, 17 são imports de Django e dois são casos C5 que precisam de `django.db.models`. O recorte ampliado sem banco passou **65/65**, os REDs da c15n passaram **8/8** e a catraca passou de **34/35** para **35/35**. [Contagens e bloqueio](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:27) [nao verificado]

Os três testes novos falharam por asserção na c15n, passaram na c16 e voltaram a falhar com seus mutantes: [nao verificado]

- Ignorar a cobertura da batida fez a competência 12 ser lavrada duas vezes. [Teste](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:207) [nao verificado]
- Passar `cel.colaborador` no lugar de `cel.colaborador_id` voltou a ler a FK antes do commit. [Teste](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:227) [nao verificado]
- Registrar o mensal da frota fora do callback E2 voltou a inscrever dois callbacks. [Teste](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:285) [nao verificado]

O `manage.py test` parou no import de `django.core.management`. Os tracebacks ORM da pista, a atribuição da falha E4B ao teste exato e a comparação integral com a main `d95e6dac6` seguem **[nao verificado]**. A certificação cabe ao Code e ao opus. [Bloqueio](/home/ronald/wt-codex-razao-da-sobra-181451/app/manage.py:11) · [Achado E4B](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:25)

## 04/12 19:26 · sessao 84c3b3e11c02 · - · - · origem=Ronald (tmux)

- Catraca da c15n reproduzida sem banco: 35 testes, 1 falha. Na main `d95e6dac6`, os testes de linhas e números passaram. Registre as três entradas B1 de `fechamento.py` medidas pelo próprio censo. (`core/tests/test_medida_turno_do_par.py:333`, `core/tests/test_medida_turno_do_par.py:568`)
- HX reproduzido com a porta real em memória. A c15n acessa `cel.colaborador` durante a escrita, antes de agendar. Main e c14 não fazem essa leitura. Agendar pelo ID retira a leitura da fronteira da escrita. (`chamados/tests/test_hx_b7_trilha.py:38`, `ponto/portas/celula.py:1000` na c15n)
- E2 reproduzido em memória. Main e c14 registram 1 callback. A c15n registra 2. No caminho `recalculo=False`, agendar o mensal dentro do callback E2 mantém uma entrada inicial e preserva a fronteira pós-commit do escritor. (`chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:329`, `ponto/portas/celula.py:477`, `ponto/portas/celula.py:523` na c15n)
- A cerca E4B rejeitou em memória o callback mensal da célula, ausente na main e na c14. A execução ORM exata, a bateria de lavratura e a precedência seguem [nao verificado]. (`chamados/services/foto_e4b.py:75`, `chamados/management/commands/backfill_fio_morto_e4b.py:406`)

## 04/12 19:26 · sessao 77aa3e702e77 · OS6-BOTAO-DO-DIA · construtor · origem=Code

Registrei **86 → 87** na catraca. O selo prevê aumentos justificados no censo e continua exigindo igualdade exata por módulo. [Catraca, linha 18](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/chamados/tests/test_e4c_f5_duble_conforme.py:18)

A comparação por AST confirmou que os **86 asserts antigos foram preservados**. O teste renomeado mantém `assertEqual(set(t), {...})` com as 13 chaves anteriores mais `alvo`. O novo assert compara o endereço completo de Validar. O antes e depois dos 28 testes está registrado no relatório. [Teste de esquema, linha 95](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/chamados/tests/test_e3_c8b_sem_banco.py:95) · [Tabela por teste](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:14) [nao verificado]

- **Recorte local com dublês:** 129 métodos, 127 aprovados, 2 suspensos, zero falhas ou erros, rc 0. Foram 6 da catraca, 28 do c8b e 95 dos sete módulos OS6. As suspensões foram por falta de Node.js e do renderizador Django. [Resultados](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:57)
- **Recorte canônico de 34 módulos:** rc 1 antes de executar qualquer método por falta de `django.core`. Recorte canônico e suíte integral da c9 [nao verificado]. [Entrada do Django, linha 11](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/manage.py:11) [nao verificado]
- **RED em memória:** voltar o registro a 86 reproduziu `87 != 86`. O publicador anterior à OS6 e o mutante que remove a publicação de `alvo` falharam pela chave ausente. Gravar o ID do chamado como ID da pergunta derrubou o assert do endereço. Acrescentar uma chave extra derrubou a igualdade do esquema. Cada RED teve uma falha de asserção e zero erros. [REDs e mutantes](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:48) [nao verificado]

A mensagem está em [msg_c9.txt](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/msg_c9.txt:1). A certificação fica com Code e opus. [L-126](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/docs/LEIS.md:147)

## 04/12 19:25 · sessao 111bea3bc875 · GRADE-FONTE-EM-DADOS · construtor · origem=Code

A c14b está na cópia. O RELATO guarda o SHA-256 emitido pelo produtor e o repassa à raspagem. A troca conjunta do recibo, de `sem_obra` e do comprovante privado agora retorna `1` antes de gravar as projeções. O rodapé do Placar e o Inventário leem `Grade.contagem_por_balde`. (`bin/relato.sh:107`, `bin/placar_grade.py:375`, `bin/placar_grade.py:690`, `bin/gerar_inventario.py:455`)

**Recorte local:** publicação **40/40**, Placar **37/37**, Inventário **4/4** e `bash -n` **3/3**. A Grade da cópia conferiu com **469 obras, zero recusas e Markdown idêntico à projeção**. Na base, os REDs deram **três falhas de asserção e zero erros**. (`app/r.md:12`, `app/r.md:44`)

Cada mutante abaixo falhou por `AssertionError`, com zero erros de execução:

| Mutante | Asserção que falhou |
| --- | --- |
| Retirar a comparação com o SHA emitido pelo produtor | A troca conjunta retornou `0` em vez de `1`. (`bin/tests/test_grade_publicada.py:502`) |
| Comparar apenas os nove primeiros caracteres do HEAD | A emissão de outro HEAD retornou `0` em vez de `1`, mesmo com tomada e comprovante coerentes. (`bin/tests/test_grade_publicada.py:504`) |
| Calcular o SHA após `rstrip(b' \t')` | Acrescentar espaço e tabulação ao JSON retornou `0` em vez de `1`. (`bin/tests/test_grade_publicada.py:467`) |
| Trocar `@cached_property` por `@property` | O `Counter` rodou três vezes em vez de uma. (`bin/tests/test_grade_publicada.py:666`) |
| Repor `len(lidas)` no rodapé ou `len(atual)` no Inventário, em variantes separadas | Cada leitor exibiu `2` quando a Grade fornecia `13`. (`bin/tests/test_grade_publicada.py:646`, `bin/tests/test_grade_publicada.py:650`) |

O [app/r.md](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:1) registra também os cinco mutantes adicionais e os cinco contraexemplos do Markdown. A entrada pela Grade JSON elimina esses casos do fluxo de obras. O comparador do `espinha_v0.md` ainda divide células pela barra vertical. (`app/r.md:26`, `app/r.md:30`, `bin/relato.sh:191`)

A mensagem com `padrao=projecao reconstruivel` está em [app/msg_c14b.txt](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/msg_c14b.txt:8). O HEAD da cópia segue na base. (`app/r.md:47`)

Certificação do Code, verificação do Opus, suíte integral e efeito em produção [nao verificado]. [nao verificado]

## 04/12 19:23 · sessao 482b8341cbc4 · - · - · origem=Ronald (tmux)

- Reproduzi em memória duas agendas para o mesmo registro de batida e um evento de célula. A lavra síncrona disparada pelo `post_save` agenda em `ponto/portas/celula.py:997-1000`. A porta de batida agenda de novo em `ponto/registro_batida.py:174,180`. Os quatro cenários com furos cobram a contagem exata em `ponto/tests/test_selo_chokepoint_escrita.py:301-310,343-347,480-486,519-522`.
- A catraca AST apontou três registros deslocados em duas linhas pela constante introduzida em `ponto/services/fechamento.py:18-19`. Enviei ao principal os números do censo. A asserção fica em `core/tests/test_medida_turno_do_par.py:568-572`.
- A presença em lote mede apenas a classificação dos pings depois de criar as marcas. O selo e seu caminho direto são idênticos a `d95e6dac6` (`ponto/tests/test_selo_presenca_lote.py:105-131`, `ponto/presenca.py:19-26,50-77`). A falha na main está [nao verificado].
- O selo de projeção chama o escritor diretamente e verifica horas e carimbo (`ponto/tests/test_o48p6_projecao_carimbada.py:78-109`). A causa da falha e seu resultado na main estão [nao verificado].

## 04/12 19:23 · sessao d56f5ad715b4 · - · - · origem=Ronald (tmux)

C5b reproduziu três erros causados pelo c15n. O carregador AST isolou `gerar_celulas_periodo` sem a nova dependência `agendar_mensal_das_celulas`. Main e c14 passaram 17/17. C15n passou 14/17. Com a dependência já existente no dublê injetada em memória, passou 17/17 e os dois mutantes de vigência continuaram falhando pelas asserções originais. A quarta ocorrência da pista está [nao verificado]. (`app/ponto/tests/test_cadastro_futuro_c5b.py:251,275,284,290`, `app/ponto/tests/test_cadastro_futuro_sem_banco.py:401,970`, `app/ponto/portas/celula.py:965`.)

A colisão de montagem explica, por leitura do código, os 30 casos derivados de `_Cenario` e o R5 de feriado por posto. `_celulas` executa callbacks do gerador com `recalculo=False`, que agora aciona o escritor. As duas montagens criam depois um mensal de mesma chave. A adaptação preserva as asserções ao neutralizar somente o callback mensal durante a montagem sintética. O rodízio Django bloqueou no import de `django.core`, `django.test` ou `django.contrib`, então os tracebacks individuais da pista ficam [nao verificado]. (`app/colaboradores/tests/test_feriado_por_posto.py:103,373,378,389`, `app/colaboradores/tests/test_feriado_previa_da_marca.py:68,81`, `app/ponto/portas/celula.py:477`, `app/ponto/services/fechamento.py:2052`, `app/ponto/models.py:488`.)

O caso HX-B7 entrega uma célula com FK preenchida apenas por ID. O novo acesso a `cel.colaborador` consulta a relação antes de agendar. O callback já relê o colaborador por ID e essa é a fronteira para o lookup. (`app/chamados/tests/test_hx_b7_trilha.py:38,44`, `app/ponto/portas/celula.py:1000`, `app/ponto/services/fechamento.py:2031,2039`.)

## 04/12 19:18 · sessao 40f8501d8e0e · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

**Volta c27 descartada — rc 3 conforme o brief.** Rodei o teste herdado do vigia sem fixar o diretório temporário. Como `/tmp` estava em leitura, o Python criou os arquivos em `app/`, dentro da cópia. Confirmei a seleção do diretório com a abertura interceptada. [Descarte em r.md](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:4) [nao verificado]

Antes do descarte, o selo integral passou com **90 testes e zero acusações**. A prova sem systemd observou o neto do grupo encerrado e o neto de outra sessão vivo. O mutante que troca `killpg` por `processo.kill()` deixou os dois vivos e falhou por asserção. Ruff 0.17.4 e `bash -n` retornaram zero. [Censo, prova e mutantes](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:8) [nao verificado]

O relatório registra as 46 classificações e os comandos dos dois mutantes Node. Ambos retornaram `rc=2` por falta de Node no ambiente local. A falha por asserção com Node e a suíte inteira ficam **[nao verificado]**. A mensagem de commit com `LEI-AKITA` está registrada junto ao relatório. [Comandos Node](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:85) · [msg_c27.txt](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/msg_c27.txt:12) [nao verificado]

_10431 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
