# CODEX-ESTADO

> Ultima resposta processada: **11/12/2026 17:54** · publicado em **11/12/2026 17:54** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 11/12 17:54 · sessao 903baaea1254 · - · - · origem=Ronald (tmux)

Censo de produção e dependências encaminhados ao construtor. A base contém o JSON `EventoCelula.pedido_recalculo`; o campo `politica_lavra` e a migração 0048 aparecem somente nos anexos. `app/escala/models.py:1872` · `app/escala/migrations/0046_eventocelula_sem_celula.py:5` · `x_decisao_1746_r.md:29`

A cadeia completa tem fronteiras fora da lista autorizada. O escritor único da trava usa o manager padrão, a rejunção captura falhas de leitura e escrita, a auditoria do POST captura falhas do registro, e o escritor de estado envolve S2 em `engolir`. Os dois perfis CI declaram somente o alias `default`. `app/chamados/models.py:324` · `app/chamados/models.py:3146` · `app/chamados/models.py:3190` · `app/chamados/rejuncao.py:88` · `app/chamados/rejuncao.py:103` · `app/core/auditoria.py:17` · `app/config/settings/ci.py:6` · `app/config/settings/ci_tenants.py:9`

O ensaio de dois schemas reais pode seguir o `TransactionTestCase` tenant existente. Oito regressões em memória passaram na base. A execução ORM parou no import de `django.core`; comportamento ORM e entre conexões [nao verificado]. `app/tenants/test_isolamento.py:5` · `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:25` · `app/manage.py:11`

## 11/12 17:54 · sessao f7f6ddd7cfa5 · - · - · origem=Ronald (tmux)

A base contém `EventoCelula.pedido_recalculo` como JSON e termina na migração 0046. A chave `politica_lavra` pode ser persistida no JSON existente, distinguindo referência de pedido financeiro. `app/escala/models.py:1859` · `app/escala/migrations/0045_eventocelula_pedido_recalculo.py:8` · `app/escala/migrations/0046_eventocelula_sem_celula.py:4`

A unidade deve reler a pendência após a trava, carregar a origem da pergunta até o fecho da disputa e incluir os efeitos e a baixa no mesmo atomic. A cascata agregadora pode reutilizar o juiz de premissa somente para os pais que listam o filho. `app/chamados/reconciliador.py:744` · `app/chamados/reconciliador.py:762` · `app/chamados/reconciliador.py:1617` · `app/chamados/signals.py:377`

O censo fechado deixa três fronteiras sem reparo completo. A borda que enxerga os dois lados do feriado misto, a trava e seus registros, e o escritor de auditoria chamado pelo estado usam caminhos fora dos arquivos autorizados. `app/core/signals.py:41` · `app/chamados/models.py:306` · `app/chamados/models.py:3190` · `app/chamados/services/trava_do_colaborador.py:76` · `app/core/observ.py:94`

Um selo antigo exige que o chamado bom sobreviva à falha do outro chamado do mesmo lote. Outro exige duas baixas e uma retratação quando duas lavras da mesma célula chegam juntas. Encaminhei ao agente principal essas expectativas, a distinção entre referência supersedida e legado sem vínculo e o censo dos leitores operacionais. `app/ponto/tests/test_o_outbox_celula.py:163` · `app/ponto/tests/test_o_outbox_celula.py:209`

## 11/12 17:50 · sessao 4b1d1c210852 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · leitura · origem=Code

RESUMO: bloqueia 4 | proximo: conferir e registrar o redesenho no RELATO antes de abrir construtor | onde: app/chamados/reconciliador.py:780

**DECIDIDO PELA LEI L-001 + L-007 + L-099, CLAUDE.md 7b PARADA 3: (C) REDESENHAR | contestavel.** O segundo disparo do 0750 está configurado: `app/chamados/reconciliador.py` nos dois laudos, com **4 → 4**. Cabe ao Code conferir as referências, aplicar a decisão e registrar uma linha no RELATO antes de abrir outro construtor. `x_verif_c48_r.md:1` · `x_verif_c61_r.md:1` · `CLAUDE.md:185` · `CLAUDE.md:193`

A 0951 acertou o ponto de origem: a porta da célula grava a política no `EventoCelula` dentro do mesmo `atomic`. A c61 usa o hash da foto para reencontrar a política, mas perde a referência no passo seguinte. O carimbo da pergunta sai do escopo antes de `_d.fechar()`, o pai agregador volta a varrer o colaborador inteiro e o legado sem JSON roda depois do lote comum. O redesenho faz a **referência persistida da lavra acompanhar cada efeito obrigatório até a baixa**, inclusive nos dois caminhos do pai. É uma mudança na unidade de trabalho do outbox existente, pela origem e pelo escritor único. `x_decisao_0951_r.md:5` · `app/ponto/portas/celula.py:1256` · `app/chamados/reconciliador.py:761` · `app/chamados/reconciliador.py:780` · `app/chamados/reconciliador.py:1654` · `app/chamados/signals.py:438` · `app/docs/LEIS.md:59` · `app/docs/LEIS.md:65` · `app/docs/CORTES.md:502`

**Por que C.** Outra volta sobre a mesma estrutura deixaria a política repartida entre o hash, o lote legado e o escopo do colaborador. Também não identifiquei um pouso independente já certificado. `fc9c0bec1` contém a cascata ainda bloqueada. `1744c02b5` mistura o diagnóstico dessa cascata com a validação de `TipoEscala`, cujo selo usa código explícito e cuja geração `AUTO` ainda consulta o manager padrão. O recorte de **264 OK** é da candidata inteira e não certifica uma extração. Os bloqueios 1–3 seguem com **ESTRUTURA**, na mesma obra, cujo alvo é a cadeia do evento ao gravado da comp. 11. `app/chamados/reconciliador.py:1591` · `app/chamados/reconciliador.py:1654` · `app/chamados/reconciliador.py:1716` · `app/escala/models.py:733` · `app/escala/models.py:768` · `app/ponto/tests/test_folha_online_defasagem.py:130` · `x_verif_c61_r.md:3` · `app/docs/LEIS.md:122` · `app/docs/BACKLOG.md:2589`

| Bloqueio | Classificação na c61 | Depende do `!` C45? |
|---|---|---|
| **1. Suspensão até a baixa** | **Produto, ESTRUTURA.** A política acaba antes do fecho da disputa. A varredura inteira do pai pode estendê-la a um fato independente, e o lote comum pode agir antes de o legado suspenso ser reconhecido. `app/chamados/reconciliador.py:761` · `app/chamados/reconciliador.py:780` · `app/chamados/reconciliador.py:1654` · `app/chamados/signals.py:438` | **Não.** É atribuição da política ao efeito da lavra. `app/chamados/reconciliador.py:1589` · `x_aval_0830.txt:1` |
| **2. Isolamento e rollback** | **Produto, ESTRUTURA, com lacuna de prova.** Histórico de regeneração e retenção de item ainda leem pelo manager padrão. A marcação de cobrança órfã também sai pelo PK sem alias. Há selo de rollback em dois bancos com PKs homônimos. O fluxo completo em dois schemas tenant reais fica **[nao verificado]**. `app/escala/services/regeneracao.py:53` · `app/chamados/reconciliador.py:531` · `app/chamados/reconciliador.py:535` · `app/ponto/portas/celula.py:406` · `app/ponto/management/commands/gerar_celulas.py:256` · `app/ponto/tests/test_folha_online_defasagem.py:677` · `app/config/settings/ci_tenants.py:7` | **Não.** As fugas acima são de roteamento e transação. `app/ponto/management/commands/gerar_celulas.py:256` · `x_aval_0830.txt:1` |
| **3. Propagação de ponta a ponta** | **Produto, ESTRUTURA.** S2 e S143 já relançam em modo estrito. Na Defesa 1, a falha da nota pode reverter só o pai e ser absorvida depois de a disputa fechar. O selo de retry cobre o pai agregador. A baixa indevida da Defesa 1 em ORM fica **[nao verificado]**. `app/chamados/models.py:332` · `app/chamados/veredito_lavrado.py:276` · `app/chamados/signals.py:47` · `app/chamados/signals.py:52` · `app/chamados/signals.py:132` · `app/ponto/tests/test_folha_online_defasagem.py:417` · `app/ponto/tests/test_folha_online_defasagem.py:611` | **Não.** O defeito está na fronteira que absorve a exceção antes da baixa. `app/chamados/signals.py:52` · `app/chamados/reconciliador.py:1700` · `x_aval_0830.txt:1` |
| **4. Certificação** | **Instrumento de prova e aceite da mesma obra.** O anexo registra 264 testes verdes, 17 execuções de mutante com `FAILED` e `mx12` sem aplicação. A causa do `mx12`, a inteira do SHA, os REDs identificados na base, a bateria, o DIFF de impacto, a reversão, os hashes da guardada e o opus/B3 ficam **[nao verificado]**. `x_verif_c61_r.md:12` · `x_recorte_c61.txt:4` · `CLAUDE.md:154` · `app/docs/LEIS.md:154` · `app/docs/CORTES.md:638` | **Não.** Certifica-se o escopo literal do 0830. `x_aval_0830.txt:1` · `CLAUDE.md:170` |

O feriado de hoje ou passado com célula prévia fica com o dono técnico do motor indicado pelo 0830. O estado atual da linha `PAREI C45`, o impacto financeiro e as pendências em produção ficam **[nao verificado]**. A c61 altera o roteamento de consultas de K6/K9 e da escrita individual sob guarda. A preservação de 09/2026 em produção fica **[nao verificado]**. `x_aval_0830.txt:1` · `app/ponto/motor_calculo_v2.py:2732` · `app/folha/export.py:696` · `app/folha/export.py:727` · `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:1151`

### Contrato para o construtor

1. **MENOS.** Reconstruir a partir da c42 `69f2c2380` indicada no 0830. Retirar da proposta de pouso a suspensão por lote legado, a varredura inteira chamada pelo pai sob a política do filho e a seleção da política pelo último JSON que casar. Reaproveitar os selos úteis e os hunks que tenham caminho demonstrado até a baixa. `x_aval_0830.txt:1` · `app/chamados/reconciliador.py:1591` · `app/chamados/reconciliador.py:1654` · `app/chamados/signals.py:438`
2. **MENOS.** Tirar a mudança geral de `TipoEscala.save`, o fallback novo por cache compartilhado entre leitura implícita e explícita e os hunks que alteram o caminho da guardada. Manter o motor fora do diff e usar os juízes e escritores existentes. `app/escala/models.py:795` · `app/ponto/catalogo/ausencias.py:255` · `app/ponto/catalogo/ausencias.py:282` · `app/ponto/services/fechamento.py:1151` · `CLAUDE.md:119` · `CLAUDE.md:170`
3. **MAIS.** Na porta existente, persistir a referência do `EventoCelula` com alias, schema, célula, colaborador, dia e identidade da lavra. Carregar `estrito` e `despachar` separadamente. Sob as travas existentes, vincular cada efeito às origens que o juiz efetivamente usou, incluindo a disputa, a Defesa 1 e o pai agregador. `app/ponto/portas/celula.py:1256` · `app/chamados/reconciliador.py:747` · `app/chamados/reconciliador.py:780` · `app/docs/CORTES.md:502`
4. Fazer a varredura comum encaminhar o trabalho à mesma unidade. O pós-commit só acorda trabalho persistido com a referência original. Reconciliar o legado pelo vínculo demonstrável com a lavra. Se faltar vínculo, deixar a pendência identificada com diagnóstico e sem baixar nem emprestar a política a outro fato. `app/escala/migrations/0048_eventocelula_politica_lavra.py:7` · `app/chamados/reconciliador.py:1654` · `app/chamados/signals.py:446` · `app/docs/LEIS.md:65` · `app/docs/LEIS.md:122`
5. Usar o mesmo alias e schema nas leituras, travas, auditoria, marcação de órfãs e baixa. Sob a trava, reler quem segue pendente. Dar baixa após os efeitos obrigatórios, inclusive fecho e nota dos pais. Em falha, reverter a unidade e registrar origem, erro e tentativa em cada evento atingido, com retry idempotente. `app/chamados/reconciliador.py:531` · `app/ponto/management/commands/gerar_celulas.py:256` · `app/chamados/reconciliador.py:1686` · `app/chamados/reconciliador.py:1716`
6. Em ORM, cobrir evento comum antes e depois do suspenso, limites 1 e 2, relavra posterior do mesmo dia, legado, ambos os tipos de pai e dois consumidores da mesma célula. Conferir uma execução por efeito, baixa só após sucesso, zero pedidos do ato suspenso e despacho normal do fato independente. `app/ponto/tests/test_folha_online_defasagem.py:565` · `app/ponto/tests/test_folha_online_defasagem.py:611` · `app/chamados/reconciliador.py:1689`
7. Cobrir edição mista nos dois sentidos, dentro e entre competências, com nova ata, baixa, zero pedidos e fotos mensal e diária preservadas. No ato só futuro, consumir o pedido real e conferir o gravado pela regra e a idempotência da segunda passada. `app/ponto/tests/test_folha_online_defasagem.py:1307` · `app/ponto/tests/test_folha_online_defasagem.py:1383` · `app/ponto/tests/test_folha_online_defasagem.py:1401` · `app/chamados/reconciliador.py:1836`
8. Usar dois bancos com PKs homônimos e dois schemas tenant reais. Nos POSTs e na regeneração, injetar falha após escrita e conferir rollback de calendário, célula, outbox e trilha, descarte de callback e funcionamento do outro tenant e do ato seguinte. Na fila, injetar abaixo das capturas reais de estado, precedência, rejunção, S2, S143 e dos dois pais, com mais de um evento atingido. `app/ponto/tests/test_folha_online_defasagem.py:677` · `app/config/settings/ci_tenants.py:13` · `app/ponto/tests/test_folha_online_defasagem.py:1533` · `app/chamados/signals.py:47` · `app/chamados/signals.py:132`
9. **Pronto de MÃO ÚNICA.** Na mesma árvore, exigir inteira verde, REDs de negócio na base, mutantes aplicados e mortos nas fronteiras alteradas, bateria L-114, censo e revisão Codex/opus com estado do B3. Resolver a cobertura do `mx12` com âncora e execução demonstradas. Registrar `Transactional Outbox` e zero juízes novos na LEI-AKITA do commit. `CLAUDE.md:22` · `CLAUDE.md:58` · `CLAUDE.md:154` · `app/docs/LEIS.md:154` · `app/docs/CORTES.md:636` · `app/docs/CORTES.md:638` · `app/docs/GLOSSARIO.md:17`
10. Medir o impacto em sombra da comp. 11 nas empresas 2, 3 e 4, por rubrica e dono L-099. Ensaiar reversão que preserve pendências e verificar por leitura os hashes do gravado e do TXT de 09/2026. A bateria dá o veredito de correção. A guardada fica fora de qualquer escrita. `x_decisao_0951_r.md:24` · `app/docs/LEIS.md:122` · `app/docs/LEIS.md:154` · `app/docs/LEIS.md:156` · `app/docs/CORTES.md:663` · `CLAUDE.md:170`

## 11/12 17:46 · sessao ffbd43127ac0 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: vincular a cascata à lavra, fechar o roteamento por alias e recertificar a candidata | onde: app/chamados/reconciliador.py:780

Conferi a árvore Git `1744c02b5` no worktree indicado e o diff acumulado desde `fe593083e`. O recibo fornecido registra **264 testes, OK**. As conclusões sobre o produto abaixo vêm da leitura do código. Efeito financeiro, aliases efetivos do deploy e estado da fila em produção ficam [nao verificado]. `x_recorte_c61.txt:1` · `diff_a_c48_c56.patch:1` · `diff_b_c56_c61.patch:1`

## 1. Os quatro bloqueios e a decisão 0951

| Bloqueio | Veredito |
|---|---|
| **1. Suspensão até a baixa** | **Não curado.** A porta grava a política junto à célula e ao evento. A varredura ordinária procura a lavra pelo hash da foto que leu. Há selo com evento de outro dia e limites 1 e 2. A política, porém, cobre o carimbo da pergunta e termina antes de `_d.fechar()`. A Defesa 1 fecha o pai a partir daí, fora do escopo da lavra. O pai agregador ganhou execução síncrona e retry, mas essa execução varre o colaborador inteiro sob a política do filho. Um fato independente sem política própria pode herdar a suspensão. E o evento legado com `despacho_suspenso=True` e JSON nulo ainda roda depois do lote comum, que pode fechar o mesmo chamado. `app/ponto/portas/celula.py:1256` · `app/chamados/reconciliador.py:761` · `app/chamados/reconciliador.py:780` · `app/chamados/reconciliador.py:1589` · `app/chamados/reconciliador.py:1654` · `app/chamados/reconciliador.py:1962` · `app/chamados/signals.py:438` · `app/escala/migrations/0048_eventocelula_politica_lavra.py:7` · `app/ponto/tests/test_folha_online_defasagem.py:565` |
| **2. Isolamento e rollback** | **Não curado de ponta a ponta.** O alias chega aos receivers do calendário, à coleta e ao `atomic`. O selo injeta falha depois de escrever feriado, célula e evento e confere rollback, descarte do callback e despacho de um ato novo. Ainda há saídas pelo manager padrão. A fila lê o histórico de regeneração por PK, a retenção de item consulta e grava auditoria sem alias, e a regeneração chama `_marcar_cobrancas_orfas` por PK, permitindo uma escrita fora da transação do alias do ato. O rollback completo foi especificado em dois bancos com PKs homônimos. O teste que troca o schema isola apenas a tabela do catálogo. A prova integral entre dois schemas tenant fica [nao verificado]. `app/core/signals.py:20` · `app/core/signals.py:52` · `app/ponto/portas/celula.py:120` · `app/ponto/portas/celula.py:406` · `app/ponto/management/commands/gerar_celulas.py:256` · `app/escala/services/regeneracao.py:53` · `app/chamados/reconciliador.py:531` · `app/chamados/reconciliador.py:535` · `app/ponto/tests/test_folha_online_defasagem.py:225` · `app/ponto/tests/test_folha_online_defasagem.py:677` · `app/config/settings/ci.py:13` |
| **3. Propagação de ponta a ponta** | **Não curado.** S2 e S143 agora relançam sob frota estrita. A c61 preserva o diagnóstico do pai agregador, e o teste exige a mesma origem nos dois eventos pendentes e a baixa no retry. Na Defesa 1, a captura só consulta a frota estrita. Como ela já acabou no fechamento da disputa descrito acima, uma falha na nota pode reverter apenas o pai, deixar a disputa fechada e permitir a baixa. O teste da Defesa 1 confere sucesso e autoria no alias. O teste de falha do pai cobre o agregador por `chamados_orfaos_ids`, com eventos sem política gravada. Baixa indevida nesse cenário em ORM [nao verificado]. `app/chamados/models.py:332` · `app/chamados/veredito_lavrado.py:276` · `app/chamados/signals.py:47` · `app/chamados/signals.py:132` · `app/chamados/reconciliador.py:1221` · `app/chamados/reconciliador.py:1700` · `app/chamados/reconciliador.py:1716` · `app/ponto/tests/test_folha_online_defasagem.py:417` · `app/ponto/tests/test_folha_online_defasagem.py:611` |
| **4. Certificação** | **Não curado.** O recibo dá 264 verdes, 17 execuções de mutante com `FAILED` e um `mx12` sem aplicação. Ficam [nao verificado] a suíte inteira da árvore, os REDs na base identificados por teste, a bateria L-114, o DIFF de impacto da comp. 11 nas empresas 2, 3 e 4, a reversão preservando pendências, os hashes do gravado e do TXT guardados e o opus final com estado do B3. O diff é **MÃO ÚNICA**. A bateria certifica e o DIFF mede impacto. `x_recorte_c61.txt:1` · `x_recorte_c61.txt:4` · `x_recorte_c61.txt:19` · `CLAUDE.md:154` · `app/docs/CORTES.md:636` · `app/docs/CORTES.md:638` · `app/docs/LEIS.md:154` · `app/docs/LEIS.md:156` |

**Pontos restantes da 0951.** O escritor existente vincula alias, schema, colaborador, dia e hash. O JSON contém `estrito` e `despachar`. O pai agregador executa antes da baixa por chamada síncrona, enquanto a decisão pedia que o pós-commit acordasse trabalho persistido com a mesma referência. Há quatro selos de edição mista com asserções de ata, baixa, zero pedidos e foto preservada, com relavra injetada. O caso exclusivamente futuro confere a **emissão** do pedido. O ensaio concorrente trava a Empresa com o recálculo substituído. A concorrência de dois consumidores da mesma célula, a execução financeira do pedido exclusivamente futuro e o registro da decisão no RELATO ficam [nao verificado]. `x_decisao_0951_r.md:20` · `x_decisao_0951_r.md:22` · `app/ponto/portas/celula.py:1261` · `app/chamados/signals.py:442` · `app/ponto/tests/test_folha_online_defasagem.py:909` · `app/ponto/tests/test_folha_online_defasagem.py:1307` · `app/ponto/tests/test_folha_online_defasagem.py:1378` · `app/ponto/tests/test_folha_online_defasagem.py:1401` · `app/docs/LEIS.md:59` · `app/docs/LEIS.md:65` · `app/docs/LEIS.md:122`

## 2. Capturas e defaults no diff

- **Duas linhas novas de `except` em produção.** `executar_sob_cerca` trocou a captura ampla por `EscritaEmCompetenciaEntregue` e devolve o veto de negócio. `TipoEscala` agrega `ValidationError` por campo para o `full_clean()`. As duas capturas têm resultado explícito de domínio. `app/chamados/services/fio.py:1770` · `app/escala/models.py:801` · `app/escala/models.py:824`
- **Há um caminho novo que reaproveita o fallback em leitura explícita.** Em cache frio, `vigente(using='default')` propaga erro de consulta. Uma chamada implícita pode capturar o erro e guardar `CATALOGO` por 60 segundos na mesma chave. A chamada explícita seguinte então recebe o catálogo congelado. Uma tabela vazia também produz `CATALOGO`. O espelho chama primeiro os efeitos de ausência, que consultam o catálogo sem alias explícito. `app/ponto/catalogo/ausencias.py:253` · `app/ponto/catalogo/ausencias.py:259` · `app/ponto/catalogo/ausencias.py:282` · `app/ponto/services/efeito_ausencia.py:38` · `app/ponto/services/espelho.py:1107`
- **A resolução da política tem uma saída sem escopo próprio.** Se o hash não encontra política pendente, `_mensal_da_lavra` devolve `nullcontext()`. Isso conserva o escopo externo quando existe e deixa o comportamento ordinário quando não existe. A Defesa 1, S144 e o callback de beco conservam capturas alcançáveis. `app/chamados/reconciliador.py:1589` · `app/chamados/signals.py:52` · `app/chamados/signals.py:193` · `app/chamados/signals.py:285`

## 3. Motor, exportada, guarda e juízes

| Sítio | Alcance |
|---|---|
| **`motor_calculo_v2.py`** | **Sem hunk.** O aval 0830 retira a cura do feriado com célula prévia do escopo. Há efeito indireto possível porque o motor lê o serviço alterado de crédito parcial. O teto com ponta ainda chama esse serviço sem alias e cai em `default`. `x_aval_0830.txt:1` · `app/ponto/motor_calculo_v2.py:1372` · `app/ponto/motor_calculo_v2.py:2732` · `app/ponto/services/credito_parcial.py:67` |
| **Competência exportada** | **Sim, toca a execução das consultas.** K6 e K9 passam a rotear exportação, vigência e holerite por alias. Os predicados continuam sendo TXT vigente e, no K9, também holerite publicado. O TXT continua lendo `FechamentoMensal`. `app/folha/export.py:696` · `app/folha/export.py:727` · `app/folha/export.py:812` · `app/folha/models.py:209` |
| **`GUARDA_COMPETENCIA`** | **Sim, toca a execução da guarda.** A tabela continua com 09/2026. A escrita individual agora usa o alias nas consultas e travas. A preparação em lote e a leitura do gravado guardado ainda consultam o padrão. Preservação por hash em produção [nao verificado]. `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:816` · `app/ponto/services/fechamento.py:825` · `app/ponto/services/fechamento.py:831` · `app/ponto/services/fechamento.py:1151` |
| **`core/juizes.py`** | **Zero juízes novos.** O diff usa os K6 e K9 registrados. A identificação da lavra seleciona a política do fato já julgado. `app/core/juizes.py:351` · `app/core/juizes.py:361` · `app/chamados/reconciliador.py:1589` |

## 4. Leitores e exceções novas

| Fronteira | Leitores e efeito |
|---|---|
| **`TipoEscala.save`** | Wizard, limbo de folgas, admin, cópia, derivação e reclassificação chegam pela porta de cadastro. Em `default`, a unicidade segue pelo `super()` com `full_clean()`. Os dois perfis versionados de produção declaram apenas `default`. A mudança observável em outro alias é a validação do PK e do código explícitos no banco da gravação. O RED também recusa duplicata local. A geração `AUTO` ainda lê raízes, irmãos e colisões pelo manager padrão, antes de resolver o alias. Efeito no deploy [nao verificado]. `app/escala/services/cadastro_tipo.py:134` · `app/escala/services/cadastro_tipo.py:309` · `app/escala/services/cadastro_tipo.py:411` · `app/escala/services/cadastro_tipo.py:425` · `app/escala/services/cadastro_tipo.py:472` · `app/chamados/services/limbo_folgas.py:93` · `app/escala/models.py:733` · `app/escala/models.py:768` · `app/escala/models.py:795` · `app/escala/models.py:811` · `app/config/settings/saas.py:83` · `app/config/settings/prod.py:9` · `app/ponto/tests/test_folha_online_defasagem.py:130` |
| **Fila, estado e disputa** | Cron/comando leem contagens e pendências. Fábrica e ponta pequena leem o lote. A batida chama a varredura e conserva a captura externa. Transição humana e reconciliação passam pelo escritor de estado, que aciona S143 e S2. Beco e retomada podem lançar `RuntimeError` por troca de conexão ou schema antes das respectivas capturas. Há selos de sucesso no alias. Injeção dessa troca nos dois callbacks e de falha abaixo de S2/S143 na fila [nao verificado]. `app/config/crons.py:394` · `app/chamados/management/commands/consumir_eventos_celula.py:68` · `app/chamados/reconciliador.py:1698` · `app/ponto/signals.py:245` · `app/chamados/models.py:486` · `app/chamados/models.py:694` · `app/chamados/signals.py:156` · `app/chamados/signals.py:282` · `app/ponto/tests/test_folha_online_defasagem.py:325` · `app/ponto/tests/test_folha_online_defasagem.py:352` · `app/ponto/tests/test_folha_online_defasagem.py:371` · `app/ponto/tests/test_folha_online_defasagem.py:467` |
| **Calendário, cartório e auditoria** | POSTs de feriado, importador nacional, signals de escala e comando de geração alcançam a regeneração. Signals de batida, ausência e justificativa agora podem propagar erro de cartório sob frota estrita. Exportação, HE e vínculo também chamam a auditoria pela rota ordinária. Há injeções na trilha, no estado e na precedência do calendário. Injeção do erro novo de cartório em cada um dos três signals [nao verificado]. `app/core/views_config.py:88` · `app/core/views_config.py:146` · `app/escala/signals.py:73` · `app/ponto/management/commands/gerar_celulas.py:327` · `app/ponto/signals.py:105` · `app/ponto/signals.py:167` · `app/ponto/signals.py:179` · `app/ponto/signals.py:197` · `app/folha/views.py:258` · `app/ponto/portas/he.py:449` · `app/colaboradores/services/vinculo.py:374` · `app/ponto/tests/test_folha_online_defasagem.py:1533` |
| **Folha, espelho, ausências e cerca** | Mensal, espelho, teto, calculador, aviso de batida e rescisão passam a poder receber falha de consulta do catálogo em cache frio, inclusive em `default`. A cerca usa o juiz de competência, cujo ramo de PK com alias explícito agora pode lançar `Empresa.DoesNotExist`, onde o carregador anterior usava o corte 21 para PK ausente. Os selos examinados cobrem valores, cache, alias e veto com empresa existente. Injeção dessas duas falhas nos leitores [nao verificado]. `app/ponto/catalogo/ausencias.py:255` · `app/ponto/services/fechamento.py:1306` · `app/ponto/services/espelho.py:1108` · `app/ponto/motor_calculo_v2.py:1372` · `app/ponto/calculador/alimentacao.py:595` · `app/ponto/services/aviso_da_batida.py:88` · `app/folha/services/rescisao.py:105` · `app/chamados/services/fio.py:1744` · `app/chamados/services/vigia_fio.py:860` · `app/ponto/janelas.py:48` · `app/ponto/tests/test_folha_online_defasagem.py:147` · `app/ponto/tests/test_folha_online_defasagem.py:487` |

## 5. `mx12`

**Causa [nao verificado].** O recibo só diz `nao aplicou`. A definição e a âncora do mutante não estão no material recebido nem foram localizadas na cópia. Sem esse trecho, não dá para classificar o `mx12` como obsoleto ou dizer qual cura ficou sem seu mutante. O primeiro candidato abaixo cobre uma lacuna verificável da c61. `x_recorte_c61.txt:4` · `app/chamados/veredito_lavrado.py:277` · `app/ponto/tests/test_folha_online_defasagem.py:363`

## 6. Mensagem proposta para o pouso após as curas [nao verificado]

O padrão descreve a gravação atômica da política no outbox existente e sua leitura pelo consumidor. A linha vai no corpo do commit. `CLAUDE.md:58` · `app/docs/GLOSSARIO.md:17` · `app/docs/PLANO-PADROES.md:10` · `app/docs/CORTES.md:502` · `app/ponto/portas/celula.py:1256`

```text
Vincula a política de despacho à lavra até a baixa do evento

LEI-AKITA: origem=app/ponto/portas/celula.py:1256, testemunha=app/chamados/reconciliador.py:1589, RED=app/ponto/tests/test_folha_online_defasagem.py:565 e app/ponto/tests/test_folha_online_defasagem.py:611, quem-mais-le=app/chamados/signals.py:413 e app/chamados/services/fabrica_da_celula.py:288 e app/ponto/services/ponta_pequena.py:110, juizes novos=0, padrao=Transactional Outbox
```

## 7. Cinco mutantes candidatos a sobreviver

Sobrevivência no recorte exato [nao verificado]. Cada linha indica a condição que os selos localizados deixam sem exercício.

| Sítio | De → para | Lacuna |
|---|---|---|
| `app/chamados/veredito_lavrado.py:277` | `if estrito:` → `if False:` | Substituto proposto. Injetar erro no juiz real durante S2 sob política estrita e exigir rollback, tentativa nos dois eventos e retry. O selo atual injeta um retorno normal. `app/ponto/tests/test_folha_online_defasagem.py:363` |
| `app/chamados/signals.py:132` | `if frota_mensal_estrita(...):` → `if False:` | O selo S143 confere fechamento e autoria no alias. Falta o erro abaixo do resolver durante consumo estrito. `app/ponto/tests/test_folha_online_defasagem.py:325` |
| `app/chamados/reconciliador.py:1591` | `politica_lavra__lavra=identidade_da_lavra(celula)` → `politica_lavra__isnull=False` | O caso de outro dia grava uma única política para a célula. Falta confrontar uma foto nova ordinária com a política suspensa de uma foto anterior ainda pendente. `app/ponto/tests/test_folha_online_defasagem.py:587` |
| `app/chamados/reconciliador.py:1689` | `eventos.filter(processado_em__isnull=True, pk__in=...)` → `eventos.filter(pk__in=...)` | O segundo consumidor que leu antes da trava reaplica os efeitos. O retry da célula é sequencial e o teste concorrente trava a Empresa no pedido mensal. `app/ponto/tests/test_folha_online_defasagem.py:668` · `app/ponto/tests/test_folha_online_defasagem.py:859` |
| `app/ponto/catalogo/ausencias.py:255` | `if using is not None:` → `if False:` | Uma falha de leitura explícita voltaria a virar catálogo congelado. Os selos do catálogo conferem valores e chaves do cache com consultas bem-sucedidas. `app/ponto/tests/test_folha_online_defasagem.py:147` · `app/ponto/tests/test_folha_online_defasagem.py:225` |

## 11/12 17:46 · sessao 762ab7097c58 · - · - · origem=Ronald (tmux)

**A política chega ao fechamento direto, mas se perde no fechamento do pai pela Defesa 1.** O carimbo da pergunta abre `_mensal_da_lavra`, e o reconciliador fecha a disputa depois que esse escopo termina. Em ensaio em memória com o reconciliador e o receiver reais, dublês de ORM e `RuntimeError` injetado no fechamento do pai, o carimbo entrou em modo estrito, o pai entrou fora dele, o receiver absorveu o erro e o reconciliador devolveu `1`. O consumidor pode então dar baixa. Persistência efetiva no ORM [nao verificado]. O RED atual do pai cobre a cascata de `chamados_orfaos_ids`, com dois eventos sem política, e não essa entrada pela disputa. `app/chamados/reconciliador.py:757` · `app/chamados/reconciliador.py:780` · `app/chamados/signals.py:47` · `app/chamados/signals.py:52` · `app/chamados/reconciliador.py:1695` · `app/ponto/tests/test_folha_online_defasagem.py:611`

**A janela antiga continua aberta para pendência legada.** A migração mantém `politica_lavra=NULL` no acervo. O evento comum passa antes do lote suspenso legado, pode varrer o chamado de outro dia e não encontra política pelo hash. O RED de limites 1 e 2 grava a política pelo escritor novo. Presença de pendências legadas em produção [nao verificado]. `app/escala/migrations/0048_eventocelula_politica_lavra.py:7` · `app/chamados/reconciliador.py:1202` · `app/chamados/reconciliador.py:1589` · `app/chamados/reconciliador.py:1654` · `app/ponto/tests/test_folha_online_defasagem.py:574` · `app/ponto/tests/test_folha_online_defasagem.py:590`

**Isolamento incompleto.** A trilha de retenção da fila consulta e grava via manager padrão. A leitura das janelas de regeneração também desce ao manager padrão. Na reabertura de cadastro morto, o `.iterator()` roda antes do `.using()` externo. No caminho do pai que reata pergunta órfã, histórico, usuário e cerca também perdem o alias. `app/chamados/reconciliador.py:531` · `app/chamados/reconciliador.py:535` · `app/chamados/reconciliador.py:1874` · `app/chamados/reconciliador.py:1993` · `app/escala/services/regeneracao.py:53` · `app/chamados/reconciliador.py:1638` · `app/chamados/reconciliador.py:1760` · `app/chamados/reconciliador.py:2165` · `app/chamados/reconciliador.py:2230`

**Fallback confirmado em memória.** Após `vigente()` capturar `RuntimeError` e guardar o catálogo congelado, `vigente(using='default')` devolveu o mesmo valor sem nova leitura. Com cache frio, a chamada explícita propagou o erro. A cobertura existente demonstra partição por alias e schema. Cobertura da transição fallback para leitura explícita no mesmo alias [nao verificado]. `app/ponto/catalogo/ausencias.py:255` · `app/ponto/catalogo/ausencias.py:282` · `app/ponto/tests/test_folha_online_defasagem.py:225`

Mutantes candidatos, com sobrevivência no recorte exato [nao verificado].

- `app/chamados/reconciliador.py:1591` `politica_lavra__lavra=identidade_da_lavra(celula)` → `politica_lavra__isnull=False`. Política antiga pode ganhar após relavra independente na mesma célula. `app/ponto/tests/test_folha_online_defasagem.py:574`
- `app/chamados/reconciliador.py:1596` checagem `(alias, schema)` → `if False:`. Aceita política com identidade transplantada. `app/ponto/tests/test_folha_online_defasagem.py:590`
- `app/chamados/reconciliador.py:1691` `{e.pk for e in ativos}` → `{e.pk for e in eventos_de_celula}`. Uma segunda execução já enfileirada pode repetir etapas depois de aguardar a trava. O retry do pai é serial. `app/ponto/tests/test_folha_online_defasagem.py:656`
- `app/chamados/signals.py:156` checagem de conexão e schema → `if False:`. O teste de retomada separa aliases e mantém o schema durante o callback. `app/ponto/tests/test_folha_online_defasagem.py:467`
- `app/chamados/reconciliador.py:2021` `if not any(...)` → `if True:`. Pode acrescentar origem intermediária na propagação por gerações. O RED exercita um pai. `app/ponto/tests/test_folha_online_defasagem.py:621` · `app/ponto/tests/test_folha_online_defasagem.py:650`

## 11/12 17:44 · sessao cdd1ba6f65ca · - · - · origem=Ronald (tmux)

- `mx12` ficou **[nao verificado]**. O recibo informa apenas “nao aplicou”, e a definição do mutante está ausente na cópia e nos anexos. Como substituto para uma lacuna comprovável, trocar `if estrito:` por `if False:` na captura de `lavrar` e injetar erro no juiz durante S2 estrita. O teste existente injeta um resultado normal, exercitando alias e trilha. `x_recorte_c61.txt:4` · `app/chamados/veredito_lavrado.py:277` · `app/ponto/tests/test_folha_online_defasagem.py:352`
- O fecho da disputa ocorre depois que termina o escopo da lavra da pergunta. A Defesa 1 só propaga falha se a frota estiver estrita, enquanto o lote com política gravada entra sem a suspensão legada. A falha desse pai pode ser absorvida antes da baixa. O teste c61 do pai cobre o agregador ligado ao filho e o da Defesa 1 cobre sucesso no alias. `app/chamados/reconciliador.py:761` · `app/chamados/reconciliador.py:780` · `app/chamados/reconciliador.py:1654` · `app/chamados/reconciliador.py:1703` · `app/chamados/signals.py:52` · `app/ponto/tests/test_folha_online_defasagem.py:417` · `app/ponto/tests/test_folha_online_defasagem.py:611`
- O pai agregador ainda varre toda a frota dentro do contexto do filho. A ausência de política na célula independente devolve `nullcontext()` e conserva o contexto do filho. O teste de outro dia cria só um chamado no alias em que consome. `app/chamados/signals.py:438` · `app/chamados/signals.py:442` · `app/chamados/reconciliador.py:1594` · `app/chamados/reconciliador.py:1962` · `app/chamados/reconciliador.py:1971` · `app/ponto/tests/test_folha_online_defasagem.py:565`
- Mutantes candidatos, com sobrevivência no recorte **[nao verificado]**. Além de S2, remover `processado_em__isnull=True` da releitura concorrente, comparar só schema na política, retirar o instante do hash e trocar `if using is not None:` por `if False:` na leitura do catálogo. Os testes atuais exercitam retry sequencial, concorrência da trava de Empresa e catálogo que responde normalmente. `app/chamados/reconciliador.py:1689` · `app/chamados/reconciliador.py:1596` · `app/ponto/portas/celula.py:1289` · `app/ponto/catalogo/ausencias.py:255` · `app/ponto/tests/test_folha_online_defasagem.py:225` · `app/ponto/tests/test_folha_online_defasagem.py:668` · `app/ponto/tests/test_folha_online_defasagem.py:859`
- O recorte verde e os mutantes com saída não zero estão no recibo. O teste de rollback prova a forma do ensaio entre dois bancos com PK repetido. A troca de schema cobre somente a tabela de catálogo, e a concorrência injeta no mensal com um pedido sem célula. Inteira, REDs evidenciados, bateria L-114, DIFF de impacto, reversão, hashes guardados e opus/B3 continuam **[nao verificado]**. `x_recorte_c61.txt:1` · `app/ponto/tests/test_folha_online_defasagem.py:225` · `app/ponto/tests/test_folha_online_defasagem.py:677` · `app/ponto/tests/test_folha_online_defasagem.py:859` · `CLAUDE.md:154` · `app/docs/LEIS.md:154` · `x_decisao_0951_r.md:34`

## 11/12 17:44 · sessao d60a482cca2c · - · - · origem=Ronald (tmux)

**Isolamento ainda bloqueia.** O alias chega aos sinais do calendário, à coleta e à transação da frota. O RED injeta falha depois de gravar feriado, célula e evento, verifica rollback, descarte dos callbacks e novo ato independente nos dois bancos. Esse ensaio usa dois aliases PostgreSQL. O segundo schema real é exercitado separadamente, com a tabela de catálogo. A repetição do rollback integral entre dois schemas tenants fica [nao verificado]. `app/core/signals.py:20` · `app/core/signals.py:52` · `app/ponto/portas/celula.py:120` · `app/ponto/tests/test_folha_online_defasagem.py:677` · `app/ponto/tests/test_folha_online_defasagem.py:703` · `app/ponto/tests/test_folha_online_defasagem.py:725` · `app/ponto/tests/test_folha_online_defasagem.py:225` · `app/config/settings/ci_tenants.py:7` · `app/config/settings/ci.py:19`

- Três perdas de alias concretas continuam no código. A fila consulta o histórico de regeneração por PK usando os gerentes padrão, o espelho carrega células, escalas e folgas sem alias, e o teto do motor e do calculador lê crédito com ponta pelo `DEFAULT_DB_ALIAS`. O teste de parcial com ponta injeta o resultado do helper com `using` explícito e só confere minutos abonados no espelho. O RED de mensal e DiaPago usa ausência sem horário. `app/chamados/reconciliador.py:1916` · `app/chamados/reconciliador.py:1993` · `app/escala/services/regeneracao.py:53` · `app/escala/services/regeneracao.py:58` · `app/ponto/services/espelho.py:1084` · `app/ponto/services/espelho.py:1090` · `app/ponto/services/espelho.py:1104` · `app/ponto/services/credito_parcial.py:67` · `app/ponto/motor_calculo_v2.py:1372` · `app/ponto/calculador/alimentacao.py:595` · `app/ponto/tests/test_folha_online_defasagem.py:183` · `app/ponto/tests/test_folha_online_defasagem.py:193`
- O cadastro de `GUARDA_COMPETENCIA` está intacto, e o diff muda o roteamento de consultas e travas do ramo de escrita. Na leitura guardada, `recalcular_fechamento_mes(using=...)` carrega o universo no alias solicitado, mas consulta a exportação e `FechamentoMensal` via default. A preparação da guarda em lote na escrita também usa o default. `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:768` · `app/ponto/services/fechamento.py:816` · `app/ponto/services/fechamento.py:825` · `app/ponto/services/fechamento.py:831` · `app/ponto/services/fechamento.py:1151`
- `TipoEscala.save` chama a validação de unicidade antiga no `default`. Nos perfis de produção versionados esse é o único alias. A geração automática começa antes da seleção do alias e ainda lê raízes, irmãos e colisões com o gerente padrão. O RED cobre PK e código explícitos repetidos entre os aliases e recusa da duplicata local. Configuração e ocorrências efetivas em produção [nao verificado]. Chamadores diretos vivem em `cadastro_tipo.py` para reclassificação, wizard, admin, cópia e derivados. Limbo delega pelo wizard de cadastro. `app/escala/models.py:731` · `app/escala/models.py:748` · `app/escala/models.py:761` · `app/escala/models.py:795` · `app/escala/models.py:811` · `app/config/settings/saas.py:83` · `app/config/settings/prod.py:9` · `app/ponto/tests/test_folha_online_defasagem.py:130` · `app/escala/services/cadastro_tipo.py:134` · `app/escala/services/cadastro_tipo.py:309` · `app/escala/services/cadastro_tipo.py:411` · `app/escala/services/cadastro_tipo.py:425` · `app/escala/services/cadastro_tipo.py:472` · `app/chamados/services/limbo_folgas.py:93`

O catálogo com `using` explícito, inclusive `default`, passa a propagar leitura mal sucedida em cache frio. Leitores incluem mensal, espelho, aviso de batida, rescisão, teto do motor e calculador. O mesmo cache aceita antes um `CATALOGO` obtido de erro pela rota implícita, e uma chamada estrita subsequente devolve esse cache. O espelho começa pelos efeitos de ausência, cujo primeiro acesso a `parciais_vigentes()` é implícito. Injeção de erro da consulta de catálogo nesses leitores [nao verificado]. `app/ponto/catalogo/ausencias.py:255` · `app/ponto/catalogo/ausencias.py:282` · `app/ponto/turnos.py:2629` · `app/ponto/services/fechamento.py:907` · `app/ponto/services/efeito_ausencia.py:38` · `app/ponto/services/espelho.py:1107` · `app/ponto/services/aviso_da_batida.py:88` · `app/folha/services/rescisao.py:105` · `app/ponto/motor_calculo_v2.py:1372` · `app/ponto/calculador/alimentacao.py:595`

Mutante candidato sobrevivente `empresa_carregada, antes_de=..., **escopo_ato` → `empresa_carregada, antes_de=...` no registro da trava da guarda. A fixture de dois aliases que mede a trava escolhe novembro e substitui o próprio `recalcular_fechamento_mes`. A guarda versionada contém setembro. Sobrevivência no recorte [nao verificado]. `app/ponto/services/fechamento.py:1161` · `app/ponto/tests/test_folha_online_defasagem.py:873` · `app/ponto/tests/test_folha_online_defasagem.py:909` · `app/ponto/services/fechamento.py:39`

## 11/12 17:42 · sessao c196c0629eac · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: identificar as colunas da sonda e conferir os TXT exportados de 10 e 11 | onde: app/folha/models.py:86
APLICACAO-ATIVA-EM-EMPRESA-SEM-CCT	[nao verificado]	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	OBRA	ID pelo nome exibido e pela grade (app/docs/GRADE-MESTRA.md:423). A saída fornecida traz `aplicacoes_ativas_hoje 0 0 0` nos dois meses. Significado das três colunas e impacto nos TXT já exportados [nao verificado]. Na cópia, a régua só consulta aplicações para empresas em regime `cct` (app/core/regua_cct.py:363). Aplica-se o “senão” do corte fornecido.

## 11/12 17:42 · sessao 725fc74e256d · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

Entreguei a c15 no recorte D2. O dublê do Fio retorna `0`, e a validação da âncora planta primeiro as perguntas prontas de ID menor. O novo selo exige que a saída permaneça na janela S148 e que a validação da âncora seja devolvida. [Fio](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/tests/test_fio_le_o_juiz.py:251) · [Validação](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/services/validacao.py:888) · [Selo S148](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/tests/test_a27_recusa_com_dono.py:327)

Passaram **90 testes sem banco**. Na sonda em memória, a c15 preservou a saída e devolveu a âncora. A c14 e o mutante de ordem deixaram a entrada na janela. O `r.md` registra os mutantes aplicáveis, o comando do recorte e a mensagem de commit. Os selos Django, a suíte inteira e o Opus final ficam [nao verificado]. [r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md) [nao verificado]

## 11/12 17:41 · sessao 80d9e568eb56 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: registrar OBRA no corte (2) | onde: app/docs/BACKLOG.md:1834
TOLERANCIA-SEM-LEITOR	216	218	293	1306	nao-medido	OBRA	Saída raspada:3–5 registra 661 dias em 10 e 645 em 11. Os 293 colabs distintos excedem o corte de x_aval.txt:2. O delta da 8069 é em minutos de cenário. Dinheiro já exportado e comentário da primeira linha do script [nao verificado].

## 11/12 17:38 · sessao 2629b99578b4 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado 2 | proximo: devolver ao chat o estado da mae e o saldo zero dos 14 sitios da C1 | onde: app/docs/BACKLOG.md:1913

### 1. CONFERE

1. **Estado da mãe.** O aval 1735 diz “volta a GRADE como VIVA (POUSADA PARCIAL 1bed50241)”. O BACKLOG vivo ainda diz “SAIU DA GRADE 11/12 16:56 (CONCILIA-FECHA-1112-1700: POUSADA -> 1bed50241)”. O laudo anterior já apontava essa diferença entre o estado registrado e a ordem de retorno. `x_aval_1735.txt:1` · `x_backlog_1913_1916.md:2` · `x_confere_divida49_r.md:5`
2. **Saldo da C1.** O aval diz que a C1 “segue ABERTA com o despacho que ja tem, agora como fatia da mae”. O BACKLOG diz “curar os 14 sitios da C.1” e “ABERTA 06/12 19:0x: corte gravado; DESPACHO Codex construtor c1_14”. O estado administrativo coincide. A divergência é o saldo do despacho: **os 14 sítios originais já saíram da dívida `J` em `1bed50241`**, e nenhum integra os 49 atuais. `x_aval_1735.txt:1` · `x_backlog_1913_1916.md:3` · `x_c1_14_q.md:7–15` · `app/ponto/tests/test_contract_no_batida_date.py:427–446`

**Demais pontos, sem divergência.** O 1735 preserva o despacho já aberto, cujo corte já vincula a C1 à mãe. A vedação ao motor segue no despacho da C1, enquanto a mãe recebe os 14 do motor em fatia própria, depois do comboio. A meta de dívida zero e 20/20 coincide com a célula da matriz e com a L-100. Na candidata, o placar calculado é **19/20**, com `turno/marcos × um juiz por pergunta` como única célula vermelha. `x_aval_1735.txt:1` · `x_backlog_1913_1916.md:3` · `app/docs/CORTES.json:2529–2534` · `x_LEIS_vivo.md:128` · `x_LEIS_vivo.md:149` · `app/core/contratos_estruturais.py:225–231` · `app/core/contratos_estruturais.py:1043–1069`

### 2. C1

**Nenhum dos 49 é da C1.** Comparei a catraca do primeiro pai de `1bed50241` com a do merge e conferi os consumidores no código. As sete perguntas do despacho têm os seguintes endereços de origem e de chegada. `x_c1_14_q.md:7–15` · `app/docs/CORTES.json:2529–2534` · `app/ponto/tests/test_contract_no_batida_date.py:110–130` · `app/ponto/tests/test_contract_no_batida_date.py:427–446`

| Pergunta | Sítios originais da C1 | Código no pouso e na candidata | [nao verificado]
|---|---|---|
| 1. Tentativa sem PK ou turno aberto | `app/api/views.py:591`, `:629` · `app/api/views_core.py:575`, `:618` · `app/ponto/registro_batida.py:58` · `app/ponto/services/triagem_batida.py:402`, `:669` | `app/api/views.py:590`, `:628` · `app/api/views_core.py:574`, `:617` · `app/ponto/registro_batida.py:58` · `app/ponto/services/triagem_batida.py:408`, `:653` |
| 2. Plantio sem âncora forte | `app/chamados/services/passivo_validado.py:119` | `app/chamados/services/passivo_validado.py:105–110`, `:372–377` · `app/chamados/services/materializacao.py:666–669` |
| 3. Jornada observada sem a régua em teste | `app/escala/regua_defesa.py:157` | `app/escala/regua_defesa.py:149–155` |
| 4. Presença apurável na competência | `app/escala/services/furos_diarios.py:267`, `:268` | `app/escala/services/furos_diarios.py:263–267` |
| 5. Abertura do intermitente sem âncora | `app/escala/utils.py:1649` | `app/escala/utils.py:1655–1675`, `:1691–1698`, `:1728` |
| 6. Texto legado na retratação | `app/ponto/management/commands/reconciliar_fantasmas.py:66` | `app/ponto/management/commands/reconciliar_fantasmas.py:167–175` |
| 7. Prazo de “parou no meio” | `app/ponto/services/dias_em_aberto.py:123` | `app/ponto/services/dias_em_aberto.py:115–130` |

Os números **1 e 2** parecem coincidir com a C1 porque `agora_local.date()` passou a ocupar o ordinal 1 nas duas APIs após a retirada da consulta civil do furo. As ocorrências remanescentes preenchem o **contexto provisório** da saída. A consulta do furo já passa pelo juiz. No PWA, o `agora_local.date()` remanescente exibe o aviso de férias e é `E`. O parser textual de `pendentes` também ficou como `E`, para leitura na worklist. `app/api/views.py:628–632` · `app/api/views_core.py:617–621` · `app/ponto/services/triagem_batida.py:653–654`, `:758–762` · `app/ponto/tests/test_contract_no_batida_date.py:151`, `:157`, `:309`, `:385`

**O diff foi preservado.** `git log --all` encontrou `4def495de`, filho direto de `5aae4ee0c`, alcançável pela ref `refs/pista/552e2b96fae8c7894f9bc88e10c6a6ff9e22cdf5`. O registro de colheita associa esse commit ao `c1_14` de 06/12. Reexecutei a catraca nas duas árvores e confirmei **87 → 73 chaves `J`** naquele commit. O merge `1bed50241` já contém a baixa dos 14, com as revisões posteriores. `app/docs/RELATO.md:725`, `:1232`, `:1290` · `app/ponto/tests/test_contract_no_batida_date.py:427–446`

### 3. MOTOR-14

**Confirmados os 14 números 25–38**, todos `J` em `app/ponto/motor_calculo_v2.py`. São 3 em `_periodos_pelo_marco`, 1 na atribuição do dia do par, 2 nas consultas de previsto e intervalo, 6 na pontualidade e 2 em `calcular_mes`. `app/ponto/tests/test_contract_no_batida_date.py:330–346`

### 4. RESTO

Executei em memória `_registro()`, `_sitios()` e `_diferencas()` da catraca sobre os blobs de `f02977b26` e `93f1df479`. Cada hash deu **189 ocorrências AST, 189 registros, zero novos, zero obsoletos e as mesmas 49 chaves `J`**, nas mesmas linhas. O diff `f02977b26..7f73a7391` em `app/` e `bin/` saiu vazio. Portanto, **a SAIDA-NOTURNA quita 0 dos 35 sítios fora do motor**. `app/ponto/tests/test_contract_no_batida_date.py:110–130`, `:427–446`, `:453–473` · `x_saida_diffstat.txt:1–13`

Os exemplos do aval permanecem `J`: **4** em `chamados/juizes.py`, **8–10** em `limbo_folgas.py` e **11** em `materializacao.py`. O nº 11 continua no ramo de plantio **sem pergunta**. A C1 tratou do lote **com pergunta validada**, que verifica a âncora antes de agrupar a competência. Assim, o nº 11 fica com **RESTO**. O nº 13 também fica com **RESTO**: ele põe uma marca que sobrou na linha da data civil, enquanto a C1 tratou da abertura intermitente. **Nenhum sítio tem dois donos.** `app/ponto/tests/test_contract_no_batida_date.py:164`, `:183–193`, `:257` · `app/chamados/services/materializacao.py:453–461` · `app/chamados/services/passivo_validado.py:371–378` · `app/escala/utils.py:1691–1698`, `:1959–1966`

### 5. Tabela final

Numeração do laudo anterior, com as linhas confirmadas em `93f1df479`. `x_confere_divida49_r.md:17–67` · `app/ponto/tests/test_contract_no_batida_date.py:110–130`, `:445–446`

| Nº | Arquivo:linha | Dono |
|---:|---|---|
| 1 | `app/api/views.py:631` | RESTO |
| 2 | `app/api/views_core.py:620` | RESTO |
| 3 | `app/chamados/juizes.py:174` | RESTO |
| 4 | `app/chamados/juizes.py:283` | RESTO |
| 5 | `app/chamados/services/desvio_escala.py:65` | RESTO |
| 6 | `app/chamados/services/disputa_emissao.py:730` | RESTO |
| 7 | `app/chamados/services/disputa_emissao.py:731` | RESTO |
| 8 | `app/chamados/services/limbo_folgas.py:36` | RESTO |
| 9 | `app/chamados/services/limbo_folgas.py:158` · `timestamp__date__gte=ini` | RESTO |
| 10 | `app/chamados/services/limbo_folgas.py:158` · `timestamp__date__lte=data` | RESTO |
| 11 | `app/chamados/services/materializacao.py:454` | RESTO |
| 12 | `app/escala/utils.py:188` | RESTO |
| 13 | `app/escala/utils.py:1965` | RESTO |
| 14 | `app/folha/export.py:518` | RESTO |
| 15 | `app/ponto/calculador/nucleo.py:141` | RESTO |
| 16 | `app/ponto/calculador/nucleo.py:241` | RESTO |
| 17 | `app/ponto/janelas.py:96` | RESTO |
| 18 | `app/ponto/management/commands/detectar_par_relampago.py:181` | RESTO |
| 19 | `app/ponto/management/commands/diff_calculador.py:244` | RESTO |
| 20 | `app/ponto/management/commands/e6_piso_autopsia.py:91` | RESTO |
| 21 | `app/ponto/management/commands/emitir_furo_retroativo.py:71` | RESTO |
| 22 | `app/ponto/management/commands/marcar_abandono_provisorio.py:56` | RESTO |
| 23 | `app/ponto/management/commands/reconciliar_grade.py:90` | RESTO |
| 24 | `app/ponto/management/commands/supra_juiz.py:121` | RESTO |
| 25 | `app/ponto/motor_calculo_v2.py:626` | MOTOR-14 |
| 26 | `app/ponto/motor_calculo_v2.py:734` | MOTOR-14 |
| 27 | `app/ponto/motor_calculo_v2.py:735` | MOTOR-14 |
| 28 | `app/ponto/motor_calculo_v2.py:1054` | MOTOR-14 |
| 29 | `app/ponto/motor_calculo_v2.py:1399` | MOTOR-14 |
| 30 | `app/ponto/motor_calculo_v2.py:1485` | MOTOR-14 |
| 31 | `app/ponto/motor_calculo_v2.py:2306` | MOTOR-14 |
| 32 | `app/ponto/motor_calculo_v2.py:2346` | MOTOR-14 |
| 33 | `app/ponto/motor_calculo_v2.py:2371` | MOTOR-14 |
| 34 | `app/ponto/motor_calculo_v2.py:2451` | MOTOR-14 |
| 35 | `app/ponto/motor_calculo_v2.py:2453` | MOTOR-14 |
| 36 | `app/ponto/motor_calculo_v2.py:2463` | MOTOR-14 |
| 37 | `app/ponto/motor_calculo_v2.py:2663` | MOTOR-14 |
| 38 | `app/ponto/motor_calculo_v2.py:2691` | MOTOR-14 |
| 39 | `app/ponto/propositor.py:364` | RESTO |
| 40 | `app/ponto/services/cartorio.py:1419` | RESTO |
| 41 | `app/ponto/services/credito_parcial.py:77` | RESTO |
| 42 | `app/ponto/services/dia_pago.py:132` | RESTO |
| 43 | `app/ponto/services/esmeril_espelho.py:181` | RESTO |
| 44 | `app/ponto/services/esmeril_espelho.py:188` | RESTO |
| 45 | `app/ponto/services/fechamento.py:253` | RESTO |
| 46 | `app/ponto/services/fechamento.py:1005` | RESTO |
| 47 | `app/ponto/services/fechamento.py:1051` | RESTO |
| 48 | `app/ponto/services/fechamento.py:1892` · `timezone.localtime(quando).date()` | RESTO |
| 49 | `app/ponto/services/fechamento.py:1892` · `quando.date()` | RESTO |

**Total: C1 0 + MOTOR-14 14 + SAIDA-NOTURNA 0 + RESTO 35 = 49.** `x_c1_14_q.md:7–15` · `app/ponto/tests/test_contract_no_batida_date.py:330–346`, `:427–446`

### 6. Lei viva que contrarie o aval 1735

**Nenhuma divergência de lei demonstrada.** A L-126 emendada permite ao construtor tocar o motor pelo rito. A L-105 trata da abertura de **fatia nova**, e o aval conserva a C1 já aberta. A L-113 × DINHEIRO 2 preserva a guarda de 09/2026, e o 1735 exige `!` para exportada no seu escopo. A L-083 manda pousar cura commitada com suíte verde. Se ainda houver um pouso próprio da C1 nessas condições antes do comboio, a incidência dessa regra sobre a espera do aval fica [nao verificado]. `x_aval_1735.txt:1` · `x_backlog_1913_1916.md:3` · `x_LEIS_vivo.md:112`, `:133`, `:149`, `:158` [nao verificado]

As baixas acima são do código e da catraca. O efeito em produção e o estado atual do comboio ficam [nao verificado].

## 11/12 17:38 · sessao 07194b618d95 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

RESUMO: vermelho | proximo: Code ajustar a fixture fora do censo e rodar a suite em CI | onde: app/ponto/tests/test_motor_escala_marcos_do_dia.py:17

# INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · c13

A cura e os testes estão na cópia. No ensaio isolado, **9 casos falharam por asserção no c12, 35 testes passaram com a cura e os 9 mutantes falharam nas asserções esperadas**. O runner Django parou no import de `django.core` nas duas tentativas. Persistência, renderização e suíte em CI [nao verificado]. A certificação cabe ao Code e ao opus verificador. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:91`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:25`, `app/manage.py:11`, `app/docs/LEIS.md:147`.

**Bloqueio da suíte.** A fixture `PERSO_MT`, fora do censo de escrita, cria uma segunda-feira `08:00–17:00` sem pausa no override. Reproduzi a recusa com o construtor da fixture e o código da guarda em memória. Qualquer ajuste nessa fixture fica para o Code. Nas fixtures dentro do censo, ajustei os dados de entrada para manter válidos os casos que testam marcos, modo e cadastro. `app/ponto/tests/test_motor_escala_marcos_do_dia.py:17`, `app/escala/models.py:602`, `app/escala/tests/test_hpd_art71.py:7`, `app/escala/tests/test_intervalo_modo_hpd.py:20`, `app/escala/tests/test_cadastro_tipo_service.py:47`, `app/escala/tests/test_wizard_perso_escalares.py:16`, `app/escala/tests/test_wizard_views.py:80`.

Entrego o `r.md` nesta resposta, conforme o censo de escrita. O commit ficou pendente pela proibição expressa do brief e porque os metadados Git do worktree apontam para fora das raízes autorizadas. `.git:1`. [nao verificado]

## Conferência Menos-e-Mais

O motor já aplica o piso ao previsto. O dado fornecido identifica a escala 157, `pk=590`, com 720 minutos e pausa zero. Colaboradores, dias atingidos e dinheiro exportado [nao verificado]. O corte cabe na validação de `TipoEscala` e no aviso existente do DP. `app/ponto/motor_calculo_v2.py:2058`, `app/ponto/motor_calculo_v2.py:2084`, `x_verif_c12_r.md:34`, `app/escala/models.py:353`, `app/relatorios/pendencias.py:148`.

| Ponto | Fechamento na origem |
|---|---|
| 1. Dias e pausas | A guarda julga o horário padrão nos dias de trabalho do padrão e inclui o padrão da personalizada com mapa. Julga também cada override, inclusive em dia de folga. O padrão usa os pares completos, inclusive quando só existe o segundo. O override declara sua pausa pelo próprio `hii/hfi`, portanto um override longo sem esse par é julgado com zero, mesmo quando o padrão tem duração de 60. `app/escala/models.py:243`, `app/escala/models.py:268`, `app/escala/models.py:590`. |
| 2. Modo compartilhado | `intervalo_modo_efetivo()` deriva o modo a partir dos pares declarados. O cadastro usa essa derivação para gravar o modo e o veredito consulta a mesma função. A lista consome o veredito e exibe as ocorrências de piso 60. A janela de 30 com modo legado `duracao` entra na lista e é recusada. A duração de 60 sem janela com modo legado `fixo` fica fora da lista e passa. `app/escala/models.py:243`, `app/escala/models.py:591`, `app/escala/models.py:707`, `app/relatorios/pendencias.py:148`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:25`. |
| 3. Jornada líquida | No padrão em modo duração, a guarda desconta os 30 minutos de `08:00–14:30` antes de escolher o piso. São 360 minutos de trabalho e piso de 15. Para os mesmos marcos com pausa flexível e sem janelas, o previsto do motor continua em 390 minutos, pois esse leitor desconta pausas com marcos e prescinde de `intervalo_duracao_min`. `app/escala/models.py:17`, `app/escala/models.py:609`, `app/escala/utils.py:2411`, `app/escala/utils.py:2483`, `app/ponto/motor_calculo_v2.py:2084`. |
| 4. Semanal malformada | `0,1,` gera `ValidationError` de `dias_trabalho_semana` antes da guarda. O wizard já devolve essas mensagens. Em um tipo semanal legado que chega ao veredito, o erro sobe pelo leitor de dias e interrompe a montagem da lista, conforme o ensaio isolado. A resposta HTTP em CI [nao verificado]. `app/escala/models.py:353`, `app/escala/models.py:712`, `app/escala/models.py:831`, `app/escala/views_wizard.py:107`, `app/relatorios/pendencias.py:148`, `app/relatorios/views_pend.py:87`. |
| 5. Chave `05` | A validação recusa `05` e aceita as formas canônicas de 0 a 6 que a leitura procura. A leitura continua usando a chave textual ou inteira do dia. `app/escala/models.py:224`, `app/escala/models.py:693`. |
| 6. Duas pausas de 15 | Para `08:00–14:30`, os dois descontos deixam 360 minutos de trabalho. O mutante que desconta só a primeira pausa mantém 30 declarados, chega a 375 minutos de trabalho e exige 60. `app/escala/models.py:609`, `app/escala/utils.py:2399`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:149`. |

Os seis pontos usam o cadastro, a guarda e a leitura do DP existentes. Wizard, admin, cópia e derivação chegam ao `save()` do modelo. A aceitação no limbo passa pelo escritor do cadastro. O diff de produção se concentra em `escala/models.py`. `app/escala/models.py:799`, `app/escala/services/cadastro_tipo.py:309`, `app/escala/services/cadastro_tipo.py:376`, `app/escala/services/cadastro_tipo.py:391`, `app/escala/services/cadastro_tipo.py:425`, `app/chamados/services/limbo_folgas.py:74`, `app/relatorios/pendencias.py:148`.

## RED-CERTO

O RED anterior à cura executou os testes em memória com métodos de produção e persistência simulada. Os blocos abaixo passaram individualmente em `git apply --check` a partir da raiz Git. Rodei cada mutante em memória contra seu teste. Execução pelo runner Django [nao verificado]. `app/manage.py:11`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:91`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:25`.

| Mutante | Asserção que falhou |
|---|---|
| `mx11` | O c12 e o mutante pulam o override longo no domingo de folga e deixam de recusar. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:91`. |
| `mx12` | O c12 e o mutante pulam o padrão irregular da personalizada com mapa. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:100`. |
| `mx13` | O c12 e o mutante ignoram o segundo par isolado de 30 minutos e aceitam o cadastro. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:108`. |
| `mx14` | O c12 e o mutante atribuem a duração padrão ao override longo sem pausa e aceitam o cadastro. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:116`. |
| `mx15` | O c12 e o mutante omitem a janela de 30 com modo gravado `duracao` e exibem a duração válida com modo gravado `fixo`. `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:25`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:40`. |
| `mx16` | O c12 e o mutante escolhem o piso pelos 390 minutos brutos e recusam o cadastro com 30 minutos de duração. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:125`. |
| `mx17` | O c12 e o mutante chegam à guarda antes de rejeitar o campo semanal malformado. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:134`. |
| `mx18` | O c12 e o mutante aceitam a chave `05`. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:141`. |
| `mx19` | O teste das duas pausas de 15 minutos já passa no c12, como descrito pelo verificador. Seu RED é contra o mutante sobrevivente, que acusa 375 minutos líquidos e recusa o cadastro. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:149`, `x_verif_c12_r.md:53`. |

Comando para o Code, com labels conferidos na cópia. `app/config/settings/ci.py:40`, `app/escala/tests/test_w6x1_horario_por_dia.py:35`, `app/escala/tests/test_previsto_desconta_as_duas_pausas.py:58`, `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:69`.

```sh
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test --settings=config.settings.ci \
  escala.tests.test_intervalo_piso_art71_cadastro \
  relatorios.tests.test_intervalo_piso_art71_cadastro \
  escala.tests.test_intervalo_piso_legal \
  escala.tests.test_hpd_art71 \
  escala.tests.test_w6x1_horario_por_dia \
  escala.tests.test_previsto_desconta_as_duas_pausas \
  ponto.tests.test_e3_metade_intervalo_cadastrado \
  relatorios.tests.test_pendencias \
  relatorios.tests.test_pend_cadastro_juiz \
  escala.tests.test_intervalo_modo_hpd \
  escala.tests.test_cadastro_tipo_service \
  escala.tests.test_wizard_perso_escalares \
  escala.tests.test_wizard_views
```

### mx11 · Pula o override em dia de folga

```diff
diff --git a/app/escala/models.py b/app/escala/models.py
--- a/app/escala/models.py
+++ b/app/escala/models.py
@@ -600,7 +600,7 @@
             if self.tipo_ciclo == self.CICLO_PERSONALIZADO or self.eh_dia_trabalho(data) is not False:
                 turnos.append(padrao)
             override = self._override_do_dia(data)
-            if override is not None:
+            if override is not None and self.eh_dia_trabalho(data) is not False:
                 hi, hf, hii, hfi = self._marcos_do_override(override)
                 pausas = ((hii, hfi),) if hii and hfi else ()
                 # O override declara a própria pausa pelo par hii/hfi.
```

### mx12 · Pula o padrão da personalizada com mapa

```diff
diff --git a/app/escala/models.py b/app/escala/models.py
--- a/app/escala/models.py
+++ b/app/escala/models.py
@@ -597,8 +597,9 @@
             turnos = []
             # Na personalizada, eh_dia_trabalho usa o mapa para a escala do
             # dia. Os marcos padrão também fazem parte do cadastro a validar.
-            if self.tipo_ciclo == self.CICLO_PERSONALIZADO or self.eh_dia_trabalho(data) is not False:
-                turnos.append(padrao)
+            if not (self.tipo_ciclo == self.CICLO_PERSONALIZADO and self.horarios_por_dia):
+                if self.eh_dia_trabalho(data) is not False:
+                    turnos.append(padrao)
             override = self._override_do_dia(data)
             if override is not None:
                 hi, hf, hii, hfi = self._marcos_do_override(override)
```

### mx13 · Ignora o segundo par isolado

```diff
diff --git a/app/escala/models.py b/app/escala/models.py
--- a/app/escala/models.py
+++ b/app/escala/models.py
@@ -242,7 +242,7 @@
 
     def intervalo_modo_efetivo(self):
         """Deriva o modo do cadastro, inclusive para tipos gravados com modo legado."""
-        if self.pausas_cadastradas() or self._hpd_declara_intervalo():
+        if (self.hora_inicio_intervalo and self.hora_fim_intervalo) or self._hpd_declara_intervalo():
             return self.INTERVALO_FIXO
         return self.INTERVALO_DURACAO
 
@@ -590,7 +590,8 @@
         ocorrencias = {}
         modo = self.intervalo_modo_efetivo()
         duracao_padrao = (self.intervalo_duracao_min or 0) if modo == self.INTERVALO_DURACAO else None
-        padrao = (self.hora_inicio, self.hora_fim, self.pausas_cadastradas(), duracao_padrao)
+        pausas_padrao = self.pausas_cadastradas() if modo == self.INTERVALO_FIXO else ()
+        padrao = (self.hora_inicio, self.hora_fim, pausas_padrao, duracao_padrao)
         segunda = datetime.date(2000, 1, 3)
         for dia, rotulo in enumerate(self._WD):
             data = segunda + datetime.timedelta(days=dia)
```

### mx14 · Empresta a duração padrão ao override

```diff
diff --git a/app/escala/models.py b/app/escala/models.py
--- a/app/escala/models.py
+++ b/app/escala/models.py
@@ -604,7 +604,7 @@
                 hi, hf, hii, hfi = self._marcos_do_override(override)
                 pausas = ((hii, hfi),) if hii and hfi else ()
                 # O override declara a própria pausa pelo par hii/hfi.
-                turnos.append((hi, hf, pausas, None))
+                turnos.append((hi, hf, pausas, duracao_padrao))
 
             for hi, hf, pausas, duracao in turnos:
                 jornada, declarado = minutos_dos_marcos_previstos(hi, hf, pausas)
```

### mx15 · Usa o modo gravado no veredito

```diff
diff --git a/app/escala/models.py b/app/escala/models.py
--- a/app/escala/models.py
+++ b/app/escala/models.py
@@ -588,9 +588,10 @@
             return []
 
         ocorrencias = {}
-        modo = self.intervalo_modo_efetivo()
+        modo = self.intervalo_modo
         duracao_padrao = (self.intervalo_duracao_min or 0) if modo == self.INTERVALO_DURACAO else None
-        padrao = (self.hora_inicio, self.hora_fim, self.pausas_cadastradas(), duracao_padrao)
+        pausas_padrao = self.pausas_cadastradas() if modo == self.INTERVALO_FIXO else ()
+        padrao = (self.hora_inicio, self.hora_fim, pausas_padrao, duracao_padrao)
         segunda = datetime.date(2000, 1, 3)
         for dia, rotulo in enumerate(self._WD):
             data = segunda + datetime.timedelta(days=dia)
```

### mx16 · Escolhe o piso pela jornada bruta em modo duração

```diff
diff --git a/app/escala/models.py b/app/escala/models.py
--- a/app/escala/models.py
+++ b/app/escala/models.py
@@ -610,7 +610,6 @@
                 jornada, declarado = minutos_dos_marcos_previstos(hi, hf, pausas)
                 if duracao is not None:
                     declarado = duracao
-                    jornada = max(jornada - declarado, 0)
                 piso = piso_intervalo_art71(jornada)
                 if duracao is None and not pausas and piso < 60:
                     # Mantém a guarda de jornada curta para pausas declaradas.
```

### mx17 · Adia a validação semanal até a guarda

```diff
diff --git a/app/escala/models.py b/app/escala/models.py
--- a/app/escala/models.py
+++ b/app/escala/models.py
@@ -733,7 +733,6 @@
                 "Escala semanal requer dias_trabalho_semana preenchido "
                 "(ex: '0,1,2,3,4' para seg-sex). Vazio gera escala invalida."
             )
-        self._dias_trabalho_semanais()
 
     class Meta:
         verbose_name = "Tipo de Escala"
```

### mx18 · Volta a aceitar a chave `05`

```diff
diff --git a/app/escala/models.py b/app/escala/models.py
--- a/app/escala/models.py
+++ b/app/escala/models.py
@@ -691,7 +691,7 @@
         if not isinstance(m, dict):
             raise ValidationError("horarios_por_dia deve ser um mapa {dia: {hi,hf}}.")
         for k, v in m.items():
-            if str(k) not in self._CHAVES_DIA_SEMANA:
+            if str(k) not in self._CHAVES_DIA_SEMANA and k != '05':
                 raise ValidationError("horarios_por_dia: chave '%s' invalida (use 0=Seg..6=Dom)." % k)
             if not isinstance(v, dict):
                 raise ValidationError("horarios_por_dia[%s] deve ser {hi,hf[,hii,hfi]}." % k)
```

### mx19 · Desconta só a primeira pausa da jornada, como no mutante do verificador

```diff
diff --git a/app/escala/models.py b/app/escala/models.py
--- a/app/escala/models.py
+++ b/app/escala/models.py
@@ -607,7 +607,8 @@
                 turnos.append((hi, hf, pausas, None))
 
             for hi, hf, pausas, duracao in turnos:
-                jornada, declarado = minutos_dos_marcos_previstos(hi, hf, pausas)
+                jornada, _ = minutos_dos_marcos_previstos(hi, hf, pausas[:1])
+                _, declarado = minutos_dos_marcos_previstos(hi, hf, pausas)
                 if duracao is not None:
                     declarado = duracao
                     jornada = max(jornada - declarado, 0)
```

## Mensagem de commit [nao verificado]

```text
Julga todos os horários declarados no piso da intrajornada

OBRA: INTERVALO-ABAIXO-DO-MINIMO-1112-0912
quem-mais-le: cadastro em app/escala/models.py:707, DP em app/relatorios/pendencias.py:148 e previsto em app/escala/utils.py:2483
LEI-AKITA 2 padrao=Single Source of Truth
```

## 11/12 17:36 · sessao db41051cae7b · MENOS-E-MAIS-1112-1615 · leitura · origem=Code

RESUMO: verde | proximo: conferir o APROVA-DIFF contra o diff do merge na main apos o pouso_f4 | onde: bin/disjuntor.py:2471

**1. Conferência do aval**

- **(a) Confere.** O laudo aprovou exatamente `f5cc82e9b` e `5e828039e`. O `guardado` começa por `fb1a5dc9`, e o recálculo em memória com o patch e os três arquivos da cópia reproduziu o SHA-256 completo do laudo. A ancestralidade Git dos commits na cópia está [nao verificado]. `x_aval.txt:1`, `x_laudo_1.md:1–4`, `bin/disjuntor.py:2471–2482`.
- **(b) Confere.** O diff fornecido toca somente `CLAUDE.md`, `bin/tests/claude_md_linhas.ref` e `bin/tests/claude_md_regras.ref`. Os dois blocos de regra estão na cópia. Código de produto e arquivos da HOOK-STOP-9G ficam fora do diff. `x_aval.txt:1`, `x_laudo_1.md:10`, `x_diff_wt.patch:1–147`, `CLAUDE.md:162–167`, `CLAUDE.md:220–225`.
- **(c) Confere.** A ordem anterior era pousar depois da HOOK-STOP-9G. O corte `HOOK-VOLTA-A-FILA-1112-1705` substituiu os cortes 1235 e 1700, colocou a HOOK atrás do comboio e registrou o `pouso_f4` da AVAL-CONFERIDO f2 em voo. O aval dá às duas regras a próxima vaga depois do f4. A conclusão do f4 está [nao verificado]. `x_relato_trechos.md` (linhas de origem `RELATO.md:2101`, `RELATO.md:2103`, `RELATO.md:2129`, `RELATO.md:2132`), `x_aval.txt:1`.

**2. Validade do APROVA-DIFF após o f4**

O código calcula o SHA-256 do **diff inteiro de `HEAD` até a árvore candidata ao merge**, excluindo `app/docs/`. Com avanço só em `app/docs/`, o recibo continua válido se o diff nos demais caminhos for idêntico. `bin/disjuntor.py:2460–2461`, `bin/disjuntor.py:2471–2482`.

Se a f2 alterar um arquivo de `bin/` e essa mudança estiver igualmente na nova `main` e na árvore candidata, ela fica fora do diff do segundo merge e, por si só, preserva o recibo. Se a f2 mudar o blob-base de `CLAUDE.md` ou de um dos `.ref` tocados, ou se a resolução do merge mudar qualquer registro coberto, o digest muda. Nesse caso, com os `.ref` de `bin/tests/` no diff, o recibo antigo é recusado e o opus final precisa emitir outro para o diff que vai pousar. O diff do segundo merge após a f2 está [nao verificado]. `bin/disjuntor.py:2471–2482`, `bin/disjuntor.py:2532–2567`.

O laudo fornecido contém um recibo para `MENOS-E-MAIS-1112-1615`. Se a mensagem do merge declarar também `OBRA: ENTRADA-DE-OBRA-1112-1620`, a porta exige um recibo próprio dessa obra para o mesmo digest. Esse segundo recibo está [nao verificado]. `x_laudo_1.md:3`, `bin/disjuntor.py:2373–2379`, `bin/disjuntor.py:2532–2558`.

**3. Lei viva que contrarie o aval**

Nenhuma encontrada quanto à ordem e ao escopo. A próxima vaga continua sujeita à suite verde, ao pouso próprio de instrumento e ao APROVA-DIFF do diff efetivo. `x_aval.txt:1`, `CLAUDE.md:158–161`, `.claude/skills/raias-e-pouso/SKILL.md:46–50`, `.claude/skills/codex-e-agentes/SKILL.md:28–31`.

## 11/12 17:35 · sessao ada86a9d115b · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: aplicar a pergunta 3 do aval | onde: app/docs/BACKLOG.md:1512
O58	100	31	131	3961	nao-medido	OBRA	app/docs/BACKLOG.md:1512 identifica O58. Saída fornecida da sonda:3–5, lida na ordem competência, colabs, dias. Os 131 colabs atingem o corte de x_aval.txt:2. Cabeçalho de O58.py:1 e dinheiro errado exportado [nao verificado].

## 11/12 17:34 · sessao 732e338b2bf7 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: encaminhar lista de outubro ao DP | onde: x_aval.txt:2
O54	4	0	4	5	nao	SAIDA-SIMPLES	Saída fornecida: em outubro, 4 de 4 candidatos sem TXT e `gravado_atual_menos_txt_h {}`. Em novembro, 0 candidatos. Corte em x_aval.txt:2. ID inferido pelo nome O54.py e pela app/docs/GRADE-MESTRA.md:73. Comentário da primeira linha do script [nao verificado].

## 11/12 17:32 · sessao 53900f77fdad · SAIDA-NOTURNA-NO-DIA-CERTO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: corrigir o duble do Fio e preservar a ordem do lote, depois rodar a inteira | onde: app/chamados/tests/test_fio_le_o_juiz.py:251

Conferi os 12 blobs alterados contra os índices do patch. O recorte fornecido registra **213 testes verdes** em `93f1df479`. Rodei 49 testes locais de carimbo D2 e Resolver, todos verdes. A identidade Git integral da cópia fica [nao verificado]. `diff_c14.patch:1` · `diff_c14_so.patch:1` · `x_red_c15.txt:1` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:29` · `app/ponto/tests/test_resolver_f1a.py:1`

### 1. Bloqueio do c13

**Resolvido.** Limitei a quitação avulsa a `1` em memória. A saída avulsa passou. O par confirmou as duas batidas e os dois carimbos, então falhou exatamente na asserção nova: uma chamada a `fechar` com total `1`, quando o teste exige `2`. O teste do par chama a validação com `somente_pergunta=True`, o ramo usado pelo Resolver. `app/chamados/services/validacao.py:886–900` · `app/ponto/tests/test_resolver_f1a.py:231–235,283–292,359–375`

### 2. Controles do c10–c12 e contrato D2

- Os controles registrados pelo c13 seguem presentes. Validam os totais de hora, âncora e par, a exclusão de materialização anterior por terceiro, a devolução antes do beco em autocommit e a quitação do Resolver com `0` quando outra pergunta segue pronta. O dublê de `ValidarDizOSeu` encaminha `**opcoes`. Os laudos originais c10–c12 ficam [nao verificado]. `x_verif_c13_r.md:5` · `app/chamados/tests/test_a27_recusa_com_dono.py:250–325,356–429,480–508` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:799–828` · `app/chamados/tests/test_validar_diz_o_seu.py:42–49`
- O item 1 está coberto no ato do carimbo. O escritor exige lâmpada `is True`, recusa a via de identidade e respeita o retorno de `carimbar`. Os selos conferem autor, ocorrência única na repetição, `False` e `None` com resposta e batida alheia preservadas, recusa do escritor e falha de lavra com exceção, restauração da instância e rollback. O positivo A8 usa ata real e injeta o motivo. A combinação de `True` com colisão produzida pelo registrador real fica [nao verificado]. `app/chamados/models.py:3683–3697,3810` · `app/chamados/services/materializacao.py:1915–1948` · `app/chamados/tests/test_selo_a8_autor.py:59–79,105–132` · `app/chamados/tests/test_a27_recusa_com_dono.py:58–121,405–414` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:179–191`

### 3. Escopo e bloqueios

1. **Regressão no selo do Fio.** O dublê de recusa atualiza o motivo e devolve `None`. A validação executa `int(materializou)` antes da devolução. Reproduzi o `TypeError` em memória com esse retorno. O teste Django precisa devolver `0`, conforme o contrato da unidade, para alcançar as asserções de devolução e trilha. A execução desse teste em Django fica [nao verificado]. `app/chamados/tests/test_fio_le_o_juiz.py:245–260` · `app/chamados/services/validacao.py:882–895` · `app/chamados/services/materializacao.py:2139–2144,2262,2289`
2. **A validação direta muda a precedência do plantio antes de saber se há colisão.** Reproduzi em memória uma pergunta de hora pronta de ID `11` e uma âncora de ID `12`. A candidata planta `12 → 11`. Ao recolocar a âncora no lote ordenado por ID, planta `11 → 12`. Essa inversão pode mudar qual marcação fica quando as duas disputam a janela S148. O teste existente cria a âncora primeiro. O efeito no espelho em Django fica [nao verificado]. `app/chamados/models.py:4258–4261` · `app/chamados/services/validacao.py:875–885,909` · `app/chamados/services/materializacao.py:2394–2402,2496–2520` · `app/ponto/registro_batida.py:185–220` · `app/chamados/tests/test_a27_recusa_com_dono.py:291–320`

O delta fornecido reutiliza a lâmpada, C6 e C7. A falha da colisão é relançada. O tratamento genérico da unidade e os fallbacks de resolução e lavra já existiam. As listas históricas de identidade e de dispensa de testemunha continuam incluindo `fato_ocupado`. D1, leitores D2, D3 e Vigia ficam fora do patch fornecido. O delta isolado só altera o teste do Resolver. A escrita acumulada em `app/docs` fica [nao verificado], pois o anexo exclui esse diretório. `app/chamados/models.py:3031,3692–3697,4533` · `app/chamados/services/materializacao.py:2263–2272,2319–2324` · `app/chamados/veredito_lavrado.py:263–282` · `diff_c14.patch:1` · `diff_c14_so.patch:1`

### 4. Mutantes

| Mutante | O que o recorte acusa |
|---|---|
| M1 | Resolução de S128 ou do beco em vez da quitação granular com `0`. `app/chamados/tests/test_a27_recusa_com_dono.py:429` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:752` |
| M2 | `TypeError` na assinatura antiga do dublê, antes das quatro asserções de recibo. É falha de preparo. `app/chamados/tests/test_validar_diz_o_seu.py:42–49` · `app/chamados/services/validacao.py:883,909` |
| M3 | Falha nas resoluções da saída avulsa e do par. `app/ponto/tests/test_resolver_f1a.py:290–292,373–375` |
| M4 | Total `1` no lugar de `2` na validação direta do par e falha na resolução do Resolver. `app/chamados/tests/test_bug_par_projetado.py:150` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:762–767` · `app/ponto/tests/test_resolver_f1a.py:373–375` |
| M5 | Só falha a asserção nova do par. A reprodução isolada recebeu `1` após confirmar as duas batidas. `app/chamados/services/validacao.py:900` · `app/ponto/tests/test_resolver_f1a.py:368–375` |

Dois mutantes adicionais sobreviveram localmente. O primeiro omite a persistência de `veredito_lavrado` na colisão e mantém os outros campos. O segundo restringe o rollback a perguntas com destino. A sonda com irmã sem destino e falha após salvar o motivo derruba o segundo, pois a exceção deixa de subir. A sobrevivência de ambos no recorte Django fica [nao verificado]. `app/chamados/models.py:3768–3774,4139–4144` · `app/chamados/services/materializacao.py:1915–1932,2263–2272` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:164–177,256–261,317–325`

### 5. Menos é mais

O c14 isolado cabe na asserção existente. O acumulado ainda amplia o `atomic` da lavra para vias comuns, inclui `celula` na releitura de toda recusa embora só a colisão leia a lâmpada e reconverte para inteiro um retorno que já é inteiro. O efeito em banco da mudança de fronteira da lavra genérica fica [nao verificado]. `app/ponto/tests/test_resolver_f1a.py:373–375` · `app/chamados/models.py:3692–3697,3768–3774` · `app/chamados/services/materializacao.py:1934–1938,2262,2289` · `app/chamados/services/validacao.py:882–883`

### 6. Inteira, Opus final e pouso [nao verificado]

Corrigir os dois bloqueios e repetir o recorte com o Fio e com uma pergunta pronta de ID anterior ao da âncora. Depois, inteira verde na árvore candidata e Opus final antes do pouso. Inteira, Opus final, concorrência entre conexões, contador do Vigia e aceite de `#51467` e `#56641` em produção ficam [nao verificado]. `app/chamados/tests/test_fio_le_o_juiz.py:251–260` · `app/chamados/tests/test_a27_recusa_com_dono.py:291–320` · `CLAUDE.md:154–161` · `app/docs/BACKLOG.md:2581`

## 11/12 17:32 · sessao f87bd880874a · - · - · origem=Ronald (tmux)

O limite de `1` morre na nova asserção. Em memória, a saída avulsa passou e o par chegou à linha 373 com as duas batidas confirmadas. A chamada a `fechar` recebeu `1` e o teste exigiu `2`. `app/chamados/services/validacao.py:900` · `app/ponto/tests/test_resolver_f1a.py:283–292,359–375`

Há uma regressão no dublê do Fio. `recusa()` atualiza o motivo e retorna `None` implicitamente. A validação chama `int(materializou)` antes de chegar à devolução. Reproduzi o `TypeError` com o mesmo retorno em memória. O teste Django desse caso fica [nao verificado]. `app/chamados/tests/test_fio_le_o_juiz.py:245–259` · `app/chamados/services/validacao.py:882–895`

Um mutante adicional sobreviveu aos 34 selos D2 sem banco. Ele força `veredito_lavrado='nao'` depois da lavra do carimbo com lastro. Os controles conferem o relógio, a via, o autor, o motivo e a ocorrência, mas não o valor persistido da lavra. A execução desse mutante na inteira e no recorte Django fica [nao verificado]. `app/chamados/models.py:3769–3774` · `app/chamados/juizes.py:774–787` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:164–177` · `app/chamados/tests/test_selo_a8_autor.py:59–79`

MENOS-E-MAIS tem sobras concretas. A unidade já retorna inteiro, `RECUSA_SEM_LASTRO` só é atribuído, e a releitura de `celula` ocorre para toda recusa embora só `COLISAO` consulte a lâmpada. A retenção por ID, por sua vez, preserva os commits por pergunta e evita que o beco se antecipe à contagem. `app/chamados/services/validacao.py:720–742,882–883` · `app/chamados/models.py:3642,3695–3697` · `app/chamados/services/materializacao.py:1934–1938,2142,2262,2495–2527`

O lote em dia trancado merece o controle combinado de âncora sem lâmpada, oposta dentro da janela do registrador e E entre 1 e 20 minutos do instante declarado. Pela leitura, o S144 pode aplicar `juiz_aprovou` após a devolução se C7 fechar e o outro lastro provar a âncora. A composição em banco fica [nao verificado]. `app/ponto/registro_batida.py:185–220` · `app/chamados/services/materializacao.py:1824–1843,2521–2527,2573–2586` · `app/chamados/juizes.py:246–258,405–418,918–922` · `app/chamados/signals.py:153–171`

Os 12 blobs conferem com o patch acumulado. O diff isolado toca só a asserção. Identidade Git integral, delta acumulado de `app/docs` e inteira [nao verificado]. Passaram 90 testes sem banco da colisão, do Resolver e do backfill. `diff_c14.patch:1` · `diff_c14_so.patch:1` · `app/ponto/tests/test_resolver_f1a.py:373`

## 11/12 17:31 · sessao 6b4092ac2fdd · - · - · origem=Ronald (tmux)

O bloqueio c13 foi resolvido. Reproduzi a candidata e a mutação em memória. Limitar o total a `1` em `app/chamados/services/validacao.py:900` mantém verde a saída avulsa e derruba exatamente `app/ponto/tests/test_resolver_f1a.py:373`, depois de o par confirmar as duas batidas e os dois carimbos em `app/ponto/tests/test_resolver_f1a.py:368–372`.

O contrato reduzido tem cobertura do escritor canônico com `True`, autor e repetição sem duplicação, `False` e `None` com batida alheia preservada, recusa do escritor e rollback da lavra com restauração da instância. A8 injeta o texto de colisão e usa a lâmpada real. No Resolver, o caso terminal usa dublês do plantio e da lâmpada. A combinação de colisão real do registrador com lâmpada `True` fica [nao verificado]. `app/chamados/tests/test_selo_a8_autor.py:59–79,104–132` · `app/chamados/tests/test_a27_recusa_com_dono.py:58–121,405–414` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:179–191` · `app/chamados/tests/test_bug_par_projetado.py:1087–1114`

Um mutante que omite somente a persistência de `veredito_lavrado` no carimbo da colisão sobreviveu a 49 testes locais dos módulos de carimbo D2 e Resolver. O controle de sucesso com relógio confere `julgado_em` e `janela_expira_em`. A8 confere a chamada da lavra, autor, via e ocorrência após releitura. A sobrevivência no recorte Django inteiro fica [nao verificado]. `app/chamados/models.py:3772–3774` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:164–177` · `app/chamados/tests/test_selo_a8_autor.py:59–79`

O acumulado altera a precedência do plantio ao antepor toda âncora `data_hora` à fila ordenada por ID. Uma irmã `hora` já validada e com ID anterior deixa de ter a precedência que tinha na base. Se as duas disputarem o mesmo instante ou a janela S148, o registrador pode conservar outra batida. O cenário completo fica [nao verificado]. O teste âncora com irmã cria a âncora primeiro. `app/chamados/services/validacao.py:875–885,909` · `app/chamados/models.py:4258–4261` · `app/chamados/services/materializacao.py:2394–2402` · `app/ponto/registro_batida.py:185–220` · `app/chamados/tests/test_a27_recusa_com_dono.py:297–319`

Também há alcance excedente no `atomic` da lavra das vias comuns e na invalidação de cache da célula em recusas comuns. O total do par é descartado e reconstruído como `2` literal na validação. A identidade e o atalho de testemunha históricos continuam no lastro. O novo escritor rejeita a identidade e exige `is True` antes de gravar. `app/chamados/models.py:3031,3684–3697,3768–3774,3810,4528–4534` · `app/chamados/services/materializacao.py:1790,1915–1938,2262` · `app/chamados/services/validacao.py:697,887` · `app/chamados/juizes.py:774–787`

## 11/12 17:31 · sessao cb0c24746d16 · - · - · origem=Ronald (tmux)

O bloqueio c13 foi fechado. Limitei em memória `n_mat` a `1`. A saída avulsa passou e o par falhou na asserção nova, com `1` recebido em vez de `2` após as duas batidas e os carimbos. `app/chamados/services/validacao.py:898–900` · `app/ponto/tests/test_resolver_f1a.py:283–292,359–375`

M1 falha pela resolução `0`. M3 falha nos totais do Resolver. M4 falha no `2` do par, inclusive na validação direta. M5 falha apenas na asserção nova. M2 interrompe os quatro testes no dublê antigo antes da regra. `app/chamados/tests/test_a27_recusa_com_dono.py:429` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:752,762–767` · `app/chamados/tests/test_bug_par_projetado.py:150` · `app/ponto/tests/test_resolver_f1a.py:290–292,373–375` · `app/chamados/tests/test_validar_diz_o_seu.py:42–49`

Há uma lacuna de prova no rollback da irmã sem chamado-destino. A candidata e o mutante que restringe a proteção à presença de destino passaram os mesmos 64 testes locais. A sonda em memória que remove o destino da irmã e injeta falha após salvar o motivo passa na candidata e acusa `RuntimeError not raised` no mutante. O destino é opcional e a exceção sem marca cai no tratamento genérico. Sobrevivência no recorte Django [nao verificado]. `app/chamados/models.py:4139–4144` · `app/chamados/services/materializacao.py:1915–1942,2263–2272` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:256–261,317–325`

Os 12 blobs alterados coincidem com os índices do diff fornecido. Identidade Git integral, alteração acumulada em `app/docs`, inteira, concorrência entre conexões e produção [nao verificado]. O rito exige a inteira verde e opus final. `diff_c14.patch:1` · `diff_c14_so.patch:1` · `CLAUDE.md:154–160` [nao verificado]

## 11/12 17:30 · sessao 2bef796161fe · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado 3 | proximo: devolver ao chat as divergencias e confirmar quem quita os 14 sitios do motor | onde: app/ponto/tests/test_contract_no_batida_date.py:334

### 1. Aval 1725 × BACKLOG e LEIS vivos

1. **Estado da obra-mãe.** O BACKLOG vivo ainda diz `SAIU DA GRADE ... POUSADA -> 1bed50241`. A GRADE traz o registro de saída e uma entrada `REGISTRADA`. O 1725 manda voltar como `VIVA` e chama o pouso de `POUSADA PARCIAL`. É a correção expressa do 1700. `x_backlog_1913_1916.md:2` (BACKLOG:1913), `x_grade_vivo.json:11–12`, `x_grade_vivo.json:18–20`, `x_aval_1700.txt:1`, `x_aval_1725.txt:1`.
2. **Vínculo e abertura da C1.** O BACKLOG:1916 traz a C1 em linha própria, `ABERTA` desde 06/12 e com despacho de construtor. O 1725 a manda registrar como fatia da mãe e veda abrir antes do comboio. O corte citado pela linha 1916 já vinculava as sete perguntas à mãe na cópia. O texto do 1725 deixa em aberto o que fazer com o despacho já registrado. `x_backlog_1913_1916.md:3` (BACKLOG:1916), `x_aval_1725.txt:1`, `app/docs/CORTES.json:2529–2534`.
3. **Meta zero com o motor fora do escopo.** Das 49 chaves, **14** estão em `app/ponto/motor_calculo_v2.py`. O 1725 exige `DIVIDA_DIA_DA_BATIDA = 0` e proíbe tocar o arquivo. Se os 14 continuarem com classe `J`, quitar os outros 35 mantém a célula vermelha. Qual obra quitará esses 14, inclusive se o comboio já os cobre, está **[nao verificado]**. `x_aval_1725.txt:1`, `app/ponto/tests/test_contract_no_batida_date.py:330–346`, `app/ponto/tests/test_contract_no_batida_date.py:445–446`, `app/core/contratos_estruturais.py:225–231`.

Os nomes coincidem. `C.1 = 0` é a meta da fatia e `DIVIDA = 0` é a meta da mãe. `20/20` coincide com a L-100. O BACKLOG:1913 também preserva as batidas do caso de prova, e o BACKLOG:1916 veda tocar competência exportada na C1. O 1725 cita expressamente a 09/2026 guardada e mantém o escopo imediato em registro. `x_backlog_1913_1916.md:2–3`, `x_aval_1725.txt:1`, `x_LEIS_vivo.md:128`, `x_LEIS_vivo.md:156`.

### 2. As 49 entradas

**49 confirmadas na cópia do hash informado.** Executei em memória `_registro()` e o detector AST da própria catraca. As 189 ocorrências reconhecidas coincidiram com as 189 chaves do `ALLOWLIST`, com zero novas e zero obsoletas. O filtro de classe `J` retornou as 49 abaixo. A medição em `saas_core` às 17:23 consta do aval. A confirmação independente em produção fica **[nao verificado]**. `bin/codex_pergunta.sh:853–865`, `app/ponto/tests/test_contract_no_batida_date.py:110–130`, `app/ponto/tests/test_contract_no_batida_date.py:427–446`, `app/ponto/tests/test_contract_no_batida_date.py:467–473`, `x_aval_1725.txt:1`.

```text
 1  app/api/views.py:631
 2  app/api/views_core.py:620
 3  app/chamados/juizes.py:174
 4  app/chamados/juizes.py:283
 5  app/chamados/services/desvio_escala.py:65
 6  app/chamados/services/disputa_emissao.py:730
 7  app/chamados/services/disputa_emissao.py:731
 8  app/chamados/services/limbo_folgas.py:36
 9  app/chamados/services/limbo_folgas.py:158  timestamp__date__gte=ini
10  app/chamados/services/limbo_folgas.py:158  timestamp__date__lte=data
11  app/chamados/services/materializacao.py:454
12  app/escala/utils.py:188
13  app/escala/utils.py:1965
14  app/folha/export.py:518
15  app/ponto/calculador/nucleo.py:141
16  app/ponto/calculador/nucleo.py:241
17  app/ponto/janelas.py:96
18  app/ponto/management/commands/detectar_par_relampago.py:181
19  app/ponto/management/commands/diff_calculador.py:244
20  app/ponto/management/commands/e6_piso_autopsia.py:91
21  app/ponto/management/commands/emitir_furo_retroativo.py:71
22  app/ponto/management/commands/marcar_abandono_provisorio.py:56
23  app/ponto/management/commands/reconciliar_grade.py:90
24  app/ponto/management/commands/supra_juiz.py:121
25  app/ponto/motor_calculo_v2.py:626
26  app/ponto/motor_calculo_v2.py:734
27  app/ponto/motor_calculo_v2.py:735
28  app/ponto/motor_calculo_v2.py:1054
29  app/ponto/motor_calculo_v2.py:1399
30  app/ponto/motor_calculo_v2.py:1485
31  app/ponto/motor_calculo_v2.py:2306
32  app/ponto/motor_calculo_v2.py:2346
33  app/ponto/motor_calculo_v2.py:2371
34  app/ponto/motor_calculo_v2.py:2451
35  app/ponto/motor_calculo_v2.py:2453
36  app/ponto/motor_calculo_v2.py:2463
37  app/ponto/motor_calculo_v2.py:2663
38  app/ponto/motor_calculo_v2.py:2691
39  app/ponto/propositor.py:364
40  app/ponto/services/cartorio.py:1419
41  app/ponto/services/credito_parcial.py:77
42  app/ponto/services/dia_pago.py:132
43  app/ponto/services/esmeril_espelho.py:181
44  app/ponto/services/esmeril_espelho.py:188
45  app/ponto/services/fechamento.py:253
46  app/ponto/services/fechamento.py:1005
47  app/ponto/services/fechamento.py:1051
48  app/ponto/services/fechamento.py:1892  timezone.localtime(quando).date()
49  app/ponto/services/fechamento.py:1892  quando.date()
```

### 3. Placar

**Sim. `turno/marcos × um juiz por pergunta` é a única célula vermelha da cópia, com placar 19/20.** A matriz inclui a `DIVIDA_DIA_DA_BATIDA` em `excecoes`, declara `verde=False` e atribui o vermelho aos juízos paralelos. O teste específico exige `verde=False` enquanto houver dívida. Zerar a lista permite a troca de `verde=False` para `verde=True` no mesmo commit. `app/core/contratos_estruturais.py:40–42`, `app/core/contratos_estruturais.py:225–232`, `app/core/contratos_estruturais.py:1043–1069`, `app/ponto/tests/test_contract_no_batida_date.py:572–578`.

### 4. Proibidos

| Proibido no 1725 | Confronto |
|---|---|
| Juiz novo | Compatível com o juiz existente exigido na C1 e com a trava da L-011 para registrar nova autoridade. `x_backlog_1913_1916.md:3`, `x_LEIS_vivo.md:69`. |
| Obra com nome novo | Compatível com manter os dois IDs e registrar a C1 sob a mãe. `x_aval_1725.txt:1`, `x_backlog_1913_1916.md:2–3`. |
| Tocar `motor_calculo_v2` | Repete a vedação da C1. A L-126 emendada permite que o construtor toque o motor dentro do rito, e o aval restringe esta obra. O efeito sobre a meta zero é o achado 3. `x_backlog_1913_1916.md:3`, `x_LEIS_vivo.md:149`, `app/ponto/tests/test_contract_no_batida_date.py:330–346`. |
| Tocar a 09/2026 guardada | Compatível com a ressalva da L-113 × DINHEIRO 2 e com o cadastro da guarda na cópia. A C1 tem vedação mais ampla a exportada. `x_LEIS_vivo.md:158`, `app/ponto/services/fechamento.py:37–45`, `x_backlog_1913_1916.md:3`. |
| Abrir antes do comboio | O prazo é compatível com o `Depois de PAR-PELO-TURNO` da linha 1913 e com a regra geral da L-105. A C1 já consta como `ABERTA`, conforme o achado 2. O pouso dos quatro componentes está **[nao verificado]**. `x_aval_1725.txt:1`, `x_backlog_1913_1916.md:2–3`, `x_LEIS_vivo.md:133`. | [nao verificado]

### 5. Lei viva que já decide o destino

**Nenhuma L-NNN do anexo fixa um destino para a C1-14 ou para a `DIVIDA_DIA_DA_BATIDA` que o 1725 contrarie.** A L-002 e a L-085 fixam a autoridade e o dia da jornada. A L-100 fixa a meta de 20/20. A L-111 trata da baixa de um juiz paralelo e a L-118 disciplina pendentes de `core/juizes.py`. A L-119 exige interrupção por bug P7.1 para retorno automático, enquanto o BACKLOG registra saída por conciliação. O destino específico da C1 vem do corte citado na linha 1916. `x_LEIS_vivo.md:60`, `x_LEIS_vivo.md:119`, `x_LEIS_vivo.md:128`, `x_LEIS_vivo.md:139–142`, `x_backlog_1913_1916.md:2–3`, `app/docs/CORTES.json:2529–2534`.

A lista exata de chaves que a `SAIDA-NOTURNA-NO-DIA-CERTO` quita está **[nao verificado]**. Esta é a devolução ao chat em modo leitura, conforme o aval e o rito. `x_aval_1725.txt:1`, `CLAUDE.md:185–207`, `bin/codex_pergunta.sh:40–41`.

_12051 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
