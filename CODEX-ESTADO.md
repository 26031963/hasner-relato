# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 09:52** · publicado em **19/12/2026 09:53** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 09:52 · sessao 331098acd173 · APP-MENSAGENS-MSG-0 · leitura · origem=Code

RESUMO: vermelho | proximo: conferir a equivalencia da sonda e provar o caso literal no PRONTO | onde: CLAUDE.md:29-32, app/docs/CORTES.md:728

## 1. Conferência do aval x_1

| Item | Veredito | Amparo e conflito |
|---|---|---|
| Linha de base antes da c18 | **Verde no aval, vermelho na prova** | A medição é autorizada pela LEI-AKITA 8 e L-003. A equivalência com 11/11 e a antecedência à c18 estão [nao verificado]. CLAUDE.md:29-32, app/docs/LEIS.md:61-62. |
| CASO-DE-ORIGEM como portão do PRONTO | **Verde** | Expressamente previsto no corte vigente. app/docs/CORTES.md:728, app/docs/PROMPTS.md:3988, app/docs/LEIS.md:547. |
| Medição semanal após pouso | **Verde** | Acompanhamento do efeito em produção. O portão previsto é a prova do caso literal. app/docs/LEIS.md:159, CLAUDE.md:162-165. |
| Voltar ao chat se demonstrada queda | **Verde** | Respeita a condição literal do aval. CLAUDE.md:31-32,225-226. | [nao verificado]
| Preservar a c17 | **Verde** | Respeita construção em cópia e escopo autorizado. CLAUDE.md:33-34,189-192. | [nao verificado]
| Sonda existente, sem instrumento ou juiz novo | **Verde** | CLAUDE.md:216-218, app/docs/CORTES.md:728. |
| Limitar ao contrato MSG-0 | **Verde** | O aval original delimita a justificativa formal e seus dois leitores. app/docs/PROMPTS.md:2105, app/docs/BACKLOG.md:2693-2694. |
| Corrigir o ponteiro do BACKLOG | **Verde no aval, vermelho no registro** | BACKLOG:2693 ainda aponta para o log dado como ausente em x_1. PROMPTS:2105 contém o registro do aval original. O literal integral está [nao verificado]. | [nao verificado]
| Seguir fila, PAREI só em lei ou ! | **Verde** | CLAUDE.md:193-203,231-232. | [nao verificado]

A incorporação do CASO-DE-ORIGEM à LEI-AKITA 13 ainda consta como trabalho em construção. O corte já determina sua aplicação às obras abertas. (CLAUDE.md:39-45, app/docs/CORTES.md:343,728)

### Conferência da linha de base

| Recorte | Até 11/11 | Hoje | Sem ligação hoje |
|---|---:|---:|---:|
| Aval original | 339/579 (58,5%) | — | — |
| Turno vivo, todos os textos | 343/579 (59,2%) | 405/664 (61,0%) | 405 |
| Turno vivo, texto sobre ponto | 306/514 (59,5%) | 368/592 (62,2%) | 368 |

Fontes dos números: app/docs/BACKLOG.md:2693, x_1_aval.txt:1, x_2_linha_de_base.txt:36-52.

| Últimas quatro semanas (ULT4) | Todos os textos | Texto sobre ponto |
|---|---:|---:|
| 4 | 5/8 (62,5%) | 5/7 (71,4%) |
| 3 | 10/14 (71,4%) | 10/13 (76,9%) |
| 2 | 13/20 (65,0%) | 13/18 (72,2%) |
| 1 | 17/20 (85,0%) | 17/19 (89,5%) |

Fonte: x_2_linha_de_base.txt:39-42,54-57.

**Achado:** ambas as variantes cresceram 62 casos acumulados desde 11/11. Nenhuma reproduz os 339/579 originais. A janela de 30 dias, o predicado textual e a identidade da consulta original estão [nao verificado]. O dado fornecido não demonstra queda. (x_1_aval.txt:1-2, x_2_linha_de_base.txt:36-57)

**Ponteiro documental:** o destino localizável é `app/docs/PROMPTS.md:2105`. A correção cabe no aval x_1. (app/docs/BACKLOG.md:2693)

## 2. Caso literal por porta

A MSG-0 seleciona cobranças vivas do mesmo colaborador dos módulos `turno_aberto` e `batida_ausente`, pelo `dia_do_fato`. Envelopes são criados quando falta cobrança elegível. (app/chamados/catalogo/modulos.py:83, app/ponto/services/justificativa.py:16-44,105-123)

Na tabela, os testes citados pertencem a `app/ponto/tests/test_envio_justificativa_unico.py`.

| Porta | Arquivo:linha | Como liga a cobrança | Teste pelo estado gravado | Falta prova? | [nao verificado]
|---|---|---|---|---|
| App POST | app/api/urls.py:84, app/api/views.py:1938 | Dia informado ao serviço único | R5_E8 (:284-304), R13 (:368-431) | Execução [nao verificado] |
| Web por dia | app/ponto/views.py:1620-1642, app/templates/ponto/justificativa_form.html:34-36 | `dia:AAAA-MM-DD` resolve o dia | R5_E8 (:284-304), R10 (:492-499), R13 (:368-431) | Execução [nao verificado] |
| Web por entrada | app/ponto/views.py:1639-1642, app/templates/ponto/justificativa_form.html:31-32 | Entrada resolve o dia canônico do turno | E6/E7 (:209-246), R9 (:476-490), R13 (:368-431) | Falta conferir todos os IDs de chamados no cenário sem J prévia |
| Ícone Justificar antigo | app/templates/core/dashboard_colaborador.html:97 | Abre formulário web | R11 (:518-526), R10 (:492-499) | Percurso integral |
| Ícone Justificar v2 | app/templates/core/dashboard_colaborador_v2.html:82 | Abre formulário web | R11 (:518-526), R10 (:492-499) | Percurso integral |

**R13 contém a prova mais direta do contrato c15.** Percorre os estados terminais da origem e as três variantes de POST. Reconsulta a justificativa e a cobrança, verifica texto, mesma J, origem antiga preservada, ponteiro para a J e igualdade do conjunto de IDs de chamados antes e depois. (app/ponto/tests/test_envio_justificativa_unico.py:368-431)

### Provas faltantes

- **Web por entrada sem J prévia:** registrar os IDs de todos os chamados do colaborador. Enviar pela entrada oferecida. Reconsultar J, conferir texto, os dois ponteiros e igualdade dos IDs de chamados. E6/E7 contam chamados na célula e envelopes, deixando descoberta a criação de um chamado solto sem célula. (app/ponto/tests/test_envio_justificativa_unico.py:138-146,209-246)
- **Percurso dos dois ícones:** renderizar cada dashboard com cobrança viva, seguir o link, selecionar a opção apresentada e enviar. Conferir texto persistido, cobrança ligada, uma J e mesmos IDs de chamados. R11 encerra na verificação do endereço. (app/ponto/tests/test_envio_justificativa_unico.py:518-526)

O GET da API oferece turnos abertos dos últimos 30 dias. A disponibilidade do fluxo completo no cliente nativo em produção está [nao verificado]. O POST integra o contrato vigente. (app/api/views.py:1946-1982, x_3_contrato.md:12,21)

## 3. Entradas que permanecem

O censo encontrou dez links diretos e um redirecionamento para `chamados:abrir`.

| Entrada | Quem vê | Tela ativa para colaborador? | Arquivo:linha |
|---|---|---|---|
| Meu Atendimento, botão + Nova solicitação | Colaborador com flag ligada | Sim, condicional | app/templates/chamados/meu_atendimento.html:48 |
| Meu Atendimento, Pendências vazias | Idem, sem pendências visíveis | Sim, condicional | app/templates/chamados/meu_atendimento.html:122 |
| Meu Atendimento, Solicitações vazias | Idem, sem solicitações | Sim, condicional | app/templates/chamados/meu_atendimento.html:139 |
| Tabela de chamados vazia | Usuário autenticado | Endpoint ativo, chamador habitual [nao verificado] | app/templates/chamados/partials/tabela_chamados.html:64, app/chamados/views.py:344-373 |
| Central de Atendimento | Gestão | Restrita à gestão | app/templates/chamados/painel_gestao.html:17, app/chamados/views.py:756-760 |
| Dashboard2, Justificar Ausência | Ramo não staff do dashboard de gestão | Colaborador comum recebe v2 | app/templates/core/dashboard2.html:137, app/core/views.py:224-227,269-270 |
| Painel de justificativa, Iniciar conversa | Usuário com permissão `ver_justificativas` | Tela de gestão | app/templates/ponto/partials/painel_justificativa.html:104, app/ponto/views.py:1650-1656 |
| Bater Ponto, saída esquecida | Colaborador | Template legado | app/templates/ponto/bater_ponto.html:167, app/ponto/views.py:348-376 |
| Bater Ponto, confirmação pendente | Colaborador | Template legado | app/templates/ponto/bater_ponto.html:197, app/ponto/views.py:348-376 |
| Formulário de justificativa vazio | Colaborador sem opções oferecidas | Sim | app/templates/ponto/justificativa_form.html:21, app/ponto/views.py:1599-1615 |
| Redirecionamento de Justificar | Colaborador sem dia de cobrança elegível e sem J pendente | Sim | app/ponto/views.py:1585-1587 |

A flag das três entradas do Meu Atendimento nasce desligada por empresa. Seus valores em produção estão [nao verificado]. A aba Pendências usa um recorte que pode deixar cobranças vivas fora da lista. (app/chamados/services/solicitacoes_no_app.py:1-19, app/chamados/views.py:650-677, app/chamados/services/janela_colab.py:49-74)

Há também caminhos indiretos:

- Os dois ícones Justificar passam pelo redirecionamento acima. O dashboard atualmente selecionado para o colaborador é o v2. (app/templates/core/dashboard_colaborador.html:97, app/templates/core/dashboard_colaborador_v2.html:82, app/core/views.py:269-270)
- O push N3 aponta para o formulário de justificativa. O service worker do PWA abre a raiz ou focaliza uma janela existente. Entrega e navegação nativas [nao verificado]. (app/ponto/management/commands/processar_alertas_avancados.py:208-222, app/static/sw.js:102-109)
- A URL direta `/chamados/abrir/` permanece acessível ao autenticado. O POST próprio exige vínculo de colaborador. (app/config/urls.py:28, app/chamados/urls.py:11, app/chamados/views.py:146-219)

### O registro identifica a entrada?

**Não.** A abertura grava módulo, assunto, descrição, classificação e contexto do chamado. O registro não contém a tela ou o link de procedência. (app/chamados/views.py:168-207, app/chamados/services/abertura.py:47-65, app/chamados/models.py:52-85)

A atribuição dos 579 chamados históricos ou dos 405 casos com cobrança viva a cada uma das entradas permanece [nao verificado].

### Quais caminhos ainda produzem chamado solto?

- Meu Atendimento, se a flag permitir, inclusive com cobrança viva. (app/chamados/views.py:650-677)
- URL direta e tabela parcial, quando alcançada e enviado um formulário próprio válido. (app/chamados/views.py:167-207,344-373)
- Fallbacks de Justificar, quando há cobrança viva fora dos dois módulos cobertos ou sem dia canônico elegível. (app/ponto/services/justificativa.py:16-44, app/ponto/views.py:1585-1615)
- Entradas de gestão, se o usuário também possuir vínculo de colaborador e fizer abertura própria. (app/chamados/views.py:164-207)

A causa é comum: `abrir_chamado_local` chama `ChamadoColaborador.criar`, que insere um chamado novo. O módulo `chamados` não declara chave de dia e a abertura livre não fornece ponteiro de justificativa ou de cobrança. (app/chamados/services/abertura.py:47-65, app/chamados/models.py:1156-1196,1325-1341, app/chamados/catalogo/modulos.py:149-150)

**Conclusão:** a MSG-0 pode resolver integralmente seu caso literal e ainda deixar o contador agregado acima de zero. A meta geral depende da MSG-1, cuja porta única no servidor já está registrada. A redução efetiva após o pouso está [nao verificado]. (app/docs/BACKLOG.md:2693-2694)

## 4. Linha CASO-DE-ORIGEM do PRONTO

CASO-DE-ORIGEM: colab com cobrança viva de turno no dia do fato envia justificativa pelo app, web por dia e web por entrada (ícones Justificar) -> texto gravado na J do dia, cobrança aponta para a J, origem encerrada preservada, uma J e mesmos IDs de chamados antes/depois. app/ponto/tests/test_envio_justificativa_unico.py:368-431

---

Leitura somente. Nenhum arquivo alterado, nenhum teste executado. Identidade Git do hash e resultados de produção [nao verificado]. [nao verificado]

## 19/12 09:51 · sessao 5c231a56edc3 · - · - · origem=Ronald (tmux)

### Entradas remanescentes

| Entrada | Público e situação |
|---|---|
| Meu Atendimento, nova solicitação (`app/templates/chamados/meu_atendimento.html:48`) | Colaborador, com flag da empresa ligada. Ativa. |
| Meu Atendimento, aba Pendências vazia (`app/templates/chamados/meu_atendimento.html:122`) | Colaborador, com flag ligada e nenhuma pendência visível. Ativa. |
| Meu Atendimento, aba Solicitações vazia (`app/templates/chamados/meu_atendimento.html:139`) | Colaborador, com flag ligada e nenhuma solicitação. Ativa. |
| Lista parcial sem tickets (`app/templates/chamados/partials/tabela_chamados.html:64`) | Qualquer usuário autenticado. Endpoint ativo (`app/chamados/urls.py:14`, `app/chamados/views.py:345–373`). Chamador habitual [nao verificado]. |
| Central de Atendimento (`app/templates/chamados/painel_gestao.html:17`) | Gestão, conforme `app/chamados/views.py:38–41,756–760`. |
| Dashboard2, Justificar Ausência (`app/templates/core/dashboard2.html:137`) | Ramo não staff do dashboard de gestão. Colaborador comum recebe dashboard v2 (`app/core/views.py:224–227,269–270`). |
| Painel de justificativa sem chamado vinculado (`app/templates/ponto/partials/painel_justificativa.html:104`) | Usuário com `ver_justificativas`, tela de gestão (`app/ponto/views.py:1650–1656,1684–1687`). |
| Bater Ponto, justificar saída esquecida (`app/templates/ponto/bater_ponto.html:167,197`) | Template legado. A view atual seleciona triagem ou v2 (`app/ponto/views.py:244–253,348–376`). |
| Formulário de justificativa vazio (`app/templates/ponto/justificativa_form.html:21`) | Colaborador, sem turno oferecido nem dia de cobrança. Ativo e previsto no teste `app/ponto/tests/test_envio_justificativa_unico.py:501–505`. |
| Redirecionamento de Justificar (`app/ponto/views.py:1587`) | Colaborador sem dia de cobrança elegível e sem justificativa pendente. Ativo pelos ícones dos dashboards (`app/templates/core/dashboard_colaborador.html:97`, `dashboard_colaborador_v2.html:82`). |

As três entradas do Meu Atendimento dependem da flag por empresa, desligada por padrão (`app/chamados/views.py:650–677`, `app/chamados/services/solicitacoes_no_app.py:1–19`). Configuração efetiva [nao verificado]. O recorte das pendências admite chamados vivos fora da lista (`app/chamados/services/janela_colab.py:49–74`).

Os dois fallbacks de Justificar admitem cobrança viva fora dos módulos cobertos ou sem dia canônico (`app/chamados/catalogo/modulos.py:83`, `app/ponto/services/justificativa.py:16–44`). Uma cobrança coberta com dia válido conduz ao formulário próprio.

O formulário livre continua acessível diretamente a usuários autenticados, exigindo vínculo com colaborador no POST (`app/config/urls.py:28`, `app/chamados/urls.py:11`, `app/chamados/views.py:146–219`).

**Persistência.** A entrada de navegação não é gravada. O POST transmite módulo, assunto, descrição e classificação, e cria um chamado novo (`app/templates/chamados/form_abertura.html:19–23,76,83,114`, `app/chamados/views.py:168–207`, `app/chamados/services/abertura.py:47–65`). A trilha registra nascimento, módulo e via `criar` (`app/chamados/models.py:1197,1319–1322`). A atribuição dos 579/405 casos a entradas específicas permanece [nao verificado].

Qualquer entrada acessível que termine em POST próprio válido de módulo `chamados` pode continuar produzindo chamado solto com cobrança viva (`app/chamados/services/abertura.py:47–65`, `app/chamados/models.py:1156–1196`, `app/chamados/catalogo/modulos.py:149–150`). A MSG-0 cobre a justificativa formal. A porta única do servidor pertence à MSG-1 (`app/docs/BACKLOG.md:2693–2694`). A meta agregada de novos casos perto de zero depende dessa etapa, e a taxa pós-pouso permanece [nao verificado].

## 19/12 09:49 · sessao be2cd17538ac · - · - · origem=Ronald (tmux)

**Conferência do aval x₁**

| Item | Veredito | Amparo |
|---|---|---|
| Sonda antes da c18, com definição original | Verde na autorização, vermelho na comprovação da equivalência | CLAUDE.md:29-32; app/docs/LEIS.md:61-62 |
| CASO-DE-ORIGEM como portão | Verde | app/docs/CORTES.md:728; app/docs/PROMPTS.md:3988; app/docs/LEIS.md:547; CLAUDE.md:162-165 |
| Medição semanal após pouso | Verde, como acompanhamento do resultado | app/docs/LEIS.md:159 |
| Retorno ao chat caso demonstrada queda | Verde | CLAUDE.md:31-32,225-226 | [nao verificado]
| Preservar c17, sem script ou juiz novo | Verde | CLAUDE.md:33-34,70-72,216-218; app/docs/CORTES.md:728 |
| Respeitar contrato MSG-0 | Verde | app/docs/PROMPTS.md:2105; app/docs/BACKLOG.md:2693-2694 |
| Corrigir ponteiro | Verde na autorização, vermelho no registro atual | app/docs/BACKLOG.md:2693; app/docs/PROMPTS.md:2105 |
| Seguir fila, PAREI só em lei ou ! | Verde | CLAUDE.md:193-203,231-232 | [nao verificado]

O corte CASO-DE-ORIGEM consta como obra em construção, embora sua regra já esteja registrada. A frase específica ainda está ausente da LEI-AKITA 13 nesta cópia. app/docs/CORTES.md:343,728; CLAUDE.md:39-45.

**Linha de base**, conforme x₂ [nao verificado fora do anexo]:

| Universo | Até 11/11 | Hoje | ULT4, da mais antiga à recente |
|---|---:|---:|---|
| Portal, turno vivo, sem filtro de ponto | 343/579 | 405/664 | 5/8, 10/14, 13/20, 17/20 |
| Portal, turno vivo, fala de ponto | 306/514 | 368/592 | 5/7, 10/13, 13/18, 17/19 |

O histórico registrado é 339/579 (app/docs/BACKLOG.md:2693). Nenhuma variante reproduz esse valor. Ambas apresentam crescimento dos casos acumulados e da proporção. A identidade do predicado original, a janela de 30 dias, a execução antes da c18 e o corpo da sonda permanecem [nao verificado]. A comprovação da condição exige equivalência literal, conforme CLAUDE.md:29-32.

O ponteiro atual aparece em ambos os documentos. `app/docs/PROMPTS.md:2105` contém o registro resumido do aval de novembro e pode ser referenciado pelo BACKLOG. O literal integral e a existência do log em produção permanecem [nao verificado].

## 19/12 09:49 · sessao d1ae430c8124 · - · - · origem=Ronald (tmux)

## Caso literal

| Porta | Arquivo:linha | Ligação | Prova gravada |
|---|---|---|---|
| App | `app/api/urls.py:84`, `app/api/views.py:1938` | Dia informado | `app/ponto/tests/test_envio_justificativa_unico.py:284-304`, `:386-431` |
| Web por dia | `app/ponto/views.py:1620-1642`, `app/templates/ponto/justificativa_form.html:34-36` | Dia selecionado | `app/ponto/tests/test_envio_justificativa_unico.py:386-431`, `:492-499` |
| Web por entrada | `app/ponto/views.py:1639-1642`, `app/templates/ponto/justificativa_form.html:31-32` | Dia canônico da entrada | `app/ponto/tests/test_envio_justificativa_unico.py:209-226`, `:386-431` |

As três variantes estão presentes no R13, que confere texto persistido, origem encerrada conservada, cobrança viva apontando para a J, uma única J e igualdade dos IDs de todos os chamados antes e depois do envio (`app/ponto/tests/test_envio_justificativa_unico.py:368-431`). Execução [nao verificado].

O serviço seleciona cobranças vivas do mesmo colaborador pelo dia do fato, cria envelope somente na ausência de cobrança e desfaz o ato se o apontamento falhar (`app/ponto/services/justificativa.py:16-40`, `:75-123`, `:137-183`).

Os dois ícones Justificar também são cobertos (`app/templates/core/dashboard_colaborador.html:97`, `app/templates/core/dashboard_colaborador_v2.html:82`). R11 verifica os links renderizados e R10 verifica o formulário e o envio (`app/ponto/tests/test_envio_justificativa_unico.py:492-526`).

**Lacuna de percurso integral dos ícones:** renderizar cada dashboard com cobrança viva, seguir o link Justificar, selecionar opção oferecida, enviar e conferir texto, ligação persistida e igualdade do conjunto de IDs dos chamados. O R11 atual termina na conferência do link (`app/ponto/tests/test_envio_justificativa_unico.py:518-526`).

O GET da API oferece turnos abertos dos últimos 30 dias (`app/api/views.py:1946-1965`, `:1979-1982`). O contrato x3 cobre a gravação pelo POST. A disponibilidade das opções no cliente nativo em produção permanece [nao verificado].

## 19/12 09:44 · sessao 148fc6d1dc6a · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 4 | proximo: medir F7c e fechar o recorte f15 | onde: app/ponto/motor_calculo_v2.py:3107

São três regressões financeiras demonstradas e uma entrega faltante do aval MARCA-SEM-TRILHA. F7c é herança, com alcance ainda [nao verificado]. `CLAUDE.md:158-168`, `app/ponto/juiz_batida.py:707-725`.

## 1. Conferência da medida e decisão do LAÇO

A sonda alcançou os 698, 654 e 603 colaboradores das três competências. Não houve falta de apuração nem de contrafactual nos casos selecionados. Isso comprova a cobertura do universo pelos **predicados da sonda**, cuja abrangência tem as limitações abaixo. `x_2_alcance.txt:4-27` (anexo fornecido).

| Caso | Comp. 10 | Comp. 11 | Comp. 12 | Destino pelo LAÇO |
|---|---:|---:|---:|---|
| B1 | 0 | 0 | 0 | Lista ao DP, atualmente vazia |
| B2 | 0 | 0 | 0 | Lista ao DP, atualmente vazia |
| B3 | 0 | 7 colabs, 9 dias, 15,282 min | 1 colab, 1 dia, 0,135 min | Aviso na liquidação do oráculo |

`x_2_alcance.txt:4-27`, `app/docs/CORTES.md:717`, `app/docs/PROMPTS.md:3766`.

Nenhum candidato medido pertence a competência entregue. Dinheiro efetivamente exportado errado [nao verificado].

**O PRINCIPIO prevalece sobre o LAÇO.** A redução por incidência pequena permite encaminhar heranças ao DP ou a aviso. As regressões criadas pela volta continuam bloqueando o pouso. `CLAUDE.md:158-168,233-238`. [nao verificado]

### B1 — Medida válida para o contraexemplo, com cobertura restrita

A sonda captura a perda quando há parcelas pagas e creditadas, dobra e, simultaneamente, HE100 e déficit positivos nos créditos. Deixa de fora créditos com déficit destinado a outra parcela e o Comercial, que não passa pela mesma reapuração. `app/ponto/motor_calculo_v2.py:2183-2199,3107-3113`.

- **Regressão criada:** HE100 feriado passa de 300 na main para 255 na f14, quando o devido é 345. A contribuição creditada calculada desaparece na publicação. `app/ponto/motor_calculo_v2.py:2045-2055,3107-3124`.
- **Cura mínima escolhida:** transportar para o portador a contribuição financeira já calculada, incluindo HE e split noturno. O gabarito fica T390, I45, HE100345 e HE100 noturna90. Isso cumpre a recomposição da parte fechada aprovada em x_5. `app/ponto/motor_calculo_v2.py:2183-2199,3107-3124`.
- A alternativa de redução é conservar integralmente a composição financeira da main pela classe existente, preservando HE300 e I0, encaminhando o devido ao DP. `app/ponto/juiz_batida.py:225-230,1102-1139`.

### B2 — Medida válida da HE recuperável, impacto geral incompleto

O contrafactual altera somente o insumo do limite da HE, para dia com período único fechado, duração determinada, desconto positivo, déficit zero e previsto bruto identificado. Não mede todos os efeitos da alteração do previsto. `app/ponto/motor_calculo_v2.py:2057-2094,3827-3845`.

| Competência | Expostos ao previsto bruto | Dias | Minutos nominais |
|---|---:|---:|---:|
| 10 | 141 | 1.670 | 100.200 |
| 11 | 149 | 1.751 | 105.060 |
| 12 | 144 | 1.516 | 90.960 |

`x_2_alcance.txt:7,15,23`.

Esses minutos representam a exposição ao previsto bruto. O efeito sobre grade, faltas, abonos, banco e pontualidade permanece [nao verificado].

- **Regressão criada:** HE50 passa de 60 para zero. O produtor conserva previsto540 enquanto a obra reduz trabalhado de 600 para 540. `app/escala/utils.py:2391-2395,2470-2480`, `app/ponto/motor_calculo_v2.py:2153-2176`.
- A conservação integral devolveria T600/I60/HE60. Porém, para a duração não batida, o aval MARCA e a L-032 exigem o desconto. `app/ponto/juiz_batida.py:758-784`, `app/docs/LEIS.md:82`, x_5.
- **Cura mínima escolhida:** corrigir a duração na fonte existente do previsto, com seu intervalo descontado correspondente, migrando os leitores da grade e do Comercial. Medir o alcance desse delta antes do pouso. `app/escala/utils.py:1744-1785,2358-2480`, `app/ponto/motor_calculo_v2.py:3827-3845`.

O zero da HE recuperável dispensa uma obra adicional para esse resíduo. A incompatibilidade introduzida pela f14 precisa ser eliminada. `CLAUDE.md:158-168`, `app/docs/CORTES.md:717`.

### B3 — Medida válida do split divergente

Mede a diferença positiva entre motor e oráculo com HE100 feriado igual, pausa batida, déficit dentro da antiga tolerância e régua noturna estrita. Outros splits e déficits maiores estão [nao verificado]. `app/ponto/calculador/regras.py:938-955`.

- **Regressão criada:** main publica 362 minutos noturnos, f14 motor mantém 362, mas o oráculo passa a 360. Essa rubrica chega à versão paralela lavrada. `app/ponto/calculador/alimentacao.py:146-158`, `app/ponto/services/dia_pago.py:353-365`.
- **Cura mínima escolhida:** a projeção existente de `rubricas_por_dia` consome o split final já calculado pelo escritor da dobra, como faz com a composição aberta. Gabarito I2/T482/HE100480/noturna362. `app/ponto/calculador/alimentacao.py:729-741`, `app/ponto/motor_calculo_v2.py:2039-2055`.
- Os resíduos históricos seguem como aviso na aposentadoria do oráculo, cujo pouso próprio já foi determinado. `app/docs/PROMPTS.md:3766`.

A comparação direta executada contra a main permanece [nao verificado]. As três regressões acima são demonstradas pela referência reconstruída em x_1 e pelo código da cópia.

## 2. F7c — Herança no ponto único

A reprodução está preservada na f14.

1. Presença 07h–13h corresponde a 360 minutos.
2. Pausa reconhecida de 60 minutos.
3. `_valorar_pausa` encontra família 12x36, bruto `<= 360` e desconto positivo, retornando `EFEITO_RESERVADO_FATIA_1`.
4. `_valoracao_intervalo_main` exige bruto `> 360` para descontar, logo devolve desconto zero.
5. `_consumir_intervalo` entrega 360 ao escritor de trabalhado.

`app/ponto/juiz_batida.py:285-307,758-784`, `app/ponto/motor_calculo_v2.py:2254-2273,3325-3334`.

**Pela regra, T300 e I0.** O teste F7c registra a mesma herança para 330 minutos de presença e 60 de pausa, com gabarito270. O diff x_4 confirma a origem histórica do portão de 360 minutos. `app/ponto/tests/test_o280_bateria_da_lei.py:2055-2110`.

Cabe no ponto único existente, `_valorar_pausa`. A eventual cura aproveita o desconto já calculado do gozo comprovado. A fronteira de quatro horas para duração **não batida** continua regida pelo corte específico. `app/ponto/juiz_batida.py:285-324`, `app/docs/CORTES.md:719`.

A decisão de incluir essa cura depende da sonda do item 5.

## 3. INTERVALO-MARCA-SEM-TRILHA

**Já feito na f14:** `_pausa_duracao` carrega a marca e inicia déficit zero. `_valorar_duracao_b1` desconta o nominal acima de quatro horas, primeiro da base e do diurno. Em decisão determinada sem batidas internas, isso vale inclusive com marca verdadeira. `app/ponto/juiz_batida.py:255-273,825-831`.

**Falta a pergunta.** `_periodos_da_ata` identifica faltas de pontas fixas, mas dispensa expressamente perguntas no modo duração. `_decisao_intervalo_motor` encaminha esse modo à geometria. `app/ponto/juiz_batida.py:707-725,967-979`.

O caminho de emissão existente é:

- Cartório, `FURO_PARCIAL` e `_marcos_do_furo_parcial`, chamando `emissor._abrir_chamado`. `app/ponto/services/cartorio.py:2120-2156,2261-2324`.
- Fábrica `criar_disputa_a_partir_de_chamados_orfaos`, `_complementar_marcos_faltantes` e `_criar_pergunta_se_couber`. `app/ponto/management/commands/detectar_ausencias.py:808-830`, `app/chamados/services/disputa_emissao.py:901-992`.
- Porta `PerguntaDisputa.abrir`, com identidade pelo colaborador, motivo e dia julgado. `app/chamados/models.py:3424-3440`.

A f15 precisa fazer esses leitores consumirem a falta de batida declarada pelo juiz, mesmo sem hora nominal. Os leitores atuais exigem marco com hora, mas a porta da pergunta e os textos de `intervalo_saida` e `intervalo_volta` permitem solicitar o horário ao colaborador. `app/chamados/services/declaracao_texto.py:87-144`, `app/chamados/models.py:4587-4601`.

Uma ponta conserva a resposta histórica. `app/ponto/juiz_batida.py:294-320,484-504,805-821`.

Pelo aval x_5, após o pouso, a Pauta DP deve conter escala, colaboradores, dias e horas por competência, perguntando se essas escalas recebem hoje a indenização no Domínio. Os quantitativos específicos dessa classe estão [nao verificado]. [nao verificado]

## 4. Contrato reduzido da f15 — 13 linhas

1. `ponto/juiz_batida.py::periodos_do_dia` permanece juiz da pausa, com `intervalo_cadastrado` como fonte do nominal. `app/core/juizes.py:1220-1221`, `app/ponto/juiz_batida.py:136`.
2. `motor_calculo_v2.py::_consumir_intervalo` consome a resposta única; conservar main em L-084, uma ponta, famílias fora do escopo e falta de autoridade, sem default, data civil ou guarda nova. `app/ponto/juiz_batida.py:862-979`.
3. B1, publicar integralmente a HE da composição já julgada pelo escritor da dobra; manter a régua histórica de HE por par. `app/ponto/motor_calculo_v2.py:2183-2199,3107-3124`.
4. B2, casar `escala/utils.py::minutos_previstos_do_dia` e `intervalo_declarado_do_dia` para duração, migrando grade e limite do Comercial. `app/escala/utils.py:1744-1785,2358-2480`, `app/ponto/motor_calculo_v2.py:3827-3845`.
5. B3, `calculador/alimentacao.py::rubricas_por_dia` lê o split final da dobra existente. `app/ponto/calculador/alimentacao.py:729-741`.
6. MARCA, juiz declara falta de batida sem fabricar horário; cartório e fábrica existentes emitem pelas portas atuais. `app/ponto/services/cartorio.py:2261-2324`, `app/chamados/services/disputa_emissao.py:901-992`.
7. F7c, incluir a retirada do gozo comprovado conforme a medida do item 5; se reduzida, manter main e lista ao DP. `app/ponto/juiz_batida.py:300-307`, `app/docs/CORTES.md:717`.
8. RED B1, cadastro17–23h45, pausa19–20, dobra, E17/S22/E22h15/E23h45 → T390/I45/HE100345/noturna90. `app/docs/LEIS.md:154`, `app/ponto/motor_calculo_v2.py:782-819`.
9. RED B2/MARCA, cadastro07–16 duração60, ambas flags, E07/S17 → P480/T540/I0/HE50 60; E07/S16 → T480/I0; marca verdadeira gera perguntas; E07/S11 → T240/I0. `app/docs/LEIS.md:79-82`, `app/docs/CORTES.md:719`.
10. RED B3, cadastro22–07 pausa01–02, dobra estrita, E22/S01/E01h58/S07 → T482/I2/HE100480/noturna362 em ambas flags e leitores. `app/docs/LEIS.md:80,85`, `app/docs/PROMPTS.md:2956`.
11. RED F7c, condicional, 12x36 cadastro07–19 pausa11–12, E07/S11/E12/S13 → T300/I0; controles de uma ponta, janela autorizada, duas pausas e jornada aberta. `app/ponto/tests/test_o280_bateria_da_lei.py:2055-2110`, `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:210-217,425-468`.
12. Mutantes obrigatórios de perda da HE creditada, previsto bruto, reconstrução do split, tolerância na intra, flag sem trilha, pergunta omitida/duplicada, horário inventado, contador duplicado e, se F7c entrar, portão360. `CLAUDE.md:172-174`, `app/ponto/tests/test_intervalo_he_parcela_f13.py:122-145`.
13. DIFF sombra 10–12 por rubrica e dono, lista DP dos afetados e pendentes, aviso B3, inteira e opus final, sob as quatro invariantes do `!`; gravado e exportadas intocados. `app/docs/PROMPTS.md:3700-3704`, `app/docs/CORTES.md:767`.

**Arquivos do contrato modificados pela main desde a base da f14:** [nao verificado]. A cópia não contém repositório Git acessível para essa comparação.

## 5. Sonda Django somente leitura — F7c

Três passagens pelo fechamento real. A primeira mede a f14, a segunda altera em memória somente a resposta financeira da classe reservada F7c, a terceira mede também o alcance potencial da retirada do gozo nas demais classes conservadas. Usa os segmentos reconhecidos pela autoridade existente, sem fabricar uma pausa. `app/ponto/juiz_batida.py:758-784`, `app/ponto/turnos.py:485-529`.

Portas conferidas em `app/ponto/services/fechamento.py:648-675,1222-1226`, `app/ponto/juiz_batida.py:1102-1139`, `app/folha/export.py:668-704`. Execução [nao verificado].

```python
from collections import defaultdict
import logging
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone
from folha.export import competencia_entregue
from ponto import juiz_batida as j
from ponto.motor_calculo_v2 import MotorBase
from ponto.calculador import regras
from ponto.services import fechamento as f

orig_j = j.periodos_do_dia
orig_p = regras.particionar_ft
EPS = 1e-7
logging.disable(logging.CRITICAL)


def julgar(*args, **kw):
    resp = orig_j(*args, **kw)
    ctx = kw.get('contexto_intervalo') or {}
    d = resp.get('decisao_intervalo') or {}
    v = d.get('valoracao')

    if fase == 0 or ctx.get('familia') != '12x36' or not v:
        return resp

    if fase == 1 and d['classe'] != 'EFEITO_RESERVADO_FATIA_1':
        return resp

    e, s, s_he, bruto, _, _ = j._medidas_intervalo(ctx)
    if not 0 < bruto <= 360 or v['desconto'] or not v['segmentos']:
        return resp

    gozo = MotorBase._intra_real(v['segmentos'])
    base = MotorBase._intra_real(
        MotorBase._intervalos_na_janela(e, s_he, v['segmentos'])
    )

    return dict(
        resp,
        decisao_intervalo=dict(
            d,
            valoracao=dict(v, desconto=gozo, desconto_base=base),
        ),
    )


def particao(c, resultado, contexto, cache, **vigencia):
    ft = orig_p(c, resultado, contexto, cache, **vigencia)
    empresas[c.pk] = c.empresa_id
    vistos[fase].add(c.pk)

    for p in resultado.periodos + resultado.periodos_ft:
        dia = resultado.dia_da_jornada[id(p)]
        totais[fase][c.pk, dia] += p.minutos_trabalhados or 0

    return ft


def contar(mes, rotulo, medidas):
    ids = sorted({cid for cid, _ in medidas})
    print(
        mes, rotulo,
        'colabs', len(ids),
        'dias', len(medidas),
        'min', round(sum(medidas.values()), 3),
        'ids', ids,
    )


with transaction.atomic():
    with connection.cursor() as cur:
        cur.execute(
            'SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY'
        )

    agora = timezone.now()

    for mes in (10, 11, 12):
        universo = set(
            f.universo_da_competencia(mes, 2026)
            .values_list('pk', flat=True)
        )
        empresas = {}
        vistos = [set() for _ in range(3)]
        totais = [defaultdict(float) for _ in range(3)]

        with (
            patch.object(j, 'periodos_do_dia', julgar),
            patch.object(regras, 'particionar_ft', particao),
        ):
            for fase in range(3):
                f.recalcular_fechamento_mes(
                    mes, 2026,
                    somente_leitura=True,
                    lavrar_dias_pagos=False,
                    calcular_devido=True,
                    propagar_falha=True,
                    agora=agora,
                )

        entregues = {
            eid for eid in set(empresas.values())
            if competencia_entregue(eid, mes, 2026)
        }

        for rotulo, x, y in (
            ('F7c_reserva', 0, 1),
            ('outras_classes', 1, 2),
            ('F7c_total_potencial', 0, 2),
        ):
            antes, depois = totais[x], totais[y]
            comuns = antes.keys() & depois.keys()

            delta = {
                k: antes[k] - depois[k]
                for k in comuns
                if antes[k] - depois[k] > EPS
            }
            exp = {
                k: v for k, v in delta.items()
                if empresas[k[0]] in entregues
            }
            aumentou = {
                k: depois[k] - antes[k]
                for k in comuns
                if depois[k] - antes[k] > EPS
            }
            sem_contra = antes.keys() ^ depois.keys()

            contar(mes, rotulo, delta)
            contar(mes, rotulo + '_entregues', exp)
            contar(mes, rotulo + '_aumentou', aumentou)

            print(
                mes, rotulo, 'sem_contra', len(sem_contra),
                'ids', sorted({cid for cid, _ in sem_contra}),
            )

        faltantes = universo - set.intersection(*vistos)
        print(
            mes, 'universo', len(universo),
            'sem_apuracao', len(faltantes),
            'ids', sorted(faltantes),
        )
```

**Decisão após a medida**

- Menos de 10 colaboradores por competência e nenhum dinheiro exportado errado → herança F7c em lista ao DP, conservando main nessa fatia.
- A partir de 10 colaboradores ou dinheiro exportado errado → segue o rito de cura em `_valorar_pausa`, limitada aos casos com gozo comprovado, cadastro suficiente e déficit resolvido pela regra.
- `outras_classes` indica exposição adicional. Cada pendência conserva sua autoridade e exige conferência antes de qualquer inclusão na cura.

`app/docs/CORTES.md:717,767`, `CLAUDE.md:233-238`, `app/ponto/juiz_batida.py:285-324`.

A sonda mede minutos trabalhados publicados pelo motor. O valor financeiro correspondente e a diferença efetivamente exportada permanecem [nao verificado]. [nao verificado]

## Perguntas de lei

**perguntas de lei: 0**

| Candidata lida | Resposta encontrada |
|---|---|
| L-024 e L-032 | Fonte única do previsto e desconto da pausa cadastrada. `app/docs/LEIS.md:75,82` |
| L-031 e complemento | Déficit exato da pausa batida, independentemente da flag. `app/docs/LEIS.md:79-81` |
| MARCA-SEM-TRILHA | Desconto, indenização zero, pergunta e conservação de uma ponta. x_5, `app/docs/PROMPTS.md:38,2901` |
| L-035, L-085 e L-086 | Régua noturna, dia da jornada e condição da dobra. `app/docs/LEIS.md:85,119-120` |
| FERIADO-C1-LEIS-2511 e L-131 | Retirada prioritária do diurno e destinatário do déficit. `app/docs/PROMPTS.md:2956`, `app/docs/LEIS.md:154` |
| INTERVALO-TURNO-CURTO | Fronteira de quatro horas para duração não batida. `app/docs/CORTES.md:719` |
| L-099, L-110 e L-114 | Destinação dos resíduos, gabaritos pela regra e distinção entre impacto e certificado. `app/docs/LEIS.md:124,138,159` |

Resta decisão técnica condicionada à medida de F7c e à eliminação das três regressões. `CLAUDE.md:158-168`, `app/docs/CORTES.md:717`.

## 19/12 09:43 · sessao 8fdfbc724880 · APP-MENSAGENS-MSG-0 · construtor · origem=Code

RESUMO: achado 1 | proximo: Code executar suite e mutante | onde: app/ponto/tests/test_justificativa_sem_pk_c15.py:108

## D1 — Correção

O subteste `origem_elegivel=False` agora exige:

| Asserção | Derivação pelo código | Linha do teste | [nao verificado]
|---|---|---|
| Envio aceito | A guarda exige origem viva. `app/ponto/services/justificativa.py:138-141` | 111 |
| Tipo `outro`, texto `Texto novo`, status `pendente` e mesmo dia | Atualização da pendente existente. `app/ponto/services/justificativa.py:127-163` | 112-114 |
| Origem permanece na segunda cobrança | O campo só é preenchido quando nulo. `app/ponto/services/justificativa.py:160-162` | 115 |
| Segunda cobrança integralmente preservada | Comparação de todos os campos antes e depois do POST. | 109, 116 |
| Primeira cobrança aberta aponta para a mesma justificativa | Apontamento da cobrança selecionada. `app/ponto/services/justificativa.py:175-180` | 117-119 |
| Nenhuma justificativa ou chamado novo | Comparação exata dos PKs existentes. | 120-122 |

Todas as linhas da última coluna pertencem a `app/ponto/tests/test_justificativa_sem_pk_c15.py`.

Conferi também que o dia da célula prevalece sobre o contexto divergente (`app/chamados/juizes.py:102-103`) e que `fechado` está fora de `VIVOS` (`app/chamados/catalogo/motor.py:24`).

## D2 — Preservação

- Comentário corrigido em `app/ponto/tests/test_justificativa_sem_pk_c15.py:106`.
- Subteste `origem_elegivel=True` e todos os demais métodos conferidos por comparação da AST com a base. Asserções preservadas.

## D3 — Recusa com origem viva

Já coberta pelo R8/E4, inclusive nas portas app, web e web com entrada selecionada. O teste exige a mensagem de recusa e preservação integral do estado (`app/ponto/tests/test_envio_justificativa_unico.py:333-347`).

## D4 — Censo adicional

Nenhum outro caso obsoleto localizado na busca em `app/*/tests`. Conferi os candidatos diretamente relacionados:

- Reutilização sem duplicação, `app/ponto/tests/test_justificativa_dedup.py:56-83`.
- Preservação e atualização da entrada, `app/ponto/tests/test_justificativa_entrada_c13.py:211-235` e `app/ponto/tests/test_justificativa_celula_c14.py:76-86`.
- Recusas por cobrança ambígua ou vínculo ocupado, `app/ponto/tests/test_envio_justificativa_unico.py:186-207` e `:269-282`.
- R13 de origem encerrada, com e sem outra cobrança viva, `app/ponto/tests/test_envio_justificativa_unico.py:386-474`.

## RED-CERTO

**Mutante proposto:** retirar a condição `and ChamadoColaborador.objects.filter(..., status_local__in=VIVOS).exists()` de `app/ponto/services/justificativa.py:138-139`, restaurando a recusa incondicional por origem divergente.

**Falha esperada:** o mutante devolve `erro` e morre na asserção que exige `sucesso`, em `app/ponto/tests/test_justificativa_sem_pk_c15.py:111`. Execução do RED e do mutante [nao verificado].

## D5 — Entrega

- Único arquivo alterado: `app/ponto/tests/test_justificativa_sem_pk_c15.py:95-122`.
- Sintaxe AST e `git diff --check` conferidos.
- Suite Django, mutante e dados de produção [nao verificado]. [nao verificado]

Certificação pendente do Code e do opus verificador.

## 19/12 09:42 · sessao 342eb915e1d7 · - · - · origem=Ronald (tmux)

F7c é herança da main. A f14 conserva a classe `EFEITO_RESERVADO_FATIA_1` e reaplica o corte histórico de 360 minutos, publicando T360 e I0. A regra exige T300 e I0. `app/ponto/juiz_batida.py:303-315,758-784`, `app/ponto/motor_calculo_v2.py:2254-2273,3325-3334`, `app/ponto/tests/test_o280_bateria_da_lei.py:2087-2110`.

A cura cabe no juiz existente, em `_valorar_pausa`, condicionada ao resultado da sonda e limitada ao gozo comprovado. `app/docs/CORTES.md:719,767`.

A sonda proposta foi encaminhada ao agente principal. Execução e impacto na frota [nao verificado].

## 19/12 09:40 · sessao ab1fc3e25c85 · - · - · origem=Ronald (tmux)

**MARCA-SEM-TRILHA**

- A f14 já guarda a marca, desconta a duração nominal acima de quatro horas, primeiro da base e do diurno, e deixa indenização zero nas decisões determinadas sem batidas internas. `app/ponto/juiz_batida.py:255-273,825-831`.
- A marca é informativa na decisão financeira. Os testes confirmam essa postergação. `app/ponto/tests/test_intervalo_nucleo_f2.py:168-172`.
- Falta emitir a pergunta. O juiz registra pergunta para pausas fixas incompletas, mas explicitamente dispensa perguntas no modo duração. `app/ponto/juiz_batida.py:707-725`.
- A ponta isolada mantém a indenização histórica na pausa fixa. Duração sem evidência interna integral conserva a main. `app/ponto/juiz_batida.py:294-320,484-504,805-821`.

**Porta existente**

O cartório classifica `FURO_PARCIAL`, lê `_marcos_do_furo_parcial` e chama `emissor._abrir_chamado`. A fábrica de disputas abre a pergunta mediante `PerguntaDisputa.abrir`, com identidade por colaborador, motivo e dia julgado. `app/ponto/services/cartorio.py:2120-2156,2261-2324`, `app/ponto/management/commands/detectar_ausencias.py:808-830`, `app/chamados/services/disputa_emissao.py:901-972`, `app/chamados/models.py:3424-3440`.

Os leitores atuais exigem marco com hora e lâmpada apagada. A duração não possui esse marco. A f15 precisa transportar a falta de batida declarada pelo juiz aos leitores do cartório e à fábrica, reutilizando os motivos `intervalo_saida` e `intervalo_volta`, cujos textos pedem o horário ao colaborador. `app/chamados/services/declaracao_texto.py:43-47,87-144`, `app/ponto/supra_juiz.py:468-479`, `app/chamados/models.py:4587-4601`. O detector antigo está aposentado. `app/ponto/management/commands/detectar_intervalo_ausente.py:156-163`.

REDs propostos: duração60, cadastro 07–16, E07/S16 e marca verdadeira, T480/I0 e perguntas pelas pontas faltantes, sem horário fabricado. Pausa batida58, I2 nas duas flags. Uma ponta conserva os valores atuais. Mutantes retiram pergunta, fabricam horário, indenizam pela marca sem trilha, aplicam marca ou tolerância à pausa batida curta, mudam uma ponta ou duplicam pergunta. `app/docs/LEIS.md:79-82`, `app/docs/PROMPTS.md:38,3704-3706`, x5 [nao verificado quanto à execução].

Pauta DP após pouso por escala, colaboradores, dias e horas por competência, com a pergunta sobre pagamento atual da indenização no Domínio. Os quantitativos próprios dessa classe estão [nao verificado]. [nao verificado]

**perguntas de lei: 0**. L-031 e complemento disciplinam a indenização, L-032 o desconto, e o aval fornecido resolve a marca sem trilha. `app/docs/LEIS.md:79-82`, `app/docs/PROMPTS.md:38,3704-3706`.

## 19/12 09:40 · sessao cebfba028943 · - · - · origem=Ronald (tmux)

Todos os três casos bloqueiam a f14 por regressão, independentemente da incidência, conforme `CLAUDE.md:158-168`.

| Caso | Main → F14 | Aplicação do LAÇO e cura mínima |
|---|---|---|
| B1 | HE100 300→255 | Incidência zero no recorte medido. Lista ao DP para o resíduo histórico. Publicar a contribuição creditada já calculada, resultando HE345, noturna90, indenização45. `app/ponto/motor_calculo_v2.py:2031-2055,2183-2199,3107-3124` |
| B2 | HE50 60→0 | Incidência zero no contrafactual restrito. Corrigir o previsto por duração na autoridade existente e migrar o Comercial, ou reduzir a fatia à conservação integral da main onde o aval permitir. `app/escala/utils.py:2358-2395,2470-2480`, `app/ponto/motor_calculo_v2.py:3827-3845` |
| B3 | Split oráculo 362→360 | Aviso na liquidação APOSENTA-ORACULO para resíduos. Antes do pouso, aproveitar o split final da dobra na projeção existente, conforme já ocorre na composição aberta. `app/ponto/calculador/alimentacao.py:729-741`, `app/ponto/calculador/regras.py:938-955`, `app/docs/PROMPTS.md:3766` |

A medida B1 exige simultaneamente contribuição positiva e déficit no crédito, excluindo outros destinatários do déficit e o Comercial. B2 altera somente o limite em dias de par único determinado, sem medir demais leitores do previsto. B3 mede diferença positiva com HE100 feriado igual, déficit dentro da antiga tolerância, pausa batida, régua estrita e jornada fechada. A cobertura integral desses outros casos permanece [nao verificado].

Os números de produção constam em `x_2_alcance.txt:4-27`. O dinheiro efetivamente exportado permanece [nao verificado]. O LAÇO manda reduzir resíduos abaixo de dez colaboradores por competência, conforme `app/docs/CORTES.md:717`, subordinado ao PRINCÍPIO.

A conservação integral de B2 exige respeitar o desconto determinado expressamente pelo aval MARCA e pela L-032 (`app/docs/LEIS.md:82`). Analogamente, conservar B1 como main é redução de escopo, enquanto publicar a dobra calculada cumpre a recomposição aprovada.

Arquivos alterados pela main desde a base da f14 [nao verificado]. A cópia não dispõe de repositório Git acessível.

## 19/12 09:29 · sessao 43b25f1151d5 · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: achado | proximo: Code repetir controle, REDs, mutantes e suite | onde: app/ponto/tests/test_o142_turno_invariante_na_janela.py:383,702 e app/ponto/tests/test_teto_vira_aviso.py:602,719.

## Cura aplicada [nao verificado]

- **D1.** F1 e o helper financeiro fornecem ao espelho a data civil do relógio congelado, derivada do mesmo `agora`. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:383-384,702-704`.
- **D2.** Os vínculos A e B nascem com as vigências definitivas antes da gravação das células e batidas. Sem troca, permanece o comportamento anterior. `app/ponto/tests/test_teto_vira_aviso.py:602-625`.
- **D3.** V3 confere as duas células persistidas, seus marcos, trabalho e respectivos donos antes da consulta. `app/ponto/tests/test_teto_vira_aviso.py:722-733`.
- **D4.** A comparação por AST confirmou a preservação das 286 asserções existentes. Foram acrescentadas duas asserções de cenário em `app/ponto/tests/test_teto_vira_aviso.py:729-732`.
- **D5.** Nenhum arquivo novo, PK fixo, relógio descongelado ou `except` introduzido. O diff contém exclusivamente os dois arquivos autorizados.

## D1 por chamador

O espelho limita a consulta ao menor valor entre o fim solicitado e ontem. `app/ponto/services/espelho.py:1298`, `app/relatorios/cartao_pela_celula.py:37-39`.

| Chamador | Relógio congelado | Período solicitado | Período visível após a cura |
|---|---|---|---|
| `app/ponto/tests/test_o142_turno_invariante_na_janela.py:405` | 25/09/2026 | 15–16/09 | 15–16/09 |
| `app/ponto/tests/test_o142_turno_invariante_na_janela.py:545` | 25/09/2026 | 15–16/09 | 15–16/09 |
| `app/ponto/tests/test_o142_turno_invariante_na_janela.py:630` | 25/09/2026 | 15–16/09 | 15–16/09 |
| `app/ponto/tests/test_o142_turno_invariante_na_janela.py:642` | 25/09/2026 | 13–17/09 | 13–17/09 |
| `app/ponto/tests/test_o142_turno_invariante_na_janela.py:698` | 25/11/2026 | 20/10 ou 13/10 | Dia integral em ambos |

**Nenhum dos cinco chamadores possui relógio anterior ou igual ao fim consultado.** As fontes são o congelamento da classe e o congelamento específico de F1/F2. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:48,57,676`.

Nas consultas mensais de F1, as competências 10 e 11 terminam respectivamente em 20/10 e 20/11. Ambas cabem integralmente no limite de 24/11. A entrada aberta de 20/10 volta ao alcance do espelho. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:683-708`, `app/ponto/janelas.py:22-35`.

Resultado em Django [nao verificado].

## RED-CERTO e mutantes

O controle anterior registrou dois vermelhos de cenário. `x_3_diagnostico.txt:13-16`.

| Mutante descrito | Teste que conserva a mordida esperada | Execução | [nao verificado]
|---|---|---|
| M1 — retirar a guarda financeira | F1, `test_RED_F1_F2_aviso_respeita_carga_financeira_do_dia`. Exige separação e entrada aberta na competência 10. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:677-712` | [nao verificado] |
| M2 — autorizar pela janela ampla consultada | F2, mesmo teste, caso de 13/10. Exige identidade entre consulta ampla e recortes. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:687-698` | [nao verificado] |
| M3 — comparar somente a data civil | F4, `test_RED_F3_F4_aviso_ate_o_instante_limite_da_carga`. Exige separação um microssegundo após o limite. `app/ponto/tests/test_teto_vira_aviso.py:131-146` | [nao verificado] |
| M4 — cortar todo vão superior a 24 horas | F3, mesmo teste, exige fecho com aviso de 1.560 minutos. `app/ponto/tests/test_teto_vira_aviso.py:131-146` | [nao verificado] |
| M5 — aplicar a guarda aos fechos ordinários | F5, `test_controle_limites_de_duracao_no_mesmo_segmento`. Preserva o fecho ordinário de 1.620 minutos. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:652-674` | [nao verificado] |
| M6 — entregar novamente o DNA diurno integral ao turno vivo | V1, `test_RED_V1_diurno_acima_do_teto_grava_nova_entrada_nos_dois_kernels`. Exige presença falsa, sugestão E e entrada de sequência 1. `app/api/tests/test_l030_batida_pela_porta.py:69-97` | [nao verificado] |
| M7 — retirar todo o DNA adicional do turno vivo | V3, `test_RED_V2_V3_V4_V5_dna_do_turno_vivo_por_dia`. Exige alimentação noturna de D e separação pela troca. `app/ponto/tests/test_teto_vira_aviso.py:717-741` | [nao verificado] |
| M8 — selecionar pela classe do template vigente | V2 e V3, mesmo teste. Exigem seleção pelos marcos do DNA de cada dia. `app/ponto/tests/test_teto_vira_aviso.py:701-741` | [nao verificado] |
| M9 — perder o dono transportado pelos papéis | V4, que exige fecho com aviso, e `test_RED_partido_preserva_dono_com_mapa_de_papeis_vazio`. `app/ponto/tests/test_teto_vira_aviso.py:734-741`, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:426-451` | [nao verificado] |

## Diff integral

```diff
diff --git a/app/ponto/tests/test_o142_turno_invariante_na_janela.py b/app/ponto/tests/test_o142_turno_invariante_na_janela.py
index c1375dad7..33a6ea274 100644
--- a/app/ponto/tests/test_o142_turno_invariante_na_janela.py
+++ b/app/ponto/tests/test_o142_turno_invariante_na_janela.py
@@ -380,7 +380,8 @@ class O142TurnoInvarianteNaJanelaTest(TestCase):
         from ponto.services.espelho import autoridade_do_periodo, espelho_do_colab

         autoridade = autoridade_do_periodo(colab, ini, fim)
-        espelho = espelho_do_colab(colab, fim, ini, fim, agora=timezone.now(), periodo_exato=True)
+        agora = timezone.now()
+        espelho = espelho_do_colab(colab, timezone.localdate(agora), ini, fim, agora=agora, periodo_exato=True)
         for resultado in (autoridade.resultado, espelho['resultado']):
             pares = [(p.entrada, p.saida) for p in (*resultado.periodos, *resultado.periodos_ft)
                      if p.entrada == e.timestamp and p.saida is not None]
@@ -698,7 +699,9 @@ class O142TurnoInvarianteNaJanelaTest(TestCase):
                 for mes, (ini, fim) in competencias:
                     with self.subTest(competencia=mes):
                         autoridade = autoridade_do_periodo(colab, ini, fim)
-                        espelho = espelho_do_colab(colab, fim, ini, fim, agora=timezone.now(), periodo_exato=True)
+                        agora = timezone.now()
+                        espelho = espelho_do_colab(colab, timezone.localdate(agora), ini, fim,
+                                                  agora=agora, periodo_exato=True)
                         esperado = [(e.timestamp, None)] if mes == 10 else []
                         for resultado in (autoridade.resultado, espelho['resultado']):
                             self.assertEqual([(p.entrada, p.saida)
diff --git a/app/ponto/tests/test_teto_vira_aviso.py b/app/ponto/tests/test_teto_vira_aviso.py
index 86c844f7a..5334e1c0e 100644
--- a/app/ponto/tests/test_teto_vira_aviso.py
+++ b/app/ponto/tests/test_teto_vira_aviso.py
@@ -599,7 +599,7 @@ class TetoViraAvisoPortasTest(TestCase):
     def test_n2_comp10_pelas_portas(self):
         self._casos(COMP10)

-    def _colab_sem_ata(self, tipo, nome, cpf, marcos_por_dia, marcas):
+    def _colab_sem_ata(self, tipo, nome, cpf, marcos_por_dia, marcas, troca=None):
         from colaboradores.models import Colaborador
         from escala.models import CelulaDia, EscalaColaborador
         from ponto.models import Batida
@@ -608,12 +608,18 @@ class TetoViraAvisoPortasTest(TestCase):
         colab = Colaborador.objects.create(nome=nome, cpf=cpf, empresa=self.empresa,
                                            posto=posto, situacao='ativo')
         ec = EscalaColaborador.objects.create(colaborador=colab, posto=posto, tipo_escala=tipo,
-                                             ativa=True, data_inicio=min(marcos_por_dia))
+                                             ativa=True, data_inicio=min(marcos_por_dia),
+                                             data_fim=troca[0] - UM_DIA if troca else None)
+        ec_b = ec
+        if troca:
+            ec_b = EscalaColaborador.objects.create(colaborador=colab, posto=posto, tipo_escala=troca[1],
+                                                   ativa=True, data_inicio=troca[0])
         for dia, marcos in marcos_por_dia.items():
+            dono = ec_b if troca and dia >= troca[0] else ec
             CelulaDia.objects.update_or_create(
                 colaborador=colab, data=dia,
                 defaults={'trabalha': bool(marcos), 'origem': 'gerada', 'ata': None,
-                          'escala_geradora': ec, 'dna': {'dna_versao': 1, 'marcos': marcos}})
+                          'escala_geradora': dono, 'dna': {'dna_versao': 1, 'marcos': marcos}})
         batidas = Batida.objects.bulk_create([
             Batida(colaborador=colab, tipo=t, timestamp=_instante(d, h), origem='app', aprovada=True)
             for d, h, t in marcas])
@@ -711,14 +717,19 @@ class TetoViraAvisoPortasTest(TestCase):
             with self.subTest(caso='V3' if troca else 'V4'):
                 colab, (e, s) = self._colab_sem_ata(
                     tipo_noite, 'Vivo R4/R5', cpf, {D: noite, amanha: dia if troca else noite},
-                    ((D, '17:30', 'E'), (amanha, '06:30', 'S')))
+                    ((D, '17:30', 'E'), (amanha, '06:30', 'S')),
+                    troca=(amanha, tipo_dia) if troca else None)
                 if troca:
-                    a = EscalaColaborador.objects.get(colaborador=colab)
-                    a.data_fim = D
-                    a.save(update_fields=['data_fim'])
-                    b = EscalaColaborador.objects.create(colaborador=colab, posto=a.posto, tipo_escala=tipo_dia,
-                                                         ativa=True, data_inicio=amanha)
-                    CelulaDia.objects.filter(colaborador=colab, data=amanha).update(escala_geradora=b)
+                    a = EscalaColaborador.objects.get(colaborador=colab, tipo_escala=tipo_noite,
+                                                     data_inicio=D, data_fim=D)
+                    b = EscalaColaborador.objects.get(colaborador=colab, tipo_escala=tipo_dia,
+                                                     data_inicio=amanha, data_fim=None)
+                    celula_noite = CelulaDia.objects.get(colaborador=colab, data=D)
+                    celula_dia = CelulaDia.objects.get(colaborador=colab, data=amanha)
+                    self.assertEqual((celula_noite.trabalha, celula_noite.dna['marcos'], celula_noite.escala_geradora_id),
+                                     (True, noite, a.pk))
+                    self.assertEqual((celula_dia.trabalha, celula_dia.dna['marcos'], celula_dia.escala_geradora_id),
+                                     (True, dia, b.pk))
                 vivo, turnos, alimentacao = self._vivo_com_julgamento(colab, _instante(amanha, '06:31'))
                 esperado = [(D, e, None, True), (amanha, None, s, False)] if troca else [(D, e, s, False)]
                 self.assertEqual(_forma(turnos), esperado)
```

## Conferência da entrega

- HEAD conferido em `fe199a8c27298aa50af4ff9156e75be2c43be2a1`.
- `git diff --check` retornou rc 0.
- AST válido nos dois arquivos, com 62 métodos de teste preservados. [nao verificado]
- Busca por `__pycache__` e `.pyc` nos diretórios autorizados retornou vazia.
- Django, suite e mutantes [nao verificado], conforme restrição do brief. [nao verificado]

**LEI-AKITA** — origem `app/ponto/tests/test_o142_turno_invariante_na_janela.py:383,702` e `app/ponto/tests/test_teto_vira_aviso.py:602,719`. Testemunhas conferidas pelo código do cenário. Leitores e escritor preservados em `app/ponto/services/espelho.py:1298`, `app/relatorios/cartao_pela_celula.py:37`, `app/ponto/turnos.py:2405` e `app/escala/signals.py:34-76`. Juízes novos = 0.

Construção concluída. Certificação pelo Code e opus [nao verificado].

## 19/12 09:29 · sessao c87f17c736b0 · SELOS-LENTOS-CENSO-300 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: preservar HOME vazio no protocolo do forno e reconferir a paridade | onde: bin/tests/test_censo_antes_da_vaga.sh:497

## 1. Limpeza de chamadas.log

**Preservada a prova dos recibos.**

- `_base_aval` elimina os recibos anteriores e fabrica três provas novas. `_PROVA_N` continua crescente, garantindo PID distinto por chamada. O juiz seleciona as linhas pela chave obra, papel, hash e PID. `bin/tests/test_censo_antes_da_vaga.sh:666-705`, `bin/disjuntor.py:3651-3671`.
- As negativas por ausência de ini, ausência de fim, rc 75 e fim fora da janela continuam fabricando seus próprios registros e exigindo o motivo específico da recusa. `bin/tests/test_censo_antes_da_vaga.sh:1036-1061`.
- Os mutantes dessas verificações continuam expostos aos respectivos desvios dentro da mesma execução de `casos_aval_rc`. A limpeza ocorre antes dessa sequência e depois dela. `bin/tests/test_censo_antes_da_vaga.sh:986`, `:1472`, `:2548-2553`.

**FILA 1 — Fraqueza anterior da asserção `linha-abertos`.**

Contraexemplo concreto. A fixture `_PROVA_PAPEL=construtor` produz uma ini que poderia permanecer no histórico da base. Caso `casos_linha` rodasse posteriormente no mesmo lote, essa tentativa entraria na contagem. A limpeza agora a elimina. Entretanto, a asserção procura somente o rótulo da medida e aceitaria tanto o resultado 0 quanto 1. `bin/tests/test_censo_antes_da_vaga.sh:679-681`, `:1046`, `:1472`, `:1907`, `bin/disjuntor.py:4689-4700`.

As duas medidas seguintes conservam históricos próprios e exigem números exatos. Nenhuma perda de prova dos seis mutantes de `casos_linha` foi identificada pela leitura. O motivo efetivo da morte individual desses seis nas duas baterias é [nao verificado]. `bin/tests/test_censo_antes_da_vaga.sh:1916-1970`.

## 2. HOME e protocolo do forno

Os índices avançaram conjuntamente.

| Campo | Base | Candidata |
|---|---:|---:|
| HOME | Ausente | 5 |
| Senha | 5 | 6 |
| Quantidade de argumentos | 6 | 7 |
| Início de argv | 7 | 8 |
| Total de campos | 9 + argc | 10 + argc |

A serialização, a validação, o desempacotamento e `sys.argv` são coerentes. `bin/tests/test_censo_antes_da_vaga.sh:443-451`, `:464`, `:502`, `:538`, `x_1_diff.patch`.

As três chamadas de medida recebem o HOME fabricado e a pasta de sessões correspondente. Suas asserções aferem as medidas do censo. `bin/tests/test_censo_antes_da_vaga.sh:1898-1908`, `:1942-1947`, `:1966-1970`.

**BLOQUEIA 1 — HOME exportado vazio perde a equivalência entre origem e forno.**

Contraexemplo concreto.

- Com `HOME=""` exportado, a origem executa `python3` com HOME presente e vazio.
- `_pede` serializa uma string vazia.
- O filho do forno remove HOME do ambiente e somente o repõe quando o valor é verdadeiro.

O resultado é HOME ausente no forno e HOME vazio na origem. A base herdava o ambiente do forno nesse cenário. Isso viola a equivalência declarada para o HOME do chamador. `bin/tests/test_censo_antes_da_vaga.sh:222`, `:497-500`, `:529-538`.

Para HOME exportado e não vazio, a passagem está correta. A ocorrência de HOME vazio na VM é [nao verificado].

## 3. `_foto` e `_ficha`

**Equivalência preservada.**

O prefixo calculado por diretório produz as mesmas chaves relativas.

| Entrada | Chave nas duas versões |
|---|---|
| Arquivo na raiz | `arquivo` |
| Arquivo oculto | `.oculto` |
| Arquivo aninhado | `pasta/arquivo` |
| Link para diretório | Nome relativo do link |

`os.walk`, `ds + fs`, `lstat`, os atributos recolhidos e a classificação pelo pertencimento a `ds` continuam iguais. A conferência de presença, modo e conteúdo permanece depois da restauração. `bin/tests/test_censo_antes_da_vaga.sh:241-249`, `:292-331`, `x_1_diff.patch`.

## 4. Inventário e força das asserções

Conferido na candidata.

- 8 origens. `bin/tests/test_censo_antes_da_vaga.sh:2220-2227`.
- 8 controles. `bin/tests/test_censo_antes_da_vaga.sh:2236-2241`.
- 168 declarações de mutantes, com 168 nomes distintos. `bin/tests/test_censo_antes_da_vaga.sh:2260-2567`.
- 4 lotes, conferência de 184 recibos e inventário por classe. `bin/tests/test_censo_antes_da_vaga.sh:33-34`, `:140-158`.
- Teto de 420 s. `bin/suite_impacto_host.sh:25-27`.

O diff fornecido preserva as asserções e os textos de FALHA. O executor continua exigindo marca de FALHA e rejeitando PREPARO ou EXECUTOR como morte válida de mutante. `x_1_diff.patch`, `bin/tests/test_censo_antes_da_vaga.sh:2244-2258`.

A cópia disponibilizada está sem metadados Git acessíveis. A comparação independente com o objeto da base e a identidade integral dos demais arquivos são [nao verificado].

## 5. Medida A/B e mutantes do selo

| Variante | Relógio | RC | Mutantes vermelhos |
|---|---:|---:|---:|
| Base | 290,5 s | 0 | 168 |
| Candidata | 277,2 s | 0 | 168 |

**A candidata ficou 142,8 s abaixo do teto de 420 s**, com redução de 13,3 s sobre a base, aproximadamente 4,6%. A folga observada perante 300 s foi de 22,8 s. A estabilidade dessa margem em outras rodadas é [nao verificado]. `x_4_medida_e_mutantes.txt:1-12`.

| Mutante | Julgamento |
|---|---|
| M1 — Unidade omitida | **Morte correta.** Anti-vacuidade acusou exatamente 183 unidades e sete origens. Durou 534,6 s na execução fornecida. `x_4_medida_e_mutantes.txt:3`, `:13-15`, `bin/tests/test_censo_antes_da_vaga.sh:157-158`. |
| M2 — Cópia contaminada | **Morte correta.** A exceção em `_confere` derrubou o lote como EXECUTOR, com zero mutantes vermelhos contabilizados. `x_4_medida_e_mutantes.txt:16-23`, `bin/tests/test_censo_antes_da_vaga.sh:304-309`, `:331`. |
| M3 — Histórico misturado | **Morte correta.** A mistura atingiu `linha-consumo-unico-sem`. O controle apresentou zero falhas. O RC 3 é o encerramento convencional de SO_CASOS. `x_4_medida_e_mutantes.txt:24-30`, `bin/tests/test_censo_antes_da_vaga.sh:1967`, `:2214-2216`. |

**FILA 2 — Execução de M3 pelo forno ainda sem prova.**

O contraexemplo está na própria porta `SO_CASOS`, que termina antes de `_acende_forno` e `_FORNO=1`. O resultado fornecido comprova a falha numérica do M3. A execução específica pelo forno, afirmada em x_2, permanece [nao verificado]. `bin/tests/test_censo_antes_da_vaga.sh:233`, `:2214-2228`.

**Veredito:** corrigir a representação de HOME vazio antes do verde da c1b. O orçamento de 420 s foi cumprido na candidata medida. `bin/tests/test_censo_antes_da_vaga.sh:497-500`, `x_4_medida_e_mutantes.txt:1`.

## 19/12 09:24 · sessao c58c570c9c5e · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: vermelho | proximo: corrigir os dois cenários e repetir o controle | onde: app/ponto/tests/test_o142_turno_invariante_na_janela.py:701 e app/ponto/tests/test_teto_vira_aviso.py:718.

## 1. F1 — Por que desaparece a entrada de 20/10?

O **espelho** devolve a lista vazia. A autoridade conserva `(20/10 23:00, None)`, conforme x_4_diagnostico.txt:1-2.

A sequência causal é esta.

- O teste congela o relógio em 25/11, mas passa `fim` como argumento `hoje` do espelho. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:675,701`.
- O espelho, com `periodo_exato=True`, calcula `vis_fim = ate_ontem(apur_fim, hoje=hoje)`. `app/ponto/services/espelho.py:1298`.
- `ate_ontem` devolve `min(data_fim, hoje - timedelta(days=1))`. A competência termina artificialmente em **19/10**. `app/relatorios/cartao_pela_celula.py:37-39`.
- A autoridade recebe esse limite reduzido. O motor exclui o período cujo dia da jornada ultrapassa `data_fim`. `app/ponto/services/espelho.py:1302`, `app/ponto/motor_calculo_v2.py:2715-2716`.

Em 13/10, a entrada permanece dentro do recorte artificial até 19/10. Por isso passa nas duas fontes. `x_4_diagnostico.txt:6-9`.

## 2. O que a competência 10 deve mostrar?

**Entrada aberta em períodos, acompanhada de alerta, com zero minutos trabalhados nesse período.**

- L-025 preserva a exibição da marcação original. L-085 atribui a jornada ao dia de início. L-088 determina que o furo fica em aberto, sujeito a pergunta. `app/docs/LEIS.md:76,119,122`.
- O corte R3 determina a indicação «Em aberto», com a soma dos pares fechados. `app/docs/PROMPTS.md:376-378`.
- O contrato x_2, F1, exige expressamente a entrada aberta na competência 10.
- O adaptador materializa `(entrada, None)` e registra a anomalia. O motor mantém o período aberto com o alerta de saída faltante. `app/ponto/adaptador_motor.py:61-81`, `app/ponto/motor_calculo_v2.py:3044-3049`.

Na competência 11, a saída órfã gera anomalia sem gerar período trabalhado. O diagnóstico confirma a atribuição da órfã ao dia 21/10. `app/ponto/adaptador_motor.py:61-69`, `x_4_diagnostico.txt:4-5`.

O aviso C9 do par separado aparece na consulta ampla. Seu leitor exige que sobrevivam a entrada aberta e a saída órfã, podendo excluir o par quando a competência contém somente uma das peças. `app/ponto/turnos.py:189-222`, contrato x_2.

**Leitores afetados pelo recorte:**

| Leitor | Constatação pelo código |
|---|---|
| Folha | Apura a competência integral e conta os períodos abertos. `app/ponto/services/fechamento.py:859-870,1272-1278`. |
| Espelho | A chamada normal recebe o dia do relógio. `app/ponto/views.py:102,162`. |
| Cartão | Usa o dia civil do instante e encaminha esse dia ao espelho. `app/relatorios/pdf_espelho.py:186-196,239-259`. |
| Pergunta | O emissor retroativo lê os turnos históricos diretamente. `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:88-110,151-168`. |

A perda demonstrada decorre da data fornecida pelo teste. Perda efetiva de batida, emissão de pergunta ou valor mensal em produção [nao verificado]. [nao verificado]

## 3. Origem do comportamento

O recorte em ontem **já existe na main**. O x_5, diff integral contra a main, não contém alterações nos três sítios responsáveis pelo recorte e pela exclusão do período.

- `app/relatorios/cartao_pela_celula.py:37-39`.
- `app/ponto/services/espelho.py:1295-1304`.
- `app/ponto/motor_calculo_v2.py:2715-2716`.

Isso alcança qualquer jornada atribuída ao último dia quando se fornece `hoje=fim`. Uma competência passada consultada com o relógio correto inclui o último dia.

O x_5 também mostra que o helper `_confere_financeiro`, introduzido anteriormente na obra, já usava `hoje=fim`. Sua asserção examinava somente pares fechados, deixando escapar a perda da entrada aberta. A n1x tornou o defeito do cenário visível ao exigir a lista integral de períodos. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:383-387,701-705`.

## 4. V3 — Quem reescreve a célula?

O escritor é `regenerar_celulas_vinculo`, acionado sincronamente pelo `post_save` de `EscalaColaborador`. `app/escala/signals.py:18-76`.

A ordem atual do V3 explica o diagnóstico.

1. O helper cria A sem término e grava as células com DNA v1. `app/ponto/tests/test_teto_vira_aviso.py:602-621`.
2. O teste encerra A com `a.save(update_fields=['data_fim'])`. `app/ponto/tests/test_teto_vira_aviso.py:715-718`.
3. A regeneração recompõe D pelo template noturno, que contém intervalo 01:00–02:00. `app/ponto/portas/celula.py:341-357`, `app/ponto/tests/test_teto_vira_aviso.py:505-510`.
4. D+1 fica sem cobertura, pois B ainda não existe. A regeneração grava `trabalha=False` e DNA sem marcos. `app/ponto/portas/celula.py:290-333`.
5. O teste cria B e altera somente `escala_geradora` de D+1. `app/ponto/tests/test_teto_vira_aviso.py:719-721`.

Isso explica precisamente o DNA v2 regenerado de D e os marcos ausentes de D+1 em x_4_diagnostico.txt:10-11. V4 conserva o vínculo contínuo e não executa essa alteração de vigência. `app/ponto/tests/test_teto_vira_aviso.py:712-721`.

**O produto está correto na leitura observada.** A L-020 admite regeneração por correção cadastral. O leitor recolhe os quatro marcos efetivamente armazenados e o turno vivo seleciona a classe de cada dia. `app/docs/LEIS.md:71`, `app/escala/utils.py:173-182`, `app/ponto/turnos.py:2397-2405`.

## 5. Classificação e curas propostas

### F1 — CENÁRIO

Corrigir a data do relógio nas duas chamadas do espelho, em `app/ponto/tests/test_o142_turno_invariante_na_janela.py:383,701`.

```python
agora = timezone.now()
espelho = espelho_do_colab(
    colab, timezone.localdate(agora), ini, fim,
    agora=agora, periodo_exato=True,
)
```

Preservar as asserções de pertencimento, carimbo, identidade e períodos. M1 e M2 continuam confrontados por F1 e F2. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:690-709`, contrato x_2.

### V3 — CENÁRIO

Preparar as vigências definitivas de A e B antes de gravar o DNA das células e as batidas.

Em `_colab_sem_ata`, acrescentar o argumento opcional `troca=None` e ajustar a criação dos vínculos. `app/ponto/tests/test_teto_vira_aviso.py:602-616`.

```python
ec = EscalaColaborador.objects.create(
    colaborador=colab, posto=posto, tipo_escala=tipo,
    ativa=True, data_inicio=min(marcos_por_dia),
    data_fim=troca[0] - UM_DIA if troca else None,
)
ec_b = ec
if troca:
    ec_b = EscalaColaborador.objects.create(
        colaborador=colab, posto=posto,
        tipo_escala=troca[1], ativa=True,
        data_inicio=troca[0],
    )
```

No laço existente de células, fornecer a geradora correspondente na data.

```python
dono = ec_b if troca and dia >= troca[0] else ec
```

Usar `dono` em `escala_geradora`. Na chamada do cenário, passar `troca=(amanha, tipo_dia) if troca else None` e retirar o bloco posterior de alteração da vigência. `app/ponto/tests/test_teto_vira_aviso.py:612-616,712-721`.

Preservar integralmente as asserções de V3 e V4. Alterar somente o gabarito da pausa deixaria D+1 sem DNA diurno, descaracterizando o caso V3. `app/ponto/tests/test_teto_vira_aviso.py:723-730`.

**Mutantes:** nenhuma das duas curas exige perder cobertura de M1–M9. V3 conserva a prova contra M7 e M8, com D noturno e D+1 realmente diurno. V4 conserva a prova contra M9. Contrato x_2 e `app/ponto/tests/test_teto_vira_aviso.py:723-730`. Execução dos mutantes após as curas [nao verificado].

## 6. Há pergunta de lei?

**Não há pergunta de lei necessária para resolver esses dois vermelhos.**

F1 está determinado pelas L-025, L-085, L-088, R3 e pelo contrato F1. V3 está determinado pela L-020, L-132 e pelo contrato V3. `app/docs/LEIS.md:71,76,119,122,155`, `app/docs/PROMPTS.md:376-378`.

O lastro local da CLT e da CCT consultado trata dos parâmetros financeiros, incluindo duração, tolerância e adicional noturno. `app/core/regua_cct.py:38-50,129-150`. Leitura integral dos diplomas externos [nao verificado].

As duas curas propostas são de cenário. Seu resultado verde permanece [nao verificado]. [nao verificado]

## 19/12 09:24 · sessao a42cb4bfe7a3 · - · - · origem=Ronald (tmux)

**F1 — CENÁRIO.** O espelho recebe `hoje=fim` no teste (`app/ponto/tests/test_o142_turno_invariante_na_janela.py:701`). Isso reduz o fim efetivo da consulta para 19/10 (`app/ponto/services/espelho.py:1295-1304`, `app/relatorios/cartao_pela_celula.py:37-39`). O motor exclui a jornada de 20/10 pela guarda `data_jornada > data_fim` (`app/ponto/motor_calculo_v2.py:2713-2716`). A jornada de 13/10 permanece dentro do recorte.

Cura proposta na linha 701, preservando todas as asserções:

```python
agora = timezone.now()
espelho = espelho_do_colab(
    colab, timezone.localdate(agora), ini, fim,
    agora=agora, periodo_exato=True,
)
```

O helper anterior apresenta o mesmo erro na linha 383, mas conferia apenas períodos fechados nas linhas 385-387. A guarda do produto antecede a obra, conforme ausência dos arquivos `espelho.py`, `cartao_pela_celula.py` e `motor_calculo_v2.py` no diff integral x_5.

**Regra.** A abertura deve ser conservada como `(E, None)`, acompanhada de anomalia, sem minutos trabalhados inventados. A órfã produz anomalia, sem período próprio (`app/ponto/adaptador_motor.py:36-50,61-82`, `app/ponto/motor_calculo_v2.py:3044-3049`). Fundamentos:

- L-025, exibição da marcação crua (`app/docs/LEIS.md:76`).
- L-073, teto temporal pelo instante ou fato encerrado (`app/docs/LEIS.md:102`).
- L-085, pertença ao dia de início (`app/docs/LEIS.md:119`).
- L-088, furo como pergunta em aberto (`app/docs/LEIS.md:122`).
- L-133, entrada aberta gera pergunta ao supervisor (`app/docs/LEIS.md:156`).
- Corte R3, dia ímpar declarado em aberto (`app/docs/CORTES.md:465`).
- CLT art. 74 §2, registro do ocorrido, referência local em `app/ponto/tests/test_o280_bateria_da_lei.py:491,528`.
- CCT, registro de início e término, resumos locais em `app/docs/LEIS.md:650,696`. Textos integrais externos [nao verificado].

**Leitores.** O espelho normal usa o relógio do ato (`app/ponto/views.py:101-102,157-164`), e o PDF usa o dia civil real (`app/relatorios/pdf_espelho.py:186-196,243,258-259`). A folha conta períodos abertos na apuração própria (`app/ponto/services/fechamento.py:1272-1278`). A emissão retroativa de turno aberto lê diretamente o turno e sua entrada (`app/ponto/management/commands/emitir_turno_aberto_retroativo.py:88-110,128,151-168`). A fábrica só reconhece travessia resolvida com ambas as pontas (`app/chamados/services/disputa_emissao.py:802-814,874-894`). A perda efetiva em produção ou o nascimento da pergunta específica estão [nao verificado].

A correção mantém os controles de F1/F2 (`app/ponto/tests/test_o142_turno_invariante_na_janela.py:690-705`). Nenhum mutante precisa perder sua cobertura por essa alteração. Execução dos mutantes [nao verificado]. O contrato x_2 e as leis acima respondem ao caso, dispensando pergunta de lei.

## 19/12 09:23 · sessao 8aa15a96b947 · - · - · origem=Ronald (tmux)

**F1 — CENÁRIO.**

- O espelho devolve `[]` por receber `hoje=fim` em `app/ponto/tests/test_o142_turno_invariante_na_janela.py:701`, embora o relógio esteja congelado em 25/11 (`:675`).
- `app/ponto/services/espelho.py:1295-1304` calcula `vis_fim=ate_ontem(apur_fim, hoje=hoje)`. A função devolve `min(data_fim, hoje − 1 dia)` (`app/relatorios/cartao_pela_celula.py:37-39`). A competência 10 passa a terminar dia 19, e `app/ponto/motor_calculo_v2.py:2715-2716` exclui o período cuja jornada pertence ao dia 20. Dia 13 permanece dentro desse recorte.
- A competência 10 deve conservar `(E, None)` mais a anomalia, sem duração trabalhada. A competência 11 recebe a S órfã como anomalia, sem período. L-026, L-085, L-088 (`app/docs/LEIS.md:77,119,122`), contrato x_2 F1 e `app/ponto/adaptador_motor.py:61-81`, `app/ponto/motor_calculo_v2.py:3044-3049`.
- A folha usa o fim integral (`app/ponto/services/fechamento.py:859-870,991-994`). Tela, PDF e API normalmente recebem o dia do relógio (`app/ponto/views.py:102,162`, `app/relatorios/pdf_espelho.py:186-196,239-244`, `app/api/views.py:1296-1305`). O cartório lê janela própria e emite segundo a ata (`app/ponto/services/cartorio.py:1361-1379,2149-2165`). Perda real em produção [nao verificado].
- Herança da main. x_5 não modifica `espelho.py`, `cartao_pela_celula.py` nem `motor_calculo_v2.py`. O recorte exclui qualquer jornada do último dia quando `hoje=fim`, inclusive fechada. Para competência passada com relógio real, o recorte inclui o último dia.
- Cura única, corrigir o relógio do cenário em `app/ponto/tests/test_o142_turno_invariante_na_janela.py:701` e na chamada equivalente do helper `:383`:

```python
agora = timezone.now()
espelho = espelho_do_colab(
    colab, timezone.localdate(agora), ini, fim,
    agora=agora, periodo_exato=True,
)
```

Preserva as asserções e elimina a comparação de períodos distintos. Nenhum mutante previsto perde sua asserção, em especial M1/F1 e M2/F2 (`x_2`, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:690-705`). Execução dos mutantes [nao verificado].

O F1 não exige pergunta de lei. O contrato determina a resposta e as leis citadas sustentam o recorte, a atribuição ao dia inicial, a exibição da marca e o furo. L-025 e L-037/038 (`app/docs/LEIS.md:76,87-88`) reforçam a exibição pelo período pedido. A correção trata exclusivamente da data fornecida ao leitor.

## 19/12 09:22 · sessao 35d92210c241 · - · - · origem=Ronald (tmux)

**V3 — CENÁRIO.** O `a.save(update_fields=['data_fim'])` dispara a regeneração síncrona das células apenas na troca V3. V4 mantém o vínculo contínuo. `app/ponto/tests/test_teto_vira_aviso.py:712-721`, `app/escala/signals.py:18-32,34-76`.

A regeneração reescreve D pelo template noturno com intervalo 01:00–02:00 e transforma D+1 em dia sem marcos, pois B ainda não existe. Criar B e atualizar apenas `escala_geradora` deixa o DNA de D+1 incorreto. Isso corresponde ao diagnóstico x_4. `app/ponto/portas/celula.py:290-357`, `app/ponto/management/commands/gerar_celulas.py:73-113`, `app/ponto/tests/test_teto_vira_aviso.py:505-510`.

O leitor está correto ao transmitir os quatro marcos existentes no DNA e selecionar a classe pela jornada de cada dia. A regeneração por correção cadastral é prevista pela L-020. `app/escala/utils.py:173-182`, `app/ponto/turnos.py:2397-2405`, `app/escala/servico_jornada.py:104-112`, `app/docs/LEIS.md:71`.

**Cura proposta:** ajustar `_colab_sem_ata` para receber a troca opcional `(data, tipo)`, criando A com sua vigência final e B antes de montar as células e inserir as batidas. Cada célula recebe sua geradora e seus marcos respectivos. Remover a alteração posterior de vigência no caso V3. Preservar todas as asserções. `app/ponto/tests/test_teto_vira_aviso.py:603-621,712-730`.

M7 e M8 continuam confrontados pelo DNA noturno de D com o vínculo vigente diurno. M6 também é confrontado pelo DNA verdadeiramente diurno de D+1. M9 permanece coberto por V4. Nenhum mutante precisa perder cobertura com a cura proposta. Execução dos mutantes [nao verificado].

## 19/12 09:20 · sessao d6be870a9cb9 · REGISTRO-LIMPO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | proximo: corrigir emissao e reconhecimento da fronteira, repetir RED/verde e bateria de host | onde: bin/gerar_backlog.py:107

## Bloqueios

**B1 — O gerador consegue publicar um BACKLOG que ele próprio recusará na geração seguinte.**

Contraexemplo: `pergunta='primeira\nsegunda'`, `arquivo='a\nb.py'` ou `impressao='linha1\nlinha2'`. O registro aceita esses valores, a emissão conserva a quebra de linha e o documento seguinte contém um sítio repartido em duas linhas. A primeira geração termina normalmente. A segunda encontra fronteira inconclusiva e recusa. `app/core/juizes.py:382–387`, `bin/gerar_backlog.py:125–128`, `bin/gerar_backlog.py:167–170`, `bin/gerar_backlog.py:192–204`.

**B2 — Uma linha manual pode ser consumida como sítio técnico. O tripwire antigo também perde cobertura neste caso.**

Na fixture do selo, retire a última linha técnica `PORT-01`, conserve o saldo declarado e coloque imediatamente depois do cabeçalho uma linha escrita pela sessão:

```text
| PORT-01 | **smoke** | nota manual <!-- ORDEM-VIVA-TOPO: O999 --> | `a.py` :: `nota` |
```

O ID, o portão e o saldo conferem. A fronteira engloba a linha manual, que desaparece na substituição. Se essa for a única ocorrência de `ORDEM-VIVA-TOPO`, o tripwire removido impediria a escrita. A guarda nova permite a perda. `bin/tests/test_prompt_virou_item.sh:85–105`, `bin/gerar_backlog.py:118–138`, `bin/gerar_backlog.py:197–204`, anexo x_1.

**B3 — A guarda da cauda aceita tabela técnica excedente e recusa linha inequivocamente manual.**

- Acrescente uma segunda tabela `PORTAS` da fixture com dois espaços finais no cabeçalho de sítios e na linha `PORT-01`. A comparação literal e o `fullmatch` deixam passar a tabela excedente, que permanece na cauda.
- Acrescente somente a linha manual `| O997 | **ABERTA** | obra | `​`` `a.py` :: `nota` ``​` |`. O regex da cauda também a reconhece como sítio, embora o ID e o portão sejam impossíveis na emissão técnica. A regeneração recusa uma fronteira que o saldo já delimitou.

O selo exercita a tabela excedente com formatação idêntica à original. As duas variantes escapam dessa prova. `bin/gerar_backlog.py:53–62`, `bin/gerar_backlog.py:107`, `bin/gerar_backlog.py:133–138`, `bin/gerar_backlog.py:166`, `bin/tests/test_prompt_virou_item.sh:167–180`.

## Fila

**F1 — Colisão de IDs entre famílias.** `tela` e `tela-extra` produzem ambas `TELA-01`. A geração seguinte aceita as duas. O inventário deixa de resolver automaticamente a referência pelo ID duplicado. A fórmula de identificação é anterior à cura. `bin/gerar_backlog.py:118–128`, `bin/gerar_backlog.py:154–166`, `bin/gerar_inventario.py:380–393`.

**F2 — Delimitadores Markdown.** Um arquivo `a|b.py` adiciona uma barra vertical sem escape à célula. Crases internas também podem interferir na apresentação. O reconhecimento da fronteira aceita esses caracteres. A emissão já apresentava esse comportamento na base. `bin/gerar_backlog.py:107`, `bin/gerar_backlog.py:167–170`, anexo x_1.

**F3 — Leitores ainda reconhecem marcadores por substring.** Uma citação de `OBRAS:INICIO` seguida de outra de `OBRAS:FIM`, antes da janela estrutural, faz o hook ler o trecho errado. A raspagem do topo tem problema equivalente. A cura conserva essas citações e, consequentemente, conserva o problema preexistente dos leitores. `bin/hook_stop_fila1.py:266–284`, `bin/gerar_backlog_topo.py:13–16`, `bin/rc_sem_colher.py:704–707`, `bin/interrompidas_estado.py:94–96`.

## Demais respostas

**Registro vazio e regeneração.** `PENDENTES={}` produz total zero, aceito pela fronteira. Uma família vazia é omitida. A repetição exata de família fica excluída pelas chaves do dicionário e pela composição de `ORDEM`. Barras e crases em campos de uma linha são aceitas pelo regex. Um BACKLOG existente de zero bytes provoca recusa. `bin/gerar_backlog.py:83–138`, `bin/gerar_backlog.py:154–179`.

**Chamadores e pouso.** A busca encontrou a entrada CLI e a chamada pelo selo. Hook, handoff, fabricante e publicação leem o documento existente. A recusa preserva o arquivo e deixa o saldo anterior disponível a esses consumidores. `bin/gerar_backlog.py:192–213`, `bin/tests/test_prompt_virou_item.sh:133–139`, `bin/handoff_sessao.sh:58–74`, `bin/fabricante_alvo.py:238–253`, `bin/relato.sh:39,240`. Chamadores externos, cron instalado e efeito efetivo no deploy [nao verificado].

**Selo.** O x_4 comprova RED com oito falhas, verde dos cinco casos e morte dos cinco mutantes pelos motivos exigidos. O código confere os motivos das falhas e executa a regeneração em diretório temporário. Os casos B1–B3 continuam descobertos. `bin/tests/test_prompt_virou_item.sh:119–259`.

**Bateria de host.** O selo entra pelo glob `test_*.sh`, e alterações em `bin/` acionam a seleção da bateria. `bin/suite_impacto_host.sh:16–19,437`, `bin/suite_impacto.py:199–218`, `bin/regua.sh:138–145`. Execução integral da bateria [nao verificado].

**Tripwire antigo.** O incidente original, com o marcador acima da janela OBRAS, fica coberto pela igualdade integral do prefixo e pelo veredito explícito do hook na fixture. Permanece o contraexemplo B2. `bin/gerar_backlog.py:197–201`, `bin/tests/test_prompt_virou_item.sh:73–84,205–212`.

**Prova sobre a cópia do vivo.** O x_4 registra saldo 242, prefixo e cauda iguais, e segunda geração idêntica. Isso confirma a preservação naquele documento. `bin/gerar_backlog.py:197–204`. O x_4 não apresenta o veredito do hook sobre essa cópia [nao verificado].

Inspeção somente leitura. Identidade Git da cópia e nova execução independente dos testes [nao verificado]. [nao verificado]

## 19/12 09:15 · sessao c68c8d600d94 · APP-MENSAGENS-MSG-0 · construtor · origem=Code

RESUMO: achado 1 | proximo: Code certificar RED, GREEN, mutantes e suite | onde: app/ponto/tests/test_envio_justificativa_unico.py:386

## 1. Cura aplicada [nao verificado]

O cenário web com entrada agora emite a cobrança pelo cartório real e comprova, antes do POST:

- Célula do DIA julgada e cobrança `batida_ausente` viva, vinculada pelo PK à célula. `app/ponto/tests/test_envio_justificativa_unico.py:397-404`.
- Pergunta `orfao_14h` identificada por `PerguntaDisputa.do_fato`, vinculada à cobrança e ainda não materializada. `app/ponto/tests/test_envio_justificativa_unico.py:405-406`.
- Disputa aberta, com chamado pai existente e vivo. `app/ponto/tests/test_envio_justificativa_unico.py:407-413`.
- Eleição da cobrança pelo C8. `app/ponto/tests/test_envio_justificativa_unico.py:417`.

## 2. Diferenças em relação a x_1

- Confirmado o caminho de emissão pelo cartório, seguido pelo repasse real da cobrança à disputa. `app/ponto/services/cartorio.py:2159-2165,2226-2229`, `app/ponto/management/commands/detectar_ausencias.py:786-787,824-831`.
- Acrescentadas as verificações explícitas do PK da célula, do estado vivo do pai e da eleição pelo C8. `app/ponto/tests/test_envio_justificativa_unico.py:404,412,417`.
- Tornado obrigatório o argumento `esperados` no helper compartilhado. Cada R13 fornece explicitamente os PKs esperados. `app/ponto/tests/test_envio_justificativa_unico.py:368,426,464-471`.

## 3. Preservação do contrato

| Cenário | Identidades exigidas |
|---|---|
| Web com entrada e cobrança | Origem, cobrança e pai da disputa. `:395-423` |
| App e web sem entrada, com cobrança | Origem e cobrança. `:415-423` |
| R13 sem cobrança | Origem antes do envio, origem e envelope após o primeiro envio e após o complemento. `:453-473` |

Referências da tabela em `app/ponto/tests/test_envio_justificativa_unico.py`.

A comparação integral da origem encerrada e a conservação dos quatro estados terminais permanecem exigidas nos 24 subTests. `app/ponto/tests/test_envio_justificativa_unico.py:375-378,390-391,438-439`, `app/chamados/catalogo/motor.py:30-31`.

## 4. RED-CERTO

**Mutante do cenário:** retirar a chamada a `julgar_celula` no ramo com entrada. O RED esperado é a ausência da lavra ou da cobrança real exigida antes do POST. `app/ponto/tests/test_envio_justificativa_unico.py:397-403`.

**Mutante de identidade:** introduzir um chamado adicional durante o envio. O PK excedente deve reprovar a comparação posterior. `app/ponto/tests/test_envio_justificativa_unico.py:384,421-426`.

Pela leitura, nenhum dos quatro mutantes de produto da c15 perde cobertura.

| Mutante | Verificação que deve reprová-lo |
|---|---|
| M1 — Remover a exigência de origem viva da recusa | Sucesso dos dois R13. `:369` |
| M2 — Suprimir a recusa de origem viva divergente | Recusa e estado preservado no R8/E4. `:343-346` |
| M3 — Sobrescrever a origem encerrada | PK original preservado. `:375` |
| M4 — Suprimir o apontamento para J | Ponteiro da cobrança igual ao PK de J. `:376` |

Referências em `app/ponto/tests/test_envio_justificativa_unico.py`. Morte dos mutantes e RED em execução [nao verificado].

## 5. Entrega

- Diff restrito ao arquivo autorizado, com 36 adições e 7 remoções. `app/ponto/tests/test_envio_justificativa_unico.py:368-474`.
- AST válida, compilação em memória e `git diff --check` aprovados. Comparação estrutural confirmou a preservação das asserções preexistentes, com fortalecimento das comparações por identidade. `app/ponto/tests/test_envio_justificativa_unico.py:368-474`.
- Django, RED, GREEN, suite, Ruff e ocorrência em produção [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=app/ponto/tests/test_envio_justificativa_unico.py, testemunha=cartório e `PerguntaDisputa.do_fato` (:397-405), RED=R13 web com entrada, quem-mais-le=0, juizes novos=0, padrao=escritor unico.

## 19/12 09:12 · sessao 0b20edccad17 · ABONO-LE-O-CATALOGO · construtor · origem=Code

RESUMO: verde 2 | proximo: Code executar RED-CERTO e conferir M1 a M10 | onde: app/ponto/tests/test_abono_le_catalogo.py:217, app/relatorios/tests/test_lavratura_parcial.py:140.

### Alterações

Os dois cenários agora usam o par único 15h–19h, com comentário da conta dos 240 minutos trabalhados. Todos os esperados de x_1 conferem por leitura estática.

| Arquivo:linha | Esperado |
|---|---|
| `app/ponto/tests/test_abono_le_catalogo.py:225` | `(660, 240)` |
| `app/ponto/tests/test_abono_le_catalogo.py:230` | `4` |
| `app/ponto/tests/test_abono_le_catalogo.py:234` | `(0, 0, 0, 4)` |
| `app/relatorios/tests/test_lavratura_parcial.py:149` | `('suprime', 660, 240)` |
| `app/relatorios/tests/test_lavratura_parcial.py:152` | `(0, 4)` |
| `app/relatorios/tests/test_lavratura_parcial.py:161` | `(0, 4, 4)` |

### Conferência contra a base

- **Ata:** previsto factual de 660 minutos e realizado de 240 minutos. (`app/ponto/tests/test_abono_le_catalogo.py:40-42`, `app/ponto/turnos.py:736-754`)
- **SUPRIME:** previsto exigível, realizado para cumprimento e abono iguais a zero. (`app/ponto/services/dia_pago.py:430-444`)
- **Mensal e DiaPago:** 240 ÷ 60 = 4 horas trabalhadas. (`app/ponto/motor_calculo_v2.py:3058-3093`, `app/ponto/services/fechamento.py:1245-1251`, `app/ponto/services/dia_pago.py:197-210`)
- **Cartão:** saldo de +4 horas, pela subtração 4 − 0. (`app/relatorios/cartao_pela_celula.py:161-168,395-397`)

Nenhuma divergência encontrada nos valores propostos. F7c permanece intacto. (`app/ponto/tests/test_o280_bateria_da_lei.py:2086-2110`)

### RED-CERTO

| Mutante proposto | Asserção que deve falhar |
|---|---|
| Forçar `_suprimido = False` em `dia_pago.py:431` | Grade em `test_abono_le_catalogo.py:226` e previsto do DiaPago em `test_lavratura_parcial.py:152` |
| Suprimir a comprovação do previsto zero em `cartao_pela_celula.py:163-166` | Totais do cartão em `test_lavratura_parcial.py:161-163` |

As definições numeradas de M1 a M10 da a4 não foram localizadas na cópia nem no anexo fornecido. A sobrevivência individual desses mutantes está **[nao verificado]**.

### Verificação

- Sintaxe e par único conferidos por AST nos dois testes. [nao verificado]
- Edição restrita aos dois cenários autorizados, com todas as asserções preservadas.
- Django, suíte, RED efetivo e execução dos mutantes **[nao verificado]**. [nao verificado]

Sem commit e sem geração de bytecode. Certificação pendente do Code e do opus verificador. [nao verificado]

## 19/12 09:11 · sessao 160fb33a873a · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: achado 2 | proximo: Code executar RED-CERTO, suite e verificacao opus | onde: app/ponto/turnos.py:1568,2405

## 1. Entrega

As duas curas foram implementadas na cópia da base `5afe6847cc420aebcd635e09b43cfce4db80768e`.

- **Borda financeira:** o limite superior publicado pela autoridade da apuração passou a integrar a guarda do fecho com aviso. A recusa segue pelo caminho de separação existente. `app/ponto/turnos.py:1568-1577`.
- **Turno vivo:** a alimentação adicional de DNA passou a incluir exclusivamente os dias classificados por `turno_cruza_meia_noite`. O transporte dos donos continua pelo mapa de papéis. `app/ponto/turnos.py:2394-2409`.
- **Importação:** `ponto.janelas` depende da biblioteca padrão e importa `django.utils.timezone` localmente. Por leitura estática, a importação direta pode ser utilizada sem ciclo entre os apps. `app/ponto/janelas.py:1-20`, `app/ponto/turnos.py:42`.

Foram alterados os cinco arquivos autorizados. A única mudança de gabarito existente é a separação do par de 1.560 minutos terminado em D+2. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:651-673`.

**Conferências realizadas:** análise sintática AST dos cinco arquivos, `git diff --check` e verificação de aplicabilidade dos nove patches mutantes com `git apply --check`. Todas passaram.

**Pendente de certificação:** execução Django, RED na base, GREEN na cura, morte dos mutantes, contagens efetivas de consultas, suíte inteira e impacto financeiro por competência. [nao verificado] [nao verificado]

## 2. RED-CERTO

As falhas abaixo são previstas pela leitura do código. Todas as execuções estão [nao verificado].

| Caso | Falha esperada na base ou controle exigido | Teste | [nao verificado]
|---|---|---|
| F1 | O histórico fecha o par de 1.560 min. O teste exige as duas peças, E aberta na competência 10 e ausência de pagamento duplicado na 11. | `test_RED_F1_F2_aviso_respeita_carga_financeira_do_dia`, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:676` |
| F2 | O histórico fecha a mesma geometria no interior da competência. O teste exige separação também no recorte diário. | Mesmo teste, segundo cenário. | [nao verificado]
| F3 | Controle positivo de 26 h terminando em D+1. Deve fechar com aviso. | `test_RED_F3_F4_aviso_ate_o_instante_limite_da_carga`, `app/ponto/tests/test_teto_vira_aviso.py:131` |
| F4 | A base autoriza inclusive a saída um microssegundo além do limite financeiro. | Mesmo teste, terceira saída. | [nao verificado]
| F5 | O caso de 1.560 min em D+2 muda para separado. Os controles de 1.561 e 1.620 min preservam seus gabaritos. | `test_controle_limites_de_duracao_no_mesmo_segmento`, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:651` |
| V1 | A base deixa presença aberta, sugere S e pode gravar S/2. O teste cobra presença falsa, sugestão E e gravação E/1 nos dois kernels. | `test_RED_V1_diurno_acima_do_teto_grava_nova_entrada_nos_dois_kernels`, `app/api/tests/test_l030_batida_pela_porta.py:69` |
| V2 | O DNA diurno entra no mapa apesar de o template vigente ser noturno. O teste cobra fecho ordinário e presença falsa. | `test_RED_V2_V3_V4_V5_dna_do_turno_vivo_por_dia`, `app/ponto/tests/test_teto_vira_aviso.py:684` |
| V3 | Controle de separação de 780/732 min na troca de dono para o diurno. | Mesmo teste, cenário V3. | [nao verificado]
| V4 | Controle de fecho com aviso de 780/732 min sob dono contínuo. | Mesmo teste, cenário V4. | [nao verificado]
| V5 | Controles de folga, marcos iguais e preservação das duas pausas do template. | Mesmo teste, cenários V5. | [nao verificado]
| Lote | A base mantém a presença diurna indevida. O teste também cobra constância das consultas entre entrada aberta, candidato a fecho individual e candidatos em lote. | `test_RED_V1_V4_lote_com_candidato_a_fecho_custo_constante`, `app/ponto/tests/test_colabs_em_turno_stored.py:63` |

Os controles positivos F3, F5, V3, V4 e V5 foram incorporados aos testes que exercitam as regressões, de modo a cobrar também os limites da cura. [nao verificado]

Selos anteriores disponíveis para certificação:

- Motor partido, dono e zero consultas dentro do ato. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:425-455`.
- Motor direto e carga única de vínculos. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:631-649`.
- Presença em lote. `app/ponto/tests/test_colabs_em_turno_stored.py:47-60`.
- Casos de origem, competência 10 e col879. `app/ponto/tests/test_teto_vira_aviso.py:70-75,596-600,805`.

## 3. Diff integral

```diff
diff --git a/app/api/tests/test_l030_batida_pela_porta.py b/app/api/tests/test_l030_batida_pela_porta.py
index 18449d2b6..e5ed4a80e 100644
--- a/app/api/tests/test_l030_batida_pela_porta.py
+++ b/app/api/tests/test_l030_batida_pela_porta.py
@@ -4,18 +4,22 @@ Volta 9 (aval BO-0611-05-POUSO): so o 403 sem GPS saiu. A barreira de SITUACAO f [nao verificado]
 desligado, ferias e qualquer situacao fora de ('ativo', 'afastado') seguem com 403 ANTES da porta
 (BO-0611-05-DESLIGADO-FERIAS, lei a confirmar pelo DP).
 """
+import datetime
 from types import ModuleType
 from unittest.mock import patch
 
 from django.contrib.auth import get_user_model
 from django.test import TestCase, override_settings
 from django.urls import include, path
+from django.utils import timezone
 from freezegun import freeze_time
 from rest_framework.test import APIClient
 
 from colaboradores.models import Colaborador, Empresa, Posto, Praca
+from escala.models import CelulaDia, EscalaColaborador, TipoEscala
 from ponto.models import Batida
 from ponto.registro_batida import registrar_batida
+from ponto.turnos import proximo_tipo_de, turno_aberto_de
 
 
 @freeze_time('2026-09-15 12:00:00')
@@ -28,16 +32,21 @@ class BatidaPelaPortaTest(TestCase):
             latitude=-23.0, longitude=-51.0, raio_metros=100,
         )
 
-    def _postar(self, kernel, situacao, coordenadas):
+    def _colab(self, situacao):
         user = get_user_model().objects.create_user(username=f'l030_{Colaborador.objects.count()}')
-        colab = Colaborador.objects.create(
+        return Colaborador.objects.create(
             usuario=user, nome='L030', cpf=f'{user.pk:011d}', empresa=self.empresa,
             posto=self.posto, situacao=situacao, onboarding_completo=True,
         )
+
+    def _postar(self, kernel, situacao, coordenadas):
+        return self._postar_colab(kernel, self._colab(situacao), coordenadas)
+
+    def _postar_colab(self, kernel, colab, coordenadas):
         urls = ModuleType(f'l030_{kernel}')
         urls.urlpatterns = [path('api/', include(kernel))]
         client = APIClient()
-        client.force_authenticate(user=user)
+        client.force_authenticate(user=colab.usuario)
         with override_settings(ROOT_URLCONF=urls), patch(
             'ponto.registro_batida.registrar_batida', wraps=registrar_batida,
         ) as porta:
@@ -56,6 +65,37 @@ class BatidaPelaPortaTest(TestCase):
         self.assertEqual(resposta.data['id'], batida.pk)
         return batida
 
+    @freeze_time('2026-09-15 20:30:00-03:00')
+    def test_RED_V1_diurno_acima_do_teto_grava_nova_entrada_nos_dois_kernels(self):
+        agora = timezone.now()
+        dia = timezone.localdate(agora)
+        tipo = TipoEscala.objects.create(codigo='L030-V1', descricao='Diurno sem pausa marcada', tipo_ciclo='5x2',
+                                        tipo_base=TipoEscala.TIPO_BASE_COMERCIAL, minutos_jornada=480,
+                                        hora_inicio=datetime.time(8), hora_fim=datetime.time(17))
+        for kernel in ('api.urls_core', 'api.urls'):
+            with self.subTest(kernel=kernel):
+                colab = self._colab('ativo')
+                ec = EscalaColaborador.objects.create(colaborador=colab, posto=self.posto, tipo_escala=tipo,
+                                                      ativa=True, data_inicio=dia)
+                CelulaDia.objects.update_or_create(
+                    colaborador=colab, data=dia,
+                    defaults={'trabalha': True, 'escala_geradora': ec, 'ata': None,
+                              'dna': {'dna_versao': 1, 'marcos': {'hi': '08:00', 'hf': '17:00'}}})
+                Batida.objects.bulk_create([
+                    Batida(colaborador=colab, tipo=papel, sequencia=seq,
+                           timestamp=timezone.make_aware(datetime.datetime.combine(dia, hora)))
+                    for papel, hora, seq in (('E', datetime.time(4), 1), ('S', datetime.time(17, 1), 2))
+                ])
+                presenca = turno_aberto_de(colab, agora) is not None
+                sugestao = proximo_tipo_de(colab, agora)
+                _, resposta, porta = self._postar_colab(kernel, colab, {})
+                self.assertEqual(resposta.status_code, 200, resposta.data)
+                porta.assert_called_once()
+                self.assertEqual(Batida.objects.filter(colaborador=colab).count(), 3)
+                batida = Batida.objects.get(colaborador=colab, pk=resposta.data['id'])
+                self.assertEqual(batida.timestamp, agora)
+                self.assertEqual((presenca, sugestao, batida.tipo, batida.sequencia), (False, 'E', 'E', 1))
+
     def test_MORDE_sem_coordenadas_ativo_e_afastado_gravam_nos_dois_kernels(self):
         for kernel in ('api.urls_core', 'api.urls'):
             for situacao in ('ativo', 'afastado'):
diff --git a/app/ponto/tests/test_colabs_em_turno_stored.py b/app/ponto/tests/test_colabs_em_turno_stored.py
index a697a7384..7276ae539 100644
--- a/app/ponto/tests/test_colabs_em_turno_stored.py
+++ b/app/ponto/tests/test_colabs_em_turno_stored.py
@@ -9,6 +9,7 @@ from django.test.utils import CaptureQueriesContext
 from django.contrib.auth.models import User
 from django.db import connection
 from django.utils import timezone
+from freezegun import freeze_time
 from colaboradores.models import Empresa, Praca, Posto, Colaborador
 from escala import alimentacao
 from escala.models import CelulaDia, TipoEscala, EscalaColaborador
@@ -28,13 +29,13 @@ class ColabsEmTurnoTest(TestCase):
             hora_inicio=datetime.time(19, 0), hora_fim=datetime.time(7, 0),
             minutos_jornada=720)
 
-    def _colab(self, ancora, cpf="[cpf]"):
+    def _colab(self, ancora, cpf="[cpf]", tipo=None):
         u = User.objects.create_user(username=cpf, password="x")
         c = Colaborador.objects.create(
             cpf=cpf, nome="Colab E6", empresa=self.empresa, posto=self.posto,
             usuario=u, onboarding_completo=True, situacao="ativo")
         EscalaColaborador.objects.create(
-            colaborador=c, posto=self.posto, tipo_escala=self.esc_not,
+            colaborador=c, posto=self.posto, tipo_escala=tipo or self.esc_not,
             data_inicio=ancora - datetime.timedelta(days=30),
             data_ancora_colaborador=ancora, ativa=True)
         return c
@@ -58,6 +59,42 @@ class ColabsEmTurnoTest(TestCase):
         self.assertEqual({cid for cid, turno in um.items() if turno}, {c.pk})
         self.assertEqual({cid for cid, turno in lote.items() if turno}, {c.pk, outro.pk})
 
+    @freeze_time('2026-10-30 21:00:00-03:00')
+    def test_RED_V1_V4_lote_com_candidato_a_fecho_custo_constante(self):
+        dia = datetime.date(2026, 10, 29)
+        amanha = dia + datetime.timedelta(days=1)
+        for numero, hi, hf, e, dia_s, s, hora_agora in (
+                (1, '08:00', '17:00', '04:00', dia, '17:01', '20:30'),
+                (2, '21:30', '05:42', '17:30', amanha, '06:30', '06:31')):
+            with self.subTest(hi=hi, hf=hf):
+                tipo = TipoEscala.objects.create(
+                    codigo=f'E6-VIVO-{numero}', descricao=f'Vivo {hi}-{hf}', tipo_ciclo='12x36',
+                    hora_inicio=datetime.time.fromisoformat(hi), hora_fim=datetime.time.fromisoformat(hf))
+                colabs = [self._colab(dia, cpf=f'000000108{numero}{i}', tipo=tipo) for i in range(2)]
+                agora = timezone.make_aware(datetime.datetime.combine(dia_s, datetime.time.fromisoformat(hora_agora)))
+                for colab in colabs:
+                    ec = EscalaColaborador.objects.get(colaborador=colab)
+                    for d in {dia, dia_s}:
+                        CelulaDia.objects.update_or_create(
+                            colaborador=colab, data=d,
+                            defaults={'trabalha': True, 'escala_geradora': ec, 'ata': None,
+                                      'dna': {'dna_versao': 1, 'marcos': {'hi': hi, 'hf': hf}}})
+                    Batida.objects.bulk_create([Batida(colaborador=colab, tipo='E', timestamp=timezone.make_aware(
+                        datetime.datetime.combine(dia, datetime.time.fromisoformat(e))))])
+                with CaptureQueriesContext(connection) as consultas_aberto:
+                    aberto = turnos_abertos_de(colabs[:1], agora)
+                self.assertIsNotNone(aberto[colabs[0].pk])
+
+                Batida.objects.bulk_create([
+                    Batida(colaborador=colab, tipo='S', timestamp=timezone.make_aware(
+                        datetime.datetime.combine(dia_s, datetime.time.fromisoformat(s)))) for colab in colabs])
+                with self.assertNumQueries(len(consultas_aberto)):
+                    um = turnos_abertos_de(colabs[:1], agora)
+                with self.assertNumQueries(len(consultas_aberto)):
+                    lote = turnos_abertos_de(colabs, agora)
+                self.assertEqual(um, {colabs[0].pk: None})
+                self.assertEqual(lote, {colab.pk: None for colab in colabs})
+
     def test_fora_da_margem_some(self):
         hoje = timezone.localdate()
         ontem = hoje - datetime.timedelta(days=1)
diff --git a/app/ponto/tests/test_o142_turno_invariante_na_janela.py b/app/ponto/tests/test_o142_turno_invariante_na_janela.py
index 3e8f038a7..c1375dad7 100644
--- a/app/ponto/tests/test_o142_turno_invariante_na_janela.py
+++ b/app/ponto/tests/test_o142_turno_invariante_na_janela.py
@@ -658,8 +658,10 @@ class O142TurnoInvarianteNaJanelaTest(TestCase):
                     (-2, 'E', '23:00'), (0, 'S', hora)])
                 ampla = self._consulta_virada(colab, d, (e, s))
                 if minutos == 1560:
-                    self._confere_fecho(ampla, d - 2 * um, e, s, minutos)
-                    self._confere_aviso(ampla, d - 2 * um, e, s, minutos, 'fechado_com_aviso')
+                    # F5: a saída em D+2 ultrapassa a carga financeira diária.
+                    # A autorização nova de aviso se restringe a essa carga.
+                    self._confere_aberto_orfa(ampla, d - 2 * um, d - um, e, s)
+                    self._confere_aviso(ampla, d - 2 * um, e, s, minutos, 'separado')
                 else:
                     self._confere_aberto_orfa(ampla, d - 2 * um, d - um, e, s)
                     self.assertEqual(pares_separados_pelo_teto(ampla), [])
@@ -670,6 +672,42 @@ class O142TurnoInvarianteNaJanelaTest(TestCase):
         self._confere_fecho(ampla, d - 2 * um, e, s, 1620)
         self.assertEqual(pares_separados_pelo_teto(ampla), [])
 
+    @freeze_time('2026-11-25 12:00:00-03:00')
+    def test_RED_F1_F2_aviso_respeita_carga_financeira_do_dia(self):
+        from ponto.janelas import periodo_apuracao
+        from ponto.services.espelho import autoridade_do_periodo, espelho_do_colab
+        from ponto.services.fechamento import recalcular_fechamento_mes
+
+        um = datetime.timedelta(days=1)
+        comp10 = periodo_apuracao(10, 2026, 21)
+        comp11 = periodo_apuracao(11, 2026, 21)
+        for numero, dia, competencias in (
+                (31, comp10[1], ((10, comp10), (11, comp11))),
+                (32, datetime.date(2026, 10, 13), ((10, comp10),))):
+            with self.subTest(dia=dia):
+                colab, (e, s) = self._virada(dia + 2 * um, numero, '21:30', '05:42', [
+                    (-2, 'E', '23:00'), (0, 'S', '01:00')])
+                ampla = turnos_do_colab(colab, datetime.date(2026, 10, 1), datetime.date(2026, 10, 31))
+                self._confere_aberto_orfa(ampla, dia, dia + um, e, s)
+                self._confere_aviso(ampla, dia, e, s, 1560, 'separado')
+                self.assertCountEqual([b.pk for t in ampla for b in t.batidas], [e.pk, s.pk])
+                for ini, fim in ((dia, dia), (dia + um, dia + um), comp10, comp11):
+                    recorte = [t for t in ampla if ini <= t.data_turno <= fim]
+                    self.assertEqual(self._foto(turnos_do_colab(colab, ini, fim)), self._foto(recorte))
+                self._confere_financeiro(colab, dia, dia, e, s, fechado=False)
+                for mes, (ini, fim) in competencias:
+                    with self.subTest(competencia=mes):
+                        autoridade = autoridade_do_periodo(colab, ini, fim)
+                        espelho = espelho_do_colab(colab, fim, ini, fim, agora=timezone.now(), periodo_exato=True)
+                        esperado = [(e.timestamp, None)] if mes == 10 else []
+                        for resultado in (autoridade.resultado, espelho['resultado']):
+                            self.assertEqual([(p.entrada, p.saida)
+                                              for p in (*resultado.periodos, *resultado.periodos_ft)], esperado)
+                        mensal = recalcular_fechamento_mes(
+                            mes, 2026, colaborador_ids=[colab.pk], somente_leitura=True,
+                            retornar_objeto=True, propagar_falha=True, agora=timezone.now())[colab.pk]
+                        self.assertEqual(mensal.horas_trabalhadas, 0)
+
     def test_controle_fecho_anterior_preservado_na_virada(self):
         d = datetime.date(2026, 9, 15)
         um = datetime.timedelta(days=1)
diff --git a/app/ponto/tests/test_teto_vira_aviso.py b/app/ponto/tests/test_teto_vira_aviso.py
index 12f7ae203..86c844f7a 100644
--- a/app/ponto/tests/test_teto_vira_aviso.py
+++ b/app/ponto/tests/test_teto_vira_aviso.py
@@ -128,6 +128,24 @@ class TetoViraAvisoFechoTest(SimpleTestCase):
                          [(entrada, saida, False)])
         self.assertEqual(pares_separados_pelo_teto(ts), [])
 
+    def test_RED_F3_F4_aviso_ate_o_instante_limite_da_carga(self):
+        # F3: 26 h ainda cabem em D+1. F4: a data civil é a mesma nas duas
+        # pontas de prova, mas um microssegundo já excede a carga financeira.
+        for e, s, vao, situacao in (
+                ('21:30', '23:30', 1560, FECHADO),
+                ('22:00', '23:59:59', 1559, FECHADO),
+                ('22:00', '23:59:59.000001', 1559, SEPARADO)):
+            with self.subTest(saida=s):
+                entrada, saida = _batidas((D, e, 'E'), (D + UM_DIA, s, 'S'))
+                ts = parear_turnos([entrada, saida], marcos_por_dia={D: NOITE})
+                esperado = ([(D, entrada, saida, False)] if situacao == FECHADO else
+                            [(D, entrada, None, True), (D + UM_DIA, None, saida, False)])
+                self.assertEqual(_forma(ts), esperado)
+                self.assertCountEqual([b.pk for t in ts for b in t.batidas], [entrada.pk, saida.pk])
+                item, = pares_separados_pelo_teto(ts)
+                self.assertEqual((item['data_turno'], item['situacao'], item['vao_min'], item['teto_min']),
+                                 (D, situacao, vao, 732))
+
     def test_borda_do_teto_civil_fecha_no_proprio_dia(self):
         # 360 min == teto civil. A véspera tem teto de 330 min e
         # envelope até 04:30, portanto O68b não recuperaria a separação.
@@ -651,6 +669,100 @@ class TetoViraAvisoPortasTest(TestCase):
             self.assertFalse([p for p in (*resultado.periodos, *resultado.periodos_ft)
                               if p.entrada == e.timestamp and p.saida == s.timestamp])
 
+    def _vivo_com_julgamento(self, colab, agora):
+        from ponto.turnos import turno_aberto_de, turno_aberto_vivo
+
+        # As duas autoridades rodam de verdade. O argumento da expiração
+        # permite conferir t

[truncado em 20000 de 40990 caracteres]

## 19/12 09:10 · sessao cc07312fc665 · REGISTRO-LIMPO · construtor · origem=Code

RESUMO: verde | proximo: certificacao pelo Code e verificacao opus | onde: bin/gerar_backlog.py:69

## Cura entregue

- `bin/gerar_backlog.py:75–88` — reconhecimento dos marcadores pela linha inteira.
- `bin/gerar_backlog.py:90–138` — delimitação das tabelas anteriores pelos cabeçalhos, saldos, famílias e IDs dos sítios.
- `bin/gerar_backlog.py:192–204` — substituição atômica exclusiva do trecho técnico, com preservação integral do prefixo e da cauda. Fronteira inconclusiva provoca recusa.
- `bin/tests/test_prompt_virou_item.sh:133–259` — cinco casos RED e execução dos mutantes em fixtures temporárias. Casos preexistentes preservados nas linhas 15–47.

## RED contra c9cb5068

`bin/tests/test_prompt_virou_item.sh:133–212`

```text
prompts_prometidos_sem_item=0 (esperado 0; dono=Code)
test_cauda ... FAIL
test_duas_geracoes ... FAIL
test_fronteira_ambigua ... FAIL (4 subcasos)
test_marcadores_em_celula ... FAIL
test_saldo_alterado ... FAIL

Ran 5 tests in 0.012s
FAILED (failures=8)
rc RED: 1
```

Motivos observados:

| Caso | RED | Onde |
|---|---|---|
| Cauda | Perda de obra, prosa ou formato antigo | `bin/tests/test_prompt_virou_item.sh:137` |
| Duas gerações | Perda de linhas manuais | `bin/tests/test_prompt_virou_item.sh:165` |
| Fronteira ambígua | `SystemExit not raised` | `bin/tests/test_prompt_virou_item.sh:177` |
| Marcadores citados | Janela estrutural recortada | `bin/tests/test_prompt_virou_item.sh:154` |
| Saldo alterado | Documento esperado difere do publicado | `bin/tests/test_prompt_virou_item.sh:207` |

## Verde com a cura [nao verificado]

`bin/tests/test_prompt_virou_item.sh:214–259`

```text
prompts_prometidos_sem_item=0 (esperado 0; dono=Code)
test_cauda ... ok
test_duas_geracoes ... ok
test_fronteira_ambigua ... ok
test_marcadores_em_celula ... ok
test_saldo_alterado ... ok

Ran 5 tests in 0.007s

OK
mutante sem-cauda: morto por test_cauda
mutante sem-cauda: morto por test_duas_geracoes
mutante primeiro-marcador-substring: morto por test_marcadores_em_celula
mutante so-linhas-de-obra: morto por test_cauda
mutante ignora-tabela-extra: morto por test_fronteira_ambigua
mutante saldo-antigo: morto por test_saldo_alterado
test_prompt_virou_item: OK -- toda ordem citada tem item
```

**RC 0.**

## Prova adicional sobre fixture do BACKLOG da base

`app/docs/BACKLOG.md:2970–3296`, `bin/gerar_backlog.py:192–204`

```text
fronteira encontrada: 2970..3296; esperada: 2970..3296
prefixo=2969 linhas; cauda=166 linhas; saldo=242
portoes={'livre': 202, 'smoke': 36, 'dinheiro-ate-export': 4}
marcador/veredito anterior e posterior: ('ok', 'ORDEM-VIVA-1712-1320')
segunda geracao identica em bytes
```

- Zero linhas manuais perdidas ou duplicadas na fixture. `bin/gerar_backlog.py:198–201`
- Saldo técnico atualizado de 278 para 242. `app/docs/BACKLOG.md:2978`, `bin/gerar_backlog.py:151–179`
- Criação inicial, saldo zero e retorno a um sítio também exercitados com cauda intacta. `bin/gerar_backlog.py:180–204`

## Mutantes obrigatórios

Cada diff abaixo passou individualmente por `git apply --check` com RC 0. A execução dos mutantes consta em `bin/tests/test_prompt_virou_item.sh:222–259`.

### 1. Eliminar a reposição da cauda

Mortos por `test_cauda` e `test_duas_geracoes`. `bin/tests/test_prompt_virou_item.sh:133–139`, `:158–165`.

```diff
--- a/bin/gerar_backlog.py
+++ b/bin/gerar_backlog.py
@@ -198,7 +198,7 @@
         prefixo = ''.join(velhas[:inicio])
         cauda = ''.join(velhas[fim:])
         trecho = '\n'.join(linhas[inicio_tecnico:]) + '\n'
-        novo = prefixo + trecho + cauda
+        novo = prefixo + trecho
     with open(destino + '.novo', 'w', encoding='utf-8', newline='') as fh:
         fh.write(novo)
     os.replace(destino + '.novo', destino)   # arquivo novo + os.replace
```

### 2. Reconhecer o primeiro marcador por substring

Morto por `test_marcadores_em_celula`, que recebe recusa indevida de uma fixture válida. `bin/tests/test_prompt_virou_item.sh:140–156`.

```diff
--- a/bin/gerar_backlog.py
+++ b/bin/gerar_backlog.py
@@ -73,7 +73,7 @@
     Cada familia declara quantas linhas tem, com ids numerados pelo gerador.
     """
     def posicoes(marca):
-        return [i for i, linha in enumerate(linhas) if linha == marca]
+        return [i for i, linha in enumerate(linhas) if marca in linha][:1]
 
     inicios = posicoes('<!-- OBRAS:INICIO -->')
     fins = posicoes('<!-- OBRAS:FIM -->')
```

### 3. Repor somente linhas reconhecidas como obras

Morto por `test_cauda`, pela perda da prosa. `bin/tests/test_prompt_virou_item.sh:133–139`.

```diff
--- a/bin/gerar_backlog.py
+++ b/bin/gerar_backlog.py
@@ -198,7 +198,7 @@
         prefixo = ''.join(velhas[:inicio])
         cauda = ''.join(velhas[fim:])
         trecho = '\n'.join(linhas[inicio_tecnico:]) + '\n'
-        novo = prefixo + trecho + cauda
+        novo = prefixo + trecho + ''.join(l for l in cauda.splitlines(keepends=True) if re.match(r'^\| [A-Z0-9][A-Za-z0-9 ()._-]* \|', l))
     with open(destino + '.novo', 'w', encoding='utf-8', newline='') as fh:
         fh.write(novo)
     os.replace(destino + '.novo', destino)   # arquivo novo + os.replace
```

## Dois mutantes complementares

Incluídos para provar especificamente as regras de recusa e atualização do saldo. `bin/tests/test_prompt_virou_item.sh:234–240`.

**Retirar a guarda contra tabela extra.** Morto por `test_fronteira_ambigua`.

```diff
--- a/bin/gerar_backlog.py
+++ b/bin/gerar_backlog.py
@@ -133,8 +133,6 @@
     if observado != declarado:
         return None
     # Outro cabecalho ou sitio tecnico apos o saldo declarado torna o fim duvidoso.
-    if any(l == CABECALHO_SITIOS or sitio.fullmatch(l) for l in linhas[fim:]):
-        return None
     return inicio, fim
 
 
```

**Manter o saldo técnico anterior.** Morto por `test_saldo_alterado`.

```diff
--- a/bin/gerar_backlog.py
+++ b/bin/gerar_backlog.py
@@ -197,7 +197,7 @@
         inicio, fim = fronteira
         prefixo = ''.join(velhas[:inicio])
         cauda = ''.join(velhas[fim:])
-        trecho = '\n'.join(linhas[inicio_tecnico:]) + '\n'
+        trecho = ''.join(velhas[inicio:fim])
         novo = prefixo + trecho + cauda
     with open(destino + '.novo', 'w', encoding='utf-8', newline='') as fh:
         fh.write(novo)
```

## Entrega

Diff restrito aos dois arquivos autorizados. `git diff --check` e `bash -n` passaram. HEAD permanece em `c9cb5068b1b59cdfe5e8c4dbe3c646aaf85d3dd8`.

Suite integral, BACKLOG vivo e certificações pelo Code e opus: [nao verificado]. [nao verificado]

_4930 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
