# CODEX-ESTADO

> Ultima resposta processada: **05/12/2026 18:32** · publicado em **05/12/2026 18:31** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 05/12 18:32 · sessao f77ba1482aa3 · CUSTO-DE-COORDENACAO-B3-POR-EFEITO · leitura · origem=Code

RESUMO: achado | proximo: encerrar a medição | onde: bin/disjuntor.py:1278  
leis lidas: TRES-NUM-0512-1830 item 1 (`app/docs/PROMPTS.md:3545`), REPROVA-E-DESENHO (`bin/disjuntor.py:147`), B3-SOLTA-E-CLEAR (`bin/disjuntor.py:681`) e B3-POR-EFEITO (`bin/disjuntor.py:1739`).

### 1. Qual decisão recusou e o que solta

- A mensagem “reprovada pelo verificador final” é o `rc=3` de `merge_obra` quando `estado_b3` devolve `PARADA`. `_aprovacao_que_solta` aparece em comentários. O caminho executado é `decide_b3` → `_candidata_solta` → `_prova_solta`. Uma divergência entre a árvore já liberada e a do commit emite `DISJUNTOR B3-ARVORE`. (`pouso_c24/pouso.log:1–4`, 18:00:18; `bin/disjuntor.py:1646–1674`, `bin/disjuntor.py:2173–2193`, `bin/disjuntor.py:2353–2359`)
- Para `ACHADO`, cada reprovação ativa precisa trazer `CLASSE-REPROVACAO: ACHADO arvore=<tree inteiro>`. Um verificador final Opus da mesma obra, independente e sem reprovação própria, precisa abrir e aprovar depois da última reprovação. O `SubagentHandback` deve começar com `APROVADO` e conter `ERRO-BOBO <obra>: <motivo> arvore=<tree inteiro>`, com uma única obra no cabeçalho, motivo com letra ou dígito e um único hash de 40 ou 64 hexadecimais minúsculos. A prova exige árvores vinculadas à obra e veta a aprovação se ela for igual a uma árvore reprovada fora de `app/docs/`. (`bin/disjuntor.py:675–745`, `bin/disjuntor.py:1259–1289`, `bin/disjuntor.py:1322–1334`, `bin/disjuntor.py:1744–1789`)
- O B3 procura `ERRO-BOBO` no transcript do subagente. O hook do commit julga sem transcript e depende da soltura gravada pela sessão. No topo do `RELATO`, o código aceita `DESENHO <obra>: lei=<lei> pergunta=<texto> <arquivo>:<linha>` ou, para a soltura automática de `DESENHO`, a pergunta `RESPONDIDA por <aval>` válido, sem pergunta aberta da obra e com a aprovação posterior no handback. A leitura de `logs/<OBRA>/final/` é para `APROVA-DIFF <OBRA> guardado=<sha256>` quando o merge toca `bin/` ou `migrations/`. Qualquer recibo com digest correspondente serve. O mtime dos laudos não decide essa leitura. (`bin/disjuntor.py:456–460`, `bin/disjuntor.py:804–831`, `bin/disjuntor.py:964–981`, `bin/disjuntor.py:1139–1157`, `bin/disjuntor.py:1651–1687`, `bin/disjuntor.py:1758–1771`, `bin/disjuntor.py:2286–2332`, `bin/disjuntor.py:3364–3367`)

### 2. O que os horários mostram

- **17:58.** O log arquivado tem mtime **17:58:27.492** e o `r.rc`, **17:58:27.515**. A versão anexada de `laudo_c24c.md` tem mtime **18:00:18.861**. Pela ordem dos atos registrada, essa versão veio depois da primeira tentativa. A existência de uma versão anterior do arquivo e o horário do `SubagentHandback` são [nao verificado]. (`anexo.txt:7`, `anexo.txt:75–78`, `bin/disjuntor.py:688–691`, `bin/disjuntor.py:729–745`)
- **18:00.** Pela sequência registrada, **sim**, o `c24c` já estava gravado antes do commit. O mtime do laudo é **18:00:18.861**, o primeiro backup é **18:00:19.004** e `fora.txt` é de **18:00:19.209**. O script faz os backups e gera `fora.txt` antes de chamar `git commit`. O próprio laudo diz `~18:01`, mas esse texto é aproximado. O instante em que a sessão leu o handback e o estado que ela gravou são [nao verificado]. (`anexo.txt:7`, `anexo.txt:13–18`, `pouso_c24/lanca.sh:8–13`, `final/laudo_c24c.md:2`, `bin/disjuntor.py:1651–1659`, `bin/disjuntor.py:1720–1727`)
- **Por que o `c24c` não basta.** A linha anexada tem o formato aceito. O `c24`, com mtime **17:54:00.213**, é anterior e reprova exatamente o mesmo `arvore=5ca94a8118de3f4a80d90d82f27b94697183e4da` que o `c24c` aprova. Se o handback do `c24` entrou no histórico, essa igualdade basta para vetar a soltura, mesmo com aprovação posterior. A mensagem das **18:00** confirma `PARADA`. O predicado específico que falhou na sessão, o conteúdo do `c24b` e qualquer reprovação posterior ao `c24c` são [nao verificado]. (`anexo.txt:6–8`, `final/laudo_c24.md:6–8`, `final/laudo_c24c.md:10–13`, `pouso_c24/pouso.log:3–4`, `bin/disjuntor.py:697–705`, `bin/disjuntor.py:1259–1289`, `bin/disjuntor.py:1753–1759`, `bin/disjuntor.py:2173–2176`)

### 3. O efeito de um pouso de outra obra [nao verificado]

- **A regra é sobre a árvore resultante.** Para uma soltura automática com `arvore_solta`, `_difere_da_solta` compara a árvore aprovada com o `git write-tree` do índice do merge. Qualquer diferença que permaneça fora de `app/docs/` barra o uso daquela aprovação, inclusive em arquivo de outra obra. Se o resultado continuar igual fora de `app/docs/`, a aprovação pode sobreviver. Às **18:00**, o anexo mostra `fora.txt` vazio e o `c24c` relata diferenças apenas em três arquivos de `app/docs/`. A mensagem registrada foi a de `PARADA`. (`bin/commit_msg.sh:20`, `bin/commit_msg.sh:36–41`, `bin/disjuntor.py:1203–1215`, `bin/disjuntor.py:2183–2193`, `anexo.txt:13`, `final/laudo_c24c.md:3`, `pouso_c24/pouso.log:3`)
- **`APROVA-DIFF` pode sobreviver a uma mudança de código alheia.** Ele mede o diff de `HEAD` até a árvore do merge. Uma alteração já incorporada aos dois lados preserva o recibo se o digest do diff ficar igual. O B3 também tem liberações sem amarra de árvore pelo `DESENHO` do Ronald e pelo rearme. (`bin/disjuntor.py:2243–2255`, `bin/disjuntor.py:2327–2332`, `bin/disjuntor.py:1682–1687`, `bin/disjuntor.py:1947–1954`)

## 05/12 18:23 · sessao e79a86a7d591 · UI-RESCISAO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: anexar o diff da merge-base e o fim do stderr do Node no feriado | onde: bin/codex_pergunta.sh:864  
leis lidas: LEI-AKITA 6 (`CLAUDE.md:24`), ler antes de afirmar (`CLAUDE.md:147-148`), verificação de escopo (`.claude/skills/cura-e-selos/SKILL.md:38-47`), certificação pela inteira (`.claude/skills/suite-e-pistas/SKILL.md:45`).

O diff exato fica **[nao verificado]** para os dois testes. A cópia contém o snapshot de `git archive`, sem o histórico necessário para resolver a merge-base. Os dois smokes passam por `base.html`, que resolve links no mesmo módulo de URLs que registra a Rescisão. Essa dependência compartilhada é visível na cópia. (`bin/codex_pergunta.sh:860-865`, `app/templates/ponto/ausencias.html:1`, `app/templates/colaboradores/detalhe.html:1`, `app/templates/base.html:153`, `app/templates/base.html:255`, `app/folha/urls.py:7-14`.)

### 1. `test_salvar_atestado_como_falta_retira_linha_do_filtro_abona`

- **(a) Diff.** O smoke usa a lista de ausências, o painel e o POST de edição. Além da dependência de URLs compartilhada acima, alterações do diff nesse fluxo ficam **[nao verificado]**. (`app/core/tests/test_smoke_clique_ausencia_efeito.py:115-159`.)
- **(b) Intermitência do instrumento.** O Django já havia confirmado o POST `204` e gravado `falta/aprovada`. O Node retornou `0` com JSON contendo `Invalid InterceptionId.` durante a espera pelo GET. O teste parou antes de conferir o filtro. Esse erro chega pelo tratamento de rejeição do CDP e tem mensagem distinta da saída por timeout. O mesmo teste já apresentou a mesma assinatura em outras obras. A requisição que perdeu o ID fica **[nao verificado]**. (`falhas.txt:8087-8099`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:138-143`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:161-192`, `app/core/tests/smoke_feriado_chromium.js:49-64`, `app/core/tests/smoke_feriado_chromium.js:113-119`, `app/docs/RELATO.md:19879`.)
- **(c) INSTRUMENTO.** A asserção que caiu verifica o erro reportado pelo driver. (`app/core/tests/test_smoke_clique_ausencia_efeito.py:168`, `falhas.txt:8099`.)

### 2. `test_MORDE_gatilho_ausente` — `base.html`, feriado, 1366

- **(a) Diff.** Há sobreposição indireta documentada. O smoke abre o calendário real, que chama `folha_manda` no modo padrão. O histórico da obra registra a alteração nessa função para ativar a lavratura parcial por opção da Rescisão. Os trechos do diff exato ficam **[nao verificado]**. (`app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:633-639`, `app/colaboradores/views.py:2015-2020`, `app/colaboradores/services/calendario.py:698-722`, `app/relatorios/cartao_pela_celula.py:292`, `app/docs/RELATO.md:838-841`.)
- **(b) Defeito do driver preexistente na `main`, conforme a triagem registrada.** O cenário fornece respostas HTMX e deixa `urlRecarga` vazio. Nesse modo, a promessa de `Fetch` fica sem `.catch()` e `encerrando` permanece falso no fechamento. O RELATO registra a cura na OS6 c15 e uma ocorrência anterior do mesmo teste que passou ao ser repetido no mesmo SHA. Nesta c1w, o anexo prova `rc=1` do Node antes de o Python ler o JSON ou conferir o mutante. Emissão de JSON, timeout interno e exceção que causou esse `rc=1` ficam **[nao verificado]**. (`app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:561-586`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:730-769`, `app/core/tests/smoke_feriado_chromium.js:58-65`, `app/core/tests/smoke_feriado_chromium.js:108-134`, `app/docs/RELATO.md:894-895`, `app/docs/RELATO.md:1124-1132`, `falhas.txt:8140-8173`.)
- **(c) INSTRUMENTO.** O FAIL observado é no código de saída do subprocesso. O resultado esperado, `Gatilho ausente no calendário`, ainda não tinha sido conferido. (`app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:574`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:606-607`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:764-767`.)

## 05/12 18:23 · sessao e3b41badaf41 · - · - · origem=Ronald (tmux)

- **Diff dos dois smokes [nao verificado].** A cópia é um `git archive` de um único commit e o comando Git retornou que o diretório não é um repositório. O escopo documentado da UI-RESCISAO está na gaveta da folha, no PDF e no saldo. O escopo não substitui a comparação de árvores, pois ambos os smokes usam `base.html`. `bin/codex_pergunta.sh:860-865`, `app/docs/PROMPTS.md:3523-3524`, `app/docs/PROMPTS.md:3527`, `app/templates/ponto/ausencias.html:1`, `app/templates/colaboradores/detalhe.html:1`.
- **Ausência — INSTRUMENTO.** O Node retornou zero e o Python leu o JSON com `Invalid InterceptionId.` ao aguardar o GET. O POST de teste, seu 204 e a gravação de `falta` já haviam sido verificados pelo cliente Django. A confirmação da retirada da linha vem depois e ficou [nao verificado]. Há precedente da assinatura e da etapa em outras árvores, incluindo diff restrito à documentação. `falhas.txt:8087-8099`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:136-168`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:184-192`, `app/docs/RELATO.md:1289`, `app/docs/RELATO.md:19879`.
- **Feriado — INSTRUMENTO no fail observado, com defeito PRE-EXISTENTE no driver como hipótese.** A ficha real usa o calendário como resposta interceptada e o chamador passa o JSON de respostas sem `urlRecarga`. O driver tem `catch` condicionado a essa URL e só sinaliza encerramento quando ela existe. A triagem da OS6 registrou o driver idêntico na main e os REDs da cura. O Node retornou 1 e a asserção abortou antes de verificar stdout ou interpretar JSON. Não se sabe se o Node chegou a emitir JSON, qual erro provocou o retorno ou se essa execução reproduziu o defeito já conhecido [nao verificado]. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:561-582`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:731-743`, `app/core/tests/smoke_feriado_chromium.js:58-65`, `app/core/tests/smoke_feriado_chromium.js:128-134`, `app/docs/RELATO.md:1124`, `app/docs/RELATO.md:1128`, `falhas.txt:8140-8152`. O mesmo mutante tem precedente com `Chromium encerrou (0)` explícito em `app/docs/RELATO.md:33`.
- Leis e protocolo lidos em `CLAUDE.md:11-34`, `app/docs/LEIS.md:99`, `app/docs/LEIS.md:122`, `.claude/skills/codex-e-agentes/SKILL.md:16-20`, `.claude/skills/codex-e-agentes/SKILL.md:59`. O wrapper recebe a resposta em arquivo próprio. `bin/codex_pergunta.sh:1014-1017`.

## 05/12 18:23 · sessao b42045dc2913 · - · - · origem=Ronald (tmux)

**Ausência — INSTRUMENTO.** O erro desta execução é `Invalid InterceptionId.` na etapa de espera pelo GET (`falhas.txt:8099`). O POST Django já respondeu 204, confirmou a mudança para `falta/aprovada`, e o Node retornou 0 com JSON legível. A asserção do filtro só viria depois (`app/core/tests/test_smoke_clique_ausencia_efeito.py:138-143,161-168,184-192`). O argumento `urlRecarga` está presente e habilita o tratamento de rejeições de Fetch (`app/core/tests/test_smoke_clique_ausencia_efeito.py:162`, `app/core/tests/smoke_feriado_chromium.js:51-64`). O prazo do driver produz outra mensagem (`app/core/tests/smoke_feriado_chromium.js:113-119`). O histórico local registra a mesma assinatura em outras inteiras (`app/docs/RELATO.md:1256,20714`). A requisição CDP concreta e a causa exata da invalidação ficam [nao verificado].

**Feriado — INSTRUMENTO na execução observada.** Node retornou 1 antes de a sonda validar o JSON e o resultado esperado do mutante (`falhas.txt:8140-8152`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:574-582,764-767`). A ficha real deste cenário fornece `respostas_htmx`; o comando omite `urlRecarga`, de modo que o driver ativa Fetch e deixa a promessa sem tratamento (`app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:566-572,730-741`, `app/core/tests/smoke_feriado_chromium.js:58-65,108-110,128-134`). O defeito do driver foi registrado como preexistente na main em uma triagem de outro teste (`app/docs/RELATO.md:1109,1128`), e a correção da OS6 consta em `app/docs/RELATO.md:1124,1132`. A rejeição como causa específica, timeout, intermitência deste cenário e stdout vazio ficam [nao verificado].

**Diff para ambos.** A cópia é gerada por `git archive` (`bin/codex_pergunta.sh:864`). O cruzamento do diff com a merge-base fica [nao verificado]. Há uma dependência indireta demonstrável mesmo com o recorte funcional concentrado na Folha. Os dois templates herdam `base.html` (`app/templates/ponto/ausencias.html:1`, `app/templates/colaboradores/detalhe.html:1`), cujo menu resolve dois nomes da Folha (`app/templates/base.html:153,255`). O URLconf monta o namespace (`app/config/urls.py:34`) e carrega no mesmo módulo as rotas do menu e as da Rescisão (`app/folha/urls.py:2,7-14,31`). O acionador da Rescisão fica na página da Folha (`app/templates/folha/index.html:14-16`).

## 05/12 18:22 · sessao 36fa6ac0606f · - · - · origem=Ronald (tmux)

**Feriado — INSTRUMENTO.** O anexo registra Node com `rc=1` em `_mede`, antes de o teste ler o JSON ou conferir o resultado esperado do mutante. O trecho capturado não registra a exceção final, se houve JSON no stdout ou se a execução atingiu o prazo interno. O prazo do `subprocess.run` não é a falha exibida. `falhas.txt:8140–8152`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:571–586`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:764–769`, `app/core/tests/smoke_feriado_chromium.js:113–130`.

**(a)** Há sobreposição indireta documentada. O smoke pede o calendário, cuja view chama `contexto_calendario`, que usa `folha_manda` no modo padrão. A obra alterou `folha_manda` para reservar a lavratura parcial à rescisão. O predicado de oferta do feriado lê feriado e célula. Antes de chamar Chromium, o smoke já tinha conferido a oferta e as marcações. Lista de arquivos e hunks do diff exato contra a main [nao verificado]. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:633–639`, `app/colaboradores/views.py:2015–2020`, `app/colaboradores/services/calendario.py:698–722`, `app/colaboradores/services/calendario.py:900–908`, `app/relatorios/cartao_pela_celula.py:292`, `app/docs/RELATO.md:838–841`, `falhas.txt:8140–8144`.

**(b)** O caso passa um arquivo de respostas ao driver, habilitando `Fetch`, e deixa `urlRecarga` vazio. Nesse modo, a promessa não recebe `.catch()` e o `finally` encerra Chromium com a guarda `encerrando` falsa. O RELATO registra esse defeito na main, a cura pela OS6 c15 e uma falha anterior do mesmo teste seguida de execução isolada verde no mesmo SHA. Isso documenta a preexistência do defeito e a intermitência anterior, enquanto a exceção específica da c1w segue [nao verificado]. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:565–573`, `app/core/tests/smoke_feriado_chromium.js:10`, `app/core/tests/smoke_feriado_chromium.js:58–65`, `app/core/tests/smoke_feriado_chromium.js:108–110`, `app/core/tests/smoke_feriado_chromium.js:128–134`, `app/docs/RELATO.md:894–895`, `app/docs/RELATO.md:1128–1132`.

## 05/12 18:21 · sessao af5fbb8325e7 · COLHEITA-NUM-BASH · censo · origem=Code

RESUMO: achado 1 | proximo: incorporar o rito no item 6 de relato-e-pendentes | onde: .claude/skills/relato-e-pendentes/SKILL.md:28  
leis lidas: `CLAUDE.md:187`, `.claude/skills/relato-e-pendentes/SKILL.md:28`, `.claude/skills/codex-e-agentes/SKILL.md:59`, `.claude/skills/raias-e-pouso/SKILL.md:57`, `.claude/skills/fila-e-dossie/SKILL.md:22`.

leitores:

- O selo `test_claude_md_regras_preservadas.sh` lê o composto `CLAUDE.md` + skills e confere nomes e hashes de linhas. A lista de nomes cita `CODEX-FECHA-A-VOLTA-VIVA`, `COLHEITA-UM-COMANDO` e `SESSAO-NAO-BLOQUEIA-0303-0250`. `bin/tests/test_claude_md_regras_preservadas.sh:66`, `bin/tests/test_claude_md_regras_preservadas.sh:93`, `bin/tests/test_claude_md_regras_preservadas.sh:116`, `bin/tests/claude_md_regras.ref:35`, `bin/tests/claude_md_regras.ref:41`, `bin/tests/claude_md_regras.ref:168`.
- O selo `test_agente_no_modelo.sh` lê RAIAS 3 e compara a espera escrita com `ESPERA_UNICA`. O disjuntor aplica as travas de espera e polling ao comando Bash recebido. `bin/tests/test_agente_no_modelo.sh:337`, `bin/tests/test_agente_no_modelo.sh:360`, `bin/disjuntor.py:3285`, `bin/disjuntor.py:3354`.
- Os demais resultados de `COLHEITA` e `segundo plano` tratam da marca de rc, da coleta de outro log, de esperadores de deploy e do selo do placar. `bin/rc_sem_colher.py:424`, `bin/lavrar_abriu_nao_bateu.sh:6`, `bin/deploy_agendado.sh:6`, `bin/reverter_o122.sh:7`, `bin/tests/test_placar_conta_o_retido_do_lastro.sh:438`. A busca por `run_in_background` em `bin/` retornou zero linhas [nao verificado].

escritores:

- **COLHEITA-UM-COMANDO** manda reunir rc, trecho decisivo do `r.md`, log e `date` no mesmo Bash, com cabeçalhos entre as leituras. `.claude/skills/relato-e-pendentes/SKILL.md:28`.
- **CODEX-FECHA-A-VOLTA-VIVA** exige `RESUMO` na primeira linha, remete ao Bash único e reserva a leitura integral para achado, bloqueio, vermelho, decisão de lei, `!` ou pouso, além do pré-verificador e do opus final. `.claude/skills/codex-e-agentes/SKILL.md:59`.
- **SESSAO-NAO-BLOQUEIA** manda destacar deploy, ensaio da sombra, suite e push, gravar o rc em arquivo e deixar a colheita a cargo da espera única. `.claude/skills/raias-e-pouso/SKILL.md:58`.
- **RAIAS item 3** define quem acorda a espera e manda colher tudo o que chegou e preencher as vagas livres antes de esperar de novo. `CLAUDE.md:196`, `CLAUDE.md:205`. `CODEX-ASSUME` também cita a acordada para o preenchimento das vagas. `.claude/skills/fila-e-dossie/SKILL.md:22`.

DECISOES:

- **Fonte única: `COLHEITA-UM-COMANDO`, item 6 de `relato-e-pendentes`.** Incorporar ali o rito de cada acordada: um Bash com rc, `RESUMO`, `PROXIMO.md`, cauda do log e `date`, com o comando curto em primeiro plano. Usar a remissão ao item 6 em RAIAS 3 e fazer o “só” de CODEX-FECHA-A-VOLTA-VIVA qualificar a leitura do `r.md` na colheita comum. `.claude/skills/relato-e-pendentes/SKILL.md:28`, `CLAUDE.md:205`, `.claude/skills/codex-e-agentes/SKILL.md:59`, `.claude/skills/raias-e-pouso/SKILL.md:59`.
- **O selo prende as cinco linhas do item 6.** Os hashes das linhas 28 a 32 aparecem na referência, na ordem 283, 457, 658, 606 e 255. Uma reescrita avalizada exige atualizar a referência no mesmo commit. A checagem acusa hashes antigos ausentes. `bin/tests/claude_md_linhas.ref:283`, `bin/tests/claude_md_linhas.ref:457`, `bin/tests/claude_md_linhas.ref:658`, `bin/tests/claude_md_linhas.ref:606`, `bin/tests/claude_md_linhas.ref:255`, `bin/tests/test_claude_md_regras_preservadas.sh:116`, `bin/tests/test_claude_md_regras_preservadas.sh:125`.

perguntas de lei:

nenhuma. `CLAUDE.md:180`.

## 05/12 18:17 · sessao 1ec52f1c85bc · CRON-NAO-CABE-SOMBRA-87-MIN · construtor · origem=Code

RESUMO: vermelho | proximo: opus ajustar os minutos dos três pares da cópia e Code repetir os selos | onde: app/chamados/tests/test_contract_crons.py:309  
leis lidas: LEI-AKITA 1, 5 e 6 (`CLAUDE.md:11`, `:22`, `:24`), L-126 e WRAPPER-JA-2811-1840 (`app/docs/LEIS.md:147`), RED-CERTO (`.claude/skills/codex-e-agentes/SKILL.md:21`).

O B6 agora compara disparos de horário fixo nos dias em que ambos rodam, preservando o critério `início do próximo < fim do atual`. O selo da agenda fica **vermelho como esperado**, pelos três pares abaixo. `app/config/orcamento_cron.py:59`, `app/chamados/tests/test_contract_crons.py:291`.

| Dia | Primeiro cron | Segundo cron | Origem |
| --- | --- | --- | --- |
| Segunda 06:52 | `reconciliar_vinculo` (`app/config/crons.py:518`) | `detectar_vinculo_divergente` (`app/config/crons.py:631`) | Criada pelo diff |
| Segunda 07:53 | `escalonar_documentos_ausencia` (`app/config/crons.py:762`) | `vigiar_familia_ausencia` (`app/config/crons.py:786`) | Criada pelo diff |
| Domingo 07:18 | `auditar_invariantes_chamados` (`app/config/crons.py:571`) | `vigiar_motor_autoridade` (`app/config/crons.py:630`) | Já existia na `main` |

O [censo em r.md](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-173339/app/r.md:10) lista também os **16 pares renderizáveis na `main`**. A `sombra.sh` da `main` levanta `CronNaoCabe` antes de produzir um horário. Isolei essa entrada em memória para medir as demais. `main:app/config/crons.py:266`, `:350`.

A regressão falhou antes da cura e passou depois. O mutante que restaura `dow == '*'` deixou o B6 da agenda verde por engano e derrubou a regressão. O [log do RED pré-cura](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-173339/app/r.md:66) está em `r.md` porque o destino pedido fica fora das raízes graváveis e `logs/` é ignorado (`.gitignore:53`). Os [três mutantes](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-173339/app/r.md:49) estão descritos no relatório. [nao verificado]

No recorte local, **27 testes Python passaram**, e só o B6 da agenda falhou pelas colisões do censo. Os **6 testes de host passaram**. Nove métodos que dependem de Django ficaram [nao verificado], pois `django.core` e `django.test` estão indisponíveis no ambiente. A lista dos selos e os resultados por arquivo estão em [r.md](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-173339/app/r.md:55). [nao verificado]

## 05/12 18:05 · sessao 18b230b7fc22 · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · construtor · origem=Code

**Volta bloqueada.** Toquei temporariamente o selo geral antes de confirmar que ele é protegido pelo conteúdo. Restaurei o arquivo byte a byte ao HEAD. A regra do brief determina o descarte da volta nesse caso. [Registro em r.md](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-175035/app/r.md:40)

OBRA PARADA e FIM DA OBRA passaram a compartilhar uma única leitura de `pousos()`. O leitor reconhece a grafia `Pouso` dos dois commits citados. `cabecas()` segue consultando o BACKLOG para escolher o primeiro item aberto de cada raia. [Fonte compartilhada](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-175035/bin/rc_sem_colher.py:731) · [Cabeças das raias](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-175035/bin/rc_sem_colher.py:539) [nao verificado]

Na reprodução com o HEAD real da cópia, `SMOKE-CHROMIUM-ENCERRA-0` e `VAO-DA-JORNADA-JUIZ` saíram em **OBRA PARADA**, com `rc 3`. A retomada em produção fica [nao verificado]. O censo listou **46 obras** com pouso vigente e linha aberta no BACKLOG. [Reprodução](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-175035/app/r.md:12) · [Censo](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-175035/app/r.md:42) [nao verificado]

- `PYTHONDONTWRITEBYTECODE=1 bash bin/tests/test_rc_sem_colher_trava_vencida.sh` deu **rc 0** após a cura. Na base, `--sem-mutantes` deu **rc 1** com cinco vereditos errados. Restaurar a leitura de `_item_fechado()` em cada ramo reproduziu os erros. Restringir a caixa no filtro Git ou no leitor fez `Pouso` sumir, e tratar o revert como pouso ativo fez a parada indevida reaparecer. [RED e mutantes](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-175035/app/r.md:21)
- `PYTHONDONTWRITEBYTECODE=1 bash tests/test_rc_sem_colher.sh`, a partir de `bin/`, deu **rc 2, quatro falhas** no selo restaurado, com Git de fixture simulado e escrita de bytecode interceptada. As falhas vêm das expectativas e dos mutantes ligados à leitura antiga do BACKLOG. [Comando e diagnóstico](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-175035/app/r.md:34)

A mensagem de commit proposta está no fim do relatório. [Mensagem](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-175035/app/r.md:117) [nao verificado]

## 05/12 17:45 · sessao e4e6faae37d7 · UI-RESCISAO · leitura · origem=Code

RESUMO: achado 1 | proximo: registrar a medicao na fatia TRAVA VENCIDA | onde: bin/rc_sem_colher.py:466  
leis lidas: LEI-AKITA 8 e 9 (`CLAUDE.md:29`, `CLAUDE.md:31`), RAIAS E POUSO 3 (`CLAUDE.md:197`), ACORDA-SEM-LACO-0412-0700 (`app/docs/PROMPTS.md:3469`), TRAVA-VENCIDA-0512-1306 (`app/docs/PROMPTS.md:3537`).

**A condição suficiente foi `_item_fechado(CATRACA-SEM-LINHA) == False`.** O pouso foi registrado às 16:24, mas a coluna de estado da primeira linha da CATRACA no bloco OBRAS começa com `app/core/tests/test_medida_turno_do_par.py` e as colunas `[2]` e `[3]` não contêm `~~`. Isso derruba o ramo (a). O ramo (c) também falha, pois a trava contém `pouso da` e não cita uma volta. Na medição em memória com as funções reais, `paradas` devolveu `[]` com a UI admitida como viva, sem job, lease ou fim próprio, tanto com a pasta da CATRACA simulada como presente quanto como ausente. `app/docs/RELATO.md:45`, `app/docs/BACKLOG.md:2455`, `bin/hook_stop_fila1.py:65`, `bin/hook_stop_fila1.py:175`, `bin/rc_sem_colher.py:466`, `bin/rc_sem_colher.py:482`, `bin/rc_sem_colher.py:485`.

| Predicado | Valor para o caso |
|---|---|
| **Obra viva** | O nome `UI-RESCISAO` passa na regex e não tem prefixo excluído. A pasta `logs/UI-RESCISAO` precisa existir como diretório com mtime `>= agora − 86400 s`. O anexo traz o mtime do **arquivo**, `14:32:13`, então a admissão da pasta na foto fica [nao verificado]. `bin/rc_sem_colher.py:139`, `bin/rc_sem_colher.py:143`, `bin/rc_sem_colher.py:164`, `bin/rc_sem_colher.py:206`, `PROXIMO_ui_rescisao.md:4`. |
| **`ja` e trava** | `UI-RESCISAO in ja = False` na saída anexada, que lista duas outras obras em `RC SEM COLHER`. Se a UI entrou na foto, `_travada_por` devolve `pouso da CATRACA-SEM-LINHA`. `juiz_agora.txt:1`, `juiz_agora.txt:2`, `PROXIMO_ui_rescisao.md:2`, `bin/rc_sem_colher.py:438`, `bin/rc_sem_colher.py:459`, `bin/rc_sem_colher.py:735`. |
| **Job ou lease viva** | Job vivo exige um `argv` do `ps` que cite a pasta da obra sob a raiz, ou um caminho relativo com `cwd` nessa raiz. Lease viva exige obter `meta.lock`, ler um JSON de vaga com `obra == UI-RESCISAO` e encontrar o flock da vaga ocupado. Qualquer um corta antes de (a). Os dois valores em produção ficam [nao verificado]. `bin/rc_sem_colher.py:354`, `bin/rc_sem_colher.py:460`, `bin/rc_sem_colher.py:570`, `bin/rc_sem_colher.py:582`, `bin/codex_admissao.py:186`. |
| **(a) Pouso e (b) caminho** | `_POUSO_RE` casa, `ids = ['CATRACA-SEM-LINHA']`, `ob not in ids = True` e a linha existe. `_item_fechado = False`, então o `all(...)` falha antes de comparar o mtime. O ramo (b) percorre zero caminhos porque houve match de pouso. `bin/rc_sem_colher.py:462`, `bin/rc_sem_colher.py:466`, `bin/rc_sem_colher.py:470`, `bin/rc_sem_colher.py:523`, `app/docs/BACKLOG.md:2455`. |
| **FIM DA OBRA** | `_fim_no_proximo(UI-RESCISAO) = None`, pois o estado começa com `RED-CERTO`. O outro candidato a fim próprio vem do evento mais novo de `POUSO` ou `RE-POUSO` no `HEAD`, descartado se o evento mais novo for um revert. Esse evento da UI fica [nao verificado]. O corte em (c) exige `mtime(PROXIMO da UI) <= fim[UI-RESCISAO]`. O fim da CATRACA pertence a outro ID, mesmo com o `PROXIMO` dela declarado `POUSADA` às 16:52. `PROXIMO_ui_rescisao.md:1`, `bin/rc_sem_colher.py:306`, `bin/rc_sem_colher.py:320`, `bin/rc_sem_colher.py:337`, `bin/rc_sem_colher.py:349`, `bin/rc_sem_colher.py:477`, `app/docs/RELATO.md:39`. |
| **(c) Trava vencida** | Se passar pelo corte de fim próprio, a única citação é `(CATRACA-SEM-LINHA, None)`. Pasta ausente pula a citação. Pasta presente dá `vencida = False` porque `not pouso = False`. Com `volta = None`, a busca de volta posterior também fica desativada. Nenhuma linha é acrescentada. `PROXIMO_ui_rescisao.md:2`, `bin/rc_sem_colher.py:479`, `bin/rc_sem_colher.py:482`, `bin/rc_sem_colher.py:485`, `bin/rc_sem_colher.py:495`. |

A saída anexada confirma a omissão nessa chamada. O `rc=3` é explicado pelas duas linhas `RC SEM COLHER`. A presença de filtros adicionais em produção e o estado de cada chamada entre 16:24 e 17:42 ficam [nao verificado]. `juiz_agora.txt:1`, `juiz_agora.txt:2`, `juiz_agora.txt:3`, `bin/rc_sem_colher.py:739`, `bin/rc_sem_colher.py:749`, `bin/rc_sem_colher.py:757`.

**Outras obras hoje.** O mesmo critério omite uma obra que passe pelos filtros iniciais, tenha `pouso da <ID>` como trava, encontre ao menos um alvo sem linha reconhecida como fechada no bloco OBRAS e não tenha nenhuma citação de volta comprovadamente superada. Isso se aplica mesmo quando o pouso do alvo consta no RELATO. Quais outras obras cumprem esse critério hoje fica [nao verificado]. `bin/rc_sem_colher.py:458`, `bin/rc_sem_colher.py:462`, `bin/rc_sem_colher.py:477`, `bin/rc_sem_colher.py:485`.

## 05/12 17:40 · sessao 6140e8d56440 · RAZAO-DA-SOBRA · construtor · origem=Code

A triagem atribuiu **10 das 11 falhas à obra**. A c31 corrige oito em fixtures e selos. As outras duas somem com a regeração de `ARQUITETURA.mmd` e `MAPA.md`, como conferido em memória com o resolvedor de rotas substituído. A falha `Chromium encerrou (0)` já estava registrada na base e ficou fora da cura. [Tabela das 11 falhas](/home/ronald/wt-codex-razao-da-sobra-173020/app/r.md:8)

Passaram **87 testes sem banco** e o teste isolado de restauração. Os mutantes em memória omitiram o comparador do gravado, removeram a passagem de `pautas_dp` na VOLTA e forçaram um `UPDATE` para uma linha ausente. Os três produziram os vermelhos esperados. [Evidência dos testes e mutantes](/home/ronald/wt-codex-razao-da-sobra-173020/app/r.md:38) [nao verificado]

Os controles da pista são retirar o vínculo do remetente de TI, suprimir o callback serializado e voltar a contar as pautas antes do recálculo. A execução desses controles, a regeração oficial e a suíte inteira da c31 estão **[nao verificado]**. [Controles da pista](/home/ronald/wt-codex-razao-da-sobra-173020/app/r.md:42) [nao verificado]

A mensagem para o commit está em [msg_c31.txt](/home/ronald/wt-codex-razao-da-sobra-173020/app/msg_c31.txt:1). [nao verificado]

## 05/12 17:35 · sessao 0019ce367cfa · OS6-BOTAO-DO-DIA · construtor · origem=Code

RESUMO: verde | proximo: Code roda o recorte pendente com Django e Node.js e encaminha ao opus verificador | onde: app/core/tests/test_medida_turno_do_par.py:258
leis lidas: LEI-AKITA (CLAUDE.md:8), zonas invioláveis (CLAUDE.md:118), cláusula pétrea (CLAUDE.md:239), L-126 (app/docs/LEIS.md:147), RED-CERTO (app/docs/PROMPTS.md:3225), CODEX-FAZ-TUDO (app/docs/PROMPTS.md:3258), WRAPPER-JA (app/docs/PROMPTS.md:3265).

Resolvi o conflito e gerei `CONTAGENS_REGISTRADAS` chamando `m.censo(_app())` e `_ocorrencias` do próprio selo. A medição deu **9 pares e 9 ocorrências** de pareadores e **74 pares e 134 ocorrências** de derivações de dia. O selo mediu A1=6, A2=15, B1=71, B2=192 e três sítios nomeados. Nenhum par contado era novo ou superou ambos os lados. A varredura de `app/` e `bin/` encontrou zero marcadores de conflito. `app/core/medida_turno_do_par.py:447`, `app/core/tests/test_medida_turno_do_par.py:21`, `app/core/tests/test_medida_turno_do_par.py:258`, `app/core/tests/test_medida_turno_do_par.py:576`.

As seis diferenças abaixo explicam as 134 ocorrências medidas frente às 120 do lado da obra. Cada valor medido coincide com o da main.

| Sítio B1 | Obra | Main e c18 | Registro |
|---|---:|---:|---|
| `autoridade_do_periodo` | 2 | 4 | `app/core/tests/test_medida_turno_do_par.py:325` |
| `_so_a_data` | 1 | 2 | `app/core/tests/test_medida_turno_do_par.py:326` |
| `recalcular_fechamento_mes` | 8 | 14 | `app/core/tests/test_medida_turno_do_par.py:328` |
| `diff_extrato_parcial.Command._antes` | 6 | 7 | `app/core/tests/test_medida_turno_do_par.py:339` |
| `diff_extrato_parcial.Command.handle` | 3 | 6 | `app/core/tests/test_medida_turno_do_par.py:340` |
| `extrato_parcial` | 2 | 3 | `app/core/tests/test_medida_turno_do_par.py:341` |

**Testes locais** [nao verificado]

- **Catraca**. Os 43 testes passaram pelo roteiro em memória documentado no selo. Repeti cinco verificações no arquivo final. O mutante que deduplica ocorrências na mesma linha fez falhar a comparação do registro e os dois subcasos de chamadas B1 na mesma linha. `app/core/tests/test_medida_turno_do_par.py:35`, `app/core/tests/test_medida_turno_do_par.py:590`, `app/core/tests/test_medida_turno_do_par.py:611`, `app/core/medida_turno_do_par.py:228`.
- **Folha**. Os sete módulos `test_os6_*.py` registraram `Ran 108` e `OK (skipped=4)`. Três skips vieram da falta de Node.js e um da falta do renderizador Django. `app/folha/tests/test_os6_botao_do_dia_c6.py:262`, `app/folha/tests/test_os6_botao_do_dia_c6.py:345`.
- **Cartão c17 e grade F1-a**. `nao rodei` as suítes completas porque `django.template` está indisponível. Rodei isoladamente o RED do Resolver dia, substituindo em memória a inicialização do renderizador que esse teste não usa. Passou na c18 e falhou por publicar `acao='validar_hora'` sob pendência administrativa com cada mutante: retirar a pendência da guarda compartilhada ou retirar a consulta à guarda no Resolver dia. `app/chamados/tests/test_botao_do_dia_c17.py:5`, `app/ponto/tests/test_resolver_f1a_grade.py:23`, `app/ponto/tests/test_resolver_f1a_grade.py:167`, `app/chamados/services/fio.py:381`, `app/colaboradores/services/calendario.py:129`.

**RED-CERTO da c17**. O anexo fornecido registra cinco falhas na base e zero na c17. Restaurar a lista própria do cartão derrubou quatro subcasos. Ignorar a pendência administrativa na guarda derrubou três casos. Liberar `invalida` derrubou os dois subcasos de resposta inválida. Omitir a guarda no Resolver dia derrubou seu RED. A renderização do cartão na c18 fica [nao verificado]. `placar.txt:1`, `placar.txt:7`, `placar.txt:8`, `placar.txt:13`, `placar.txt:17`, `placar.txt:20`.

Mensagem de commit em [app/msg_c18.txt:1](/home/ronald/wt-codex-os6-botao-do-dia-172557/app/msg_c18.txt:1). Este texto é o conteúdo do `r.md` para captura pelo wrapper. `bin/codex_pergunta.sh:1078`, `bin/codex_pergunta.sh:1097`.

## 05/12 17:32 · sessao dbda28816659 · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

Entreguei a c22. Na frota sem recálculo, o evento agora leva a folga reescrita ao cartório antes de o reconciliador ler a lavra. Na edição humana, reescrevi o teste para exigir que `trabalhou/admin` prevaleça e o chamado siga em análise. [reconciliador.py:1585](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-172100/app/chamados/reconciliador.py:1585) · [test_e2_celula_regenerada_reavalia.py:309](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-172100/app/chamados/tests/test_e2_celula_regenerada_reavalia.py:309) [nao verificado]

Os dois ramos do cartório passam pelo mesmo carregador. O censo AST passou de 2 para 3 chamadas explícitas, com 3 entradas na lista nominal. A contagem legada lê `qs_na_fila`, e a função passada ao recorte captura `vivos` na iteração, corrigindo a origem do B023. [cartorio.py:1225](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-172100/app/ponto/services/cartorio.py:1225) · [cartorio.py:1607](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-172100/app/ponto/services/cartorio.py:1607) · [cartorio.py:2202](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-172100/app/ponto/services/cartorio.py:2202) [nao verificado]

**Verificação local.** Passaram 90 testes sem banco e 22 checagens AST. Os três mutantes falharam por asserção ao retirar, respectivamente, a entrega ao cartório, o carregador de cadastro e a leitura da fila. [mut_c22.json:1](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-172100/app/mut_c22.json:1) [nao verificado]

A suíte Django e o Ruff ficam **[nao verificado]** neste host. As duas falhas de diagrama ficam com a sessão. A certificação cabe ao Code e ao Opus final. [manage.py:11](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-172100/app/manage.py:11) · [test_contract_esmeril.py:22](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-172100/app/core/tests/test_contract_esmeril.py:22) · [test_selo_diagrama_do_codigo.py:46](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-172100/app/core/tests/test_selo_diagrama_do_codigo.py:46) [nao verificado]

[Relato da volta](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-172100/app/r.md) · [msg_c22.txt](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-172100/app/msg_c22.txt:1)

## 05/12 17:28 · sessao e6cb00a059f9 · CRON-NAO-CABE-SOMBRA-87-MIN · construtor · origem=Code

**c7s verde nos testes locais.** A mensagem da quarentena e a docstring da raia vazia descrevem a janela do backup. A condição do teste da quarentena foi preservada. A lição de 17/09 mantém a exigência do ensaio do dia e aponta para a consulta de horários. [test_quarentena.py:83](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-135343/app/core/tests/test_quarentena.py:83), [test_raia_vazia.py:5](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-135343/app/core/tests/test_raia_vazia.py:5), [LICOES.md:13](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-135343/app/docs/LICOES.md:13) [nao verificado]

O selo passou a varrer os textos de `app/` e conferir os horários atribuídos ao disparo da sombra contra o render. Com os textos de `eb092239f`, falhou por asserção nos três pontos do laudo e na nota de refazimento das pendências. Com a cura, passaram os cinco testes Python e o selo de host. A redação de dois registros históricos também foi ajustada para vincular as horas às datas dos incidentes. [Selo Python:87](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-135343/app/core/tests/test_crons_na_documentacao.py:87), [evidência local:15](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-135343/app/r.md:15)

Os **12 mutantes** restauram, um por vez, a atribuição da janela à sombra nos dois testes, o horário antigo na lição e em duas notas de pendências, a dependência do dump do backup em três textos e os horários antigos do cartório, geofence, censo de fase e alerta de justificativas. Todos voltaram a falhar por asserção. [mut_c7s.json:4](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-135343/app/mut_c7s.json:4) [nao verificado]

Entregues o censo de 841 linhas candidatas e a mensagem com LEI-AKITA. Suíte inteira, certificação do Code, opus final e produção **[nao verificado]**. [r.md:34](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-135343/app/r.md:34), [msg_c7s.txt:16](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-135343/app/msg_c7s.txt:16) [nao verificado]

## 05/12 17:23 · sessao f29ef0548070 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado 2 | proximo: Code verifica RED, mutantes e suite e encaminha ao opus | onde: app/ponto/services/fechamento.py:768  
leis lidas: LEI-AKITA, L-126 e RED-CERTO. [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-132508/app/r.md:2)

Os quatro dublês do fechamento agora devolvem `CelulaDia.objects.none()`, preservando a consulta em lote que alimenta o motor. Os callbacks de premarcação capturam os valores da própria iteração para corrigir o B023. [Justificativa e censo](/home/ronald/wt-codex-dia-da-batida-juiz-unico-132508/app/r.md:4)

Nos recortes em memória, trocar o `QuerySet` por `[]` reproduziu o `AttributeError`. Retirar os argumentos padrão de cada callback produziu `AssertionError` na checagem com execução adiada. A execução dos testes afetados ficou bloqueada pela falta do Django, e o Ruff estava indisponível. Suíte e lint da f34 [nao verificado]. [Verificação local](/home/ronald/wt-codex-dia-da-batida-juiz-unico-132508/app/r.md:16) [nao verificado]

A mensagem de entrega inclui o selo LEI-AKITA e os 20 erros da inteira_f33. [msg_f34.txt](/home/ronald/wt-codex-dia-da-batida-juiz-unico-132508/app/msg_f34.txt:1)

## 05/12 17:20 · sessao d7ba84675cd6 · OS6-BOTAO-DO-DIA · construtor · origem=Code

O cartão agora passa o `ap` já calculado à guarda única. O censo encontrou também o formulário individual do **Resolver dia**, que passou a ler a mesma guarda e conserva os requisitos de C19 e de aplicação do horário. Juízes novos = 0. [Cartão](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/templates/chamados/partials/_pergunta_card.html:54) · [Guarda](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/chamados/services/fio.py:379) · [Resolver dia](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/colaboradores/services/calendario.py:129) [nao verificado]

| Sítio | Leitura da guarda |
|---|---|
| Cartão normal e com confirmação, no detalhe e no HTMX | Passou a ler pela [tag de três argumentos](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/chamados/templatetags/chamados_tags.py:287). | [nao verificado]
| Modal normal e com confirmação | Já lia pelo [filtro do modal](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/chamados/templatetags/chamados_tags.py:280). |
| Botão da data na gaveta da Folha | Já lia pelo [serviço de disponibilidade](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/chamados/services/fio.py:439). |
| Resolver dia no calendário e na gaveta do colaborador | Passou a ler pelo [produtor da opção](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/colaboradores/services/calendario.py:129). | [nao verificado]

O teste do cartão cobre `invalida`, `pendencia_admin` e uma resposta aplicável sem pendência, nas duas variantes. Os quatro mutantes restauram a lista própria do cartão, removem a checagem de `pendencia_admin`, retiram `invalida` da guarda e desligam a guarda no Resolver dia. [Testes do cartão](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/chamados/tests/test_botao_do_dia_c17.py:43) · [mut_c17.json](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/mut_c17.json:1) [nao verificado]

No ensaio local, o produtor do Resolver dia ofereceu `validar_hora` indevidamente na base, passou com a cura e voltou a falhar com os dois mutantes que o afetam. A renderização do cartão parou no import de `django.core`. O RED-CERTO do cartão, a suíte inteira e a certificação pelo Code e pelo opus seguem **[nao verificado]**. [Evidência e censo completo](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/r.md:27) · [Mensagem de commit](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/msg_c17.txt:1) [nao verificado]

## 05/12 17:07 · sessao bb81e82b69be · GRADE-FONTE-EM-DADOS · construtor · origem=Code

RESUMO: verde | proximo: Code conferir os REDs e rodar a suite inteira, seguido do opus verificador | onde: bin/gerar_inventario.py:660  
leis lidas: LEI-AKITA e cláusula pétrea (`CLAUDE.md:8`, `:22`, `:58`, `:153`, `:239`), L-123 (`app/docs/PLANO-PADROES.md:61`), L-126 (`app/docs/LEIS.md:147`), BRIEF-SEM-EXCEPT e RED-CERTO (`app/docs/PROMPTS.md:2754`, `:3224`), cura-e-selos (`.claude/skills/cura-e-selos/SKILL.md:31`) e raias-e-pouso (`.claude/skills/raias-e-pouso/SKILL.md:28`).

O reuso avulso com emissão válida e mesmo deploy agora **recusa o pedido de cópia com código 75** e informa que a cópia exige nova emissão. Escolhi a opção mais restritiva. Na c22b, o teste reproduziu código 0 com zero arquivos na cópia, seguido de `--check --copia-da-rodada` com código 75 por falta do manifesto. `bin/gerar_inventario.py:655`, `bin/gerar_inventario.py:660`, `bin/tests/test_grade_fonte_em_dados.py:884`

O teste de `lista.md` força a escrita de `donos ESTRUTURA: 999` após a raspagem e exige código diferente de zero com `inventário divergente após raspagem: lista.md`. Passou na c22b intacta, que já fazia a releitura. O RED aparece ao retirar essa comparação. `bin/tests/test_grade_publicada.py:1159`, `bin/tests/test_grade_publicada.py:1180`, `bin/gerar_inventario.py:524`

Os **109 testes focados passaram**. As cinco âncoras são únicas, e cada mutante fez falhar seu teste em memória: [nao verificado]

| Mutante | Regra retirada e falha observada |
|---|---|
| Média serializada | Exclui `medicao` do SHA-256. A média adulterada passa com código 0 onde o teste exige 1. `app/mut_c23.json:3`, `bin/tests/test_grade_publicada.py:429` |
| Contagem forçada | Usa a medição da projeção pública como referência. A contagem adulterada passa e o teste falha em `SystemExit not raised`. `app/mut_c23.json:9`, `bin/tests/test_grade_publicada.py:943` |
| Reuso sem derivação | Remove o retorno após conferir o manifesto. `dados_da_espinha` é chamado uma vez e `derivar.assert_not_called()` falha. `app/mut_c23.json:15`, `bin/tests/test_grade_fonte_em_dados.py:881` |
| Releitura de `lista.md` | Exclui `lista.md` da comparação dos bytes gravados. O teste falha em `SystemExit not raised`. `app/mut_c23.json:21`, `bin/tests/test_grade_publicada.py:1172` |
| Reuso avulso com cópia | Remove a recusa. A geração volta a retornar 0 com a cópia vazia, e o `--check` retorna 75. `app/mut_c23.json:27`, `bin/tests/test_grade_fonte_em_dados.py:895` |

A reprodução independente dos dois REDs históricos, a suíte inteira e a certificação pelo Code e pelo opus ficam [nao verificado]. [r.md](/home/ronald/wt-codex-grade-fonte-em-dados-131136/app/r.md:16) · [msg_c23.txt](/home/ronald/wt-codex-grade-fonte-em-dados-131136/app/msg_c23.txt) · [mut_c23.json](/home/ronald/wt-codex-grade-fonte-em-dados-131136/app/mut_c23.json) [nao verificado]

## 05/12 17:01 · sessao 950c794093a4 · GRADE-FONTE-EM-DADOS · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: registrar os mutantes dos dois REDs, cobrir a releitura de lista.md e corrigir o reuso com cópia; repetir o verificador | onde: bin/gerar_inventario.py:524
leis lidas: LEI-AKITA e selo de conduta (`CLAUDE.md:14`, `:22`, `:58`), classificação de mão (`CLAUDE.md:153`), L-123 (`app/docs/PLANO-PADROES.md:61`), L-126 (`app/docs/LEIS.md:147`), BRIEF-SEM-EXCEPT e RED-CERTO (`app/docs/PROMPTS.md:2754`, `:3224`), cura-e-selos (`.claude/skills/cura-e-selos/SKILL.md:31`) e raias-e-pouso (`.claude/skills/raias-e-pouso/SKILL.md:28`).

**Bloqueios**

1. **O campo RED foi corrigido. Falta fechar a prova oficial dos dois testes com seus mutantes.** A mensagem agora aponta a contagem forçada e o reuso sem derivação. Ambos constam entre as falhas na base. As curas estão na leitura da medição emitida e na saída antecipada após conferir o manifesto. O único mutante do placar oficial, `tomada_placar_sem_medicao_no_sha256`, morreu no teste da média, que saiu corretamente do campo RED. Reproduzi em memória essa exata separação. Também fiz os dois testes citados morderem, cada um com a retirada da sua própria regra: a contagem forçada falhou em `SystemExit not raised` e o reuso falhou em `derivar.assert_not_called()`. A rodada oficial com esses dois mutantes segue [nao verificado]. O anexo lista outras 15 falhas na base, e a causa individual delas na c22b segue [nao verificado]. `msg_c22b.txt:11`, `placar.txt:6`, `:20`, `:22`, `:24`, `bin/tests/test_grade_publicada.py:429`, `:922`, `bin/tests/test_grade_fonte_em_dados.py:876`, `bin/gerar_inventario.py:550`, `:655`, `app/docs/PROMPTS.md:3225`

2. **Mutante novo vivo na releitura de `lista.md`.** Em memória, excluí apenas `lista.md` da comparação após a raspagem. Os **107 testes passaram**. No contraexemplo, a emissão tinha `donos ESTRUTURA: 7` e a escrita simulada gravou `999`. O código intacto reteve a rodada com `inventário divergente após raspagem: lista.md`. O mutante retornou `0` com `999` na saída. A bateria cobre adulteração de cada arquivo **antes** da raspagem e exercita `por_frente.md` **depois** da escrita. `bin/gerar_inventario.py:524`, `:570`, `bin/tests/test_grade_publicada.py:813`, `:1143`, `:1159`

3. **O reuso avulso pode retornar sucesso sem entregar a cópia pedida.** Com emissão válida e o mesmo deploy, `--se-novo-deploy --copia-da-rodada` retornou `0` em memória, com zero arquivos na cópia. Em seguida, `--check --copia-da-rodada` retornou `75` por falta do manifesto, enquanto o `--check` local retornou `0`. A saída antecipada ocorre antes da gravação da cópia. O RELATO passa `--grade-publicada`, que segue pela emissão nova. `bin/gerar_inventario.py:655`, `:679`, `:706`, `:720`, `bin/relato.sh:175`

**Demais conferências**

- **Laudo c21, itens 3 e 4.** Esta é a verificação da c22b. Verificador anterior sobre c21 [nao verificado]. Os quatro motivos constam no anexo da mensagem e ao lado das capturas: fonte ilegível vira recusa, identidade ou tomada ilegível impede validar o vínculo, Markdown ilegível impede a comparação, e falha do Git produz `sem-git` no modo avulso e recusa a emissão privada. Removi em memória as dez linhas de comentário e obtive exatamente o blob anterior `070587299`. O delta fornecido acrescenta apenas esses comentários, sem `try/except` novo e sem remover ou afrouxar asserções. Corpo efetivamente gravado no commit [nao verificado]. `msg_c22b.txt:5`, `:9`, `bin/placar_grade.py:255`, `:367`, `:532`, `:665`, `app/docs/RELATO.md:1080`

- **Testemunha e padrão.** O RELATO passa a mesma rodada, o SHA do produtor e a Grade privada à raspagem do Placar e ao produtor do Inventário. O Placar público usa a medição serializada. A publicação do Inventário lê `lista.md` e o par da ESPINHA-E da emissão privada conferida pelo manifesto, preserva a medição e remonta a apresentação raspada. O `--check` avulso usa o manifesto local por padrão e o da cópia quando explicitado. A afirmação ampla de zero recálculo tem uma ressalva medida: na raspagem da **Grade** do RELATO, `cabecalho()` roda duas vezes, na conferência e na renderização pública. `projecao reconstruivel` é o padrão catalogado e aparece na reconstrução do Markdown a partir do JSON e das saídas a partir da emissão. `bin/relato.sh:125`, `:171`, `:179`, `bin/placar_grade.py:536`, `:649`, `:655`, `bin/gerar_inventario.py:414`, `:541`, `:571`, `:720`, `app/docs/PLANO-PADROES.md:57`

- **Mão e lista pétrea.** Excluindo arquivos de teste, como pedido, o juiz devolveu **mão dupla**. Com o diff literal, devolveu **mão única** pelo caminho `app/folha/tests/_inventario_bateria.py`. Esse auxiliar é carregado pelo gerador do Inventário e lê etiquetas de testes. Os hunks em `app/ponto` e `app/folha` ficam em `tests/`. O toque pétreo é `bin/tests/test_placar_grade.sh`: a versão-base nomeava `raspar_publico.py`, e o wrapper julga também o texto da base. O RELATO atribui a alteração do selo ao opus. `bin/mao_unica.py:199`, `:220`, `bin/gerar_inventario.py:63`, `app/folha/tests/_inventario_bateria.py:19`, `app/ponto/tests/test_inventario_escala.py:475`, `app/folha/tests/test_inventario_competencia.py:475`, `bin/codex_pergunta.sh:297`, `:347`, `app/docs/RELATO.md:20467`, `:20481`

- **Recomposição.** Os 12 blobs da cópia batem com os pós-estado de `obra.diff`. No conflito ESC-15, a etiqueta da main que citava `espelho.py:1197` foi substituída por `espelho.py:968`. A linha 968 define `autoridade_do_periodo`, chamada pelo teste, e a definição de `espelho_do_colab` continua na linha 1197. O hunk fornecido troca apenas a etiqueta. A preservação integral da main, inclusive `app/docs`, e a identidade Git de `2aa1c3722` ficam [nao verificado]. `app/ponto/tests/test_inventario_escala.py:475`, `:489`, `app/ponto/services/espelho.py:968`, `:1197`

Na cópia intacta, rodei os **107 testes focados em memória**, todos verdes. `--conferir` na Grade da cópia deu **469 lidas, zero recusas, Markdown igual à projeção**. A inteira de 19.199 é evidência fornecida e fica [nao verificado] independentemente. `bin/tests/test_grade_publicada.py:922`, `bin/tests/test_grade_fonte_em_dados.py:876`, `bin/placar_grade.py:542`

## 05/12 16:39 · sessao 2455ad998aac · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

RESUMO: verde 0 | proximo: certificação pelo Code e revisão pelo opus final NOVO | onde: app/ponto/tests/test_e4b_c5_sem_banco.py:415  
leis lidas: LEI-AKITA 1, 2, 5, 7, 9 e 11 (CLAUDE.md:8), HX-ADMIN-DECIDE-O-DIA (app/ponto/portas/celula.py:1035), corte CSF (app/docs/CORTES.md:522), escritor único (app/docs/GLOSSARIO.md:12).

A folga editada com `trabalhou` via admin conserva a decisão e o chamado fica aberto, sem nova cobrança. Na folga editada sem decisão humana, a cobrança indevida é lavrada por `lavrar_veredito` e o CSF baixa o chamado. O consumidor consulta a lavra gravada. (app/ponto/tests/test_e4b_c5_sem_banco.py:1003 e :1019, app/chamados/reconciliador.py:1639)

**RED-CERTO.** Os quatro testes falharam na base por asserção e voltaram a falhar com os respectivos mutantes. A rodada focada passou 81 testes. (app/ponto/tests/test_e4b_c5_sem_banco.py:415, app/mut_c21.json:1)

| Item | Mutante e motivo do RED |
|---|---|
| 1 | Retira o encaminhamento da cobrança legada a `lavrar_veredito`. O teste deixa de encontrar a lavra na saída do escritor. (app/ponto/services/cartorio.py:1934, app/ponto/tests/test_e4b_c5_sem_banco.py:1003) |
| 2 | Aceita as cobranças legadas sem consultar `classificar_dia`. O cartório passa a retratar com cobertura pendente, previsto positivo ou fora de vínculo. (app/ponto/services/cartorio.py:2190, app/ponto/tests/test_e4b_c5_sem_banco.py:1010) |
| 3 | Remove a precedência do admin na leitura. A ata legada volta a autorizar o consumidor a retratar. (app/ponto/supra_juiz.py:567, app/ponto/tests/test_e4b_c5_sem_banco.py:415) |
| 4 | Remove a guarda do admin no escritor. Surge `lavra_csf` no cenário da folga editada com `trabalhou`. (app/ponto/portas/celula.py:1127, app/ponto/tests/test_e4b_c5_sem_banco.py:1019) |

**Censo de chamadas**

| Função | Chamadores na base e destino |
|---|---|
| `lavrar_cobranca_da_folga` | A chamada em `app/ponto/services/cartorio.py:2188` foi retirada. A lavra entra junto com a ata por `lavrar_veredito`. (app/ponto/services/cartorio.py:1933, app/ponto/portas/celula.py:1097) |
| `relavrar_cobranca_da_folga` | As chamadas em `app/ponto/services/cartorio.py:1952` e `app/chamados/reconciliador.py:1640` foram retiradas. O cartório grava pelo escritor único e o consumidor pergunta ao CSF. (app/ponto/services/cartorio.py:1933, app/chamados/reconciliador.py:1639) |
| `_reescrita_da_folga_cobrada` | A chamada em `app/ponto/services/cartorio.py:1597` migrou para a consulta ao classificador com os insumos correntes. A chamada do relavrador em `app/ponto/services/cartorio.py:2186` saiu com ele. Os ramos normal e `nunca_bateu` consultam a mesma função. (app/ponto/services/cartorio.py:1324 e :1604) |
| `_lavra_da_cobranca` | Permanecem o reconciliador, o texto da retratação e `impedimento_csf`. Os três recebem primeiro a lavra humana. (app/chamados/reconciliador.py:1173, app/ponto/supra_juiz.py:567, :581 e :602) |

Os testes que carregavam os escritores antigos passaram a exercitar a porta canônica ou a preparar uma lavra já gravada. O consumidor conserva um espião para detectar a volta da relavra. As referências antigas dos mutantes c7 estão em literais. (app/ponto/tests/test_e4b_c5_sem_banco.py:310, :343, :795, :972, app/ponto/tests/test_e3_nb_impressao_memoria.py:175, app/ponto/tests/test_os6_turno_aberto_saida.py:298, app/chamados/tests/e4b_c7_mutantes.py:37, :45, :99 e :194)

A rodada ampliada teve 147 de 152 testes aprovados. Os cinco erros de importação também ocorreram na base. (app/chamados/tests/test_e4b_c4_tranca_memoria.py:145, app/chamados/tests/test_e4b_c4v14_memoria.py:51) Suite certificada, aprovação do opus final, produção, dinheiro e hash da exportada [nao verificado].

Entregues [msg_c21.txt](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-123246/app/msg_c21.txt:1) e [mut_c21.json](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-123246/app/mut_c21.json:1).

## 05/12 16:34 · sessao 3f730831af84 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: Code certifica RED-CERTO e suite e encaminha ao opus | onde: app/ponto/tests/test_premarcacao_sem_marcos.py:93  
leis lidas: L-085, L-087 e L-126 em `app/docs/LEIS.md:117,119,147`, perímetro em `CLAUDE.md:118–119` e aval DUAS-PARADAS-0512-1630 item 1 pelo brief.

A chamada direta apurou **420 min** com e sem geradora. No caso de seis marcas, houve uma substituição e nenhuma chave de intervalo em 25/10 às 02:00. A carga em lote manteve o período da véspera com **zero chamadas** a `_escalas_da_ata`. `app/ponto/tests/test_premarcacao_sem_marcos.py:93–183`

Os **39 testes** da sonda em memória passaram, com as asserções de f31 preservadas. Os **oito mutantes** falharam por asserção. A suíte Django real, o DIFF de dinheiro, a reversão e o hash da exportada ficam [nao verificado]. `app/ponto/tests/test_flip_auto_relogio.py:24–56`, `app/ponto/tests/test_premarcacao_sem_marcos.py:185–232`, `app/mut_f33.json:2`

Os mutantes novos retiram a recusa da chamada do motor, elevando o resultado a **660 min**. Ignoram a recusa no juiz, recriando a chave de **02:00**. Ou trocam a carga em lote por `_escalas_da_ata`, produzindo **uma chamada**. `app/ponto/motor_calculo_v2.py:664`, `app/ponto/juiz_batida.py:320`, `app/ponto/turnos.py:1600`

[Relatório com o diff integral do motor](/home/ronald/wt-codex-dia-da-batida-juiz-unico-132508/app/r.md) · [Mutantes](/home/ronald/wt-codex-dia-da-batida-juiz-unico-132508/app/mut_f33.json) · [Mensagem](/home/ronald/wt-codex-dia-da-batida-juiz-unico-132508/app/msg_f33.txt)

## 05/12 16:33 · sessao 5eafc44f623e · PAREI-ESTACIONA-SO-A-OBRA · censo · origem=Code

RESUMO: achado | proximo: ampliar o RED para cobrir a troca do topo e as travas simultaneas | onde: bin/hook_stop_fila1.py:1655
leis lidas: DUAS-PARADAS-0512-1630 item 3 (app/docs/PROMPTS.md:3540, app/docs/BACKLOG.md:1354), LEI-AKITA (CLAUDE.md:11), PARADA 1–3 (CLAUDE.md:168), PARADA 4–6 (.claude/skills/paradas-e-avais/SKILL.md:19), despacho (.claude/skills/fila-e-dossie/SKILL.md:25), Stop por aviso (app/docs/CORTES.md:634), RAIAS 3 (CLAUDE.md:196).

## LEITORES

- **Stop, `PAREI !` comum.** O ponto exato que devolve o turno pelo `!` é `main`, em `bin/hook_stop_fila1.py:1822–1823`. `_relato_parou` exige que a primeira linha útil do painel trave a obra apontada por `ORDEM-VIVA-TOPO` e que nenhum outro item ande segundo o BACKLOG. `_parei_do_em_curso` procura `!` em qualquer ponto da linha `PAREI:`, compara IDs inteiros e exclui CLEAR, COTA e SONDA. Com outra obra andável, o Stop registra o aviso para seguir a fila e encerra em silêncio. A fila pendente, por si, permite encerrar. `bin/hook_stop_fila1.py:462`, `bin/hook_stop_fila1.py:1655–1738`, `bin/hook_stop_fila1.py:1832–1851`, `bin/hook_stop_fila1.py:1882–1891`.
- **`lei:` só estaciona a obra por conduta.** O sítio exato é **PARADA item 3**, que manda publicar a pergunta e seguir o próximo item que independe dela. A regra de despacho manda pular a obra travada por lei. O Stop rejeita `lei:` na porta do `PAREI` e sua lista de andáveis lê a coluna de estado do BACKLOG. Uma linha `lei:` sozinha no RELATO não retira a obra da lista do hook. `CLAUDE.md:174–179`, `.claude/skills/fila-e-dossie/SKILL.md:25–29`, `bin/hook_stop_fila1.py:102`, `bin/hook_stop_fila1.py:178–187`, `bin/hook_stop_fila1.py:287–309`, `bin/hook_stop_fila1.py:1684–1700`.
- **Stop, outras formas.** `_topo` separa a faixa `censo-` da janela de duas linhas. `_esperando_com_prova` pode liberar o turno por censo literal com wrapper vivo da obra ou por `ESPERANDO:` com as provas declaradas válidas. Sem prova, deixa `NOPROVA` e segue a decisão de fila. `RESPONDIDA por … antes: PAREI:` fica fora da porta genérica pelo prefixo. `PAREI: ! CLEAR` tem porta própria no orçamento, com disparo, handoff e guardas. `_adia_clear` consulta o veredito do `PAREI` comum e, no PreToolUse, a declaração de espera para adiar o gatilho. `bin/hook_stop_fila1.py:516–553`, `bin/hook_stop_fila1.py:856–868`, `bin/hook_stop_fila1.py:914–943`, `bin/hook_stop_fila1.py:1360–1362`, `bin/hook_stop_fila1.py:1425–1478`, `bin/hook_stop_fila1.py:1546–1554`, `bin/hook_stop_fila1.py:1584–1595`, `bin/hook_stop_fila1.py:1687`, `bin/hook_stop_fila1.py:1827–1831`.
- **`disjuntor.py`.** No B3, `_pergunta_b3` lê `PAREI: ! <obra> | …` como trava ou pergunta de desenho, e `lei: <obra>` como pergunta de lei. Ambas abertas para a mesma obra impedem a soltura por desenho respondido. Uma `RESPONDIDA por` de desenho pode instruir essa soltura com aval válido e novo APROVA. O B3 retém o **merge da obra**. `_responde_parei_b3` também lê a forma `PAREI: ! <obra> B3` para reescrevê-la. No B4, `PAREI: ! COTA` com escada ativa e handoff novo libera o Stop. O escritor do censo relê a faixa para conferir a publicação, e o PreToolUse chama o orçamento do hook. `bin/disjuntor.py:840–852`, `bin/disjuntor.py:869`, `bin/disjuntor.py:910–928`, `bin/disjuntor.py:964–981`, `bin/disjuntor.py:997–1037`, `bin/disjuntor.py:1746–1774`, `bin/disjuntor.py:1882–1909`, `bin/disjuntor.py:2353–2359`, `bin/disjuntor.py:2491–2510`, `bin/disjuntor.py:347–351`, `bin/disjuntor.py:3431–3444`.
- **`rc_sem_colher.py`.** Lê a faixa do censo e só a primeira linha da janela. Um `PAREI:` comum, com ou sem `!`, cala `OBRA OCIOSA` apenas para o ID inteiro na trava antes do primeiro `|`, salvo `RESPONDIDA por`. Censo exige prova. `ESPERANDO:` provado cala a obra só quando as identidades medidas apontam uma única obra. `lei:` cru fica fora desse filtro. A lista `OBRA PARADA` vem de `PROXIMO.md` com trava já satisfeita, por outro caminho. `bin/rc_sem_colher.py:453–498`, `bin/rc_sem_colher.py:551–567`, `bin/rc_sem_colher.py:601–656`, `bin/rc_sem_colher.py:733–757`.
- **`handoff_sessao.sh`.** Lista até quatro linhas `PAREI`, `lei:` ou `!:` do bloco antes do primeiro `## `, reconhece citação e negrito e exibe DISCO à parte. Uma linha começada por `RESPONDIDA` fica fora desse recorte. Imprime separadamente se o `PAREI` trava o item em curso e se devolve o turno, pelos dois vereditos do hook. Exibe a prova de censo pela mesma função do Stop e a lista de travas pelo juiz do BACKLOG. `bin/handoff_sessao.sh:94–155`, `bin/handoff_sessao.sh:309–320`.
- **`alarme_sessao_ociosa.py`.** Nas primeiras 40 linhas, `PAREI:` comum com ou sem `!` silencia o alarme **da sessão inteira**, inclusive se outra obra estiver livre. Exclui DISCO e `RESPONDIDA` terminal e exige prova para `censo-`. `lei:` e `ESPERANDO:` puros ficam fora. O alarme não controla o Stop. `bin/alarme_sessao_ociosa.py:33–45`, `bin/alarme_sessao_ociosa.py:119–158`.
- **`disco_estado.py`.** Reconhece a própria linha de máquina `PAREI: ! DISCO-VIGIA` ou `AVISO:` para substituí-la ou removê-la. A inserção fica depois da segunda linha útil da janela do Stop/B3. `lei:` entra apenas na contagem de linhas úteis. `bin/disco_estado.py:378`, `bin/disco_estado.py:389–451`.
- **`.claude/` e consumidores indiretos.** `settings.json` liga Stop, PreToolUse e PreCompact aos leitores acima. SessionStart imprime o handoff gravado. As skills registram a conduta de despachar, baixar `RESPONDIDA` e preparar o handoff. `keepalive.sh` reconhece texto do tmux, e `backlog_estado.py` consulta o juiz do BACKLOG. `.claude/settings.json:3–68`, `.claude/skills/fila-e-dossie/SKILL.md:25–29`, `.claude/skills/paradas-e-avais/SKILL.md:47–49`, `.claude/skills/raias-e-pouso/SKILL.md:33–35`, `bin/keepalive.sh:5–8`, `bin/backlog_estado.py:56–67`.

**Selos de `bin/tests/`**

| Selo | Caso que fixa |
|---|---|
| `test_hook_parei_com_andavel.sh:40–61` | O261 em `!` com VARREDURA livre dá veredito de não devolver pelo PAREI. O recado manda seguir e conta uma andável. VARREDURA marcada em `!` no BACKLOG devolve. |
| `test_hook_parei_trava_o_item_em_curso.sh:52–76` | Export em `!` com O261 em curso fica fora da porta. `!` do próprio O261 com o restante travado libera. SONDA não vale como trava. |
| `test_hook_parei_casa_id_inteiro.sh:56–75` | O142 casa inteiro apesar de O1/O14, O1 congelado fica fora e `PAREI: … lei:` sem `!` não libera pela porta. |
| `test_hook_parei_so_lei.sh:42–76`, `test_hook_nao_cobra_congelado.sh:174–191` | Decisão técnica e lei caem no aviso. `!` da obra viva libera. Só registro fica fora da fila. A trava da congelada não cala a obra viva. |
| `test_hook_stop_saida_valida.sh:40–48`, `test_hook_stop_borda.sh:187–212`, `_saida_do_stop.sh:4–18` | Saída silenciosa por PAREI, motivo `o RELATO declara PAREI` e uma leitura do BACKLOG por Stop. O auxiliar expõe o aviso que também sai em silêncio. |
| `test_hook_le_o_marcador.sh:50`, `test_hook_nao_para_por_processo.sh:47–78`, `test_hook_nao_escreve_parei.sh:15–22` | Marcador com RELATO neutro, processo sozinho não serve de PAREI e o hook não sintetiza `PAREI: hook…`. |
| `test_hook_esperando_com_prova.sh:66–191`, `test_hook_esperando_com_prova.sh:192–251`, `test_censo_antes_da_vaga.sh:375–479`, `test_codex_pergunta.sh:420–422` | PID/arquivo provado versus prova ruim, censo com wrapper vivo versus morto ou de outra obra, efeito no alarme e handoff, escrita idempotente na faixa sem deslocar a janela e emissão de `ESPERANDO:` pelo wrapper. |
| `test_rc_sem_colher.sh:519–600`, `test_rc_sem_colher.sh:675–741` | Espera vinculada à obra, censo com e sem prova, ID inteiro antes do `\|`, outra obra, linha histórica ou respondida. |
| `test_handoff_sessao.sh:140–166`, `test_alarme_vigia_a_sessao.sh:23–24`, `test_disco_estado.sh:531–574` | Lei citada após 14 respondidas aparece no handoff. PAREI nomeado cala o alarme. DISCO aparece inteiro no handoff, preserva a janela e sozinho não cala o alarme. |
| `test_b3_solta_sozinho.sh:162–187`, `test_b3_solta_sozinho.sh:507–575`, `test_b3_solta_sozinho.sh:637–648` | Desenho respondido precisa de APROVA posterior. Lei aberta impede essa soltura. Rearme marca só a obra, é idempotente e deixa de calar o alarme. PreToolUse respeita a declaração de espera. |
| `test_disjuntor.sh:123–137`, `test_disjuntor.sh:376–389`, `test_disjuntor.sh:529–534`, `test_disjuntor.sh:1287–1316`, `test_orcamento_contexto.sh:187–245`, `test_orcamento_contexto.sh:346–359` | Pares de CLEAR e COTA com handoff, janela de B3, recusa de merge armado, expiração de CLEAR, exclusão do CLEAR genérico e adiamento do gatilho por espera provada ou PAREI comum que libera. |

## ESCRITORES

- **Sessão.** Publica `PAREI: ! <trava> | espera <quem>` ou `lei:` com a pergunta, marca a linha `RESPONDIDA por <aval/hora>` quando chega a resposta e retoma a obra. O topo mostra a baixa do `!` da DIA e o despacho da f33. A sessão também escreve as linhas de CLEAR/COTA pedidas pelos respectivos recados. `CLAUDE.md:168–179`, `.claude/skills/paradas-e-avais/SKILL.md:47–49`, `app/docs/RELATO.md:2–8`, `bin/hook_stop_fila1.py:1423–1424`, `bin/disjuntor.py:2508–2510`.
- **Scripts.** `disjuntor._parei_censo_no_relato` insere `PAREI: censo-<obra>` por `esteira_vigia.no_topo`, sob trava e sem duplicar. `rearma_b3` reescreve a linha B3 como `RESPONDIDA` após gravar o estado. `disco_estado.no_topo_disco` grava ou remove a linha de DISCO. `codex_pergunta.sh` emite `ESPERANDO:` no stderr, e o handoff grava `HANDOFF-SESSAO.md`. `bin/disjuntor.py:321–351`, `app/core/esteira_vigia.py:865–892`, `bin/disjuntor.py:1882–1909`, `bin/disjuntor.py:1957–1963`, `bin/disco_estado.py:407–451`, `bin/codex_pergunta.sh:1009`, `bin/handoff_sessao.sh:341–352`.

## DECISOES

- **Encaixe mínimo.** Mudar `_relato_parou` para consultar se sobrou obra despachável depois de aplicar as travas `!` e `lei:` **por ID de obra** à lista existente. Fazer `_parei_do_em_curso` e o recado consultarem a mesma identificação de travas. O marcador dá a prioridade, e mudar o marcador deixa a trava ligada ao ID original. Reusar `_casa_id_inteiro` e o classificador do topo, ler as declarações vigentes uma vez e excluir as respondidas. Aplicar o filtro ao despacho e ao veredito do Stop, preservando a lista de pertença que o disjuntor usa para exigir censo. Alterar PARADA item 1 no mesmo commit do hook, com o item 2 regendo o que exige `!`. `bin/hook_stop_fila1.py:117–124`, `bin/hook_stop_fila1.py:246–329`, `bin/hook_stop_fila1.py:544–553`, `bin/hook_stop_fila1.py:1655–1738`, `bin/disjuntor.py:2824–2835`, `bin/disjuntor.py:2935–2939`, `CLAUDE.md:168–175`, `app/docs/BACKLOG.md:1354`.
- **RED.** Estender `test_hook_parei_com_andavel.sh`. Com A no topo da fila e `PAREI: ! A`, B livre e C com `lei: C`, o resultado deve ter só B despachável. Mover `ORDEM-VIVA-TOPO` para B e conferir que A continua estacionada. O contra-exemplo põe B também em `!`, mantendo C em `lei:`. Deve devolver pelo caminho da fila toda estacionada, com o motivo na trilha. Ao marcar o `!` de A `RESPONDIDA`, só A volta a ficar despachável. Usar o veredito e a trilha como oráculos, pois o aviso também tem stdout vazio. Na sonda em memória, o código atual manteve A andável após mover o marcador e devolveu `False` para `_relato_parou` quando as demais travas estavam só no RELATO. `bin/tests/test_hook_parei_com_andavel.sh:25–61`, `bin/tests/_saida_do_stop.sh:4–18`, `bin/hook_stop_fila1.py:287–309`, `bin/hook_stop_fila1.py:1655–1669`, `bin/hook_stop_fila1.py:1882–1891`.
- **Alarme de sessão.** O leitor atual pode calar a cobrança global com uma só obra em `!`. Se o alarme tiver de cobrar as demais, o encaixe é consumir o mesmo veredito de andáveis, sem outro predicado. `bin/alarme_sessao_ociosa.py:33–45`, `bin/alarme_sessao_ociosa.py:138–158`, `CLAUDE.md:14–16`.
- **Verificação.** Censo por leitura e sonda em memória. Execução dos selos e correspondência da árvore ao hash informado [nao verificado].

perguntas de lei: 0

_10714 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
