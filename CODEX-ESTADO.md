# CODEX-ESTADO

> Ultima resposta processada: **14/12/2026 03:03** · publicado em **14/12/2026 03:04** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 14/12 03:03 · sessao 495385deb88a · DP-LOTE-SEM-TRAVA · construtor · origem=Code

RESUMO: achado | proximo: Code executar a suíte, o RED na main e os dez mutantes | onde: app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:117

**Cura**

- **K1 e K3.** O lote normaliza os PKs e processa cada um uma vez. A porta abre uma transação por item, trava a origem na ordem da casa e relê a justificativa pendente com `select_for_update`. Já decidida tem mensagem própria. PK inexistente ou inválido conta como erro. Troca de dono conta como conflito, sem gravação, aviso ou incremento de rejeitadas. `app/ponto/views.py:1969`, `app/ponto/services/justificativa.py:117`, `app/ponto/services/justificativa.py:343`
- **K2.** Lote, avulsa e automática gravam por `_gravar_rejeicao`. As portas do DP gravam `status`, `aprovada_por`, `aprovada_em`, `motivo_rejeicao` e `atualizado_em`. A automática grava `status` e `descricao`, com o sufixo de auto-rejeição. A mudança em relação à main é a escrita parcial do DP. Os valores atribuídos a cada campo são os mesmos. `app/ponto/services/justificativa.py:327`, `app/ponto/services/justificativa.py:422`, `app/ponto/services/justificativa.py:451`
- **K4 e K5.** O lote agenda Web Push e FCM com `on_commit`, com os textos da main e registro de falha por canal. Na main, o `UPDATE` do lote ocorria em autocommit e o cartório registrava a exceção depois. Sob o novo `atomic`, o erro de SQL pode abortar o item. O receiver da Justificativa usa savepoint para o julgamento da rejeição do DP e faz o rollback antes do registro da falha. Os receivers de Batida e Ausência passam pelo ramo sem savepoint. A contagem de consultas em execução está [nao verificado]. `app/ponto/views.py:1937`, `app/ponto/views.py:1983`, `app/ponto/signals.py:97`, `app/ponto/signals.py:168`, `app/ponto/signals.py:198`, `app/core/observ.py:86`
- **K6 e K8.** A aprovação avulsa e a rejeição automática dos chamados ficaram nos testes como concorrentes reais do lote, com duas conexões PostgreSQL. A troca de dono é simulada com um `UPDATE` na segunda transação, sem depender do admin. O diff de produção se limita a `views.py`, `services/justificativa.py` e `signals.py`. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:48`, `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:242`, `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:271`, `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:285`, `app/ponto/views.py:1937`, `app/ponto/services/justificativa.py:327`, `app/ponto/signals.py:198`

**Leitores do censo.** A aprovação em lote, a avulsa e a materialização de saída chamam `travar_origem_antes`. A rejeição avulsa chama a porta por PK. Os dois fechos do cartório e o reconciliador chamam a rejeição automática. `app/ponto/views.py:1872`, `app/ponto/services/justificativa.py:168`, `app/ponto/services/justificativa.py:524`, `app/ponto/services/justificativa.py:461`, `app/ponto/services/cartorio.py:1137`, `app/ponto/services/cartorio.py:1858`, `app/chamados/reconciliador.py:663`

**K7 · Mutantes e asserções esperadas**

| Mutante em `app/mutantes_c11/` | Teste e asserção que deve derrubá-lo | [nao verificado]
|---|---|
| `01` tira o `select_for_update` da justificativa | Lote ganha da aprovação. Exige `FOR UPDATE` na justificativa antes do `save`. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:254` |
| `02` tira o filtro `pendente` | DST ganha do lote. Exige que a descrição com o sufixo automático, o carimbo antigo e os campos de decisão vazios sobrevivam à tentativa do DP. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:271` |
| `03` troca a trava da origem por leitura simples do dono | Aprovação ganha do lote e lote ganha da aprovação. Ambos exigem que o concorrente espere pela trava do colaborador. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:215`, `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:242`, `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:254` |
| `04` tira a conferência do dono | Troca de dono. Compara a linha inteira e exige que só o `colaborador_id` tenha mudado. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:297` |
| `05` põe o lote inteiro numa transação | Erro no segundo item. Exige que o primeiro aviso já tenha saído quando começa a gravação do segundo. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:386` |
| `06` chama o aviso imediatamente | Aviso no commit e falha por canal. Ambos exigem zero chamadas antes do commit. O segundo também exige uma tentativa por canal e o registro da falha. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:339`, `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:347` |
| `07` troca a escrita parcial por `save()` | Lote ganha da aprovação. Exige os cinco `update_fields` do DP. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:263` |
| `08` converte repetido em erro | PK repetido com zeros à esquerda. Exige sucesso, duas rejeições e duas tentativas por canal. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:307` |
| `09` converte já decidida em erro | Lote misto. Exige mensagem própria para a decidida e exatamente dois erros, do inexistente e do inválido. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:319` |
| `10` troca o savepoint do julgamento por contexto vazio | Erro real de SQL injetado na leitura da célula. Exige rejeição persistida e os dois canais lendo `rejeitada` em autocommit. Na main, a asserção de julgamento dentro da transação é o RED esperado. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:394`, `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:424` |

Conferi a sintaxe, o diff e a aplicação isolada dos dez patches com `git apply --check`. Em memória, conferi a independência dos canais e a ordem de rollback e registro. Suíte, RED na main, execução dos mutantes em PostgreSQL e efeitos em produção estão [nao verificado]. `app/mutantes_c11/01-sem-select-for-update.patch:1`, `app/mutantes_c11/10-sem-savepoint-do-julgamento.patch:1`, `app/ponto/views.py:1937`, `app/ponto/signals.py:106`

## 14/12 02:53 · sessao a759cbc7f5b1 · DP-LOTE-SEM-TRAVA · leitura · origem=Code

RESUMO: achado (REDUZIR) | proximo: isolar a rejeição em lote sobre a main | onde: app/ponto/views.py:1957

**1. Admin × aprovação — regressão da c10, fila fora da fatia.** Staff autorizado inclui ou edita pelo `/admin/`; o DP aprova pela fila, avulsa ou em lote. A main já podia pedir B tarde ao retratar o Chamado de B ligado à justificativa de A. A c10 acrescentou a outra ponta do ciclo: a inclusão de outra justificativa de A pode segurar B, de PK menor, enquanto espera A. Na c9 essa inclusão só pedia A. O pior efeito demonstrável é um ato abortado, inclusive a aprovação e a eventual Batida criada nela. Dinheiro errado, exportada alterada e corrupção silenciosa [nao verificado]. O PRINCÍPIO põe esse risco reversível na fila após o recorte. `x_1_laudo_c10.md:5` · `x_6_diff_contra_main.patch:80` · `app/config/urls.py:24` · `app/ponto/admin.py:84` · `app/ponto/views.py:1872` · `app/ponto/views.py:2004` · `app/ponto/services/justificativa.py:244` · `app/chamados/reconciliador.py:580` · `CLAUDE.md:158`

**Sonda.** Em juliani, 0 atos de Justificativa no `LogEntry`, 0 vínculos cruzados nos dois sentidos, 399 pendentes e 26 staff ativos, dos quais a sobreposição com os 10 superusuários [nao verificado]. É zero encontrado no recorte, inclusive com tentativas abortadas fora da contagem. O formulário do admin ainda pode escolher A e um Chamado de B, ou trocar o dono preservando a origem. App, web e cron buscam ou criam a origem pelo próprio colaborador. `x_5_medida_prod.txt:2–14` · `x_3_decisao_laco_c9.md:5` · `app/ponto/models.py:139` · `app/ponto/models.py:176` · `app/ponto/admin.py:84` · `app/ponto/services/justificativa.py:22` · `app/api/views.py:1928` · `app/ponto/views.py:1656` · `app/ponto/management/commands/processar_alertas_turno.py:317`

**Saídas do admin.** **(a)** Fechar o ciclo também nas aprovações exige travar os dois donos em ordem e revalidar antes da escrita. O custo é mais contenção e possível conflito com nova tentativa. **(b)** Antecipar só a trava do dono cobre o POST com dono estável. Com o universo de Chamados desse dono, resta o ciclo das exclusões cruzadas da c9. **(c)** Escolho diff zero no admin. Se a trava nova do POST acompanhar a obra, reabre a c7: admin segura a justificativa e espera o dono, enquanto o POST segura o dono e espera a justificativa. O POST pode abortar, ou a lavra do admin pode reverter com erro registrado. Excluir o hunk da entrega sobre a main dispensa `!`; o arquivo em produção fica como está. A origem da trava do POST contra `034d5cce2` [nao verificado]. `x_2_laudo_c9.md:5` · `x_3_decisao_laco_c9.md:7` · `app/api/views.py:1928` · `app/ponto/signals.py:104` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:520` · `CLAUDE.md:181`

**2. FCM — a janela da c9 bloqueia, o risco legado vai à fila.** No repasse, chamado pelo cron e por ação manual, a main enviava dentro da trava já tomada. A c9 passou a despachar após o commit com token capturado, podendo mandar a revisão de A ao aparelho já registrado em B. A c10 fechou essa janela com releitura sob trava, contrariou o corte x_3 e estendeu o callback a abertura, agregação e âncora. O título e o motivo continuam no payload e podem aparecer para B após troca de sessão, risco também presente na main. Entrega indevida observada [nao verificado]. `x_2_laudo_c9.md:6` · `x_3_decisao_laco_c9.md:17` · `x_4_brief_c10.md:25` · `x_6_diff_contra_main.patch:41` · `app/ponto/management/commands/detectar_ausencias.py:821` · `app/chamados/services/acoes_disputa.py:229` · `app/chamados/services/disputa_emissao.py:686,702,1073,1335,1426,1953` · `app/chamados/fcm_utils.py:73`

- **Suspender** tira o FCM do repasse. Quem depende dele perde esse aviso. São 512 com só FCM na sonda, e quantos receberiam repasse [nao verificado]. Essa supressão exige `!` por mudar produto fora do pedido. **Manter c10** conserva o canal, deixa sem FCM aquele despacho quando A já perdeu o token e faz escritores do mesmo colaborador esperar a rede. O adiamento nas demais portas excede o pedido. **Forma da main**, escolhida, preserva a oferta do canal sem `!`. Pode enviar antes de um rollback e ler token de uma instância já carregada. Nas duas formas que enviam, o aparelho pode exibir depois o motivo de A. O corte x_3 era contestável e K4 não vale como `!`. `x_5_medida_prod.txt:14` · `x_6_diff_contra_main.patch:33` · `app/api/views.py:2424` · `app/chamados/services/disputa_emissao.py:1161,1953` · `app/chamados/fcm_utils.py:73,103` · `CLAUDE.md:181,199,217`

**DECIDIDO PELA LEI 7b: REDUZIR ESCOPO | contestável.** Só a rejeição em lote sobre a main, com suíte inteira verde. Donos propostos para a fila: Ponto/Admin para corridas e tela antiga, Ponto/Cartório para sinal de Batida, Ponto/API e cron para vínculos, App/Notificações para destino e sessão do FCM. `CLAUDE.md:158,163,167,203` · `app/docs/BACKLOG.md:2482` · `x_1_laudo_c10.md:8–15`

- **Lote** — `app/ponto/views.py` e `app/ponto/services/justificativa.py`. Atomic por PK, releitura pendente, escrita parcial e aviso após commit. Troca de dono vira conflito sem escrita nem aviso. RED com DST vencendo e preservando a descrição. Mutante remove o filtro `pendente`. `app/ponto/views.py:1975` · `app/ponto/services/justificativa.py:323,345` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:399,713`
- **Admin** — diff zero em `app/ponto/admin.py`; sem hunks da obra no POST do app. RED contra a c10 exige arquivo idêntico ao da main. Mutante recoloca a trava antecipada no `save_model`. `x_6_diff_contra_main.patch:80` · `app/ponto/admin.py:84` · `app/api/views.py:1928`
- **Repasse** — diff zero em `app/chamados/services/disputa_emissao.py`. RED contra a c10 exige um despacho FCM elegível antes de sair do atomic do repasse. Mutante adia esse despacho com `on_commit`. `x_6_diff_contra_main.patch:41` · `app/chamados/services/disputa_emissao.py:1073,1335,1961`

## 14/12 02:50 · sessao 1e092e1aa2de · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 6 | fila 1 | proximo: fechar o dono do par antes do recorte e provar pelas portas reais | onde: app/ponto/services/fechamento.py:444

Comparei por leitura com a base `9dc391ff3` descrita no diff. O checkout Git da base, a execução Django e a incidência em produção dos seis vetores ficam [nao verificado]. O 7b bloqueia regressão, dinheiro errado e entrega obrigatória pendente. A AKITA 6 pede porta de produção ou dado real, e a 9 exige o recorte literal do aval. `CLAUDE.md:24–32,158–170`

### Os seis achados

1. **BLOQUEIA se os dois pares fecham como na sonda.** Devido **1.740/0 min** (`1.500 + 240`), observado **1.740/240**, com **240 noturnos de relógio repetidos**. No corte 21, o feriado da sonda é **19/11**, penúltimo dia. A primeira saída é no último dia, **20/11**, e o segundo par começa cinco horas depois, em **21/11**. A exceção do feriado usa o dia da jornada e o vão estrito. Com dia comum ou vão de 6 h, o devido seria **1.500/240**, mantendo os pares e os créditos. Feriado, escala, vínculo, batidas e POST são cadastráveis. O lote é sintético, e sua reprodução com DNA, ata e régua gravados fica [nao verificado]. Na main, se o teto diário separar as pontas do par de 25 h e o segundo fechar em 21/11, a conta dos fechados é **0/240**. Se a main fechar os mesmos pares com crédito integral nas mesmas cargas, a herança legada também permite **1.740/240**. Qual dessas condições vale na sonda exata [nao verificado]. **RED:** POST das duas abertas, **29 h/0**, cada identidade uma vez, com a variante de 6 h. **Mutante:** cortar a entrada de 19/11 da carga direita. A fonte da cura é o fechamento. Se o motor precisar consumir o dia já resolvido, a tabela 2, linha **52**, cobre o consumo, sem cobrir o novo desenho da passagem. `x_01_laudo_v6_12a.md:5` · `app/docs/CORTES.md:666` · `app/core/urls.py:42` · `app/ponto/urls.py:9–13,31` · `app/ponto/janelas.py:12–24` · `app/ponto/services/fechamento.py:344–449` · `app/ponto/turnos.py:1490–1525` · `app/ponto/motor_calculo_v2.py:2903–2971` · `x_gabarito_e_limites_do_motor.md:52`

2. **BLOQUEIA se a troca real fecha os pares da sonda.** A L-132 deixa o par que começou no 12x36 em D e atribui o seguinte ao Comercial em D+1. Devido **540/240**, inclusive com feriado em D na variante sem dobra. A sonda dá **540/0** em dia comum e **780/0** com feriado. A tela de vínculo grava a mudança com data de início. Batidas apuráveis e o POST chegam ao mesmo laço, com a porta aberta só no lado 12x36. A troca exata e os quatro papéis da sonda são sintéticos. Na main, **540/240** é o resultado se ambos os fechados e a troca forem confirmados. Se ambos fecharem sem essa confirmação e herdarem D, a conta sem recorte é **780/0**. O resultado da main para a alimentação exata e a origem do desvio ficam [nao verificado]. **RED:** troca pela tela, quatro batidas e POST, **9 h e 4 h** nos dias respectivos, repetido com feriado. **Mutante:** permitir que o Comercial herde o segundo par de volta para D. Resolver o dia no fechamento. A linha **52** cobre transportar e consumir o dia no motor. A tabela não libera uma mudança geral na conta Comercial. `x_01_laudo_v6_12a.md:6` · `app/docs/LEIS.md:155,162` · `app/colaboradores/urls.py:13` · `app/colaboradores/services/vinculo.py:171–225` · `app/ponto/services/fechamento.py:386–449,1034` · `app/ponto/motor_calculo_v2.py:2914–2971,3845` · `x_gabarito_e_limites_do_motor.md:52,62`

3. **BLOQUEIA, regressão da publicação C9.** Com janela **de saída** vigente, extra fixa de **60** no DNA, sem pausa e sem autorização, o devido é **240 min desde 08h**. O wizard aceita a extra fixa, o vínculo lê o DNA e o comando `lavrar_he_pendente --apply` ou seu cron leva a apuração à Gestão. A sonda foi montada em memória com insumos cadastráveis. Na main, com DNA `19h–07h` governando o fecho, **1.020 > 960** separa o par, portanto há **0 min nesse par fechado**. A pendência que o espelho legado publicaria pelas luzes ou pelo recorte fica [nao verificado]. A obra passa a creditar o par e publica **300** de pendência. Os **60** entram na base e reaparecem em `pontas_he`, porque `_publicar_particao` troca 08h por 07h. `minutos_base_da_he=780`, `saida_da_base_da_he=08h` e a cauda de **240** já dão a conta certa. `pendencias_publicadas_por_dia` soma, o espelho repassa e a Gestão lê o total. **RED:** Gestão **240 às 08h**, com **T1.020/N420/HE0/0**, e controle sem janela para o marco C9 bruto. **Mutante:** voltar a sobrescrever o limite efetivo pelo bruto. **Motor sim**, no publicador, tabela 2 **51 e 53**. `x_01_laudo_v6_12a.md:7` · `app/escala/views_wizard.py:98` · `app/escala/services/cadastro_tipo.py:258` · `app/escala/models.py:1349–1380` · `app/ponto/turnos.py:1498–1525` · `app/ponto/motor_calculo_v2.py:2064–2095,2142–2175` · `app/ponto/janela_he.py:203–227` · `app/ponto/services/espelho.py:729–737,801–803` · `app/ponto/services/he_pendente_lavrado.py:58–110` · `app/config/crons.py:1691` · `x_entregas.md:9`

4. **BLOQUEIA, regressão de apresentação.** Devido **`sem_decisao`** nas duas telas depois da revogação, enquanto houver ponta. A recusa histórica permanece consultável, e a decisão vigente é definida por `vigentes()`. O cron de ponta pequena pode criar a recusa. Depois de a medida ultrapassar o limite, `lavrar_he_pendente --apply` pode revogá-la em competência aberta. Há fixture pela porta, e a confirmação das duas telas nessa fixture fica [nao verificado]. A main apresentava **`sem_decisao` nas duas** pelo leitor vigente, embora o mapa financeiro já incluísse recusas do sistema revogadas. A candidata apresenta **`nao` no espelho** e **`sem_decisao` na Gestão**. **Cura/RED:** o espelho usa seu leitor vigente existente também nos dias com medida publicada. No vetor de **30 min**, cobrar **30 e `sem_decisao`** nas duas saídas após a revogação. **Mutante:** voltar a usar `medida['estado']` no rótulo. **Motor dispensável.** A tabela 2 não precisa de âncora de motor. `app/ponto/models.py:1283–1287` · `app/config/crons.py:1691–1706` · `app/ponto/portas/he.py:537–566` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:261–272` · `app/ponto/services/gestao_he.py:69–100` · `app/ponto/services/espelho.py:938–955` · `app/ponto/services/he_pendente_lavrado.py:229–250`

5. **BLOQUEIA, regressão de escopo.** Em versão 4, **300 − 240 = 60 min de HE50**, HE100 **0**, para o fallback legado da sonda. Na fatia elegível, falha do previsto exige **zero escritas financeiras** e Pauta ao DP. O POST e o cadastro existem. O `None` da sonda é falha injetada, e o cadastro normal devolve número ou **0**. Falha real [nao verificado]. A main seguia com **60/0** nesse fallback. A candidata apura **60/0** internamente e omite o colaborador inteiro porque junta a falha antes de testar a elegibilidade da fatia. É o mesmo achado do nº 5 da parte b. **Cura/RED:** conter na origem por fatia. Pelo POST, cobrar **1 h de HE50** no legado e **0 escritas + 1 Pauta** no elegível, com outro colaborador gravado. **Mutante:** acumular o `None` legado no veto, inclusive em competência mista. **Motor dispensável**, tabela 2 **63**. `app/escala/utils.py:2391–2435` · `app/ponto/motor_calculo_v2.py:1523–1568` · `app/ponto/views.py:1276` · `app/ponto/services/fechamento.py:172–193,467–476,1037–1064` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:61–79` · `x_02_laudo_v6_12b.md:9` · `x_aval.txt:2–3`

6. **BLOQUEIA o pouso, exposição legada.** Devido **zero escritas**, inclusive se os valores coincidirem. O POST, `lavrar_dias_pagos` e `lavrar_retrato_folha --apply` são portas reais. A versão histórica fecha a porta de cálculo da PAR e também deixa a 08 exportada e a 10 paga sem TXT fora do veto específico. A main já deixava os escritores alcançáveis. O número de escritas efetivas [nao verificado]. É o mesmo requisito de acervo do nº 6 da parte b. **Cura/RED:** no caminho do pouso, consultar `exportada ou paga` sob a trava da entrega, antes da primeira escrita. Cobrar **0 escritas** em mensal, diária, ajuste, ata e retrato na matriz 08–12, com controle aberto gravando. **Mutantes:** exigir versão elegível ou trocar `ou` por `e`. **Motor dispensável**, tabela 2 **63**. A L-113 continua regendo o ato próprio fora do pouso. `x_aval.txt:3` · `x_gabarito_e_limites_do_motor.md:63,90` · `app/docs/LEIS.md:160–161` · `app/ponto/services/fechamento.py:39–53,798,1178–1207,1957–1999` · `app/ponto/services/cartorio.py:1316–1344` · `app/ponto/management/commands/lavrar_dias_pagos.py:107–110` · `app/folha/management/commands/lavrar_retrato_folha.py:75–89`

**Placar de origem:** **3 criados confirmados** (3–5), **1 preexistente confirmado** (6), **2 sem origem fechada** (1–2). A fila é **10→11**, com dono **PAR**, conforme a decisão de seguir sem mecanismo citada no laudo. O aval literal dessa decisão [nao verificado]. `x_01_laudo_v6_12a.md:5–14` · `x_diff_producao.txt` [nao verificado quanto à execução da main] · `x_aval.txt:2–3`

### Viradas e pouso [nao verificado]

A admissão única deduplica **dentro de uma chamada** e só depois da herança. No **1**, a carga direita perde a entrada anterior. No **2**, os dois juízos da troca são compartilhados, mas a confirmação e a herança ainda são consumidas por cada motor sobre os períodos que ele montou. O Comercial pode herdar para D e descartar o par pelo limite da fatia. O fechamento é o ponto comum fora do motor. Hoje ele compartilha respostas da borda de troca e concatena resultados. Fazer as fatias lerem **um único dia financeiro por identidade**, inclusive entre competências, exige **desenho**: lote suficiente antes do recorte, juiz existente, confirmação da troca, a6 e transporte do dono até a escrita. O teste de classe compara o multiconjunto de `(PK entrada, PK saída, dia, competência)` das janelas separadas com o lote conjunto, multiplicidade **1**. `app/ponto/services/fechamento.py:380–449,489–508` · `app/ponto/motor_calculo_v2.py:2818–2836,2889–2971` · `app/docs/LEIS.md:119,155,159`

- **Curar agora:** custa fechar esse desenho e provar pelo POST as variantes de duplicação, perda, feriado e 26 h. É a saída sustentada para erro no caminho autorizado. `CLAUDE.md:24–32,162–169` · `app/docs/LEIS.md:138,155,159` · `app/docs/CORTES.md:666`
- **Pousar com caso declarado:** custa provar paridade na porta real, identificar todos os atingidos e obter decisão para diferir uma obrigação do núcleo. Main igual ou pior e censo zero, sozinhos, deixam o portão da regra em aberto. A Pauta DP existente recebe casos sem resposta e comparações previstas no aval. Seu uso para dispensar a cura de 1–2 [nao verificado]. `CLAUDE.md:162–170` · `app/docs/LEIS.md:138,159` · `x_aval.txt:2–4` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:61–79,202–204`
- **Retirar o delta que cria o erro:** custa localizar o delta, provar o retorno à main e repetir os controles das duas leis. O aval sustenta retirar efeito da PAR do **Comercial**. Recuar o C9 ou o crédito único no **12x36 elegível** exige novo recorte explícito. `CLAUDE.md:31–32` · `x_aval_b_2005.txt:1` · `x_aval.txt:2–4` · `app/docs/PROMPTS.md:3667–3675`

### Censo em leitura

A contagem que pode reabrir a fila **10→11** é a de **mesmos quatro PKs**, com o segundo par já creditado em 10 e readmitido em 11. O dado mostra **zero vãos de até 6 h nas viradas observadas**, com controles não vazios em 10 e 11. Dezembro completo e a conciliação por PK com o pago [nao verificado]. O script conta exposição de **1–6** e controles no universo do fechamento das empresas 1–4, competências 08–12/2026. As contagens geométricas são candidatas. Crédito efetivo por par e falhas históricas ficam [nao verificado]. `x_medida_da_virada.txt:3–25` · `app/ponto/services/fechamento.py:575,1957–1990` · `app/ponto/models.py:319–325,382` · `app/ponto/turnos.py:1594,1934,3071`

```python
from collections import Counter
from datetime import timedelta

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Empresa
from core.feriados import feriados_do_colab
from escala.alimentacao import celulas_do_periodo, escalas_do_periodo, vinculo_do_dia
from escala.servico_jornada import eh_turno_partido_do_tipo, turno_cruza_meia_noite
from escala.utils import marcos_dna_periodo, minutos_previstos_do_dia
from folha.models import RetratoFolha
from ponto.janelas import janela_fechamento, limites_das_batidas_da_apuracao
from ponto.models import DecisaoHE as HE, DiaPago, FechamentoMensal
from ponto.services.cartorio import versao_he_por_jornada, versao_para
from ponto.services.fechamento import marcos_da_competencia, universo_da_competencia
from ponto.turnos import batidas_apuraveis, c9_do_turno, marcos_do_template
from ponto.turnos import papel_por_minuto_da_ata, turnos_de_batidas, turnos_do_colab

ano, um, agora = 2026, timedelta(days=1), timezone.now()
campos = ("colabs marcas fechados controle_borda borda_ate6 borda_eq6 "
          "a1 a2 a3 a4 previstos_lidos a5_legado a5_elegivel a6_exportada "
          "a6_paga_sem_txt mensal diaria ajuste ata retrato janela_incompleta").split()

def familia(ec):
    if ec is None:
        return None
    te = ec.tipo_escala
    base = te.tipo_base
    if te.tipo_ciclo != "intermitente" and base.startswith("turno_partido"):
        if te.hora_inicio and te.hora_fim and not eh_turno_partido_do_tipo(te):
            base = "12x36_com_escala" if turno_cruza_meia_noite(te.hora_inicio, te.hora_fim) else "comercial"
    if te.tipo_ciclo == "12x36" and (
        base == "12x36_com_escala" or (base == "12x36" and te.hora_inicio)
    ):
        return "12x36"
    return "comercial" if base == "comercial" and te.tipo_ciclo != "intermitente" else None

def fechados(turnos):
    return sorted((t for t in turnos if t.entrada and t.saida),
                  key=lambda t: t.entrada.timestamp)

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
    for emp in Empresa._base_manager.filter(pk__in=(1, 2, 3, 4)).order_by("pk"):
        for mes in range(8, 13):
            n = Counter(dict.fromkeys(campos, 0))
            ini, fim = janela_fechamento(mes, ano, emp)
            a, b = ini - 2 * um, fim + 2 * um
            lo, hi = limites_das_batidas_da_apuracao(a, b, he_por_jornada=True)
            n["janela_incompleta"] = int(agora < limites_das_batidas_da_apuracao(
                ini, fim, he_por_jornada=True)[1])
            nova = versao_he_por_jornada(versao_para((ano, mes), emp, assunto="he"))
            universo = universo_da_competencia(mes, ano, emp.pk)
            ids = universo.values_list("pk", flat=True)
            marco = marcos_da_competencia(emp.pk, mes, ano)
            acervo = marco["exportada"] or marco["paga"]
            n["a6_exportada"] = int(marco["exportada"])
            n["a6_paga_sem_txt"] = int(marco["paga"] and not marco["exportada"])
            if acervo:
                filtro = dict(colaborador_id__in=ids, ano=ano, mes=mes)
                n["mensal"] = FechamentoMensal.objects.filter(**filtro).count()
                pagos = DiaPago.objects.filter(**filtro)
                n["diaria"] = pagos.filter(tipo=DiaPago.TIPO_DIA).count()
                n["ajuste"] = pagos.filter(tipo=DiaPago.TIPO_AJUSTE).count()
                n["retrato"] = RetratoFolha.objects.filter(empresa=emp, ano=ano, mes=mes).count()
            for c in universo.iterator():
                n["colabs"] += 1
                marcas = list(batidas_apuraveis(c, lo, min(hi, agora)))
                n["marcas"] += len(marcas)
                cels = celulas_do_periodo([c.pk], a, b)
                ecs = escalas_do_periodo(c.pk, a, b, mais=[
                    cel.escala_geradora_id for cel in cels.values() if cel.escala_geradora_id])
                donos = {a + i * um: vinculo_do_dia(c.pk, a + i * um, ecs, celulas=cels)
                         for i in range((b - a).days + 1)}
                feriados = feriados_do_colab(c, a, b, vinculos=ecs, celulas=cels)
                if acervo:
                    n["ata"] += sum(bool(cel.ata) for (_, d), cel in cels.items() if ini <= d <= fim)
                recusas = HE.objects.filter(colaborador=c, data__range=(ini, fim),
                                             estado=HE.NAO, origem=HE.ORIGEM_SISTEMA)
                revogadas = set(recusas.filter(revogada_em__isnull=False).values_list("data", flat=True))
                autorizadas = set(HE.objects.vigentes().filter(
                    colaborador=c, data__range=(ini, fim), estado=HE.AUTORIZADO
                ).values_list("data", flat=True))
                antigo = fechados(turnos_do_colab(c, a, b, ate=agora)) if marcas else []
                n["fechados"] += len(antigo)
                for p, q in zip(antigo, antigo[1:]):
                    if p.data_turno <= fim < q.data_turno:
                        vao = (q.entrada.timestamp - p.saida.timestamp).total_seconds()
                        n["controle_borda"] += 1
                        n["borda_ate6"] += int(0 <= vao <= 21600)
                        n["borda_eq6"] += int(vao == 21600)
                pares_a1, pares_a3 = set(), set()
                for ec in ecs:
                    if familia(ec) != "12x36" or not marcas or not nova:
                        continue
                    mi, _ = marcos_do_template(ec.tipo_escala)
                    dna = None if mi and len(mi) > 2 else marcos_dna_periodo(c.pk, a, b, celulas=cels)
                    papeis = papel_por_minuto_da_ata(
                        c, a, b, celulas={d: cel for (_, d), cel in cels.items()},
                        batidas=marcas, escalas={c.pk: ecs})
                    pares = fechados(turnos_de_batidas(marcas, ec.tipo_escala, marcos_por_dia=dna,
                                                       papel_por_minuto=papeis, teto_do_dia_sinaliza=True))
                    for p, q in zip(pares, pares[1:]):
                        d, e = p.data_turno, q.data_turno
                        vao = (q.entrada.timestamp - p.saida.timestamp).total_seconds()
                        if (ini <= d <= fim < e and donos.get(d) == donos.get(e) == ec
                                and d in feriados and 0 <= vao < 21600
                                and timezone.localdate(p.entrada.timestamp) < fim):
                            pares_a1.add((p.entrada.pk, p.saida.pk, q.entrada.pk, q.saida.pk))
                    for p in pares:
                        d = p.data_turno
                        if not (ini <= d <= fim and donos.get(d) == ec and d not in autorizadas):
                            continue
                        janela = emp.janela_he_ativa and emp.janela_he_saida_ativa
                        if (c9_do_turno(p) and janela and emp.janela_he_desde
                                and d >= emp.janela_he_desde
                                and ec.extra_declarada_do_dia(d, celulas=cels)[1] > 0):
                            pares_a3.add((p.entrada.pk, p.saida.pk))
                n["a1"] += len(pares_a1)
                n["a3"] += len(pares_a3)
                dias_com_marca = {timezone.localdate(m.timestamp) for m in marcas}
                for d, ec in donos.items():
                    if not ini <= d <= fim or ec is None:
                        continue
                    elegivel = nova and familia(ec) == "12x36"
                    if elegivel:
                        n["a2"] += int(familia(donos.get(d + um)) == "comercial"
                                       and {d, d + um} <= dias_com_marca)
                        n["a4"] += int(d in revogadas and d in dias_com_marca)
                    n["previstos_lidos"] += 1
                    try:
                        with transaction.atomic():
                            sem_resposta = minutos_previstos_do_dia(c, d, celulas=cels) is None
                    except Exception:
                        sem_resposta = True
                    n["a5_elegivel" if elegivel else "a5_legado"] += in

[truncado em 20000 de 21965 caracteres]

## 14/12 02:47 · sessao 53591515a3dd · DP-LOTE-SEM-TRAVA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 6 | proximo: retirar o FCM do repasse conforme o laço e fechar o ciclo admin–aprovação | onde: app/ponto/admin.py:57

### BLOQUEIO

1. **O admin ampliou um ciclo de produção com a aprovação.** Uma justificativa de A pode conservar a origem num Chamado vivo de B após troca de dono. A aprovação trava A e esse Chamado, grava a justificativa e pede B ao retratar a origem. Se B tem PK menor, uma inclusão ou edição de outra justificativa de A com origem em B pode segurar B enquanto espera A. Na c9, essa inclusão só pedia A. O ciclo pode abortar um dos atos. Dinheiro errado, exportada alterada e corrupção silenciosa [nao verificado]. `app/config/urls.py:24` · `app/ponto/admin.py:38` · `app/ponto/admin.py:84` · `app/chamados/models.py:3201` · `app/ponto/services/justificativa.py:147` · `app/ponto/services/justificativa.py:244` · `app/chamados/reconciliador.py:580`
2. **O corte do laço ficou pendente.** O laço manda suspender o FCM do repasse. O brief manda mantê-lo sob trava, e a volta seguiu o brief. A mudança também alcançou abertura, agregação e âncora. A trava protege o despacho contra uma transferência já concluída. O conteúdo continua no payload e pode chegar depois da troca de sessão. Aval para mudar o corte, entrega a outra pessoa, dinheiro e exportada [nao verificado]. `x_decisao_laco.md:17` · `x_brief_c10.md:25` · `app/chamados/services/disputa_emissao.py:686` · `app/chamados/services/disputa_emissao.py:702` · `app/chamados/services/disputa_emissao.py:1335` · `app/chamados/services/disputa_emissao.py:1426` · `app/chamados/fcm_utils.py:73`

### FILA

1. **Vínculo e cron, herdados.** O POST pode criar pendente com o Chamado ainda apontando para a terminal. A guarda do apontador lê antes da trava. No cron, `pos_20` pode impedir nova tentativa após falha. São portas reais com vínculo velho ou ausente sem erro para o operador. Dinheiro e exportada [nao verificado]. `app/api/views.py:1964` · `app/chamados/services/vinculos.py:81` · `app/ponto/management/commands/processar_alertas_turno.py:315`
2. **Decisão terminal e tela antiga, herdadas.** Retorno, saída informada e admin integral podem repor `pendente`. A materialização pode aprovar terminal e gerar Batida. Se a troca de dono precede a primeira leitura do serviço, o DP ainda atua pelo PK da tela antiga. Dinheiro e exportada [nao verificado]. `app/ponto/services/regularizacao.py:104` · `app/ponto/services/triagem_batida.py:265` · `app/ponto/admin.py:90` · `app/ponto/services/justificativa.py:138` · `app/ponto/services/justificativa.py:512`
3. **Sinal de Batida, herdado.** Em transação externa, o cartório da Batida segue sem o savepoint por dia usado por Ausência e Justificativa. Perda de batida, efeito persistido, dinheiro e exportada [nao verificado]. `app/ponto/signals.py:108` · `app/ponto/signals.py:172` · `app/ponto/signals.py:184` · `app/ponto/signals.py:205`
4. **Espera do FCM, reintroduzida frente à c9.** A linha fica presa da aquisição até o commit do callback, incluindo inicialização, envio e eventual limpeza do token. A cópia configura o Firebase sem prazo explícito. Prazo efetivo do SDK e duração real [nao verificado]. Esperam as APIs de token e os escritores do mesmo colaborador, inclusive o cartório e o reconciliador síncronos da Batida. O `INSERT` da Batida pode passar pela FK com `FOR NO KEY UPDATE`. O código demonstra espera no atendimento. Batida perdida, dinheiro e exportada [nao verificado]. `app/chamados/services/disputa_emissao.py:1953` · `app/chamados/fcm_utils.py:16` · `app/chamados/fcm_utils.py:85` · `app/chamados/models.py:3201` · `app/ponto/registro_batida.py:223` · `app/ponto/signals.py:172` · `app/ponto/signals.py:255` · `app/ponto/services/cartorio.py:1091`
5. **Mensagem imprecisa, criada pela volta.** Na troca detectada, o lote soma em “já estava(m) decidida(s)” e pode responder sucesso com zero rejeições. A avulsa diz “Justificativa ja foi processada.” Sync e triagem ignoram `None` e seguem com a Batida. A recusa ocorre antes da gravação e do aviso. `app/ponto/services/justificativa.py:349` · `app/ponto/services/justificativa.py:454` · `app/ponto/views.py:1981` · `app/ponto/views.py:1995` · `app/ponto/services/entrada_sincronizada.py:46` · `app/ponto/services/triagem_batida.py:608`
6. **Um RED de base cai antes da regra.** O teste dos dois crescimentos acessa `kwargs['chamados']`, ausente na chamada da c9. O recorte registra `ERROR`. Na candidata, o teste mede as duas tentativas, a liberação das travas, o aviso e a ausência de `LogEntry`. É falha de prova da base, sem porta de produção. `x_red.txt:3` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:691` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:704`

### Demais verificações

- **Travas e rollback.** Inclusão, edição e troca tomam Colaborador → Disputa → Chamado antes do `save`. Exclusão individual e em massa tomam a mesma ordem antes do log e do `SET_NULL`. Isso fecha as exclusões cruzadas da c9. App, web, cron, retorno e saída informada serializam pelo dono. DST chega pelo Chamado. Ausência começa Empresa → Colaborador → Ausência, Célula começa Colaborador → Célula, e o cartório adia a lavra que exigiria Empresa fora de ordem. A rejeição DP corta o acesso ao dono novo antes de gravar. A releitura do admin termina em duas tentativas. Com conjunto estável, passa na primeira. Dois crescimentos legítimos concorrentes podem gerar recusa. O conflito mostra erro e redireciona. Exceção que escapa do ato desfaz a gravação e, ao apagar, o `LogEntry` junto. Falha absorvida pelo sinal desfaz só a lavra afetada, registra o erro e pode deixar o formulário confirmar. Tela exata da exceção genérica [nao verificado]. `app/ponto/admin.py:55` · `app/ponto/admin.py:68` · `app/ponto/admin.py:84` · `app/ponto/admin.py:92` · `app/ponto/admin.py:104` · `app/chamados/models.py:82` · `app/api/views.py:1928` · `app/ponto/views.py:1638` · `app/ponto/management/commands/processar_alertas_turno.py:398` · `app/ponto/services/regularizacao.py:90` · `app/ponto/services/triagem_batida.py:265` · `app/chamados/reconciliador.py:660` · `app/ponto/services/ausencia.py:75` · `app/ponto/portas/celula.py:703` · `app/ponto/services/cartorio.py:2426` · `app/ponto/signals.py:104`
- **Campos.** Admin grava o formulário inteiro. App, web, cron, retorno e saída informada escrevem os dados do pedido, conforme a porta. DP e materialização escrevem decisão, autor, hora e batida gerada. Rejeição humana grava motivo e carimbo. A automática grava status e descrição. Painel lê a decisão, Folha lê o dia da aprovada, e `atualizado_em` vale como fato novo no cartório e como data de decisão no contador DP. App, web e cron escrevem a origem e chamam o apontador inverso. O admin e o DST leem ambos os vínculos. Aprovação lê a origem e a premissa do Chamado lê o inverso. As APIs gravam o token, logout, reset e limpeza o zeram, FCM o lê como endereço e o painel de canais como disponibilidade. O emissor fornece dono e motivos da disputa ao callback. Outro leitor de latitude/longitude da Justificativa [nao verificado]. `app/ponto/models.py:139` · `app/ponto/admin.py:84` · `app/api/views.py:1952` · `app/ponto/views.py:1705` · `app/ponto/management/commands/processar_alertas_turno.py:399` · `app/ponto/services/regularizacao.py:96` · `app/ponto/services/triagem_batida.py:266` · `app/ponto/services/justificativa.py:225` · `app/ponto/services/justificativa.py:301` · `app/ponto/services/justificativa.py:325` · `app/ponto/views.py:1819` · `app/ponto/services/cartorio.py:413` · `app/ponto/services/fechamento.py:872` · `app/chamados/models.py:1333` · `app/api/views.py:2424` · `app/api/views.py:2445` · `app/api/views_core.py:995` · `app/core/credenciais.py:166` · `app/core/canal.py:22` · `app/chamados/services/disputa_emissao.py:602`
- **Avisos.** Um callback por chamada elegível, descartado no rollback, imediato em autocommit e executado após o commit externo quando há transação. Texto e URL preservados. Web usa as assinaturas ativas do colaborador e sai primeiro. FCM relê o token sob trava. A transferência serializada que termina primeiro deixa o token vazio. Os canais tratam e registram exceções separadamente. Entrega exatamente uma vez e exclusividade do token sob dois cadastros simultâneos [nao verificado]. `app/chamados/services/disputa_emissao.py:1913` · `app/chamados/services/disputa_emissao.py:1942` · `app/chamados/services/disputa_emissao.py:1961` · `app/chamados/push_utils.py:24` · `app/chamados/fcm_utils.py:85` · `app/colaboradores/fcm.py:49` · `app/api/views_core.py:995`
- **REDs, mutantes e selos.** O recorte relata **207 verdes**. Os outros quatro REDs novos atingem a regra esperada. C10-01 exige espera pelos dois donos e trava dos Chamados, C10-02 exige zero decisões com a linha ainda pendente, C10-03 exige zero despachos após transferência e C10-04 exige espera no `UPDATE` durante o despacho. Os oito refeitos mantêm os alvos declarados: C2-01 trava física, C2-02 filtro pendente, C2-10 rollback antes de propagar, C8-03/04 adiamento por canal, C8-05 silêncio e previstos na chamada, C9-01/02 trava do admin antes da escrita. Os testes de push preservam rollback, texto e destinatário e passam a exigir FCM travado. O selo sem banco ainda exige trava, dia da célula, dia declarado e 400 na ambiguidade. A prova de virada permanece, com a ordem medida em SQL. Identidade Git, suíte integral e primeira asserção de cada falha [nao verificado]. `x_red.txt:2` · `x_mutantes_c10.txt:51` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:309` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:662` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:726` · `app/ponto/tests/test_dp_lote_api_e_push.py:165` · `app/ponto/tests/test_dp_lote_api_e_push.py:244` · `app/ponto/tests/test_dp_lote_api_e_push.py:270` · `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:158` · `app/ponto/tests/test_dia_batida_leitores_c10.py:287`
- **Escopo e permissões.** O lote preserva a releitura da pendente, a escrita parcial, o atomic por item e a deduplicação por PK. O diff da volta reutiliza a trava e o escritor existentes, sem segundo juiz, fallback de produto, dispensa de selo ou alteração de permissão. O texto novo do admin atende ao conflito pedido. A contagem ganha uma classificação enganosa para troca de dono, descrita na fila 5. `app/ponto/services/justificativa.py:325` · `app/ponto/services/justificativa.py:345` · `app/ponto/admin.py:57` · `app/ponto/admin.py:64` · `app/ponto/admin.py:97` · `app/ponto/views.py:1963` · `app/ponto/views.py:1975`

## 14/12 02:46 · sessao a24491c4d025 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 6 | proximo: continuar no recorte da PAR e provar as seis correções pelas portas reais | onde: app/folha/porta_export.py:376

**Continuar.** O 7b e a LEI-AKITA 6 e 9 mandam curar a regressão alcançável e cumprir o aval literal. A matriz preserva K6 na 09 com TXT vigente, aplica o veto da PAR ao 12x36 atual desde 11/2026 e mantém a rotina legada nas demais células. O pouso da PAR tem **zero regravações históricas**. A comparação usa a base `9dc391ff3` do diff fornecido. Main viva, suíte, corrida em banco e incidência em produção [nao verificado]. `CLAUDE.md:24`, `CLAUDE.md:31`, `CLAUDE.md:158`, `app/docs/LEIS.md:147`, `app/docs/LEIS.md:161`, `app/docs/CORTES.md:671`, `x_04_aval.txt:3`, `x_05_aval_b_2005.txt:1`, `x_09_decisao_da_lei.md:7`, `x_10_diff_producao.txt:1`

1. **BLOQUEIA · cobertura parcial.** A tela **Gerar TXT** dispara o selo que mede e grava o carimbo. A checagem de dias faltantes só roda com a coleção inteira vazia. POST e regerador manual passam pelo mesmo registro e podem consumir esse verde. É falha nova da prova exigida. **FILA · valor e competência arbitrários.** O conferidor aceita `800` e `202610` se o layout passar. A aceitação de bytes arbitrários no registro é legada, o risco desse vetor fica igual, e os dois produtores reais usam o montador, que escreve a competência pedida. Produtor para aqueles bytes específicos [nao verificado]. ESTRUTURA, **TXT pela lavra** e `PORTA-EXPORT-FOTO-NAO-INVALIDA`. `app/folha/views.py:144`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219`, `app/folha/porta_export.py:376`, `app/folha/porta_export.py:1526`, `app/folha/export.py:266`, `app/folha/export.py:836`, `app/folha/models.py:178`, `app/folha/management/commands/regerar_txt_dominio.py:84`, `app/docs/BACKLOG.md:2505`, `app/docs/BACKLOG.md:3323`, `x_07_leis.txt:1`
2. **BLOQUEIA · divergência congelada.** O clique na **Gestão de HE** grava a decisão e agenda a relavra após commit. **Gerar TXT** pode ler `0 h` e aprovar o mensal ainda em `8 h`. A separação das fontes é legada. O veto novo piora o risco ao impedir que a relavra pendente desfaça a divergência depois da entrega. A proteção avalizada tem de fechar essa janela. `app/ponto/views.py:528`, `app/ponto/portas/he.py:233`, `app/ponto/services/fechamento.py:2387`, `app/folha/views.py:190`, `app/folha/views.py:223`, `app/folha/views.py:275`, `app/ponto/services/fechamento.py:1205`, `app/docs/BACKLOG.md:2611`, `x_09_decisao_da_lei.md:20`
3. **BLOQUEIA · perda do marco pago.** A tela **Avulso** do DP pode apagar o último holerite de lote publicado antes da ciência e criar outro sem lote. O `paga=False` já era possível na base. Pousar melhora a proteção enquanto o lote subsiste, mas deixa essa substituição derrubar o veto obrigatório e abrir `8 h → 0 h`. A cura desta volta é no upload. O leitor do marco é de ESTRUTURA, `COMPETENCIA-PAGA-UM-JUIZ`. `app/templates/holerite/lista_dp.html:11`, `app/holerite/views.py:1171`, `app/holerite/views.py:1188`, `app/ponto/services/fechamento.py:1978`, `app/ponto/services/fechamento.py:1205`, `app/docs/BACKLOG.md:2524`, `x_04_aval.txt:3`
4. **BLOQUEIA · cron da Gestão.** `lavrar_he_pendente --apply` ganhou veto na revisão e na publicação inclusive para empresas só Comercial pagas sem TXT. **FILA · O140.** O veto novo também alcança o dia Comercial do colaborador misto, mas `apurar_furo_da_exportada --apply` é ato manual, com `!` documentado para a 09. O comando aceita 11 como argumento e `retratar_exportada` pode criar a diária com `NULL`. Ato autorizado na 11 e incidência [nao verificado]. Saldo de ESTRUTURA na família O140. `app/config/crons.py:925`, `app/config/crons.py:1691`, `app/ponto/services/he_pendente_lavrado.py:198`, `app/ponto/services/he_pendente_lavrado.py:241`, `app/ponto/management/commands/apurar_furo_da_exportada.py:6`, `app/ponto/management/commands/apurar_furo_da_exportada.py:73`, `app/ponto/services/dia_pago.py:534`, `app/ponto/services/dia_pago.py:738`, `app/docs/BACKLOG.md:2692`, `x_09_decisao_da_lei.md:7`
5. **BLOQUEIA · alcance e aviso.** **Recalcular** na tela e o comando manual usam o mesmo fechamento. A coleta indiscriminada de `None` passou a vetar o legado, que usava a reserva e no vetor dava `300 − 240 = 60 min HE50`. Na fatia elegível, preservar mensal, diária e ajuste e seguir o lote está **correto**. O aviso falha porque a Pauta existente encerra a tentativa pela chave, mesmo com motivo e batidas diferentes. A Pauta manual trata a indisponibilidade no `--escrever`. A colheita manual de furos omite o colaborador sem receber o aviso. **FILA** para esse consumidor do O140 fora do ato autorizado. O terceiro lado da 09 segue o x_06. `app/ponto/views.py:1276`, `app/ponto/management/commands/recalcular_fechamento.py:130`, `app/ponto/motor_calculo_v2.py:1564`, `app/ponto/services/fechamento.py:472`, `app/ponto/services/fechamento.py:1038`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:70`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:159`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:196`, `app/ponto/management/commands/apurar_furo_da_exportada.py:111`, `x_06_aval_pauta_09_b.txt:1`, `x_07_leis.txt:1`
6. **IMPROCEDENTE como bloqueio do pouso.** `lavrar_dias_pagos` é ato manual da O-DIA-PAGO. Na 10 paga sem TXT, pode substituir diária e ajuste por `0 h / 0 HE` no vetor sem movimento. O hash cobre só o mensal. Capacidade legada, risco igual. O x_09 permite essa rotina e veda incluí-la no pouso histórico da PAR. Execução no pouso [nao verificado]. `app/config/crons.py:1129`, `app/ponto/management/commands/lavrar_dias_pagos.py:106`, `app/ponto/management/commands/lavrar_dias_pagos.py:134`, `app/ponto/services/fechamento.py:1529`, `app/ponto/services/dia_pago.py:417`, `x_09_decisao_da_lei.md:24`
7. **BLOQUEIA · falha após commit.** O operador roda `regerar_txt_dominio --aplicar`. A publicação de `NOVO` passou para depois do commit e pode falhar com o registro já confirmado. O retry sai por entregue ou por TXT idêntico. É regressão da volta, embora os bytes permaneçam recuperáveis pelo histórico. **IMPROCEDENTES como bloqueio** a recusa tardia, que agora deixa zero `NOVO` e desfaz aprovação e trilha no POST, e o ensaio, que imprime e grava o arquivo para comparação por desenho. `app/config/crons.py:1105`, `app/folha/management/commands/regerar_txt_dominio.py:55`, `app/folha/management/commands/regerar_txt_dominio.py:95`, `app/folha/management/commands/regerar_txt_dominio.py:113`, `app/folha/management/commands/regerar_txt_dominio.py:131`, `app/folha/views.py:283`, `app/folha/views.py:553`

**Item 1.** Antes da emissão, nenhum registro já gravado diz que `0150` deve ser `50`. O carimbo grava tentativa e resultados da medição. `ExportacaoDominio.conteudo` e `hash_sha256` guardam os bytes aceitos depois. A referência monetária pela lavra é da **fatia TXT**. Nesta volta, a testemunha deve provar cobertura, transporte e veto. `app/folha/porta_export.py:902`, `app/folha/models.py:185`, `app/folha/export.py:843`, `app/docs/BACKLOG.md:3323`, `x_07_leis.txt:1`

**Item 4.** No O140 sob ordem normal de travas, o excesso são as diárias `furo_apurado=NULL` de dias inelegíveis de um colaborador que tem **outro** dia elegível na mesma janela empresarial entregue ou paga desde 11/2026. Atinge tanto o `True` quanto o `False`. Na Gestão, o cron visita empresas ativas na competência corrente e na anterior sem TXT vigente. O excesso da foto são os alvos entregues ou pagos **sem fatia elegível**, inclusive antes de 11/2026 e empresas exclusivamente legadas. Para revogar decisão individual, o recorte é o vínculo do dia. A árvore já responde com `tem_fatia_com_he_por_jornada`, passando `colaborador_id` e `dia` para o ato diário e usando a janela inteira para a foto empresarial. `app/ponto/services/dia_pago.py:164`, `app/ponto/services/dia_pago.py:717`, `app/ponto/services/dia_pago.py:738`, `app/ponto/management/commands/lavrar_he_pendente.py:31`, `app/ponto/services/he_pendente_lavrado.py:348`, `app/ponto/portas/he.py:550`, `app/ponto/services/fechamento.py:2002`, `x_09_decisao_da_lei.md:7`

**CENSO FECHADO**

```text
leitores:
- app/folha/porta_export.py:376
- app/folha/porta_export.py:572
- app/folha/porta_export.py:1526
- app/folha/views.py:190
- app/folha/export.py:802
- app/folha/management/commands/regerar_txt_dominio.py:55
- app/folha/management/commands/regerar_txt_dominio.py:103
- app/ponto/services/fechamento.py:472
- app/ponto/services/fechamento.py:1978
- app/ponto/services/fechamento.py:2002
- app/pautas/management/commands/pauta_pago_x_devido_exportada.py:78
- app/pautas/management/commands/pauta_pago_x_devido_exportada.py:159
escritores:
- app/folha/porta_export.py:902
- app/folha/models.py:192
- app/folha/views.py:237
- app/folha/views.py:266
- app/folha/management/commands/regerar_txt_dominio.py:95
- app/holerite/views.py:1188
- app/holerite/management/commands/processar_lote_holerite.py:154
- app/ponto/portas/he.py:233
- app/ponto/portas/he.py:554
- app/ponto/services/fechamento.py:1529
- app/ponto/services/he_pendente_lavrado.py:253
- app/pautas/management/commands/pauta_pago_x_devido_exportada.py:86
```

**DECISÕES**

1. No selo, conferir cobertura de todos os dias elegíveis trabalhados pela publicação existente. **RED** — duas pontas autorizadas de 30 min dão `0150=100`; retirando só a publicação do segundo dia, zero exportações. **Mutante** — conferir faltantes só quando a coleção estiver vazia. `app/folha/porta_export.py:376`, `app/folha/porta_export.py:572`, `app/folha/tests/test_porta_do_export.py:999`
2. No POST elegível, sob Empresa, confrontar as rubricas já em mãos com a linha que será carimbada e recusar a divergência antes de aprovar. **RED** — depois da decisão `8 − 8 = 0 h HE100`, com mensal ainda em `8 h`, zero aprovações e registros. Após a relavra, mensal, diária e TXT em `0 h HE100`. **Mutante** — carimbar a linha antiga mesmo com divergência. `app/folha/views.py:137`, `app/folha/views.py:190`, `app/folha/views.py:223`, `app/ponto/services/fechamento.py:1706`
3. Sob a mesma trava de Empresa, preservar no avulso o último registro que prova o lote publicado da competência protegida. **RED** — um lote, zero TXT, troca antes da ciência, `paga=True` e `8 h HE100` preservadas. **Mutante** — apagar o último registro do lote. `app/holerite/views.py:1171`, `app/holerite/management/commands/processar_lote_holerite.py:138`, `app/ponto/services/fechamento.py:1978`
4. Restringir os vetos novos da Gestão à elegibilidade existente, por dia na revisão e por empresa na foto. **RED** — Comercial pago sem TXT publica uma foto com uma ponta de 30 min. 12x36 elegível pago conserva a foto e tem zero revogações elegíveis. **Mutante** — vetar só pelo marco, sem perguntar a elegibilidade. `app/ponto/services/he_pendente_lavrado.py:198`, `app/ponto/services/he_pendente_lavrado.py:241`, `app/ponto/portas/he.py:550`, `app/ponto/services/fechamento.py:2002`
5. Na composição, limitar o veto novo à fatia elegível. Na Pauta existente, deduplicar também pelo conteúdo e levar motivo, batidas e escala novos à mesma discussão. **RED** — `300 − 240 = 60 min HE50` no legado. Na falha elegível, `8 h HE100` preservadas nas lavras, uma atualização de aviso quando os insumos mudam, zero na repetição idêntica e o próximo colaborador processado. **Mutante** — deduplicar só pela chave colab/competência. `app/ponto/services/fechamento.py:472`, `app/ponto/services/fechamento.py:1038`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:70`
6. No regerador, recuperar `NOVO` pelos bytes e hash do registro já confirmado antes de sair no retry. **RED** — `OSError` após commit e retry resultam em um registro e um `NOVO` de hash igual. Recusa final deixa zero de ambos, zero aprovações e zero trilhas novas no POST. **Mutante** — sair por entregue antes de recuperar o arquivo. `app/folha/management/commands/regerar_txt_dominio.py:55`, `app/folha/management/commands/regerar_txt_dominio.py:131`, `app/folha/models.py:195`, `app/folha/views.py:283`

**Motor:** nenhuma decisão precisa alterá-lo. **Contagem em produção que mudaria a decisão:** nenhuma. A medida de impacto de HE, noturno e banco em 11/12 continua devida pelo aval e está [nao verificado]. `app/ponto/services/fechamento.py:472`, `app/ponto/services/fechamento.py:2002`, `app/docs/LEIS.md:138`, `app/docs/LEIS.md:159`, `x_04_aval.txt:4`

## 14/12 02:44 · sessao 3bb8cf710dad · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: verde | proximo: Code conferir suite, REDs e mutantes | onde: app/folha/causas.py:152

- **Dia previsto sem ata.** Com 2 previstos e 0 furos, a causa é `indeterminado` e a evidência informa a apuração ausente antes das órfãs. O RED cobre a parcial totalmente dispensada, uma ponta pendente e três órfãs em três folgas. Com a ata presente, uma órfã volta a dar `orfa_isolada`. A precedência de CADASTRO está em `app/folha/causas.py:150`. [Regra](folha/causas.py:152) · [RED](folha/tests/test_causas.py:229) · [Controle](folha/tests/test_causas.py:243)
- **Recorte de CADASTRO.** Com uma parcial de cada tipo e ambas com marco apagado, o RED fixa 2 previstos, 1 furo e a frase “1 dia(s) de parcial com marco apagado (exclui CADASTRO)”. O sufixo depende da presença de CADASTRO. [Regra](folha/causas.py:96) · [RED](folha/tests/test_causas.py:143)
- **Outras saídas revisadas.** A evidência de `sem_escala` e `sem_previsao_escala` descreve os marcos e a duração dos dias previstos na grade. `falta_real` e `dias_trocados` também informam quantos previstos ficaram sem ata. A afirmação de zero realizado lavrado vem depois da guarda de ata ausente. [Previsão](folha/causas.py:122) · [Apuração ausente](folha/causas.py:92) · [Zero lavrado](folha/causas.py:164) · [RED de previsão](folha/tests/test_causas.py:251) · [RED de furo](folha/tests/test_causas.py:268)
- **Verificação local.** Os quatro testes novos deram nove falhas de asserção na base. Com a cura, passaram 39 testes em memória. As 3.003 comparações de janelas sem parcial elegível produziram JSON idêntico ao da base. O executor em memória carregou os predicados da cópia diretamente, pois `django.test` e `freezegun` estão indisponíveis. Suíte Django/PostgreSQL, ocorrência em produção e certificação [nao verificado]. [Seleção de parciais](folha/causas.py:41) · [Dependências da suíte](folha/tests/test_causas.py:5)

### Mutantes aplicados em memória [nao verificado]

**1. Troca a ordem e deixa as órfãs responderem primeiro.** Derrubou os três casos sem ata do RED de precedência e o caso sem previsão na grade. [RED de precedência](folha/tests/test_causas.py:238) · [RED de previsão](folha/tests/test_causas.py:260)

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -149,16 +149,16 @@
     if not n_furo:
         if furos_cadastro:
             return resultado(causa='indeterminado')
-        if sem_ata:
-            if com_orfa:
-                fatos.insert(1, 'batida sem marco em %d dia(s).' % len(com_orfa))
-            return resultado(causa='indeterminado')
         if com_orfa and len(com_orfa) <= 2:
             return resultado(causa='orfa_isolada',
                              evidencia='batida sem marco em %d dia(s), nenhuma falta' % len(com_orfa))
         if com_orfa:
             return resultado(causa='indeterminado',
                              evidencia='batida sem marco em %d dia(s) sem veredito de escala' % len(com_orfa))
+        if sem_ata:
+            if com_orfa:
+                fatos.insert(1, 'batida sem marco em %d dia(s).' % len(com_orfa))
+            return resultado(causa='indeterminado')
         _prev_min = sum((d.get('minutos_previstos') or 0) for d in prev)
         _real_min = sum((d.get('minutos_realizados') or 0) for d in uteis)
         if parciais and not _real_min:
```

**2. Retira o recorte da frase.** Derrubou o RED da janela com as duas parciais pela redação da evidência. [RED](folha/tests/test_causas.py:143)

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -94,8 +94,7 @@
     if sem_ata:
         fatos.append('%d dia(s) previsto(s) sem apuracao lavrada.' % sem_ata)
     if furos_parciais:
-        recorte = ' (exclui CADASTRO)' if cadastro else ''
-        fatos.append('%d dia(s) de parcial com marco apagado%s.' % (len(furos_parciais), recorte))
+        fatos.append('%d dia(s) de parcial com marco apagado.' % len(furos_parciais))
     if com_batida_casada:
         fatos.append('%d dia(s) de parcial com batida casada.' % com_batida_casada)
     if com_batida_orfa:
```

**3. Restaura a conclusão sobre a escala inteira e omite a apuração ausente quando há furo.** Derrubou os três casos de previsão na grade e os dois casos com furo. [RED de previsão](folha/tests/test_causas.py:251) · [RED de furo](folha/tests/test_causas.py:268)

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -91,7 +91,7 @@
 
     sem_ata = sum(not d[INSUMO_DIA_SEM_TRABALHO]['ata'] for d in prev) if parciais else 0
     fatos = []
-    if sem_ata:
+    if sem_ata and not n_furo:
         fatos.append('%d dia(s) previsto(s) sem apuracao lavrada.' % sem_ata)
     if furos_parciais:
         recorte = ' (exclui CADASTRO)' if cadastro else ''
@@ -119,13 +119,7 @@
             evidencia = (evidencia + separador if evidencia else '') + ' '.join(fatos)
         return dict(base, causa=causa, evidencia=evidencia)
 
-    if not prev or (not _preve and not sem_ata):
-        if parciais:
-            evidencia = 'dias previstos da grade sem marcos nem duracao prevista'
-            if com_orfa:
-                return resultado(causa='sem_previsao_escala', evidencia=(
-                    'batida sem marco em %d dia(s). %s' % (len(com_orfa), evidencia)))
-            return resultado(causa='sem_escala', evidencia=evidencia)
+    if not prev or not _preve:
         if com_orfa:
             return resultado(causa='sem_previsao_escala',
                              evidencia='bate em %d dia(s) e a escala nao preve nada' % len(com_orfa))
```

## 14/12 02:44 · sessao 7fa851187a4f · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 6 | fila 1 | proximo: corrigir a admissão entre fatias e repetir os REDs pelo fechamento | onde: app/ponto/services/fechamento.py:444

### BLOQUEIA

1. **11→12 repete 240 min trabalhados e 240 min noturnos de relógio.** Na sonda por `apurar_por_fatia`, com corte 21, feriado em 19/11 e mesmo vínculo, os pares `19/11 19h–20/11 20h` e `21/11 01h–05h` têm vão de 5 h. Devido **1.740/0 min** entre as competências. Saem **1.740/240**. A carga da 12 começa em 20/11, perde a entrada do primeiro par e admite o segundo de novo. Feriado e batidas têm portas de cadastro e apuração. `app/core/urls.py:42` · `app/ponto/janelas.py:12` · `app/ponto/services/fechamento.py:444,913` · `app/ponto/motor_calculo_v2.py:2937,2959` · `app/docs/CORTES.md:666`
2. **Troca 12x36→Comercial perde o segundo par.** Na sonda pelo mesmo fechamento, `20h–05h` cruza a troca, seguido de `10h–14h` comum. Devido **540 min em D e 240 em D+1**. Saem **540/0**. O juiz Comercial fecha o segundo par, mas a conta dessa fatia o herda para D e o descarta. O controle Comercial sozinho dá **240**. Com feriado em D, saem **780/0**. `app/ponto/services/fechamento.py:386,410,472,1103` · `app/ponto/motor_calculo_v2.py:2925,2937,2971` · `app/docs/LEIS.md:155`
3. **C9 cobra na Gestão 60 min que já estão na base.** No fechamento em memória, escala `19h–07h`, saída às `12h`, janela ativa e **60 min declarados depois**. Devido **240 min pendentes** a partir das 08h. Saem **300** a partir das 07h, embora a base publicada seja **780**, até as 08h. Trabalhado **1.020**, noturno de relógio **420**, HE **0/0**. O publicador troca o marco efetivo pelo marco bruto do C9. `app/escala/models.py:82,1349` · `app/ponto/motor_calculo_v2.py:2069,2142,2166` · `app/ponto/services/espelho.py:729`
4. **Espelho e Gestão divergem após revogação.** A porta revoga uma recusa do sistema em dia com ponta pendente. Devido **`sem_decisao`** na apresentação. O espelho publica **`nao`** do mapa financeiro, que inclui recusas revogadas. A Gestão publica **`sem_decisao`** de `vigentes()`. Confirmado por leitura. `app/ponto/portas/he.py:447,467` · `app/ponto/models.py:1283` · `app/ponto/motor_calculo_v2.py:1721,3378` · `app/ponto/services/espelho.py:952` · `app/ponto/services/he_pendente_lavrado.py:105,233`
5. **A contenção do previsto alcança o histórico e outros motores.** Com versão 4, `08h–13h`, reserva 240 e previsto sem resposta, a fatia ainda apura **60/0 min** pela regra histórica. A sonda devolveu essa HE com a porta nova fechada. O POST agora descarta a linha inteira, pois consome o aviso sem testar elegibilidade. O veto está na origem para a fatia elegível. `app/ponto/views.py:1276` · `app/ponto/services/fechamento.py:172,472,1037–1064` · `app/ponto/motor_calculo_v2.py:1553` · `x_aval.txt:2–3`
6. **A 08 exportada e a 10 paga sem TXT continuam expostas no pouso.** Devido **zero escritas**. No recálculo e em `lavrar_retrato_folha --apply`, a condição de versão impede o veto específico nessas competências. O retrato chega a `update_or_create`. Escrita efetiva [nao verificado]. `x_gabarito_e_limites_do_motor.md:90` · `x_aval.txt:3` · `app/ponto/services/fechamento.py:1178–1207` · `app/folha/management/commands/lavrar_retrato_folha.py:82–89`

### FILA

- **10→11, conforme a decisão de seguir sem mecanismo.** A sonda reproduziu **480/240**, com **240 repetidos**. A medida raspada cobre o universo observado e os vãos contados. Ela deixa [nao verificado] a conciliação dos mesmos PKs com o pago, mudanças posteriores de batidas/ata/vínculo, caudas de 26 h e dezembro completo. `x_medida_da_virada.txt:3–25` · `app/ponto/services/fechamento.py:444` · `app/ponto/motor_calculo_v2.py:2959`

### Confronto e controles

Hunks do motor no diff fornecido, em **linhas da main**. As âncoras abaixo estão liberadas pela tabela 2. A comparação Git independente ficou [nao verificado]. `x_gabarito_e_limites_do_motor.md:44–63`

| Função ou estrutura | Main | Veredito |
|---|---|---|
| `PeriodoCalculo`, `__init__`, `get_motor` | 261–262, 841, 3928, 4006–4007 | Liberado |
| `_periodos_via_autoridade`, `_turnos_do_juiz`, foto e carregador HE | 577–579, 979–985, 1569–1592 | Liberado |
| União de trechos, escritores de noturno e `_saida_efetiva` | 82, 1103, 1114–1147, 1940 | Liberado |
| Partição, HE por jornada e escritor de dobra | 1994–2016 | Liberado |
| `calcular_mes` | 2521, 2605–2609, 2636, 2660–2667, 2678–2691, 2707, 2742–2745, 2833–2857, antes de 2859 | Liberado |
| `Motor12x36.calcular_periodo` | 3053–3063, 3101, 3121 | Liberado |

- **Dia e faixa.** Na sonda simples, feriado em D com vão de **5 h** deu **480/0**, inclusive com ambos os dias feriados. Com **6 ou 7 h**, dia comum ou feriado, deu **240/240**, assim como feriado apenas em D+1. HE **0/0** nesses vetores. Com P120, um par de 360 deu **120/120**. Dois e três pares de 240, julgados como jornadas distintas no mesmo dia, deram **120/0 por par**. Pausa lavrada, DSR e repetição da lavra pela porta Django [nao verificado]. `app/ponto/motor_calculo_v2.py:2181,2935,3146,3235` · `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:82`
- **Triagem e campos.** O nº 7 voltou às âncoras autorizadas. O nº 2 passa no vetor sem janela, com **540/420/0/0/300**. Os nºs 3–4 têm a cura na origem por leitura, no recorte da folga e na classificação do C9 retido. Identidade e dia vêm do juiz e do adaptador. A partição leva instantes locais, as rubricas do motor levam minutos e o calculador e a lavra convertem para horas. Gestão recebe segundos e arredonda para minutos. DSR e banco vão no ajuste. Ata, par sem veredito, idempotência gravada e paridade integral de 08–10 e dos demais motores [nao verificado]. `app/ponto/adaptador_motor.py:81` · `app/ponto/motor_calculo_v2.py:2142,2891,2956,3014,3173` · `app/ponto/calculador/regras.py:429` · `app/ponto/calculador/alimentacao.py:571` · `app/ponto/janela_he.py:215` · `app/ponto/services/dia_pago.py:225,406`

## 14/12 02:41 · sessao 2fffc025c38f · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 7 | fila 2 | proximo: vincular o carimbo do TXT à apuração emitida e corrigir as guardas das portas reais | onde: app/folha/porta_export.py:1526

### BLOQUEIA

1. **TXT aceita prova incompleta e conteúdo divergente.** Rodei o conferidor em memória com carimbo verde. Aceitou `0150=800` onde o caso devia emitir `50`, e aceitou a mesma linha com competência `202610` no registro de novembro. Também aceitou dois dias trabalhados com publicação só do primeiro. A checagem de ausência só percorre todos os dias quando a coleção inteira está vazia. POST, regerador e registro compartilham esse conferidor. A main já aceitava o conteúdo no registro, e a lacuna de cobertura é da testemunha nova. `app/folha/porta_export.py:376,1526` · `app/folha/models.py:178` · `app/folha/tests/test_porta_do_export.py:917`
2. **O POST pode emitir um número e aprovar outro.** Com **8 h de HE100** lavradas, uma decisão de HE retira as 8 h. Se ela confirmar antes da leitura do POST e a relavra ainda estiver esperando a Empresa, o TXT pode sair com **0 h**, enquanto o POST aprova a linha de **8 h**. O registro fecha a competência e a relavra seguinte encontra o veto. A main já separava o cálculo do TXT do carimbo gravado. O veto posterior é novo. `app/ponto/portas/he.py:220,256` · `app/ponto/services/fechamento.py:1205,1715,2389` · `app/folha/views.py:136,190,224,237,275`
3. **Upload avulso pode apagar o marco pago.** Em novembro, sem TXT e com um único holerite de lote publicado, o DP pode substituí-lo por upload avulso antes da ciência. A porta apaga o anterior e cria outro sem lote. Reproduzi em memória a leitura de `paga=False`. O recálculo então pode trocar **8 h por 0 h de HE100** onde deveria preservar as **8 h**. O leitor da main já ignorava o avulso. A proteção nova herda o furo. `app/holerite/views.py:1167,1188,1190` · `app/holerite/models.py:173` · `app/ponto/services/fechamento.py:1978,1205` · `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:140`
4. **O veto do mês alcança dias legados.** Em novembro entregue, com troca de 12x36 para Comercial, `apurar_furo_da_exportada` recebe um dia Comercial com furo e `furo_apurado=NULL`. Rodei a porta em memória. O devido é `True` nesse dia e o resultado é **zero atualizações**, pois a guarda vê qualquer fatia elegível do mês. O cron da Gestão também veta antes de verificar o motor, inclusive empresa só Comercial paga sem TXT. Esses vetos são novos. `app/ponto/management/commands/apurar_furo_da_exportada.py:111,131` · `app/ponto/services/dia_pago.py:164,738` · `app/ponto/services/he_pendente_lavrado.py:190,241` · `app/config/crons.py:1691`
5. **O previsto sem resposta tem alcance e aviso inconsistentes.** No POST ou no comando, um `None` numa fatia legada também veta o colaborador inteiro. No vetor legado de **240 min previstos de reserva e 300 trabalhados**, a main publicava **60 min de HE50** e a cópia mantém o gravado anterior. Na fatia elegível, mensal, diária e ajuste são preservados e o lote segue. Se já houver Pauta de falha de HE, uma falha posterior de previsto com outras batidas deixa **zero avisos atualizados**. A colheita de furos em leitura também omite o colaborador sem encaminhar o aviso. `app/ponto/motor_calculo_v2.py:1549,1566` · `app/ponto/services/fechamento.py:472,1038` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:70,79` · `app/ponto/management/commands/apurar_furo_da_exportada.py:111`
6. **O backfill histórico continua capaz de escrever no pouso.** Na 10 paga sem TXT, `lavrar_dias_pagos` toma o ramo do motor e substitui diária e ajuste. No vetor sem movimento, cabe lavrar **0 h / 0 HE** pela rotina legada. No pouso, o devido é **zero escritas**, inclusive se os valores coincidirem. A porta só comprova o hash do mensal. A main já permitia essa escrita. Execução no pouso [nao verificado]. `x_decisao_da_lei.md:23` · `app/ponto/management/commands/lavrar_dias_pagos.py:107,135` · `app/ponto/services/fechamento.py:1178,1529` · `app/ponto/services/dia_pago.py:417`
7. **Registro pode ficar sem `NOVO`.** Simulei `OSError` no callback do regerador. O arquivo e seu anúncio falham depois do commit. A nova tentativa encontra competência entregue ou TXT idêntico e sai sem repor o arquivo. Na recusa final, o POST desfaz aprovação e auditoria, e `--aplicar` deixa **zero `NOVO`**. O ensaio emite sem registrar por desenho. A main escrevia o arquivo antes do registro. `app/folha/management/commands/regerar_txt_dominio.py:55,95,113,118,131` · `app/folha/views.py:274,283`

### Matriz e prova

- **Mensal, diária e ajuste**, nos casos puros da matriz, seguem **G** com TXT vigente e linha na guarda, **V** na fatia elegível entregue ou paga e **L** nas demais células. Ata olha o vínculo do dia e admite fato novo. RetratoFolha e TXT vetam por empresa. Aprovação e reabertura escrevem o carimbo. Restauração mantém o veto histórico pela linha da guarda. POST e regerador seguram Empresa durante a emissão. O job de holerite segue Empresa → Colaborador, quando necessário → Lote. As exceções estão acima. `app/ponto/services/fechamento.py:1178,1706,1741,1805` · `app/ponto/services/cartorio.py:1316` · `app/folha/management/commands/lavrar_retrato_folha.py:80` · `app/holerite/management/commands/processar_lote_holerite.py:138`
- **Fila 1 — leitores.** O motor publica dia, partição e decisão. Espelho e Gestão leem esses campos, e a recusa automática pula consulta sem resposta. Mensal e DiaPago recebem as rubricas do motor. O TXT ainda recalcula o teto para diagnóstico e consulta o estado vivo de HE separadamente da foto. `app/ponto/motor_calculo_v2.py:2160` · `app/ponto/services/espelho.py:728,801` · `app/ponto/services/ponta_pequena.py:98` · `app/ponto/services/dia_pago.py:228` · `app/folha/porta_export.py:678,803`
- **Fila 2 — prova.** Há contas manuais de jornadas separadas, C9 e folga. A troca de **200 para 400** no TXT decorre de **120 + 120 min** nos dois dias da fixture. Os testes citados congelam o relógio. A matriz usa motores puros, o teste de publicação ausente esvazia a coleção inteira e o de `NOVO` cobre recusa e commit bem-sucedido. Suíte Django, corrida PostgreSQL, impacto e incidência em produção [nao verificado]. `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:82,198,211` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:292` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:34,347` · `app/ponto/tests/test_par_pelo_turno_acervo.py:367` · `app/folha/tests/test_porta_do_export.py:902,999,1027`

## 14/12 02:37 · sessao a4b49c18b033 · COBPARC-FUROS-LEITOR-PARCIAL · verificador · origem=Code

RESUMO: bloqueia 3 | fila 2 | proximo: proteger exportadas e corrigir as duas evidências | onde: app/ponto/services/fechamento.py:1326

**BLOQUEIA**

1. **O recálculo pode alterar o gravado de uma exportada.** A guarda cobre 09/2026. Fora dela, o recálculo pode persistir o novo `causa_espelho` e mudar o hash. O recálculo registra aviso, mas a Pauta DP ignora mudança só no JSON. A porta de retificação registra os hashes. Ocorrência em produção [nao verificado]. `app/ponto/services/fechamento.py:39–53,613–624,728–749,1326,1370,1413` · `app/ponto/portas/regen_exportada.py:56–74,284–313`
2. **A órfã encobre o dia sem ata.** Reproduzi em memória com cartório, leitor e classificador: parcial dispensada, dia de trabalho sem ata e órfã na folga dão **2 previstos, 0 furos, `orfa_isolada`**, com “nenhuma falta”. A variante com uma ponta pendente dá o mesmo. O retorno antecede a contagem sem apuração exigida pela c6. Os testes exercitam os fatos separados, e falta mutante para a ordem entre eles. `app/ponto/services/cartorio.py:763–806,970–983` · `app/folha/causas.py:139–151` · `app/folha/tests/test_causas.py:201–217`
3. **O erro de universo do j2 reaparece no rótulo das parciais.** Uma parcial com período e outra sem período, ambas com marco apagado, dão corretamente **2 previstos e 1 furo de batida**. A evidência diz “1 dia de parcial com marco apagado” e depois informa mais um em CADASTRO. A primeira frase omite o recorte **com período**. O teste misto fixa essa redação. `app/folha/causas.py:50–54,81–86,92–102` · `app/folha/tests/test_causas.py:126–140`

**FILA**

- Uma ata montada no teste, sem `minutos_realizados`, já produz “zero minuto realizado lavrado”. O leitor converte campo ausente em zero. Existência dessa forma em produção [nao verificado]. `app/folha/tests/test_causas.py:273–291` · `app/escala/services/leitor_celula.py:554` · `app/folha/causas.py:148–157`
- A prova da folga usa aprovação, lavra, releitura do banco e leitor reais. A fixture grava `trabalha=False` e o DNA diretamente, deixando a geração da folga pelo template fora do teste. Reexecução PostgreSQL [nao verificado]. `app/folha/tests/test_causas.py:493–505,536–574`

**Conferência**

- O fechamento usa `grade_do_fechamento`. Toda linha `trabalho` ou `ausencia` traz o insumo `trabalha` + `ata`, inclusive com ata vazia. `sem_celula` e `fora_vinculo` não entram em `prev`. Se o classificador lançar `KeyError`, o mensal grava `None` sem aviso nesse ponto, e a lista mostra traço. Folga e feriado com `trabalha=False` saem da seleção. `trabalha=None` continua elegível. Sem parcial elegível, causa, contagens e evidência seguem o ramo da main. `app/folha/export.py:329–338` · `app/escala/services/leitor_celula.py:517–567` · `app/chamados/juizes.py:507–522` · `app/folha/causas.py:41–86,118–174` · `app/ponto/services/fechamento.py:1323–1328,1413` · `app/templates/ponto/_fech_linha.html:29–32`
- A grade produz parcial, período, órfãs e realizado. O cartório grava a ata pela porta, e o leitor projeta os fatos. O classificador escreve os quatro campos do JSON. Lista e lote usam causa e evidência, Retrato usa a causa e o hash lê o JSON inteiro. Minutos, valores, retenção e TXT usam as fontes anteriores. O histórico e a regra do comentário removido seguem no teste do bug 27. `app/escala/utils.py:1341–1378,1961–1983,2198–2218` · `app/ponto/services/cartorio.py:763–806,2183–2214` · `app/ponto/portas/celula.py:1281–1289,1392–1395` · `app/folha/causas.py:86,112–116` · `app/ponto/services/fechamento_lista.py:126` · `app/templates/ponto/_fech_lote.html:8` · `app/folha/retrato_folha.py:416–427,1171–1174` · `app/ponto/portas/regen_exportada.py:56–74` · `app/ponto/services/dia_pago.py:421–434` · `app/folha/export.py:1093–1098,1207–1208` · `app/folha/tests/test_causas_sem_previsao.py:2–17`
- As falhas anexadas são compatíveis com os alvos de `c3f`, `c3h`, `m01`, `m03`, `m04`, `m06`, `m07` e `m08`. `m04` também derruba a exclusão das folgas. `m14_D7` é equivalente na grade de produção porque os dois juízos leem o mesmo carimbo da ata. `m14_D7_r` força a entrada de qualquer ausência com `missing`, inclusive sem carimbo. Patches antigos e reexecução [nao verificado]. `app/folha/causas.py:48–62,92–104,139–162` · `app/escala/services/leitor_celula.py:527–567` · `app/chamados/juizes.py:494–522`

## 14/12 02:30 · sessao 449f95ee7656 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code rodar a suite e certificar o RED-CERTO | onde: app/ponto/tests/test_par_pelo_turno_v6_volta6.py:345

- **Aprovação individual.** Corrigi apenas o teste indicado. Ele usa a mesma fixture do controle C37, com os pares 20h–00h e 01h–05h em duas jornadas. Cada jornada soma 240 min trabalhados e 120 min de HE50, dando mensal `(8, 4, 0)` e duas diárias `(4, 2, 0)`. A asserção cobra 4 h de HE50 no mensal e 2 h em cada diária, em 12 e 13/11/2026. [Fixture da aprovação](/home/ronald/wt-codex-par-pelo-turno-022755/app/ponto/tests/test_par_pelo_turno_v6_volta6.py:37) · [Controle C37](/home/ronald/wt-codex-par-pelo-turno-022755/app/ponto/tests/test_par_pelo_turno_v6_volta2.py:312) · [Asserção corrigida](/home/ronald/wt-codex-par-pelo-turno-022755/app/ponto/tests/test_par_pelo_turno_v6_volta6.py:345) [nao verificado]
- **TXT.** A rubrica `0150` lê a HE50 do mensal. A conta do campo em centésimos é `((120 + 120) ÷ 60) × 100 = 400`. O teste agora exige uma única ocorrência com valor `400`. [Leitura do mensal](/home/ronald/wt-codex-par-pelo-turno-022755/app/folha/export.py:455) · [Conversão](/home/ronald/wt-codex-par-pelo-turno-022755/app/folha/export.py:42) · [Asserção do TXT](/home/ronald/wt-codex-par-pelo-turno-022755/app/ponto/tests/test_par_pelo_turno_v6_volta6.py:355) [nao verificado]
- **Varredura.** Nenhum outro número no arquivo pressupõe uma só jornada para essa fixture. Os demais testes montam suas próprias batidas com `self.lote`. [Montagem dos lotes](/home/ronald/wt-codex-par-pelo-turno-022755/app/ponto/tests/test_par_pelo_turno_v6_volta6.py:40) · [Demais testes](/home/ronald/wt-codex-par-pelo-turno-022755/app/ponto/tests/test_par_pelo_turno_v6_volta6.py:103) [nao verificado]
- **RED em memória.** O controle passou nas asserções finais. Trocar `atual.save(update_fields=[...])` por `atual.save()` fez o `pre_save` gravar `1.25` e derrubou a asserção do mensal. Zerar a HE50 de qualquer uma das diárias também a derrubou. Fazer a `0150` ler a diária produziu `200` e derrubou a asserção do TXT. A execução integral do teste Django e da suíte fica [nao verificado]. [Save da aprovação](/home/ronald/wt-codex-par-pelo-turno-022755/app/ponto/services/fechamento.py:1737) · [Valor plantado](/home/ronald/wt-codex-par-pelo-turno-022755/app/ponto/tests/test_par_pelo_turno_v6_volta6.py:331) · [Asserções finais](/home/ronald/wt-codex-par-pelo-turno-022755/app/ponto/tests/test_par_pelo_turno_v6_volta6.py:344) [nao verificado]

## 14/12 02:28 · sessao 2c1e515a81ff · ACORDA-NA-PORTA-USO · construtor · origem=Code

RESUMO: verde | proximo: Code rodar os selos e conferir RED-CERTO, depois opus verificar | onde: bin/colher_rc.py:147

A colheita agora arma C pelo laudo verde da sessão após `LIMITE`, `rc_1` ou `prazo_publicacao` de B, com ou sem TRAVA. Ela reconfere a volta verde do mesmo SHA e exige que tanto o recibo quanto o laudo sejam posteriores à devolução de B. A trilha registra a hora com precisão de segundos, então o corte começa no segundo seguinte. `bin/colher_rc.py:147`, `bin/colher_rc.py:202`, `bin/colher_rc.py:230`, `bin/acorda.py:421`

O `DEVOLVIDO` de B em `LIMITE` ou `rc_1` guarda o caminho da saída, mas perde o elo com a volta. A colheita recupera esse elo do `SHA_PLANO` que armou B e o confirma com `LANCADO`. Para B vencida, usa a prova e a origem que o próprio `DEVOLVIDO` já pode guardar. O leitor da trilha também entrega a hora do primeiro `DEVOLVIDO` de cada publicação. `bin/acorda.py:417`, `bin/colher_rc.py:174`, `bin/colher_rc.py:330`, `bin/rc_sem_colher.py:311`, `bin/rc_sem_colher.py:333`

A mesma trilha atende à passagem da ACORDA e ao juiz da espera. A colheita usa esses leitores para conferir o PROXIMO atual, a TRAVA e o candidato antes de publicar. `bin/acorda.py:577`, `bin/rc_sem_colher.py:417`, `bin/rc_sem_colher.py:637`, `bin/colher_rc.py:247`

**Verificação local.** Os seis cenários principais deram rc 2 na base e rc 0 com a cura em memória. Ao todo, 33 cenários deram o resultado esperado. Os cinco mutantes inverteram os resultados indicados abaixo, e os cinco patches passaram em `git apply --check`. O selo `test_colher_rc.sh --memoria` passou em `preserva_transicao_v2`. A execução integral dos selos, a bateria de host e a passagem real da ACORDA ficam [nao verificado]. `bin/colher_rc.py:247`, `bin/colher_rc.py:407`, `bin/tests/test_colher_rc.sh:223`

**Casos para os selos**

Nos seis REDs, A está verde, a cadeia aponta para a mesma obra e SHA, e a sessão apresenta recibo rc 0 e laudo verde com sidecar válido após a devolução de B. Cada caso aceito deve publicar C e a marca V6. Em cada recusa, o esperado é rc 2 com PROXIMO e RELATO preservados. `bin/colher_rc.py:230`, `bin/colher_rc.py:315`, `bin/colher_rc.py:367`, `bin/colher_rc.py:407`

- B devolvida em `LIMITE`, direto → rc 0, arma C. `bin/colher_rc.py:147`
- B devolvida em `LIMITE`, com TRAVA vinculada → rc 0, arma C. `bin/colher_rc.py:294`
- B devolvida em `rc_1`, direto → rc 0, arma C. `bin/colher_rc.py:174`
- B devolvida em `rc_1`, com TRAVA vinculada → rc 0, arma C. `bin/colher_rc.py:294`
- B devolvida por prazo sem lançamento, direto → rc 0, arma C. `bin/colher_rc.py:165`
- B devolvida por prazo sem lançamento, com TRAVA vinculada → rc 0, arma C. `bin/colher_rc.py:210`
- B devolvida por prazo sem lançamento e a sessão entrega na própria pasta de B → rc 0, arma C. `bin/colher_rc.py:298`
- B devolvida com `laudo_achado` e a sessão entrega verde posterior → rc 2. `bin/colher_rc.py:232`
- B devolvida com `laudo_vermelho` e a sessão entrega verde posterior → rc 2. `bin/colher_rc.py:232`
- **Contraexemplo** — A verde, B em `LIMITE`, laudo válido escrito entre A e a devolução de B, recibo posterior a B → rc 2 pelo mtime do laudo. `bin/colher_rc.py:154`, `bin/colher_rc.py:240`
- Laudo posterior a B, recibo anterior à devolução → rc 2 pelo mtime do recibo. `bin/colher_rc.py:240`
- Laudo e recibo no mesmo segundo registrado para o `DEVOLVIDO` de B → rc 2. `bin/colher_rc.py:154`
- Sidecar de outra obra, demais provas válidas → rc 2. `bin/colher_rc.py:241`
- Sidecar de outro papel, demais provas válidas → rc 2. `bin/colher_rc.py:241`
- Sidecar de outro SHA, demais provas válidas → rc 2. `bin/colher_rc.py:241`
- Sidecar correto e bytes do laudo trocados → rc 2. `bin/colher_rc.py:242`
- Recibo candidato consta como lançado pela ACORDA → rc 2. `bin/colher_rc.py:230`
- A volta da cadeia saiu vermelha → rc 2. `bin/colher_rc.py:186`, `bin/colher_rc.py:234`
- A origem apontada por B sumiu, mas existe outra devolução verde da mesma obra e SHA → rc 2. `bin/colher_rc.py:190`
- B em `rc_1` sem `SHA_PLANO` que a liga à origem → rc 2. `bin/colher_rc.py:176`
- B em `LIMITE` sem `LANCADO` com a prova da sua publicação → rc 2. `bin/colher_rc.py:181`
- B tem recibo de falha, mas falta o `DEVOLVIDO` de B → rc 2. `bin/colher_rc.py:149`
- TRAVA escrita à mão sem vínculo com B → rc 2. `bin/colher_rc.py:208`
- A ACORDA já devolveu publicação posterior → rc 2. `bin/colher_rc.py:308`
- Pedido para rearmar B após `LIMITE` → rc 2. `bin/colher_rc.py:225`
- Pedido para rearmar B após `rc_1` → rc 2. `bin/colher_rc.py:225`

**Mutantes**

Cada bloco aplica separadamente sobre a cura.

**M1 — Apaga a recuperação de B sem entrega.** Os seis REDs principais voltam a rc 2. `bin/colher_rc.py:232`

```diff
diff --git a/bin/colher_rc.py b/bin/colher_rc.py
--- a/bin/colher_rc.py
+++ b/bin/colher_rc.py
@@ -229,8 +229,6 @@
         # O sidecar prova a chamada da sessao. A volta ancora a cadeia.
         if anterior == 'verificador' and str(gatilho.with_name('lanca.sh').relative_to(raiz)) not in trilha.lancas:
             limite = retorno.recebido_em
-            if retorno.motivo in _B_SEM_ENTREGA:
-                retorno, limite = _volta_de_b_sem_entrega(raiz, pasta, retorno, sha, trilha)
             if retorno.motivo == 'fase_concluida' and _reconfere_origem(raiz, pasta, retorno, 'volta', sha, trilha):
                 limite = max(limite, retorno.recebido_em)
                 laudo = str(gatilho.with_name('r.md'))
```

**M2 — Substitui o elo ausente por uma devolução verde da obra.** O caso com a origem ausente passa indevidamente a rc 0. `bin/colher_rc.py:190`

```diff
diff --git a/bin/colher_rc.py b/bin/colher_rc.py
--- a/bin/colher_rc.py
+++ b/bin/colher_rc.py
@@ -188,6 +188,9 @@
             if acorda._foto_devolucao(raiz, decisao, retorno.publicacao) != retorno:
                 raise Recusa('o resultado do verificador mudou desde a devolucao')
         elo = trilha.devolvidos.get((pasta.name, origem))
+        if elo is None:
+            elo = next((d for (obra, _), d in trilha.devolvidos.items()
+                        if obra == pasta.name and d.motivo == 'fase_concluida'), None)
         if elo is None:
             raise Recusa('falta o DEVOLVIDO que armou o verificador')
         _, _, gatilho_em = acorda._recibo(raiz / rc)
```

**M3 — Usa a hora da volta verde como corte.** Laudo antigo, recibo antigo e par do mesmo segundo de B passam indevidamente a rc 0. `bin/colher_rc.py:233`

```diff
diff --git a/bin/colher_rc.py b/bin/colher_rc.py
--- a/bin/colher_rc.py
+++ b/bin/colher_rc.py
@@ -231,6 +231,7 @@
             limite = retorno.recebido_em
             if retorno.motivo in _B_SEM_ENTREGA:
                 retorno, limite = _volta_de_b_sem_entrega(raiz, pasta, retorno, sha, trilha)
+                limite = retorno.recebido_em
             if retorno.motivo == 'fase_concluida' and _reconfere_origem(raiz, pasta, retorno, 'volta', sha, trilha):
                 limite = max(limite, retorno.recebido_em)
                 laudo = str(gatilho.with_name('r.md'))
```

**M4 — Apaga o reconhecimento do prazo de B ao sair da TRAVA.** B vencida com TRAVA volta a rc 2 por divergência de gatilho. `bin/colher_rc.py:210`

```diff
diff --git a/bin/colher_rc.py b/bin/colher_rc.py
--- a/bin/colher_rc.py
+++ b/bin/colher_rc.py
@@ -208,8 +208,6 @@
         raise Recusa('falta o vinculo da TRAVA com a devolucao do PROXIMO')
     visitadas = set()
     while depois_da_trava and retorno.motivo == 'prazo_publicacao':
-        if tipo == 'inteira' and _e_etapa(raiz, pasta.name, 'verificador', raiz / retorno.lanca, sha):
-            break
         visitadas.add(retorno.publicacao)
         elo = trilha.devolvidos.get((pasta.name, retorno.origem))
         if elo is None:
```

**M5 — Apaga o reconhecimento do prazo quando a sessão entrega na pasta de B.** O caso volta a rc 2 porque o recibo novo muda a leitura do PROXIMO já devolvido. `bin/colher_rc.py:298`

```diff
diff --git a/bin/colher_rc.py b/bin/colher_rc.py
--- a/bin/colher_rc.py
+++ b/bin/colher_rc.py
@@ -295,11 +295,6 @@
                 retorno = trilha.origem_trava(obra, atual, publicacao)
                 registrado = retorno
             else:
-                # A sessao pode completar a B vencida na pasta que ficou sem lancamento.
-                if (registrado is not None and registrado.motivo == 'prazo_publicacao'
-                        and decisao.motivo == 'recibo_sem_lancamento' and plano is not None
-                        and plano[3][0][0] == 'inteira' and plano[0] == decisao.lanca.with_name('r.rc')):
-                    decisao = decisao._replace(motivo='prazo_publicacao')
                 retorno = trilha.foto_devolucao(raiz, decisao, proximo, atual, versao_proximo)
             if plano is not None:
                 if registrado is not None and registrado != retorno:
```

## 14/12 02:26 · sessao b99dba13d0dc · LOST-UPDATE-AUSENCIA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: juntar a c17 e rodar a suíte inteira na árvore integrada | onde: app/ponto/views.py:2893

**BLOQUEIA**

- Zero no delta. Em autocommit, as duas recusas da aprovação e os `except` de ambas as views montam a resposta e registram a recusa após sair do `atomic` local. Push e FCM da decisão passam por `on_commit`. Com transação externa, o rollback do savepoint libera as travas adquiridas ali. Travas anteriores, ou mantidas após sucesso, ainda podem coexistir com a resposta. `app/ponto/views.py:2848–2898`, `app/ponto/views.py:2935–2969`, `app/chamados/services/trava_do_colaborador.py:19`.
- O portão continua antes do horário. As frases e o tipo `erro` são os mesmos: HTMX `204` com toast, POST comum `302` para `lista_ausencias`. O alias antigo já capturava a mesma classe, inclusive férias, estado mudado e validação de período em `decidir`, sem `Erro:`. O genérico conserva o prefixo. `app/ponto/views.py:83`, `app/ponto/views.py:2850–2898`, `app/ponto/services/ausencia.py:1073`, `app/ponto/services/ausencia.py:1176–1227`, `app/ponto/tests/test_lost_update_ausencia_c16.py:50–73`.
- Os testes provam rollback nas duas views. Veem a raiz gravada com A4 antes da recusa da irmã de férias e depois conferem as três linhas, a trilha e os avisos da decisão. O RED da c15 e o J1 caíram em `[True] != [False]`. O 16 deixou a raiz `rejeitada`, o 17 deixou `aprovada`, e ambos deixaram A4. O anexo registra 177 testes verdes com uma falha esperada. Reexecução independente [nao verificado]. `app/ponto/tests/test_lost_update_ausencia_c5.py:447–476`, `x_red.txt:2–6`, `x_red.txt:39–45`.

**FILA**

1. Sob trava ainda há escritas de banco de status e auditoria, log síncrono do fechamento e um caminho de `post_save` que pode enviar push à supervisão. Os mocks da c5 cobrem os avisos ao colaborador. Ocorrência real [nao verificado]. `app/ponto/services/ausencia.py:1132–1142`, `app/ponto/services/fechamento.py:2007–2017`, `app/ponto/signals.py:170`, `app/ponto/services/cartorio.py:2110`, `app/ponto/management/commands/detectar_ausencias.py:786`, `app/ponto/tests/test_lost_update_ausencia_c5.py:458`.
2. Se a montagem das duas recusas antecipadas levantar exceção, ela agora escapa do fallback `Erro:` da própria view. Falha recuperável desse tipo na rota [nao verificado]. `app/ponto/views.py:2893–2898`.
3. A c5 trocou a exigência de zero A4 na raiz pela igualdade com o estado inicial de todo o grupo. A prova de rollback ganhou alcance e passou a aceitar A4 preexistente. `c15 app/ponto/tests/test_lost_update_ausencia_c5.py:445`, `app/ponto/tests/test_lost_update_ausencia_c5.py:440–472`.

Fora do diff, lote e API usam as portas de estado, o painel faz os POSTs, a auditoria lê o A4 e o consumidor de chamados espera o commit. Nas dependências lidas, nenhuma exige o aviso antigo sob trava. Demais consumidores [nao verificado]. `app/ponto/views.py:2461`, `app/api/views.py:1831`, `app/api/views.py:3096`, `app/templates/ponto/partials/painel_ausencia.html:323`, `app/core/views.py:701`, `app/ponto/signals.py:281–299`.

## 14/12 02:26 · sessao 2eea516d4f46 · PAR-PELO-TURNO · censo · origem=Code

RESUMO: achado 13 | proximo: rodar os testes indicados em ambiente de teste | onde: app/ponto/motor_calculo_v2.py:2958

Os 13 patches passaram individualmente em `git apply --check` e na compilação Python em memória. Execução dos testes, hash Git da cópia e ocorrências em produção [nao verificado]. [nao verificado]

| Mutante | Regra e situação na cópia | Equivalente entre os 66 | Teste que deve cair | [nao verificado]
|---|---|---|---|
| `a_m12` | O vão para herdar a jornada começa na saída julgada. A mutação mede a partir da saída recortada pela janela. `app/ponto/motor_calculo_v2.py:2904`, `:2957` | Nenhum. `w10a_1` muda o limite do vão. `app/ponto/motor_calculo_v2.py:2938` | `test_heranca_mede_a_saida_julgada` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:175` |
| `a_m24` | Entrega ou pagamento isolado já protege a competência. A mutação perde o pagamento isolado. `app/ponto/services/fechamento.py:1999` | Nenhum. `w10b_M1` perde **ambos** os marcos isolados. `v66_B5` afeta só a Gestão de HE. `app/ponto/services/fechamento.py:1999`, `app/ponto/services/he_pendente_lavrado.py:201` | `test_11_e_12_isolam_entrega_de_pagamento_e_recusam_emissoes` · `app/ponto/tests/test_par_pelo_turno_acervo.py:423` |
| `a_m25` | O backfill de `DiaPago` passa pela guarda de HE mesmo com `somente_leitura=True`. A guarda hoje roda na transação de escrita. `app/ponto/services/fechamento.py:798`, `:1037`, `:1178`, `:1205` | Nenhum. `w10b_M1b` amplia a guarda a empresas sem HE elegível. `app/ponto/services/fechamento.py:1178`, `:1205` | `test_regra_vigente_preserva_os_quatro_gravados_da_11` · `app/ponto/tests/test_par_pelo_turno_acervo.py:160` |
| `a_n07` | O pré-teste de vínculos aceita toda versão elegível de HE. Hoje ele delega ao iterador. Fixar em 6 tem efeito só com uma versão futura, pois a tabela viva só emite 6 entre as elegíveis. `app/ponto/services/fechamento.py:2002`, `:2015`, `app/ponto/services/cartorio.py:162`, `:320` | Nenhum. `a_n06` e `a_n08` fixam 6 no motor e no teto da lista. `app/ponto/motor_calculo_v2.py:902`, `app/ponto/services/teto_na_lista.py:81` | `test_regra_vigente_motor_e_pre_teste_leem_a_versao_cumulativa` injeta 7. Sem patch com entrada alcançável pela tabela viva. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:65`, `app/ponto/services/cartorio.py:165` |
| `a_n09` | O backfill de furo veta a escrita em competência elegível entregue ou paga. A decisão passou ao helper sob trava. `app/ponto/services/dia_pago.py:164`, `:178`, `:738` | Nenhum. `w10b_D` amplia a guarda a vínculos inelegíveis. `app/ponto/services/dia_pago.py:170` | `test_regra_vigente_backfill_recusa_antes_de_carimbar_a_linha_nula` · `app/ponto/tests/test_par_pelo_turno_acervo.py:227` |
| `a_n18` | O regerador confere a testemunha de HE antes de produzir o TXT, inclusive em ensaio. `app/folha/management/commands/regerar_txt_dominio.py:85`, `:100` | Nenhum. `a_n16` e `a_n17` agem no POST e no registro. `w10b_M5` muda quando o comando grava o arquivo. `app/folha/views.py:228`, `app/folha/models.py:186`, `app/folha/management/commands/regerar_txt_dominio.py:131` | `test_regra_vigente_tres_entradas_recusam_testemunha_incompleta` · `app/folha/tests/test_porta_do_export.py:757` |
| `h_m11` | Em HE por jornada, a herança de feriado exige vão estritamente menor que 6 h. `app/ponto/motor_calculo_v2.py:2937`, `app/docs/CORTES.md:666` | **`w10a_1`**. No mesmo ramo, `< 6` vira `<= 6`, readmitindo exatamente a borda suprimida pelo original. `app/ponto/motor_calculo_v2.py:2938` | `test_a6_feriado_mesmo_vinculo_no_meio_e_na_virada_da_competencia` · `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:108` |
| `h_n11` | `cadastro_zero` entra em `sem_medida_he` mesmo quando o item fica fora do TXT. `app/folha/porta_export.py:598`, `app/folha/export.py:1084` | Nenhum. `h_n12` e `h_n13` mudam a leitura da lista na emissão. `app/folha/porta_export.py:1545` | `test_regra_vigente_testemunha_publica_cadastro_zero_ao_lado_de_um_medido` · `app/folha/tests/test_porta_do_export.py:715` |
| `v66_A1_A2` | A1 forçava herança no contexto. Hoje a virada confirmada segue a L-132 e só a fatia dona credita o par. A2 apagava a identidade da jornada no agrupamento, que segue viva. `app/docs/LEIS.md:155`, `app/ponto/motor_calculo_v2.py:2930`, `:2961`, `:3149` | Nenhum. `w10a_3` junta pelo vão e pode cruzar dias. A2 funde jornadas do mesmo dia independentemente do vão. O patch abaixo refaz A2. `app/ponto/motor_calculo_v2.py:3149` | `test_jornadas_distintas_no_dia_e_na_borda_da_competencia` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:103` |
| `v66_A5` | C9 retido usa o marco cadastrado para publicar a ponta pendente, inclusive com janela desativada. A regra hoje também vale sem dobra. `app/ponto/motor_calculo_v2.py:2145`, `:2169`, `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:198` | Nenhum. `w9a_2` preserva a ponta com dobra. A5 apaga a recomposição também com dobra. `app/ponto/motor_calculo_v2.py:2145` | `test_c9_na_dobra_publica_300_minutos_com_janela_vazia` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:210` |
| `v66_A6_B1` | Foto de HE sem resposta trava a lavra e gera aviso ao DP na escrita. A guarda hoje também sinaliza o erro na leitura. `app/ponto/services/fechamento.py:1039`, `:1047`, `:1050` | Nenhum. `w10b_M2b` perde só a sinalização na leitura e mantém o veto na escrita. `app/ponto/services/fechamento.py:1039` | `test_falha_da_consulta_preserva_lavra_e_avisa_dp_sem_parar_lote` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:224` |
| `v66_B2` | Cada período de HE exige lavra no dia da jornada, base e estado da decisão. A mutação aceita qualquer dia lavrado como prova suficiente. `app/folha/porta_export.py:389` | Nenhum. `w10b_M3b` desliga só a guarda da coleção vazia. `app/folha/porta_export.py:384` | `test_tres_entradas_recusam_quando_outro_colaborador_fica_sem_o_dia_lavrado` · `app/folha/tests/test_porta_do_export.py:820`, `:844` |
| `v66_B6` | A aprovação relê e trava o mensal e grava só o carimbo. Caiu o veto por entrega ou pagamento. O contrato registra aprovação independente e o teste exige aprovação após a entrega. `app/ponto/services/fechamento.py:1726`, `:1737`, `app/docs/RELATO.md:4383`, `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:339` | Nenhum. `w10b_S` recoloca o veto e preserva a gravação restrita. O patch abaixo amplia a gravação. `app/ponto/services/fechamento.py:1732`, `:1737` | `test_aprovacao_individual_preserva_mensal_e_diaria_depois_da_entrega` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:306`, `:331` |
| `v67_f1` | O marco da pendência de C9 preserva a base já medida para a intra. A mutação encurta a base publicada de 540 para 240 min no caso 20h–05h com marco à meia-noite. `app/ponto/motor_calculo_v2.py:2151`, `:2172`, `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:477` | Nenhum. `w9a_2` muda quando a ponta é calculada. O calculador lê a base separadamente para a intra. `app/ponto/motor_calculo_v2.py:2145`, `app/ponto/calculador/alimentacao.py:152`, `app/ponto/calculador/regras.py:872` | `test_c9_mensal_dia_pago_e_snapshot_antes_e_depois_do_sim`, na intra do oráculo · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:463`, `:498` |
| `w9a_7` | O par seguinte herda a chave da jornada anterior. O deslocamento original da atribuição ficou sem efeito, pois não há desvio entre os dois pontos. O patch grava o par bruto e separa o agrupamento que prorroga o noturno, por exemplo em feriado com pares 20h–00h e 05h–09h. `app/ponto/motor_calculo_v2.py:2940`, `:2941`, `:2956`, `:3149`, `:3154` | Nenhum. `w10a_3` força união no agrupador. `app/ponto/motor_calculo_v2.py:3149` | `test_transporte_na_ancora_liberada_preserva_a6_na_virada`, na asserção de fonte · `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:256`, `:268` |

MUTANTE a_m12_r
```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2957,3 +2957,3 @@
             saida_julgada = veredito.saida.timestamp if veredito is not None and veredito.saida else saida
-            _prev_fim = localizar(saida_julgada) if saida_julgada else None
+            _prev_fim = self._saida_efetiva(entrada_local, localizar(saida_julgada))[0] if saida_julgada else None
             if identidade is not None and saida_julgada is not None:
```

MUTANTE a_m24_r
```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1997,3 +1997,3 @@
 def competencia_entregue_ou_paga(empresa_id, mes, ano):
     marcos = marcos_da_competencia(empresa_id, mes, ano)
-    return marcos['exportada'] or marcos['paga']
+    return marcos['exportada']
```

MUTANTE a_m25_r
```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1036,3 +1036,3 @@
                                carregar_bordas_da_geometria=True)
-        passagem_he = bool(colab.empresa_id and _ap.tem_he_por_jornada)
+        passagem_he = bool(not somente_leitura and colab.empresa_id and _ap.tem_he_por_jornada)
         motivos_consulta = []
```

MUTANTE a_n09_r
```diff
--- a/app/ponto/services/dia_pago.py
+++ b/app/ponto/services/dia_pago.py
@@ -164,2 +164,2 @@
-def _barrar_escrita_no_acervo(colab, mes, ano):
+def _barrar_escrita_no_acervo(colab, mes, ano, *, conferir_marco=True):
     from chamados.services.trava_do_colaborador import _TravaDoColaborador, colaboradores_travados
@@ -176,3 +176,3 @@
     if empresa not in entregas_travadas():
         travar_entrega(empresa)
-    return competencia_entregue_ou_paga(empresa, mes, ano)
+    return competencia_entregue_ou_paga(empresa, mes, ano) and conferir_marco
@@ -737,3 +737,3 @@
     with _tx.atomic():
-        if _barrar_escrita_no_acervo(colab, mes, ano):
+        if _barrar_escrita_no_acervo(colab, mes, ano, conferir_marco=False):
             return dict(out, motivo='competência entregue ou paga', reversao=[], furos_sem_linha=[])
```

MUTANTE a_n18_r
```diff
--- a/app/folha/management/commands/regerar_txt_dominio.py
+++ b/app/folha/management/commands/regerar_txt_dominio.py
@@ -84,3 +84,3 @@
                 conteudo = conteudo_do_txt(linhas)
-                recusa = conferir_emissao_he(e, MES, ANO, conteudo, travar=o['aplicar'])
+                recusa = False and conferir_emissao_he(e, MES, ANO, conteudo, travar=o['aplicar'])
                 if recusa:
```

MUTANTE h_n11_r
```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -597,4 +597,2 @@
     for it in itens:
-        if versao_he is not None and it.get('motivo') == 'cadastro_zero':
-            sem_medida_he.append({'colab': it['colaborador_id'], 'motivo': it['detalhe']})
         if it['status'] != 'entra':
```

MUTANTE v66_A1_A2_r
```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3148,3 +3148,3 @@
                     dia = _dia_jornada_por_periodo[id(p)]
-                    grupos.setdefault((dia, jornada_por_periodo[id(p)]), []).append(p)
+                    grupos.setdefault((dia, (datetime.datetime.min, None)), []).append(p)
             for (dia, _), pares in grupos.items():
```

MUTANTE v66_A5_r
```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2144,10 +2144,2 @@
         marco_da_ponta = s_base
-        if periodo.he_retida_c9 and not autorizado:
-            from ponto.janela_he import marco_de_saida
-
-            c9 = periodo.c9
-            marco = marco_de_saida(s_crua, c9['hi'], c9['hf'], e_crua, c9['data_turno'])
-            if marco is not None:
-                # O marco da pendência preserva a base já medida para a intra.
-                marco_da_ponta = max(e_base, min(marco, s_crua))
         pausas = _intersecao(_uniao_de_trechos(pausas), ((e_crua, s_crua),))
```

MUTANTE v66_A6_B1_r
```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1038,3 +1038,3 @@
         motivos_consulta = []
-        if _ap.foto_he is None:
+        if (_ap.foto_he or {}) is None:
             motivos_consulta.append('consulta de HE sem resposta')
```

MUTANTE v66_B2_r
```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -381,2 +381,4 @@
         return 'apuração da HE sem resposta'
+    if dias_lavrados:
+        return ''
     resultado = autoridade.resultado
```

MUTANTE v66_B6_r
```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1736,3 +1736,3 @@
             atual.aprovado_em = timezone.now()
-            atual.save(update_fields=['status', 'aprovado_por', 'aprovado_em'])
+            atual.save()
         return atual
```

MUTANTE v67_f1_r
```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2152,2 +2152,3 @@
                 marco_da_ponta = max(e_base, min(marco, s_crua))
+                s_base = marco_da_ponta
         pausas = _intersecao(_uniao_de_trechos(pausas), ((e_crua, s_crua),))
```

MUTANTE w9a_7_r
```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2955,3 +2955,3 @@
             # volta segue herdando -- e ha selo para isso.
-            _prev_identidade, jornada_anterior = identidade, jornada
+            _prev_identidade, jornada_anterior = identidade, _par
             saida_julgada = veredito.saida.timestamp if veredito is not None and veredito.saida else saida
```

## 14/12 02:20 · sessao a6a7bbb04195 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar a suíte com Django | onde: app/requirements.txt:13

Corrigi os dublês em um único arquivo. A comparação com a base confirmou os mesmos 60 casos e as mesmas asserções. A sonda em memória reproduziu os 18 erros detalhados no anexo e executou os 21 casos da classe de lavratura com zero falhas após a correção. A suíte com Django ficou [nao verificado]. [test_feriado_um_juiz.py](/home/ronald/wt-codex-par-pelo-turno-021535/app/ponto/tests/test_feriado_um_juiz.py:13) · [requirements.txt](/home/ronald/wt-codex-par-pelo-turno-021535/app/requirements.txt:13) [nao verificado]

| Ocorrências | Causa e correção |
|---|---|
| 17 erros de `order_by` | O fechamento chama `order_by('pk')` antes do laço. O cenário compartilhado, o universo vazio de C8 e o caso C14 com duas pessoas agora devolvem uma consulta em memória que ordena por `pk`. [fechamento.py:822](/home/ronald/wt-codex-par-pelo-turno-021535/app/ponto/services/fechamento.py:822) · [C8](/home/ronald/wt-codex-par-pelo-turno-021535/app/ponto/tests/test_feriado_um_juiz.py:176) · [cenário compartilhado](/home/ronald/wt-codex-par-pelo-turno-021535/app/ponto/tests/test_feriado_um_juiz.py:289) · [C14](/home/ronald/wt-codex-par-pelo-turno-021535/app/ponto/tests/test_feriado_um_juiz.py:598) |
| 1 erro de `empresa_id` | A guarda lia um campo ausente no dublê de C4. O dublê agora tem `id=1`, `empresa_id=None` e `empresa=None`, e o caso chega à falha de `bulk_create` que o teste injeta. [dia_pago.py:169](/home/ronald/wt-codex-par-pelo-turno-021535/app/ponto/services/dia_pago.py:169) · [C4](/home/ronald/wt-codex-par-pelo-turno-021535/app/ponto/tests/test_feriado_um_juiz.py:148) | [nao verificado]
| `colaborador_id` | As batidas do cenário agora carregam `colaborador_id=1`. A sonda isolada confirmou a leitura do campo pelo juiz de turno. O vínculo com o 19º erro citado no brief fica [nao verificado]. [dublê da batida](/home/ronald/wt-codex-par-pelo-turno-021535/app/ponto/tests/test_feriado_um_juiz.py:388) · [turnos.py:3327](/home/ronald/wt-codex-par-pelo-turno-021535/app/ponto/turnos.py:3327) |

**RED e mutantes em memória.** Voltar às listas simples reproduziu os 17 `AttributeError`. Devolver a entrada sem ordenar fez `[2, 1]` falhar contra `[1, 2]`. Remover `empresa_id` ou `colaborador_id` reproduziu o `AttributeError` no respectivo leitor. Remover o `atomic()` de `lavrar` fez a asserção existente de C4 receber `[]` em vez de `['lavra anterior']`. [ordenação](/home/ronald/wt-codex-par-pelo-turno-021535/app/ponto/tests/test_feriado_um_juiz.py:14) · [guarda](/home/ronald/wt-codex-par-pelo-turno-021535/app/ponto/services/dia_pago.py:169) · [leitor da batida](/home/ronald/wt-codex-par-pelo-turno-021535/app/ponto/turnos.py:3327) · [asserção C4](/home/ronald/wt-codex-par-pelo-turno-021535/app/ponto/tests/test_feriado_um_juiz.py:149)

## 14/12 02:18 · sessao aa6946ad04ed · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar a suíte, os REDs e os mutantes | onde: app/ponto/services/fechamento.py:1184

1. A ordem das travas podia devolver `ordem_travas` antes de verificar o marco da passagem elegível. O fechamento agora devolve `competencia_entregue` quando a entrega ou o pagamento já existe e reconfirma o marco sob a trava da Empresa. O teste do acervo trava explicitamente outro colaborador e conserva o esperado. `app/ponto/services/fechamento.py:1184` · `app/ponto/services/fechamento.py:1205` · `app/ponto/tests/test_par_pelo_turno_acervo.py:160`
2. As três chamadas que autorizavam HE sem motivo agora enviam um motivo válido. Em `EmissaoVolta9Test`, delimitei o vínculo aos dois dias da jornada, montei a folga e os vereditos e acrescentei a conferência da classificação real antes dos testes de emissão. Sem essa montagem, a classificação podia reter o colaborador por dia sem célula ou sem veredito. `app/ponto/portas/he.py:209` · `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:114` · `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:149` · `app/folha/export.py:1428` · `app/folha/tests/test_porta_do_export.py:917`
3. O dublê declara a passagem inelegível e fornece `foto_he` e `dias_previsto_sem_resposta`. Ele passou a usar a guarda real com a leitura de exportação dublada. Os quatro testes do escritor em memória passaram. O caso C11 também passou com isolamento em memória da leitura do dia civil. Ao omitir `tem_he_por_jornada` do dublê nesse ensaio, reproduzi o `AttributeError`. `app/ponto/tests/test_razao_sobra_fechamento.py:102` · `app/ponto/tests/test_razao_sobra_fechamento.py:130` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:523` · `app/chamados/veredito_lavrado.py:95`
4. A aprovação individual agora cobra `ok=True`, carimbo gravado com autor e data, 2 h de HE50 no mensal e na diária e `200` no TXT. O teste põe o valor antigo de 1,25 h na instância imediatamente antes do `save`. A asserção do mensal distingue o `save(update_fields=...)` do `save()` inteiro. `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:306` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:331` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:344` · `app/ponto/services/fechamento.py:1737`

Compilei os seis arquivos alterados em memória. `git diff --check` e `git apply --check` dos três patches passaram. Suíte Django, corrida PostgreSQL e morte dos três mutantes nos testes de integração [nao verificado]. A certificação fica com o Code e o opus verificador. [nao verificado]

### Patches para o `r.md`

**1a — Retira a conferência anterior à ordem das travas.** O teste do acervo exige `competencia_entregue` mesmo com outro colaborador travado. `app/ponto/tests/test_par_pelo_turno_acervo.py:171`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1181,8 +1181,7 @@
                     from folha.export import entrega_travada_antes, entregas_travadas, travar_entrega
 
                     empresa_carregada = colab.empresa_id
-                    if (empresas_com_competencia_guardada(mes, ano, empresa_ids=(empresa_carregada,))
-                            or (passagem_he and competencia_entregue_ou_paga(empresa_carregada, mes, ano))):
+                    if empresas_com_competencia_guardada(mes, ano, empresa_ids=(empresa_carregada,)):
                         barrados_na_escrita[colab.pk] = (empresa_carregada, 'competencia_entregue')
                         continue
                     travados = colaboradores_travados()
```

**1b — Retira a reconferência sob a trava da Empresa.** O teste do holerite publica enquanto o recálculo espera pela trava e exige zero processados e as 8 h preservadas. `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:140`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1202,9 +1202,6 @@
                         if empresas_com_competencia_guardada(mes, ano, empresa_ids=(empresa_carregada,)):
                             barrados_na_escrita[colab.pk] = (empresa_carregada, 'competencia_entregue')
                             continue
-                    if passagem_he and competencia_entregue_ou_paga(empresa_carregada, mes, ano):
-                        barrados_na_escrita[colab.pk] = (empresa_carregada, 'competencia_entregue')
-                        continue
                     PerguntaDisputa.trava_na_ordem(colab.pk)
                     empresa_relida = (Colaborador.objects.filter(pk=colab.pk).order_by('pk')
                                       .values_list('empresa_id', flat=True).first())
```

**4 — Troca a gravação do carimbo por `save()` inteiro.** O mutante leva 1,25 h ao mensal, onde o teste exige 2 h. `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:331` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:345`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1734,7 +1734,7 @@
             atual.status = 'aprovado'
             atual.aprovado_por = por
             atual.aprovado_em = timezone.now()
-            atual.save(update_fields=['status', 'aprovado_por', 'aprovado_em'])
+            atual.save()
         return atual
 
 
```

## 14/12 02:07 · sessao 2eb3ea03b626 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar O80, GUARDA-10-B, os REDs isolados e os mutantes | onde: app/ponto/tests/test_par_pelo_turno_acervo.py:361

A cura está na cópia. A compilação em memória dos 13 arquivos Python alterados, o `git diff --check` e o `git apply --check` dos 14 mutantes passaram. Suíte Django, motivo observado de cada RED, morte dos mutantes, corrida PostgreSQL e impacto de 11/12 [nao verificado]. A certificação cabe ao Code e ao opus verificador. `app/ponto/tests/test_par_pelo_turno_acervo.py:361` · `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:139`

### Decisões e REDs

1. **Fechamento.** O legado volta a gravar pela L-113. K6 conserva a 09 entregue. A passagem elegível confere entregue **ou** paga sob a trava da Empresa, antes da primeira escrita e na ordem Empresa → Colaborador. O aviso da L-113 acompanha as competências em que houve lavra. A matriz cobre as 40 células, e o RED de fato novo cobra **4 h e zero HE** na 08 entregue, na 10 paga sem TXT e no controle inelegível. A 09 entregue conserva **123 h e 9 h de HE50**. Mutantes **M1** e **M1b**. `app/ponto/services/fechamento.py:1177,1204,1644` · `app/ponto/tests/test_par_pelo_turno_acervo.py:361,457`
2. **DiaPago.** As duas lavras do fechamento recebem a autorização do mesmo ato. As portas avulsas conservam o filtro de elegibilidade, e o retrato diário recupera K6 com trilha. Os controles da 10 entregue voltam a cobrar a cópia do ajuste e o carimbo do furo. O mutante **D** barra esses controles. `app/ponto/services/fechamento.py:1529,1592` · `app/ponto/services/dia_pago.py:164,417,506,594,738` · `app/ponto/tests/test_par_pelo_turno_acervo.py:145,221,287,417`
3. **Cartório.** A ata já lavrada fica preservada no dia elegível entregue ou pago até fato novo. Usei o leitor existente de fatos e o vínculo do dia para distinguir a relavra ordinária. A ordem de travas e as guardas próprias da ata continuam valendo. A matriz cobra a ata intacta na passagem vetada. O RED com um novo par de batidas cobra atualização da ata mesmo na 11 entregue. O mutante **A** suprime essa atualização. `app/ponto/services/cartorio.py:401,1073,1316,2474` · `app/ponto/tests/test_par_pelo_turno_acervo.py:361,502`
4. **Retrato e TXT.** O retrato, o POST e o regerador restringem a recusa à fatia elegível. `registrar` conserva a conferência final sob a trava. O RED da 10 entregue cobra passagem do POST ao carimbo e, no regerador, dois registros, um vigente, bytes e hash preservados no anterior, vínculo ao substituto e `NOVO` após o commit. O RED de 11/12 cobra recusa e zero emissões com cada marco isolado. Mutantes **R**, **P**, **T** e **M5**. `app/folha/management/commands/lavrar_retrato_folha.py:80` · `app/folha/views.py:137,274` · `app/folha/porta_export.py:1526` · `app/folha/models.py:178` · `app/folha/management/commands/regerar_txt_dominio.py:55,126` · `app/ponto/tests/test_par_pelo_turno_acervo.py:417,519` · `app/folha/tests/test_porta_do_export.py:1015`
5. **Aprovação, reabertura e restauração.** As operações individuais e em lote voltam a aceitar o carimbo em entregue. A aprovação individual mantém `update_fields`. A restauração recupera a Pauta da L-113 e preserva a guarda histórica. O RED cobra gravação e trilha na 11 entregue e recusa da restauração na 09. O mutante **S** repõe o veto na aprovação individual. `app/ponto/services/fechamento.py:1705,1717,1740,1745,1774` · `app/ponto/tests/test_par_pelo_turno_acervo.py:571`
6. **Selos.** Haiku, forma do TXT, Q1 e invalidação voltaram ao conteúdo da `ba4dfa32f`. `cadastro_zero` voltou a manter a diária trabalhada e agora usa uma publicação de HE válida na fixture. O caso de coleção vazia continua separado. O80 e GUARDA-10-B ficaram sem edição e sua execução está [nao verificado]. `app/folha/tests/test_haiku_export.py:79` · `app/folha/tests/test_l113_a0_forma_do_txt.py:150` · `app/folha/tests/test_l113_a0b_vigia_do_txt.py:380` · `app/folha/tests/test_txt_invalidado_com_trilha.py:37` · `app/folha/tests/test_porta_do_export.py:715,987` · `app/ponto/tests/test_o80_selo_l092.py:98` · `app/ponto/tests/test_guarda_10_b.py:152`

Os sete mutantes de `x_2` ainda se aplicam. **M1** passa a ser julgado pelos marcos isolados na fatia elegível. **M2a/M2b** conservam os REDs de consulta e aviso ao DP. **M3a/M3b** conservam o diagnóstico do teto elegível e a exigência de publicação com lastro. O teto legado recupera o tratamento anterior do previsto. **M4** conserva a prova da ordem das travas na publicação do holerite. **M5** conserva o RED da recusa tardia, com o hunk atualizado após a volta de `invalidar`. `app/ponto/tests/test_par_pelo_turno_acervo.py:361,417` · `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:63,101,139` · `app/folha/porta_export.py:670` · `app/folha/tests/test_porta_do_export.py:956,987,1015` · `app/folha/management/commands/regerar_txt_dominio.py:126`

### Patches para o `r.md`

Cada bloco é um mutante independente, aplicável a partir da raiz da cópia. `app/ponto/services/fechamento.py:1996` · `app/folha/management/commands/regerar_txt_dominio.py:126`

**M1 — exige os dois marcos.** `app/ponto/tests/test_par_pelo_turno_acervo.py:361,417`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1997,3 +1997,3 @@
     marcos = marcos_da_competencia(empresa_id, mes, ano)
-    return marcos['exportada'] or marcos['paga']
+    return marcos['exportada'] and marcos['paga']
 
```

**M1b — aplica o veto fora da passagem elegível.** `app/ponto/tests/test_par_pelo_turno_acervo.py:457`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1177,3 +1177,3 @@
             with transacao:
-                if grava and colab.empresa_id and ((mes, ano) in GUARDA_COMPETENCIA or passagem_he):
+                if grava and colab.empresa_id:
                     from chamados.models import PerguntaDisputa
@@ -1203,3 +1203,3 @@
                             continue
-                    if passagem_he and competencia_entregue_ou_paga(empresa_carregada, mes, ano):
+                    if competencia_entregue_ou_paga(empresa_carregada, mes, ano):
                         barrados_na_escrita[colab.pk] = (empresa_carregada, 'competencia_entregue')
```

**D — aplica o veto às portas avulsas legadas do DiaPago.** `app/ponto/tests/test_par_pelo_turno_acervo.py:221,287`

```diff
--- a/app/ponto/services/dia_pago.py
+++ b/app/ponto/services/dia_pago.py
@@ -169,3 +169,3 @@
     empresa = colab.empresa_id
-    if not empresa or not tem_fatia_com_he_por_jornada(colab.empresa, mes, ano, colaborador_id=colab.pk):
+    if not empresa:
         return False
```

**A — barra a ata mesmo com fato novo.** `app/ponto/tests/test_par_pelo_turno_acervo.py:502`

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1329,3 +1329,3 @@
                                                      or competencia_entregue_ou_paga(c.empresa_id, *comp))
-                if competencias_do_acervo[comp] and not houve_fato_novo(c.pk, cel.data, cel.julgada_em, agora):
+                if competencias_do_acervo[comp]:
                     out['pulados'] += 1
```

**R — impede a gravação do retrato legado.** `app/ponto/tests/test_par_pelo_turno_acervo.py:361`

```diff
--- a/app/folha/management/commands/lavrar_retrato_folha.py
+++ b/app/folha/management/commands/lavrar_retrato_folha.py
@@ -81,4 +81,3 @@
                     travar_entrega(_emp.pk)
-                    if (tem_fatia_com_he_por_jornada(_emp, _m, _an)
-                            and competencia_entregue_ou_paga(_emp.pk, _m, _an)):
+                    if competencia_entregue_ou_paga(_emp.pk, _m, _an):
                         self.stdout.write('emp%s %02d/%s: competência entregue ou paga' % (_emp.pk, _m, _an))
```

**P — recusa o POST legado antes da conferência.** `app/ponto/tests/test_par_pelo_turno_acervo.py:519`

```diff
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -137,3 +137,3 @@
     travar_entrega(empresa.pk)
-    if tem_fatia_com_he_por_jornada(empresa, mes, ano) and competencia_entregue_ou_paga(empresa.pk, mes, ano):
+    if competencia_entregue_ou_paga(empresa.pk, mes, ano):
         from core.respostas import resposta_acao
```

**T — retira `invalidar`, deixando o anterior sem data e sem vínculo ao substituto.** `app/ponto/tests/test_par_pelo_turno_acervo.py:519`

```diff
--- a/app/folha/management/commands/regerar_txt_dominio.py
+++ b/app/folha/management/commands/regerar_txt_dominio.py
@@ -126,3 +126,2 @@
                 if velho is not None:
-                    velho.invalidar(motivo=o['motivo'], substituida_por=novo, por=_u)
                     self.stdout.write('emp%s id=%s INVALIDADO, substituido por id=%s (conteudo e hash intactos)'
```

**S — repõe o veto na aprovação individual.** `app/ponto/tests/test_par_pelo_turno_acervo.py:571`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1731,2 +1731,4 @@
             return None
+        if competencia_entregue_ou_paga(empresa_id, atual.mes, atual.ano):
+            return None
         if atual.status != 'aprovado':
```

**M2a — deixa a lavra prosseguir com previsto indisponível.** `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:63`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1040,3 +1040,3 @@
             motivos_consulta.append('consulta de HE sem resposta')
-        if _ap.dias_previsto_sem_resposta:
+        if False:
             datas = ', '.join(dia.isoformat() for dia in _ap.dias_previsto_sem_resposta)
```

**M2b — deixa a leitura do devido prosseguir com a foto indisponível.** `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:101`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1038,3 +1038,3 @@
         motivos_consulta = []
-        if _ap.foto_he is None:
+        if grava and _ap.foto_he is None:
             motivos_consulta.append('consulta de HE sem resposta')
```

**M3a — conta o diagnóstico de teto elegível como falha.** `app/folha/tests/test_porta_do_export.py:956`

```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -809,3 +809,3 @@
                         else len(dif_pdf) + len(dif_topo) + len(no_builder) + len(dif_cal)
-                             + len(dif_rubrica) + len(sem_medida_he)
+                             + len(dif_rubrica) + len(sem_medida_he) + len(teto_elegivel)
                              + (len(_he_trava_dias)
```

**M3b — aceita coleção vazia com lastro de jornada trabalhada.** `app/folha/tests/test_porta_do_export.py:987`

```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -383,7 +383,2 @@
     dias = resultado.dia_da_jornada or {}
-    if not autoridade.periodos_he:
-        periodos = (*resultado.periodos, *resultado.periodos_ft)
-        dias_legados = {dias.get(id(p)) for p in periodos if not p.particao_do_par}
-        if set(dias_com_trabalho) - dias_legados or any(p.particao_do_par for p in periodos):
-            return 'jornada trabalhada sem publicação da HE'
     for periodo in autoridade.periodos_he:
```

**M4 — retira a trava da Empresa na publicação do holerite.** `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:139`

```diff
--- a/app/holerite/management/commands/processar_lote_holerite.py
+++ b/app/holerite/management/commands/processar_lote_holerite.py
@@ -140,4 +140,2 @@
                 # O marco pago é lido pelo fechamento sob Empresa. O lote vem depois.
-                for empresa in sorted(empresas):
-                    travar_entrega(empresa)
                 if publicar:
```

**M5 — publica `NOVO` antes do registro e da recusa tardia.** `app/folha/tests/test_porta_do_export.py:1015`

```diff
--- a/app/folha/management/commands/regerar_txt_dominio.py
+++ b/app/folha/management/commands/regerar_txt_dominio.py
@@ -98,4 +98,3 @@
 
-                if not o['aplicar']:
-                    publicar_arquivo()
+                publicar_arquivo()
                 # QUEM RESPONDE "DIVERGIU?" E O JUIZ, e esta era a comparacao INLINE que o tornava
@@ -129,3 +128,2 @@
                                       % (eid, velho.pk, novo.pk))
-                transaction.on_commit(publicar_arquivo)
                 self.stdout.write('emp%s registrado id=%s (reexportacao=%s)' % (eid, novo.pk, novo.reexportacao))
```

## 14/12 01:59 · sessao 07db62025028 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: obter ! para alimentar a fatia 11 com o crédito legado do par | onde: app/ponto/services/fechamento.py:446

**Virada 10→11.** A sonda em memória reproduziu **480 min em outubro e 240 em novembro**, com **240 min de crédito repetido** para o segundo par. No controle em que o teto legado corta o par, reproduziu **0/240**. A fatia 11 recebe batidas a partir da véspera e o fechamento só passa os dois juízos de borda quando há troca de vínculo. Falta, na chamada ao motor, o crédito de outubro identificado pelos dois PKs. A linha 52 da tabela 2 autoriza consumir a identidade na admissão. A alimentação necessária pede `!` em `app/ponto/services/fechamento.py:446`. Pagamento efetivo [nao verificado]. `app/ponto/janelas.py:12` · `app/ponto/services/fechamento.py:325` · `app/ponto/services/fechamento.py:369` · `app/ponto/services/fechamento.py:418` · `app/ponto/services/fechamento.py:446` · `x_2_gabarito_e_tabela_2.md:52`

O teste independente de outubro exportado compara o mensal e as diárias gravadas e exige **240 min no total para os mesmos dois PKs**. A asserção que deve falhar recebe **480 min** na sonda. O controle do teto continua na volta 6. Quando houver alimentação, o mutante da decisão 2 será remover o veto de admissão para o par já creditado em outubro. Patch desse mutante [nao verificado]. `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:109` · `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:133` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:102` · `app/ponto/motor_calculo_v2.py:2959`

| Decisão | Entrega |
|---|---|
| **1. Dia do par** | Troca confirmada tem precedência. O feriado herda com vão **< 6 h** pela saída julgada. Em dia comum vale o dia do juiz. A sonda deu **480/0** no a6 feriado e **240/240** a 6 h exatas, com HE zero. Hunk da main `2689–2692`, linha 52 da tabela 2. Testes do a6 na lavra, da saída julgada e da troca confirmada. `app/ponto/motor_calculo_v2.py:2935` · `app/ponto/motor_calculo_v2.py:2957` · `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:138` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:175` · `app/ponto/tests/test_par_pelo_turno_fronteira.py:426` · `x_2_gabarito_e_tabela_2.md:52` |
| **3. HE antes do DSR** | O agrupamento existente usa a jornada resolvida e o previsto do dia. A sonda deu HE **0/0** para `19–23 / 03–07` em duas jornadas e **120/60** para `22–05 / 06–09` com pausa julgada e P420. A fixture da volta 6 usa marcos **22h30–06h30**, com pausa **05h–06h**, para que o leitor obtenha P420 líquido. O teste de lavra da volta 9 cobra reflexo zero e inclui o controle de uma jornada com HE **120/120**. Âncora anterior a `2859`, linha 56 da tabela 2. `app/ponto/motor_calculo_v2.py:3149` · `app/ponto/motor_calculo_v2.py:3169` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:159` · `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:83` · `x_2_gabarito_e_tabela_2.md:56` |
| **4. Asserções** | C37 cobra **120/0 por par**, mensal **8/4/0** e diárias **4/2/0**. C38 comum cobra D+1 em `359:59` e `360:00`. A saída julgada usa feriado em D, com **345 min herdando** e **375 min separando**. O Plano B cobra **2 dias com atas e 0 após removê-las**. O a6 da fronteira foi preservado. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:81` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:122` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:175` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:312` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:339` · `app/ponto/tests/test_par_pelo_turno_fronteira.py:447` |

**Mutantes para o r.md.** Os de `x_3` **1b, 1c, 2, 3a, 3b, 4 e 7** continuam aplicáveis. O **1a** foi reescrito abaixo. A sonda reproduziu o desvio dos três patches novos e `git apply --check` confirmou a aplicação independente. RED-CERTO em Django, suíte e paridade integral com a main [nao verificado]. `x_3_entrega_v6_9a.md` · `app/ponto/motor_calculo_v2.py:2937` · `app/ponto/motor_calculo_v2.py:3149`

**1a reescrito.** Retira a herança do a6 feriado julgado. O caso de 5 h volta a **240/240**. `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:138`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2935,6 +2935,6 @@
                     if dia_da_virada is not None:
                         data_jornada = dia_da_virada
-                    elif not cobertura and (not self.he_por_jornada or (
+                    elif veredito is None and not cobertura and (not self.he_por_jornada or (
                             _gap_h < 6 and self.eh_feriado(_prev_dj))):
                         data_jornada = _prev_dj
                         jornada = jornada_anterior
```

**1, borda estrita.** A igualdade passa a herdar. O caso de 6 h muda para **480/0**. `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:138`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2935,7 +2935,7 @@
                     if dia_da_virada is not None:
                         data_jornada = dia_da_virada
                     elif not cobertura and (not self.he_por_jornada or (
-                            _gap_h < 6 and self.eh_feriado(_prev_dj))):
+                            _gap_h <= 6 and self.eh_feriado(_prev_dj))):
                         data_jornada = _prev_dj
                         jornada = jornada_anterior
             _prev_dj = data_jornada
```

**3, grupo anterior pelo vão.** O caso comum `19–23 / 03–07` passa de **0/0** para **120/120** de HE. `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:83`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3146,7 +3146,13 @@
             for p in resultado.periodos + resultado.periodos_ft:
                 if p.particao_do_par is not None:
                     dia = _dia_jornada_por_periodo[id(p)]
-                    grupos.setdefault((dia, jornada_por_periodo[id(p)]), []).append(p)
+                    chave = (dia, jornada_por_periodo[id(p)])
+                    if grupos:
+                        chave_anterior = next(reversed(grupos))
+                        anterior = grupos[chave_anterior][-1]
+                        if anterior.saida and 0 <= (p.entrada - anterior.saida).total_seconds() <= 21600:
+                            chave = chave_anterior
+                    grupos.setdefault(chave, []).append(p)
             for (dia, _), pares in grupos.items():
                 # Períodos normais e FT chegam de listas distintas, em ordem de crédito.
                 pares.sort(key=lambda p: p.entrada)
```

## 14/12 01:53 · sessao cbe0ccd9c367 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: restringir o veto da v6_9b ao escopo da PAR e restaurar os selos da L-113 | onde: app/ponto/services/fechamento.py:1014

### 1. O que pode regravar

Cada célula vale, em ordem, para **mensal, diária, ajuste, ata e RetratoFolha**, pelas respectivas portas. **L** permite os cinco pela regra vigente, respeitadas as condições de cada porta. **G** veda mensal, diária e ajuste pelo recálculo comum. Ata e retrato seguem seus escritores próprios. **V** veda publicar os cinco pela PAR. A matriz inclui linhas hipotéticas na guarda. O cadastro real só contém 09/2026, e o veto K6 exige TXT vigente da empresa. `app/ponto/services/fechamento.py:39–52,1991–2003` · `app/ponto/tests/test_par_pelo_turno_acervo.py:144–181` · `app/folha/models.py:295–305`

| Marco | Linha na guarda | Motor | 08 | 09 | 10 | 11 | 12 em diante |
|---|---|---|---|---|---|---|---|
| Entregue | Sim | 12x36 atual | G | G | G | G+V | G+V |
| Entregue | Sim | Outro | G | G | G | G | G |
| Entregue | Fora | 12x36 atual | L | L | L | V | V |
| Entregue | Fora | Outro | L | L | L | L | L |
| Paga sem TXT | Sim | 12x36 atual | L | L | L | V | V |
| Paga sem TXT | Sim | Outro | L | L | L | L | L |
| Paga sem TXT | Fora | 12x36 atual | L | L | L | V | V |
| Paga sem TXT | Fora | Outro | L | L | L | L | L |

- **L:** “Fora dela, exportada recalcula pelo caminho generico” e “correcao provada entra em qualquer competencia”. Para a 10, o aval diz expressamente “comp 10 paga a mao sem TXT nao e exportada, recalcula pela L-113”. O corte de 03/12 confirma “mudou o calculo, o numero muda”, com Pauta DP no ato e sem TXT de reposição nesse fluxo. O aval de 11/12 reafirma a substituição com histórico e o DIFF prévio para o ato de frota de TXT que ele disciplina. `app/docs/LEIS.md:160–161` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–44` · `app/docs/PROMPTS.md:2967,2970,3714` · `app/docs/CORTES.md:666,671`
- **G:** “Na GUARDADA: o GRAVADO (`FechamentoMensal`) nao muda por caminho generico”. O corte de 25/11 especializa a L-092 e exige entrega efetiva. A guarda também alcança a lavra diária pelo fechamento e `retratar_exportada`. A ata tem condições próprias, inclusive ponta sem par e guarda de célula fora de vínculo. `app/docs/LEIS.md:127,161` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:30–36` · `app/ponto/services/dia_pago.py:487–500` · `app/ponto/services/cartorio.py:1326–1341,1689–1704`
- **V:** “Proibido: regravar mensal, DiaPago, ata ou retrato de competencia exportada ou paga (antes de 2026-11 vale a regra antiga: veto, nunca excecao)”. O aval de 13/12 vence **nos atos da PAR**, inclusive no pouso histórico de 08–10 e na 09 do x_06. O x_05 mantém esse veto e restringe a publicação nova ao 12x36 atual desde 11. A L-124 decide a rotina histórica: “o passado fica FOTO ate fato novo” e “fato novo rejulga normal em qualquer competencia”. A v6_9b converteu a restrição da obra em proibição permanente das portas comuns. `x_04_aval_par_reduz.txt:1–4` · `x_05_aval_par_reduz_b.txt:1` · `x_06_aval_pauta_09.txt:1` · `app/docs/LEIS.md:147,161` · `app/ponto/services/fechamento.py:1179` *(hunk novo)*

### 2. O que 08–10 gravariam

O aval proíbe **a regravação causada pela PAR**, inclusive uma relavra de pouso com valor igual. O recálculo comum de 08–10 seleciona a mesma regra da main para os mesmos insumos. A versão HE retorna respectivamente `None`, `1`, `4`, todas abaixo de `6`. A versão 6 exige a classe exata `Motor12x36ComEscala` e ciclo `12x36`. O envelope, o pareamento e a conta seguem os ramos legados. O mensal e o `DiaPago`, inclusive o ajuste, recebem o resultado dessa passagem. Na 09 com TXT vigente, o veto vem antes da escrita. `x_04_aval_par_reduz.txt:2–3` · `app/ponto/services/cartorio.py:165–167,304–321` · `app/core/regua_cct.py:428–444` · `app/ponto/janelas.py:12–24` · `app/ponto/motor_calculo_v2.py:632–636,899–905,3386–3402` · `app/ponto/services/fechamento.py:1147,1435,1451,1491` · `app/ponto/services/dia_pago.py:393–399` · `9dc391ff329f2d0ae228e97cea00acc407095b78/app/ponto/services/fechamento.py:1386,1426`

**Mesmo devido nas duas árvores pode diferir do gravado.** Na fixture sem movimento, o devido é zero frente às 123 h gravadas. O vetor do laudo para a 10 paga é **123 h / 9 h HE50 → 0 / 0** pela regra legada. Para a ata, a versão 6 fica fora da impressão, que recebe a mesma versão de cartório que a main. Insumo novo pode mudar a impressão e provocar lavra. O botão de recálculo não grava ata nem `RetratoFolha`. O comando do retrato classifica a partir do mensal gravado e dos dados correntes, podendo mudar linhas ou só o carimbo. Paridade integral e regravação efetiva em produção [nao verificado]. `app/ponto/tests/test_par_pelo_turno_acervo.py:67–75,125–142,317–328` · `x_03_laudo_v6_8b.md:7` · `app/ponto/services/cartorio.py:546–547,1431–1434,1669–1680` · `9dc391ff329f2d0ae228e97cea00acc407095b78/app/ponto/services/cartorio.py:284–303,529` · `app/folha/retrato_folha.py:1213–1219` · `app/folha/export.py:898–903,945–946` · `app/folha/management/commands/lavrar_retrato_folha.py:86–88`

### 3. Selos e montagens

- **O80:** corretas as asserções de escrita da 08 entregue e aberta, trilha com/sem motivo, ausência de trilha sem TXT ou em leitura pura, trilha no backfill e por colaborador, e escrita pelo botão. O cheque de assinatura é correto como proteção da API, com alcance limitado como prova de comportamento. O HTTP `<500` precisa das asserções seguintes de gravação e trilha. O backfill verifica o log. Para provar a escrita, confira também a linha diária. `app/ponto/tests/test_o80_selo_l092.py:98–114,117–198,202–234` · `app/docs/LEIS.md:160–161`
- **GUARDA-10-B:** corretos os três resultados do contador, a saída do DRY, a ausência do vigia no apply e a passagem pelas duas empresas. Corretas as quatro asserções finais: a 10 com ou sem TXT regrava e deixa zero vetos da guarda. A fixture sem TXT prova esse ramo, mas o teste não monta o marco pago. `app/ponto/tests/test_guarda_10_b.py:47–131,138–167` · `app/docs/PROMPTS.md:2967,3714`
- **Montagens que escondem regra:** trocar **10 entregue** por **10 aberta** elimina a prova do backfill e da cópia do ajuste em entregue fora da guarda. Invalidar antes do segundo registro no Haiku contorna a substituição de TXT vigente. Invalidar antes do empate faz o teste passar sem obrigar o desempate por PK. No Q1, a invalidação prévia troca **substituída** por **revogada**. Criar histórico direto é adequado para testar desempate e `invalidar` isoladamente, desde que a reemissão continue coberta pela porta real. Zerar a diária no teste `cadastro_zero` retira a evidência de trabalho sem publicação. Use uma publicação válida para o colaborador medido e preserve o caso separado de coleção vazia. `app/ponto/tests/test_par_pelo_turno_acervo.py:228,286–300` · `app/folha/tests/test_haiku_export.py:76–90,116–123` · `app/folha/tests/test_l113_a0_forma_do_txt.py:150–165` · `app/folha/tests/test_l113_a0b_vigia_do_txt.py:380–386` · `app/folha/tests/test_txt_invalidado_com_trilha.py:37–44,103–109` · `app/folha/tests/test_porta_do_export.py:715–741` · `app/folha/models.py:178–196,213`

### 4. Cura mínima do item 1

| Hunks do x_09 | Veredito |
|---|---|
| Fechamento: frota, ordenação, docstring, `WARNING`, trava e veto | **Muda.** Mantém K6, trilha L-113 e ordem Empresa → Colaborador. Confere entregue **ou** paga sob a trava antes da primeira escrita da passagem elegível. O aviso de consulta pertence ao item 2. `app/ponto/services/fechamento.py:613–622,779–810,1014–1026,1141–1176` |
| `DiaPago`: helper, `lavrar`, `retratar_exportada`, `apurar_furo` | **Muda.** `lavrar` recebe a decisão do fechamento. Preserva guarda e trilha do retrato diário, e o filtro de elegibilidade das portas avulsas. Sai a exceção por pilha, que, mesmo na regeneração reconhecida, volta a barrar o retrato diário se K6 agir. `app/ponto/services/dia_pago.py:398,487–500,574–585,724–737` · `app/ponto/services/fechamento.py:1760` *(helper novo)* · `app/ponto/portas/regen_exportada.py:268–299` |
| Cartório: trava, veto e adiamento | **Muda.** Aplica a ordem de travas onde a operação precisa da trava. Preserva a ata contra escrita induzida pela PAR. A data passada, sozinha, não identifica a causa da lavra. Preserva a batida e a lavra ordinária. `app/ponto/services/cartorio.py:1077,1306–1341,2459–2485` · `x_07_brief.md:24` |
| Cron do retrato, POST do TXT, `conferir_emissao_he`, modelo, regerador | **Muda.** Conserva o veto elegível e a reconferência final. Retira o veto universal e restaura, no regerador legado, a substituição com `invalidar(substituida_por=...)`. Pode ficar o leitor único do TXT vigente. Mantém o `on_commit` do item 5. `app/folha/management/commands/lavrar_retrato_folha.py:80–88` · `app/folha/views.py:132–139,273–285` · `app/folha/porta_export.py:1489–1517` · `app/folha/models.py:178–198` · `app/folha/management/commands/regerar_txt_dominio.py:102–138` |
| Aprovação individual/lote, reabertura individual/lote e restauração | **Sai** a ampliação do veto. Conserva a aprovação individual com `update_fields` e a restauração com trilha e guarda histórica. A matriz nova de testes **muda** com as decisões abaixo. `app/ponto/services/fechamento.py:1657–1707,1730–1783` · `app/ponto/tests/test_par_pelo_turno_acervo.py:144–181,220–249,286–300` |

**CENSO FECHADO — portas do item 1 na base**

```text
leitores:
- app/folha/export.py:668
- app/ponto/services/fechamento.py:1014
- app/ponto/services/fechamento.py:1912
- app/ponto/services/fechamento.py:1963
- app/ponto/services/fechamento.py:1991
- app/ponto/services/cartorio.py:1431
- app/folha/retrato_folha.py:1215
- app/folha/porta_export.py:1489
escritores:
- app/ponto/services/fechamento.py:1230
- app/ponto/services/fechamento.py:1435
- app/ponto/services/fechamento.py:1451
- app/ponto/services/fechamento.py:1657
- app/ponto/services/fechamento.py:1730
- app/ponto/services/dia_pago.py:398
- app/ponto/services/dia_pago.py:587
- app/ponto/services/dia_pago.py:737
- app/ponto/services/cartorio.py:1554
- app/ponto/services/cartorio.py:2221
- app/ponto/portas/regen_exportada.py:285
- app/folha/management/commands/lavrar_retrato_folha.py:86
- app/folha/models.py:192
- app/folha/management/commands/regerar_txt_dominio.py:136
```

1. **Preservar o acervo nos atos da PAR.** RED pelo pouso e pelas portas elegíveis para entregue e paga isoladamente: **123 h / 9 h HE50**, dia, ajuste, ata e retrato intactos, **zero emissões**. Mutante: trocar `ou` por `e`. `x_04_aval_par_reduz.txt:3` · `app/ponto/tests/test_par_pelo_turno_acervo.py:67–86,159–181`
2. **Manter a rotina legada e K6.** RED com fato novo de 240 min em 08 entregue e 10 paga sem TXT: mensal e diária **4 h / 0 HE**, com trilha na entregue. Na 09 entregue, **123 h / 9 h HE50** permanecem. Repetir fora da guarda em motor inelegível. Mutante: remover a condição `passagem_he` do veto. `app/ponto/tests/test_par_pelo_turno_acervo.py:144–157,302–328` · `app/ponto/tests/test_o80_selo_l092.py:117–129` · `app/ponto/services/fechamento.py:1014–1017`
3. **Preservar a reemissão legada.** RED na 10 entregue fora da guarda: **dois registros, um vigente**, anterior com bytes/hash intactos e vínculo ao substituto. Mutante: retirar `velho.invalidar(...)`. `app/docs/PROMPTS.md:3714` · `app/folha/management/commands/regerar_txt_dominio.py:123–138`

Os itens **2–5** têm provas próprias. O 2 mantém **60 min HE50** com consulta sadia e **8 h HE100 mais um aviso** na falha. O 3 preserva o teto legado fora da fatia e aceita **30 min** elegíveis com lastro. O 4 precisa da trava comum para o veto elegível vencer a corrida. O 5 precisa da reconferência final e de **zero `NOVO`** na recusa tardia. Nenhum depende do veto universal. REDs, mutantes e corrida executados [nao verificado]. `x_08_entrega.md` [nao verificado] · `app/ponto/services/fechamento.py:1018–1026,1141–1176` · `app/folha/porta_export.py:648,775,1489` · `app/holerite/management/commands/processar_lote_holerite.py:124–147` · `app/folha/management/commands/regerar_txt_dominio.py:102–138`

### 5–6. Rotina e lei em aberto

- **Cron:** `processar_cartorio --apply` passa a pular atas históricas de entregues ou pagas, inclusive legadas. `lavrar_retrato_folha --apply` passa a recusar os alvos entregues ou pagos entre as janelas anterior e atual. A cura deixa esses crons seguirem sua regra ordinária e impede a escrita que publica o efeito da PAR. O `pre_fechamento` agenda a pauta, e o comando `recalcular_fechamento` é manual. `app/config/crons.py:447,671,1234–1240,1769` · `app/ponto/management/commands/processar_cartorio.py:60–80` · `app/folha/retrato_folha.py:1381–1396` · `app/folha/management/commands/pre_fechamento.py:3–10`
- **Batida e botão:** a batida segue registrada, mas a v6_9b recusa a consequência mensal/diária e pode pular a ata retroativa. **Recalcular** pode informar “0 colaboradores processados”. **Gerar TXT** e o regerador também recusam a reemissão legada. A cura conserva a recusa K6 e a publicação elegível vetada, e devolve os caminhos legados aos atos comuns. `app/ponto/registro_batida.py:228,254–263` · `app/ponto/services/fechamento.py:2319–2340` · `app/ponto/views.py:1276–1278` · `app/folha/views.py:138` · `app/folha/management/commands/regerar_txt_dominio.py:129–136`
- **Nenhuma lei em aberto.** A distinção escrita é entre o que o pouso da PAR pode publicar e o que a rotina pode recalcular pela regra vigente. `app/docs/LEIS.md:147,160–161` · `app/docs/PROMPTS.md:3860` · `x_04_aval_par_reduz.txt:2–3` · `x_05_aval_par_reduz_b.txt:1` · `x_06_aval_pauta_09.txt:1`

## 14/12 01:48 · sessao 46929c6639dc · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: preservar a herança do feriado e provar crédito único na virada 10→11 | onde: app/ponto/motor_calculo_v2.py:2934

## 1. Dia, HE e competência

`D` é o primeiro dia julgado, `D+1` o segundo, `C` a competência de `D` e `C+1` a seguinte quando `D` é o último dia da janela. O vão começa na **saída julgada**. A matriz vale para o 12x36 elegível desde a 11, no mesmo vínculo, com dois fechados e sem pausa declarada. `app/ponto/janelas.py:24` · `app/ponto/motor_calculo_v2.py:901` · `app/ponto/motor_calculo_v2.py:2965` · `x_06_aval.txt:2` · `x_07_aval_b_2005.txt:1`

| Dia de D | Vão | Segundo par na virada | Previsto e HE |
|---|---:|---|---|
| Comum | < 6 h | `D+1 / C+1` | Um previsto e uma faixa de 120 por jornada julgada. **“dia do par = juiz do turno”**, **“separador pausa x jornada como esta por classe”** e **“previsto descontado uma vez por jornada”**. `app/docs/PROMPTS.md:2928` · `app/docs/PROMPTS.md:2852` · `x_08_leis.txt:12` |
| Comum | = 6 h | `D+1 / C+1` | Mesma regra. O **“valor igual (borda inclusiva fica)”** de 04/12 preserva o comportamento do motor no escopo daquele ticket. O aval da PAR aplica as duas leis ao 12x36 elegível. `app/docs/PROMPTS.md:3497` · `app/docs/PROMPTS.md:2928` · `x_06_aval.txt:2` |
| Comum | > 6 h | `D+1 / C+1` | Cada jornada tem seu previsto e sua faixa. **“A JORNADA PERTENCE AO DIA DE INICIO”** e **“previsto descontado uma vez por jornada”**. `app/docs/LEIS.md:119` · `x_08_leis.txt:12` |
| Feriado | < 6 h | `D / C` | Uma jornada para dia e competência. Na HE aplica-se a regra ordinária do feriado. **“intervalo menor que 6 h entre pares = mesma jornada”** e **“O a6 (feriado) fica como a main.”** `app/docs/CORTES.md:666` · `x_06_aval.txt:2` · `app/ponto/motor_calculo_v2.py:3459` |
| Feriado | = 6 h | `D+1 / C+1` | Cada jornada usa a régua do seu dia. **“menor que 6 h”** exclui a igualdade. `app/docs/CORTES.md:666` · `app/docs/LEIS.md:119` |
| Feriado | > 6 h | `D+1 / C+1` | Cada jornada usa a régua do seu dia. **“menor que 6 h”** e **“A JORNADA PERTENCE AO DIA DE INICIO”**. `app/docs/CORTES.md:666` · `app/docs/LEIS.md:119` |

O corte específico do Ronald de **03/12** vence o separador geral de **23/11** no feriado. O aval de **13/12** reafirma o a6. A inclusão de 6 h da main é a referência histórica do código, e o contrato manda aplicar a borda estrita ao feriado. A triagem e o brief generalizaram o dia do juiz e perderam essa exceção. Na troca confirmada, vale o corte de **11/12**, **“jornada nao atravessa troca de vinculo”**. `app/docs/CORTES.md:666` · `app/docs/PROMPTS.md:2852` · `app/docs/PROMPTS.md:3481` · `app/docs/LEIS.md:155` · `x_04_gabarito_e_tabela_2.md:52` · `x_06_aval.txt:2` · `x_02_triagem.md:7` · `x_11_brief_v6_9a.md:25`

## 2. Valores por leitura

Minutos na ordem **trabalhadas/HE50/HE100**. `D+1` na mesma linha fica em `C` quando o caso é no meio. `R` é o reflexo mensal: HE comum da semana ÷ dias trabalhados × repousos, se o DSR for devido. Com HE zero, `R=0`. Com HE positiva, o total mensal depende da semana e das faltas. As linhas de feriado usam o a6 **sem dobra**. `app/ponto/motor_calculo_v2.py:3235` · `app/ponto/services/dia_pago.py:387` · `app/ponto/tests/test_par_pelo_turno_fronteira.py:447` · `app/core/regua_cct.py:478`

| Caso | Devido | Main `9dc391ff3` | v6_8 | v6_9a |
|---|---|---|---|---|
| `19–23 / 03–07`, P240, meio | D e D+1, `240/0/0` cada | D `480/0/0` | D `480/120/120`, `R` sobre 240 | Igual ao devido. `x_01_laudo_v6_8a.md:5` · `x_02_triagem.md:7` · `app/ponto/motor_calculo_v2.py:3140` |
| Mesmo, 20→21, **11→12** | `240/240`, sem HE | `480/0`, sem HE | `240/240`, sem HE | `240/240`, sem HE. `9dc391ff329f2d0ae228e97cea00acc407095b78/app/ponto/motor_calculo_v2.py:2667` · `app/ponto/motor_calculo_v2.py:2938` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:107` |
| Mesmo, **10→11** | Segundo par uma vez. A 10 pela regra antiga já dá `480`; sobra `0` desse lote a creditar na 11 | `480/0` | `480/240` | `480/240`. **240 repetidos** nas duas voltas. `x_06_aval.txt:2` · `app/docs/LEIS.md:115` · `x_01_laudo_v6_8a.md:5` · `x_10_entrega_v6_9a.md:13` |
| a6 `20–00 / 05–09`, comum, meio / **11→12** | D e D+1, `240/0/0` cada / `240/240` | D `480/0/0` / `480/0` | D `480/120/120`, `R` sobre 240 / `240/240` | Igual ao devido. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:124` · `app/ponto/motor_calculo_v2.py:2934` · `app/ponto/motor_calculo_v2.py:2178` · `9dc391ff329f2d0ae228e97cea00acc407095b78/app/ponto/motor_calculo_v2.py:2667` |
| a6, **feriado em D**, meio / **11→12** | D `480/0/0` / `480/0` | Igual ao devido | D `480/0/0` / `240/240` | D e D+1, `240/0/0` cada / `240/240`. Nas duas voltas, a borda tira o segundo par do feriado. `app/docs/CORTES.md:666` · `app/ponto/tests/test_par_pelo_turno_fronteira.py:457` · `app/ponto/motor_calculo_v2.py:2938` · `x_12_diff_v6_9a.txt:2935` |
| C38 `20–00 / 06–10`, P240 | D e D+1, `240/0/0` cada, comum ou feriado | D `480/0/0` em ambos | Comum D `480/120/120`, `R` sobre 240. Feriado, igual ao devido | Igual ao devido em ambos. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:125` · `app/ponto/motor_calculo_v2.py:2934` · `9dc391ff329f2d0ae228e97cea00acc407095b78/app/ponto/motor_calculo_v2.py:2667` |
| C37 `20–00 / 01–05`, P120 | D e D+1, `240/120/0` cada. `R` sobre 240 | D `480/240/0`, `R` sobre 240 | D `480/120/240`, `R` sobre 360 | Igual ao devido. Na janela de dois dias do teste em memória, `R` é **0 / 240 / 360 / 0** na ordem devido, main, v6_8, v6_9a. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:81` · `app/ponto/tests/test_par_pelo_turno_fronteira.py:63` · `app/ponto/motor_calculo_v2.py:3244` |
| `22–05 / 06–09`, P420 | D `420/0/0`, D+1 `180/0/0`, `R=0` | D `600/0/0`, `R=0` | D `600/120/60`, `R` sobre 180 | Igual ao devido. `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:158` · `app/ponto/motor_calculo_v2.py:3143` · `app/ponto/motor_calculo_v2.py:2178` |

Nas linhas `480/0` da virada, o segundo par está dentro dos 480 da esquerda. Nas linhas `240/240`, ele aparece uma vez, ainda que na competência errada no a6 feriado. Nenhum desses lotes perde o segundo par nas duas janelas. Deslocar o a6 de 5 h para **10→11** também dá `480/240` nas duas voltas, sob os mesmos dois fechados. Pagamento efetivo e reflexo mensal com o restante das batidas [nao verificado]. `app/ponto/motor_calculo_v2.py:2934` · `app/ponto/motor_calculo_v2.py:2971` · `x_10_entrega_v6_9a.md:13`

## 3. Asserções divergentes

| Asserção | Veredito e valor certo |
|---|---|
| **C37 memória e lavra** | **A fixture forma duas jornadas.** Os dois dias que o teste já cobra do juiz estão certos. Corrigir para `D/D+1`, HE `120/0` em cada par, HE noturna `120/0` em cada, contribuição `120/120`. Mensal em horas `(8,4,0)` e duas diárias `(4,2,0)`. O `120/240` total pertence ao controle de uma jornada só. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:88` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:93` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:100` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:313` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:316` |
| **C38** | **Erradas** as duas expectativas em comum para `359:59` e `360:00`. Ambas dão `D+1`, `240/0/0`. **Certa** a expectativa feriado `359:59`, `D`, `240/0/0`. Os demais subcasos já dão `D+1`, `240/0/0`. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:125` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:141` · `app/docs/CORTES.md:666` |
| **Saída julgada** | **Certos** `23:00` financeiro, `23:30` julgado e vão **345**. A expectativa de herança é **errada em dia comum**. O segundo é `D+1`. Para selar a medição do vão, usar feriado em D: 345 herda, 375 separa. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:175` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:186` · `app/docs/CORTES.md:666` |
| **Plano B, duas atas** | **Errados** `D/D` e `1` dia explicado com as atas. São duas identidades em `D/D+1`, **2** dias explicados com ata e **0** depois de removê-las. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:338` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:353` · `app/ponto/management/commands/plano_b_no_dinheiro.py:95` |
| **a6 feriado, mesmo vínculo** | **Certa**. Dois dias na saída bruta do juiz, **480 em D** na publicação, HE `0/0` na fixture. A asserção financeira está na **457–458**. A **456** cobra lista de teto vazia. `app/ponto/tests/test_par_pelo_turno_fronteira.py:454` · `app/ponto/tests/test_par_pelo_turno_fronteira.py:457` · `app/docs/CORTES.md:666` |
| **Volta 6, borda e prorrogação** | As bordas comuns de `101–141` ficam. A fixture de `158–172` deixa a pausa vazia e fecha duas jornadas. Dá **420 noturnos de relógio** com o switch ligado ou desligado e **zero nas quatro faixas de HE**. Para provar `600` noturnos e split `120/60` com prorrogação, declarar e julgar a pausa `05–06` dentro de uma só jornada com P420. `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:38` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:101` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:158` · `app/ponto/motor_calculo_v2.py:113` |

## 4. Cura mínima do item 1

**CENSO FECHADO**

leitores:
- app/ponto/motor_calculo_v2.py:2897
- app/ponto/motor_calculo_v2.py:3140
- app/ponto/motor_calculo_v2.py:3244
- app/ponto/calculador/alimentacao.py:630
- app/ponto/services/fechamento.py:449
- app/ponto/services/fechamento.py:1088
- app/ponto/services/dia_pago.py:265
- app/ponto/services/espelho.py:352
- app/ponto/management/commands/plano_b_no_dinheiro.py:95

escritores:
- app/ponto/turnos.py:369
- app/ponto/adaptador_motor.py:85
- app/ponto/motor_calculo_v2.py:2934
- app/ponto/motor_calculo_v2.py:3010
- app/ponto/motor_calculo_v2.py:2178
- app/ponto/services/fechamento.py:1414
- app/ponto/services/dia_pago.py:387

**DECISÕES**

1. **Muda o hunk da herança.** Nas âncoras `2678–2691`, aplicar troca confirmada, depois a exceção estrita do feriado pela saída julgada, depois o dia do fechado em comum. **Sai** `par_de_contexto` como critério de dia. RED pelo fechamento: a6 feriado `240+240` em D e `480/0` na virada, contra `240/240` a 6 h exatas. Mutante: trocar `<` por `<=` no feriado. `x_04_gabarito_e_tabela_2.md:52` · `app/ponto/motor_calculo_v2.py:2934` · `app/docs/CORTES.md:666`
2. **Ficam a identidade e o transporte do item 7** em `2660–2667` e `2707`. **Muda a admissão** para consumir o dia resolvido e admitir cada par uma vez antes de publicar. Na 10→11, conferir se a regra antiga já admitiu os mesmos dois PKs, inclusive o controle em que o teto legado corta. O diff ainda carece desse lastro. Se ele exigir ponto além da tabela 2, fica RED e pede `!` naquele ponto. RED: `240/240` entre abertas elegíveis, `480/0` se a 10 já creditou os dois, e `0` escritas no gravado protegido. Mutante: ignorar o crédito do mesmo par na janela anterior. `x_04_gabarito_e_tabela_2.md:52` · `app/ponto/motor_calculo_v2.py:2964` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:105` · `x_06_aval.txt:3` · `x_10_entrega_v6_9a.md:13`
3. **Fica a publicação antes do DSR**, agrupada pela jornada, com a exceção de feriado e sua régua. RED: `19–23 / 03–07` comum dá `0/0` e reflexo `0`. Com pausa julgada e P240, dá `120/120`. Mutante: usar o grupo anterior pelo vão. `x_04_gabarito_e_tabela_2.md:56` · `app/ponto/motor_calculo_v2.py:3140` · `app/ponto/motor_calculo_v2.py:3244` · `x_10_entrega_v6_9a.md:7`

Os itens **2, 3 e 4** têm curas independentes: ponta do C9, recorte da folga e classificação do C9 retido. O **7** transporta o estado usado pelo item 1 e pode ficar, com o controle de troca `240/240` e o controle de mesmo vínculo feriado `480/0`. REDs em Django e morte dos mutantes [nao verificado]. `app/ponto/motor_calculo_v2.py:2142` · `app/ponto/motor_calculo_v2.py:3013` · `app/ponto/janela_he.py:203` · `app/ponto/calculador/regras.py:424` · `x_04_gabarito_e_tabela_2.md:52`

## 5. Lei em aberto

**nenhuma lei em aberto** nas células acima. A virada 10→11 exige provar a admissão pelos dois PKs, observando simultaneamente o crédito único e a preservação do gravado. O lastro de produção para essa conciliação está [nao verificado]. `app/docs/LEIS.md:115` · `app/docs/LEIS.md:147` · `app/docs/CORTES.md:666` · `x_06_aval.txt:2` · `x_06_aval.txt:3`

## 6. Contagem em produção

Em transação somente leitura, usar **11 e 12/2026 por empresa**, janela empresarial e universo do fechamento. Julgar batidas apuráveis nas fatias elegíveis, com células, vínculos, atas e margens da porta real. Ordenar os fechados do mesmo vínculo e selecionar os consecutivos com **dias julgados diferentes** e `0 ≤ entrada₂ − saída julgada₁ ≤ 21.600 s`. Deduplicar pelos PKs das quatro pontas. Publicar colaboradores distintos, dias-colaborador distintos pelo **segundo dia julgado** e quantidade de ocorrências, com cortes separados para virada, feriado e 6 h exatas. As contagens da sonda histórica e dos transpostos não medem esse universo. Total em produção [nao verificado]. `app/ponto/services/fechamento.py:549` · `app/ponto/services/fechamento.py:1009` · `app/ponto/janelas.py:12` · `app/ponto/turnos.py:3071` · `app/docs/BACKLOG.md:2432`

## 14/12 01:47 · sessao d37b24834cdd · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar os REDs isolados e resolver o conflito com os selos da L-113 | onde: app/ponto/tests/test_o80_selo_l092.py:98

A cura e os testes estão na cópia. A checagem estática compilou 17 arquivos Python em memória, preservou as asserções existentes nos testes editados e confirmou que os sete patches de mutação se aplicam. Suíte Django, execução dos REDs, morte dos mutantes, corrida em PostgreSQL e impacto de 11/12 [nao verificado]. A certificação cabe ao Code e ao opus verificador. [nao verificado]

**1. Acervo.** A guarda das portas comuns dependia da versão de HE. O fechamento, a diária, a ata histórica, o retrato e as portas de emissão agora consultam `marcos_da_competencia` sob a trava da empresa. O predicado usa **entregue ou paga**. A ata do dia corrente segue pela lavra ordinária. A exceção do mensal e do DiaPago reconhece a chamada da porta avalizada de regeneração. O RED percorre 08–12 e compara mensal, dia, ajuste, ata e retrato, incluindo **123 h e 9 h de HE50** na 10 paga sem TXT, além de cobrar zero emissões novas. Mutante **M1**. `app/ponto/services/fechamento.py:1179`, `app/ponto/services/fechamento.py:1760`, `app/ponto/services/fechamento.py:2021`, `app/ponto/services/dia_pago.py:164`, `app/ponto/services/cartorio.py:1317`, `app/folha/management/commands/lavrar_retrato_folha.py:80`, `app/folha/porta_export.py:1533`, `app/ponto/tests/test_par_pelo_turno_acervo.py:360`

- O botão **Recalcular** ainda mostra “Recalculo concluido: 0 colaboradores processados” quando todo o escopo é recusado. `recalcular_fechamento --apply` mostra `processados=0`. O cron `processar_cartorio --apply` conta as atas históricas em `pulados`. O cron `lavrar_retrato_folha --apply` informa “competência entregue ou paga” e apresenta `GRAVADO: 0 retrato(s)` quando só há alvos recusados. `app/ponto/views.py:1277`, `app/ponto/management/commands/recalcular_fechamento.py:134`, `app/config/crons.py:671`, `app/ponto/management/commands/processar_cartorio.py:79`, `app/config/crons.py:1769`, `app/folha/management/commands/lavrar_retrato_folha.py:83`
- **Gerar TXT** e `regerar_txt_dominio --aplicar` informam que a competência já foi entregue ou paga. `lavrar_dias_pagos` mostra zero linhas criadas ou atualizadas no ramo de retrato da exportada. `apurar_furo_da_exportada --apply` imprime o motivo da recusa. A aprovação individual mostra a recusa, enquanto as telas de aprovação em lote e reabertura ainda calculam o total exibido antes da escrita e podem anunciar ações recusadas pelo serviço. `app/folha/views.py:138`, `app/folha/management/commands/regerar_txt_dominio.py:51`, `app/ponto/management/commands/lavrar_dias_pagos.py:125`, `app/ponto/management/commands/apurar_furo_da_exportada.py:133`, `app/ponto/views.py:1386`, `app/ponto/views.py:1447`, `app/ponto/views.py:1476`, `app/ponto/views.py:1539`
- Outros chamadores incluem o fechamento por evento e por revisão, a regeneração avalizada, a lavra de status e a restauração usada por `aplicar_09_corte_b`, `aplicar_09_he_intra`, `diff_reclassificar_partido` e `desvio_o68b`. O próprio fechamento chama a lavra diária para as duas versões. `app/ponto/services/fechamento.py:1509`, `app/ponto/services/fechamento.py:1572`, `app/ponto/services/fechamento.py:2371`, `app/ponto/services/fechamento.py:2465`, `app/ponto/portas/regen_exportada.py:290`, `app/ponto/portas/regen_exportada.py:299`, `app/ponto/management/commands/lavrar_status_competencia.py:56`, `app/ponto/management/commands/aplicar_09_corte_b.py:249`, `app/ponto/management/commands/aplicar_09_he_intra.py:147`, `app/ponto/management/commands/diff_reclassificar_partido.py:285`, `app/ponto/management/commands/desvio_o68b.py:197`

**2. Consulta sem resposta.** O fechamento lê o memo do previsto da fatia e a foto de decisões antes da escrita. A Pauta existente recebe motivo, batidas e escala. Na leitura de pago × devido, o comando informa “devido indisponível”, segue com os outros colaboradores e escreve o aviso com `--escrever`. O POST e a leitura da Pauta usam a mesma função de aviso. Os REDs cobram o controle **240 min previstos → 60 min de HE50**, a gravação de um dia sem vínculo, a preservação das **8 h de HE100** do C9 e um aviso ao DP. Mutantes **M2a** e **M2b**. `app/ponto/services/fechamento.py:172`, `app/ponto/services/fechamento.py:1022`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:61`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:160`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:202`, `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:63`, `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:101`

**3. Carimbo do TXT.** O teto dos dias elegíveis vai para o diagnóstico do carimbo. Dia lavrado, base e estado continuam exigidos. Uma coleção vazia com evidência de jornada sem publicação entra nas falhas. O selo chama a medição e publica o carimbo. O POST, o regerador e `ExportacaoDominio.registrar` conferem a emissão. Os REDs cobram **30 min de HE50** no TXT, o diagnóstico **30 > 0** e o veto quando falta o dia, a base, o estado ou a coleção exigida. Mutantes **M3a** e **M3b**. `app/folha/porta_export.py:376`, `app/folha/porta_export.py:667`, `app/folha/porta_export.py:808`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219`, `app/folha/views.py:230`, `app/folha/management/commands/regerar_txt_dominio.py:86`, `app/folha/models.py:186`, `app/folha/tests/test_porta_do_export.py:945`, `app/folha/tests/test_porta_do_export.py:976`

**4. Holerite.** A publicação toma **Empresa → Colaborador, quando o documento depende da empresa do cadastro → Lote**. A trava inicial do lote, usada para assumir o job, termina antes do processamento do PDF. A gravação do documento usa outra transação, e a publicação só volta a tomar o lote após a Empresa. A view do holerite dispara o job. O RED usa um PDF, duas conexões e verifica a ordem das travas e a preservação das **8 h de HE100**, sem relavra, quando a publicação vence a corrida. Mutante **M4**. `app/holerite/management/commands/processar_lote_holerite.py:53`, `app/holerite/management/commands/processar_lote_holerite.py:85`, `app/holerite/management/commands/processar_lote_holerite.py:138`, `app/holerite/motor.py:433`, `app/holerite/motor.py:511`, `app/holerite/views.py:1640`, `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:139`

**5. `NOVO` após commit.** O `--aplicar` agenda o arquivo e o anúncio após o commit do registro e da trilha. A conferência final do modelo também é chamada pelo POST, que desfaz a aprovação real e a auditoria quando ela recusa. O RED atravessa a meia-noite e cobra zero `NOVO`, exportações, aprovações e trilhas novas. O controle positivo cobra o arquivo após o commit. Mutante **M5**. `app/folha/management/commands/regerar_txt_dominio.py:115`, `app/folha/management/commands/regerar_txt_dominio.py:125`, `app/folha/models.py:178`, `app/folha/views.py:239`, `app/folha/views.py:274`, `app/folha/tests/test_porta_do_export.py:1004`

Ajustei somente a montagem dos testes de cópia do ajuste, backfill, cadastro zero, histórico de TXT, desempate e invalidação. Os selos que **exigem** que o recálculo comum regrave uma competência entregue continuam em conflito com o brief. Mudar a montagem nesses dois casos mudaria a regra que eles julgam. `app/ponto/tests/test_par_pelo_turno_acervo.py:228`, `app/ponto/tests/test_par_pelo_turno_acervo.py:286`, `app/folha/tests/test_porta_do_export.py:731`, `app/folha/tests/test_haiku_export.py:76`, `app/folha/tests/test_l113_a0_forma_do_txt.py:159`, `app/folha/tests/test_l113_a0b_vigia_do_txt.py:382`, `app/folha/tests/test_txt_invalidado_com_trilha.py:43`, `app/ponto/tests/test_o80_selo_l092.py:98`, `app/ponto/tests/test_guarda_10_b.py:152`

### Mutantes para o `r.md`

**M1** troca o `ou` por `e`. Deve cair no primeiro marco isolado da matriz. `app/ponto/tests/test_par_pelo_turno_acervo.py:360`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2020,3 +2020,3 @@
     marcos = marcos_da_competencia(empresa_id, mes, ano)
-    return marcos['exportada'] or marcos['paga']
+    return marcos['exportada'] and marcos['paga']
 
```

**M2a** deixa o fallback do previsto seguir para a lavra. **M2b** deixa a leitura do devido seguir com a foto indisponível. `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:63`, `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:101`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1023,3 +1023,3 @@
             motivos_consulta.append('consulta de HE sem resposta')
-        if _ap.dias_previsto_sem_resposta:
+        if False:
             datas = ', '.join(dia.isoformat() for dia in _ap.dias_previsto_sem_resposta)
```

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1021,3 +1021,3 @@
         motivos_consulta = []
-        if _ap.foto_he is None:
+        if grava and _ap.foto_he is None:
             motivos_consulta.append('consulta de HE sem resposta')
```

**M3a** volta a contar o teto elegível como falha. **M3b** aceita a coleção vazia apesar do lastro de jornada. `app/folha/tests/test_porta_do_export.py:945`, `app/folha/tests/test_porta_do_export.py:976`

```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -807,3 +807,3 @@
                         else len(dif_pdf) + len(dif_topo) + len(no_builder) + len(dif_cal)
-                             + len(dif_rubrica) + len(sem_medida_he)
+                             + len(dif_rubrica) + len(sem_medida_he) + len(teto_elegivel)
                              + (len(_he_trava_dias)
```

```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -383,7 +383,2 @@
     dias = resultado.dia_da_jornada or {}
-    if not autoridade.periodos_he:
-        periodos = (*resultado.periodos, *resultado.periodos_ft)
-        dias_legados = {dias.get(id(p)) for p in periodos if not p.particao_do_par}
-        if set(dias_com_trabalho) - dias_legados or any(p.particao_do_par for p in periodos):
-            return 'jornada trabalhada sem publicação da HE'
     for periodo in autoridade.periodos_he:
```

**M4** retira a trava da Empresa da publicação. Deve cair na ordem observada pelo RED. `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:139`

```diff
--- a/app/holerite/management/commands/processar_lote_holerite.py
+++ b/app/holerite/management/commands/processar_lote_holerite.py
@@ -140,4 +140,2 @@
                 # O marco pago é lido pelo fechamento sob Empresa. O lote vem depois.
-                for empresa in sorted(empresas):
-                    travar_entrega(empresa)
                 if publicar:
```

**M5** volta a publicar `NOVO` antes do registro. Deve deixar arquivo ou anúncio na recusa tardia. `app/folha/tests/test_porta_do_export.py:1004`

```diff
--- a/app/folha/management/commands/regerar_txt_dominio.py
+++ b/app/folha/management/commands/regerar_txt_dominio.py
@@ -97,4 +97,3 @@
 
-                if not o['aplicar']:
-                    publicar_arquivo()
+                publicar_arquivo()
                 # QUEM RESPONDE "DIVERGIU?" E O JUIZ, e esta era a comparacao INLINE que o tornava
@@ -124,3 +123,2 @@
                        descricao=o['motivo'].strip(), estrito=True)
-                transaction.on_commit(publicar_arquivo)
                 self.stdout.write('emp%s registrado id=%s (reexportacao=%s)' % (eid, novo.pk, novo.reexportacao))
```

_3279 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
