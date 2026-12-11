# CODEX-ESTADO

> Ultima resposta processada: **10/12/2026 21:16** · publicado em **10/12/2026 21:17** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 10/12 21:16 · sessao d4e74bfb462e · CLAUDE-MD-LINHA-SUMIDA-1012 · leitura · origem=Code

RESUMO: vermelho | proximo: restaurar o literal CPUSET e regravar a referencia pelo escritor com a regra vigente do laudo | onde: bin/tests/claude_md_linhas.ref:330

No `main` `0cf69a849`, reproduzi em fluxo `LINHA DE LEI SUMIDA: 2`. O selo tira o espaço em branco do fim da linha, preserva a indentação inicial e calcula o SHA-256 sem a quebra de linha. A `.ref` de linhas guarda apenas o hash. Consultei o histórico com `git log -p` e recalculei os dois literais com `_linhas` do próprio selo. O relatório segue aqui em modo somente leitura, pois o script completo cria arquivos temporários. `bin/tests/claude_md_linhas.ref:330`, `bin/tests/claude_md_linhas.ref:458`, `bin/tests/test_claude_md_regras_preservadas.sh:122`, `bin/tests/test_claude_md_regras_preservadas.sh:135`, `bin/tests/test_claude_md_regras_preservadas.sh:147`.

## 1. Literais recuperados e o que mudou

**`61039ffe69168f16abf1cd553354c5841e76203c052ca3db146f1776d8c1669d` — recibo `APROVA-DIFF`, com cinco espaços iniciais.** O literal apareceu em `d2899eec3:CLAUDE.md:394`, pousou no `main` em `c8fe9d364:CLAUDE.md:394` e migrou intacto para `f10f329c0:.claude/skills/codex-e-agentes/SKILL.md:29`. O hash foi congelado em `a4bfb3cc5:bin/tests/claude_md_linhas.ref:305` e entrou no `main` em `f10f329c0:bin/tests/claude_md_linhas.ref:307`.

O commit `6face2de7` substituiu o literal na própria skill. O merge `cf96c8a8f` levou a alteração ao `main`. É o caso **(a) quanto à alteração do texto**, com a regra viva no mesmo lugar. O aval restringiu o recibo ao laudo do verificador final da própria obra. `6face2de7^:.claude/skills/codex-e-agentes/SKILL.md:29`, `cf96c8a8f:.claude/skills/codex-e-agentes/SKILL.md:29`, `app/docs/PROMPTS.md:3647`, `bin/disjuntor.py:2649`.

```diff
-     migrations so commita com `APROVA-DIFF <OBRA> guardado=<sha256>` num arquivo de `logs/<OBRA>/final/` de CADA obra declarada [nao verificado]
+     migrations so commita com `APROVA-DIFF <OBRA> guardado=<sha256>` num `logs/<OBRA>/final/laudo_*.md` de CADA obra declarada (so laudo_*.md conta como recibo, e so o verificador final da propria obra o grava) [nao verificado]
```

**`8d6056b022519272fa8aa2b4055f0eea545242dd920b6ae0983144479524182f` — regra `CPUSET`.** O literal apareceu em `6c246c14d:CLAUDE.md:87` e migrou intacto para `f10f329c0:.claude/skills/infra-operacional/SKILL.md:14`. O hash foi congelado em `a4bfb3cc5:bin/tests/claude_md_linhas.ref:421` e entrou no `main` em `f10f329c0:bin/tests/claude_md_linhas.ref:421`. Este é o texto de `7223f3026^:.claude/skills/infra-operacional/SKILL.md:14`.

```text
- CPUSET (corte Ronald 22/09, "teste nunca rouba CPU do cliente"), fonte unica `bin/recursos.sh`: vCPU 0-3 PRODUCAO, vCPU 4-7 TESTE (juliani_db_test, sombra_db e todo `docker run` de suite pelo $TESTE_DOCKER). Selos `test_recursos_sourced.sh`, `test_ensaio_fora_do_postgres_de_prod.sh`.
```

O diff de `7223f3026` anexou `CERCA-DO-DEV` após o ponto final da linha, com `AllowedCPUs=4-7` para `user-1001.slice` e `cron.service`. `d426b1a14` anexou `CERCA DE MEMORIA` à mesma linha, com `MemoryHigh=10G MemoryMax=11G`. O literal antigo permanece inteiro como prefixo na linha 14. É o caso **(a) quanto à alteração do texto**, com a regra viva no mesmo lugar. A lápide 61 registra a migração anterior do Postgres do ensaio. `7223f3026:.claude/skills/infra-operacional/SKILL.md:14`, `d426b1a14:.claude/skills/infra-operacional/SKILL.md:14`, `app/docs/PROMPTS.md:3584`, `app/docs/PROMPTS.md:3643`, `app/docs/LAPIDES.md:677`.

## 2. Desde quando e por que o pre-push deixou passar [nao verificado]

- **Vermelho atual desde `7223f3026`, em 06/12 às 14:37:23 −03.** No primeiro pai `27d20f3da`, zero faltas. Em `7223f3026`, uma falta, `8d6056…`. Em `cf96c8a8f`, em 10/12 às 18:34:35 −03, entrou `61039…` e o total subiu a dois, como em `0cf69a849`. `.git/logs/refs/heads/main:4132`, `.git/logs/refs/heads/main:4635`, `.git/logs/refs/heads/main:4637`, `bin/tests/test_claude_md_regras_preservadas.sh:125`.
- **Primeiro vermelho histórico em `25e4a4475`, em 03/12 às 02:13:05 −03.** Eram dois outros hashes, de `fila-e-dossie`, regularizados em `36b2c9eb1`. O episódio de `791a99c41`, que entrou pelo merge `e4dc3c948`, também envolvia outros hashes e foi regularizado em `cef444531`. `.git/logs/refs/heads/main:2912`, `app/docs/RELATO.md:3597`, `app/docs/RELATO.md:3256`, `app/docs/RELATO.md:7716`, `app/docs/RELATO.md:7769`.
- **O pre-push chama selos específicos. A régua é que percorre `bin/tests/test_*.sh`**, incluindo este selo. O `origin/main` registrado localmente está em `719b74cfe`, no push de 04/12, anterior às duas regressões atuais. Tentativa posterior de push ou bypass do hook [nao verificado]. `bin/pre-push.sh:12`, `bin/pre-push.sh:38`, `bin/regua.sh:134`, `.git/logs/refs/remotes/origin/main:953`, `app/docs/RELATO.md:8427`.

## 3. Cura pela origem

1. **CPUSET:** restaurar a linha literal na própria `infra-operacional` e pôr os textos das duas cercas em itens separados no mesmo bloco. A tabela ONDE MORA aponta a seção de INFRA para essa skill. A regra continua aplicada pelos valores `0-3` e `4-7` de `bin/recursos.sh` e pela montagem de `TESTE_DOCKER`. `CLAUDE.md:100`, `.claude/skills/infra-operacional/SKILL.md:14`, `bin/recursos.sh:40`, `bin/recursos.sh:81`.
2. **APROVA-DIFF:** manter a redação vigente na `codex-e-agentes` e atualizar a `.ref` com **`bash bin/tests/test_claude_md_regras_preservadas.sh --escrever-linhas`**. O leitor filtra `laudo_*.md`, confere a identidade do recibo e exige o digest para cada obra declarada. A escrita é restrita ao verificador final da própria obra. O SHA da linha vigente começa com `f718f5ffe1a2`. `CLAUDE.md:111`, `.claude/skills/codex-e-agentes/SKILL.md:29`, `bin/disjuntor.py:2514`, `bin/disjuntor.py:2548`, `bin/disjuntor.py:2649`, `bin/tests/test_claude_md_regras_preservadas.sh:119`, `bin/tests/test_claude_md_regras_preservadas.sh:138`.

Na simulação em memória com as cercas em dois itens separados, o escritor integral passaria de 790 para 804 entradas. Preservaria `8d6056…`, retiraria apenas `61039…` da referência anterior e acrescentaria 15 ocorrências. Esse é o diff a conferir no commit da cura antes de rodar o selo completo. `bin/tests/claude_md_linhas.ref:330`, `bin/tests/claude_md_linhas.ref:458`, `bin/tests/test_claude_md_regras_preservadas.sh:122`, `bin/tests/test_claude_md_regras_preservadas.sh:138`, `CLAUDE.md:251`.

## 10/12 21:15 · sessao 01e29ae1f035 · - · - · origem=Ronald (tmux)

- O vermelho atual começou em `7223f3026`, em 06/12 às 14:37:23 −03. Rodei `_julgar_linhas` do próprio selo em fluxo, sem temporários. `27d20f3da` deu rc 0, `7223f3026` e `3a19d37ec` deram rc 1 com uma falta, `cf96c8a8f` e `0cf69a849` deram rc 1 com duas. Fontes `bin/tests/test_claude_md_regras_preservadas.sh:122-129`, `.git/logs/refs/heads/main:4132`, `:4635`, `:4637`. O primeiro vermelho histórico da cobrança 7 foi `25e4a4475`, em 03/12 às 02:13:05, curado por `36b2c9eb1`. Fontes `.git/logs/refs/heads/main:2912`, `app/docs/RELATO.md:3597`.
- O pre-push só chama selos explícitos e o arsenal Django do `app/` do commit. O loop `bin/tests/test_*.sh` está na régua. Fontes `bin/pre-push.sh:12-19`, `:35-42`, `:142-145`, `:184-200`, `bin/regua.sh:134-145`. O ref local `origin/main` registrado termina em `719b74cfe`, anterior aos dois commits. Fontes `.git/logs/refs/remotes/origin/main:953`, `app/docs/RELATO.md:8427`. Tentativa de push posterior [nao verificado].
- Os hashes entraram no `.ref` em `a4bfb3cc5:bin/tests/claude_md_linhas.ref:305` e `:421`. O merge `f10f329c0` os pôs no main em `bin/tests/claude_md_linhas.ref:307` e `:421`. O histórico dos literais começa em `d2899eec3:CLAUDE.md:394` para o recibo e `6c246c14d:CLAUDE.md:87` para CPUSET. A migração literal para as skills veio em `f9bbaf444:.claude/skills/codex-e-agentes/SKILL.md:29` e `f9bbaf444:.claude/skills/infra-operacional/SKILL.md:14`, mergeada por `f10f329c0`.
- Cura pela origem. Dividir CPUSET e CERCA-DO-DEV em duas linhas preserva o literal e o acréscimo avalizado. Fontes `CLAUDE.md:100`, `.claude/skills/infra-operacional/SKILL.md:14`, `app/docs/PROMPTS.md:3584`, `app/docs/INFRA.md:10-19`. Manter a restrição de recibo ao laudo do verificador e regravar a referência pelo escritor `bash bin/tests/test_claude_md_regras_preservadas.sh --escrever-linhas`. Fontes `CLAUDE.md:111`, `.claude/skills/codex-e-agentes/SKILL.md:29-31`, `app/docs/PROMPTS.md:3647`, `bin/disjuntor.py:2506-2514`, `:3678`, `bin/tests/test_claude_md_regras_preservadas.sh:119-123`, `:131-139`. A simulação em memória após a divisão dá 803 entradas, com 14 adições e apenas a remoção de `61039ffe…` da referência antiga. Fontes `.claude/skills/infra-operacional/SKILL.md:14`, `bin/tests/claude_md_linhas.ref:330`, `:458`, `bin/tests/test_claude_md_regras_preservadas.sh:122-123`.

## 10/12 21:14 · sessao b5954deea5a2 · - · - · origem=Ronald (tmux)

O SHA `61039ffe69168f16abf1cd553354c5841e76203c052ca3db146f1776d8c1669d` veio desta linha, com cinco espaços iniciais. Recalculei com a normalização do selo. `6face2de7^:.claude/skills/codex-e-agentes/SKILL.md:29`, `0cf69a849:bin/tests/claude_md_linhas.ref:330`, `bin/tests/test_claude_md_regras_preservadas.sh:122`.

```text
     migrations so commita com `APROVA-DIFF <OBRA> guardado=<sha256>` num arquivo de `logs/<OBRA>/final/` de CADA obra declarada [nao verificado]
```

A regra entrou em `c8fe9d364:CLAUDE.md:394` e migrou literalmente para `f10f329c0:.claude/skills/codex-e-agentes/SKILL.md:29`. O hash entrou na `.ref` em `a4bfb3cc5:bin/tests/claude_md_linhas.ref:305` e chegou ao main em `f10f329c0:bin/tests/claude_md_linhas.ref:307`.

O literal saiu no ramo `6face2de708bf4d108a9c12162f8816c93ffde82`, de 10/12 às 10:22:06, e do main no merge `cf96c8a8f15993e1b2d158a6b125efda249dde30`, às 18:34:35. A redação mudou no mesmo lugar, com a regra viva e mais restrita. `6face2de7:.claude/skills/codex-e-agentes/SKILL.md:29`, `cf96c8a8f:.claude/skills/codex-e-agentes/SKILL.md:29`, `CLAUDE.md:111`.

```diff
-     migrations so commita com `APROVA-DIFF <OBRA> guardado=<sha256>` num arquivo de `logs/<OBRA>/final/` de CADA obra declarada [nao verificado]
+     migrations so commita com `APROVA-DIFF <OBRA> guardado=<sha256>` num `logs/<OBRA>/final/laudo_*.md` de CADA obra declarada (so laudo_*.md conta como recibo, e so o verificador final da propria obra o grava) [nao verificado]
```

O aval da redação restritiva consta em `app/docs/PROMPTS.md:3647`. O disjuntor verifica nome de laudo e identidade da obra no recibo, exige o digest de cada obra declarada e só permite a escrita pelo verificador final da própria obra. Cabe regerar a `.ref` com `bash bin/tests/test_claude_md_regras_preservadas.sh --escrever-linhas`. O SHA novo é `f718f5ffe1a2d3cf75f9266131ad4cee831f27b260613e9e907663446865ae86`. A simulação em memória para a árvore inteira passou de 790 para 802 entradas, com os dois hashes antigos a menos e 14 entradas a mais. `bin/disjuntor.py:2514`, `bin/disjuntor.py:2524`, `bin/disjuntor.py:2548`, `bin/disjuntor.py:2649`, `bin/tests/test_claude_md_regras_preservadas.sh:120`, `bin/tests/test_claude_md_regras_preservadas.sh:138`.

A primeira quebra histórica da cobrança de linhas no main foi `25e4a44751c9af041dc07cdbd4ca7259bdc12917`, em 03/12 às 02:13:05, por duas linhas de `fila-e-dossie`. A sequência vermelha atual começou em `7223f3026161c217dd76c26e6878c33d409b823c`, em 06/12 às 14:37:23, com a linha de CPUSET. O merge `cf96c8a8f` acrescentou a falha do recibo. `25e4a4475:.claude/skills/fila-e-dossie/SKILL.md:20`, `25e4a4475:.claude/skills/fila-e-dossie/SKILL.md:32`, `25e4a4475:bin/tests/claude_md_linhas.ref:469`, `25e4a4475:bin/tests/claude_md_linhas.ref:513`, `7223f3026:.claude/skills/infra-operacional/SKILL.md:14`, `cf96c8a8f:.claude/skills/codex-e-agentes/SKILL.md:29`.

## 10/12 21:13 · sessao b8c0fe131546 · HOOK-STOP-9G-1012-1335 · leitura · origem=Code

RESUMO: verde | bloqueia 0 | proximo: Opus construtor na fila normal | onde: bin/disjuntor.py:2583

**CONFERE — item (5) do `BLOCO-CONFERIDO-1012-2110`.** A cópia indicada como `main` já contém a porta do laudo e o juiz `_b3_passo`, usado tanto pelo B3 quanto pela porta. O leitor único com teto é o trabalho autorizado. O censo abaixo inclui a porta e os caminhos integrais que precisam entrar nessa unificação. A liberação do B3 em produção e o hash por metadados Git estão **[nao verificado]**. A conferência foi entregue em texto, sem gravar `r.md`. `x_aval.txt:1`, `bin/disjuntor.py:709–721,748–761,2583–2599,2649–2654`

## (a) Transcripts Claude em `bin/` e `app/`

| Leitor | Teto de bytes ou linhas na cópia do main | Cursor persistido |
|---|---|---|
| `agentes_sem_entrega`, sessão principal | **Sem teto.** `fh.read()` inteiro, depois busca lançamentos e entregas. | Não. `bin/disjuntor.py:487–503` |
| `medir_b1`, transcript do agente | **Sem teto.** `fh.read()` inteiro, depois `splitlines()`. | Não. `b1_do_agente` guarda horário, disparo e motivo da medição. `bin/disjuntor.py:534–565,585–607` |
| `_veredito_e_obra` → `_linhas`, B3 sem estado de leitura | **Sem teto.** Itera desde o começo. Pode sair cedo ao identificar agente fora do B3. | Não. `bin/disjuntor.py:463–471,709–721,741–760,1340–1349` |
| `_veredito_incremental` → `_b3_le_arquivo`, B3 com estado | **Sem teto.** Faz `seek(pos)` e itera o restante. A guarda de 1.024 bytes valida a posição e o limite de três sessões restringe o estado guardado. | **Sim.** `b3_leitura` guarda posição e resumo por arquivo até o último `\n`. A cauda incompleta só entra no resultado daquela leitura. `bin/disjuntor.py:725–733,857–942,1741–1755,1910–1925` |
| `_final_do_agente` → `_linhas`, porta do laudo | **Sem teto.** Abre o transcript do próprio agente e procura o primeiro `user`. Pode chegar ao EOF. A porta compara a obra lida com a do laudo. | Não. `bin/disjuntor.py:463–471,2583–2599,2649–2654,3678–3680` |
| `ultima_fala`, usada por `ultima_humana`, `modelo_da_sessao` e `janela_ausente` | **Cauda nominal de 4 MiB.** Posiciona pelo EOF observado e usa `read()` sem tamanho, que pode incluir bytes anexados depois. | Não. `bin/disjuntor.py:2729–2742,2771–2774,3414–3418`, `bin/orcamento_contexto.py:95–104` |
| `_cache_do_dia`, sessões principais e subagentes | **Sem teto por arquivo.** Seleciona pelo `mtime`, varre em fluxo e filtra pela data dos registros. | Não. `bin/disjuntor.py:3814–3845,3926` |
| `_agentes_24h`, transcripts dos subagentes | **Sem teto.** Filtra os `.meta.json` por `mtime` e lê o transcript até a primeira linha com `"api-request"` ou até EOF. | Não. `bin/disjuntor.py:4105–4124` |
| `medir_contexto`, sessão principal | **Cauda nominal de 4 MiB.** Posiciona pelo tamanho observado e usa `read()` até EOF. Um append pode ampliar a leitura. | Não. `bin/orcamento_contexto.py:64–65,114–137` |
| `inicio_do_transcript`, sessão principal | **Sem teto.** Itera até o primeiro registro com `timestamp` ou até EOF. | Não. `bin/orcamento_contexto.py:161–174,352–359` |
| `_ler_transcript`, chamado por `piso_do_ciclo` e `semear_pisos` | **Sem teto.** Percorre o arquivo inteiro e acumula os registros numa lista. A semeadura seleciona arquivos por `mtime` e filtra os pisos por data depois da leitura. | Não. `bin/orcamento_contexto.py:265–275,303–340,426–434` |
| `gerar_sessao.acoes`, sessão principal mais recente | **Sem teto.** Itera o arquivo inteiro. A janela de horas filtra registros durante a leitura. `relato.sh` chama o leitor e o timer indica cinco minutos. | Não. `bin/gerar_sessao.py:33–35,45–76,79–99`, `bin/relato.sh:57`, `bin/hasner-relato.timer:6` |

`hook_stop_fila1.py` recebe `transcript_path` e delega as leituras de agentes, piso, contexto, ausência, B3 e B4 aos leitores acima. `alarme_sessao_ociosa._transcript` consulta nomes e `mtime`. `dir_subagentes` monta o caminho e `_meta` abre o `.meta.json` lateral. `bin/hook_stop_fila1.py:1197–1207,1341–1372,1622–1641,1764–1770`, `bin/alarme_sessao_ociosa.py:48–63`, `bin/disjuntor.py:456–484`

Os selos também leem fixtures Claude. As leituras diretas integrais, sem cursor, estão no preparo de casos de modelo, disjuntor, orçamento e B3. A porta tem casos próprios para obra alheia, transcript ilegível e ausência de `user`. `bin/tests/test_agente_no_modelo.sh:56–61`, `bin/tests/test_disjuntor.sh:87–98,190–213`, `bin/tests/test_orcamento_contexto.sh:55–88,537–543,608–621,676–692`, `bin/tests/test_b3_solta_sozinho.sh:1411–1417,1454–1467`, `bin/tests/test_verificador_grava_so_laudo.sh:40–51`

## (b) JSONL de sessão e de chamada do Codex

| Fonte | Leitor |
|---|---|
| `~/.codex/sessions` | `ler_semanal`, `leituras_semanais`, `tokens_por_papel`. `bin/codex_limite_estado.py:99–124,131–162,185–213` |
| `~/.codex/sessions` | `gerar_codex_estado.respostas`, acionado por `codex_estado.sh`. `bin/gerar_codex_estado.py:77–104,162–165`, `bin/codex_estado.sh:15,25–26,69–70` |
| `~/.codex/sessions`, metadados | `medir_codex_sessions`. `bin/retencao_disco.py:343–355` |
| JSONL de eventos do wrapper Codex | `codex_pergunta.sh`, buscas de `thread_id` e de erros. A prova de chamada real também lê esse JSONL. `bin/codex_pergunta.sh:995–1005,1144–1150,1169`, `bin/tests/prova_codex_pergunta_real.sh:214–230` |

## (c) Logs operacionais JSONL

| Fonte | Leitor |
|---|---|
| Corridas de cron, `placar.jsonl` | `crons_duracao.main`, `pipeline_placar.medidos`, `crons_quebrados`. `bin/crons_duracao.py:54–73`, `app/core/management/commands/pipeline_placar.py:54–82`, `app/core/services/crons_quebrados.py:20–35` |
| CPU e esperas de sombra | `cpu_prod.sh --contador`, `esperas_longas_hoje`. `bin/cpu_prod.sh:49–57`, `bin/sombra_trava.sh:42–61` |
| Eventos da esteira e histórico do vigia | `esteira.ler`, `esteira_vigia._ultima_atividade` e as chamadas do placar. `app/config/esteira.py:22–36`, `app/core/esteira_vigia.py:108–114,708–714`, `bin/placar_code.sh:518,534` |
| Lotes | `integrador_lote._lotes`. `app/core/integrador_lote.py:223–239` |
| Registros de reversão de férias e de ponto | `realinhar_concedidos_ferias._ler_registro` e o ramo `--reverter` de `rederivar_minutos_h06_comp11`. `app/ferias/management/commands/realinhar_concedidos_ferias.py:44–60`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:220–222` |
| Registros de férias em selos | Leitura do `.aplicado.jsonl` e da trilha de vinculação de ausências. `app/ferias/test_hj090_um_juiz.py:184–188`, `app/ponto/tests/test_hj091_ferias_derivadas.py:767–773` |

## Cursor e identidade do código

- **Main — um cursor próprio do B3 e uma regra de identidade de código.** `_b3_codigo` calcula SHA-256 do `disjuntor.py` inteiro, reduz a 16 hexadecimais e invalida a leitura da sessão se `cod` mudou. Dispositivo, inode, tamanho, fronteira de linha, hash da cauda anterior à posição e selo da entrada validam a retomada do arquivo. `mtime` seleciona insumos no cache diário, no censo de agentes, na semeadura e no RELATO de sessão. `bin/disjuntor.py:811–826,857–882,929–942,3820–3825,4109–4116`, `bin/orcamento_contexto.py:325–331`, `bin/gerar_sessao.py:33–35`
- **`a78af99f9` — as funções `_cursor_le`, `_cursor_guarda` e `_cursor_cod` estão nessa cópia.** Ali há **duas** regras de identidade. O B3 conserva o SHA do arquivo inteiro. Agentes, B1 e piso usam SHA do bytecode, nomes e constantes das funções passadas, sem percorrer as funções chamadas. O teto nominal de 128 MiB admite uma linha maior por `readline()` sem limite. Após truncamento no mesmo inode, a gravação também pode conservar a posição antiga que a retomada acabou de rejeitar. São achados da cópia anterior. `a78af99f9/bin/disjuntor.py:531–533,626–629,900–904,1030–1062,1071–1095,1115–1128`, `a78af99f9/bin/orcamento_contexto.py:346–352`
- **A unificação dispensa juiz novo.** A identidade decide se o resumo pode ser reaproveitado. A interpretação de verificador final e obra já é compartilhada em `_b3_passo`. O leitor pode aplicar uma regra de identidade que cubra o código que interpreta os registros, inclusive o de piso em `orcamento_contexto.py`, preservando as decisões existentes. `x_aval.txt:1`, `bin/disjuntor.py:748–767,822–826,929–935,2583–2599`, `bin/orcamento_contexto.py:260–315`

## Contenção e veredito

**A obra dispensa alteração na contenção.** O anexo e o V3 registram `prlimit --as=4294967296` no Stop global e `~/cerca_hook.sh` no PreToolUse. A configuração versionada chama os dois programas diretamente. A configuração efetivamente carregada e o limite efetivo do slice estão **[nao verificado]**. A proibição anterior de mexer nas cercas antes do pouso vale para esta volta. `~/.claude/settings.json:14`, `~/cerca_hook.sh:2–6`, `.claude/settings.json:9,68`, `app/docs/PROMPTS.md:3662–3663`, `app/docs/INFRA.md:20–25`

**Veredito final — CONFERE no item (5).** O aval substitui o anterior, pede o censo antes do construtor e nomeia o main com a porta do laudo. O leitor da porta está no censo. O escape do teto em `a78af99f9:bin/disjuntor.py:1092` é um achado da implementação anterior a considerar na construção. O item (5) mantém as proibições de juiz ou constante nova, default fora do juiz e alteração da `GUARDA_COMPETENCIA`. `x_aval.txt:1`, `bin/disjuntor.py:2583–2599`, `a78af99f9/bin/disjuntor.py:1077–1095`, `app/ponto/services/fechamento.py:39`

**Arquivos previstos para o Opus construtor.** `bin/disjuntor.py`, `bin/orcamento_contexto.py` e `bin/gerar_sessao.py` concentram os leitores. `bin/hook_stop_fila1.py` entra se a integração exigir adaptar como o Stop recebe leitura parcial. Os selos diretamente ligados são `bin/tests/test_disjuntor.sh`, `bin/tests/test_b3_solta_sozinho.sh`, `bin/tests/test_orcamento_contexto.sh` e `bin/tests/test_verificador_grava_so_laudo.sh`. A presença de `bin/disjuntor.py` na PETREA confirma Opus construtor e Opus final completo. O item (5) não prevê alteração em `app/ponto/motor_calculo_v2.py`. `bin/disjuntor.py:463–503,885–920,2583–2599`, `bin/orcamento_contexto.py:114–174,265–340`, `bin/gerar_sessao.py:45–76`, `bin/hook_stop_fila1.py:1197–1207,1622–1641`, `bin/tests/test_disjuntor.sh:1844–1854`, `bin/tests/test_b3_solta_sozinho.sh:1449–1469`, `bin/tests/test_orcamento_contexto.sh:608–624`, `bin/tests/test_verificador_grava_so_laudo.sh:40–51`, `bin/codex_pergunta.sh:293–302`, `CLAUDE.md:239–246`, `x_aval.txt:1`

## 10/12 21:13 · sessao f23bb02612a9 · SAIDA-NOTURNA-NO-DIA-CERTO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: serializar chamados/juizes.py com ATELA e abrir o construtor pelos RED D1–D3 | onde: app/docs/RELATO.md:14

**SAIDA-NOTURNA-NO-DIA-CERTO · Dossiê antes do construtor · MÃO ÚNICA.** O aval de 12/11 consta na cópia. A espera do dossiê de 04/12 caiu com o pouso da DIA c25. A trava identificada agora é de arquivo em comum com ATELA, com 0 perguntas de lei próprias. `app/docs/PROMPTS.md:2161` · `app/docs/RELATO.md:14,1222–1232,3140` · `.claude/skills/fila-e-dossie/SKILL.md:32–35`
**Base da leitura.** Cópia fornecida como `0cf69a849`. SHA e ancestralidade verificados pelo Git [nao verificado]. Os cinco `PROXIMO.md` pedidos e o estado operacional posterior aos registros da cópia [nao verificado].

### (a) Mapa curto e delta de 04/12

- **D1 persiste.** O molde `orfao_14h` pergunta pela saída no dia `{data}`. O emissor já obtém D pelo juiz do turno da batida de origem e interpola esse mesmo D no texto. `_nascer` lê a célula de D, reaproveita a canônica sem atualizar o texto ou insere pelos `**campos`. A DIA c25 consolidou a leitura de D nas portas da batida, e o erro segue no texto emitido. `app/chamados/catalogo/perguntas.py:49` · `app/chamados/services/disputa_emissao.py:1214–1228,1243–1259` · `app/chamados/models.py:3423–3437,3525–3546` · `app/api/views.py:620–645` · `app/docs/RELATO.md:1232`
- **D2 persiste.** `_carimbar_recusa` transforma `COLISAO` em `fato_ocupado` quando o carimbo está vazio, pela porta de identidade. A via ainda pertence a `VIAS_DE_IDENTIDADE` e `VIAS_SEM_TESTEMUNHA`. A lâmpada já existe: `fato_do_marco_no_espelho` associa `orfao_14h` a `S/hf`, cruza DNA com a ata por hora e tipo e retorna `True`, `False` ou `None`. A guarda de paridade já exige a lâmpada. A colisão entre metades que voltam no rollback já tem tratamento próprio. `app/chamados/services/materializacao.py:1651–1680,1725–1749,1900–1924` · `app/chamados/models.py:3027,4514–4519` · `app/chamados/juizes.py:1027–1085`
- **D3 persiste.** A seleção da relavra exclui a via por identidade. Mesmo admitida na seleção, a validada legada para no degrau 0 do C6. A relavra genérica tira só o carimbo. O escritor corretivo agora também fotografa a validação que existe apenas na sequência de decisões. `app/chamados/services/relavra_via.py:171–184,233–252` · `app/chamados/juizes.py:1577–1588` · `app/chamados/services/disputa_emissao.py:1684–1718`
- **Dado raspado do anexo v1.** #51467, col999, chamado #35697, turno 28/10/2026, texto com 28/10, resposta 19:00, colisão com E 18:55 e saída apagada. #56641, resposta 19:00 para escala 19:00–07:00, sem materialização na sonda. Estado atual, competência, alcance e reprodução literal pela porta de hoje [nao verificado]. `app/docs/BACKLOG.md:2581` · `app/docs/PROMPTS.md:2161`

### (b) Censo fechado na cópia

- **Método.** `git grep --no-index -n -w` por classe, campo, constantes, literais e acessores, com conferência de `_PD`/`PD`, repasses, templates e reflexão. `.git` e índice [nao verificado]. `app/chamados/management/commands/auditar_invariantes_chamados.py:195–209,468,509` · `app/chamados/services/apresentacao_resposta.py:8–15` · `app/chamados/services/foto_e4b.py:258–263`
- **Texto, 1 sítio produtivo de persistência, 7 entradas.** Campo e inserção em `app/chamados/models.py:2939,3543–3546`. Entradas em `app/chamados/services/disputa_emissao.py:450,457,855,1386` · `app/chamados/services/declaracao_texto.py:404,702` · `app/chamados/services/acoes_disputa.py:274`. Os dois moldes de saída estão em `app/chamados/catalogo/perguntas.py:49` e `app/chamados/models.py:4347`.
- **8 interpolações, mesma contagem da v1.** Contexto ou grade em `app/chamados/catalogo/query.py:55–66`, chamado por `app/chamados/services/disputa_emissao.py:355,364`. As outras estão em `app/chamados/services/disputa_emissao.py:894,1166,1220,1258` · `app/chamados/services/declaracao_texto.py:402,700`.
- **23 leituras diretas, eram 21.** As duas adicionais no censo são as opções do Resolver, repassadas ao calendário. `app/colaboradores/services/calendario.py:121,136` · `app/templates/ponto/partials/_veredito_dia.html:11`
- **App web, Central e gestão.** `app/templates/chamados/partials/_card_atendimento.html:93,184` · `app/templates/chamados/partials/_pergunta_card.html:33` · `app/templates/chamados/partials/_lote_preview.html:25` · `app/templates/chamados/disputa_admin.html:27` · `app/templates/colaboradores/partials/painel_colaborador.html:202` · `app/chamados/views_cobrar.py:311`.
- **Modal, API, canal e serviços.** `app/templates/chamados/partials/modal_fio.html:163,482` (482 repassa a cópia) · `app/chamados/templatetags/chamados_extras.py:11` · `app/chamados/services/explicador.py:99` · `app/api/views.py:1138,2512` · `app/api/views_mensageria.py:567` · `app/chamados/canal.py:83` · `app/ponto/services/dia_do_colab.py:71` · `app/chamados/models.py:4328`.
- **Trilha, PDF e instrumentos.** PDF lê `FollowupChamado.conteudo`, alimentado pelas cópias do texto em resposta e validação. Leitores diretos de comando: smoke, auditoria e cura de limbo. A foto E4B lê por reflexão e a máscara pode reescrever na cópia da sombra. `app/relatorios/pdf_chamados.py:135–149` · `app/chamados/services/disputa_emissao.py:1607` · `app/chamados/services/validacao.py:1039` · `app/chamados/management/commands/smoke_chamados.py:108` · `app/chamados/management/commands/auditar_disputas.py:74` · `app/chamados/management/commands/curar_perguntas_em_limbo.py:33` · `app/chamados/services/foto_e4b.py:258–284` · `bin/sombra_regras_pessoais.py:85` · `bin/sombra_mascara_pessoal.py:44–64` · `bin/sombra_selo_pessoal.py:74`.
- **`VIA_FATO_OCUPADO`, mesma origem produtiva da v1.** Definição, choice e listas no modelo. `_carimbar_recusa` é o escritor, por `carimbar_identidade` → `_escrever_carimbo`. As chamadas vêm da unidade de materialização, da validação do par e do passivo. A relavra de via tem universo próprio de `declaracao` e `completude_turno`. `app/chamados/models.py:3004,3027,3051,3646–3648,3779–3812,4519` · `app/chamados/services/materializacao.py:1511,1675,1916,2156,2254` · `app/chamados/services/validacao.py:699` · `app/chamados/services/passivo_validado.py:648` · `app/chamados/services/relavra_via.py:76–77,148–157`
- **Leitores da via.** Recibo lê `_VIAS_DE_RECUSA`, consumido por explicador, fio, tag e calendário do Resolver. O cartão também compara o literal. Lastro e auditoria leem `VIAS_SEM_TESTEMUNHA`. `app/chamados/services/materializacao.py:954–982` · `app/chamados/services/explicador.py:120–132` · `app/chamados/services/fio.py:362–369` · `app/chamados/templatetags/chamados_tags.py:150–155` · `app/colaboradores/services/calendario.py:125–132` · `app/templates/chamados/partials/_card_atendimento.html:195` · `app/chamados/juizes.py:770–796` · `app/chamados/management/commands/auditar_invariantes_chamados.py:48–49`
- **`VIAS_DE_IDENTIDADE`, uma definição.** `vias_de_identidade` alimenta `carimbar_identidade`. `vias_que_encerram_por_identidade` alimenta `carimbar`, `q_vivas`, o lastro e o C6. A relavra e a auditoria `_PD` → `_IDENT` leem diretamente. O filtro da relavra chega à fábrica, ao vigia e à migração do dia do turno. `app/chamados/models.py:3027,3625–3633,3679,3796,4076–4102` · `app/chamados/juizes.py:770–783,1621–1629` · `app/chamados/services/relavra_via.py:171–184` · `app/chamados/management/commands/auditar_invariantes_chamados.py:195–209` · `app/chamados/services/fabrica_da_celula.py:138–156` · `app/chamados/services/vigia_fio.py:819–834` · `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:478–493`
- **C6, delta relevante.** `pergunta_viva` recebe carga/instante e lê a validação composta antes da tranca. Depois vem a resposta, que pode decidir antes do degrau 2. Se alcançado, o degrau 2 mata `fato_ocupado` por identidade antes de consultar a lâmpada. O lastro também absolve pela via. `app/chamados/juizes.py:967–999,1577–1630,770–783`
- **Selos a revisar com a regra.** Autoria, lista única, porta de carimbo e os testes que exigem colisão alheia terminal ou dispensam testemunha. `app/chamados/tests/test_selo_a8_autor.py:49–79` · `app/chamados/tests/test_o261e_f2_fila.py:142–148` · `app/chamados/tests/test_o261e_f2_porta_carimbo.py:559–573` · `app/chamados/tests/test_bug_par_projetado.py:291–299,952–964` · `app/chamados/tests/test_a27_recusa_com_dono.py:52–62`

### (c–d) Leis herdadas e contrato de entrada

- **Leis, mesma decisão da v1.** Lâmpada 4a/L-061 governa pelo marco na ata. L-002 exige o juiz único, com C6 registrado. L-007 e L-130 dão ao escritor `reabrir_para_correcao` a limpeza conjunta de texto, instante e validação, com foto da decisão. L-085 conserva a jornada em D. L-110 dá o esperado pela regra e L-117 reserva lei nova a corte literal. `.claude/skills/crons-e-tabuleiro/SKILL.md:11–15` · `app/docs/LEIS.md:60,65,95,117,136,138,151` · `app/core/juizes.py:300` · `app/chamados/services/disputa_emissao.py:1630–1718`
- **Cortes.** Fio pela lâmpada. Tranca e disputa fechada seguem os caminhos do admin. Ressuscitação genérica conserva dono e trilha. A reabertura corretiva é a do aval D3. Passivo entregue ou pago fora vai ao DP com o gravado protegido. `app/docs/CORTES.md:404,478,596–598` · `app/docs/PROMPTS.md:2161,2178` · `app/docs/LEIS.md:125,155` · `app/docs/BACKLOG.md:2504`
- **Fonte, unidade e universo.** Uma `PerguntaDisputa` datada do fato, por colaborador e motivo, com identidade por episódio quando houver. D vem da porta do turno e liga a célula do próprio D. Para o texto, a cadeia de marcos do DNA dessa célula deve provar que o marco cai civilmente em D+1. A saída final é `orfao_14h` → `S/hf`. A cadeia acomoda duas pausas. O pouso c25 confirma a autoridade de D e a data civil do marco continua sendo insumo da emissão. `app/chamados/models.py:3301–3316,3405–3437` · `app/chamados/juizes.py:1027–1032` · `app/ponto/services/veredito_celula.py:23–72` · `app/ponto/turnos.py:3077` · `app/docs/RELATO.md:1232`
- **Exclusões.** Conversa, âncora `data_hora`, escolha sem marco, marco no próprio D, linha fora do fato e geometria sem prova de D+1 ficam fora de D1/D3. Preservar a canônica, os vetos de data em disputa e de competência, e o dono da disputa fechada. `app/chamados/models.py:3319–3327,3435–3437,3931–3935` · `app/chamados/services/disputa_emissao.py:1383–1389` · `app/chamados/services/materializacao.py:2113–2131` · `app/chamados/services/relavra_via.py:233–243`

### (e) Matriz de transições e RED pela regra

| Estado e RED | Juiz → operação | Persistido → retorno → prova |
|---|---|---|
| **D1.** Nova ou pendente elegível, turno iniciado 28/10, saída 29/10 | Cadeia `_abs_marcos` com a célula já lida → formador no emissor, inclusive na reemissão D3. A alternativa de projetar nos leitores foi resolvida pelo corte A. Provar passagem pelo dedup que hoje retorna antes de emitir. | D=28/10 e texto “Confirme o horário da saída na manhã de 29/10/2026, do plantão iniciado em 28/10/2026” → mesmo texto nos leitores, mesmo PK no reuso. Provar diurno, duas pausas, histórico respondido intacto até reabrir e teto de consultas. `app/docs/PROMPTS.md:2178` · `app/docs/RELATO-ARQUIVO.md:46480,46564` · `app/chamados/models.py:3423–3426,3525–3546` · `app/chamados/services/disputa_emissao.py:838–855` · `app/ponto/services/veredito_celula.py:48–72` |
| **D2.** #51467 sintética e variante #56641, S proposta 19:00 × E 18:55, `hf` apagado | S148 dá `COLISAO` e a lâmpada do próprio marco dá `False` ou `None` → `_carimbar_recusa` grava motivo e a porta da validação devolve o ato. A fixture deve alcançar a colisão real de 300 s, fora da tolerância de marco próprio. | Sem batida nova nem via terminal. E preservada, motivo `COLISAO`, ocorrência se houver destino e resposta preservada → `nao_gravou`, `devolvida=True`, pendência do admin (`RESPONDIDA` no modelo). Provar também na pergunta pré-validada, sob trava e antes de quitar a disputa. `app/ponto/registro_batida.py:54–79,124–155` · `app/chamados/services/materializacao.py:1906–1924,2457–2482` · `app/chamados/services/validacao.py:249–265,290–319,837–855,892–896` · `app/chamados/models.py:3573–3582` · `app/chamados/services/tarefa_do_dia.py:178–181` |
| **D2 controle.** Resposta 07:00, S real 07:01, `hf` aceso | S137 reencontra a S apurável. Em prova separada do ramo `COLISAO` com lâmpada `True`, a via sai da identidade e do passe sem testemunha. Usar `carimbar`, respeitar o retorno e exigir a mesma prova no lastro e no recibo. | Fluxo normal terminal → `ja_no_espelho`, uma S. No ramo explícito de colisão, terminal com `fato_ocupado`, recibo de recusa e nenhuma S extra. Mutantes “toda colisão termina” e “nenhuma colisão termina” devem cair. `app/chamados/juizes.py:246–258,770–783,1035–1085` · `app/chamados/models.py:3650–3683,4514–4519` · `app/chamados/services/materializacao.py:954–982,1581–1597` · `app/chamados/services/validacao.py:905–909` |
| **D3.** Legada validada, `fato_ocupado` sem lastro, disputa aberta e caso elegível | Julgamento → fábrica → relavra. No mesmo `atomic`, travar C→D→P, reler pergunta/célula e consultar a lâmpada diretamente, conforme A. Ao cair o carimbo, delegar a limpeza a `reabrir_para_correcao` e reemitir D1. `True` conserva o carimbo. | Mesmo PK, motivo preservado, carimbo/via, resposta e validação zerados, uma `REABERTURA` com foto → pendente no app. Segunda passagem retorna 0, validar sem resposta nova dá `sem_resposta`. Provar rollback após falha e, com nova resposta correta, S em D+1 fechando D. `app/chamados/services/fabrica_da_celula.py:148–156,191–209` · `app/chamados/services/relavra_via.py:219–263` · `app/chamados/services/disputa_emissao.py:1663–1718` · `app/chamados/services/pergunta_no_app.py:106–118` · `app/chamados/services/validacao.py:775–778` · `app/chamados/juizes.py:313–348` |

- **Delta de aceite.** O lote comum chama a unidade e quita depois, mas hoje não devolve a validação naquele laço. O passivo tem entrada distinta e compartilha unidade e cauda. D3 deve provar a projeção composta, inclusive validação existente só no ato. RED/GREEN, mutantes, prova na tela e DRY nominal `colNN/#pk` [nao verificado]. `app/chamados/services/materializacao.py:2457–2489` · `app/chamados/services/passivo_validado.py:426–443,476–481,617–625` · `app/chamados/services/disputa_emissao.py:1684–1718`
- **Correção à v1 sobre o vigia.** O contador específico consta no contrato e no registro de uma árvore lateral. Na cópia, `materializada_viva` mede disputa aberta via seleção da relavra e C6, que hoje excluem justamente o legado em questão. Ligar ao cron existente a contagem de materializadas com `via=fato_ocupado` e lâmpada diferente de `True`, com `False` e `sem_lampada` discriminados. Esperado 0. Valor atual [nao verificado]. `app/docs/RELATO-ARQUIVO.md:46535,46565` · `app/chamados/services/vigia_fio.py:805–835,864–868` · `app/chamados/management/commands/vigiar_fio_morto.py:190–196` · `app/config/crons.py:1774`

### (f–g) Padrão e encaixe na fila

- **Padrão mantido.** Juiz único / *Single Writer Principle* para a lâmpada e a reabertura. Projeção reconstruível / CQRS para o texto reemitido. `app/docs/GLOSSARIO.md:12,25` · `app/docs/PLANO-PADROES.md:53–59`
- **E4B-SCA-25-COBRANCA-INDEVIDA.** De despachada na v1 a pouso registrado `dd003c450`. A série por `chamados/juizes.py` e `models.py` está registrada. `app/docs/RELATO.md:579,1666`. `logs/E4B-SCA-25-COBRANCA-INDEVIDA/PROXIMO.md` [nao verificado].
- **DIA-DA-BATIDA-JUIZ-UNICO.** De pré-requisito da v1 a c25 pousada, `1bed50241`. `app/docs/BACKLOG.md:1913` · `app/docs/RELATO.md:1222–1232`. `logs/DIA-DA-BATIDA-JUIZ-UNICO/PROXIMO.md` [nao verificado].
- **E4C-F5-82-FALTA.** Da recomposição da v1 a pouso registrado `c28aaafc6`. Ler a validação composta e preservar a eleita da correção no fio. E3-LEITORES consta como absorvida, FIO-DUP e RESOLVER-PASSA-NA-FRENTE como pousadas. `app/docs/RELATO.md:3247,3283,3389,2301` · `app/docs/BACKLOG.md:2542` · `app/chamados/models.py:2621–2639,3570–3579`. `logs/E4C-F5-82-FALTA/PROXIMO.md` [nao verificado].
- **PERGUNTA-DUPLICATA-1110.** A espera da E4C caiu. Interseção efetiva da lista planejada em `app/chamados/models.py`, na canônica e no reuso. Serializar se a DUPLICATA ocupar o arquivo. `app/docs/RELATO.md:3283–3284` · `app/docs/BACKLOG.md:9,2652` · `app/chamados/models.py:3427–3437`. Construtor ativo e `logs/PERGUNTA-DUPLICATA-1110/PROXIMO.md` [nao verificado].
- **COMPETENCIA-PAGA-UM-JUIZ.** A espera por E4C virou espera pela DUPLICATA no relato. O dossiê da obra registra `models.py` e `fio.py`. A lista abaixo cruza `models.py` e consome a guarda de competência vigente. `app/docs/RELATO.md:3284,3566` · `app/docs/BACKLOG.md:2504` · `app/chamados/services/materializacao.py:2113–2118`. `logs/COMPETENCIA-PAGA-UM-JUIZ/PROXIMO.md` [nao verificado].
- **ATELA-PERGUNTA-PROPRIA-SEM-PAR.** Cruzamento adicional à v1, em `app/chamados/juizes.py` e na leitura da lâmpada. O relato registra a candidata em revisão e o desenho pendente. A série aqui evita construir em paralelo sobre a mesma autoridade. `app/docs/RELATO.md:14,1055,1262,1364` · `app/docs/PROMPTS.md:3573`

### (h) Perguntas de lei

- **0 próprias.** D1 e D3 têm opção A registrada. D2 exige prova positiva da lâmpada pelo aval e pela 4a/L-061. L-007/L-130 respondem pelo escritor e pela trilha. L-092 e os cortes de dono respondem pelo passivo. A trava do resumo é de série de arquivo. `CLAUDE.md:174–184` · `app/docs/PROMPTS.md:2161,2178` · `app/docs/RELATO-ARQUIVO.md:46480,46564` · `app/docs/LEIS.md:65,95,125,151` · `app/docs/CORTES.md:478,596–598` · `app/docs/RELATO.md:14`

### (z) Lista fechada proposta para o construtor

- **D1/D3:** `app/chamados/models.py:3423–3546` · `app/chamados/catalogo/query.py:45–66` · `app/chamados/services/disputa_emissao.py:355–364,1630–1718` · `app/chamados/services/declaracao_texto.py:402–404,700–702` · `app/chamados/services/relavra_via.py:171–263`. Reuso de `_abs_marcos` por leitura. `app/ponto/services/veredito_celula.py:48–72`
- **D2 e vigia:** `app/chamados/juizes.py:752–796,1621–1629` · `app/chamados/services/materializacao.py:954–982,1900–1924,2457–2482` · `app/chamados/services/validacao.py:249–319` · `app/chamados/services/passivo_validado.py:617–625` · `app/templates/chamados/partials/_card_atendimento.html:195` · `app/chamados/services/vigia_fio.py:805–868` · `app/chamados/management/commands/vigiar_fio_morto.py:190–203`.
- **RED e selos:** `app/chamados/tests/test_selo_p13_data_evento_porta_unica.py:1` · `app/chamados/tests/test_o261_julgamento_desfaz_carimbo.py:118` · `app/chamados/tests/test_o261_recusa_fala.py:87,197` · `app/chamados/tests/test_pergunta_viva.py:32` · `app/chamados/tests/test_a27_recusa_com_dono.py:52–62` · `app/chamados/tests/test_bug_par_projetado.py:291,952` · `app/chamados/tests/test_selo_a8_autor.py:49` · `app/chamados/tests/test_o261e_f2_fila.py:142` · `app/chamados/tests/test_o261e_f2_porta_carimbo.py:573`.
- **RAZAO c34:** houve interseção histórica em `models.py`; o relato aponta `turnos.py` na c34 e registra pouso posterior c41. Diff integral da c34 [nao verificado]. **DUPLICATA:** interseção em `models.py`. **PAR e INTERVALO:** zero linhas do motor na lista da SAÍDA, portanto nenhum `!` de motor para este recorte. **PAREI-ESTACIONA:** zero arquivos `bin/` na lista da SAÍDA. `app/docs/RELATO.md:359,1750–1753,3284,1211,1226,192–197` · `app/docs/BACKLOG.md:1360` · `CLAUDE.md:170–173`

## 10/12 21:12 · sessao 626c51f690e4 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · leitura · origem=Code

RESUMO: verde | proximo: ligar cadastro e feriado ao O-OUTBOX e corrigir os itens 2–4 do laudo c25 | onde: app/ponto/services/fechamento.py:1909

### 1. Fila existente e trabalho no POST

O **O-OUTBOX** persiste `EventoCelula.pedido_recalculo`. O cron `consumir_eventos_celula` está configurado a cada minuto, com execução exclusiva por schema. O consumidor chama diretamente `recalcular_fechamento_mes`, o escritor canônico. A baixa financeira é atômica com a lavra ou com o veto da guarda. Operação e vazão em produção **[nao verificado]**. (`app/escala/models.py:1879`, `app/config/crons.py:394`, `app/chamados/management/commands/consumir_eventos_celula.py:17`, `app/chamados/reconciliador.py:1635`, `app/ponto/services/fechamento.py:1411`)

- **Regime, régua sindical e convenção.** O cadastro mede antes da escrita e chama `recalcular_por_cadastro_da_empresa` depois. A porta percorre os mensais do horizonte e registra o recálculo em `transaction.on_commit`, ainda na execução do request. (`app/colaboradores/views.py:547`, `app/colaboradores/services/estrutura.py:19`, `app/core/views_config.py:327`, `app/core/views_config.py:420`, `app/core/services/aplicacao_convencao.py:100`, `app/ponto/services/fechamento.py:2294`, `app/ponto/services/fechamento.py:2338`)
- **Feriado.** `pre_save` e `pre_delete` medem. `post_save` e `post_delete` regeneram as células futuras e chamam o recálculo de hoje e do passado. No `post_save`, esse último passo depende de mudança de data ou abrangência. (`app/core/views_config.py:70`, `app/core/views_config.py:83`, `app/core/views_config.py:201`, `app/core/signals.py:38`, `app/core/signals.py:84`, `app/core/signals.py:97`, `app/core/signals.py:121`, `app/ponto/services/fechamento.py:2344`)
- **Template.** Wizard e admin medem antes do `save`. O wizard também entrega ao mensal as competências dos dias tocados na regeneração. O admin mede e regenera no recorte futuro. (`app/escala/views_wizard.py:98`, `app/escala/admin.py:11`, `app/escala/services/cadastro_tipo.py:309`, `app/escala/services/cadastro_tipo.py:388`, `app/escala/services/cadastro_tipo.py:401`, `app/escala/services/cadastro_tipo.py:428`, `app/ponto/portas/celula.py:115`)

**A migração dispensa juiz, constante e default novos.** Pode reutilizar `competencia_do_fato` e o escritor. O produtor atual só emite pedido quando encontra célula no dia representante. A volta precisa cobrir mensais sem essa célula e preservar a empresa do fato no feriado. Mover só a lavra deixaria a medição síncrona no POST. O DIFF precisa conservar o `HOJE` anterior à mutação e a ordem de publicação exigida pela L-113. (`app/ponto/portas/celula.py:1093`, `app/ponto/services/fechamento.py:1968`, `app/ponto/services/fechamento.py:2244`, `app/ponto/services/fechamento.py:2317`, `app/ponto/services/fechamento.py:2352`, `app/ponto/services/cadastro_futuro.py:113`, `app/ponto/services/diff_frota.py:75`, `app/docs/LEIS.md:155`)

### 2. Guarda e teste de 11/2026 [nao verificado]

A única entrada ativa da `GUARDA_COMPETENCIA` é **09/2026**. O veto vale para a empresa com TXT vigente nessa competência, é reconfirmado na escrita e protege também o carimbo de invalidação. Uma exportada fora da guarda pode ser relavrada pelo escritor, com Pauta DP quando o gravado muda. Os caminhos lidos consultam a guarda. O desenho preserva a declaração em `fechamento.py:39`. Alterações históricas nessa linha **[nao verificado]**. (`app/docs/LEIS.md:156`, `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:1126`, `app/ponto/services/fechamento.py:1527`, `app/ponto/services/fechamento.py:1909`, `app/ponto/services/fechamento.py:2038`)

O teste `:157` é coerente com o aval. Cria TXT vigente em 09 e 11, exige que 11 passe de **8 para 10,29 horas noturnas** e preserva a foto mensal de 09. Na migração, o teste deve consumir a fila antes das mesmas asserções. Já existe teste do consumidor que força o veto de 09 e compara o gravado e `DiaPago`. Execução dos testes **[nao verificado]**. (`app/ponto/tests/test_folha_online_defasagem_c2.py:157`, `app/ponto/tests/test_folha_online_defasagem_c2.py:171`, `app/ponto/tests/test_e4b_c42_recalculo_regen.py:68`, `app/ponto/tests/test_e4b_c42_recalculo_regen.py:99`)

### 3. Itens 2–4 do laudo c25

| Item | Onde mora na cópia |
|---|---|
| **2. DIFF de frota completo** | A sonda lê a janela atual e a guardada. O consolidador exige template, feriado nacional e municipal e só enumera as competências extras. O anexo lista `2/2026-11`, `2/2027-01`, `3/2026-11` e `4/2026-11`. Regime, régua e convenção ficam fora da sonda. Na medição do próprio ato, também ficam de fora as competências sem TXT, embora a propagação percorra os mensais do horizonte. Valores das chaves extras e JSON bruto **[nao verificado]**. (`app/scripts/folha_c20_custo_e_diff.py:87`, `app/scripts/folha_c20_juntar_diff.py:121`, `app/scripts/folha_c20_juntar_diff.py:153`, `app/ponto/services/fechamento.py:2329`, `app/ponto/services/diff_frota.py:132`) |
| **3. Nulo preservado** | `num(None)` retorna zero e `gravado.setdefault` cria uma base de zeros para o colaborador sem fechamento. `somar` também converte nulos de `HOJE` e `NOVO`, o que pode transformar um total em delta. `deltas` já preserva pares ausentes e o consolidador já usa esse comportamento. (`app/ponto/services/diff_frota.py:36`, `app/ponto/services/diff_frota.py:66`, `app/ponto/services/diff_frota.py:72`, `app/ponto/services/diff_frota.py:160`, `app/ponto/services/diff_frota.py:177`, `app/scripts/folha_c20_juntar_diff.py:62`) |
| **4. LEI-AKITA verdadeira** | A linha vai no corpo do commit e deve nomear o padrão que o diff realiza. A lavra de `FechamentoMensal` torna `padrao=n/a (medida)` inadequado para o diff de negócio. `escritor unico` e `O-OUTBOX` são termos já registrados. Os corpos de `d3d327786` e `608330adc` e o HEAD Git **[nao verificado]**. (`CLAUDE.md:58`, `app/docs/PLANO-PADROES.md:62`, `app/docs/GLOSSARIO.md:12`, `app/docs/GLOSSARIO.md:17`, `app/ponto/services/fechamento.py:1411`) |

### 4. Alcance da volta e arquivos previstos

O ponto que exige cuidado é o **disparo mensal do template**. Hoje ele entrega os dias tocados, e a regeneração pode pular todos os dias de uma exportada fora da guarda. Essa competência pode ficar sem pedido mensal mesmo com o escritor liberado pela L-113. A volta precisa cobrir esse alvo no produtor, preservando a regra própria de regeneração da célula. (`app/escala/services/cadastro_tipo.py:401`, `app/ponto/portas/celula.py:335`, `app/ponto/portas/celula.py:509`, `app/folha/export.py:704`, `app/docs/LEIS.md:156`)

- **Produtores e consumidor.** `app/ponto/services/fechamento.py:2317`, `app/ponto/portas/celula.py:1093`, `app/chamados/reconciliador.py:1635`, `app/core/signals.py:38`, `app/ponto/services/cadastro_futuro.py:103` e `app/escala/services/cadastro_tipo.py:309`. `app/escala/models.py:1872` e a migração correspondente ficam condicionados à representação escolhida para pedidos sem célula.
- **Medição e testes.** `app/ponto/services/diff_frota.py:36`, `app/scripts/folha_c20_custo_e_diff.py:87`, `app/scripts/folha_c20_juntar_diff.py:121`, `app/ponto/tests/test_folha_online_defasagem_c2.py:157` e `app/ponto/tests/test_folha_online_defasagem_c21.py:12`.
- **Motor.** Zero linhas previstas em `app/ponto/motor_calculo_v2.py`. A mudança está no encaminhamento ao escritor existente e no DIFF. (`app/chamados/reconciliador.py:1650`, `app/ponto/services/fechamento.py:674`, `app/ponto/services/diff_frota.py:89`)

**Veredito final: CONFERE no item (3).** O novo aval resolve a divergência apontada pela c26 anterior. O escritor já permite relavrar a exportada fora da guarda e preserva a guardada. A migração dos produtores e os itens 2–4 do laudo são trabalho desta volta. Conferência somente leitura, entregue no chat. (`app/docs/LEIS.md:156`, `app/ponto/services/fechamento.py:1909`, `app/ponto/tests/test_folha_online_defasagem_c2.py:157`, `app/chamados/reconciliador.py:1650`)

## 10/12 21:12 · sessao 85dea29ea481 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: recuperar a lista dos cinco casos V3 e verificar as competências | onde: x_aval.txt:1

1. **B — O juiz do turno já classifica a saída órfã.** `parear_turnos` produz o turno com saída e sem entrada. `calcular_mes` guarda esses turnos em `self._turnos_juiz_calc`, e a guarda de `:1247` pode chamar `datas_saida_orfa` sobre eles sem repetir o pareamento. Hoje a guarda lê `turno_aberto` dos períodos, e a lista de datas é publicada no resumo do espelho. Na V3, a mesma guarda roda com `_ContextoPontualidade`, que hoje não recebe os turnos nem a lista. Uma edição restrita à expressão de `:1247` deixa esse caminho sem o dado. `app/ponto/turnos.py:241–252,1527–1528`, `app/ponto/motor_calculo_v2.py:976–991,1247,1272–1275,2726–2729,2783`, `app/ponto/services/espelho.py:356–371`, `app/ponto/calculador/regras.py:112–123,274–282`.

2. **C — A fonte 5/10 existe e pode ser lida sem constante nova.** `REGUA_LEGAL` declara `tolerancia_marcacao_min = 5` e `tolerancia_dia_min = 10`. O aval literal cita o **art. 58, § 1º, da CLT**, conforme o corte registrado. A L-093 define o teto do desconto pelo previsto menos o trabalhado. A divergência de referência apontada na conferência anterior foi corrigida no aval atual. Hoje `:2395–2399` descarta desvios de até 10 min por ponta, e a soma diária recebe valores já filtrados. Aplicar o 5/10 exige conservar os desvios brutos até a avaliação do dia. `x_aval.txt:1`, `x_confere_c40_r.md:7`, `app/core/regua_cct.py:39–46`, `app/docs/CORTES.md:529`, `app/docs/LEIS.md:111`, `app/ponto/motor_calculo_v2.py:60,1332–1350,2359–2365,2395–2399`.

3. **Cinco casos V3 — identidade e competência [nao verificado].** O c39 relata um exemplo B de **98,22 min** e um C de **16,75 min**. O material fornecido não vincula esses exemplos aos nomes dos cinco testes nem às respectivas competências. A bateria O280 tem um caso relacionado, `V3Familia3Test.test_v3_F9_a_tolerancia_e_o_teto_pelo_juiz_IMPORTADO`, cujo teste ainda espera zero para 7 min de atraso. A correspondência dele com os três C do aval fica [nao verificado]. A guarda lista **09/2026** e protege as empresas com exportação vigente nessa competência. Se algum dos cinco casos pertence à 09/2026 ou a outra competência exportada, [nao verificado]. `x_confere_c40_x_r_c39.md:5–6`, `app/ponto/tests/test_o280_bateria_da_lei.py:4067,4086–4108`, `app/ponto/services/fechamento.py:39–53,828–831,1866–1878`.

4. **O texto dos dois trechos é idêntico na main `0cf69a849`, com numeração diferente.** No commit `2f3ae5bd2`, a guarda está em `:1247` e o filtro em `:2395`. Na main, os mesmos trechos estão em `:1233` e `:2259`, respectivamente. `app/ponto/motor_calculo_v2.py:1247,2395` (`2f3ae5bd2`), `app/ponto/motor_calculo_v2.py:1233,2259` (`0cf69a849`).

**Veredito final: DIVERGE no item (2) para liberar a execução.** A guarda compartilhada ainda não recebe o sinal de saída órfã pelo caminho V3, e a identificação dos cinco casos e de suas competências segue [nao verificado]. `x_aval.txt:1`, `app/ponto/calculador/regras.py:112–123,274–282`.

## 10/12 21:12 · sessao f1347559bf47 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: voltar ao chat para decidir a fonte do lastro dos 60 min | onde: app/ponto/juiz_batida.py:150

**1. O leitor existe e já recebe o dia. A resposta atual é insuficiente para o veto.** `intervalo_cadastrado(tipo_escala, dia=None)` é o leitor único do cadastro identificado no registro. O motor já entrega `dia_jornada` a `calcular_periodo`, e o veto já dispõe desse argumento. A chamada cabe na assinatura atual. Se for preciso ampliar o retorno ou a assinatura, a mudança é no leitor existente, sob a mesma autoridade do cadastro. `app/core/juizes.py:1214–1218` · `app/ponto/juiz_batida.py:109–132` · `app/ponto/motor_calculo_v2.py:2721–2723,3062–3069`

O problema aparece no teste vivo `RED7`: ele exige **0 min de indenização** com o padrão do campo e **90 min** com duração cadastrada de 90. O leitor devolve `(60, 'duracao declarada')` tanto para 60 digitados quanto para 60 vindos do padrão. O `save()` deriva o modo `duracao` pela ausência de marcos, então o modo também é igual nos dois casos. Usar diretamente a resposta do leitor retiraria o veto no caso que o teste exige zerar. A fonte que permitiria distinguir esses dois registros é [nao verificado]. Há ainda um limite na leitura por dia: com uma única pausa, o leitor volta aos campos gerais da escala. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:267–275,301–313` · `app/escala/models.py:110,790–799` · `app/escala/services/cadastro_tipo.py:240–248` · `app/ponto/juiz_batida.py:129–153` · `app/ponto/motor_calculo_v2.py:3069–3087`

**2. O veto está na c29 e está ausente da cópia da base.** Na base `0cf69a849`, `duracao > 360` chama `_intra_minima` diretamente. A c29 insere `piso_sem_lastro` antes dessa chamada. Tentei `git show` nas duas cópias e ambas retornaram `not a git repository`. A confirmação pelo histórico Git ficou [nao verificado]. `../0cf69a849a0c799e84fa6b66188422678cc8a67e/app/ponto/motor_calculo_v2.py:3074–3080` · `app/ponto/motor_calculo_v2.py:3057–3087` · `x_final_laudo_c29.md:4`

**3. Há dois escritores de `PeriodoCalculo.c9` no código da cópia.** `MotorBase.calcular_mes` lê o sinal do par, passa `c9=` ao cálculo e grava `periodo.c9` no retorno. `publicar_c9_nos_periodos` reindexa os mesmos turnos e grava o campo nos períodos normais e de folga trabalhada depois que o fechamento recebe `r_fatia`. O teste chama esse mesmo publicador. O `None` é a inicialização do campo, e `_mk` produz o sinal de origem em `Turno.c9`. `app/ponto/motor_calculo_v2.py:212,2633–2636,2721–2725` · `app/ponto/services/fechamento.py:413–422` · `app/ponto/turnos.py:244–257,373–380` · `app/ponto/tests/test_motor_he_c9.py:39–47`

O **motor é o escritor natural** porque tem o sinal no momento do cálculo e carimba o objeto antes de encaminhá-lo a `periodos` ou `periodos_ft`. O fechamento pode encaminhar os objetos já carimbados e retirar a republicação. Os consumidores já usam `ler_c9(periodo)`. Essa escolha usa o campo e o leitor existentes, sem introduzir default ou constante. A duplicidade confirma o reparo pedido no aval. `app/ponto/motor_calculo_v2.py:2721–2725,2758–2760` · `app/ponto/services/fechamento.py:419–440` · `app/ponto/turnos.py:214–221` · `app/ponto/calculador/alimentacao.py:93–102` · `app/ponto/calculador/regras.py:398–408` · `x_aval.txt:1`

**4. A guarda do DIFF existe.** `bin/sombra.sh --cobre INI FIM` consulta o carimbo, e `bin/simular_folha.sh par` exige cobertura da competência para as duas fotos antes de comparar. O laudo fornecido registra DIFF de c2/c3. Cobertura atual, DIFF de c29 e efeito em competência exportada ou guardada estão [nao verificado]. `bin/sombra.sh:219–233,596–607` · `bin/simular_folha.sh:67–77,91–101` · `x_final_laudo_c29.md:3`

**5. Veredito — DIVERGE no item 1, na leitura do lastro.** O leitor aceita o dia, mas a resposta disponível não sustenta a cura tal como descrita sem decidir como reconhecer 60 min cadastrados e preservar o zero do teste de 60 min padrão. Pelo aval, volta ao chat antes de executar a c30. `app/ponto/juiz_batida.py:150–153` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:267–275` · `x_aval.txt:1`

## 10/12 21:12 · sessao 94ff0bd1d40d · - · - · origem=Ronald (tmux)

- **Laudo 2.** A sonda cobre três atos e dois recortes por empresa, a janela atual e 09/2026. O consolidador lista alvos de competências adicionais e só produz o DIFF para grupos já presentes nos retratos. Regime, régua e convenção chamam a medição da empresa, mas essa medição pula alvos sem TXT e o recálculo percorre todos os mensais no horizonte. DIFF e custo desses atos na sombra, além dos valores das quatro chaves extras do template citadas no laudo, **[nao verificado]**. (`app/scripts/folha_c20_custo_e_diff.py:87`, `app/scripts/folha_c20_custo_e_diff.py:206`, `app/scripts/folha_c20_juntar_diff.py:121`, `app/scripts/folha_c20_juntar_diff.py:150`, `app/ponto/services/fechamento.py:2329`, `app/ponto/services/fechamento.py:2338`, `app/ponto/services/diff_frota.py:117`, `app/ponto/services/diff_frota.py:132`)
- **Laudo 3.** `medir` converte rubricas ausentes ou nulas e fabrica uma linha zero se faltar GRAVADO para um ID pedido. `somar` também força HOJE e NOVO a zero. `deltas` já preserva ausências por par, e o consolidador a usa desse modo. A cura em `somar` precisa preservar cada par disponível, inclusive EFEITO quando falta apenas GRAVADO. (`app/ponto/services/diff_frota.py:36`, `app/ponto/services/diff_frota.py:66`, `app/ponto/services/diff_frota.py:72`, `app/ponto/services/diff_frota.py:160`, `app/ponto/services/diff_frota.py:177`, `app/scripts/folha_c20_juntar_diff.py:50`, `app/scripts/folha_c20_juntar_diff.py:62`, `app/scripts/folha_c20_juntar_diff.py:69`)
- **Laudo 4.** A linha no corpo do commit precisa nomear o padrão que o diff realiza. O gravado passa pela lavra canônica, o que sustenta `padrao=escritor unico`. O vocabulário também contém `O-OUTBOX` se a integração o realizar. Corpos dos commits do laudo **[nao verificado]**. (`CLAUDE.md:58`, `app/docs/PLANO-PADROES.md:62`, `app/docs/GLOSSARIO.md:12`, `app/docs/GLOSSARIO.md:17`, `app/ponto/services/fechamento.py:1411`, `app/ponto/services/fechamento.py:2264`)
- **Alcance do aval.** O escritor mensal libera exportada fora da guarda. A porta de regeneração de escala ainda pula dias com TXT vigente via K9, inclusive fora da guarda. Como template informa ao mensal os dias efetivamente tocados pela regeneração, a permissão no escritor não garante o disparo por template nessa competência. O teste de regime confirma a intenção para 11/2026, e a seleção de regime já exclui 09/2026 pelo horizonte. (`app/docs/LEIS.md:155`, `app/ponto/services/fechamento.py:1909`, `app/folha/export.py:704`, `app/ponto/management/commands/gerar_celulas.py:181`, `app/ponto/portas/celula.py:335`, `app/ponto/portas/celula.py:124`, `app/escala/services/cadastro_tipo.py:401`, `app/ponto/tests/test_folha_online_defasagem_c2.py:157`, `app/ponto/services/fechamento.py:2305`, `app/ponto/services/cartorio.py:161`)

## 10/12 21:11 · sessao 656fa2751c20 · - · - · origem=Ronald (tmux)

A fila existente comporta o desenho do aval. O cron chama o comando a cada minuto, o comando usa execução exclusiva e `consumir_eventos_celula` chama diretamente `recalcular_fechamento_mes` para pedidos financeiros. A baixa é atômica com a lavra ou com o veto `competencia_entregue`. Ativação e vazão em produção [nao verificado]. (`app/config/crons.py:394`, `app/chamados/management/commands/consumir_eventos_celula.py:17`, `app/chamados/reconciliador.py:1591`, `app/chamados/reconciliador.py:1643`)

- O regime, a régua sindical e a aplicação de convenção medem antes da persistência e chamam depois `recalcular_por_cadastro_da_empresa`. O feriado mede em `pre_save` e `pre_delete`, regenera futuras nos sinais posteriores e chama `recalcular_por_feriado` para hoje e passado. Template mede antes do `save` no wizard e no admin. No wizard, a regeneração de frota envia dias tocados ao mensal. Os cálculos registrados em `on_commit` ainda executam na pilha do ato. (`app/colaboradores/services/estrutura.py:18`, `app/core/views_config.py:327`, `app/core/services/aplicacao_convencao.py:100`, `app/core/signals.py:38`, `app/core/signals.py:84`, `app/core/signals.py:97`, `app/core/signals.py:121`, `app/escala/services/cadastro_tipo.py:309`, `app/escala/services/cadastro_tipo.py:401`, `app/escala/services/cadastro_tipo.py:428`, `app/ponto/services/fechamento.py:2294`)
- Reaproveitar a fila dispensa juiz, constante e default novos. O transporte atual exige célula representante para emitir o pedido. Cadastro parte de mensais materializados, e feriado passado parte do universo da competência. O consumidor financeiro precisa cobrir esses alvos e preservar o escopo de empresa do feriado, os efeitos de falha e a autoria. Medição anterior ao ato ainda precisa sair da pilha longa, preservando os três estados do DIFF. (`app/ponto/portas/celula.py:1093`, `app/escala/models.py:1872`, `app/ponto/services/fechamento.py:2244`, `app/ponto/services/fechamento.py:2270`, `app/ponto/services/fechamento.py:2317`, `app/ponto/services/fechamento.py:2352`, `app/ponto/services/diff_frota.py:75`)
- O escritor mensal e o teste de regime conferem com a regra da guarda. A trava de regeneração de células é distinta. O template só entrega competências tocadas e pula dias de TXT vigente ou holerite publicado, de modo que uma exportada fora da guarda pode ficar sem pedido nesse produtor. A mesma lacuna existe no ramo de feriado futuro com vínculo quando a regeneração pula o dia. Isso pede cobertura no encaminhamento, com a guarda mensal intacta. (`app/docs/LEIS.md:155`, `app/docs/LEIS.md:156`, `app/ponto/tests/test_folha_online_defasagem_c2.py:157`, `app/ponto/portas/celula.py:335`, `app/ponto/portas/celula.py:509`, `app/ponto/management/commands/gerar_celulas.py:181`, `app/ponto/services/cadastro_futuro.py:113`)
- A medição de regime, régua e convenção ainda omite abertas porque `medir_cadastro_da_empresa` usa o default `incluir_abertas=False`, embora a propagação percorra todo o horizonte de mensais. O relatório C21 exige só template, nacional e municipal, e consolida só janela corrente e guardada. (`app/ponto/services/fechamento.py:2329`, `app/ponto/services/diff_frota.py:117`, `app/ponto/services/diff_frota.py:132`, `app/scripts/folha_c20_custo_e_diff.py:87`, `app/scripts/folha_c20_juntar_diff.py:121`, `app/scripts/folha_c20_juntar_diff.py:150`)

## 10/12 21:11 · sessao efa0ff0fafb0 · - · - · origem=Ronald (tmux)

**CONFERE no item (3) quanto à regra do gravado.** A única entrada ativa da `GUARDA_COMPETENCIA` é 09/2026. Para barrar a empresa, a entrada deve coincidir com TXT vigente. O escritor consulta a guarda e reconfirma sob a trava. A invalidação do carimbo também respeita o veto. Fora da guarda, vale o recálculo pela L-113, com Pauta DP quando o gravado muda. (`app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:794`, `app/ponto/services/fechamento.py:1126`, `app/ponto/services/fechamento.py:1527`, `app/ponto/services/fechamento.py:1909`, `app/ponto/services/fechamento.py:2038`, `app/docs/LEIS.md:156`)

- O teste de regime cria TXT para 09 e 11, exige 11 de 8 para 10,29 e preserva a foto mensal da 09. Mantém as mesmas asserções ao migrar, com consumo da fila antes da conferência. Já existe teste do consumidor para 09 guardada, cobrindo hash, DiaPago, auditoria e repetição. Execução **[nao verificado]**. (`app/ponto/tests/test_folha_online_defasagem_c2.py:157`, `app/ponto/tests/test_folha_online_defasagem_c2.py:164`, `app/ponto/tests/test_folha_online_defasagem_c2.py:171`, `app/ponto/tests/test_e4b_c42_recalculo_regen.py:99`)
- O desenho pode preservar a linha da guarda ao manter o escritor. O veto da regeneração de **célula** é outro caminho, que consulta TXT ou holerite e pula dias. O template passado chama essa porta e entrega apenas as competências dos dias tocados ao mensal. Se o construtor ligar só as células emitidas, essa rota não entrega o alvo de uma exportada fora da guarda cujos dias já tenham sido pulados. (`app/ponto/services/fechamento.py:728`, `app/escala/services/cadastro_tipo.py:402`, `app/folha/export.py:704`, `app/ponto/portas/celula.py:115`, `app/ponto/portas/celula.py:254`, `app/ponto/portas/celula.py:335`, `app/ponto/portas/celula.py:509`)
- O produtor de pedidos atual exige célula representativa, e o consumidor deriva a competência do cadastro do colaborador na hora. A migração precisa transportar fielmente o escopo existente, que inclui casos de feriado sem vínculo e o vínculo com a empresa do fato. A medição em `diff_frota` lê HOJE antes de simular a mutação, portanto mover o processamento exige preservar essa ordem para atender a L-113. (`app/ponto/portas/celula.py:1093`, `app/chamados/reconciliador.py:1648`, `app/ponto/services/cadastro_futuro.py:113`, `app/ponto/services/fechamento.py:2244`, `app/ponto/services/diff_frota.py:63`, `app/docs/LEIS.md:155`)

## 10/12 21:11 · sessao 80d1ebf3a120 · TOLERANCIA-SEM-LEITOR · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: devolver o item (4) ao chat | onde: app/ponto/motor_calculo_v2.py:2250

**DIVERGE no item (4).** A chamada do crédito pode receber `_d_a` diretamente. A cópia ainda usa data civil tanto no fallback de `aplicar_tolerancia` quanto na seleção da régua que `_julgar_pontualidade` entrega pronta ao método. `x_aval.txt:1` · `app/ponto/motor_calculo_v2.py:2250,2361–2362,2466–2467,2801–2806,2836`

### Repasse de `_d_a`

Em `:2801`, `_d_a` é a chave do dia publicado para o período aberto. O laço pula `None` e só monta os pares a partir dos turnos com `t.data_turno == _d_a`. Em `:2836`, `calcular_periodo` já aceita o argumento nomeado `dia_jornada`, então a chamada pode passar `dia_jornada=_d_a` sem nova derivação. `app/ponto/motor_calculo_v2.py:2740–2742,2795–2806,2817–2836,3018,3042,3186,3501,3834–3849`

### Ausência do dia do juiz

- **Hoje.** `aplicar_tolerancia` tenta `dia_jornada` e depois o mapa do juiz pela entrada. Se ambos faltam e a tolerância precisa ser buscada, `:2250` usa `localizar(referencia).date()`. `app/ponto/motor_calculo_v2.py:2244–2253`
- **Se retirar só esse fallback.** Para colaborador em regime CCT, `None` chega a `regua_para`, que levanta `TypeError`. No fechamento, o tratamento registra a falha e pula o colaborador, ou relança com `propagar_falha=True`. Nos demais regimes, o juiz da tolerância usa `REGUA_LEGAL` e a comparação ainda pode gerar desconto. Uma tolerância já fornecida também pula a consulta. A recusa L-084 e o caso sem referência retornam antes desse trecho. `app/ponto/tolerancia.py:24–30` · `app/core/regua_cct.py:318–321,401–411` · `app/ponto/motor_calculo_v2.py:2226–2253` · `app/ponto/services/fechamento.py:1529–1537`
- **Sem lei nova.** Se falta o dia necessário ao julgamento, cabe expor a ausência e deixar a pontualidade sem decisão e sem desconto calculado. O calculador já segue esse precedente, retirando as duas rubricas e registrando o motivo quando recebe pontualidade sem `dia=`. Apagar só o fallback de `:2250` deixa a segunda via civil ativa em `:2361`, que usa a primeira posição da tupla de `:1040`. `x_aval.txt:1` · `app/ponto/calculador/regras.py:963–983` · `app/ponto/motor_calculo_v2.py:1033–1040,2361–2362,2466–2467`

### Todos os chamadores na cópia

| Chamador | Dia fornecido |
|---|---|
| `_julgar_pontualidade`, via Comercial e 12x36 com escala | **Não.** Passa só a tolerância, consultada antes com um dia que pode ser civil. `app/ponto/motor_calculo_v2.py:2361–2362,2466–2467,3601,3859` |
| Zona 5 de `MotorTurnoPartido`, herdada pelo Partido Noturno | **Sim.** Passa o `dia` do mapa publicado. Esse mapa ainda admite data civil se faltar a chave do juiz. `app/ponto/motor_calculo_v2.py:2661,2742,3009,3238–3249,3316–3319,3370–3372,3862–3869` |
| `pontualidade_do_dia` do calculador, pelo método emprestado, chamado por `pontualidade_no_dia` e `do_dia` | **Sim.** Encaminha o `dia` recebido e a tolerância. `app/ponto/calculador/regras.py:114,276–279,965–969` · `app/ponto/calculador/periodo.py:464–466` |
| Dois testes diretos da L-084 | **Não por argumento.** Ambos alimentam o mapa com o dia do juiz. `app/ponto/tests/test_l084_acusa_com_dia.py:22–39` |
| Espião do teste 12x36 | **Não.** Repassa os argumentos do caminho avulso, que fornece a tolerância sem `dia_jornada`. `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:47–58` · `app/ponto/motor_calculo_v2.py:2466–2467` |

Ocorrência, impacto e visibilidade para o operador em produção [nao verificado].

## 10/12 21:01 · sessao 791315ca7c48 · HOOK-STOP-9G-1012-1335 · leitura · origem=Code

RESUMO: vermelho | bloqueia 2 | proximo: devolver ao chat para fechar o censo e integrar a porta do laudo do main | onde: bin/disjuntor.py:1092

### 1. Os sítios existem

| Sítio | Linha real em `a78af99f9` |
|---|---|
| B3 `_b3_le_arquivo` | `bin/disjuntor.py:964–992`. O `for bl in fh` está em `:974`. |
| B3 `_linhas` | `bin/disjuntor.py:463–471`. O B3 chama em `:796`. |
| `_cache_do_dia` | `bin/disjuntor.py:3926`. Abre em `:3936` e varre em `:3937`. |
| `gerar_sessao.py` | `bin/gerar_sessao.py:45–76`. Abre em `:48` e varre em `:49`. `bin/relato.sh:57` chama o leitor. O timer de cinco minutos está em `bin/hasner-relato.timer:6`. |
| `_cursor_le` | `bin/disjuntor.py:1065–1106`. |
| `_cursor_guarda` | `bin/disjuntor.py:1115–1135`. A condição que conserva a posição maior está em `:1125–1128`. |
| `_cursor_cod` | `bin/disjuntor.py:1039–1062`. |

### 2. Censo de leitores

| Leitor de transcript na cópia | Alcance da leitura |
|---|---|
| B3 `_veredito_e_obra` → `_linhas` | Sem teto. Pode encerrar cedo se o agente sai da regra do B3. `bin/disjuntor.py:463–471,787–799,1561–1565` |
| B3 `_veredito_incremental` → `_b3_le_arquivo` | Retoma posição própria e varre o restante sem teto. `bin/disjuntor.py:964–999,1565` |
| `agentes_sem_entrega` e `medir_b1` com estado | Cursor compartilhado, 128 MiB nominais por chamada. `bin/disjuntor.py:519–537,626–635,679,1035,1144–1156` |
| `medir_b1` sem estado | Mesmo mecanismo, com `1 << 62` e sem persistência. Na prática, leitura integral. `bin/disjuntor.py:617–631` |
| `ultima_fala`, usada também para inferir o modelo da sessão e a ausência do operador | Cauda nominal de 4 MiB, em leitor próprio. O `read()` lê até o EOF após o `seek`, inclusive bytes anexados nesse intervalo. `bin/disjuntor.py:2844–2857,3529–3533`, `bin/orcamento_contexto.py:95–104` |
| `_agentes_24h` | Cabeça de até 4 MiB por agente, em leitor próprio. `bin/disjuntor.py:4217–4241` |
| `_cache_do_dia` | Inteiro em fluxo por arquivo selecionado pelo mtime. Inclui sessões principais e subagentes. O filtro por dia é aplicado aos registros durante a varredura. `bin/disjuntor.py:3926–3957` |
| `gerar_sessao.acoes` | Inteiro em fluxo. A janela de horas filtra registros depois da leitura. `bin/gerar_sessao.py:33–35,45–76,79–99` |
| `orcamento_contexto.medir_contexto` e `inicio_do_transcript` | Cauda nominal de 4 MiB com `read()` até EOF para contexto. Cabeça com teto de 4 MiB para o início. São dois leitores próprios. `bin/orcamento_contexto.py:64–65,114–125,161–180` |
| `piso_do_ciclo` → `_varrer_pisos` | Cursor de 128 MiB nominais. Retorna `None` enquanto a leitura é parcial. `bin/orcamento_contexto.py:346–366` |
| `semear_pisos` → `_varrer_pisos(integral=True)` | CLI que seleciona arquivos por data e usa `1 << 62`, na prática integral. `bin/orcamento_contexto.py:348–352,378–395,487–489` |
| `hook_stop_fila1.py` | Delega conteúdo ao disjuntor e ao orçamento nos caminhos de agentes, piso, contexto, B3 e B4. `bin/hook_stop_fila1.py:1197–1208,1343–1351,1374,1624–1642,1769–1774` |
| Sessões Codex em `codex_limite_estado.py` | `ler_semanal` examina até 40 arquivos, cada um inteiro em fluxo. `leituras_semanais` e `tokens_por_papel` também varrem inteiros os arquivos selecionados. `bin/codex_limite_estado.py:99–124,131–160,185–213` |
| Sessões Codex em `gerar_codex_estado.py` | `respostas` carrega cada arquivo inteiro com `read_text()` antes de selecionar respostas finais. `bin/gerar_codex_estado.py:77–104,162–165` |
| Eventos JSONL do wrapper Codex | `grep -m1` procura o primeiro `thread_id` sem teto de bytes. O leitor de erros também pode varrer o arquivo até EOF. `bin/codex_pergunta.sh:995–1005,1144–1150,1169` |

O próprio cursor tem uma exceção ao teto. Quando a primeira linha do trecho excede o orçamento, `_cursor_le` chama `readline()` sem limite para terminá-la. Logo, encaminhar todos ao cursor atual ainda deixaria uma leitura potencialmente integral em uma chamada. **Divergência do item 2.** `bin/disjuntor.py:1030–1035,1077–1095`

`alarme_sessao_ociosa.py` e `retencao_disco.py` consultam metadados dos JSONL. Em `bin/tests/`, há leituras integrais de fixtures e uma prova que lê o JSONL inteiro da chamada Codex. Um grep que inclua selos precisa levar esses sítios em conta. `bin/alarme_sessao_ociosa.py:48–63`, `bin/retencao_disco.py:344–354`, `bin/tests/test_agente_no_modelo.sh:56–61`, `bin/tests/test_disjuntor.sh:185–190`, `bin/tests/test_orcamento_contexto.sh:83–88,540–543,616–621,690–692`, `bin/tests/test_b3_solta_sozinho.sh:1411–1417,1454–1464`, `bin/tests/prova_codex_pergunta_real.sh:214–230`

Os demais leitores de JSONL encontrados em `bin/` e `app/` leem registros operacionais. São integrais os de CPU, esperas de sombra, corridas de cron, eventos de esteira, histórico do vigia, lotes e registros de reversão de férias e ponto. A esteira inclusive carrega o arquivo inteiro antes de selecionar as últimas 200 linhas. `bin/cpu_prod.sh:49–57`, `bin/sombra_trava.sh:42–57`, `bin/crons_duracao.py:58–73`, `bin/placar_code.sh:518,534`, `app/core/management/commands/pipeline_placar.py:57–70`, `app/core/services/crons_quebrados.py:20–35`, `app/config/esteira.py:22–36`, `app/core/esteira_vigia.py:108–114,710–716`, `app/core/integrador_lote.py:223–239`, `app/ferias/management/commands/realinhar_concedidos_ferias.py:44–60`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:220–222`

### 3. Identidade do código

`_b3_codigo` usa o SHA-256 do `disjuntor.py` inteiro, reduzido a 16 hexadecimais. `_cursor_cod` usa bytecode, nomes e constantes das funções recebidas, sem seguir referências como `_b3_registros`, `COPIA_RE` e `_iso`. Dá para usar a mesma regra de SHA do arquivo e manter o juiz `_b3_passo`. Para o piso, a identidade precisa abranger também `orcamento_contexto.py`, onde vivem as funções que interpretam os registros. Essa unificação cabe no código dos leitores. `bin/disjuntor.py:589–608,819–844,900–904,1011–1014,1039–1062`, `bin/orcamento_contexto.py:297–329,346–352`, `app/docs/PROMPTS.md:3604`

### 4. Truncamento e inode

O cursor grava `dev`, `ino`, `tam` e `pos`. `_b3_retoma` rejeita troca de dispositivo/inode, arquivo menor que o tamanho guardado e guarda de prefixo inválida. `_cursor_le` então começa do byte zero. A troca de inode também permite salvar a nova entrada. **No truncamento no mesmo inode, o reinício pode se perder**. `_cursor_guarda` conserva a posição antiga maior quando código, dispositivo e inode coincidem, mesmo que a entrada tenha acabado de ser rejeitada. A chamada seguinte pode reler o mesmo prefixo. `bin/disjuntor.py:935–961,1071–1075,1100–1102,1125–1128`

### 5. Achados 5–8 do laudo

- **Mutante b.** O ponto é `completo = not fh.read(1)` em `bin/disjuntor.py:1079–1081`. A sobrevivência consta no laudo transcrito e a execução é **[nao verificado]**. O selo do cursor cobre avanço, append e B1 com leitura parcial. A métrica dele é `rchar`, medida de leitura, distinta de RSS. `x_laudo_v3.md:7,11`, `bin/tests/test_leitura_transcript_com_teto.sh:45–55,104–154,175–203`
- **Regex.** O sentinela parcial vai na frente da lista. A regex captura `nao-sei` como ID e monta `agent-nao-sei.jsonl` sem conferir se o caminho existe. `bin/disjuntor.py:487,531–537`, `bin/hook_stop_fila1.py:1206–1208,1455–1460`
- **B1 parcial.** A saída `disparo=False`, `nao sei`, está em **`bin/disjuntor.py:634–635`**. `:637–638` é o caso sem cópia. A medição parcial atualiza `checado` e aguarda a janela de reavaliação. Um B1 já disparado é preservado. `bin/disjuntor.py:634–638,672–685`
- **Quem chama `python3 -`.** Na cópia auditada e no anexo, a autoria do processo específico é **[nao verificado]**. No main indicado, o RELATO atribui o processo de 14:03:19 ao Bash da própria sessão, que importou `disjuntor` e chamou `agentes_sem_entrega` sobre o transcript real. É uma atribuição registrada, com a execução **[nao verificado]**. `x_laudo_v3.md:10`, `0cf69a849:app/docs/RELATO.md:1236`

### 6. Contenção

- O Stop global tem `prlimit --as=4294967296`. A cerca do PreToolUse está em `~/cerca_hook.sh`, que aplica 4 GiB e devolve `2` se o Python sair com código diferente de `0` ou `2`. A cerca do slice está documentada no systemd com `MemoryHigh=10G` e `MemoryMax=11G`. `~/.claude/settings.json:14`, `~/cerca_hook.sh:2–6`, `app/docs/INFRA.md:20–24`
- A `.claude/settings.json` versionada, tanto na cópia quanto no main indicado, chama o Stop e o PreToolUse diretamente. O V3 registra os dois Stops sob `prlimit` e o PreToolUse sob `~/cerca_hook.sh`. A configuração efetivamente carregada é **[nao verificado]**. Os itens do V4 podem ser implementados nos leitores sem alterar os comandos de contenção. **Sem divergência no item 6 pelo critério pedido.** `.claude/settings.json:9,68`, `0cf69a849:.claude/settings.json:9,68`, `0cf69a849:app/docs/PROMPTS.md:3663`, `x_aval.txt:1`

### 7. PETREA e construtor

O diff previsto tem arquivos de ambas as classes. `bin/disjuntor.py` e `bin/hook_stop_fila1.py` estão na JUIZ-FECHADA. `bin/gerar_sessao.py` e `bin/orcamento_contexto.py` ficam na alçada do Codex quando tratados isoladamente. A cláusula manda **Opus construtor e Opus final completo** para o diff conjunto, porque ele toca PETREA. A vaga Opus do aval confere. `bin/codex_pergunta.sh:293–302`, `CLAUDE.md:239–249`, `x_aval.txt:1`

### 8. Integração com o main

`git merge-base --is-ancestor` devolveu `1`. A base comum é `0ebeb40bdf68c13957da729e50b2fda964e858aa`. O ensaio de merge em leitura marcou **dois arquivos alterados dos dois lados**, sem marcadores de conflito: `bin/disjuntor.py` e `bin/tests/test_disjuntor.sh`. O main trouxe a porta do laudo e o caso de teste com CWD neutro em `cf96c8a8f`. `0cf69a849:bin/disjuntor.py:2583–2653,3678–3680`, `0cf69a849:bin/tests/test_disjuntor.sh:38–42,1844–1851`

**Divergência do item 8.** Na integração, a porta do laudo traz mais um leitor sem teto, `_final_do_agente` → `_linhas`. Ele procura o primeiro registro `user` e pode varrer até EOF. A integração do V4 precisa incluir esse chamador e preservar a decisão sobre a obra do verificador final. `0cf69a849:bin/disjuntor.py:2583–2599,2649–2653`

**Veredito: DIVERGE nos itens 2 e 8.** O censo excede a lista do aval, o cursor ainda admite uma linha sem teto e o main acrescenta um leitor na porta do laudo. `x_aval.txt:1`, `bin/disjuntor.py:1092`, `bin/gerar_codex_estado.py:77–85`, `0cf69a849:bin/disjuntor.py:2583–2599`

## 10/12 20:50 · sessao eb7bb7c93b48 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · leitura · origem=Code

RESUMO: vermelho | proximo: decidir no chat o alcance do veto a exportadas | onde: app/ponto/tests/test_folha_online_defasagem_c2.py:157

**DIVERGE no item (2) do aval.** A fila assíncrona já existe e já chama o escritor canônico. A divergência é com a proibição literal de tocar competência exportada. O código protege a competência **guardada** e permite relavrar uma exportada fora da guarda. Há um teste que exige exatamente isso na edição de regime. (`app/config/crons.py:394`, `app/chamados/reconciliador.py:1650`, `app/ponto/services/fechamento.py:1909`, `app/ponto/tests/test_folha_online_defasagem_c2.py:157`)

### 1. O que roda dentro do POST e quanto custou

- **Template.** `wizard_salvar` chama `salvar_tipo`, que mede antes do `save` com `_medir_edicao_template` e `incluir_abertas=True`. Depois do `save`, a regeneração de células passadas e futuras entrega as competências tocadas ao mensal via `invalidar_mensal_da_frota`. No Django Admin, `save_model` chama `salvar_tipo_no_admin`, que também mede antes do `save`, com o recorte futuro. (`app/escala/views_wizard.py:95`, `app/escala/services/cadastro_tipo.py:309`, `app/escala/services/cadastro_tipo.py:388`, `app/escala/services/cadastro_tipo.py:401`, `app/escala/services/cadastro_tipo.py:415`, `app/escala/admin.py:11`, `app/escala/services/cadastro_tipo.py:428`, `app/ponto/portas/celula.py:122`)
- **Regime, régua sindical e convenção.** Os POSTs passam por `form_empresa` → `atualizar_empresa`, por `form_sindicato` e por `form_aplicacao` → serviço de convenção. Os três medem antes da escrita e chamam `recalcular_por_cadastro_da_empresa` depois. O serviço percorre os mensais do horizonte e registra o recálculo em `transaction.on_commit`, ainda no processamento do request. (`app/colaboradores/views.py:546`, `app/colaboradores/services/estrutura.py:18`, `app/core/views_config.py:327`, `app/core/views_config.py:408`, `app/core/services/aplicacao_convencao.py:100`, `app/core/services/aplicacao_convencao.py:130`, `app/core/services/aplicacao_convencao.py:169`, `app/ponto/services/fechamento.py:2294`, `app/ponto/services/fechamento.py:2317`)
- **Feriado.** `form_feriado` salva ou cria e `excluir_feriado` apaga. Os sinais `pre_save` e `pre_delete` executam `_medir_feriado`. Os sinais posteriores regeneram células futuras e chamam `recalcular_por_feriado` para hoje e passado. Em `post_save`, esse último passo depende de mudança de data ou abrangência geográfica. O recálculo mensal passa pelo mesmo `on_commit`. (`app/core/views_config.py:39`, `app/core/views_config.py:70`, `app/core/views_config.py:83`, `app/core/views_config.py:185`, `app/core/views_config.py:201`, `app/core/signals.py:38`, `app/core/signals.py:84`, `app/core/signals.py:97`, `app/core/signals.py:121`, `app/ponto/services/fechamento.py:2294`, `app/ponto/services/fechamento.py:2344`)

O laudo cita `sombra_c21/sombra.log` para **132,3 s** no template (N=40, com **120,8 s** em `medir_ato`), **430,2 s** no feriado nacional (N=578) e **252,8 s** no municipal (N=346). O cronômetro da sonda envolve `salvar_tipo` para template e somente o `pre_save` para feriado. A transação do ensaio sofre rollback, então esses tempos não incluem a execução dos callbacks pós-commit nem medem um POST HTTP completo. Log bruto e latência em produção **[nao verificado]**. (`x_laudo_c25.md:6`, anexo colado, `app/scripts/folha_c20_custo_e_diff.py:151`, `app/scripts/folha_c20_custo_e_diff.py:169`, `app/scripts/folha_c20_custo_e_diff.py:206`)

### 2. Fila existente e escritor único

O escritor canônico do gravado é `recalcular_fechamento_mes`. O **O-OUTBOX** já persiste `EventoCelula.pedido_recalculo`. O cron `consumir_eventos_celula`, configurado a cada minuto, consome esse pedido e chama o escritor diretamente. O encaixe existente cobre regeneração com cobrança e célula representativa. Os fluxos de frota auditados ainda chamam `recalcular_por_evento`, e há alvo de feriado sem vínculo reconhecido. Reaproveitar o consumidor preserva o escritor e pode dispensar cron, worker e juiz novos, mas exige ligar os produtores e cobrir os alvos do mensal que não passam pelo emissor de célula. Mover só a lavra deixaria a medição longa no POST. Ativação do cron no host **[nao verificado]**. (`app/ponto/services/fechamento.py:674`, `app/ponto/services/fechamento.py:1411`, `app/escala/models.py:1879`, `app/config/crons.py:394`, `app/chamados/reconciliador.py:1635`, `app/ponto/portas/celula.py:280`, `app/ponto/portas/celula.py:1093`, `app/ponto/services/cadastro_futuro.py:113`, `app/ponto/services/fechamento.py:2338`, `app/core/signals.py:72`)

### 3. Itens 2–4 do laudo

- **DIFF de frota incompleto, confirmado.** O relatório C21 exige exatamente template, nacional e municipal. Regime, régua e convenção têm medição no ato, mas ficam fora desse relatório e dos tempos apresentados. A leitura de frota cobre a janela corrente e a guardada. Os alvos extras só entram na lista de competências fora do relatório. O laudo lista `2/2026-11`, `2/2027-01`, `3/2026-11` e `4/2026-11` para template. Valores dessas competências **[nao verificado]**. (`app/ponto/services/fechamento.py:2329`, `app/scripts/folha_c20_custo_e_diff.py:87`, `app/scripts/folha_c20_juntar_diff.py:121`, `app/scripts/folha_c20_juntar_diff.py:150`, `x_laudo_c25.md:7`, anexo colado)
- **Nulo vira zero, confirmado em `diff_frota.py`.** `num(None)` dá `0.0` e `gravado.setdefault` preenche todos os campos com zero quando falta a linha do colaborador. Havendo HOJE e NOVO, `somar` calcula deriva e apply sobre essa base artificial. O consolidador C21 preserva os pares ausentes em seu próprio relatório. (`app/ponto/services/diff_frota.py:36`, `app/ponto/services/diff_frota.py:66`, `app/ponto/services/diff_frota.py:160`, `app/scripts/folha_c20_juntar_diff.py:50`)
- **LEI-AKITA.** O rótulo `padrao=n/a (medida)`, atribuído pelo laudo a `d3d327786`, é incompatível com o comportamento lido. Os caminhos persistem rubricas pelo escritor mensal. A regra reserva `n/a (medida)` a medição e exige que o commit da cura declare o padrão realizado. O corpo de `d3d327786`, seu diff exato e a ausência da linha em `608330adc` ficam **[nao verificado]**. A cópia é fornecida como arquivo da árvore, sem histórico Git para essa conferência. (`x_laudo_c25.md:9`, anexo colado, `CLAUDE.md:58`, `app/ponto/services/fechamento.py:1411`, `app/ponto/services/fechamento.py:2338`, `bin/codex_pergunta.sh:34`)

### 4. Exportada e decisão antes de executar

A `GUARDA_COMPETENCIA` tem uma entrada para **09/2026** e veta a escrita quando a empresa tem TXT vigente. O veto também protege o carimbo de invalidação. Fora da guarda, o mensal pode mudar sob a L-113 e emitir Pauta DP quando houver diferença. O teste de regime exige mudança em **11/2026 com TXT vigente** e preservação de **09/2026**. O laudo relata hash de 09 idêntico na sombra. Escrita efetiva em exportada em produção **[nao verificado]**. (`app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:1909`, `app/ponto/services/fechamento.py:2038`, `app/ponto/services/fechamento.py:1527`, `app/ponto/tests/test_folha_online_defasagem_c2.py:157`, `x_laudo_c25.md:15`, anexo colado)

A decisão é se o aval veta **toda competência com TXT vigente** ou **somente a guardada**. Reusar a fila, por si só, conserva o comportamento atual do escritor. A conferência foi somente leitura e o relatório fica no chat. (`app/chamados/reconciliador.py:1650`, `app/ponto/services/fechamento.py:1909`, `bin/codex_pergunta.sh:899`)

## 10/12 20:50 · sessao d88eb912f5d8 · TOLERANCIA-SEM-LEITOR · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: voltar ao chat pelo default civil da CCT | onde: app/ponto/motor_calculo_v2.py:2250

**Veredito: DIVERGE no item (2).** A chamada que parou o c4 pode receber o dia já julgado. A cópia c1+c2 também introduz um caminho em que `aplicar_tolerancia` escolhe a data civil de `referencia` se o dia do juiz faltar. Esse default fica no motor, antes da consulta à CCT, e contraria o aval. No snapshot do main indicado, esse trecho ainda aplicava a tolerância fixa, sem escolher data para a CCT. `x_aval.txt:1` · `app/ponto/motor_calculo_v2.py:2244–2253` · [motor no main 0cf69a849](/home/ronald/codex_ws/0cf69a849a0c799e84fa6b66188422678cc8a67e/app/ponto/motor_calculo_v2.py:2259)

### 1. A parada do c4

A linha **2836** existe exatamente como descrita. `_d_a` vem do dia publicado para o período aberto, e o laço só monta os pares a creditar a partir dos turnos do juiz com `t.data_turno == _d_a`. O juiz declarado é `ponto/turnos.py::turnos_do_colab`. O motor usa sua via para batidas já carregadas, `turnos_de_batidas`, e projeta o `Turno.data_turno` pelo adaptador `MotorBase._dia_do_turno`. O dia publicado também incorpora a resolução de herança e de virada do cálculo mensal. `app/core/juizes.py:216` · `app/ponto/turnos.py:255,325,1526` · `app/ponto/motor_calculo_v2.py:956–984,2661–2689,2740–2742,2795–2836`

### 2. Censo pela regra

As linhas da tabela são de `app/ponto/motor_calculo_v2.py`. O efeito indicado é o que o código permite quando as datas divergem. Ocorrência e valor em produção [nao verificado].

| Ponto no motor | De onde vem o dia | Efeito no cálculo |
|---|---|---|
| `app/ponto/motor_calculo_v2.py:2836` · crédito de par fechado em turno aberto | `_d_a`, já publicado para o aberto e confirmado na seleção dos turnos do juiz. A entrada de uma cauda posicional pode vir do fim da pausa. | **Só acrescentar o argumento hoje não muda o crédito.** Feriado, HE do par e pontualidade do par ficam fora da soma. O aberto recebe trabalhado, fora da janela e base de HE. Passar o mesmo dia também à janela pode mudar esses três valores. `app/ponto/motor_calculo_v2.py:2817–2829,2836–2852,3051–3056,3091–3106,3551–3561` |
| `app/ponto/motor_calculo_v2.py:2255,3601,3859` · assinatura e dois chamadores de `_julgar_pontualidade` | `dia_jornada` já está disponível nas duas subclasses. Vem de `data_jornada` no caminho mensal e pode vir de `_d_a` no crédito do aberto. | Pode mudar atraso e saída antecipada nos períodos fechados. O crédito do aberto não soma esses descontos. `app/ponto/motor_calculo_v2.py:2740–2742,2836–2852,3501,3848–3859,2469–2482` |
| `app/ponto/motor_calculo_v2.py:2296,2336,2440–2458` · célula, marco de entrada e marco de saída | O mesmo dia recebido por `_julgar_pontualidade`. Hoje a célula e a entrada usam `e.date()`, e a saída volta a inferir a data pela batida crua. Para a saída, o dia julgado é a âncora e a autoridade de cruzamento já existe. | Pode trocar os marcos, a classificação da volta e os minutos descontados. `app/ponto/motor_calculo_v2.py:2340–2368,2433–2458,2469–2482` · `app/ponto/janela_he.py:41–61` |
| `app/ponto/motor_calculo_v2.py:2361–2365,2461–2467,2235,2249–2250` · tolerância, pontas e relato L-084 | `dia_jornada` já resolvido pelo chamador. Em `:2361`, o motor relê o mapa pela entrada crua, com degradação civil em `:1040`. Em `:2466`, passa a tolerância calculada, mas omite o dia. Em `:2235`, o relato ignora até o dia explícito que o Partido já passa em `:3371`. | Dia diferente pode trocar a CCT ou os marcos e mudar o desconto. Em `:2466`, passar apenas o dia, mantendo a mesma tolerância e os mesmos marcos, corrige a atribuição do relato se `:2235` o consumir. `app/ponto/motor_calculo_v2.py:2226–2253,3370–3372` · `app/ponto/tolerancia.py:58–78` · `app/core/regua_cct.py:401–411` |
| `app/ponto/motor_calculo_v2.py:3051,3195,3510,3854` → `:1861,1913,1951` → `:1705,1755` · janela de HE | As três implementações e o 12x36 com escala já recebem `dia_jornada`. A janela hoje recupera o dia bruto do mapa por entrada. Com isso, pode perder a herança, a virada de vínculo ou o dia de um fragmento que não tem chave própria. Para a L-084 do dia, os turnos julgados já estão em `_turnos_juiz_calc`. | Pode mudar os limites da janela, o trabalhado, os minutos fora dela e a base de HE. A leitura extra de `:3854` também pode mudar o `e` usado na pontualidade. `app/ponto/motor_calculo_v2.py:1699–1723,1755–1776,1816–1823,1871–1878,1921–1959,2661–2689,3854–3859` |
| `app/ponto/motor_calculo_v2.py:3074,3283,3541` · `_intra_minima` | `dia_jornada` nos dois cálculos por par e `dia` no laço mensal do Partido. Hoje passam a entrada efetiva ou a saída do primeiro bloco, cuja data civil o previsto extrai. | Pode mudar o previsto usado no piso e a intrajornada indenizada. `app/ponto/motor_calculo_v2.py:1385,2044–2070,3074–3090,3248–3256,3282–3289,3541–3550` |
| `app/ponto/motor_calculo_v2.py:3144,3149,3579–3580` · previsto e limite de HE por par | `dia_par` já está disponível no 12x36 e no Comercial. Hoje as chamadas passam `e`, e os leitores extraem a data civil. | Pode mudar o limite do previsto, o intervalo devolvido ao limite e a HE por par. O Comercial recompõe a HE mensal dos períodos normais pelo dia publicado. `app/ponto/motor_calculo_v2.py:1385,1471–1485,2042,3105,3144–3162,3560,3620–3629,3703–3717` |
| `app/ponto/motor_calculo_v2.py:612,645–650,720–721` · escolha da célula da ata e filtro de substituição | O mapa já chega em `_dia_juiz_para_marco`. A escolha da célula ainda parte das datas civis das batidas. Os dois filtros já consultam o mapa, mas caem no civil quando falta a chave. O mapa atual cobre marcações `E`; para as demais, a resposta existente é `Turno.data_turno` quando o juiz vinculou a marca. | Pode mudar a ata lida, os pares e as pausas efetivamente apurados. `app/ponto/motor_calculo_v2.py:612–650,713–726,973–984,2597–2607` · `app/ponto/turnos.py:3112–3121` |

O caminho mensal principal `:2740` e os encaminhamentos `:3836–3837` e `:3849` já passam o argumento. Os leitores de feriado e HE em `:3105–3154` e `:3560–3565` usam esse argumento quando presente. A Zona 5 do Partido, o teto e as agregações do Partido e do Comercial já leem o dia publicado. Em `:2661`, a publicação ainda admite data civil quando falta chave. Essa falta deve ficar visível como ausência de resposta do juiz. `app/ponto/motor_calculo_v2.py:2661–2689,2740–2742,3008–3010,3105–3154,3324–3372,3432–3435,3560–3565,3620–3642,3688–3707,3836–3849`

### 3. Juiz novo ou default

**O repasse no mensal dispensa juiz novo.** Os avulsos dos testes do Comercial e do 12x36 chegam só com os instantes e o cadastro de teste. O próprio `_dia_do_turno_do_par` distingue dia encontrado de ausência de resposta no segundo valor da tupla. Isso importa porque a CCT exige uma `date`. O ponto a devolver ao chat é `:2250`: para esse ramo, a cópia já preenche a ausência com uma data escolhida fora do juiz. `app/ponto/tests/test_o271_pontualidade_no_comercial.py:54–61` · `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:37–56` · `app/ponto/motor_calculo_v2.py:1025–1040,2244–2253` · `app/core/regua_cct.py:318–321,401–411`

### 4. Competência exportada

**O cálculo alcança o devido em memória da 09/2026 guardada.** A correção de folgas usa `calcular_devido` e leva o resultado à Pauta DP. O fluxo padrão da guardada devolve o gravado, e a escrita genérica barra as empresas com exportação vigente. Pelo precedente registrado na própria cópia, a leitura do devido para a Pauta DP cabe na regra de preservar o gravado. Diferença efetiva na Pauta DP ou prova de integridade do gravado após a c5 [nao verificado]. `app/ponto/services/fechamento.py:39–53,413–418,747–783,828–831,965–968,1079–1087` · `app/escala/folgas.py:834–849` · `app/docs/RELATO.md:8357`

### 5. Pouso depois do comboio [nao verificado]

Pelo dado fornecido, `66685c2ad` **não é ancestral** de `0cf69a849`. As duas cópias estão sem metadados Git, então a relação no grafo e os conflitos efetivos ficam [nao verificado].

Para a c5, o rebase é dos commits da TOLERANCIA sobre o **main pós-comboio**. A comparação dos snapshots já mostra sobreposição no motor em pontualidade e HE. Ao reaplicar c1+c2, é preciso reconciliar esses trechos e suas dependências na régua CCT, no alinhamento e no calculador. O censo deve ser refeito nessa base, inclusive no crédito do aberto, que está em `:2836` nesta cópia e em `:2838` no snapshot do main indicado. `x_leis.txt:4` · `x_aval.txt:1` · `app/ponto/motor_calculo_v2.py:2190,2461,2836,3151,3702` · `app/core/regua_cct.py:401` · `app/escala/regua_defesa.py:454` · `app/ponto/calculador/regras.py:276` · [motor no main 0cf69a849](/home/ronald/codex_ws/0cf69a849a0c799e84fa6b66188422678cc8a67e/app/ponto/motor_calculo_v2.py:2838)

## 10/12 20:49 · sessao 6f3e3550b35b · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: vermelho | proximo: corrigir a referência do 5/10 no aval e localizar os cinco casos V3 antes de executar | onde: app/docs/LEIS.md:111

Conferi o conteúdo da cópia fornecida. A identidade Git da cópia como `2f3ae5bd2` e a comparação com a main `0cf69a849` ficam [nao verificado].

1. **Os dois sítios conferem.** Em B, `_aberto = any(getattr(p, 'turno_aberto', False) for p in ps)` consulta o sinal dos períodos. A guarda zera atraso e saída antecipada quando `_aberto or _nulo`. A saída órfã fica fora dessa leitura porque o motor não a transforma em período. Em C, `if _de is not None and _de > TOLERANCIA_CONFORMIDADE_MIN:` filtra a entrada, e a comparação equivalente filtra a saída. O limiar é **10 min por ponta**. `x_r_c39.md:5–6`, `app/ponto/motor_calculo_v2.py:60,1247,1272–1275,2395–2399`, `app/ponto/turnos.py:241–248`.

2. **DIVERGÊNCIA — L-093.** O texto diz: “`atraso + saida antecipada` do DIA nunca passam de `(previsto do dia - trabalhado do dia)`”. É o teto aritmético do desconto. A referência interna para **5 min por marcação e 10 no dia** é **CLT art. 58, § 1º**. `app/docs/LEIS.md:111`, `app/docs/CORTES.md:529`.

3. **C tem fonte existente.** `REGUA_LEGAL` já contém `'tolerancia_marcacao_min': 5` e `'tolerancia_dia_min': 10`. C pode ler essas chaves diretamente, sem criar constante ou antecipar a leitura do cadastro. O filtro atual recebe um par por vez, e o teto diário soma os valores já filtrados. Aplicar 5/10 exige conservar os desvios brutos até a avaliação diária. `app/core/regua_cct.py:39–51,72–89`, `app/ponto/motor_calculo_v2.py:1332–1350,2340,2359–2365,2395–2399,2595–2606`, `x_r_c39.md:6`.

4. **B pode ler o juiz existente.** `calcular_mes` já guarda os turnos em `self._turnos_juiz_calc`. `datas_saida_orfa` devolve o `data_turno` dos turnos com `entrada is None` e `saida is not None`. A guarda pode consumir essas datas sem novo pareamento ou juiz. O estado de dia aberto já incorpora a mesma lista. `app/ponto/motor_calculo_v2.py:2726–2729,2783–2784,3137–3139`, `app/ponto/turnos.py:241–252`, `app/ponto/services/dia_decidido.py:351–354`.

5. **Dois B, três C e exportação [nao verificado].** O c39 descreve um exemplo B de **98,22 min** e um C de **16,75 min**. O placar anexado lista cinco casos A. A localização dos cinco casos V3 e a competência de cada um ficam [nao verificado]. Na cópia, `GUARDA_COMPETENCIA` lista **09/2026** e barra a escrita para as empresas com exportação vigente nessa competência. `x_r_c39.md:1,5–6`, `x_classifica_c39.md:1,7–11`, `app/ponto/services/fechamento.py:39–53,747–749,828–831,1866–1878`.

6. **`bin/sombra.sh --cobre INI FIM` existe.** O comando confere a cobertura do período pelo carimbo da sombra e retorna `0` se cobre ou `1` se não cobre. Cobertura atual e DIFF desta árvore antes do opus final [nao verificado]. `bin/sombra.sh:9,219–233,596`, `x_laudo_c5p.md:10`.

**Veredito: DIVERGE no item 2.** O aval atribui o 5/10 à L-093. O texto da L-093 trata do teto do desconto. `x_aval.txt:1`, `app/docs/LEIS.md:111`, `app/docs/CORTES.md:529`.

## 10/12 20:48 · sessao 05f6b40af569 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: voltar ao chat sem executar | onde: app/ponto/motor_calculo_v2.py:3069

**1. DIVERGE — piso e juiz.** O `piso_sem_lastro` lê `get_default()` fora do juiz. O campo tem default `60`, e o veto descarta `60` como duração declarada mesmo quando o valor foi cadastrado deliberadamente. O motor chama `intervalo_cadastrado` na inicialização, sem passar o dia, e depois reclassifica o resultado no veto. [Motor, inicialização](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/motor_calculo_v2.py:942) · [Motor, veto](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/motor_calculo_v2.py:3062) · [Default do campo](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/escala/models.py:110)

A função `intervalo_cadastrado(tipo_escala, dia=None)` existe em `ponto/juiz_batida.py`. O registro em `core/juizes.py` a descreve como **leitor único do cadastro** e a exclui expressamente do rol de juízes. Ela devolve minutos e fonte. Consulta as pausas do dia, mas só usa o resultado diretamente quando há mais de uma pausa. Para uma pausa, volta aos campos gerais da escala. Também devolve `'duracao declarada'` para qualquer duração positiva, inclusive `60`, sem distinguir valor explícito de default. Portanto, a função responde à leitura do cadastro com essas limitações e **não resolve integralmente a pergunta de lastro do veto**. [Registro de juízes](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/core/juizes.py:1214) · [Leitor do cadastro](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/juiz_batida.py:109)

**2. O defeito entrou na PAR.** Na cópia local da base `0cf69a849`, o trecho chama `_intra_minima` diretamente quando `duracao > 360`. A árvore c29 acrescenta `piso_sem_lastro` e a comparação com o default. A regra de **fatia separada para defeito preexistente no main não se aplica**. A comparação foi feita entre os arquivos das duas cópias locais. A leitura via `git show` ficou [nao verificado] porque as cópias não têm metadados Git. [Motor da base](/home/ronald/codex_ws/0cf69a849a0c799e84fa6b66188422678cc8a67e/app/ponto/motor_calculo_v2.py:3075) · [Motor c29](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/motor_calculo_v2.py:3062) · `x_leis.txt:4`

**3. DIVERGE — dois escritores de `PeriodoCalculo.c9`.**

- `MotorBase.calcular_mes` passa `c9=` a `calcular_periodo` e grava `periodo.c9` no retorno. [Motor](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/motor_calculo_v2.py:2721)
- `publicar_c9_nos_periodos`, chamado por `fechamento.py`, grava `periodo.c9` nos períodos normais e de folga trabalhada. [Chamada](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/services/fechamento.py:420) · [Atribuição](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/turnos.py:250)

O censo encontrou essas duas atribuições ao campo. `PeriodoCalculo` declara `None` como valor inicial, e `_mk` carimba o sinal em `Turno.c9`. A LEI-DO-C9-1657 nomeia **o juiz do turno como fonte do sinal** e disciplina os leitores. Ela não elege um escritor de `PeriodoCalculo.c9`. [Declaração do campo](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/motor_calculo_v2.py:212) · [Carimbo do turno](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/turnos.py:373) · [QUATRO, item 3](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/docs/PROMPTS.md:3658) · `x_leis.txt:2`

**4. A guarda da sombra existe.** `bin/sombra.sh --cobre INI FIM` confere a cobertura pelo carimbo. `bin/simular_folha.sh par` exige cobertura da competência para as duas fotos, salva os JSONs e imprime a comparação. O laudo fornecido registra DIFF só de c2/c3. DIFF de c29 [nao verificado]. [Cobertura](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/bin/sombra.sh:219) · [Guarda e gravação das fotos](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/bin/simular_folha.sh:68) · [Comparação](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/bin/simular_folha.sh:91) · `x_laudo_c29.md:3`

**5. Outra referência e competência exportada.** O trecho `:3062–3082` bate com o laudo. Já `:2836`, citado no item (2) do aval, é o `else` da escrita da base de HE nesta cópia. A leitura do dia em `_julgar_pontualidade` está em `:2308`. Alteração de competência exportada ou guardada pelo c29 [nao verificado]. O laudo registra que o hash não foi conferido. [Veto](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/motor_calculo_v2.py:3062) · [Linha 2836](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/motor_calculo_v2.py:2836) · [Pontualidade](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/motor_calculo_v2.py:2308) · `x_aval.txt:1` · `x_laudo_c29.md:3`

**Veredito: DIVERGE nos itens 1 e 3.** Volta ao chat sem executar a obra, conforme `x_aval.txt:1`.

## 10/12 19:56 · sessao 62dd558069c8 · PAR-PELO-TURNO · construtor · origem=Code

A c29 foi portada. No censo de leitores, `dia_do_turno_da_batida` foi a única função em que os lados divergiram. Ela preserva o corpo executável do main, devolve o dia julgado pela PK e mantém a lista de turnos em `[d−1,d+1]`. O transporte não introduziu escritores persistentes. [ponto/turnos.py:3117](ponto/turnos.py:3117) [ponto/turnos.py:250](ponto/turnos.py:250)

O RED passou com a entrada às 22:00 e a saída às 00:30. O mutante trocou a janela da lista por `[d,d]`. O dia julgado continuou correto, mas a busca pela PK da saída deixou de encontrar o turno da véspera e o teste falhou nessa asserção. [ponto/turnos.py:3138](ponto/turnos.py:3138) [ponto/tests/test_juiz_unico_eventos.py:215](ponto/tests/test_juiz_unico_eventos.py:215)

A catraca mediu **54 derivações, B1=51, 9 pareadores e 103 ocorrências de derivação** na árvore combinada. Os 43 testes da catraca passaram pelo roteiro em memória. [core/tests/test_medida_turno_do_par.py:30](core/tests/test_medida_turno_do_par.py:30) [core/tests/test_medida_turno_do_par.py:45](core/tests/test_medida_turno_do_par.py:45)

`py_compile` passou em memória nos três arquivos. A execução pelo wrapper ficou [nao verificado], pois ele usa Docker. O `ruff` ficou [nao verificado] porque o executável estava indisponível. Na execução adicional do módulo do juiz, 46 testes passaram e um parou na importação de `django.db`. [bin/suite.sh:890](../bin/suite.sh:890) [ponto/tests/test_juiz_unico_eventos.py:481](ponto/tests/test_juiz_unico_eventos.py:481)

RESUMO: c29 portado=sim red=ponto/tests/test_juiz_unico_eventos.py:215 catraca=54/51 contradicoes=1

## 10/12 19:56 · sessao 52f4cf75a002 · INVENTARIO-PELA-REGRA · sonda · origem=Code

Execução de `sonda_item21.py` [nao verificado]. Contagens fornecidas em DADO RASPADO, registros 1–27.

| empresa | criterio | n_cpfs |
|---:|---|---:|
| 2 | empresa_vigencia_destino | 1 |
| 2 | empresa_vigencia_origem | 2 |
| 2 | posto_vigencia_destino | 20 |
| 2 | posto_vigencia_origem | 21 |
| 2 | empresa_historico_destino | 0 |
| 2 | empresa_historico_origem | 0 |
| 2 | posto_historico_destino | 27 |
| 2 | posto_historico_origem | 30 |
| 2 | UNIVERSO | 464 |
| 3 | empresa_vigencia_destino | 2 |
| 3 | empresa_vigencia_origem | 0 |
| 3 | posto_vigencia_destino | 7 |
| 3 | posto_vigencia_origem | 6 |
| 3 | empresa_historico_destino | 0 |
| 3 | empresa_historico_origem | 0 |
| 3 | posto_historico_destino | 10 |
| 3 | posto_historico_origem | 5 |
| 3 | UNIVERSO | 107 |
| 4 | empresa_vigencia_destino | 1 |
| 4 | empresa_vigencia_origem | 1 |
| 4 | posto_vigencia_destino | 1 |
| 4 | posto_vigencia_origem | 1 |
| 4 | empresa_historico_destino | 0 |
| 4 | empresa_historico_origem | 0 |
| 4 | posto_historico_destino | 2 |
| 4 | posto_historico_origem | 3 |
| 4 | UNIVERSO | 21 |

RESUMO: item21 empresa2=[nao verificado] empresa3=[nao verificado] empresa4=[nao verificado] total_cpfs=[nao verificado] criterios=empresa_vigencia_destino,empresa_vigencia_origem,posto_vigencia_destino,posto_vigencia_origem,empresa_historico_destino,empresa_historico_origem,posto_historico_destino,posto_historico_origem,UNIVERSO

## 10/12 19:55 · sessao 978c7cb077a7 · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · leitura · origem=Code

**O aval diverge da cópia em 4 pontos.** A recusa por MAO UNICA só existe para `verificador` na cadeia. O primeiro lançador passa sem classificação de tipo, e o rótulo dos demais passos não garante que o comando seja de leitura. [bin/acorda.py:85](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/acorda.py:85) · [bin/acorda.py:93](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/acorda.py:93) · [bin/acorda.py:195](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/acorda.py:195)

**Onde decide e registra.** `Acorda._a_lancar` lê os `PROXIMO.md` armados, chama `_passo` e filtra lançamentos já registrados e reservas recentes. `_passo` procura a primeira etapa sem `r.rc`, exige recibo anterior zero e lançador regular canônico. Nas etapas de `- cadeia`, exige também `LANCADO` do lançador anterior e `_mecanico` verdadeiro. `vai_consumir` exige plano publicado há menos de 180 s. `_passagem` respeita a pausa, consulta o portão de vaga e `/health/`, grava `SHA_PLANO` e `RESERVADO`, e grava `LANCADO` após receber o PID do executor, antes de existir veredito do passo. O código prevê `--uma-vez` e descreve um cron de minuto. [bin/rc_sem_colher.py:146](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/rc_sem_colher.py:146) · [bin/rc_sem_colher.py:319](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/rc_sem_colher.py:319) · [bin/rc_sem_colher.py:375](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/rc_sem_colher.py:375) · [bin/acorda.py:93](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/acorda.py:93) · [bin/acorda.py:174](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/acorda.py:174) · [bin/acorda.py:215](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/acorda.py:215) · [bin/acorda.py:248](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/acorda.py:248) · [bin/disjuntor.py:3366](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/disjuntor.py:3366)

**As 4 divergências**

1. **RED, mutantes e inteira já passam em MAO UNICA.** `_mecanico` aceita os tipos `red`, `mutantes` e `inteira` sem consultar o diff. Só `verificador` chama `mao_unica.mao_unica` sobre `git diff --name-status HEAD...<sha>` e exige MAO DUPLA. Diff ilegível entra como MAO UNICA. [bin/acorda.py:85](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/acorda.py:85) · [bin/mao_unica.py:220](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/mao_unica.py:220) · [bin/mao_unica.py:240](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/mao_unica.py:240)
2. **Leitura de triagem não é um tipo aceito.** A cadeia para em `triagem`, assim como em `construtor`, `opus`, `pouso`, `deploy`, `apply`, `export`, `!` e qualquer tipo desconhecido. A porta `--encadeia` exige RED na cabeça e só aceita `mutantes`, `inteira` e `verificador` depois. O comando existente `disjuntor.py --triagem` registra veredito em `logs/codex/triagem.log` e atualiza o estado. [bin/acorda.py:85](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/acorda.py:85) · [bin/codex_pergunta.sh:576](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/codex_pergunta.sh:576) · [bin/disjuntor.py:1591](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/disjuntor.py:1591) · [bin/disjuntor.py:4247](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/disjuntor.py:4247)
3. **A parada por tipo só vale depois do primeiro `- lanca`.** O primeiro campo contém um caminho sem tipo, e a condição `if i` deixa a cabeça fora de `_mecanico`. Na publicação por `--encadeia`, a porta põe o RED nessa posição. No leitor geral, um plano armado pode apontar a cabeça para outro lançador. [bin/acorda.py:64](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/acorda.py:64) · [bin/acorda.py:93](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/acorda.py:93) · [bin/codex_pergunta.sh:590](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/codex_pergunta.sh:590)
4. **Um passo aceito pode escrever em produção.** A ACORDA entrega `lanca.sh` ao Bash sem validar o comando. Um verificador que use `--sonda` pelo envelope padrão chega ao PostgreSQL de produção antes de o Codex entrar no sandbox de leitura. O envelope executa `ALTER ROLE`, `GRANT` e `ALTER DEFAULT PRIVILEGES`. A suíte canônica pre-opus segue a rota de teste, mas o token `inteira` não obriga o lançador a usar essa rota. Se o shell chamar `deploy.sh`, o deploy pode aplicar migrações e recarregar os serviços. [bin/acorda.py:195](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/acorda.py:195) · [bin/codex_pergunta.sh:872](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/codex_pergunta.sh:872) · [bin/codex_pergunta.sh:1087](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/codex_pergunta.sh:1087) · [bin/sonda_leitura.sh:93](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/sonda_leitura.sh:93) · [bin/sonda_leitura.sh:140](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/sonda_leitura.sh:140) · [bin/sonda_leitura.sh:157](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/sonda_leitura.sh:157) · [bin/suite.sh:821](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/suite.sh:821) · [bin/deploy.sh:297](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/deploy.sh:297) · [bin/deploy.sh:341](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/deploy.sh:341)

**Sítio e construtor.** A cura cabe com `bin/mao_unica.py` como juiz único. O corte é em `_passo`, na seleção compartilhada com `rc_sem_colher`, para aplicar a regra também à cabeça e exigir um comando de execução compatível com o tipo. `_mecanico` já é o ponto de consulta ao juiz do diff. `bin/acorda.py` fica fora da JUIZ-FECHADA e, isolado, é Codex. O selo existente `bin/tests/test_acorda.sh` está dentro porque nomeia `codex_vagas.conf` e `codex_pergunta.sh`. A porta `--encadeia` também está dentro. Para a fatia completa, incluindo o selo e a leitura de triagem pela porta, **opus**. [bin/acorda.py:85](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/acorda.py:85) · [bin/acorda.py:93](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/acorda.py:93) · [bin/rc_sem_colher.py:336](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/rc_sem_colher.py:336) · [bin/codex_pergunta.sh:297](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/codex_pergunta.sh:297) · [bin/tests/test_acorda.sh:60](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/tests/test_acorda.sh:60) · [CLAUDE.md:239](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/CLAUDE.md:239)

**Limite do dado.** O cron instalado, os planos e lançadores armados de fato, os `LANCADO` reais, qualquer escrita em competência e qualquer queda de suíte durante o comboio ficam **[nao verificado]**. [nao verificado]

RESUMO: verif_aval_1953 DIVERGE 4 divergencias sitio=bin/acorda.py:_passo constroi=opus

_11494 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
