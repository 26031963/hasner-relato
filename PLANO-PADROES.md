# PLANO-PADROES — registro e ordem

_Aval Ronald `PLANO-PADROES`, 27/10 13:3x. Registro e ordem; **nao reordena a fila ja mandada**
(IA-RBAC, ATA-PAUSA, FECHAR2/3 e PERGUNTA-SEM-SELO seguem como estao). Proibido em todo o plano:
event sourcing completo, bitemporal fora de vinculo/escala/regra, juiz novo._

| prio | obra | o que e | dono | entra quando | estado |
|---|---|---|---|---|---|
| P0 | `PERGUNTA-SEM-SELO` | censo do chat (classes 1, 3-7); o SELO e uma *fitness function* pelo SIGNIFICADO da classe (dia da batida, competencia, vinculo do dia, retratada), nunca pela forma, com allowlist com motivo por sitio. **Absorve** o bitemporal passo 1 (= classe [5], vinculo do dia) e a batida imutavel (= classe [7], universo por `batidas_apuraveis`) | Code (raias em `wt-semselo5-*`; ordem no BACKLOG) | em curso (aval PERGUNTA-SEM-SELO-AGORA 27/10 13:0x) | raia (1) construindo; classe (1) medida |
| P1 | `O-OUTBOX` | a transacao da batida ou do veredito grava **so o evento** numa tabela de saida; **UM** consumidor idempotente pela chave do fato processa **fora da pilha da batida**; cada cron de `JUIZES_POR_VARREDURA` vira **consumidor** ou **VIGIA** (pendentes, idade do mais velho). Destrava o pouso 2.1 do CONTRATO-20 | Code; **CONTRATO DE ENTRADA vai a corte do Ronald antes do codigo** | logo apos o pouso das raias ATA-PAUSA, IA-RBAC e FECHAR | registrado |
| P1 | `O-PROJECOES` | celula = ESCRITA; espelho, DiaPago, fechamento, retrato e pilulas = PROJECOES, cada uma com **fonte**, **versao do juiz** (carimbo de regra) e **comando de reconstrucao** | Code | a etapa 1 larga com o c81 no ar; da etapa 3 em diante e a primeira da vaga que nao e do motor | **REABERTA 02/01/2027** (aval `AGUENTA-3-MIL-0201-1130`; o lote 26 a tinha fechado em 01/01): cinco etapas na linha dela do BACKLOG -- medida, lista, cura uma a uma, desligar a velha, a porta. So a palavra do Ronald fecha ou pausa |
| P2 | `ADR-NAS-LEIS` | lei nova no `LEIS.md` ganha contexto, alternativas descartadas, consequencias, padrao conhecido e armadilha (corte (ii) abaixo) | Code, a cada lei nova por corte | vale ja para as leis novas; retroativo nao pedido | vigente |
| P3 | `O-BITEMPORAL-2` | versoes de vinculo, escala e regra com `vigente_de`/`vigente_ate` e `registrado_em` | Code | apos `contratos_estruturais` = 20/20 | registrado |

## CONTRATO DE ENTRADA DO O-OUTBOX (a escrever e levar a corte ANTES do codigo)

Cinco perguntas, cada uma com numero medido, nenhuma com opiniao:
1. **tabela** — campos, indice, retencao;
2. **chave de idempotencia** — qual fato, e por que dois eventos do mesmo fato nao processam duas vezes;
3. **quais crons de `JUIZES_POR_VARREDURA` viram CONSUMIDOR e quais viram VIGIA** (lista nominal lida de `config/crons.py`);
4. **custo na pilha da batida medido ANTES e DEPOIS** (pelo caminho real `registrar_batida`, selo do chokepoint, L-030);
5. **escala de 5.000 colabs** — vazao do consumidor e idade maxima do pendente nessa escala.

## CORTES DESTE AVAL (lei nova por corte literal; L-117 permite)

_A linha **Lei** e o corte literal dele; contexto, alternativas, consequencias, padrao e armadilha sao REDACAO do Code a partir do aval e do RELATO (a L-122 manda o formato, nao o conteudo) -- revise._

### L-121 — POUSO DE CURA DE JUIZ RECONSTROI AS PROJECOES DA COMPETENCIA ABERTA
- **Lei:** o pouso de cura de juiz inclui reconstruir pela PORTA as projecoes da competencia NAO exportada, pela 7b (DIFF antes, reversao); a competencia exportada segue a L-092/L-113.
- **Contexto:** a cura de juiz que pousa sem rejulgar deixa a celula/projecao carimbada pela regra velha; o REJULGAR-COMP10 (27/10) mostrou 15 colabs com ata movida por curas JA no ar e 10 celulas que pioram ou emitem.
- **Alternativas descartadas:** esperar o ciclo natural (a projecao mente ate la); rejulgar a exportada junto (fere a L-092).
- **Consequencias:** todo pouso de juiz passa a ter um passo de reconstrucao com DIFF e reversao; o custo de pouso sobe; a projecao passa a carregar a versao do juiz (O-PROJECOES).
- **Padrao conhecido:** *projection rebuild* / *read model replay* (CQRS).
- **Armadilha:** reconstruir sem a versao do juiz carimbada nao diz QUAL regra a projecao reflete; reconstruir por recalculo nunca e cirurgico (AVAL-DE-CRITERIO) — medir contra o GRAVADO.

### L-122 — TODA LEI NOVA NO FORMATO ADR
- **Lei:** toda lei nova entra no `LEIS.md` com contexto, alternativas descartadas, consequencias, padrao conhecido e armadilha.
- **Contexto:** as LAPIDES guardam a historia, mas nao as ALTERNATIVAS descartadas; quem chega relitiga a escolha.
- **Alternativas descartadas:** ADR em arquivo por lei (fragmenta o indice unico); so ponteiro para a LAPIDE (nao responde "por que nao a outra").
- **Consequencias:** a linha da lei no LEIS.md aponta para a secao ADR (aqui, enquanto o indice nao tem coluna propria).
- **Padrao conhecido:** *Architecture Decision Record* (Nygard).
- **Armadilha:** ADR escrito depois da lei vira justificativa, nao decisao; escreve-se no ATO do corte.

### L-130 — JUIZ-PERGUNTA-RESPONDIDA (corte literal Ronald 15/11 20:0x)
- **Lei:** "respondida" = tem instante (respondida_em) E texto nao vazio; "instante sem texto" e "texto sem instante" sao ILEGAIS e o sistema recusa gravar; UM juiz `pergunta_respondida` para todas as finalidades (fila a validar, vitalidade, retencao, app, materializacao); reabrir/ressuscitar zera instante E texto, o texto anterior fica na trilha do ato; estoque vivo instante-sem-texto volta a pendente com trilha (2 abertas na obra, 141 entregues so com `!` proprio).
- **Contexto:** o censo de 15/11 (logs/JUIZ-RESPONDIDA/censo.md) achou 152 usos praticando TRES predicados -- instante E texto (11), instante OU texto (16), so instante (31), mais so texto (19) -- e o quadro de prod 9.626 perguntas com instante sem texto (143 vivas); `ressuscitar_perguntas` zerava so o instante (escritor do par texto-sem-instante).
- **Alternativas descartadas:** um predicado por finalidade (mantem as tres verdades e a P5 sem saida); "so instante" (fila a validar aceitaria resposta vazia); tolerar os pares ilegais e classificar na leitura (derivador paralelo, LEI-AKITA 1).
- **Consequencias:** todo leitor migra para o juiz (F1 nova, pre-desenho antes de construir); a gravacao ganha recusa nos dois pares; reabertura zera os dois campos com trilha; 143 vivas mudam de estado (2 na obra, 141 por `!`).
- **Padrao conhecido:** *single source of truth / um juiz por pergunta*; invariante no escritor (*make illegal states unrepresentable*).
- **Armadilha:** recusar na gravacao sem migrar o estoque deixa linha ilegal que nenhum escritor consegue mais tocar; migrar o leitor antes do escritor deixa o par ilegal nascer de novo.
_(contexto/alternativas/armadilha: redacao do Code a partir do corte e do censo; revise.)_

## NORTE DO SISTEMA (corte Ronald `PADRAO-NA-CURA`, 27/10 17:0x -- L-123; texto LITERAL, nao padrao novo)

"o norte do sistema e o desenho de engenharia do GLOSSARIO e do PLANO-PADROES": **single source of truth / um juiz por
pergunta**, **single writer / escritor unico**, **evento em vez de varredura**, **log imutavel / outbox**, **bitemporal**,
**projecao reconstruivel / CQRS**, **fitness function / selo**, **ADR**. Os termos acima e os da tabela do GLOSSARIO
(coluna termo tecnico e coluna alias da casa, ex.: "juiz unico") valem no campo `padrao=` da linha LEI-AKITA; padrao
novo so por corte dele (o Code propoe no topo do RELATO com o caso).

### L-123 — PADRAO-NA-CURA (regra sagrada)
- **Lei:** nenhuma cura entra sem dizer qual padrao ela REALIZA; cura e a CLASSE, nunca o caso; `padrao=` obrigatorio na linha LEI-AKITA (termo do GLOSSARIO ou deste arquivo); o verificador confere o padrao contra o diff; padrao novo so por corte.
- **Contexto:** em 27/10 as curas do dia (BO-ADMIN, laudos) chegavam como CASO (um colab, um dia); a mesma classe reaparecia em outro colab no dia seguinte.
- **Alternativas descartadas:** padrao so na prosa do commit (nao se mede); padrao livre (vira rotulo vazio).
- **Consequencias:** commit de cura sem padrao conhecido fica VERMELHO no pre-push; o GLOSSARIO vira vocabulario controlado.
- **Padrao conhecido:** *fitness function* sobre a propria conduta; vocabulario controlado (DDD *ubiquitous language*).
- **Armadilha:** rotular a cura com o padrao certo sem que o diff o realize -- por isso a clausula (3) e do verificador, nao do selo.
_(contexto/alternativas/armadilha: redacao do Code, L-122 manda o formato; revise.)_

### L-124 — HORIZONTE-PARA-FRENTE (corte literal Ronald 02/11 13:38)
- **Lei:** "horizonte para frente, backfill unico no fim": obra nova alcanca do horizonte para frente, no default do COBPARC-HORIZONTE-10; o passado fica FOTO ate fato novo; o alcance do corte 07/10 acontece UMA vez, no BACKFILL UNICO no fim. L-113 e L-092 intactas.
- **Contexto:** o pouso E3-ISENTO-INSUMOS (c9f16a60) rejulgava 1.482 celulas de isentos em 08/09; o encerramento pelo consumidor deu 13 > teto 5 e a CAUSA-13 achou o vazamento do `out['cods']` do lote (CODS-DO-ATO). Cada pouso com alcance retroativo repetia o mesmo risco sobre comp ja fechada.
- **Alternativas descartadas:** rejulgar o passado a cada pouso (o (A) de 10:4x: repete o risco e o teto a cada obra); bump de versao global v5 (mudaria a impressao de toda celula de comp 10+ e rejulgaria a frota).
- **Consequencias:** ate o backfill, comp antiga fica em regra antiga e a tela dela pode diferir da regra nova; o BACKFILL-UNICO fica maior e vira obra propria, que separa fato novo x so regra e sai por lista com dono, por uma porta so.
- **Padrao conhecido:** *Backfill / Reprocessing* com corte de vigencia (versionamento de regra por horizonte, `versao_para`).
- **Armadilha:** regra nova lida SEM o horizonte em algum leitor (tela, D5) faz a comp antiga parecer julgada pela regra nova; e fato novo em comp antiga rejulga pela regra DAQUELA comp, nao pela nova.
_(contexto/alternativas/armadilha: redacao do Code a partir do aval HORIZONTE-PARA-FRENTE + ISENTO-H10; revise.)_

### L-125 — CLUSTER NAO FECHA POR IDADE (corte literal Ronald 11/10 11:4x, CORTES-DOS-CONTRATOS (1))
- **Lei:** "chamado de cluster NAO fecha por idade; so morre por lastro, e o fechamento por janela e sobra a remover."
- **Contexto:** o fecho de `cluster_espurio.py::_vivos_que_a_premissa_matou` conservava so os chamados cujo dia caia na janela de 14 dias e fechava os mais velhos sem ler a celula do dia deles (o dia fora da janela caia como "sem assinatura"): a idade decidia, nao o fato (O169, pergunta com opcoes (a)/(b)).
- **Alternativas descartadas:** (a) manter a janela como regra de prescricao (idade vira juiz paralelo do fato); estender a janela (so muda o numero da idade).
- **Consequencias:** chamado antigo so fecha quando a celula do proprio dia mostra a assinatura ausente; celula ausente = nao medido e o chamado vive; ata sem insumos tambem vive, MENOS quando `dia_sem_trabalho` declara o dia sem trabalho, que e perguntado ANTES dos insumos (`_leitura_da_celula`) e prevalece -- o chamado fica elegivel a fechar, ainda sujeito as guardas da reconciliacao; universo do nao medido sem contador ainda (fila).
- **Padrao conhecido:** reconciliacao *level-triggered* (o estado se compara ao fato atual, nao ao evento nem ao relogio).
- **Armadilha:** trocar o None (nao medido) por False (ausente) fecha por falta de medida, que e o fechamento por idade com outro nome.
_(contexto/alternativas/armadilha: redacao do Code a partir do corte e da O169; revise.)_

### L-127 — PARALLEL CHANGE (EXPAND-CONTRACT) ENTRA NO VOCABULARIO (corte literal Ronald 09/11 21:2x)
- **Lei:** Parallel Change (Expand-Contract) entra no GLOSSARIO como padrao; vale no campo `padrao=` da linha LEI-AKITA. Nenhum selo novo (o hook do `padrao=` ja le o GLOSSARIO).
- **Contexto:** o aval E4-EXPAND-CONTRACT (09/11) partiu a E4 em Expand / Backfill / migrar leitores / Contract para que "nenhuma tela perde dado antigo no meio do caminho"; a E4a-1 pousou na fase EXPAND sem termo do vocabulario que dissesse isso, e o `padrao=` dela ficou so com Transactional Outbox.
- **Alternativas descartadas:** rotular a fase so como Strangler Fig (troca o sistema inteiro ao lado, nao o CAMPO com escritores e leitores em fases); deixar a fase so na prosa do commit (nao se mede).
- **Consequencias:** obra em fases declara a fase no `padrao=`; o verificador cobra que a fase EXPAND nao mude leitor de fonte e que o CONTRACT so apague depois que nenhum leitor le o velho.
- **Padrao conhecido:** *Parallel Change* (Sato) / *Expand-Contract*.
- **Armadilha:** CONTRACT antes do censo fechado de leitores (um leitor esquecido le o campo apagado); e EXPAND que ja muda leitor e um corte disfarcado.
_(contexto/alternativas/armadilha: redacao do Code a partir do corte e do aval E4-EXPAND-CONTRACT; revise.)_

### L-128 — CLOCK INJECTION ENTRA NO VOCABULARIO (corte literal Ronald 09/11 21:2x)
- **Lei:** Clock Injection entra no GLOSSARIO como padrao; vale no campo `padrao=` da linha LEI-AKITA. Nenhum selo novo.
- **Contexto:** a E4a-1 curou "relogio lido fora da borda" (classe que ja reprovou obra) passando `hoje`/`agora` da borda ate `perguntar_pela_celula` e `desfazer_carimbo_sem_lastro` (P2 da 1a reprovacao do opus); a cura nao tinha termo do vocabulario.
- **Alternativas descartadas:** congelar o relogio so no teste (`freeze_time` prova o teste, nao o desenho); ler `timezone.now()` em cada sitio (dois relogios no mesmo julgamento discordam na meia-noite).
- **Consequencias:** funcao de julgamento recebe `hoje`/`agora` por parametro; o relogio se le uma vez na borda (command, view, consumidor).
- **Padrao conhecido:** *Clock Injection* / *injected clock*.
- **Armadilha:** default `hoje=None` que le o relogio por dentro e o relogio solto de volta; o parametro tem de chegar de quem leu a borda, e o selo cobra o caminho, nao a assinatura.
_(contexto/alternativas/armadilha: redacao do Code a partir do corte e do P2 da E4a-1; revise.)_
