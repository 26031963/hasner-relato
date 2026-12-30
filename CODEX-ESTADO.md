# CODEX-ESTADO

> Ultima resposta processada: **30/12/2026 18:06** · publicado em **30/12/2026 18:06** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/12 18:06 · sessao 6d78af684d63 · FOLHA-GESTAO-ETAPA-4 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: concluir a prova na pista e subir sem a marca | onde: app/folha/tests/test_smoke_gestao_folha.py:695

**1. Retirada da marca**

- Saiu inteira. A busca pelos rótulos, atributos, variáveis e ouvintes encontrou somente o teste que exige sua ausência. `app/folha/tests/test_gestao_folha.py:353`
- A Resolver conserva sua releitura, atualização dos contadores e avanço de pessoa. `app/templates/chamados/partials/_js_resolver.html:403,559`
- Conversa, trava de gravação, troca de plantão, espelho e devolução do foco permanecem. `app/templates/chamados/partials/_js_resolver_gaveta.html:165,230,269,390`, `app/templates/folha/gestao.html:51-62`

**2. Os três arquivos**

- Os hashes atuais correspondem exatamente aos hashes finais de x_2. `app/core/respostas.py:123`, `app/chamados/services/acoes_disputa.py:305`, `app/templates/ponto/partials/_troca_de_plantao.html:12`
- A resposta voltou a conter `msg` e `tipo`. `app/core/respostas.py:179`
- A igualdade com `HEAD~1`, relatada em x_4, ficou [nao verificado]. A cópia não contém o histórico Git.

**3. A foto e o caso vivo**

- A Folha conserva as linhas e informa a hora da foto. A gaveta relê o estado atual pela porta original. `app/templates/folha/_gestao_barra.html:6`, `app/templates/chamados/partials/_js_resolver_gaveta.html:57-78`
- Clicar novamente mostra **0 casos**, “Nenhum caso em aberto neste filtro”, o período e, havendo permissão, o espelho da competência. A mensagem é verdadeira dentro daquele recorte. `app/templates/chamados/partials/_resolver_pessoa.html:19,23,58,224`, `app/chamados/views_resolver.py:593`

**4. Testes** [nao verificado]

- As provas da marca deram lugar à igualdade das linhas, números e foto, inclusive após recusa, decisões e reabertura do bloco. `app/folha/tests/test_smoke_gestao_folha.py:677-704`
- Saiu também a prova dos dias da resposta de encerramento parcial. O contrato do toast e a prova de encerramento seletivo continuam cobertos. `app/core/tests/test_volta_ao_contexto.py:107`, `app/chamados/tests/test_resolver_mais_portas.py:249-264`
- Não identifiquei afrouxamento das provas exigidas para a gaveta. `app/chamados/tests/test_resolver_decide.py:1306-1328`

**5. Recortes e permissões**

- Cada pessoa usa o corte da própria empresa. Há provas escritas para cortes 10 e 21, releitura e zero caso. `app/chamados/views_resolver.py:550`, `app/chamados/tests/test_resolver_gaveta.py:179-233`
- Quem só tem Ficha continua abrindo a Ficha pelo nome. A porta da Resolver conserva o mesmo juiz de acesso. `app/templates/folha/_gestao_lista.html:35-36`, `app/templates/folha/_gestao_colunas.html:17-18`, `app/chamados/views_resolver.py:49-52`

**Fila anterior preservada**

1. Alcance de Regularizar disputa. `app/chamados/services/materializacao.py:2480-2485`
2. Guarda individual de visibilidade [nao verificado].
3. Espelho semanal de HE [nao verificado].
4. Navegador, RED, mutantes, suíte, mistura de versões e teto integral [nao verificado]. [nao verificado]

Nenhum bloqueio novo pelo PRINCÍPIO. `CLAUDE.md:166-172`. Aval de retirada recebido no enunciado, registro do aval na cópia [nao verificado].

## 30/12 18:05 · sessao 567d699d7c0b · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED e mutantes da Parte A, redimensionar Parte B | onde: app/chamados/services/resolver_caso.py:59

**Parte A entregue integralmente na cópia. A Parte B excede o teto desta volta.**

### Conta contra a BASE

| | Inserções | Exclusões | Total | Teto |
|---|---:|---:|---:|---:|
| Produto | 54 | 14 | **68** | 95 |
| Testes | 80 | 24 | **104** | 165 | [nao verificado]

A Parte B exige pelo menos mais **46 linhas de produto**.

- 28 chamadas a `_formulario`, sendo nove de linha única e 19 multilinha, exigem no mínimo 37 linhas de diff. `resolver_caso.py:203-542`, `resolver_he.py:79-88`.
- Campo novo e apresentação nos cinco lugares exigem pelo menos outras nove linhas. `resolver_caso.py:124`, `_resolver_pessoa.html:149-213`.

O total combinado seria de pelo menos **114 linhas**, antes da composição dinâmica dos efeitos. Dimensionamento integral dos testes da Parte B [não verificado]. [nao verificado]

### Parte A

| Decisão | Entrega |
|---|---|
| A-1 | Carimbo aplicado sem promessa de batida. `resolver_caso.py:65`. | [nao verificado]
| A-2 | Alerta de implausibilidade exibido também nos estados bloqueados que permitem confirmar. `resolver_caso.py:196-198`. |
| A-3 | Tradução do detalhe completo, preservando datas, horas, tipos e comparação entre declarado e gravado. `resolver_caso.py:80-99`. |
| A-4 | Preservação da causa da paridade, data divergente, rótulo histórico, retratação e orientação de reabertura. `resolver_caso.py:90-115`. |
| A-5 | Assunto e título distintos nos testes. Classificação real de implausibilidade e detalhes completos dos emissores. `test_resolver_texto_em_portugues.py:14,76,94,115`. | [nao verificado]

### Estados e apresentação

| Estado | Detalhe do emissor | Frase ou informação apresentada |
|---|---|---|
| `aplicada` | Carimbo de materialização. `materializacao.py:1009` | Resposta já aplicada. Confira as batidas do dia. | [nao verificado]
| `aplicavel` | `validar vai registrar batida S 07:00 no espelho` | Confirmar registra a batida de saída às 07:00 no espelho. `materializacao.py:1091` |
| `aplicavel`, par | `E 21/12 13:00 e S 21/12 12:00` | Confirmar registra as duas batidas do intervalo: entrada em 21/12 às 13:00 e saída em 21/12 às 12:00. `materializacao.py:1077` |
| `ja_satisfeita` | `batida E 21/12 07:00 ja registrada` | A batida de entrada em 21/12 às 07:00 já está registrada — confirmar apenas encerra a pendência; o espelho não muda. `materializacao.py:1047` |
| `bloqueada_data` | Slot ISO `2026-12-21T13:45:00-03:00` | Data divergente, horário 21/12/2026 às 13:45 e orientação de conferir a data. `materializacao.py:684` |
| `bloqueada_paridade` | Detalhe do impedimento do par | Preserva a metade implausível, datas divergentes, ordem do intervalo ou batida vizinha do mesmo tipo. `materializacao.py:233-264,1080` |
| `bloqueada_competencia` | Competência fechada e batida | Preserva a competência, o horário e «reabra antes de ajustar». `ponto/janelas.py:115` |
| `bloqueada_competencia_entregue` | Folha entregue | A folha já foi entregue. A resposta fica guardada para o DP. `materializacao.py:915` |
| `bloqueada_sem_dia_do_fato` | Falta do dia do fato | Falta a data do dia. Nada será gravado. `materializacao.py:903` |
| `invalida`, retratação | `Batida S 21/12 07:00 retratada` | A batida de saída em 21/12 às 07:00 foi recusada. O marco segue sem batida. `materializacao.py:1105` |
| `invalida`, relógio | `default do relogio` | Frase literal do aval, com orientação de conferir a escala e usar Outro horário. `resolver_caso.py:61-63` |
| `espera_declarado_x_gravado` | Gravaria S 13:00; declarou S 12:00 | Horários divergentes: seria gravada a saída às 13:00, a pessoa declarou saída às 12:00 — aguarde a correção. `materializacao.py:830-843` |
| `recusada_paridade` | Encerramento sem batida | Pendência encerrada sem nova batida. Se discordar, corrija a batida vizinha. `materializacao.py:974` |
| `recusada_fato_ocupado` | Marcação oposta existente | Pendência encerrada e orientação de conferir a batida existente. `materializacao.py:977` |
| `encerrada_desligamento` | Encerramento por desligamento | Pergunta encerrada por desligamento. `materializacao.py:994` |
| `indisponivel` | Testemunha indisponível | Não foi possível conferir o registro. Tente novamente. `fio.py:473-483` |

A composição das frases está em `resolver_caso.py:59-117`.

### Parte B

| Decisão | Situação |
|---|---|
| E-1 | Pendente. `resolver_caso.py:124`. |
| E-2 | Pendente. `_resolver_pessoa.html:149-213`. |
| E-3 | Frases do dossiê, conferência individual das portas pendente. |
| E-4 | Pendente. Estado disponível em `resolver_caso.py:189`. |
| E-5 | Pendente. `resolver_caso.py:196-198`. |
| E-6 | Pendente. `resolver_caso.py:285-286`. |
| E-7 | Pendente. `resolver_caso.py:274-280`. |
| E-8 | Pendente. `_resolver_pessoa.html:163-213`. |
| E-9 | Entregue com A-2. `resolver_caso.py:197-198`. |
| E-10 | Imports no topo. Somente apresentação e testes alterados. Teto de consultas [não verificado]. | [nao verificado]

### Botões e efeitos previstos para a Parte B

Tabela do anexo x_3, com as referências das portas fornecidas. Conferência independente e implementação [não verificado]. O símbolo † marca frases já ajustadas pelo dossiê em relação ao texto inicial do aval.

| Botão | Frase proposta | Gravação descrita no dossiê |
|---|---|---|
| Autorizar | Passa a contar como hora extra na folha. | Decisão HE autorizada. `ponto/portas/he.py:46-111` |
| Dar ciência, um ou vários dias | Não conta como hora extra. As batidas ficam como estão. | Decisão HE negativa. `resolver_he.py:114-145` |
| Confirmar hora † | Grava a entrada às 08:00 no espelho. | Batida conforme estado. `materializacao.py:1091` |
| Confirmar batida existente † | Apenas encerra a pendência. | Reaproveitamento da batida. `materializacao.py:1047` |
| Confirmar par † | Grava as duas horas do intervalo. | Materialização do par. `materializacao.py:1077` |
| Confirmar data e hora | Grava a primeira entrada confirmada. A fase ainda precisa ser declarada no vínculo. | Âncora. `materializacao.py:1864-1935` |
| Confirmar escolha | Valida a escolha e encerra a pendência, sem nova batida. | Validação. `materializacao.py:1937-1956` |
| Confirmar falta ou folga | Registra a ausência para decisão do DP. Ou declara o dia como folga, conforme a resposta. | Ausência ou folga. `validacao.py:515-650` |
| Confirmar posto ou escala | Confirma a resposta apresentada. Essa escolha não cria batida. | Validação. `materializacao.py:2257-2279` |
| Outro horário † | Tenta registrar a hora que você escrever. Se aceita, a resposta da pessoa fica guardada. | Correção e validação. `acoes_disputa.py:423-546` |
| Não aceitar | Nada muda no espelho. A pergunta volta para a pessoa com o seu texto. | Recusa e reabertura. `validacao.py:1084-1131` |
| Aceitar batida GPS | As batidas continuam valendo e o chamado se encerra. | Fechamento. `acoes_chamado.py:223-288` |
| Com advertência | As batidas continuam valendo, o chamado se encerra e fica uma advertência no histórico da pessoa. | Fechamento e advertência. `acoes_chamado.py:223-288` |
| Recusar batida GPS † | A batida escolhida sai da conta. Se faltar marcação, o dia volta a ser cobrado. | Retratação. `acoes_chamado.py:312-364` |
| Aprovar batida | Registra a batida da tentativa no espelho e encerra o chamado. | Registro da tentativa. `acoes_chamado.py:57-135` |
| Aprovar ausência | Aprova a ausência e aplica o abono ou desconto previsto para o tipo. | Aprovação. `ponto/views.py:2797-2875` |
| Rejeitar ausência | Rejeita a ausência. Ela deixa de produzir o efeito na folha. | Rejeição. `ponto/views.py:2905-2952` |
| Aceitar folga | Grava a folga fixa na escala de todos que usam esse cadastro. | Folga fixa. `limbo_folgas.py:80-157` |
| Confirmar cadastro errado | Suspende a cobrança de furos deste vínculo até corrigir o cadastro. | Suspensão. `escala/regua_defesa.py:648-677` |
| Realocar | Vincula a pessoa à escala indicada a partir de hoje. | Vínculo. `escala/regua_defesa.py:283-335` |
| Aplicar proposta | Corrige a escala desde a data proposta e retira cobranças que perderem o motivo. | Aplicação da proposta. `escala/services/propositor.py:730-786` |
| Recusar proposta | Guarda a recusa da proposta com seu motivo. | Decisão recusada. `escala/services/propositor.py:705-719` |
| Responder | Responder e encerrar envia sua mensagem e encerra o chamado. Só responder envia sua mensagem e mantém o chamado aberto. | Mensagem e eventual fechamento. `fio.py:1215-1310` |
| Cobrar | Envia uma cobrança ao colaborador e registra o envio. | Envio e trilha. `views_cobrar.py:67-150` |
| Validar todas | Valida as respostas apresentadas e grava as marcações que puderem entrar no espelho. | Lote. `views_resolver.py:359-384` |
| Mais — Reenviar questionário | As respostas voltarão para correção. Ou as perguntas sem resposta serão cobradas de novo. | Reabertura ou cobrança. `chamados/views.py:1551-1668` |
| Mais — Conferir data | Confirma a data do fato e libera a pergunta para decidir. | Conferência. `validacao.py:1133-1202` |
| Mais — Encerrar perguntas | Encerra as perguntas escolhidas sem gravar batidas. | Encerramento. `views_disputa_admin.py:51-98` |
| Mais — Regularizar batidas | Abre a tela de regularização das batidas. | Navegação. `resolver_caso.py:440` |
| Mais — Perguntar | Envia as perguntas dos atendimentos mostrados ao colaborador. | Disputa e perguntas. `fio.py:993-1011` |
| Mais — Reabrir pela TI | Reabre o atendimento e pede nova confirmação ao colaborador. | Reabertura. `acoes_disputa.py:314-412` |
| Mais — Regularizar disputa | Grava as respostas prontas que puderem entrar no espelho e encerra o atendimento se ficar resolvido. | Materialização. `fio.py:1151-1214` |
| Mais — Aplicar hora | Registra a hora declarada na conversa no espelho, se puder ser gravada. | Validação e registro. `declaracao_texto.py:686-768` |

### Doze defeitos a plantar

**Parte A — testes escritos no diff** [nao verificado]

| Mutante | Teste que deve detectá-lo | [nao verificado]
|---|---|
| Restaurar a promessa de registro para `aplicada`. | `test_carimbo_nao_prova_batida:67` | [nao verificado]
| Restaurar a restrição do alerta a `aplicavel`. | `test_alerta_quando_a_guarda_permite_confirmar:76` |
| Restaurar a extração isolada de horas, descartando datas. | `test_horarios_dos_emissores:94` |
| Substituir os motivos completos por uma frase genérica de paridade. | `test_motivos_do_emissor_e_rotulo_historico:115` |

Arquivo `app/chamados/tests/test_resolver_texto_em_portugues.py`. Mordida dos mutantes [não verificado].

**Parte B — testes previstos, ainda pendentes** [nao verificado]

| Mutante | Teste previsto | [nao verificado]
|---|---|
| Trocar os efeitos de Autorizar e Dar ciência. | `test_he` |
| Omitir o efeito da ciência em vários dias. | `test_he` |
| Prometer nova batida quando já existe uma. | `test_confirmar_hora` |
| Omitir uma das duas horas do par. | `test_confirmar_par` |
| Trocar os efeitos de Outro horário e Não aceitar. | `test_corrigir_e_recusar_resposta` |
| Omitir advertência no aceite GPS. | `test_gps` |
| Omitir efeitos de ausência, proposta, Responder ou Mais. | `test_todos_os_atos_tem_efeito` |
| Tornar obrigatório `efeito` na renderização do processo antigo. | `test_ato_antigo_sem_efeito` |

Arquivo previsto `app/chamados/tests/test_resolver_efeito_do_botao.py` [não verificado].

### Entrega

Arquivos modificados:

- [resolver_caso.py](chamados/services/resolver_caso.py:59)
- [test_resolver_texto_em_portugues.py](chamados/tests/test_resolver_texto_em_portugues.py:67)

Testes escritos antes da cura. AST e `git diff --check` conferidos nos dois arquivos. RED executado, mutantes, suíte, navegador e produção [não verificado]. Diff entregue sem commit. [nao verificado]

**LEI-AKITA:** origem=resolver_caso.py:59, testemunha=estado_aplicacao_no_fio, RED=test_resolver_texto_em_portugues.py:67, quem-mais-le=gaveta pela Folha (`templates/folha/_gestao_lista.html:35`), juizes novos=0, padrao=Single Source of Truth.

PERGUNTAS DE LEI: 0

## 30/12 18:01 · sessao 28e78f534ef9 · ESPERA-O-ATESTADO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: restaurar o alvo do mutante C10 e repetir a prova | onde: app/chamados/tests/e3_degrau_mutantes.py:49

## Bloqueio

**B1. A renomeação do C10 quebrou o instrumento de mutação da E3.**

O mutante `documento_da_colab` ainda procura `test_C10_documento_sem_porta_nao_da_colab`. O método agora se chama `test_C10_documento_sem_prazo_nao_da_colab`. O carregamento pelo nome antigo falhará antes de plantar o defeito, invalidando o controle verde obrigatório. `app/chamados/tests/e3_degrau_mutantes.py:49,198,217` e `app/chamados/tests/test_e3_degrau_dono_e_porta.py:156`.

Restaurar o nome anterior do C10 resolve o bloqueio dentro do teto de testes. [nao verificado]

## Entrega do aval

| Pedido | Verificação |
|---|---|
| Dono no último degrau | Cumprido. `app/chamados/services/tarefa_do_dia.py:814` |
| Frase na linha e na gaveta | Cumprido. `app/folha/retrato_folha.py:648,1246` |
| Frase no que destrava | Cumprido. `app/folha/fora_da_folha.py:361` |
| Prazo ausente ou vencido | Conserva o julgamento anterior. `app/chamados/services/tarefa_do_dia.py:816` |
| Dia continua retido | Cumprido. `app/folha/fora_da_folha.py:121,258` |
| Documento anexado devolve ao DP | Cumprido. `app/ponto/services/ausencia.py:1236` |
| Exclusão de Cobrar todos | Cumprido. `app/chamados/views_cobrar.py:176` |
| Aviso ao Ronald após publicação | [nao verificado] |

O caso literal de 21/12, competência 01/2027, está coberto por um teste que exige retenção, dono colaborador e a frase com 05/01 nas três apresentações. `app/folha/tests/test_dono_cadastral_do_dia.py:126-156`.

## Precedência

- Resolver dia, DP e donos anteriormente reconhecidos conservam sua vez. A promoção exige `fio == 'nada'` após esses degraus. `app/chamados/services/tarefa_do_dia.py:787-818`.
- Pergunta pendente no app, quando a ausência encobriu sua ação por instância, suprime o prazo da apresentação. `app/chamados/services/tarefa_do_dia.py:817-818`.
- Fora de vínculo, isento, trancado e dia sem trabalho saem antes de receber o prazo. `app/chamados/services/tarefa_do_dia.py:232-247,309-316`.
- Duas ausências sobrepostas seguem o desempate existente pela maior `(data, pk)`. O juiz recebe uma única ausência de cobertura. `app/ponto/turnos.py:3010-3025,3048,3555-3567`.

## Dinheiro e leitores

A classificação do TXT antecede a atribuição do fio. As contas e os dias retidos continuam vindo do juiz do export. `app/folha/export.py:900-902,953,1420` e `app/folha/fora_da_folha.py:148-159`.

| Leitor | Efeito da mudança |
|---|---|
| Folha | Redistribuição de `dias_por_fio` e `dias_sem_porta`. `app/folha/fora_da_folha.py:272-297` |
| Vigia do fio | Aumenta `fio_vivo` e `alcance_porta_app`. `app/chamados/services/vigia_fio.py:407,652` |
| Furo sem canal | Reduz o numerador e aumenta `com_porta_app`. O cron grava a métrica. `app/chamados/services/furo_sem_canal.py:105-118`, `app/chamados/management/commands/lavrar_furo_sem_canal.py:48` |
| Retido calado | Pode reduzir `calados` e `roteados`. `app/folha/vigia_retido_calado.py:73-97` |
| Pauta dos discordantes | Pode retirar dias do alvo e fechar a pauta correspondente quando executado com `--apply`. É comando sob ordem. `app/ponto/services/pautas_dos_discordantes.py:95,211`, `app/config/crons.py:1603-1620` |
| C11 | Exclui dias que ganham porta dentro do seu universo. `app/escala/services/cadastro_realidade.py:558` |
| Backfill | Não recebe ação automática nova. Lê as ações por instância. `app/chamados/management/commands/backfill_fio_morto_e4b.py:80-118` |
| Gestão de campo e fila | Continuam lendo exigências por pergunta e verbos. `app/core/views_gestao_campo.py:88-105`, `app/chamados/juizes.py:2870-2886` |

A ação de Cobrar todos continua selecionando chamados com verbo `cobrar` e revalidando o verbo sob trava antes do envio. `app/chamados/views_cobrar.py:76,176`.

## Aplicativo do colaborador

- A nova classificação do dia não acrescenta perguntas à lista de pendências nem aumenta o badge. Ambos vêm da consulta por pergunta. `app/chamados/services/pergunta_no_app.py:119-171`.
- O bloco `anexo_pendente` continua restrito aos chamados de origem `ausencia_colab`. A resposta ATESTADO cria ausência vinculada ao chamado original. `app/api/views.py:1046-1066`, `app/chamados/services/materializacao.py:1170-1178`.
- A cobrança de documento já existente continua na rotina das 08:41. `app/config/crons.py:791`, `app/ponto/services/ausencia.py:1472-1484`.

A apresentação efetiva no aplicativo nativo permanece [nao verificado].

## Relógio, foto e textos

`_hoje(self.agora)` usa o dia civil de São Paulo, inclusive quando já virou o dia em UTC. O próprio dia do vencimento permanece válido. `app/config/settings/base.py:95-97`, `app/chamados/veredito_lavrado.py:95-104`, `app/chamados/services/tarefa_do_dia.py:816`.

A leitura de registros sem `prazo_documento` é compatível. O processo antigo também pode ler o registro novo, ignorando o campo adicional e conservando os textos anteriores durante a troca de versão. `app/folha/portas_retencao.py:150-156`, `app/chamados/services/tarefa_do_dia.py:1137-1155`. Execução simultânea das duas versões [nao verificado].

Para linhas sem espera, os ramos anteriores de texto foram conservados. Os números dos donos mistos continuam calculados por conjuntos de datas distintas. `app/folha/retrato_folha.py:587-610,617-650`.

Os dois imports novos não formam círculo estático. Os módulos importados mantêm suas dependências de retorno dentro das funções. `app/chamados/veredito_lavrado.py:88-104`, `app/folha/portas_retencao.py:373-374,481`.

## Fila

**F1. Frase vencida em foto antiga.** A linha conserva a frase lavrada mesmo após o vencimento. A gaveta reconsulta a porta vigente quando não há aviso cadastral. O frescor da foto já é determinado pela atualização do fechamento posterior à lavra, sem considerar a expiração do prazo. Trata-se da política existente de retratos gravados. `app/folha/retrato_folha.py:648-650,1233-1254,1672-1683`.

**F2. Falta uma prova específica da resposta ATESTADO ao motivo `falta`.** A cena corrigida passou a usar `orfao_14h`. Na pergunta de escolha respondida pelo escritor real, a ausência nasce, mas a absorção automática percorre as perguntas de hora. A pergunta de escolha ainda viva pode exigir validação do admin, que conserva a precedência anterior. Quando essa exigência termina, o prazo vigente pode ganhar o dono colaborador. `app/chamados/tests/test_e5b_cobrar_massa.py:66`, `app/chamados/services/materializacao.py:1170-1183`, `app/chamados/services/tarefa_do_dia.py:178-180,363-371,814-818`. Prova integral desse percurso [nao verificado].

**F3. Atualizar o contrato escrito de `porta_app`.** A documentação descreve exclusivamente a pergunta pendente no aplicativo, mas o novo degrau também publica essa rota para a entrega de documento. Os leitores de alcance passam a contar essa exceção mesmo sem botão de anexar. `app/chamados/services/tarefa_do_dia.py:51-53,818`, `app/chamados/services/vigia_fio.py:648-654`.

## Teto e prova

O diff fornecido declara 42/60 linhas de produto e 130/130 de teste. A comparação efetiva contra `6829204f66` não pôde ser conferida porque a cópia não contém metadados Git. [nao verificado].

L10 e C10 conservam os mesmos corpos e as mesmas assertivas. Continuam provando o comportamento da escada inicial sem prazo. O bloqueio está na referência externa ao C10. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:95-98,156-159`.

A execução de `r_1`, `r_2` e da suíte integral no hash final permanece [nao verificado]. [nao verificado]

O dado fornecido prevê seis dias migrando para colaborador, em três pessoas, e um permanecendo sem responsável. A confirmação em produção e o aviso correspondente permanecem [nao verificado].

PERGUNTAS DE LEI: 0

## 30/12 17:59 · sessao c24f61dd6d8b · FOLHA-GESTAO-ETAPA-4 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suíte | onde: app/folha/tests/test_smoke_gestao_folha.py:695

**Entrega M-1 a M-6**

- **M-1.** Retirados o rótulo, o conjunto de resolvidos, a pintura e seu ouvinte. `app/templates/folha/gestao.html:45`, `_gestao_lista.html:35`, `_gestao_colunas.html:17`.
- **M-2.** Retirados os dias do ato, os atributos exclusivos da marca e os campos adicionais das respostas. `app/templates/chamados/partials/_js_resolver_gaveta.html:217`, `_resolver_pessoa.html:10`, `app/chamados/views_resolver.py:405`.
- **M-3.** Confirmada igualdade byte a byte com `HEAD~1` nos três arquivos solicitados, conforme x_3. `app/core/respostas.py:123`, `app/chamados/services/acoes_disputa.py:306`, `app/templates/ponto/partials/_troca_de_plantao.html:12`.
- **M-4.** Removido o consumidor da Folha. O gancho compartilhado permanece para a releitura da tela Resolver. `app/templates/chamados/partials/_js_resolver.html:559`.
- **M-5.** Preservados clique, foco, competência, espelho, Ficha, permissões e trava de gravação. `app/templates/folha/gestao.html:51-60`, `app/chamados/views_resolver.py:550`, `app/templates/chamados/partials/_resolver_pessoa.html:227`, `_js_resolver_gaveta.html:221`.
- **M-6.** Provas ajustadas para igualdade das linhas e dos números da foto. Retirado o teste dos dias do encerramento parcial. `app/folha/tests/test_smoke_gestao_folha.py:695-698`, `app/chamados/tests/test_resolver_gaveta.py:179-202`.

**Censo dos leitores**

Saíram `diasDoAto`, `aviso.dias`, `aviso.decisao`, `data-dias-ato`, `data-periodo-de`, `data-periodo-ate`, `data-folha` da gaveta e o campo `dias` adicional das respostas.

Ficaram os campos com outros leitores.

- `data-folha-resolver`, usado pelo clique e pela devolução do foco.
- `host.releitura`, usado pela Resolver.
- `periodo_de` e `periodo_ate`, usados no período exibido.
- `ato.dias`, usado nos dias alcançados da decisão coletiva.
- `msg` e `tipo`, usados pelo toast compartilhado.

Referências — `app/templates/folha/gestao.html:51-60`, `app/templates/chamados/partials/_js_resolver.html:559`, `_resolver_pessoa.html:23,194`, `app/templates/core/_dialogo.html:85`.

**Testes alterados** [nao verificado]

| Teste | Prova mantida | [nao verificado]
|---|---|
| Smoke do nome | Esc, foco, largura, recusa, duas decisões, zero caso, espelho, linhas e foto preservadas. `app/folha/tests/test_smoke_gestao_folha.py:637` |
| Smoke da conversa | Conversa, cobrança, decisão nos dois lados do corte e resposta perdida. `app/folha/tests/test_smoke_gestao_folha.py:716` |
| Competência da pessoa | Cortes diferentes por empresa e releitura do recorte. `app/chamados/tests/test_resolver_gaveta.py:179` |
| Linha e permissões | Conteúdo da linha, Ficha, permissão e ausência da marca na lista e nas colunas. `app/folha/tests/test_gestao_folha.py:215,337` |

**RED e três defeitos a plantar**

1. Reintroduzir a marca após a última decisão. O smoke falha na igualdade das linhas. Esse é também o RED esperado na BASE. `app/folha/tests/test_smoke_gestao_folha.py:695`.
2. Reintroduzir o rótulo oculto somente nas colunas. O teste de permissões falha pela presença do texto. `app/folha/tests/test_gestao_folha.py:353`.
3. Reintroduzir a marca após resolver o dia 10/11 pelo espelho. O smoke falha na igualdade da foto. `app/folha/tests/test_smoke_gestao_folha.py:748`.

**Teto do diff**

| Categoria | Adicionadas | Retiradas | Teto |
|---|---:|---:|---:|
| Produto | 12 | 60 | 15 |
| Testes | 24 | 37 | 30 | [nao verificado]

Diff na cópia, sem commit. `git diff --check` sem apontamentos. Execução do RED, mutantes e suíte **[nao verificado]**, conforme o rito solicitado. [nao verificado]

LEI-AKITA: origem=app/templates/folha/gestao.html, testemunha=chamados:resolver_pessoa, RED=test_smoke_gestao_folha, quem-mais-le=tela Resolver, juizes novos=0, padrao=Single Source of Truth.

## 30/12 17:58 · sessao c900e50fd233 · AUSENCIA-UMA-VIGENTE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | commit d5916c5961ce9ac09a8cf4a484e09188c72d0010 | proximo: proteger a competência entregue | onde: app/folha/export.py:141

**BLOQUEIO 1 — Competência entregue antes da mudança.**
- A vigência consulta o horizonte por empresa e a guarda. O mapa de exceções está vazio e somente setembro consta na guarda. app/folha/export.py:130-145; app/ponto/services/fechamento.py:39.
- Reprodução: entregar dezembro pelo código pai com o caso de origem na 8792. Após carregar este commit, abrir o cartão da mesma competência. O leitor recalcula e retira o dia que consta no TXT entregue. app/folha/views.py:314,365; app/ponto/services/fechamento.py:2282; app/relatorios/cartao_pela_celula.py:89-103.
- RED necessário: ampliar `test_parcial_horizonte_empresa_guarda` com entrega vigente anterior ao corte e exigir preservação das datas e minutos. app/folha/tests/test_parcial_nao_e_dia.py:82. Existência desse caso em produção [nao verificado].

**Conferência dos sete itens**

1. **Origem:** correto. Previsto 480 min, realizado 360 min, antecipada 120 min. A parcela deixa de descontar dia e minuto. O mensal grava 2h de antecipada, a 8069 emite `000000200` uma vez, sem 8792 nem registro 11 correspondente. app/ponto/motor_calculo_v2.py:2651; app/ponto/services/fechamento.py:1288; app/folha/export.py:170,477,526,922-934. Selo em app/folha/tests/test_parcial_nao_e_dia.py:29-49.

2. **Leitores:** cartão mensal, espelho, portal e PDF convergem pela mesma apuração. Rescisão também retira as datas. app/relatorios/cartao_pela_celula.py:89; app/ponto/services/espelho.py:1376; app/ponto/views.py:164; app/relatorios/pdf_espelho.py:243; app/folha/services/rescisao_txt.py:145,206.
   - Palavra específica chega ao calendário, Gestão de campo e API do app. app/ponto/services/dia_decidido.py:556; app/colaboradores/services/calendario.py:939,982; app/templates/core/_gestao_campo_pessoa.html:41; app/api/views.py:1542. Renderização instalada do app [nao verificado].
   - Absenteísmo conserva as ocorrências por tipo. app/relatorios/views.py:214; app/folha/export.py:175-177.

3. **Vigência:** decide pela competência que contém o dia, respeitando o corte empresarial. Novembro/2026 e anteriores permanecem iguais. Ressalva do bloqueio 1. app/ponto/janelas.py:36-46,72; app/folha/export.py:135-145.

4. **Demais descontos:** a exclusão é restrita aos dois tipos aprovados. Falta verdadeira conserva sua parcela, salvo abono integral vencedor pela regra anterior. Suspensão, desligamento e acompanhante continuam descontando. app/folha/export.py:132,164-172; app/ponto/turnos.py:2946-2959. Férias continuam contando exclusivamente registros de falta para o período aquisitivo. app/ferias/models.py:145-152.

5. **Consultas:** o relato do construtor subestima o custo. São consultas por **dia retirado**, com pelo menos duas consultas na chamada ao previsto, quando restam outras faltas no cartão. app/relatorios/cartao_pela_celula.py:447; app/escala/utils.py:2335,2377,2455-2457. Estouro de teto medido [nao verificado].

6. **Sem par fechado:** pode sair sem 8792 e sem 8069. A decisão permanece registrada e visível, mas o TXT não emite diagnóstico específico. app/ponto/motor_calculo_v2.py:3218; app/folha/export.py:170,922-936; app/relatorios/cartao_pela_celula.py:430,492. A retenção existente depende do veredito da célula. app/folha/export.py:1553-1569.

7. **Testes alterados:** corretos. F3 retira uma data e 20 minutos; F4 retira exclusivamente atraso e antecipada. app/folha/tests/test_falta_coberta_por_abono.py:125,135.

**Fila**

- Relatórios — medir e eliminar consultas adicionais por dia no cartão livre. app/relatorios/cartao_pela_celula.py:447.
- DP — confirmar lista de dias sem par fechado ou pontualidade zerada antes do pouso. O dossiê informa zero nas competências 12 e 01 [nao verificado]. [nao verificado]
- Testes — ampliar cobertura de férias sobrepostas, demais descontos coexistindo com parcial e paridade dos leitores sob horizonte próprio. app/folha/tests/test_parcial_nao_e_dia.py:66-123.

Impacto informado pelo dossiê: uma pessoa, um dia da 8792 e zero minuto de falta a retirar [nao verificado].

Leitura estática concluída. Hash efetivo da cópia e prova verde informada [nao verificado]. [nao verificado]

## 30/12 17:52 · sessao 1990ac032dbf · FOLHA-GESTAO-ETAPA-4 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: subir a gaveta sem a marca | onde: app/templates/chamados/partials/_resolver_pessoa.html:163

**1. Os oito atos**

- Caso — usa o dia da pergunta ou `null` para o caso do recorte. Há uma exceção bloqueante descrita abaixo. `app/templates/chamados/partials/_resolver_pessoa.html:163,180`
- Coletivo — o encerramento usa somente os dias das perguntas efetivamente carimbadas, inclusive quando a seleção atravessa o corte. `app/chamados/services/acoes_disputa.py:306`
- HE — extrai as datas do campo `dias`, inclusive no lote com minutos. `app/chamados/services/resolver_he.py:78,87`
- Resolver dia — usa `data` ou todas as `datas` selecionadas. Um sucesso integral marca se pelo menos um dia pertence à competência. `app/templates/chamados/partials/_js_resolver_gaveta.html:167`, `app/templates/folha/gestao.html:58`
- Cobrança — tanto pelo chamado quanto pelo espelho, fica sem marca. `app/templates/chamados/partials/_js_resolver_gaveta.html:246`
- Validação integral — usa as referências aceitas e materializadas, incluindo os pares. `app/chamados/views_resolver.py:409`, `app/chamados/services/validacao.py:1418`
- Troca de plantão — confirmação usa os dois dias do formulário. Desfazer usa os dias registrados na troca. `app/templates/ponto/partials/_troca_de_plantao.html:12,36`
- Conversa — abrir ou só responder fica sem marca. Responder e encerrar conta como decisão. `app/chamados/services/resolver_caso.py:245`, `app/templates/chamados/partials/_js_resolver_gaveta.html:246`

O ato próprio partindo de zero foi corrigido. O ato vizinho pelo espelho fica sem marca. `app/templates/folha/gestao.html:58-61`

**2. BLOQUEIO 1 — exclusivamente da marca**

A validação individual pode materializar outras perguntas da mesma disputa, inclusive de outra competência.

- A gaveta permite escolher uma pergunta cujo dia difere do dia do caso. `app/chamados/services/resolver_caso.py:112`, `app/templates/chamados/partials/_resolver_pessoa.html:117`
- A porta `resolver_decidir` chama a validação individual, que também materializa as perguntas anteriormente validadas da disputa inteira. `app/chamados/services/fio.py:1112`, `app/chamados/services/validacao.py:914`
- Contraexemplo pela porta de produção com corte no dia 10. Caso de 09/11, pergunta pronta de 09/11 e pergunta respondida de 10/11. Validar a segunda pode gravar ambas e quitar a disputa. `app/chamados/services/materializacao.py:2539,2563`
- O formulário informa somente 10/11 e a resposta dessa porta omite os dias adicionais. A Folha pode ficar com zero casos, sem reconhecer o ato realizado em 09/11. `app/templates/chamados/partials/_resolver_pessoa.html:180`, `app/chamados/views_resolver.py:718`, `app/templates/folha/gestao.html:58`

Execução desse contraexemplo no navegador [nao verificado]. A atribuição incorreta da marca é regressão da volta. `CLAUDE.md:167`

**3. Contratos e gravação**

- Resolver lê o toast e conserva sua própria releitura. Desktop e celular compartilham o consumidor de `msg` e `tipo`. `app/templates/chamados/partials/_js_resolver.html:559`, `app/templates/core/_dialogo.html:84`, `app/templates/base_app.html:145`
- Fio e lote convencional mantêm suas portas. A validação em massa da Resolver também conserva a resposta anterior. `app/chamados/views_cobrar.py:242,498`, `app/chamados/views_resolver.py:406`
- Há uma consulta adicional por resposta de encerramento seletivo e por validação integral do chamado. Nenhuma consulta adicional por pergunta. Tempo medido [nao verificado]. `app/chamados/services/acoes_disputa.py:306`, `app/chamados/views_resolver.py:410`
- A alteração de `acoes_disputa.py` acrescenta somente leitura e composição da resposta. `app/chamados/services/acoes_disputa.py:305-309`

**4. Troca de versão**

- Processo antigo com tela nova pode omitir uma marca por falta das datas ou da janela. Tela antiga com processo novo conserva a regra visual antiga. `app/templates/chamados/partials/_js_resolver_gaveta.html:135,163`, `app/templates/folha/gestao.html:58`
- Nenhum 500 identificado por leitura. A marca vive no `Set` da página. Execução com versões misturadas [nao verificado]. `app/templates/folha/gestao.html:48,62`

**5. Testes** [nao verificado]

As provas anteriores foram preservadas. Entraram a decisão intermediária sem marca, a última com marca e a cobrança e decisão nos dois lados do corte. `app/folha/tests/test_smoke_gestao_folha.py:691,710,755,785`

**6. Fila e decisão**

- Alcance real de Regularizar disputa. A prévia inclui possíveis dias de outras disputas abertas. `app/chamados/services/materializacao.py:2480`
- Guarda individual de visibilidade — saldo anterior [nao verificado].
- Espelho semanal de HE — saldo anterior [nao verificado].
- Navegador, RED, mutantes, mistura de versões, suíte e teto integral — [nao verificado]. [nao verificado]

**Bloqueio da gaveta em si: 0. Bloqueio da marca: 1.** `CLAUDE.md:166-169`

Pelo aval fornecido, a gaveta pode seguir sem a marca. A localização do novo aval no CORTES.md [nao verificado].

## 30/12 17:45 · sessao f55609eb984d · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 2 | proximo: corrigir os avisos e testar com os detalhes reais dos emissores | onde: app/chamados/services/resolver_caso.py:58

## Bloqueios

1. **`aplicada` promete registro sem prova de batida.** O emissor devolve esse estado pelo carimbo `materializada_em`. Existe teste anterior que espera `aplicada` após um carimbo pela via `VIA_ADMIN_DECIDIU`. A frase nova afirma que a resposta foi registrada no espelho.   [nao verificado]
   `app/chamados/services/resolver_caso.py:64`, `app/chamados/services/materializacao.py:1009`, `app/chamados/tests/test_e4c_f5_voltaC_sitios.py:117-123`.

2. **O alerta de implausibilidade desaparece.** A guarda permite confirmar perguntas em `ja_satisfeita`, `bloqueada_data`, `bloqueada_paridade` e `bloqueada_competencia`. A condição nova suprime nesses estados o aviso de horário incompatível, embora continue exigindo a justificativa para confirmar.  
   `app/chamados/services/resolver_caso.py:153-162`, `app/chamados/services/fio.py:486-492`, `app/chamados/rotulos.py:141-145`.

3. **A extração de horários mistura informações.** O emissor usa `hora_local`, cujo formato padrão inclui a data. Um detalhe como `E 21/12 07:00` vira `entrada, 07:00`. Pior, um slot ISO como `2026-12-21T13:45:00-03:00` vira `45:00, 03:00`. Na espera declarado × gravado, também desaparece a identificação de qual horário foi declarado e qual seria gravado. Descumpre T-4.  
   `app/core/fmt.py:10`, `app/chamados/services/materializacao.py:685-686,830-831,1047-1083`, `app/chamados/services/resolver_caso.py:76-78`.

4. **A tradução apaga instruções necessárias à decisão.** O impedimento de paridade distingue outra metade implausível, data divergente, ordem incorreta e batida vizinha. Todos acabam no mesmo «Confira o dia». Também desaparece o rótulo histórico «anterior a 18/10», expressamente exigido pelo aval anterior e coberto por teste. A situação de batida retratada perde igualmente sua explicação.   [nao verificado]
   `app/chamados/services/materializacao.py:198-264,295-308,1080-1083,1105`, `app/chamados/tests/test_bug_par_projetado.py:689-690`, `app/chamados/services/resolver_caso.py:66-78`.

## Demais verificações

| Estado ou caminho | Veredito |
|---|---|
| `bloqueada_competencia` | Efeito correto para F6, mas perde a orientação de reabrir a competência. `app/ponto/janelas.py:112-115` |
| `bloqueada_competencia_entregue` | Frase coerente com a preservação para o DP. `app/chamados/services/materializacao.py:915-918` |
| `ja_satisfeita` | Frase coerente com o reuso da batida existente. `app/chamados/services/materializacao.py:1046-1049` |
| `recusada_paridade`, `recusada_fato_ocupado` | Traduções coerentes com os respectivos detalhes emitidos. `app/chamados/services/materializacao.py:971-979` |
| `encerrada_desligamento`, `indisponivel`, `bloqueada_sem_dia_do_fato` | Frases coerentes com os emissores. `app/chamados/services/materializacao.py:994,903-913`, `app/chamados/services/fio.py:473-483` |
| `resposta` | É usada no botão da gaveta. A coluna e a conferência do lote usam `resposta_lista`. `app/templates/chamados/partials/_resolver_pessoa.html:55`, `app/templates/chamados/resolver.html:122`, `app/chamados/views_resolver.py:366` |
| Busca, filtro, ordem e contagem | Usam campos próprios. `app/core/filtro.py:171-218`, `app/chamados/services/resolver.py:106-115,194-221` |
| Chamado nulo | Existe para HE e está protegido. `app/chamados/services/resolver.py:62-91,275-280` |
| Importação | Existe dependência circular entre módulos, mas o acesso a `resolver.horas` ocorre dentro da função. Falha na subida ou recarga [nao verificado]. `app/chamados/services/resolver.py:20`, `app/chamados/services/resolver_caso.py:30,210` |
| Consultas | A lista viva carrega o chamado completo e a lavrada inclui `subcategoria` no `.only()`. Meu Dia usa essas mesmas fontes. Aumento de consultas não identificado por leitura. Medição e Folha [nao verificado]. `app/chamados/services/resolver.py:66-71`, `app/chamados/services/resolver_lavrado.py:68-70`, `app/core/views_gestao_campo.py:78-108` |
| Gravação | A lavra continua guardando as referências e a frase calculada conforme a origem. `app/chamados/services/resolver_caso.py:197-223`, `app/chamados/services/lista_resolver_lavrada.py:173-177` |

## Fila

1. O trecho literal `default do relogio` pertence ao crivo de 00:00 e 07:00. A hora exibida vem da resposta vigente. A frase atende ao aval literal, embora o comentário do juiz caracterize o relógio intocado como ausência de resposta. `app/chamados/services/materializacao.py:711-734`, `app/chamados/services/apresentacao_resposta.py:40-41`, `app/chamados/services/resolver_caso.py:60-62`.
2. O teste de preservação do texto usa assunto e título idênticos, permitindo que uma cura que troque indevidamente um pelo outro passe. `app/chamados/tests/test_resolver_texto_em_portugues.py:21-22,42-43`.

## Teto e testes [nao verificado]

**60/60 de produto** pelo diff fornecido, com 51 adições e 9 exclusões. **90/90 de teste** conferidas no arquivo. Comparação independente contra a base [nao verificado]. [nao verificado]

O teste de estados injeta detalhes simplificados e desliga a classificação de implausibilidade. Assim, aceita os quatro bloqueios acima, inclusive a perda da data e do significado dos horários. `app/chamados/tests/test_resolver_texto_em_portugues.py:66-90`.

Banco, logs, execução dos testes e ocorrência desses defeitos em produção [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 17:43 · sessao ebf00042e131 · CONSTRUTOR-FORA-DA-VPS-1012-0352 · leitura · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 30/12 17:39 · sessao 1e614517f2ee · FOLHA-GESTAO-ETAPA-4 · construtor · origem=Code

RESUMO: verde | proximo: Code confirmar RED-CERTO, mutantes e suíte | onde: app/templates/folha/gestao.html:58

Diff entregue na cópia, sem commit. [nao verificado]

- **F-1.** Marca pela interseção dos dias do ato com a janela publicada. `app/templates/folha/gestao.html:58`
- **F-2.** Decisões coletivas transportam os dias efetivamente carimbados. `app/chamados/services/acoes_disputa.py:306`
- **F-3.** Campo `dias` opcional, com teste do envelope antigo. `app/core/respostas.py:181`, `app/chamados/tests/test_resolver_gaveta.py:215`
- **F-4.** Cenas com duas HEs, cobrança, conversa, resposta incerta e decisões nos dois lados do corte. `app/folha/tests/test_smoke_gestao_folha.py:691`, `:755`
- **F-5.** Norte e Sul conferem suas respectivas janelas. `app/chamados/tests/test_resolver_gaveta.py:179`
- **F-6.** A Resolver continua usando sua própria releitura. `app/templates/chamados/partials/_js_resolver.html:559`

**Teto da fatia inteira**, medido por `git diff` contra `6829204f66`.

| | Linhas novas | Teto |
|---|---:|---:|
| Produto, contagem conservadora | 191 | 200 |
| Testes | 300 | 300 | [nao verificado]

**RED por leitura da BASE.** A exigência anterior de caso antes da decisão impedia a marca legítima de 10/11. A decisão vizinha de 09/11 já passava pela ausência da marca. `app/templates/folha/gestao.html:58`, `app/folha/tests/test_smoke_gestao_folha.py:767`

**Cinco defeitos a plantar**

| Mutante | Teste que deve pegar | [nao verificado]
|---|---|
| Restaurar a exigência de caso anterior | `test_smoke_gestao_folha.py:767` |
| Retirar a condição `dentro` | `test_smoke_gestao_folha.py:767` |
| Usar `empresas[0]` | `test_resolver_gaveta.py:193` |
| Usar `empresas[-1]` | `test_resolver_gaveta.py:195` |
| Incluir os dias das perguntas recusadas | `test_resolver_gaveta.py:213` |

Ajuste adicional para a troca de versão: encerramento coletivo sem confirmação dos dias carimbados recebe alcance vazio. `app/templates/chamados/partials/_js_resolver_gaveta.html:163`

`git diff --check` e leitura sintática Python passaram. Navegador, RED executado, mutantes e suíte **[nao verificado]**. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 17:39 · sessao be0ec961210a · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code verificar RED e suíte | onde: app/ponto/tests/test_o10d_troca_na_tela.py:48

**Diff entregue na cópia.** Uma linha acrescentada e sete removidas, dentro do teto.

- **D-1:** `montar_cadastro` cria E TROCA com CNPJ `02558157000162`. `app/ponto/tests/test_o10d_troca_na_tela.py:48`
- **D-2:** Removido o `setUpTestData` redundante. `app/core/tests/test_smoke_resolver_portas.py:1087`
- **D-3:** Nenhuma dependência da empresa escondida ou colisão de CNPJ encontrada nos herdeiros. O teste com outra empresa usa CNPJ distinto. `app/ponto/tests/test_o10d_troca_na_tela.py:540`
- **D-4:** Diff restrito aos dois arquivos autorizados. Os erros esperados permanecem como definidos em `app/core/tests/test_smoke_resolver_lista.py:689`.

**Oito classes herdeiras de `TrocaNaTelaBase`**

- `CasoDeOrigem`, `Recusas`, `Desfazer`, `QuemUsa`, `Entradas` — `app/ponto/tests/test_o10d_troca_na_tela.py:161`, `:263`, `:349`, `:462`, `:563`.
- `AvisoTrocaTest` — `app/chamados/tests/test_avisos_resolver.py:335`.
- `TrocaResolverPortasTest` — `app/core/tests/test_smoke_resolver_portas.py:1087`.
- `TrocaListaPortasTest` — `app/core/tests/test_smoke_resolver_lista.py:619`.

Consumidores diretos adicionais de `montar_cadastro`:

- `CliquesDaTroca` — `app/ponto/tests/test_o10d_troca_no_navegador.py:184`.
- `TrocaEmDuasConexoes` — `app/ponto/tests/test_o10d_troca_duas_conexoes.py:39`.

**RED e mutante:** restaurar o CNPJ `11222333000710` na linha 48. A exclusão em `app/colaboradores/queries.py:91` deve reproduzir o 404 e o vermelho do teste existente em `app/core/tests/test_smoke_resolver_lista.py:622`.

Resposta 200, GREEN da suíte e morte do mutante [nao verificado], conforme o rito solicitado. Nenhum teste novo. [nao verificado]

## 30/12 17:37 · sessao 0f32887b0a6a · - · - · origem=Ronald (tmux)

**c) Banco — 20 compatíveis pela leitura estrutural, 4 incompatíveis, 6 não medidos.** A classificação considera o banco imediatamente após a migration. Compatibilidade funcional depois de a versão nova gravar dados permanece [nao verificado].

**Quatro que impedem a volta**

- 08/11 FIO-E0-V4-E1 — tabela e quatro colunas renomeadas, campo obrigatório, regras únicas novas e conversão de dados. `app/chamados/migrations/0051_decisao_pergunta.py:41`, `app/chamados/migrations/0053_pergunta_unica_por_familia.py:57`, `app/ponto/migrations/0057_a4_backfill_pendente.py:43`.
- 10/12 ATELA-PERGUNTA-PROPRIA-SEM-PAR — `origem_marco` obrigatório, default apenas Python. `app/chamados/migrations/0060_perguntadisputa_origem_marco.py:10`.
- 29/12 FOLGA-NO-RESOLVER-DIA — `botao_no_resolver_dia` obrigatório, default apenas Python. `app/ponto/migrations/0083_tipo_ausencia_botao_no_resolver_dia.py:7`.
- 29/12 ESCOPO-POR-BASE conta de campo — converte espécie, invalida senhas, retira `is_staff`, altera regra única e instala triggers. `app/colaboradores/migrations/0064_conta_campo.py:98`.

**20 compatíveis pela estrutura**

- 14/11 HJ-091 — FK nula. `app/ponto/migrations/0078_ausencia_agendamento_ferias.py:15`.
- 16/11 E3-RESTO-R3 — help_text. `app/folha/migrations/0013_retrato_lavrado_em_help_text_e3r3.py:13`.
- 17/11 E4C-F2 P1 — defaults permanentes no banco satisfazem os checks. `app/chamados/migrations/0054_decisao_da_ressuscitacao.py:19`, `app/chamados/migrations/0055_decisao_resposta_mantem_validacao.py:20`.
- 18/11 E4C-F2 P2 — backfill de campo novo pela regra anterior, escritores P1 já escrevem o campo. `app/chamados/migrations/0056_decisao_resposta_mantem_validacao_historico.py:1`.
- 28/11 E4C-F5-INSTANTE — defaults SQL, backfill exclusivamente em campos novos. `app/chamados/migrations/0057_decisao_entrada_do_ato.py:16`, `app/chamados/migrations/0058_decisao_entrada_do_ato_historico.py:21`.
- 03/12 C7-TELA-ADMIN-ENCERRA — JSON nulo. `app/chamados/migrations/0059_disputa_selecao_do_fechamento.py:14`.
- 06/12 UI-RESCISAO — campos nulos, relaxamento de nulabilidade. `app/relatorios/migrations/0003_registro_pdf_livre.py:8`, `app/relatorios/migrations/0004_registropdfauditavel_gerado_por_nulo.py:9`.
- 06/12 E4B-SCA-25 — campos nulos. `app/escala/migrations/0045_eventocelula_pedido_recalculo.py:8`.
- 13/12 ORIGEM-DISPUTA-S84-RETRO — amplia choices. `app/ponto/migrations/0079_alter_batida_origem_s84.py:11`.
- 13/12 RC1-1 — help_text. `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:11`.
- 17/12 O10-D-PERMUTA — tabela nova. `app/ponto/migrations/0081_cartapermuta.py:14`.
- 18/12 DESLIGADO-PORTA-DO-CHAMADO — amplia choices. `app/chamados/migrations/0061_via_desligamento.py:8`.
- 22/12 GESTAO-DE-CAMPO — adiciona permissão. `app/colaboradores/migrations/0058_acao_gestao_campo.py:5`.
- 23/12 ORDEM-CADASTRO-CELULA — tabela nova. `app/folha/migrations/0014_competenciapagaforadosistema.py:58`.
- 24/12 GESTAO-DE-CAMPO-PAINEL — tabela nova. `app/colaboradores/migrations/0059_ligacao_conta.py:14`.
- 26/12 PERGUNTA-CHEGOU-E-VIU — tabela nova. `app/chamados/migrations/0062_pergunta_no_aparelho.py:9`.
- 28/12 CHAMADOS-NAO-LIDO-FORA-DA-TELA — campo nulo. `app/chamados/migrations/0064_origem_mensagem_dp.py:8`.
- 29/12 ESCOPO-POR-BASE senha — tabela nova, semente nela. `app/core/migrations/0019_troca_obrigatoria_da_conta.py:36`.
- 30/12 ESCOPO-POR-BASE peça A — alias nulo, unique/check incidem quando verdadeiro. Inserts antigos omitem o campo. `app/colaboradores/migrations/0065_alias_da_conta.py:29`.
- 30/12 CENTRAL-DE-ACAO-LISTA-F5 — campo nulo. `app/chamados/migrations/0065_abertura_lida_dp.py:6`.

**Seis não medidos**

- 20/12 ABONO-LE-O-CATALOGO — converte `suprime` para `desconta`. O comentário declara zero linhas afetadas em produção, sem medida no anexo. `app/ponto/migrations/0082_semente_desconta_parcial.py:1`.
- 27/12 EC141-JORNADA-42H — anexo cortado, arquivo atual mostra tabela e semente nova. `app/core/migrations/0018_carga_semanal.py:44`.
- 27/12 CENTRAL-DE-ACAO-LISTA-F2 — anexo cortado, arquivo atual mostra duas tabelas novas. `app/chamados/migrations/0063_lista_resolver.py:8`, `app/chamados/migrations/0063_lista_resolver.py:79`.
- 29/12 TXT-RESCISAO-DOMINIO — anexo cortado, arquivo atual mostra campos nulos e novas tabelas. `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:80`.
- 29/12 ESCOPO-POR-BASE miolo — anexo cortado, arquivo atual também adiciona check e trigger em ligação antiga. `app/colaboradores/migrations/0061_contas_e_setores.py:265`, `app/colaboradores/migrations/0061_contas_e_setores.py:138`.
- 30/12 UNIFORMES-PARTE-1 — anexo cortado, arquivo atual mostra default SQL, novas tabelas e semente. `app/colaboradores/migrations/0066_uniformes.py:22`.

Não há `.git` acessível para estabelecer a identidade dos arquivos atuais com as revisões históricas [nao verificado]. A contagem conserva os cortes do anexo.

## 30/12 17:37 · sessao 569d905f5d6a · AUSENCIA-UMA-VIGENTE · construtor · origem=Code

RESUMO: achado | proximo: resolver P-5 e certificar REDs | onde: app/relatorios/cartao_pela_celula.py:447

Diff entregue na cópia, sem commit, dentro do teto. [nao verificado]

| Entrega | Linhas acrescentadas | Teto |
|---|---:|---:|
| Produto | 45 | 45 |
| Testes | 125 | 125 | [nao verificado]

Contagem conferida contra a BASE. Sintaxe Python conferida por AST. REDs, mutantes e suíte não executados, conforme solicitado. [nao verificado]

### P-1 a P-8

- **P-1** — Regra centralizada em `_parcelas_de_falta`, exclusivamente para atraso e saída antecipada. `app/folha/export.py:132,144,170`.
- **P-2** — Vigência por empresa e guarda existentes. `app/folha/export.py:134`.
- **P-3** — Descontos dos demais tipos e falta sobreposta preservados. `app/folha/tests/test_parcial_nao_e_dia.py:66,76`.
- **P-4/P-4b** — Palavra específica no status, espelho e Gestão de campo. `app/ponto/status_dia.py:327`, `app/ponto/services/dia_decidido.py:555`, `app/templates/core/_gestao_campo_pessoa.html:41`.
- **P-4c** — Cartão livre retira a falta do motor e conserva o dia decidido. `app/relatorios/cartao_pela_celula.py:430,442`.
- **P-4d** — Contagem por registro ampliada. Absenteísmo preservado. `app/folha/export.py:174,186`.
- **P-5 — Pendência.** A folha reutiliza suas consultas existentes. O cartão livre com faltas de outros dias ainda exige consulta adicional ao previsto do dia retirado. `app/relatorios/cartao_pela_celula.py:447`.
- **P-6** — Dois testes existentes ajustados, conforme abaixo. [nao verificado]
- **P-7** — Novos imports no topo dos módulos. `app/ponto/status_dia.py:29`, `app/ponto/services/dia_decidido.py:26`, `app/colaboradores/services/calendario.py:27`, `app/relatorios/cartao_pela_celula.py:21`.
- **P-8** — Para eliminar a consulta adicional do cartão, seria necessário transmitir o previsto já carregado em `app/ponto/services/espelho.py:1215,1376`. Arquivo fora do escopo autorizado.

### Testes existentes alterados [nao verificado]

Arquivo `app/folha/tests/test_falta_coberta_por_abono.py`.

| Teste | Antes | Depois | [nao verificado]
|---|---|---|
| `test_F3_rateia_antes_de_retirar_e_preserva_multiplicidade`, linha 125 | Data repetida, 500 min | Data única, 480 min |
| `test_F4_so_falta_e_so_abono_integral`, linha 135 | Oito dias de 440 min | Seis dias de 440 min |

### Oito defeitos a plantar

Testes em [test_parcial_nao_e_dia.py](folha/tests/test_parcial_nao_e_dia.py). Mordida ainda [nao verificado].

| Defeito | Teste | [nao verificado]
|---|---|
| Excluir somente antecipada | `test_parcial_atraso_8069:51` |
| Excluir somente atraso | `test_parcial_origem_8069:48` |
| Excluir todos os tipos parciais | `test_outros_descontos_iguais:76` |
| Exigir minutos positivos | `test_parcial_sem_minutos_e_sem_batidas:57` |
| Ignorar vigência, empresa ou guarda | `test_parcial_horizonte_empresa_guarda:82` |
| Eliminar falta verdadeira sobreposta | `test_parcial_com_falta_e_abono:66` |
| Reabrir o dia decidido | `test_parcial_cartao_livre:93` |
| Conservar a palavra Falta na Gestão | `test_parcial_gestao_campo:108` |

**AVISO AO RONALD:** pela sonda fornecida, a vigência alcança uma pessoa e um dia da rubrica 8792, com zero minuto de falta a retirar. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 17:37 · sessao 15c45dddc9c8 · - · - · origem=Ronald (tmux)

Inventário complementar de dependências encaminhado ao agente principal, com referências para rotinas do host, comandos encadeados, sondas, sombra, prova de casca, carimbos, logs, mídia, estáticos e mensageria.

Destaque: `app/logs` contém também dados funcionais da folha e provas de reversão. Sua separação exige preservar os arquivos existentes e os caminhos dos respectivos leitores (`bin/artefatos_de_estado.txt:29`, `app/folha/services/certificacao.py:22`, `app/ferias/management/commands/realinhar_concedidos_ferias.py:151`).

A quantidade total de dependentes individuais permanece [nao verificado]. O número 107 informado no anexo representa rotinas que citam a pasta viva, cuja relação integral não foi fornecida.

## 30/12 17:37 · sessao 0410a534c1ff · - · - · origem=Ronald (tmux)

**Obras abertas aposentáveis, após a pele entrar em funcionamento**

- DEPLOY-RESPAWN-SEM-PORTAO. O processo renasce do pacote já aprovado (app/docs/BACKLOG.md:2607).
- EXCECAO-DE-IMPORT-TARDIO-VIRA-INSTRUMENTO. Desaparece a janela entre disco novo e memória antiga (app/docs/BACKLOG.md:1860).
- IMPORT-TARDIO-PREMISSA-DO-TOPO. Desaparece a mesma mistura de versões (app/docs/BACKLOG.md:3027).
- INTEGRADOR-COMMIT-RECUSADO-SEGUE-AO-DEPLOY. Absorvida se a publicação exigir um commit certificado e eliminar o reload da cópia (app/docs/BACKLOG.md:808).

**Resíduos que exigem tratamento**

- RESIDUO-PREMIG-NO-BIND-MOUNT. Desaparece a exposição dos resíduos ignorados pelo Git, mas permanece a limpeza da fábrica (app/docs/BACKLOG.md:1861).
- GERAR-DIAGRAMA-ESCREVE-NA-ARVORE-VIVA. Precisa gerar na cópia de trabalho (app/docs/BACKLOG.md:1997).
- DEPLOY-PORTAO-RESTOS-V6 e DEPLOY-EXCLUSAO-ENVELOPE. Permanecem os requisitos de recusa, diagnóstico e proteção dos comandos em curso (app/docs/BACKLOG.md:2615-2616).

**Selo aposentável**

- `test_import_tardio_contra_o_ar.sh`. Compara o disco mutável com os módulos da versão carregada (bin/tests/test_import_tardio_contra_o_ar.sh:2-18,24-43).

**Selos cuja pergunta muda**

- `test_deploy_recusa_conflito.sh`. Conferir o pacote candidato e preservar a importação dos dois URLconfs (bin/tests/test_deploy_recusa_conflito.sh:11-17,25-61).
- `test_deploy_reload_gracioso.sh`. Conferir troca e drenagem, preservando o comando longo (bin/tests/test_deploy_reload_gracioso.sh:2-23).
- `test_deploy_portoes_antes_do_migrate.sh`. Preservar os portões antes da migration e substituir a prova de HUP pela de ativação (bin/tests/test_deploy_portoes_antes_do_migrate.sh:2-53).
- `test_placar_nao_afirma_fora_do_ar.sh`. Consultar o pacote ativo, pois o tronco pode estar adiante da produção (bin/tests/test_placar_nao_afirma_fora_do_ar.sh:12-17,57-80).
- `test_montagem_vem_do_arvore_do_push.sh` e `test_prepush_testa_o_commit.sh`. Conferir os estáticos da própria candidata e manter a prova do commit (bin/tests/test_montagem_vem_do_arvore_do_push.sh:4-13,54-57,101-111; bin/tests/test_prepush_testa_o_commit.sh:2-7,75-81).
- `test_orcamento_contexto.sh`. Preservar histórico somente após ativação provada (bin/tests/test_orcamento_contexto.sh:267-270).
- `test_vigia_logins_sem_sobreposicao.sh`. Manter exclusão na reversão automática (bin/tests/test_vigia_logins_sem_sobreposicao.sh:2-13).

Fora da pasta `bin/tests`, revisar `bin/selo_fora_do_git_em_prod.sh:5-39`, `bin/selo_reciclagem.sh:2-24` e `bin/contrato_deploy.sh:22-32,53-80`.

A aposentadoria efetiva depende da prova da pele. [nao verificado]

## 30/12 17:35 · sessao 5f852e702b73 · ESMERIL-V2 · leitura · origem=Code

RESUMO: achado | erros de programa 0 | proximo: AVISO | onde: app/ponto/services/fechamento.py:1367

**1. A CONTA**

| Competência | Ambos vazios | Resposta certa na sombra | Erro reproduzido | Só previsto_em vazio | Fonte |
|---|---:|---:|---:|---:|---|
| 10/2026 | 8 | 8 | 0 | 54 | x_2_prod.txt:4, x_3_sombra.txt:27 |
| 11/2026 | 9 | 9 | 0 | 6 | x_2_prod.txt:15, x_3_sombra.txt:52 |
| 12/2026 | 7 | 7 | 0 | 6 | x_2_prod.txt:27, x_3_sombra.txt:73 |
| 01/2027 | 5 | 5 | 0 | 1 | x_2_prod.txt:37, x_3_sombra.txt:90 |
| **Total** | **29** | **29** | **0** | **67** | Soma das linhas acima |

- Confirmada a conta da sessão. Os 29 fechamentos, de 11 pessoas distintas, reproduziram `_GradeSemCelula` na sombra. Os 12 controles responderam com números. (x_3_sombra.txt:16-90, anexado na mensagem.)
- A sombra de novembro diverge da produção em um carimbo: 5 contra 6 linhas com somente `previsto_em` vazio. (x_2_prod.txt:15, x_3_sombra.txt:28.)
- As 67 linhas são compatíveis com a invalidação da escala, que limpa somente o carimbo. O evento individual que causou cada invalidação é [nao verificado]. (app/escala/signals.py:138-151, app/ponto/services/fechamento.py:2135.)
- A sonda alcançou todos os vazios atuais do schema `juliani`, mais três controles por competência. Erros transitórios, corrigidos por recálculo posterior, escapam. Exceções absorvidas dentro de outras funções também escapam. (x_4_s.py:14-19,21-29,42-52.)
- O `except` não registra a causa. O recálculo seguinte sobrescreve os campos e renova `derivado_em`. Não há histórico específico dessa falha no mensal. (app/ponto/services/fechamento.py:1367-1379,1404-1453.)
- Erros históricos em produção: [nao verificado]. Os anexos foram conferidos pelo conteúdo fornecido na mensagem, pois os quatro arquivos não estavam presentes na cópia.

**2. O QUE CAI NO MESMO LUGAR**

Chamadas e operações que podem provocar exceções técnicas:

- Importação e chamada de `grade_do_fechamento`, incluindo consultas e leitura das células. (app/ponto/services/fechamento.py:1305-1306, app/folha/export.py:383-392.)
- `_g.get`, `d.get`, `all` e a filtragem dos dias. (app/ponto/services/fechamento.py:1308,1331-1333.)
- Importação e chamada de `por_dia_da_grade`, desempacotamento, `values()` e somas de abono e realizado. (app/ponto/services/fechamento.py:1339-1343.)
- Importação e chamada de `motivos_retencao_espelho`, conversão em lista. (app/ponto/services/fechamento.py:1345-1347.)
- Importação de `classificar_causa`, fora do `try` interno. (app/ponto/services/fechamento.py:1356.)
- `getattr(esc, ...)` e `classificar_causa` têm seu próprio `except`: apenas `causa_espelho=None`, silenciosamente, e os números continuam. (app/ponto/services/fechamento.py:1357-1361.)
- Soma do previsto, `len`, contagem dos dias incertos e `timezone.now()`. (app/ponto/services/fechamento.py:1362-1366.)

O `except` externo limpa os seis campos e prossegue. Motivos e causa anteriores podem sobreviver se a falha anteceder suas atribuições. (app/ponto/services/fechamento.py:1199-1216,1345-1379.)

Na escrita, o mensal pode ser persistido assim. Os mapas diários começam vazios, mas podem já estar preenchidos quando ocorre a falha. A lavratura diária recebe esses mapas. (app/ponto/services/fechamento.py:1113,1340,1404-1453,1482.)

**3. QUEM LÊ O None**

- **TXT:** mesmo com `propagar_falha=True`, o erro absorvido não chega à recusa de geração. As rubricas continuam vindo das horas apuradas. (app/folha/views.py:260-272, app/folha/export.py:473-528,900-930.)
- **Retenção:** o juiz consulta novamente as células. Dias passados sem célula, dentro do vínculo e sujeitos à auditoria, retêm. O `None` mensal sozinho não libera a pessoa. (app/folha/export.py:1166-1171,1420-1457,1540-1573.)
- **Prontidão:** ambos os tipos de vazio provocam leitura ao vivo. Pode recuperar o número, apresentar `cego/sem_escala` ou propagar uma nova exceção. (app/folha/export.py:1291-1349.)
- **Cartão:** previsto, abono e saldo nulos deixam sobreviver os valores anteriores do resumo. A mesma regra alcança PDF e espelho. (app/relatorios/cartao_pela_celula.py:112-116,196-208,376-405.)
- **Tela:** a causa nula pode aparecer como “Sem causa”. O tique da folha vem do juiz do TXT. (app/folha/retrato_folha.py:1372-1384, app/ponto/services/fechamento_lista.py:100-135.)
- **Outros:** a comparação pago/devido abandona o caso como `sem_devido`; a conferência da lavratura pula campos mensais nulos. (app/pautas/management/commands/pauta_pago_x_devido_exportada.py:128-135, app/folha/porta_export.py:519-535.)

Portanto, há perda de fiscalização por falta de resposta. Pessoa indevidamente liberada no TXT por esse erro: [nao verificado].

**4. CONTRATO DE CONSERTO**

Recomendação pelo aval: somente deixar rastro, pois foram reproduzidos zero erros de programa. (x_1_aval.txt:15.)

Reaproveitar `registrar_engolido`, que contabiliza a falha e registra contexto, causa e traceback no log. (app/core/observ.py:60-83, app/config/settings/saas.py:161-181.)

Trecho literal proposto, com importação no topo de `app/ponto/services/fechamento.py` e substituições em :1360 e :1367:

```python
from core.observ import registrar_engolido

# Except interno
except Exception as exc:
    registrar_engolido(__name__, 'causa_espelho', exc,
                       colaborador_id=colab.pk, competencia=f'{mes:02d}/{ano}')
    fechamento.causa_espelho = None

# Except externo
except Exception as exc:
    if not isinstance(exc, _GradeSemCelula):
        registrar_engolido(__name__, 'previsto_da_grade', exc,
                           colaborador_id=colab.pk, competencia=f'{mes:02d}/{ano}')
    fechamento.minutos_previstos = None
    fechamento.dias_previstos = None
    fechamento.dias_incertos = None
    fechamento.minutos_abonados = None
    fechamento.minutos_realizados = None
    fechamento.previsto_em = None
```

- **RED:** na fixture com célula e jornada, forçar `ValueError` em `grade_do_fechamento`. Exigir os seis `None`, um incremento no contador da operação e log com pessoa, competência e motivo. Repetir para `classificar_causa`, preservando os números. Controle sem célula exige zero incrementos. (app/ponto/tests/test_o48_sem_celula_nao_e_zero.py:90-145, app/core/tests/test_engolir_loud.py:31-37.)
- Três defeitos a plantar: retirar o registro externo, registrar `_GradeSemCelula` como erro, retirar o registro interno.
- Teto proposto para futura construção: 15 linhas de produto e 70 de teste, uma volta. Estimativa [nao verificado]. [nao verificado]
- Rito de mão única: novo aval, copia, RED certo, mutantes, GREEN, volta intermediária, verificador Codex, suite inteira e opus final antes do pouso. (CLAUDE.md:162-177,330-337, .claude/skills/cura-e-selos/SKILL.md:16, .claude/skills/suite-e-pistas/SKILL.md:21-22.)
- Para ir além: medir pessoas com falha técnica real, impacto por competência e campo, e obter autorização específica para mudar o comportamento. (x_1_aval.txt:15, app/docs/CORTES.md:3694.)

**5. JUIZ EM OBRA**

- A O280 tem mudanças futuras em `recalcular_fechamento_mes` provenientes da DIA-DA-BATIDA-JUIZ-UNICO. Sobreposição com o bloco do `except` é [nao verificado]. (app/docs/BACKLOG.md:1784,1950.)
- PREVISTO-ZERADO-SEM-GUARDA já pousou e trata os invalidadores. (app/docs/BACKLOG.md:1554.)
- O contrato de observabilidade cabe no ESMERIL-V2, mediante nova autorização de construção. (app/docs/BACKLOG.md:1966, app/docs/CORTES.md:3694.)

PERGUNTAS DE LEI: 0

## 30/12 17:31 · sessao 52e7a6915d7d · ESPERA-O-ATESTADO · construtor · origem=Code

RESUMO: verde | proximo: Code confirmar RED, mutantes e suíte, seguido de Opus final | onde: app/chamados/services/tarefa_do_dia.py:814

Diff entregue na cópia, sem commit. AST dos nove arquivos e `git diff --check` passaram. Execução dos testes e mutantes [nao verificado]. [nao verificado]

### A-1 a A-6

- **A-1.** Dono colaborador no último degrau, com prazo vigente, inclusive no vencimento. Usa `_hoje(self.agora)`. `app/chamados/services/tarefa_do_dia.py:814`
- **A-2.** Prazo transportado até a foto em ISO, com leitura opcional. `app/chamados/services/tarefa_do_dia.py:1249`, `app/folha/portas_retencao.py:154`, `app/folha/retrato_folha.py:1479`
- **A-3.** Frase única **Espera o documento até DD/MM**, publicada na linha, gaveta e consulta individual. `app/folha/portas_retencao.py:480`, `app/folha/retrato_folha.py:643`, `app/folha/retrato_folha.py:1245`, `app/folha/fora_da_folha.py:361`
- **A-4.** Precedências, retenção e exclusão de Cobrar todos preservadas. `app/chamados/services/tarefa_do_dia.py:241`, `:309`, `:339`, `:805`, `app/chamados/views_cobrar.py:176`
- **A-5.** L10 e C10 renomeados para documento sem prazo, com as expectativas originais. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:95`, `:156`
- **A-6.** Variante de absorção preservada. Limitação do botão de anexar registrada conforme o aval, tela nativa [nao verificado]. `app/chamados/services/tarefa_do_dia.py:204`, `app/api/views.py:1046`

### Teto contra a BASE

| Produto | Linhas adicionadas |
|---|---:|
| `tarefa_do_dia.py` | 11 |
| `portas_retencao.py` | 11 |
| `fora_da_folha.py` | 4 |
| `retrato_folha.py` | 16 |
| **Total** | **42/60** |

| Testes | Linhas adicionadas | [nao verificado]
|---|---:|
| `test_e2_tarefa_do_dia.py` | 42 |
| `test_e3_degrau_dono_e_porta.py` | 2 |
| `test_e5b_cobrar_massa.py` | 27 |
| `test_dono_cadastral_do_dia.py` | 32 |
| `test_retrato_porta_pelo_motivo.py` | 27 |
| **Total** | **130/130** |

Contagem de adições por `git diff --numstat HEAD`.

### RED-CERTO

Motivos do RED identificados pela leitura da BASE.

| Teste | Falha esperada na BASE | [nao verificado]
|---|---|
| `test_RED_espera_documento_so_no_degrau_final` | Prazo vigente ainda devolve `nada`. `app/chamados/tests/test_e2_tarefa_do_dia.py:1113` |
| `test_RED_atestado_respondido_espera_documento_na_folha` | A publicação do dia retido tem fio `nada`. `app/folha/tests/test_dono_cadastral_do_dia.py:147` |
| `test_RED_prazo_publicado_na_foto_unica_e_mista` | O prazo ISO está ausente da ação publicada. `app/folha/tests/test_retrato_porta_pelo_motivo.py:423` |
| `test_RED_espera_documento_fica_fora_de_cobrar_todos` | O juiz ainda devolve `nada` para o dia. `app/chamados/tests/test_e5b_cobrar_massa.py:73` |

RED executado e confirmação do motivo [nao verificado].

### Oito defeitos para plantar

| Nº | Troca literal proposta | Teste que deve pegar | [nao verificado]
|---|---|---|
| 1 | Mover o bloco `prazo = next(...)` até `return dict(...)` para antes da consulta ao Resolver, com `tarefa = tarefas[dia]`. `tarefa_do_dia.py:814` | `test_RED_espera_documento_so_no_degrau_final` |
| 2 | Mover o mesmo bloco para antes da consulta `acao_dp_da_retencao`. `tarefa_do_dia.py:811` | Mesmo teste | [nao verificado]
| 3 | Trocar o retorno do dono existente por `return dict(tarefa, fio='colab', rota='porta_app')` quando houver prazo nas instâncias. `tarefa_do_dia.py:806` | Mesmo teste | [nao verificado]
| 4 | Trocar a condição da promoção por `if tarefa['fio'] == 'nada' and (prazo is None or prazo >= _hoje(self.agora)):`. `tarefa_do_dia.py:816` | Mesmo teste | [nao verificado]
| 5 | Trocar `prazo >= _hoje(self.agora)` por `True`. `tarefa_do_dia.py:816` | Mesmo teste | [nao verificado]
| 6 | Trocar `>=` por `>` na comparação do prazo, ou substituir `self.agora` por `timezone.now()`. `tarefa_do_dia.py:816` | Mesmo teste | [nao verificado]
| 7 | Trocar `if porta.get('prazo_documento'):` por `if False:` na publicação, ou `if esperas:` por `if esperas and len(por_dono) > 1:`. `portas_retencao.py:154`, `retrato_folha.py:649` | `test_RED_prazo_publicado_na_foto_unica_e_mista` |
| 8 | Trocar `if verbo == 'cobrar'` por `if verbo == 'cobrar' or qs.filter(pk=cid, ausencias_geradas__status='aguardando_documento').exists()`. `app/chamados/views_cobrar.py:176` | `test_RED_espera_documento_fica_fora_de_cobrar_todos` |

### Contadores

Efeito previsto pelo dado raspado fornecido, condicionado ao universo de cada leitor.

- Folha — `dias_por_fio.nada` −6, `dias_por_fio.colab` +6 e `dias_sem_porta` −6. `app/folha/fora_da_folha.py:280`
- Barra, PDF e Raio-X — redistribuição de responsáveis por pessoa. `app/folha/retrato_folha.py:688`, `:970`
- Vigia — aumento de `fio_vivo` e `alcance_porta_app`, com redução dos respectivos baldes sem porta. `app/chamados/services/vigia_fio.py:407`, `:652`
- Furo sem canal — redução de `total`, aumento de `com_porta_app`. `app/chamados/services/furo_sem_canal.py:110`
- Retido calado — possível redução de `calados` ou `roteados` após nova lavra. `app/folha/vigia_retido_calado.py:78`
- Pauta dos discordantes e C11 — exclusão dos dias que ganharem fio dentro dos respectivos universos. `app/ponto/services/pautas_dos_discordantes.py:95`, `app/escala/services/cadastro_realidade.py:558`

Dos sete dias sem responsável enumerados no anexo, seis devem migrar e um permanecer. Confirmação em produção [nao verificado].

**LEI-AKITA:** origem=app/chamados/services/tarefa_do_dia.py:814, testemunha=prazo_documento (app/ponto/models.py:792), RED=test_RED_espera_documento_so_no_degrau_final, quem-mais-le=Folha, foto e vigias do fio, juizes novos=0, padrao=Single Source of Truth.

PERGUNTAS DE LEI: 0.

## 30/12 17:30 · sessao 09c738635566 · HAIKU-OPERADOR-FAZ · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: liberar a peça e registrar as contraprovas | onde: app/core/views_ia.py:945

**Os dois bloqueios anteriores fecharam.** A confirmação identificada é recusada pelo processo antigo e o consumo concorrente ganhou prova com duas conexões. `app/core/views_ia.py:891,958`, `app/core/tests/test_ia_botoes_da_proposta.py:167`.

### 1. Convivência e concorrência

| Situação | Resposta | Gravação |
|---|---|---|
| Página nova, processo antigo | HTTP 400, proposta vencida na tela | Nenhuma ação |
| Página antiga, processo novo, proposta legada | `proposta_vencida` ao digitar sim | Nenhuma ação |
| Página antiga, processo novo, proposta identificada | Confirmação digitada funciona | Uma ação, se autorizada |
| Dois Confirmar simultâneos | `escrita_aplicada` e `proposta_vencida` | Uma troca, um `ia_sim`, um `ia_trocou_escala` |

Fontes — `app/templates/core/_copiloto.html:176,186`, `app/core/views_ia.py:891,951,960`, `app/core/tests/test_ia_botoes_da_proposta.py:187`.

### 2. O campo `confirmacao`

Não identifiquei ampliação de permissão. O campo reutiliza o despachante anterior e exige a identidade da proposta da sessão. `app/core/views_ia.py:945,954,960`.

- Sem `proposta` e sem `pergunta`, devolve 400.
- Identidade alheia ou vencida devolve `proposta_vencida`, preservando a proposta válida existente.
- Confirmar sem `respondeu=1` consome a proposta, registra `ia_sim` e devolve `proposta_nao_mostrada`, sem executar a ação.
- Cancelar dispensa `respondeu`, consome a proposta e encerra o intake.
- Com os dois campos presentes, `confirmacao` válida prevalece sobre `pergunta`. A página produz somente um deles.

`app/core/views_ia.py:263,945,954,961,980`, `app/templates/core/_copiloto.html:176`.

### 3. Tratamento dos erros

- **400 no clique:** mostra “Essa proposta não vale mais. Peça de novo.” e reabilita o envio. Há cobertura no navegador. `app/templates/core/_copiloto.html:186`, `app/core/tests/test_smoke_operador_botoes.py:52`.
- **400 na digitação:** conserva a mensagem genérica com `http 400`.
- **403:** conserva a mensagem genérica com `http 403`.
- **Queda de rede:** mostra o erro de comunicação e reabilita o envio. Se a resposta se perdeu após a gravação, o resultado do ato fica [nao verificado].

`app/templates/core/_copiloto.html:187,191,192`.

### 4. Travas

A sessão usa o backend de banco do Django. O modelo nomeado `Session` trava pela mesma `session_key`, confere o conteúdo persistido e registra o consumo dentro do bloco atômico. `app/config/settings/base.py:144`, `app/core/views_ia.py:257`.

A trava é liberada antes do escritor da ação. A ordem Colaborador → Disputa → Chamado → Pergunta permanece preservada. `app/core/views_ia.py:267,964`, `app/chamados/models.py:3264`.

### 5. Fila de contraprovas

O anexo informa 32 e 198 testes verdes e 23 defeitos derrubados pelo teste esperado. `x_4_prova.txt:1` — execução independente [nao verificado]. [nao verificado]

Restam três lacunas de cobertura, sem defeito correspondente demonstrado na versão atual.

1. **Protocolo incompleto.** Retirar a exigência da presença de `proposta` na leitura de `confirmacao` escaparia dos casos novos apresentados. Cobrir também os dois campos juntos e `respondeu` ausente. `app/core/views_ia.py:945`.
2. **Separação dos erros HTTP.** Retirar `&&acao` ou ampliar o tratamento para qualquer erro HTTP escaparia da sonda atual. `app/templates/core/_copiloto.html:186`, `app/core/tests/test_smoke_operador_botoes.py:46`.
3. **Confirmar concorrendo com Cancelar.** A prova concorrente exercita dois Confirmar. Vale provar também que Cancelar participa da mesma exclusão mútua. `app/core/tests/test_ia_botoes_da_proposta.py:181`.

### 6. Escopo e teto

| | Linhas acrescentadas | Teto | Saldo |
|---|---:|---:|---:|
| Produto | 115 | 115 | 0 |
| Testes | 266 | 270 | 4 | [nao verificado]

Contagem pelo diff integral fornecido. Escopo limitado aos seis arquivos de teste e produto do chat mais o arquivo de teste de intake. A cura da ausência ficou fora da peça, conforme `x_5_aval.txt:1`. [nao verificado]

Os anexos estavam no texto recebido. A comparação direta com o commit `6829204f66` ficou [nao verificado], pois a cópia não contém histórico Git.

PERGUNTAS DE LEI: 0

## 30/12 17:30 · sessao 555a2c43db81 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | constroi nao | minutos ganhos 12,87 | cabe nao | proximo: recuperar as bases dos vermelhos e refazer a conta | onde: x_1_aval.txt:7-13

A escolha por dependências alcançaria 23min58s. Entretanto, oito selos ainda carecem da prova histórica da letra g. Mantendo-os obrigatórios, o ganho máximo medido cai para 12min52s. A autorização para construir depende dessa conta. (x_3_tempos.txt:152; x_1_aval.txt:7,13)

## 1. O caminho do pouso [nao verificado]

- A porta da bateria é `bin/suite_impacto_host.sh <cópia>`. Ela percorre `bin/tests/test_*.sh` da candidata, serialmente. (bin/suite_impacto_host.sh:16-28,305,456-463)
- `bin/volta_intermediaria.sh --somente-host <cópia>` chama essa porta e propaga seu resultado. A chamada também ocorre na volta com motivo `pre-opus` ou `pouso`. (bin/volta_intermediaria.sh:16-34,74-83)
- Na volta do meio, `bin/suite.sh --volta <base>` chama `vizinhos_da_volta.py`, que passa `host=True` e a base ao seletor. Ele decide se roda a bateria inteira ou a dispensa inteira. (bin/suite.sh:271-275; bin/vizinhos_da_volta.py:27-33; bin/suite_impacto.py:199-215,290-307)
- Somente na volta do meio o censo recebe `--volta-intermediaria` e pode aproveitar a prova dos mutantes. (bin/suite_impacto_host.sh:49-54)
- O lançador c58 espera `host/r.rc`, exige o SHA do topo, rc=0, os 168 mutantes do censo e pelo menos 140 selos verdes. Depois lê a certificação da suíte e abre os merges. (x_5_lancador_do_pouso.sh:20-24,47,81-89)
- A chamada que produziu aquele `host/r.rc` está fora do lançador anexado. Seu comando literal de largada é [nao verificado].
- Há outro leitor importante. `host_integral` exige o número exato de selos da árvore e o usa para certificar a prova anterior do censo. (bin/tests/test_censo_antes_da_vaga.sh:252-267,325-331)

| Local da cobrança | Avaliação |
|---|---|
| `bin/commit_msg.sh` | **Recomendado.** Recebe a árvore efetiva do índice e já julga o merge pela revisão aprovada. Pode recusar antes do commit. (21-28,36-53) |
| `bin/disjuntor.py` | Recebe a árvore, mas é o juiz do B3 e da aprovação de alterações guardadas. (2472-2505) |
| `bin/pista_certifica.sh` | Certifica as três provas da suíte Django da pista. O contrato atual limita seu julgamento a essas provas. (2-13,25-31) |
| `bin/pre-push.sh` | O push ocorre depois do merge e pode ter o arsenal dispensado pela régua. (5,15-19,69-72) |

A cobrança no `commit_msg.sh` deve ocorrer no merge de pouso da main, usando o juiz extraído do HEAD aprovado. O recibo deve vincular o topo certificado do comboio e a sequência exata das árvores dos elos. (bin/commit_msg.sh:41-48; app/docs/PISTA.md:32-44; x_5_lancador_do_pouso.sh:34-41)

Os três primeiros candidatos e o pre-push estão na lista pétrea. Nesta fatia nova, a construção deles é do Codex, com mão única, opus final e APROVA-DIFF. (bin/codex_pergunta.sh:345; CLAUDE.md:344-357; x_1_aval.txt:19)

## 2. Os 81 selos

Em cada linha, **S** é o próprio selo, incluindo seu caminho `bin/tests/`. Na coluna execução, os nomes abreviados pertencem a `bin/`. Dublês são arquivos e processos criados pelo próprio teste. Oito candidatos foram mantidos no grupo obrigatório pela ausência da prova g. [nao verificado]

**Selo e referência | Caminhos lidos | Código de bin/ executado | Mundo vivo | Entra | Motivo**

bin/tests/test_acorda.sh:68,119,723-794 | S, bin/{acorda.py,rc_sem_colher.py,pausar.sh,suite.sh,codex_vagas.conf,codex_pergunta.sh,codex_health.sh,codex_admissao.py,mao_unica.py,hook_stop_fila1.py,disjuntor.py,orcamento_contexto.py}, app/core/juizes.py | mesmos scripts, wrapper parcial | não, processos próprios | sim | dependências delimitadas (bin/mao_unica.py:37,257).
bin/tests/test_apagar_residuo_tudo_ou_nada.sh:53-56 | S, bin/esteira_classes.py, app/core/esteira_vigia.py, .git | esteira_classes.py | sim, HEAD real | não | mensagem do HEAD.
bin/tests/test_avais_na_mesa.sh:43,73-89 | S, app/docs/{PENDENTES_RONALD.json,AVAIS.md} | — | sim, avais atuais | não | estado vivo.
bin/tests/test_bloco_repoe_a_lavra.sh:18-33 | S, bin/sombra.sh | — | não | sim | leitura textual.
bin/tests/test_claude_md_regras_preservadas.sh:43-47,131-145 | S, CLAUDE.md, .claude/skills/, app/docs/{LAPIDES.md,PISTA.md}, bin/tests/{claude_md_regras.ref,claude_md_linhas.ref,pista_blocos.ref} | — | não | não | falta prova g (x_6_vermelhos.md:85-90).
bin/tests/test_codex_estado.sh:49,55,94-100 | S, bin/{gerar_codex_estado.py,codex_limite_estado.py,raspar_publico.py,nome_no_texto.py,relato.sh,codex_estado.sh}, logs/codex/ | gerador, limite e raspadores | sim, chamadas.log | não | gerador lê raiz real (bin/gerar_codex_estado.py:167-176).
bin/tests/test_codex_estado_evento.sh:18-46,60-108 | S, bin/{codex_estado.sh,gerar_codex_estado.py,codex_limite_estado.py,raspar_publico.py,nome_no_texto.py,relato.sh,relato_nomes.sh,recursos.sh,hasner-codex-estado.service,hasner-codex-estado.path} | estado, gerador, raspadores, recursos | sim, data e systemd | não | ambiente atual.
bin/tests/test_codex_limite.sh:13,21,53,68-80 | S, bin/{codex_pergunta.sh,recursos.sh,raspar_publico.py,nome_no_texto.py,codex_limite_estado.py,gerar_estado.py}, .git | wrapper, recursos, raspadores, limite | sim | não | HEAD real.
bin/tests/test_codex_n_vagas.sh:136-168,249,330-348,667-676 | S, bin/{codex_pergunta.sh,disjuntor.py,codex_admissao.py,pausar.sh,codex_health.sh,codex_vagas_estado.py} | mesmos, disjuntor parcial | não, dublês | não | falta prova g (x_6_vermelhos.md:106-116).
bin/tests/test_codex_papel_estado.sh:9-28,39-46 | S, bin/{codex_limite_estado.py,gerar_codex_estado.py,gerar_estado.py} | limite e gerador Codex | não | sim | sessão e data fixas.
bin/tests/test_codex_pergunta.sh:22-25,94-140,999,1336-1341 | S, bin/{codex_pergunta.sh,codex_admissao.py,recursos.sh,acorda.py,mao_unica.py,tests/test_codex_pergunta_mutantes.sh,tests/prova_codex_pergunta_real.sh} | wrapper, admissão, recursos, acorda, mão única e prova em cópia | não, dublês | não | falta prova g (x_6_vermelhos.md:122-130).
bin/tests/test_codex_pergunta_mutantes.sh:5 | S, caminhos da linha codex_pergunta | mesmos, mais test_codex_pergunta.sh | não | sim | executa o modo mutantes (bin/tests/test_codex_pergunta.sh:1732-1765).
bin/tests/test_codex_sonda.sh:27-37,73-88,312-315 | S, bin/{codex_pergunta.sh,recursos.sh,raspar_publico.py,nome_no_texto.py,tests/prova_codex_pergunta_real.sh} | mesmos | possível prova real | não | opção de ambiente não fixada.
bin/tests/test_colher_rc.sh:23-29,52-68,94-163 | S, bin/{colher_rc.py,acorda.py,rc_sem_colher.py,mao_unica.py,codex_admissao.py,hook_stop_fila1.py,codex_pergunta.sh,codex_health.sh} | mesmos, wrapper parcial | não | sim | raiz sintética.
bin/tests/test_copias_por_obra.sh:12,87-95,158 | S, .claude/skills/raias-e-pouso/SKILL.md | — | não | sim | regra textual.
bin/tests/test_crons_na_documentacao.sh:8-22 | S, bin/{trava.sh,sombra.sh,sombra_db.sh,simular_folha.sh} | — | não | sim | procura referências e horários.
bin/tests/test_crons_sh_nao_passa_o_crontab_do_host.sh:18-52,57-126 | S, bin/crons.sh | crons.sh | não, crontab/Docker simulados | sim | fixture.
bin/tests/test_deploy_portoes_antes_do_migrate.sh:58,65-114 | S, bin/deploy.sh | deploy.sh | não, Docker e demais portas simulados | sim | fixture.
bin/tests/test_deploy_reload_gracioso.sh:26,33-42,85-95 | S, bin/deploy.sh | deploy.sh | não | sim | Docker simulado.
bin/tests/test_disjuntor_agentes_em_fluxo.sh:24-28,76-157 | S, bin/{disjuntor.py,orcamento_contexto.py,hook_stop_fila1.py} | mesmos | não, transcripts sintéticos | sim | fixture.
bin/tests/test_ensaio_de_dinheiro_sincroniza_lavra.sh:10-25 | S, bin/sombra.sh | — | não | sim | leitura textual.
bin/tests/test_fabricante_backlog.sh:13-21,35,53-54 | S, app/docs/{BACKLOG.md,CORTES.json}, bin/fabricante_alvo.py | fabricante_alvo.py | sim | não | fila atual.
bin/tests/test_fabricante_le_a_ordem.sh:20-33,58-62 | S, app/docs/{BACKLOG.md,CORTES.json}, bin/fabricante_alvo.py | fabricante_alvo.py | sim | não | fila atual.
bin/tests/test_fonte_unica_antes_do_uso.sh:22-26,54,74 | S, bin/*.sh, bin/molde_fatia/*.sh | — | não | sim | varredura delimitada a bin/.
bin/tests/test_git_b3_direto.sh:28-41,175-180 | S, bin/*.py | disjuntor.py | não, Git sintético | sim | varredura de bin/.
bin/tests/test_grep_q_sem_sigpipe.sh:19-26 | S, bin/*.sh, bin/tests/*.sh | — | não | sim | varredura de bin/.
bin/tests/test_hook_esperando_com_prova.sh:25-27,53-61,160,199-228 | S, bin/{hook_stop_fila1.py,disjuntor.py,handoff_sessao.sh,orcamento_contexto.py,relato_afirma_com_prova.py,codex_limite_estado.py,disco_estado.py,tests/_saida_do_stop.sh} | mesmos | sim, PID1 e ps | não | dependência do ambiente.
bin/tests/test_hook_estado_e_a_coluna.sh:26-36,80 | S, bin/hook_stop_fila1.py, app/docs/BACKLOG.md | hook_stop_fila1.py | sim | não | BACKLOG real.
bin/tests/test_hook_le_o_marcador.sh:31-54 | S, bin/{hook_stop_fila1.py,disjuntor.py,orcamento_contexto.py,relato_afirma_com_prova.py,tests/_saida_do_stop.sh,tests/afirma_sem_prova_base.txt} | quatro módulos e helper | não | sim | raiz sintética.
bin/tests/test_hook_nao_cobra_congelado.sh:67,117,178 | S, caminhos da linha anterior, app/docs/BACKLOG.md | hook e auxiliares | sim | não | BACKLOG real.
bin/tests/test_hook_nao_escreve_parei.sh:11-14 | S, bin/hook_stop_fila1.py | — | não | sim | leitura textual.
bin/tests/test_hook_nao_para_por_processo.sh:21-50,76 | S, caminhos de hook_le_o_marcador | mesmos | não, ps simulado | sim | raiz sintética.
bin/tests/test_hook_parei_casa_id_inteiro.sh:33-52 | S, bin/{hook_stop_fila1.py,disjuntor.py} | ambos | não | sim | BACKLOG/RELATO sintéticos.
bin/tests/test_hook_parei_com_andavel.sh:17-36 | S, bin/{hook_stop_fila1.py,disjuntor.py} | ambos | não | sim | fixture.
bin/tests/test_hook_parei_so_lei.sh:23-44,54-74 | S, caminhos de hook_le_o_marcador | mesmos | não | sim | fixture.
bin/tests/test_hook_parei_trava_o_item_em_curso.sh:31-48 | S, bin/{hook_stop_fila1.py,disjuntor.py} | ambos | não | sim | fixture.
bin/tests/test_hook_stop_borda.sh:41-49,169-174,352-360,615-616 | S, bin/ | hook, disjuntor, orcamento_contexto, relato_afirma_com_prova, backlog_estado, handoff_sessao, disco_estado, gerar_avais | não | sim | cópia de bin/ e dados sintéticos.
bin/tests/test_hook_stop_saida_valida.sh:14-34,46-53 | S, bin/{hook_stop_fila1.py,disjuntor.py,orcamento_contexto.py,relato_afirma_com_prova.py,tests/afirma_sem_prova_base.txt} | quatro módulos | não | sim | fixture.
bin/tests/test_hora_da_secao_nao_e_futura.sh:17,34-54,118,174 | S, app/docs/RELATO.md, .git | — | sim, relógio e Git blame | não | data real.
bin/tests/test_instrumento_so_com_efeito.sh:11,24-39 | S, .claude/skills/raias-e-pouso/SKILL.md | — | não | sim | texto.
bin/tests/test_interrompidas_estado.sh:22-35,91-93 | S, bin/{interrompidas_estado.py,gerar_estado.py}, app/docs/BACKLOG.md | interrompidas_estado.py | sim, fila e data | não | estado atual.
bin/tests/test_inventario_gerador.sh:6-9 | S, bin/{gerar_inventario.py,placar_grade.py,nome_no_texto.py,relato.sh,tests/test_grade_fonte_em_dados.py,tests/test_grade_publicada.py,tests/test_leis_indice.sh}, app/docs/, app/{folha,ponto}/tests/, app/folha/export.py | gerador, testes, placar, raspador | sim, BACKLOG/RELATO reais | não | demais caminhos [nao verificado] (bin/gerar_inventario.py:378-395).
bin/tests/test_leis_indice.sh:18-35,68-85 | S, app/docs/{CORTES.json,LEIS.md} | — | não | não | falta prova g (x_6_vermelhos.md:459-466).
bin/tests/test_medicao_de_cron_nao_expira.sh:35-75 | S, bin/crons_duracao.py, app/config/{crons.py,orcamento_cron.py,crons_duracao.json} | crons_duracao.py | não, data e crontab simulados | sim | fixture.
bin/tests/test_nome_numa_varredura.sh:5-11,26-42 | S, bin/nome_no_texto.py | nome_no_texto.py | não | sim | textos sintéticos.
bin/tests/test_orcamento_contexto.sh:24-42,73-76,112-115,816 | S, bin/ | hook, _saida_do_stop, orcamento_contexto, marco_de_clear, disjuntor, relato_afirma_com_prova | não | sim | copia bin/ e simula registros.
bin/tests/test_painel_e_do_code.sh:8-26 | S, bin/gerar_estado.py | importar gerar_estado.py | não, tmux simulado | sim | constante do alvo.
bin/tests/test_parei_estaciona_so_a_obra.sh:18-38,160-180,216-306,438-446 | S, bin/ | hook, disjuntor, rc_sem_colher, admissão, acorda, mão única, disco_estado, orçamento, relato_afirma | não | sim | AST e processos próprios.
bin/tests/test_pista_admissao.sh:145-180,724,847,1048,1087-1088 | S, bin/{pista.sh,pista_roda.sh,pista_retorno.sh,suite.sh} | pista, roda e retorno | não, processos próprios | não | falta prova g (x_6_vermelhos.md:524-529).
bin/tests/test_pista_certifica.sh:15-30,58-69 | S, bin/{pista_certifica.sh,recursos.sh,regua.sh,suite.sh} | certificador e recursos | não, Docker e recibo simulados | sim | entradas delimitadas.
bin/tests/test_placar_grade.sh:6-21 | S, bin/{tests/test_grade_fonte_em_dados.py,placar_grade.py,relato.sh,raspar_publico.py}, app/docs/GRADE-MESTRA.{json,md} | teste, placar, trechos de relato | não | sim | grade versionada.
bin/tests/test_pos_push_fecha_o_topo.sh:14-48 | S, bin/{pos_push.sh,push.sh,pre-push.sh} | — | não | sim | leitura textual.
bin/tests/test_prepush_veredito_e_o_rc.sh:24-69 | S, bin/pre-push.sh | — | não, processos simulados | sim | contrato de retorno.
bin/tests/test_prompt_virou_item.sh:17-18,60-61,124 | S, app/docs/{PROMPTS.md,BACKLOG.md}, bin/{gerar_backlog.py,hook_stop_fila1.py} | ambos | sim | não | fila real.
bin/tests/test_raia_declarada_no_estado.sh:17-41,46-77 | S, CLAUDE.md, bin/ | raias_estado.py | não, worktree fictícia | sim | varredura de bin/.
bin/tests/test_raias_viva.sh:19-23,57-84 | S, app/docs/BACKLOG.md, bin/{rc_sem_colher.py,hook_stop_fila1.py,codex_admissao.py,acorda.py,mao_unica.py} | mesmos | sim, HEAD e BACKLOG | não | estado real.
bin/tests/test_rc_sem_colher.sh:96-105,810-820,1169,1599-1608 | S, bin/{rc_sem_colher.py,hook_stop_fila1.py,codex_admissao.py,disjuntor.py,acorda.py,mao_unica.py,orcamento_contexto.py} | mesmos | não, processos da fixture | sim | raiz temporária (bin/rc_sem_colher.py:465-484).
bin/tests/test_rc_sem_colher_trava_vencida.sh:40-70,83-100,124-146 | S, bin/{rc_sem_colher.py,hook_stop_fila1.py,codex_admissao.py,disjuntor.py,acorda.py,mao_unica.py,orcamento_contexto.py,relato_afirma_com_prova.py,codex_limite_estado.py} | mesmos | não | sim | processo próprio.
bin/tests/test_regua_tickets_padrao_de_fatia.sh:16-31 | S, bin/regua_tickets.sh | regua_tickets.sh | não, Git e TICKETS sintéticos | sim | fixture.
bin/tests/test_relato_afirma_com_prova.sh:20-45,54-63 | S, bin/{relato_afirma_com_prova.py,relato.sh,tests/afirma_sem_prova_base.txt} | relato_afirma_com_prova.py | não | sim | textos sintéticos.
bin/tests/test_relato_prova_no_stop.sh:15-41 | S, bin/{hook_stop_fila1.py,relato_afirma_com_prova.py,relato_prova_no_commit.sh,tests/afirma_sem_prova_base.txt,disjuntor.py,orcamento_contexto.py} | mesmos | fixture | não | fechamento transitivo [nao verificado].
bin/tests/test_relato_publica_claude_md.sh:7-29 | S, bin/{relato.sh,raspar_publico.py} | — | não | sim | texto e existência.
bin/tests/test_rito.sh:20-50,90-106,184-214 | S, bin/{rito.py,colher_rc.py,rc_sem_colher.py,disjuntor.py,acorda.py,mao_unica.py,codex_admissao.py,hook_stop_fila1.py} | mesmos | não | sim | Git e logs sintéticos.
bin/tests/test_selo_proporcao.sh:188-190 | S, bin/selo_proporcao.sh, .git | selo_proporcao.sh | sim, HEAD~1 | não | histórico real.
bin/tests/test_sombra_bloco_falhou_rc.sh:5-16,25-49,60-85 | S, bin/sombra.sh | funções extraídas de sombra.sh | não | sim | fixture.
bin/tests/test_sombra_guarda_num_sitio.sh:21-29 | S, bin/sombra.sh | — | não | sim | leitura textual.
bin/tests/test_sombra_texto_todo.sh:3-16,18-57 | S, bin/sombra_regras_pessoais.py | mesmo | não | sim | textos sintéticos.
bin/tests/test_sondas_rollback.sh:8-13,41-72 | S, bin/{sondas_rollback.py,sondas.sh} | — | não | sim | AST/texto.
bin/tests/test_suite_impacto.sh:4 | S, bin/{tests/test_suite_impacto.py,suite_impacto*,volta_intermediaria.sh,vizinhos_da_volta.py,suite.sh,gerar_estado.py}, app/ | testes e instrumentos citados | fixtures | não | fechamento dos imports [nao verificado] (bin/tests/test_suite_impacto.py:110-119,428-434,1283-1300).
bin/tests/test_suite_motivo.sh:19-38,52-75,225-245 | S, bin/{suite.sh,recursos.sh} | ambos | não | não | falta prova g (x_6_vermelhos.md:715-722).
bin/tests/test_suite_pista_c16.sh:17-33,64-75,286-324 | S, bin/{suite.sh,pista_certifica.sh} | ambos | não, Git real só no RED opcional | sim | execução padrão por fixture.
bin/tests/test_suite_pouso_na_pista.sh:61-79,126-150,184-217,1003-1114 | S, bin/{suite.sh,pista_certifica.sh} | ambos | não | não | falta prova g (x_6_vermelhos.md:728-733).
bin/tests/test_suite_rota_pista.sh:37-50,158-172,459-462 | S, bin/{suite.sh,pista_certifica.sh,arvore_do_push.sh} | os três | não | sim | SSH, Git e Docker simulados.
bin/tests/test_suite_sh.sh:20-22,64-96,145-173 | S, CLAUDE.md, .claude/skills/, bin/{suite.sh,recursos.sh} | suite.sh e recursos.sh | não | sim | comando canônico.
bin/tests/test_suite_uma_vez_por_arvore.sh:22-58,63-78,230-233 | S, bin/{arvore_hash.sh,pre-push.sh,regua.sh} | arvore_hash.sh | não | sim | histórico sintético.
bin/tests/test_teto_construtores_fonte_unica.sh:11-15 | S, bin/{codex_admissao.py,codex_vagas.conf}, CLAUDE.md, .claude/skills/ | — | não | não | falta prova g (x_6_vermelhos.md:754-761).
bin/tests/test_trava_teste.sh:41,70,103-107,262-270 | S, bin/, app/docs/{CORTES.json,BACKLOG.md} | trava_teste.sh, demais [nao verificado] | sim | não | BACKLOG real.
bin/tests/test_verificador_grava_so_laudo.sh:23-56,90-95,145-185 | S, bin/, .claude/agents/verificador.md, app/core/esteira_vigia.py | disjuntor, wrapper parcial, orçamento, hook, relato_afirma | não | sim | cópia de bin/ e transcripts sintéticos.
bin/tests/test_vigia_logins_sem_sobreposicao.sh:23-54,66-67 | S, bin/{vigia_logins.sh,vigia_logins_conta.py} | ambos | não | sim | Git, Docker e deploy simulados.
bin/tests/test_vigia_sem_veredito.sh:5-13 | S, bin/vigia_veredito.sh | mesmo | não | sim | logs sintéticos.
bin/tests/test_volta_intermediaria_rc.sh:16-23,63-97,142-145 | S, bin/volta_intermediaria.sh | mesmo | não | sim | ferramentas simuladas.

## 3. A conta

Dos 81, 61 são candidatos pela leitura de arquivos. Deles, 26 têm medida, somando 1.438s. Retiradas as oito provas históricas inconclusivas, sobram 53 elegíveis, 21 com medida, somando 772s. (x_3_tempos.txt:4-152; classificação acima)

Usei o maior dos dois tempos e zero para selo sem medida. Para as varreduras delimitadas a bin/, usei a pasta como dependência, incluindo arquivos novos nela. (x_3_tempos.txt:1-2; x_1_aval.txt:8-9)

R/D = rodados/dispensados entre os elegíveis. SM = rodados/dispensados sem medida.

| Comboio e fonte | R/D, 61 candidatos | SM | Ganho s | R/D, 53 elegíveis | SM | Ganho s |
|---|---:|---:|---:|---:|---:|---:|
| c58, x_4_comboios.txt:1 | 1/60 | 0/35 | 1379 | 1/52 | 0/32 | 713 |
| c57, x_4_comboios.txt:25 | 11/50 | 3/32 | 1158 | 10/43 | 3/29 | 503 |
| 30/12 13:04, x_4_comboios.txt:113 | 3/58 | 2/33 | 1427 | 1/52 | 1/31 | 772 |
| 30/12 03:53, x_4_comboios.txt:228 | 9/52 | 3/32 | 1228 | 9/44 | 3/29 | 562 |
| 29/12 22:18, x_4_comboios.txt:249 | 1/60 | 1/34 | 1438 | 1/52 | 1/31 | 772 |
| 29/12 19:35, x_4_comboios.txt:284 | 0/61 | 0/35 | 1438 | 0/53 | 0/32 | 772 |
| 29/12 14:25, x_4_comboios.txt:364 | 12/49 | 5/30 | 1217 | 9/44 | 3/29 | 562 |
| 29/12 12:33, x_4_comboios.txt:378 | 10/51 | 3/32 | 1169 | 10/43 | 3/29 | 503 |
| 29/12 10:08, x_4_comboios.txt:538 | 1/60 | 0/35 | 1379 | 1/52 | 0/32 | 713 |
| 29/12 02:48, x_4_comboios.txt:611 | 0/61 | 0/35 | 1438 | 0/53 | 0/32 | 772 |
| 28/12 23:47, x_4_comboios.txt:628 | 0/61 | 0/35 | 1438 | 0/53 | 0/32 | 772 |

São onze comboios no anexo, contando o c58 inteiro. A conta considera os intervalos base..topo fornecidos. (x_4_comboios.txt:1-647)

`MAPA.md` sozinho não aciona nenhum dos 53. No comboio de 29/12 22:18, é `app/config/crons.py` que aciona `medicao_de_cron_nao_expira`. (bin/tests/test_medicao_de_cron_nao_expira.sh:35-75; x_4_comboios.txt:249-283)

O

[truncado em 20000 de 29633 caracteres]

## 30/12 17:23 · sessao 3c02ac6b3f2c · FOLHA-GESTAO-ETAPA-4 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: fechar os briefs das pecas 1 e 2 | onde: CLAUDE.md:285 [nao verificado]

1. **AUSENCIA-UMA-VIGENTE — segue.** Teto de 45/125 e exceção ao mínimo de dez pessoas expressamente autorizados. Vigência e proteção do gravado preservadas. app/docs/CORTES.md:3330, CLAUDE.md:273.
   - Observação 1. A sonda indica somente col558, um dia da 8792. Confirmar a elegibilidade no pouso. [nao verificado] [nao verificado]

2. **FOLHA-GESTAO-ETAPA-4 — segue.** Última volta em 200/300, linhas apenas movidas fora da contagem e gaveta sem filtro. A retirada da marca foi expressamente autorizada. app/docs/CORTES.md:3785,4070.
   - Observação 2. Preservar o teste de igualdade da Resolver. O cabimento do desenho ainda é estimativa. [nao verificado] [nao verificado]

3. **ALÍVIO — segue condicionado ao dossiê.** A integração do import tardio atende ao corte vigente, incluindo a atualização do CLAUDE.md no mesmo pouso. app/docs/CORTES.md:2452.
   - Observação 3. Ganho mínimo de 15 minutos ainda [nao verificado]. Preservar os dois comboios de anotação integral, o teto e a leitura final da cláusula pétrea. CLAUDE.md:352.

4. **ARQUIVO POR MÊS — segue encerrado.** O aval autoriza guardar a construção.
   - Observação 4. A devolução individual continua dependente do arquivo mensal no ar. app/docs/CORTES.md:4068.

Observação 5. Os anexos não existem como arquivos na cópia. Usei os textos fornecidos. O registro dos avais mais recentes permanece [nao verificado].

O rito comum é compatível. O ALÍVIO terá pouso próprio de ferramenta, conforme a L-105. app/docs/LEIS.md:133, CLAUDE.md:172, app/docs/CORTES.md:4066.

## 30/12 17:23 · sessao c2598cbc1b9b · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suíte | onde: app/chamados/services/resolver_caso.py:40

**Item (4) entregue na cópia, dentro do teto.**

| Decisão | Implementação |
|---|---|
| T-1 | Apresentação centralizada em `resolver_caso.py:40`, compartilhada pela lista viva, lavrada e gaveta. |
| T-2 | Reconhecimento por módulo e subcategoria, campos existentes em `models.py:60-61`. |
| T-3 | Rótulos existentes reaproveitados com os acentos do dossiê. `resolver_caso.py:43-50`. |
| T-4 | Avisos traduzidos pelo estado devolvido pelo fio. `resolver_caso.py:58-78`. |
| T-5 | Crivo identificado pelo estado `invalida` e pela marca existente `default do relogio`. `materializacao.py:730`, `resolver_caso.py:60-62`. |
| T-6 | `subcategoria` incluída no `.only()`. `resolver_lavrado.py:70`. Teto de consultas [não verificado]. |
| T-7 | Reutilizado o campo `c.resposta` que o template já consome. `resolver.py:280`, `_resolver_pessoa.html:55`. Compatibilidade em execução [não verificado]. |
| T-8 | Importações no topo e alterações restritas à apresentação. `resolver.py:20`, `resolver_caso.py:10-30`. |

A coluna `resposta_lista` conserva a resposta vigente utilizada na conferência. O botão recebe o assunto traduzido quando precisa exibir o chamado. `resolver.py:271-280`.

### Estados e frases

| Estado | Frase | Onde |
|---|---|---|
| Crivo do relógio | A pessoa respondeu 07:00, e esse horário não está no previsto do dia. Confira a escala; se a hora certa for outra, use Outro horário. | `resolver_caso.py:61` |
| `aplicada` | Resposta registrada no espelho. | `resolver_caso.py:64` | [nao verificado]
| `encerrada_desligamento` | Pergunta encerrada por desligamento. | `resolver_caso.py:64` |
| `aplicavel` | Confirmar registra no espelho. | `resolver_caso.py:65` |
| `ja_satisfeita` | A batida já está registrada. Confirmar apenas encerra a pendência. | `resolver_caso.py:65` |
| `bloqueada_paridade` | As batidas não formam um par de entrada e saída. Confira o dia. | `resolver_caso.py:66` |
| `bloqueada_data` | Não é possível registrar a batida neste dia. Confira a data. | `resolver_caso.py:67` |
| `bloqueada_competencia` | O período está fechado. A confirmação não altera o espelho. | `resolver_caso.py:68` |
| `bloqueada_competencia_entregue` | A folha já foi entregue. A resposta fica guardada para o DP. | `resolver_caso.py:69` |
| `bloqueada_sem_dia_do_fato` | Falta a data do dia. Nada será gravado. | `resolver_caso.py:70` |
| `indisponivel` | Não foi possível conferir o registro. Tente novamente. | `resolver_caso.py:70` |
| `invalida` | A resposta não pode ser registrada no espelho. Confira o horário. | `resolver_caso.py:71` |
| `recusada_paridade` | Pendência encerrada sem nova batida. Se discordar, corrija a batida vizinha. | `resolver_caso.py:72` |
| `recusada_fato_ocupado` | Pendência encerrada: já existe uma batida de tipo oposto perto desse horário. | `resolver_caso.py:73` |
| `espera_declarado_x_gravado` | O registro que seria feito difere do declarado. Aguarde a correção. | `resolver_caso.py:74` |
| Estado desconhecido | Texto original sem o número da pergunta. | `resolver_caso.py:78` |

Horários recebidos da testemunha são preservados, com entrada e saída por extenso. `resolver_caso.py:76-77`.

### Oito mutantes para o Code

Testes em `app/chamados/tests/test_resolver_texto_em_portugues.py`.

| Defeito a plantar | Teste que deve pegar | [nao verificado]
|---|---|
| Retornar os três assuntos crus | `test_tres_leituras_e_acervo:13` |
| Reconhecer pelo prefixo textual | `test_tres_leituras_e_acervo:13` |
| Restaurar o assunto cru na lista viva | `test_tres_leituras_e_acervo:33` |
| Restaurar o assunto cru na lavrada | `test_tres_leituras_e_acervo:33` |
| Restaurar o título cru no botão | `test_tres_leituras_e_acervo:38` |
| Retirar `subcategoria` do `.only()` | `test_tres_leituras_e_acervo:46` |
| Apagar a tradução da recusa do relógio | `test_crivo_do_relogio_na_gaveta:52` |
| Restaurar os avisos crus do fio | `test_aviso_por_estado_e_sem_numero:66` |

### Apetite

| | Linhas | Teto |
|---|---:|---:|
| Produto | 51 inserções + 9 exclusões = **60** | 60 |
| Teste | **90** | 90 | [nao verificado]

Contagem conferida no diff contra a BASE. Sintaxe dos quatro arquivos conferida via AST.

**RED, mutantes e suíte** [não verificado], conforme o rito solicitado. Nenhum commit realizado. [nao verificado]

PERGUNTAS DE LEI: 0

_8899 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
