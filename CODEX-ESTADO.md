# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 17:23** · publicado em **12/12/2026 17:23** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 17:23 · sessao 9696f73f328c · LIMPEZA-3-DISCO-1212-1318 · leitura · origem=Code

RESUMO: achado | proximo: vetar o apply c6 e pedir aval para ato unico | onde: CLAUDE.md:203

O LAÇO disparou. Os dois laudos começam com **8 bloqueios no mesmo arquivo**, `bin/retencao_disco.py`. Minha decisão é **redesenhar a primeira baixa como ato único**, condicionado à palavra do Ronald. Se ele mantiver o aval como está, a opção dentro do literal é **podar o produtor**. O seco trouxe **77 candidatas, 6.141.337.600 bytes alocados (5,72 GiB), em 42 s**, acima dos pisos de 10 cópias e 1,00 GiB. Os dois `df` do seco ficaram em 74%. Publicação, apply, espaço efetivamente liberado e estado atual do host ficam [nao verificado]. (`x_verif_c4.md:1`, `x_verif_c6.md:1`, `CLAUDE.md:203–211`, `x_aval_1318.txt:1`, `x_contrato_c4b.md:19`, `x_seco_c6.txt:1–87`)

## Os oito bloqueios da c6

| Nº | Decisão pelo aval e pelo contrato |
|---|---|
| **1. Vínculo e reabertura** | **Veto por autorização, com perda possível fora do rescaldo.** O aval diz “Nunca: [...] obra em ORDEM VIVA”, e o contrato pede “vínculo inequívoco e estado vigente”. O fallback por prefixo pode atribuir `wt-alvo-urgente_123456` a `ALVO` fechada. Um pouso antigo também pode vencer uma reabertura registrada como `ABERTA`. Para uma cópia limpa, a ref salva a árvore do SHA, mesmo se a baixa for indevida. Checkout, índice e reflog próprio ficam fora dessa recuperação. (`x_verif_c6.md:7`, `x_aval_1318.txt:1`, `x_contrato_c4b.md:7,11,15`, `bin/disjuntor.py:3213–3226`, `bin/retencao_disco.py:553–580,895–901`) |
| **2. Uso vivo com evidência incompleta** | **Pode apagar trabalho sem volta.** “Nunca: copia ou sessao com processo vivo” é literal. `PermissionError` em `cwd`, `fd` ou `maps` vira ausência de sinal. A análise das montagens também deixa passar o bind ancestral e o alvo em outro dispositivo num namespace privado. Um operador com sessões conhecidas pode delimitar e conferir esses acessos na hora. A ausência de acesso por root, contêiner ou outra sessão para qualquer item do seco fica [nao verificado]. A ref salva o commit, sem salvar arquivo novo ou trabalho em curso. (`x_verif_c6.md:9`, `x_aval_1318.txt:1`, `x_contrato_c4b.md:15`, `bin/retencao_disco.py:625–747`) |
| **3. Exclusão até a baixa** | **Pode apagar trabalho sem volta; o contrato exige a exclusão, e o meio é técnico.** O `flock` já exclui o Codex admitido. Os `.lock` da c6 barram as escritas Git cobertas, e `worktree remove` sem `--force` já recusa a worktree registrada como travada ou com alterações que o Git considera impeditivas. Ainda ficam a abertura fora do protocolo, o ignorado criado tarde, a troca da ordem e o checkout concorrente da branch. `update-ref` com SHA esperado protege a ponta, mas o último `worktree list` é uma fotografia. Uma janela operacional que impeça novas entradas e mutações resolve o caso de um operador, desde que seja efetiva para os escritores identificados. (`x_verif_c6.md:11`, `x_contrato_c4b.md:15`, `bin/codex_admissao.py:265–268,294–306`, `bin/retencao_disco.py:808–853,963–975`, `bin/tests/test_retencao_copias.sh:325–348`) |
| **4. Retomada da branch** | **Em geral recuperável pela ref; perda possível do reflog.** O TSV comprova a baixa da cópia e pode autorizar indefinidamente a exclusão de uma branch recriada no mesmo SHA. Recriar o nome a partir da ref devolve a ponta, sem devolver o reflog da branch recriada. Se o TSV falhar, a cópia pode já ter saído, a tentativa de branch ainda roda no `finally` e a reavaliação de `codex_ws` pode ficar para depois. O contrato exige baixa e trilha por item. Replay automático de lote velho é uma escolha da c6. (`x_verif_c6.md:13`, `x_contrato_c4b.md:7,15–16,18`, `bin/retencao_disco.py:856–869,982–1006,1055–1066`) |
| **5. Lote e entrega** | **Falha real de entrega, recuperável para o SHA salvo.** O aval pede “dry-run com lista e tamanho por item no RELATO, apply, df antes x depois”; o contrato diz “apply explícito do lote listado”. Aceitar arquivo local bem formado permite aplicar lote jamais publicado. O tamanho recalculado pode divergir. A entrada normal do seco também pode escrever bytecode, contrariando o seco sem escrita. Conferir o bloco publicado e o mesmo lote basta para o contrato. Digest, recibo privado e igualdade com remoto foram cortados. (`x_verif_c6.md:15`, `x_aval_1318.txt:1`, `x_contrato_c4b.md:16–18`, `bin/retencao_disco.py:750–781,1031–1062,1198–1228`) |
| **6. Teto** | **Limite contratado; garantia absoluta de ponta a ponta excede o texto.** Os 120/300 s foram mantidos no contrato. O relógio separado do plano e operações fora do saldo deixam margem concreta para uma passada maior. Cobrar um prazo comum para o trabalho controlável cabe no contrato. Cobrar que toda operação de filesystem já iniciada seja interrompível vai além. Timeout durante `remove` ainda pode deixar baixa parcial; a ref protege o SHA e a conferência de caminho e registro evita contar uma baixa incompleta. (`x_verif_c6.md:17`, `x_contrato_c4b.md:17–18`, `bin/retencao_disco.py:506–538,824–834,1049–1058,1198–1224`) |
| **7. Carimbo** | **Regressão operacional recuperável.** Um apply manual que só grava `df` pode renovar o carimbo de **uma hora** e adiar os produtores antigos. O contrato tirou a entrada `wt` do timer, e o aval manda reavaliar `codex_ws` “pela regra que ja existe”. O efeito demonstrado por leitura é atraso possível, sem baixa adicional. (`x_verif_c6.md:19`, `x_contrato_c4b.md:17`, `x_aval_1318.txt:1`, `bin/retencao_disco.py:78,1055–1065,1126–1157,1191–1197`, `bin/relato.sh:48–50`) |
| **8. Selo e orçamento** | **Quebra do contrato de prova e do orçamento proposto; sem perda direta.** Há **8 `NAO_APLICA`** nos mutantes de uso e **4 `c6-D*` com `rc=1`** sem identificação da regra ou asserção. O caso `mapeada` passa o caminho absoluto, de modo que retirar só a inserção do inode de `maps` pode deixar o selo verde. A c6 excede os tetos propostos em **196 linhas de produtor e 113 de selo**. Cobrar um mutante que morda por guarda mantida está escrito. Cobrar selos de mecanismos retirados do desenho excede esse contrato. (`x_verif_c6.md:21`, `x_red_c6.txt:18–26,58–61`, `x_contrato_c4b.md:17–18`, `bin/retencao_disco.py:705–719,1233`, `bin/tests/test_retencao_copias.sh:236–239,489`) |

## Comparação e autorização

| Opção | Linhas e entrega | Risco restante e volta atrás |
|---|---|---|
| **(a) Curar a c6** | **1.233 + 489 = 1.722 linhas hoje**, **309 acima** do orçamento proposto. O tamanho da cura fica [nao verificado]. Mesmo fechando os oito pontos, a fatia deixa cópias soltas, sujas com patch, prova das 72 h, sessões e volumes para depois. (`x_verif_c6.md:21`, `x_contrato_c4b.md:17–19`, `x_aval_1318.txt:1`) | O mecanismo permanente teria de sustentar as garantias sobre ordem, uso e identidade a cada execução. Reverter o código desfaz o mecanismo. Para desfazer a baixa, resta reconstruir a partir da ref e de qualquer rescaldo auxiliar efetivamente guardado. (`x_verif_c6.md:9–17`, `x_contrato_c4b.md:7,15`) |
| **(b) Podar o produtor** | **Teto de 1.037 + 376 = 1.413 linhas**, uma redução mínima de **309** sobre a c6 para caber. É orçamento, não medição de patch. Manter a entrada explícita para lote publicado, as guardas, a ref e a reavaliação seletiva de `codex_ws`. Retirar o replay antigo e exigir janela operacional comprovada para a baixa. Entrega a fatia em `bin/retencao_disco.py`; as demais frentes do aval seguem pendentes. (`x_contrato_c4b.md:15–19`, `x_aval_1318.txt:1`, `bin/retencao_disco.py:982–1006,1055–1066`) | Se o operador não puder demonstrar exclusão para um item, ele fica. Branch que sobrar exige nova decisão sobre o estado atual. Reverte-se o código separadamente da baixa, e o checkout volta pela ref. (`x_contrato_c4b.md:7,15–16`, `x_verif_c6.md:11–13`) |
| **(c) Ato único** | **0 linhas permanentes de produtor e 0 de selo**, com até **77 conferências nominais**. Entrega lista no RELATO, baixa do subconjunto aprovado, refs e `df` do ato. Ficam pendentes a implementação em `bin/retencao_disco.py`, as outras famílias do aval e a baixa de `codex_ws` até a regra existente voltar a elegê-la. A quantidade liberável fica [nao verificado]. (`x_seco_c6.txt:4–80`, `x_aval_1318.txt:1`, `bin/retencao_disco.py:202–241,307–330`) | O risco é erro de conferência ou mudança durante o ato. A janela exclusiva, a trilha por item e o veto diante de dúvida são condições da baixa. Sem replay, qualquer nova tentativa parte de nova prova. O checkout volta pela ref, e o nome da branch pode voltar se estiver livre. (`x_contrato_c4b.md:7,15–16`, `x_verif_c6.md:11–15`) |

**MENOS-E-MAIS favorece (c)** pelo custo permanente do mecanismo e pela possibilidade de fazer a exclusão na origem, com quem abre sessões, jobs e checkouts. O trecho sobre cadastro, motor, fechamento e fila de pautas tem esse âmbito próprio. O piso de 10 colaboradores de ENTRADA-DE-OBRA tampouco é o piso de disco. Aqui a obra já existe e tem piso próprio em cópias e GiB. (`x_menos_e_mais.txt:1–11`, `CLAUDE.md:167–172,225–230`, `x_contrato_c4b.md:19`)

**Para (c), falta palavra do Ronald.** A frase que decide é **“Objetivo, em bin/retencao_disco.py (regra por produtor, como ja e)”**. “Quando: JA” dá urgência ao objetivo escrito. A L-004 exige o literal, e PARADA 5 dá autonomia para o encaixe técnico dentro dele. A palavra que falta é autorizar que **a primeira baixa de `wt` seja feita em ato único sobre o lote reconferido, fora do produtor**, com as mesmas proibições e provas. Tocar arquivo que prod usa continua sujeito ao `!` da PARADA 2. (`x_aval_1318.txt:1`, `app/docs/LEIS.md:62`, `CLAUDE.md:181–184,203–218`, `.claude/skills/paradas-e-avais/SKILL.md:37–44`)

## Contrato do ato, após o aval

1. **Fechar o lote e a janela.** Partir exclusivamente das 77 linhas. Coordenar com o operador as sessões, jobs, Codex, Git e serviços que possam usar os caminhos ou mudar a ordem, o registro ou as branches. Segurar a trava de disco e o `flock` por diretório até a baixa correspondente. Conferir a cobertura dos processos fora da admissão Codex, inclusive namespaces de contêiner. Se um acesso plausível ficar ilegível ou puder começar durante a baixa, vetar os itens alcançáveis. (`x_aval_1318.txt:1`, `x_contrato_c4b.md:15–16`, `bin/codex_admissao.py:265–268,294–306`, `bin/retencao_disco.py:1160–1172`)
2. **Provar por item e publicar antes de remover.** Registrar caminho canônico, dispositivo/inode, registro e repositório comum, SHA, branch ou detached, bytes alocados, obra e prova vigente do pouso ou fecho. Para comboio, conferir **todas** as obras. Conferir topo e raias no estado atual. Vetar caminho protegido, raiz, `main`, `wt-vigia-tmux-132928`, registro travado ou `prunable`, worktree aninhada, identidade divergente, montagem e uso por caminho ou inode. Admitir árvore limpa ou só `!!` com `.pyc` regular sob componente `__pycache__`, sem links. Publicar pelo escritor existente o lote final e os vetos. Medir `df` antes do apply. Se o lote elegível ficar abaixo de **10 e 1,00 GiB**, respeitar o piso do contrato e conservar. (`x_contrato_c4b.md:9,15–19`, `app/docs/BACKLOG.md:8–9`, `app/docs/CORTES.md:648`, `bin/retencao_disco.py:582–612,768–781,895–912`, `app/core/esteira_vigia.py:919–921`)
3. **Baixar e provar imediatamente.** Sob exclusão, reconferir obra, uso, identidade, limpeza, SHA e branch. Criar `refs/rescaldo/<data>/<wt>` apontando para o SHA exato, sem sobrescrever ref conflitante, e reler antes de `git worktree remove` **sem `--force`**. Confirmar que sumiram caminho e registro. Só então tratar a branch direta, ainda no SHA salvo e livre de checkout. `branch -d` pode recusar uma ponta não integrada. Para as pontas fora da integração, a baixa exige a mesma exclusão, a conferência do SHA e a proteção dos commits que só o reflog alcança. Se essa prova faltar, conservar a branch. Se falhar remoção, conferência ou trilha, registrar o estado real, conservar a ref e parar antes da próxima baixa. (`x_contrato_c4b.md:7,15–18`, `bin/retencao_disco.py:784–804,824–853,963–989`, `x_verif_c6.md:11–13`)
4. **Colher o resultado.** Publicar por item `saiu`, `ficou` ou baixa parcial, com SHA, ref, estado da branch e motivo. Medir `df` depois e distinguir bytes alocados da lista do espaço efetivamente liberado. Em nova tentativa, reconferir também branches com o mesmo nome e SHA. Para voltar, `git worktree add --detach <caminho> <ref>` recupera a árvore do commit; `git worktree add -b <branch> <caminho> <ref>` recupera também o nome livre. Índice, reflogs e conteúdo fora do commit exigem rescaldo próprio. (`x_aval_1318.txt:1`, `x_contrato_c4b.md:7,16,18`, `x_verif_c6.md:13,37`, `bin/retencao_disco.py:824–834,1126–1132`)
5. **Deixar fora deste ato.** Cópias soltas, sujas ou com ignorados além do cache admitido, a via dos três silêncios por 72 h, sessões, `/tmp/claude-1001` e Docker. Para sessões seguem devidas as quatro conferências de leitores. Para Docker seguem devidas a listagem e a prova de que nenhum contêiner usa o volume, com prod, `sombra_db` e `juliani_db_test` protegidos. Deixar `codex_ws` à regra existente e semear a trilha do ato no RELATO sem renovar o carimbo dos produtores antigos. (`x_aval_1318.txt:1`, `x_contrato_c4b.md:3,17`, `bin/retencao_disco.py:213–241,336–363,1191–1197`, `bin/gerar_codex_estado.py:77–84`, `bin/codex_limite_estado.py:99–105`)

**Itens do seco que ficam retidos pela evidência disponível**

- **`wt-comboio-0412-0350`** contém `INTERVALO-PRE-ASSINALADO-CONTRATO`, presente na raia PRODUTO da cópia. Há prova dos quatro pousos do comboio. O veto da ordem vigente ainda incide. (`x_seco_c6.txt:70`, `app/docs/RELATO.md:3094,3145–3146`, `app/docs/BACKLOG.md:8–9`, `x_aval_1318.txt:1`)
- **`wt-codex-custo-de-coordenacao-obra-pronta-acorda-{084809,130703,161013}`**. Há pouso anterior, reabertura explícita, pouso da fatia `tv1b` e uma volta `tf2` reprovada com pergunta em aberto. O estado apto à baixa das três fica [nao verificado]. (`x_seco_c6.txt:10–12`, `app/docs/BACKLOG.md:2422`, `app/docs/RELATO.md:187,268,2949`)
- **`wt-codex-abono-x-saida-antecipada-{045441,204203,235957}`**, **`wt-codex-classe-d-na-frente-da-e4d-200048`** e **`wt-codex-vermelho-de-base-0612-2210-{050807,060351,130625,144435,155600,183357}`**. Há pousos anteriores ou parciais, com trabalho posterior documentado. O fechamento vigente da volta ou da fatia a que cada cópia pertence fica [nao verificado]. (`x_seco_c6.txt:4–7,64–69`, `app/docs/RELATO.md:2395–2396,3372,4265,4673`, `app/docs/RELATO-ARQUIVO.md:57931–57932`, `app/docs/BACKLOG.md:2482,2864`)
- **`wt-comboio-atomicidade-alarme-0201`** tem vínculo [nao verificado]. Para **`wt-comboio-fuj-f4-fds-101037`**, o SHA identifica as três partes, mas o comboio foi separado. O pouso da FUJ e o pouso posterior da FDS estão documentados. A prova vigente das três partes fica [nao verificado]. Para **`wt-comboio-os6-grade-{182903,185720}`**, há registro de pousos das duas obras. Confirmar a composição de cada checkout e a ordem vigente antes de liberar. (`x_seco_c6.txt:71,73–75`, `app/docs/RELATO-ARQUIVO.md:57211,57220,57293–57294`, `app/docs/BACKLOG.md:2343`, `app/docs/RELATO.md:260,273,383,399–400`)
- **`wt-codex-retrato-pdf-corta-por-que-012113`** tem registro de GREEN da c1, e **`wt-codex-retrato-pdf-corta-por-que-062609`** tem pouso documentado do item 2. Confirmar o fechamento e o vínculo vigente do primeiro antes de baixá-lo. Para as demais candidatas, inclusive as que têm pouso documentado, a prova no host de ordem, identidade, limpeza e uso continua [nao verificado]. (`x_seco_c6.txt:4–80`, `app/docs/RELATO-ARQUIVO.md:57009,57202`, `x_contrato_c4b.md:15`)

## Pergunta de lei

**Para a LIMPEZA, nenhuma lei nova é necessária para decidir o LAÇO ou conservar os casos duvidosos.** A pergunta ao Ronald é de **escopo do aval**. Li a L-004 e PARADA 2, que fixam o literal e o `!`; PARADA 3 e 5, que separam lacuna de lei de decisão técnica; L-001, L-002 e L-007, que mandam usar a origem, a autoridade existente e a trilha; L-105 e L-107, que regem pouso de instrumento; L-119, que explica o retorno das interrompidas; e L-117, que reserva lei nova ao corte literal. O corte do vigia veta sua cópia nominalmente. Os avais antigos de rescaldo eram de censo e registro, e o VIGIA-DISCO-V2 dá a regra herdada por produtor. A permissão específica de baixa e seus vetos vêm do aval 1318. (`app/docs/LEIS.md:59–65,131–133,138–140`, `CLAUDE.md:181–224`, `.claude/skills/paradas-e-avais/SKILL.md:37–44`, `app/docs/CORTES.md:648`, `app/docs/PROMPTS.md:2169,2369,3050–3051`, `x_aval_1318.txt:1`)

**Há uma pergunta de lei relacionada já aberta no RELATO**, da ACORDA `tf2`. Ela pergunta se o pouso exclui a obra para sempre da cabeça da OCIOSA ou se vale o instante do encerramento. `TRAVA-VENCIDA-FONTE` escolhe a fonte, sem fixar prazo. `ACORDA-SEM-LACO` manda considerar o depois, mas o próprio registro aponta que o `r.rc` do rito vem depois do commit. `pousos()`, `encerradas()` e `_antes_do_fim()` mostram os dois comportamentos existentes. Para a limpeza, basta conservar quando houver reabertura, estado conflitante ou prova insuficiente. (`app/docs/RELATO.md:187,235,268`, `app/docs/PROMPTS.md:3469,3542`, `bin/rc_sem_colher.py:431–461`, `x_contrato_c4b.md:11,15`)

## 12/12 17:18 · sessao b60e2c5d69f8 · SAIDA-NOTURNA-NO-DIA-CERTO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: unificar a proteção da irmã no fecho automático e provar a contagem dos falsos terminais | onde: app/chamados/services/becos.py:56 · app/chamados/services/vigia_fio.py:822

## 1. Irmã pronta — bloqueia

**O caminho é herdado.** Pelo diff fornecido, a base já carimbava `fato_ocupado` por identidade e já disparava o `post_save`. O callback de outra pergunta e o `fechar_becos_disputa --apply` já chegavam ao mesmo ato de fecho. D2 restringe o carimbo terminal a `is True`. A c31 acrescenta uma proteção na cauda e outra no callback da própria pergunta carimbada. A outra pergunta e o comando continuam passando. A comparação é pelo patch fornecido, com a árvore Git da base [nao verificado]. `app/chamados/models.py:3701–3706,3745–3747,3830–3835,5150–5155` · `app/chamados/signals.py:241–256` · `app/chamados/services/materializacao.py:2304–2310` · `app/chamados/management/commands/fechar_becos_disputa.py:39–58`

**O cron configurado roda `--alarme` às 07h10.** O comando só aplica quando recebe `--apply` sem `--alarme`. O cron efetivamente instalado e quaisquer execuções avulsas em produção ficam [nao verificado]. `app/config/crons.py:663,2102–2103` · `app/chamados/management/commands/fechar_becos_disputa.py:22–30,52–70`

**Menor cura proposta para a c32.** Tirar a exceção do receiver e reaproveitar a condição de preservação em **um único ponto de decisão dos atos de fecho automático**, com a disputa relida sob a trava e o inventário `perguntas_prontas_da_disputa`. No beco, a decisão precisa valer também para o fecho que pode acontecer **dentro** do resolver S128, antes de o ato retornar à última linha do beco. Aplicar a mesma decisão à cauda do lote, da validação e do passivo, e aos fechos automáticos que alcancem a mesma disputa pela cascata. C7 continua decidindo se a disputa pode fechar. O ato automático decide se já pode retirar a irmã do Regularizar. O alarme do beco pode ler essa mesma decisão de execução para contar o que realmente ficou por fechar. `app/chamados/signals.py:247–256` · `app/chamados/services/becos.py:25–35,43–67` · `app/chamados/services/disputa_emissao.py:2292–2315` · `app/chamados/services/materializacao.py:2290–2325,2394–2402,2510–2511` · `app/chamados/services/validacao.py:859–862` · `app/chamados/services/passivo_validado.py:480`

A condição precisa reconhecer o estado **da disputa**, inclusive uma irmã distinta da pergunta recusada quando `False` ou `None` deixou `COLISAO` com via vazia e a validação pôde continuar no lote ou passivo. Nessa saída, a presença de `fato_ocupado` sozinha perde o caso. O Regularizar depende de `fechada_em` nulo, e o S144 pode carimbar sem plantar depois do fecho. **Bloqueia** porque o contrato c28, §4, exige que a irmã siga alcançável e põe a cura no ato que a retirou da fila. É um requisito da obra mesmo com o caminho herdado. `x_laco_c28_contrato.md:1` · `app/docs/LEIS.md:59,62` · `app/chamados/services/materializacao.py:1933–1949,2304–2310` · `app/chamados/juizes.py:1617–1620` · `app/chamados/services/fio.py:161–181` · `app/chamados/signals.py:153–171` · `app/chamados/tests/test_a27_recusa_com_dono.py:357–374,466–498`

## 2. D3 — a medição bloqueia, a recuperação automática vai para fila

**D3 exige reabertura com trilha pela porta existente.** O aval enumera “D3 reabertura da recusada” e, à parte, “contador vigia esperado 0”. O contrato c28, §3, identifica a elegibilidade na Relavra como trabalho separado. Na c31, o POST reencontra a disputa **aberta** sob trava e inclui a respondida `fato_ocupado` fora da tranca quando o próprio marco retorna algo diverso de `True`. O escritor fotografa resposta e validação antes de limpar a projeção. O RED cobre esse caminho sobre um terminal legado sintético. `app/docs/PROMPTS.md:2161` · `app/chamados/juizes.py:1980–1990` · `app/chamados/services/acoes_disputa.py:105–118` · `app/chamados/views.py:1416–1438` · `app/chamados/services/disputa_emissao.py:1696–1699,1730–1750` · `app/chamados/tests/test_a27_recusa_com_dono.py:518–548`

**O zero atual é cego para essa classe.** `vigiar_fio_morto` publica `VFM|MATERIALIZADA_VIVA` a partir de `materializada_viva` → `carimbos_sem_lastro_por_dono`. A contagem parte de disputas abertas e de `q_carimbo_desfazivel`, que exclui `fato_ocupado` por identidade. Ela ainda exige C6 vivo, e C6 encerra a leitura logo que encontra validação. A Relavra usa o mesmo filtro e preserva a validação ao descarimbar. Abrir o filtro sozinho deixa a pergunta validada fora da contagem e sem a reabertura com foto que D3 pede. No contador atual, o esperado zero é do balde `aberta`; o balde `exportada` tem dono DP e segue sem esperado. `app/chamados/management/commands/vigiar_fio_morto.py:196,231–233` · `app/chamados/services/vigia_fio.py:805–835,864–868` · `app/chamados/services/relavra_via.py:171–184,206–207,236–246` · `app/chamados/models.py:3031` · `app/chamados/juizes.py:1613–1620`

- **Bloqueia o aceite da matriz.** A c32 precisa entregar uma leitura pelo Vigia que encontre o terminal já gravado, inclusive validado, pelo carimbo e pela lâmpada do próprio marco. Provar que o contador sobe com o legado e cai após o POST real. Identificar `False` e `None` na evidência, bem como fechadas e trancadas que a porta de supervisão não alcança. O valor real do contador, a recuperação de #51467 e o estado atual de #56641 ficam [nao verificado]. `app/docs/PROMPTS.md:2161` · `app/docs/BACKLOG.md:2581` · `app/docs/LEIS.md:60–62` · `app/chamados/juizes.py:1039–1047,1980–1990`
- **Fila com dono para a intervenção no acervo fora da porta entregue.** Supervisão trata as corrigíveis em disputa aberta. [nome] é o dono da porta administrativa da fechada. DP é o dono das entregues, com `!` para tocar o gravado. Ampliar a Relavra ou automatizar a recuperação é trabalho separado, conforme o contrato c28, §3. `app/chamados/services/acoes_disputa.py:105–118,242–283` · `app/chamados/services/vigia_fio.py:805–818` · `CLAUDE.md:170–173` · `app/docs/PROMPTS.md:2161`

## Brief do construtor c32

**CENSO FECHADO**

leitores:

- **Dia e texto.** `data_do_fato_de`, slot e instante do plantio, leitura do marco e atribuição T1. App e Fio exibem o texto gravado. `app/chamados/services/fio.py:40,75–94` · `app/chamados/juizes.py:372,1039–1080` · `app/chamados/services/materializacao.py:695,777–795` · `app/ponto/juiz_batida.py:109–133` · `app/ponto/turnos.py:3079` · `app/api/views.py:1136–1138` · `app/templates/chamados/partials/modal_fio.html:163`
- **Colisão, recibo e fila.** S148, catálogo `COLISAO`, lâmpada, C6/C7, recibo de aplicação, inventário de prontas e resolução da disputa aberta pelo Fio. `app/ponto/registro_batida.py:213–228` · `app/chamados/catalogo/recusa.py:85,96` · `app/chamados/models.py:2077,3701–3706` · `app/chamados/juizes.py:1613–1620,1657–1664` · `app/chamados/services/materializacao.py:959–985,2394–2402` · `app/chamados/services/fio.py:121–134,161–181`
- **D3 e acervo.** Contagem de corrigíveis no cartão e reconferência sob trava. Filtro compartilhado pela Relavra, fábrica da célula, migração do dia do turno e Vigia. `app/chamados/templatetags/chamados_tags.py:248` · `app/chamados/juizes.py:1980–1990` · `app/chamados/services/acoes_disputa.py:105–118` · `app/chamados/services/relavra_via.py:171–184` · `app/chamados/services/fabrica_da_celula.py:148–156` · `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:483–493` · `app/chamados/services/vigia_fio.py:821–835`

escritores:

- **Emissão e batida.** `_criar_pergunta_se_couber` → `PerguntaDisputa.abrir` → `gravar_dia_do_fato` e inserção. O plantio passa o instante e `data_turno` ao registrador. `app/chamados/services/disputa_emissao.py:841,892–901` · `app/chamados/models.py:3542–3561` · `app/chamados/services/fio.py:1067` · `app/chamados/services/materializacao.py:1700–1710` · `app/ponto/registro_batida.py:171,221–254`
- **Validação e recusa.** Unidade, granular e passivo convergem em `_materializar_uma` → `_carimbar_recusa` → `carimbar` → lavra e `DecisaoPergunta.registrar`. A ocorrência tem escritor e autor próprios. A devolução unitária O261 continua na validação. `app/chamados/services/validacao.py:164,844–862,1194–1206` · `app/chamados/services/passivo_validado.py:568,615–630` · `app/chamados/services/materializacao.py:1904–1950,2114,2281,2507–2511` · `app/chamados/models.py:3775–3789` · `app/chamados/services/nota.py:85–111`
- **Fecho.** Cauda, callback e `--apply` do beco, e S128 escrevem pela porta `DisputaSupervisao.fechar`. Conferir as outras entradas no mesmo estado antes de encerrar o censo da c32: auto-fecho da emissão, fecho por ausência e o avulso `encerrar_perguntas_com_fato`, que pode chegar pela terceira pergunta de uma disputa. Desligamento, decisão do admin e tranca têm portas próprias. `app/chamados/services/materializacao.py:1265–1268,2290–2325` · `app/chamados/services/becos.py:56–67,80–94` · `app/chamados/management/commands/fechar_becos_disputa.py:52–58` · `app/chamados/services/disputa_emissao.py:1323–1333,2310–2315` · `app/chamados/management/commands/encerrar_perguntas_com_fato.py:41–51,81–95` · `app/chamados/models.py:2281–2341` · `app/chamados/services/competencia_trancada.py:221–235`
- **Reabertura.** POST de supervisão → `reabrir_para_correcao` → foto em `DecisaoPergunta.registrar` → `descarimbar_em_lote`. A Relavra tem o ato distinto `desfazer_carimbo_sem_lastro` → `descarimbar`. `app/chamados/urls.py:21` · `app/chamados/views.py:1429–1438` · `app/chamados/services/disputa_emissao.py:1730–1751` · `app/chamados/services/relavra_via.py:236–251`

**DECISÕES E ENTREGAS**

- D1: Emitir a data civil do marco e gravar o dia do turno em `data_evento`. Entregar o RED de 28/10 pela emissão e pelo registrador. A c31 cobre o nominal com papel da lâmpada. Para a ponta sem papel e a origem `batida_sem_par`, conferir o alcance do derivador existente. A rota real de #51467 fica [nao verificado]. `app/docs/BACKLOG.md:2581` · `app/chamados/models.py:3549–3559` · `app/chamados/juizes.py:1062–1080` · `app/chamados/tests/test_a27_recusa_com_dono.py:284–297`
- D2: Manter a recusa S148 na origem, com célula relida, `is True`, autor, motivo, ocorrência e lavra atômicos. Entregar a proteção compartilhada dos fechos automáticos sob trava, com recibo real de fecho. Preservar o `atomic` por item classe A e a devolução O261 onde já existe. `app/docs/PROMPTS.md:2161` · `app/chamados/services/materializacao.py:1904–1950,2304–2325` · `app/chamados/models.py:3701–3709,3775–3789` · `app/chamados/services/validacao.py:844–862,1194–1206`
- D3: Entregar o POST de reabertura com foto e uma medição de leitura pelo Vigia para os `fato_ocupado` materializados cujo próprio marco ficou sem `True`. Reusar o leitor do marco e a elegibilidade da porta para identificar os corrigíveis. Provar o contador sobre o estoque sintético antes e depois do POST. Reportar o zero real como [nao verificado] até haver medição na fonte. `app/docs/PROMPTS.md:2161` · `app/docs/LEIS.md:60–61` · `app/chamados/juizes.py:1039–1047,1980–1990` · `app/chamados/services/vigia_fio.py:805–835` · `app/chamados/tests/test_a27_recusa_com_dono.py:518–548`

**REDs e mutantes exigidos**

| RED | Resposta da regra e mutante que deve falhar |
|---|---|
| `test_RED_emissao_28_10_cobra_29_10_e_planta_S_no_turno_28` | Texto `29/10`, `data_evento=28/10`, `S` às 06:46 de 29/10 no registrador real, `data_turno=28/10` e T1=28/10. Matar texto em D, instante em D e `data_turno` em D+1. `app/chamados/tests/test_a27_recusa_com_dono.py:284–297` |
| `test_RED_s148_col999_e_56641_so_termina_com_true_do_proprio_marco` | Reproduções sintéticas dos casos nominais. `False`, `None` e `1` deixam motivo e ocorrência sem terminal. `True` grava via, autor e lavra no mesmo instante, preserva o espelho e deixa uma ocorrência no reenvio. Matar truthiness, lâmpada alheia ou cacheada, retorno à identidade, perda de motivo/autor/lavra, relógio duplo e ocorrência duplicada. `app/docs/BACKLOG.md:2581` · `app/chamados/tests/test_a27_recusa_com_dono.py:299–335` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:107–191` |
| `test_RED_ocorrencia_da_colisao_identifica_o_autor` e `test_RED_falha_de_lavra_ou_ocorrencia_reverte_o_ato` | No recorte sem banco, conferir `self.ocorrencia.call_args.kwargs['autor_user'] is self.autor`. Na integração, conferir `FollowupChamado.autor_user_id == autor.pk`, além do autor do carimbo. Matar **`autor_user=None`** com usuário persistido, falha de lavra engolida e rollback parcial após gravar lavra ou ocorrência. O sobrevivente foi relatado no `x_verif_c31.md`, §8. A execução do mutante nesta leitura fica [nao verificado]. `app/chamados/services/materializacao.py:1930–1950` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:116–130,193–218` · `app/chamados/tests/test_a27_recusa_com_dono.py:337–355` |
| `test_RED_regularizar_irma_apos_callback_de_outra_pergunta_e_apply_do_beco` | Em cenários independentes, adiar a irmã sob a trava, deixar pai resolvido e C7 liberando, disparar `post_save` real da outra pergunta com callbacks executados e chamar `fechar_becos_disputa --apply` pela CLI Django. Cobrir também a entrada S128 e a recusa sem terminal com irmã pronta onde o D2 a alcança. Antes do POST, disputar aberta e irmã ainda pronta, sem batida. Depois do último POST real `modal_fio` com `regularizar_disputa`, exigir `Batida(pergunta_origem=irma)`, materialização da irmã e **`self.assertIsNotNone(DisputaSupervisao.objects.get(pk=p.disputa_id).fechada_em)`**. Matar guarda só na cauda, só no callback da colisão, só depois de S128 e guarda que continua impedindo fecho depois da última pronta. `app/chamados/tests/test_a27_recusa_com_dono.py:466–498` · `app/chamados/services/becos.py:56–67` · `app/chamados/services/disputa_emissao.py:2310–2315` |
| `test_RED_d3_post_reabre_com_foto_e_vigia_ve_o_legado` | Semear terminal legado **validado**, provar contador positivo e PK presente, fazer o POST anunciado, exigir uma `REABERTURA` com texto, instantes e autor originais, projeção limpa e contador em zero no recorte. Controles com lâmpada `True` e dia trancado. Matar filtro que esconde o legado, dependência de C6 vivo para a medida, abertura de verdadeiro terminal e limpeza sem foto. `app/chamados/tests/test_a27_recusa_com_dono.py:518–548` · `app/chamados/juizes.py:1980–1990` · `app/chamados/services/vigia_fio.py:821–835` |
| REDs de contrato já nomeados no A27 | Colisão diurna no lote/passivo conserva validação sem nova `DEVOLUCAO`. Falha do segundo item classe A desfaz só o segundo. Desligamento fecha a muda. O comando de fato conta só fecho efetivo. Data trocada sob trava dá `DATA_EM_DISPUTA` antes de escrever. Matar devolução genérica, remoção do savepoint por item, veto global, contagem incondicional e memo velho. `app/chamados/tests/test_a27_recusa_com_dono.py:357–464,500–516` |

## Pergunta de lei

**Nenhuma para a c32.** As candidatas lidas resolvem o recorte:

- **L-085 e contrato de turno/marcos** dão a pertença ao dia de início. **L-061 e 4a** dão a autoridade da lâmpada do próprio marco e o papel de leitura do Vigia. `app/docs/LEIS.md:95,117` · `app/core/contratos_estruturais.py:224–231` · `.claude/skills/crons-e-tabuleiro/SKILL.md:11–15`
- **L-001, L-002, L-003 e L-007**, com os contratos de batida e chamado, dão origem da cura, mesma autoridade para leitura e medição, escritor canônico e trilha. **L-070** exige que a prova morda a mudança de regra. `app/docs/LEIS.md:59–65,97` · `app/core/contratos_estruturais.py:91–100,265–275,501–506`
- **L-130, L-051 e o aval D1–D3** resolvem a foto da reabertura, a fronteira da tranca e o alcance da obra. **L-004, MENOS-E-MAIS e PARADA 5** deixam o encaixe do fecho, a trava e a leitura do contador como decisões técnicas dentro desse alcance. `app/docs/LEIS.md:62,92,151` · `app/docs/PROMPTS.md:2161,2167` · `app/docs/CORTES.md:628,638` · `CLAUDE.md:175–200` · `.claude/skills/paradas-e-avais/SKILL.md:40–46`

## 12/12 17:17 · sessao 384858cf110f · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · leitura · origem=Code

RESUMO: bloqueia 5 | proximo: provar a sucessão por ID na sombra e fechar os REDs da c91 | onde: app/chamados/reconciliador.py:1820

## 1. O que falhou e o que adiou

A sombra registrou **48 eventos debitados em cinco colaboradores**, todos sem baixa, de `0→1` tentativa, com `sem vínculo demonstrável com a lavra`. O consumidor produziu o diagnóstico na admissão da unidade e o gravou por ID. Nos cinco grupos, a sonda registrou zero exceções capturadas. (x_sonda_falhas.txt:3, :59, :67, :74, :135, :144; app/chamados/reconciliador.py:1814, :1890)

| Colaborador | Falha de vínculo | Adiamento observado no lote |
|---|---:|---|
| col220 | 23 | Chamado `44048`, `COBRANCA_ORFA_REGENERACAO`. (x_sonda_falhas.txt:4, :5, :29) |
| col727 | 2, IDs `125931` e `125943` | Sem guarda registrada. Os IDs `128474` e `128475` baixaram com zero tentativas. (x_sonda_falhas.txt:60, :63, :65) |
| col902 | 1, ID `127751` | Chamado `44569`, `CSF_COM_CONVERSA_PRESERVADO`. (x_sonda_falhas.txt:68, :69, :71) |
| col1039 | 21 | Chamado `39967`, com `COBRANCA_ORFA_REGENERACAO` e `CSF_COM_CONVERSA_PRESERVADO`. As duas guardas produzem um adiamento do lote. (x_sonda_falhas.txt:75, :76, :98; app/chamados/reconciliador.py:2164, :1871) |
| col1086 | 1, ID `128142` | Chamado `44610`, `CSF_COM_CONVERSA_PRESERVADO`. (x_sonda_falhas.txt:136, :137, :139) |

São registros `EventoCelula` **com célula encontrada e sem a chave `politica_lavra`**, no formato legado para a validação de vínculo. Todos têm `julgada_em > criado_em` e 40 também têm `veredito_em > criado_em`. O código confere primeiro `celula_id`, `colaborador_id` e `data`, depois verifica a presença da política e de `despacho_suspenso`. Para o legado que passa essas checagens, qualquer um dos cinco carimbos da célula posterior a `evento.criado_em` basta para devolver `(False, False)`. A sonda mostrou esse retorno e os carimbos, mas a igualdade das datas, o JSON integral, o emissor de cada ID e a existência de sucessora ficaram [nao verificado]. (x_sonda_falhas.txt:6, :28, :61, :70, :77, :97, :138; app/escala/models.py:1872; app/chamados/reconciliador.py:1912, :1928)

Os quatro adiamentos observados vieram do juiz de CSF nos **dias dos eventos admitidos**. A guarda de regeneração protege a cobrança cujo fundamento precisa ser rejulgado pelo emissor. A guarda de conversa protege a resposta sem veredito na origem ou no destino. A sonda registrou chamado e dia, então a associação a cada ID sem débito e o eventual teto de pergunta órfã por ID ficam [nao verificado]. (app/chamados/reconciliador.py:2147, :2164, :1470; app/ponto/supra_juiz.py:681, :754; app/escala/services/regeneracao.py:20; x_sonda_falhas.txt:5, :69, :76, :137)

## 2. Legado, c90 e main

- **Estado legado demonstrado na sombra.** Os registros já estavam pendentes antes da chamada da c90. **Falha da candidata demonstrada.** A admissão da cópia converteu o vínculo recusado em débito. Se a sucessão legítima for demonstrada, debitar esse evento é defeito de compatibilidade. O primeiro commit que passou a debitar e a legitimidade individual dos 48 ficam [nao verificado]. (x_sonda_falhas.txt:29, :63, :71, :110, :139; app/chamados/reconciliador.py:1814, :1893)
- **Guardas corretas.** Conversa sem veredito e cobrança órfã de regeneração têm autoridade escrita. O contrato vigente manda o reconciliador consultar o juiz único antes da relavra. A correção do vínculo deve preservar esse adiamento. (app/docs/PROMPTS.md:3549, :3559; app/ponto/supra_juiz.py:681; app/escala/services/regeneracao.py:20)
- **Main `da8da484c`.** O laudo fornecido descreve a main passando o lote ao processamento, fazendo o financeiro quando há pedido ainda sem recálculo, e chamando fábrica e ponta pequena se o fluxo chegar lá, inclusive com `adiar=True`. Adiamento sem falha conserva baixa, tentativas e erro. Exceção ou falha reportada debita. O laudo relata **46 de 48 listados ainda sem baixa e 77 pendentes no total, todos com zero tentativas e sem erro**. A cópia não disponibilizou o objeto Git da main para conferência. A correspondência entre as duas listas de 48, a passagem de cada ID pelo cron da main e o retorno dos auxiliares naquele hash ficam [nao verificado]. (x_fila_presa.md:5, :7, :14; app/ponto/tests/folha_c89_sonda.py:440)

## 3. Efeito esperado no pouso [nao verificado]

Se os mesmos IDs chegarem vivos com zero tentativas, repetirem a recusa e cada diagnóstico for gravado, cada um acumula **uma tentativa por chamada que o alcançar**. A mesma chamada exclui IDs já lidos. O cron configurado roda a cada minuto, com seleção padrão de 500 por lote e orçamento de 45 segundos checado entre lotes. Na quinta tentativa, o ID segue sem baixa, sai da seleção viva e entra no contador de mortos. Se a gravação do diagnóstico falhar, o placar pode acusar falha sem subir a tentativa. O calendário real dessas passagens em produção fica [nao verificado]. (app/config/crons.py:394; app/chamados/reconciliador.py:1548, :1585, :1596, :1705, :1765, :1807, :1893; app/chamados/management/commands/consumir_eventos_celula.py:54, :74)

O ID recusado fica fora de `validos`, portanto ele próprio deixa de levar seu dia à fábrica de perguntas e à ponta pequena, e deixa de admitir a célula para os efeitos da unidade. Outro evento válido do mesmo dia pode levá-lo. A etapa financeira de um pedido explícito vem antes, e o despacho mensal derivado de uma lavra depende da origem admitida e da entrega pela porta. Nos quatro lotes com CSF, os demais eventos válidos ainda podem executar fábrica e ponta pequena enquanto a guarda segura a baixa. Quais perguntas, pedidos mensais, rubricas ou TXT mudariam para esses IDs em produção fica [nao verificado]. (app/chamados/reconciliador.py:1723, :1829, :1848, :1856, :1871; app/chamados/services/fabrica_da_celula.py:288; app/ponto/services/ponta_pequena.py:110; app/ponto/portas/celula.py:1219)

**Além dos cinco, zero outros grupos com falha nessa chamada.** Os quatro adiamentos do placar são explicados pelos quatro lotes de CSF acima. Entre os IDs detalhados, há **48 débitos, 29 pendências sem débito e duas baixas**. O placar registrou 500 eventos, 13 em `perguntas` e 42 em `ponta_pequena`. `perguntas` soma a retratação de perguntas absolvidas e o consumidor descarta o retorno da fábrica. O total de perguntas novas, o motivo individual das 29 pendências e o estado de toda a fila após a chamada ficam [nao verificado]. (x_sonda_falhas.txt:3, :29, :63, :71, :98, :139; app/chamados/reconciliador.py:1713, :1761, :1847, :1864, :1871, :2105)

## 4. Cura escolhida

**Reaproveitar a baixa por sucessão na unidade de célula**, imediatamente depois de `_vinculo_da_lavra`, sob as travas já usadas para reler fila e célula. Para um legado sem política, sem suspensão e sem pedido financeiro, exigir a mesma chave `(alias, schema, célula, colaborador, dia)` e prova positiva de que uma relavra posterior desse fato publicou a **foto vigente**, pela identidade canônica. Um carimbo posterior, um PK maior isolado ou um simples despertar são insuficientes como prova. O caminho financeiro também chama `_vinculo_da_lavra`, por isso a compatibilidade cabe na admissão da unidade de célula. (app/chamados/reconciliador.py:1793, :1814, :1832, :1908, :1934, :2001; app/ponto/portas/celula.py:1156, :1176, :1344)

Com sucessão provada, o legado entra apenas em `superados`. Se a sucessora já baixou, a prova permite a baixa; se a sucessora for admitida no mesmo lote, ambos podem baixar quando a unidade ganhar baixa; se há sucessora identificada e ainda falta sua baixa ou admissão, o legado espera com motivo e sem novo débito. Célula ausente, chave divergente, política inválida ou sucessão ambígua mantêm a falha. Os efeitos recebem só `validos`. A entrega mensal preserva a deduplicação por origem e competência, e o financeiro preserva a trava e o carimbo de recálculo. (app/chamados/reconciliador.py:1814, :1832, :1848, :1864, :1871, :1893, :1993, :2087; app/ponto/portas/celula.py:1245)

**Alternativas comparadas.** Aceitar qualquer legado com célula encontrada engoliria a ambiguidade e poderia devolver o ID antigo ao lote de efeitos. Drenar na main pela porta operacional poderia baixar IDs que ainda fossem elegíveis, mas a própria main pode devolvê-los adiados. Para usar o dreno como pré-condição, a sessão operadora teria de executar o consumidor canônico da main antes do pouso e provar a baixa efetiva dos IDs, os débitos e mortos, os pedidos mensais e o comparativo do gravado com reversão e hash da 09. Essa execução e sua prova estão [nao verificado]. A cura restrita na admissão é a escolha pela L-001, pela L-081 e pelo contrato de outbox. (app/ponto/tests/test_folha_online_defasagem.py:229; x_fila_presa.md:7, :14; app/chamados/management/commands/consumir_eventos_celula.py:62; app/scripts/folha_c21_sessao.sh:2; app/ponto/tests/folha_c89_sonda.py:412; app/docs/LEIS.md:59, :108; app/docs/CORTES.md:502)

## 5. Brief do construtor da c91

### CENSO FECHADO

Censo estático da cópia para os três alvos da cura, incluindo as portas, os consumidores e os leitores do estado da fila afetado pela baixa. (app/escala/models.py:1859; bin/disjuntor.py:3081)

| Campo ou estado | Escritores | Leitores |
|---|---|---|
| `EventoCelula` com célula | `emitir_evento_celula`. Entradas diretas: save da lavra e folgas reescritas, pedido por regeneração, nascimento de chamado, signal de chamado, despertar de pergunta, turno fechado, vigia do prazo e semeadura. (app/ponto/portas/celula.py:1194, :1208, :1322, :1345; app/chamados/models.py:1047, :1166, :3901; app/chamados/signals.py:241; app/ponto/nucleo.py:97; app/ponto/services/vigia_de_hora.py:124; app/chamados/reconciliador.py:1647, :1660) | Seleção, trava e admissão da fila. Os dias admitidos alimentam rejunção, CSF, fábrica e HE. A unidade delimita as origens que podem produzir efeitos. (app/chamados/reconciliador.py:1585, :1691, :1798, :1848, :2147, :72; app/chamados/rejuncao.py:130; app/chamados/services/fabrica_da_celula.py:297; app/ponto/services/ponta_pequena.py:116) |
| `pedido_recalculo` e `politica_lavra` | O emissor com célula grava a identidade e as opções. A entrega de relavra cria o pedido sem célula, copia a política e grava trilha. O emissor mensal sem célula cria cadastro e estoque. (app/ponto/portas/celula.py:1189, :1199, :1235, :1249, :1256, :1289) | Publicações da foto e opções de efeito, filtro financeiro e revalidação, vínculo e prova de sucessão, classificação de estoque e selos, autoria e motivo do mensal, destino no DIFF. (app/chamados/reconciliador.py:88, :137, :1724, :1802, :1838, :1916, :1934, :1957, :1973, :1998; app/ponto/portas/celula.py:1236; app/ponto/services/fechamento.py:765, :1608; app/ponto/tests/folha_c89_sonda.py:170) |
| Baixa, tentativa, erro, carimbo financeiro e retenção | O consumidor dá baixa financeira e de célula, grava os diagnósticos, carimba recálculo e remove processados antigos. (app/chamados/reconciliador.py:1752, :1768, :1874, :1893, :2087) | Fila viva, mortos, idade, vigias de órfãs, absolvição e lastro, semeadura, vigia de hora, comandos, foto E4B e sonda/relatório do DIFF. (app/chamados/reconciliador.py:1534, :1585, :1596, :1608, :1623, :1645; app/ponto/services/lastro.py:520; app/ponto/services/vigia_de_hora.py:108; app/chamados/management/commands/consumir_eventos_celula.py:68; app/chamados/management/commands/reconciliar_chamados.py:70, :117; app/chamados/services/foto_e4b.py:280; app/ponto/tests/folha_c89_sonda.py:139, :183; app/ponto/tests/folha_c89_juntar_diff.py:168) |

### DECISOES

1. Alterar a admissão em `chamados/reconciliador.py` e a observação no DIFF. Usar a identidade existente e a baixa da unidade. Zero juiz novo, zero escrita de `politica_lavra` retroativa e zero mudança na porta de célula pelo construtor. Padrão `Transactional Outbox`, com idempotência pela chave do fato. (app/chamados/reconciliador.py:1814, :1832; app/docs/GLOSSARIO.md:17, :30; app/docs/LEIS.md:147; CLAUDE.md:58)
2. Obter na sombra, por ID, a chave, a presença de pedido ou suspensão, o ID da sucessora, sua identidade e sua situação de baixa. A prova precisa distinguir a relavra de um mero despertar posterior. Os dois IDs baixados de col727 são candidatos a conferir, com vínculo sucessor [nao verificado]. (x_sonda_falhas.txt:60; app/chamados/reconciliador.py:1838, :1912; app/ponto/portas/celula.py:1193, :1344)
3. Manter as guardas de negócio, a falha financeira individual e o rollback da unidade. Evidenciar os REDs na base, matar os mutantes, rodar a suíte da cópia e passar pela verificação e pelo opus final. Execução dos testes nesta leitura [nao verificado]. (app/chamados/reconciliador.py:1752, :1871, :1877; CLAUDE.md:22, :164; .claude/skills/cura-e-selos/SKILL.md:38)

| RED proposto | Resposta da regra e mutante que deve morrer |
|---|---|
| `test_RED_legado_espera_baixa_da_sucessora_da_mesma_foto` | Antes da baixa da sucessora identificada: pendente com motivo e zero débito. Após baixa comprovada ou baixa conjunta permitida: legado baixado e efeitos da sucessora uma única vez. Matar baixa antecipada, aceitação por carimbo/PK isolado, exclusão da prova já baixada e inclusão do legado em `validos`. (app/chamados/reconciliador.py:1832, :1848, :1871) |
| `test_RED_legado_sem_prova_continua_falhando` | Célula ausente, outra célula do mesmo colaborador, dia divergente, outro banco/schema, hash divergente, política inválida, suspensão e pedido explícito preservam suas recusas. Matar cada retirada de checagem e a conversão genérica de falha em adiamento. (app/chamados/reconciliador.py:1912, :2001; app/ponto/tests/test_folha_online_defasagem.py:177, :229, :709) |
| `test_RED_sucessao_respeita_csf_rollback_e_repeticao` | Exercitar conversa, órfã de regeneração e as duas juntas. Enquanto vigentes, guardar o motivo e preservar chamado e baixa. Depois da liberação pela porta, obter uma única trilha e o despacho elegível uma vez. Forçar falha depois de um efeito e intercalar duas passadas. Matar remoção de guarda, baixa antes do efeito, leitura fora da trava e duplicação de pedido. (app/ponto/tests/test_e4b_c12_conversa.py:174, :197; app/ponto/tests/test_folha_online_defasagem.py:301, :316; app/ponto/portas/celula.py:1245) |
| `test_RED_diff_por_id_conserva_adiado_e_reprova_falha` | No mesmo ensaio, exercitar baixa, adiamento conhecido e falha, inclusive encerrando diagnóstico sem novo débito. Exercitar também morto, pendência sem motivo e pedido mensal sem baixa. Matar o uso exclusivo do agregado, a tolerância a qualquer pendência e a supressão de falha sem incremento. (app/ponto/tests/folha_c89_sonda.py:210, :227, :233; app/chamados/reconciliador.py:1890) |

**DIFF por ID.** Registrar estado anterior e posterior, decisão, motivo emitido pelo ramo real e evidência associada, como chamado, pergunta ou sucessora. **Baixa** exige `processado_em` e, para o mensal devido, prova da etapa financeira. **Adiamento** mantém o ID sem baixa e sem novo débito, com causa observada. **Falha** inclui diagnóstico do consumidor, novo débito, morto, mensal sem baixa ou pendência sem causa demonstrada. Guarda comprovada no estoque inicial pode constar como pendência esperada. Se impedir medir um ato ou comparar o gravado, publicar a medição como **bloqueada**, com os IDs e motivos. Levar o resultado por ID ao relatório da fila e dos atos, preservando as checagens de reversão e da 09. (app/chamados/reconciliador.py:1847, :1871, :1890, :2087; app/ponto/tests/folha_c89_sonda.py:205, :210, :251, :412; app/ponto/tests/folha_c89_juntar_diff.py:134, :168; app/docs/PROMPTS.md:3630)

## 6. Pergunta de lei

**Nenhuma pergunta de lei impede a c91 restrita.** O que falta é evidência da sucessão dos IDs e do impacto, ambos [nao verificado]. As candidatas lidas dão estas respostas:

- **L-001, L-081, L-099 e contrato O-OUTBOX** sustentam corrigir a admissão pela prova mais restrita, com idempotência pela chave do fato. **L-127** descreve a via de migração em etapas caso o estoque exija uma operação própria. (app/docs/LEIS.md:59, :108, :122, :148; app/docs/CORTES.md:502; app/docs/PLANO-PADROES.md:88)
- **E4B-CONTRATO-UNICO e E4B-PERGUNTA-SAI-DO-RECONCILIADOR** já decidem quem julga CSF e a reescrita. A liberação da conversa segue pela porta que acorda as células, e o rejulgamento da cobrança órfã cabe ao emissor. (app/docs/PROMPTS.md:3549, :3559; app/chamados/signals.py:287; app/escala/services/regeneracao.py:20)
- **L-124, L-113 e DINHEIRO 2**, com o **DESENHO-FOLHA-E-DIA**, regem horizonte, fato novo, DIFF de impacto e guarda do gravado. A 09/2026 segue sob `GUARDA_COMPETENCIA`. A **L-117** exige corte literal caso se queira definir uma política nova para dar baixa a registros cuja sucessão permaneça sem prova. (app/docs/LEIS.md:138, :145, :155, :156; app/docs/PROMPTS.md:3630; app/ponto/services/fechamento.py:39)

## 12/12 17:16 · sessao 1ab716543ab5 · LIMPEZA-3-DISCO-1212-1318 · verificador · origem=Code

RESUMO: bloqueia 8 | proximo: fechar as guardas de obra e uso, selar a retomada e repetir o seco antes do apply | onde: bin/retencao_disco.py:641

Os três blobs da cópia coincidem com os indicados no diff anexado. A identidade do commit `f8acf8beae49e89bc9cf3559b984c99325848cb4` e sua relação com a base `f6b306adc` ficam [nao verificado]. A verificação foi por leitura. A execução dos selos nesta cópia fica [nao verificado]. `x_diff.patch:2`, `bin/retencao_disco.py:1`, `bin/tests/test_retencao_copias.sh:485`, `bin/tests/test_disco_estado.sh:732`.

## BLOQUEIO

1. **Vínculo e reabertura.** `ALVO` fechada, `ALVO-URGENTE` numa raia e uma cópia da segunda chamada `wt-alvo-urgente_123456` formam um contraexemplo. O `_` é permitido no nome da cópia, mas o juiz só reconhece igualdade ou sufixo iniciado por `-` depois do ID. O veto da raia perde `ALVO-URGENTE` e o vínculo cai em `ALVO`. Outro caso é uma obra com `POUSO ALVO` que volta a `ABERTA` num commit comum, fora das raias. Com a linha idêntica na árvore e no `HEAD`, sem a palavra inicial `REABERTA` e sem um assunto de reversão reconhecido, o pouso antigo ainda autoriza a baixa. O selo cobre a ambiguidade do nome Codex e o revert canônico. `bin/disjuntor.py:178–179`, `bin/disjuntor.py:3213–3226`, `bin/retencao_disco.py:553–568`, `bin/retencao_disco.py:895–901`, `bin/tests/test_retencao_copias.sh:146–169`.

2. **Uso vivo com evidência incompleta.** Um processo da root no mesmo namespace, com `cwd` em `wt-alvo` ou um arquivo dela aberto, pode passar se `/proc` negar `cwd`, `fd` e `maps` e o argv não revelar o caminho. Isso vale quando chega à cópia por symlink ou abre um hard link externo. Com leitura disponível, o alias `alias/../..` é resolvido pelo caminho original e o FD por hard link é identificado pelo inode. Também pode passar um contêiner com bind de `/home/operador` em `/src`, usando `/src/wt-alvo` com `cwd` e FD ilegíveis. A origem é ancestral da cópia e o teste só aceita origem na cópia ou abaixo dela. Se o contêiner montar `/dados/projeto`, no dispositivo B, sobre `wt-alvo/app` **só no seu namespace**, o alvo é descartado e o filtro pula B porque a raiz da cópia está em A. Montagem visível no host dentro da cópia é vetada mesmo em outro dispositivo. `bin/retencao_disco.py:625–645`, `bin/retencao_disco.py:656–668`, `bin/retencao_disco.py:675–719`, `bin/retencao_disco.py:729–747`, `bin/tests/test_retencao_copias.sh:223–288`.

3. **Exclusão até a baixa.** O `flock` por inode cobre a admissão Codex. Os `.lock` de `HEAD`, índice, branch e rescaldo protegem as escritas Git correspondentes. Ficam janelas para acesso ao diretório, alteração da ordem e mudança de checkout em outra worktree. Depois da última foto de `/proc`, um processo fora do protocolo pode abrir a cópia. Depois da releitura da ordem, a obra pode entrar numa raia. Depois da última lista de worktrees na transação da branch, outra worktree pode passar a apontar seu `HEAD` para ela sem atualizar a ponta da branch. O `prepare` protege a ponta esperada, e o `commit` ainda pode apagar a branch usada pelo novo checkout. A releitura de registros antes do `remove` também recalcula `contem_copia`, mas só compara o registro da própria candidata. `bin/codex_admissao.py:219–235`, `bin/codex_admissao.py:265–268`, `bin/retencao_disco.py:808–821`, `bin/retencao_disco.py:837–853`, `bin/retencao_disco.py:963–975`, `bin/tests/test_retencao_copias.sh:190–202`, `bin/tests/test_retencao_copias.sh:247–254`.

4. **Retomada sem confirmação da baixa da branch.** A linha por item comprova a baixa da worktree. Ela antecede a tentativa da branch e serve indefinidamente para retomá-la. Se a branch já baixou e alguém a recria no mesmo SHA, reaplicar o lote velho pode apagar a branch nova. No outro sentido, se o TSV falha depois do `remove` e a branch também fica, a ref sobra, mas falta a linha que habilita a retomada. Se a exceção interromper a passada depois de uma baixa, a reavaliação de `codex_ws` também pode ficar para o timer, pois depende dos itens devolvidos naquela execução. `bin/retencao_disco.py:856–869`, `bin/retencao_disco.py:982–1006`, `bin/retencao_disco.py:1055–1066`, `bin/tests/test_retencao_copias.sh:395–440`.

5. **Lote e entrega real.** O apply aceita o arquivo local bem formado e reconfere nome, SHA, branch e dispositivo/inode. A publicação é uma operação separada, e o apply pode usar um lote que nunca esteve no RELATO. O tamanho é recalculado, mas pode divergir do listado. O contrato cortou o recibo privado e a porta remota, e manteve o requisito de publicar a lista e aplicar aquele lote. Há também uma escrita possível no seco pela entrada normal. A primeira medição importa `disco_estado` antes da configuração de bytecode em `rc_sem_colher`, e pode criar `bin/__pycache__` se faltar o cache e a árvore for gravável. O selo roda com `-B` e `PYTHONDONTWRITEBYTECODE=1`. `x_contrato_c4b.md:16–17`, `bin/retencao_disco.py:1`, `bin/retencao_disco.py:750–781`, `bin/retencao_disco.py:940–962`, `bin/retencao_disco.py:1031–1062`, `bin/retencao_disco.py:1198–1228`, `bin/rc_sem_colher.py:150`, `bin/tests/test_retencao_copias.sh:1–6`, `bin/tests/test_retencao_copias.sh:351–368`.

6. **Teto sem limite de ponta a ponta.** O `wt` usa o menor saldo entre 120 s e a passada de 300 s. Os subprocessos principais recebem timeout, e a leitura nova consulta o saldo por bloco. A leitura do plano no apply ganha um relógio separado antes de `passada()`. Dentro dela, uma leitura ou operação de filesystem já iniciada pode passar do prazo. A publicação também só consulta o prazo antes de chamar o escritor. `teto` e `teto_produtor` exercitam saldo esgotado por relógio simulado. Os casos de timeout exercitam a contabilização em volta da baixa. `bin/retencao_disco.py:506–538`, `bin/retencao_disco.py:773–781`, `bin/retencao_disco.py:813–832`, `bin/retencao_disco.py:1049–1058`, `bin/retencao_disco.py:1198–1224`, `bin/tests/test_retencao_copias.sh:395–430`, `bin/tests/test_retencao_copias.sh:464–470`.

7. **O apply manual afeta o carimbo dos produtores antigos.** O timer continua consultando a última passada da trilha para a janela de uma hora. Agora um apply só de `wt` atualiza esse mesmo epoch, inclusive se todos os itens ficarem e a passada gravar apenas `df`. Isso pode adiar a próxima execução automática dos produtores antigos. `bin/retencao_disco.py:78`, `bin/retencao_disco.py:1055–1065`, `bin/retencao_disco.py:1126–1157`, `bin/retencao_disco.py:1191–1227`, `bin/relato.sh:48–50`.

8. **Selo incompleto e orçamento excedido.** O recorte registra `NAO_APLICA` para oito mutantes de uso, do diretório de trabalho à leitura negada, com o de symlink registrando `rc=1` nesse intervalo. Os quatro `c6-D*` registram `rc=1` sem identificar a regra ou a asserção. Por inspeção, sobrevive retirar só a inserção de `(dev, inode)` de `maps`. O caso `mapeada` fornece o caminho absoluto dentro da cópia, que já é apanhado por `marca()`. Ficou sem caso o argv relativo com o componente `wt-*` quando ler o `cwd` falha. A c4 ainda comparava esse componente, e `perm-argv` na c6 usa caminho absoluto. A árvore tem 1.233 linhas no produtor e 489 no selo, contra os tetos propostos de 1.037 e 376. `x_contrato_c4b.md:17–18`, `x_red_c6.txt:18–26`, `x_red_c6.txt:58–61`, `x_laudo_c4.md:11`, `bin/retencao_disco.py:705–719`, `bin/tests/test_retencao_copias.sh:236–239`, `bin/tests/test_retencao_copias.sh:273–294`, `bin/retencao_disco.py:1233`, `bin/tests/test_retencao_copias.sh:489`.

## Cada bloqueio da c4

| C4 | Estado na c6 e caso do selo |
|---|---|
| 1. Limpeza e troca de HEAD | **Fechado para as escritas Git cobertas.** `limpeza` veta `??`, outro ignorado, rastreado alterado e symlink `.pyc`. `head`, `releitura` e `janela` cobram a reconferência e o bloqueio de `update-ref --no-deref HEAD` e `git add` na entrada do `remove`. A janela para escrita direta e uso vivo segue nos bloqueios 2 e 3. `x_laudo_c4.md:9`, `bin/retencao_disco.py:591–612`, `bin/retencao_disco.py:808–821`, `bin/tests/test_retencao_copias.sh:297–348`. |
| 2. Vagas e ordem | **Vagas morto pelo corte. Ordem aberta nos casos do bloqueio 1.** `ordem`, `fecho`, `raiz_produtora`, `ordem_mudou` e `ordem_tardia` cobrem aberta, ambígua, topo, raia, revert, fonte da ordem e alteração detectável após rescaldo. `x_laudo_c4.md:10`, `x_contrato_c4b.md:17`, `bin/retencao_disco.py:872–874`, `bin/retencao_disco.py:895–931`, `bin/tests/test_retencao_copias.sh:146–202`. |
| 3. Uso vivo | **Aberto.** O defeito específico de resolver `..` antes do symlink foi fechado, e `alias` morde. `cwd`, `fd`, `mapeada`, `montagem`, `host-direta`, `perm`, `io-cwd`, `flock` e `tardio` cobram os casos visíveis, erro de leitura de tabela e uso iniciado antes da última foto. `ancestral`, `privado` e `perm-cwd/fd/maps` aceitam as classes que deixam os buracos do bloqueio 2. `x_laudo_c4.md:11`, `bin/retencao_disco.py:641–747`, `bin/tests/test_retencao_copias.sh:205–294`, `x_red_c6.txt:17–27`. |
| 4. Origem, publicação e formato do plano | **Porta remota, digest e prova de origem mortos pelo corte.** `plano_invalido` morde duplicata e formato, `identidade` morde diretório substituído e `lote` cobra o escritor e a restrição por nome. A ligação com o lote publicado fica aberta no bloqueio 5. Idade isolada continua sem prazo de validade no contrato. `x_laudo_c4.md:12`, `x_contrato_c4b.md:16–17`, `bin/retencao_disco.py:756–765`, `bin/tests/test_retencao_copias.sh:351–392`. |
| 5. Trilha e retry | **Trilha parcial fechada, retomada aberta.** `parcial`, `escrita` e os dois casos de timeout cobram `df`, contagem por item e propagação do erro. `retomada` morde a omissão do retry quando há linha válida e a branch ficou na primeira passada. A recriação da branch e a falta de linha permanecem no bloqueio 4. `x_laudo_c4.md:13`, `bin/tests/test_retencao_copias.sh:395–440`, `x_red_c6.txt:48–54`. |
| 6. Teto | **Aberto.** `%W` e a reserva estimada da antiga publicação conjunta saíram. `teto` e `teto_produtor` mordem a retirada dos limites de saldo, com as lacunas descritas no bloqueio 6. `x_laudo_c4.md:14`, `x_contrato_c4b.md:17`, `bin/retencao_disco.py:1055–1058`, `bin/tests/test_retencao_copias.sh:464–470`, `x_red_c6.txt:56–57`. |
| 7. Rescaldo, limite de 60 e mutantes | **Ref prévia fechada, limite de 60 morto, mutação aberta.** `fora`, `conflito`, `releitura`, `reapontada` e `compartilhada` cobrem a ref prévia e a baixa correspondente da branch no estado observado. O selo vizinho `finally_reg` está entre os três blobs alterados. A cobertura individual restante é a do bloqueio 8. `x_laudo_c4.md:15`, `x_contrato_c4b.md:17–18`, `bin/tests/test_retencao_copias.sh:313–348`, `bin/tests/test_disco_estado.sh:731`, `x_red_c6.txt:32–40`. |
| 8. Entrega no disco real | **Seco fechado como medição, entrega aberta.** O anexo soma 77 itens e 6.141.337.600 bytes alocados, ou 5,72 GiB, em 42 s. Passa numericamente pelos pisos de 10 e 1,00 GiB. O `df` do seco ficou em 74% nos dois lados. Publicação do lote no RELATO, apply e `df` do apply ficam [nao verificado]. `x_laudo_c4.md:19`, `x_contrato_c4b.md:19`, `x_seco_c6.txt:1–87`, `x_aval_1318.txt:1`. |

## O que pode sair e o que se recupera

- **Candidata real indevida.** A lista dá nome, bytes, SHA, dispositivo/inode e branch. Ela não atribui a obra nem mostra seu histórico, `/proc` ou montagens por item. Por exemplo, a branch `refs/heads/raia/comboio-101037` aparece no lote, mas sua presença na ORDEM VIVA está [nao verificado]. Os contraexemplos dos bloqueios 1 a 3 são deduzidos do código. Ocorrência em uma das 77, baixa real e dano ficam [nao verificado]. `x_seco_c6.txt:4–80`, `bin/retencao_disco.py:750–753`, `bin/retencao_disco.py:987–989`.
- **HEAD entre a leitura e a baixa.** Uma troca anterior à reconferência veta a cópia. Na janela final, o Git convencional que precisa dos `.lock` cobertos fica bloqueado, como no caso `janela`. Uma alteração direta que contorne essas travas pode deixar salva só a ponta antiga. Alteração direta na árvore também independe do `index.lock`. O `worktree remove` sem `--force` oferece a própria checagem de sujeira. Um ignorado comum criado depois do último `status --ignored`, ou um arquivo criado depois da checagem do próprio Git, pode sumir sem patch. Uma abertura tardia pode perder o caminho ou o checkout enquanto o processo ainda usa um descritor. `bin/retencao_disco.py:591–612`, `bin/retencao_disco.py:808–835`, `bin/retencao_disco.py:962–975`, `bin/tests/test_retencao_copias.sh:325–337`, `x_contrato_c4b.md:15`.
- **Conteúdo e restauração.** O commit só daquela cópia e seus ancestrais ficam acessíveis pela ref do SHA salvo. A branch pode perder o nome e seu reflog. A baixa elimina o checkout, o índice e o reflog próprio do `HEAD`. Um commit alcançável só por reflog fica fora da garantia. O stash normal é compartilhado em `refs/stash`, que o fluxo não altera. Um ignorado visível diferente do `.pyc` admitido veta a cópia. `_wt_rescaldo` escreve a ref, `_wt_confere_ref` lê antes da baixa e na retomada, e `_wt_pendentes` lê o TSV para localizar a ref e a branch. Para reconstruir o checkout a partir da raiz do repositório, use `git worktree add --detach <caminho> refs/rescaldo/<data>/<wt>`. Para reconstruir também o nome livre da branch, use `git worktree add -b <branch> <caminho> refs/rescaldo/<data>/<wt>`. Isso recupera a árvore do commit. A restauração em produção fica [nao verificado]. `x_contrato_c4b.md:7`, `bin/retencao_disco.py:582–612`, `bin/retencao_disco.py:784–804`, `bin/retencao_disco.py:824–869`, `bin/retencao_disco.py:982–1004`.

## Passada seguinte, produtores e leitores

- **Falha e teto.** Uma primeira baixa confirmada deixa a ref e a linha `epoch wt remove 1 bytes nome sha identidade branch ref`. Uma exceção inesperada na segunda sobe, e o `finally` tenta gravar os dois `df`. A segunda pode ficar com a ref já criada. No timeout do `remove`, só se contabiliza a baixa se sumiram tanto o registro quanto o caminho. Se um deles ficou, a remoção parcial permanece possível e o item fica sem baixa contabilizada. O agregado `remove-teto` persistido leva zero para evitar dupla contagem. A próxima execução do mesmo lote reconfere as worktrees restantes e tenta as branches pendentes que tenham linha correspondente. `bin/retencao_disco.py:824–834`, `bin/retencao_disco.py:962–1016`, `bin/retencao_disco.py:1126–1132`, `bin/tests/test_retencao_copias.sh:395–440`.
- **Travas e lote velho.** Trava de disco ocupada devolve 75 antes da passada e sem novo TSV. `flock` da cópia ocupado conserva aquela cópia e deixa as vizinhas seguirem. Lote velho continua elegível quando nome, SHA, branch, identidade e guardas atuais conferem. Um diretório substituído com outro inode é vetado. Um lote malformado sai com erro antes da passada. A branch recriada no mesmo SHA segue exposta ao retry descrito acima. `bin/retencao_disco.py:940–981`, `bin/retencao_disco.py:992–1004`, `bin/retencao_disco.py:1160–1210`, `bin/tests/test_retencao_copias.sh:219–222`, `bin/tests/test_retencao_copias.sh:371–392`, `bin/tests/test_disco_estado.sh:443–468`.
- **Ordem e leitores.** Na passada comum, a ordem herdada é `codex_ws → tmp_code → codex_ses → logs_suite → cache Docker → medidos`, com 120 s por produtor onde já usados, saldo nominal de 300 s e prune com `until=168h`. O serviço do RELATO continua a cada cinco minutos, com retenção antes da fotografia e publicação. O apply explícito faz `wt → codex_ws`, restrito aos SHAs efetivamente baixados e sujeito à regra antiga. `resumo()` aceita o TSV de dez campos, entrega os cinco iniciais e evita contar duas vezes a baixa. `disco_estado` imprime um item por baixa, sem agregar as 77 em uma linha de produtor, e grava a fotografia. `relato.sh` orquestra a leitura, e `gerar_estado.py` consome a fotografia. Os metadados extras ficam no TSV. `x_diff.patch:1`, `bin/retencao_disco.py:73–82`, `bin/retencao_disco.py:1055–1157`, `bin/hasner-relato.timer:5–7`, `bin/hasner-relato.service:15`, `bin/relato.sh:48–53`, `bin/disco_estado.py:268–294`, `bin/disco_estado.py:339–371`, `bin/gerar_estado.py:321–322`.

## FILA

- **Escopo do aval integral que o contrato adiou.** Continuam pendentes as cópias soltas, as sujas com patch em `logs/rescaldo/` e a via de 72 h com prova simultânea de ausência de agente, job e commit. `codex_ws` conserva a regra antiga de 48 h e suas guardas. O selo da c6 comprova a reavaliação seletiva com o planejador e o removedor substituídos na fixture. Baixa real de `codex_ws` fica [nao verificado]. `x_aval_1318.txt:1`, `x_contrato_c4b.md:3`, `x_contrato_c4b.md:17`, `bin/retencao_disco.py:213–241`, `bin/retencao_disco.py:307–330`, `bin/retencao_disco.py:872–874`, `bin/tests/test_retencao_copias.sh:443–461`.
- **Sessões, Docker e tempo herdado.** `~/.codex/sessions` e `/tmp/claude-*` seguem em medição, sendo a do `/tmp` uma contagem de saídas de tarefa com mais de 24 h. Os dois leitores Python encontrados selecionam `.jsonl`. A conferência de `vercota` e `veraval` fica [nao verificado]. Docker já podava cache e só contava volumes dangling. Faltam listagem prévia dos itens, tamanho e baixa dos volumes elegíveis com as exclusões do aval. Também são herdados os timeouts próprios de 60 s para medir volumes e 30 s por `df`. `x_aval_1318.txt:1`, `x_contrato_c4b.md:17`, `bin/retencao_disco.py:73–77`, `bin/retencao_disco.py:336–363`, `bin/retencao_disco.py:1019–1028`, `bin/retencao_disco.py:1111–1125`, `bin/disco_estado.py:82–84`, `bin/gerar_codex_estado.py:77–84`, `bin/codex_limite_estado.py:99–105`.

## 12/12 17:15 · sessao 987c8a9116c5 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: REDUZIR ESCOPO, alinhar a validação do D5 à lavra e publicar a testemunha do P13 | onde: app/ponto/services/cartorio.py:1658

**DECIDIDO PELA LEI L-002, L-004 e ADR 0002 D5 — REDUZIR ESCOPO | contestável.** O laço disparou: A22 e A26 registram dois bloqueios e apontam para `app/ponto/services/cartorio.py`. A próxima volta deve corrigir a compatibilidade do complemento com a impressão da lavra e a saída do medidor. As duas correções cabem nas autoridades e nas portas existentes. `x_verif_a22.md:1` · `x_verif_a26.md:1` · `CLAUDE.md:191` · `app/docs/LEIS.md:60` · `app/docs/LEIS.md:62` · `app/docs/ADR/0002-celula-e-o-dia.md:69`

### 1. Os dois bloqueios da A26

| Bloqueio | Existência, origem e caminho de produção |
|---|---|
| **D5 aceita carimbo vencido.** | Confirmado. Com parcial aprovada e marco faltante, avançar o piso sobre o dia pode trocar `FURO_SEM_COBRANCA` por `FURO_PRE_ADOCAO` na lavra. O complemento recupera `None` do protesto antigo e ainda aceita a impressão nominal. O D5 já existia. A regressão específica está na adaptação do complemento ao marcador da obra. O chamador é `lavrar_status_competencia`, lote manual sob ordem, inclusive para entregues. Em dry, conta a célula como completável. Com `--apply`, uma célula sem status pode ganhar `status_dia` e `status_rotulo` ao lado do protesto vencido. A via de escrita do D5 conserva o protesto e a ata. `app/ponto/services/cartorio.py:990` · `app/ponto/services/cartorio.py:1653` · `app/ponto/services/cartorio.py:1744` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:530` · `app/ponto/management/commands/lavrar_status_competencia.py:6` · `app/ponto/management/commands/lavrar_status_competencia.py:57` · `app/ponto/portas/celula.py:1268` · `app/config/crons.py:1454` |
| **O TSV omite a PK aceita.** | Confirmado. O medidor descarta o terceiro valor do juiz, deixa de observar a janela chamada por dentro do seletor e preenche a linha com a primeira marca de uma consulta bruta suplementar. O instrumento e a exposição da candidata bruta antecedem a obra. A seleção avulsa por dia julgado introduz a divergência observada na A26 entre essa candidata e a prova. O chamador é `medir_ramo_slot_celula --ids`, sob demanda, em transação `READ ONLY`. O efeito é uma linha de diagnóstico enganosa. Os consumidores operacionais chamam o juiz diretamente. `app/docs/RELATO.md:8431` · `app/docs/RELATO.md:3022` · `app/chamados/tests/test_medir_ramo_slot_celula.py:90` · `app/chamados/management/commands/medir_ramo_slot_celula.py:94` · `app/chamados/management/commands/medir_ramo_slot_celula.py:109` · `app/chamados/management/commands/medir_ramo_slot_celula.py:268` · `app/config/crons.py:779` · `app/chamados/services/materializacao.py:2538` |

A retenção lê **veredito e protestos**. Para `furo` com apenas `FURO_PRE_ADOCAO`, há dispensa por código. Para `furo` com `FURO_SEM_COBRANCA`, essa dispensa cai, sujeito aos demais critérios do export. Portanto, o D5 pode preencher o status sem corrigir uma retenção já sustentada pelo protesto antigo. A mudança de protesto e o possível efeito em TXT futuro pertencem à **lavra normal**, que também tem caminho pelo cron `processar_cartorio --apply`. Incidência em produção, delta de folha ou TXT e comparação direta dos blobs com a base `7f73a7391` [nao verificado]. `app/ponto/supra_juiz.py:49` · `app/folha/export.py:1373` · `app/folha/export.py:1430` · `app/folha/export.py:1084` · `app/ponto/portas/celula.py:1282` · `app/config/crons.py:616`

### 2. O que o carimbo prova

O piso é o **dia julgado da primeira batida viva** no histórico apurável. A partir do horizonte, `pre_adocao:1` registra que o supra lavrou `FURO_PRE_ADOCAO`. `pre_adocao:0` registra `PREVISTO_COM_DIA_INDEFINIDO` com previsto zero. `None` omite o componente. Esse terceiro caso inclui tanto a folga e a parcial toda dispensada quanto a parcial com resto, depois do piso, que pode mudar de classe quando o piso avança. A impressão registra o efeito desse insumo no dia. `app/ponto/services/adesao.py:28` · `app/ponto/services/cartorio.py:317` · `app/ponto/services/cartorio.py:585` · `app/ponto/services/cartorio.py:1583` · `app/ponto/supra_juiz.py:358` · `app/ponto/supra_juiz.py:385` · `app/ponto/supra_juiz.py:505`

A lavra normal relê a impressão para decidir o pulo e trata a pré-adoção legada. O D5 relê a impressão para liberar o status. A porta grava `impressao` e `julgada_em`. A folha lê os códigos, e o calendário lê o status lavrado. `app/ponto/services/cartorio.py:1661` · `app/ponto/services/cartorio.py:1678` · `app/ponto/services/cartorio.py:1752` · `app/ponto/portas/celula.py:1374` · `app/folha/export.py:1430` · `app/colaboradores/services/calendario.py:726`

**Forma mínima para a próxima volta:** compartilhar, na autoridade existente, a parte pura da regra que determina o efeito do piso na impressão. A lavra e o D5 usam essa mesma resposta com a grade, o teto e o piso do ato. O D5 compara a impressão esperada com a gravada e conserva o tratamento do legado, com **zero chamadas a `classificar_dia`**. Se a igualdade do carimbo não estiver provada, conta `status_fila_cartorio` e deixa a lavra para a porta normal. A comparação precisa preservar o hash da folga e da parcial toda dispensada, além de detectar o nominal vencido. O pulo histórico da L-124 também pode conservar uma foto vencida, por isso sozinho é insuficiente para autorizar o D5. `app/docs/ADR/0002-celula-e-o-dia.md:59` · `app/ponto/services/cartorio.py:995` · `app/ponto/services/cartorio.py:1652` · `app/ponto/services/cartorio.py:1744` · `app/ponto/services/cartorio.py:1756` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:429` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:525`

### 3. O que o TSV deve mostrar

É **instrumento de leitura**. A prova é o terceiro valor retornado pelo juiz no mesmo ato. No contraexemplo da A26, a linha deve mostrar `sim`, `slot_janela` e **PK 2**, a saída viva das 06:00, sem origem, aceita pelo dia julgado e pelo teto. A PK 1, retratada às 05:50, pode continuar visível como candidata bruta, com sua fonte. O caminho vinculado também deve publicar a PK aceita. `app/config/crons.py:779` · `app/chamados/juizes.py:269` · `app/chamados/juizes.py:302` · `app/chamados/juizes.py:839` · `app/chamados/juizes.py:904` · `app/chamados/management/commands/medir_passivo_slot_celula.py:101`

### 4. Por que o Cartório reaparece

A14 encontrou **invalidação a mais**: a parcial toda dispensada relavrava ao cruzar o piso, embora continuasse `concorde`. A22 fez a impressão seguir a classificação, mas passou a classificar dentro do D5. A26 retirou essa chamada e passou a usar o protesto antigo para reconstruir o marcador. Com isso surgiu **invalidação a menos** no sentido nominal → pré-adoção. A passada descartada da grade, o outro bloqueio da A22, está fechada na A26. `x_verif_a14.md:1` · `x_verif_a22.md:1` · `x_verif_a26.md:1` · `app/ponto/services/cartorio.py:1653` · `app/ponto/services/cartorio.py:1744` · `app/ponto/turnos.py:3373` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:793`

O complemento **já existe como D5**. Nesta fatia entra a compatibilidade exigida pela alteração do carimbo compartilhado. A ampliação do D5, um novo lote e o tratamento geral do passivo ficam fora do contrato desta volta. Remover o D5 retiraria também a operação já contratada para entregar somente o status, inclusive em competência entregue. `app/docs/ADR/0002-celula-e-o-dia.md:69` · `app/docs/ADR/0003-celula-tres-naturezas.md:113` · `app/ponto/management/commands/lavrar_status_competencia.py:9`

### 5. Contrato da próxima volta

**Entregas.** Alterar `app/ponto/services/cartorio.py` e, para compartilhar o predicado do marcador, o trecho correspondente de `app/ponto/supra_juiz.py`. No P13, alterar a saída de `app/chamados/management/commands/medir_ramo_slot_celula.py`, usando a testemunha que `juizes.py` já fornece. As provas cabem em `app/ponto/tests/test_dia_da_batida_resto35a8.py`, `app/ponto/tests/test_e3_status_lavrado.py` e `app/chamados/tests/test_medir_ramo_slot_celula.py`. `app/ponto/services/cartorio.py:1653` · `app/ponto/supra_juiz.py:358` · `app/chamados/juizes.py:904` · `app/chamados/management/commands/medir_ramo_slot_celula.py:196` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:736` · `app/ponto/tests/test_e3_status_lavrado.py:287` · `app/chamados/tests/test_medir_ramo_slot_celula.py:66`

| Aceite proposto | Resposta da regra e mutante que deve cair |
|---|---|
| `test_D5_nominal_vencido_vai_para_fila_sem_classificar` | Parcial com resto, piso avança sobre o dia, mesma vizinhança. Dry e apply dão `fila=1`, `completáveis=0`, zero escrita e zero classificação. Em outra cópia da célula, a lavra normal grava `FURO_PRE_ADOCAO` e troca a impressão. Mata a aceitação do `None` antigo. `app/ponto/services/cartorio.py:1653` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:491` |
| `test_D5_marcador_zero_vencido_vai_para_fila` | Trabalho sem vínculo, previsto zero, sem batida atribuída nem realizado. Depois do piso, a lavra grava `PREVISTO_COM_DIA_INDEFINIDO` e `pre_adocao:0`. Com o piso avançado sobre o dia, esse ramo deixa de acusar e o D5 recusa o carimbo antigo. Mata especificamente a retirada isolada da guarda de `False`, sobrevivente da seção 6. O controle com carimbo `0` ainda válido completa o status. `app/ponto/supra_juiz.py:505` · `app/ponto/services/cartorio.py:1657` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:453` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:736` |
| `test_D5_carimbos_validos_e_legados_respeitam_a_lavra` | Nominal válido, folga e parcial dispensada mantêm o hash e completam. Pré-adoção válida completa. Pré-adoção vencida ou legada com hash nominal igual vai à fila até a relavra. Em entregue, o D5 altera somente status e rótulo e a segunda passada é idempotente. Mata hash indiscriminado, reclassificação no D5, aceitação do legado vencido e escrita fora do status. `app/ponto/tests/test_dia_da_batida_resto35a8.py:429` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:525` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:736` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:761` · `app/ponto/tests/test_e3_status_lavrado.py:287` |
| `test_TSV_avulso_publica_a_PK_aceita_pelo_juiz` | Retratada PK 1 vem primeiro, viva PK 2 prova o slot. O TSV distingue as duas e mostra testemunha vazia quando nenhuma vale. Controle vinculado e janela 05:40–06:20. Mata descartar a testemunha, promover a primeira candidata bruta e tratar o filtro só de teto como janela. `app/chamados/juizes.py:269` · `app/chamados/juizes.py:302` · `app/chamados/management/commands/medir_ramo_slot_celula.py:86` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:658` |

**Prova de pouso.** RED na A26 pelo motivo certo, verde e mutantes na candidata, depois inteira do mesmo hash e rito de mão única com Codex, dinheiro na sombra e opus final. Reaplicar os mutantes das provas mantidas, incluindo o teto **só do mapa** P13, o dia por PK, o pulo nominal, a passada descartada da grade, os insumos e pares do DIFF e a identidade O111. O laudo cita quatro mortos na A25, com identificação individual [nao verificado]. 09/2026 guardada fica intocada. Diferença em exportada vai à Pauta DP e alteração do gravado exige `!`. `CLAUDE.md:153` · `CLAUDE.md:170` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:405` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:639` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:793` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:827` · `app/ponto/tests/test_dia_da_jornada_e_legivel.py:74` · `app/docs/LEIS.md:125` · `x_verif_a26.md` seção 6 · `x_aval_motor_2663.txt:1`

**Fila.** Carimbo sem prova vai à fila operacional do Cartório. Os 35 sítios `J` ainda registrados são dívida da obra-mãe, com dono por sítio e meta de zero junto do 20/20. `MOTOR-14` segue a trava do comboio e o aval do arquivo. A limpeza do oráculo tem pouso próprio, com censo de leitores. Os dois defeitos da A26 são aceite desta volta. `app/ponto/services/cartorio.py:995` · `app/ponto/tests/test_contract_no_batida_date.py:413` · `app/core/contratos_estruturais.py:225` · `x_aval_1750.txt:1` · `x_aval_motor_2663.txt:1` · `x_aval_aposenta.txt:1`

### 6. Perguntas de lei abertas

**Zero nesta fatia.** As candidatas lidas dão as seguintes respostas. `CLAUDE.md:174` · `CLAUDE.md:199`

- **Autoridade e lastro.** L-002, L-025 e L-085, com o corte das sete perguntas, determinam que a testemunha venha do juiz, que seja apurável e que a madrugada pertença ao dia julgado. L-020 e L-087 mantêm a célula, a ata e o marco como fontes para o que já lhes cabe. A escolha do campo do TSV é técnica. `app/docs/LEIS.md:60` · `app/docs/LEIS.md:71` · `app/docs/LEIS.md:76` · `app/docs/LEIS.md:117` · `app/docs/LEIS.md:119` · `app/docs/CORTES.md:665`
- **Carimbo e entrega.** L-007 e ADR 0002 D2/D3/D5 dão escritor único, impressão dos insumos e complemento só com carimbo em dia. L-124 protege a foto anterior no seu horizonte. L-092 e ADR 0003 protegem o gravado da folha. A lâmpada e o fio seguem como fatos do dia, e a parcial sem resto já tem resposta na autoridade existente. `app/docs/LEIS.md:65` · `app/docs/LEIS.md:125` · `app/docs/LEIS.md:145` · `app/docs/ADR/0002-celula-e-o-dia.md:45` · `app/docs/ADR/0002-celula-e-o-dia.md:69` · `app/docs/ADR/0003-celula-tres-naturezas.md:113` · `app/docs/CORTES.md:414` · `app/ponto/supra_juiz.py:358`
- **Escopo e prova.** L-004 limita a volta, L-099 separa dívida estrutural de dado, L-110 exige resposta da regra no teste e L-126 dá o rito de construção e verificação. Os avais fornecidos fixam os donos, a ordem do comboio e a retirada do oráculo como critério. A incidência real dos dois defeitos segue [nao verificado]. `app/docs/LEIS.md:62` · `app/docs/LEIS.md:122` · `app/docs/LEIS.md:136` · `app/docs/LEIS.md:147` · `x_aval_1750.txt:1` · `x_aval_motor_2663.txt:1` · `x_aval_aposenta.txt:1`

## 12/12 17:14 · sessao ad98b12c68f8 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · leitura · origem=Code

RESUMO: bloqueia 4 | proximo: REDUZIR ESCOPO e fechar o contrato c30 | onde: app/escala/models.py:617

**DECIDIDO PELA LEI — PARADA 3, LEI-AKITA 1, 2, 6 e 9 | contestável.** A próxima volta fica na trava de cadastro e na lista única do DP. A guarda pertence ao `TipoEscala`, que consulta o juiz de intervalo aprovado. A redução é no alcance da guarda nova, que hoje também muda a faixa de 15 minutos. `CLAUDE.md:11` · `CLAUDE.md:14` · `CLAUDE.md:23` · `CLAUDE.md:29` · `CLAUDE.md:176` · `x_aval_menos_e_mais.txt:1` · `x_aval_desenho_1225.txt:1` · `x_laco_c30.md:17`

### 1. Os quatro bloqueios

| Bloqueio da c31b | Classificação e conferência |
|---|---|
| **1. Guarda de cadastro** | **Defeito criado pelo diff e aceite incompleto.** A seleção de dias pula um HPD de folga de 5 h com pausa explícita de 10 min que a base recusava. No sentido inverso, a leitura datada devolve zero para um HPD fixo trabalhável de 5 h sem pausa e passa a recusá-lo. A base pulava o piso daquele HPD. Também faltam prova de `save()` para HPD fixo longo com zero e prova da dispensa no fim de semana. `app/escala/models.py:583` · `app/escala/models.py:617` · `app/escala/models.py:633` · `app/ponto/juiz_batida.py:151` · `app/escala/tests/test_hpd_art71.py:71` · `x_diff_base_c31b.patch:1` · `x_laco_c30.md:17` |
| **2. Lista do DP** | **Aceite incompleto.** O GET restringe o quadro ao DP e deduplica por tipo. O filtro já inclui início e fim no próprio dia. A fixture da 157 herda `duracao`, embora o contrato peça `fixo`, e a prova de vigência só acerta a igualdade na ponta do fim. `app/escala/views.py:120` · `app/escala/alimentacao.py:227` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:129` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:144` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:179` · `x_laco_c30.md:18` |
| **3. Admin** | **Regressão criada pelo diff no caso do laudo.** O formulário pode aprovar `duracao=60` com um HPD de 59 min. O `save()` deriva `fixo`, a segunda validação lê os 59 e a exceção sai de `save_model()`. A base já recusava esse HPD durante a validação do formulário. O caminho para 500 decorre da leitura estática. POST real [nao verificado]. `app/escala/admin.py:8` · `app/escala/services/cadastro_tipo.py:376` · `app/escala/models.py:809` · `app/ponto/juiz_batida.py:147` · `x_diff_base_c31b.patch:1` |
| **4. Fecho** | **Prova de rito da sessão.** O laudo registra um recorte de 650 testes com `rc=0`, 27 pulados e 13 falhas esperadas, além de M1–M4 mortos. RED executado contra a c30, identidade dos quatro mutantes, suíte inteira, conferência do Code, restauração exata das fixtures c14 e Opus final novo sobre a mesma árvore estão [nao verificado]. `x_verif_c31b.md:3` · `x_verif_c31b.md:12` · `x_laco_c30.md:19` · `.claude/skills/cura-e-selos/SKILL.md:35` · `x_aval_desenho_1225.txt:1` |

### 2. Guarda mínima para a faixa de 15 minutos

A lei escrita manda **preservar as respostas da base nessa faixa**. Restrinja o percurso datado novo a `jornada > 360`. Para `240 < jornada <= 360`, mantenha o universo e as entradas da base. No HPD, julgue todo par explícito, inclusive em folga, com a chave original e na ordem do mapa. Sem par, pule o piso daquele HPD. No padrão, use a duração se esse era o modo recebido pela validação ou o primeiro par fixo completo. Sem par fixo completo, pule o piso do padrão. Até 240 min, o piso é zero. A aprovação separada da forma do HPD e da geometria dos dois pares continua valendo. `app/escala/models.py:6` · `app/escala/models.py:599` · `app/escala/models.py:696` · `x_diff_base_c31b.patch:1` · `x_laco_c30.md:17` · `x_laco_c30.md:24` · `x_aval_1615.txt:1`

Reaproveite a leitura da forma do HPD para obter as pontas já parseadas e entregue ao mesmo juiz a declaração que a base julgava. A seleção do par pertence ao cadastro, a conversão da pausa em minutos fica em `intervalo_cadastrado`, e a tabela do piso continua única. Um filtro `piso == 60` sozinho apagaria as recusas antigas de 15 min. **Tamanho proposto para essa cura** de dois arquivos de produção, `app/escala/models.py` e `app/ponto/juiz_batida.py`, na ordem de 35–50 linhas alteradas, fora Admin e testes. Contagem exata do patch futuro [nao verificado]. `app/escala/models.py:17` · `app/escala/models.py:577` · `app/escala/models.py:696` · `app/ponto/juiz_batida.py:136` · `x_aval_desenho_1225.txt:1`

### 3. A cura do Admin na origem

A base já tinha a divergência entre as etapas em **outro caso**. Num padrão longo apresentado como `fixo`, sem par e com duração zero, o `clean()` da base pulava o piso. O `save()` derivava `duracao` e recusava o zero. No exemplo específico da c31b, o par HPD de 59 min era medido diretamente pela base, qualquer que fosse o modo recebido, e a recusa já aparecia no formulário. `x_diff_base_c31b.patch:1` · `app/escala/models.py:347` · `app/escala/models.py:795` · `app/escala/models.py:817`

Extraia a derivação que já existe em `TipoEscala.save()` e use essa mesma função no `ModelForm` do Admin, com os campos submetidos, antes da validação do modelo. Assim o formulário recebe o erro do piso com o modo que seria gravado. O `save()` direto segue validando, e a porta `salvar_tipo_no_admin` segue responsável pela gravação. `app/escala/models.py:233` · `app/escala/models.py:809` · `app/escala/admin.py:8` · `app/escala/services/cadastro_tipo.py:376` · `app/docs/LEIS.md:59` · `app/docs/LEIS.md:65`

### 4. Por que o laço volta ao mesmo arquivo

Na c30, o mesmo modelo concentrava a forma do HPD e a geometria que deixava somar duas pausas sobrepostas. A c31b fechou esses casos na escrita. A volta seguinte expôs outras combinações na mesma fronteira, de onde vem a jornada, qual pausa é lida e em que momento o modo é derivado. O histórico completo da c27 está [nao verificado]. O disparo atual está demonstrado pelos dois resumos, de 3 para 4 com o mesmo arquivo. `x_verif_c30.md:1` · `x_verif_c30.md:7` · `x_laco_c30.md:3` · `x_verif_c31b.md:1` · `app/escala/models.py:599` · `app/escala/models.py:677` · `app/escala/models.py:809` · `CLAUDE.md:193`

O lugar da guarda está certo. `TipoEscala` recusa na origem, o juiz lê os minutos, e o quadro projeta o resultado. O ajuste é fazer o modo chegar resolvido à validação de escrita e limitar o novo percurso ao piso de 60. A leitura histórica do DNA livre tem prova própria de número e fonte. `app/escala/models.py:594` · `app/ponto/juiz_batida.py:136` · `app/ponto/juiz_batida.py:419` · `app/relatorios/pendencias.py:135` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:157` · `app/docs/LEIS.md:59` · `app/docs/LEIS.md:60`

### 5. Contrato da próxima volta

| Entrega | Arquivos e testes de aceite | [nao verificado]
|---|---|
| **Guarda e juiz** | Em `app/escala/models.py` e `app/ponto/juiz_batida.py`, provar em `app/escala/tests/test_intervalo_piso_art71_cadastro.py` e `app/escala/tests/test_hpd_art71.py` os casos `test_save_piso60_padrao_e_hpd_fixo_0_59_60` (0 e 59 recusam com motivo e sem gravação, 60 salva), `test_save_preserva_piso15_do_hpd_em_folga_e_aceita_hpd_fixo_sem_par` (5 h/10 explícitos em folga recusa, 5 h sem par fixo passa) e `test_save_dispensa_piso60_no_hpd_indenizavel_de_sabado_e_domingo` (59 salva com a flag, recusa sem ela). Manter os testes dos quatro HPDs falsos, de `None` e `{}`, e da geometria, incluindo segundo par fora do turno, sobreposição e contiguidade na virada. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:63` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:105` · `app/escala/tests/test_hpd_art71.py:71` · `app/escala/tests/test_hpd_art71.py:107` · `x_laco_c30.md:17` |
| **Admin** | Em `app/escala/admin.py` e `app/escala/models.py`, cobrir `test_post_admin_hpd_59_mostra_motivo_e_hpd_60_salva` em `app/escala/tests/test_intervalo_piso_art71_cadastro.py`. Submeter 9 h, modo recebido `duracao` e duração 60. Com HPD de 59, o formulário volta com o motivo e sem gravação. Com HPD de 60, grava como `fixo`. Cobrir também `fixo` sem par e duração zero, que deve devolver o motivo no formulário. `app/escala/admin.py:11` · `app/escala/models.py:809` · `x_verif_c31b.md:11` |
| **Lista única do DP** | Manter a projeção de `app/escala/views.py`, `app/relatorios/pendencias.py` e `app/templates/escala/tipos_lista.html`. Em `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py`, ajustar `test_dp_ve_o_quadro_e_uma_linha_157_de_0_para_60` para o legado sintético `fixo`, zero e flag desligada, com dois vínculos e uma linha. Acrescentar `test_vinculo_que_comeca_hoje_entra_no_quadro`, com um tipo que dependa desse único vínculo. Manter fim inclusivo, exclusões de vigência, supervisor sem quadro e HPD ilegível com código e motivo sem sumir com a 157. `app/escala/alimentacao.py:227` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:173` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:179` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:277` · `x_laco_c30.md:18` |
| **Rito da sessão** | Registrar os dois REDs contra a c30, HPD falso e pares sobrepostos. Registrar os REDs das regressões de 15 min e Admin contra a c31b. Rodar GREEN, identificar os mutantes pelo comportamento, conferir a triagem e a reposição das fixtures `intervalo_indenizavel` de 09–18, preservar as provas O62 e do leitor sem data, colher a suíte inteira e obter Opus final novo sobre a árvore certificada. Se a contagem já passou de três voltas Codex, cabe o escalonamento do item 5(d) além do Opus final. `x_laco_c30.md:19` · `x_aval_desenho_1225.txt:1` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:231` · `.claude/skills/cura-e-selos/SKILL.md:38` |

**Os dois mutantes entram.** Sábado e domingo com a flag ligada devem matar o mutante que limita a dispensa aos dias úteis. Um vínculo exigido pelo GET com `data_inicio == hoje` deve matar a troca de `<=` por `<`. A sobrevivência atual é por inspeção dos testes. Execução [nao verificado]. `app/escala/tests/test_hpd_art71.py:71` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:94` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:153` · `app/escala/alimentacao.py:227` · `x_laco_c30.md:17` · `x_laco_c30.md:18`

**Fila.** SDF automático vai para `SDF-CADASTRO`, com campo nomeado e leitor. A regra na ABRANGÊNCIA e os mínimos por CCT vão para `CCT-CADASTRO-CONTRATO-1112-0915`. Ficam na fila a ampliação do piso de 15, os CSVs e folgas legados, a chave `'00'`, a personalizada vazia, o meio par escalar, a agregação de erros e o diagnóstico de geometria no quadro para legado já gravado. O corte retirou pautas, reacendimento, fecho local e fábrica. A sonda traz `campos_sdf: []` e zero sobreposições. A relação do rótulo `590` com o código 157 está [nao verificado]. `x_laco_c30.md:9` · `x_laco_c30.md:23` · `x_laco_c30.md:24` · `app/docs/BACKLOG.md:1745` · `app/docs/BACKLOG.md:1835` · `app/relatorios/pendencias.py:135` · `x_aval_1615.txt:1` · `x_sonda_prod_1606.txt:24` · `x_sonda_prod_1606.txt:33`

### 6. Perguntas de lei

**Nenhuma trava esta volta.** As candidatas dão as seguintes respostas. `CLAUDE.md:176` · `CLAUDE.md:180` · `app/docs/LEIS.md:138`

- **Escopo, 15 min e encaixe do Admin.** O 1615 e o contrato c30 delimitam o piso de 60 e preservam as respostas de 15 da base. L-001 manda curar o desencontro no cadastro e na validação que recebe os dados. L-004 protege o escopo literal. A PARADA 5 resolve o encaixe técnico. `x_aval_1615.txt:1` · `x_laco_c30.md:17` · `x_laco_c30.md:24` · `app/docs/LEIS.md:59` · `app/docs/LEIS.md:62` · `.claude/skills/paradas-e-avais/SKILL.md:40`
- **Juiz, HPD e apuração.** L-002, L-032 e o aval das 12:25 dão autoridade a `intervalo_cadastrado`. O corte `W12X36-HPD` dá precedência ao horário do dia sobre o padrão. L-020 e L-061 regem a célula e a lâmpada na apuração. L-007 rege o escritor e a trilha. Essas candidatas sustentam a guarda na origem e a projeção no quadro. `app/docs/LEIS.md:60` · `app/docs/LEIS.md:65` · `app/docs/LEIS.md:71` · `app/docs/LEIS.md:80` · `app/docs/LEIS.md:95` · `app/docs/CORTES.md:352` · `x_aval_desenho_1225.txt:1`
- **Indenização, SDF e CCT.** L-031 rege a indenização do suprimido. O 1615 dá a dispensa cadastral de 60 por indenização e o c30 remete o reconhecimento automático de SDF ao cadastro próprio. O campo de mínimo por CCT figura no BACKLOG como sem leitor. Uma interpretação geral da dispensa em todos os ciclos ou da CCT aplicável está [nao verificado]. `app/docs/LEIS.md:79` · `x_aval_1615.txt:1` · `x_laco_c30.md:9` · `app/core/models.py:63` · `app/docs/BACKLOG.md:1835`
- **Bruta ou líquida.** Há pergunta registrada para a apuração no RAMO2-B, com 370 min brutos, 20 de pausa e 350 líquidos. O cadastro usa as pontas brutas, como a base, e a próxima volta conserva essa referência. L-110 exige a resposta da regra nos testes. L-117 reserva lei nova ao corte literal. `app/docs/RELATO.md:4318` · `app/escala/models.py:630` · `x_diff_base_c31b.patch:1` · `app/docs/LEIS.md:136` · `app/docs/LEIS.md:138`

Conferi por leitura estática os 12 blobs alterados contra o patch fornecido. A associação da árvore inteira ao hash `0a11372930b84b5afff78666edfed3c47e5c9c40`, a execução das provas de rito e o comportamento em produção estão [nao verificado]. `x_diff_base_c31b.patch:1` · `x_verif_c31b.md:3`

## 12/12 17:13 · sessao f6ae33dffbc9 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado 1 | proximo: levar ao chat o contraste entre a regra declarada e a simulação de 08/10, e localizar os dias na sombra | onde: x_aval_1530.txt:1

### 1. O que a sonda executa

Os três modos chamam o fechamento mensal real da **mesma árvore**, com `somente_leitura=True`, `calcular_devido=True` e sem lavrar `DiaPago`. Isso inclui no cálculo em memória as empresas guardadas da 09. O parâmetro chega ao motor por `get_motor_cct`, que distingue `0` de `None` explicitamente. `x_sonda.py.txt:23`, `x_sonda.py.txt:27`, `app/ponto/services/fechamento.py:731`, `app/ponto/services/fechamento.py:780`, `app/ponto/services/fechamento.py:961`, `app/core/regua_cct.py:449`

| Modo | Versão efetiva e caminho |
|---|---|
| `por_par` | Força `0` de 08 a 12. Passa pela coleta da fatia e calcula o excedente por par. `app/ponto/motor_calculo_v2.py:2910`, `app/ponto/motor_calculo_v2.py:3364` |
| `declarada` | Passa `None` à fábrica, que fornece ao motor uma função de consulta a `versao_para(dia, empresa, assunto='he')`. A versão efetiva é `None`, `1`, `4`, `6`, `6` nas competências 08 a 12, respectivamente. A consulta usa o dia julgado e o corte da empresa. `app/core/regua_cct.py:449`, `app/ponto/services/cartorio.py:163`, `app/ponto/services/cartorio.py:302`, `app/ponto/janelas.py:72` |
| `por_jornada` | Força `6` nas cinco competências. Executa a fórmula nova quando o grupo tem mais de um par elegível e o previsto é verdadeiro. Os deltas provam que a fórmula fez diferença em 08, 09 e 10. A execução do ramo novo em 11 e 12 está [nao verificado]. `app/ponto/motor_calculo_v2.py:866`, `app/ponto/motor_calculo_v2.py:3362`, `x_medida.txt:6`, `x_medida.txt:11`, `x_medida.txt:17`, `x_medida.txt:23`, `x_medida.txt:26` |

**Zero por construção:** `declarada × por_par` usa a mesma fórmula em 08–10. Em 11–12, a equivalência de versão é entre `declarada` e `por_jornada`. Já `por_jornada × por_par` consegue detectar efeito nas cinco competências, pois o override de `6` atravessa o horizonte. `app/core/regua_cct.py:449`, `app/ponto/services/cartorio.py:163`, `app/ponto/motor_calculo_v2.py:3364`

### 2. O zero da 11 e as linhas de 08 e 10

A contagem anterior deduplica pares fechados por `(entrada, saída)` e agrega por colaborador e dia julgado, inclusive entre fatias. Exige previsto cadastral positivo e informa `=2`, `≥2` e `=2 comuns`, este último excluindo C9, folga trabalhada e dobra. O anexo de exportadas imprime contagens da 09 para as empresas 2, 3 e 4, com **25 dias-colaborador de exatamente dois pares comuns**. Para 08 só imprime a lista `[2]`. Para 10 e 11 a lista de exportadas é vazia. Assim, o anexo não comprova zero de pares na frota de 08/10 nem detalha as linhas da 11 mencionadas no enunciado. `x_entrada_dsr.md:28`, `x_dsr_saida.out.txt:3`, `x_dsr_saida.out.txt:7`, `x_dsr_saida.out.txt:8`, `x_dsr_saida.out.txt:9` [nao verificado]

O motor decide **por grupo de continuidade dentro de uma fatia**. Exige uma das duas classes de motor 12x36 e ciclo cadastrado `12x36`. Dois pares no mesmo dia podem cair em grupos diferentes. Só entram no grupo de HE comum os pares que chegam ao ramo de excedente sem C9. Abertos, dobra e o ramo de feriado previsto com dobra habilitada saem por outros caminhos. O teste do motor é `len(pares) > 1` e `_jornada_do_dia(dia)` verdadeiro, com a versão elegível. A folga trabalhada é classificada à parte na composição do resultado. `app/ponto/motor_calculo_v2.py:1504`, `app/ponto/motor_calculo_v2.py:2795`, `app/ponto/motor_calculo_v2.py:2813`, `app/ponto/motor_calculo_v2.py:2930`, `app/ponto/motor_calculo_v2.py:3218`, `app/ponto/motor_calculo_v2.py:3293`, `app/ponto/motor_calculo_v2.py:3318`, `app/ponto/motor_calculo_v2.py:3362`

- **11:** os 629 registros voltaram iguais nos campos mensais comparados. A saída não distingue ausência de grupos elegíveis, grupos com a mesma HE após janela, pausa e tolerância, ou diferenças que se perdem na composição e no arredondamento mensal. A causa concreta está [nao verificado]. `x_medida.txt:21`, `x_medida.txt:23`, `app/ponto/motor_calculo_v2.py:3225`, `app/ponto/motor_calculo_v2.py:3327`, `app/ponto/motor_calculo_v2.py:3345`, `app/ponto/services/fechamento.py:1203`
- **08 e 10:** o override encontrou dois colaboradores na 08 e três na 10, todos da empresa 2. Isso prova efeito mensal da troca de fórmula nesses dados. A 10 inteira ficou fora da listagem anterior de exportadas. Na 08, a empresa 2 aparece no escopo listado, mas sua contagem não foi impressa no anexo. Os dias e o motivo exato de cada caso estão [nao verificado]. `x_medida.txt:6`, `x_medida.txt:17`, `x_dsr_saida.out.txt:3`, `x_dsr_saida.out.txt:5`, `x_dsr_saida.out.txt:7`

### 3. Sonda por colaborador e dia

Uma chamada real por empresa e competência basta. Cole no shell Django da sombra. A sonda observa os grupos que o próprio motor montou e chama as duas funções reais de faixas sobre os mesmos pares e bases. Imprime a versão declarada, as faixas em minutos e o critério da contagem anterior. O reflexo de DSR continua sendo uma conta semanal. A execução da sonda está [nao verificado]. `app/ponto/services/fechamento.py:414`, `app/ponto/motor_calculo_v2.py:2910`, `app/ponto/motor_calculo_v2.py:2957`, `app/ponto/motor_calculo_v2.py:3093`, `app/ponto/motor_calculo_v2.py:3327`, `app/ponto/motor_calculo_v2.py:3345`

```python
import sys
from collections import defaultdict

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Empresa
from ponto.motor_calculo_v2 import MotorBase
from ponto.services.fechamento import apurar_por_fatia, recalcular_fechamento_mes


def sondar(mes, empresa, agora):
    fechados, grupos = defaultdict(dict), defaultdict(list)

    def observar(frame, evento, resultado):
        if (evento != "return" or resultado is None
                or frame.f_code is not MotorBase.calcular_mes.__code__
                or frame.f_back.f_code is not apurar_por_fatia.__code__):
            return
        locais = frame.f_locals
        if not locais["he_por_jornada"]:
            return
        motor = locais["self"]
        cid = resultado.colaborador_id
        for p in resultado.periodos + resultado.periodos_ft:
            dia = resultado.dia_da_jornada.get(id(p))
            if dia is not None and p.saida is not None and not p.turno_aberto:
                fechados[cid, dia][p.entrada, p.saida] = (
                    (motor._previsto_do_dia(dia) or 0) > 0,
                    not p.folga_trabalhada and p.c9 is None
                    and not motor._feriado_dobra_no_dia(dia),
                )
        for dia, pares in locais["jornadas_he"]:
            if not pares:
                continue
            previsto = motor._jornada_do_dia(dia)
            grupo = dict(fatia=str(locais["data_ini"]), previsto=previsto,
                         versao=motor._versao_he_para(dia),
                         bases=[base for _, base in pares])
            if len(pares) > 1 and previsto:
                grupo["por_par"] = [
                    motor._faixas_do_excedente_do_par(dia, p, base, previsto)
                    for p, base in pares
                ]
                grupo["por_jornada"] = motor._faixas_do_excedente_da_jornada(
                    dia, pares, previsto
                )
            grupos[cid, dia].append(grupo)

    anterior = sys.getprofile()
    try:
        sys.setprofile(observar)
        recalcular_fechamento_mes(
            mes, 2026, empresa_id=empresa, agora=agora, somente_leitura=True,
            lavrar_dias_pagos=False, calcular_devido=True, propagar_falha=True,
        )
    finally:
        sys.setprofile(anterior)

    print("COMP", mes, "EMP", empresa)
    for cid, dia in sorted(fechados.keys() | grupos.keys()):
        flags, gs = fechados[cid, dia].values(), grupos[cid, dia]
        n = len(flags)
        if n >= 2 or any(len(g["bases"]) > 1 for g in gs):
            anterior_ge2 = n >= 2 and all(prev for prev, _ in flags)
            print(f"col{cid}", dia, dict(
                fechados=n, anterior_ge2=anterior_ge2,
                anterior_2_comuns=anterior_ge2 and n == 2
                and all(comum for _, comum in flags), grupos=gs,
            ))


with transaction.atomic(durable=True):
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        cursor.execute("SELECT current_database()")
        if cursor.fetchone()[0] != "sombra":
            raise RuntimeError("Execute no banco sombra")
    agora = timezone.now()
    empresas = list(Empresa.objects.order_by("pk").values_list("pk", flat=True))
    for mes in range(8, 13):
        for empresa in empresas:
            sondar(mes, empresa, agora)
```

### 4. O que muda no pouso e o que o aval exige [nao verificado]

A árvore declara a versão 6 a partir de `2026-11`, conforme a L-124. Fato novo aciona o recálculo da competência do próprio fato. O painel que usa `fechamento_lido` deriva o mensal na leitura, salvo a 09 guardada, cuja leitura serve o gravado. `FechamentoMensal` e `DiaPago` recebem valores na lavra. A sonda mediu o retorno mensal em memória e registrou o mesmo hash do mensal gravado antes e depois. `app/docs/LEIS.md:145`, `app/ponto/services/cartorio.py:163`, `app/ponto/services/fechamento.py:2203`, `app/ponto/views.py:1015`, `app/ponto/services/fechamento.py:780`, `app/ponto/services/fechamento.py:1370`, `app/ponto/services/fechamento.py:1431`, `x_medida.txt:27`

| Competência | Mensal observado com a versão que vai ao ar |
|---|---|
| **08** | Regra por par. Delta declarado zero. Os **+1,39 h de HE** são da simulação forçada. `app/ponto/services/cartorio.py:163`, `x_medida.txt:5`, `x_medida.txt:6` |
| **09** | Regra por par no fluxo normal. Para as empresas guardadas, a leitura usa o gravado e a escrita genérica é barrada. Os **+18,03 h de HE** são da apuração em memória para a Pauta. `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:780`, `app/ponto/services/fechamento.py:1100`, `x_medida.txt:10`, `x_medida.txt:11` |
| **10** | Regra por par. Delta declarado zero. Os **+8,19 h de HE** são da simulação forçada. `app/ponto/services/cartorio.py:163`, `x_medida.txt:16`, `x_medida.txt:17` |
| **11** | Versão 6 habilitada. Zero diferença nos campos mensais dos 629 registros ensaiados. `app/ponto/services/cartorio.py:165`, `x_medida.txt:21`, `x_medida.txt:22`, `x_medida.txt:23` |
| **12** | Versão 6 habilitada. Zero diferença nos campos mensais dos 578 registros ensaiados. `app/ponto/services/cartorio.py:165`, `x_medida.txt:24`, `x_medida.txt:25`, `x_medida.txt:26` |

**Aval:** a restrição de alcance está **satisfeita no mensal ensaiado com `declarada`**. Já o gatilho literal de voltar ao chat foi acionado pela medição forçada de 08 e 10. São os dois resultados a apresentar antes do pouso. O impacto efetivo em valores gravados, telas diárias e TXT de produção está [nao verificado]. O contrato da PAR trata de pareamento e C9, e o aval 1530 autoriza a cura de HE com horizonte próprio. `x_aval_1530.txt:1`, `x_medida.txt:5`, `x_medida.txt:6`, `x_medida.txt:16`, `x_medida.txt:17`, `x_medida.txt:25`, `app/docs/BACKLOG.md:2150`, `app/docs/PROMPTS.md:3658`

### 5. Devido da 09 para a Pauta DP

O **devido novo** vem do lado direito de **`COMP 09 por_jornada × por_par`**, nas três linhas abaixo. O modo `por_par` fornece o devido antigo em memória. O **pago** vem de `valores_do_gravado`. Por rubrica, a cura é `novo − antigo`, outras origens são `antigo − pago`, e a diferença total é `novo − pago`. O anexo mede a cura. Os valores pagos e as demais origens estão [nao verificado]. `x_aval_1530.txt:1`, `x_medida.txt:11`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:125`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:130`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:137`, `app/ponto/portas/regen_exportada.py:77`

| Linha da medida | HE total | HE 50% | HE 50% noturna | HE 100% | HE 100% noturna | Reflexo DSR |
|---|---:|---:|---:|---:|---:|---:|
| `col570`, emp2 · `x_medida.txt:12` | 11,84 | 2,00 | 1,18 | 9,84 | 5,82 | 23,6846 |
| `col820`, emp2 · `x_medida.txt:13` | 2,52 | 2,00 | 0,42 | 0,52 | 0,11 | [nao verificado] |
| `col876`, emp3 · `x_medida.txt:14` | 3,67 | 2,00 | 0,91 | 1,67 | 0,76 | [nao verificado] |

A sonda imprime apenas campos que variaram. Para `col820` e `col876`, o delta do reflexo é zero na comparação, e o valor absoluto não aparece. `x_sonda.py.txt:40`, `x_sonda.py.txt:45`, `x_medida.txt:13`, `x_medida.txt:14`

Na conferência, repeti a janela iniciada em `app/ponto/motor_calculo_v2.py:3246`. Fiz a análise por leitura, sem executar testes nem consultar banco. A identidade Git do checkout está [nao verificado].

## 12/12 17:12 · sessao 8acf2e5ca0d0 · FATIA-NO-NOME-1212-1640 · verificador · origem=Code

RESUMO: verde | bloqueia 0 | proximo: registrar o 1640 e seguir a fila com o formato prospectivo | onde: x_aval.txt:1 [nao verificado]

## 1. Divergências do 1620

| Divergência anterior | Resposta do 1640 |
|---|---|
| O sufixo na linha `OBRA:` fazia o merge perder a declaração da obra. | **Respondida.** `Fatia: 3/5` ou `Fatia: 3/?` fica em linha própria. A declaração exigida pelo corte continua inteira. `x_aval.txt:1`, `app/docs/CORTES.md:638`, `bin/disjuntor.py:1500`, `bin/disjuntor.py:2201`. |
| O gerador de `PROXIMO.md` não emitia a fatia e recusava alteração do texto entre o GO e o armamento. | **Respondida.** O título recebe a fatia quando a sessão escreve o arquivo. O texto produzido por `--encadeia` segue pela própria porta. `x_aval.txt:1`, `bin/codex_pergunta.sh:590`, `bin/codex_pergunta.sh:607`. |
| O `PAREI` do censo exige correspondência literal. | **Respondida.** Apliquei a exclusão de `PAREI`, `ESPERANDO` e `DESPACHO` à linha inteira. A cauda da marca V6 é o ponto de inserção no RELATO. `x_aval.txt:1`, `bin/hook_stop_fila1.py:475`, `bin/hook_stop_fila1.py:910`, `bin/rc_sem_colher.py:162`. |
| A retroatividade contrariaria a L-116. A descrição do BACKLOG precisava ficar fora do ID e do estado. | **Respondida.** O 1640 explicita a vigência prospectiva e fixa a descrição na segunda coluna. `x_aval.txt:1`, `x_leis_vivo.md:137`, `x_leis_vivo.md:157`, `bin/hook_stop_fila1.py:176`. |

## 2. Gramáticas em memória

Usei `DIA-DA-BATIDA-JUIZ-UNICO` como `ID` de exemplo e comparei o controle sem fatia com as duas formas do aval. Nos campos destinados à fatia, os dois valores deram a mesma identidade de obra, a mesma marca e o mesmo estado do controle. `app/docs/BACKLOG.md:1913`, `x_aval.txt:1`, `bin/acorda.py:44`, `bin/hook_stop_fila1.py:279`, `bin/disjuntor.py:1500`, `bin/rc_sem_colher.py:190`.

| Posição | Resultado nos leitores |
|---|---|
| **Título manual do `PROXIMO.md`** — `# PROXIMO ID fatia 3/5` ou `# PROXIMO ID fatia 3/?` | ACORDA lê os mesmos campos e resolve os mesmos caminhos pela pasta. O vigia conserva `POUSADA`/`ENCERRADA`, inclusive na forma legada em lista, e a mesma trava. `colher_rc` e `rito colheita` mantêm a classe armada, terminal ou travada quando as condições originais se cumprem. A comparação integral de `--encadeia` continua protegida pela exceção do aval. `bin/acorda.py:44`, `bin/acorda.py:74`, `bin/rc_sem_colher.py:413`, `bin/rc_sem_colher.py:425`, `bin/rc_sem_colher.py:547`, `bin/rc_sem_colher.py:613`, `bin/colher_rc.py:108`, `bin/rito.py:41`, `bin/codex_pergunta.sh:609`. |
| **Segunda coluna do BACKLOG** — `\| ID \| descrição fatia 3/5 \| em voo \| …` e a variante `3/?` | Hook, vigia, censo, interrupções, handoff e alarme mantêm o ID e o veredito. O escritor de estado segue localizando a primeira célula e medindo a terceira. `ORDEM-VIVA-TOPO` e `RAIAS` mantêm os mesmos IDs. No controle numérico `O9`, fabricante e topo público mantêm ID e estado. O topo público pode omitir a fatia escrita depois do trecho em negrito, pois extrai esse trecho como título. `bin/hook_stop_fila1.py:266`, `bin/hook_stop_fila1.py:288`, `bin/rc_sem_colher.py:701`, `bin/rc_sem_colher.py:839`, `bin/disjuntor.py:3158`, `bin/interrompidas_estado.py:93`, `bin/handoff_sessao.sh:172`, `bin/alarme_sessao_ociosa.py:105`, `bin/backlog_estado.py:36`, `bin/backlog_estado.py:51`, `bin/fabricante_alvo.py:251`, `bin/gerar_backlog_topo.py:19`, `bin/gerar_backlog_topo.py:28`. |
| **Corpo do commit** — `OBRA: ID` e, em outra linha, `Fatia: 3/5` ou `Fatia: 3/?` | B3 e vínculo árvore→obra leem `[ID]`. O leitor do merge de ativação ainda encontra suas duas linhas exatas. O vigia continua lendo `POUSO ID` no assunto. O recibo `APROVA-DIFF` mantém a mesma identidade e o mesmo digest para a mesma árvore. A guarda LEI-AKITA continua lendo sua própria linha. `bin/commit_msg.sh:33`, `bin/commit_msg.sh:43`, `bin/disjuntor.py:1500`, `bin/disjuntor.py:1540`, `bin/disjuntor.py:2465`, `bin/disjuntor.py:2471`, `bin/disjuntor.py:3361`, `bin/rc_sem_colher.py:431`, `bin/tests/test_lei_akita.sh:84`. |
| **Fim da linha de colheita no RELATO** — `- 15:10 colhido ID c25/r.rc (15:05) … fatia 3/5` e a variante `3/?` | As duas formas conservam `(ID, c25/r.rc, 15:05)`, o tipo `colhido` e a hora `15:10`. O mesmo vale para `superado` e para a projeção da marca de aval. Colheita, rito e vigia recebem a mesma chave. `bin/rc_sem_colher.py:162`, `bin/rc_sem_colher.py:190`, `bin/rc_sem_colher.py:209`, `bin/rc_sem_colher.py:487`, `bin/colher_rc.py:96`, `bin/rito.py:41`. |
| **Demais linhas do RELATO** | Stop, B3, alarme e handoff mantêm o recorte do topo. Com `PAREI`, faixa de censo, `ESPERANDO` e `DESPACHO` preservados, leem a mesma trava, produtor e obra. Uma cauda na prosa de `lei:` conserva o primeiro token. O B3 também calcula um hash do texto inteiro de `RESPONDIDA por …` que reconhece uma pergunta de desenho. As duas caudas mudaram esse hash na simulação, mesmo com o mesmo ID. Isso reforça a preservação das respostas já escritas. `bin/hook_stop_fila1.py:540`, `bin/hook_stop_fila1.py:910`, `bin/hook_stop_fila1.py:925`, `bin/hook_stop_fila1.py:1733`, `bin/disjuntor.py:960`, `bin/disjuntor.py:1062`, `bin/disjuntor.py:1121`, `bin/disjuntor.py:4034`, `bin/alarme_sessao_ociosa.py:145`, `bin/handoff_sessao.sh:101`, `x_aval.txt:1`. |

## 3. Lei viva e registro

- **Sem contradição impeditiva.** A linha `OBRA:` atende ao corte de merge e ao escopo literal da L-004. A segunda coluna preserva o teto de 300 caracteres da célula de estado. A anotação na mesma linha do RELATO preserva o teto de 25 linhas, e a vigência prospectiva respeita a L-116. Seguem a ordem de pouso e os docs no marco, pela L-105 e L-106. `x_aval.txt:1`, `app/docs/CORTES.md:638`, `app/docs/CORTES.md:389`, `app/docs/CORTES.md:390`, `x_leis_vivo.md:62`, `x_leis_vivo.md:137`, `x_leis_vivo.md:157`.
- **O registro exige uma entrada em `app/docs/LEIS.md`, no bloco de ATOS.** O literal começa com `aval Ronald:`, que aciona CORTES-REGISTRADOS. A fonte do registro é `app/docs/CORTES.json`, de onde sai `CORTES.md`. O índice exige que o ID conste como ato ou lei mapeada. Para este aval de conduta, cabe a entrada como ato. A L-122 exige ADR quando se inscreve uma lei nova. `x_aval.txt:1`, `app/docs/CORTES.md:342`, `bin/gerar_cortes.py:23`, `bin/tests/test_leis_indice.sh:25`, `app/docs/LEIS.md:207`, `x_leis_vivo.md:140`, `x_leis_vivo.md:145`.
- **A fonte da instrução permanente é `.claude/skills/relato-e-pendentes/SKILL.md`.** O §8 do CLAUDE manda registrar o rito no arquivo que o rege, e essa skill já reúne o formato dos registros de RELATO e BACKLOG. A convenção cabe como adição ao rito existente. `CLAUDE.md:114`, `CLAUDE.md:304`, `.claude/skills/relato-e-pendentes/SKILL.md:15`, `.claude/skills/relato-e-pendentes/SKILL.md:19`.

## 4. Selos que mordem

- **Commit e recibo:** `test_b3_solta_sozinho.sh` cobre declaração e vínculo da árvore, `test_wrapper2_lista_fechada.sh` cobre identidade do recibo e `test_censo_antes_da_vaga.sh` cobre a linha exata do merge de ativação. `bin/tests/test_b3_solta_sozinho.sh:662`, `bin/tests/test_wrapper2_lista_fechada.sh:163`, `bin/tests/test_censo_antes_da_vaga.sh:1809`.
- **Plano e colheita:** `test_acorda.sh` cobra o estado armado, `test_codex_pergunta.sh` protege o plano de outra volta e a comparação após o GO, e `test_colher_rc.sh` e `test_rc_sem_colher.sh` cobrem as chaves V6 e os estados do plano. `bin/tests/test_acorda.sh:524`, `bin/tests/test_codex_pergunta.sh:1252`, `bin/tests/test_codex_pergunta.sh:1259`, `bin/tests/test_colher_rc.sh:167`, `bin/tests/test_colher_rc.sh:224`, `bin/tests/test_rc_sem_colher.sh:1280`.
- **Fila, topo e registro:** `test_hook_estado_e_a_coluna.sh` cobre a fronteira descrição/estado, `test_raias_viva.sh` cobre o ponteiro, `test_parei_estaciona_so_a_obra.sh` cobre o topo, `test_censo_antes_da_vaga.sh` cobre a faixa literal, `test_agente_no_modelo.sh` cobre o despacho por obra e `test_leis_indice.sh` cobra a entrada do ato. `bin/tests/test_hook_estado_e_a_coluna.sh:44`, `bin/tests/test_raias_viva.sh:68`, `bin/tests/test_parei_estaciona_so_a_obra.sh:70`, `bin/tests/test_censo_antes_da_vaga.sh:1229`, `bin/tests/test_agente_no_modelo.sh:212`, `bin/tests/test_leis_indice.sh:33`.

**Observação.** A cópia registra os pousos `0747ffc92` e `1bed50241`. O ordinal real da próxima fatia, o total do contrato, o hash da cópia e um selo que exija a anotação nos quatro registros ficam **[nao verificado]**. `3/5` e `3/?` foram entradas de gramática. Nenhum arquivo foi gravado, nenhum selo foi rodado e nenhum banco foi consultado nesta conferência. `app/docs/RELATO.md:238`, `app/docs/RELATO.md:1223`, `x_aval.txt:1`.

## 12/12 17:11 · sessao 1626eb4705f9 · SAIDA-NOTURNA-NO-DIA-CERTO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: preservar a irmã em todo fecho automático e completar a recuperação D3 e sua medição | onde: app/chamados/signals.py:250 · app/chamados/services/relavra_via.py:181

Os 15 arquivos alterados da cópia conferem com os blobs de destino do patch fornecido. A cópia veio sem `.git`. A identidade do commit e a cadeia c5–c31 ficam [nao verificado]. Rodei 12 testes sem banco e os três do selo de relógio, estes com `unittest.TestCase` no lugar de `django.test.SimpleTestCase`. A suíte Django inteira do hash, o Vigia em produção e o desfecho de col999/#51467 e #56641 ficam [nao verificado]. `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:22` · `app/chamados/tests/test_e4b_c4v7_memoria.py:263` · `app/core/tests/test_selo_teste_sem_relogio.py:67` · `app/docs/BACKLOG.md:2581`

## BLOQUEIO

1. **O fecho automático ainda pode tirar a irmã pronta do Regularizar.** A cauda protege a disputa inteira. O callback protege somente quando o `post_save` veio de uma pergunta cuja via é `fato_ocupado`. Um callback de outra pergunta da mesma disputa passa pelo beco. O comando independente também passa direto pelo classificador e, com `--apply`, chama o fecho. Em memória, executei os corpos da árvore sobre a mesma disputa simulada com pai resolvido e irmã pronta. A cauda devolveu `(0, False)`, o beco classificou `fechavel` e o callback da outra pergunta chamou o beco. Uma vez fechada, a disputa sai da seleção do Regularizar. O RED exercita o callback do carimbo e prova que o POST planta a irmã. O próprio RED confirma que C7 já permite fechar nesse cenário. `app/chamados/services/materializacao.py:2304` · `app/chamados/signals.py:247` · `app/chamados/services/becos.py:25` · `app/chamados/services/becos.py:56` · `app/chamados/management/commands/fechar_becos_disputa.py:39` · `app/chamados/management/commands/fechar_becos_disputa.py:57` · `app/chamados/services/fio.py:121` · `app/chamados/tests/test_a27_recusa_com_dono.py:466`

2. **D3 recupera o terminal falso pelo questionário aberto. A recuperação do acervo e a medição desse caso ficaram incompletas.** O POST relê a disputa aberta sob trava, aceita `fato_ocupado` com lâmpada diferente de `True` fora da tranca e grava a foto da resposta e da validação antes de limpar a projeção. Relavra e Vigia ainda excluem `fato_ocupado` pelo filtro de identidade. Mesmo abrindo esse filtro, o C6 dá uma pergunta ainda validada por morta e a Relavra preserva a validação. Portanto, zero nesse contador sozinho não demonstra que os falsos terminais foram recuperados. O RED cria o estado legado em disputa aberta e prova o POST com trilha. O desfecho dos IDs reais e a medição pedida ficam [nao verificado]. `app/chamados/juizes.py:1980` · `app/chamados/services/acoes_disputa.py:105` · `app/chamados/views.py:1429` · `app/chamados/services/disputa_emissao.py:1730` · `app/chamados/services/relavra_via.py:181` · `app/chamados/services/relavra_via.py:206` · `app/chamados/services/vigia_fio.py:821` · `app/chamados/juizes.py:1617` · `app/chamados/tests/test_a27_recusa_com_dono.py:518`

## 1 e 2 — Contrato e bloqueios da c28

| Item | Veredito e prova |
|---|---|
| **D1 — texto no nascimento** | **Entregue no nominal.** O nascimento grava `data_evento` como 28/10 e usa o instante civil do marco para cobrar 29/10. **Parcial no alcance.** A troca depende de o leitor fornecer uma única data civil. Uma ponta sem lâmpada correspondente e a emissão `batida_sem_par` conservam o texto do emissor. O RED cobre a ponta nominal. A rota usada por #51467 fica [nao verificado]. `app/chamados/models.py:3549` · `app/chamados/juizes.py:1062` · `app/chamados/juizes.py:1071` · `app/chamados/services/disputa_emissao.py:1206` · `app/chamados/tests/test_a27_recusa_com_dono.py:284` |
| **Plantio S em D+1 atribuída a D** | **Entregue.** O derivador ajusta o instante e o registrador recebe `data_turno` separadamente. O RED chama o registrador real e confere timestamp, tipo `S`, argumento `data_turno` e atribuição pelo T1. `app/chamados/services/materializacao.py:777` · `app/chamados/services/materializacao.py:1702` · `app/ponto/registro_batida.py:221` · `app/chamados/tests/test_a27_recusa_com_dono.py:284` |
| **D2 — ato da recusa S148** | **Entregue para a regra literal da lâmpada.** Relê a célula, exige `is True` na porta de carimbo e grava via, autor, lavra, motivo e ocorrência na mesma transação. `False` e `None` preservam a batida alheia e registram a recusa sem terminal. Os REDs cobrem o PK oposto, o reenvio com o mesmo motivo e o rollback depois de escrever ocorrência ou lavra. O teste sem banco cobre `1`, frescor e relógio único. `app/chamados/services/materializacao.py:1904` · `app/chamados/models.py:3701` · `app/chamados/models.py:3775` · `app/chamados/tests/test_a27_recusa_com_dono.py:299` · `app/chamados/tests/test_a27_recusa_com_dono.py:337` · `app/chamados/tests/test_selo_a8_autor.py:96` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:113` |
| **D3, REDs nominais e Vigia** | **Parcial.** Há reprodução sintética de 28/10, colisão sem falso terminal e reabertura manual com trilha. O RED de D3 simula a projeção legada depois de uma colisão real. Recuperação automática e elegibilidade no Vigia ausentes para essa via. Resultado de produção [nao verificado]. `app/chamados/tests/test_a27_recusa_com_dono.py:236` · `app/chamados/tests/test_a27_recusa_com_dono.py:518` · `app/chamados/services/relavra_via.py:171` · `app/chamados/services/vigia_fio.py:819` |
| **c28-1 — data velha sob trava** | **Fechado.** Saiu a retomada após antecipação. A validação relê a pergunta, limpa `_dfd_memo` e barra a divergência antes do carimbo. O plantio também limpa o memo no ramo de intervalo que reutiliza a instância. O RED troca 28 por 29 antes da trava e exige zero carimbos. `app/chamados/services/validacao.py:763` · `app/chamados/services/validacao.py:790` · `app/chamados/services/materializacao.py:2134` · `app/chamados/tests/test_a27_recusa_com_dono.py:500` |
| **c28-2 — veto de C7 e recibo** | **Fechado quanto ao veto e à contagem. Parcial quanto à irmã.** O desligamento volta a carimbar a muda. O comando e a cauda usam o retorno de `fechar`. A irmã ainda pode perder a entrada pelo caminho do bloqueio 1. `app/chamados/models.py:2272` · `app/chamados/management/commands/encerrar_perguntas_com_fato.py:89` · `app/chamados/services/materializacao.py:2324` · `app/chamados/tests/test_a27_recusa_com_dono.py:410` · `app/chamados/tests/test_a27_recusa_com_dono.py:436` |
| **c28-3 — rollback e reconferência do item comum** | **Fechado.** O `atomic` por item cobre a classe A relida sob trava e a ação inteira. O RED injeta a mesma exceção após ato, projeção e batida do segundo item e exige que só o primeiro persista. O Fio, a web e o chat usam as portas existentes. `app/chamados/services/validacao.py:1194` · `app/chamados/tests/test_a27_recusa_com_dono.py:376` · `app/chamados/services/fio.py:941` · `app/chamados/views_cobrar.py:279` · `app/core/views_ia.py:181` |
| **c28-4 — devolução fora do D2** | **Fechado.** Lote e passivo conservam a validação da colisão diurna sem criar `DEVOLUCAO`. A devolução unitária O261 continua onde já existia, para resposta de hora recusada sem terminal. `app/chamados/services/materializacao.py:2507` · `app/chamados/services/passivo_validado.py:624` · `app/chamados/services/validacao.py:294` · `app/chamados/services/validacao.py:844` · `app/chamados/tests/test_a27_recusa_com_dono.py:357` |

## 3 e 4 — Leitores, escritores e unidades

| Campo | Quem escreve e quem lê |
|---|---|
| **`via_resolucao`** | `carimbar` escreve o código `fato_ocupado` pela projeção. `carimbar_identidade` rejeita essa via. O C6 ainda a lê no conjunto de identidade. O recibo lê via e instante como **recusa terminal sem criar batida**. Cauda, callback e D3 também leem a via. Relavra e Vigia a usam para exclusão. `app/chamados/models.py:3031` · `app/chamados/models.py:3658` · `app/chamados/models.py:3782` · `app/chamados/models.py:3819` · `app/chamados/juizes.py:1657` · `app/chamados/services/materializacao.py:977` · `app/chamados/signals.py:250` · `app/chamados/juizes.py:1986` · `app/chamados/services/relavra_via.py:181` |
| **Autor** | `request_user.pk` alimenta `materializada_por_id`. A ocorrência recebe `autor_user` pelo mesmo usuário, em campo próprio, e a nota usa o autor na deduplicação. O passivo relê o autor do carimbo. A validação tem `validada_por` e o autor do ato em separado. D3 fotografa quem validou. `app/chamados/models.py:3709` · `app/chamados/services/materializacao.py:1947` · `app/chamados/services/nota.py:95` · `app/chamados/services/passivo_validado.py:615` · `app/chamados/services/validacao.py:171` · `app/chamados/services/disputa_emissao.py:1730` |
| **Instantes** | A recusa tira um `now()` e passa o mesmo datetime ao carimbo, ao C6 e à lavra. `materializada_em` marca o ato. `julgado_em` marca a lavra e entra no teste de frescor. `janela_expira_em` é uma **data civil local**. Sem ato novo de resposta ou validação, `DecisaoPergunta.registrar` salva só a projeção. O timestamp da batida e a janela S148 em segundos têm origem no registrador. `app/chamados/services/materializacao.py:1939` · `app/chamados/models.py:3707` · `app/chamados/models.py:3745` · `app/chamados/models.py:5150` · `app/chamados/veredito_lavrado.py:107` · `app/chamados/veredito_lavrado.py:224` · `app/chamados/veredito_lavrado.py:283` · `app/ponto/registro_batida.py:213` |
| **Motivo** | `motivo` identifica o marco cobrado. `recusa_motivo` é texto de até 240 caracteres. Escrevem nele o materializador, a recusa do admin, a resposta que exige decisão e a porta de identidade quando recebe motivo, como no dedup. O catálogo usa substring para `COLISAO`. `_carimbar_recusa` compara o texto inteiro para detectar mudança, e O261 compara a foto que inclui esse texto. O log O261 corta em 160 caracteres. O flip procura a expressão de **paridade** `batida vizinha #`, distinta de `vs batida #`. `app/chamados/juizes.py:1055` · `app/chamados/models.py:3081` · `app/chamados/services/materializacao.py:1575` · `app/chamados/services/materializacao.py:1914` · `app/chamados/services/materializacao.py:1937` · `app/chamados/services/validacao.py:191` · `app/chamados/services/validacao.py:333` · `app/chamados/services/validacao.py:1036` · `app/chamados/services/disputa_emissao.py:1592` · `app/chamados/models.py:3831` · `app/chamados/services/fio.py:1861` · `app/chamados/catalogo/recusa.py:96` · `app/ponto/services/flip_auto.py:139` |
| **Dia e texto** | `gravar_dia_do_fato` escreve `data_evento` como dia do turno para perguntas de fato. Fio compara esse dia ao dia do chamado. O plantio o passa como `data_turno`; o T1 atribui a batida pelo turno que a reclama. D1 usa a data **civil** do marco nominal só para o texto. A API publica o texto e `data_evento` em chaves distintas. `app/chamados/services/fio.py:75` · `app/chamados/services/fio.py:1067` · `app/chamados/juizes.py:351` · `app/chamados/services/materializacao.py:1702` · `app/ponto/turnos.py:3079` · `app/chamados/models.py:3550` · `app/api/views.py:1136` |

**O colaborador pode ver o sufixo no Meu Atendimento web.** O cartão mostra o motivo cru quando cai no ramo sem via nem pendência de admin. A colisão com lâmpada apagada ou indeterminada agora deixa a via vazia. Com `fato_ocupado`, o mesmo cartão diz “já havia batida registrada”. A API de perguntas omite `recusa_motivo`, e a ocorrência de sistema usa a tradução do catálogo, sem o PK. O modal da supervisão e o explicador leem o motivo cru no ramo de pendência. O sufixo novo entra na recusa comum de hora. O par que precisa voltar por inteiro e a âncora `data_hora` montam seus textos antes ou fora desse ponto. `app/templates/chamados/partials/_card_atendimento.html:192` · `app/chamados/tests/test_a27_recusa_com_dono.py:322` · `app/api/views.py:65` · `app/api/views.py:1128` · `app/chamados/services/materializacao.py:1945` · `app/templates/chamados/partials/modal_fio.html:230` · `app/chamados/services/explicador.py:113` · `app/chamados/services/materializacao.py:1743` · `app/chamados/services/materializacao.py:1839`

## 5 a 8 — Fecho, escopo, folha e testes [nao verificado]

**5. Pode ficar aberta indefinidamente pelo caminho protegido.** Enquanto uma irmã continuar validada, respondida e sem materialização, ela continua no inventário. A guarda não tem prazo nem agenda outro plantio. O evento que quita o caso nominal é um novo Regularizar que processa a última pronta e chega à cauda com C7 liberando. O teste prova a batida da irmã após o POST. A asserção do `fechada_em` depois desse POST está ausente. O beco pode fechar antes da quitação pelo caminho do bloqueio 1. `app/chamados/services/materializacao.py:2304` · `app/chamados/services/materializacao.py:2394` · `app/chamados/services/materializacao.py:2507` · `app/chamados/services/fio.py:941` · `app/chamados/tests/test_a27_recusa_com_dono.py:490`

**6. Escopo.** Saíram a antecipação, o commit separado, as opções de contagem e a devolução genérica. A lavra acrescenta `estrito=True` no `except` existente para propagar a falha D2. O `ExitStack` desfaz a transação da colisão e restaura a instância. D1 reutiliza a leitura dos marcos e D2 reutiliza a lâmpada e os escritores existentes. As duas guardas automáticas tomam o inventário existente, com alcance diferente entre cauda e callback. D1 roda em todo nascimento `hora` que satisfaz as condições do texto, inclusive nas pausas com data civil única. `app/chamados/services/validacao.py:763` · `app/chamados/services/materializacao.py:1904` · `app/chamados/services/materializacao.py:2304` · `app/chamados/services/materializacao.py:2490` · `app/chamados/veredito_lavrado.py:263` · `app/chamados/models.py:3550` · `app/chamados/juizes.py:1094` · `app/chamados/signals.py:247`

**7. Há caminho indireto para mudar valores.** D1 formata texto. D2, na tentativa recusada, para depois de o S148 devolver a colisão, antes da criação de `Batida`. Se a irmã preservada for plantada num Regularizar posterior, a nova batida aciona o recálculo no commit, que grava o mensal lido pela exportação. A guarda de data também pode barrar a validação antes de ela agendar seu recálculo. A competência entregue continua sujeita às guardas existentes. A regeneração explícita do passivo em exportada depende de plantio efetivo. Qualquer mudança de valor, rubrica ou exportação para os casos citados fica [nao verificado]. `app/chamados/models.py:3558` · `app/ponto/registro_batida.py:213` · `app/ponto/registro_batida.py:254` · `app/chamados/services/validacao.py:794` · `app/chamados/services/validacao.py:827` · `app/ponto/services/fechamento.py:1086` · `app/ponto/services/fechamento.py:1385` · `app/ponto/services/fechamento.py:2194` · `app/ponto/services/fechamento.py:2210` · `app/folha/export.py:825` · `app/chamados/services/passivo_validado.py:528`

**8. Mutantes e perda de prova.** O anexo da c30 registra os 21 mutantes com falha e 394 testes verdes na candidata. O mutante sobrevivente da c28 dependia da próxima iteração da antecipação, removida neste recorte. No hash fornecido, troquei em memória `autor_user` da ocorrência por `None`. Os 11 testes D2 sem banco passaram. A suíte inteira com esse mutante fica [nao verificado]. O reenvio do A27 chama `_carimbar_recusa` com a string já gravada, sem repetir o registrador. O A27 da base conservou as quatro asserções, agora com lâmpada real acesa. Já o BUG-PAR força `True` na saída quando a via está vazia, preservando a prova de rollback do par e deixando a prova de lastro real fora desse caso. O teste da Central grava a projeção direto para verificar o recibo. `x_red_c30.txt:1` · `x_red_c30.txt:22` · `app/chamados/services/validacao.py:781` · `app/chamados/services/materializacao.py:1947` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:116` · `app/chamados/tests/test_a27_recusa_com_dono.py:72` · `app/chamados/tests/test_a27_recusa_com_dono.py:327` · `app/chamados/tests/test_bug_par_projetado.py:292` · `app/chamados/tests/test_bug_par_projetado.py:955`

## FILA

- O T1 já devolve o dia civil quando nenhum turno reclama a batida. A lâmpada também já pode vir `acesa=True` por dispensa, com `luz=None`. O D2 usa o retorno literal do leitor vigente. Uma ocorrência dessas no recorte de produção fica [nao verificado]. `app/ponto/turnos.py:3080` · `app/ponto/turnos.py:3114` · `app/ponto/services/cartorio.py:877` · `app/chamados/juizes.py:1071` · `app/chamados/models.py:3704`
- `remover_motivo` ainda pode anunciar `fechada` sem usar o retorno da porta. O descompasso já existia com os retornos antigos de `fechar`. O veto geral da c28 ampliava esse caso e saiu do recorte. `app/chamados/models.py:2273` · `app/chamados/models.py:2514`

## 12/12 17:11 · sessao e9205ecbd422 · CRON-LIBERA-B3-1212-1650 · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: devolver ao Ronald para corrigir a linha DESENHO do aval | onde: bin/disjuntor.py:155

**1. Premissas.** Os anexos batem. `1b3a42487` é o prefixo do commit `1b3a42487151ec1f38c2db8789f1acf872730ea2`. O laudo identifica a árvore `1419be8df4fb0533b04d05e4412dab62cb624b15`, a base `da8da484c77d7d3d841dcb090c496068bee2f8b6` e a aprovação final da c26 com `APROVA-DIFF`. O PROXIMO e o RELATO registram o B3 ainda armado pela reprovação **DESENHO** da c16. O laudo registra a inteira da c26 verde com 19.962 testes. A conferência dos objetos Git, do recibo no diretório final e do estado persistido do B3 fica `[nao verificado]`. `x_aval.txt:1`, `x_proximo.md:45–49`, `x_relato_obra.txt:1,119`, `x_laudo_c26.md:1–6,49,62`.

**2. Linha DESENHO.** O leitor exige estes campos. `bin/disjuntor.py:155–159,965–1043`.

| Campo | O que o leitor exige |
|---|---|
| Cabeçalho | `DESENHO CRON-NAO-CABE-SOMBRA-87-MIN:`. O prefixo é literal após limpar a ponta esquerda da linha. A obra precisa aparecer antes do primeiro `:`. `bin/hook_stop_fila1.py:577–582`, `bin/disjuntor.py:669–679,1023–1029`. |
| `lei=` | Um de `juiz unico`, `escritor unico`, `celula soberana`, `lampada 4a`. O leitor põe em minúsculas, tira acentos e apara espaços, pontos e vírgulas. O campo termina antes de `pergunta=`, `\|`, `;` ou no fim da linha. `bin/disjuntor.py:155,623–624,1029–1033`. |
| `pergunta=` | Texto até o fim da linha, com pelo menos um token com letra ou dígito além de pelo menos um `arquivo:linha` válido dentro da pergunta. O caminho tem extensão, é relativo à raiz, aponta para arquivo regular sem symlink e a linha existe. Qualquer referência com cara de `arquivo:número` inválida no corpo derruba a linha toda. `bin/disjuntor.py:155–159,965–1012,1031–1038`. |
| `-- aval <ID>` | O registro exige a citação do aval e a baixa da pergunta como `RESPONDIDA`. O parser da linha DESENHO não valida o ID do aval nem a autoria. `.claude/skills/paradas-e-avais/SKILL.md:20–39`, `bin/disjuntor.py:1015–1043`. |

Passei ao leitor real, em memória, a linha reconstruída a partir de `x_aval.txt:1`. Com `lei=corrente por arquivo` retornou `[]`, inclusive ao acrescentar uma `pergunta=` com texto e o sítio válido `.claude/skills/crons-e-tabuleiro/SKILL.md:25`. Trocando **só para controle sintático** por `lei=juiz unico`, o leitor retornou `desenho`. A corrente por arquivo é uma regra escrita da seção 7, mas está fora dos quatro nomes aceitos. Para manter a via DESENHO, Ronald precisa indicar qual lei aceita fundamenta a decisão, explicitar a pergunta e o sítio, e manter a citação do aval. Se quiser usar `corrente por arquivo` como valor de `lei=`, o leitor teria de passar a aceitá-lo por corte próprio. `x_aval.txt:1`, `CLAUDE.md:107`, `.claude/skills/crons-e-tabuleiro/SKILL.md:21–27`, `bin/disjuntor.py:155,1028–1038`, `x_leis_vivo.md:140`.

No merge, `bin/commit_msg.sh` detecta `MERGE_HEAD` e passa a árvore do índice a `--merge-obra`. A porta exige `OBRA: <id>`, confere o `APROVA-DIFF` e classifica o diff do próprio merge. Em mão única, a cadeia é `estado_b3 → julga_b3 → decide_b3 → linhas_libera_b3`. A decisão lê as duas primeiras linhas úteis do topo e só consome um DESENHO novo, fora da fotografia do disparo e ainda não usado, com `mtime` suficiente e estado gravado. Em mão dupla, a porta já retorna com aviso após conferir o recibo. A classificação do diff real do merge está `[nao verificado]`. `bin/commit_msg.sh:19–41`, `bin/disjuntor.py:1214–1244,1886–1930,2027–2035,2064–2088,2375–2410,4819–4830`.

**Nenhuma outra via já fecha com este aval e este laudo.** A solta por ACHADO/`ERRO-BOBO` não cobre a reprovação DESENHO da c16. A via `RESPONDIDA` existe, mas exige a pergunta de desenho baixada por aval elegível, nenhuma pergunta da obra em aberto e um opus final independente **aberto e aprovado depois** desse aval, com a linha de handback e a árvore exigidas pelo código. O RELATO fornecido ainda traz o `PAREI` da obra. A c26 já estava aprovada às 16:47, antes do 1650, e seu laudo diz que `ERRO-BOBO` não se aplica. `.claude/skills/paradas-e-avais/SKILL.md:23–39`, `bin/disjuntor.py:688–712,1121–1139,1175–1192,1951–2009`, `x_relato_obra.txt:1,119`, `x_proximo.md:48–49`, `x_laudo_c26.md:62`.

**3. Árvore, recibo e lei viva.** Uma solta manual válida por DESENHO fica sem amarra de árvore no B3. Nas vias com árvore amarrada, o juiz compara a árvore **que o commit do merge grava** com a aprovada, excluindo `app/docs/`. O digest também exclui `app/docs/` e cobre o restante do diff `HEAD → árvore do merge` quando há `bin/` ou `migrations/`. Portanto, um commit anterior exclusivamente de docs não altera o digest **se o diff restante for idêntico**. O digest do merge efetivo está `[nao verificado]`. `bin/disjuntor.py:1411–1423,1897–1902,2405–2431,2460–2483,2532–2559`.

O commit avulso só para guardar o `LEIS.md` esbarra na **L-106**. As 173 linhas vivas estão fora do diff aprovado, mas o **arquivo** cruza o diff da c26. O rito é preservar o texto vivo na resolução do marco, inclusive a atualização autorizada da L-083 para 04:16, sem `checkout` nem `restore` do arquivo. A L-004 manda devolver a divergência literal antes de executar. Nos demais pontos conferidos, o 1650 mantém o 1525, o pouso próprio e suas guardas. A marca dos 15 selos vence em **14/12 às 23:59**, conforme o 1225. Outros atos vivos de hoje fora do dado fornecido estão `[nao verificado]`. `x_leis_vivo.md:62,112,133–135,149`, `app/docs/CORTES.json:499–504`, `x_laudo_c26.md:15`, `x_aval_1525.txt:1`, `x_conferencia_1525.md:14–18`, `x_relato_obra.txt:119`, `app/core/tests/marca_cron15.py:7–18,30`.

**4. Ordem do pouso, depois de corrigir o aval.** [nao verificado]

1. Conferir o texto corrigido, registrar a linha válida no topo e confirmar o B3 livre. Colher `integral_c25/r.rc=0` dos **três** selos. Às 16:46 só `test_b3_solta_sozinho` havia fechado com `0`. O laudo aceita a integral da c25 para a c26 porque registra `bin/` idêntico. O `rc` final, a solta gravada e o `confere.rc` estão `[nao verificado]`. `x_aval.txt:1`, `x_laudo_c26.md:14,49–51`, `x_proximo.md:46–49`, `bin/disjuntor.py:1886–1930,3371–3409`.
2. Na vez da obra, depois da PETREA, guardar `crontab -l` na pasta da obra e preparar a resolução do `LEIS.md` antes do ato de publicação. Confirmar que não há outro `bin/deploy.sh` em curso e que merge e install ficarão fora da corrente **06:27 a ~09:00** e fora da sombra. A troca do quarto argumento de `encadeado.sh` de segundos relativos para prazo em epoch torna relevante qualquer elo em voo. `x_proximo.md:45,49`, `x_conferencia_1525.md:18`, `x_laudo_c26.md:15–18,38,43`.
3. Fazer **merge `--no-ff --no-commit` → resolver preservando o vivo → commit com `OBRA:` e recibo correspondente → deploy**, no mesmo ato. Confirmar o smoke da L-083 e registrar o resultado no RELATO. `x_leis_vivo.md:112,135,149`, `.claude/skills/raias-e-pouso/SKILL.md:17–19`, `x_conferencia_1525.md:18`, `x_laudo_c26.md:44`.
4. Fazer **`install --seco` → um dry do `detectar_par_relampago` sem `--apply`, com a contagem no RELATO → `install` → `check` verde**. O `check` confirma o host porque o `install` pode sair com `0` sem confirmar a gravação. O retroativo de 27/11 a 10/12 fica no BACKLOG. Se houver revert depois do install, restaurar com `crontab <arquivo guardado>`. O laudo registra que o render da main anterior falhava, por isso a volta usa o arquivo guardado. `x_conferencia_1525.md:14–18`, `x_laudo_c26.md:18–19,35,43`. [nao verificado]

**Horário e sombra.** Entre 17:00 e a sombra das 00:00, a janela informada fica fora da corrente da manhã. Isso não prova que a sombra esteja desocupada: o laudo registrou um `--rodar` em curso, com término `[nao verificado]`. O deploy normal exige o ensaio de hoje verde e consulta a sombra sem adquirir `sombra.lock`. Se for preciso refazer o ensaio, `--refazer` e `--bloco` precisam da trava. Com o ensaio válido e as condições do laudo cumpridas, o rito pode seguir nessa janela, sem esperar a próxima sombra agendada. O carimbo, a ocupação atual e a ausência de outro deploy estão `[nao verificado]`. `x_laudo_c26.md:16–17,30`, `bin/deploy.sh:132–149`, `bin/sombra.sh:20–23,542–565,568–583`.

**Observação do laudo.** A folga de 87 s pode virar estouro do orçamento até 08:42:05 nas medições simuladas de 13 e 14/12. O laudo coloca isso na fila e registra zero sobreposições na simulação. `x_laudo_c26.md:23–26`.

Nenhum passo do aval foi executado. Rodei apenas `linhas_libera_b3` em memória, sem escrever arquivos, rodar testes ou consultar banco. `bin/disjuntor.py:1015–1043`.

## 12/12 17:10 · sessao 1b3ac22332b9 · MAPA-LIGADO-1212-1640 · verificador · origem=Code

RESUMO: verde | bloqueia 0 | proximo: registrar a medida e a referencia da B em aval e fechar a linha da fatia | onde: x_backlog.txt:1189, x_backlog.txt:2423 [nao verificado]

**1. Números e causa.** Batem como classificação dos diffs. O anexo cobre 60 voltas em 18 obras. Das 24 com dado, 23 cairiam em `INTEIRA` por `Python novo`, mesmo com mapa fresco, e uma pode admitir recorte. O leitor compara o SHA do mapa com a candidata e devolve o primeiro motivo de inteira. Um `.py` adicionado dispara essa guarda antes da seleção, inclusive quando é teste. `x_aval.txt:1`, `x_ganho.md:3`, `x_ganho.md:7`, `bin/suite_impacto.py:111`, `bin/suite_impacto.py:232`, `bin/suite_impacto.py:236`, `bin/suite_impacto.py:263`

**Observação de prova.** A chamada da função real pela sonda, exigida pela L-003, está [nao verificado]. O anexo sustenta a classificação das 23 voltas, e a execução efetiva das suites está [nao verificado]. O recorte do `CRON-15/volta_c1` e o resultado das 36 voltas sem dado também estão [nao verificado]. `app/docs/LEIS.md:61`, `x_ganho.md:3`, `x_ganho.md:13`, `x_ganho.md:15`

**2. Lei, corte e coluna.** A opção A substitui integralmente o aval das 13:06, fecha só a fatia do gerador e preserva a guarda de `.py` novo e a inteira de pouso e pré-opus. A opção B fica registrada para consulta. Se for retomada, a exceção para teste Python novo conflita com o contrato vigente e precisa de aval que o altere. O registro cabe no commit de um marco, conforme L-106. `x_aval.txt:1`, `x_backlog.txt:2423`, `x_texto_b.txt:3`, `app/docs/PROMPTS.md:1683`, `app/docs/PROMPTS.md:3471`, `bin/suite.sh:266`, `app/docs/LEIS.md:62`, `app/docs/LEIS.md:132`

A medida e o ponteiro da B cabem na **4ª coluna, `aval`**, em `x_backlog.txt:1189`. A 3ª coluna, `estado`, já tem **1.447 caracteres** com os espaços laterais, acima dos 300 da L-109. A B literal tem 673 caracteres. Um registro que cabe em 193 caracteres, contando os espaços laterais, é o seguinte. `x_backlog.txt:1189`, `x_texto_b.txt:3`, `app/docs/BACKLOG.md:734`, `app/docs/LEIS.md:135`, `bin/backlog_estado.py:51`

> MAPA-LIGADO-1212-1640 (A), 12/12: 23/24 com dado → INTEIRA por Python novo com mapa fresco. B arquivada para quando a pista virar gargalo: logs/MAPA-LIGADO-1212-1306/ganho/texto_proposto.txt.

**3. Linhas e leitores.**

- **`x_backlog.txt:2423`** — começar a 3ª coluna com `**FECHADA** 12/12 pelo MAPA-LIGADO-1212-1640 (A)`, seguido do motivo curto. `DEVOLVIDA` e `espera o Ronald` ficam fora dos marcadores reconhecidos. O Stop, o handoff e o leitor de cabeças das raias usam o juiz de fechamento. `bin/hook_stop_fila1.py:66`, `bin/hook_stop_fila1.py:103`, `bin/hook_stop_fila1.py:176`, `bin/hook_stop_fila1.py:307`, `bin/handoff_sessao.sh:184`, `bin/rc_sem_colher.py:717`
- **`x_backlog.txt:1189`** — acrescentar o registro à célula `aval` existente. Nessa linha, `SAIU DA GRADE` está na descrição e `CONGELADA` está no aval. O juiz da fila procura o estado na terceira coluna, então essas frases não dão baixa mecânica. O indicador de inteiras por pouso lê recibos, janelas e merges. `app/docs/BACKLOG.md:1188`, `bin/hook_stop_fila1.py:176`, `bin/hook_stop_fila1.py:188`, `bin/suite_impacto_estado.py:28`, `bin/suite_impacto_estado.py:42`
- **`ORDEM-VIVA-TOPO` e `RAIAS`** — só precisam de ajuste se o fechamento mudar o topo ou a ordem vigente. Na cópia, o topo aponta para `ORDEM-VIVA-1012-1105`. O Stop e o handoff leem o ponteiro, e `rc_sem_colher.py` lê as raias. O ponteiro vivo está [nao verificado]. `app/docs/BACKLOG.md:8`, `app/docs/BACKLOG.md:9`, `bin/hook_stop_fila1.py:266`, `bin/handoff_sessao.sh:71`, `bin/rc_sem_colher.py:679`

A conferência ficou em leitura. Nenhum arquivo foi alterado, nenhum teste foi rodado e nenhum banco ou log de produção foi consultado. A presença do arquivo apontado para a B em produção está [nao verificado]. [nao verificado]

## 12/12 17:09 · sessao 3091d7384207 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: corrigir a validade do carimbo no complemento e registrar no TSV a PK aceita pelo juiz | onde: app/ponto/services/cartorio.py:1658

Conferi os 42 blobs do `x_diff_obra.patch` com a cópia. Todos batem com os prefixos do anexo. A atribuição independente ao commit `4c3c60062b9166179588070b7e8f9d875e2f1c24` e à base `7f73a7391c96f750cd43a91eef97c7acc2b70baa` fica [nao verificado] porque a cópia veio sem `.git`. `x_diff_obra.patch:1`

## BLOQUEIO

1. **O complemento aceita um carimbo nominal vencido quando o piso de adesão avança.** Em memória, adaptei a fixture da parcial com marco faltante. A primeira lavra gravou `FURO_SEM_COBRANCA`. Com o piso três dias depois da célula, o complemento contou `status_completaveis=1`. A lavra normal, com os mesmos insumos, gravou `FURO_PRE_ADOCAO` com outra impressão. O complemento extrai o marcador dos protestos antigos. Quando o carimbo nominal traz `marcador=None`, ele passa pela comparação mesmo quando o piso atual exigiria `pre_adocao:1`. Com `apply_`, esse caminho pode gravar o status junto ao protesto vencido. `app/ponto/services/cartorio.py:1653` `app/ponto/services/cartorio.py:1747` `app/ponto/services/cartorio.py:1001` `app/ponto/tests/test_dia_da_batida_resto35a8.py:491` `app/ponto/tests/test_dia_da_batida_resto35a8.py:530`

2. **O TSV do P13 avulso perde a testemunha aceita.** Em memória, acrescentei uma batida retratada às 05:50 à fixture que já tinha a viva das 06:00. O juiz devolveu `(True, 'slot', 2)`. O TSV devolveu `sim`, `slot_janela`, `fonte=sonda` e exibiu só a PK 1, retratada. A coleta descarta a testemunha retornada, ignora a chamada à janela feita de dentro do seletor e preenche a janela com a primeira batida da consulta bruta suplementar. Assim, a linha pode confirmar a materialização sem trazer a batida que a provou. `app/chamados/juizes.py:269` `app/chamados/juizes.py:302` `app/chamados/management/commands/medir_ramo_slot_celula.py:94` `app/chamados/management/commands/medir_ramo_slot_celula.py:110` `app/chamados/management/commands/medir_ramo_slot_celula.py:122` `app/ponto/tests/test_dia_da_batida_resto35a8.py:658`

## 1. Bloqueios da a22

| Ponto do laudo | Estado na a26 |
|---|---|
| **1. Complemento chamava o supra-juiz** | **Parcial.** A chamada a `classificar_dia` foi retirada do caminho do complemento. O teste exige zero chamadas no caso nominal e no de pré-adoção. A validade do carimbo ainda falha no sentido inverso, descrito no bloqueio 1. `app/ponto/services/cartorio.py:1653` `app/ponto/services/cartorio.py:1727` `app/ponto/tests/test_dia_da_batida_resto35a8.py:736` |
| **2. Grade julgava um lote e descartava a resposta** | **Fechado.** `turnos_para_grade` chama diretamente o carregador com a ata da montagem. O teste exige uma leitura para dois colaboradores e exatamente um pareamento por colaborador, com sua ata. A montagem intermitente usa duas passadas, uma para a reserva e outra para o resultado, e consome ambas. `app/ponto/turnos.py:3373` `app/ponto/tests/test_dia_da_batida_resto35a8.py:793` `app/escala/utils.py:1601` `app/escala/utils.py:2048` |

A pendência da **ata legada** fechou para o caso cobrado pela a22. O pulo nominal exclui o `FURO_PRE_ADOCAO` legado, e o teste exige relavra com a mesma impressão nominal. A retirada de **`Batida`** também fechou no código. A assinatura perdeu o parâmetro e o teste da porta confere que ela chama o corpo sem repassá-lo. `app/ponto/services/cartorio.py:1678` `app/ponto/tests/test_dia_da_batida_resto35a8.py:761` `app/ponto/services/cartorio.py:1275` `app/ponto/tests/test_dia_da_batida_resto35a8.py:535`

## 2. `minutos_previstos` e o teto

**Não muda.** Sem pendências, `_dia_j` é `dia`. Com pendências, `_dia_ate_o_teto` copia o dicionário, troca as colunas `missing` ainda pendentes por `None` e redefine apenas `celulas`, `n_ok` e `n_casadas`. O adaptador do supra acrescenta o insumo de dia sem trabalho e preserva o previsto. O supra normaliza ausente ou falso para `0`, com a mesma interpretação que as guardas do Cartório dão a esse valor. Os dois leitores recebem o mesmo previsto no julgamento. `app/ponto/services/cartorio.py:962` `app/ponto/services/cartorio.py:1652` `app/ponto/services/cartorio.py:1676` `app/ponto/services/cartorio.py:1376` `app/ponto/supra_juiz.py:80` `app/ponto/supra_juiz.py:248`

## 3. Universo de `ids_da_carga`

**Nos caminhos conferidos, o lote cobre quem a grade pede.** O reconciliador filtra as empresas e aplica `--limit` antes de construir a carga e iterar a mesma lista. O calendário monta a carga com o próprio colaborador. O histórico pré-carregado pelo reconciliador pode ter mais colaboradores que a seleção final, todos das empresas pedidas. O carregador só julga os `ids` solicitados na chamada. `app/ponto/management/commands/reconciliar_grade.py:86` `app/ponto/management/commands/reconciliar_grade.py:121` `app/ponto/management/commands/reconciliar_grade.py:128` `app/colaboradores/services/calendario.py:354` `app/colaboradores/services/calendario.py:456` `app/ponto/turnos.py:3181`

A API interna aceita um `cid` fora de `_colabs` e aceita um lote misto, pois a consulta filtra por PK. Se o `cid` faltar no histórico, o resultado da grade é vazio. Se a carga receber PKs de várias empresas, pode ler essas marcas, mas julga só o `cid` pedido. Não encontrei um chamador da grade que passe um colaborador fora da própria carga. `app/ponto/turnos.py:3320` `app/ponto/turnos.py:3168` `app/ponto/turnos.py:3181` `app/ponto/turnos.py:3377` `app/escala/utils.py:1584`

**Chamam sem `ids_da_carga`** o P13 avulso, o propositor e o pré-julgamento do reconciliador. Em `turnos.py`, também chamam sem ele `turnos_do_colab`, `dia_das_batidas`, `dias_das_batidas_identificadas`, `dia_do_turno_da_batida`, `marcacoes_cruas_por_dia`, as duas vias de `julgar_evento_da_batida` e as duas cargas de `_turnos_e_dias`. `app/chamados/juizes.py:299` `app/ponto/propositor.py:364` `app/ponto/management/commands/reconciliar_grade.py:90` `app/ponto/turnos.py:1876` `app/ponto/turnos.py:3060` `app/ponto/turnos.py:3069` `app/ponto/turnos.py:3100` `app/ponto/turnos.py:3137` `app/ponto/turnos.py:3264` `app/ponto/turnos.py:3266` `app/ponto/turnos.py:3355` `app/ponto/turnos.py:3363`

## 4. Escritores, leitores e eixo temporal

| Campo | Quem escreve e quem lê |
|---|---|
| `saida_sem_entrada.data`, `hora_tentativa`, `data_evento` | As APIs põem no contexto o dia julgado da tentativa e o confirmam pela batida gravada. `hora_tentativa` é a hora civil local da recepção. A emissão grava `data_evento` na pergunta. Plantio e P13 de `hora` leem esse dia, com o contexto como fonte legada. `data_hora` compara o instante declarado. `app/api/views.py:628` `app/api/views.py:738` `app/api/views_core.py:617` `app/api/views_core.py:727` `app/chamados/services/disputa_emissao.py:461` `app/chamados/services/materializacao.py:634` `app/chamados/juizes.py:278` `app/chamados/juizes.py:413` |
| `Batida.pk`, `colaborador_id`, `timestamp`, `tipo`, `retratada_em`, `pergunta_origem_id` | A porta grava colaborador, instante e tipo, e a retratação anota `retratada_em`. A materialização anota a origem. C6 lê origem para o vínculo e colaborador, instante e tipo para a janela. P13 de `hora` confirma a PK viva pelo mapa. O desvio mede minutos de relógio local desde a meia-noite do dia julgado. O fuso padrão é `America/Sao_Paulo`, com `USE_TZ`. `app/ponto/registro_batida.py:223` `app/ponto/registro_batida.py:342` `app/chamados/services/materializacao.py:1760` `app/chamados/services/carga_pergunta_viva.py:111` `app/chamados/juizes.py:246` `app/chamados/juizes.py:302` `app/chamados/services/desvio_escala.py:59` `app/config/settings/base.py:94` |
| `Turno.data_turno`, `dias_por_pk`, piso | `turnos.py` escreve o dia do turno e projeta o mapa por PK. O sinal do save passa o mapa ao Cartório. O callback pós-commit relê pela porta. Adesão toma o primeiro dia do histórico vivo. Propositor, reconciliador, retroativo, supra, autópsia e abandono leem o mapa, o piso ou o dia do turno. `app/ponto/turnos.py:330` `app/ponto/turnos.py:3114` `app/ponto/turnos.py:3172` `app/ponto/signals.py:28` `app/ponto/signals.py:166` `app/ponto/services/cartorio.py:2447` `app/ponto/services/adesao.py:28` `app/ponto/propositor.py:364` `app/ponto/management/commands/reconciliar_grade.py:94` `app/ponto/management/commands/emitir_furo_retroativo.py:70` `app/ponto/management/commands/supra_juiz.py:118` `app/ponto/management/commands/e6_piso_autopsia.py:67` `app/ponto/management/commands/marcar_abandono_provisorio.py:57` |
| Grade, `impressao`, `ata`, `protestos`, `veredito`, `veredito_via`, `julgada_em`, status | A grade escreve previsto, realizado, colunas, órfãs e cobertura da jornada. Para a impressão, o Cartório usa as marcas da vizinhança civil e lê DNA, cobertura, chamados e fio. Para `n_bat`, usa as marcas atribuídas ao dia. A porta grava a lavra e o carimbo. O complemento relê a impressão e os protestos. A retenção relê veredito e protestos. `app/escala/utils.py:1352` `app/escala/utils.py:1953` `app/escala/utils.py:2214` `app/ponto/services/cartorio.py:1593` `app/ponto/services/cartorio.py:1643` `app/ponto/services/cartorio.py:1655` `app/ponto/services/cartorio.py:2201` `app/ponto/portas/celula.py:1286` `app/ponto/portas/celula.py:1374` `app/folha/export.py:1430` |
| `dia_da_jornada`, detalhe de rubricas, mensal | O motor publica `dia_da_jornada[id(periodo)]` nos próprios objetos do resultado. A projeção de folga e o DIFF leem essa identidade. `do_dia` fornece `previsto_min`, `dia_de_trabalho` e `pontualidade`, que o DIFF exibe. O fechamento grava o mensal que a consulta guardada e a folha leem. `app/ponto/motor_calculo_v2.py:2744` `app/ponto/motor_calculo_v2.py:3011` `app/ponto/calculador/alimentacao.py:377` `app/ponto/calculador/regras.py:767` `app/ponto/management/commands/diff_calculador.py:158` `app/ponto/management/commands/diff_calculador.py:220` `app/ponto/services/fechamento.py:1369` `app/folha/export.py:819` |

## 5. Juízes restantes, exceções e motor

- **No diff**, D/D+1 delimita candidatas por hora civil. A aceitação usa o mapa por PK. O `except Exception` do P13 já existia, e a avaliação do slot agora fica fora dele. O núcleo e o reconciliador acrescentam `ValueError` por falta de dia. A projeção por identidade passa a expor `KeyError` quando falta um período no mapa. A guarda do complemento e a consulta suplementar do TSV têm os defeitos descritos nos bloqueios. `app/chamados/juizes.py:285` `app/chamados/juizes.py:834` `app/ponto/calculador/nucleo.py:124` `app/ponto/management/commands/reconciliar_grade.py:98` `app/ponto/calculador/alimentacao.py:390` `x_diff_obra.patch:1`
- **FILA da base.** Restam **35 sítios `J`**, em 30 registros, e a célula estrutural segue vermelha. Exemplos são a data civil no gate de férias do TXT, o fallback de `DiaPago`, a sequência sem pares do oráculo, a escolha posicional de completude e a herança de jornada do motor. A projeção civil para marca sem turno reclamante também já existia dentro do juiz. A obra-mãe ainda deve a meta `0` do aval. `app/ponto/tests/test_contract_no_batida_date.py:255` `app/ponto/tests/test_contract_no_batida_date.py:265` `app/ponto/tests/test_contract_no_batida_date.py:306` `app/ponto/tests/test_contract_no_batida_date.py:329` `app/ponto/tests/test_contract_no_batida_date.py:413` `app/core/contratos_estruturais.py:225` `app/ponto/turnos.py:3114` `app/ponto/propositor.py:277` `x_aval_1750.txt:1`
- **`motor_calculo_v2.py` está intocado no diff fornecido.** A igualdade independente do arquivo com o blob da base fica [nao verificado]. `x_diff_obra.patch:1`

## 6. Mutantes e força das provas

- **Sobreviveu no recorte local** o mutante que remove só a guarda de `marcador is False` no complemento. Passaram os dez testes dirigidos de Cartório, incluindo previsto zero, as duas parciais e a ata legada. O teste de previsto zero verifica a **lavra** de `PREVISTO_COM_DIA_INDEFINIDO`; o teste do **complemento** exercita os marcadores `True` e `None`. O resultado desse mutante na suíte inteira fica [nao verificado]. `app/ponto/services/cartorio.py:1660` `app/ponto/tests/test_dia_da_batida_resto35a8.py:453` `app/ponto/tests/test_dia_da_batida_resto35a8.py:736`
- O anexo da a25 registra **402 verdes** na candidata e quatro mutantes mortos. Na cópia, passaram 36 testes dos três módulos em memória que carregaram. O módulo do selo depende de `django.test`, ausente neste ambiente. Executei seu contador por AST e todas as contagens da tabela bateram, incluindo **90** no C6. A suíte Django inteira da a26 fica [nao verificado]. `x_red_a25.txt:1` `x_red_a25.txt:5` `app/chamados/tests/test_e4c_f5_duble_conforme.py:8` `app/chamados/tests/test_e4c_f5_duble_conforme.py:20` `app/chamados/tests/test_e4c_f5_duble_conforme.py:40`
- O noturno do C6 conserva os dois `assertFalse`, agora com o mapa por PK injetado. O apoio avulso deriva dia civil no dublê, e a prova do juiz real em `ponto` cobre a escolha **vinculada**, com e sem carga. Já o caso avulso com três candidatas injeta os dois mapas. O teste da grade substituiu a expectativa da chamada redundante por uma verificação de corte e identidade do lote. A prova de leitura única usa ORM e pareador dublados. Contagem de SQL em produção [nao verificado]. `app/chamados/tests/test_e3_c8b_sem_banco.py:432` `app/chamados/tests/e3_c8b_apoio.py:135` `app/ponto/tests/test_dia_da_batida_resto35a8.py:580` `app/chamados/tests/test_c6_p13_sem_banco.py:88` `app/chamados/tests/test_e3_c8b_sem_banco.py:585` `app/ponto/tests/test_dia_da_batida_resto35a8.py:793`

## 7. Folha, TXT e competência

- **O conteúdo de um TXT futuro pode mudar pela retenção.** A relavra de `FURO_PRE_ADOCAO` para `FURO_SEM_COBRANCA` conserva `furo` e perde a dispensa de retenção por código. Esse resultado entra na classificação que o export lê. Mudança de veredito ou ata também pode acionar recálculo mensal. Em `--apply`, abandono provisório pode abrir faltas em datas diferentes, a partir do dia do turno, sujeitas à aprovação. `app/ponto/tests/test_dia_da_batida_resto35a8.py:230` `app/ponto/tests/test_dia_da_batida_resto35a8.py:243` `app/ponto/supra_juiz.py:49` `app/folha/export.py:1373` `app/folha/export.py:1430` `app/folha/export.py:869` `app/ponto/portas/celula.py:1073` `app/ponto/portas/celula.py:1124` `app/ponto/management/commands/marcar_abandono_provisorio.py:57` `app/ponto/management/commands/marcar_abandono_provisorio.py:72`
- **Os números do DIFF e da autópsia podem mudar.** Ambos passaram a agrupar pelo dia julgado. A projeção de folga também entra na lavra `oraculo`, em savepoint, enquanto o export lê `DiaPago` da versão `motor`. Na competência guardada, o DIFF lê o mensal gravado e o fechamento mantém a guarda de escrita. Qualquer diferença efetiva de valor de folha, linha de TXT ou competência já exportada fica [nao verificado]. `app/ponto/management/commands/diff_calculador.py:93` `app/ponto/management/commands/diff_calculador.py:175` `app/ponto/management/commands/e6_piso_autopsia.py:67` `app/ponto/services/fechamento.py:1085` `app/ponto/services/fechamento.py:1473` `app/ponto/services/fechamento.py:1505` `app/folha/porta_export.py:290`

## 12/12 17:05 · sessao b9fbe542ec85 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: preservar as recusas de 15 min, alinhar a validação do Admin, completar os testes de aceite e fechar os selos | onde: app/escala/models.py:617

Os 12 arquivos alterados batem com os hashes de conteúdo do diff fornecido. A associação da árvore inteira ao commit e à base está [nao verificado]. O anexo registra 650 testes com `rc=0`, 27 pulados e 13 falhas esperadas. `x_diff_base_c31b.patch:1` · `x_red_c31b.txt:1` [nao verificado]

## BLOQUEIO — contrato final

| Entrega | Estado e prova |
|---|---|
| **1. Guarda de cadastro** | **Parcial.** `save()` chama `full_clean()`, e a guarda usa `intervalo_cadastrado(self, data)` com as pontas do mesmo dia. Há testes de save para 0/59/60 no padrão, 59/60 no HPD, dispensa no padrão e no HPD de segunda, os quatro HPDs falsos e a geometria. O zero no HPD fixo é provado no leitor, e a dispensa no fim de semana ficou sem prova. A faixa de 15 min também mudou em duas direções. Um HPD de folga com 5 h e pausa explícita de 10 min, antes recusado, agora é pulado. Um HPD trabalhável de 5 h em modo fixo sem pausa, antes aceito, agora é recusado, embora o contrato tenha posto essa ampliação na fila. `app/escala/models.py:583` · `app/escala/models.py:617` · `app/escala/models.py:627` · `app/escala/models.py:817` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:13` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:105` · `app/escala/tests/test_hpd_art71.py:71` · `app/escala/tests/test_hpd_art71.py:107` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:205` · `x_diff_base_c31b.patch:1` · `x_contrato_laco_c30.md:24` |
| **2. Lista única do DP** | **Parcial.** O GET usa a data civil local, seleciona os tipos com vínculo vigente por `pk__in` e projeta o gerador da guarda. O quadro mostra a 157 uma vez com dois vínculos, mantém a linha ao encontrar HPD ilegível e fica oculto ao supervisor. O filtro implementa as duas pontas inclusivas. O teste prova o fim no próprio dia, mas a fixture da 157 usa `duracao`, embora o aceite peça `fixo`, e nenhum vínculo que o GET exige começa em `HOJE`. `app/escala/views.py:120` · `app/escala/alimentacao.py:227` · `app/relatorios/pendencias.py:135` · `app/templates/escala/tipos_lista.html:30` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:129` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:144` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:173` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:193` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:277` |
| **3. Recusa com mensagem no Admin** | **Parcial.** O formulário pode validar um turno de 9 h em modo `duracao`, com 60 min e um HPD de 59 min. O `save()` deriva `fixo` pelo par do HPD e a segunda validação recusa os 59 min. `save_model()` deixa a exceção escapar, caminho de 500 por leitura estática. A base já recusava esse HPD na validação do formulário, pois media o par do HPD independentemente do modo. POST no Django [nao verificado]. `app/escala/admin.py:11` · `app/escala/services/cadastro_tipo.py:376` · `app/escala/models.py:809` · `app/ponto/juiz_batida.py:147` · `x_diff_base_c31b.patch:1` |
| **4. Fecho** | **Parcial.** Por inspeção, a c30 falha nos testes novos dos HPDs falsos e da sobreposição. O anexo dá GREEN e quatro mutantes mortos, mas só identifica os mutantes por número. A execução dos REDs contra a c30, a correspondência M1–M4, a suíte inteira, a conferência da triagem pelo Code e o Opus final novo sobre a mesma árvore estão [nao verificado]. As provas do leitor histórico e do DNA livre estão na cópia. O diff não traz arquivos de fixture de produção. A restauração exata das fixtures da c14 está [nao verificado]. `x_delta_c30_c31b.patch:1` · `x_red_c31b.txt:1` · `x_contrato_laco_c30.md:19` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:157` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:231` · `x_aval_desenho_1225.txt:1` |

## Laudo c30 e geometria

- **HPDs falsos — fechado** no `save()` e no quadro. `[]`, `False`, `0` e `""` agora recebem erro de mapa. `None` e `{}` continuam válidos quanto à forma e o teste confirma que ambos são gravados e relidos. O GET prova código e motivo para cada falso, mantendo a 157. `app/escala/models.py:696` · `app/escala/tests/test_hpd_art71.py:107` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:277`
- **SDF — fechado para este aceite, exceção automática na FILA.** Com a flag desligada, a semanal trabalhável de jornada longa e pausa zero é recusada e entra no quadro. A sonda traz `campos_sdf: []`. A tela orienta a conferência manual. `x_contrato_laco_c30.md:9` · `x_sonda_prod_1606.txt:40` · `app/escala/models.py:583` · `app/templates/escala/tipos_lista.html:35`
- **Sobreposição — fechada na origem.** O `save()` recusa a duplicação de `12:00–12:30` e o teste exige a mensagem e confirma que nada foi gravado. Se um legado com esses dois pares já estiver gravado, o quadro ainda soma 30 + 30 e o omite, pois chama o gerador do piso, enquanto `clean()` chama a geometria separadamente. A sonda encontrou zero sobreposições. `app/escala/models.py:347` · `app/escala/models.py:677` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:63` · `app/ponto/juiz_batida.py:151` · `app/relatorios/pendencias.py:135` · `x_sonda_prod_1606.txt:24`

| Caso | Comportamento |
|---|---|
| Virada e pausas contíguas | Mede cada ponta em minutos relativos à entrada, módulo 24 h. `19–07`, com `23:45–00:15` e `00:15–00:45`, passa. O início da segunda pode coincidir com o fim da primeira. `app/escala/models.py:672` · `app/escala/models.py:687` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:74` |
| Segundo par fora do turno ou pares em ordem invertida | O segundo fora da janela é recusado com as próprias pontas na mensagem. Um segundo par inteiramente anterior ao primeiro é recusado como sobreposição. O teste cobre ambas as recusas. `app/escala/models.py:677` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:63` |
| Um par só | Primeiro par completo passa pela geometria e pelo piso aplicável. Segundo par escalar isolado, sem par completo no HPD, deixa o `save()` derivar `duracao`. O teste preserva o DNA livre e os 60 min históricos nesse caso. `app/escala/models.py:304` · `app/escala/models.py:662` · `app/escala/models.py:809` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:164` |
| Par pela metade | O leitor ignora meio par escalar. O wizard ainda limpa as duas pontas do segundo se faltar uma. O HPD com só `hii` ou `hfi` recebe erro de forma. `app/escala/models.py:274` · `app/escala/models.py:723` · `app/escala/services/cadastro_tipo.py:234` · `app/escala/tests/test_horarios_por_dia.py:80` |

A base aceitava, por exemplo, `08–17` com primeiro par `12–13` e segundo `16:45–17:15`. A c31b recusa o segundo par. Na sonda, só o 548 tem dois pares, `09:15–10:40` e `14:15–15:40`, separados e em ordem. As pontas do turno do 548 e a aceitação de todos os cadastros vigentes após a mudança estão [nao verificado]. A trinca `fixo, 0, false` vem sob o rótulo `590`. Sua associação ao código 157 está [nao verificado]. `x_diff_base_c31b.patch:1` · `app/escala/models.py:677` · `x_sonda_prod_1606.txt:8` · `x_sonda_prod_1606.txt:33`

## HPD ilegível nas portas de escrita

- **Admin, erro de forma.** Quando o valor chega como não mapa ao `ModelForm`, `clean()` já levanta a mensagem antes de `save_model()`. O caminho de 500 acima é o da recusa posterior por divergência de modo. O POST real para cada um dos quatro valores está [nao verificado]. `app/escala/admin.py:7` · `app/escala/services/cadastro_tipo.py:376` · `app/escala/models.py:347` · `app/escala/models.py:696`
- **Wizard e chamado de folga.** O wizard normaliza JSON não mapa para `{}`. Se a validação do modelo receber um HPD legado preservado ou encontrar outro erro, o wizard devolve a mensagem pela resposta da ação. O chamado de folga preserva o HPD e também traduz `ValidationError` em mensagem. Uma chamada direta a `salvar_tipo` para personalizada com não mapa verdadeiro pode falhar em `.items()` antes da normalização. O wizard já normalizou o valor nesse ponto. `app/escala/views_wizard.py:53` · `app/escala/views_wizard.py:108` · `app/escala/services/cadastro_tipo.py:45` · `app/escala/services/cadastro_tipo.py:219` · `app/escala/services/cadastro_tipo.py:267` · `app/chamados/services/limbo_folgas.py:91` · `app/chamados/views.py:433`
- **Save, cópia e derivação.** `save()` e `objects.create()` propagam `ValidationError` ao chamador. A cópia do Plano omite HPD e traduz eventual exceção em mensagem. A derivação clona o HPD legado e pode abortar no `save()` dentro da transação. O chamador encontrado é um comando de gestão, onde isso é exceção de CLI. Um endpoint HTTP dessa derivação está [nao verificado]. `app/escala/models.py:817` · `app/escala/services/cadastro_tipo.py:391` · `app/escala/views.py:155` · `app/escala/services/cadastro_tipo.py:425` · `app/escala/services/escala_auto_executor.py:102` · `app/escala/management/commands/ajustar_escalas_auto.py:95`

## Escritores, leitores e efeito nos números

| Dado ou função | Escrita, leitura, unidade e dia |
|---|---|
| Pontas, pares, HPD, ciclo e CSVs | Wizard/serviço e Admin gravam o cadastro. `_hpd_declara_intervalo` alimenta a derivação de modo no `save()`. `_validar_forma_horarios_por_dia` valida o mapa inteiro. `_intervalos_para_validar` usa `eh_dia_trabalho`, `_override_do_dia` e `marcos_do_dia` nos sete weekdays da segunda de referência, com o mesmo dia para as pontas e o juiz. São horários civis e weekdays `0–6`. Em `12x36`/`24x48`, a fase mora no vínculo e a guarda considera os sete weekdays possíveis. `app/escala/views_wizard.py:18` · `app/escala/services/cadastro_tipo.py:219` · `app/escala/models.py:203` · `app/escala/models.py:224` · `app/escala/models.py:599` · `app/escala/models.py:843` · `app/core/datas_cravadas.py:39` |
| Modo, duração, flag e jornada | `save()` deriva `fixo`/`duracao`. Wizard e Admin podem gravar a duração em minutos, e o Admin pode gravar a flag. `intervalo_cadastrado` lê duração ou soma as pausas do dia. `violacoes_intervalo_piso_legal` aplica a tabela à jornada bruta das pontas e lê a flag para dispensar 60. A guarda vira erro e o relatório vira linha. `minutos_jornada` é outro dado, derivado na criação pelo serviço nos ciclos previstos e lido pelo C2. `app/escala/models.py:103` · `app/escala/models.py:577` · `app/escala/models.py:630` · `app/escala/models.py:809` · `app/escala/services/cadastro_tipo.py:240` · `app/escala/services/cadastro_tipo.py:279` · `app/ponto/juiz_batida.py:136` · `app/escala/services/cadastro_realidade.py:311` |
| Vigência, acesso, identidade e quadro | A porta de vínculo grava FK, início, fim e `ativa`. O GET lê esses campos uma vez para o dia civil local. Vínculo inativo com fim cobrindo o dia entra, e inativo sem fim fica fora. Setores ativos alimentam `tem_perfil`, que aceita DP e o alias `dp_rh`. O quadro lê PK, código, descrição, editabilidade e permissão de edição. A view e o relatório montam a projeção em memória. `app/colaboradores/services/vinculo.py:276` · `app/colaboradores/services/vinculo.py:289` · `app/colaboradores/services/vinculo.py:639` · `app/colaboradores/mixins.py:78` · `app/colaboradores/mixins.py:126` · `app/escala/views.py:120` · `app/escala/alimentacao.py:227` · `app/templates/escala/tipos_lista.html:41` |
| Data e DNA da célula | `montar_dna` congela modo e marcos. A porta da célula grava o DNA e a data. `periodos_do_dia` lê o DNA livre e os minutos históricos com `celula.data`, o dia civil de início do turno. A chamada histórica sem data usa `date.today()`. `app/ponto/management/commands/gerar_celulas.py:73` · `app/ponto/portas/celula.py:341` · `app/ponto/juiz_batida.py:170` · `app/ponto/juiz_batida.py:410` |

**Com os mesmos dados, a leitura estática indica números preservados.** Motor e calculador seguem pelo leitor histórico sem data. As pausas batidas vêm da ata, e o C2 continua subtraindo os minutos históricos do DNA livre. O espelho lê a apuração. O TXT recebe mês e ano, recalcula em leitura e registra a exportação pela porta existente. Uma edição efetivamente gravada pode mudar insumos pela regeneração e invalidação mensal já existentes. Diferença em rubrica, espelho ou TXT de produção [nao verificado]. `app/ponto/motor_calculo_v2.py:769` · `app/ponto/motor_calculo_v2.py:935` · `app/ponto/calculador/alimentacao.py:471` · `app/ponto/juiz_batida.py:419` · `app/escala/services/cadastro_realidade.py:300` · `app/relatorios/pdf_espelho.py:174` · `app/folha/views.py:113` · `app/folha/views.py:182` · `app/folha/views.py:266` · `app/escala/services/cadastro_tipo.py:309` · `app/escala/services/cadastro_tipo.py:362`

**Há um juiz do piso e duas leituras de minutos.** Para HPD de 15 min e par escalar de 60, o juiz datado entrega 15 ao cadastro e o leitor histórico entrega 60 ao DNA livre. Os testes distinguem as duas respostas e preservam número e fonte. O leitor do previsto líquido também existe na base, para os minutos já descontados. O diff traz guarda, quadro, testes e registros de censo. Pautas, reacendimento, fecho local e fábrica ficaram fora do diff, conforme os avais. `app/escala/models.py:583` · `app/escala/models.py:633` · `app/ponto/juiz_batida.py:136` · `app/ponto/juiz_batida.py:159` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:157` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:188` · `app/escala/utils.py:2358` · `x_diff_base_c31b.patch:1` · `x_aval_1615.txt:1`

## Mutantes e FILA

- **Dois mutantes sobrevivem por inspeção dos testes do diff.** Restringir a dispensa a padrão e HPDs de segunda a sexta passa, pois sábado e domingo são testados com a flag desligada. Exigir início `< hoje` no GET passa, pois todos os vínculos exigidos começaram antes de `HOJE`. Execução desses dois mutantes [nao verificado]. `app/escala/tests/test_hpd_art71.py:71` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:94` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:153` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:179`
- **Verde sem chegar ao piso.** O teste de `'00'` prova que `clean()` aceita a chave. O leitor busca `'0'` ou `0`, e a fixture sem pontas escalares deixa o piso sem jornada para julgar. A prova positiva da base de HPD legal via `full_clean()` foi substituída por provas de `save()`. No O62, o resultado esperado de sexta/sábado segue 90/60 com número e fonte. A fixture de sábado agora declara 15, o que distingue a leitura histórica da datada. `app/escala/tests/test_hpd_art71.py:12` · `app/escala/models.py:224` · `app/escala/models.py:627` · `app/escala/tests/test_hpd_art71.py:71` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:157` · `x_diff_base_c31b.patch:1`
- **FILA do contrato.** Exceção automática SDF e cadastro de mínimos por CCT ficam nas obras nomeadas. Também ficam na fila a queda antiga do Plano com CSV `'0,7'`, demais CSVs e folgas ilegíveis, chave `'00'`, personalizada vazia, diagnóstico do meio par escalar e agregação de erros. A autorização para ampliar a faixa dos 15 min fica na fila. A ampliação já presente no diff integra o bloqueio 1. `x_contrato_laco_c30.md:23` · `x_contrato_laco_c30.md:24` · `app/templates/escala/tipos_lista.html:116` · `app/escala/models.py:416` · `app/escala/models.py:849` · `app/relatorios/pendencias.py:149`

## 12/12 17:02 · sessao adb17ed84eb8 · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

RESUMO: vermelho 1 | proximo: tratar a entrada de A8 em volta autorizada | onde: app/core/tests/testes_sem_relogio.txt:151

### O que mudou

- Retirei somente a linha de `test_a27_recusa_com_dono.py`. A execução isolada do selo estático ainda aponta `test_selo_a8_autor.py`, que já congela o relógio e cuja entrada ficou fora da remoção autorizada. [Lista:24](/home/ronald/wt-codex-saida-noturna-no-dia-certo-165843/app/core/tests/testes_sem_relogio.txt:24) · [A8:28](/home/ronald/wt-codex-saida-noturna-no-dia-certo-165843/app/chamados/tests/test_selo_a8_autor.py:28) · [Selo:74](/home/ronald/wt-codex-saida-noturna-no-dia-certo-165843/app/core/tests/test_selo_teste_sem_relogio.py:74)
- Corrigi o dublê da cascata com `via_resolucao=''` e `VIA_FATO_OCUPADO`. Acrescentei uma colisão com outra pergunta pronta na disputa para exercitar a guarda. As asserções originais foram preservadas e o teste passou isoladamente. [Dublês:272](/home/ronald/wt-codex-saida-noturna-no-dia-certo-165843/app/chamados/tests/test_e4b_c4v7_memoria.py:272) · [Asserções:287](/home/ronald/wt-codex-saida-noturna-no-dia-certo-165843/app/chamados/tests/test_e4b_c4v7_memoria.py:287) [nao verificado]

### Itens 2 e 3

**2. Sim.** O receiver está registrado para `PerguntaDisputa`. O modelo declara `via_resolucao` com padrão vazio e `VIA_FATO_OCUPADO` como constante da classe. O ramo `raw` retorna antes das duas leituras. [Receiver:241](/home/ronald/wt-codex-saida-noturna-no-dia-certo-165843/app/chamados/signals.py:241) · [Campo:3082](/home/ronald/wt-codex-saida-noturna-no-dia-certo-165843/app/chamados/models.py:3082) · [Constante:3008](/home/ronald/wt-codex-saida-noturna-no-dia-certo-165843/app/chamados/models.py:3008)

**3. O censo estático encontrou zero outros dublês incompletos chegando às implementações reais.**

- `_becos_post_save_pergunta` recebe os dois dublês da cascata. [Cascata:272](/home/ronald/wt-codex-saida-noturna-no-dia-certo-165843/app/chamados/tests/test_e4b_c4v7_memoria.py:272)
- `carimbar` e `_carimbar_recusa` recebem os dois atributos no ensaio D2. Os dublês OS6 que executam `carimbar` real carregam as constantes do modelo e recebem a via da fábrica de perguntas. [D2:47](/home/ronald/wt-codex-saida-noturna-no-dia-certo-165843/app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:47) · [OS6 chamados:358](/home/ronald/wt-codex-saida-noturna-no-dia-certo-165843/app/chamados/tests/test_os6_relogio_memoria.py:358) · [OS6 ponto:203](/home/ronald/wt-codex-saida-noturna-no-dia-certo-165843/app/ponto/tests/test_os6_turno_aberto_saida.py:203) · [Fábrica:35](/home/ronald/wt-codex-saida-noturna-no-dia-certo-165843/app/chamados/tests/duble_pergunta.py:35)

### Mutante

Apliquei o patch abaixo em memória. Sem a guarda, a cascata acrescentou `('fechar', 10)` e falhou na asserção original da ordem das chamadas. [Asserção:288](/home/ronald/wt-codex-saida-noturna-no-dia-certo-165843/app/chamados/tests/test_e4b_c4v7_memoria.py:288) [nao verificado]

```diff
--- a/app/chamados/signals.py
+++ b/app/chamados/signals.py
@@ -247,10 +247,6 @@
     def _fechar():
         from core.observ import engolir
         with engolir('chamados.signals', 'fechar_beco_da_disputa', disputa_id=disputa_id):
-            if instance.via_resolucao == instance.VIA_FATO_OCUPADO:
-                from chamados.services.materializacao import perguntas_prontas_da_disputa
-                if perguntas_prontas_da_disputa(instance.disputa).exists():
-                    return
             from chamados.services.becos import fechar_beco_da_disputa
             fechar_beco_da_disputa(disputa_id)
     transaction.on_commit(_fechar)
```

Suite inteira, execução do `post_save` com ORM real e certificação pelo Code e pelo opus [nao verificado]. [nao verificado]

## 12/12 17:01 · sessao 58c46c3db8a2 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde 1 | proximo: certificação pelo Code e pelo Opus | onde: app/chamados/tests/test_e4c_f5_duble_conforme.py:20

O contador da cópia deu **89 na base `7f73a7391` e 90 na a25**. A única alteração desta volta foi atualizar `ASSERTS_MAIN` de 89 para 90. A cobertura das duas situações foi preservada. [Tabela](chamados/tests/test_e4c_f5_duble_conforme.py:20) · [Contador](chamados/tests/test_e4c_f5_duble_conforme.py:40)

Na tabela abaixo, as linhas da base são de `7f73a7391:app/chamados/tests/test_e3_c8b_sem_banco.py`.

| Caso | O que saiu | O que entrou e o que prova |
|---|---|---|
| Noturno com carga | A execução direta do `assertFalse` da base, linha 440. | O mesmo `assertFalse` recebe o dia julgado pelo PK da batida, com o relógio da carga fixado em `ts`. Continua provando que a pergunta encerra com a batida vinculada. [Teste](chamados/tests/test_e3_c8b_sem_banco.py:432) |
| Noturno avulso | `assertFalse(pergunta_viva(p, hoje=tarefa.ini))`, base linha 442. | O mesmo resultado com `agora=ts` explícito e o mapa de dias fornecido pelo dublê. O uso do juiz real para escolher a plantada pelo dia julgado está coberto em `ponto`, nos caminhos avulso e com carga. [C6](chamados/tests/test_e3_c8b_sem_banco.py:445) · [Juiz real](ponto/tests/test_dia_da_batida_resto35a8.py:580) |
| Pré-carga da grade | `carregar_janela.assert_called_once_with(colab, ate=AGORA)`, base linha 581. | O caminho atual passa o corte `AGORA` e o lote da janela diretamente ao juiz. O teste de `ponto` verifica uma única leitura para dois colaboradores e um julgamento por colaborador com a respectiva ata. Essa é a prova do comportamento que a chamada antiga protegia. [Implementação](ponto/turnos.py:3373) · [Corte](chamados/tests/test_e3_c8b_sem_banco.py:585) · [Leitura única](ponto/tests/test_dia_da_batida_resto35a8.py:793) |
| Chamada ao juiz da grade | A forma anterior de `juiz.assert_called_once_with(...)`, base linha 582. | A chamada única continua conferindo colaborador, período, vínculos, ata, corte e dados já lidos. Agora também confere `ids_da_carga=carga._colabs`. [Teste](chamados/tests/test_e3_c8b_sem_banco.py:585) |
| Identidade do lote | — | Entrou `self.assertIs(juiz.call_args.kwargs['ids_da_carga'], carga._colabs)`. Prova que o juiz recebe o próprio objeto da carga. É o único acréscimo contado pelo selo, que conta `assert` e `self.assert*`. [Assert](chamados/tests/test_e3_c8b_sem_banco.py:588) · [Contador](chamados/tests/test_e4c_f5_duble_conforme.py:40) |

O selo existente, executado isoladamente em memória, acusou `90 != 89` antes do ajuste e passou com 90. O mutante que apaga apenas o `assertIs` de identidade, mantendo a tabela em 90, produziu `89 != 90`. [Selo](chamados/tests/test_e4c_f5_duble_conforme.py:88) · [Assert removido no mutante](chamados/tests/test_e3_c8b_sem_banco.py:588)

Suite inteira, execução dos casos de `ponto` citados e comportamento em produção nesta volta [nao verificado]. [nao verificado]

## 12/12 16:54 · sessao a64be17544da · LIMPEZA-3-DISCO-1212-1318 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir o RED e rodar a suíte, depois opus verificar | onde: bin/tests/test_retencao_copias.sh:291

### r.md

- A montagem veta quando a origem está na cópia ou abaixo dela, ou quando o alvo no host está dentro da cópia. A resolução da origem usa o dispositivo da cópia e só exige prova canônica para caminhos que a alcançam. `bin/retencao_disco.py:625`, `bin/retencao_disco.py:729`
- `PermissionError` em `cwd`, `fd` ou `maps` deixa a inspeção prosseguir com `mountinfo`, `cmdline` e o que mais estiver legível. Outros erros de leitura continuam conservando a cópia. O comentário registra o ponto cego para uso por outro usuário e a proteção pela cópia limpa e pelo HEAD salvo em `refs/rescaldo`. `bin/retencao_disco.py:641`, `bin/retencao_disco.py:679`, `bin/retencao_disco.py:725`
- Os cinco bloqueios deram RED na c5 nos casos `nsfs`, `perm-cwd`, `privado`, `origem-alheia` e `ancestral`. Na c6 passaram 23 casos no seco, incluindo os vetos por montagem da cópia ou subpasta, `cwd`, `fd` por outro nome, `argv` com `cwd` ilegível e alvo de montagem dentro da cópia. Suíte com apply e seco da c6 no host [nao verificado]. `bin/tests/test_retencao_copias.sh:205`, `bin/tests/test_retencao_copias.sh:474`
- Sai o mutante da c5 que retirava o veto global por origem de dispositivo desconhecido, antes coberto por `origem` com `9:9`. O D2 agora verifica que esse dispositivo fica fora da inspeção da cópia. O inventário nominal dos demais mutantes da c5 está [nao verificado]. `c5:bin/tests/test_retencao_copias.sh:245`, `bin/retencao_disco.py:737`
- O produtor passou de **1.215 para 1.233 linhas**. O selo passou de **440 para 489 linhas**. `bin/retencao_disco.py:1233`, `bin/tests/test_retencao_copias.sh:489`

### Mutantes

Os quatro diffs foram conferidos com `git apply --check --recount` na raiz da cópia. Cada mutante falhou na asserção indicada. `bin/tests/test_retencao_copias.sh:291`

**D1** recoloca o veto por ancestral. Cai o `SAIRIA` de `ancestral`. `bin/tests/test_retencao_copias.sh:291`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -630,7 +630,7 @@
         if not _wt_sub(raiz, base):
             continue
         origem = os.path.normpath(os.path.join(alvo, raiz[len(base):].lstrip('/')))
-        if not _wt_sub(origem, p):
+        if not (_wt_sub(origem, p) or _wt_sub(p, origem)):
             continue
         if (not os.path.exists(origem) or os.path.realpath(origem) != origem
                 or any(hd != dev and _wt_sub(origem, m) and _wt_sub(m, alvo) for hd, _, m in host)):
```

**D2** retira o filtro de dispositivo. Cai o `SAIRIA` de `privado` e de `nsfs` quando a montagem aparece só na tabela do processo. `bin/tests/test_retencao_copias.sh:268`, `bin/tests/test_retencao_copias.sh:291`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -734,7 +734,7 @@
     dispositivo = f'{os.major(ino.st_dev)}:{os.minor(ino.st_dev)}'
     for (dev, raiz), motivo in origens.items():
         _wt_prazo(restante)
-        if dev == dispositivo and _wt_origem(caminho, dev, raiz, host):
+        if _wt_origem(caminho, dev, raiz, host):
             raise WtConserva(f'uso vivo por {motivo}')
     motivo = inodes.get((ino.st_dev, ino.st_ino)) or next(
         (m for cam, m in usos.items() if _wt_sub(cam, caminho)), None)
```

**D3** antecipa a prova canônica ao filtro de caminho. Cai o `SAIRIA` de `origem-alheia` e o da vizinha em `origem-incerta`. `bin/tests/test_retencao_copias.sh:291`, `bin/tests/test_retencao_copias.sh:292`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -630,11 +630,11 @@
         if not _wt_sub(raiz, base):
             continue
         origem = os.path.normpath(os.path.join(alvo, raiz[len(base):].lstrip('/')))
-        if not _wt_sub(origem, p):
-            continue
         if (not os.path.exists(origem) or os.path.realpath(origem) != origem
                 or any(hd != dev and _wt_sub(origem, m) and _wt_sub(m, alvo) for hd, _, m in host)):
             raise WtConserva(f'montagem sem caminho canonico no host: {origem}')
+        if not _wt_sub(origem, p):
+            continue
         return origem
 
 
```

**D4** volta a propagar `PermissionError`. Cai o `SAIRIA` de `perm-cwd`, `perm-fd` e `perm-maps`. Em `perm-argv`, cai o `FICA` pelo motivo `argv do pid`. `bin/tests/test_retencao_copias.sh:275`, `bin/tests/test_retencao_copias.sh:291`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -642,7 +642,7 @@
     try:
         return leitor(*args)
     except PermissionError:
-        return None  # cwd, fd e maps podem estar vedados; a foto ainda usa mountinfo e cmdline.
+        raise
 
 
 def _wt_uso(restante, travas):
```

## 12/12 16:40 · sessao e9c285c01f58 · LIMPEZA-3-DISCO-1212-1318 · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: Code conferir os REDs e medir o seco real, opus verificar a janela de checkout | onde: bin/retencao_disco.py:829

## r.md

A c5 está nos dois arquivos autorizados. O relato de entrega está aqui porque a volta limita a escrita ao produtor e ao selo. Em pastas temporárias, **35 casos passaram**, os cinco grupos deram RED contra a c4 e **53 mutantes** passaram por `git apply --recount --check` e falharam na asserção indicada. A certificação fica com Code e opus. `bin/retencao_disco.py:854`, `bin/tests/test_retencao_copias.sh:26`, `bin/tests/test_retencao_copias.sh:427`.

**Pendências para o apply real**

1. O seco real, o piso conjunto de **10 cópias e 1,00 GiB** e o `df` do produtor real estão [nao verificado]. Os testes usaram exclusivamente repositórios temporários. `x_contrato_c4b.md`, item 5, `bin/tests/test_retencao_copias.sh:436`.
2. A transação Git prende o SHA da branch durante a última leitura dos checkouts. Ainda existe uma janela entre essa leitura e o `commit` da transação para um checkout que não coopere com o protocolo. A exclusão contínua dos demais acessos no host também está [nao verificado]. `bin/retencao_disco.py:819`, `bin/retencao_disco.py:931`, `bin/retencao_disco.py:952`.

**O que mudou em relação à c4.** O corte retirou a prova de vagas e suas fixtures, `%W` e a via das 72 h, o veto por ancestralidade, o digest, a igualdade com o remoto, o limite de 60 e a entrada de `wt` pelo timer. Com isso morreram os achados sobre o formato incompatível de vagas, a candidata jovem aceita pelo mutante da idade e a suposta prova de origem pelo bloco igual no remoto. O apply recebe explicitamente o lote e reconfere a elegibilidade de cada item. `bin/retencao_disco.py:732`, `bin/retencao_disco.py:854`, `bin/retencao_disco.py:1038`, `bin/retencao_disco.py:1157`.

**Achados que sobreviveram ao corte.** A resolução do alias usa o caminho original antes da normalização lexical. A baixa da cópia usa `flock`, travas Git para HEAD, índice e refs, nova leitura da ordem e do uso vivo e releitura da ref de rescaldo. A trilha identifica cada baixa e permite retomar a branch com o mesmo lote. Se o Git expirar, o produtor confere o registro e o caminho antes de contar a baixa. A regra de `codex_ws` volta a consultar as worktrees e reavalia os hashes baixados. Os orçamentos de 120 e 300 s seguem no código. A duração máxima das operações de E/S no host está [nao verificado]. `bin/retencao_disco.py:649`, `bin/retencao_disco.py:790`, `bin/retencao_disco.py:806`, `bin/retencao_disco.py:838`, `bin/retencao_disco.py:943`, `bin/retencao_disco.py:1039`.

**Decisões da implementação.** Usei a `main` local do checkout principal como fonte da ordem e as `wt-*` irmãs desse checkout como raiz de coleta. O lote carrega nome, bytes alocados, SHA, dispositivo e inode, e branch. A publicação é um comando separado porque o seco precisa terminar sem escrita. O produtor ficou com **1.215 linhas, 178 acima do alvo**, pelas guardas de uso, travas Git, reconciliação de timeout e retomada da branch. O selo ficou com **440 linhas, 64 acima do alvo**, pelos casos independentes dessas guardas e pelos cenários de falha parcial. `bin/retencao_disco.py:732`, `bin/retencao_disco.py:887`, `bin/retencao_disco.py:905`, `bin/retencao_disco.py:1157`, `bin/tests/test_retencao_copias.sh:200`, `bin/tests/test_retencao_copias.sh:349`.

**Selo vizinho.** Em `test_disco_estado.sh`, vale manter o relógio injetado de `sec_F`, acrescentar `--aplicar --plano-wt` à prova de contenção da trava global e incluir uma linha `wt/remove` de dez colunas na fixture do leitor. O retorno de `resumo()` continua com produtor, ação, contagem e bytes. A execução do selo vizinho fica [nao verificado]. `bin/tests/test_disco_estado.sh:408`, `bin/tests/test_disco_estado.sh:443`, `bin/tests/test_disco_estado.sh:597`, `bin/retencao_disco.py:1121`.

### Comandos

Da raiz do produtor, com `lote` apontando para o arquivo escolhido pelo operador. A primeira linha captura o seco. A segunda publica o mesmo bloco pelo escritor do RELATO. A terceira é o apply explícito, condicionado à conferência do piso e das pendências acima. `bin/retencao_disco.py:750`, `bin/retencao_disco.py:1157`, `bin/relato.sh:226`.

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -B bin/retencao_disco.py --seco-wt > "$lote"
PYTHONDONTWRITEBYTECODE=1 python3 -B bin/retencao_disco.py --publicar-plano-wt "$lote"
PYTHONDONTWRITEBYTECODE=1 python3 -B bin/retencao_disco.py --aplicar --plano-wt "$lote"
```

### RED (1) — Obra, ordem e Git

**Fecho.** Cai `veto por obra ou registro` em `aberta`. `bin/tests/test_retencao_copias.sh:155`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -881,3 +881,3 @@
             raise WtConserva('obra na ORDEM VIVA')
-        if _obra_do_caminho(nome, celulas=ids) not in fechadas:
+        if False:
             raise WtConserva('obra aberta, sem fecho provado ou vinculo ambiguo')
```

**Reversão.** Cai `reversao reabre`. `bin/tests/test_retencao_copias.sh:164`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -566,3 +566,4 @@
     pousadas = {obra for obra, pouso in eventos.items() if pouso} [nao verificado]
-    bloqueadas = reabertas | (eventos.keys() - pousadas)
+    bloqueadas = reabertas
+    pousadas = set(eventos)
     regra_item = rc.H._linha_de_item_re()
```

**Topo.** Cai o veto em `topo`. `bin/tests/test_retencao_copias.sh:155`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -561,3 +561,3 @@
     no_head = rc._linhas_obras(certificado)
-    vivas = {rc.H._item_da_ordem_viva(backlog)[1]} | {obra for _, itens in rc.raias(backlog) for obra in itens}
+    vivas = {obra for _, itens in rc.raias(backlog) for obra in itens}
     fechadas = {obra for obra, linha in linhas.items() if rc.H._item_fechado(linha) and linha == no_head.get(obra)}
```

**Raia.** Cai o veto em `raia`. `bin/tests/test_retencao_copias.sh:155`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -561,3 +561,3 @@
     no_head = rc._linhas_obras(certificado)
-    vivas = {rc.H._item_da_ordem_viva(backlog)[1]} | {obra for _, itens in rc.raias(backlog) for obra in itens}
+    vivas = {rc.H._item_da_ordem_viva(backlog)[1]}
     fechadas = {obra for obra, linha in linhas.items() if rc.H._item_fechado(linha) and linha == no_head.get(obra)}
```

**Raias divergentes.** Cai `raia divergente`. `bin/tests/test_retencao_copias.sh:178`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -549,3 +549,3 @@
     defeito = _wt_cmd(restante, cmd, entrada=backlog).stdout.strip()
-    if defeito:
+    if False:
         raise WtConserva(defeito)
```

**Fonte da ordem.** Cai `fonte da ordem` com a raiz em outra branch. `bin/tests/test_retencao_copias.sh:170`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -905,3 +905,3 @@
         principal = Path(next(iter(registros)))
-        if principal != raiz or registros[str(principal)].get('branch') != 'refs/heads/main':
+        if False:
             raise WtConserva('ordem sem a main local na raiz do produtor')
```

**Raia tardia.** Cai `ordem reconferida sob flock`. `bin/tests/test_retencao_copias.sh:197`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -952,3 +952,2 @@
                         _wt_sem_uso(p, ino, _wt_uso(restante, {str(fd)}), restante)
-                        confere_obra(p, _wt_obras(raiz, restante))
                         if not os.path.samestat(ino, p.lstat()):
```

**Raiz da cópia.** Cai o veto em `sub/wt-alvo`. `bin/tests/test_retencao_copias.sh:155`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -886,3 +886,3 @@
         branch, sha = r.get('branch', ''), r.get('HEAD', '')
-        if (p in (principal, raiz) or p.parent != raiz.parent or os.path.realpath(p) != str(p)
+        if (p in (principal, raiz) or os.path.realpath(p) != str(p)
                 or branch == 'refs/heads/main' or p.name == 'wt-vigia-tmux-132928' or proibido(str(p))
```

**Corte do vigia.** Cai o veto em `vigia-tmux-132928`. `bin/tests/test_retencao_copias.sh:155`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -887,3 +887,3 @@
         if (p in (principal, raiz) or p.parent != raiz.parent or os.path.realpath(p) != str(p)
-                or branch == 'refs/heads/main' or p.name == 'wt-vigia-tmux-132928' or proibido(str(p))
+                or branch == 'refs/heads/main' or proibido(str(p))
                 or not WT_NOME.fullmatch(p.name) or not re.fullmatch(r'[0-9a-f]{40,64}', sha)
```

**Componente protegido.** Cai o veto em `alvo-dump`. `bin/tests/test_retencao_copias.sh:155`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -887,3 +887,3 @@
         if (p in (principal, raiz) or p.parent != raiz.parent or os.path.realpath(p) != str(p)
-                or branch == 'refs/heads/main' or p.name == 'wt-vigia-tmux-132928' or proibido(str(p))
+                or branch == 'refs/heads/main' or p.name == 'wt-vigia-tmux-132928'
                 or not WT_NOME.fullmatch(p.name) or not re.fullmatch(r'[0-9a-f]{40,64}', sha)
```

**Registro bloqueado.** Cai o veto em `alvo-lock`. `bin/tests/test_retencao_copias.sh:155`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -889,3 +889,3 @@
                 or not WT_NOME.fullmatch(p.name) or not re.fullmatch(r'[0-9a-f]{40,64}', sha)
-                or (branch and not branch.startswith('refs/heads/')) or 'locked' in r or 'prunable' in r
+                or (branch and not branch.startswith('refs/heads/')) or 'prunable' in r
                 or not (branch or 'detached' in r) or p in contem_copia):
```

**Diretório Git trocado.** Cai o veto em `alvo-trocada`. `bin/tests/test_retencao_copias.sh:155`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -607,3 +607,3 @@
     admin = Path(admin)
-    if (topo != str(p) or repo != comum or ponta != sha or ref != branch or os.path.realpath(admin) != str(admin)
+    if False and (topo != str(p) or repo != comum or ponta != sha or ref != branch or os.path.realpath(admin) != str(admin)
             or admin.parent != Path(comum) / 'worktrees' or not stat.S_ISREG((p / '.git').lstat().st_mode)
```

### RED (2) — Trava e uso vivo

Todas as variantes abaixo derrubam `uso vivo e alcance`: a cópia vetada sai ou a vizinha sai quando a leitura inconclusiva exige conservar ambas. `bin/tests/test_retencao_copias.sh:248`.

**`flock` ocupado.**

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -930,3 +930,2 @@
                 pilha.callback(os.close, fd)
-                fcntl.flock(fd, fcntl.LOCK_EX | fcntl.LOCK_NB)
                 ino = os.fstat(fd)
```

**Diretório de trabalho do processo.**

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -680,3 +680,2 @@
             cwd = os.readlink(proc / 'cwd').removesuffix(' (deleted)')
-            marca(cwd, f'cwd do pid {proc.name}')
             for fd in (proc / 'fd').iterdir():
```

**Alias com `symlink/../..`.**

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -652,3 +652,3 @@
             _wt_prazo(restante)
-            caminho = Path(os.path.realpath(cam))
+            caminho = Path(os.path.realpath(os.path.normpath(cam)))
             for ancestral in (caminho, *caminho.parents):
```

**Descritor aberto por outro nome do inode.**

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -722,3 +722,3 @@
         None)
-    if not motivo and inodes:
+    if False:
         ids = _wt_cmd(restante, ['find', str(p), '-xdev', '!', '-type', 'd',
```

**Arquivo mapeado.**

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -693,3 +693,3 @@
                 marca(alvo, motivo)
-            for mapa in _wt_le(restante, proc / 'maps').splitlines():
+            for mapa in ():
                 _wt_prazo(restante)
```

**Montagem no namespace do processo.**

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -672,3 +672,3 @@
             montagens = _wt_le(restante, proc / 'mountinfo')
-            if montagens != tabela:
+            if False:
                 outras = list(_wt_mountinfo(montagens))
```

**Montagem por alias no host.**

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -644,3 +644,3 @@
     bases = [m for m in host if m[1] == '/']
-    for dev, base, _ in host:
+    for dev, base, _ in ():
         if base != '/':
```

**Montagem diretamente dentro da cópia.**

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -717,3 +717,3 @@
     usos, inodes, montagens = foto
-    if any(_wt_sub(m, str(p)) for m in montagens):
+    if False:
         raise WtConserva('montagem efetiva dentro da copia')
```

**Origem da montagem desconhecida.**

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -627,3 +627,3 @@
     if not locais:
-        raise WtConserva(f'montagem sem origem conhecida no host: {dev} {raiz}')
+        return raiz
     if len(locais) != 1 or locais[0][0] != '/':
```

**Leitura negada.**

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -711,3 +711,3 @@
         except OSError as e:
-            raise WtConserva(f'leitura inconclusiva do pid {proc.name}: {e}') from e
+            continue
     return usos, inodes, [alvo for _, _, alvo in host]
```

**Uso iniciado após o rescaldo.**

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -951,3 +951,2 @@
                             raise WtConserva('diretorio Git trocado sob flock')
-                        _wt_sem_uso(p, ino, _wt_uso(restante, {str(fd)}), restante)
                         confere_obra(p, _wt_obras(raiz, restante))
```

### RED (3) — Limpeza

**Aceitar `??`.** Cai `residuo proibido` para o `.pyc` não rastreado. `bin/tests/test_retencao_copias.sh:264`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -598,3 +598,3 @@
         pais = (p / item).parents
-        if (linha[:3] != '!! ' or '__pycache__' not in item.parts or item.is_absolute() or '..' in item.parts
+        if (linha[:3] not in ('!! ', '?? ') or '__pycache__' not in item.parts or item.is_absolute() or '..' in item.parts
                 or any(not stat.S_ISDIR(d.lstat().st_mode) for d in pais if d != p and p in d.parents)
```

**Aceitar `.pyc` fora de `__pycache__`.** Cai o veto em `wt-alvo-ignorado`. `bin/tests/test_retencao_copias.sh:264`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -598,3 +598,3 @@
         pais = (p / item).parents
-        if (linha[:3] != '!! ' or '__pycache__' not in item.parts or item.is_absolute() or '..' in item.parts
+        if (linha[:3] != '!! ' or item.is_absolute() or '..' in item.parts
                 or any(not stat.S_ISDIR(d.lstat().st_mode) for d in pais if d != p and p in d.parents)
```

**Aceitar link com sufixo `.pyc`.** Cai o veto em `wt-alvo-link`. `bin/tests/test_retencao_copias.sh:264`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -587,3 +587,3 @@
         return bool(filhos) and all(_wt_pyc(f, restante) for f in filhos)
-    return stat.S_ISREG(modo) and p.suffix == '.pyc'
+    return p.suffix == '.pyc'
 
```

**Ocultar alteração rastreada.** Cai o veto em `wt-alvo-rastreado`. `bin/tests/test_retencao_copias.sh:264`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -594,2 +594,3 @@
                  '--ignore-submodules=none').stdout
+    status = ''.join(linha + '\0' for linha in status.split('\0') if not linha.startswith(' M '))
     for linha in filter(None, status.split('\0')):
```

### RED (4) — Rescaldo, HEAD e branch

**Suprimir a gravação da ref.** Cai a baixa esperada da cópia com HEAD fora da `main`. `bin/tests/test_retencao_copias.sh:299`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -772,3 +772,2 @@
         raise WtConserva('ref de rescaldo ja aponta para outro HEAD')
-    git('update-ref', '--no-deref', ref, sha, anterior or '0' * len(sha))
     return ref
```

**Sobrescrever ref conflitante.** Cai a conservação da cópia em `conflito`. `bin/tests/test_retencao_copias.sh:299`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -769,4 +769,3 @@
     anterior = cmd()
-    if ((anterior and anterior != sha)
-            or git('symbolic-ref', '-q', ref, aceitos=(0, 1)).returncode != 1):
+    if git('symbolic-ref', '-q', ref, aceitos=(0, 1)).returncode != 1:
         raise WtConserva('ref de rescaldo ja aponta para outro HEAD')
```

**Omitir releitura da ref.** Cai `ref relida antes do remove`. `bin/tests/test_retencao_copias.sh:280`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -955,3 +955,2 @@
                             raise WtConserva('diretorio da copia mudou sob flock')
-                        _wt_confere_ref(git, rescaldo, sha)
                         teto |= _wt_remove(git, p, restante)
```

**Omitir as duas reconferências do HEAD.** Cai a conservação da cópia em `head`. `bin/tests/test_retencao_copias.sh:299`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -607,3 +607,3 @@
     admin = Path(admin)
-    if (topo != str(p) or repo != comum or ponta != sha or ref != branch or os.path.realpath(admin) != str(admin)
+    if (topo != str(p) or repo != comum or ref != branch or os.path.realpath(admin) != str(admin)
             or admin.parent != Path(comum) / 'worktrees' or not stat.S_ISREG((p / '.git').lstat().st_mode)
@@ -947,3 +947,3 @@
                         contem_copia = {pai for cam in atuais for pai in Path(cam).parents}
-                        if atuais.get(nome) != r:
+                        if False:
                             raise WtConserva('registro ou HEAD da copia mudou sob flock')
```

**Soltar o HEAD antes do `remove`.** A asserção que exige falha de `update-ref --no-deref HEAD` cai. `bin/tests/test_retencao_copias.sh:283`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -792,3 +792,3 @@
     with ExitStack() as pilha:
-        refs = [admin / 'HEAD', admin / 'index', Path(comum) / rescaldo]
+        refs = [admin / 'index', Path(comum) / rescaldo]
         if branch:
```

**Soltar o índice antes do `remove`.** A asserção que exige falha de `git add` cai. `bin/tests/test_retencao_copias.sh:284`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -792,3 +792,3 @@
     with ExitStack() as pilha:
-        refs = [admin / 'HEAD', admin / 'index', Path(comum) / rescaldo]
+        refs = [admin / 'HEAD', Path(comum) / rescaldo]
         if branch:
```

**Forçar o `remove`.** Cai `remove sem force`. `bin/tests/test_retencao_copias.sh:281`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -807,3 +807,3 @@
     try:
-        git('worktree', 'remove', '--', str(p), reserva=2)
+        git('worktree', 'remove', '--force', '--', str(p), reserva=2)
     except WtConserva as e:
```

**Apagar branch sem o SHA esperado.** Cai a conservação da branch reapontada. `bin/tests/test_retencao_copias.sh:301`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -825,3 +825,3 @@
         try:
-            proc.stdin.write(f'start\noption no-deref\ndelete {branch} {sha}\nprepare\n')
+            proc.stdin.write(f'start\noption no-deref\ndelete {branch}\nprepare\n')
             if [proc.stdout.readline().strip() for _ in range(2)] != ['start: ok', 'prepare: ok']:
```

**Apagar branch em outro checkout.** Cai a conservação da branch compartilhada. `bin/tests/test_retencao_copias.sh:301`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -828,3 +828,3 @@
                 raise WtConserva(f'branch sem preparo: {proc.stderr.read().strip()}')
-            if any(r.get('branch') == branch for r in _wt_registros(git).values()):
+            if False:
                 raise WtConserva('branch em outro checkout')
```

### RED (5) — Lote, trilha e tetos

**Publicar durante o seco.** Cai `seco sem escrita`. `bin/

[truncado em 20000 de 26895 caracteres]

## 12/12 16:37 · sessao e4b56b4cf3a7 · MAPA-LIGADO-1212-1306 · censo · origem=Code

RESUMO: achado 1 | proximo: validar volta_c1 do CRON-15 com mapa fresco da base | onde: x_voltas.txt:23

**60 voltas** em **18 obras**. São **24 voltas com dado** e **36 sem dado** — 33 com `SEM SHA NO LOG` e 3 com `SEM BASE LIDA`. Das 24 com dado, **23 cairiam em `INTEIRA` por `Python novo`** e **1 sobra como possível recorte**. Voltas distintas com o mesmo SHA contam separadamente. As linhas dos anexos começam na primeira linha de conteúdo. `x_voltas.txt:1`, `x_voltas.txt:15`, `x_voltas.txt:23`, `x_voltas.txt:178`, `x_voltas.txt:360`, `x_voltas.txt:1563`, `bin/suite_impacto.py:236`

| Classe | Voltas em que seria a primeira | Voltas em que está presente | Obras em que seria a primeira | Obras em que está presente | Fonte |
|---|---:|---:|---:|---:|---|
| `Python novo` | 23 | 23 | 7 | 7 | `bin/suite_impacto.py:111`, `x_voltas.txt:41`, `x_voltas.txt:213`, `x_voltas.txt:912`, `x_voltas.txt:1013`, `x_voltas.txt:1490`, `x_voltas.txt:1500`, `x_voltas.txt:1524` |
| `template` | 0 | 15 | 0 | 3 | `bin/suite_impacto.py:101`, `x_voltas.txt:358`, `x_voltas.txt:916`, `x_voltas.txt:1086` |
| `migration` | 0 | 4 | 0 | 1 | `bin/suite_impacto.py:103`, `x_voltas.txt:244`, `x_voltas.txt:426`, `x_voltas.txt:608`, `x_voltas.txt:790` |

O leitor percorre os caminhos na ordem do diff e para na primeira classe devolvida. Nas quatro voltas da Folha, o teste Python novo aparece antes das migrações, do script e do template. O script `app/scripts/folha_c21_sessao.sh` acionaria uma guarda nas quatro voltas, todas da mesma obra. A classe exata depende do mapa: `arquivo não Python com leitor` se houver leitor registrado para o caminho ou para `*`, e `arquivo fora do alcance da cobertura` caso contrário. A presença desse registro está [nao verificado]. `bin/suite_impacto.py:119`, `bin/suite_impacto.py:236`, `x_voltas.txt:213`, `x_voltas.txt:244`, `x_voltas.txt:357`, `x_voltas.txt:539`, `x_voltas.txt:721`, `x_voltas.txt:903`

**Possível recorte:** `CRON-15-PRAZO-1412/volta_c1`, base `adf2ef725`, candidata `bd975c7ef`. O diff traz apenas `M` em `app/core/tests/marca_cron15.py` e `app/core/tests/test_marca_cron15.py`. `x_voltas.txt:23`, `x_voltas.txt:25`, `x_voltas.txt:26`, `bin/suite_impacto.py:93`

**1 é o teto entre as 24 voltas com dado.** O `name-status` deixa três condições [nao verificado]:

- **Função memoizada.** O leitor inspeciona a AST das duas versões do arquivo, inclusive antes do atalho para teste tocado. `bin/suite_impacto.py:127`, `bin/suite_impacto.py:260`
- **Alteração fora do corpo rastreável.** Para os arquivos que seguem pela análise de corpos, cada trecho alterado precisa caber no corpo de uma única função ou método identificável nas duas versões. `bin/suite_impacto.py:164`, `bin/suite_impacto.py:266`
- **Função sem cobertura.** Cada função afetada precisa ter, no mapa da base, cobertura de pelo menos um módulo de teste de um app da régua. `bin/suite_impacto.py:270`

### Por obra distinta

**8 obras** têm pelo menos uma volta com dado e **10** só têm voltas sem dado. Entre as 8, **7** têm voltas classificadas como `INTEIRA` pelo diff e **1** tem possível recorte. O resultado das 36 voltas sem diff está [nao verificado]. `x_voltas.txt:1`, `x_voltas.txt:23`, `x_voltas.txt:1563`, `bin/suite_impacto.py:236`

| Obra | Total | Com dado | Sem dado | `INTEIRA` por `Python novo` | Possível recorte | Fonte |
|---|---:|---:|---:|---:|---:|---|
| ATELA-PERGUNTA-PROPRIA-SEM-PAR | 2 | 0 | 2 | 0 | 0 | `x_voltas.txt:1` |
| ATOMICIDADE-PORTA-NO-MAIN | 7 | 0 | 7 | 0 | 0 | `x_voltas.txt:5` |
| CODEX-ESTADO-VIGIA-CAI | 2 | 0 | 2 | 0 | 0 | `x_voltas.txt:19` |
| CRON-15-PRAZO-1412 | 1 | 1 | 0 | 0 | 1 | `x_voltas.txt:23` |
| CRON-NAO-CABE-SOMBRA-87-MIN | 1 | 0 | 1 | 0 | 0 | `x_voltas.txt:28` |
| DIA-DA-BATIDA-JUIZ-UNICO | 8 | 3 | 5 | 3 | 0 | `x_voltas.txt:30`, `x_voltas.txt:41`, `x_voltas.txt:87`, `x_voltas.txt:131` |
| FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO | 7 | 4 | 3 | 4 | 0 | `x_voltas.txt:172`, `x_voltas.txt:213`, `x_voltas.txt:395`, `x_voltas.txt:577`, `x_voltas.txt:759` |
| INTERVALO-ABAIXO-DO-MINIMO-1112-0912 | 8 | 7 | 1 | 7 | 0 | `x_voltas.txt:906`, `x_voltas.txt:912`, `x_voltas.txt:981` |
| LIMPEZA-1-1212-0850 | 2 | 0 | 2 | 0 | 0 | `x_voltas.txt:989` |
| LIMPEZA-3-DISCO-1212-1318 | 1 | 0 | 1 | 0 | 0 | `x_voltas.txt:993` |
| ORACULO-E6-43-DEFEITOS | 2 | 0 | 2 | 0 | 0 | `x_voltas.txt:995` |
| PAR-PELO-TURNO | 7 | 4 | 3 | 4 | 0 | `x_voltas.txt:999`, `x_voltas.txt:1013`, `x_voltas.txt:1107`, `x_voltas.txt:1231`, `x_voltas.txt:1365` |
| PREVISTO-ZERADO-SEM-GUARDA | 2 | 1 | 1 | 1 | 0 | `x_voltas.txt:1484`, `x_voltas.txt:1490` |
| RETRATO-CAI-NO-LINK | 2 | 2 | 0 | 2 | 0 | `x_voltas.txt:1492`, `x_voltas.txt:1500`, `x_voltas.txt:1510` |
| SAIDA-NOTURNA-NO-DIA-CERTO | 3 | 2 | 1 | 2 | 0 | `x_voltas.txt:1512`, `x_voltas.txt:1524`, `x_voltas.txt:1549` |
| SELO-LE-O-RELATO-ROTACIONADO | 3 | 0 | 3 | 0 | 0 | `x_voltas.txt:1555` |
| SELO-SO-QUANDO-MUDA-1212-0840 | 1 | 0 | 1 | 0 | 0 | `x_voltas.txt:1561` |
| VERMELHO-DE-BASE-0612-2210 | 1 | 0 | 1 | 0 | 0 | `x_voltas.txt:1563` |

## 12/12 16:33 · sessao 62fe3728725e · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado 4 | proximo: sessão rodar os quatro testes e conferir os REDs | onde: app/ponto/tests/test_o280_bateria_da_lei.py:158

As quatro correções ficaram nos testes. Os caminhos de produção já fornecem a versão de HE pela empresa e entregam o vínculo com colaborador ao motor. A conta de HE ficou intacta. [app/core/regua_cct.py:439] [app/ponto/management/commands/vigiar_motor_autoridade.py:58] [app/ponto/services/espelho.py:1152] [app/escala/models.py:872] [nao verificado]

| Caso | Causa, cura e mutante |
|---|---|
| **B-O272** | `julgar_o_dia` montava o motor sem versão. Agora chama `versao_para` com a data julgada, a empresa e `assunto='he'`. O seletor retorna v1 para 02/09/2026. **Mutante:** retirar `versao_he_para` dessa montagem. O RED fornecido é o `RuntimeError` de versão ausente. [app/ponto/tests/test_o280_bateria_da_lei.py:158] [app/ponto/services/cartorio.py:286] [app/ponto/motor_calculo_v2.py:3371] |
| **PDF da comp. 12** | O vínculo do dublê omitia o colaborador que a régua de tolerância lê. Completei o vínculo e alimentei o motor com o seletor real. Com corte 21, a véspera julgada em 20/11 recebe HE v6. **Mutante:** retirar `vinculo.colaborador = colab`. A consulta volta a acessar o atributo ausente. [app/ponto/tests/test_ramo2_heranca_vao.py:705] [app/ponto/tests/test_ramo2_heranca_vao.py:732] [app/ponto/motor_calculo_v2.py:2331] |
| **Censo do motor** | `_faixas_do_excedente_da_jornada` calcula e distribui as faixas entre pares já julgados, com um limite e uma tolerância por jornada. `_apurar_excedente_da_jornada` seleciona a conta pela versão e publica as faixas nos períodos. Registrei as duas responsabilidades e os dois nomes. **Mutante:** voltar o total esperado a 14. A medida encontrou 14 em `MotorBase` e dois em `Motor12x36`. [app/ponto/motor_calculo_v2.py:3345] [app/ponto/motor_calculo_v2.py:3362] [app/ponto/tests/test_contract_juiz_batida.py:360] |
| **Publicação A2** | `Motor12x36.calcular_periodo` entra em `A2_menos_A1` porque o `append` reúne o período já julgado e sua duração. O detector amplo reconhece a forma da tupla. Os contadores seguem em 9 pareadores e 53 derivações de dia. **Mutante:** omitir a entrada de `CLASSIFICAR`. A comparação direta com a publicação voltou a divergir com o registro anterior. [app/ponto/motor_calculo_v2.py:3319] [app/core/medida_turno_do_par.py:197] [app/core/medida_turno_do_par.py:431] [app/core/tests/test_medida_turno_do_par.py:340] |

**Outros testes encontrados com montagem sem versão e dois pares publicados na mesma jornada de 12x36** [nao verificado]

- Cauda posicional noturna, pontualidade da cauda e janela com recorte. O caso de releitura publica também dois pares, dos quais um é C9 e fica fora do acúmulo de HE comum. [app/ponto/tests/test_par_pelo_turno_p1.py:275] [app/ponto/tests/test_par_pelo_turno_p6.py:72] [app/ponto/tests/test_par_pelo_turno_p36.py:67] [app/ponto/tests/test_par_pelo_turno_p6.py:31] [app/ponto/motor_calculo_v2.py:3318]
- As duas ordens da troca noturno/diurno e o resumo que recorta a cauda pelo dia publicado. [app/ponto/tests/test_ramo2_heranca_vao.py:422] [app/ponto/tests/test_ramo2_heranca_vao.py:458] [app/ponto/tests/test_ramo2_heranca_vao.py:462] [app/ponto/tests/test_ramo2_heranca_vao.py:768] [nao verificado]
- O RED da D9 omite a versão de propósito. Na bateria O280, B-O272b, FN2 e FD6 também passam pela costura corrigida. [app/ponto/tests/test_he_12x36_por_jornada.py:226] [app/ponto/tests/test_o280_bateria_da_lei.py:2549] [app/ponto/tests/test_o280_bateria_da_lei.py:5940] [app/ponto/tests/test_o280_bateria_da_lei.py:5969]

A costura também é chamada pelas baterias de DiaPago e de feriado intermitente. O PDF e a tela leem a apuração do espelho. [app/ponto/tests/test_bob_dia_pago_se_contradiz.py:106] [app/ponto/tests/test_s6_intermitente_feriado.py:99] [app/relatorios/pdf_espelho.py:178] [app/ponto/services/espelho.py:1283]

Conferi a publicação AST e a vigência das duas datas. Resultado da suíte, execução dos mutantes nos testes, chamadas dinâmicas fora da busca estática e impacto de produção [nao verificado]. [nao verificado]

```text
PAR-PELO-TURNO he_c3: alinhar os dublês de HE e os censos

Alimentar a versão de HE pelo seletor da empresa, completar o vínculo
do dublê do PDF e registrar os dois ajudantes e o candidato A2.

OBRA: PAR-PELO-TURNO
LEI-AKITA: origem=app/ponto/services/cartorio.py:286, testemunha=app/core/regua_cct.py:439, RED=app/ponto/tests/test_o280_bateria_da_lei.py:2480 e app/ponto/tests/test_ramo2_heranca_vao.py:699, quem-mais-le=app/ponto/services/espelho.py:1152 e app/relatorios/pdf_espelho.py:178, juizes novos=0, padrao=Single Source of Truth
```

## 12/12 16:32 · sessao 0951fc3fedba · MAPA-LIGADO-1212-1306 · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: conferir o diff da PAR e medir a coleta sem truncar a prova | onde: bin/suite_impacto.py:235, bin/suite.sh:758

**1. Dentro do job de pouso.** A ligação atual está bloqueada. A porta envia SHA, labels e paralelo opcional. O motivo `pouso` fica no cliente, então o runner remoto não tem, pelo pedido mostrado, como distinguir uma inteira de pouso de uma inteira pré-Opus. O RELATO registra que a foto da pista deixa `bin/` de fora, onde moram o gerador e o runner. Além disso, a chamada atual do gerador passa `--testrunner`, que o certificador recusa ao ler o argv real. `bin/suite.sh:665–669,813–824`, `app/docs/RELATO.md:1495`, `bin/suite_impacto_mapa.py:472–484`, `app/core/tests/test_ambiente_do_run.py:50–56`, `bin/pista_certifica.sh:86–106`.

O log abre uma possibilidade técnica com os mesmos verbos. Um runner importável pelo app, selecionado no CI, poderia instrumentar a própria execução mantendo o argv e emitir o mapa em um bloco de log que o coletor remontaria. Hoje o CI escolhe o runner de quarentena, `RunnerComMapa` só grava o inventário, e o gerador só anuncia o resumo do TSV. Disponibilidade dos módulos e do `coverage` nas duas pistas, transporte íntegro e enquadramento desse formato novo na proibição de instrumento novo **[nao verificado]**. `app/config/settings/ci.py:38–40`, `bin/suite_impacto_runner.py:8–14`, `bin/suite_impacto_mapa.py:437–445`, `bin/suite.sh:756–792`, `x_aval.txt:1`.

**Volume.** O aval registra três gerações de 30/10. O arquivo histórico cita um mapa completo, `e54eae6e`. Bytes e linhas das três gerações **[nao verificado]**. No formato atual, uma inteira de ~20 mil testes já dá ~20 mil linhas `T`, mais cabeçalho, vínculos `L` por arquivo/linha/módulo e vínculos `F` de fonte. O cliente pede **1.000.000 de linhas**, carrega o log inteiro numa variável, reimprime o conteúdo e entrega o bruto ao certificador, que o copia e varre. As linhas `T`, `L` e `F` não colidem com os marcadores. O volume aumenta transferência, memória e leitura. Se o remoto devolver uma cauda que corte `AMBIENTE`, `Found`, `Ran` ou a lista de podados, a prova pode falhar. Limite efetivo e truncamento nas pistas **[nao verificado]**. `x_aval.txt:1`, `app/docs/RELATO-ARQUIVO.md:47926–47928`, `bin/suite_impacto_mapa.py:407–445`, `bin/suite.sh:756–792`, `bin/pista_certifica.sh:33–56,73–111`.

**2. Rotas existentes depois do pouso** [nao verificado]

| Rota e chamador | Trava, atraso e alcance do aval |
|---|---|
| **VM, pela sessão.** O lançador atual pode chamar o gerador no ramo de deploy OK, com retrato do SHA pousado. | É uma segunda inteira. A trava de teste fica ocupada pelo comando inteiro, incluindo combinação e gravação se estiverem no mesmo comando. Os 3.600 s limitam a espera pela vaga e os 7.200 s limitam o subprocesso dos testes. Duração real **[nao verificado]**. Atrasa régua, pre-push, vigia e outras suítes da VM. Em síncrono, atrasa também o recibo do lançador. Cumpre o gatilho depois de cada pouso, mas a medição vem de outra corrida, contrariando a regra de uma suíte por árvore quando a árvore é a mesma. `x_lanca_pouso.txt:31–39`, `bin/arvore_do_push.sh:94–103`, `bin/trava_teste.sh:21–42`, `bin/suite_impacto_mapa.py:479–505`, `.claude/skills/raias-e-pouso/SKILL.md:41–48`. |
| **Vigia da árvore, pelo cron.** O cron declara uma passada a cada hora no `:05`, inclusive `00:05`. | Já roda inteira com paralelo 2 e banco próprio, sob a mesma trava de teste. Instrumentar uma passada que já rodaria acrescenta o tempo de coverage e gravação à ocupação da trava e adia o veredito do vigia. O retrato vivo não prova o SHA. É preciso fixar o commit da `main` para publicar. A auditoria histórica registrou o vigia pausado. Ativação e duração atuais **[nao verificado]**. Cabe na cláusula noturna complementar, sem cobrir cada pouso. `app/config/crons.py:292–296`, `bin/vigia_arvore.sh:16–25,36–64,71–106`, `app/docs/BACKLOG.md:3269`, `x_aval.txt:1`. |
| **Integrador e pre-push.** O timer do integrador chama a régua do lote. O hook roda no push quando o carimbo não dispensa o arsenal. | Ambos usam a trava de teste. Reaproveitar a corrida acrescentaria o tempo da instrumentação ao lote ou ao push **[nao verificado]**. A régua do integrador antecede o deploy final e o pre-push pode pular a inteira. Nenhum cobre todos os pousos manuais. `bin/hasner-integrador.timer:1–7`, `app/core/integrador_lote.py:367–381,636–640,739–756`, `bin/regua.sh:165–169`, `bin/pre-push.sh:52–74,142–145`. |

**3. Menor diff.** Pelos dados disponíveis, **nenhum diff de ligação do gerador fecha o pronto literal**. O menor diff versionado para publicar um mapa é `bin/vigia_arvore.sh`, reaproveitando uma passada noturna e o gerador existente, mais `app/docs/RELATO.md` quando houver efeito medido. Ele deixa de cumprir a geração em toda inteira verde de pouso. Para disparar a cada pouso, o menor ponto é o lançador que a sessão já escreve em `logs/`, no ramo de deploy OK. Esse caminho acrescenta a corrida da VM. Em ambos, a publicação deve conferir o SHA e o `HEAD` antes da troca atômica, para uma geração atrasada não sobrescrever a mais nova. O leitor da cópia resolve o commit e faz o diff. A ancestralidade pedida pelo aval precisa ser conferida na candidata. `bin/vigia_arvore.sh:36–88`, `bin/suite_impacto_mapa.py:437–459,501–505`, `bin/suite_impacto.py:220–239`, `x_lanca_pouso.txt:31–39`, `.gitignore:53`, `.claude/skills/raias-e-pouso/SKILL.md:67–72`, `x_aval.txt:1`.

A PAR faz parte do próprio aceite. **Se o template informado continuar no delta contra o SHA publicado, a próxima volta cai em `INTEIRA` mesmo com mapa fresco.** O diff exato da próxima candidata **[nao verificado]**. O selo de host também pode encerrar a volta antes da seleção, como já ocorreu na PAR. Com delta elegível e execução real, o RELATO precisa registrar SHA, decisão, `Ran` e `tempo_s` antes × depois. `x_censo.md:39,59`, `bin/suite_impacto.py:93–116,235–239,289–317`, `app/docs/RELATO.md:1378`, `bin/volta_intermediaria.sh:42–58,71–75`.

**4. O ganho paga o custo? [nao verificado].**

- **Conta conhecida.** 36 ocorrências × ~22 min = **~792 min, ou 13 h 12 min de execução acumulada de referência**, para inteiras de ~20 mil testes. Voltas/dia = `36 ÷ dias da amostra`. O número de dias **[nao verificado]**. `x_aval.txt:1`. [nao verificado]
- **Quedas mesmo com mapa.** O censo identifica **um diff informado**, a PAR por template. O RELATO cita um Python novo em um brief anterior da mesma PAR. Seu status `A` contra o SHA que seria publicado **[nao verificado]**. O total recente por template, `bin/`, migration ou Python novo **[nao verificado]**. Para obter esse total, é preciso classificar o delta de cada volta contra o mapa que estaria fresco naquele momento e contar cada diff uma vez, mesmo quando toca várias classes. `x_censo.md:39`, `app/docs/RELATO.md:4235`, `bin/suite_impacto.py:74–82,93–116,220–239`.
- **Ponto de equilíbrio.** Somar `tempo da inteira − tempo do recorte` das voltas elegíveis. Descontar o adicional de coverage e coleta por pouso, ou o tempo total das gerações extras na VM. Para o vigia, descontar o adicional sobre a passada comum quando ela já ocorreria. Faltam horários de voltas e pousos, idade do mapa, tempos dos recortes e um A/B no mesmo SHA, host, imagem, labels e paralelo, separando fila de execução. Os **1.471 s** históricos são de uma geração vermelha com **12.731** testes. A corrida comum citada teve **13.521** em outra árvore. Esse par não mede o adicional de coverage. `x_censo.md:27,43`, `app/docs/RELATO-ARQUIVO.md:47926–47928`, `bin/suite_impacto_mapa.py:479–505`, `bin/suite_impacto_estado.py:14–44`.

**5. ENTRADA-DE-OBRA.** O aval chama a entrega de **fatia** da SUITE-POR-IMPACTO, já registrada. Se aplicar as três perguntas como entrada de obra nova, **3/3 não está demonstrado**. `x_aval.txt:1`, `app/docs/BACKLOG.md:1188`, `CLAUDE.md:225–230`.

1. **Já faz?** O gerador existe. A entrega operacional é a lacuna medida pelo aval, com zero `mapa.tsv`. `bin/suite_impacto_mapa.py:509–527`, `x_aval.txt:1`.
2. **Quanto afeta?** Há 36 voltas de referência. Colabs, dias afetados e dinheiro errado já exportado **[nao verificado]**. A contagem de voltas não responde ao critério literal. `x_aval.txt:1`, `CLAUDE.md:226–230`.
3. **Cabe na origem?** Sim como desenho, ligando o gerador à inteira que mede a árvore. A ligação certificável e a entrega pelo log ainda precisam de prova. O cron cobre a geração complementar. `bin/suite_impacto_mapa.py:449–505`, `bin/pista_certifica.sh:86–111`, `bin/suite.sh:756–792`, `x_aval.txt:1`.

_2479 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
