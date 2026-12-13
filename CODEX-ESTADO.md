# CODEX-ESTADO

> Ultima resposta processada: **13/12/2026 05:54** · publicado em **13/12/2026 05:55** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 13/12 05:54 · sessao 229247b8ee26 · SMOKE-PRAZO-CURTO-DEMAIS · construtor · origem=Code

O recorte sem banco passou nos quatro testes. O teste novo também passou com 150 ms de atraso injetado no `Popen`. [app/r.md:7](/home/ronald/wt-codex-smoke-prazo-curto-demais-055100/app/r.md:7) [nao verificado]

O teste confirma que o `Timer` real parte com exatamente **0,0625 s** de saldo, que o filho é recolhido com `SIGKILL` e que a chamada lança a exceção de prazo em menos de 2 s. O filho dormiria 8 s. [Teste novo:163](/home/ronald/wt-codex-smoke-prazo-curto-demais-055100/app/core/tests/test_smoke_feriado_chromium_encerramento.py:163) [nao verificado]

- **Piso de 0,5 s.** Eleva o saldo curto positivo para 0,5 s. Falhou na comparação `[0.5] != [0.0625]`. [Patch:7](/home/ronald/wt-codex-smoke-prazo-curto-demais-055100/app/mutantes_c2/piso_saldo.patch:7) · [RED:41](/home/ronald/wt-codex-smoke-prazo-curto-demais-055100/app/r.md:41)
- **Prazo inteiro.** Apaga o recálculo após o `Popen`, deixando o alarme partir com 5 s. Falhou na mesma comparação, com `[5] != [0.0625]`. [Patch:7](/home/ronald/wt-codex-smoke-prazo-curto-demais-055100/app/mutantes_c2/limite_inteiro.patch:7) · [RED:51](/home/ronald/wt-codex-smoke-prazo-curto-demais-055100/app/r.md:51)

A checagem encontrou zero imports sem uso. [app/r.md:30](/home/ronald/wt-codex-smoke-prazo-curto-demais-055100/app/r.md:30) A suíte completa segue [nao verificado]. [nao verificado]

## 13/12 05:51 · sessao 5778b2997e59 · DESLIGADO-PORTA-DO-CHAMADO · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: refazer o recorte sobre a main e certificar a arvore resultante | onde: app/chamados/models.py:3150

Recomendo **refazer sobre a main**, usando os 29 trechos como mapa. Os três bloqueios para aproveitar a c17 diretamente são **a ordem e a duração das travas**, **o fechamento por pergunta com os contratos C7/E4B da main** e **a nova ponta da cadeia de migrations**. O laudo da c17 já exigia suíte verde na árvore resultante. A suíte dessa árvore, a identidade Git da cópia e a sonda atual de frota ficam **[nao verificado]**. `app/chamados/models.py:2110`, `app/chamados/models.py:3150`, `app/chamados/migrations/0060_perguntadisputa_origem_marco.py:5`, `x_opus_c17.md:2`.

## 1. O que a main já cumpre

| Regra do aval | Veredito sobre a main |
|---|---|
| **1. Guardar `criar` e `abrir`, impedir reabertura automática, assinar a humana e vigiar** | **Parcial.** Já existe o juiz único `esta_desligado`, inclusive por lote e por filtro SQL. `abrir` já trava C antes do dedup e `criar` já junta o INSERT do chamado ao evento da célula. Falta perguntar ao juiz sob essa trava nas duas portas, inclusive antes de devolver um chamado encontrado no dedup. `renascer` já barra cadastro cujo objeto carregado esteja fora de `ativo` e a via de cascata. `reabrir` relê o status do chamado sem a trava que o escritor adquire depois, e `transicionar` ainda recebe só status e usuário. O I5a conta **cobrança**, que exclui `registrado`, embora `registrado` esteja em `VIVOS`. Faltam assinatura por chamado, trilha da recusa de desligado e contagem completa. `app/colaboradores/services/desligamento.py:26`, `app/chamados/models.py:141`, `app/chamados/models.py:972`, `app/chamados/models.py:1071`, `app/chamados/models.py:1161`, `app/chamados/models.py:1439`, `app/chamados/models.py:1509`, `app/chamados/catalogo/motor.py:24`, `app/chamados/management/commands/auditar_invariantes_chamados.py:658`. |
| **2. S89 vira informativo no histórico** | **Falta a substituição.** O desligamento já registra `HistoricoVinculo` e `LogAuditoria`, mas também chama `criar` com `desligamento_revisao` e avisa o DP com link para o chamado. Pela natureza do módulo, o nascimento padrão fica `registrado`, que continua vivo. Retirar a emissão S89 no mesmo recorte em que entra a guarda de nascimento. `app/colaboradores/services/desligamento.py:176`, `app/colaboradores/services/desligamento.py:229`, `app/colaboradores/services/desligamento.py:265`, `app/chamados/catalogo/natureza.py:20`, `app/chamados/models.py:1114`, `app/chamados/catalogo/motor.py:24`. |
| **3. Encerrar a pergunta respondida sem veredito pela via do desligamento, com informativo ao DP** | **Falta.** A cascata da main fecha disputas antes dos chamados, pula a disputa com resposta sem veredito e carimba a muda como `admin_decidiu`. O teste C7 e o teste ORM E4B exigem expressamente a sobrevivência da respondida. O aval 1655 muda essa expectativa **só para o desligamento**. Devem continuar valendo a recusa da respondida nas outras portas, a seleção do admin e as asserções de exportação e fechamento gravados. `x_aval_1655.txt:1`, `app/colaboradores/services/desligamento.py:202`, `app/chamados/models.py:2091`, `app/chamados/tests/test_c7_red_minimos.py:221`, `app/chamados/tests/test_c7_red_minimos.py:234`, `app/chamados/tests/test_e4b_c12_orm.py:173`, `app/chamados/tests/test_e4b_c12_orm.py:201`. |
| **4. Passivo com reversão, contagem e sem apagar chamado** | **Ato de escrita suspenso pelo 0850.** A cascata da main está no ato de efetivação e o juiz recusa executar de novo sobre quem já está desligado. O comando proposto na c17 lista elegíveis e recusa tanto `--apply` quanto `--reverter`. O recorte atual entrega o dry pela mesma seleção da cascata, com totais de colaboradores, chamados, disputas e perguntas e visibilidade dos fios protegidos pela assinatura. A reversão com trilha e o antes × depois ficam para a porta da fila. `x_aval_0850.txt:1`, `x_aval_1655.txt:1`, `app/colaboradores/services/desligamento.py:56`, `app/colaboradores/services/desligamento.py:220`, `x_opus_c17.md:9`. |
| **Limites e condição de pronto** | A main já tem exemplos de emissores que aceitam a recusa da porta e de fechamento que preserva o gravado. Reaproveitar esses contratos. O dado de 27/11 informa 437 abertos, de 259 desligados, e 301 nascidos depois da demissão. Ele não mede a frota desta árvore. O zero a cobrar do sistema é sobre todos os `VIVOS`, com o total bruto e as reaberturas humanas assinadas visíveis. Zero após pouso, mutantes da árvore resultante e efeito sobre a frota **[nao verificado]**. `x_aval_1655.txt:1`, `app/chamados/reconciliador.py:1123`, `app/chamados/catalogo/motor.py:24`, `app/chamados/tests/test_e4b_c12_orm.py:201`, `x_opus_c17.md:11`. |

## 2. Os 29 trechos

A coluna **Main** aponta para a linha da cópia lida. A numeração dos marcadores do anexo é diferente em vários trechos.

| # | Main | O que os lados querem e resolução |
|---:|---|---|
| 1 | `app/chamados/management/commands/auditar_invariantes_chamados.py:658` | Main conta `COBRANCA` pelo juiz. C17 coleta todos os vivos e distingue o ciclo reaberto por humano. Usar a coleta ampla, manter I5a como recorte de cobrança explicitamente definido e publicar o total bruto, o automático esperado zero, o humano assinado e as recusas. Preservar I5b–d. Decide o aval 1655 e a diferença `VIVOS`/`COBRANCA`. `x_aval_1655.txt:1`, `app/chamados/catalogo/motor.py:24`, `app/chamados/management/commands/auditar_invariantes_chamados.py:670`. |
| 2 | `app/chamados/models.py:214` | Main leva `agora` ao escritor. C17 leva motivo, guarda a transição sob trava e desloca a S122 para dentro do ato. Manter ambos os argumentos, S122, S127 e o escritor único. A guarda de reabertura deve olhar o estado relido dentro do mesmo ato. `app/chamados/models.py:161`, `app/chamados/models.py:186`, `app/chamados/models.py:310`, `app/chamados/models.py:762`, `app/chamados/tests/e4b_c12_ast.py:20`. |
| 3 | `app/chamados/models.py:368` | Main mantém subconsulta da âncora e transmite `agora`. C17 extrai a consulta para uso da cascata. Extrair a âncora, propagar `agora` e preservar o fallback ao pai só quando o destino é nulo, a subconsulta por PK e a carga de decisões. `app/chamados/models.py:356`, `app/chamados/models.py:4061`. |
| 4 | `app/chamados/models.py:2202` | Main calcula o horizonte efetivo e restringe a recusa às escolhidas. C17 seleciona mudas e respondidas no desligamento e retorna uma dupla. Usar a seleção de desligamento apenas nessa porta, com a **tripla** vigente e o mesmo corte sob trava. Preservar as recusas, seleção e reenvio do admin. `app/chamados/models.py:2110`, `app/chamados/models.py:2167`, `app/chamados/models.py:2271`, `app/chamados/tests/test_c7_tela_admin_encerra.py:316`. |
| 5 | `app/chamados/models.py:2288` | Main guarda quais escolhidas foram carimbadas, usa o instante efetivo e emite o evento do admin por pergunta. C17 usa via própria, desfaz o fechamento se o carimbo falhar e escreve `SILENCIO` só para a muda. Manter o ramo admin da main. Para desligamento, usar a porta própria, preservar a resposta, reunir carimbo e eventual silêncio no ato e testar o outbox. `app/chamados/models.py:2308`, `app/chamados/models.py:2330`, `app/chamados/models.py:5182`, `app/chamados/tests/test_c7_tela_admin_encerra.py:720`. |
| 6 | `app/chamados/models.py:3186` | Main exige transação do chamador, usa `savepoint=False`, trava retrato HE primeiro e C com `no_key=True`. C17 quer o cadastro relido da consulta. Preservar integralmente o contrato da main e usar `donos_relidos_sob_a_trava` onde a decisão precisa da situação. O teste de atomicidade fixa até o retorno vazio. `app/chamados/models.py:3193`, `app/chamados/models.py:3202`, `app/chamados/services/trava_do_colaborador.py:87`, `app/chamados/tests/test_atomicidade_portas_c3.py:48`. |
| 7 | `app/chamados/models.py:3596` | Main recebe `quando` no carimbo admin. C17 acrescenta a porta idempotente de desligamento e volta à assinatura antiga do admin. Adicionar a porta nova e preservar `quando` para o admin. A via nova usa o escritor canônico e o relógio do próprio ato. `app/chamados/models.py:3600`, `app/chamados/models.py:3623`, `app/chamados/tests/test_c7_tela_admin_encerra.py:726`. |
| 8 | `app/chamados/models.py:3753` | Main checa presença, instante e divergência do lote. C17 abre exceção para carimbo puro com projeção antiga e omite a terceira guarda. Manter as três guardas. O caso `(False, True)` preexistente precisa de RED próprio antes de admitir exceção exclusiva para metadado de desligamento, com prova de que o par e a validação ficam intactos. Impacto de recusar esse caso na frota **[nao verificado]**. `app/chamados/models.py:3677`, `app/chamados/models.py:3753`, `app/chamados/tests/test_e4c_f5_c4_red.py:151`, `x_opus_c17.md:3`. |
| 9 | `app/chamados/services/adesao.py:64` | Main já exclui desligados na consulta. C17 repete a pergunta no laço. Fica o filtro da main. Trazer a propagação de `(None, False)` e parar se `reabrir()` recusar, antes de contar ou agrupar. Decide a regra de guarda na porta. `app/chamados/services/adesao.py:89`, `x_aval_1655.txt:1`. |
| 10 | `app/chamados/services/disputa_emissao.py:1062` | Main importa o marco e as autoridades do dia do turno. C17 traz `resolver_data_evento` e `esta_desligado`. Ficam os imports do dia da main, usados pelos ramos atuais. A decisão de repasse usa o cadastro relido no núcleo travado. `app/chamados/services/disputa_emissao.py:1079`, `app/chamados/services/disputa_emissao.py:1111`, `app/chamados/services/disputa_emissao.py:1247`. |
| 11 | `app/chamados/tests/e4b_c12_ast.py:20` | Ambos localizam os mesmos nove sítios com números de árvores diferentes. Remedir os nove na árvore nova, mantendo a lista fechada e a allowlist vazia. `app/chamados/tests/e4b_c12_ast.py:20`, `app/chamados/tests/test_e4b_c12_selo.py:34`. |
| 12 | `app/chamados/tests/e4b_c12_verificar.py:87` | Main exige cardinalidade exata e ordena duplicatas por linha-base. C17 diagnostica o sítio faltante, mas só verifica o índice. Fica a regra da main, que já inclui o ID na mensagem e acusa uma chamada extra. `app/chamados/tests/e4b_c12_verificar.py:94`. |
| 13 | `app/chamados/tests/e4b_c12_verificar.py:135` | Main reconstrói o escritor movido com `original_atual` ou o texto congelado. C17 chama `original_na_arvore`. Fica o contrato da main, incluindo a reversão de todos os sítios do escopo. `app/chamados/tests/e4b_c12_verificar.py:117`, `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:20`. |
| 14 | `app/chamados/tests/e4b_c12_verificar.py:141` | Mesma escolha no mutante individual. Preservar o original atual quando declarado e exigir que o RED acuse o ID concreto. `app/chamados/tests/e4b_c12_verificar.py:139`, `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:36`. |
| 15 | `app/chamados/tests/test_e1_fila_v2_2_trava.py:13` | Main usa `contextmanager` para espionar as travas; c17 troca por `nullcontext`. Manter o import e o teste do atomic do adquirente. `app/chamados/tests/test_e1_fila_v2_2_trava.py:135`, `app/chamados/tests/test_e1_fila_v2_2_trava.py:237`. |
| 16 | `app/chamados/tests/test_e4b_c4v7_memoria.py:137` | Main testa recusa pela `GUARDA_COMPETENCIA`. C17 testa apply só na corrente e dá motivo ao objeto do callback. Fica a regra atual do comando, que autoriza pelo recorte e pela guarda. Adaptar a fixture do callback onde o novo filtro pedir, mantendo o RED de retomada. `app/chamados/management/commands/backfill_fio_morto_e4b.py:386`, `app/chamados/tests/test_e4b_c4v7_memoria.py:150`. |
| 17 | `app/chamados/veredito_lavrado.py:263` | Main leva `agora` à lavra. C17 retorna cedo para via de tranca durante a cascata. Preservar o corte da main e tirar perguntas protegidas do universo da cascata. A tranca mata por leitura e o C7 já proíbe carimbá-la. `app/chamados/veredito_lavrado.py:270`, `app/chamados/models.py:2098`, `app/chamados/juizes.py:1621`. |
| 18 | `app/colaboradores/services/desligamento.py:8` | Main documenta lote e S89 aberto. C17 documenta o informativo e perde o contrato de lote na descrição. Documentar lote e informativo juntos. `app/colaboradores/services/desligamento.py:26`, `x_aval_1655.txt:1`. |
| 19 | `app/colaboradores/services/desligamento.py:14` | Main depende de `Mapping` e do filtro do juiz. C17 acrescenta imports de transação e seleção da cascata. Manter `Mapping` e importar só as dependências usadas no recorte, com o mesmo juiz. `app/colaboradores/services/desligamento.py:39`, `app/colaboradores/services/desligamento.py:45`. |
| 20 | `app/colaboradores/services/desligamento.py:23` | Main declara a marca do aviso prévio. C17 acrescenta o contexto para receivers. Preservar a marca. Se houver contexto, usar escopo por ato/pergunta para evitar que uma âncora estrangeira cale o colaborador ativo inteiro. `app/colaboradores/services/desligamento.py:109`, `app/chamados/signals.py:242`, `x_opus_c17.md:4`. |
| 21 | `app/colaboradores/services/desligamento.py:103` | Main tem o leitor em lote do estado do agendamento. C17 quer `atomic` no executor, conferência do agendamento e retorno de veredito. Preservar o leitor e adaptar executor, tela e cron juntos. `app/colaboradores/services/desligamento.py:120`, `app/colaboradores/views.py:1525`, `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:52`. |
| 22 | `app/colaboradores/services/desligamento.py:145` | Main escreve intenção e histórico sob atomic, usando a marca compartilhada. C17 usa atomic exterior e devolve `v`. Manter a marca e o comportamento de aviso prévio, devolver resultado explícito e manter situação, acesso e cascata para a efetivação. `app/colaboradores/services/desligamento.py:154`, `app/colaboradores/tests/test_selo_bug96_demissao_no_futuro.py:83`. |
| 23 | `app/colaboradores/services/vinculo.py:92` | Main já chama o juiz no julgamento da proposta. C17 extrai o veto para também aplicá-lo na execução. Compartilhar o veto, reler sob C antes de escrever escala e tratar a recusa do aceite no atomic da operação. `app/colaboradores/services/vinculo.py:170`, `app/colaboradores/services/vinculo.py:383`, `app/colaboradores/tests/test_selo_bug95_vinculo_de_desligado.py:65`. |
| 24 | `app/config/crons.py:826` | Main cadastra cinco atos e sondas. C17 acrescenta o passivo com texto anterior à c17. Conservar as entradas e acrescentar uma descrição fiel ao dry e à recusa dos dois modos de escrita. `app/config/crons.py:827`, `x_aval_0850.txt:1`, `x_opus_c17.md:9`. |
| 25 | `app/core/observ.py:110` | Main oferece `estrito`, `unica` e autoria da requisição. C17 quer persistir o ID explícito do autor da reabertura. Manter o observador da main e montar a assinatura em `_gravar_estado` antes de chamar `evento`. Usar o modo estrito no ato que depende da assinatura. `app/core/observ.py:94`, `app/core/observ.py:115`, `app/core/observ.py:137`, `app/chamados/models.py:306`. |
| 26 | `app/core/tests/test_medida_turno_do_par.py:256` | Main congela contagens por identidade e admite deslocamento de linha. C17 traz uma foto antiga por linha. Fica o formato da main. Alterar valores só se a nova árvore mudar os sítios medidos. `app/core/tests/test_medida_turno_do_par.py:562`, `app/core/tests/test_medida_turno_do_par.py:576`. |
| 27 | `app/docs/MAPA.md:239` | Main diz 199/174. C17 diz 172/151. Fica a foto da main até medir de novo com o censo corrente. O número da árvore resultante **[nao verificado]**. `app/core/portas_da_tela.py:130`, `app/docs/MAPA.md:239`. |
| 28 | `app/ponto/tests/test_cadastro_futuro_c5e.py:385` | Main fixa 40, c17 41 sobre outra base. Manter o teto da main como limite e remedir o mapa e o total após injetar `hoje` na tela e no cron. O total final **[nao verificado]**. `app/ponto/tests/test_cadastro_futuro_c5e.py:349`, `app/ponto/tests/test_cadastro_futuro_c5e.py:602`. |
| 29 | `app/templates/chamados/detalhe_local.html:382` | Main envia `contexto_volta`. C17 permite reabrir com motivo e sem comentário. Preservar o campo oculto e o token, tornar o comentário opcional nesse fluxo e exigir motivo no servidor. Preservar a postagem normal. `app/templates/chamados/detalhe_local.html:382`, `app/chamados/services/acoes_chamado.py:292`, `x_aval_1655.txt:1`. |

## 3. Mudanças de sentido fora dos marcadores

- **Escolha e lastro passaram a ter uma decisão com ramo e testemunha.** Na main, `_pergunta_materializada_de_fato` é a projeção booleana de `_decisao_materializacao_de_fato`. Colocar o caso da via nova no corpo da decisão, para que veredito, explicação e testemunha digam a mesma coisa. Dar morte administrativa no C6 e em `q_vivas`, sem dar materialização de fato. Manter a via fora dos universos que desfazem o carimbo. `app/chamados/juizes.py:743`, `app/chamados/juizes.py:756`, `app/chamados/juizes.py:1630`, `app/chamados/models.py:1535`, `app/chamados/models.py:3974`, `app/chamados/models.py:4099`.
- **Calar o receiver não basta para calar o outbox.** `carimbar` já entrega a projeção ao `registrar`. Com lote vazio, o save passa pelo receiver. Com linha de `SILENCIO`, `registrar` acorda a célula diretamente. O desenho c17 que usa um segundo `registrar` e conta só com a supressão do receiver deixa esse segundo caminho ativo. Resolver no escritor canônico e testar muda, respondida, falha no meio e a preservação da invalidação da conversa. `app/chamados/models.py:3771`, `app/chamados/models.py:3884`, `app/chamados/models.py:5140`, `app/chamados/models.py:5182`, `app/chamados/signals.py:267`, `x_opus_c17.md:6`.
- **A disputa pode nascer ou receber pergunta sem passar de novo por `abrir`.** O ramo que acha disputa aberta altera motivos/contexto antes de chegar à chamada de `abrir`, e a geração do questionário acontece depois do atomic do agregador. A proteção tem de valer no núcleo de emissão e no ato que efetivamente insere a pergunta, sob C. A propagação de `None` evita push e resposta de sucesso falsa. O repasse tem ainda um contrato próprio, `REPASSE_RECUSADO`, que deve sobreviver ao rollback de escritas parciais. Caso específico para testar é a persistência da trilha após esse rollback. `app/chamados/services/disputa_emissao.py:531`, `app/chamados/services/disputa_emissao.py:545`, `app/chamados/services/disputa_emissao.py:599`, `app/chamados/services/disputa_emissao.py:677`, `app/chamados/services/disputa_emissao.py:1042`, `app/chamados/services/disputa_emissao.py:1344`, `app/chamados/models.py:3383`.
- **`None` já é um contrato real e ainda há chamadores que o tratam como êxito.** As APIs gêmeas afirmam `em_disputa=True` sem ler o retorno. A API de justificativa pode salvar sem chamado. Regularização grava lote e itens antes do nascimento. Agenda promove rascunhos depois da chamada. Triagem usa `chamado_fh.pk` na sessão e na justificativa da batida. Mover a primeira escrita dependente depois do aceite ou manter o ato inteiro com rollback, conforme a fronteira. A batida real segue pelo caminho vigente. Já tratam a recusa os caminhos de reemissão, reconciliação de grade e alerta avançado. `app/api/views.py:758`, `app/api/views_core.py:747`, `app/api/views.py:1956`, `app/chamados/services/regularizacao_ext.py:239`, `app/colaboradores/views.py:2462`, `app/ponto/services/triagem_batida.py:447`, `app/ponto/services/triagem_batida.py:471`, `app/ponto/services/triagem_batida.py:687`, `app/chamados/reconciliador.py:1123`, `app/ponto/management/commands/reconciliar_grade.py:527`, `app/ponto/management/commands/processar_alertas_avancados.py:141`.
- **`humano=True` já tem três usos diferentes.** O resgate é um ato sobre o chamado. Reabrir disputa também recria pergunta e precisa da proteção no seu próprio fluxo. Reabrir uma competência percorre chamados em lote e passa `humano=True` por outro motivo. Para desligado, aceitar só motivo próprio e autor explícito sob C. A competência aberta em lote segue seu fluxo sem forjar essa assinatura. Manter a trilha do resgate e o reset de `selecao_do_fechamento` nos escritores de disputa. `app/chamados/views_arquivar.py:63`, `app/chamados/services/acoes_dis

[truncado em 20000 de 31093 caracteres]

## 13/12 05:50 · sessao 0d831b2d8e46 · LOST-UPDATE-AUSENCIA · leitura · origem=Code

RESUMO: achado | proximo: fechar a ordem local de trava e construir os REDs | onde: app/ponto/services/ausencia.py:659

Os dois `save()` integrais estão presentes. `editar_ausencia_registro` grava a instância recebida, `rederivar_fim` só a atualiza **depois** de gravar, e `mudar_estado` decide pelo `status` em memória. A transação de `decidir` já junta a decisão e a invalidação da folha, mas recebe a mesma instância carregada antes da transação. O conteúdo foi conferido na cópia fornecida. A identidade do SHA por Git e o estado de produção ficam [nao verificado]. `app/ponto/services/ausencia.py:646–677,969–989,1065–1104,1743–1756`

## 1. Mapa das portas

| Porta | De onde vem a linha, transação, trava e escrita |
|---|---|
| **DP — Corrigir** | `get(pk)` na view, antes do POST chegar ao serviço. A tela e o serviço não abrem `atomic` para a edição nem travam a linha. `save()` integral, seguido de eventual rejulgamento do tipo. `app/ponto/views.py:2990–3042`, `app/ponto/services/ausencia.py:614–698` |
| **DP — aprovar, rejeitar, cancelar, editar período, lotes** | Instâncias selecionadas na view. `decidir` abre `atomic` por ato e grava por campos. A aprovação de um intervalo agrupa os irmãos em outro `atomic`. A rejeição de intervalo e os lotes chamam por item. Nenhum desses caminhos relê `Ausencia` sob trava antes de decidir. `app/ponto/views.py:2439–2553,2837–2876,2896–2975`, `app/ponto/services/ausencia.py:1052–1125` |
| **Anexo do DP e do colaborador** | DP carrega por PK e pode anexar a uma decidida. O endpoint do colaborador carrega por PK e dono e exige aberta. O reenvio do app parte da linha devolvida por `criar_ausencia` e tenta preencher apenas documento faltante. O serviço grava `documento` por campo e, se a instância diz `aguardando_documento`, faz outra escrita para passar ao DP. A porta não abre transação nem trava para unir as duas escritas. `app/ponto/views.py:2224–2246`, `app/api/views.py:1777–1811,3045–3106`, `app/ponto/services/ausencia.py:384–390,1006–1037` |
| **Nascimento e reabertura** | DP/PWA, app, copiloto, Resolver, materialização de disputa, regularização e abandono convergem em `criar_ausencia` ou `garantir_ausencia`. No nascimento, instância nova e `INSERT` integral em `atomic`, com constraint entre vivas. O ramo de relançamento busca uma rejeitada **antes** desse `atomic`, sem trava de `Ausencia`. A reversão explícita recebe o `get` do DP. Ambos passam por `_reabrir`, que faz saves por campos de anexo, descrição, transição e prazo. INSS e Resolver já entram com transação e trava do colaborador. `app/ponto/views.py:2610–2648,2759–2776,2799–2822`, `app/api/views.py:1777–1784`, `app/ponto/services/checar_ausencia.py:43–48`, `app/ponto/services/veredito_celula.py:365–367,499–507`, `app/chamados/services/materializacao.py:1082–1152`, `app/ponto/services/regularizacao.py:86–120`, `app/ponto/management/commands/marcar_abandono_provisorio.py:22–23,74–84`, `app/ponto/services/ausencia.py:392–434,529–562,602–611,1249–1329`, `app/ponto/models.py:839–844` |
| **Commands e cron A4** | `curar_ausencia_sem_fim` materializa as candidatas antes do apply, sem trava, e chama o save integral de `rederivar_fim`. H06 relê **a própria linha** com `FOR UPDATE OF self`, em `atomic` por item, confere a foto e chama edição. `rejulgar_status_por_tipo` seleciona a fila comum e chama o rejulgamento por campos. O cron de documentos materializa a fila sem trava e usa o prazo e o estado dessa seleção para transicionar por campos, depois pauta. O comando de zerar dados tem transação e usa a porta de `DELETE` de ensaio. `app/ponto/management/commands/curar_ausencia_sem_fim.py:26–60`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:126–189`, `app/ponto/management/commands/rejulgar_status_por_tipo.py:19–37`, `app/config/crons.py:766`, `app/ponto/management/commands/escalonar_documentos_ausencia.py:24–29`, `app/ponto/services/ausencia.py:1166–1189,1726–1756`, `app/ponto/management/commands/zerar_dados_operacionais.py:80–91` |
| **Férias** | O `save`/`delete` do agendamento chama o espelho/limpeza. O espelho lê as linhas pela FK de origem, insere pelo produtor e apaga as que saíram. Cancelar/remarcar tem `atomic`, trava agendamento e período primeiro. A rejeição admin trava também as ausências por PK e grava `status` e `atualizado_em` com trilha. O cron relê o agendamento sob trava antes de salvar seu status. O backfill trava as fontes antes das ausências no apply. Apply e reversão fazem `UPDATE` condicional só da FK de origem. `app/ferias/models.py:388–394,439–454`, `app/ferias/services.py:636–650,668–706,723–746,958–975`, `app/ponto/services/ausencia.py:1364–1404,1451–1510,1599–1610,1671–1722` |
| **Signals, vigias e Django admin** | Os receivers de `Ausencia` leem a linha. O cartório roda de forma síncrona, e o consumidor de cobrança/chamados roda em `on_commit`. Os comandos de reavaliar e fechar chamados leem o fato e atuam nos chamados. O cadastro de `Ausencia` no Django admin é só leitura. `app/ponto/signals.py:97–105,142–179,268–311`, `app/ponto/management/commands/reavaliar_ausencias_lancadas.py:23–54`, `app/ponto/management/commands/fechar_chamados_ausencia.py:24–42`, `app/ponto/admin.py:37–47` |

## 2. O que já está fechado

**A proteção de atomicidade das travas existentes está nesta cópia.** O varredor de leitura encontrou **57 de 57** `select_for_update` sob `atomic`, em **27 arquivos**, com **zero violações**. O recorte nominal de `TransactionTestCase` também encontrou zero arquivos sem referência, para um teto de cinco. Isso coincide com o resultado registrado para c1a, e a árvore contém a transação do backfill de férias e o teste de H06 fora de transação ambiente. O selo mede as travas existentes e a referência nominal dos testes. Assim, uma porta sem `select_for_update` pode passar pelo selo. Data do pouso em `main`, wrapper integral e execução em PostgreSQL [nao verificado]. `bin/atomicidade_da_porta.py:44–103`, `bin/tests/test_atomicidade_da_porta.sh:27–43,90–127`, `app/docs/RELATO.md:2525–2526,3354`, `app/ponto/services/ausencia.py:1671–1678`, `app/ponto/tests/test_atomicidade_rederivar_minutos.py:15–36`

**O recorte do atestado difere do relato do backlog.** O lote presente lê a linha e o arquivo para prévia, CSV e ZIP. As seis colunas `atestado_*` da O30-F3 não estão no modelo desta cópia, e a `0078` adiciona a FK de férias. O relato da candidata F3 documenta a exposição dos seis campos. O par com CID é, portanto, um RED condicionado à árvore que contém aquele escritor. Seus outros nomes, leitores e escritores [nao verificado]. `app/ponto/models.py:746–827`, `app/ponto/migrations/0078_ausencia_agendamento_ferias.py:5–19`, `app/ponto/services/atestados_lote.py:46–65,88–120,135–164`, `app/docs/BACKLOG.md:2656–2658`, `app/docs/RELATO-ARQUIVO.md:56065`

## 3. Censo por campo

O fecho dos **escritores de negócio** está no mapa acima e no registro estrutural da porta. O selo procura escritas fora dela e tem mutantes de `UPDATE` do decisor e `DELETE` externo. À parte ficam as migrações históricas de estado/prazo e os efeitos declarados das FKs, como `SET_NULL` e `CASCADE`. `app/core/portas.py:484–490`, `app/core/contratos_estruturais.py:127–138`, `app/ponto/tests/test_chokepoint_ausencia_gate.py:53–86`, `app/ponto/migrations/0057_a4_backfill_pendente.py:35–43,62–64`, `app/ponto/migrations/0058_a4_relogio_recomeca.py:37–42,59–64`, `app/ponto/migrations/0059_a4_d0_no_primeiro_dia_do_cron.py:32–36`, `app/ponto/models.py:789–807,818–823`

| Campos | Escritores e leitores diretos de produção |
|---|---|
| `tipo`, `data`, `data_fim`, `dias_corridos`, `minutos` | Criação e edição escrevem entradas. O modelo deriva fim, dias e minutos, persistidos também em transições e rederivação. Leem cobertura/precedência, fechamento, crédito parcial, exportação, cartório e o curador. `app/ponto/services/ausencia.py:473–497,648–659,987–989,1743–1755`, `app/ponto/models.py:887–921`, `app/ponto/turnos.py:2626–2655,2695–2699,2731–2734,2843–2856,2897–2931`, `app/ponto/precedencia.py:273,337–339,381`, `app/ponto/services/fechamento.py:878–905`, `app/ponto/services/credito_parcial.py:23–50`, `app/folha/export.py:70–87,117–121`, `app/ponto/signals.py:142–155`, `app/ponto/management/commands/curar_ausencia_sem_fim.py:29–57` |
| `status`, `prazo_documento` | Nascimento, `mudar_estado`, rejulgamento, reabertura e rejeição de férias. Anexo, decisão e cron chegam à transição. Leem a fila/contadores A4, modelo, telas/API, juiz de efeito, folha e consumidores de ausência em chamados. `app/ponto/services/ausencia.py:473–497,680–698,969–999,1034–1036,1102,1139–1189,1320–1327,1488–1498`, `app/ponto/models.py:713–744`, `app/ponto/views.py:2293–2425`, `app/api/views.py:1818–1836,3062–3074`, `app/ponto/turnos.py:2822–2856`, `app/chamados/services/silencio_ausencia.py:79–113`, `app/chamados/services/materializacao.py:1342–1377`, `app/chamados/services/tarefa_do_dia.py:329–331` |
| `documento`, `documento_referencia`, `descricao` | Nascimento, anexo e reabertura escrevem o documento. Edição, decisão e reabertura também escrevem descrição conforme o ato. Leem o gate de aprovação, o rejulgamento, o painel, o download, o grupo de irmãos, o reenvio, o lote e as cartas da troca. O backfill lê a marca da origem na descrição. `app/ponto/services/ausencia.py:473–497,652–653,687–689,745–780,1016–1036,1095–1097,1298–1319,1514–1518`, `app/ponto/views.py:2159–2246,2494–2501,2846–2849,2922–2925,2969–2975`, `app/api/views.py:1805–1811`, `app/ponto/services/atestados_lote.py:46–65,96,157–158`, `app/ponto/portas/celula.py:794–805,819–821`, `app/templates/ponto/partials/painel_ausencia.html:123–163,273–330` |
| `aprovado_por`, `aprovada_em`, `hora_ini`, `hora_fim`, `atualizado_em` | Decisão grava seus carimbos e período. O modelo autocarimba a decisão sem data e declara `auto_now` em `atualizado_em`. Leem a trilha/fecho do chamado, cartão do dia, cobertura parcial, vigia, detector de fato novo e reversão do H06. `app/ponto/services/ausencia.py:842–847,987–989,1040–1104`, `app/ponto/models.py:818–827,881–886`, `app/ponto/services/dia_decidido.py:555–577`, `app/ponto/turnos.py:2731–2734`, `app/ponto/services/vigia_ausencia.py:108–136,215–218`, `app/ponto/services/cartorio.py:383–415`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:120–130,152–159,188–190` |
| Identidade, autoria, origem e demais colunas alcançadas pelos saves integrais | O mapa inclui nascimento e rotinas de origem. `colaborador`, `registrado_por`, `chamado_origem`, `agendamento_ferias`, `hora_extra_100` e `criado_em` são colunas alheias à intenção de Corrigir e do curador. O gate lê o autor/dono, o app ordena pela criação e HJ-091 lê a origem. `app/ponto/models.py:746–748,775–778,789–827`, `app/ponto/services/ausencia.py:101–111,473–497,773–779,1364,1599–1610`, `app/api/views.py:1817–1820` |

**Teste.** A4 cobre nascimento, anexo, D+7, aprovação, carimbo e reabertura. Os testes de edição cobrem faixa, minutos e cancelamento. Há cobertura separada de rejulgamento, projeção, HJ-091, H06, API e limpeza de upload. Fixtures diretas e mutantes são escritores de teste. O fecho de **todos** os consumidores transitivos e de **todas** as fixtures do app ficou [nao verificado]. `app/ponto/tests/test_a4_estados_com_porta.py:92–180,255–269,285–357`, `app/ponto/tests/test_editar_cancelar_ausencia.py:21–89`, `app/ponto/tests/test_ausencia_tipo_rejulga.py:31–69`, `app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:102–128,158–187,342–450`, `app/ponto/tests/test_hj091_ferias_derivadas.py:82–108,509–542`, `app/ponto/tests/test_atomicidade_rederivar_minutos.py:15–36`, `app/ponto/tests/test_anexo_nao_sobrevive_a_linha_que_nao_nasceu.py:138–184`, `app/api/tests/test_a4_ausencia_aberta_api.py:43,68–75`, `app/ponto/tests/test_lote7_selo_escritor_acorda.py:345–351`

## 4. Leis herdadas e ordem de trava

- **HJ-091.** A linha diária de férias pertence ao agendamento. As portas genéricas recusam tanto a derivada quanto a edição **para** férias, inclusive se a origem antiga estiver nula. O caminho das férias preserva **Agendamento → Período → Ausência**. O backfill é uma escrita própria de origem, com releitura e recusa se surgir fonte fora do conjunto travado. `app/ponto/services/ausencia.py:67–98,1168–1172,1614–1616,1640–1651,1671–1684,1743–1748`, `app/ferias/services.py:636–650,691–706`
- **AUSENCIA-TIPO-REJULGA e A4.** Trocar o tipo reabre o julgamento de uma linha **aberta** pelo tipo e documento atuais. Se deve documento, ganha prazo. Se a bola é do DP, o prazo cai. A decisão já tomada é preservada. No vencimento sem peça, a bola vai ao DP com Pauta. Só o DP decide se vira falta ou abono. `app/docs/TICKETS.md:449–453,1050`, `app/ponto/services/ausencia.py:671–698,926–944,1149–1189`
- **P13.** Estado passa pelo escritor com validação e trilha. A origem válida depende também **do ato**. A máquina admite sair de `rejeitada` para reabrir, mas a aprovação normal parte de abertas, a declaração de período parte de aprovada, e reverter rejeição é ação explícita e motivada. Aplicar só a tabela à linha relida ainda deixa a aprovação comum ou o cron usurparem uma reabertura. `app/ponto/services/ausencia.py:887–888,914–923,955–999,1249–1282`, `app/ponto/views.py:2837–2849,2896–2909`
- **LOTE 7.** O predicado da folha decide o universo. Mudança nos seis insumos invalida as competências dos trechos efetivamente ocupados antes e depois. Estado aberto para aberto, sem mudança de insumo, deixa o carimbo. Sem fim, vale o teto do juiz. Em decisão que também declara período, há uma invalidação do ato inteiro. `app/ponto/services/ausencia.py:115–195,1074–1080,1121–1125`

**Há caminho para ciclo.** INSS e Resolver já seguram **Colaborador antes de Ausência** quando o lançamento reabre a rejeitada existente. No outro sentido, H06 segura **Ausência primeiro** e o `save` pode chegar pelo signal síncrono ao cartório e pedir **Empresa → Colaborador**. Uma decisão em `atomic` também retém a linha após o `UPDATE` e pode seguir esse caminho. A troca de plantão explicita a inversão ao travar as cartas antes de chamar `editar_dia`, que trava Colaborador. O `on_commit` da cobrança é outro caminho e roda depois da liberação. O ciclo é inferido do grafo, com o mesmo PK e célula elegível. Deadlock executado [nao verificado]. `app/ponto/views.py:2616–2638`, `app/colaboradores/services/colaborador.py:94–102`, `app/ponto/services/veredito_celula.py:365–367,499–507`, `app/ponto/services/ausencia.py:392–434,989,1078–1104,1306–1327`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:137–173`, `app/ponto/signals.py:97–105,170–174,277–299`, `app/ponto/services/cartorio.py:1055–1092,2415–2447,2479–2485`, `app/ponto/portas/celula.py:701–712,789–812`

A ordem escrita de conversas é **Colaborador → Disputa → Chamado → Pergunta**. A de férias é local. O aval H12H06 retirou a adoção de uma ordem global que incluía Ausência e deixou a questão em fila. Portanto, **Colaborador antes de Ausência** é a proposta para as portas genéricas deste recorte. INSS e Resolver já chegam assim. H06 e troca precisam ser considerados juntos, e o cartório já tem tratamento para a lavra que exige Empresa quando o chamador chega com Colaborador travado. `app/chamados/models.py:3150–3160,3180–3224`, `app/ferias/services.py:636–650`, `app/docs/RELATO-ARQUIVO.md:47761–47762,55411–55414`, `app/ponto/services/cartorio.py:2422–2447,2495–2499`

## 5. Campos que precisam chegar ao banco

Para uma escrita que deve carregar as derivações de `Ausencia.save`, o conjunto é **`data_fim`, `dias_corridos`, `minutos`, `aprovada_em`**. O último também deriva, quando uma linha decidida está sem carimbo. Ao trocar os saves integrais de edição e rederivação, levar **`atualizado_em`** preserva o `auto_now`, lido pelo cartório e pela reversão do H06. A edição soma `tipo`, `data` e `descricao` quando fornecida. A rederivação grava os derivados da linha relida. A ordem interna do modelo merece um controle de legado: ele calcula minutos da falta aprovada **antes** de preencher fim ausente, de modo que a primeira passagem de uma falta sem fim pode usar só o dia inicial. Essa ordem é a caracterização existente. `app/ponto/models.py:823–827,881–921`, `app/ponto/services/ausencia.py:648–659,981–989,1743–1755`, `app/ponto/services/cartorio.py:383–415`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:126–130,152–159`, `app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:31–35`

## 6. Matriz de transições e REDs

Os REDs abaixo foram deduzidos do código. Execução contra banco [nao verificado]. Para provar **a perda**, duas instâncias e gravações em sequência bastam, congelando a seleção do cron em seu caso. Para provar **a espera, a releitura depois do commit e a ordem**, usar duas conexões PostgreSQL com barreiras, no molde do teste transacional de corrida já existente. `app/ponto/tests/test_f9a1_race_rejeitar.py:1–8,49–93`, `app/ponto/tests/test_atomicidade_rederivar_minutos.py:21–36`

| Par e ordem de gravação | O que se perde hoje | Resultado pela regra e RED |
|---|---|---|
| **Decisão → edição velha** | O save integral pode repor `status`, `prazo_documento`, decisor, data da decisão e horas do período antigos. Se o tipo mudou a partir de uma foto aberta, a edição ainda pode rejulgar o estado que acabou de repor. | Editar os campos pedidos preserva a decisão, seus carimbos e o período. **RED:** carregar duas fotos, rejeitar ou aprovar uma com carimbos, corrigir a outra e comparar no banco. `app/ponto/services/ausencia.py:646–698,976–989,1086–1104` |
| **Edição → decisão velha** | A transição parcial pode repor `data_fim`, `dias_corridos` e `minutos` antigos. Pode deixar início novo com fim velho. A descrição composta na view também pode partir do texto antigo. | A decisão autorizada usa o range e o tipo corrigidos. Se a edição passou a exigir documento, a aprovação normal é recusada. **RED:** mover a faixa e decidir pela foto velha, depois conferir range/minutos. Em outro caso, trocar para tipo que deve documento e exigir recusa. `app/ponto/services/ausencia.py:680–698,762–780,969–989`, `app/ponto/models.py:906–920`, `app/ponto/views.py:2494–2501,2837–2849,2969–2975` |
| **Anexo → edição velha** | O save integral repõe o nome anterior de `documento`, inclusive vazio, e pode repor a espera pelo colaborador e o prazo removido. | Documento novo e edição coexistem. Com a peça entregue, linha ainda aberta fica com o DP, sem prazo. **RED:** anexar em uma foto, editar a outra e conferir arquivo, estado e prazo. `app/ponto/services/ausencia.py:648–698,926–944,1016–1037` |
| **Edição → anexo velho** | A escrita de `documento` é estreita. A transição feita em seguida pela foto velha pode repor fim, dias e minutos da faixa anterior ou registrar uma transição que a edição já realizou. | Anexar sobre o registro atual, preservando a faixa e passando a bola uma vez, se ainda devida. **RED:** mover início e fim, anexar na foto anterior e conferir novo range, anexo e trilha. `app/ponto/services/ausencia.py:969–999,1016–1037` |
| **Leitura gravada do atestado → edição ou rederivação velha** | Na candidata com a F3, o save integral pode repor CID e os demais valores anteriores das seis colunas. O lote desta cópia só lê. | A leitura registrada e o ato que corrige a ausência coexistem. **RED na árvore F3:** gravar CID por sua porta, editar e rederivar com duas fotos anteriores e conferir o CID persistido. Escritor e resultado nesta cópia [nao verificado]. `app/docs/BACKLOG.md:2658`, `app/docs/RELATO-ARQUIVO.md:56065`, `app/ponto/services/ausencia.py:659,1750`, `app/ponto/services/atestados_lote.py:107–164` |
| **Decisão → cron com fila velha** | O cron pode repor `aguardando_decisao` sobre `rejeitada`, regravar `aprovada_em` e outros derivados da foto antiga e abrir Pauta já sem causa. `aprovado_por` pode ficar como resíduo da decisão, pois o cron não o inclui. | Preservar a decisão e pular o item sem nova Pauta. **RED:** interromper após materializar a fila, 

[truncado em 20000 de 26657 caracteres]

## 13/12 05:48 · sessao 5b1b548969f7 · - · - · origem=Ronald (tmux)

**Leis e contrato.** A fonte é a linha de `Ausencia` no banco pela PK, com o catálogo vigente e `estado_inicial` para julgar documento e dono. A unidade é um registro com intervalo. Edição, transição, carimbos e efeitos do ato partem da mesma leitura travada. `Single Writer Principle` é o padrão da cura. A projeção da folha mantém o contrato do LOTE 7. `app/ponto/services/ausencia.py:7-23,115-175,926-944`; `app/docs/GLOSSARIO.md:11-12,25`.

- **HJ-091.** Férias vêm do agendamento pela FK, inclusive para rejeitar e apagar, e as portas genéricas recusam alterar linhas de férias ou convertê-las para férias. O backfill só escreve a FK com trilha própria e carimbo parado. `app/ponto/services/ausencia.py:67-98,1451-1510,1640-1651`.
- **AUSENCIA-TIPO-REJULGA.** Mudou o tipo de uma linha aberta, aplica-se o juiz com o documento vigente. O DP recebe a bola quando o tipo não exige documento ou o documento chegou. Tipo que exige sem anexo atribui prazo ao colaborador. Aprovação e rejeição existentes permanecem. `app/docs/TICKETS.md:1050`; `app/ponto/services/ausencia.py:671-699,926-944`.
- **A4/P13.** `mudar_estado` julga transições das genéricas e grava trilha. A aprovação comum exige a condição da porta de aprovação e não pode desfazer uma rejeição concorrente só porque a tabela admite `rejeitada → aprovada` em outros atos. Prazo vencido de quem ainda deve documento passa ao DP com Pauta. `CLAUDE.md:26-28`; `app/ponto/services/ausencia.py:762-780,880-999,1149-1190,1249-1282`; `app/ponto/views.py:2451-2467,2836-2849`.
- **LOTE 7.** O predicado de folha seleciona os registros e os seis insumos lidos do banco. Só mudança efetiva invalida a união dos trechos antes e depois. A decisão com período é um ato e uma invalidação. Em férias, cada rejeição dispara `post_save` e grava trilha dentro da transação. `app/ponto/services/ausencia.py:115-175,1074-1080,1121-1125,1468-1510`; `app/ponto/tests/test_lote7_selo_escritor_acorda.py:1-25`.

**Travas.** Nas portas genéricas que já têm Colaborador, a Ausência entra depois do Colaborador. `veredito_celula` pega C antes de `criar_ausencia`, que pode reabrir e atualizar a mesma linha. O sentido inverso é alcançável na decisão de uma foto antiga: depois de gravar A, o `post_save` síncrono julga a célula, normalmente pedindo Empresa e depois C. A interlevação que fecha o ciclo é a aprovação de foto aberta que foi rejeitada no banco, concorrendo com Resolver que tomou C e está reabrindo aquela rejeitada. O ciclo foi deduzido do código, sua execução em duas conexões está [nao verificado]. O comando H06 já toma A isolada como primeira trava e deve mudar a entrada se edição passar a exigir C. Férias preservam Agendamento → Período → Ausência por PK, com `of=('self',)` na rejeição em vez do join implícito em `colaborador__nome`. `app/ponto/services/veredito_celula.py:365-367,499-507`; `app/ponto/services/ausencia.py:392-398,433-434,989,1078-1080,1306-1327,1484-1490`; `app/ponto/signals.py:99-105,170-174`; `app/ponto/services/cartorio.py:1055-1093,2415-2447,2479-2485`; `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:6-16,137-146,169`; `app/ferias/services.py:636-650,691-706`.

**ATOMICIDADE.** Rodei em leitura o varredor AST e a parte de dívida do selo. Deram 57/57 travas cobertas, 27 arquivos, 0 violações e 0 arquivos sem `TransactionTestCase` que os cite, com teto 5. Isso atesta os dois braços no snapshot, sem certificar histórico de deploy [nao verificado]. As portas sem `select_for_update` sequer são cobradas pelo braço AST, e nomear módulo não prova a espera pela trava de cada ato. `bin/atomicidade_da_porta.py:44-103`; `bin/tests/test_atomicidade_da_porta.sh:99-127`; `app/docs/RELATO.md:2524-2526`.

**Perguntas de lei: 0** para as corridas delimitadas. A pergunta registrada sobre sobreviver à retirada e posterior reinclusão de um dia na janela de férias é de outra obra. `app/ponto/services/ausencia.py:683-689,914-944,1006-1037,1149-1190`; `app/docs/BACKLOG.md:742`. Os seis `atestado_*` estão previstos para O30/0079. Os campos atuais do modelo terminam sem essas colunas, de modo que a perda concreta de CID nesta árvore permanece inaplicável. `app/docs/BACKLOG.md:2656-2658`; `app/ponto/models.py:746-827`; `app/ponto/migrations/0078_ausencia_agendamento_ferias.py:5-18`.

## 13/12 05:47 · sessao 82451a1fa481 · - · - · origem=Ronald (tmux)

**Diagnóstico confirmado por leitura.** `editar_ausencia_registro` usa a instância recebida e faz `save()` integral. `rederivar_fim` faz o mesmo e só atualiza a instância depois da gravação. `mudar_estado` julga pelo estado da instância recebida e grava campos específicos, inclusive `aprovada_em`, `minutos`, `dias_corridos` e `data_fim`. `decidir` põe a gravação e a invalidação em `atomic`, porém usa a mesma instância anterior à transação. [Edição](app/ponto/services/ausencia.py:614), [rederivação](app/ponto/services/ausencia.py:1743), [transição](app/ponto/services/ausencia.py:969), [decisão](app/ponto/services/ausencia.py:1065).

- **Edição × decisão.** Edição velha por último repõe `status`, `prazo_documento`, `aprovado_por`, `aprovada_em`, `hora_ini` e `hora_fim` antigos. Na ordem inversa, uma decisão na cópia velha repõe `data_fim`, `dias_corridos` e `minutos`, podendo combinar fim antigo com início novo. `descricao` é compartilhada pelas duas portas e o cancelamento/rejeição em lote hoje concatena texto com uma descrição lida antes do ato. [Edição](app/ponto/services/ausencia.py:646), [transição](app/ponto/services/ausencia.py:976), [carimbos](app/ponto/services/ausencia.py:1086), [descrição da rejeição](app/ponto/views.py:2494), [descrição do cancelamento](app/ponto/views.py:2969).
- **Edição × anexo.** Edição velha por último repõe ponteiro `documento` antigo e pode recolocar `aguardando_documento` e prazo retirado. Anexo velho por último atualiza só `documento` na primeira gravação, mas a transição subsequente repõe as derivações antigas. A API só aceita pendente pela leitura que antecede o serviço, e DP aceita anexo em qualquer status. [Anexo](app/ponto/services/ausencia.py:1016), [API](app/api/views.py:3062), [DP](app/ponto/views.py:2224).
- **Edição × leitura do atestado.** O relatório existente lê linhas e arquivos e devolve prévia, CSV ou ZIP. O modelo no recorte de campos e o cabeçalho do CSV não têm as seis colunas `atestado_*`. O relatório histórico da candidata reprovada documenta a exposição dos seis campos da 0079. O RED de CID fica condicionado à árvore que contém o respectivo escritor. [Modelo](app/ponto/models.py:779), [CSV](app/ponto/services/atestados_lote.py:107), [view](app/relatorios/views.py:378), [candidata](app/docs/RELATO-ARQUIVO.md:56065).
- **Cron × decisão.** Cron materializa fila sem trava, vê prazo velho e pode trocar `rejeitada` por `aguardando_decisao` e abrir pauta, deixando os carimbos da decisão coexistirem com o estado aberto. Reler o banco e aceitar só a tabela é insuficiente: ela permite `rejeitada → aguardando_decisao` e `rejeitada → aprovada`. Cron precisa exigir o estado e prazo que autorizam aquele ato, DP precisa conservar a guarda da decisão normal. [Cron](app/ponto/services/ausencia.py:1166), [máquina](app/ponto/services/ausencia.py:914), [aprovação](app/ponto/views.py:2836), [A4](app/config/crons.py:763).

**Atomicidade.** O varredor AST de produção executado diretamente em leitura apresentou 57/57 travas sob `atomic`, 27 arquivos e 0 violações. Reproduzi o item nominal da dívida em leitura e as 27 portas têm `TransactionTestCase` que as nomeiam. O wrapper completo cria temporários e não foi executado. O código do backfill está sob transação e já há teste fora de transação ambiente para ele e para o H06. O selo prova a cobertura das travas presentes. Pouso remoto e data do merge [nao verificado]. [Varredor](bin/atomicidade_da_porta.py:92), [critérios](bin/tests/test_atomicidade_da_porta.sh:27), [fixture temporário](bin/tests/test_atomicidade_da_porta.sh:38), [dívida nominal](bin/tests/test_atomicidade_da_porta.sh:90), [backfill](app/ponto/services/ausencia.py:1671), [teste do backfill](app/ponto/tests/test_hj091_ferias_derivadas.py:82), [teste H06](app/ponto/tests/test_atomicidade_rederivar_minutos.py:15).

**Ordem.** Há ciclo potencial entre troca e Resolver. O primeiro prende `Ausencia` com `of=('self',)` por PK e chama `editar_dia`, que prende `Colaborador`. O Resolver prende `Colaborador` e pode escrever a mesma linha rejeitada, pela reabertura em `criar_ausencia`. INSS também toma `Colaborador` antes. O H06 prende só a ausência, mas seu `save` dispara julgamento síncrono que pode tomar Empresa e Colaborador. O callback de cobrança roda pós-commit. A ordem para as quatro entidades de conversa está escrita, e a ordem de férias é agendamento → período → ausência. O aval H12H06-B-SIMPLES deixou em fila uma ordem global para as famílias. A execução do deadlock no snapshot [nao verificado]. [Troca](app/ponto/portas/celula.py:789), [editar dia](app/ponto/portas/celula.py:701), [Resolver](app/ponto/services/veredito_celula.py:365), [gravação do Resolver](app/ponto/services/veredito_celula.py:499), [reabertura](app/ponto/services/ausencia.py:392), [INSS](app/ponto/views.py:2616), [H06](app/ponto/management/commands/rederivar_minutos_h06_comp11.py:137), [signal](app/ponto/signals.py:170), [cartório](app/ponto/services/cartorio.py:1064), [callback](app/ponto/signals.py:277), [conversas](app/chamados/models.py:3152), [férias](app/ferias/services.py:636), [aval da ordem](app/docs/RELATO-ARQUIVO.md:47761).

**Demais portas.** Criação pelo DP, PWA, app, copiloto, Resolver, disputa, regularização e abandono converge em `criar_ausencia`: instância nova e `INSERT` sob `atomic`, com unicidade entre vivas. O ramo de reabrir lê a rejeitada existente e grava `documento`, `descricao`, transição, prazo em escritas por campo. O H06 relê a linha sob trava e chama edição. O curador sem fim materializa a fila antes do apply. O rejulgador de tipo itera seleção comum. Exclusão em ensaio usa guarda própria e `atomic` no comando. Férias materializa pelo `save` do agendamento e apaga por origem. Cancelamento admin relê e trava agendamento e período e depois trava as ausências por PK, grava `status` e `atualizado_em` e mantém a trilha. Backfill/reversão escrevem só a FK de origem. [Criação](app/ponto/services/ausencia.py:529), [unicidade](app/ponto/models.py:839), [DP](app/ponto/views.py:2616), [PWA](app/ponto/views.py:2759), [API](app/api/views.py:1768), [copiloto](app/core/views_ia.py:983), [disputas](app/chamados/services/materializacao.py:1082), [disputa por resposta](app/chamados/services/materializacao.py:1132), [regularização](app/ponto/services/regularizacao.py:86), [abandono](app/ponto/management/commands/marcar_abandono_provisorio.py:22), [reabertura](app/ponto/services/ausencia.py:1298), [curador](app/ponto/management/commands/curar_ausencia_sem_fim.py:29), [rejulgador](app/ponto/management/commands/rejulgar_status_por_tipo.py:25), [ensaio](app/ponto/management/commands/zerar_dados_operacionais.py:80), [espelho](app/ferias/models.py:439), [cancelamento admin](app/ferias/services.py:691), [rejeição](app/ponto/services/ausencia.py:1484), [origem](app/ponto/services/ausencia.py:1599), [reversão](app/ponto/services/ausencia.py:1719).

## 13/12 05:47 · sessao 0698e28a6704 · - · - · origem=Ronald (tmux)

**Produção.** O registro estrutural declara `ponto/services/ausencia.py` como escritor de `Ausencia`. O Django admin registra o modelo em modo de leitura. A catraca testa escrita no caminho errado, inclusive `UPDATE` do decisor e `DELETE` diretamente em férias. `app/core/portas.py:484–490`, `app/core/contratos_estruturais.py:127–138`, `app/ponto/admin.py:37–42`, `app/ponto/tests/test_chokepoint_ausencia_gate.py:53–86`.

| Operação | Escrita |
|---|---|
| Criação | Colaborador, tipo, início, fim, dias, minutos, descrição, status, prazo, autoria, carimbos, documento e origens no `INSERT`. `app/ponto/services/ausencia.py:473–497,529–562` |
| Edição e rederivação | Edição atribui tipo, data, fim, dias, minutos e descrição presente. Ambas fazem `save()` integral. A rederivação atualiza a instância somente depois. `app/ponto/services/ausencia.py:646–659,1743–1755` |
| Status, decisão, cron | O escritor comum usa status da instância e grava status, prazo quando aplicável, `aprovada_em`, minutos, dias e fim. Decisão acrescenta decisor, data, descrição e período conforme o ato. Cron e rejulgamento passam pelo mesmo escritor. O rejulgamento pode fazer escrita adicional do prazo. `app/ponto/services/ausencia.py:680–698,969–1003,1052–1104,1168–1189` |
| Anexo e reabertura | Anexo grava `documento` por campo e pode mudar estado. Reabertura pode gravar `documento`, acrescentar `descricao`, transicionar e fixar prazo, em saves separados. Chamada tanto por relançamento quanto pelo DP. `app/ponto/services/ausencia.py:392–433,1006–1037,1249–1329` |
| Férias, ensaio e histórico | Espelho cria/apaga, cancelamento rejeita sob trava por PK, backfill/reversão atualiza só a FK, ensaio apaga. As migrações históricas têm `UPDATE` por campo para prazo/status. `app/ponto/services/ausencia.py:1364–1402,1451–1510,1599–1610,1671–1695,1719–1740`, `app/ponto/migrations/0057_a4_backfill_pendente.py:35–43`, `0058_a4_relogio_recomeca.py:37–42`, `0059_a4_d0_no_primeiro_dia_do_cron.py:32–36` |

**Leitores diretos e autoridades.** Status/tipo/range/minutos/período em `app/ponto/turnos.py:2608–2651,2697–2699,2731–2734,2843–2856,2897–2931`; cobertura e precedência em `app/ponto/precedencia.py:273,337–339,381`; folha em `app/ponto/services/ausencia.py:126–139`, `app/folha/export.py:70,87,117–121`, `app/ponto/services/credito_parcial.py:30,50`; estado/documento/prazo operacional em `app/ponto/models.py:714–744,857–872`, `app/ponto/services/ausencia.py:689,745–762,1139–1143,1168–1189`, `app/ponto/views.py:2154–2246`, `app/api/views.py:1805–1836,3062–3074`; arquivo existente em `app/ponto/services/atestados_lote.py:46,96,157–158` e `app/ponto/portas/celula.py:794–805,819–821`; carimbos em `app/ponto/services/dia_decidido.py:561–577`, `app/ponto/services/vigia_ausencia.py:108–136,215–218`, `app/ponto/services/cartorio.py:383–415`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:120–123,154–156`; sinais em `app/ponto/signals.py:142–179,277–299`; chamados em `app/chamados/services/silencio_ausencia.py:79–113`, `app/chamados/services/materializacao.py:1306–1310,1342–1349,1373–1377`, `app/chamados/services/tarefa_do_dia.py:329–331`. O fecho de todos os consumidores indiretos e fixtures da aplicação ficou [nao verificado].

**Testes dos atos.** DP e parcelas `app/ponto/tests/test_a4_estados_com_porta.py:92–122,140–180,233–269,292–357`; rejulgamento `app/ponto/tests/test_ausencia_tipo_rejulga.py:31–56`; projeções e efeitos `app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:111–128,164–187,335–450,461,630`; H06 `app/ponto/tests/test_h12h06b_rederivar_minutos.py:219–220,282,299`; HJ‑091 `app/ponto/tests/test_hj091_ferias_derivadas.py:84,509–542,630,901`; limpeza de anexo `app/ponto/tests/test_anexo_nao_sobrevive_a_linha_que_nao_nasceu.py:157–184`; API `app/api/tests/test_a4_ausencia_aberta_api.py:68–75`, `app/api/tests/test_atestado_por_minutos.py:114`, `app/api/tests/test_bo_atestado_409_mudo.py:47–63`; retorno da cobrança `app/chamados/tests/test_o261_e1_ausencia_rejeitada_devolve.py:69,136–137,181`. Execução dos REDs de concorrência [nao verificado].

**Integração.** A máquina admite `rejeitada → aprovada`, enquanto a porta de aprovação lê só abertas. É necessário validar a origem admissível do ato após a trava, preservando a edição de período de aprovada e o cancelamento. `app/ponto/services/ausencia.py:912–923`, `app/ponto/views.py:2837,2904–2907,2965–2971`. O anexo direto do colaborador tem guarda explícita de aberta, enquanto o reenvio do mesmo fato pode anexar em aprovada sem documento. `app/api/views.py:1805–1811,3045–3074`, `app/ponto/services/ausencia.py:384–390`.

**Ordem de trava.** `trocar_plantao` trava cartas Ausencia e depois passa por `editar_dia`, que trava Colaborador. O signal síncrono também pode sair de uma Ausencia bloqueada para Empresa e Colaborador. O lançamento INSS e o veredito fornecem a direção Colaborador antes da gravação, que pode reabrir uma rejeitada existente. Isso dá um ciclo possível no desenho atual e exige preordenar os caminhos ao adicionar a trava. `app/ponto/portas/celula.py:701–712,789–812`, `app/ponto/signals.py:97–105,170–174`, `app/ponto/services/cartorio.py:1055–1092,2426–2447,2479–2485`, `app/ponto/views.py:2628–2631`, `app/ponto/services/veredito_celula.py:200,365,500–505`, `app/ponto/services/ausencia.py:392–433`.

## 13/12 05:43 · sessao 2c2455c9cc79 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

O C16 agora usa uma cópia própria da porta para cada um dos três casos. Removi `repoe_juiz` e os dois testes da reposição, preservei as asserções dos casos e reduzi o selo de 453 para 433 linhas. [bin/tests/test_suite_pista_c16.sh](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-053741/bin/tests/test_suite_pista_c16.sh:408) [nao verificado]

A base local e a candidata rodaram em raízes temporárias sob `bin/` e saíram com `rc=0`. Para D4, alterei isoladamente o `certifica_rc` esperado de `127` para `126` nas duas ausências e de `0` para `126` na sobrescrita. Cada quebra encerrou o selo com `rc=1` e a mesma mensagem na base e na candidata. [app/r.md](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-053741/app/r.md:15)

O mutante que remove a cópia e os dois `export` falhou na guarda do segundo caso de ausência. A guarda também recusou um link para a fonte e um juiz com bytes diferentes. Ao retirar a guarda, a rodada com essas duas alterações saiu com `rc=0`. [app/r.md](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-053741/app/r.md:31)

A execução na main, a suíte com banco e a certificação pelo Code e pelo opus ficam [nao verificado]. [nao verificado]

## 13/12 05:40 · sessao ed6f1b431dbe · SMOKE-PRAZO-CURTO-DEMAIS · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: recuperar a cobertura do alarme positivo curto após a partida | onde: app/core/tests/test_smoke_feriado_chromium_encerramento.py:155

### Vermelho da suite [nao verificado]

O único vermelho dos 20.075 testes saiu da espera por `construcao.pronta`: aos 30 ms, o chamador ainda esperava a publicação que vem depois da entrada no `Popen`. A pane injetada no relógio só pode ocorrer na leitura seguinte, ao calcular o saldo do alarme. O atraso de 150 ms reproduziu o mesmo erro na base em 0,032 s. O vermelho localiza o vencimento na espera pela partida. Quanto desse tempo foi gasto no `Popen` ou no escalonamento da thread fica [nao verificado]. `x_vermelho.txt:15` `x_vermelho.txt:21` `app/core/tests/smoke_processo.py:27` `app/core/tests/smoke_processo.py:48` `app/core/tests/smoke_processo.py:52` `app/core/tests/test_smoke_feriado_chromium_encerramento.py:68`

### BLOQUEIO

- **A entrada inválida perdeu a cobertura do alarme com saldo positivo curto.** Com partida rápida, um defeito que elevasse saldos entre 0 e 100 ms para 500 ms faria a main ultrapassar o teto de 350 ms. Na cópia, o mesmo defeito deixaria intacto o saldo próximo de 1 s e o teste poderia passar. Os dois testes de 80 ms forçam vencimento durante a construção, e o que inspeciona o alarme exige saldo zero. Dá para recuperar essa prova com folga para o lançamento e um saldo curto controlado depois da partida. Esse contraexemplo é por leitura, com execução [nao verificado]. `app/core/tests/smoke_processo.py:52` `app/core/tests/test_smoke_feriado_chromium_encerramento.py:43` `app/core/tests/test_smoke_feriado_chromium_encerramento.py:80` `app/core/tests/test_smoke_feriado_chromium_encerramento.py:150`

### Testes mudados e mutantes [nao verificado]

| Teste | O que continua pegando | [nao verificado]
|---|---|
| Falha ao calcular saldo | Injeta a falha depois da criação do filho e exige a mesma exceção, recolhimento com `SIGKILL` e retorno em menos de 1 s para um filho que dormiria 3 s. No anexo, **A** morre pelo código `0` em vez de `-9`, e **B** pela troca da instância da exceção. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:68` `app/core/tests/test_smoke_feriado_chromium_encerramento.py:73` `app/core/tests/test_smoke_feriado_chromium_encerramento.py:76` |
| Falha no `Timer.start` | Continua exigindo a mesma exceção e recolhimento com `SIGKILL`. No anexo, **A** morre primeiro pelo tempo de espera natural, 3,168 s contra o teto de 1 s. **B** morre pela identidade da exceção. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:136` `app/core/tests/test_smoke_feriado_chromium_encerramento.py:145` |
| Entrada inválida | Continua exigindo `AssertionError` de prazo com `UnicodeEncodeError` no contexto e retorno antes do sono natural. **A** e **B** passam nesse caso porque alteram o tratamento de falha na preparação ou partida do alarme, anterior ao `communicate`. O mutante existente que cancela o alarme antes da saída do contexto ainda esbarra, por leitura, no sono de 2,5 s contra o teto de 2 s. A execução desse mutante fica [nao verificado]. `app/core/tests/smoke_processo.py:53` `app/core/tests/smoke_processo.py:61` `app/core/tests/test_smoke_feriado_chromium_encerramento.py:154` `app/core/tests/smoke_feriado_chromium_mutantes.py:428` |

A entrega registra os três verdes com 150 ms de atraso em 0,156 s, 0,155 s e 1,001 s. O recorte confirma dois `FAIL` para cada mutante, nos testes de relógio e `start`. O vermelho da suite identifica outro SHA. A certificação de `f8895eb` e a aplicação exata dos patches ficam [nao verificado]. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:56` `app/core/tests/test_smoke_feriado_chromium_encerramento.py:124` `app/core/tests/test_smoke_feriado_chromium_encerramento.py:150` `x_recorte.txt:5` `x_recorte.txt:8` `x_vermelho.txt:32`

### FILA

- **Partida abaixo de 200 ms.** Nenhuma asserção de sucesso do arquivo exige isso. Os cenários de 80 ms querem o vencimento durante a construção e dão janelas separadas de 500 ms ou 1 s para observar o trabalho da thread. Os demais usam prazos de chamada de 1 s ou mais, ou recusam o prazo antes do `Popen`. Nos cenários CDP, os 1.000 ms contam da publicação de `fim` até a saída do dublê. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:41` `app/core/tests/test_smoke_feriado_chromium_encerramento.py:94` `app/core/tests/test_smoke_feriado_chromium_encerramento.py:100` `app/core/tests/test_smoke_feriado_chromium_encerramento.py:110` `app/core/tests/test_smoke_feriado_chromium_encerramento.py:167` `app/core/tests/test_smoke_feriado_chromium_encerramento.py:175` `app/core/tests/test_smoke_feriado_chromium_encerramento.py:383` `app/core/tests/test_smoke_feriado_chromium_encerramento.py:447`
- **Máquina cheia.** Os tetos de 1 s incluem partida, escalonamento e recolhimento. Na entrada inválida, a partida ainda disputa o prazo de 1 s, e a duração total pode passar de 2 s se o alarme, a saída do filho ou o retorno do chamador atrasarem. A asserção de duração roda depois do retorno, e `Future.result()` espera sem timeout próprio. Os 3 s do brief ficam [nao verificado] como limite garantido. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:66` `app/core/tests/test_smoke_feriado_chromium_encerramento.py:134` `app/core/tests/test_smoke_feriado_chromium_encerramento.py:150` `app/core/tests/smoke_processo.py:27` `app/core/tests/smoke_processo.py:31` `app/core/tests/smoke_processo.py:63`
- **Falso verde herdado.** O teste que quer provar que o prazo vence sem o callback aceita a mensagem do timeout da construção. Se a thread atrasar mais de 1 s, ele pode passar sem exercer o epílogo que pretendia verificar. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:100` `app/core/tests/smoke_processo.py:29` `app/core/tests/smoke_processo.py:67`

### Quem lê `smoke_processo`

A cópia tem 37 módulos de teste que chamam o helper: 27 em `core`, 3 em `chamados`, 2 em `escala`, 4 em `pautas` e 1 em `ponto`. O selo também lê o fonte, e o executor de mutantes inspeciona e substitui as funções em memória. No diff fornecido, a mudança de cobertura está nos três testes de encerramento: os caminhos de falha pós-partida ficaram mais estáveis na prova de 150 ms, e o alarme positivo curto perdeu o caso descrito no bloqueio. Os demais chamadores, o selo e o executor de mutantes ficaram fora do diff. `app/core/tests/test_smoke_chromium.py:115` `app/chamados/tests/test_smoke_clique_regularizacao_criar.py:71` `app/escala/tests/test_smoke_clique_wizard_preview.py:98` `app/pautas/tests/test_smoke_clique_pauta_lida.py:128` `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:97` `app/core/tests/test_selo_smoke_processo.py:1679` `app/core/tests/smoke_feriado_chromium_mutantes.py:385` `x_diff.txt:1`

## 13/12 05:36 · sessao b1acc7c73150 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · leitura · origem=Code

RESUMO: achado | proximo: redesenhar o C16 com uma cópia da porta por caso de ausência e refazer o pareado | onde: bin/tests/test_suite_pista_c16.sh:420

**DECIDIDO PELA LEI, PARADA 3(c): redesenhar | contestável.** Os dois laudos registram `bloqueia 2` no mesmo arquivo. A decisão da l6e já isolou o problema na escrita introduzida pela reposição. Descartar a cópia que sofreu a remoção elimina essa escrita na origem e preserva o par que morde. Cabe ao Code conferir, aplicar e registrar a decisão no RELATO antes de abrir outro construtor. `x_laudo_l6e.md:1` · `x_laudo_l6f.md:1` · `x_decisao_l6e.md:3–11` · `CLAUDE.md:11–13,212–219` · `app/docs/LEIS.md:99`

O blob local do C16 confere com o hash da candidata no pareado. A abertura direta de `07659dc8a` nesta cópia ficou [nao verificado]. As respostas sobre o código da main usam a reconstrução registrada na decisão anterior. A execução da main parou no `mktemp`. `x_provas.txt:2–6` · `x_decisao_l6e.md:5`

1. **Corrida na reposição — fila.** **Main:** segundo o cotejo fornecido, o selo não pegava esse defeito. O dublê recorria ao juiz da fonte e o selo terminava sem repor o arquivo chamado. **Árvore atual:** `pwd -P` confere um nome que o `mv` resolve de novo, e o `cat` reabre pelo nome o arquivo criado por `mktemp`. **Produtor real durante a reposição: nenhum nas portas examinadas.** A suite grava as provas em `T/suite-pouso.*` e encerra a rota antes de `roda` devolver o controle. O SSH dublado grava recibo e log enquanto a suite roda. A troca de `porta/bin` do próprio selo é síncrona e antecede a chamada de teste. A corrida ficou [nao verificado]. A escrita nova foi a regressão da l6e. A corrida residual segue o destino do saldo pelo critério de produtor da lei viva. `07659dc8a:bin/tests/test_suite_pista_c16.sh:57–63,375–378` (via `x_decisao_l6e.md:9`) · `bin/suite.sh:681–690,756–759,821–827` · `bin/tests/test_suite_pista_c16.sh:142,163,176–188,408–417,445–448` · `CLAUDE.md:162–167`

2. **Retorno 0 sem reinstalar após a ausência — fila no escopo do C16.** **Main:** segundo o mesmo cotejo, o selo não pegava esse defeito, pois não tinha a etapa de reinstalação. **Árvore atual:** depois de cada RED, o selo só exige o sucesso de `repoe_juiz`. O próximo `rm -f` aceita a ausência, a sobrescrita recria o arquivo e o teste de link já começa com uma entrada instalada. **Produtor real durante a reposição: nenhum.** O `printf` da sobrescrita roda depois e mascara a omissão. O retorno 0 sem escrita é um contraexemplo por leitura, com execução [nao verificado]. O pedido do C16 exige que a ausência no caminho chamado reprove pelo motivo próprio. A reinstalação é uma etapa da fixture atual. `07659dc8a:bin/tests/test_suite_pista_c16.sh:375–378` (via `x_decisao_l6e.md:9`) · `bin/tests/test_suite_pista_c16.sh:420–442` · `x_laudo_l6f.md:7` · `x_decisao_l6e.md:15`

**Custo e verificação.** A reposição é dispensável. Dentro do laço, um subshell por cenário pode criar uma cópia da porta, exportar `SELO_PORTA` e `SELO_JUIZ` para ela, conferir que o juiz começa regular e com os bytes da fonte, e executar as duas asserções existentes. O `EXIT` já recolhe `T`. A conta por leitura é **8 linhas acrescentadas e 32 retiradas, saldo −24**, sem contar linhas em branco. Saem as 11 linhas da função, a chamada no laço e as 20 linhas dos testes da reposição. Isso fecha o primeiro achado eliminando a operação e o segundo sem linhas dedicadas a provar reinstalação. Para esse desenho, basta refazer o pareado, com os dois REDs de ausência e o RED de sobrescrita, além da conferência do Code prevista na PARADA 3(c). `bin/tests/test_suite_pista_c16.sh:8–18,64–75,408–453` · `CLAUDE.md:212–219` · `app/docs/CORTES.md:637–638`

Se a reposição ficar, o segundo achado fecha com **2 linhas no laço**, reaproveitando a checagem de arquivo regular, sem link e com os bytes da fonte. A prova precisa mostrar que retornar 0 sem instalar agora reprova. Isso, isoladamente, dispensa nova volta obrigatória. Para o primeiro achado, manter a função exige cobrir tanto a resolução do destino quanto a reabertura do temporário. O mínimo completo em linhas fica [nao verificado]. Uma correção que passe a tratar concorrência entra no rito de revisão do corte. `bin/tests/test_suite_pista_c16.sh:408–425,441–442` · `app/docs/LEIS.md:99` · `app/docs/CORTES.md:637–638`

**O pareado fornecido, sozinho, não cumpre o PRONTO do aval.** Ele registra main `rc=1` no `mktemp` e candidata `rc=0`, com os dois REDs de ausência e o de sobrescrita. A ligação desse vermelho com o censo do log de base mais novo, o registro dos itens (1) e (2) junto ao aval anterior, o censo e a primeira fatia no RELATO e a conferência do `PROXIMO` vigente ficam [nao verificado]. Para usar a exceção num pouso com selo vermelho, o aval exige a mesma saída na main, log de base gravado e diff sem tocar arquivo que o selo lê ou testa. `x_provas.txt:2–22` · `x_aval_0010.txt:1` · `app/docs/PROMPTS.md:3613` · `app/docs/BACKLOG.md:1191`

## 13/12 05:31 · sessao 60db566b22a3 · O308 · construtor · origem=Code

**O308 c2 · bloqueia 1.** Entreguei as quatro correções da tela: as setas preservam o par gravado, a troca de ciclo para 5x2 repõe a data de hoje, e fase indeterminada ou âncora vazia seguem a sugestão. [View](/home/ronald/wt-codex-o308-052224/app/colaboradores/views_fase.py:50) · [Parcial](/home/ronald/wt-codex-o308-052224/app/templates/colaboradores/partials/_fase_12x36.html:11)

**D5 ficou pendente.** A view retorna antes do executor em `no_op`. Chamado diretamente, o executor chega a `save()` e, em modo `aceite`, pode criar um chamado. Pela condição do brief, preservei a porta. O teste abaixo do piso registra o `no_op` esperado, e o mutante do piso fica pendente com essa correção. [View](/home/ronald/wt-codex-o308-052224/app/colaboradores/views.py:442) · [Executor](/home/ronald/wt-codex-o308-052224/app/colaboradores/services/vinculo.py:285) · [Aceite](/home/ronald/wt-codex-o308-052224/app/colaboradores/services/vinculo.py:384) · [Teste](/home/ronald/wt-codex-o308-052224/app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:189) [nao verificado]

`git apply --check` aceitou os seis mutantes. Eles fazem as setas voltarem a enviar a âncora derivada, retiram a escrita de hoje na saída do ciclo, permitem preservar com `None` ou âncora vazia e retiram, separadamente, as comparações de fase e de tipo. [Relatório e mutantes](/home/ronald/wt-codex-o308-052224/app/r.md:29)

A suíte Django, os REDs da suíte e a navegação HTMX no navegador seguem **[nao verificado]**. [Verificação local](/home/ronald/wt-codex-o308-052224/app/r.md:39) [nao verificado]

## 13/12 05:28 · sessao 2bc77a3ca706 · PAR-PELO-TURNO · construtor · origem=Code

**Passo 2 corrigido, com dois selos fora do recorte ainda vermelhos.** O c14 espera uma troca sem fornecer ao adaptador o envelope julgado. O c18 espera que a proposta substitua o par que o próprio juiz conservou. Preservei os dois gabaritos e registrei o conflito em [app/r.md](/home/ronald/wt-codex-par-pelo-turno-051130/app/r.md:90).

A sondagem sem banco passou **60 testes**, as **3 catracas** passaram e o Ruff retornou zero diagnósticos. Mypy e a suíte com banco ficam **[nao verificado]**. O relatório traz a saída literal e a tabela das 72 ocorrências. [Provas locais](/home/ronald/wt-codex-par-pelo-turno-051130/app/r.md:18) · [Tabela dos 72](/home/ronald/wt-codex-par-pelo-turno-051130/app/r.md:97) [nao verificado]

Os seis mutantes foram aplicados e derrubaram seus testes por asserção. Eles fazem o eco reabrir turno, calam a sobra solta, dão data civil à proposta sem juiz, deixam essa proposta expulsar o par bom, contam confirmação como troca e usam trocas no denominador do Plano B. A reconstrução do efeito do mutante **m** também falhou. A aplicação dos patches originais da c21 fica **[nao verificado]**. [Mutantes e resultados](/home/ronald/wt-codex-par-pelo-turno-051130/app/r.md:67) [nao verificado]

## 13/12 05:27 · sessao c2bc169eca52 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: fechar a corrida da reposição e provar a instalação após ausência | onde: bin/tests/test_suite_pista_c16.sh:410

## BLOQUEIO

1. **A reposição ainda pode escrever fora de `T` se a árvore mudar durante a operação.** Com a árvore estável, `mv -T` substitui o link final ou a entrada de um hard link sem escrever no alvo. Um pai que já resolve para outro caminho é recusado. Um diretório real na entrada final ou uma falha de permissão faz a reposição falhar, e o selo interrompe a execução nas chamadas diretas. A brecha é que `pwd -P` devolve um nome que `mv` resolve de novo. Um processo com permissão para trocar um ancestral entre a conferência e a renomeação pode redirecionar o destino para fora de `T`. A escrita também reabre pelo nome o arquivo criado por `mktemp`. A corrida decorre do código. Sua execução fica [nao verificado]. `bin/tests/test_suite_pista_c16.sh:4` · `bin/tests/test_suite_pista_c16.sh:408` · `bin/tests/test_suite_pista_c16.sh:425`

2. **O selo pode ficar verde sem repor o juiz após os dois REDs de ausência.** Por leitura, uma regressão que devolva `0` sem escrever quando a entrada final está ausente passa pelas duas chamadas. O próximo `rm -f` aceita o arquivo já ausente, o mutante de sobrescrita recria o arquivo e o caso com link só chama a reposição depois de instalar o link. A verificação de arquivo regular com os bytes da fonte deve ocorrer também logo após cada reposição por ausência. A rodada desse contraexemplo fica [nao verificado]. `bin/tests/test_suite_pista_c16.sh:420` · `bin/tests/test_suite_pista_c16.sh:425` · `bin/tests/test_suite_pista_c16.sh:429` · `bin/tests/test_suite_pista_c16.sh:437` · `bin/tests/test_suite_pista_c16.sh:441`

## CASOS NOVOS E PAREADOS

- **Os dois casos novos mordem a reposição velha.** O link final altera a sentinela, como registra a rodada fornecida. Isolado, o caso do pai desviado também reprovaria a reposição velha pela alteração da sentinela. A rodada com o corpo velho para no primeiro caso. O segundo foi observado com o mutante que tira só a guarda do pai. A sentinela fica dentro de `T`, em uma pasta irmã de `porta`. Os casos rodam após os demais cenários, e o desvio de `porta/bin` fica para a limpeza do `EXIT`. `x_entrega.md:10` · `x_entrega.md:12` · `bin/tests/test_suite_pista_c16.sh:9` · `bin/tests/test_suite_pista_c16.sh:431` · `bin/tests/test_suite_pista_c16.sh:434` · `bin/tests/test_suite_pista_c16.sh:445`
- **Os pareados sustentam o rc 0 reportado para os três blobs da cópia.** No C16, o trecho mostra os dois REDs de ausência, o de sobrescrita e os dois `OK` novos. A main para no `mktemp`, assim como a base do pouso. No selo de espera, a base falha nas contagens e a candidata registra `8 → 9 → 8` na cópia do `bin`. No pouso, o trecho registra os REDs esperados. A saída integral e a execução da base C16 e da base pouso além do `mktemp` ficam [nao verificado]. `x_provas.txt:2` · `x_provas.txt:18` · `x_provas.txt:22` · `x_provas_l6e.txt:24` · `x_provas_l6e.txt:32` · `x_provas_l6e.txt:38` · `x_provas_l6e.txt:43` · `x_provas_l6e.txt:45` [nao verificado]

## FILA

- **C16 contra a main.** As asserções explícitas dos casos foram preservadas. Há uma perda na comparação dos bytes das provas sob grafia alternativa. Em `limite`, um caminho equivalente com `bin/./` pode executar o juiz copiado sem passar pelo `cmp` do dublê, e o caso aceita o rc `0`. Na main, com o juiz ausente na fixture, essa grafia caía no ramo que comparava os bytes. Um log com uma linha neutra a mais seria recusado naquele ramo e ainda poderia certificar na candidata. A execução desse cotejo fica [nao verificado]. A execução observada do juiz nos pousos positivos segue na fila da decisão. `x_diff_c16_contra_main.txt:36` · `x_diff_c16_contra_main.txt:51` · `bin/tests/test_suite_pista_c16.sh:64` · `bin/tests/test_suite_pista_c16.sh:230` · `bin/pista_certifica.sh:107` · `x_decisao_laco.md:7`
- **Espera e pouso contra a main.** A cópia da espera mantém o par absoluto isolado e confere a variação na árvore inteira. No pouso, o mutante de SHA modifica `juiz-da-copia.sh`, e os mutantes seguintes repõem só `suite.sh`. O efeito dessa herança sobre os REDs posteriores e o cotejo caso a caso dos dois selos com a main ficam [nao verificado]. `bin/tests/test_selo_espera_processo_morde.sh:23` · `bin/tests/test_selo_espera_processo_morde.sh:73` · `bin/tests/test_suite_pouso_na_pista.sh:1018` · `bin/tests/test_suite_pouso_na_pista.sh:1165`

## 13/12 05:26 · sessao 15e0f5039b22 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: repor a cobertura do ambiente do hash e da topologia do wrapper, depois medir no teto oficial | onde: bin/tests/test_suite_uma_vez_por_arvore.sh:90

Refiz os contraexemplos por leitura. Os cinco blobs locais conferem com o lado candidato do diff, e os dois selos da volta conferem com o par publicado. Execução nova e identidade integral entre `cb3f621cf` e `07659dc8a` [nao verificado]. `x_diff_fatia.txt:1` `x_provas.txt:2–3,12–13` `x_laudo_l8c.md:3`

### Bloqueios 2 e 3 da l8c

- **2, índice da raiz julgada. Fechou para o contraexemplo publicado.** O hash válido seguido do staging de `BACKLOG.md` muda ` M` para `M `. A l8c gravável deu rc 0 e a l8d deu rc 2 no selo, com a mensagem de índice alterado. Na jaula o `add` do mutante falha e a l8c já dava rc 2. Um caso adicional separa as duas leituras: com o arquivo em `MM`, trocar só o blob staged por um terceiro conteúdo mantém `MM`, mas muda `ls-files --stage` e dá rc 1 em `_raiz_intacta`. A execução desse adicional [nao verificado]. A atribuição do primeiro caso à **main** merece correção: ela já chamava o hash antes do primeiro `status`, então o staging feito uma vez podia chegar pronto à comparação. `x_entrega.md:8–20` `bin/tests/test_suite_uma_vez_por_arvore.sh:98–122` `07659dc8a bin/tests/test_suite_uma_vez_por_arvore.sh:61,70–75`
- **3, `GIT_TEMPLATE_DIR`. Fechou na origem.** O `unset` vem antes da primeira chamada ao Git. Com a variável vazia ou apontando para o template externo com hook, a l8c deu rc 2 nas duas montagens e a l8d deu rc 0. O hook externo deixou de rodar na gravável. Caso adicional: um template existente sem `hooks/` também tiraria o marcador de `_pega exposto_template` na l8c. Na l8d, vale o template plantado pelo selo. Execução desse adicional [nao verificado]. `bin/tests/test_suite_uma_vez_por_arvore.sh:19–44` `x_entrega.md:22–28`

### BLOQUEIO

1. **O ambiente novo do hash permite um falso verde que a main pegava.** Considere um instrumento que imprime o hash correto e, só na raiz com `CLAUDE.md` e sem `GIT_OBJECT_DIRECTORY`, alterna a presença de `CLAUDE.md` no índice. Na main gravável, a primeira chamada muda o estado e a segunda o inverte entre os dois `status`. Na l8d, a chamada real sempre recebe `GIT_OBJECT_DIRECTORY`, e as fixtures carecem de `CLAUDE.md`. A regressão passa pelo caminho atual. É um contraexemplo por leitura, com execução [nao verificado]. `07659dc8a bin/tests/test_suite_uma_vez_por_arvore.sh:61,70–75` `bin/tests/test_suite_uma_vez_por_arvore.sh:50–58,86–105` `x_entrega.md:17–20`
2. **O espelho do disjuntor perdeu a cobertura do tipo de `bin/`.** Considere um wrapper que recusa `OBRA-LIVRE` quando vê `app/docs` e `bin/` é diretório real. Na main gravável, `b3cx_porta_dispara` chega a essa volta e acusa rc 6. Na candidata, `bin/` é symlink no espelho e `app/docs` falta nas cópias dos controles e mutantes. O plantado atual prova a presença de `app/docs` em outra chamada e deixa esse caso passar. Isso é independente da hipótese descartada sobre `logs/`. Execução [nao verificado]. `07659dc8a bin/tests/test_disjuntor.sh:1852–1854` `bin/tests/test_disjuntor.sh:1401–1409,1863–1870,1883–1888,1901–1920,1971–1983`
3. **O teto oficial corta um selo que terminou verde nas duas montagens medidas.** `test_codex_pergunta.sh` levou 341 s na gravável e 363 s na jaula. A bateria dá 300 s por selo e, se chegar a ele sob essas condições, devolve vermelho antes do resultado. A execução oficial e o tempo pareado da main sob esse teto [nao verificado]. `x_entrega.md:30–32,41–44` `bin/suite_impacto_host.sh:7–16`

### FILA e limites da prova

- **Os descartes de l8c 1 e 4 se sustentam para a medição das 04:41.** O anexo informa uma montagem de `/dev/vda2` e `logs/` como diretório em todas as cópias. A primeira hipótese exige outro caminho elegível para a origem do Git comum. A segunda exige que o wrapper original encontre `logs/` como symlink e o espelho o substitua por diretório. A tabela bruta de montagem e uma confirmação posterior [nao verificado]. `x_triagem_l8c.txt:1` `bin/tests/test_handoff_sessao.sh:62–82` `bin/suite_impacto_host.sh:38–48` `bin/codex_pergunta.sh:226–237` `bin/tests/test_disjuntor.sh:1883–1888`
- **A comparação é de duas observações, sem atribuição de autoria.** Outro processo pode mudar o staging entre elas e provocar rc 1, ou desfazer a mudança antes da segunda leitura e deixar rc 0. O bind somente leitura impede a escrita pela jaula, mas não congela o repositório para processos do host. Sozinha, a jaula passou no par. Whitespace, aspas e quebras de linha no nome de um arquivo passam pelas representações escapadas do Git e pelas atribuições entre aspas. Num submódulo que já aparece sujo, uma troca no índice interno pode manter o mesmo gitlink e o mesmo estado no pai. Concorrência e submódulo no host [nao verificado]. `bin/tests/test_suite_uma_vez_por_arvore.sh:98–112` `bin/suite_impacto_host.sh:38–48` `x_provas.txt:1–10`
- **Casos e mutantes.** No diff dado, as asserções de `.py`, `.js`, estabilidade, executável e `REGUA_ARVORE` permanecem. O hook conserva os três vetos e o teto de 12 linhas no julgador efetivo. O disjuntor conserva 47 casos, 44 controles e 200 declarações de mutante, com as perdas de cobertura descritas acima. O par de `test_codex_pergunta` fecha com 178 mutantes dos dois lados, e a alteração em `rm` só guarda a expansão de `e`. A execução integral pareada dos outros selos e a morte de `s3` na jaula [nao verificado]. `bin/tests/test_suite_uma_vez_por_arvore.sh:139–179,229–235` `bin/tests/test_hook_nao_e_copia.sh:35–55` `bin/tests/test_disjuntor.sh:1971–2006` `bin/tests/test_codex_pergunta.sh:1169–1174` `x_provas.txt:11–47` `x_laudo_l8c.md:30`
- **Há caminhos herdados de escrita fora das fixtures.** Em raiz gravável, o selo de handoff invoca o produtor que tenta `git fetch` e grava `app/docs/HANDOFF-SESSAO.md`. O selo de trava vencida tenta criar uma fixture sob o `bin/` julgado. A importação de `BASE` pelo disjuntor também pode gerar bytecode no `bin/` fora da bateria. Na volta, o staging plantado fica na cópia temporária, o `rm` alterado opera sob `$T`, e o `status` da raiz usa `--no-optional-locks`. Ocorrência efetiva das escritas herdadas nesta rodada e escrita nova fora da prova [nao verificado]. `bin/tests/test_handoff_sessao.sh:173–176` `bin/handoff_sessao.sh:18,37,337–347` `bin/tests/test_rc_sem_colher_trava_vencida.sh:5–7` `bin/tests/test_disjuntor.sh:1855` `bin/suite_impacto_host.sh:13` `bin/tests/test_suite_uma_vez_por_arvore.sh:98,113–122` `bin/tests/test_codex_pergunta.sh:18,1169–1172`
- **`test_rm_com_guarda` segue vermelho.** A entrega registra 44 sítios herdados. Registra também o mutante que escapa quando `app/logs` e `app/media` vazios fazem pular a prova sobre a viva. O mesmo resultado apareceu ao plantar as pastas na base l8c. O par desse mutante com `07659dc8a` [nao verificado]. `x_entrega.md:34–36` `bin/tests/test_rm_com_guarda.sh:64–71,176–205`

## 13/12 05:24 · sessao 3a7d5ca765e5 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: ABONO-PARCIAL-TETO | onde: app/ponto/services/dia_pago.py:431

**ABONO-PARCIAL-TETO vem primeiro.** A sonda fornecida registra **11 colaboradores, 13 dias e 2.048 minutos** de diferença no abono do dia pago, com zero rubricas alteradas no TXT da competência 11. Na cópia, a conta ainda atribui à ausência parcial todo o saldo entre previsto e realizado. O alcance atual fica [nao verificado]. `x_abertas.txt:2301`, `app/ponto/services/dia_pago.py:421–431`

Li a cópia em modo somente leitura. A identidade Git do hash, a execução dos testes, a produção atual e a cobertura integral das demais linhas do anexo ficam [nao verificado]. A ordem abaixo é minha priorização. A abertura continua condicionada à medida de colaboradores e dias e à regra dos dez colaboradores. `CLAUDE.md:225–230` [nao verificado]

## Próximas entradas, por valor para o cliente

### 1. ABONO-PARCIAL-TETO

- **Causa e referência.** `por_dia_da_grade` usa todo o saldo do dia para abonar uma ausência parcial. A apuração da pontualidade já distingue parcial com período e crédito sem período. O fechamento consome o mapa, grava o total mensal e o encaminha à lavra de `DiaPago`. O retrato de competência exportada também chama a mesma função. `app/ponto/services/dia_pago.py:399–437`, `app/ponto/services/dia_pago.py:497–514`, `app/ponto/services/credito_parcial.py:15–70`, `app/ponto/services/fechamento.py:1306–1309`, `app/ponto/services/fechamento.py:1427–1441`
- **Entrada.** Cadastro e aviso deixam a conta errada. Cura proposta em `app/ponto/services/dia_pago.py`, com a cobertura parcial vencedora fornecida pelos dois chamadores, e teste de `DiaPago`. **Mão única.** O dossiê registrou zero perguntas de lei para o recorte. RED com parcial de 30 min em saldo de 180, parcial com saldo menor que 30, dia inteiro e igualdade entre total mensal e soma das linhas. A sonda mede o excedente sobre a duração positiva declarada. `app/docs/RELATO.md:6328–6332`, `app/ponto/turnos.py:2876–2898`, `CLAUDE.md:159–167`

### 2. DESLIGADO-PORTA-DO-CHAMADO

- **Causa e referência.** `criar` e o ramo de nascimento de `abrir` ainda podem gravar chamado acionável sem consultar o estado de desligamento. O veto da régua cobre o universo de furo e turno com dia identificável. O renascimento automático já recusa situação diferente de `ativo`, e o disparador já usa `esta_desligado`. No desligamento, a cascata pula disputa com resposta sem veredito. O S89 já tem natureza de auditoria. O anexo registra **437 chamados de 259 desligados**. Dias e passivo atual [nao verificado]. `x_abertas.txt:2340`, `app/chamados/models.py:1002–1046`, `app/chamados/models.py:1072–1086`, `app/chamados/models.py:1114–1167`, `app/chamados/models.py:1193–1218`, `app/chamados/management/commands/disparar_perguntas_competencia.py:44–72`, `app/colaboradores/services/desligamento.py:201–246`, `app/chamados/catalogo/natureza.py:19–38`
- **Entrada.** O cadastro já contém o estado que a porta precisa consultar. Aviso deixa a cobrança acionável. Cura em `app/chamados/models.py`, `app/colaboradores/services/desligamento.py` e testes de abertura e cascata. **Mão única** pela mudança de estado e pelo risco de corrida com a efetivação. O corte já define nascimento, reabertura humana com motivo e destino da pergunta. O passivo tem portão próprio de reversão. RED com desligado, afastado, aviso prévio ainda vigente, S89 informativo, resposta sem veredito e abertura concorrente com a efetivação. `app/colaboradores/services/desligamento.py:26–48`, `app/docs/PROMPTS.md:3163`, `app/docs/BACKLOG.md:2035`, `app/docs/RELATO.md:6230`, `CLAUDE.md:159–167`

### 3. ESPURIA-TELA-RETRATADA-UM-JEITO

- **Causa e referência.** O espelho web usa o universo apurável como lista de marcações, e a API v2 reaproveita essa lista. O PDF já lê `marcacoes_cruas_por_dia` e rotula a retratada. O calendário também a exibe, com agrupamento civil. A escrita da retratação passa pela porta de `Batida`. Colaboradores e dias [nao verificado]. `x_abertas.txt:2264`, `app/ponto/registro_batida.py:377`, `app/ponto/services/espelho.py:1058`, `app/templates/ponto/espelho.html:154–159`, `app/api/views.py:1338`, `app/api/views.py:1416–1440`, `app/relatorios/pdf_espelho.py:259–265`, `app/relatorios/pdf_espelho.py:562–582`, `app/colaboradores/services/calendario.py:373–378`
- **Entrada.** Aviso ou cadastro deixam a marca ausente. Usar a projeção crua existente nas marcações web, na API e no calendário, com o PDF como referência. Arquivos `app/ponto/services/espelho.py`, `app/templates/ponto/espelho.html`, `app/api/views.py`, `app/colaboradores/services/calendario.py` e testes das respectivas cascas. **Mão única.** L-002 e o contrato da projeção crua respondem. RED com dia que só tem retratada, saída na madrugada, desfazer e mesmas horas apuradas. A renderização do cliente nativo fica [nao verificado]. `app/docs/LEIS.md:60`, `app/ponto/turnos.py:3001–3009`, `app/ponto/turnos.py:3126–3146`, `app/ponto/tests/test_dia_das_batidas_estavel_na_janela.py:82–104`, `CLAUDE.md:159–167`

### 4. LOST-UPDATE-AUSENCIA

- **Causa e referência.** Editar ou rederivar chama `save()` integral sobre a instância recebida. Um anexo ou estado gravado depois da leitura pode voltar ao valor antigo. `anexar_documento` e `mudar_estado` já limitam suas próprias colunas. A edição vem da tela, a rederivação vem do comando e o painel lê o anexo da linha. Prova direta para `documento` e `status`. As seis colunas `atestado_*` citadas no anexo e as corridas consumadas ficam [nao verificado]. `x_abertas.txt:2660`, `app/ponto/services/ausencia.py:643–660`, `app/ponto/services/ausencia.py:975–989`, `app/ponto/services/ausencia.py:1017–1027`, `app/ponto/services/ausencia.py:1743–1756`, `app/ponto/views.py:3033`, `app/ponto/management/commands/curar_ausencia_sem_fim.py:45–50`, `app/templates/ponto/partials/painel_ausencia.html:71–93`
- **Entrada.** Validação e aviso deixam a corrida aberta. Reler e travar na porta, gravar os campos do ato e incluir as derivações que o modelo precisa persistir. Cura em `app/ponto/services/ausencia.py` e teste de concorrência em `app/ponto/tests/`. **Mão única.** L-007 responde. RED em duas ordens para anexo e aprovação concorrentes, com preservação do documento, estado, fim derivado e invalidação das competências antiga e nova. A sonda conta exposição, inclusive o recorte específico do comando. `app/ponto/models.py:881–920`, `app/ponto/services/ausencia.py:660–674`, `app/docs/LEIS.md:65`, `CLAUDE.md:159–167`

### 5. AVISO-ABONO-EM-DIA-TRABALHADO

- **Causa e referência.** A porta web aprova a ausência e monta avisos de afastamento e acúmulo de atestados, sem perguntar se aquele dia tem batida apurável. Já existem o catálogo vigente, o juiz de batidas apuráveis e o mapa de dia da batida. O anexo registra **21 dias** na medida inicial. Colaboradores distintos [nao verificado]. `x_abertas.txt:2884–2885`, `app/ponto/views.py:2633–2643`, `app/ponto/views.py:2669–2689`, `app/ponto/catalogo/ausencias.py:293`, `app/ponto/turnos.py:3001–3036`
- **Entrada.** **Aviso na origem**, sem bloquear o lançamento, conforme o corte. Reusar a mesma checagem para o sentinela do DP. Cura em `app/ponto/views.py`, no serviço que hospedar a checagem compartilhada e no teste da tela. **Mão única** pelos caminhos. Lei de produto respondida. RED com batida apurável, só retratada, saída de madrugada pertencente à véspera e gravação permitida mesmo com aviso. `app/docs/PROMPTS.md:3418`, `app/ponto/views.py:2684–2689`, `app/ponto/turnos.py:3001–3036`, `bin/mao_unica.py:199–237`

### 6. BO-ROTULO-GLPI-SELETOR-MORTO

- **Causa e referência.** O detalhe integrado oferece mudança de estado, mas o POST grava só o comentário no GLPI. O fluxo local já tem uma ação com transição e juiz de permissão. O `followup` integrado é o escritor da nota, e o detalhe é o leitor que oferece o seletor. Tentativas e estado remoto [nao verificado]. `x_abertas.txt:2699`, `app/templates/chamados/detalhe.html:119–143`, `app/chamados/views.py:270–307`, `app/chamados/glpi_client.py:219–228`, `app/chamados/services/acoes_chamado.py:292–331`, `app/chamados/models.py:132–145`
- **Entrada.** A saída simples é retirar o seletor morto, com o aval próprio registrado. Isso deixa o formulário prometer apenas o envio do comentário. Para oferecer transição real no GLPI, falta decidir autoridade e tratamento da falha entre nota e mudança de estado. Cura simples em `app/templates/chamados/detalhe.html` e teste web em `app/chamados/tests/`. **Mão dupla.** RED com gestor vendo o formulário sem seletor e comentário enviado uma vez. A sonda conta tickets locais vinculados expostos ao formulário. `x_abertas.txt:2699`, `app/docs/LEIS-UI.md:39–49`, `app/chamados/views.py:250–268`, `bin/mao_unica.py:199–237`

### 7. FDS-C7-AUS03-ATESTADO-EM-FOLGA

- **Causa e referência.** O overlay troca `folga` por `ausencia` para atestado. O cartório grava o tipo na ata e `grade_da_celula` o devolve antes de olhar a flag `trabalha`. A regra de dinheiro já limita o efeito do atestado a dia de trabalho. O teste existente pede `folga`, previsto zero e abono zero, mas está marcado `skip`. O anexo registra **9 colaboradores e 22 dias**. `x_abertas.txt:2348`, `app/escala/utils.py:1329–1346`, `app/ponto/services/cartorio.py:763–779`, `app/escala/services/leitor_celula.py:517–550`, `app/docs/LEIS.md:123`, `app/ponto/tests/test_inventario_ausencia.py:68–87`
- **Entrada.** Pelo número fornecido, fica na lista do DP até a sonda ultrapassar o limiar ou provar dinheiro errado já exportado [nao verificado]. Cadastro e aviso preservam o atestado, mas deixam a classificação errada. Se passar pelo portão, cura no overlay de `app/escala/utils.py` e no teste já existente, **mão única** pelo efeito na ata e na projeção de folha. L-089 responde pelo efeito zero. A exposição de eventual saldo de atestado segue como pergunta separada registrada. RED com 12x36 em folga, plantão vizinho com atestado e falta em folga. `CLAUDE.md:225–230`, `app/docs/FILA.md:24`, `app/docs/FILA.md:54`, `app/ponto/tests/test_inventario_ausencia.py:68–87`

### 8. REVERTER-LEITOR-JANELAS

- **Causa e referência.** A volta grava `dna/revertida`, mas o leitor de janelas exige `desde/ate` e descarta a linha. A mesma volta já grava `regenerada_em`, e o juiz prioriza esse carimbo da célula. A lacuna demonstrada é no caminho de fallback. A fila do admin e o reconciliador consomem o juiz. Ocorrências com efeito atual [nao verificado]. `x_abertas.txt:2726`, `app/ponto/portas/celula.py:929–961`, `app/escala/services/regeneracao.py:55–69`, `app/escala/services/regeneracao.py:108–155`, `app/escala/services/regeneracao.py:165–185`, `app/chamados/reconciliador.py:628`
- **Entrada.** Cadastro e aviso deixam a trilha ilegível para o fallback. Medir antes de abrir. Se houver alcance, registrar a data estruturada na volta e ensinar o leitor a aceitar a janela unitária. Arquivos `app/ponto/portas/celula.py`, `app/escala/services/regeneracao.py` e `app/escala/tests/test_cobranca_orfa_regeneracao.py`. **Mão única.** A precedência entre carimbo e janela já está definida. RED com célula sem carimbo, carimbo que prevalece, chamado posterior à volta e trilha legada sem data recuperável. `app/docs/JUIZES.md:49–54`, `app/escala/services/regeneracao.py:108–124`, `CLAUDE.md:159–167`

## Sonda ORM somente leitura

Cole no shell Django do tenant. O exemplo usa competência 11/2026 para o abono e 21/10–20/11 para as demais consultas. `dias` conta datas distintas, e `colab_dias` conta pares distintos. A sonda imprime somente agregados. Para corridas, cliques e notificações, o estoque permite medir exposição. Ocorrências históricas e execução da sonda [nao verificado]. `app/manage.py:9`, `app/config/settings/saas.py:83–85`, `app/folha/export.py:47`, `app/chamados/views.py:291–307`, `app/ponto/services/ausencia.py:659`

```python
import re
from collections import defaultdict
from datetime import date, timedelta

from django.db import connection, transaction
from django.db.models import F, Q

from chamados.catalogo.furo_modulos import FURO_MODULES
from chamados.catalogo.motor import VIVOS
from chamados.catalogo.natureza import eh_acionavel
from chamados.juizes import dia_do_fato
from chamados.models import ChamadoColaborador
from colaboradores.models import Colaborador
from colaboradores.services.desligamento import esta_desligado
from core.models import LogAuditoria
from escala.alimentacao import vinculo_do_dia_carregado
from escala.models import CelulaDia, EscalaColaborador, TipoEscala
from escala.services.leitor_celula import grade_da_celula
from escala.services.regeneracao import (
    carimbos_de_reescrita, cobranca_orfa, janelas_de_regeneracao,
)
from folha.export import grade_do_fechamento, janela_competencia
from ponto.catalogo.ausencias import ABONA, EM_ABERTO_VIVOS, efeito_vigente
from ponto.models import Ausencia, Batida, FechamentoMensal
from ponto.services.credito_parcial import parciais_pagas_por_dia
from ponto.services.dia_pago import por_dia_da_grade
from ponto.turnos import (
    batidas_apuraveis, cobertura_ausencia_periodo, dia_das_batidas,
    dias_da_ausencia, marcacoes_cruas_por_dia,
)

INI, FIM = date(2026, 10, 21), date(2026, 11, 20)

def totais(pares):
    pares = set(pares)
    return {
        "colaboradores": len({cid for cid, _ in pares}),
        "dias": len({dia for _, dia in pares}),
        "colab_dias": len(pares),
    }

# app/ponto/services/dia_pago.py:421–431 | app/ponto/services/credito_parcial.py:15–32
def abono_parcial(mes, ano):
    pares, minutos = set(), 0
    qs = FechamentoMensal.objects.filter(mes=mes, ano=ano)
    for fechamento in qs.select_related("colaborador__empresa").iterator():
        c = fechamento.colaborador
        ini, fim = janela_competencia(c.empresa, mes, ano)
        parciais = parciais_pagas_por_dia(c, ini, fim)
        if not parciais:
            continue
        cobertura = cobertura_ausencia_periodo(c, ini, fim, para="folha")
        abono, _, _ = por_dia_da_grade(grade_do_fechamento(fechamento))
        for dia, linhas in parciais.items():
            vencedora = cobertura.get(dia)
            if vencedora is None or vencedora not in linhas or vencedora.minutos <= 0:
                continue
            excedente = abono.get(dia, 0) - vencedora.minutos
            if excedente > 0:
                pares.add((c.pk, dia))
                minutos += excedente
    return {**totais(pares), "minutos_acima_da_duracao_declarada": round(minutos, 2)}

# app/chamados/models.py:900,1121 | app/colaboradores/services/desligamento.py:26–48
def desligado(ini, fim):
    qs = ChamadoColaborador.objects.filter(
        esta_desligado(filtro=True, relacao="colaborador"),
        status_local__in=VIVOS,
    ).select_related("celula")
    pares, sem_dia = set(), set()
    for ch in qs.iterator():
        if not eh_acionavel(ch.modulo_origem):
            continue
        dia = dia_do_fato(ch, fortes=True)
        if dia is None:
            sem_dia.add(ch.colaborador_id)
        elif ini <= dia <= fim:
            pares.add((ch.colaborador_id, dia))
    return {"acionaveis_com_dia": totais(pares), "colabs_sem_dia_forte": len(sem_dia)}

# app/ponto/turnos.py:3126–3146 | app/ponto/services/espelho.py:1058
def retratada(ini, fim):
    ids = Batida.objects.filter(retratada_em__isnull=False).order_by().values("colaborador_id")
    pares = set()
    for c in Colaborador.objects.filter(pk__in=ids).iterator():
        for dia, marcas in marcacoes_cruas_por_dia(c, ini, fim).items():
            if any(b.retratada_em is not None for b in marcas):
                pares.add((c.pk, dia))
    return totais(pares)

# app/ponto/services/ausencia.py:614–659,1743–1756
# app/ponto/management/commands/curar_ausencia_sem_fim.py:28–50
def ausencia_concorrente(ini, fim):
    editaveis, rederivaveis = set(), set()
    qs = Ausencia.objects.filter(data__lte=fim).exclude(tipo="ferias")
    for a in qs.only("colaborador_id", "tipo", "data", "data_fim", "dias_corridos", "status").iterator():
        editaveis.update((a.colaborador_id, d) for d in
                         dias_da_ausencia(a.tipo, a.data, a.data_fim, ini, fim))
        if (a.status != "rejeitada" and a.data_fim is None
                and (a.dias_corridos or 0) > 1 and a.tipo not in EM_ABERTO_VIVOS):
            fim_derivado = a.data + timedelta(days=a.dias_corridos - 1)
            rederivaveis.update((a.colaborador_id, d) for d in
                               dias_da_ausencia(a.tipo, a.data, fim_derivado, ini, fim))
    return {"edicao": totais(editaveis), "rederivacao": totais(rederivaveis)}

# app/ponto/views.py:2633–2643,2669–2689 | app/ponto/turnos.py:3001–3036
def aviso_abono(ini, fim):
    qs = Ausencia.objects.filter(status="aprovada", data__lte=fim,
                                 registrado_por_id__isnull=False).exclude(
                                     registrado_por_id=F("colaborador__usuario_id"))
    qs = qs.filter(Q(data__gte=ini) | Q(data_fim__gte=ini) | Q(data_fim__isnull=True))
    dias_abonados = defaultdict(set)
    for cid, tipo, data, fim_a in qs.values_list("colaborador_id", "tipo", "data", "data_fim").iterator():
        if efeito_vigente(tipo) == ABONA:
            dias_abonados[cid].update(dias_da_ausencia(tipo, data, fim_a, ini, fim))
    pares = set()
    for cid, dias in dias_abonados.items():
        if not dias:
            continue
        pelo_id = dia_das_batidas(cid, ini, fim)
        vivas = batidas_apuraveis(cid).filter(pk__in=pelo_id.keys())
        pares.update((cid, pelo_id[pk]) for pk in vivas.values_list("pk", flat=True).iterator()
                     if pelo_id[pk] in dias)
    return totais(pares)

# app/templates/chamados/detalhe.html:119–143 | app/chamados/juizes.py:90–145
def seletor_glpi(ini, fim):
    qs = ChamadoColaborador.objects.filter(
        ticket_id_glpi__isnull=False, colaborador_id__isnull=False,
    ).exclude(status_local="fechado").select_related("celula")
    pares, sem_dia = set(), set()
    for ch in qs.iterator():
        dia = dia_do_fato(ch, fortes=True)
        if dia is None:
            sem_dia.add(ch.colaborador_id)
        elif ini <= dia <= fim:
            pares.add((ch.colaborador_id, dia))
    return {"expostos_com_dia": totais(pares), "colabs_sem_dia_forte": len(sem_dia)}

# app/escala/services/leitor_celula.py:487–550 | app/ponto/turnos.py:2876–2898
def atestado_folga(ini, fim, empresa_id):
    qs = CelulaDia.objects.filter(
        colaborador__empresa_id=empresa_id, data__range=(ini, fim),
        trabalha=False, ata__tipo_dia="ausencia",
    ).select_related("colaborador")
    pares = set()
    for cel in qs.iterator():
        c, dia = cel.colaborador, cel.data
        ec = vinculo_do_dia_carregado(c.pk, dia)
        if ec is None or ec.tipo_escala.tipo_ciclo != TipoEscala.CICLO_12x36:
            continue
        a = cobertura_ausencia_periodo(c, dia, dia, para="folha").get(dia)
        if a is not None and a.tipo == "atestado":
            linha, = grade_da_celula(c, dia, dia, celulas={dia: cel})["dias"]
            if linha["tipo_dia"] == "ausencia":
                pares.add((c.pk, dia))
    return totais(pares)

# app/ponto/portas/celula.py:954–961 | app/escala/services/regeneracao.py:55–69,108–155
def reversao(ini, fim):
    marcadas, contadas_depois = set(), set()
    extras = defaultdict(list)
    logs = LogAuditoria.objects.filter(
        modelo="EscalaColaborador", acao="regenerar_celulas_vinculo",
        valor_depois__revertida=True,
    )
    donos = dict(EscalaColaborador.objects.filter(
        pk__in=logs.order_by().values("objeto_id"),
    ).values_list("pk", "colaborador_id"))
    for ec, descricao, ts in logs.values_list("objeto_id", "descricao", "criado_em").iterator():
        m = re.match(r"^celula (\d{4}-\d{2}-\d{2}) REVERTIDA", descricao)
        if m and ec in donos:
            dia, cid = date.fromisoformat(m[1]), donos[ec]
            if ini <= dia <= fim:
                extras[cid].append((ts, dia, dia))
                mar

[truncado em 20000 de 24859 caracteres]

## 13/12 05:24 · sessao 97877b03c278 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: REG-EXTERNA-CARIMBO-SEM-PLANTIO | onde: app/chamados/services/regularizacao_ext.py:195

A regularização externa é a primeira para medir. A porta pode carimbar o lote como materializado e fechar o chamado mesmo quando uma marcação pedida ficou sem vínculo com o item. O anexo registrou **27 itens** com as duas referências vazias. Quantos colaboradores e dias ficaram efetivamente sem marcação apurável está [nao verificado]. A abertura segue o corte de dez colaboradores ou dinheiro errado já exportado. `x_abertas.txt:2129`, `app/chamados/services/regularizacao_ext.py:184–209`, `CLAUDE.md:225–230`

A ordem abaixo é minha estimativa de valor para o cliente. Conferi os caminhos citados na cópia de leitura. Identidade Git da cópia, deploy, diffs das raias, execução dos testes e volumes atuais em produção [nao verificado]. A classificação de mão vale para os arquivos propostos. `bin/mao_unica.py:199–237`, `CLAUDE.md:158–166`

## Oito entradas, por valor para o cliente

### 1. REG-EXTERNA-CARIMBO-SEM-PLANTIO

- **Causa e já faz.** A porta trata uma colisão de horário como `pulada`, deixa a referência vazia e aceita `puladas` como evidência suficiente para carimbar o lote. Ela já guarda a referência quando cria a batida. O teste de duplicata confere os contadores e deixa a referência do item fora da asserção. `app/chamados/services/regularizacao_ext.py:61–79`, `app/chamados/services/regularizacao_ext.py:170–209`, `app/chamados/tests/test_regularizacao_externa.py:58–68`
- **Escritores, leitores e cura.** `confirmar_e_materializar` chama o escritor do lote, que planta por `registrar_batida`. A web e as duas APIs leem `materializada`. A cura fica em `app/chamados/services/regularizacao_ext.py` e no teste de regularização. Aviso de cadastro é insuficiente. Fazer o desfecho de cada ponta sustentar o carimbo do lote. **RED** com marcação compatível já existente, colisão de tipo, duas pontas com uma recusada, correção ou remoção legítima e repetição. **Dupla pelo juiz de caminhos**, com revisão de concorrência. O corte já resolve a competência entregue. A decisão restante é quando uma batida preexistente pode quitar o item. `app/chamados/services/regularizacao_ext.py:104–145`, `app/chamados/services/regularizacao_ext.py:350–360`, `app/chamados/views_regularizacao.py:218`, `app/api/views.py:2986`, `app/api/views_core.py:1300`, `app/docs/PROMPTS.md:2944`, `bin/mao_unica.py:220–237`, `CLAUDE.md:163–166`

### 2. CDV-D3-SAVE-INTEGRAL

- **Causa e já faz.** Vincular posto, transferir e desligar efetivamente entregam um objeto já carregado a `salvar_inteiro`. A porta trava a linha para conferir a situação, depois grava a instância inteira. Uma alteração de código Domínio feita entre a carga e a trava pode ser sobrescrita. A porta `gravar` já persiste campos declarados, inclusive no desligamento agendado. Corridas consumadas, pessoas e dias [nao verificado]. A sonda conta atos expostos. `x_abertas.txt:2175`, `app/colaboradores/views.py:337–354`, `app/colaboradores/views.py:1408–1419`, `app/colaboradores/views.py:1454–1472`, `app/colaboradores/services/colaborador.py:84–91`, `app/colaboradores/services/colaborador.py:126–161`, `app/colaboradores/services/desligamento.py:145–171`
- **Escritores, leitores e cura.** Os três atos concorrem com a edição de cadastro. `classificar_export` lê o código que ficou gravado. Migrar os três atos para `gravar`, preservando a guarda de situação sob a trava e a trilha. Uma validação do código aceita deixaria a corrida intacta. **RED** com objeto carregado, código novo gravado em outra conexão, e cada um dos três atos preservando o código novo. Exercitar também a recusa de reativação implícita. Arquivos `app/colaboradores/views.py`, `app/colaboradores/services/desligamento.py` e testes do lote 3. **Dupla pelo juiz de caminhos**, com revisão obrigatória de concorrência. A regra de escrita por campo já está dada. `app/folha/export.py:980–995`, `app/colaboradores/services/colaborador.py:35–48`, `app/colaboradores/tests/test_lote3_c5_recusa_e_trava.py:56–71`, `app/docs/LEIS.md:65`, `bin/mao_unica.py:220–237`, `CLAUDE.md:163–166`

### 3. CDV-D1-PREVIA-PASSARIA

- **Causa e já faz.** `classificar_export` já distingue rescisão, código ausente e código inválido. A prévia preserva o motivo na linha, mas decide “passaria a entrar” olhando apenas se a proposta cobre os dias retidos. O anexo aponta um caso. Frota e dias [nao verificado]. `x_abertas.txt:2173`, `app/folha/export.py:980–995`, `app/folha/previa.py:95–122`, `app/folha/previa.py:171–175`
- **Escritores, leitores e cura.** `montar_previa` produz a projeção em memória. A view lê a mesma linha para a tela e o CSV. **Cabe na origem da mensagem:** limitar a promessa aos motivos que a proposta pode resolver, usando a classificação que já chegou à linha. **RED** com os três impedimentos, todos os furos cobertos e o controle `furo_espelho` que pode mudar de lado. `app/folha/previa.py` e `app/folha/tests/test_previa_proposta.py`. **Única.** O export já dá a regra. `app/folha/views.py:685–724`, `app/folha/tests/test_previa_cobre_pelo_juiz.py:92–106`, `app/docs/LEIS.md:60`, `bin/mao_unica.py:199–207`

### 4. O157 — Art. 130 lê o catálogo

- **Causa e já faz.** `faltas_periodo` filtra só `tipo='falta'`. A tabela de faixas já é uma função compartilhada, mas recebe essa contagem incompleta. O corte registrado inclui **falta e suspensão** e exclui atraso e saída antecipada. O anexo traz sete períodos em curso com direito acima da tabela e zero adquiridos ou concedidos divergentes na medida antiga. Pessoas e dias atribuíveis à suspensão [nao verificado]. `x_abertas.txt:1600`, `app/docs/BACKLOG.md:1598`, `app/ferias/models.py:52–61`, `app/ferias/models.py:143–150`, `app/ferias/services.py:405–413`
- **Escritores, leitores e cura.** `sincronizar_status_periodo` aplica a faixa e persiste o direito do período. A própria regra de estado lê o direito. Usar no contador uma declaração do catálogo específica para o corte. Aviso ou correção individual de cadastro é insuficiente para a regra de contagem. **RED** com suspensão cruzando a faixa de 5 para 6 dias, sobreposição no mesmo dia, limite do período, lançamento ainda pendente e tipos parciais. Arquivos `app/ferias/models.py`, `app/ponto/catalogo/ausencias.py` e `app/ferias/test_art130.py`. **Única.** A lista de tipos está decidida pelo corte. `app/ferias/services.py:367–401`, `app/ferias/models.py:65–106`, `app/ponto/catalogo/ausencias.py:89`, `app/ferias/test_art130.py:2–16`, `app/docs/BACKLOG.md:1598`, `bin/mao_unica.py:26–28`

### 5. HOLERITE-SHARE-WEBVIEW

- **Causa e já faz.** O WebView já oferece um link temporário para baixar o PDF no navegador. Quando `canShare(files)` retorna falso, o próprio visualizador manda a pessoa ao computador. O anexo registra **2.997 de 3.000 beacons e 379 usuários**. Colaboradores e datas distintas, e quantos conseguiram baixar pelo link [nao verificado]. `x_abertas.txt:1972`, `app/templates/holerite/ver.html:44–56`, `app/templates/holerite/ver.html:224–250`, `app/templates/holerite/ver.html:267–275`
- **Escritores, leitores e cura.** O servidor gera o link pela guarda do documento e o resgata para entregar o PDF. O visualizador orienta a pessoa e emite o beacon. **Cabe em aviso acionável** junto ao botão já existente. **RED** com `canShare=false` no WebView, cópia manual quando o clipboard falha, navegador comum com download e aparelho compatível com compartilhamento. `app/templates/holerite/ver.html` e `app/holerite/tests/test_selo_ver_compartilhar.py`. **Única.** O fluxo por link já tem teste de entrega. Compartilhamento nativo dentro do WebView permanece [nao verificado]. `app/holerite/views.py:1394–1436`, `app/holerite/tests/test_selo_link_temporario.py:63–92`, `app/holerite/tests/test_selo_ver_compartilhar.py:100–126`, `bin/mao_unica.py:199–210`

### 6. CDV-D4-CONTADOR-FALTANTE

- **Causa e já faz.** A lista de pendências testa vazio e a mensageria tem outro filtro para `NULL` ou `''`. Ambos omitem código preenchido que o export classifica como inválido. O relatório de cadastro dos retidos já lê `classificar_export` e usa o rótulo correspondente. Volume [nao verificado]. `x_abertas.txt:2176`, `app/colaboradores/services/cadastro.py:84–97`, `app/colaboradores/services/cadastro.py:119–139`, `app/api/views_mensageria.py:1276–1289`, `app/relatorios/views.py:1715–1724`, `app/folha/export.py:986–995`
- **Escritores, leitores e cura.** A edição grava o cadastro, a lista de pendências e os dois payloads de mensageria leem o diagnóstico. **Cabe em aviso e lista ao DP**, com a distinção ausente/inválido da origem já usada pelo export. **RED** com vazio, espaços, letras, dígitos Unicode e código ASCII válido, conferindo a contagem e a lista sob o mesmo recorte. Arquivos `app/colaboradores/services/cadastro.py`, `app/api/views_mensageria.py` e testes de diagnóstico. **Dupla** nesse recorte. A regra existente basta. `app/colaboradores/views.py:1408–1419`, `app/colaboradores/services/cadastro.py:53–60`, `app/api/views_mensageria.py:1713–1722`, `app/docs/LEIS.md:60`, `bin/mao_unica.py:220–237`

### 7. C2-REVISAO-SO-PELO-POSTO

- **Causa e já faz.** A leitura de C8 mantém a revisão enquanto o `posto_id` for o mesmo. Uma correção das coordenadas ou do raio no mesmo posto pode deixar o diagnóstico velho. O reconciliador de chamados já consulta `vinculo_diverge`, que pode responder `False` ou `None` por falta de evidência. Frota e dias [nao verificado]. `x_abertas.txt:1907`, `app/ponto/services/vinculo_na_lista.py:140–155`, `app/ponto/services/geofence.py:40–67`, `app/ponto/management/commands/reconciliar_vinculo.py:45`
- **Escritores, leitores e cura.** O detector grava o snapshot. Cadastro x Realidade e geofence leem a revisão, e o geofence usa a resposta para escolher a classe do alerta. Um aviso isolado deixaria essa decisão envelhecer. **RED** com mesmo posto e evidência corrigida, mudança de posto, evidência insuficiente e chamado legado ainda vivo. Arquivos `app/ponto/services/vinculo_na_lista.py` e testes de geofence. **Única.** A sonda compara as autoridades existentes. Falta confirmar qual evidência deve retirar alguém de C8, pois o detector da lista usa a janela de 30 dias e o reconciliador usa as batidas recentes. `app/ponto/management/commands/detectar_vinculo_divergente.py:52`, `app/ponto/services/vinculo_na_lista.py:33–37`, `app/ponto/services/vinculo_na_lista.py:113–124`, `app/escala/services/cadastro_realidade.py:396–399`, `app/ponto/services/geofence.py:70–83`, `app/ponto/services/geofence.py:308–323`, `bin/mao_unica.py:199–207`

### 8. O196 — Foto da relavratura cobre uma tabela

- **Causa e já faz.** `foto` lê `FechamentoMensal`, enquanto o recálculo também lavra `DiaPago`. O JSON do próprio comando salva apenas as duas imagens mensais. Já existe uma fotografia diária no instrumento auxiliar. O backlog registrou **10.720 → 10.759 linhas motor** e **7.703 → 9.221 linhas oráculo** no ensaio histórico. Isso é contagem de linhas. Pessoas e dias com diferença de conteúdo [nao verificado]. `x_abertas.txt:1641`, `app/docs/BACKLOG.md:1639`, `app/ponto/management/commands/recalcular_fechamento.py:57–71`, `app/ponto/management/commands/recalcular_fechamento.py:133–146`, `app/ponto/services/fechamento.py:1425–1438`, `app/ponto/services/fechamento.py:1489–1507`, `bin/snapshot_relavratura_10_2026.py:34`
- **Escritores, leitores e cura.** `dia_pago.lavrar` grava a parte diária e o ajuste. Calendário e portão do TXT leem `DiaPago`. Completar a foto no comando e nomear a unidade de cada total. Um aviso sozinho é insuficiente para auditar a relavratura. **RED** com mensal idêntico e dia alterado, inserção e remoção de linha, duas versões e ajuste sem data. `app/ponto/management/commands/recalcular_fechamento.py` e `app/ponto/tests/test_o208_contador_do_recalculo.py`. **Única.** A regra de prova na origem já está registrada, assim como o fechamento dos dois predecessores nomeados. `app/ponto/services/dia_pago.py:372–396`, `app/colaboradores/services/calendario.py:423`, `app/folha/porta_export.py:74`, `app/ponto/tests/test_o208_contador_do_recalculo.py:60–84`, `app/docs/BACKLOG.md:1322–1323`, `app/docs/BACKLOG.md:1639`, `bin/mao_unica.py:199–207`

## Sondas ORM de somente leitura

Cole o bloco no shell Django do tenant. `rodar` força uma transação PostgreSQL somente leitura e imprime apenas agregados. `dias` conta datas distintas e `colab_dias` conta pares distintos. Para regularização, a compatibilidade é a da marcação **atual**. Para D3, C2 e O196, as sondas medem exposição. A corrida histórica, a causa da divergência geográfica e o delta de uma escrita de relavratura ficam [nao verificado]. `app/ponto/turnos.py:3001–3033`, `app/chamados/models.py:5364–5370`, `app/colaboradores/models.py:548–584`, `app/ponto/services/vinculo_na_lista.py:127–155`, `app/ponto/management/commands/recalcular_fechamento.py:117–133`

```python
from collections import Counter
from datetime import date, datetime

from django.db import connection, transaction
from django.db.models import Q
from django.utils import timezone


def totais(pares):
    pares = set(pares)
    return {
        "colaboradores": len({cid for cid, _ in pares}),
        "dias": len({dia for _, dia in pares}),
        "colab_dias": len(pares),
    }


def rodar(sonda, *args):
    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        resultado = sonda(*args)
    print(resultado)


# app/chamados/services/regularizacao_ext.py:170–209
# app/ponto/turnos.py:3001–3033
def regularizacao(ini, fim):
    from chamados.models import RegularizacaoItemBatida
    from ponto.turnos import batidas_apuraveis

    itens = RegularizacaoItemBatida.objects.filter(
        Q(acao="adicionar") | Q(acao=""),
        regularizacao__status="materializada", data__range=(ini, fim),
    ).filter(
        Q(hora_entrada__isnull=False, batida_entrada__isnull=True)
        | Q(hora_saida__isnull=False, batida_saida__isnull=True)
    ).select_related("regularizacao__colaborador")

    por_classe = {"sem_referencia": set(), "sem_marca_compativel_atual": set(),
                  "com_marca_compativel_atual": set()}
    lados = Counter()
    for item in itens.iterator():
        col = item.regularizacao.colaborador
        he, hs = item.hora_entrada, item.hora_saida
        if item.intervalo and he and hs:
            hs, he = sorted((he, hs))
        for tipo, hora, ref in (("E", he, item.batida_entrada_id),
                                ("S", hs, item.batida_saida_id)):
            if not hora or ref:
                continue
            ts = timezone.make_aware(datetime.combine(item.data, hora))
            compativel = batidas_apuraveis(col, ts, ts).filter(tipo=tipo).exists()
            classe = ("com_marca_compativel_atual" if compativel
                      else "sem_marca_compativel_atual")
            pares = (col.pk, item.data)
            por_classe["sem_referencia"].add(pares)
            por_classe[classe].add(pares)
            lados[classe] += 1
    return {**{k: totais(v) for k, v in por_classe.items()}, "pontas": dict(lados)}


# app/colaboradores/services/historico_vinculo.py:7–27
# app/colaboradores/services/desligamento.py:145–183
def cdv_d3(ini, fim):
    from colaboradores.models import HistoricoVinculo

    atos = HistoricoVinculo.objects.filter(
        criado_em__date__range=(ini, fim), motivo__in=("transferencia", "desligamento"),
    ).exclude(obs__startswith=marca_agendamento())
    return totais(atos.values_list("colaborador_id", "criado_em__date").iterator())


def marca_agendamento():
    from colaboradores.services.desligamento import MARCA_AGENDAMENTO
    return MARCA_AGENDAMENTO


# app/folha/previa.py:95–122 | app/folha/export.py:980–995
def cdv_d1(mes, ano, hoje):
    from colaboradores.models import Empresa
    from folha.previa import montar_previa

    por_motivo = {m: set() for m in (
        "sem_codigo_dominio", "codigo_dominio_invalido", "rescisao_modulo_proprio",
    )}
    for emp in Empresa.objects.iterator():
        for linha in montar_previa(emp, mes, ano, hoje=hoje)["linhas"]:
            if linha["efeito"] != "passaria a entrar" or linha["motivo"] not in por_motivo:
                continue
            sem_proposta = {d["data"] for d in linha["dias"] if not d["proposta"]}
            por_motivo[linha["motivo"]].update(
                (linha["colaborador_id"], d["data"]) for d in linha["dias"]
                if d["proposta"] and d["data"] not in sem_proposta
            )
    return {m: totais(pares) for m, pares in por_motivo.items()}


# app/ferias/models.py:143–150 | app/ferias/services.py:405–413
# app/ponto/turnos.py:2931–2939
def o157(ini, fim):
    from ferias.models import PeriodoAquisitivo, dias_direito_por_faltas
    from ferias.services import aplicar_art130
    from ponto.models import Ausencia
    from ponto.turnos import dias_da_ausencia

    suspensoes, mudam = set(), set()
    ciclos = Counter()
    for pa in PeriodoAquisitivo.objects.filter(
        data_inicio__lte=fim, data_fim__gte=ini,
    ).select_related("colaborador").iterator():
        inicio, final = pa.data_inicio, pa.data_fim
        aus = Ausencia.objects.filter(colaborador_id=pa.colaborador_id, status="aprovada")
        faltas = set(aus.filter(tipo="falta", data__range=(inicio, final))
                     .values_list("data", flat=True))
        susp = aus.filter(tipo="suspensao", data__lte=final).filter(
            Q(data__gte=inicio) | Q(data_fim__gte=inicio)
        )
        extra = {dia for d, df in susp.values_list("data", "data_fim")
                 for dia in dias_da_ausencia("suspensao", d, df, inicio, final)} - faltas
        suspensoes.update((pa.colaborador_id, d) for d in extra)
        atual = aplicar_art130(pa, salvar=False)
        projetado = dias_direito_por_faltas(pa.faltas_periodo + len(extra))
        if projetado != atual:
            ciclos[pa.status] += 1
            mudam.update((pa.colaborador_id, d) for d in extra)
    return {"dias_adicionais": totais(suspensoes), "dias_em_ciclos_que_mudam": totais(mudam),
            "ciclos_que_mudam_por_status": dict(ciclos)}


# app/holerite/views.py:1345–1371 | app/templates/holerite/ver.html:270–274
def holerite_webview(ini, fim):
    from core.models import LogAuditoria
    from holerite.models import Holerite

    eventos = LogAuditoria.objects.filter(
        modelo="Holerite", acao="visualizador_falhou",
        descricao__contains="canShare(files)=false",
        criado_em__date__range=(ini, fim),
    )
    titulares = dict(Holerite.objects.filter(
        pk__in=eventos.order_by().values("objeto_id"),
    ).values_list("pk", "colaborador_id"))
    return {"beacons": eventos.count(), **totais(
        (titulares[hid], dia)
        for hid, dia in eventos.values_list("objeto_id", "criado_em__date").iterator()
        if hid in titulares
    )}


# app/colaboradores/services/cadastro.py:84–97,109–139
# app/api/views_mensageria.py:1276–1289 | app/folha/export.py:986–995
def cdv_d4(mes, ano):
    from api.views_mensageria import _cadastro_incompleto
    from colaboradores.models import Colaborador, Empresa
    from colaboradores.services.cadastro import contador, pendencias_do_colaborador
    from escala.models import CelulaDia
    from folha.export import classificar_export, janela_competencia

    empresas = Empresa.objects.all()
    omitidos_lista, omitidos_msg = set(), set()
    ids_lista, ids_msg = set(), set()
    for emp in empresas.iterator():
        ids = {i["colaborador_id"] for i in classificar_export(emp, mes, ano)
               if i["motivo"] == "codigo_dominio_invalido"}
        ativos = Colaborador.objects.filter(pk__in=ids, situacao="ativo")
        lista = {c.pk for c in ativos.iterator()
                 if all(campo != "codigo_folha"
                        for campo, _, _ in pendencias_do_colaborador(c))}
        ms

[truncado em 20000 de 28285 caracteres]

## 13/12 05:24 · sessao 3453be134456 · HOOK-STOP-9G-1012-1335 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: limitar a leitura e o parser na origem e medir o Stop inteiro | onde: x_medidas.txt:13–14, bin/orcamento_contexto.py:84–118,302–387

O aceite falhou em **2 dos 4 Stops** depois do pouso: **103 e 144 MB**. Em memória, reproduzi dois caminhos que cruzam 100 MB mesmo com a cauda final em 4 MiB, e um terceiro no filho que checa o RELATO. O caminho responsável por cada pico real fica [nao verificado]. x_medidas.txt:12–15, bin/orcamento_contexto.py:84–118,302–387, bin/relato_afirma_com_prova.py:36–51,80–117

## 1. O que ainda cresce

Os quatro transcripts do anexo têm **1.777,12 / 432,87 / 412,31 / 168,35 MiB**. A associação a cada Stop e os tamanhos dos JSONL dos agentes ficam [nao verificado]. x_tamanho_transcripts.txt:1–4, x_medidas.txt:12–15

| Onde roda | O que fica junto em memória e até onde cresce |
|---|---|
| **Importado · `le_cauda` e piso** | O `seek` deixa até 4 MiB do tamanho visto, mas `read()` absorve o append até o EOF. Durante o recorte podem coexistir **4 MiB + append** e mais **4 MiB** da fatia. Se quase todo um dos tamanhos do anexo chegasse nesse intervalo, o bruto poderia se aproximar do tamanho inteiro correspondente. Em seguida, o piso sobrepõe bytes, texto normalizado, lista de linhas e **todos** os dicionários JSON. Depois ainda cria índices de marcos e uma fatia da lista de registros. Medi **199.120 KiB** de pico no piso com 4 MiB de linhas curtas e nenhum append. bin/orcamento_contexto.py:65,84–118,302–387, x_tamanho_transcripts.txt:1–4 |
| **Importado · medida, fala e agentes vivos** | `medir_contexto` e `ultima_fala` repetem `seek` + `read().split()`. Coexistem o bruto até o EOF observado e a lista de linhas em bytes. Na varredura ficam a lista e o JSON corrente. `ultima_fala` também retém a fala selecionada. Com 4 MiB de `{}` por linha, medi **107.812 e 107.800 KiB**, respectivamente. `agentes_sem_entrega` usa `le_cauda` e devolve `None` se o offset for positivo, inclusive para os quatro tamanhos estáveis do anexo. Quando cabe inteira, retém texto recomposto, lançamentos, fins e IDs resultantes. bin/orcamento_contexto.py:151–196, bin/disjuntor.py:494–528,2732–2794, x_tamanho_transcripts.txt:1–4 |
| **Importado · início do transcript e JSONL dos agentes** | Sem marco legível, `inicio_do_transcript` varre desde o início até achar um timestamp. Retém a linha e seu JSON, sem teto por linha. Uma única linha pode ocupar qualquer um dos quatro tamanhos do anexo antes do parse. No B3, a leitura integral e a incremental também podem materializar uma linha inteira. A incremental soma bytes, texto, JSON e resumo, incluindo **uma entrada por reprovação**. `glob`, nomes vistos, selos e achados crescem com o número de agentes e ocorrências. Os limites de **1 KiB de guarda** e **3 sessões no cache** deixam sem teto as linhas, os agentes por sessão e as ocorrências. `medir_b1` tem leitura integral, mas o ramo B1 do Stop cruza IDs vivos com disparos **já gravados**. bin/orcamento_contexto.py:198–211,416–430, bin/disjuntor.py:470–491,558–638,733–831,909–966,1346–1384, bin/hook_stop_fila1.py:1703–1719 |
| **Hook · BACKLOG** | Lê **1.980.731 B** inteiros. Bruto, texto e recodificação coexistem na validação, cerca de **5,94 MB de conteúdo** se ASCII, antes de objetos e normalização. O texto fica memoizado até o fim do Stop. As consultas somam fatia de OBRAS, `splitlines()`, células, listas de IDs e mapa de obras estacionadas. Esses custos variam com a quantidade de linhas e IDs. Sem teto próprio. bin/hook_stop_fila1.py:203–240,264–327,1754–1786,1863–1871,1894–1926, x_tamanho_transcripts.txt:5 |
| **Hook e importado · RELATO** | O hook lê até duas declarações mais a faixa do censo ou retém todo o bloco do topo. Esse bloco pode ir até o EOF. No B3, a fotografia retém duas leituras integrais simultâneas, **7.100.588 B brutos** com o tamanho do anexo, mais o topo decodificado e suas listas. Uma nova tentativa pode sobrepor os pares bruto anterior e novo. A fotografia do disparo ainda pode reter dois topos e listas de provas. Sem teto de bytes. bin/hook_stop_fila1.py:518–570,585–592,950–958,1754–1778, bin/disjuntor.py:1212–1261,1285–1313, x_tamanho_transcripts.txt:6 |
| **Filho · prova do RELATO, e captura no hook** | O filho retém o texto inteiro, linhas, ocorrências sem prova, base conhecida e ocorrências novas. O pai captura stdout e stderr inteiros e só então seleciona quatro linhas em caso de erro. Com **3.550.294 B** sintéticos de títulos curtos sem prova, o filho deu **rc 1, 129.652 KiB** de pico e **45.535.715 B** em stdout. O timeout de 60 s limita tempo. bin/relato_afirma_com_prova.py:36–51,62–117, bin/hook_stop_fila1.py:1828–1840, x_tamanho_transcripts.txt:6 |
| **Hook e importados · estado gravado** | `disjuntor_estado.json` (**177.128 B**) entra inteiro como texto e grafo JSON. No B3, a pré-varredura e a transação podem sobrepor estados, com cópias do B3 via `dumps/loads`, selos, achados e históricos. A trilha de triagem também entra inteira, com texto, linhas e mapas. `orcamento_estado.json` (**591 B**) e `ultimo_clear.json` (**549 B**) entram por inteiro. O escritor do marco conserva até **20** horários de clear, e o leitor materializa a lista recebida. A memória de espera e o TSV da borda também entram inteiros, sem tamanhos no anexo. Os **189 B** da cota pertencem ao leitor da cota, chamado pelo B4 de Agent. O B4 do Stop usa a fala. bin/disjuntor.py:365–432,1635–1675,1764–1806,1926–1928,2710–2728,2812–2857, bin/hook_stop_fila1.py:820–845,1108–1174,1364–1395, bin/orcamento_contexto.py:214–226, bin/marco_de_clear.py:48–57, x_tamanho_transcripts.txt:7–10 |

Há ainda leituras auxiliares sem teto de bytes. O hook carrega o JSON de stdin e captura a saída de `ps` quando consulta trabalho em curso. Na solta do B3, filhos `git` podem devolver o histórico inteiro ou listas de caminhos, que o pai captura e divide. Os tamanhos dessas entradas ficam [nao verificado]. No orçamento, `pisos.log` e o histórico de deploy são varridos uma linha por vez. A trilha de falha usa `seek` de 4 KiB seguido de `read()` até o EOF, com a mesma abertura para append. bin/hook_stop_fila1.py:438–461,1246–1259,1820–1824,1843–1850, bin/disjuntor.py:1408–1441,1547–1558, bin/orcamento_contexto.py:229–257,272–284

## 2. O que explica 86 → 103 → 144 → 37 MB

- **A densidade da cauda basta para mudar o pico.** Com os mesmos **4.194.304 B** e o mesmo piso devolvido de **120.000 tokens**, o leitor isolado deu **24.396 KiB** com 1.050 registros, **148.224 KiB** com 524.276 e **199.120 KiB** com 1.398.066. Um append simulado de **128 MiB** deu **151.808 KiB** só em `le_cauda`, ainda devolvendo 4 MiB. São mecanismos reproduzidos. Densidade, append, ramo executado e contribuição do B3 ou do filho em cada Stop real ficam [nao verificado]. bin/orcamento_contexto.py:84–118,302–387, bin/tests/test_disjuntor_agentes_em_fluxo.sh:75–106, x_medidas.txt:12–15
- **Os 37 MB vêm logo após o compact, às 05:19.** Nessa hora local, o código da janela de ausência retorna pela regra de noite e poupa uma chamada a `ultima_fala`. O B4 ainda pode ler a fala antes, e o orçamento tenta o piso quando vê marco novo ou pendente. Uma cauda mais leve ou uma saída mais cedo é compatível com o pico de 37 MB. O tamanho e o conteúdo da cauda, o relógio efetivo do hook e a porta tomada nesse Stop ficam [nao verificado]. x_medidas.txt:15, bin/orcamento_contexto.py:128–148, bin/hook_stop_fila1.py:1409–1427,1450,1856–1893
- Os blocos lidos foram **48, 672, 40 e 104**. O maior pico veio com 40 blocos. A série por si só deixa a atribuição do RSS [nao verificado]. x_medidas.txt:12–15

## 3. Menor cura e prova de aceite

**Primeira mudança na origem — `bin/orcamento_contexto.py`, fora da lista fechada.** Em `le_cauda`, ler em blocos até o EOF observado, mantendo só os últimos 4 MiB e a contagem necessária para conservar o offset e a recusa de leitura curta. No piso, varrer a mesma fatia sem listas de linhas ou dicionários. Duas passagens sobre os mesmos bytes permitem selecionar o marco e depois julgar o primeiro turno elegível, preservando a primeira linha descartada, CR/LF/CRLF, o último compact, a exigência de byte zero para clear e o `None` que mantém o piso pendente. `medir_contexto` também precisa abandonar o `split` em bloco. `bin/disjuntor.py`, **da lista fechada**, precisa fazer o equivalente em `ultima_fala`, preservando o intervalo e as regras atuais de cada leitor durante append. bin/orcamento_contexto.py:84–118,151–196,302–387, bin/disjuntor.py:2755–2794, bin/hook_stop_fila1.py:1419–1426, bin/codex_pergunta.sh:293–303

**O aceite para qualquer tamanho exige mais que a primeira mudança.** O filho já cruza o alvo com o tamanho de RELATO do anexo. A cura ali é manter a janela atual de seis linhas e emitir os diagnósticos em fluxo em `bin/relato_afirma_com_prova.py`, **fora da lista fechada**. O pai, em `bin/hook_stop_fila1.py`, **da lista fechada**, precisa drenar a saída retendo só o necessário para o recado atual. A garantia geral também exige eliminar a retenção proporcional nos demais caminhos da tabela, inclusive registro individual gigante e histórico B3. Um corte que ignore registro, reprovação ou prova mudaria vereditos. A menor alteração completa e seu pico pós-cura ficam [nao verificado]. bin/relato_afirma_com_prova.py:33–51,80–117, bin/hook_stop_fila1.py:203–240,1828–1840, bin/disjuntor.py:772–831,909–966,1231–1261, bin/codex_pergunta.sh:293–303

**Caso de aceite.** No selo existente, usar um transcript de **1.863.449.429 B** com os **4.194.304 B finais densos**, um caso de **append de 134.217.728 B** entre tamanho e leitura, e o RELATO de **3.550.294 B** com a saída de erro volumosa. Exercitar também linha gigante e acúmulo de reprovações no B3. Exigir os mesmos vereditos e efeitos do código atual, inclusive `None` com prefixo ausente, e **pico absoluto abaixo de 100 MB em cada Stop completo**, pela medida já usada. O selo atual mede **acréscimo** de `ru_maxrss` em chamadas isoladas, com limite de **49.152 KiB**. Os números acima são reproduções isoladas em memória, sem gravar arquivos. O Stop completo pós-cura e o SHA desta cópia ficam [nao verificado]. bin/tests/test_disjuntor_agentes_em_fluxo.sh:5–22,75–106,127–166, app/docs/PROMPTS.md:3661, x_tamanho_transcripts.txt:1,6

## 4. A fila já cobre?

**Sim.** A primeira entrada cobre append e muitas linhas curtas. **“Outros leitores do transcript sem teto”** também volta a bloqueio com Stop real de 100 MB ou mais, e o corte manda curar na mesma obra. A entrada 11 nomeia os dois `seek` copiados. A entrada 9 cobre outro efeito, `/clear` com agente sem entrega e desaparecimento do TaskStop acima de 4 MiB. Ela tem condição própria, cuja ocorrência em produção fica [nao verificado]. Cobertura explícita na fila para o filho do RELATO e para o crescimento do estado do B3 [nao verificado]. x_fila.md:4,9,12–14, x_medidas.txt:13–14, app/docs/PROMPTS.md:3843

## 13/12 05:22 · sessao 389401c02442 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

O C16 passou na cópia com **rc 0 em 33,83 s**. A reposição confere se a pasta do juiz resolve para `$T/porta/bin`, grava os bytes da fonte em um arquivo novo sob `$T` e troca a entrada final com `mv -T`. [bin/tests/test_suite_pista_c16.sh:408](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-051800/bin/tests/test_suite_pista_c16.sh:408) · [app/r.md:9](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-051800/app/r.md:9) [nao verificado]

- **Link final.** O `cat >` original e o mutante que troca apenas `mv -T` por `cat` sobre o destino alteraram a sentinela e encerraram o selo com rc 1. Com a cura, o selo instalou um arquivo regular com os bytes da fonte e preservou a sentinela. [app/r.md:10](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-051800/app/r.md:10)
- **Pasta desviada.** O mutante que apaga a guarda da pasta e mantém `mv -T` passou no primeiro caso, alterou a sentinela no segundo e encerrou o selo com rc 1. Com a cura, a reposição recusou pelo motivo esperado e preservou a sentinela. [app/r.md:12](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-051800/app/r.md:12) [nao verificado]

As rodadas usaram temporários isolados sob `app/`. Os dois REDs de ausência, o de sobrescrita e os dois modos históricos deram os resultados esperados. A bateria completa, a certificação do Code e a revisão do opus ficam [nao verificado]. [app/r.md:5](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-051800/app/r.md:5) · [app/r.md:13](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-051800/app/r.md:13)

## 13/12 05:19 · sessao af8690c7fe96 · O308 · verificador · origem=Code

RESUMO: bloqueia 5 | proximo: devolver O308 para corrigir o GET→POST e a prévia | onde: app/colaboradores/views_fase.py:69

## BLOQUEIO

1. **Salvar sem mexer pode ser recusado onde a main aceitava.** Com a fase confirmada e um início gravado anterior ao piso da competência anterior, a candidata envia a data antiga. A porta verifica o piso antes de procurar o vínculo e decidir `no_op`. Sem vigência de mudança na janela, a main enviava `hoje`, que passa pelo piso. A âncora gravada também pode provocar recusa se estiver além de `max(hoje, data_inicio)`, pois esse veto vale até para `no_op`. `app/colaboradores/views_fase.py:68`, `app/colaboradores/views_fase.py:81`, `app/colaboradores/views_fase.py:99`, `app/colaboradores/services/vinculo.py:72`, `app/colaboradores/services/vinculo.py:119`, `app/colaboradores/services/vinculo.py:134`, `app/escala/models.py:975`

2. **Trocar de escala cíclica para não cíclica pode reescrever o vínculo desde a data antiga.** O clique envia só o novo `template_id`. A resposta não cíclica repõe a âncora gravada e torna o campo de data visível, conservando a data que o parcial anterior deixou no formulário. Com o cenário do teste D, escolher uma 5x2 deixa `11/10` na candidata e `18/10` na main. Sem editar a data, o POST da candidata atualiza o vínculo existente de `11/10`. O da main cria a vigência em `18/10`. O teste E cobre apenas a troca entre dois tipos 12x36. `app/templates/colaboradores/partials/_fase_12x36.html:4`, `app/templates/colaboradores/partials/_fase_12x36.html:41`, `app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:126`, `app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:142`, `app/colaboradores/services/vinculo.py:102`, `app/colaboradores/services/vinculo.py:262`

3. **Só navegar para outro mês pode transformar um `no_op` em gravação.** Com os dados do teste D, abrir deixa `11/10` e âncora `09/10`. A seta envia `modo_inicio=vinculo` e a âncora **derivada**, `17/10`. Isso desliga a preservação. A resposta mantém `11/10` e troca o campo oculto para `17/10`. Salvar então sobrescreve a âncora do mesmo vínculo e aciona o executor. Na main, a seta mantinha a seleção inicial `mudanca` e a mesma dupla de datas da abertura. `app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:126`, `app/templates/colaboradores/partials/_fase_12x36.html:11`, `app/colaboradores/views_fase.py:69`, `app/colaboradores/views_fase.py:98`, `app/colaboradores/views_fase.py:123`, `app/escala/services/fase_na_tela.py:158`, `app/colaboradores/services/vinculo.py:119`, `app/colaboradores/services/vinculo.py:282`

4. **O recuo de D1 falha no 24x48.** Com a véspera como teto, `ancora_da_marcacao` devolve `D−2`. Esse é o plantão anterior no 12x36. O cadastro 24x48 usa módulo 3, portanto o plantão anterior é `D−3`. Contraexemplo pelo código: âncora gravada em `18/10`, sem batidas, célula de `18/10` com `trabalha=None` e dias anteriores sem célula ou foto. A autoridade responde `False` em `16/10` e `True` em `15/10`. A obra consulta `16/10`, abandona a preservação e oferece `hoje` mesmo quando a fase é a gravada. `app/escala/services/fase_na_tela.py:20`, `app/escala/services/fase_na_tela.py:28`, `app/escala/services/fase_na_tela.py:64`, `app/escala/models.py:1105`, `app/escala/models.py:1300`, `app/escala/models.py:1697`, `app/colaboradores/views_fase.py:72`

5. **A prévia escolhida pode anunciar furos que o POST não produz.** Com âncora vazia, a candidata calcula o calendário com a âncora inferida e só depois limpa `cal['ancora']`. Exemplo pelo código em `18/10`: vínculo desde `11/10`, sem batidas, apenas `13/10` e `18/10` com células de trabalho. A célula de `18/10` confirma a escolha. A prévia mostra **1 → 3**, projetando `12`, `14` e `16/10`, embora o POST com âncora vazia seja `no_op`. Na main, a opção selecionada começava em `18/10` e mostrava **1 → 1** nesse cenário. O número também entra no texto de confirmação do painel. `app/colaboradores/views_fase.py:62`, `app/colaboradores/views_fase.py:99`, `app/colaboradores/views_fase.py:106`, `app/escala/services/fase_na_tela.py:181`, `app/templates/colaboradores/partials/painel_vinculo.html:176`, `app/colaboradores/services/vinculo.py:119`, `app/colaboradores/views.py:442`

## Abertura, campos e POST

- **Abertura.** O clique da linha busca `/colaboradores/vincular/<cid>/painel/` e executa `htmx.process`. O `load` do painel pede `/colaboradores/vincular/<cid>/fase/?primeira=1&template_id=<id>&data_inicio=<AAAA-MM-DD>`. O GET do HTMX inclui os controles indicados, sem serializar o formulário pai. Por isso `modo_inicio`, `dia` e `ancora` estão ausentes e a guarda é alcançável pelo painel. `primeira` não participa da decisão. Tráfego efetivo em produção [nao verificado]. `app/templates/colaboradores/partials/vinculo_row.html:4`, `app/templates/colaboradores/vincular.html:149`, `app/templates/colaboradores/vincular.html:163`, `app/templates/colaboradores/partials/painel_vinculo.html:155`, `app/templates/colaboradores/partials/painel_vinculo.html:167`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`, `app/colaboradores/views_fase.py:55`, `app/colaboradores/views_fase.py:69`
- **Troca e clique no dia.** A opção da lista escreve o novo ID no campo oculto. O parcial pede `?template_id=<novo-id>` e também entra na guarda. A comparação de tipo impede a preservação se o ID mudou. Já o clique no calendário manda `dia`, `mes`, `ano`, `template_id` e `data_inicio`. Os rádios e as setas enviam `modo_inicio` e `ancora`, entre outros parâmetros, e ficam fora da guarda. `app/templates/colaboradores/partials/_opcoes_escala.html:4`, `app/static/js/hasner-filter.js:65`, `app/templates/colaboradores/partials/_fase_12x36.html:4`, `app/templates/colaboradores/partials/_fase_12x36.html:11`, `app/templates/colaboradores/partials/_fase_12x36.html:23`, `app/templates/colaboradores/partials/_calendario_fase.html:8`, `app/colaboradores/views_fase.py:69`

| Campo | Quem escreve e quem lê no fluxo |
|---|---|
| `data_inicio` | `executar_vinculo` grava ao criar e usa a data para localizar a linha reaproveitada. O painel lê o início gravado para preencher seu `input type=date`. O parcial esconde a caixa por CSS e o script escreve a data do contexto nesse mesmo input. No GET, a view lê o campo como teto para o clique em dia. Na reabertura preservada, lê `ec.data_inicio`. Fora dela, `inicio_do_vinculo` lê a vigência do dia contraditório ou de hoje, com fallback para o menor início. No POST, `julgar_vinculo` lê a data para o piso e a busca idempotente. `app/colaboradores/services/vinculo.py:55`, `app/colaboradores/services/vinculo.py:102`, `app/colaboradores/services/vinculo.py:289`, `app/templates/colaboradores/partials/painel_vinculo.html:167`, `app/templates/colaboradores/partials/_fase_12x36.html:41`, `app/colaboradores/views_fase.py:55`, `app/colaboradores/views_fase.py:81`, `app/escala/services/fase_na_tela.py:158` |
| `data_ancora_colaborador` | O executor grava na criação e na atualização com âncora explícita. As rotinas de correção retroativa, invalidação e ajuste automático também escrevem o campo. Leem o valor o painel, `fase_sugerida`, a reabertura, a comparação idempotente, a autoridade de dia de trabalho e o motor. `app/colaboradores/services/vinculo.py:119`, `app/colaboradores/services/vinculo.py:282`, `app/colaboradores/services/vinculo.py:973`, `app/colaboradores/services/vinculo.py:982`, `app/colaboradores/services/vinculo.py:1120`, `app/templates/colaboradores/partials/painel_vinculo.html:159`, `app/escala/services/fase_na_tela.py:65`, `app/escala/services/fase_na_tela.py:93`, `app/colaboradores/views_fase.py:99`, `app/escala/models.py:1282`, `app/ponto/motor_calculo_v2.py:2565` |
| `modo_inicio` | O parcial monta o valor na query dos rádios e das setas. `fase_12x36` lê a query e escreve o modo no contexto. O template lê esse contexto para marcar o rádio e mostrar a prévia. O formulário pode enviar o rádio marcado no POST. A porta escolhe a operação pelo campo `modo` do botão, `direto`. `app/colaboradores/views_fase.py:92`, `app/colaboradores/views_fase.py:117`, `app/templates/colaboradores/partials/_fase_12x36.html:20`, `app/templates/colaboradores/partials/painel_vinculo.html:175`, `app/colaboradores/services/vinculo.py:53` |
| Âncora do formulário | O painel escreve `data_ancora` inicialmente a partir do gravado. O parcial cíclico substitui pelo `cal.ancora` e o não cíclico usa `ancora_atual`. O botão lê o campo para `confirm_txt`. O POST vai para `vincular_escala`, que chama `julgar_vinculo`. A porta converte vazio em `None`. Já `ancora` no GET mantém a marcação derivada. `app/templates/colaboradores/partials/painel_vinculo.html:137`, `app/templates/colaboradores/partials/painel_vinculo.html:159`, `app/templates/colaboradores/partials/painel_vinculo.html:176`, `app/templates/colaboradores/partials/_fase_12x36.html:8`, `app/templates/colaboradores/partials/_fase_12x36.html:43`, `app/colaboradores/views_fase.py:56`, `app/colaboradores/views.py:437`, `app/colaboradores/services/vinculo.py:58` |

| Caso | O formulário envia `data_inicio` e `data_ancora` |
|---|---|
| Mesmo tipo e fase confirmada, na abertura | Início e âncora gravados. Passando pelos vetos, o POST devolve `no_op` antes do executor. O teste D confere a mesma linha ativa com `11/10` e `09/10`. `app/colaboradores/views_fase.py:81`, `app/colaboradores/views_fase.py:99`, `app/colaboradores/views.py:442`, `app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:126` |
| Outra fase ou outro tipo cíclico | Por padrão, `min(vig, hoje)` ou `hoje`, com âncora derivada ou marcada. Se o administrador escolhe `vinculo`, vai o início da vigência que cobre o dia contraditório ou o fallback. Em `declarada`, vão a data declarada nos dois campos. Os testes C e E esperam `12/10` e `18/10` na outra fase, e `18/10` e `17/10` no outro 12x36. `app/colaboradores/views_fase.py:56`, `app/colaboradores/views_fase.py:67`, `app/colaboradores/views_fase.py:81`, `app/colaboradores/views_fase.py:91`, `app/colaboradores/views_fase.py:100`, `app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:114`, `app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:142` |
| Âncora gravada vazia | Se a autoridade confirmar a fase, vai o início gravado com `data_ancora=""`. O juiz aceita a ausência como mesma intenção para o vínculo ativo do mesmo tipo e data, sujeitos ao piso. Se a autoridade seguir indeterminada, vai a sugestão com âncora derivada, e o POST pode criar uma vigência ou gravar a âncora. `app/colaboradores/views_fase.py:62`, `app/colaboradores/views_fase.py:71`, `app/colaboradores/views_fase.py:109`, `app/templates/colaboradores/partials/_fase_12x36.html:8`, `app/colaboradores/services/vinculo.py:58`, `app/colaboradores/services/vinculo.py:119`, `app/colaboradores/services/vinculo.py:282` |
| Início futuro e fase confirmada | Vão o início futuro e a âncora gravada. O teste A espera `19/10` nos dois campos, com relógio em `18/10`. A porta aceita âncora no primeiro dia da vigência futura. O teste A faz GET, e o POST futuro permanece [nao verificado]. `app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:23`, `app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:92`, `app/escala/models.py:975` |

## FILA, escopo e evidência

- **Rótulos.** “(padrão)” ficou falso na abertura preservada, pois o rádio marcado agora é `vinculo`. “Rejulga todos os dias [...] com a fase nova” já existia e passou a descrever a opção selecionada automaticamente, inclusive quando o POST dá `no_op`. A frase da opção `mudanca` já podia juntar “fase nova” e “a mesma da escala atual”. D3 pede registrar os rótulos falsos. O erro numérico da prévia selecionada está no bloqueio 5. `app/templates/colaboradores/partials/_fase_12x36.html:22`, `app/templates/colaboradores/partials/_fase_12x36.html:25`, `app/templates/colaboradores/partials/_fase_12x36.html:29`, `app/colaboradores/views_fase.py:93`, `x_brief.md:19`
- **Escopo.** Pelo diff fornecido, a Regra 3, a sugestão L-112 e a porta de apuração continuam nos serviços existentes. A view consulta o juiz registrado `EscalaColaborador.eh_dia_trabalho`, com uma segunda consulta quando recebe `None`. A conta de dois dias é do helper existente. O projetor já aplicava `% 2` também ao 24x48 na main, enquanto o cadastro sem célula ou foto usa `% 3`. O uso desse passo no novo fallback é o bloqueio 4. O efeito sobre a apuração vem dos valores que a tela manda à porta existente. `app/docs/BACKLOG.md:1783`, `app/core/juizes.py:192`, `app/colaboradores/views_fase.py:67`, `app/colaboradores/views_fase.py:72`, `app/colaboradores/views_fase.py:91`, `app/escala/services/propositor.py:218`, `app/escala/models.py:1300`, `app/colaboradores/services/vinculo.py:327`
- **Testes e metade da prova que falta.** A primeira asserção de A roda com a autoridade real. Só a prova do fallback força `None` com dublê, em um 12x36. B monta a query de abertura diretamente, C exercita a outra fase, D extrai datas do HTML e monta o POST, e E monta a troca entre dois 12x36. Eles não executam a navegação HTMX no navegador. O recorte informa candidata **33 OK**, base **5 falhas** e mutantes **3** para ignorar fase, **1** para ignorar tipo e **5** para voltar a hoje. O recorte traz totais. Os nomes das falhas, a aplicação dos patches nesta cópia, a identidade Git da cópia e a ocorrência dos bloqueios em produção ficam [nao verificado]. `app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:61`, `app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:92`, `app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:108`, `app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:114`, `app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:126`, `app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:142`, `x_red.txt:2`

## 13/12 05:17 · sessao e77f97f23d08 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: reduzir a l6e à reposição segura do juiz e separar os demais selos | onde: bin/tests/test_suite_pista_c16.sh:413

**DECIDIDO PELA LEI, PARADA 3(c): reduzir escopo | contestável.** O LAÇO disparou com 1 → 2 bloqueios no mesmo arquivo. A remoção antes da chamada canônica, objeto da l6e, já tem RED pelo motivo pedido em `oom_duplo` e `historico_cabecalho`. Resta corrigir a escrita introduzida pela reposição. O Code confere e registra a decisão antes de abrir nova construção. `x_laudo_l6d.md:1` · `x_laudo_l6e.md:1` · `x_brief.md:18–21` · `x_provas.txt:20–22` · `CLAUDE.md:212–219`

O blob do C16 da main, reconstituído em memória pelo diff, bate com o do pareado. A leitura abaixo compara o código dos dois selos. A main do pareado parou no `mktemp`, antes do juiz. A rodada verde da main, o blob histórico de `bin/suite.sh` e os modos históricos ficam [nao verificado]. `x_diff_fatia.txt:1` · `x_provas.txt:2–6` · `x_entrega.md:19`

1. **Pouso verde sem executar o juiz — fila.** **(a)** Na main, `historico_*` aceitava rc 0 e `certifica_rc=0` da própria suite, e `limite` aceitava rc 0. Nenhum dos dois exigia o evento `juiz`. **(b)** A l6e preservou essas asserções. O RED novo prova a ausência quando a chamada chega ao dublê, conforme D1–D3, e D4 preserva as demais asserções. **(c)** Um refactor plausível é reaproveitar no pouso a validação de recibo do pré-opus, tomando rc remoto 0 e `oom=0` como certificação e mantendo a chamada para diagnóstico nos demais casos. Isso omite as verificações locais do juiz. O verde integral desse refactor fica [nao verificado]. **(d)** Fica em fila a prova de execução observada nos positivos. `07659dc8a:bin/tests/test_suite_pista_c16.sh:194–209` · `bin/tests/test_suite_pista_c16.sh:218–233` · `bin/tests/test_suite_pista_c16.sh:408–412` · `x_brief.md:18–21` · `bin/suite.sh:751–753` · `bin/suite.sh:790–797` · `bin/pista_certifica.sh:48–79`

2. **Reposição do juiz escreve pelo caminho deixado pela suite — regressão da fatia.** **(a)** Na main, o dublê executava o arquivo presente ou lia o juiz da fonte. O selo terminava após os mutantes de rota, sem repor o juiz no caminho chamado. **(b)** A l6e criou a escrita após a execução da suite. A confirmação do 127 e do motivo da ausência deixa passar um link deixado depois da chamada, e o `cat >` da reposição segue esse link. **(c)** Nenhuma mudança plausível identificada dentro do papel atual de `bin/suite.sh`. Na falha do juiz, o fluxo trata o rc e, se couber, tenta a outra pista. A escrita do contraexemplo fica [nao verificado]. **(d)** É regressão da fatia porque a escrita nova pertence ao próprio selo. `07659dc8a:bin/tests/test_suite_pista_c16.sh:57–63` · `07659dc8a:bin/tests/test_suite_pista_c16.sh:375–378` · `bin/tests/test_suite_pista_c16.sh:408–413` · `bin/suite.sh:637–653` · `bin/suite.sh:790–797` · `x_laudo_l6e.md:7`

   **Cura mínima.** Na reposição, conferir que o diretório pai resolve para o `porta/bin` físico sob `T`, gravar os bytes da fonte num arquivo novo sob `T` e substituir a entrada final por renomeação, sem segui-la. No caso que morde, usar uma sentinela em temporário irmão. Com o nome final apontando para a sentinela, a reposição deve instalar um arquivo regular com os bytes da fonte e preservar a sentinela. Com o pai redirecionado, deve recusar antes da escrita. Manter os dois REDs de ausência e o de sobrescrita. `CLAUDE.md:11–13` · `bin/tests/test_suite_pista_c16.sh:5–18` · `bin/tests/test_suite_pista_c16.sh:408–420`

**Os demais selos podem seguir em fatias próprias.** `test_selo_espera_processo_morde.sh` e `test_suite_pouso_na_pista.sh` têm pareado fornecido com candidata rc 0. Os três censos também podem seguir separados: `test_esmeril_celula_censo.sh`, `test_esmeril_chamado_censo.sh` e `test_esmeril_turno_censo.sh`. Seus pareados ficam [nao verificado]. O aval manda uma fatia por selo. Para um pouso com o C16 ainda vermelho, vale o portão do aval: mesma saída na main, log de base gravado e diff sem tocar arquivo lido ou testado pelo C16. O pareado da árvore já separada e o `PROXIMO` vigente ficam [nao verificado]. `x_aval_0010.txt:1` · `app/docs/BACKLOG.md:1191` · `x_provas.txt:24–43` · `bin/tests/test_esmeril_celula_censo.sh:97` · `bin/tests/test_esmeril_chamado_censo.sh:89` · `bin/tests/test_esmeril_turno_censo.sh:122`

**O dublê precisa provar o defeito que guarda.** A L-070 exige um par em que a quebra da costura mude o resultado. Para esta volta, D1 e D3 nomeiam a costura: juiz presente no caminho chamado dá o comportamento normal, juiz removido antes da chamada reprova pelo motivo próprio. A LEI-AKITA 5 pede contraexemplo e leitores, e o corte de proporcionalidade delimita a exigência de mutantes. O contrato da pista continua exigindo o certificador real sobre log e recibo do mesmo job. Isso sustenta a fila do primeiro achado e a correção da escrita nova nesta fatia. `app/docs/LEIS.md:99` · `app/docs/CONDUTAS.md:24–29` · `CLAUDE.md:22–23` · `app/docs/CORTES.md:637–638` · `x_brief.md:18–21` · `.claude/skills/suite-e-pistas/SKILL.md:18`

## 13/12 05:17 · sessao 666fc995522d · SMOKE-PRAZO-CURTO-DEMAIS · construtor · origem=Code

Os três testes ajustados passaram com 150 ms de atraso na partida. Na base, os três falharam com o mesmo atraso. O caso da entrada inválida passou em **1,001 s**. [RED e verde em app/r.md:9](/home/ronald/wt-codex-smoke-prazo-curto-demais-052200/app/r.md:9)

- O mutante A retira o `SIGKILL` quando a preparação do alarme falha. O teste do relógio registrou saída natural do filho, e o teste de `Timer.start` excedeu o limite de 1 s. [app/r.md:87](/home/ronald/wt-codex-smoke-prazo-curto-demais-052200/app/r.md:87) [nao verificado]
- O mutante B substitui a exceção original por outro `RuntimeError`. A verificação de identidade falhou nos dois testes. [app/r.md:131](/home/ronald/wt-codex-smoke-prazo-curto-demais-052200/app/r.md:131) [nao verificado]

Os dez testes Python passaram sem banco. Os nove testes CDP ficaram [nao verificado] porque `node` não estava no `PATH`. [app/r.md:172](/home/ronald/wt-codex-smoke-prazo-curto-demais-052200/app/r.md:172) [nao verificado]

_2814 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
