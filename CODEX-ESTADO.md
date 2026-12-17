# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 00:58** · publicado em **17/12/2026 00:59** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 00:58 · sessao cebea75430a4 · COBPARC-FUROS-LEITOR-PARCIAL · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o aval e registrar a divergência no RELATO | onde: CLAUDE.md:222

1. **Os fatos de código conferem.** Em `bin/disjuntor.py:2427`, o B3 compara a árvore que o merge grava com a aprovada quando a soltura está vinculada a uma árvore. Diferença fora de `app/docs/` dá rc 3, e comparação inconclusiva dá rc 4. Em `bin/commit_msg.sh:33`, basta existir `MERGE_HEAD` para chamar o disjuntor com a árvore do índice, inclusive em cópia. As duas linhas citadas estão corretas. `bin/disjuntor.py:1428–1440,2424–2434` · `bin/commit_msg.sh:19–24,33–41`

   **“APROVA-DIFF segue exigido” é condicional.** O gatilho mecânico olha o diff `HEAD → árvore do merge`, fora de `app/docs/`. Se ele toca `bin/` ou `migrations/`, cada obra declarada precisa do recibo com o digest correspondente. Sem caminhos guardados, a porta dispensa o recibo. Se o diff toca a cláusula pétrea fora desse gatilho, o recibo é exigido por conduta. O opus final para a soltura por ACHADO tem regra própria. `bin/disjuntor.py:2470–2499,2559–2578` · `CLAUDE.md:301–302` · `.claude/skills/codex-e-agentes/SKILL.md:28–35` · `.claude/skills/paradas-e-avais/SKILL.md:20–28`

2. **A ordem “divergência volta ao chat” contraria a regra escrita.** A opção **(a)** cabe como encaixe técnico. A L-107 prevê preparar a junção em cópia, e a skill exige que a árvore certificada seja a que pousa, com `cmp` arquivo a arquivo antes do commit de pouso e menção no corpo da mensagem. A inteira verde precede o opus final. Para certificar o pouso, vale o rito `--motivo "pouso <OBRA>"` da própria cópia. O caso de squash da CATRACA foi nominal. `CLAUDE.md:218–225` · `app/docs/LEIS.md:135` · `.claude/skills/paradas-e-avais/SKILL.md:40–45` · `.claude/skills/raias-e-pouso/SKILL.md:41–49` · `.claude/skills/cura-e-selos/SKILL.md:50–51` · `.claude/skills/suite-e-pistas/SKILL.md:18` · `app/docs/PROMPTS.md:3539`

3. **O commit de ensaio precisa provar vínculo e conteúdo.** O handback `APROVADO` do opus final deve trazer `ERRO-BOBO COBPARC-FUROS-LEITOR-PARCIAL: <motivo> arvore=<OID>`, com o OID **inteiro da árvore**. `git log --all` tem de encontrar o commit de ensaio, e **cada** commit alcançável com aquele mesmo OID de árvore deve declarar exatamente uma vez `OBRA: COBPARC-FUROS-LEITOR-PARCIAL`. A mesma prova vale para as árvores das reprovações ACHADO ativas. Um commit inalcançável não serve de prova. Um commit alcançável com a mesma árvore e sem `OBRA:`, com outra obra ou com declaração duplicada invalida o vínculo. Isso inclui uma foto da suite se ela estiver alcançável e tiver a mesma árvore. `bin/disjuntor.py:710–729,1503–1529,1547–1559,2218` · `bin/suite.sh:629–636`

   Para a soltura automática por ACHADO, as reprovações ativas precisam ser ACHADO de opus com selo legível. O opus aprovador precisa ser independente, aberto e aprovado depois da última reprovação. Histórico incompleto, falha na leitura Git ou igualdade com uma árvore reprovada ainda verificável fora de `app/docs/` impedem a soltura. DESENHO segue o rito próprio da PARADA 4. No merge, o disjuntor refaz a prova do vínculo e da árvore. `bin/disjuntor.py:1487–1514,1968–2027,2424–2455` · `.claude/skills/paradas-e-avais/SKILL.md:20–34`

4. **A cura do item 1 falta na cópia.** `LEIS-DA-TARDE-2911-1450` item 1 decidiu **APROVA-DIFF só com primeiro pai `refs/heads/main`**, com cura na W2. O item não estende esse recorte ao B3. O hook chama `--merge-obra` sempre que há `MERGE_HEAD`, e o disjuntor verifica o recibo antes de classificar mão única ou dupla, sem testar o primeiro pai. A cura deve mirar a cobrança do recibo. Condicionar a chamada inteira ao primeiro pai também retiraria o julgamento do B3 em cópia. `app/docs/PROMPTS.md:3302` · `bin/commit_msg.sh:21–24,33–41` · `bin/disjuntor.py:2392–2417,2549–2561`

5. **A fatia cabe em `PETREA-CODEX-1212-0945`, `app/docs/BACKLOG.md:3348`.** É a obra aberta cujo escopo abrange `commit_msg.sh` e `disjuntor.py`. O BACKLOG registra a W2 e `HOOK-DE-MENSAGEM-EM-TODA-COPIA` como pousadas. A cura de instrumento tem pouso próprio, separado do produto. `app/docs/CORTES.md:681–682` · `app/docs/BACKLOG.md:788,2041,3348` · `app/docs/LEIS.md:133`

6. **O Code corrige e registra o que a lei escrita já responde.** Quando couber decisão pela lei, o registro é `DECIDIDO PELA LEI <L-NNN ou seção>: <opção> | contestável`. Só lacuna real de lei sobe ao Ronald, com duas opções e seus custos. Quando `AVAL-CONFERIDO` for exigível, o texto corrigido passa por reconferência verde antes de abrir construtor, salvo dispensa literal. A fila independente segue. `CLAUDE.md:204–211,218–232` · `app/docs/PROMPTS.md:3719,3730`

O rc 3 e a reprovação ACHADO de 14/12 foram relatados no anexo. A execução, o relógio, o diff efetivo, o `cmp`, a suite, o handback e a alcançabilidade das árvores neste caso ficam **[nao verificado]**. `x_pergunta_de_lei.txt:1` · `x_aval.txt:1` [nao verificado]

**Texto que deve valer**

> Adotar a opção (a) para a COBPARC. Materializar em cópia limpa um commit de ensaio de um pai com a linha `OBRA: COBPARC-FUROS-LEITOR-PARCIAL`, provando por `cmp` que reproduz a junção com a main. Rodar a inteira pre-opus nessa árvore e, com verde, colher o opus final novo e independente. Para a soltura por ACHADO, o handback deve apontar o OID completo da árvore, com vínculo exclusivo à obra nos commits alcançáveis. Aplicar o mesmo encaixe aos casos que satisfaçam essas condições, pela PARADA 4. `app/docs/LEIS.md:135` · `.claude/skills/raias-e-pouso/SKILL.md:41–47` · `.claude/skills/cura-e-selos/SKILL.md:50–51` · `.claude/skills/paradas-e-avais/SKILL.md:20–34` · `bin/disjuntor.py:1523–1559,1968–2027`
>
> No pouso, exigir a certificação da árvore e conferir por `cmp` antes do commit. O B3 julga a árvore gravada fora de `app/docs/`. Exigir `APROVA-DIFF` quando houver caminho guardado ou quando a cláusula pétrea o exigir por conduta. Registrar na `PETREA-CODEX-1212-0945` a fatia do item 1 de 29/11, limitada ao recorte do `APROVA-DIFF` pelo primeiro pai `refs/heads/main`. `bin/suite.sh:790–795` · `.claude/skills/raias-e-pouso/SKILL.md:41–49` · `bin/disjuntor.py:2424–2434,2488–2499` · `CLAUDE.md:301–302` · `app/docs/PROMPTS.md:3302` · `app/docs/BACKLOG.md:3348`
>
> Corrigir pela regra escrita e registrar no RELATO. Reconferir quando `AVAL-CONFERIDO` for exigível. Subir ao Ronald só lacuna real de lei, com duas opções e custos. Segue a fila independente. PAREI só em lei ou `!`. `CLAUDE.md:218–232`

## 17/12 00:53 · sessao 0e85e0547b5e · PETREA-CODEX-1212-0945 · verificador · origem=Code

RESUMO: verde | proximo: cumprir AVAL-CONFERIDO se exigivel e despachar o opus na ordem do corte | onde: CLAUDE.md:223 [nao verificado]

1. **Sim.** A única mudança resolve o item 6. Divergência que a lei escrita resolve é corrigida e registrada no RELATO. Só lacuna real ou caso que exige `!` sobe ao Ronald. `x_aval_original.txt:1`, `x_aval_corrigido.txt:1`, `CLAUDE.md:218–226`.
2. **Nenhuma ordem contrária à regra escrita.** O `corte Ronald` substitui a espera pelo comboio, preserva a prioridade da PAR e mantém o opus na virada, com MÃO ÚNICA, opus final completo e `APROVA-DIFF`. `x_aval_corrigido.txt:1`, `app/docs/BACKLOG.md:3352`, `CLAUDE.md:208–211`, `CLAUDE.md:297–305`.

Recibo do `AVAL-CONFERIDO`, situação da fila, janela de pouso e chamada real pós-pouso: [nao verificado]. [nao verificado]

## 17/12 00:52 · sessao f1ef32fa88ac · PETREA-CODEX-1212-0945 · verificador · origem=Code

RESUMO: verde | proximo: registrar a reconferência no RELATO e seguir a fila | onde: CLAUDE.md:218 [nao verificado]

1. **Sim.** A única troca resolve o item 6. Divergência respondida pela lei escrita é corrigida e registrada no RELATO. Só lacuna real ou caso que exige `!` sobe ao Ronald. `x_aval_original.txt:1`, `x_aval_corrigido.txt:1`, `CLAUDE.md:218–226`.
2. **Não.** O `corte Ronald` substitui a espera pelo comboio. Seguem o rito pétreo, a prioridade da PAR e, quando exigível, a condição do `AVAL-CONFERIDO`. `x_aval_corrigido.txt:1`, `CLAUDE.md:208–211`, `CLAUDE.md:223–225`, `CLAUDE.md:297–305`, `app/docs/BACKLOG.md:3352`.

Vaga, janela de pouso, chamada real e recibo [nao verificado]. [nao verificado]

## 17/12 00:50 · sessao d5defb329114 · PETREA-CODEX-1212-0945 · leitura · origem=Code

RESUMO: achado | proximo: Opus construir os quatro ajustes sobre a ESMERIL fatia 1 e o Code validar a arvore com a revisao aprovada antes do pouso | onde: bin/codex_pergunta.sh:357

## 1. Mapa da chamada e da entrega

A cláusula **já está reescrita na cópia**. Ela entrega os dez itens, os selos que os nomeiam, inclusive o misto, e os caminhos autorizados da raiz. Preserva o rito antigo das obras abertas antes do 0950. O BACKLOG registra o pouso da cláusula e a pendência mecânica. O aval de 17/12 libera construir essa pendência pelo Opus, depois da ESMERIL fatia 1 e antes das fatias 2 a 4, com prioridade total da PAR. O INTERVALO consta como pousado em 13/12. `CLAUDE.md:293–307`, `app/docs/CORTES.json:2593–2606`, `app/docs/BACKLOG.md:2938`, `app/docs/BACKLOG.md:3348`, `x_aval.txt:1`.

**Os dez caminhos transferidos**, todos sob `bin/`, são `codex_pergunta.sh`, `disjuntor.py`, `hook_stop_fila1.py`, `pista_certifica.sh`, `mao_unica.py`, `commit_msg.sh`, `hooks.sh`, `pre-push.sh`, `codex_admissao.py` e `codex_vagas.conf`. Mantenha os 12 em `FECHADA` como fonte da classificação pétrea. Acrescente no mesmo bloco a distinção de autoria pelos dois caminhos residuais, `bin/deploy.sh` e `bin/raspar_publico.py`. O inventário e o despacho devem consultar essa distinção. O rito de merge deve consultar a classificação pétrea inteira. `bin/codex_pergunta.sh:293–303`, `bin/disjuntor.py:4007–4030`, `CLAUDE.md:294–302`.

| Passagem | Hoje e menor ajuste |
|---|---|
| **Entrada, censo e pre-check** | O wrapper valida papel, resposta sob `logs/`, nome e topologia da `wt`, registro no Git e volta do gitdir. O `--censo` usa pergunta e anexos antes da vaga. Sob a vaga, exige `HEAD == HASH` e inventário **vazio**, com rc 2 se a cópia já estiver suja. Preserve esse requisito também para os caminhos recém-autorizados. Inclua os destinos graváveis da raiz na validação de tipo e caminho canônico antes de dá-los ao sandbox. `bin/codex_pergunta.sh:144–146`, `:233–247`, `:640–672`, `:735–754`. |
| **Inventário e escrita** | Hoje `p_claudemd`, `p_claude` e `p_fora` fecham a raiz, e `p_fechada` fecha os 12 e seus selos. Faça a exceção somente para `CLAUDE.md` e descendentes de `.claude/` **na raiz**, nos predicados que hoje os recusam. `workspace-write` usa `-C "$WT/app"` e `--add-dir "$WT/bin"`, sem writable roots adicionais, rede, `/tmp` ou `$TMPDIR`. Dê escrita aos dois destinos novos da `wt` e prove pelo executor real a edição do arquivo da raiz e a criação dentro de `.claude/`. A forma de configuração que concede escrita a um arquivo individual, inclusive para salvamento por substituição, está **[nao verificado]**. `bin/codex_pergunta.sh:283–302`, `:355–365`, `:1068–1078`, `bin/tests/prova_codex_pergunta_real.sh:62–74`. |
| **Instrução ao Codex** | O cabeçalho ainda manda escrever só em `app/` e `bin/`, enumera os 12 como proibidos e limita a entrega encadeada a esses dois diretórios. Atualize as três instruções junto com a guarda. Preserve a ordem de deixar a mensagem em `app/msg_<etapa>.txt` e entregar o diff à porta, que faz o commit. `bin/codex_pergunta.sh:889–898`. |
| **Revalidação e GO** | Sob a meta-trava, a porta consulta pausa e geração, relê N do blob de `main`, pede `CONFERE` ao titular e reconfere `wt`, gitfile, gitdir, `HEAD`, inventário vazio e insumos. Reconfira também os destinos novos antes do GO. Um `.claude` fisicamente redirecionado merece a mesma recusa já aplicada a `app` e `bin`. `bin/codex_pergunta.sh:1026–1053`, `bin/codex_admissao.py:194–222`. |
| **Inventário final** | A porta compara o filesystem com a base, combina `git status` inclusive ignorados, checa `HEAD` e o gitfile, e julga selo pelo texto regular da `wt` **e** pelo blob da base. Conserve as duas leituras. Um caminho proibido ou uma falha no inventário resulta em rc 3 e `.recusa`. Preserve as guardas de ignorados, autoload, links e tipos especiais. `bin/codex_pergunta.sh:305–366`, `:1122–1145`. |
| **`--encadeia`** | A porta exige cadeia começando em `red`, etapas distintas e lançadores canônicos sem recibos anteriores. Publica `construindo` no GO. Com volta limpa, rc 0 e resposta identificada, `_enc_commit` seleciona `TOCADO`, exclui a mensagem e diretórios, commita por caminho com hooks, confere o pai e a limpeza e arma `PROXIMO.md` com o SHA do commit. Acrescente os dois destinos de raiz à seleção e cubra a volta **só** com esses caminhos. Teste deleção separadamente. O pre-commit da casa prevê declaração explícita de deleção, e `_enc_commit` hoje só fornece `HASNER_COMMIT_PATHS`. Se o hook recusar, a porta avisa que ficou `construindo`, mesmo se o rc do executor foi 0. A instalação efetiva do pre-commit está **[nao verificado]**. `bin/codex_pergunta.sh:571–638`, `:1054–1066`, `:1172–1194`, `bin/commit_so_o_declarado.sh:17–37`. |

## 2. Censo de leitores e escritores

| Autoridade | Definição, leitores e selos |
|---|---|
| **`FECHADA` e `fechada()`** | Fonte no wrapper. `_NOMES` deriva nomes completos e módulos Python. O próprio inventário chama a função em pre-check, revalidação e fim. O disjuntor executa o bloco do wrapper vizinho. `test_wrapper2_lista_fechada.sh` executa o bloco, fixa os 12, enumera selos e retira um item por mutação. `test_codex_pergunta.sh` prova a guarda e a leitura dos dois textos. `bin/codex_pergunta.sh:293–303`, `:347–357`, `:739`, `:1039`, `:1125`, `bin/disjuntor.py:4007–4021`, `bin/tests/test_wrapper2_lista_fechada.sh:18–63`, `bin/tests/test_codex_pergunta.sh:485–497`, `:1437–1444`. |
| **`PROIBIDOS` e tags** | Fonte no wrapper, com `p_crons`, `p_models`, `p_claudemd`, `p_claude`, `p_git`, `p_compose`, `p_env`, `p_fora`, `p_autoload`. `p_fechada`, `p_ignorado`, `p_especial`, `p_link` e `p_hardlink` são guardas adjacentes do inventário. O disjuntor extrai a lista literal por `_PROIBIDO_LINHA_RE` e `_proibidos_por_tag()`. O selo geral prende cada `#G:` a um mutante. Preserve essa interface ou ajuste os leitores e as âncoras juntos. `bin/codex_pergunta.sh:273–291`, `:355–365`, `bin/disjuntor.py:3909`, `:3991–4004`, `bin/tests/test_codex_pergunta.sh:1406–1475`, `:1515–1518`. |
| **`OPUS_CONSTROI_TAGS` e `juiz_fechada()`** | O disjuntor define as quatro tags atuais. `proibidos_do_wrapper()` seleciona suas regex. `agente_nega()` combina regex e `fechada()` sobre `ARQUIVOS:`, com ao menos um caminho elegível, `wt-*` e modelo correto. Para selos lê o arquivo regular existente na raiz consultada. `PreToolUse` chama o disjuntor da principal. Os selos de despacho exercitam resultado, tags ausentes, execução do bloco e texto de lei. `bin/disjuntor.py:3917`, `:4007–4045`, `:4066–4116`, `:4290`, `.claude/settings.json:62–68`, `bin/tests/test_agente_no_modelo.sh:143–199`, `:333–381`, `:510–522`, `bin/tests/test_wrapper2_lista_fechada.sh:80–99`. |
| **`mao_unica()`** | Definida em `bin/mao_unica.py`. Lê os predicados de caminho e o registro de juízes, incluindo o da árvore candidata no merge. O CLI chama a mesma função. Os leitores operativos da cópia são `merge_obra()` e o `_mecanico()` da ACORDA. Após a ESMERIL, a ACORDA deixa de chamar `mao_unica()` para autorizar a pré-verificação. `bin/mao_unica.py:23–34`, `:152–185`, `:199–237`, `:261–285`, `bin/disjuntor.py:2400–2407`, `bin/acorda.py:85–105`, `bin/tests/test_mao_unica.sh:153–208`, `bin/tests/test_acorda.sh:722–794`, `bin/tests/test_wrapper2_lista_fechada.sh:72–78`, `x_voo_esmeril.patch` (`bin/rc_sem_colher.py`, hunk `+281`). |
| **`GUARDADO_RE` e `digest_guardado()`** | Definidos no disjuntor. Leitores diretos são `aprovacao_do_guardado()` e o CLI `--digest-guardado`. O hook consome o primeiro por `--merge-obra`. O Opus final usa o CLI e escreve o recibo. Os selos exercitam o digest, a identidade da obra, a autoria guardada e a fronteira do laudo. `bin/disjuntor.py:2477–2502`, `:2530–2589`, `:4830–4847`, `bin/commit_msg.sh:33–41`, `.claude/agents/verificador.md:8`, `bin/tests/test_wrapper2_lista_fechada.sh:111–207`, `bin/tests/test_verificador_grava_so_laudo.sh:83–169`, `bin/tests/test_b3_solta_sozinho.sh:639–666`. |

**Textos a sincronizar na fatia.** A cláusula já resolve o misto. Atualize a vigência do comboio e as cópias operativas de AGENTES e DESPACHO em `CLAUDE.md:244–249`, `:279–284`, `:293–307`, a instrução de sandbox e recibo em `.claude/skills/codex-e-agentes/SKILL.md:21–45`, a ressalva de pétrea com juiz falso em `.claude/skills/cura-e-selos/SKILL.md:55–57` e o manual em `app/docs/MODO-CHAT-CODEX.md:24–38`, `:61–67`. `paradas-e-avais` e o agente verificador já remetem às portas certas. A L-126 contém a emenda anterior. CORTES, PROMPTS, BACKLOG e LAPIDES registram a sucessão. Se mudar linhas do composto `CLAUDE.md` + skills, o selo pede atualização de `bin/tests/claude_md_linhas.ref` no mesmo commit. `.claude/skills/paradas-e-avais/SKILL.md:22–29`, `.claude/agents/verificador.md:8`, `app/docs/LEIS.md:149`, `app/docs/CORTES.md:681–682`, `app/docs/PROMPTS.md:3815–3816`, `app/docs/BACKLOG.md:3348`, `app/docs/LAPIDES.md:952–966`, `bin/tests/test_claude_md_regras_preservadas.sh:116–138`.

**Selos por citação literal na cópia.** A busca com as fronteiras de `_NOME_RE` encontrou 60 arquivos sob `bin/tests/`, incluindo auxiliares, com 45 que só nomeiam transferidos, 5 mistos e 10 que só nomeiam residuais. Os mistos são `test_codex_limite.sh:5,21`, `test_codex_pergunta.sh:16,47`, `test_codex_sonda.sh:2,29`, `test_orcamento_contexto.sh:20,24` e `test_wrapper2_lista_fechada.sh:3,18`. Os residuais exclusivos são `test_codex_estado.sh:11`, `test_codex_estado_evento.sh:11`, `test_deploy_portoes_antes_do_migrate.sh:16`, `test_deploy_recusa_conflito.sh:5`, `test_deploy_reload_gracioso.sh:9`, `test_import_tardio_contra_o_ar.sh:14`, `test_inventario_pessoal_no_commit.sh:6`, `test_relato_publica_claude_md.sh:3`, `test_sombra_guarda_num_sitio.sh:8` e `test_vigia_logins_sem_sobreposicao.sh:4`, todos sob `bin/tests/`. A classificação continua pelo conteúdo e pelo caminho, inclusive para nomes novos. `bin/codex_pergunta.sh:297–302`, `:347–350`, `bin/tests/test_wrapper2_lista_fechada.sh:39–45`.

## 3. Os quatro bloqueios

| Bloqueio | Estado e menor cura | RED que falha hoje e controle |
|---|---|---|
| **1. Construção e entrega ainda fechadas** | **Existe.** Ajuste a classificação do inventário, a escrita da raiz, o cabeçalho, a validação dos destinos e a seleção de `_enc_commit`. Ajuste o despacho de Opus no mesmo corte. `bin/codex_pergunta.sh:283–302`, `:620–638`, `:893–897`, `:1039–1045`, `:1075–1078`, `bin/disjuntor.py:4095–4115`. | Um construtor real edita `CLAUDE.md`, um arquivo em `.claude/` e um selo transferido em cópia limpa. As escritas da raiz devem funcionar, o inventário deve aceitar e a porta deve armar o SHA que contém os três. Hoje há a barreira de escrita da raiz, as recusas do inventário e o filtro do commit. Controles: `bin/` comum já passa e `bin/deploy.sh` continua dando rc 3. `bin/tests/test_codex_pergunta.sh:485–497`, `:1187–1215`, `bin/tests/prova_codex_pergunta_real.sh:62–74`. |
| **2. Pétrea ainda pode cair em MÃO DUPLA** | **Existe.** Faça `mao_unica()` reconhecer toda a pétrea pelo predicado da versão aprovada, com os blobs anterior e candidato para os selos. Preserve a classificação existente dos demais caminhos. `bin/mao_unica.py:199–237`, `:261–279`, `bin/disjuntor.py:2400–2417`. | Edição isolada de `CLAUDE.md`, `.claude/settings.json`, `.gitignore`, do wrapper ou de um selo que nomeia `disjuntor.py`, com registro legível, deve classificar MÃO ÚNICA. Para provar o B3, forneça recibo válido e arme a obra. Hoje uma edição que cai em MÃO DUPLA passa com aviso. Controle: `bin/x.sh` continua MÃO DUPLA, embora cobre recibo por `bin/`. `bin/tests/test_mao_unica.sh:153–203`, `bin/tests/test_wrapper2_lista_fechada.sh:72–78`, `bin/disjuntor.py:2395–2417`, `:2477–2502`. |
| **3. Merge pétreo isolado passa sem recibo** | **Existe.** Amplie o gatilho do digest para `bin/`, migrations e toda a pétrea. Reuse recibo por obra e árvore real do índice. `.git*` casa em qualquer nível. Se um caminho pétreo estiver sob `app/docs/`, a exclusão das notas ordinárias do digest precisa ceder para esse caminho, ou ele continua fora da prova. `bin/codex_pergunta.sh:285–287`, `bin/disjuntor.py:2477–2502`, `:2549–2589`. | Faça três merges isolados, de `CLAUDE.md`, `.claude/settings.json` e `.gitignore`, cada um sem recibo. Espere rc 5 no disjuntor e recusa no hook. Hoje os três ficam fora do gatilho. O caso 7c é o controle: junto com `bin/x.sh`, `.claude/` ou `.gitignore` já muda o digest. `bin/commit_msg.sh:33–41`, `bin/tests/test_wrapper2_lista_fechada.sh:146–160`. |
| **4. A candidata ainda pode fornecer o próprio juiz** | **Existe.** Fixe a versão aprovada do cobrador **e das dependências que ele carrega** antes da aplicação na principal. Julgue com ela a base e a árvore candidata. Qualquer alteração do wrapper que abrigue `JUIZ-FECHADA` ou `PROIBIDOS` já fica coberta pelo próprio caminho do wrapper. Confira a integridade dos blocos, inclusive marcadores, sem usar a regra candidata para decidir sua promoção. `bin/hooks.sh:12–15`, `:73–83`, `bin/commit_msg.sh:14–20`, `:33–41`, `bin/disjuntor.py:2488–2502`, `:2504–2529`, `:3991–4021`. | Na fixture do hook, cubra uma candidata que muda o bloco de política e outra que muda o cobrador. Com recibo ausente, ambas devem ser barradas pela revisão anterior, ainda que a principal já contenha arquivos da candidata. Hoje o caso 7f prova que trocar o wrapper vizinho altera o comportamento do leitor. Controle: mudança válida, com recibo da obra para a árvore efetiva, passa pela revisão anterior e só governa a próxima promoção. `bin/tests/test_wrapper2_lista_fechada.sh:188–207`, `bin/tests/test_hook_mensagem_em_toda_copia.sh:47–71`, `.claude/skills/raias-e-pouso/SKILL.md:44–49`. |

Os REDs acima são previsões por leitura. Execução, resultado dos mutantes e efeito pós-pouso estão **[nao verificado]**. [nao verificado]

## 4. O que a casa já tem para aprovar a própria mudança

- **O recibo vincula a obra ao diff.** `commit-msg` recebe a árvore produzida por `git write-tree`. Em merge com `MERGE_HEAD`, chama `--merge-obra`. O digest usa os registros binários ordenados de `git diff-tree`, de `HEAD` à árvore, com a exclusão atual de `app/docs/`. Cobra de cada `OBRA:` um `APROVA-DIFF` do digest em `logs/<OBRA>/final/laudo_*.md`. Essa fatia já toca `bin/`, então o cobrador **antigo** já consegue exigir seu recibo. `bin/commit_msg.sh:19–41`, `bin/disjuntor.py:2463–2502`, `:2530–2589`.
- **O Opus final tem escritor reservado.** O agente grava o próprio laudo final via `Write`; o hook verifica papel, obra e caminho resolvido nas ferramentas de escrita guardadas. O wrapper recusa a saída do Codex em `final/`. O cobrador verifica arquivo, identidade e digest. A leitura completa pelo Opus é parte do rito, e escrita via Bash fica fora dessa prova mecânica. A conferência do aval pertence ao censo antes da vaga. `.claude/agents/verificador.md:8`, `.claude/skills/cura-e-selos/SKILL.md:38–57`, `bin/disjuntor.py:2592–2606`, `:2643–2689`, `:3795–3833`, `bin/codex_pergunta.sh:244`, `:669`.
- **O furo é a revisão efetivamente executada.** O hook instalado delega por caminho fixo à principal. `git merge --no-ff --no-commit` pode colocar os arquivos candidatos nesse caminho antes de o hook abrir `commit_msg.sh`, `disjuntor.py`, `mao_unica.py` e a fronteira do wrapper. O caminho do hook comprova a localização, sem fixar os bytes. A menor ancoragem durável é o ponto que o **Code controla antes da aplicação** selecionar a revisão aprovada e carregar dela a cadeia julgadora, com o índice candidato como entrada. Para o primeiro pouso, use o cobrador anterior para o digest de `bin/`, aplique o rito pétreo completo e confira a igualdade da árvore aprovada com a árvore efetiva. Se a árvore mudar, a aprovação precisa corresponder à nova árvore. Preserve o pouso em merge `--no-ff`; a porta atual só roda com `MERGE_HEAD`. `bin/hooks.sh:12–15`, `:73–83`, `bin/commit_msg.sh:19–41`, `bin/disjuntor.py:2395–2403`, `:2472–2477`, `:2504–2529`, `.claude/skills/raias-e-pouso/SKILL.md:41–49`.

## 5. Matriz de aceitação

Para os casos de escrita abaixo, **aceita** significa cópia limpa na entrada, alteração regular e inventário final aceito. Uma alteração já presente antes do GO dá rc 2; uma alteração proibida descoberta no fim dá rc 3. Os casos de merge seguem o rito independentemente de quem construiu. `bin/codex_pergunta.sh:735–741`, `:1039–1045`, `:1122–1145`, `CLAUDE.md:297–302`.

| Caso | Resposta depois da virada |
|---|---|
| Qualquer um dos dez itens | Codex aceita e a porta pode commitar na `wt`. Merge pelo rito pétreo. `CLAUDE.md:297–302`, `bin/codex_pergunta.sh:297`, `:620–638`. |
| `deploy.sh` ou `raspar_publico.py` | Codex recusa. Opus construtor elegível para o residual, com revisão final independente. `CLAUDE.md:297–302`, `bin/disjuntor.py:4066–4116`. |
| Selo exclusivo residual | Codex recusa. `test_relato_publica_claude_md.sh` é um exemplo pelo raspador. `bin/tests/test_relato_publica_claude_md.sh:3`, `bin/codex_pergunta.sh:294–302`, `CLAUDE.md:297–300`. |
| Selo misto | Codex aceita e o merge segue o rito pétreo. `test_wrapper2_lista_fechada.sh` nomeia ambos os lados. `CLAUDE.md:297–302`, `bin/tests/test_wrapper2_lista_fechada.sh:3`, `:18–19`. |
| Selo novo | Julgar pelo blob candidato: só residual recusa, transferido ou misto aceita como pétrea, sem menção segue a regra ordinária de `bin/`. Um selo ainda inexistente, sozinho no brief, segue sem abrir Opus pela leitura atual de `ARQUIVOS:`. `bin/codex_pergunta.sh:297–302`, `:347–357`, `bin/disjuntor.py:4104–4113`, `CLAUDE.md:297–302`. |
| Selo apagado ou esvaziado | A classe vem também do blob-base. Residual exclusivo recusa; transferido ou misto mantém o rito pétreo. A deleção na entrega encadeada passa ainda pela guarda de deleção do commit. `bin/codex_pergunta.sh:345–357`, `bin/tests/test_codex_pergunta.sh:494–497`, `bin/commit_so_o_declarado.sh:29–37`, `CLAUDE.md:297–302`. |
| `CLAUDE.md` da raiz / aninhado | Raiz aceita e entra em `--encadeia`. `app/CLAUDE.md` continua recusado por `p_claudemd`. `bin/codex_pergunta.sh:285`, `:620–638`, `bin/tests/test_codex_pergunta.sh:987`, `x_corte_0945.txt:1`. |
| `.claude/` da raiz / aninhado | Arquivo regular sob a `.claude/` da raiz aceita e entra em `--encadeia`. `app/.claude/settings.json` continua recusado por `p_claude`. Um arquivo irmão da raiz continua fora por `p_fora`. `bin/codex_pergunta.sh:286–291`, `:620–638`, `bin/tests/test_codex_pergunta.sh:492–493`, `:988`, `x_aval.txt:1`. |
| `.git*`, `crons.py`, `models/` | `.git*` em qualquer nível continua recusado ao Codex e sujeito ao rito pétreo. `app/config/crons.py` e qualquer segmento `models/` continuam recusados ao Codex e elegíveis ao Opus. `models.py` segue sua regra atual. `bin/codex_pergunta.sh:275–287`, `bin/disjuntor.py:3917`, `CLAUDE.md:279–302`. |
| Symlink | Destino gravável redirecionado falha no pre-check ou na revalidação. Link tocado no diff final dá rc 3, inclusive em destino transferido. `bin/codex_pergunta.sh:360–365`, `:646–651`, `:1039–1045`, `:1125–1145`, `bin/tests/test_codex_pergunta.sh:1016–1017`. |
| Despacho do Opus | Em obra nova, brief só de transferidos, selo misto ou raiz recém-entregue nega Opus **construtor**. Caminho residual elegível abre com `wt-*` e modelo certo. Preserve a transição expressa para obras pré-0950. O Opus final abre pelo papel de verificar. `CLAUDE.md:244–249`, `:297–305`, `bin/disjuntor.py:4066–4116`. |
| Merge isolado de `CLAUDE.md`, `.claude/` ou `.gitignore` | Cada um é MÃO ÚNICA. Sem recibo correto, rc 5 no disjuntor; com recibo de cada obra, segue ao B3. Um B3 armado segura o merge. `CLAUDE.md:294–302`, `bin/disjuntor.py:2395–2417`, `:2549–2589`. |
| Chamada em voo | Preserva a política com que começou, desde que a revisão dos leitores tardios também seja preservada até a conclusão. Na janela proposta, as antigas terminam antes da troca e as novas abrem depois do pouso. `bin/codex_pergunta.sh:270–367`, `:1034–1039`, `:1125`, `:1186–1194`, `bin/commit_msg.sh:14–41`. |

## 

[truncado em 20000 de 26422 caracteres]

## 17/12 00:50 · sessao 31e4f1c1c207 · PETREA-CODEX-1212-0945 · verificador · origem=Code

RESUMO: verde | proximo: seguir a fila com opus após cumprir AVAL-CONFERIDO, se exigível | onde: CLAUDE.md:223 [nao verificado]

1. **Sim.** Só mudou a frase sobre divergências. O item 6 fica resolvido: divergência respondida pela lei se corrige e se registra no RELATO. Só lacuna real ou caso que exige `!` sobe ao Ronald. `x_aval_original.txt:1`, `x_aval_corrigido.txt:1`, `CLAUDE.md:219`, `CLAUDE.md:225`.

2. **Não sobra ordem contrária à regra escrita.** O `corte Ronald` substitui a espera pelo comboio, mantém a prioridade da PAR e preserva o rito da pétrea: opus constrói esta obra, com MÃO ÚNICA, opus final completo e `APROVA-DIFF` antes do merge. `x_aval_corrigido.txt:1`, `CLAUDE.md:210`, `CLAUDE.md:299`, `CLAUDE.md:301`, `CLAUDE.md:304`, `app/docs/BACKLOG.md:3352`.

Estado da fila, chamadas em voo, janela de pouso e prova da chamada real com recibo: [nao verificado]. [nao verificado]

## 17/12 00:50 · sessao e05a1214908a · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | fila 0 | proximo: medir os dois mutantes de mtime | onde: bin/tests/test_rc_sem_colher.sh:1487

1. **Bloqueio anterior resolvido.** Atrase a consulta de entrada em 1,2 s, publique `rc=0` e faça o `ps` da segunda consulta falhar com `rc=1` após 2,2 s. Mesmo que o `atexit` grave a segunda linha, `_espera_acorda` devolve `1` e os dois casos falham. `bin/rc_sem_colher.py:741` `bin/disjuntor.py:3932` `bin/tests/test_rc_sem_colher.sh:1061` `bin/tests/test_rc_sem_colher.sh:1067` `bin/tests/test_rc_sem_colher.sh:1076` `bin/tests/test_rc_sem_colher.sh:1092`
2. **Demais chamadores preservados.** `vence`, `vence_ctime`, `rc1` e `dois_rc` continuam decidindo pelo tempo e pela saída. `bin/tests/test_rc_sem_colher.sh:1105` `bin/tests/test_rc_sem_colher.sh:1115` `bin/tests/test_rc_sem_colher.sh:1172` `bin/tests/test_rc_sem_colher.sh:1190`
3. **Os dois ramos estão cobertos.** O rename troca o recibo de `10:00` pelo de `10:10 rc=7`. `mtime-do-stat-rrc` conserva `10:00` no ramo de `r.rc`; `mtime-do-stat` faz o mesmo no ramo de `b.rc`. Cada um derruba a asserção correspondente. `bin/tests/test_rc_sem_colher.sh:297` `bin/tests/test_rc_sem_colher.sh:363` `bin/tests/test_rc_sem_colher.sh:1487` `bin/rc_sem_colher.py:255`

Execução dos selos e dos mutantes nesta revisão, hash Git e ocorrência em produção [nao verificado].

## 17/12 00:49 · sessao efbfaf1d9060 · AVISO-ABONO-EM-DIA-TRABALHADO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: aguardar o pouso da PAR para integrar a fatia 1 | onde: x_aval.txt:5 [nao verificado]

**BLOQUEIO**

1. A c7 fecha o bloqueio da c6 nos três caminhos. Na reabertura, a porta relê a linha sob trava na mesma instância, atualiza e grava `status` e devolve esse objeto ao Resolver e ao Haiku. Isso cobre a instância que já estava em memória com o valor antigo. O vigia já seleciona só aprovadas. `app/ponto/services/ausencia.py:88,1146,1160,1517,1535,1543` `app/ponto/services/veredito_celula.py:538` `app/core/views_ia.py:1009` `app/ponto/services/vigia_ausencia.py:56`

2. O filtro preserva os avisos pedidos. O brief exige abono já aprovado, e a consulta ainda exige efeito `ABONA`, exclui férias e usa as batidas apuráveis do turno. `x_brief.md:7` `app/ponto/services/ausencia.py:251,261,267`

3. A c8 carrega todos os campos usados da ausência. `efeito` usa o `tipo` já carregado. A mudança fica na projeção do SELECT, com os mesmos valores de `n`, ocorrências e frases. `app/ponto/models.py:854` `app/ponto/services/vigia_ausencia.py:56,63,66,73`

4. Na criação, Resolver e Haiku pedem `aprovada`, e `_lancar_ausencia` grava esse valor. Na reabertura, `estado_inicial` escolhe a espera e `mudar_estado` a grava. A consulta e o vigia usam o mesmo literal gravado. A prévia do Haiku ainda promete aprovação em texto fixo, inclusive quando a confirmação reabre em espera. `app/ponto/services/veredito_celula.py:505` `app/ponto/services/checar_ausencia.py:46` `app/ponto/services/ausencia.py:619,1083,1160,1527` `app/core/views_ia.py:952` `app/ponto/services/ausencia.py:253` `app/ponto/services/vigia_ausencia.py:56`

5. Pelo código, os REDs da c7 confirmam o mesmo PK reaberto em espera e a batida apurável antes de checar a ausência do aviso. O da c8 confirma a ocorrência antes de procurar a recarga por PK. O recorte lista as três falhas esperadas nos mutantes. A asserção exata que falhou em cada execução fica [nao verificado]. `app/ponto/tests/test_veredito_view.py:143` `app/core/tests/test_haiku_cirurgico.py:169` `app/ponto/tests/test_a6_vigia_familia_ausencia.py:247` `x_red.txt:12`

**FILA**

Os quatro itens seguem para a fatia 2: custo das consultas e reflexo nos totais, resumo semanal que compara só os números, cobertura do corte de calendário e rótulos antigos. Dano em produção [nao verificado]. `app/ponto/turnos.py:3167` `app/ponto/services/vigia_ausencia.py:244` `app/pautas/semanal.py:245` `app/ponto/tests/test_veredito_view.py:16,38` `app/api/views_mensageria.py:1445` `app/config/crons.py:790`

## 17/12 00:46 · sessao 460a3cf590ca · PETREA-CODEX-1212-0945 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a devolucao automatica ao chat e reconferir o aval | onde: CLAUDE.md:218

1. **Fatos do aval.** O BACKLOG confere na linha **3348**: faltam wrapper, disjuntor e selo. A recusa também confere em `bin/codex_pergunta.sh:357`: a lista ainda inclui o próprio wrapper, o disjuntor e `bin/deploy.sh`, e alcança o selo misto. Os três caminhos nomeados ficam em `bin/`, sem interseção com o recorte `app/` descrito no anexo. O cruzamento dos diffs reais em voo fica **[nao verificado]**. `app/docs/BACKLOG.md:3348`, `bin/codex_pergunta.sh:294–302`, `bin/codex_pergunta.sh:355–366`, `x_aval.txt:1`.

   A cópia registra o pouso separado do INTERVALO em 13/12. A espera antiga ainda está escrita na cláusula e no BACKLOG. A nova ordem do `corte Ronald` é o que substitui essa espera. O `PROXIMO` da obra, o estado do vivo e a falta de data da PAR ficam **[nao verificado]**. `app/docs/BACKLOG.md:2938`, `app/docs/RELATO.md:4261–4265`, `CLAUDE.md:204–211`, `CLAUDE.md:303–305`, `app/docs/BACKLOG.md:3348`.

2. **Quem constrói até o pouso.** O **opus** constrói esta virada. É a continuação da obra 0945, que já constava em construção no registro do 0950. A cláusula mantém o opus nas obras abertas antes do 0950 e põe o pouso do wrapper como pré-requisito da parte entregue ao Codex nas obras novas. Depois da virada, nessa parte transferida, o opus faz a conferência. O rito já exige MÃO ÚNICA, opus final completo e `APROVA-DIFF` antes do merge. A instrução do aval que conflita com a regra escrita é a devolução automática ao chat, tratada no item 6. `app/docs/CORTES.md:681–682`, `CLAUDE.md:297–305`, `.claude/skills/codex-e-agentes/SKILL.md:24–38`.

3. **Os quatro bloqueios continuam na cópia.**

   | Bloqueio | O que o código ainda faz |
   |---|---|
   | **1. Construção** | O inventário recusa os caminhos pétreos. A escrita do executor e a entrega por `--encadeia` só abrangem `app/` e `bin/`, deixando `CLAUDE.md` e `.claude/` fora desse fluxo. O disjuntor ainda usa a lista atual para admitir opus construtor. `bin/codex_pergunta.sh:283–302`, `bin/codex_pergunta.sh:618–631`, `bin/codex_pergunta.sh:1068–1079`, `bin/disjuntor.py:4095–4116`. |
   | **2. MÃO ÚNICA** | Uma edição isolada de `CLAUDE.md` pode cair em MÃO DUPLA. O B3 registra aviso e libera nessa classe, e a ACORDA usa o mesmo juiz para decidir o passo de verificação. `bin/mao_unica.py:199–237`, `bin/disjuntor.py:2395–2407`, `bin/acorda.py:85–104`. |
   | **3. Recibo** | O gatilho mecânico cobre `bin/` e `migrations/`. Um merge só de `CLAUDE.md`, `.claude/settings.json` ou `.gitignore` fica sem cobrança mecânica. A cláusula já exige o recibo por conduta. `bin/disjuntor.py:2477–2478`, `bin/disjuntor.py:2488–2499`, `bin/disjuntor.py:2549–2561`, `.claude/skills/codex-e-agentes/SKILL.md:28–35`. |
   | **4. Revisão aprovada da guarda** | O disjuntor lê `PROIBIDOS` e `JUIZ-FECHADA` do wrapper vizinho no filesystem. O hook delega por caminho fixo, e o cobrador também é carregado do disco. Falta fixar a política e o cobrador na revisão já aprovada para julgar a candidata. `bin/disjuntor.py:3991–4021`, `bin/hooks.sh:12–15`, `bin/hooks.sh:75–80`, `bin/commit_msg.sh:14–20`, `bin/commit_msg.sh:33–41`. |

   **Há trabalho além dos três arquivos.** O bloqueio 2 alcança `bin/mao_unica.py`, o juiz compartilhado pelo merge e pela ACORDA. O bloqueio 4 pode alcançar `bin/commit_msg.sh` e `bin/hooks.sh`, conforme o ponto escolhido para fixar a revisão aprovada. Essas mudanças cabem em “com os 4 bloqueios resolvidos”, dentro do efeito pedido para esta obra. `x_aval.txt:1`, `CLAUDE.md:31–32`, `CLAUDE.md:301–302`, `bin/disjuntor.py:2400–2403`, `bin/acorda.py:85–89`, `bin/commit_msg.sh:33–41`, `bin/hooks.sh:75–80`.

4. **Selo misto.** A exclusão dos selos que **só** nomeiam deploy ou raspador deixa o misto do lado entregue ao Codex. A cláusula já diz “inclusive o misto”. `test_wrapper2_lista_fechada.sh` é um exemplo: nomeia os dois excluídos e também itens transferidos. O wrapper atual ainda o recusa. A aceitação real do selo e a recusa de `bin/deploy.sh` após a virada ficam **[nao verificado]**. `CLAUDE.md:297–299`, `bin/tests/test_wrapper2_lista_fechada.sh:18–35`, `bin/codex_pergunta.sh:294–302`, `bin/codex_pergunta.sh:355–366`.

5. **Construir em cópia e pousar depois.** Sim. Pelo novo corte, o opus pode construir em cópia no encaixe depois da fatia 1 e antes das fatias 2 a 4, preservando a prioridade total da PAR. O pouso é próprio de instrumento, com a árvore certificada e sem interromper chamada em voo. O cumprimento da fatia 1, a vaga e a janela de pouso ficam **[nao verificado]**. `x_aval.txt:1`, `CLAUDE.md:33–34`, `CLAUDE.md:204–211`, `app/docs/BACKLOG.md:3352`, `app/docs/LEIS.md:133`, `.claude/skills/raias-e-pouso/SKILL.md:36–49`, `.claude/skills/fila-e-dossie/SKILL.md:19–21`.

6. **“Divergência volta ao chat”.** A LEI-PELO-CODEX manda corrigir e registrar a divergência que a lei escrita já resolve. Lacuna real sobe como `lei:` no topo do RELATO, com números e as fontes candidatas. Os casos que exigem `!` seguem a porta própria. Quando `AVAL-CONFERIDO` for exigível, o texto corrigido pede reconferência verde com prova da chamada real e recibo válido, ou dispensa literal do Ronald. `CLAUDE.md:189–203`, `CLAUDE.md:218–226`. [nao verificado]

## 17/12 00:44 · sessao 7d80446a2cfe · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 0 | proximo: exigir rc 0 do juiz no laço e preservar o status da espera | onde: bin/tests/test_rc_sem_colher.sh:1058

**BLOQUEIA — Os dois casos ainda podem dar verde sem um veredito válido no laço.** Entrada concreta: publique o `rc=0`, faça a consulta de entrada levar 1,2 s e o `ps` da segunda consulta falhar com rc 1 aos 3 s do laço. A exceção roda o `atexit` e grava a segunda linha. A espera sai com erro, mas `_espera_acorda` descarta esse status. Com mais de 4 s medidos e sem o nome da obra na saída, ambos os casos passam. `bin/rc_sem_colher.py:741` `bin/tests/test_rc_sem_colher.sh:1058` `bin/tests/test_rc_sem_colher.sh:1065` `bin/tests/test_rc_sem_colher.sh:1074` `bin/tests/test_rc_sem_colher.sh:1089` `bin/disjuntor.py:3932`

- **Item 2.** O cenário anterior, em que o teto mata a segunda consulta antes da leitura, agora deixa só uma linha e derruba o caso. Uma vez registrado, o `atexit` roda na saída normal e na exceção Python não tratada. Se o SIGTERM chega antes do callback, ele não roda. Se chega depois da gravação, a linha já conta. `bin/tests/test_rc_sem_colher.sh:1083` `bin/tests/test_rc_sem_colher.sh:1089` `bin/disjuntor.py:3930`
- **Relógio.** A publicação continua com 179 s em T e 181 s em T+2. `vence` mede a segunda consulta no laço, `vence_ctime` mede a entrada da espera seguinte e os casos de saída fazem uma consulta por fixture. `bin/tests/test_rc_sem_colher.sh:1091` `bin/tests/test_rc_sem_colher.sh:1099` `bin/tests/test_rc_sem_colher.sh:1109` `bin/tests/test_rc_sem_colher.sh:1146`
- **Mutantes.** O delta preserva as mutações. A falsa morte de `encadeado-desligado-espera` segue possível se o produtor atrasar até sobrar só uma consulta. O executor aceita qualquer falha do caso. `x_so_a_cura.patch:5` `bin/tests/test_rc_sem_colher.sh:1065` `bin/tests/test_rc_sem_colher.sh:1354` `bin/tests/test_rc_sem_colher.sh:1496`

Hash Git, execução dos selos e ocorrência em produção [nao verificado].

## 17/12 00:40 · sessao 2367ce86d433 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 0 | proximo: testar com a porta real e exigir o retorno do juiz no laço | onde: bin/tests/test_rc_sem_colher.sh:1088

### BLOQUEIA

1. **A pergunta ausente foi curada. A porta falsa ainda muda o veredito dos casos 20 e 21.** A fixture agora cria `r.q.md` e o duplo exige leitura. Uma entrada concreta é `CODEX_TIMEOUT=0` no ambiente do selo. A ACORDA repassa a variável, o duplo produz `FIM 0` e a porta real recusa com `rc=2`, derrubando a asserção de `FIM 0` dos dois casos. [bin/tests/test_acorda.sh:87] [bin/tests/test_acorda.sh:125] [bin/acorda.py:353] [bin/codex_pergunta.sh:159] [bin/tests/test_acorda.sh:885] [bin/tests/test_acorda.sh:933]

2. **As duas esperas ainda podem dar verde sem o juiz do laço ler o zero.** Se a entrada ficar suspensa logo após escrever em `consultas`, o produtor pode publicar antes da primeira leitura, como no laudo anterior. O `sleep 1` continua antes da publicação. Se a segunda consulta registrar a partida e for interrompida pelo teto de 4 s antes de ler o recibo, os casos aceitam a contagem de duas e a ausência da obra na saída. Se o produtor atrasar até depois do teto, só há uma consulta e os dois controles podem ficar vermelhos. [bin/tests/test_rc_sem_colher.sh:911] [bin/tests/test_rc_sem_colher.sh:1057] [bin/tests/test_rc_sem_colher.sh:1064] [bin/tests/test_rc_sem_colher.sh:1073] [bin/tests/test_rc_sem_colher.sh:1088] [bin/disjuntor.py:3929] [bin/rc_sem_colher.py:1177] [nao verificado]

**Força dos mutantes.** O delta preserva os mutantes. A nova contagem pode dar uma falsa morte a `encadeado-desligado-espera` quando o produtor atrasa e só há uma consulta. O executor do mutante aceita qualquer falha do caso como morte. [x_so_a_cura.patch:19] [bin/tests/test_rc_sem_colher.sh:1065] [bin/tests/test_rc_sem_colher.sh:1353] [bin/tests/test_rc_sem_colher.sh:1495]

Execução dos casos e mutantes e ocorrência em produção **[nao verificado]**.

## 17/12 00:39 · sessao 2b70aba93591 · COBPARC-FUROS-LEITOR-PARCIAL · leitura · origem=Code

RESUMO: achado | proximo: decidir como materializar a candidata limpa em copia | onde: bin/commit_msg.sh:33

1. **Ambos alcançam commits de merge em cópia.** O hook dispara com `MERGE_HEAD`, em toda worktree, sem testar a branch. Cobra primeiro `APROVA-DIFF` se o diff traz `bin/` ou migrations (rc 5). Depois, em mão única, B3 armado recusa (rc 3). O aval de 29/11 registrou o recorte por primeiro pai `main`, mas o hook lido não o aplica. `bin/commit_msg.sh:2–5,33–41` · `bin/disjuntor.py:2395–2417,2492–2499,2588` · `app/docs/PROMPTS.md:3302`

2. **LACUNA.** A lei manda juntar em cópia e pousar a árvore que a inteira certificou, com `cmp` antes do commit. A skill documenta que rebase, cherry-pick e commit comum ficam fora dessa cobrança. Permissão ou proibição geral de squash, rebase ou cherry-pick **para montar essa candidata** [nao verificado]. Há aval nominal de squash na CATRACA. `app/docs/LEIS.md:135` · `.claude/skills/raias-e-pouso/SKILL.md:41–47` · `.claude/skills/codex-e-agentes/SKILL.md:35` · `app/docs/PROMPTS.md:3539`

   - **Junção sem commit em cópia, para `pre-opus`.** Custo: a foto só incorpora mudanças em `app/`, a certificação de pouso exige cópia limpa e a foto alcançável sem `OBRA:` impede a soltura automática do B3 se tiver a mesma árvore. `bin/suite.sh:578–582,607–636,790–795` · `bin/disjuntor.py:1550–1558`
   - **Commit de ensaio de um pai em cópia limpa, se decidido para o caso.** Custo: provar por `cmp` que reproduz a junção e manter o vínculo da árvore com `OBRA:`. A pista confere o SHA da candidata. `.claude/skills/raias-e-pouso/SKILL.md:41–42` · `bin/disjuntor.py:1523–1533` · `bin/pista_certifica.sh:54–56`

3. **O merge na main continua julgado.** O hook passa o `write-tree` do índice. Na soltura vinculada por ACHADO, **`bin/disjuntor.py:2427`** compara a árvore gravada com a aprovada, fora de `app/docs/`. O `APROVA-DIFF` recalcula `HEAD → árvore gravada`, com a mesma exclusão, e exige o digest no laudo de cada obra. `bin/commit_msg.sh:20,39` · `bin/disjuntor.py:2427–2434,2488–2499,2559,2573–2578`

## 17/12 00:34 · sessao 1b421d70b838 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 3 | fila 8 | proximo: exercitar a porta real no caso 21 e corrigir a espera e o recorte dos selos | onde: bin/tests/test_acorda.sh:85

### BLOQUEIA

1. **Caso 21 pode dar verde com uma chamada que a porta real recusaria.** A troca da asserção está correta para o novo contrato. Com aceite e diff legível, mão única deve dar GO ao verificador e devolver o recibo à sessão. O teste prova esse GO, mas passa `r.q.md` sem criá-lo. O duplo ignora a pergunta e grava um `.id` literal. O wrapper real sairia com `rc=2` por pergunta ilegível. O caso 20 usa o mesmo duplo. [bin/rc_sem_colher.py:605] [bin/tests/test_acorda.sh:85] [bin/tests/test_acorda.sh:123] [bin/tests/test_acorda.sh:925] [bin/codex_pergunta.sh:123] [nao verificado]
2. **A espera ainda publica por atraso fixo.** `caso_espera_pendente` ganhou a contagem de consultas, mas o produtor publica depois de `sleep 1`, sem aguardar a consulta de entrada. Com a entrada atrasada, as duas consultas podem ver o recibo já pronto. O brief pede sincronização por evento. [bin/tests/test_rc_sem_colher.sh:1054] [bin/tests/test_rc_sem_colher.sh:1066] [x_brief.md:18]
3. **O recorte pode dar verde indevido.** Em `test_acorda.sh`, um nome inexistente comum falha, mas uma função Bash exportada `caso_inexistente` que retorna 0 é aceita como caso. No outro selo, zero correspondências falha, porém os argumentos `'caso_orfao caso_colhido' inexistente` podem dar verde. `$*` mistura os argumentos e a contagem de dois itens mascara o nome inválido. [bin/tests/test_acorda.sh:1077] [bin/tests/test_rc_sem_colher.sh:1331] [bin/tests/test_rc_sem_colher.sh:1578] [nao verificado]

O **caso 4** mede a regra nova. Dois cron dão um GO, um par que compartilha gatilho ou lançador espera enquanto falta `FIM`, e depois um par distinto com alvo livre anda. O par original continua bloqueado com o mesmo recibo, mesmo após republicar o plano. Por nome, o inventário é **24→25** casos no ACORDA e **156→160** casos e **185→193** mutações explícitas no outro selo, além de um controle por caso. A troca de relógio no `test_colher_rc` substitui a regra antiga pelo teto contado do recibo tardio. [bin/tests/test_acorda.sh:308] [bin/tests/test_acorda.sh:342] [bin/tests/test_acorda.sh:1041] [bin/tests/test_rc_sem_colher.sh:1329] [bin/tests/test_rc_sem_colher.sh:1350] [bin/tests/test_rc_sem_colher.sh:1524] [bin/tests/test_colher_rc.sh:369]

### FILA

Os sete mecanismos do laudo anterior permanecem na cópia. A ocorrência das entradas abaixo em produção neste hash está **[nao verificado]**.

1. **Porta por caminho.** Trocar `bin/suite.sh` entre a confirmação e a abertura pelo Bash faz o GO abrir a versão nova. A intermediária também aceita cópia e saída sem vínculo com a obra e começa a trabalhar antes da guarda da pista. [bin/acorda.py:167] [bin/acorda.py:303] [bin/acorda.py:359] [bin/volta_intermediaria.sh:18] [bin/suite.sh:420]
2. **GO repetido.** Retirar da trilha as linhas completas da tentativa passa pela checagem do último `\n`. Com trilha íntegra, `FIM` sem saída seguido de regravação do gatilho dentro da janela também libera o par. [bin/acorda.py:296] [bin/rc_sem_colher.py:478] [bin/rc_sem_colher.py:535]
3. **Identidade do `FIM`.** Uma troca do `r.rc` antes da captura pode entrar na prova. Depois da captura, mesmos bytes e mtime conservam a identidade. A triagem também reabre o laudo por caminho. [bin/acorda.py:116] [bin/acorda.py:272] [bin/rc_sem_colher.py:312] [bin/rc_sem_colher.py:497]
4. **Corrida GO–`LANCADO`–`FIM`.** Um zero publicado antes de `LANCADO` pode acordar cedo. Morte antes de destacar o leitor pode deixar o `FIM` ausente. `FIM` de PID errado é ignorado, e zero de outro produtor no caminho esperado pode ficar calado até 180 s do mtime. Os novos casos cobrem o teto, `FIM ?` e vínculos trocados com trilha montada. [bin/acorda.py:361] [bin/rc_sem_colher.py:377] [bin/rc_sem_colher.py:655] [bin/tests/test_rc_sem_colher.sh:1111] [nao verificado]
5. **Legado.** Reserva antiga incompleta pode vetar o rearme indefinidamente. Sem plano reconhecido, `LANCADO` antigo pode calar zero substituído no mesmo segundo. Na cabeça, a própria CLI aceita plano fresco sobre zero de 40 min na fixture. Há registro de `LANCADO` legado em uso, mas o veto e a supressão nessa versão estão **[nao verificado]**. [bin/rc_sem_colher.py:535] [bin/rc_sem_colher.py:630] [bin/tests/test_colher_rc.sh:254] [app/docs/RELATO.md:512]
6. **V6 pela metade.** Se o produtor trocar `r.rc` após o primeiro `rename`, a segunda confirmação pode sair `rc=1` com o plano publicado e a marca ausente. O aceite ainda pode ser reutilizado para outro recibo do mesmo caminho, minuto e SHA. Na cabeça, basta um token de teste `ok` e o próprio gatilho serve como RED. [bin/colher_rc.py:166] [bin/colher_rc.py:190] [bin/rc_sem_colher.py:395] [bin/rc_sem_colher.py:605] [nao verificado]
7. **Espera vencida.** Plano em `T−179 s`, zero com `ctime` em `T−600 s` e nenhum `.rc` mais novo. A entrada cala, a pendência vence em `T+1 s` e o `find` impede a reconsulta. A espera pode terminar vazia com sucesso aos 300 s, cerca de **299 s após vencer**. Só uma nova consulta pode trazer a devolução. O caso novo usa marca artificial no futuro e teto de 4 s. [bin/disjuntor.py:3929] [bin/rc_sem_colher.py:646] [bin/tests/test_rc_sem_colher.sh:911] [bin/tests/test_rc_sem_colher.sh:1099]
8. **Provas pendentes.** Os casos 23–24 montam o plano à mão e provam o consumo pela ACORDA. A escrita pela porta do construtor fica **[nao verificado]**. Os oito blobs conferem com o diff e os dois `bash -n` passaram. HEAD da exportação, execução dos selos, mutantes mortos e tempo na jaula ficam **[nao verificado]**. [bin/tests/test_acorda.sh:982] [bin/tests/test_acorda.sh:1007] [x_diff.patch:1]

**Fora do diff.** O cron chama ACORDA a cada minuto. O disjuntor chama o juiz na espera e fornece o leitor de `.id`. A porta do construtor escreve o plano e `suite.sh` lê SHA e geração. Régua e bateria de host descobrem os selos pelo glob, com teto de 300 s na bateria. O rito chama a colheita e a espera, prepara o resumo e exige `--encadeia` do construtor. Chamadas externas do rito e leitores externos da trilha ficam **[nao verificado]**. [app/config/crons.py:346] [bin/disjuntor.py:1562] [bin/disjuntor.py:3929] [bin/codex_pergunta.sh:591] [bin/suite.sh:420] [bin/regua.sh:138] [bin/suite_impacto_host.sh:7] [bin/rito.py:41] [nao verificado]

A leitura foi estática e incluiu janelas acima do limite em [bin/rc_sem_colher.py:478] e [bin/tests/test_rc_sem_colher.sh:1043].

## 17/12 00:31 · sessao 666a9518d032 · ACORDA-NA-PORTA-USO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4

**BLOQUEIA**

1. **Motivo ainda pode dar verde sem rodar nenhum item.** O diretório `sha_vazio.out` do laudo anterior agora dá `SEM VEREDITO`. Mas, se o chamador usar `bash -C bin/tests/test_suite_motivo.sh`, a primeira abertura cria cada `.out` e a segunda é recusada pelo `noclobber`. O próprio selo faz as duas aberturas, ignora a segunda falha e publica `OK`. Uso de `-C` na bateria real [nao verificado]. `bin/tests/test_suite_motivo.sh:47`, `bin/tests/test_suite_motivo.sh:397`, `bin/suite_impacto_host.sh:25`
2. **O rito escrito ainda deixa os 178 mutantes de fora.** O CODEX-UPDATE pede os dois selos nomeados verdes com o 0.177.3 no `PATH`, mais chamadas reais de leitura, sonda e construtor em cópia descartável, com `host=0` e leitura provada. Após o comboio PAR+INTERVALO, pede a troca pelo pacote completo, reversão para 0.170.0 em um comando e uma fumaça. Quem segue os dois nomes pode obter dois verdes sem rodar os mutantes. O lista-fechada só chama `SO_CASOS`, e a tabela de `CODEX_SELO_MUTANTES_LOG` só sai na parte irmã. `app/docs/CORTES.md:676`, `app/docs/LEIS.md:149`, `bin/tests/test_wrapper2_lista_fechada.sh:70`, `bin/tests/test_codex_pergunta.sh:1354`, `bin/tests/test_codex_pergunta.sh:1531`, `bin/tests/test_codex_pergunta.sh:1616`

**Junção.** A lista fechada exige as duas irmãs. A bateria e a régua executam ambas pelo glob, chamando `bash` mesmo para a irmã do disjuntor. A volta chama a bateria por impacto no meio e sempre em pre-opus ou pouso. O estouro de teto reconhecido pela bateria chega como 71. `bin/tests/test_wrapper2_lista_fechada.sh:42`, `bin/tests/test_wrapper2_lista_fechada.sh:45`, `bin/suite_impacto_host.sh:8`, `bin/suite_impacto_host.sh:27`, `bin/regua.sh:138`, `bin/suite_impacto.py:213`, `bin/suite_impacto.py:302`, `bin/suite.sh:277`, `bin/volta_intermediaria.sh:75`

**FILA**

1. **Codex.** O `$T/item` já sem escrita do laudo anterior agora derruba o filho antes do caso. Ainda há duas aberturas e a segunda pode falhar sem marcar o caso vermelho. Produtor dessa mudança entre as aberturas no uso normal [nao verificado]. `bin/tests/test_codex_pergunta.sh:1579`, `bin/tests/test_codex_pergunta.sh:1583`, `bin/tests/test_codex_pergunta.sh:1595`
2. **Inventário.** Tirar `sonda` de `PAPEIS`, ou `sha_vazio` do inventário e da chamada, reduz a própria expectativa. Uma irmã trocada por `exit 0` também passa se chamada sozinha, embora o original recuse o arquivo alterado. `bin/tests/test_codex_pergunta.sh:23`, `bin/tests/test_codex_pergunta.sh:1318`, `bin/tests/test_codex_pergunta.sh:1545`, `bin/tests/test_suite_motivo.sh:29`, `bin/tests/test_suite_motivo.sh:297`
3. **Filhos.** Motivo descarta os status de `wait` e aceita o `.ver` publicado. No Codex, a afinidade pode falhar com aviso e matar o filho antes de `touch "$T/solta"` pode deixar o neto esperando. SHA e tempos na jaula [nao verificado]. `bin/tests/test_suite_motivo.sh:45`, `bin/tests/test_suite_motivo.sh:389`, `bin/tests/test_codex_pergunta.sh:29`, `bin/tests/test_codex_pergunta.sh:305`, `bin/tests/test_codex_pergunta.sh:311`, `bin/tests/test_codex_pergunta.sh:1592`
4. **Volta.** Cópia suja já dá rc 1 antes da bateria e do recorte. A porta publica `VOLTA_VERMELHA` mesmo sem veredito de teste nesse caminho. `bin/tests/test_suite_impacto.py:837`, `bin/suite_impacto.py:292`, `bin/volta_intermediaria.sh:89`

| proximo: abrir a saída uma vez por item e incluir a irmã no rito por nome | onde: bin/tests/test_suite_motivo.sh:47, app/docs/CORTES.md:676

## 17/12 00:26 · sessao bf525e9182d2 · ACORDA-NA-PORTA-USO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3

**BLOQUEIA**

1. **Motivo pode dar `OK` sem chamar o item.** Se `$TP/v/sha_vazio.out` for um diretório, o redirecionamento impede a chamada, `falhou` fica em zero e o fecho aceita o `OK`. Os `wait` também descartam o status de um filho que falhe depois de publicar o veredito. `bin/tests/test_suite_motivo.sh:42`, `bin/tests/test_suite_motivo.sh:296`, `bin/tests/test_suite_motivo.sh:388`
2. **Codex pode certificar a saída do item anterior.** Se `$T/item` ficar legível e sem permissão de escrita depois de um caso verde, o próximo caso nem entra na função. O filho ainda consegue copiar a saída velha e publicar `VERDE`. Na rodada de mutantes, um `FALHA` velho pode virar `MORTO` para o próximo mutante. `bin/tests/test_codex_pergunta.sh:1570`, `bin/tests/test_codex_pergunta.sh:1579`, `bin/tests/test_codex_pergunta.sh:1605`
3. **O rito por nome perdeu os mutantes.** O roteiro do CODEX-UPDATE chama só o original e o lista-fechada. Ambos podem sair verdes sem executar os 178 mutantes. `CODEX_SELO_MUTANTES_LOG=… bash bin/tests/test_codex_pergunta.sh` também deixou de gravar a tabela. Para obtê-la, a chamada agora passa pela irmã. `app/docs/CORTES.md:676`, `app/docs/LEIS.md:149`, `bin/tests/test_wrapper2_lista_fechada.sh:69`, `bin/tests/test_codex_pergunta.sh:1616`, `bin/tests/test_codex_pergunta_mutantes.sh:5`

**Laudo anterior.** Exportar `CODEX_SELO_PARTE=mutantes` perdeu efeito. Irmã ausente ou com `exit 0` antes do `exec` dá vermelho no original. Remover `_vivo_juiz` dá vermelho no pai, embora o item ainda possa gravar `OK`. Morte antes de publicar o `.ver` dá vermelho nos dois selos. `p_link` e `w2_abre_pendente` agora criam o alvo antes do link. `bin/tests/test_codex_pergunta.sh:20`, `bin/tests/test_suite_motivo.sh:44`, `bin/tests/test_suite_motivo.sh:396`, `bin/tests/test_codex_pergunta.sh:1610`, `bin/tests/test_codex_pergunta.sh:707`, `bin/tests/test_codex_pergunta.sh:1032`

**Chamadores.** Bateria e régua chamam os três arquivos por glob. O lista-fechada exige a irmã e segue chamando o original por `SO_CASOS`, com rc 3. A irmã limpa `SO_CASOS` e passa `--mutantes`. `SELO_MOTIVO_GUARDA_T` segue imprimindo e preservando a pasta. `bin/suite_impacto_host.sh:8`, `bin/regua.sh:138`, `bin/tests/test_wrapper2_lista_fechada.sh:42`, `bin/tests/test_wrapper2_lista_fechada.sh:69`, `bin/tests/test_codex_pergunta_mutantes.sh:5`, `bin/tests/test_suite_motivo.sh:15`

**FILA**

1. Apagar `sonda` de `PAPEIS`, ou apagar `sha_vazio` do inventário e da chamada, encolhe a própria expectativa. `bin/tests/test_codex_pergunta.sh:1318`, `bin/tests/test_codex_pergunta.sh:1545`, `bin/tests/test_suite_motivo.sh:29`, `bin/tests/test_suite_motivo.sh:296`
2. A afinidade pode falhar com aviso e a execução segue. Matar o filho de `revalida` antes de `touch "$T/solta"` pode deixar o neto esperando. `bin/tests/test_codex_pergunta.sh:29`, `bin/tests/test_codex_pergunta.sh:305`, `bin/tests/test_codex_pergunta.sh:311`, `bin/tests/test_codex_pergunta.sh:1592`, `bin/tests/test_suite_motivo.sh:39`
3. O comentário promete vermelho nas duas partes, mas trocar a chamada da irmã por `exit 0` a deixa verde quando chamada sozinha. Os 60 s das sondagens somam só os `sleep`, com `grep` e escalonamento por fora. `bin/tests/test_codex_pergunta_mutantes.sh:4`, `bin/tests/test_codex_pergunta.sh:23`, `bin/tests/test_codex_pergunta.sh:196`, `bin/tests/test_codex_pergunta.sh:308`

Inventário da cópia `[4 papéis, 171 casos, 178 mutantes]` no Codex e `[2 controles, 42 mutantes]` no motivo. Teto de 300 s preservado. SHA e tempos na jaula [nao verificado]. `bin/tests/test_codex_pergunta.sh:1305`, `bin/tests/test_codex_pergunta.sh:1318`, `bin/tests/test_codex_pergunta.sh:1354`, `bin/tests/test_suite_motivo.sh:28`, `bin/tests/test_suite_motivo.sh:400`, `bin/suite_impacto_host.sh:9`

| proximo: exigir execução antes de aceitar veredito e incluir a irmã no rito por nome | onde: bin/tests/test_suite_motivo.sh:42

## 17/12 00:24 · sessao 3dd1f303279a · CUSTO-DE-COORDENACAO-TURNOS-1012-0235 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: preservar o “nao sei” para FD ilegível sem prova de ausência do vínculo | onde: bin/disjuntor.py:582

**BLOQUEIA**

- **Anterior 1.** Um processo persistente do mesmo UID pode abrir a saída no FD 1 ou 2 depois de nascer e permanecer não dumpável, como o `_opaco` do teste. O corte descarta esse PID pela idade e pode disparar o B1, contrariando a decisão 5. O corte entra neste diff, cujo RED usa `a1c1fca06`. Ocorrência em produção [nao verificado]. `bin/tests/test_disjuntor.sh:364`, `bin/disjuntor.py:582`, `bin/disjuntor.py:602`, `bin/disjuntor.py:690`, `x_brief.md:22`, `x_diff.patch:5`, `x_red.txt:2`.

**Conferidos**

- **Anterior 3, corrigido.** O selo cita `bin/disjuntor.py`, a regex o inclui e o teste exige sua presença. `bin/tests/test_disjuntor_b3cx.sh:2`, `bin/codex_pergunta.sh:299`, `bin/tests/test_wrapper2_lista_fechada.sh:45`.
- **Anterior 4.** Sim. Com a trava presa por 300 s, o prazo de 20 s ainda reprova quem fica pendurado. O escritor normal desiste em cerca de 2 s. O FIFO também exige retorno válido em até 20 s. `bin/tests/test_disjuntor.sh:787`, `bin/tests/test_disjuntor.sh:865`, `app/core/esteira_vigia.py:850`.

**FILA**

1. **Anterior 2.** Bateria e régua cobrem ambas as partes. O pre-push roda zero. A chamada avulsa do brief cobre só a parte 1. `bin/suite_impacto_host.sh:7`, `bin/regua.sh:138`, `bin/pre-push.sh:14`, `bin/tests/test_disjuntor.sh:34`.
2. `_presa` aceita qualquer erro de `flock` como prova de trava tomada. A espera do wrapper também pode expirar sem exigir `na_trava`. `bin/tests/test_disjuntor.sh:81`, `bin/tests/test_disjuntor.sh:1910`.
3. Falha de montagem com `rc=6` ainda conta como mutante morto. A causa de cada morte no agregado [nao verificado]. `bin/tests/test_disjuntor.sh:385`, `bin/tests/test_disjuntor.sh:2191`, `x_mutantes_b1.txt:3`.

Log integral das duas partes, origem da amostra em subagente, tempos antes/depois e trailer do commit [nao verificado]. [nao verificado]

## 17/12 00:17 · sessao 9a3d23642ea4 · ACORDA-NA-PORTA-USO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3

**BLOQUEIA**

1. **A bateria pode rodar os mutantes duas vezes e pular os 4 papéis e 171 casos contra o original.** Com `CODEX_SELO_PARTE=mutantes` exportado, os dois arquivos entram no mesmo ramo e podem sair 0. Sem essa variável, apagar a irmã dá vermelho, mas manter a linha esperada depois de um `exit 0` passa na checagem de presença e deixa os mutantes sem execução. `bin/tests/test_codex_pergunta.sh:1538`, `bin/tests/test_codex_pergunta_mutantes.sh:8`, `bin/suite_impacto_host.sh:24`
2. **O selo de motivo pode registrar `OK` para um item que nunca rodou.** Se a função de um `_item` estiver ausente, a chamada retorna 127, `falhou` fica em zero e o fecho aceita o `.ver`. A morte do filho antes de gravar o arquivo dá vermelho nos dois selos. `bin/tests/test_suite_motivo.sh:42`, `bin/tests/test_suite_motivo.sh:387`, `bin/tests/test_codex_pergunta.sh:1594`, `bin/tests/test_codex_pergunta.sh:1609`
3. **`p_link` mudou de entrada.** No pai, os casos anteriores criavam a sentinela antes de `p_link`. Agora, se cair num filho que ainda não a criou, o caso testa um link pendente. A cobertura do link com alvo existente passou a depender da distribuição da fila. `bin/tests/test_codex_pergunta.sh:219`, `bin/tests/test_codex_pergunta.sh:1028`, `bin/tests/test_codex_pergunta.sh:1301`, `bin/tests/test_codex_pergunta.sh:1575`

**FILA**

1. O inventário aceita apagar um papel de `PAPEIS` ou apagar juntos um mutante de motivo e sua chamada. A expectativa encolhe junto com a execução. `bin/tests/test_codex_pergunta.sh:1314`, `bin/tests/test_codex_pergunta.sh:1541`, `bin/tests/test_suite_motivo.sh:28`, `bin/tests/test_suite_motivo.sh:388`
2. As pastas e `HOME` são separados. A afinidade segue com aviso se `taskset` falhar, e a limpeza alcança só os filhos diretos. Um filho morto antes de `touch "$T/solta"` pode deixar o processo que segura a trava esperando. Contenção em execução e disputa por porta ou variável externa [nao verificado]. `bin/tests/test_codex_pergunta.sh:25`, `bin/tests/test_codex_pergunta.sh:85`, `bin/tests/test_codex_pergunta.sh:301`, `bin/tests/test_codex_pergunta.sh:307`, `bin/tests/test_codex_pergunta.sh:1591`, `bin/tests/test_suite_motivo.sh:39`
3. O JUIZ-FECHADA inclui a irmã pelo comentário que nomeia `bin/codex_pergunta.sh`. O selo de lista fechada exige nominalmente só o original e chama seu `SO_CASOS`. A bateria e a régua descobrem ambas por glob. `bin/tests/test_codex_pergunta_mutantes.sh:2`, `bin/codex_pergunta.sh:297`, `bin/tests/test_wrapper2_lista_fechada.sh:41`, `bin/tests/test_wrapper2_lista_fechada.sh:69`, `bin/suite_impacto_host.sh:8`, `bin/regua.sh:138`

Contra `2fd1c6d02`, conferi os mesmos 4 papéis, 171 casos e 178 mutantes do Codex, e os mesmos dois controles e 42 mutantes de motivo. O `40` do pai foi corrigido pela contagem atual. O prazo da meta passou de 5 para 60 s, e as esperas por sinal passaram de 200 para 1.200 sondagens. Os sinais continuam obrigatórios e as asserções sobre o `timeout` aplicado foram preservadas. As sondagens somam 60 s só de `sleep`. Tempo verde na jaula [nao verificado]. `bin/tests/test_codex_pergunta.sh:124`, `bin/tests/test_codex_pergunta.sh:192`, `bin/tests/test_codex_pergunta.sh:304`, `bin/tests/test_codex_pergunta.sh:348`, `bin/tests/test_codex_pergunta.sh:1144`, `bin/tests/test_codex_pergunta.sh:1301`, `bin/tests/test_codex_pergunta.sh:1350`, `bin/tests/test_suite_motivo.sh:399`

| proximo: fechar a seleção das duas partes e corrigir os vereditos e a sentinela antes de medir na jaula | onde: bin/tests/test_codex_pergunta.sh:1538

## 17/12 00:15 · sessao 58670763d711 · CUSTO-DE-COORDENACAO-TURNOS-1012-0235 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 3 | proximo: corrigir o B1 e fechar a cobertura dos dois selos | onde: bin/disjuntor.py:582

**BLOQUEIA**

1. **Opacidade descartada por idade.** Um PID do mesmo UID com FD ilegível vira `False` se nasceu antes do corte. Ele pode ter aberto a saída depois de nascer. O B1 pode disparar com o processo vivo, contrariando a decisão 5. A docstring chama a idade de prova. `bin/disjuntor.py:558`, `bin/disjuntor.py:582`, `x_brief.md:22`.
2. **Uma parte sozinha pode dar verde.** Cada execução confere o inventário inteiro de nomes, mas exige veredito só da própria parte. O comando do brief roda só a parte 1. Se o irmão faltar, a parte 1 falha. Se o principal faltar, o irmão falha no `exec`. Com ambos presentes, rodar só um deixa a outra metade sem veredito. A bateria de host e a régua chamam ambos pelo glob. `x_brief.md:33`, `bin/tests/test_disjuntor.sh:34`, `bin/tests/test_disjuntor.sh:2594`, `bin/tests/test_disjuntor_b3cx.sh:4`, `bin/suite_impacto_host.sh:7`, `bin/regua.sh:138`.
3. **O selo novo fica fora do JUIZ-FECHADA.** O irmão cita `disjuntor.py`. O novo cita `test_disjuntor.sh`, que fica fora da regex pela fronteira antes de `disjuntor`. O teste da lista fechada exige o irmão pelo nome e omite o novo. `bin/codex_pergunta.sh:297`, `bin/tests/test_disjuntor.sh:39`, `bin/tests/test_disjuntor_b3cx.sh:2`, `bin/tests/test_wrapper2_lista_fechada.sh:42`.
4. **Dois tetos foram afrouxados no patch.** FIFO de 10 para 20 s e RELATO travado de 6 para 20 s. O caso com filho ganhou a exigência do PID exato. A comparação integral com `35ae89c42` ficou [nao verificado]. `bin/tests/test_disjuntor.sh:787`, `bin/tests/test_disjuntor.sh:867`, `bin/tests/test_disjuntor.sh:386`.

**FILA**

1. **Vínculo.** O B1 cruza o `backgroundTaskId` do registro com `/tasks/<id>.output` no texto e procura esse caminho nos FDs 1/2 do mesmo UID. A sonda mostra 2.874 resultados com ID e um caminho, só 523 com o campo antigo. Um bloco adicional sem caminho deixa `sem_saida` marcado mesmo se outro bloco casar. Um FD cuja saída foi removida pode continuar aberto com o sufixo ` (deleted)` e perder o vínculo. Ocorrência real desses formatos e origem da amostra em subagente [nao verificado]. `x_forma_real.txt:2`, `bin/disjuntor.py:569`, `bin/disjuntor.py:623`, `bin/disjuntor.py:662`, `bin/disjuntor.py:693`.
2. **Paralelismo.** CWD, HOME, TMPDIR e travas dos fixtures são por job. `/proc` é compartilhado e a faixa serial do B1 vale só dentro da execução. No teste da trava da resposta, esgotar a espera sem `na_trava` ainda permite soltar a trava e passar se o wrapper atrasar. Efeito na jaula [nao verificado]. `bin/tests/test_disjuntor.sh:52`, `bin/tests/test_disjuntor.sh:1910`, `bin/tests/test_disjuntor.sh:2114`.
3. **Mutantes.** Campo antigo, lista ignorada e ID sem caminho têm asserções específicas. A morte pela regra fica [nao verificado]: o recorte só dá o agregado, a montagem pode devolver `6` e contar como morte, e o mutante de citação também muda o corte de idade para `ini`. `x_mutantes_b1.txt:3`, `bin/tests/test_disjuntor.sh:401`, `bin/tests/test_disjuntor.sh:2190`, `bin/tests/test_disjuntor.sh:2276`.

## 17/12 00:12 · sessao 9f707fe6fa8d · ACORDA-NA-PORTA-USO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a cláusula de retorno ao chat e seguir com as entregas | onde: CLAUDE.md:222

1. **Entrega e espera.** A RAIAS item 3 manda o agente entregar o que construiu, com o comando e o caminho do log da suite ou do selo, e encerrar. A medida roda destacada. A sessão principal usa a `ESPERA_UNICA`, que consulta `bin/rc_sem_colher.py`, e ao acordar colhe os resultados e despacha as vagas livres. Espera em subagente ou por um resultado isolado é vedada. `CLAUDE.md:241–265` · `.claude/skills/raias-e-pouso/SKILL.md:59–62`

2. **Divergência escrita.** A ordem genérica «divergência volta ao chat» contraria a PARADA 3. Se a lei escrita resolve a divergência, a sessão corrige e registra sem voltar ao chat. Pergunta de lei sobe quando há lacuna demonstrada. Os atos que exigem `!` e as liberações de B3 seguem suas portas próprias. A entrega imediata com medida destacada está de acordo com a RAIAS item 3. `x_aval.txt:1` (anexo transcrito) · `CLAUDE.md:189–203,218–226,243–251` · `.claude/skills/paradas-e-avais/SKILL.md:21–29`

3. **Proibido e pronto.** O aval proíbe perder o que foi construído ou mudar escopo, teto ou selo. A entrega é o commit na cópia ou o diff ainda sem commit. O pronto desse despacho é nenhum agente esperando suite e cada `PROXIMO.md` apontando para o `.rc` da sua medida. Para a espera reconhecer esse ponteiro, `- travada por:` deve citar o caminho do arquivo `.rc`. O juiz verifica a existência desse arquivo. A entrega é viável pelo texto. Se «entregam agora» for usado para interromper um agente que ainda espera um job próprio, a skill exige job destacado **e** uma obra da fila 1 precisando da vaga. `x_aval.txt:1` · `bin/rc_sem_colher.py:613–618,637–652` · `.claude/skills/paradas-e-avais/SKILL.md:52–57`

4. **Antes do pouso.** [nao verificado]
   - **ACORDA-NA-PORTA-USO s1.** Cumprir o contrato v2 no SHA limpo, com RED, mutantes, volta intermediária verde e triagem do verificador. O contrato mantém F2 congelada e deixa despacho de opus e pouso com a sessão. `app/docs/BACKLOG.md:2539` · `app/docs/PROMPTS.md:3883` · `CLAUDE.md:146–149`
   - **CUSTO-DE-COORDENACAO-TURNOS, item 2.** Respeitar o pouso prévio da `AVAL-CONFERIDO-NO-CENSO` e provar o caso o7, em que o B1 deve preservar o agente com filho vivo, mantendo a regra de parada nos demais casos. `app/docs/BACKLOG.md:2947` · `app/docs/PROMPTS.md:3641–3642`
   - **Para as duas.** Diff em `bin/` aciona a bateria de host na volta. No pouso, a bateria completa roda uma vez na candidata, com 300 s por selo e 420 s apenas para `test_censo_antes_da_vaga.sh` no código da cópia. Exigir inteira verde da árvore que vai pousar e `APROVA-DIFF` do opus final para o merge em `bin/`, com B3 resolvido quando aplicável. Instrumento pousa em ato próprio, depois do produto, com merge e deploy no mesmo ato. O fechamento da obra de instrumento exige o primeiro efeito real registrado. `CLAUDE.md:146–149,171–174` · `app/docs/CORTES.md:678` · `bin/suite_impacto_host.sh:5–20` · `.claude/skills/codex-e-agentes/SKILL.md:28–35` · `.claude/skills/paradas-e-avais/SKILL.md:21–29` · `app/docs/LEIS.md:133,135` · `.claude/skills/raias-e-pouso/SKILL.md:41–49,67–72`

Os ~46 min, os ~353 mil tokens, o estado dos agentes, os commits ou diffs entregues, os processos, os `.rc` e os vereditos das medidas ficam [nao verificado]. O vermelho decorre da cláusula de retorno ao chat. `CLAUDE.md:221–226` [nao verificado]

## 17/12 00:04 · sessao b02158f8322c · COBPARC-FUROS-LEITOR-PARCIAL · verificador · origem=Code

RESUMO: bloqueia 1 | fila 6 | proximo: cobrir CADASTRO com todas as lâmpadas acesas no RED | onde: app/folha/causas.py:157

**BLOQUEIA**

- **O mensal esconde CADASTRO.** Reproduzi em memória uma parcial aprovada sem período, com quatro batidas casadas e 480 minutos realizados. O juiz do dia acusa `PARCIAL_SEM_PERIODO`. O mensal grava `P=1/F=0/O=0/C=1/CA=0`, escolhe `sem_furo` e a lista esconde a evidência. A linha (vii) da c8 permite essa saída literal. A decisão 5 da c14 exige que a causa seja sustentada pelo fato lavrado. A mesma guarda aceita uma saída ainda pendente com realizado positivo. `app/ponto/supra_juiz.py:433` · `app/folha/causas.py:153` · `app/templates/ponto/_fech_linha.html:29` · `x_brief_c8.md:24` · `x_brief_c14.md:29`

**Conferência**

- O produtor só omite o insumo em `fora_vinculo` e `sem_celula`. O primeiro é filtrado e o segundo entra em A. Reproduzi em memória as duas pontas sem par com um dia `sem_celula` na mesma janela. Ambas contam em F e aparecem na evidência. Um `KeyError` hipotético grava `causa_espelho=None` e o fechamento segue. `app/escala/services/leitor_celula.py:517` · `app/escala/services/leitor_celula.py:559` · `app/folha/causas.py:123` · `app/ponto/services/fechamento.py:1323`
- Sem parcial elegível, o JSON segue a base. Lista e lote usam causa e evidência. O Retrato usa a causa para tipar linhas já retidas e ainda mapeia `dias_trocados` do legado. Os dois contadores do JSON entram no hash. Minutos, valores, retenção e TXT seguem entradas próprias. `x_diff_obra.txt:45` · `app/folha/causas.py:55` · `app/ponto/services/fechamento_lista.py:126` · `app/templates/ponto/_fech_lote.html:8` · `app/folha/retrato_folha.py:279` · `app/folha/retrato_folha.py:1173` · `app/ponto/portas/regen_exportada.py:56` · `app/ponto/services/fechamento.py:1306` · `app/folha/export.py:838` · `app/folha/export.py:1093`
- O anexo registra 218 verdes. Os cinco mutantes caem pelo motivo anunciado. O de P cai pela folga `0/210`, e o intermitente `360/360` passa por ele. O restante de (ix) segue sem mutante direto. As mudanças de expectativa antigas acompanham o corte de (iii) e (viii). `x_red.txt:1` · `x_red.txt:22` · `app/folha/tests/test_causas.py:835` · `app/folha/tests/test_causas.py:886` · `app/folha/causas.py:161` · `x_diff_c14.txt:109`

**FILA 6** — Mantidos os itens da c13, com o ramo impossível de P vazio removido. O juiz de origem ainda responde “sem trabalho” ao intermitente com `trabalha=False` e a projeção de `pendente` ficou sem leitor funcional localizado. `x_laudo_c13.md:17` · `app/folha/causas.py:48` · `app/chamados/juizes.py:520` · `app/escala/services/leitor_celula.py:203`

Reexecução ORM, identidade Git e ocorrência em produção [nao verificado].

## 16/12 23:54 · sessao 2c6d6a2a466d · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 7 | fila 4 | proximo: corrigir a publicação V6 e a devolução do recibo, depois reconferir os sete bloqueios | onde: bin/colher_rc.py:168

Os seis arquivos conferidos na cópia batem com os blobs do diff fornecido. O HEAD da exportação e a execução em produção ficam [nao verificado]. O recorte registra `cand=0 base=1 vivos=0`. Os cinco mutantes saem com `rc=1` em `test_colher_rc` e `rc=0` em `test_rito`. O shell integral e os selos do Opus ficam [nao verificado]. [x_diff_inteiro.patch:1] [x_red.txt:1] [x_red.txt:15] [x_relatorio.md:7]

## BLOQUEIO

1. **O GO ainda abre a porta por caminho.** No caso anterior, cabeça e elo passam pelo filtro e o GO recebe o texto do `lanca.sh` já julgado. A confirmação continua sem fixar a identidade da porta chamada. Se a porta mudar entre a confirmação e a abertura pelo shell, roda a versão que estiver no caminho. Na variante da intermediária, a cópia e a saída continuam sem vínculo com a obra, e a intermediária já escreve e trabalha antes da guarda de SHA e geração da pista. [bin/acorda.py:93] [bin/acorda.py:150] [bin/acorda.py:178] [bin/acorda.py:303] [bin/acorda.py:359] [bin/rc_sem_colher.py:670] [bin/volta_intermediaria.sh:18] [bin/suite.sh:417] [nao verificado]

2. **O mesmo par ainda pode receber dois GOs.** Com trilha íntegra, os dois cron serializam, a reserva inconclusiva continua bloqueada depois de 180 s e a recusa explícita do titular permite gravar `SEM_GO`. Se o truncamento remover a tentativa em linhas inteiras, a conferência do último `\n` passa e o par volta a ficar livre. Mesmo com trilha íntegra, um `FIM` sem saída seguido de regravação do gatilho, ainda dentro da janela do mesmo plano, perde o vínculo em `_lancamento` e faz `_reservado` pular a tentativa concluída. [bin/acorda.py:186] [bin/acorda.py:296] [bin/acorda.py:333] [bin/acorda.py:361] [bin/rc_sem_colher.py:478] [bin/rc_sem_colher.py:535]

3. **O `FIM` ainda captura o arquivo que encontrou.** No caso anterior, uma troca antes da captura pode entrar como recibo daquele PID. Depois da captura, uma troca com os mesmos bytes e mtime conserva a identidade que vai para a trilha. Na triagem, a regra também alcança o laudo e o `.id`, e o `cat` reabre o laudo por caminho após o julgamento. O PID do `.id` é o do wrapper e o da trilha é o do executor. O vínculo entre ambos fica [nao verificado]. [bin/acorda.py:116] [bin/acorda.py:272] [bin/rc_sem_colher.py:284] [bin/rc_sem_colher.py:312] [bin/rc_sem_colher.py:492] [bin/rc_sem_colher.py:520] [bin/codex_pergunta.sh:1180]

4. **A espera pelo `FIM` corrige a foto comum e ainda tem uma corrida.** Com `LANCADO` correspondente e zero fixo de 10 s, a foto agora segura a saída até 179 s, sem liberar o elo, e deixa de segurá-la aos 180 s. Um `rc=1` no arquivo ou um `FIM ?` associado ao PID encerra essa supressão. A variante que ainda acorda cedo é o executor publicar `r.rc` após o GO e antes de a passagem gravar `LANCADO`. O leitor da espera dispensa `lanca.lock` e `_aguarda_fim` exige PID já registrado, apesar do comentário sobre a reserva. A morte da passagem antes de destacar o leitor também continua podendo deixar o término sem `FIM`. [bin/tests/test_colher_rc.sh:642] [bin/acorda.py:364] [bin/codex_admissao.py:295] [bin/rc_sem_colher.py:486] [bin/rc_sem_colher.py:655] [bin/rc_sem_colher.py:1177]

   **O que ainda pode ficar calado.** Um `FIM` de PID errado é ignorado, então um zero fica até 180 s como se o fim ainda estivesse pendente. Um zero escrito por outro produtor no caminho de uma etapa lançada também pode ser segurado nessa janela, pois a espera confere a identidade do **gatilho**, e da **saída** só usa zero, caminho e mtime. Para uma saída de passo sem `LANCADO` correspondente, `_aguarda_fim` não a segura. O retorno à lista continua sujeito à foto geral, que escolhe um recibo por obra e pode suprimir a linha por marca V6 ou escrita mais nova. O teto de 180 s limita a supressão pelo `FIM` para um mtime fixo. [bin/rc_sem_colher.py:379] [bin/rc_sem_colher.py:478] [bin/rc_sem_colher.py:655] [bin/rc_sem_colher.py:675] [bin/rc_sem_colher.py:276] [bin/rc_sem_colher.py:759]

5. **O histórico legado ainda muda o rearme e a colheita.** Um `RESERVADO` ou `LANCADO` antigo sem os campos novos pode vetar indefinidamente o par ou outro par que compartilhe um lado. Com plano armado, esse `LANCADO` não dá a prova nova de consumo. Sem plano reconhecido, vale o atalho por caminho e segundo, que pode calar um zero substituído no mesmo segundo. Esse atalho continua alcançando uma saída que já figurou como gatilho antigo, mesmo no cenário em que remover o plano desliga `_aguarda_fim`. Na cabeça mecânica, publicar plano fresco sobre zero velho continua suficiente para torná-lo elegível. [bin/rc_sem_colher.py:350] [bin/rc_sem_colher.py:478] [bin/rc_sem_colher.py:535] [bin/rc_sem_colher.py:563] [bin/rc_sem_colher.py:630] [bin/tests/test_colher_rc.sh:254] [bin/tests/test_colher_rc.sh:662]

6. **A porta passou a enxergar o aceite da chamada. Ainda pode publicar pela metade.** Eis o texto usado em cada ramo. [bin/colher_rc.py:104] [bin/colher_rc.py:120] [bin/colher_rc.py:132] [nao verificado]

   | Ramo | Texto julgado e efeito |
   |---|---|
   | Plano novo, chave inédita | Julga o RELATO com a linha fornecida já inserida em memória. O caso anterior da cabeça passa. Em caso de sucesso, a porta publica o plano e depois esse RELATO. [bin/colher_rc.py:104] [bin/colher_rc.py:114] [bin/colher_rc.py:168] [bin/tests/test_colher_rc.sh:611] |
   | Candidato idêntico ao instalado, chave inédita | Também julga o RELATO com a linha inserida. Conserva mtime e identidade do plano instalado e grava só o RELATO. O elo logo após o RED com `FIM` provado passa. [bin/colher_rc.py:114] [bin/colher_rc.py:168] [bin/tests/test_colher_rc.sh:575] [bin/tests/test_colher_rc.sh:615] |
   | Chave já colhida | Julga com o RELATO gravado. O `RED-CERTO` enviado só no argumento não completa a marca legada. Se ainda precisa armar o verificador, recusa com `aceite RED-CERTO sem prova`. Se o plano idêntico já tem `LANCADO` correspondente, a porta pode retornar sucesso por consumo, mesmo sem aceite gravado hoje. Nesse caso, ela reconhece o lançamento, e o sufixo do argumento continua descartado. [bin/colher_rc.py:104] [bin/colher_rc.py:121] [bin/rc_sem_colher.py:606] [bin/rc_sem_colher.py:829] [bin/tests/test_colher_rc.sh:619] |
   | Comparação com o plano anterior ao candidato | Julga o plano anterior com o RELATO gravado, inclusive quando julgou o candidato com a linha em memória. Preserva o anterior já colhido e válido ou recusa a troca se ele ainda tem passo utilizável. [bin/colher_rc.py:128] |

   No fluxo normal, nenhum ramo arma um verificador novo usando somente um aceite descartado. O caso de meia gravação é concreto: o plano novo já passou pelo `rename`, o produtor troca o `r.rc` antes da segunda confirmação, a porta sai com `rc=1` e o plano fica publicado sem a marca. Uma falha ao publicar o RELATO depois do primeiro `rename` tem a mesma janela, sem reversão. Também permanecem o reaproveitamento de aceite para outro recibo do mesmo caminho, minuto e SHA e a aprovação com um único token de teste `ok`, sem conferir o conjunto exigido. Na cabeça, o juiz usa o próprio gatilho como RED, sem provar que veio da etapa RED. [bin/colher_rc.py:74] [bin/colher_rc.py:168] [bin/colher_rc.py:190] [bin/rc_sem_colher.py:395] [bin/rc_sem_colher.py:606] [app/docs/PROMPTS.md:3225] [nao verificado]

7. **O laço ainda pode perder a devolução pelo relógio.** No caso anterior, a consulta de entrada segura o gatilho de um plano fresco. Se o `ctime` do recibo já era anterior à marca recuada e nenhum outro `.rc` muda, o `find` impede nova consulta. Aos 180 s o juiz devolveria o gatilho, mas a espera pode sair só aos 300 s, com sucesso por timeout e sem imprimir a devolução. Uma mudança apenas em `disparos.tsv` também não dispara consulta. Para uma saída recém-criada o `ctime` geralmente permite a reconsulta, mas o selo fornecido simula `timeout` com saída 124 imediata e mede só a entrada. [bin/rc_sem_colher.py:646] [bin/disjuntor.py:3918] [bin/disjuntor.py:3929] [bin/tests/test_colher_rc.sh:395]

## Leitores e mudanças de resposta

| Leitor | Efeito na candidata |
|---|---|
| Cron da ACORDA | O cron de minuto chama `--uma-vez`. A passagem lê `pendentes`, usa `vai_consumir` e reconfirma antes de GO. `_aguarda_fim` só atua na foto da colheita. Para o pré-verificador, o cron julga o RELATO gravado. [app/config/crons.py:346] [bin/acorda.py:333] [bin/acorda.py:359] [bin/rc_sem_colher.py:437] [bin/rc_sem_colher.py:675] |
| Disjuntor | `ESPERA_UNICA` recebe as listas novas e conserva o filtro de reconsulta por `ctime`. Na triagem, o juiz chama `_le_id` do disjuntor. `paradas()` pode agora imprimir o motivo de devolução em vez do caminho simples, quando a obra tem trava e nenhum job ou lease vivo. [bin/disjuntor.py:1562] [bin/disjuntor.py:3929] [bin/rc_sem_colher.py:497] [bin/rc_sem_colher.py:908] |
| `hook_stop_fila1` | Fornece `_estacionadas` à elegibilidade de GO e à lista de ociosas. O cron passa como universo a própria obra, usando o texto da sua foto. A resposta direta do Stop usa o juiz existente. A espera pela saída já lançada não consulta o estacionamento novamente. [bin/hook_stop_fila1.py:1732] [bin/rc_sem_colher.py:567] [bin/rc_sem_colher.py:655] [bin/rc_sem_colher.py:1086] |
| Rito | `colheita` recebe o novo julgamento da porta, `espera` executa `ESPERA_UNICA` e `estado` prepara o resumo do juiz e o comando `vercodex`. `abertura` agora exige `--encadeia` do construtor e o recusa nos demais papéis. O uso do flag na chamada direta da sessão real fica [nao verificado]. [bin/rito.py:41] [bin/rito.py:50] [bin/rito.py:88] [bin/rito.py:96] [bin/tests/test_rito.sh:191] |
| `ESTADO.md` | No gerador conferido, as seções de vagas e disjuntores leem as trilhas próprias. O resumo preparado por `rito estado` pode mudar pelos mesmos filtros da espera. O leitor `vercodex` do host e outros consumidores externos ficam [nao verificado]. [bin/gerar_estado.py:262] [bin/gerar_estado.py:276] [bin/rito.py:88] |

## FILA

1. **Opus — `test_acorda.sh`.** A lista anterior continua valendo, com a espera do `FIM` acrescentada aos controles de retorno. Prepare RELATO e lançadores canônicos. Conte GOs pelo efeito da fixture e confira as sete colunas, incluindo `FIM`, depois que o leitor destacado terminar. [bin/tests/test_acorda.sh:49] [bin/tests/test_acorda.sh:78] [bin/tests/test_acorda.sh:112] [bin/acorda.py:320]

   | Casos | Alteração para o selo |
   |---|---|
   | **1–3** | **1** um GO canônico. **2** zero GO com gatilho errado e um com o correto. **3** zero GO com vermelho e um após o zero. [bin/tests/test_acorda.sh:179] [bin/tests/test_acorda.sh:189] [bin/tests/test_acorda.sh:203] |
   | **4–6** | **4** dois cron do mesmo par dão um GO. Após `FIM`, teste par distinto com alvo livre. **5** preserve a queda antes do GO e confira separadamente o reinício, o vencimento sem prova e o `SEM_GO` comprovado. **6** cobre o órfão sem lançador e um GO depois do rearme. [bin/tests/test_acorda.sh:217] [bin/tests/test_acorda.sh:251] [bin/tests/test_acorda.sh:321] | [nao verificado]
   | **7, 8, 18, 19** | Mova a instrumentação do lançador para a fixture da rota. **7** sem ID, rc 71 e zero fallback. **8** pausa após GO, geração antiga recusada e nova aceita. **18** SHA do plano, executor e pedido iguais. **19** divergência com rc 71, zero pedido e zero fallback. [bin/tests/test_acorda.sh:409] [bin/tests/test_acorda.sh:480] [bin/tests/test_acorda.sh:495] [bin/tests/test_acorda.sh:683] [bin/tests/test_acorda.sh:699] |
   | **9–17** | **9–15**, na ordem: estado, dono, campo duplicado, pausa, saída preexistente, pasta repetida e symlink. Em cada um, zero reserva e GO antes da correção e um GO depois. **16–17** acrescentem o positivo em que só o SHA é corrigido. [bin/tests/test_acorda.sh:519] [bin/tests/test_acorda.sh:536] [bin/tests/test_acorda.sh:553] [bin/tests/test_acorda.sh:573] [bin/tests/test_acorda.sh:594] [bin/tests/test_acorda.sh:611] [bin/tests/test_acorda.sh:644] [bin/tests/test_acorda.sh:661] [bin/tests/test_acorda.sh:671] |
   | **20–24** | **20 e 23** produzam os recibos nos executores e aguardem os `FIM`. Preservem três pares e plano intacto. No **20**, grave o aceite do RED antes do pré-verificador. **21** faça mão única com aceite e diff válidos lançar a leitura. Para vermelho e tipos vedados, confira a devolução depois do `FIM`. **22** deixe faltar só a prova do lançamento manual e confira zero GO e nenhuma supressão pela espera de `FIM`. **24** produza 71 ou zero no executor e mantenha as contagens de GO para RED, mutantes, Opus e pouso. [bin/tests/test_acorda.sh:725] [bin/tests/test_acorda.sh:752] [bin/tests/test_acorda.sh:787] [bin/tests/test_acorda.sh:799] [bin/tests/test_acorda.sh:815] [bin/tests/test_acorda.sh:840] | [nao verificado]

2. **Opus — `test_rc_sem_colher.sh`.** Em **1042**, faça `_plano_armado` instalar uma porta mecânica elegível. Em **1059**, confirme que o laço consultou o juiz depois da chegada do zero e esperou até o teto. Em **1079**, preserve a entrada silenciosa e duas consultas, com a segunda depois do vencimento, e adicione a variante de `ctime` anterior ao recuo. Atualize os mutantes de zero, seleção de pendência e teto para que atinjam o código atual. Os controles históricos de `LANCADO`, vermelho e segundo anterior continuam exercitando o ramo legado. Para o caso novo de saída, use `LANCADO` com publicação e geração correspondentes e confira a lista inteira antes de `FIM`, com `FIM ?` e aos 179/180 s. [bin/tests/test_rc_sem_colher.sh:945] [bin/tests/test_rc_sem_colher.sh:1042] [bin/tests/test_rc_sem_colher.sh:1059] [bin/tests/test_rc_sem_colher.sh:1079] [bin/tests/test_rc_sem_colher.sh:1415] [bin/tests/test_rc_sem_colher.sh:1436] [bin/tests/test_colher_rc.sh:642]

3. **Provar os efeitos com o titular e o laço reais da fixture.** A chamada direta do selo do rito é montada pelo próprio teste. O selo de mão única substitui admissão, GO e leitor. A concorrência conta eventos. Acrescente o contador no executor e cubra sinal e as duas bordas entre GO, `LANCADO` e `FIM`. No selo da porta, provoque o conflito depois do primeiro `rename` e confira os dois arquivos e o retorno. [bin/tests/test_rito.sh:163] [bin/tests/test_rito.sh:191] [bin/tests/test_colher_rc.sh:449] [bin/tests/test_colher_rc.sh:561] [bin/tests/test_colher_rc.sh:568] [bin/colher_rc.py:168] [nao verificado]

4. **Fechar o aceite operacional.** O dado traz a régua anterior de 276 turnos e 1,208 ponto de `%COTA` em 99 min. `LANCADO > 0` real no `vercode` em mão única, com hora, SHA e PID, ausência de pouso ou `!` disparado e medida posterior comparável ficam [nao verificado]. [x_1_conferencia_verde.md:53] [x_2_texto_corrigido.md:12] [x_red.txt:15] [nao verificado]

_3490 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
