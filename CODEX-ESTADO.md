# CODEX-ESTADO

> Ultima resposta processada: **04/12/2026 14:12** · publicado em **04/12/2026 14:12** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 04/12 14:12 · sessao 5e16c78cec96 · GRADE-FONTE-EM-DADOS · construtor · origem=Code

A c2 está pronta na cópia para revisão. O placar e o inventário leem o mesmo JSON. `--cabecalho` reconstrói o Markdown inteiro e `--conferir` compara a projeção byte a byte. [Leitor](/home/ronald/wt-codex-grade-fonte-em-dados-135656/bin/placar_grade.py:139) · [Inventário](/home/ronald/wt-codex-grade-fonte-em-dados-135656/bin/gerar_inventario.py:409)

A migração preservou **469 obras, 0 recusas, 487 + 67 complementos e 141 obsoletas**, com os mesmos IDs, campos e ordem. Os totais e o ranking de BO coincidiram, e `resolve` ficou em **14/469**. [Paridade](/home/ronald/wt-codex-grade-fonte-em-dados-135656/app/r.md:8) · [RELATO](/home/ronald/wt-codex-grade-fonte-em-dados-135656/app/docs/RELATO.md:19613)

Os **7 testes focados passaram com a cura**. Os REDs foram observados na base para o placar e na c11 para o inventário. Os mutantes fizeram os respectivos testes falhar ao voltar a ler o Markdown, omitir a segunda obra, conferir só a contagem, aceitar BO numérico sem fonte, pular a regeneração com carimbo novo, ignorar recusas ou reaproveitar o último JSON válido após truncamento. O ensaio do inventário usou histórico e gravação simulados em memória. [REDs e mutantes](/home/ronald/wt-codex-grade-fonte-em-dados-135656/app/r.md:25) [nao verificado]

O selo fechado permanece idêntico à base. O diff exato para o opus está no `r.md`. A restrição de escrita do Git deixou o commit pendente, com a mensagem LEI-AKITA preparada. Inteira, certificação RED-CERTO pelo Code, laudo do opus e regeneração após pouso real **[nao verificado]**. [Selo para o opus](/home/ronald/wt-codex-grade-fonte-em-dados-135656/app/r.md:44) · [Mensagem de commit](/home/ronald/wt-codex-grade-fonte-em-dados-135656/app/msg_commit.c2:1) [nao verificado]

## 04/12 14:05 · sessao fe0d969797b3 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: selar a regressão da ata posicional e preservar suas bordas na pré-marcação | onde: app/ponto/turnos.py:1305
leis lidas: LEI-AKITA `CLAUDE.md:8` e `CLAUDE.md:57`, L-025 `app/docs/LEIS.md:76`, L-073 `app/docs/LEIS.md:100`, L-084 `app/docs/LEIS.md:116`, L-085 `app/docs/LEIS.md:117`, L-123 `app/docs/LEIS.md:144`.

**Bloqueio — a f14 transforma duas jornadas da ata em uma só.** Reproduzi pela consulta pública, com duas células posicionais sintéticas e consultas dubladas. As batidas gravadas são `S 24/10 22h`, `S 25/10 06h`, `E 25/10 08h`, `S 25/10 16h`. A ata devolve `E/S/E/S`, com dois pares completos. No pai, o mapa põe as duas últimas PKs em **25/10**, e o realizado do juiz dá **480 min em cada dia**. Na f14, as batidas das 06h e 08h recebem `_intra_dur`, as quatro PKs ficam em **24/10**, e o realizado dá **960 min em 24/10**, sem turno em 25/10. A entrada que a ata corrigiu para `E` agora abre `cur` a tempo de o bloco novo inferir a pausa pelos tipos gravados. O carimbo consome as bordas antes que o laço aplique os papéis da ata. `app/ponto/juiz_batida.py:195` · `app/ponto/turnos.py:1305` · `app/ponto/turnos.py:1361` · `app/ponto/turnos.py:1372` · `app/ponto/turnos.py:695` · `app/ponto/turnos.py:2970` · `a217a4fe5:app/ponto/turnos.py:402`

1. **Caso do ver_f11b e RED.** Com a `E 12h` como eco de flush ou como intervalo gravado, a f14 deixa a volta das **08h01 em 25/10**, como entrada do próprio turno, com ida e volta sem `_intra_dur`. Às **26h00**, carimba as duas pontas e mantém a volta em **24/10**. Executei os cinco testes do alvo em memória com cada `turnos.py`. Na f14 passaram **5/5**. No pai, falharam exatamente os dois testes do eco, na asserção do dia, com **24/10 em vez de 25/10**. O pai renovava o prazo a cada `E` gravada. `app/ponto/tests/test_premarcacao_sem_marcos.py:64` · `app/ponto/tests/test_premarcacao_sem_marcos.py:72` · `app/ponto/tests/test_premarcacao_sem_marcos.py:86` · `a217a4fe5:app/ponto/turnos.py:406`

2. **Contraexemplos.** O eco retratado ficou fora do mapa por PK. Dois ecos consecutivos, reconhecidos pelo detector, preservaram a borda **26h00 carimba / 26h01 recusa**, inclusive com um turno fechado antes da entrada efetiva. Um eco reconhecido às **26h05** da entrada efetiva também deixou a volta seguinte, às **09h01**, em **25/10**, sem carimbo. Na ida e na volta do horário de verão, o limite de 26 h deu o mesmo carimbo em UTC e em horário local. Quando a troca caiu *dentro da pausa*, encontrei uma divergência preexistente nos dois hashes: o mesmo vão de **2h30 corridas / 3h30 civis** carimbou em UTC e foi recusado com timestamps locais. `app/ponto/tests/test_premarcacao_sem_marcos.py:92` · `app/ponto/turnos.py:355` · `app/ponto/turnos.py:1308` · `app/ponto/turnos.py:1409` · `app/ponto/turnos.py:1522` · `app/ponto/turnos.py:2905` · `a217a4fe5:app/ponto/turnos.py:412`

3. **Leitores e catraca.** O carimbo chega a `_pares_marcados` e ao realizado. A geometria chega às duas portas do motor, ao turno aberto, ao espelho e ao julgamento de eventos usado pelos signals. A catraca passou **35/35 em cada cópia**, com as mesmas identidades, **9 pareadores e 77 derivações**. Só mudaram três ocorrências, todas registradas: `_pares_marcados` **817→788**, `dia_do_turno_da_batida` **2972→2957** e `julgar_evento_da_batida` **3108→3093**. `app/ponto/turnos.py:732` · `app/ponto/turnos.py:799` · `app/ponto/turnos.py:2259` · `app/ponto/motor_calculo_v2.py:530` · `app/ponto/motor_calculo_v2.py:959` · `app/ponto/services/espelho.py:471` · `app/ponto/signals.py:24` · `app/core/tests/test_medida_turno_do_par.py:262` · `app/core/tests/test_medida_turno_do_par.py:342` · `app/core/tests/test_medida_turno_do_par.py:553`

4. **Escopo e teto.** Comparei as duas árvores byte a byte. `motor_calculo_v2.py` e os **331 arquivos** de `app/escala/` são idênticos. O delta está nos três arquivos indicados abaixo. A comparação por AST encontrou os mesmos blocos `try/except`. A f14 reutiliza `ENVELOPE_FECHO_SEGUNDOS`, já compartilhado com o fechamento e a guarda do C9. Permanecem os valores de 26 h anteriores ao delta, inclusive `MAX_TURNO_MIN`, declarado no motor como alinhado ao envelope do núcleo. `app/ponto/turnos.py:383` · `app/ponto/turnos.py:1423` · `app/ponto/turnos.py:1440` · `app/ponto/turnos.py:1621` · `app/ponto/turnos.py:2591` · `app/ponto/tests/test_premarcacao_sem_marcos.py:72` · `app/core/tests/test_medida_turno_do_par.py:262` · `app/core/tests/test_medida_turno_do_par.py:671` · `app/ponto/motor_calculo_v2.py:204` · `app/ponto/motor_calculo_v2.py:3708` · `app/escala/utils.py:493` · `app/ponto/views.py:388` · `app/chamados/services/disputa_emissao.py:727`

5. **LEI-AKITA.** A ancoragem em `cur["entrada"]` realiza `padrao=juiz unico` para o prazo: a pré-marcação lê a entrada que o pareador abriu. O contraexemplo mostra onde a mesma guarda ainda passa por cima da ata. A presença da linha e o valor literal de `padrao=` no corpo do commit ficam **[nao verificado]**. `app/docs/GLOSSARIO.md:12` · `CLAUDE.md:57` · `app/ponto/turnos.py:1308` · `app/ponto/turnos.py:1372`

Suíte Django com banco, incidência em produção e impacto financeiro **[nao verificado]**. [nao verificado]

## 04/12 14:02 · sessao c6dfe5417f09 · RESOLVER-F1 · leitura · origem=Code

RESUMO: bloqueia 7 | proximo: corrigir c1/c2, versionar G1–G5 e repetir a inteira antes do opus | onde: app/chamados/services/materializacao.py:702  
leis lidas: LEI-AKITA origem, testemunha e RED (`CLAUDE.md:8`); L-074 (`app/docs/LEIS.md:101`); L-130/C21 (`app/docs/LEIS.md:151`); DECLARADO-X-GRAVADO (`app/docs/PROMPTS.md:2175`); SENTINELA volta 5 (`app/chamados/juizes.py:413`); SUITE-ANTES-DO-OPUS (`.claude/skills/cura-e-selos/SKILL.md:44`).

**As sete ocorrências são da RESOLVER-F1.** Comparei `0412f05ca` → `93cc1068d` → `a32ddf485` → foto `95514fb8`. Na base, passaram em memória o teste do relógio, as duas sentinelas, a comparação da catraca e a varredura de vitalidade. As outras duas ocorrências apontam para código introduzido pela c1. O resultado da inteira da base é [nao verificado]. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:670` · `app/chamados/tests/test_sentinela_volta5_sem_banco.py:77` · `app/chamados/tests/test_sentinela_volta5_sem_banco.py:165` · `app/core/tests/test_medida_turno_do_par.py:568` · `app/chamados/tests/test_contract_leitores_vitalidade.py:361` · `app/ponto/tests/test_resolver_f1a.py:11` · `app/chamados/services/materializacao.py:1934`

1. **Relógio LU3 — erro da c2.** O teste extrai e avalia só a chamada a `contexto_calendario`. A c2 acrescentou `com_resolver_f1a=_pode_reg`, calculado no corpo do drawer. O namespace do `eval` tem `agora`, mas carece de `_pode_reg`. **Cura:** fornecer `_pode_reg` no ambiente do subteste do drawer, manter `assertIs(..., AGORA)` e conferir também o repasse da flag. `app/colaboradores/services/drawer.py:19` · `app/colaboradores/services/drawer.py:126` · `app/chamados/tests/test_e3_degrau_dono_e_porta.py:675`

2. **Vitalidade por carimbo cru — falha da c1.** O selo AST lê a nova consulta `materializada_em__isnull=True` de `preservar_irmas_no_plantio`. **Cura:** reservar os PKs das demais perguntas da disputa pelo vínculo e excluir só o alvo. S143 e S144 continuam decidindo em seus sítios, e o juiz do par continua elegendo a metade complementar. Usar `q_vivas()` aqui perderia a irmã já validada que o R1 exige preservar. `app/chamados/tests/test_contract_leitores_vitalidade.py:348` · `app/chamados/services/materializacao.py:1940` · `app/chamados/services/materializacao.py:156` · `app/chamados/services/disputa_emissao.py:2105` · `app/chamados/services/materializacao.py:2415` · `app/chamados/models.py:4004` · `app/ponto/tests/test_resolver_f1a.py:260`

3. **Ruff F401 — falha da c1.** `ruff check .` lê o teste novo da c1, que importa `juiz_respondida` sem uso. **Cura:** remover só esse nome do import. `app/core/tests/test_contract_esmeril.py:22` · `app/ponto/tests/test_resolver_f1a.py:11`

4. **Mypy `var-annotated` — falha da c1.** O mypy lê o novo `_PERGUNTAS_PRESERVADAS`, cujo `frozenset()` vazio deixa o tipo dos elementos indeterminado. **Cura:** declarar `_PERGUNTAS_PRESERVADAS: _ctxvars.ContextVar[frozenset[int]]`, como `_EM_VOO` logo acima. `app/core/tests/test_contract_mypy.py:19` · `app/chamados/services/materializacao.py:1930`

5. **Catraca de linhas — falha da c1 e da c2.** O censo relê a produção e compara as linhas reais com `LINHAS_REGISTRADAS`. A c1 deslocou `_plantio_preenche_furo_na_data` de `[449, 470]` para `[452, 473]`. A c2 deslocou `contexto_calendario` de `[311]` para `[370]`. Foram as duas diferenças medidas na foto. **Cura:** registrar as duas linhas medidas no mesmo commit das mudanças, mantendo a igualdade estrita. `app/core/tests/test_medida_turno_do_par.py:25` · `app/core/tests/test_medida_turno_do_par.py:276` · `app/core/tests/test_medida_turno_do_par.py:280` · `app/core/tests/test_medida_turno_do_par.py:568` · `app/chamados/services/materializacao.py:452` · `app/chamados/services/materializacao.py:473` · `app/colaboradores/services/calendario.py:370`

6. **Sentinela Verif3 legado — falha da c1.** A fixture tem `celula_id`, carimbo legado e nenhuma resposta vigente. `_slot_esperado` descarta o texto residual corretamente. A c1 passou `celula_id` ao derivador, que então deixa de ler o marco fixo e tenta converter a hora vazia. O resultado vira `SEM_RESPOSTA_VIGENTE`, embora o destino informe `13:00/E`. **Cura:** na derivação comum, permitir que a consulta do slot sem resposta vigente leia o marco fixo S139 pelo motivo. Preservar o crivo de escape na escrita e a hora declarada vigente no intervalo vinculado. `app/chamados/tests/e3_c8b_apoio.py:202` · `app/chamados/tests/test_sentinela_volta5_sem_banco.py:133` · `app/chamados/tests/test_sentinela_volta5_sem_banco.py:165` · `app/chamados/juizes.py:413` · `app/chamados/juizes.py:577` · `app/chamados/services/materializacao.py:655` · `app/chamados/services/materializacao.py:702`

7. **Sentinela Volta 5 R3 — falha da c1.** A reabertura retira a resposta vigente. O teste executa os mesmos corpos reais de slot e plantio. Com a mesma perda do marco fixo, o juiz retorna antes de conferir a batida vinculada `13:00/E`. **Cura:** a do item 6, no derivador, para o juiz voltar a receber `SLOT` e conferir a batida pelo caminho existente. A prova com as curas de vitalidade, tipagem e slot em memória passou nos 25 testes sem banco das sentinelas e da c1. `app/chamados/tests/test_sentinela_volta5_sem_banco.py:44` · `app/chamados/tests/test_sentinela_volta5_sem_banco.py:77` · `app/chamados/tests/e3_c8b_apoio.py:144` · `app/chamados/juizes.py:810` · `app/ponto/tests/test_resolver_f1a.py:62`

**Sim, `test_resolver_f1a_grade.py` é o RED G1–G5 da c2 e deve ir no commit da obra.** A foto `95514fb8` tem `a32ddf485` como pai e acrescenta somente esse arquivo, com conteúdo idêntico ao da cópia. Os cinco testes cobrem oferta e hora declarada, espera, tranca, POST até o escritor da c1 e decisão publicada pelo C19 e pela testemunha. A execução isolada do RED antes da c2 é [nao verificado]. `bin/suite.sh:660` · `app/ponto/tests/test_resolver_f1a_grade.py:149` · `app/ponto/tests/test_resolver_f1a_grade.py:158` · `app/ponto/tests/test_resolver_f1a_grade.py:164` · `app/ponto/tests/test_resolver_f1a_grade.py:181` · `app/ponto/tests/test_resolver_f1a_grade.py:206`

## 04/12 14:01 · sessao ef2b9d82c97f · OS6-BOTAO-DO-DIA · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: resolver a pergunta 1 sobre o alvo de Validar fora da fila | onde: app/chamados/services/tarefa_do_dia.py:818  
leis lidas: LEI-AKITA 1–5, 7–10 e 13 (`CLAUDE.md:11–45`), L-001–L-005 e L-007 (`app/docs/LEIS.md:59–65`), L-011 (`app/docs/LEIS.md:69`), L-090 (`app/docs/LEIS.md:123`), L-110 (`app/docs/LEIS.md:136`), L-117 (`app/docs/LEIS.md:138`), L-123 (`app/docs/LEIS.md:144`), L-129 e L-130 (`app/docs/LEIS.md:149–151`), UI L1/L2/L4 (`app/docs/LEIS-UI.md:12–49`), LU-01/03/07 e TELA-JUIZ-DESTINO-0312-2200 (`app/docs/CORTES.md:542–548`, `app/docs/CORTES.md:663`), OS6-VOLTA-SMOKE e TRES-0312-2255 (`app/docs/PROMPTS.md:3400`, `app/docs/PROMPTS.md:3452`).

## 1. Mapa

- **Classificação por dia.** `folha/fora_da_folha.py::_porta` lê `porta_da_tarefa(carga.tarefa(colab, dia))`. O juiz registrado é `tarefa_do_dia` (C19). `_portas_da_tarefa` publica `acao='validar'` quando a validação é a ação alcançável escolhida e `acao='decidir'` quando esse é o verbo residual que dá o dia ao admin. `fora_da_folha` leva a publicação por data para `montar_linhas`, que grava `tarefas_retencao`. `dono_da_linha` apresenta o balde da **pessoa**, a partir do fio agregado. `app/core/juizes.py:311`, `app/chamados/services/tarefa_do_dia.py:818–873`, `app/folha/fora_da_folha.py:70–91`, `app/folha/fora_da_folha.py:231–262`, `app/folha/retrato_folha.py:506–534`, `app/folha/retrato_folha.py:1286–1315`.
- **Gaveta.** O nome na lista abre `painel_colaborador` com `mes` e `ano`. A view localiza a linha gravada, chama `o_que_fazer` para o texto e `portas_da_linha` para os botões. O painel inclui `_retrato_o_que_fazer.html`, que desenha as datas e percorre `retrato_portas`. `app/templates/folha/_retrato_lista.html:60–62`, `app/colaboradores/views.py:1013–1037`, `app/templates/colaboradores/partials/painel_colaborador.html:26`, `app/templates/folha/_retrato_o_que_fazer.html:46`, `app/templates/folha/_retrato_o_que_fazer.html:66–81`.
- **Onde nasce o `href`.** `_destinos_publicados` chama `_link_da_retencao` para destinos causais e `_link_da_tarefa` para os demais. Nos dois verbos deste aval, `_link_da_tarefa` faz `reverse('chamados:modal_fio', args=[colab_id])`. A data chega ao rótulo **depois** da montagem do URL. Na linha 72, o JavaScript recebe esse `p.href` pronto. `app/folha/portas_retencao.py:145–181`, `app/folha/portas_retencao.py:184–214`, `app/folha/retrato_folha.py:1021–1050`, `app/templates/folha/_retrato_o_que_fazer.html:70–80`.

## 2. Juiz da porta do dia

| Classe | O que já existe |
|---|---|
| **Decidir residual** | **Há porta do dia identificável.** O C19 publica `rota`, os PKs da `fila` do dono e seus `verbos`. LU-01 preserva chamado e rota. A Central já focaliza `#fio-ticket-<pk>` quando recebe o PK do chamado. A Folha grava `fila`, mas o ramo comum troca o alvo por `colab.pk` ao montar o botão. `app/docs/CORTES.md:542`, `app/chamados/services/tarefa_do_dia.py:829–873`, `app/templates/chamados/painel_gestao.html:498–549`, `app/folha/portas_retencao.py:125–135`. |
| **Validar** | **Há porta de ação, com lacuna de alvo publicado.** Com âncora na fila, o juiz tem o PK. Fora da fila, uma âncora existente e não terminal ainda pode tornar a pergunta validável. Nesse ramo, a publicação pode sair `porta_acao`, `acao='validar'`, `fila=()`, sem o PK da pergunta ou o da âncora. O teste existente da col265 explicita esse contrato. `app/chamados/services/tarefa_do_dia.py:154–177`, `app/chamados/services/tarefa_do_dia.py:818–823`, `app/chamados/services/tarefa_do_dia.py:845–890`, `app/chamados/tests/test_raiz_disputa_col265.py:142–154`. |

**PAREI 1.** Uma das duas classes tem um caminho comprovado em código no qual a ação é publicada sem a identidade do alvo. `porta_da_tarefa` projeta a resposta do C19 e não publica um `href` para nenhuma das duas classes. A ocorrência nominal e o total de dias afetados estão [nao verificado]. `app/chamados/services/tarefa_do_dia.py:859–891`, `app/chamados/tests/test_raiz_disputa_col265.py:149`.

A Central lê `particionar_verbos` para classificar **chamados**. O C19 lê essa mesma fonte por `alimentar_fila` e publica a resposta para **colaborador + dia do turno**. A âncora de uma pergunta já tem autoridade própria, `chamado_que_lista`, usada também no POST de validação. `chamados:detalhe_local` é uma rota por PK para chamado sem GLPI. `chamados:painel_chamado_turno` é o painel de conferência, com mensagens e resposta rápida. `validar_inline` exige POST. `app/chamados/services/painel.py:227–231`, `app/chamados/juizes.py:1719–1749`, `app/chamados/services/tarefa_do_dia.py:731–741`, `app/chamados/services/fio.py:97–117`, `app/chamados/views.py:341–357`, `app/chamados/views.py:479–499`, `app/templates/chamados/partials/painel_chamado_turno.html:64–87`, `app/chamados/views_cobrar.py:145–155`.

## 3. Censo de escritores, leitores e derivações paralelas

- **Publicação e gravação.** `_portas_da_tarefa` e `CargaDaTarefa.tarefa` produzem a porta em memória. `publicacao_da_retencao` prepara o registro da Folha. `publicacao_do_bloqueio` atende os bloqueios agregados e os turnos de férias com batida. `montar_linhas` reúne as duas vias. O escritor de `RetratoFolha.linhas` é `lavrar_retrato_folha --apply`. `app/chamados/services/tarefa_do_dia.py:776–786`, `app/chamados/services/tarefa_do_dia.py:859–891`, `app/chamados/services/tarefa_do_dia.py:902–925`, `app/folha/portas_retencao.py:94–135`, `app/folha/retrato_folha.py:1286–1315`, `app/folha/models.py:284–296`, `app/folha/management/commands/lavrar_retrato_folha.py:72–79`.
- **Leitores.** A gaveta e o texto “O que destrava” passam por `portas_da_linha`. `o_que_segura` lê os mesmos destinos em uma consulta viva. Pauta dos discordantes, vigia do fio, furo sem canal e Cadastro × Realidade leem a porta ou o fio do C19. O C17 aparece como lado histórico do DIFF. `app/folha/retrato_folha.py:1067–1090`, `app/folha/retrato_folha.py:1158–1165`, `app/folha/fora_da_folha.py:298–306`, `app/ponto/services/pautas_dos_discordantes.py:70–87`, `app/chamados/services/vigia_fio.py:391`, `app/chamados/services/vigia_fio.py:636`, `app/chamados/services/furo_sem_canal.py:98`, `app/escala/services/cadastro_realidade.py:557`, `app/chamados/management/commands/diff_e3_sombra.py:144–145`.
- **Escolhas de destino na Folha.** `PORTAS_POR_MOTIVO` prioriza a porta causal. Em `espelho_cobranca_indevida`, usa `fila ∩ chamados_acusadores` e suprime a saída genérica mesmo se a interseção estiver vazia. No ramo comum, `PORTA_DA_ACAO` aponta os dois verbos para o modal da pessoa. No legado, o leitor remonta portas a partir de `destinos_retencao`, `sem_destino_retencao`, `acoes` e `PORTA_DO_FIO`, com deduplicação por `href`. `PORTA_DO_TIPO` pode acrescentar um botão sem data. `app/folha/portas_retencao.py:41–68`, `app/folha/portas_retencao.py:109–135`, `app/folha/portas_retencao.py:219–246`, `app/folha/retrato_folha.py:999–1025`, `app/folha/retrato_folha.py:1053–1130`.
- **Template, prefixos e volta.** No arquivo atual, a linha 71 escolhe entre `p.href` e `#`. A linha 72 decide página versus `abrirDrawer` por `p.abrir`, com tratamento específico do editor de agenda. Ali não há teste de prefixo do `href`. A montagem literal de `/chamados/modal/` está no JavaScript da Central. `next_para` encadeia o envelope de origem, e `destino_volta` resolve o retorno. Nenhum desses dois publica o alvo de Validar ou Decidir para a data. `app/templates/folha/_retrato_o_que_fazer.html:70–80`, `app/templates/chamados/painel_gestao.html:531–545`, `app/core/templatetags/nav_extras.py:52–70`, `app/core/respostas.py:76–106`.

## 4. Casos RED

A tabela descreve o ramo comum da lavra com `tarefas_retencao`, quando o motivo não ganha uma porta causal própria. A lavra nominal, o HTML atual e os PKs dos chamados dos quatro casos estão [nao verificado]. Se houver motivo causal ou lavra legada, o comportamento de hoje pode ser outro. `app/folha/portas_retencao.py:109–135`, `app/folha/retrato_folha.py:1081–1130`.

| Caso do aval | Hoje, nesse ramo | Asserção RED |
|---|---|---|
| J.A 995, 03/11, **Validar** | Data no rótulo “Validar no fio”, clique em `/chamados/modal/995/`. `app/folha/retrato_folha.py:1022`, `app/chamados/urls.py:42`, `app/templates/folha/_retrato_o_que_fazer.html:80`. | O botão de 03/11 abre o cartão da pergunta validável daquele dia pelo alvo publicado pelo C19. Se for `porta_acao` com `fila=()`, expõe a lacuna da pergunta 1. `app/chamados/services/tarefa_do_dia.py:818–823`, `app/chamados/services/tarefa_do_dia.py:876–891`. |
| J.A 941, 10/11, **Validar** | Data no rótulo “Validar no fio”, clique em `/chamados/modal/941/`. `app/folha/retrato_folha.py:1022`, `app/chamados/urls.py:42`, `app/templates/folha/_retrato_o_que_fazer.html:80`. | O botão de 10/11 abre o cartão da pergunta de 10/11. Uma pergunta validável de outra data da mesma pessoa deve fazer a asserção falhar se o clique parar nela. `app/chamados/services/tarefa_do_dia.py:278–281`, `app/chamados/services/fio.py:97–117`. |
| J.A 1039, 19/11, **Validar** | Data no rótulo “Validar no fio”, clique em `/chamados/modal/1039/`. `app/folha/retrato_folha.py:1022`, `app/chamados/urls.py:42`, `app/templates/folha/_retrato_o_que_fazer.html:80`. | O botão de 19/11 abre o cartão que lista a pergunta de 19/11. Se a âncora e o chamado da disputa forem distintos, a asserção confere o alvo que `chamado_que_lista` devolveu. `app/chamados/services/fio.py:97–117`, `app/chamados/views.py:479–499`. |
| SP 876, 31/10, **Decidir** | Data no rótulo “Decidir no fio”, clique em `/chamados/modal/876/`. `app/folha/retrato_folha.py:1023`, `app/chamados/urls.py:42`, `app/templates/folha/_retrato_o_que_fazer.html:80`. | O botão de 31/10 abre o chamado de decisão publicado para aquele turno. A asserção compara o chamado focalizado com o PK que o C19 publicou para a ação. `app/chamados/services/tarefa_do_dia.py:829–873`, `app/templates/chamados/painel_gestao.html:531–545`. |

## 5. Sonda de leitura proposta

1. Na sombra, com conexão de leitura, fixar um `agora` e rodar `montar_linhas` em memória para **todas** as pessoas das três empresas do aval, IDs 2, 3 e 4. Usar `empresas_visiveis()` e declarar a competência no relatório da sonda. Para reproduzir a rodada automática, usar `competencias_do_retrato(hoje, empresa)`. Para a matriz nominal, declarar comp. 11/2026 e conferir as datas pela `janela_fechamento` de cada empresa. `app/docs/PROMPTS.md:3483`, `app/colaboradores/queries.py:78–87`, `app/folha/management/commands/lavrar_retrato_folha.py:48–68`, `app/folha/retrato_folha.py:1443–1458`, `app/ponto/janelas.py:54–57`.
2. **Denominador:** chaves distintas `(empresa, competência, colaborador, data)` em que o registro diário da função real traz `acao.acao` igual a `validar` ou `decidir`. O laço parte de `tarefas_retencao` da montagem real, que já chama `porta_da_tarefa` no lote, e inclui dias com ação mesmo quando `fila` ou `destinos` vêm vazios. `app/folha/fora_da_folha.py:216–245`, `app/folha/retrato_folha.py:1270–1275`, `app/folha/retrato_folha.py:1302–1315`, `app/docs/LEIS-UI.md:12–15`.
3. **Numerador:** uma ocorrência por chave classificada sem alvo inequívoco na publicação do juiz, ou cujo botão retornado por `portas_da_linha` não chega ao alvo publicado para aquela data. Emitir os dois motivos separadamente e contar a união. Conferir rota e identidade do cartão. Data apenas no rótulo, modal por `colab_id` e botão complementar por tipo deixam a ocorrência aberta. A saída proposta é `N sem destino / N classificados`, por empresa, competência e verbo, mais a lista de chaves e o motivo. Esperado após a cura: **0**. Contagem atual [nao verificado]. `app/chamados/services/tarefa_do_dia.py:876–891`, `app/folha/retrato_folha.py:1029–1090`, `app/templates/folha/_retrato_o_que_fazer.html:70–80`, `CLAUDE.md:29–32`.

## 6. Leis herdadas e arquivos em comum

- **Origem e navegação.** LEI-AKITA 2 / L-002, UI L2 e TRES-0312-2255 fixam o mesmo juiz para ação e botão, sem flag. UI L4 exige botão que permita agir. TELA-JUIZ-DESTINO-0312-2200 fixa `destino_volta` para o retorno e para a ponte WebView. O padrão aplicável é **Single Source of Truth**. Uma cura candidata publica o alvo na autoridade existente e faz a Folha consumir a publicação. `CLAUDE.md:14–16`, `app/docs/LEIS.md:60`, `app/docs/LEIS-UI.md:23–25`, `app/docs/LEIS-UI.md:39–49`, `app/docs/PROMPTS.md:3452`, `app/docs/CORTES.md:663`, `app/docs/GLOSSARIO.md:11`.
- **Construção futura, mão única.** Pontos candidatos: `app/chamados/services/tarefa_do_dia.py:791`, `app/folha/portas_retencao.py:94`, `app/folha/retrato_folha.py:1067` e seus REDs. A gaveta já consome `p.href`, `p.data` e `p.abrir`, de modo que a mudança de origem pode caber no produtor e no leitor Python. O template é arquivo em comum **se** a construção precisar alterar a navegação. `CLAUDE.md:155–164`, `app/templates/folha/_retrato_o_que_fazer.html:70–80`.
- **TELA-LINK-CALENDARIO.** O cruzamento está documentado na linha 72, ligada ao envelope de origem e a `destino_volta`. A última entrada local que conferi registra o recorte c4 verde e a inteira lançada. A reprovação posterior em desenho, informada no pedido, está [nao verificado] nesta cópia. Se a OS6 tocar o template, vale a regra de um construtor por arquivo. A obra-mãe da OS6 consta como pousada. `app/docs/RELATO.md:18930`, `app/docs/RELATO.md:18989`, `app/docs/PROMPTS.md:2863`, `app/docs/RELATO.md:19500`.

## 7. Perguntas de lei

**0 — Abre** quando a pergunta 1 estiver resolvida. Para Decidir residual, **decidido pela LU-01 e L-002**: consumir o chamado e a rota que o C19 já publicou. `app/docs/CORTES.md:542`, `app/docs/LEIS.md:60`, `app/chamados/services/tarefa_do_dia.py:836–873`.

**1 — Validar fora da fila.** Quando o C19 publica Validar com `porta_acao` e `fila=()`, o contrato deve expor, na própria publicação, a pergunta e a âncora que já sustentaram a ação para abrir o cartão existente? Se houver mais de uma pergunta validável na data, o botão deve abrir o cartão da ação que o C19 já escolhe ou mostrar os alvos publicados para a data? O caso estrutural está registrado. Quantos dos quatro nominais passam por ele está [nao verificado]. `app/chamados/services/tarefa_do_dia.py:818–823`, `app/chamados/services/tarefa_do_dia.py:859–891`, `app/chamados/tests/test_raiz_disputa_col265.py:142–154`.

- **LEI-AKITA 2 / L-002, UI L2 e TRES-0312-2255** não respondem porque fixam a autoridade, mas não especificam qual identidade o envelope deve transportar nesse ramo. `CLAUDE.md:14–16`, `app/docs/LEIS.md:60`, `app/docs/LEIS-UI.md:23–25`, `app/docs/PROMPTS.md:3452`.
- **LU-01, LU-03, LU-07 e UI L4** não respondem porque preservam a porta residual, reconhecem a ação direta e exigem que o botão permita agir, mas não especificam o alvo de Validar quando a fila vem vazia. `app/docs/CORTES.md:542–548`, `app/docs/LEIS-UI.md:39–49`.
- **L-129 e L-130** não respondem porque julgam de quem é o dia e quando a pergunta está respondida. A regra de `chamado_que_lista` identifica o cartão de uma pergunta dada, mas não define quais identidades a publicação diária deve expor. `app/docs/LEIS.md:149–151`, `app/chamados/services/fio.py:97–117`.
- **TELA-JUIZ-DESTINO-0312-2200, L-004 e L-011** não respondem porque governam, respectivamente, a volta, o limite do aval e o nascimento de juiz. O alvo de ida precisa sair do C19 existente. `app/docs/CORTES.md:663`, `app/docs/LEIS.md:62`, `app/docs/LEIS.md:69`, `app/core/juizes.py:311`.

A entrega ficou em leitura de fonte, com zero alterações de arquivos, zero `try/except` novos e nenhuma execução da sonda ou dos REDs. Os resultados em sombra e em produção estão [nao verificado].

## 04/12 14:01 · sessao 23536815aa66 · E4C-F8-FILA-POS-POUSO · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: curar a seleção do passivo na origem, fechar a corrida e repetir o RED pela rota real | onde: app/chamados/management/commands/backfill_fio_morto_e4b.py:322
leis lidas: QUATRO-0412-1310 item (2) (`app/docs/PROMPTS.md:3494`), L-113 e DINHEIRO 2 (`app/docs/LEIS.md:155–156`), FOLGA-ALCANCA-O-DIA-0312-0950 (`app/docs/CORTES.md:660`), ESPELHO-VERDADE (`app/docs/CORTES.md:662`), LEI-AKITA (`CLAUDE.md:8–65`).

### 1. A seleção real ainda barra a 11 exportada sem guarda

O veto direto de `bang:exportada` saiu do plano do apply. A entrada consulta `empresas_com_competencia_guardada`, que exige linha no cadastro e exportação vigente na empresa. A 09 exportada na empresa do ensaio foi recusada antes do censo, da reversão e do executor. (`app/chamados/management/commands/backfill_fio_morto_e4b.py:302–317`, `:335–350`, `app/ponto/services/fechamento.py:37–51`, `:1688–1700`, `app/chamados/tests/test_e4_backfill_guarda_competencia.py:164–170`)

**Bloqueio 1.** Rodei o comando com o censo, a janela, o complemento e a avaliação do credor da cópia, simulando os dados em memória. Em 04/12, com corte 21, a 11 exportada sem guarda ficou fora do censo, que consultou só a 12. A pergunta respondida de passivo também ficou fora do complemento, que descarta a resposta composta. Resultado `plano=0`, executor 0, `rc=0`. Com uma pergunta viva sem resposta, o complemento trouxe a linha, mas o K6 da carga do credor produziu `bang:credor_toca_exportada` no plano. Resultado `plano=1 bang=1`, executor 0, `rc=0`. São dois caminhos em que janela e K6 ainda decidem quem chega ao ato. (`app/ponto/services/he_pendente_lavrado.py:328–344`, `app/chamados/services/vigia_fio.py:569–587`, `app/chamados/services/disputa_emissao.py:1943–1977`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:175–202`, `:335–350`, `:516–518`)

### 2. RED-CERTO e os sete arquivos de teste [nao verificado]

**Bloqueio 2.** Os cinco testes com dia passaram na cópia, e a bateria de memória rodou **96 testes, todos verdes**. O teste de novembro injeta a linha no censo, substitui `ato_do_dia` e chama `perguntar`. A rota do F8 identifica `passivo_sem_linha` e despacha `registrar_decisao`. O verde confirma a troca do veto direto, enquanto a rota real continua com o bloqueio acima. (`app/chamados/tests/test_e4_backfill_guarda_competencia.py:89–177`, `app/chamados/tests/test_e4b_classe_e_memoria.py:734–764`, `app/chamados/tests/test_e4b_c4v7_memoria.py:287–320`, `app/chamados/tests/test_e4b_foto_memoria.py:17–46`, `app/chamados/tests/test_e4b_c4_orm_protocolo.py:179–188`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:101–109`, `:161–166`)

- **Base do anexo.** Reverti em memória os dois arquivos produtivos e obtive os blobs antigos `46e19c0a6` e `6fb6b94d6`. Quatro testes falharam, todos por asserção. A 11 caiu pelo `bang:exportada` no plano, pelo mesmo veto após a reversão e pelo `BANG-LINHA` na cerca. A 09 que passou a estar protegida após a foto falhou por aceitar a tentativa antiga. A recusa inicial da 09 já era verde na base e morreu quando retirei a guarda da entrada. A vinculação dos blobs ao commit `d98e352b8` fica **[nao verificado]**. (`app/chamados/tests/test_e4_backfill_guarda_competencia.py:143–177`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:311–317`)
- **Mutantes reproduzidos em memória.** `janela-com-dia`, recolocada no laço do plano, sobreviveu aos três testes de censo vazio e morreu em quatro dos cinco testes com dia. O executor ou a reversão esperada ficou com zero chamadas. `bang:exportada`, restaurado no plano, morreu em um teste, que encontrou o BANG indevido na 11. Restaurar K6 só no ato matou dois testes e só na cerca matou quatro. A implementação literal dos mutantes do ver_c1 fica **[nao verificado]**. (`app/chamados/management/commands/backfill_fio_morto_e4b.py:335–350`, `:392–397`, `:420–432`, `app/chamados/tests/test_e4_backfill_guarda_competencia.py:63–80`, `:143–177`)

Revisei as remoções dos sete arquivos. As asserções existentes foram preservadas, com a expectativa de competência ajustada de 11 para 09 no ensaio de corrida. (`app/chamados/tests/test_e4b_c4v7_memoria.py:300–320`)

| Arquivo e linha | O que substituiu as linhas removidas |
|---|---|
| `app/chamados/tests/e4b_c4_verificar.py:33–37` | O mutante passou a desligar a releitura da guarda no apply. |
| `app/chamados/tests/test_e4_backfill_guarda_competencia.py:23–43` | A extração AST do cadastro foi movida para um helper compartilhado. |
| `app/chamados/tests/test_e4b_c4_orm.py:310–328` | O mutante da foto passou a casar com `adquirido` e move a foto para antes de trava e refresh. |
| `app/chamados/tests/test_e4b_c4_orm_protocolo.py:130–173` | O wrapper encaminha `guardada=` e usa 09. A prova de rollback e a asserção sobre o executor foram preservadas. |
| `app/chamados/tests/test_e4b_c4v7_memoria.py:287–320` | O double trocou entrega por guarda. Ordem, ausência de ato e rollback continuam cobrados. |
| `app/chamados/tests/test_e4b_classe_e_memoria.py:634–640`, `:676–684`, `:760–764` | O double muda a guarda no atomic, a foto usa a competência solicitada e a corrida usa 09. |
| `app/chamados/tests/test_e4b_foto_memoria.py:73–102` | Os dois mutantes da cerca miram `bloqueio` e mantêm as asserções de exportada e indeterminada. |

O preflight ORM dos enxertos passou. Execução ORM **[nao verificado]**. (`app/chamados/tests/e4b_c4_verificar.py:82–113`)

### 3. Corrida fora do golden, com 10/2026

Usei uma linha com dia e o juiz real com cadastro e K6 em memória. Com K6 verdadeiro, cadastrar a 10 após o plano e antes do ato produziu BANG, executor 0 e rollback. Cadastrar após a foto produziu BANG na cerca, executor 1 e rollback do savepoint. Os dois casos terminaram com `rc=0`. Com K6 falso, a linha no cadastro sozinha deixou o ato passar, conforme o juiz. A cerca também preserva a recusa de alcance indeterminado ou fora da competência-alvo. (`app/ponto/services/fechamento.py:1688–1700`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:374–397`, `:415–432`, `:451–459`, `:516–518`, `app/chamados/services/foto_e4b.py:145–164`)

**Bloqueio 3.** Cadastrei a 10 logo depois da última resposta da guarda. O savepoint confirmou a tentativa e a consulta seguinte já retornava proteção para a empresa. A trava do comando cobre colaborador, disputas e chamados. A entrega do TXT usa a trava de Empresa, que o fechamento também usa para serializar sua conferência. As releituras cobrem mudanças visíveis até a cerca, com uma brecha entre essa leitura e o commit. O cadastro real é um dicionário no código. Mudança entre processos e corrida em banco **[nao verificado]**. (`app/chamados/management/commands/backfill_fio_morto_e4b.py:239–257`, `:368–373`, `:420–432`, `app/ponto/services/fechamento.py:37–51`, `:985–997`, `app/folha/views.py:133–136`, `app/folha/export.py:599–611`)

### 4. Commit e padrão [nao verificado]

`OBRA:`, `LEI-AKITA:` e o valor literal de `padrao=` no corpo de `8984630ee` **[nao verificado]**. A cópia veio sem metadados Git, e o anexo traz o delta de arquivos. O padrão que o delta realiza nas três bordas alteradas é **juiz único**, nomeado no glossário como *Single Writer Principle*. Entrada, ato e cerca consultam a mesma autoridade. A seleção de candidatos e o veto do credor ainda conservam as decisões paralelas descritas no item 1. (`CLAUDE.md:57–65`, `app/docs/GLOSSARIO.md:12`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:303–317`, `:392–397`, `:420–421`, `:322–350`)

### 5. Proibições e dado de produção

O delta contém **zero `try`/`except` novos**, zero alteração em `ponto/janelas.py` e zero porta nova. A 09 exportada foi barrada no ensaio antes de qualquer ato. O aval registra o alvo de 42 passivos, incluindo col407/pergunta 51727. Apply desses 42, reversão em produção, DIFF entregue à Pauta DP e integridade da 09 em produção **[nao verificado]**. (`app/chamados/management/commands/backfill_fio_morto_e4b.py:124–126`, `:302–317`, `:366–457`, `app/chamados/tests/test_e4_backfill_guarda_competencia.py:164–170`, `app/docs/PROMPTS.md:3494`)

## 04/12 13:59 · sessao af035cc0a2d3 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

A pré-marcação sem marcos usa a entrada efetiva que o pareador mantém aberta para calcular o prazo de 26 h. Nos casos com eco de flush e com entrada gravada como intervalo, a volta a 26h01 ficou em 25/10, sem carimbo de pausa. [app/ponto/turnos.py:1308](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/ponto/turnos.py:1308) · [app/ponto/tests/test_premarcacao_sem_marcos.py:72](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/ponto/tests/test_premarcacao_sem_marcos.py:72)

- **RED e mutante.** Na base `a217a4fe5`, os dois casos falharam porque a volta caiu em 24/10. O mutante que troca a entrada efetiva pela última E apurável reproduziu as duas falhas. Os controles de 26h00, 26h01 e eco retratado passaram na base e na cura. [app/r.md:4](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/r.md:4)
- **Verificação em memória.** 66/66 testes passaram, incluindo a catraca 35/35 com 9 pareadores e 77 derivações. Só três endereços mudaram na catraca. Os hashes de `app/escala/` e `app/ponto/motor_calculo_v2.py` conferem com a base. [app/r.md:8](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/r.md:8)

O commit ficou pendente porque os metadados Git da worktree estão fora das raízes graváveis. A mensagem com o rodapé `LEI-AKITA` está em [app/msg_f14.txt:12](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/msg_f14.txt:12). Suite inteira com Django e banco, produção e certificação independente [nao verificado]. [nao verificado]

## 04/12 13:57 · sessao c24b438ecc8e · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

Corrigi o selo para ler `executable` posicional e nomeado nas cinco APIs de `subprocess`, acusar argumentos posicionais cuja posição não pode ser determinada e exigir que o alarme permaneça ativo até o fim da espera. **Os 29 testes do selo passaram. O censo leu 3.683 fontes e registrou zero acusações.** [Selo](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/test_selo_smoke_processo.py:417) · [Espera](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/test_selo_smoke_processo.py:534) · [Censo](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/test_selo_smoke_processo.py:1125) [nao verificado]

As duas regressões falharam na base. Os cinco testes das guardas que já existiam passaram na base intacta e falharam quando retirei cada guarda isoladamente. Os sete mutantes novos retornaram `rc=1` por assert. [RED antes e depois](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:4) [nao verificado]

| Mutante | Regra retirada |
|---|---|
| `MUT_SELO_SEM_ORIGEM_POPEN` | Exigir que o lançador venha de `subprocess.Popen`. |
| `MUT_SELO_SEM_VINCULO_PROCESSO` | Exigir vínculo único da variável do processo. |
| `MUT_SELO_SEM_ORIGEM_KILLPG` | Exigir que a chamada venha de `os.killpg`. |
| `MUT_SELO_SEM_PID_DO_LANCADO` | Exigir o PID do processo lançado. |
| `MUT_SELO_START_DE_OUTRO` | Exigir a partida do alarme vinculado ao callback. |
| `MUT_SELO_EXECUTABLE_POSICIONAL` | Ler `executable` quando passado por posição. |
| `MUT_SELO_CANCEL_ANTES_DA_ESPERA` | Verificar a espera depois da partida do alarme. |

[Definições dos sete mutantes](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/smoke_feriado_chromium_mutantes.py:135)

Rodei o catálogo inteiro. **26 mutantes deram `rc=1`**. O controle intacto, `MUT_SEM_ERRORTEXT` e `MUT_LE_FETCH_APOS_FIM` deram `rc=2` por ausência de `node`. O RED local dos dois mutantes JS, a suíte inteira e o opus final ficam [nao verificado]. [RC por mutante](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:60) [nao verificado]

O diretório Git fica fora das raízes graváveis. A mensagem do commit novo, com a linha `LEI-AKITA`, está em [msg_c16.txt](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/msg_c16.txt:1). [nao verificado]

## 04/12 13:53 · sessao a7a472052e9d · GRADE-FONTE-EM-DADOS · construtor · origem=Code

**GRADE-FONTE-EM-DADOS c1 entregue na cópia.** O JSON é a fonte do placar e do inventário. `--cabecalho` reconstrói o Markdown inteiro, e `--conferir` compara a projeção byte a byte. [GRADE-MESTRA.json](/home/ronald/wt-codex-grade-fonte-em-dados-133346/app/docs/GRADE-MESTRA.json:2) · [placar_grade.py](/home/ronald/wt-codex-grade-fonte-em-dados-133346/bin/placar_grade.py:356) · [gerar_inventario.py](/home/ronald/wt-codex-grade-fonte-em-dados-133346/bin/gerar_inventario.py:405)

A comparação com uma leitura da base confirmou **469 obras, 0 recusas, mesmos IDs, campos e ordem**, 487 complementos sem BO, 67 com BO e 141 obsoletas. Os totais e o ranking de BO coincidiram, e `resolve` ficou em **14/469**. [r.md](/home/ronald/wt-codex-grade-fonte-em-dados-133346/app/r.md:8) · [RELATO.md](/home/ronald/wt-codex-grade-fonte-em-dados-133346/app/docs/RELATO.md:19613)

Os quatro casos falharam pelas asserções esperadas na base, e os dois selos passaram na cópia. O inventário regenerou com histórico sintético e reteve a saída com fonte inválida. Para rodá-lo sobre a bateria da cópia, acrescentei a etiqueta CMP-16 a um teste existente da OS6. [REDs](/home/ronald/wt-codex-grade-fonte-em-dados-133346/app/r.md:25) · [Selo do inventário](/home/ronald/wt-codex-grade-fonte-em-dados-133346/bin/tests/test_inventario_gerador.sh:201) · [Etiqueta CMP-16](/home/ronald/wt-codex-grade-fonte-em-dados-133346/app/folha/tests/test_inventario_competencia.py:460) [nao verificado]

- **Mutante A** fez `ler()` voltar ao Markdown. Ao apagar a segunda obra só no JSON, a asserção que exige `obras lidas: 1` encontrou 2. [test_placar_grade.sh](/home/ronald/wt-codex-grade-fonte-em-dados-133346/bin/tests/test_placar_grade.sh:82)
- **Mutante B** retirou a segunda obra da geração do Markdown. A asserção falhou com `o gerador perdeu OB-DOIS da fonte`. [test_placar_grade.sh](/home/ronald/wt-codex-grade-fonte-em-dados-133346/bin/tests/test_placar_grade.sh:96)

A mensagem de commit e o relatório estão na cópia. Suíte inteira, certificação RED-CERTO pelo Code, laudo do opus e regeneração após pouso real **[nao verificado]**. [msg_commit.c1](/home/ronald/wt-codex-grade-fonte-em-dados-133346/app/msg_commit.c1:1) · [r.md](/home/ronald/wt-codex-grade-fonte-em-dados-133346/app/r.md:40) [nao verificado]

## 04/12 13:53 · sessao a6224295ea3e · E4C-F8-FILA-POS-POUSO · construtor · origem=Code

A porta c2 usa a decisão da `GUARDA_COMPETENCIA` no plano e relê a mesma guarda sob trava e na cerca de efeitos. Em memória, o dia de 11/2026 exportada sem guarda chegou ao executor. A 09/2026 guardada foi recusada antes do censo, com um dia disponível no lote. [Censo das decisões](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/r.md:4) · [Testes com dia](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/chamados/tests/test_e4_backfill_guarda_competencia.py:143) [nao verificado]

No HEAD, quatro casos falharam pelas asserções esperadas, e a recusa de setembro na entrada já passou. Após a cura, a bateria selecionada passou **104/104**. Os testes derrubaram os mutantes que reinstalam a recusa por janela só quando há dia no alvo, devolvem o veto de entrega ao plano ou à revalidação, usam a entrega fotografada na cerca ou pulam a guarda na entrada. [RED e mutantes](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/r.md:15) [nao verificado]

O `plano=0` de 01/2027 e 10/2026 é o resultado esperado do recorte do vigia em 04/12 com corte 21, para o lote apresentado. [Recorte e lei](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/r.md:33) [nao verificado]

A mensagem de commit está em [msg_porta_c2.txt](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/msg_porta_c2.txt:1). A bateria ampliada teve cinco erros reproduzidos no HEAD. Suíte ORM, produção e certificação pelo Code e pelo opus [nao verificado]. [Limites da verificação](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/r.md:29) [nao verificado]

## 04/12 13:49 · sessao 28a0497a9c23 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: ancorar o prazo na entrada efetiva e selar o caso do eco a 26h01 | onde: app/ponto/turnos.py:407
leis lidas: L-025 app/docs/LEIS.md:76, L-073 app/docs/LEIS.md:100, L-084 app/docs/LEIS.md:116, L-085 app/docs/LEIS.md:117

1. **Bloqueio — um eco apurável reinicia o prazo sem abrir turno.** Reproduzi em memória `E 24/10 06h`, `E 24/10 12h` marcada como eco de flush, `S 25/10 07h30`, `E 25/10 08h01`, `S 25/10 16h`. O pareador mantém a entrada das 06h, mas a pré-marcação conta a partir das 12h. A volta, a **26h01 da entrada efetiva**, é carimbada como pausa e cai em **24/10**. Reproduzi o mesmo desvio com a `E 12h` gravada como intervalo. `app/ponto/turnos.py:370` · `app/ponto/turnos.py:407` · `app/ponto/turnos.py:417` · `app/ponto/turnos.py:1331` · `app/ponto/turnos.py:1403`

   No caso simples, **26h00 carimba e 26h01 recusa**. A pré-marcação deu o mesmo resultado em UTC e em horário local ao atravessar a mudança de horário de verão. O par de 24h10 ficou no dia da entrada. Na carga em memória com dublê de consulta, retratar o eco o retirou do universo apurável e devolveu a volta das 08h01 a **25/10**. `app/ponto/turnos.py:407` · `app/ponto/turnos.py:417` · `app/ponto/tests/test_premarcacao_sem_marcos.py:37` · `app/ponto/turnos.py:2920` · `app/ponto/turnos.py:3006`

2. **Um dono para o envelope de fechamento do pareador.** `ENVELOPE_FECHO_SEGUNDOS` substitui o literal do pai. A pré-marcação, o fallback sem bordas, a devolução ao envelope pela L-084 e a guarda do carimbo C9 usam a mesma constante. A lista C9 lê o carimbo. Já existiam limites numéricos de 26 h em disputa, painel, alinhamento de escala e motor, inclusive `MAX_TURNO_MIN`, sem leitor encontrado na cópia. `f1af41984:app/ponto/turnos.py:1433` · `app/ponto/turnos.py:383` · `app/ponto/turnos.py:407` · `app/ponto/turnos.py:1438` · `app/ponto/turnos.py:1449` · `app/ponto/turnos.py:1455` · `app/ponto/services/teto_na_lista.py:68` · `app/chamados/services/disputa_emissao.py:727` · `app/ponto/views.py:388` · `app/escala/utils.py:493` · `app/ponto/motor_calculo_v2.py:94` · `app/ponto/motor_calculo_v2.py:204` · `app/ponto/motor_calculo_v2.py:3708`

3. **Catraca verde.** Passaram **35/35** testes em cada cópia pelo runner em memória. O censo confirmou as mesmas identidades e os mesmos totais, **9 pareadores e 77 derivações**. Só mudaram os endereços **812→817**, **2968→2972** e **3104→3108**, todos registrados no alvo. `app/core/tests/test_medida_turno_do_par.py:31` · `app/core/tests/test_medida_turno_do_par.py:262` · `app/core/tests/test_medida_turno_do_par.py:342` · `app/core/tests/test_medida_turno_do_par.py:343` · `app/core/tests/test_medida_turno_do_par.py:563` · `app/core/tests/test_medida_turno_do_par.py:570`

4. **RED confirmado.** Executei o teste do alvo com `turnos.py` do pai carregado em memória. `self.assertEqual(com_remota, sem_remota)` falhou nos dois subcasos. Com a remota, a `E 08h` foi atribuída a **25/09** e **24/10**, respectivamente. Sem a remota, ficou em **25/10** nos dois. O teste passou com o código do alvo. `app/ponto/tests/test_premarcacao_sem_marcos.py:25` · `app/ponto/tests/test_premarcacao_sem_marcos.py:35` · `f1af41984:app/ponto/turnos.py:415`

5. **Escopo conferido.** A comparação integral das duas cópias encontrou apenas `turnos.py` e os dois arquivos de teste no delta. `app/ponto/motor_calculo_v2.py` e `app/escala/` conferiram byte a byte. `app/ponto/turnos.py:383` · `app/ponto/tests/test_premarcacao_sem_marcos.py:21` · `app/core/tests/test_medida_turno_do_par.py:262`

Django com banco, produção e metadados dos commits [nao verificado]. [nao verificado]

## 04/12 13:47 · sessao 489603fa4ed4 · SMOKE-CHROMIUM-ENCERRA-0 · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: fechar as brechas do selo, cobrir as regras sem mutante e conferir o diff e a mensagem antes da inteira e do opus final | onde: app/core/tests/test_selo_smoke_processo.py:410

leis lidas: LEI-AKITA 1, 5, 8, 9 e 10, PADRAO-NA-CURA (L-123), MÃO ÚNICA e SUITE-ANTES-DO-OPUS. `CLAUDE.md:11`, `CLAUDE.md:22`, `CLAUDE.md:29`, `CLAUDE.md:31`, `CLAUDE.md:33`, `CLAUDE.md:155`, `app/docs/LEIS.md:144`, `.claude/skills/cura-e-selos/SKILL.md:38`.

### 0–1. Bloqueios do c14 e contraprovas no c15

1. **Comando — os casos do c14 foram curados na origem, mas resta um falso negativo.** Rodei o selo em memória. Ele acusa parâmetro, ambiente, import sem origem e f-string dinâmica como `comando nao resolvido`. Também acusa os três exemplos do c14: `$CHROMIUM_BIN` em shell, `true && chromium --headless` e `executable` em `**kwargs` literal. Em contrapartida, `subprocess.Popen(['grep'], -1, '/usr/bin/chromium')` retorna `[]`. O selo lê `executable` nas opções nomeadas e classifica `['grep']`, ignorando o terceiro argumento posicional. `app/core/tests/test_selo_smoke_processo.py:148`, `app/core/tests/test_selo_smoke_processo.py:410`, `app/core/tests/test_selo_smoke_processo.py:728`, `app/core/tests/test_selo_smoke_processo.py:738`, `app/core/tests/test_selo_smoke_processo.py:754`, `app/core/tests/test_selo_smoke_processo.py:763`, `app/core/tests/test_selo_smoke_processo.py:779`, `app/core/tests/test_selo_smoke_processo.py:792`, `app/core/tests/test_selo_smoke_processo.py:811`.
2. **Porta — o `return` do c14 foi curado na origem, mas ainda dá para neutralizar o alarme.** Renomeei a função em memória e a isenção permaneceu. Removi a docstring e o selo acusou o `Popen`. Um `return` imediatamente antes de `killpg` também foi acusado. Já inserir `alarme.cancel()` imediatamente antes de `communicate()` passou calado. A verificação termina em `.start()`, embora o processo ainda possa ficar esperando com o alarme cancelado. `app/core/tests/smoke_processo.py:14`, `app/core/tests/smoke_processo.py:24`, `app/core/tests/smoke_processo.py:27`, `app/core/tests/test_selo_smoke_processo.py:452`, `app/core/tests/test_selo_smoke_processo.py:488`, `app/core/tests/test_selo_smoke_processo.py:502`.
3. **Mutantes — as lacunas nomeadas no c14 ganharam casos, mas ainda há regras estruturais sem mutante.** Sessão própria, `SIGKILL`, origem do `Timer`, vínculo do callback e `.start()` agora têm mutantes registrados. Removi separadamente quatro guardas em memória: origem de `Popen`, vínculo único da variável do processo, origem de `os.killpg` e PID do processo lançado. Em cada rodada, os 22 testes do selo ficaram verdes. Uma quinta remoção, a exigência de que `.start()` seja chamado no alarme vinculado, fez o teste `start_de_outro` falhar. Essa regra tem teste e segue sem mutante isolado no catálogo. `app/core/tests/test_selo_smoke_processo.py:425`, `app/core/tests/test_selo_smoke_processo.py:488`, `app/core/tests/test_selo_smoke_processo.py:511`, `app/core/tests/test_selo_smoke_processo.py:860`, `app/core/tests/smoke_feriado_chromium_mutantes.py:210`.

**Os dois mutantes Node estão no `mut_c15`.** A transcrição registra `MUT_SEM_ERRORTEXT=1` e `MUT_LE_FETCH_APOS_FIM=1`, com `INTACTO=0`. O catálogo liga os dois aos testes do driver com filho dublê. Reexecução local dos dois [nao verificado]. `logs/SMOKE-CHROMIUM-ENCERRA-0/mut_c15/r.rc:1` (transcrição), `app/core/tests/smoke_feriado_chromium_mutantes.py:236`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:182`.

### 2. Quem mais lança

O censo leu **3.683 fontes e acusou zero**. Os seis chamadores com executável explícito usam `[sys.executable, ...]`, que o selo classifica como Python. `app/core/tests/test_selo_smoke_processo.py:283`, `app/core/tests/test_selo_smoke_processo.py:966`.

| Chamador | Executa |
|---|---|
| `app/chamados/services/competencia_trancada.py:326` | `manage.py tenant_command encerrar_por_competencia_trancada` |
| `app/chamados/tests/e4b_c4_verificar.py:129` | `manage.py test` |
| `app/chamados/tests/e4b_c6_verificar.py:301` | `manage.py test` |
| `app/chamados/tests/e4b_c6_verificar.py:315` | O verificador via `python -m` |
| `app/core/integrador_lote.py:472` | `ticket_rows.py` |
| `app/core/tests/test_esteira_status_verdade.py:21` | A leitura da quarentena via `python -c` |

Na busca independente da cópia por Chromium, Pexpect, PTY e `child_process`, não encontrei outro chamador real de Chromium ou Pexpect sem caminho de encerramento. `abre()` delega ao helper. O driver JS fica fora do AST Python, chama `navegador.kill()` no evento `fim` e roda sob o prazo por grupo nos smokes de feriado e ausência e no teste com dublê. O censo automático cobre os `.py` elegíveis em `app/`. `app/core/tests/test_selo_smoke_processo.py:621`, `app/core/tests/test_selo_smoke_processo.py:909`, `app/core/tests/test_smoke_chromium.py:115`, `app/core/tests/smoke_feriado_chromium.js:18`, `app/core/tests/smoke_feriado_chromium.js:37`, `app/core/tests/smoke_processo.py:24`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:571`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:161`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:182`.

### 3. Correspondência dos 21 mutantes

Em memória, os 22 testes do selo passaram intactos e as 18 entradas ligadas ao selo falharam por assert, sem erro de execução. Também reproduzi o teste Python do neto: passou intacto e falhou com `MUT_SEM_KILLPG` porque o neto seguia vivo. A transcrição registra `rc=1` para os 21 mutantes. `app/core/tests/smoke_feriado_chromium_mutantes.py:183`, `app/core/tests/smoke_feriado_chromium_mutantes.py:251`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:40`, `logs/SMOKE-CHROMIUM-ENCERRA-0/mut_c15/r.rc:1` (transcrição).

| Mutante | Regra ou comportamento exercitado |
|---|---|
| `MUT_SELO_SEM_REFERENCIAS` | Reconhecimento de APIs lançadoras, aliases e `getattr` literal. `app/core/tests/smoke_feriado_chromium_mutantes.py:184` |
| `MUT_SELO_SEM_PEXPECT_PTY` | Inclusão de Pexpect e PTY. `app/core/tests/smoke_feriado_chromium_mutantes.py:189` |
| `MUT_SELO_SEM_GETATTR_DINAMICO` | Atributo dinâmico em módulo lançador. `app/core/tests/smoke_feriado_chromium_mutantes.py:190` |
| `MUT_SELO_SEM_REEXPORTACOES` | Resolução de lançador reexportado. `app/core/tests/smoke_feriado_chromium_mutantes.py:193` |
| `MUT_SELO_SEM_CENSO_AMPLO` | Inclusão de fontes sem `smoke` no caminho. `app/core/tests/smoke_feriado_chromium_mutantes.py:196` |
| `MUT_SELO_SEM_FILTRO_DE_COMANDO` | Distinção entre executáveis dentro e fora da classe. `app/core/tests/smoke_feriado_chromium_mutantes.py:197` |
| `MUT_SELO_SEM_VARIAVEL_NOMEADA` | Resolução de comando por variável. `app/core/tests/smoke_feriado_chromium_mutantes.py:201` |
| `MUT_SELO_SEM_COMANDO_NAO_RESOLVIDO` | Acusação quando o valor do comando é desconhecido. `app/core/tests/smoke_feriado_chromium_mutantes.py:204` |
| `MUT_SELO_PORTA_POR_NOME` | Identificação da porta pela docstring. `app/core/tests/smoke_feriado_chromium_mutantes.py:210` |
| `MUT_SELO_SEM_SIGKILL` | Exigência de `SIGKILL`. `app/core/tests/smoke_feriado_chromium_mutantes.py:211` |
| `MUT_SELO_SEM_ORIGEM_TIMER` | Origem em `threading.Timer`. `app/core/tests/smoke_feriado_chromium_mutantes.py:212` |
| `MUT_SELO_SEM_START` | Partida do alarme antes da espera. `app/core/tests/smoke_feriado_chromium_mutantes.py:216` |
| `MUT_SELO_SEM_SESSAO_PROPRIA` | Exigência de `start_new_session=True`. `app/core/tests/smoke_feriado_chromium_mutantes.py:220` |
| `MUT_SELO_KILL_INALCANCAVEL` | Rejeição de interrupção antes de `killpg`. `app/core/tests/smoke_feriado_chromium_mutantes.py:223` |
| `MUT_SELO_SEM_VINCULO_TIMER` | Vínculo do `Timer` com o callback de encerramento. `app/core/tests/smoke_feriado_chromium_mutantes.py:224` |
| `MUT_SELO_SHELL_SO_PRIMEIRA_PALAVRA` | Cadeias de comandos e sintaxe dinâmica de shell. `app/core/tests/smoke_feriado_chromium_mutantes.py:227` |
| `MUT_SELO_KWARGS_EXECUTABLE` | Leitura de `**kwargs` e acusação de mapas não resolvidos. `app/core/tests/smoke_feriado_chromium_mutantes.py:231` |
| `MUT_LANCAMENTO_FORA` | Controle do assert global com fonte injetada. Repete o caso de reconhecimento por `getattr` literal de `SEM_REFERENCIAS` e exercita o ponto de entrada do censo. `app/core/tests/smoke_feriado_chromium_mutantes.py:146`, `app/core/tests/smoke_feriado_chromium_mutantes.py:235`, `app/core/tests/test_selo_smoke_processo.py:683` |
| `MUT_SEM_ERRORTEXT` | Erro de navegação vira veredito e encerra o filho. `app/core/tests/smoke_feriado_chromium_mutantes.py:236`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:231` |
| `MUT_LE_FETCH_APOS_FIM` | O driver descarta Fetch entregue depois do fim. `app/core/tests/smoke_feriado_chromium_mutantes.py:237`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:243` |
| `MUT_SEM_KILLPG` | O prazo encerra também o neto que mantém o pipe aberto. `app/core/tests/smoke_feriado_chromium_mutantes.py:238`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:21` |

### 4–5. Produto, LEI-AKITA e rito

- **Produto.** O diff contra `995bbfbbe04af822494de34a9676bb626ddb1d2b`, a contagem de 45 arquivos e a ausência de mudança de comportamento fora de `tests/` ficam [nao verificado]. A cópia veio pelo mecanismo de `git archive`, sem histórico para a comparação. O leitor fora de `tests/` identificado no c14 continua relevante: `portas_do_codigo()` lê o texto dos smokes para calcular a flag `smoke`, que chega à listagem e ao contador de `censo_portas`. Mudança de valor dessa flag frente à base [nao verificado]. `bin/codex_pergunta.sh:775`, `app/core/portas_da_tela.py:74`, `app/core/portas_da_tela.py:124`, `app/core/portas_da_tela.py:171`, `app/core/management/commands/censo_portas.py:15`.
- **LEI-AKITA.** A linha do corpo de `7c69dfd11` e o valor literal de `padrao=` ficam [nao verificado]. O código da cópia realiza **Architecture Conformance Test**: o censo usa AST para exigir a porta de lançamento, e a porta aplica prazo ao grupo de processos. A correspondência entre o rótulo do commit e o diff segue [nao verificado]. `CLAUDE.md:57`, `app/docs/GLOSSARIO.md:15`, `app/core/tests/test_selo_smoke_processo.py:530`, `app/core/tests/smoke_processo.py:13`.
- **MÃO ÚNICA.** O caminho informado, `app/ponto/tests/test_smoke_clique_tipo_ausencia.py`, aciona a regra pelo segmento `ponto`. A inteira da árvore fica [nao verificado]. O rito exige a inteira verde antes do **opus final obrigatório**. `bin/mao_unica.py:23`, `bin/mao_unica.py:205`, `.claude/skills/cura-e-selos/SKILL.md:44`.

## 04/12 13:44 · sessao 8f06d4069e95 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: Code incorporar ao mesmo commit da f11 e encaminhar à verificação do opus | onde: app/core/tests/test_medida_turno_do_par.py:570  
leis lidas: L-073 app/docs/LEIS.md:100, L-126 app/docs/LEIS.md:147

O diff contém só as três trocas em `LINHAS_REGISTRADAS`, após conferir as expressões na cópia.

- `_pares_marcados` (A1), `812 → 817`. O `zip` tem duas fatias de passo 2. `app/core/tests/test_medida_turno_do_par.py:262`, `app/ponto/turnos.py:817`.
- `dia_do_turno_da_batida` (B1), `2968 → 2972`, para `data_local(batida.timestamp)`. `app/core/tests/test_medida_turno_do_par.py:342`, `app/ponto/turnos.py:2972`.
- `julgar_evento_da_batida` (B1), `3104 → 3108`, para `data_local(anterior.timestamp)`. `app/core/tests/test_medida_turno_do_par.py:343`, `app/ponto/turnos.py:3108`.

**Runner em memória, 4/4, rc 0.** Passaram linhas, números e identidades (9 pareadores e 77 derivações), composição e classificação. `app/core/tests/test_medida_turno_do_par.py:31`, `:114`, `:527`, `:553`, `:570`, `:575`.

**RED e mutante.** O mutante desfaz as três trocas, restaurando `[812]`, `[2968]` e `[3104]`. Esse era o estado executado antes da edição. Só a igualdade das linhas falhou, com a mensagem `linhas mudaram: registrar no MESMO commit` e rc 1. `app/core/tests/test_medida_turno_do_par.py:262`, `:342`, `:343`, `:570`.

## 04/12 13:43 · sessao 1f6f93bf7b5d · E4C-F8-FILA-POS-POUSO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: devolver porta_c1 para corrigir o veto fora da guarda e testar lote com dias | onde: app/chamados/management/commands/backfill_fio_morto_e4b.py:338
leis lidas: QUATRO-0412-1310 item (2) `app/docs/PROMPTS.md:3494`, L-113 e DINHEIRO 2 `app/docs/LEIS.md:155-156`, FOLGA-ALCANCA-O-DIA e ESPELHO-VERDADE `app/docs/CORTES.md:660-662`, L-123 e LEI-AKITA `app/docs/LEIS.md:144` e `CLAUDE.md:8-65`.

**1. Bloqueia — a guarda é única na entrada, mas o apply ainda tem um veto autônomo por exportação.** O comando consulta `empresas_com_competencia_guardada` para as empresas visíveis pedidas, antes do censo e sem fallback para a janela corrente. A 09/2026 exportada pela empresa pedida é recusada ali, inclusive com lote vazio. Já uma 11/2026 exportada passa pela entrada, pois não tem linha na guarda, mas um dia elegível que chega ao plano sai em `bang:exportada`, sem ato ou reversão e com `rc=0`. Reproduzi esse caso em memória. O veto por entrega já existia e continua também na revalidação sob trava e na cerca de efeitos. Isso fere a exclusividade pedida para o apply efetivo. `app/ponto/services/fechamento.py:37-51,1688-1700` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:302-346,384-392,510` · `app/chamados/services/foto_e4b.py:145-163`.

**2. Bloqueia — RED certo na entrada, cobertura afrouxada no lote.** Os três testes novos passaram na cópia. Reverti em memória o delta do comando, conferi o blob anterior `8eea22f30` e obtive três falhas pela comparação antiga com `corrente=12/2026`. Nas duas permissões, ela impediu chegar ao censo. Na 09 exportada, ela recusou pelo motivo errado. A bateria selecionada de memória passou **77/77**. A execução no `HEAD~1` Git e a suíte ORM ficam **[nao verificado]**. `app/chamados/tests/test_e4_backfill_guarda_competencia.py:60-77` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:309` no blob anterior.

As nove linhas retiraram o teste de 10/2026, 12/2026 futura e 11/2025, sua asserção de que a porta de escrita não foi chamada e o mutante correspondente. A recusa por janela antiga deixou de ser a regra. O afrouxamento está na cobertura que a substitui: todos os casos novos usam censo vazio. Um mutante que recoloca a recusa por janela **só quando há dia no alvo** passou nos três testes novos e derrubou o apply sintético de novembro com um dia. O selo de `--hoje` para o recorte continua presente. `app/chamados/tests/test_e4b_c4v7_memoria.py:136,441` e remoções do delta nessas regiões · `app/chamados/tests/test_e4_backfill_guarda_competencia.py:42-49` · `app/chamados/tests/test_e4b_c11_memoria.py:41-53`.

**3. Janela e contraexemplos.** A comparação retirada era local a `handle`. A janela ainda alimenta o censo do vigia via `competencias_a_lavrar`, a lavra de HE, a lista do colaborador e a fila de fechamento. Com corte 21 em 04/12, uma futura `01/2027` e a `10/2026` passam na entrada, mas ficam fora do alvo do censo. Em memória, ambas deram `plano=0`, sem ato ou reversão, mesmo com linhas de outras competências. Em 11/11, a 10 não entregue é a anterior e um dia sintético chegou ao executor após a reversão. `app/ponto/services/he_pendente_lavrado.py:328-344` · `app/chamados/services/vigia_fio.py:573-583` · `app/ponto/management/commands/lavrar_he_pendente.py:34-38` · `app/chamados/services/janela_colab.py:40-54` · `app/chamados/services/fila_por_causa.py:375-378` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:319-346,358-407`.

**4. Commit e escopo.** `OBRA:` e `LEI-AKITA:` com `padrao=` no corpo de `d98e352b8` **[nao verificado]**. A cópia não trouxe os metadados Git. O padrão realizado na entrada é *Single Source of Truth / um juiz por pergunta*: o comando delega a decisão ao cadastro existente. Pelo delta anexado, a mudança usa o comando existente, sem porta nova, sem alteração em `ponto/janelas.py` ou no cadastro da 09, e sem `try/except` novo. `CLAUDE.md:57-65` · `app/docs/PLANO-PADROES.md:53-62` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:271-314,427,451` · `app/ponto/services/fechamento.py:37-51`.

Apply dos 42 da comp 11, saída da col407 da retenção, reversão em produção e entrega do DIFF à Pauta DP **[nao verificado]**. O aval registra esses resultados como condição de pronto. `app/docs/PROMPTS.md:3483,3494`.

## 04/12 13:40 · sessao 9544e2cd2482 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: registrar os três endereços no mesmo commit da f11 | onde: app/core/tests/test_medida_turno_do_par.py:570  
leis lidas: L-073 app/docs/LEIS.md:100

**1. A catraca encontrou três linhas deslocadas.** O censo AST manteve as mesmas identidades e os mesmos totais do pai da f11, 9 pareadores e 77 derivações de dia. A asserção falha na igualdade dos números de linha. `app/core/medida_turno_do_par.py:197`, `app/core/medida_turno_do_par.py:426`, `app/core/tests/test_medida_turno_do_par.py:570`.

| Sítio | Linha registrada | Linha medida na f11 |
|---|---|---|
| `_pares_marcados` (A1), `zip` com duas fatias de passo 2 | `812` em `app/core/tests/test_medida_turno_do_par.py:262` | `app/ponto/turnos.py:817` |
| `dia_do_turno_da_batida` (B1), `data_local(batida.timestamp)` | `2968` em `app/core/tests/test_medida_turno_do_par.py:342` | `app/ponto/turnos.py:2972` |
| `julgar_evento_da_batida` (B1), `data_local(anterior.timestamp)` | `3104` em `app/core/tests/test_medida_turno_do_par.py:343` | `app/ponto/turnos.py:3108` |

**2. A falha nasceu na f11 (`be9c228c4`).** No diff contra o pai `f1af41984`, a constante de 26 h acrescenta uma linha e a guarda da pré-marcação acrescenta quatro. Isso desloca o A1 em **+5**. Mais abaixo, a troca do envelope local pela constante elimina uma linha e deixa os dois B1 em **+4**. As três expressões mantêm o mesmo texto e a f11 deixou seus registros nos endereços do pai. `app/ponto/turnos.py:383`, `app/ponto/turnos.py:416`, `app/ponto/turnos.py:1438`, `app/core/tests/test_medida_turno_do_par.py:262`, `app/core/tests/test_medida_turno_do_par.py:342`, `app/core/tests/test_medida_turno_do_par.py:343`.

O censo em memória deu **zero divergências** na `main` local `0a1b59ab1`, na base comum `34be83b7b` e no pai da f11. No diff `main..be9c228c4`, o A1 parte de `812`, o B1 de `dia_do_turno_da_batida` já tinha sido registrado de `3021` para `2968` antes da f11, e o B1 de `julgar_evento_da_batida` entrou na obra e chegou ao pai com `3104` conferido. `main:app/ponto/turnos.py:812`, `main:app/ponto/turnos.py:3021`, `f1af41984:app/ponto/turnos.py:2968`, `f1af41984:app/ponto/turnos.py:3104`, `app/core/tests/test_medida_turno_do_par.py:570`.

**3. A cura é registrar `[817]`, `[2972]` e `[3108]` em `LINHAS_REGISTRADAS` no mesmo commit da f11.** O corte congela as ocorrências por igualdade e exige expressamente o registro no mesmo commit. A pré-marcação aplica o teto por instante, conforme a L-073. Pelo runner em memória do próprio arquivo, a cópia reproduziu a única falha em 35 testes. Com só os três endereços corrigidos em memória, passaram as quatro verificações de linhas, números e identidades, composição e classificação. `app/core/tests/test_medida_turno_do_par.py:28`, `app/core/tests/test_medida_turno_do_par.py:31`, `app/core/tests/test_medida_turno_do_par.py:527`, `app/core/tests/test_medida_turno_do_par.py:553`, `app/core/tests/test_medida_turno_do_par.py:570`, `app/core/tests/test_medida_turno_do_par.py:575`, `app/ponto/turnos.py:407`, `app/ponto/turnos.py:417`, `app/docs/LEIS.md:100`.

## 04/12 13:32 · sessao a6f6f01f2f11 · B3-NAO-SEI-TRIAGEM · leitura · origem=Code

RESUMO: achado | proximo: opus alinhar o contador da trilha vazia e isolar as voltas faltantes por obra | onde: bin/disjuntor.py:1425
leis lidas: P13 e Codex v2 #8/#9 (bin/disjuntor.py:1407), juiz unico (CLAUDE.md:14 e CLAUDE.md:35), escritor unico (CLAUDE.md:26 e app/docs/LEIS.md:65), RED e escopo literal (CLAUDE.md:22 e CLAUDE.md:31), petrea (CLAUDE.md:243), QUATRO-B-0412-1335 e desempate QUATRO-C-0412-1340 (/home/ronald/saas-hasner/app/docs/PROMPTS.md:3497–3498).

1. **Todos os `None` de `_triagens` hoje.**
   - **Trilha inteira, arquivo ausente:** `FileNotFoundError` devolve `None` se `n0 != 0` ou houver alguma volta gravada em `b3[obra].codex`. Só devolve `{}` se `n0 == 0` e não houver volta gravada. `bin/disjuntor.py:1411–1419`
   - **Trilha inteira, arquivo ilegível:** outra exceção ao abrir, ler ou decodificar UTF-8. **Escrita cortada:** conteúdo não vazio sem `\n` final. **Encolhimento:** quantidade de linhas completas menor que `n0`. `bin/disjuntor.py:1415–1426`
   - **Trilha inteira, linha malformada:** quantidade de campos TAB diferente de quatro, obra ou volta vazia, ou veredito fora de `procedente|descartado`. O primeiro campo não é validado como data. Cabeçalho em texto e linha em branco caem nessa guarda. `bin/disjuntor.py:148`, `bin/disjuntor.py:1427–1432`
   - **Por obra no aval, global hoje:** depois de ler e validar a trilha, basta faltar um par `(obra, volta)` gravado para devolver `None`. A guarda testa presença da volta. Uma linha `descartado` para o mesmo par satisfaz a presença. `bin/disjuntor.py:1414`, `bin/disjuntor.py:1432–1441`

2. **Chamadores e contrato.**
   - **`_triagem_sob_trava`**, de `--triagem`: `None` devolve rc 4 antes do append e do incremento. Uma trilha legível permite verificar idempotência pelo último veredito. `bin/disjuntor.py:1386–1398`, `bin/disjuntor.py:3855–3858`
   - **`decide_b3`**, inclusive na segunda transação quando há prova de solta: `None` registra `FALHA` e motivo global, conserva a lista Codex gravada e impede tanto a solta por aprovação como a liberação por `DESENHO`. Continua registrando reprovações finais e avaliando disparos. `bin/disjuntor.py:1524–1529`, `bin/disjuntor.py:1542–1593`, `bin/disjuntor.py:1612–1637`, `bin/disjuntor.py:1655–1673`
   - **`_rearma_sob`**, de `--rearma-b3`: `None` registra `FALHA` e retorna `False` antes de mexer na entrada. A CLI devolve rc 1. `bin/disjuntor.py:1863–1885`, `bin/disjuntor.py:1901–1905`, `bin/disjuntor.py:3877–3880`
   - **Leitores indiretos:** `julga_b3` entrega o motivo global a `estado_b3`, à leitura em lote `estados_b3` e ao Stop. Hoje `PARADA` tem prioridade sobre o `NAO_SEI` global. A porta de mão única recusa com rc 3 ou 4, respectivamente. O Stop avisa com `*` no caso global. O PreToolUse varre sem vetar o verificador ou a volta Codex por esse resultado. No commit, exige o recibo da gravação da reprovação. `bin/disjuntor.py:1750–1803`, `bin/disjuntor.py:2102–2109`, `bin/disjuntor.py:2139–2151`, `bin/disjuntor.py:3295–3329`, `bin/hook_stop_fila1.py:1625–1632`
   - **Contrato sugerido:** manter `None` para as falhas da trilha inteira e devolver `(out, nao_sei_obras)` quando a trilha passar nas guardas globais. Carregar o motivo por obra até o mesmo `estado_b3`, também na leitura em lote, e até o Stop. Para a obra marcada, o juiz dá `NAO_SEI` local, conserva o disparo gravado e bloqueia recálculo da lista Codex, solta, liberação, rearme e triagem. As demais usam `out`. A precedência atual de `PARADA` sobre o erro **global** continua. `bin/disjuntor.py:1387–1397`, `bin/disjuntor.py:1433–1436`, `bin/disjuntor.py:1570–1633`, `bin/disjuntor.py:1750–1803`, `bin/disjuntor.py:1867–1882`
   - **Selos:** `test_hook_stop_borda.sh` substitui `_triagens` diretamente por um `dict` e precisa acompanhar o contrato. `test_disjuntor.sh` lê o efeito pela porta e tem mutantes textuais nas guardas de ausência, encolhimento, malformação, quebra final, volta faltante e propagação do `NAO_SEI`. O selo do painel lê `disjuntor.log`. `bin/tests/test_hook_stop_borda.sh:244–266`, `bin/tests/test_disjuntor.sh:1552–1596`, `bin/tests/test_disjuntor.sh:1620–1630`, `bin/tests/test_disjuntor.sh:1796–1803`, `bin/tests/test_disjuntor.sh:1954–1969`

3. **Nascimento vazio e contador.** `est['b3_triagem_linhas']` fica na raiz do JSON, ao lado de `est['b3']`. `_triagens` registra o número de linhas lidas e `--triagem` incrementa o mesmo campo no append. Com 0 bytes e `n0=40`, a guarda global cai em `0 < 40`. Com `n0=0` e o leitor atual, ainda cai no `None` das voltas faltantes. `bin/disjuntor.py:1392–1397`, `bin/disjuntor.py:1411–1436`, `/home/ronald/saas-hasner/logs/sessao/disjuntor_estado.json:1`
   - No reinício autorizado, criar a trilha de 0 bytes quando ausente e, sob a trava do estado, alinhar **só** o contador global a 0 após confirmar a criação e o tamanho. Preservar `est['b3']` integralmente. A guarda `linhas < n0` continua operando depois do alinhamento. A criação vazia e o alinhamento são atos desse reinício, sem rebaixamento automático do contador pelo leitor. A limpeza fica registrada no RELATO, e as linhas da trilha seguem pelo escritor `--triagem`. `bin/disjuntor.py:147`, `bin/disjuntor.py:356–405`, `bin/disjuntor.py:1392–1397`, `bin/disjuntor.py:1424–1436`, `/home/ronald/saas-hasner/app/docs/PROMPTS.md:3496–3498`

4. **Estado vivo e as sete antigas.** O estado lido foi `/home/ronald/saas-hasner/logs/sessao/disjuntor_estado.json`, resolvido pelo caminho `logs/sessao/disjuntor_estado.json` sob a raiz da casa. O JSON tem uma linha e registra `n0=40`. `logs/codex/triagem.log` estava ausente na leitura. Portanto, nenhuma das nove voltas abaixo tem linha disponível na trilha viva. `bin/disjuntor.py:132–147`, `bin/disjuntor.py:204–205`, `/home/ronald/saas-hasner/logs/sessao/disjuntor_estado.json:1`, `app/docs/RELATO.md:5–9`
   - Uma volta cada em `A-TELA-DO-DIA-LE-UM-JUIZ`, `F1C4-3-EMISSORES`, `FRAC5-TEXTO`, `REVERTER-DIA-SEM-RECALCULO` e `SIMPLIFICA-2211-1040`. Duas cada em `NOTURNO-NAO-APURADO` e `PAUTA-SEM-TURNO-PREFIXO-RESERVADO`. As sete têm `disparado=false` e ficam bloqueadas pelo `NAO_SEI` das voltas faltantes. `/home/ronald/saas-hasner/logs/sessao/disjuntor_estado.json:1`, `bin/disjuntor.py:1575–1589`, `bin/disjuntor.py:1799–1803`
   - `RAMO2-HERANCA-VAO` tem `codex=[]`. `SUITE-POR-IMPACTO` tem `codex` ausente. As duas têm `disparado=true` e uma reprovação final cada. A falha global atinge a leitura e impede a avaliação de liberação, mas a porta de mão única já responde `PARADA`, rc 3. Com o isolamento, nenhuma das duas tem volta Codex faltante. O disparo continua valendo até uma liberação pelas regras existentes. `/home/ronald/saas-hasner/logs/sessao/disjuntor_estado.json:1`, `/home/ronald/saas-hasner/logs/sessao/disjuntor.log:3027–3028`, `/home/ronald/saas-hasner/logs/sessao/disjuntor.log:3088–3089`, `bin/disjuntor.py:1592–1637`, `bin/disjuntor.py:1799–1803`
   - `E4B-SCA-25-COBRANCA-INDEVIDA` não tem entrada `b3`. Na simulação, cai no erro global da trilha hoje. Com trilha vazia alinhada e as voltas faltantes restritas às sete, a porta do B3 fica livre para E4B. O RELATO registra a recusa rc 4 da cópia main+E4B. `/home/ronald/saas-hasner/logs/sessao/disjuntor_estado.json:1`, `/home/ronald/saas-hasner/app/docs/RELATO.md:18910`, `/home/ronald/saas-hasner/app/docs/RELATO.md:18914`, `bin/disjuntor.py:1799–1803`

5. **Simulação `--merge-obra`.** Com uma mensagem regular legível por obra, contendo uma linha `OBRA: <id>`, o comando é `HOOK_STOP_RAIZ="$RAIZ_DO_ESTADO" python3 -B bin/disjuntor.py --merge-obra "$MSG"`. Foi conferido em memória com o estado vivo e `merge_obra`, sem gravar arquivos. O depois foi projetado obra a obra com trilha de 0 bytes e contador 0. A CLI usa `merge_obra`, mas sua execução normal pode gravar estado e avisos. `bin/tests/test_disjuntor.sh:42–51`, `bin/disjuntor.py:356–405`, `bin/disjuntor.py:1655–1661`, `bin/disjuntor.py:3865–3876`

   | Obra | Antes, no estado lido | Depois, na projeção |
   |---|---|---|
   | `RAMO2-HERANCA-VAO` | rc 3, `DISJUNTOR B3 RAMO2-HERANCA-VAO: … obra PARADA` | rc 3, mesma mensagem. `bin/disjuntor.py:1799–1800`, `bin/disjuntor.py:2105–2107`, `bin/disjuntor.py:2284–2290` |
   | `SUITE-POR-IMPACTO` | rc 3, `DISJUNTOR B3 SUITE-POR-IMPACTO: … obra PARADA` | rc 3, mesma mensagem. `bin/disjuntor.py:1799–1800`, `bin/disjuntor.py:2105–2107`, `bin/disjuntor.py:2284–2290` |
   | `E4B-SCA-25-COBRANCA-INDEVIDA` | rc 4, `DISJUNTOR B3-NAO-SEI E4B-SCA-25-COBRANCA-INDEVIDA: …` | rc 0, `B3-MERGE livre: E4B-SCA-25-COBRANCA-INDEVIDA`. `bin/disjuntor.py:1811–1814`, `bin/disjuntor.py:2105–2109`, `bin/disjuntor.py:2151` |
   | Cada uma das sete do item 4 | rc 4, `DISJUNTOR B3-NAO-SEI <obra>: …`, causa global | rc 4, mesmo prefixo, causa daquela obra. `bin/disjuntor.py:1433–1434`, `bin/disjuntor.py:1811–1814`, `bin/disjuntor.py:2105–2109` |

   O `4 → 0` foi observado na projeção para E4B. RAMO2 e SUITE já saem com rc 3 no estado lido. Exigir `4 → 0` ou mesmo `4 → 3` para elas nessa mesma fotografia conflita com o juiz atual. No merge real, o hook passa `--arvore "$ARVORE"` e o diff pode tomar a saída `B3-MERGE mao dupla` antes do juiz, como registrado para SUITE. O rc 0 dessa saída não serve de prova do isolamento. `bin/disjuntor.py:1799–1803`, `bin/disjuntor.py:2085–2109`, `bin/mao_unica.py:261–277`, `bin/commit_msg.sh:39–41`, `/home/ronald/saas-hasner/app/docs/RELATO.md:18978`

6. **Casos RED para `bin/tests/test_disjuntor.sh`.**
   - **(a)** Trilha válida e `len >= n0`. A tem volta gravada faltante, B não tem volta gravada e C tem volta gravada presente. Esperar merge A rc 4, B/C rc 0 se livres. Conferir que a lista gravada de A permanece, que A não rearma nem aceita append e que B pode receber triagem legítima pelo sidecar. Usar uma volta de mesmo ID em B para provar que a chave inclui a obra. `bin/disjuntor.py:1376–1397`, `bin/disjuntor.py:1414–1436`, `bin/disjuntor.py:1570–1573`, `bin/disjuntor.py:1866–1882`, `bin/tests/test_disjuntor.sh:1580–1596`
   - **(b)** Com arquivo de 0 bytes e `n0>0`, esperar `None` global, recusa nas obras livres e contador intacto. Após o alinhamento autorizado a 0, a mesma trilha vazia deixa só as obras com volta faltante em `NAO_SEI`. Comparar `b3` antes e depois do alinhamento. Após a primeira triagem legítima de obra legível, conferir `n0=1` e que nova perda dessa linha volta a fechar a trilha globalmente. `bin/disjuntor.py:1392–1397`, `bin/disjuntor.py:1424–1436`, `bin/tests/test_disjuntor.sh:1503–1514`
   - **(c)** Com `len >= n0`, incluir uma linha malformada terminada em `\n`, inclusive a variante `# aviso`. Esperar `None` global, recusa também para a obra alheia e nenhum avanço do contador. **(d)** Após um `procedente`, deixar o `descartado` seguinte sem `\n`. Esperar `None` global e recusa de append, sem colar na escrita cortada nem aproveitar o `procedente` anterior. `bin/disjuntor.py:1387–1397`, `bin/disjuntor.py:1422–1436`, `bin/tests/test_disjuntor.sh:1489–1525`
   - **Contraexemplos:** arquivo realmente ausente com `n0=0` e volta herdada continua global. JSON ilegível continua rc 4. Linha `descartado` legível para o mesmo par satisfaz presença e altera a contagem pela regra do último veredito. Merge com uma obra livre e uma obra em `NAO_SEI` local recusa o conjunto em mão única. `bin/disjuntor.py:1414–1441`, `bin/disjuntor.py:1755–1765`, `bin/disjuntor.py:2102–2109`, `bin/disjuntor.py:2139–2151`, `bin/tests/test_disjuntor.sh:1552–1561`, `bin/tests/test_disjuntor.sh:1580–1596`

7. **Leis e cortes aplicáveis.**
   - **P13 e Codex v2 #8/#9:** ausência de fonte já conhecida, truncamento, corrupção e encolhimento continuam falhas da trilha inteira. O aval restringe por obra a falta identificável depois de uma leitura válida. `bin/disjuntor.py:1405–1436`, `bin/tests/test_disjuntor.sh:1476–1525`, `/home/ronald/saas-hasner/app/docs/PROMPTS.md:3496–3498`
   - **Juiz único:** `decide_b3` faz a decisão e `estado_b3` responde por obra, inclusive na leitura em lote do merge. O corte retém o bloqueio na porta do merge e a classificação de mão única ou dupla pelo juiz existente. `CLAUDE.md:14–16`, `CLAUDE.md:35–36`, `app/docs/CORTES.md:637`, `bin/disjuntor.py:1447–1455`, `bin/disjuntor.py:1750–1803`, `bin/disjuntor.py:2064–2109`
   - **Escritor único e petrea:** `--triagem` é o escritor das linhas, com lastro da resposta e a mesma trava do estado. `bin/disjuntor.py` e os selos que o nomeiam estão na lista fechada do opus. `app/docs/LEIS.md:65`, `bin/disjuntor.py:1353–1356`, `bin/disjuntor.py:1376–1400`, `CLAUDE.md:243–249`, `bin/codex_pergunta.sh:278–285`
   - **Escopo e ordem:** o 1335 contém o literal solicitado. O desempate 1340 registra que, para o item (1), vale o 1330, com a mesma regra de triagem e execução antes da ARMA-NA-PORTA. O aviso da limpeza de 04/12 08:06–08:10 já consta do RELATO vivo. `CLAUDE.md:31–32`, `app/docs/PROMPTS.md:3476`, `/home/ronald/saas-hasner/app/docs/PROMPTS.md:3496–3498`, `/home/ronald/saas-hasner/app/docs/RELATO.md:19616–19617`

## 04/12 13:30 · sessao fa8d4fc5c8a0 · RESOLVER-F1 · construtor · origem=Code

RESUMO: verde 5 | proximo: Code roda a suite na pista e opus verifica | onde: app/ponto/tests/test_resolver_f1a_grade.py:149

A grade e o drawer exibem a validação de horário por pergunta e instância. A oferta lê TT11, C6, C19 e a testemunha de aplicação. Pergunta muda mostra a espera sem ato avulso. C20 mostra o impedimento e retira o dia do Resolver e da seleção em lote. A resposta isolada segue no fio pelo C3. `app/colaboradores/services/calendario.py:107`, `app/templates/colaboradores/partials/_calendario_grade.html:139`, `app/ponto/tests/test_resolver_f1a_grade.py:228`

O formulário envia `colab`, `data`, `acao_f1a` e `alvo_f1a` à porta da c1. O ensaio confirmou a gravação de E08:12 e o fecho da pergunta selecionada pelo escritor existente. Com o DOM simulado, a volta preservou filtros, drawer, âncora e rolagem. `app/templates/ponto/partials/_veredito_dia.html:15`, `app/ponto/views.py:3559`, `app/ponto/tests/test_resolver_f1a_grade.py:181`, `app/templates/core/_posicao_volta.html:54`

**RED-CERTO.** Na base `93cc1068d`, G1–G5 deram cinco falhas de asserção e zero erros. Com a cura, os cinco passaram no ensaio local com persistência em memória e templates adaptados para Jinja. Outros 39 controles sem banco passaram. `app/ponto/tests/test_resolver_f1a_grade.py:149`, `app/ponto/tests/test_resolver_f1a.py:260`

| Mutante em memória | Asserção que matou |
|---|---|
| Retirar a ligação da grade com as autoridades da oferta. `app/colaboradores/services/calendario.py:930` | G1–G5 falharam por ausência da ação, da espera, do aviso C20, do POST e da oferta esperada pelo juiz. Cinco falhas, zero erros. `app/ponto/tests/test_resolver_f1a_grade.py:149` |
| Renderizar formulário para qualquer pergunta exibida. `app/templates/ponto/partials/_veredito_dia.html:14` | G2 encontrou um formulário na pergunta muda. Uma falha, zero erros. `app/ponto/tests/test_resolver_f1a_grade.py:158` |
| Remover o campo `alvo_f1a`. `app/templates/ponto/partials/_veredito_dia.html:20` | G4 recebeu alvo vazio no POST. Uma falha, zero erros. `app/ponto/tests/test_resolver_f1a_grade.py:181` |

Mensagem de commit preparada, sem commit. `app/msg_commit.c2:1` O wrapper aceitou o recorte em `--seco`, rc 0. `bin/suite.sh:330` Renderização pelo Django, navegador real, certificação oficial e smokes de col992 e col719 [nao verificado].

## 04/12 13:28 · sessao b78e503f846e · GRADE-FONTE-EM-DADOS · leitura · origem=Code

RESUMO: achado | proximo: migrar a fonte e ligar o inventario ao mesmo leitor pelo gatilho informado | onde: app/docs/PROMPTS.md:3495
leis lidas: L-001, L-002, L-003, L-004, L-007, L-099, L-105, L-106, L-108, L-116, L-123 (app/docs/LEIS.md:59, :60, :61, :62, :65, :122, :131, :132, :134, :152, :144)

### 1. Quem escreve hoje

| Tabela | Escritor e rito |
|---|---|
| ESPINHA-E | Sessão/Code edita as linhas à mão no marco. O retrato v0 documenta 25 atualizações de estado e a reescrita do cabeçalho. `app/docs/GRADE-MESTRA.md:5`, `app/docs/GRADE-MESTRA.md:35`, `app/docs/RELATO.md:19021` |
| 20/20 | Mesmo rito. O RELATO registra a inclusão de `CADEIA-DO-CONTRATO-20` nessa tabela. `app/docs/GRADE-MESTRA.md:5`, `app/docs/GRADE-MESTRA.md:117`, `app/docs/RELATO.md:4299` |
| LATERAL-ESTRUTURA | Mesmo rito. O RELATO registra a linha nova de RAIA-INTERVALO, o portão e a regeneração do cabeçalho. `app/docs/GRADE-MESTRA.md:5`, `app/docs/GRADE-MESTRA.md:138`, `app/docs/RELATO.md:4332` |
| INSTRUMENTO | Mesmo rito. O RELATO registra a inclusão de `ORACULO-E6-43-DEFEITOS`. `app/docs/GRADE-MESTRA.md:5`, `app/docs/GRADE-MESTRA.md:301`, `app/docs/GRADE-MESTRA.md:303`, `app/docs/RELATO.md:4874` |
| UI | Mesmo rito documental. Autor e comando da última alteração [nao verificado]. `app/docs/GRADE-MESTRA.md:5`, `app/docs/GRADE-MESTRA.md:486` |
| CEREJA | Mesmo rito documental. Autor e comando da última alteração [nao verificado]. `app/docs/GRADE-MESTRA.md:5`, `app/docs/GRADE-MESTRA.md:533` |
| `?` | Mesmo rito documental. As cinco linhas mantêm o motivo da classificação pendente. Autor e comando da última alteração [nao verificado]. `app/docs/GRADE-MESTRA.md:5`, `app/docs/GRADE-MESTRA.md:537`, `app/docs/GRADE-MESTRA.md:539`, `app/docs/GRADE-MESTRA.md:541` |

- A carga inicial veio de leitura Codex do BACKLOG, conferida por amostra pelo Code. A segunda passada abasteceu os complementos e as obsoletas. A sessão também registrou a lista do RESCALDO a partir de censo e acrescentou os ponteiros de Ausência. `app/docs/GRADE-MESTRA.md:4`, `app/docs/GRADE-MESTRA.md:6`, `app/docs/BACKLOG.md:2545`, `app/docs/RELATO.md:8067`, `app/docs/RELATO.md:1727`
- `placar_grade.py --cabecalho` reescreve o bloco de contagem. `relato.sh:112` chama `--placar` para escrever o PLACAR temporário, depois raspa e publica os dois Markdown no `hasner-relato`. `pos_push.sh` regenera e commita o topo de `TICKETS.md`, a exceção nominal da L-106. `bin/placar_grade.py:198`, `bin/relato.sh:112`, `bin/relato.sh:125`, `bin/relato.sh:138`, `bin/relato.sh:156`, `bin/pos_push.sh:18`, `bin/pos_push.sh:29`, `app/docs/LEIS.md:132`

### 2. Quem lê hoje

| Leitor | O que extrai |
|---|---|
| `placar_grade.py --placar` | Lê as obras e os complementos de 10 colunas. Produz contagem por balde e estado, LEDs e percentuais da grade, dependências/travas, recusas, cobertura de `resolve` e ranking de `fecha BO` com portão. A métrica ESTRUTURA sem obra vem do quadro de GRADE-RESOLVE. A regra da vaga vazia consulta o ranking pelo portão livre. `bin/placar_grade.py:69`, `bin/placar_grade.py:135`, `bin/placar_grade.py:244`, `bin/placar_grade.py:256`, `bin/placar_grade.py:267`, `app/docs/GRADE-MESTRA.md:8` |
| `--cabecalho` e `--conferir` | Ambos usam o mesmo leitor. O primeiro deriva obras e faltantes por balde, estados, recusas, `fecha BO` e `resolve` preenchido. O segundo compara o bloco marcado com a derivação e retorna 1 por recusa ou divergência. `bin/placar_grade.py:173`, `bin/placar_grade.py:198`, `bin/placar_grade.py:215` |
| `relato.sh` e `raspar_publico.py` | O primeiro aciona a leitura do placar. O segundo lê e raspa o texto integral da apresentação para publicação. `bin/relato.sh:112`, `bin/relato.sh:125`, `bin/relato.sh:138`, `bin/raspar_publico.py:23` |
| Inventário e censos | O v0 extraiu estado, rito, dependências e tamanho da ESPINHA-E para o retrato MD/JSON. O censo X2 leu as nascentes da Grade. Para o gerador em voo, o contrato registrado combina etiquetas, última suíte e DIFF DP, e o anexo demonstra recusas da Grade exercitadas por `--check` e em cenário de deploy novo. A chamada exata e todos os campos consumidos pelo gerador em voo [nao verificado]. `app/docs/RELATO.md:19013`, `app/docs/RELATO.md:19021`, `app/docs/RELATO.md:16799`, `app/docs/BACKLOG.md:2313`, `bin/tests/test_inventario_gerador.sh:807` (anexo c11) |
| `hook_stop_fila1.py` e handoff | A fila vem do `BACKLOG.md`, pelo marcador da ordem viva e pelo estado das obras. O Stop também consulta o `PAREI` do RELATO. O handoff usa o leitor do hook, o RELATO, PROMPTS e o R6 de `app/core/placar_estrutural.py`. Os hooks de compactação geram e exibem o handoff. `bin/hook_stop_fila1.py:31`, `bin/hook_stop_fila1.py:368`, `bin/hook_stop_fila1.py:521`, `bin/hook_stop_fila1.py:1651`, `bin/handoff_sessao.sh:58`, `bin/handoff_sessao.sh:101`, `bin/handoff_sessao.sh:161`, `bin/handoff_sessao.sh:214`, `.claude/settings.json:14`, `.claude/settings.json:34` |
| Selos | `test_placar_grade.sh` prova leitura, recusas, mutante de linha apagada, campos de BO, cabeçalho vivo e publicação. O selo `GRADE-RECUSA-LINHA-SEM-DESTRAVA` está registrado para a lista do RESCALDO, com `DESTRAVA` e `MATERIAL` como alvos. O selo do inventário em voo aparece no anexo. `bin/tests/test_placar_grade.sh:2`, `bin/tests/test_placar_grade.sh:207`, `app/docs/BACKLOG.md:3235`, `app/docs/RELATO.md:8077`, `bin/tests/test_inventario_gerador.sh:1224` (anexo c11) |

### 3. Colunas e auxiliares

- **Oito colunas de dado** `id`, `balde`, `entrega`, `resolve`, `depende de`, `grade`, `estado`, `fonte`. **Dez** nas três primeiras tabelas, com `fecha BO` e `portao`. `fecha BO` distingue coluna ausente, `?` e `N (fonte)`, inclusive zero medido. Portão com `lei`, `arquivo congelado` ou `colisao com` exige identificação. A leitura atual de estado é por prefixo nas tabelas de oito e por valor inteiro ou seguido de espaço nas de dez. `app/docs/GRADE-MESTRA.md:8`, `bin/placar_grade.py:38`, `bin/placar_grade.py:54`, `bin/placar_grade.py:96`
- **Auxiliares de obra** usam a mesma base, com `complemento` ou `obsoleta` no lugar de `id`. A obra-mãe está no título do grupo. Medidas na cópia, há 487 complementos de oito colunas, 67 de dez e 141 obsoletas de oito. Os complementos de dez entram nos totais e no ranking de `fecha BO`. As 469 obras são as linhas das sete tabelas `id`. `app/docs/GRADE-MESTRA.md:579`, `app/docs/GRADE-MESTRA.md:733`, `app/docs/GRADE-MESTRA.md:889`, `app/docs/GRADE-MESTRA.md:1611`, `bin/placar_grade.py:69`, `bin/placar_grade.py:267`
- **Esquema proposto**, com a ordem das linhas preservada no array: `tipo`, `id`, `obra_mae`, `balde`, `balde_nota`, `entrega`, `resolve`, `depende_de`, `grade`, `estado`, `estado_nota`, `fonte`, `fecha_bo`, `fecha_bo_fonte`, `portao`. `tipo` vale `obra`, `complemento` ou `obsoleta`. Guardar o texto histórico em `estado_nota` quando o estado auxiliar estiver fora dos seis canônicos. Manter `null`, `?` e zero distintos em `fecha_bo`, a fonte da medição em campo próprio e o texto completo do portão. Cabeçalhos, separadores, rótulos de contagem, LEDs, percentuais e `[+N compl.]` são apresentação derivável dos registros. `app/docs/GRADE-MESTRA.md:6`, `app/docs/GRADE-MESTRA.md:12`, `app/docs/GRADE-MESTRA.md:541`, `app/docs/GRADE-MESTRA.md:1613`, `bin/placar_grade.py:54`, `bin/placar_grade.py:118`, `bin/placar_grade.py:161`
- **Outras seções** cabem em metadados e listas próprias no mesmo JSON. Preservar a perspectiva de 17/11 e o rodapé como registro histórico. Ausência guarda `fatia`, `papel`, `onde esta`, `fonte`. RESCALDO guarda `obra`, `estado`, `destrava`, `dono`, `material`, `proxima acao`, `itens do quadro`. Referenciar IDs onde o vínculo estiver comprovado e conservar o texto dos demais ponteiros. O quadro do RESCALDO contém 53 linhas na cópia, embora seu texto histórico declare 51. `app/docs/GRADE-MESTRA.md:127`, `app/docs/GRADE-MESTRA.md:551`, `app/docs/GRADE-MESTRA.md:565`, `app/docs/GRADE-MESTRA.md:1755`, `app/docs/GRADE-MESTRA.md:1803`, `app/docs/GRADE-MESTRA.md:1807`, `app/docs/GRADE-MESTRA.md:1860`

### 4. Onde fica a fonte e quem escreve

- **Proposta** `app/docs/GRADE-MESTRA.json`, versionado ao lado da apresentação, com um objeto por linha no array de registros e leitura por `json.load`. O precedente é `CORTES.json` → `gerar_cortes.py` → `CORTES.md`. A sessão/Code, que hoje mantém as linhas da Grade, assume como escritora única dos dados no mesmo rito de marco. `placar_grade.py` assume a geração integral do Markdown pela via existente de `--cabecalho` e continua gerando o placar. `relato.sh` usa os dados para pedir o placar e publica as apresentações pela raspagem existente. `--conferir` pode comparar o arquivo gerado com a saída esperada sem interpretar suas tabelas. `app/docs/GRADE-MESTRA.md:5`, `bin/fabricante_alvo.py:207`, `bin/gerar_cortes.py:23`, `bin/gerar_cortes.py:31`, `bin/gerar_cortes.py:97`, `bin/placar_grade.py:198`, `bin/relato.sh:112`, `app/docs/PROMPTS.md:3495`

### 5. Contagem de controle

Matriz recalculada com `placar_grade.ler` na cópia. `--conferir` retornou 0, com 469 lidas, zero recusas e cabeçalho igual ao derivado. A seção 2 do laudo `ver_c11`, o hash Git da cópia e o selo completo nesta leitura [nao verificado]. O selo completo cria arquivos temporários. `bin/placar_grade.py:69`, `bin/placar_grade.py:215`, `app/docs/GRADE-MESTRA.md:13`, `app/docs/GRADE-MESTRA.md:24`, `bin/tests/test_placar_grade.sh:24`, `app/docs/RELATO.md:19002`

| Balde | EM VOO | BRIEF PRONTO | REGISTRADA | INTERROMPIDA | PARADA | NO AR hoje | Total | Fonte |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| ESPINHA-E | 0 | 0 | 42 | 0 | 14 | 21 | 77 | `app/docs/GRADE-MESTRA.md:35` |
| 20/20 | 1 | 0 | 4 | 0 | 0 | 1 | 6 | `app/docs/GRADE-MESTRA.md:117` |
| LATERAL-ESTRUTURA | 3 | 0 | 133 | 3 | 19 | 0 | 158 | `app/docs/GRADE-MESTRA.md:138` |
| INSTRUMENTO | 0 | 0 | 162 | 3 | 14 | 1 | 180 | `app/docs/GRADE-MESTRA.md:301` |
| UI | 0 | 0 | 33 | 0 | 9 | 0 | 42 | `app/docs/GRADE-MESTRA.md:486` |
| CEREJA | 0 | 0 | 1 | 0 | 0 | 0 | 1 | `app/docs/GRADE-MESTRA.md:533` |
| `?` | 0 | 0 | 5 | 0 | 0 | 0 | 5 | `app/docs/GRADE-MESTRA.md:539` |
| **Total** | **4** | **0** | **380** | **6** | **56** | **23** | **469** | `app/docs/GRADE-MESTRA.md:22`, `app/docs/GRADE-MESTRA.md:24` |

Para o antes = depois, conferir também igualdade por ID e campo, contagem de auxiliares e os indicadores atuais de BO e `resolve`. O «depois» [nao verificado]. `app/docs/GRADE-MESTRA.md:26`, `app/docs/GRADE-MESTRA.md:28`, `app/docs/PROMPTS.md:3495`

### 6. Destino da INVENTARIO-GERADOR c11

- Pelo bloqueio de tabela informado no pedido, **incorporar a integração do inventário a esta obra e superar a parte da c11 que reconhece tabelas Markdown**. Preservar a regeneração após pouso, a retenção da saída diante de fonte inválida e as provas correspondentes, exercitando-as sobre o leitor de dados. O anexo c11 altera a heurística de largura e cabeçalho colado e acrescenta três testes. A cópia local tem outra numeração, com a divisão de colunas em `:50` e a leitura de `sem obra` em `:143`. O RELATO registra o commit `a694289ac` e o despacho do verificador, cujo laudo detalhado está [nao verificado]. Se o veredito foi de aprovação, o aval manda pousar o inventário primeiro e registrar a fonte em dados como fatia pós-pouso. `app/docs/BACKLOG.md:2313`, `app/docs/PROMPTS.md:3495`, `app/docs/RELATO.md:18948`, `app/docs/RELATO.md:19002`, `bin/placar_grade.py:50`, `bin/placar_grade.py:143`, `bin/placar_grade.py:140` (anexo c11), `bin/tests/test_inventario_gerador.sh:807` (anexo c11)

### 7. Leis e cortes

- **L-001/L-002/L-003/L-007/L-123** fundamentam a cura na fonte, a autoridade compartilhada, a contagem pelo leitor real, o escritor único e o padrão `projecao reconstruivel`. **L-004** dá força à condição literal do aval. `app/docs/LEIS.md:59`, `app/docs/LEIS.md:60`, `app/docs/LEIS.md:61`, `app/docs/LEIS.md:62`, `app/docs/LEIS.md:65`, `app/docs/LEIS.md:144`, `app/docs/PLANO-PADROES.md:56`, `app/docs/CORTES.md:461`
- **L-105/L-106/L-108/L-116** regem pouso próprio do instrumento, dados e docs no commit do marco, handoff depois do marco e prova medida no RELATO. O corte **DOCS-NO-MARCO** nomeia a exceção de `pos_push`. A lista fechada da classe B inclui `app/docs/*.md`, e o JSON proposto cai na classe A pela regra atual de caminho. `app/docs/LEIS.md:131`, `app/docs/LEIS.md:132`, `app/docs/LEIS.md:134`, `app/docs/LEIS.md:152`, `app/docs/CORTES.md:388`, `app/docs/CORTES.md:389`, `app/docs/CORTES.json:499`, `app/docs/CORTES.md:518`, `bin/selo_proporcao.py:110`
- **GRADE-MESTRA**, **PLACAR-DA-GRADE**, **[nome]-ANDAM-JUNTO**, **GRADE-RESOLVE** com **L-099**, e **RESCALDO-CORTE-1511** fixam, respectivamente, unidade obra, projeções, `fecha BO` e portão, dono ESTRUTURA e lista de paradas. **INVENTARIO-ONLINE** e **GRADE-FONTE-EM-DADOS** fixam regeneração após pouso e os critérios da troca: 469 obras, zero recusas, selo verde, aprovação do verificador e prova no RELATO. `app/docs/PROMPTS.md:2252`, `app/docs/PROMPTS.md:2254`, `app/docs/GRADE-MESTRA.md:8`, `app/docs/PROMPTS.md:2273`, `app/docs/LEIS.md:122`, `app/docs/PROMPTS.md:2371`, `app/docs/PROMPTS.md:3459`, `app/docs/PROMPTS.md:3495`

## 04/12 13:26 · sessao 7efc89e47627 · E4C-F8-FILA-POS-POUSO · construtor · origem=Code

A porta `--aplicar` passou a consultar o juiz existente da `GUARDA_COMPETENCIA` antes do censo, do plano e da reversão. Nos testes em memória, 11/2026 chegou ao censo, 09/2026 exportada foi recusada mesmo com lote vazio, e 09/2026 sem exportação na empresa selecionada chegou ao censo. [backfill_fio_morto_e4b.py:302](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/chamados/management/commands/backfill_fio_morto_e4b.py:302) · [test_e4_backfill_guarda_competencia.py:60](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/chamados/tests/test_e4_backfill_guarda_competencia.py:60) [nao verificado]

**RED-CERTO.** Os três testes novos falharam na base pela recusa de janela e passaram com a cura. Passaram também 74 testes de regressão em memória. [r.md:11](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/docs/E4C-F8-FILA-POS-POUSO/porta_c1/r.md:11) [nao verificado]

- **Mutante da janela corrente.** Restaurou `janela_atual` como critério de recusa. Os três testes falharam pela mensagem `corrente=12/2026`. [r.md:44](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/docs/E4C-F8-FILA-POS-POUSO/porta_c1/r.md:44) [nao verificado]
- **Mutante do predicado copiado.** Consultou diretamente o cadastro da guarda e as exportações. Preservou as saídas, mas os três testes falharam ao verificar que o juiz teve zero chamadas. [r.md:45](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/docs/E4C-F8-FILA-POS-POUSO/porta_c1/r.md:45) [nao verificado]

Ajustei a validação de `MM/AAAA` antes da conversão e retirei os testes que exigiam a janela corrente. O módulo ORM parou na importação de `django.contrib`. O commit ficou pendente pela proibição do despacho. A linha `LEI-AKITA` está no relatório. Apply em banco, DIFF da 11 e certificação pelo Code e pelo opus [nao verificado]. [r.md:9](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/docs/E4C-F8-FILA-POS-POUSO/porta_c1/r.md:9) · [r.md:38](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/docs/E4C-F8-FILA-POS-POUSO/porta_c1/r.md:38) · [r.md:49](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/docs/E4C-F8-FILA-POS-POUSO/porta_c1/r.md:49) [nao verificado]

## 04/12 13:25 · sessao 6f43603aee8b · PUSH-0412 · verificador · origem=Code

RESUMO: verde | proximo: citar as quatro leis no corpo de um commit do range e rodar o portão | onde: bin/tests/test_lei_protege_sitio.sh:200
leis lidas: L-085, L-112, L-113, L-129
L-085 | A jornada pertence ao dia de início, inclusive para domingo, feriado, semana e DSR (`app/docs/LEIS.md:117`). | `96dc3ea35` acrescenta o corte inclusivo `ate` às batidas de `turnos_do_colab` (`commits.txt:10`). | RESPEITA (`app/ponto/turnos.py:1870`, `app/ponto/turnos.py:1928`).
L-112 | O admin declara o início e o dia de plantão, inclusive antes da primeira batida. A data derivada é sugestão (`app/docs/LEIS.md:157`). | `5bfb8cb76` troca a comparação de situação por `esta_desligado(colaborador)` dentro de `julgar_vinculo` (`commits.txt:7`). | RESPEITA (`app/colaboradores/services/vinculo.py:92`, `app/colaboradores/services/desligamento.py:35`).
L-113 | Exportada recalcula pela via comum fora da guarda, com trilha, TXT anterior intacto e DIFF prévio em ato de frota. A Pauta DP acompanha o ato (`app/docs/LEIS.md:155`, `app/docs/LEIS.md:156`). | `97a6e2e66`, incorporado em `315a4a194`, acrescenta `calcular_devido` em `recalcular_fechamento_mes` (`commits.txt:1`, `commits.txt:2`). | RESPEITA (`app/ponto/services/fechamento.py:613`, `app/ponto/services/fechamento.py:659`).
L-129 | O colab-dia pertence ao colaborador enquanto ele deve resposta, mesmo com validação disponível ao admin. A Folha lê o fio único da tarefa (`app/docs/LEIS.md:149`). | `34bdaf567`, na mudança recomposta em `94acd67ca`, amplia quando `porta_da_tarefa` publica `dia_do_turno` (`commits.txt:3`, `commits.txt:5`). | RESPEITA (`app/chamados/services/tarefa_do_dia.py:886`, `app/folha/fora_da_folha.py:83`).

L-085 — “hora depois da meia-noite herda o dia em que o plantao COMECOU” (`app/docs/LEIS.md:117`). O diff acrescenta `timestamp__lte=ate`, usa o mesmo recorte no `Max('timestamp')` e aplica o teto à reapresentada. O pareador ainda atribui o dia por `_data_do_turno` e a janela seleciona por `t.data_turno` (`app/ponto/turnos.py:1871`, `app/ponto/turnos.py:1907`, `app/ponto/turnos.py:1923`, `app/ponto/turnos.py:318`, `app/ponto/turnos.py:2008`).
L-112 — “inclusive antes da primeira batida” (`app/docs/LEIS.md:157`). O diff troca `colaborador.situacao == 'desligado'` por `esta_desligado(colaborador)`, que verifica o mesmo estado. `data_inicio` e `data_ancora` continuam vindo do POST (`app/colaboradores/services/vinculo.py:55`, `app/colaboradores/services/vinculo.py:92`, `app/colaboradores/services/desligamento.py:34`).
L-113 — “A L-113 VENCE FORA DA GUARDA” (`app/docs/LEIS.md:156`). O diff acrescenta `and not calcular_devido` ao `elif not grava`. A opção calcula o devido em memória na guardada. Escrita e lavratura de `DiaPago` seguem pelo predicado `grava`, com a guarda e a trilha nesse caminho (`app/ponto/services/fechamento.py:613`, `app/ponto/services/fechamento.py:625`, `app/ponto/services/fechamento.py:640`, `app/ponto/services/fechamento.py:659`, `app/ponto/services/fechamento.py:1292`).
L-129 — “dia em que o colab deve resposta a uma pergunta e do colab” (`app/docs/LEIS.md:149`). O novo `or any(... 'resolver_dia' ...)` só acrescenta `dia_do_turno`. A tarefa dá precedência a `colab`, publica `porta_app` e retorna essa porta antes da ação direta do DP. A Folha lê o `fio` publicado (`app/chamados/services/tarefa_do_dia.py:833`, `app/chamados/services/tarefa_do_dia.py:842`, `app/chamados/services/tarefa_do_dia.py:777`, `app/chamados/services/tarefa_do_dia.py:888`, `app/folha/fora_da_folha.py:91`).
Atribuições baseadas nos anexos. Patch individual dos commits e efeitos em produção [nao verificado]. [nao verificado]

## 04/12 13:22 · sessao 43bd42abb9b3 · INVENTARIO-GERADOR · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: corrigir o reconhecimento de tabelas e selar os contraexemplos de transição | onde: bin/placar_grade.py:52, bin/placar_grade.py:143

**1. Os dois casos do ver_c10 fecharam com selos que mordem.** Reproduzi as três asserções novas em memória, com entrada e saída de arquivos simuladas. Todas falharam na c10 reconstruída pelo delta e passaram na c11. [app/docs/INVENTARIO-GERADOR/r.md:5] [bin/tests/test_inventario_gerador.sh:810] [bin/tests/test_inventario_gerador.sh:827] [bin/tests/test_inventario_gerador.sh:840]

- **Recusa indevida de auxiliar.** A c10 recusou `R1` e o inventário retornou `75`. Na c11, as variantes de 8 e 10 colunas deram 3 obras, 0 recusas e `--check` com `rc 0`, preservando bytes e mtimes nas saídas simuladas. Repor a inspeção de todo dado auxiliar derruba a asserção. [bin/tests/test_inventario_gerador.sh:823] [bin/tests/test_inventario_gerador.sh:824]
- **Perda na transição.** A c10 devolveu 0 obras e 0 recusas no primeiro caso. A c11, após `obsoleta` de 8 ou 10 colunas ou `complemento` de 8, diagnosticou `L6 O2: obra sem cabeçalho`. O inventário retornou `75` e preservou a rodada simulada. Repor o `continue` para auxiliares de esquema conhecido derruba a asserção. [bin/tests/test_inventario_gerador.sh:831] [bin/tests/test_inventario_gerador.sh:836] [bin/tests/test_inventario_gerador.sh:144]

**2. Grade real da cópia.** Rodei `ler` sobre `app/docs/GRADE-MESTRA.md`, a fonte que esse parser lê em `app/docs`. A c10 reconstruída bateu com o blob-base do relato. As duas versões devolveram os mesmos registros, na mesma ordem, com **469 obras, 0 recusas e 67 complementos**. A c11 também saiu `rc 0` em `--conferir`. [app/docs/INVENTARIO-GERADOR/r.md:5] [bin/placar_grade.py:4] [bin/placar_grade.py:83] [bin/placar_grade.py:284]

| Balde | EM VOO | BRIEF PRONTO | REGISTRADA | INTERROMPIDA | PARADA | NO AR hoje | Obras | Recusas | Fonte |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| ESPINHA-E | 0 | 0 | 42 | 0 | 14 | 21 | 77 | 0 | `app/docs/GRADE-MESTRA.md:35` |
| 20/20 | 1 | 0 | 4 | 0 | 0 | 1 | 6 | 0 | `app/docs/GRADE-MESTRA.md:117` |
| LATERAL-ESTRUTURA | 3 | 0 | 133 | 3 | 19 | 0 | 158 | 0 | `app/docs/GRADE-MESTRA.md:138` |
| INSTRUMENTO | 0 | 0 | 162 | 3 | 14 | 1 | 180 | 0 | `app/docs/GRADE-MESTRA.md:301` |
| UI | 0 | 0 | 33 | 0 | 9 | 0 | 42 | 0 | `app/docs/GRADE-MESTRA.md:486` |
| CEREJA | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | `app/docs/GRADE-MESTRA.md:533` |
| ? | 0 | 0 | 5 | 0 | 0 | 0 | 5 | 0 | `app/docs/GRADE-MESTRA.md:539` |
| **Total** | **4** | **0** | **380** | **6** | **56** | **23** | **469** | **0** | `app/docs/GRADE-MESTRA.md:22`, `app/docs/GRADE-MESTRA.md:24` |

**3. A classe segue aberta. Dois bloqueios reproduzidos.**

- **Tabela legítima some pela forma.** Retirei em memória apenas o `|` inicial de cada linha da primeira tabela real, da linha 35 à 113. O renderizador Markdown continuou reconhecendo uma tabela. O parser passou de 469 para **392 obras, 0 recusas e 67 complementos**. Em outra sonda, anexei à grade intacta uma tabela de uma obra com ID novo e sem barras iniciais. A obra sumiu e `--conferir` retornou `0`. A regex exclui essas linhas antes de examinar o cabeçalho. [app/docs/GRADE-MESTRA.md:35] [app/docs/GRADE-MESTRA.md:113] [bin/placar_grade.py:52] [bin/placar_grade.py:108] [bin/placar_grade.py:284] [nao verificado]
- **O corpo da auxiliar pode gerar recusa falsa ou esconder uma obra inválida.** Usei uma `obsoleta` de 8 colunas com separador, pus o cabeçalho canônico como primeira linha de dados, sem separador depois dele, e pus `ARQUIVADA` com grade `+........` e estado `REGISTRADA` na linha 4. O Markdown reconheceu uma única tabela auxiliar. A c10 deu 0 recusas. A c11 recusou `ARQUIVADA` como `obra sem cabeçalho` e, ao anexar o trecho à grade real em memória, o inventário passou de `rc 0` a `75`. Na direção inversa, deixei o cabeçalho canônico colado com seu separador e pus `O2` com grade `inválida` e estado `DESCONHECIDO`. A c11 devolveu **0 obras e 0 recusas** no trecho. A mesma classificação por campos permite os dois erros. [bin/tests/test_inventario_gerador.sh:831] [bin/placar_grade.py:88] [bin/placar_grade.py:143] [bin/gerar_inventario.py:336] [nao verificado]

**4. Os três mutantes declarados morreram por `AssertionError`.**

| Mutante reexecutado | Asserção que falhou |
|---|---|
| Inspecionar toda linha auxiliar | Recusas indevidas de `R1` e `ARQUIVADA`. [app/docs/INVENTARIO-GERADOR/r.md:17] [bin/tests/test_inventario_gerador.sh:823] [bin/tests/test_inventario_gerador.sh:836] |
| Pular auxiliares de esquema conhecido | `O2` sumiu, com 0 obras e 0 recusas. [app/docs/INVENTARIO-GERADOR/r.md:18] [bin/tests/test_inventario_gerador.sh:836] |
| Trocar `and` por `or` na largura declarada | `SO-GRADE` e `SO-ESTADO` entraram indevidamente nas recusas, junto com `O2`. [app/docs/INVENTARIO-GERADOR/r.md:19] [bin/tests/test_inventario_gerador.sh:849] |

**5. Demais leitores.** Na grade real, `--placar` e `--cabecalho` produziram bytes iguais entre c10 e c11, com relógio fixo e escrita em memória. `--conferir` deu `0` em ambas. O inventário leu os mesmos 77 registros atuais de ESPINHA-E. `relato.sh` chama o PLACAR e o inventário. Diante de uma recusa, o PLACAR lista o diagnóstico e o inventário retorna `75`, acionando a retenção dessa rodada no RELATO. Foto oficial de 17/11, publicação integral, logs externos e efeito em produção [nao verificado]. [bin/placar_grade.py:267] [bin/placar_grade.py:284] [bin/placar_grade.py:343] [bin/gerar_inventario.py:336] [bin/gerar_inventario.py:443] [bin/relato.sh:112] [bin/relato.sh:117] [bin/relato.sh:160]

**6. Delta.** Zero `try/except` novos nos dois arquivos. Nenhuma ocorrência adicionada de `fallback`, `por enquanto`, `acerta o caso comum` ou `trocar arriscaria quebrar`. Os dois `try/except` do parser já estavam na c10. Vínculo dos blobs ao commit HEAD e ao pai informado [nao verificado]. [CLAUDE.md:11] [bin/placar_grade.py:208] [bin/placar_grade.py:306] [bin/tests/test_inventario_gerador.sh:810] [nao verificado]

_10301 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
